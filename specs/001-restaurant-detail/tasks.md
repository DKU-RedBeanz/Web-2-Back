# 식당 상세 조회 작업

**담당** 백엔드 / **US1** 방문자의 식당 조회

체크한 항목은 소스에서 구현을 확인했다. 실행 검증은 별도로 남겼다.

- [x] T001 [US1] `SecurityConfig.java`에서 상세 조회 GET 요청을 로그인 없이 허용한다. (FR-001)
- [x] T002 [US1] `PracticeRestaurantRepository.java`에서 ID로 조회하고 `RestaurantDetailResponse.java`에 식당 정보를 매핑한다. (FR-002)
- [x] T003 [US1] `PracticeRestaurantController.java`에서 조회 성공 시 200, 결과가 없으면 404를 반환한다. (FR-002, FR-003)
- [ ] T004 [US1] 실제 DB에 있는 두 ID를 인증 없이 조회해 200과 각 식당의 이름, 주소를 확인한다. (FR-001, FR-002)
- [ ] T005 [US1] DB에 없는 ID로 요청해 404와 빈 본문을 확인한다. (FR-003)

[명세](spec.md) / [API 계약과 소스 위치](plan.md)
