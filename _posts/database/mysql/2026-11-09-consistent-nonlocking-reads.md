---
title: "Consistent Nonlocking Reads"
date: 2026-11-09
categories:
  - database
  - mysql
tags: ["쉬운코드", "MVCC"]
toc: true
toc_sticky: true
excerpt: "MySQL 8.4의 일관된 비잠금 읽기와 스냅샷 기준 시점, 자신의 변경 사항, DML·잠금 읽기·DDL에서의 차이를 정리한다."
---

## 일관된 비잠금 읽기란?

[일관된 읽기(consistent read)](https://dev.mysql.com/doc/refman/8.4/en/glossary.html#glos_consistent_read){: target="_blank" rel="noopener" }는 `InnoDB`가 다중 버전 동시성 제어(MVCC)를 사용해 한 번의 조회에서 모든 행을 같은 스냅샷 기준으로 읽는 방식입니다. 조회 도중 다른 트랜잭션이 커밋해도, 각 행에서 볼 수 있는 버전은 스냅샷을 만들 때 정해진 기준에 따라 선택합니다.

비잠금 읽기는 일반 [`SELECT`](https://dev.mysql.com/doc/refman/8.4/en/select.html){: target="_blank" rel="noopener" }가 조회하는 행에 락을 걸지 않는다는 뜻입니다. 다른 트랜잭션이 그 행을 잠그고 있어도 락이 풀릴 때까지 기다리지 않고 스냅샷에서 볼 수 있는 버전을 읽습니다.

즉, **일관된 비잠금 읽기**는 `InnoDB`가 조회 대상 행에 락을 걸거나 다른 트랜잭션의 행 락이 풀리기를 기다리지 않고, MVCC 스냅샷을 기준으로 현재 트랜잭션에 보이는 행 버전을 읽는 방식입니다. 

## 이걸 왜 알아야 할까?

InnoDB의 일반 `SELECT`는 다른 트랜잭션의 행 락이 풀리기를 기다리지 않고 스냅샷을 읽습니다. 덕분에 같은 행을 읽고 수정하는 작업이 동시에 진행될 수 있습니다. 스냅샷의 기준 시점을 알면 다음과 같은 상황을 설명할 수 있습니다. [MySQL 8.4 일관된 비잠금 읽기](https://dev.mysql.com/doc/refman/8.4/en/innodb-consistent-read.html){: target="_blank" rel="noopener" }

- **다른 트랜잭션의 커밋이 바로 보이지 않을 수 있습니다.** 기본 격리 수준인 `REPEATABLE READ`에서는 보통 첫 일반 `SELECT`에서 만든 스냅샷을 같은 트랜잭션의 이후 조회에서도 사용합니다. 다른 요청이 데이터를 수정하고 커밋해도 다시 조회하면 이전 값이 나올 수 있습니다. [MySQL 8.4 트랜잭션 격리 수준](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html){: target="_blank" rel="noopener" }
- **조회 결과와 실제 수정 대상이 다를 수 있습니다.** `UPDATE`와 `DELETE`는 앞선 일반 `SELECT`의 스냅샷과 별개로 대상을 판단합니다. 예를 들어 조회할 때 주문이 `PENDING`이었어도 이미 결제됐을 수 있으므로, 취소 쿼리의 `WHERE`에 `status = 'PENDING'`을 넣고 변경된 행 수를 확인합니다. 읽은 행을 후속 작업이 끝날 때까지 보호해야 한다면 `FOR UPDATE`를 사용할 수 있습니다. [일관된 비잠금 읽기](https://dev.mysql.com/doc/refman/8.4/en/innodb-consistent-read.html){: target="_blank" rel="noopener" }, [잠금 읽기](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html){: target="_blank" rel="noopener" }
- **조회만 한 트랜잭션도 운영에 영향을 줄 수 있습니다.** `REPEATABLE READ`의 스냅샷이 오래 유지되면 해당 스냅샷에 필요한 이전 행 버전을 Undo 로그에서 정리하는 시점이 늦어질 수 있습니다. 조회한 테이블의 메타데이터 잠금(MDL)도 트랜잭션이 끝날 때까지 유지되므로, 다른 세션의 `ALTER TABLE`이 대기할 수 있습니다. [Purge 설정](https://dev.mysql.com/doc/refman/8.4/en/innodb-purge-configuration.html){: target="_blank" rel="noopener" }, [메타데이터 잠금](https://dev.mysql.com/doc/refman/8.4/en/metadata-locking.html){: target="_blank" rel="noopener" }

## 스냅샷은 언제 만들어지고 언제 바뀔까?

`REPEATABLE READ`에서는 보통 트랜잭션의 첫 일반 `SELECT`가 스냅샷을 만들고, 이후 일반 `SELECT`도 그 스냅샷을 재사용합니다. `READ COMMITTED`에서는 같은 트랜잭션 안에서도 일반 `SELECT`마다 새 스냅샷을 만들므로, 다음 조회에서 그사이에 커밋된 변경을 볼 수 있습니다. [일관된 비잠금 읽기](https://dev.mysql.com/doc/refman/8.4/en/innodb-consistent-read.html){: target="_blank" rel="noopener" }

아래 표는 MySQL 8.4 InnoDB에서 세션 A와 B가 각각 `REPEATABLE READ` 트랜잭션을 시작하고, 빈 테이블 `t(i, j)`에 접근할 때의 예상 결과입니다.

| 세션 | SQL | 예상 결과 |
| --- | --- | --- |
| A | `SELECT * FROM t;` | 빈 결과. A의 첫 스냅샷이 만들어집니다. |
| B | `INSERT INTO t (i, j) VALUES (1, 2);` | 행 1건을 삽입합니다. |
| B | `COMMIT;` | B의 삽입을 커밋합니다. |
| A | `SELECT * FROM t;` | 여전히 빈 결과. A는 기존 스냅샷을 읽습니다. |
| A | `COMMIT;` | A의 트랜잭션을 끝냅니다. |
| A | `SELECT * FROM t;` | 새 스냅샷에서 `i = 1`, `j = 2`인 행을 읽습니다. |

`REPEATABLE READ`에서 `START TRANSACTION WITH CONSISTENT SNAPSHOT`을 사용하면 트랜잭션을 시작하는 즉시 스냅샷을 만듭니다. [트랜잭션 시작 옵션](https://dev.mysql.com/doc/refman/8.4/en/commit.html){: target="_blank" rel="noopener" }

## 일반 SELECT와 UPDATE·DELETE의 차이

`UPDATE`와 `DELETE`는 앞선 일반 `SELECT`의 스냅샷에서 보이지 않던 행도 조건에 맞으면 수정하거나 삭제할 수 있습니다. 같은 트랜잭션의 일반 `SELECT`는 자신이 수정한 행을 커밋 전에도 읽을 수 있습니다. [일관된 비잠금 읽기](https://dev.mysql.com/doc/refman/8.4/en/innodb-consistent-read.html){: target="_blank" rel="noopener" }

아래 표는 MySQL 8.4 InnoDB에서 세션 A와 B가 각각 `REPEATABLE READ` 트랜잭션을 시작하고, 빈 테이블 `t1(c1, c2)`에 접근할 때의 예상 결과입니다.

| 세션 | SQL | 예상 결과 |
| --- | --- | --- |
| A | `SELECT COUNT(*) FROM t1 WHERE c2 = 'abc';` | 0건 |
| B | `INSERT INTO t1 (c1, c2) VALUES ('other', 'abc');` 후 `COMMIT;` | 삽입한 행 1건을 커밋합니다. |
| A | `UPDATE t1 SET c2 = 'cba' WHERE c2 = 'abc';` | B가 삽입한 행 1건을 수정합니다. |
| A | `SELECT COUNT(*) FROM t1 WHERE c2 = 'cba';` | 자신이 수정한 행 1건을 확인합니다. |

대기 중인 주문만 취소할 수 있다면, 취소 `UPDATE`에 `WHERE id = ? AND status = 'PENDING'`을 넣고 변경된 행 수가 1인지 확인합니다. 주문을 먼저 읽고 그 결과에 따라 수정해야 한다면, 같은 트랜잭션에서 `SELECT ... FOR UPDATE`로 읽어 트랜잭션이 끝날 때까지 다른 트랜잭션의 수정을 막을 수 있습니다. [잠금 읽기](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html){: target="_blank" rel="noopener" }

## 오래 열린 조회 트랜잭션이 운영에 미치는 영향

`REPEATABLE READ`에서 조회 트랜잭션이 스냅샷을 오래 유지하면, InnoDB는 그 스냅샷에 필요한 이전 행 버전을 Undo 로그에 보관해야 합니다. 그동안 다른 트랜잭션의 수정과 삭제가 계속되면 이전 행 버전의 정리(Purge)가 늦어져 Undo 로그가 쌓일 수 있습니다. [Purge 설정](https://dev.mysql.com/doc/refman/8.4/en/innodb-purge-configuration.html){: target="_blank" rel="noopener" }

일반 `SELECT`로 접근한 테이블의 메타데이터 잠금(MDL)은 트랜잭션이 끝날 때까지 유지됩니다. 그사이에 다른 세션이 같은 테이블에 `ALTER TABLE`이나 `DROP TABLE`을 실행하면 필요한 메타데이터 잠금을 얻을 때까지 대기할 수 있습니다. [메타데이터 잠금](https://dev.mysql.com/doc/refman/8.4/en/metadata-locking.html){: target="_blank" rel="noopener" }

스냅샷을 만든 뒤 복사 방식의 `ALTER TABLE`로 교체된 테이블을 그 스냅샷으로 읽으면 `ER_TABLE_DEF_CHANGED` 오류가 발생할 수 있습니다. [DDL과 일관된 읽기](https://dev.mysql.com/doc/refman/8.4/en/innodb-consistent-read.html){: target="_blank" rel="noopener" }
