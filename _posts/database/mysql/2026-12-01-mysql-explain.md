---
title: "MySQL EXPLAIN과 EXPLAIN ANALYZE"
date: 2026-12-01
categories:
  - database
  - mysql
tags: ["MySQL", "Optimizer", "실행 계획", "datagrip"]
toc: true
toc_sticky: true
excerpt: "느린 쿼리를 분석할 때 EXPLAIN으로 실행 계획을 읽고, EXPLAIN ANALYZE로 단계별 실제 행 수·시간·반복 횟수를 확인하는 방법을 살펴본다."
---

## 왜 필요할까?

조회 조건에 맞춰 쿼리를 작성하고 인덱스를 추가했다고 하자. MySQL은 내가 예상한 인덱스를 골랐을까? 의도한 대로 동작했는지 판단하려면 MySQL의 실행 계획과 실제 동작을 함께 살펴봐야 한다.

## 두 명령은 각각 뭘 보여줄까?

`EXPLAIN`은 MySQL이 고른 실행 계획을 보여주고 `EXPLAIN ANALYZE`는 쿼리를 실제로 실행하고, 각 단계에서 몇 행을 반환했고 얼마나 걸렸는지 보여준다.

### EXPLAIN으로 실행 계획 읽기
{: id="1-테이블-형식에서-읽을-항목" }

