# 식당 상세 조회 API

[팀 원칙](../../.specify/memory/constitution.md)에 따라 기존 실습 API와 MySQL 테이블을 사용한다. 아래 내용은 현재 코드 기준이며, 실제 DB를 연결한 응답 확인은 남아 있다.

## 프론트와 공유하는 API 계약

- **FR-001** 인증 헤더 없이 `GET /api/practice/restaurants/{id}`를 호출한다. `id`는 식당의 정수 식별자다.
- **FR-002** 식당이 있으면 `200 OK`와 아래 형식의 JSON을 반환한다. 예시의 ID는 설명용이다. `phoneNumber`, `description`, `thumbnailUrl`은 null일 수 있다.
- **FR-003** 일치하는 행이 없으면 본문 없이 `404 Not Found`를 반환한다.

```json
{
  "id": 7,
  "name": "레드빈즈 식당",
  "address": "경기도 용인시 수지구 죽전로 1",
  "phoneNumber": "031-111-1111",
  "description": "김치찌개를 판매하는 식당입니다.",
  "thumbnailUrl": "https://example.com/redbeanz.jpg"
}
```

## 코드와 검증

[SecurityConfig](../../src/main/java/com/redbeanz/backend/config/SecurityConfig.java)는 이 GET 경로를 공개한다. [저장소](../../src/main/java/com/redbeanz/backend/practice/restaurant/PracticeRestaurantRepository.java)가 ID로 한 행을 찾아 [응답 객체](../../src/main/java/com/redbeanz/backend/practice/restaurant/RestaurantDetailResponse.java)에 담고, [컨트롤러](../../src/main/java/com/redbeanz/backend/practice/restaurant/PracticeRestaurantController.java)가 조회 결과에 따라 200 또는 404를 반환한다.

[샘플 데이터](../../docs/restaurant-menus.sql)가 있는 로컬 DB에서 실제 ID 두 개와 존재하지 않는 ID 한 개를 고른다. 서버 실행 후 인증 없이 세 번 조회해 [완료 기준](spec.md)과 대조한다.
