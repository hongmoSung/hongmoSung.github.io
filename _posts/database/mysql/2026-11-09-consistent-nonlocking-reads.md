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

[일관된 읽기(consistent read)](https://dev.mysql.com/doc/refman/8.4/en/glossary.html#glos_consistent_read){: target="_blank" rel="noopener" }는 `InnoDB`가 다중 버전 동시성 제어(MVCC)를 사용해 스냅샷에서 볼 수 있는 데이터 버전을 읽는다는 뜻입니다. 같은 트랜잭션에서 직접 변경한 내용은 커밋 전에도 볼 수 있습니다.

비잠금 읽기는 일반 [`SELECT`](https://dev.mysql.com/doc/refman/8.4/en/select.html){: target="_blank" rel="noopener" }가 조회하는 행에 락을 걸지 않는다는 뜻입니다. 다른 트랜잭션이 그 행을 잠그고 있어도 락이 풀릴 때까지 기다리지 않고 스냅샷에서 볼 수 있는 버전을 읽습니다.

## 격리 수준과 스냅샷의 기준 시점

트랜잭션의 [격리 수준](https://dev.mysql.com/doc/refman/8.4/en/glossary.html#glos_isolation_level){: target="_blank" rel="noopener" }이 기본값인 [`REPEATABLE READ`](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html#isolevel_repeatable-read){: target="_blank" rel="noopener" }라면, 같은 트랜잭션 안의 모든 일관된 읽기는 해당 트랜잭션에서 ==처음 일관된 읽기를 수행할 때 설정된 스냅샷을 읽습니다.==
현재 트랜잭션을 커밋한 뒤 새 쿼리를 실행하면 더 새로운 스냅샷을 얻을 수 있습니다.

[`READ COMMITTED`](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html#isolevel_read-committed){: target="_blank" rel="noopener" } 격리 수준에서는 트랜잭션 안에서 ==일관된 읽기를 수행할 때마다 각각 새로운 스냅샷을 설정하고 읽습니다.==

일관된 읽기는 `InnoDB`가 `READ COMMITTED`와 `REPEATABLE READ` 격리 수준에서 일반 [`SELECT`](https://dev.mysql.com/doc/refman/8.4/en/select.html){: target="_blank" rel="noopener" } 문을 처리하는 기본 방식입니다.
==일관된 읽기는 읽는 행에 S/X 락을 설정하지 않으므로==, 다른 세션은 일관된 읽기가 수행되는 동안에도 해당 테이블의 데이터를 수정할 수 있습니다. 메타데이터 잠금은 별개이며, 아래 DDL 절에서 설명합니다.

기본 격리 수준인 `REPEATABLE READ`를 사용한다고 가정해 보겠습니다.

일관된 읽기, 즉 일반적인 `SELECT` 문을 처음 실행하면 `InnoDB`는 트랜잭션에 기준 시점을 부여하고, 쿼리는 그 시점을 기준으로 데이터베이스를 봅니다.
기준 시점이 부여된 후 다른 트랜잭션이 행을 삭제하고 커밋하더라도, 현재 트랜잭션에서는 그 행이 삭제된 것으로 보이지 않습니다. 삽입과 수정도 마찬가지로 처리됩니다.

## 공통 실습 환경

아래 예제는 **MySQL 8.4, InnoDB, `REPEATABLE READ`**를 기준으로 합니다. 서로 다른 연결 A와 B에서 같은 실습용 스키마를 사용합니다. 먼저 A에서 다음 스키마와 테이블을 한 번 생성합니다.

```sql
CREATE DATABASE IF NOT EXISTS consistent_read_lab;
USE consistent_read_lab;

CREATE TABLE t1 (
    c1 VARCHAR(20) NOT NULL,
    c2 VARCHAR(20) NOT NULL
) ENGINE=InnoDB;

CREATE TABLE t (
    i INT PRIMARY KEY,
    j INT NOT NULL
) ENGINE=InnoDB;
```

A와 B 각각에서 다음 설정을 실행합니다.

```sql
USE consistent_read_lab;
ROLLBACK;
SET SESSION autocommit = 1;
SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ;

SELECT VERSION(), CONNECTION_ID(), @@session.transaction_isolation;
```

각 예제는 독립적으로 실행합니다. 다음 예제의 준비 SQL을 실행하기 전에 A와 B의 트랜잭션을 모두 `COMMIT` 또는 `ROLLBACK`으로 종료합니다. `TRUNCATE TABLE`은 실습 데이터를 지우며 암묵적으로 커밋되므로 트랜잭션 밖에서 실행합니다.

SQL의 결과와 시간 순서는 설명용 예시이며, 실제 MySQL 서버에서 실행한 측정 로그는 아닙니다.

## 스냅샷과 DML의 차이

**참고**

데이터베이스 상태의 스냅샷은 트랜잭션 안의 일반 `SELECT` 문에 적용되며, [DML](https://dev.mysql.com/doc/refman/8.4/en/glossary.html#glos_dml){: target="_blank" rel="noopener" } 문에도 반드시 적용되는 것은 아닙니다.
어떤 트랜잭션에서 행을 삽입하거나 수정한 뒤 커밋하면, 동시에 실행 중인 다른 `REPEATABLE READ` 트랜잭션의 [`DELETE`](https://dev.mysql.com/doc/refman/8.4/en/delete.html){: target="_blank" rel="noopener" }나 [`UPDATE`](https://dev.mysql.com/doc/refman/8.4/en/update.html){: target="_blank" rel="noopener" }는 ==방금 커밋된 행에 영향을 줄 수 있습니다.==

해당 세션에서 그 행을 조회할 수 없더라도 그렇습니다. 트랜잭션이 다른 트랜잭션에서 커밋한 행을 수정하거나 삭제하면, 그 변경 사항은 현재 트랜잭션에서도 보이게 됩니다.
예를 들어 다음과 같은 상황이 발생할 수 있습니다.

아래 SQL은 세션 A의 동작을 요약한 것입니다. **DELETE 예제와 UPDATE 예제는 각각 별도의 트랜잭션에서 실행**합니다. 각 예제에서 A의 첫 `SELECT`가 0을 반환한 후, B가 조건에 맞는 행을 삽입하고 커밋한 다음 A가 DML을 실행하는 순서입니다.

```sql
SELECT COUNT(c1) FROM t1 WHERE c1 = 'xyz';
-- 0을 반환합니다. 조건에 맞는 행이 없습니다.
DELETE FROM t1 WHERE c1 = 'xyz';
-- 다른 트랜잭션이 최근 커밋한 여러 행을 삭제합니다.

SELECT COUNT(c2) FROM t1 WHERE c2 = 'abc';
-- 0을 반환합니다. 조건에 맞는 행이 없습니다.
UPDATE t1 SET c2 = 'cba' WHERE c2 = 'abc';
-- 10개 행에 영향을 줍니다. 다른 트랜잭션이 방금 'abc' 값을 가진 10개 행을 커밋했습니다.
SELECT COUNT(c2) FROM t1 WHERE c2 = 'cba';
-- 10을 반환합니다. 현재 트랜잭션은 자신이 방금 수정한 행을 볼 수 있습니다.
```

두 예제 모두 A에서 아래 준비 SQL을 실행하고, 각 예제의 첫 `SELECT`까지 실행합니다.

```sql
TRUNCATE TABLE t1;
START TRANSACTION;
```

DELETE 예제에서는 A의 첫 `SELECT` 후 **B**에서 다음을 실행합니다. 이후 A에서 `DELETE`를 실행하고 `COMMIT`합니다.

```sql
START TRANSACTION;
INSERT INTO t1 (c1, c2) VALUES ('xyz', 'other'), ('xyz', 'other');
COMMIT;
```

UPDATE 예제에서는 테이블을 다시 비우고 A의 첫 `SELECT`까지 실행한 뒤, **B**에서 다음을 실행합니다. 이후 A에서 `UPDATE`와 마지막 `SELECT`를 실행하고 `COMMIT`합니다.

```sql
START TRANSACTION;
INSERT INTO t1 (c1, c2) VALUES
    ('other', 'abc'), ('other', 'abc'),
    ('other', 'abc'), ('other', 'abc'),
    ('other', 'abc'), ('other', 'abc'),
    ('other', 'abc'), ('other', 'abc'),
    ('other', 'abc'), ('other', 'abc');
COMMIT;
```

## 새 스냅샷을 얻는 시점

트랜잭션을 커밋한 뒤 다시 `SELECT`를 실행하거나, 새 트랜잭션을 [`START TRANSACTION WITH CONSISTENT SNAPSHOT`](https://dev.mysql.com/doc/refman/8.4/en/commit.html){: target="_blank" rel="noopener" }으로 시작하면 기준 시점을 앞으로 옮길 수 있습니다. `WITH CONSISTENT SNAPSHOT`은 `REPEATABLE READ`에서 트랜잭션 시작과 함께 스냅샷을 만듭니다. ==진행 중인 트랜잭션의 스냅샷만 갱신하는 명령은 아니므로==, 기존 트랜잭션은 먼저 종료합니다.

이를 다중 버전 동시성 제어(multi-versioned concurrency control)라고 합니다.

다음 예제에서 세션 A는 세션 B가 삽입을 커밋하고 세션 A도 커밋한 뒤에야 B가 삽입한 행을 볼 수 있습니다. 이때 A의 기준 시점은 B의 커밋 이후로 옮겨집니다.

양쪽의 이전 트랜잭션을 종료한 뒤, A에서 `TRUNCATE TABLE t;`을 실행해 빈 테이블을 준비합니다. 아래 표를 **위에서 아래로** 따라가며, 표시된 세션에서 SQL을 실행합니다.

| 실행 세션 | SQL | 결과와 의미 |
| --- | --- | --- |
| A와 B 각각 | `SET autocommit = 0;` | 자동 커밋을 끕니다. |
| **A** | `SELECT * FROM t;` | **빈 결과**. A의 첫 스냅샷이 만들어집니다. |
| **B** | `INSERT INTO t VALUES (1, 2);` | B가 행을 삽입합니다. 아직 커밋하지 않았습니다. |
| **A** | `SELECT * FROM t;` | **빈 결과**. B의 미커밋 행은 보이지 않습니다. |
| **B** | `COMMIT;` | B의 삽입이 커밋됩니다. |
| **A** | `SELECT * FROM t;` | **여전히 빈 결과**. A는 기존 스냅샷을 읽습니다. |
| **A** | `COMMIT;` | A의 기존 트랜잭션이 종료됩니다. |
| **A** | `SELECT * FROM t;` | **행 반환: `i = 1`, `j = 2`**. 새 트랜잭션의 첫 조회에서 새 스냅샷을 만듭니다. |

> **==B의 커밋만으로 A의 스냅샷이 바뀌지는 않습니다.==** A도 트랜잭션을 끝내고 다시 조회해야 B가 삽입한 행을 볼 수 있습니다.

실습을 마치면 A와 B 각각에서 `COMMIT;`과 `SET autocommit = 1;`을 실행해 트랜잭션과 설정을 정리합니다.

## 최신 상태 조회와 잠금 읽기

데이터베이스의 더 최근 커밋 상태를 보고 싶다면 `READ COMMITTED` 격리 수준을 사용하거나, [잠금 읽기(locking read)](https://dev.mysql.com/doc/refman/8.4/en/glossary.html#glos_locking_read){: target="_blank" rel="noopener" }로 최신 행에 접근할 수 있습니다.

```sql
START TRANSACTION;
SELECT * FROM t FOR SHARE;
COMMIT;
```

`READ COMMITTED` 격리 수준에서는 트랜잭션 안에서 일관된 읽기를 수행할 때마다 새로운 스냅샷을 설정하고 읽습니다.
반면 `FOR SHARE`를 사용하면 잠금 읽기가 수행됩니다. 읽으려는 행이 다른 트랜잭션에서 변경되어 아직 커밋되지 않았다면, ==그 트랜잭션이 끝날 때까지 대기한 뒤 최신 값을 읽습니다.== 충돌하는 락이 없다면 바로 진행합니다. [17.7.2.4절 「잠금 읽기」](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html){: target="_blank" rel="noopener" }를 참고하세요.

## DDL과 일관된 읽기의 한계

일관된 읽기는 특정 DDL 문에 걸쳐서는 동작하지 않습니다.

- [`DROP TABLE`](https://dev.mysql.com/doc/refman/8.4/en/drop-table.html){: target="_blank" rel="noopener" }에 걸쳐서는 일관된 읽기가 동작하지 않습니다. MySQL은 삭제된 테이블을 사용할 수 없으며, `InnoDB`가 그 테이블을 제거하기 때문입니다.
- 원본 테이블의 임시 복사본을 만들고, 복사본이 완성되면 원본 테이블을 삭제하는 방식의 [`ALTER TABLE`](https://dev.mysql.com/doc/refman/8.4/en/alter-table.html){: target="_blank" rel="noopener" } 작업에 걸쳐서도 일관된 읽기가 동작하지 않습니다.
    - 트랜잭션 안에서 일관된 읽기를 다시 실행하면 새 테이블의 행은 보이지 않습니다. 트랜잭션의 스냅샷을 만들 당시에는 그 행들이 존재하지 않았기 때문입니다.
    - 이 경우 트랜잭션은 [`ER_TABLE_DEF_CHANGED`](https://dev.mysql.com/doc/mysql-errors/8.4/en/server-error-reference.html#error_er_table_def_changed){: target="_blank" rel="noopener" } 오류를 반환합니다. 오류 메시지는 “Table definition has changed, please retry transaction”(테이블 정의가 변경되었습니다. 트랜잭션을 다시 시도하세요)입니다.

다만 ==이미 트랜잭션에서 접근한 테이블은 메타데이터 잠금(MDL)으로 보호됩니다.== 다른 세션의 `DROP TABLE`이나 테이블 정의를 바꾸는 DDL은 해당 트랜잭션이 종료될 때까지 기다릴 수 있습니다. 비잠금 읽기라는 표현이 DDL과도 아무 잠금 없이 공존한다는 뜻은 아닙니다. [Metadata Locking](https://dev.mysql.com/doc/refman/8.4/en/metadata-locking.html){: target="_blank" rel="noopener" }을 참고하세요.

## 다른 문장 안에 포함된 SELECT

`FOR UPDATE`나 `FOR SHARE`를 지정하지 않은 [`INSERT INTO ... SELECT`](https://dev.mysql.com/doc/refman/8.4/en/insert.html){: target="_blank" rel="noopener" }, [`UPDATE ... (SELECT)`](https://dev.mysql.com/doc/refman/8.4/en/update.html){: target="_blank" rel="noopener" }, [`CREATE TABLE ... SELECT`](https://dev.mysql.com/doc/refman/8.4/en/create-table.html){: target="_blank" rel="noopener" } 같은 구문의 `SELECT`에서는 읽기 방식이 달라집니다.

- 기본적으로 `InnoDB`는 이러한 문장에 더 강한 잠금을 사용하며, `SELECT` 부분은 `READ COMMITTED`처럼 동작합니다. 즉, 일반 `REPEATABLE READ` 조회의 ==기존 스냅샷을 계속 재사용하는 것으로 해석해서는 안 됩니다.== 예를 들어 `INSERT INTO ... SELECT`는 `REPEATABLE READ`에서 원본 테이블에 공유 넥스트 키 락을 설정할 수 있습니다.
- 이러한 경우에 조회 대상 테이블에서 비잠금 읽기를 수행하려면 트랜잭션의 격리 수준을 [`READ UNCOMMITTED`](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html#isolevel_read-uncommitted){: target="_blank" rel="noopener" } 또는 [`READ COMMITTED`](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html#isolevel_read-committed){: target="_blank" rel="noopener" }로 설정합니다. `READ UNCOMMITTED`에서는 커밋되지 않은 데이터도 읽을 수 있다는 차이가 있습니다. ==조회 대상의 비잠금 읽기와 별개로, 삽입·갱신 대상에는 필요한 락이 설정됩니다.==

구문별 잠금 동작은 [Locks Set by Different SQL Statements in InnoDB](https://dev.mysql.com/doc/refman/8.4/en/innodb-locks-set.html){: target="_blank" rel="noopener" }를 참고하세요.

참고: MySQL 8.4 공식 문서 [Consistent Nonlocking Reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-consistent-read.html){: target="_blank" rel="noopener" }.