`EXPLAIN`은 옵티마이저가 고른 계획을 보여준다. 어떤 인덱스로 후보 행을 찾는지, 테이블을 어떤 순서로 읽는지, 별도 정렬이 필요한지 확인할 때 쓴다. 실행 계획을 만드는 과정에서 기본 키 상수 조회처럼 최적화에 필요한 행을 미리 읽을 수 있다. [MySQL EXPLAIN 문법](https://dev.mysql.com/doc/refman/8.4/en/explain.html){: target="_blank" rel="noopener" }

`FORMAT=TRADITIONAL`은 테이블별 접근 방식을 표로 보여준다. `FORMAT=TREE`는 인덱스 조회·필터·조인 같은 단계를 트리로 보여주며, 각 단계의 `rows`는 예상 **반환** 행 수다. `FORMAT=JSON`에서는 `used_key_parts`로 인덱스에서 어떤 컬럼을 검색에 사용했는지 확인할 수 있다. [MySQL EXPLAIN 출력 형식](https://dev.mysql.com/doc/refman/8.4/en/explain.html){: target="_blank" rel="noopener" }

| 항목 | 읽는 법 |
| --- | --- |
| `type` | 테이블 접근 방식. `ref`는 같은 인덱스 키에 해당하는 행을 찾아가고, `range`는 인덱스 범위를 읽고, `ALL`은 전체 테이블을 읽는다. |
| `possible_keys`, `key` | 사용 후보 인덱스와 실제 선택한 인덱스. |
| `rows` | 해당 테이블에서 검사할 것으로 예상하는 행 수. |
| `filtered` | 검사한 행 중 테이블 조건을 통과할 것으로 예상하는 비율(%). `rows = 54`, `filtered = 10.00`이면 예상 통과 행 수는 5.4행이다. |
| `Extra` | `Using where`는 행에 조건을 적용한다는 뜻이다. `Using index`는 필요한 컬럼을 인덱스만으로 얻는 커버링 접근이다. `Using filesort`는 별도의 정렬 단계가 있다는 뜻이며 메모리에서도 처리할 수 있다. |

각 접근 방식의 비용은 읽을 행 수와 조건에 따라 달라진다. 테이블 대부분이 필요한 경우 전체 스캔이 합리적일 수 있다. [MySQL EXPLAIN 출력](https://dev.mysql.com/doc/refman/8.4/en/explain-output.html){: target="_blank" rel="noopener" } · [MySQL ORDER BY 최적화](https://dev.mysql.com/doc/refman/8.4/en/order-by-optimization.html){: target="_blank" rel="noopener" }

### EXPLAIN ANALYZE로 실제 실행 확인하기

`EXPLAIN ANALYZE`는 쿼리를 실제로 실행하고, 각 단계의 예상치에 실측값을 붙여 `TREE` 형식으로 보여준다. 예상 행 수와 실제 행 수의 차이가 큰 단계, 반복이 많거나 오래 걸린 단계를 찾을 때 쓴다. MySQL 8.0.18에서 도입됐다. [MySQL 8.4 EXPLAIN ANALYZE](https://dev.mysql.com/doc/refman/8.4/en/explain.html#explain-analyze){: target="_blank" rel="noopener" } · [MySQL 8.0 EXPLAIN 문법](https://dev.mysql.com/doc/refman/8.0/en/explain.html){: target="_blank" rel="noopener" }

- **`actual time`**은 첫 행이 나올 때까지 걸린 시간과 해당 단계의 처리가 끝날 때까지 걸린 시간을 밀리초로 표시한다.
- **`rows`**는 해당 단계가 실제로 반환한 행 수다. **`loops`**는 해당 단계의 실행 횟수다. 여러 번 실행됐다면 실제 시간과 행 수는 회당 평균이다. [MySQL EXPLAIN ANALYZE 해설](https://dev.mysql.com/blog-archive/mysql-explain-analyze/){: target="_blank" rel="noopener" }

## 같은 쿼리에서 `EXPLAIN`과 `EXPLAIN ANALYZE`는 무엇이 다를까?

### 실행하기

사용자 42의 공개·미삭제 다이어리를 조회한다.

```sql
EXPLAIN FORMAT=TREE
SELECT id, class_name, lesson_date
FROM diary
WHERE user_id = 42 AND deleted_at IS NULL AND is_public = 1;

EXPLAIN ANALYZE FORMAT=TREE
SELECT id, class_name, lesson_date
FROM diary
WHERE user_id = 42 AND deleted_at IS NULL AND is_public = 1;
```

### 결과 읽기
{: id="3-같은-쿼리의-계획과-실행-비교" }

DataGrip에서 얻은 두 출력의 행 수를 비교했다. 트리는 아래쪽의 인덱스 조회부터 읽는다.

| 단계 | `EXPLAIN` 예상 행 수 | `EXPLAIN ANALYZE` 실제 행 수 |
| --- | ---: | ---: |
| 인덱스 조회로 찾은 `user_id = 42` 후보 | 2,190 | 2,190 |
| 공개·미삭제 조건을 모두 통과한 행 | 21.9 | 0 |

**`EXPLAIN` 결과**

```text
-> Limit: 501 row(s)  (cost=2192 rows=21.9) ← DataGrip 페이지 제한
    -> Filter: ((diary.is_public = 1) and (diary.deleted_at is null))  (cost=2192 rows=21.9)
        -> Index lookup on diary using idx_diary_user_lesson_date (user_id=42)  (cost=2192 rows=2190)
```

**`EXPLAIN ANALYZE` 결과**

```text
-> Filter: ((diary.is_public = 1) and (diary.deleted_at is null))  (cost=2192 rows=21.9) (actual time=1.83..1.83 rows=0 loops=1)
    -> Index lookup on diary using idx_diary_user_lesson_date (user_id=42)  (cost=2192 rows=2190) (actual time=0.174..1.75 rows=2190 loops=1)
```

`cost`와 함께 나오는 `rows`는 예상 행 수다. `EXPLAIN ANALYZE`가 추가한 `actual` 괄호의 `rows`가 실제 반환 행 수다. [MySQL EXPLAIN ANALYZE 해설](https://dev.mysql.com/blog-archive/mysql-explain-analyze/){: target="_blank" rel="noopener" }

`EXPLAIN`은 실행 계획을 세울 때 옵티마이저가 추정한 필터 통과 행 수를 `rows=21.9`로 표시했다. `EXPLAIN ANALYZE`는 그 계획을 실제로 실행하면서 각 단계가 반환한 행을 셌고, 필터 단계에서 `actual … rows=0`을 기록했다.

텍스트로 확인한 실행 계획은 DataGrip에서도 트리와 다이어그램으로 살펴볼 수 있다.

### DataGrip에서 실행 계획을 시각적으로 보기

SQL 콘솔에서 `SELECT` 문을 우클릭하고 **Explain Plan → Explain Plan**을 선택한다. **Query Plan** 탭의 트리에서 선택된 인덱스와 단계별 예상 행 수를 확인할 수 있다. **Query Plan → Flame Graph → Total Cost**를 선택하면 모든 행을 반환하는 데 드는 단계별 추정 비용을 비교할 수 있다.

같은 메뉴에서 **Explain Plan → Explain Analyse**를 선택하면 쿼리를 실제로 실행한다. **Operations Tree**에서 단계별 예상 행 수와 실제 행 수를 비교하고 실행 시간도 확인할 수 있다.

**Query Plan**에서 **Show Diagram**을 누르면 각 단계와 실행 통계가 다이어그램으로 표시된다. [DataGrip 실행 계획 문서](https://www.jetbrains.com/help/datagrip/query-execution-plan.html){: target="_blank" rel="noopener" }

<a href="/assets/images/database/mysql/datagrip-explain-analyze-plan.png"><img src="/assets/images/database/mysql/datagrip-explain-analyze-plan.png" width="804" height="187" alt="SELECT, 필터, 인덱스 조회 단계가 연결된 DataGrip 실행 계획 다이어그램"></a>

별도로 캡처한 위 결과에서 인덱스 조회는 2,190행을 반환했다. `Filter`는 219행을 예상했지만 실제로 2,190행을 반환했다.

### 쿼리가 느리면 어떤 명령부터 쓸까?
{: id="4-느린-조회를-분석하는-순서" }

1. **어떻게 찾는지 본다.** `EXPLAIN`에서 선택한 인덱스와 접근 방식, 예상 행 수, 정렬·조인 단계를 확인한다.
2. **실제 일이 얼마나 늘었는지 본다.** `EXPLAIN ANALYZE`에서 같은 노드의 예상·실제 행 수를 비교하고, 반복이 많은 내부 조회나 시간이 큰 하위 단계를 찾는다.

느린 쿼리는 `EXPLAIN`으로 실행 계획부터 확인하고, 실제 행 수나 단계별 시간이 필요하면 쿼리 실행에 따른 부하를 고려해 `EXPLAIN ANALYZE`를 쓴다.
