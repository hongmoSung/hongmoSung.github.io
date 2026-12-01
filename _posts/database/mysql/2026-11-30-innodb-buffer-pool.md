---
title: "MySQL InnoDB Buffer Pool과 페이지"
date: 2026-11-30
categories:
  - database
  - mysql
tags: ["MySQL", "InnoDB", "Buffer Pool", "성능"]
toc: true
toc_sticky: true
excerpt: "InnoDB가 페이지를 버퍼 풀에 보관하는 이유와, 같은 실행 계획으로 조회해도 파일을 읽는 횟수가 달라지는 이유를 살펴본다."
---

## 버퍼 풀은 왜 필요할까?

같은 데이터를 조회할 때마다 파일에서 읽으면 그만큼 시간이 걸린다. InnoDB는 읽어 온 데이터와 인덱스 페이지를 **버퍼 풀**에 보관해 다음 조회 때 메모리에서 바로 읽을 수 있게 한다. 데이터베이스 전체가 메모리에 들어가지 않아도 자주 쓰는 페이지를 재사용하면 파일을 읽는 횟수를 줄일 수 있다. [MySQL InnoDB 디스크 I/O](https://dev.mysql.com/doc/refman/8.4/en/innodb-disk-management.html){: target="_blank" rel="noopener" }

쓰기에서도 같은 페이지를 메모리에서 여러 번 수정한 뒤 파일에 한 번에 반영할 수 있다. InnoDB는 변경 기록을 **redo 로그**에 순서대로 남기고, 데이터 페이지는 나중에 저장한다. 데이터 파일에 반영되기 전에 서버가 꺼져도 로그에 남은 변경을 복구할 수 있다. [MySQL 개발팀의 WAL 설명](https://dev.mysql.com/blog-archive/innodb-clone-and-page-tracking/){: target="_blank" rel="noopener" }

## 페이지와 Buffer Pool

**페이지**는 InnoDB가 테이블 데이터와 인덱스를 저장하고 읽는 단위다. 기본 크기는 16KiB이고, 한 페이지에는 여러 행이나 인덱스 항목이 들어갈 수 있다. [MySQL InnoDB 인덱스의 물리 구조](https://dev.mysql.com/doc/refman/8.4/en/innodb-physical-structure.html){: target="_blank" rel="noopener" }

**버퍼 풀(Buffer Pool)**은 읽어 온 페이지를 메모리에 보관하는 곳이다. 필요한 페이지가 이미 있으면 바로 사용하고, 없으면 데이터 파일에서 읽어 버퍼 풀에 올린다. 예를 들어 ID 42번과 43번 행이 같은 페이지에 있다면, 42번을 조회할 때 읽어 온 페이지를 43번 조회에도 쓸 수 있다. [MySQL InnoDB Buffer Pool](https://dev.mysql.com/doc/refman/8.4/en/innodb-buffer-pool.html){: target="_blank" rel="noopener" }

아래 그림에서 왼쪽 위의 **Buffer Pool**은 페이지를 보관하는 메모리 영역이고, 오른쪽 위의 `t1.ibd`와 `t2.ibd`는 테이블 파일의 예다. `t1`에 필요한 페이지가 왼쪽에 없으면 오른쪽의 `t1.ibd`에서 읽어 온다.

<figure>
  <a href="/assets/images/database/mysql/innodb-architecture.png" target="_blank" rel="noopener">
    <picture><img src="/assets/images/database/mysql/innodb-architecture.png" width="856" height="667" alt="왼쪽에 메모리의 Buffer Pool, 오른쪽에 디스크의 t1.ibd와 t2.ibd 테이블 파일이 표시된 InnoDB 구조도"></picture>
  </a>
  <figcaption>InnoDB 메모리와 디스크 구조. <a href="https://dev.mysql.com/doc/refman/8.4/en/innodb-architecture.html" target="_blank" rel="noopener">MySQL 8.4 공식 매뉴얼의 그림 17.1 InnoDB Architecture</a></figcaption>
</figure>

`UPDATE`를 실행하면 InnoDB는 버퍼 풀의 페이지를 먼저 수정한다. 이렇게 수정됐지만 아직 데이터 파일에 반영되지 않은 페이지를 **더티 페이지**라고 한다. InnoDB는 이 페이지를 나중에 파일에 쓰고, 그전에 서버가 비정상 종료되면 재시작할 때 디스크에 남은 redo 로그를 읽어 변경을 다시 적용한다. [MySQL 버퍼 풀 쓰기](https://dev.mysql.com/doc/refman/8.4/en/innodb-buffer-pool-flushing.html){: target="_blank" rel="noopener" } · [MySQL redo 로그](https://dev.mysql.com/doc/refman/8.4/en/innodb-redo-log.html){: target="_blank" rel="noopener" } · [참고 글](https://westlife0615.tistory.com/17){: target="_blank" rel="noopener" }

조회가 끝나도 페이지는 버퍼 풀에 남아 다음 조회에 쓰일 수 있다. 새 페이지를 넣을 공간이 필요하면 InnoDB는 최근에 덜 쓰인 페이지를 골라 내보낸다.

## 지표로 확인하기

먼저 페이지 한 장의 크기와 버퍼 풀에 할당된 메모리를 확인한다. 두 값은 바이트 단위로 나온다.

```sql
SELECT @@innodb_page_size, @@innodb_buffer_pool_size;
```

실행 결과는 페이지 **16,384바이트(16KiB)**, 버퍼 풀 **805,306,368바이트(768MiB)**였다. 이어서 페이지 읽기 요청 중 버퍼 풀에 필요한 페이지가 없었던 횟수를 확인한다.

```sql
SHOW GLOBAL STATUS
WHERE Variable_name IN ('Innodb_buffer_pool_read_requests', 'Innodb_buffer_pool_reads');
```

| 지표 | 실행 결과 | 의미 |
| --- | ---: | --- |
| `Innodb_buffer_pool_read_requests` | 130,773 | 페이지 읽기 요청 전체 |
| `Innodb_buffer_pool_reads` | 1,143 | 필요한 페이지가 버퍼 풀에 없어 파일 읽기가 필요했던 횟수 |

읽기 요청 **1,000번당 약 9번**은 버퍼 풀에서 페이지를 찾지 못했다. 나머지는 버퍼 풀에서 처리했으므로 적중률은 약 **99.13%**다. 이 값은 서버 전체의 누적값이고, 쿼리 하나가 여러 페이지를 읽을 수 있다. [MySQL 서버 상태 변수](https://dev.mysql.com/doc/refman/8.4/en/server-status-variables.html){: target="_blank" rel="noopener" }

느려진 구간을 보고 싶다면 구간 전후에 같은 명령을 실행해 두 값의 증가량을 비교한다. 예를 들어 `Innodb_buffer_pool_reads`가 1,143에서 1,163으로 늘었다면 그 사이에 서버 전체에서 버퍼 풀 미스가 20번 발생한 것이다. 파일 읽기는 설정에 따라 운영체제 캐시에서 처리될 수도 있으니, 같은 시간대의 쿼리 지연과 스토리지 읽기 지연도 함께 본다. [MySQL InnoDB I/O 설정](https://dev.mysql.com/doc/refman/8.4/en/innodb-parameters.html#sysvar_innodb_flush_method){: target="_blank" rel="noopener" }

같은 실행 계획인지 확인하는 방법은 [MySQL EXPLAIN과 EXPLAIN ANALYZE]({% post_url /database/mysql/2026-12-01-mysql-explain %}){: target="_blank" rel="noopener" }에 이어진다.
