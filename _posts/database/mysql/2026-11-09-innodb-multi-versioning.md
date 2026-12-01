---
title: "그림으로 이해하는 InnoDB MVCC"
date: 2026-11-09
categories:
  - database
  - mysql
tags: ["MySQL", "InnoDB", "MVCC", "Undo 로그"]
toc: true
toc_sticky: true
excerpt: "그림을 따라 InnoDB가 ReadView로 최신 행을 읽거나 Undo 로그에서 이전 버전을 복원하는 과정을 설명합니다."
---

## MVCC의 의미

**MVCC**는 **Multi-Version Concurrency Control**의 약자로, 한국어로는 **다중 버전 동시성 제어**라고 합니다. 잠금으로 같은 행에 대한 읽기와 쓰기를 조율하면 서로 기다려야 할 수 있습니다. MVCC는 읽는 트랜잭션에 보이는 행 버전을 제공하므로, InnoDB의 일관된 비잠금 읽기는 다른 트랜잭션이 같은 행을 수정하는 중에도 값을 읽을 수 있습니다.

이 아이디어는 David P. Reed가 1978년 MIT에 제출한 박사학위 논문 『Naming and Synchronization in a Decentralized Computer System』에서 찾아볼 수 있습니다. 이후 InterBase, Oracle, PostgreSQL, MySQL의 InnoDB 등 여러 데이터베이스가 다중 버전 방식을 채택했습니다.

<figure>
  <a href="/assets/images/database/mysql/innodb-mvcc-overview.png" target="_blank" rel="noopener">
    <picture><img src="/assets/images/database/mysql/innodb-mvcc-overview.png" width="1920" height="1080" alt="Memory의 ReadView, Data Tablespace의 최신 행(DB_TRX_ID=101, 챙이2), Undo Tablespace의 이전 버전(DB_TRX_ID=100, 챙이)이 DB_ROLL_PTR로 연결되어 조회되는 InnoDB MVCC 흐름도"></picture>
  </a>
  <figcaption>InnoDB MVCC에서 ReadView 기준으로 최신 행의 <code>DB_TRX_ID</code>를 확인하고, 보이지 않는 버전이면 <code>DB_ROLL_PTR</code>을 따라 Undo 로그에서 이전 버전을 복원하는 흐름</figcaption>
</figure>

## 그림 속 세 요소

- **Memory**에는 어떤 행 버전이 보이는지 판단하는 기준인 `ReadView`가 있습니다. 이 기준을 만들 때 행을 복사할 필요는 없습니다.
- **Data Tablespace**의 클러스터형 인덱스에는 최신 행이 있습니다. 행의 `DB_TRX_ID`는 그 행을 마지막으로 삽입하거나 수정한 트랜잭션의 ID입니다. `DB_ROLL_PTR`은 이전 버전을 복원하는 데 필요한 Undo 로그 레코드를 가리킵니다.
- **Undo Tablespace**의 Undo 로그는 트랜잭션의 변경을 취소하거나, 일관된 읽기에 필요한 이전 행 버전을 복원할 때 쓰입니다.

[MySQL 8.4 InnoDB 다중 버전 관리](https://dev.mysql.com/doc/refman/8.4/en/innodb-multi-versioning.html){: target="_blank" rel="noopener" }

## 그림의 1→2→3→4를 따라 읽기

다른 트랜잭션이 같은 행의 이름을 ‘챙이’에서 ‘챙이2’로 수정했습니다. 트랜잭션 B가 이 행을 읽으면 어떤 값이 반환될까요?

1. 트랜잭션 B가 `SELECT`에 사용할 `ReadView`를 만듭니다.
2. InnoDB가 최신 행인 ‘챙이2’의 `DB_TRX_ID` 101이 `ReadView`에서 보이는지 확인합니다. ==최신 행이 보이면 이 단계에서 값을 바로 반환합니다.==
3. 그림에서는 101이 보이지 않으므로, InnoDB가 `DB_ROLL_PTR`을 따라 Undo 로그를 찾아 이전 행을 복원합니다.
4. 복원한 행의 `DB_TRX_ID` 100은 `ReadView`에서 보이므로 ‘챙이’를 반환합니다.

그림의 100과 101은 이 예시에서 보이는 버전과 보이지 않는 버전을 나타냅니다. 실제 `ReadView`는 뷰를 만들 때 진행 중이던 트랜잭션도 고려합니다.

`READ COMMITTED`는 일관된 읽기마다 새 `ReadView`를 만듭니다. `REPEATABLE READ`는 보통 첫 일관된 읽기에서 만든 `ReadView`를 트랜잭션 안에서 재사용합니다. [MySQL 8.4 일관된 비잠금 읽기](https://dev.mysql.com/doc/refman/8.4/en/innodb-consistent-read.html){: target="_blank" rel="noopener" }

## Undo 로그는 언제 정리되나요?

삽입 Undo 로그는 변경을 취소할 때만 필요하므로 삽입한 트랜잭션이 커밋하면 바로 폐기할 수 있습니다. 갱신 Undo 로그는 일관된 읽기에도 쓰이므로, 그 로그로 복원할 이전 버전이 필요한 `ReadView`가 모두 끝나야 정리할 수 있습니다. 퍼지(purge)는 필요 없어진 갱신 Undo 로그와 삭제 표시된 행을 백그라운드에서 정리하는 작업입니다. [MySQL 8.4 퍼지](https://dev.mysql.com/doc/refman/8.4/en/innodb-purge-configuration.html){: target="_blank" rel="noopener" }

==읽기 전용 트랜잭션도 오래된 ReadView를 유지하면 다른 트랜잭션이 남긴 갱신 Undo 로그의 정리가 늦어져 로그가 쌓일 수 있습니다.== 필요한 읽기를 마쳤다면 트랜잭션을 종료합니다.
