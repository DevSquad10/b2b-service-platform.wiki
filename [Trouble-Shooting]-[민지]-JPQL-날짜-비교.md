# 트러블슈팅

## 문제정의
### 문제 : 배송 기한이 오늘 날짜와 일치하는 배송관리자 목록이 존재하지만, 목록 조회 건수 0
* 해결과정
1. 처음 작성한 쿼리
`@Query("SELECT s FROM Shipping s WHERE s.deadLine = CURRENT_DATE AND s.companyShippingManagerId is Not Null AND s.deletedAt is NULL")
List<Shipping> findShippingWithDeadlineToday();`
* 원인1 postgreSQL 에서 Shipping Date 타입이 `2025-03-24 09:00:00.000000 timestamp` 표시되어 현재 날짜 부분과 비교하기 위한 계산이 필요

2. `@Query("SELECT s FROM Shipping s WHERE s.deadLine >= CURRENT_DATE AND s.deadLine < CURRENT_DATE + INTERVAL '1 day' AND s.companyShippingManagerId is Not Null AND s.deletedAt is NULL")`
* 원인2 PostgreSQL에서 INTERVAL '1 day' 구문을 사용할 때 오류가 발생. JPA의 쿼리 문법에 맞춰 수정 필요.

3. `@Query("SELECT s FROM Shipping s WHERE s.deadLine >= CURRENT_DATE AND s.deadLine < CURRENT_DATE + 1 AND s.companyShippingManagerId is Not Null AND s.deletedAt is NULL")`
* 원인3 PosgreSQL에서는 날짜 정수를 직접 더할 수 없어 INTERVAL 사용. 하지만 Hibernate의 JPQL에서 지원하지 않아 사용할 수 없음.

### 해결 
- `@Query("SELECT s FROM Shipping s WHERE s.deletedAt is NULL AND s.companyShippingManagerId is Not Null AND FUNCTION('DATE', s.deadLine) = CURRENT_DATE")`

### 결과
- AS IS : 배송 기한이 오늘 날짜와 일치하는 배송 목록 0건 조회
- TO BE : hibernate의 JPQL 가능한 FUNCTION 함수 사용하여 날짜만 비교 가능한 쿼리문으로 배송 목록 조회 성공