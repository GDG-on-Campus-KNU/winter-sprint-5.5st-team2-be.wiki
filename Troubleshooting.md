---

# 🛠 트러블슈팅 및 리팩토링 내역 (Troubleshooting & Refactoring)

## 1. DTO의 `record` 전환 중 발생한 필드 불일치 및 컴파일 오류 해결

* **문제 상황 (Issue)**
* 기존 클래스 기반 DTO들을 Java 21의 불변 객체인 `record` 타입으로 마이그레이션하는 과정에서 `cartId`, `items` 등 핵심 필드명에 불일치가 발생하여 컴파일 오류 및 데이터 바인딩 에러가 발생했습니다.


* **원인 (Cause)**
* DTO 스펙을 변경하면서 비즈니스 서비스 로직과의 동기화가 누락되었습니다. 특히 주문 금액을 계산하는 결과 객체에 할인(쿠폰) 필드가 누락되어 주문 생성 정합성이 어긋났습니다.


* **해결 (Resolution)**
* 모든 Request/Response DTO를 `record` 타입으로 전환하여 불변성 및 가독성을 확보했습니다.
* 필드명 불일치 문제를 해결하기 위해 컨트롤러-서비스 계층 간 명세(필드명)를 완벽히 동기화했습니다.
* `CalculationResult` 객체에 `Coupon` 필드를 추가하여 주문 생성 단계에서의 쿠폰 할인 정보 정합성을 맞추었습니다.



## 2. `OrderCalculator` 결합도 문제 개선

* **문제 상황 (Issue)**
* 주문 금액을 계산하는 `OrderCalculator`가 정적(Static) 메서드 방식으로 구현되어 있어, `OrderService`와의 결합도가 매우 높았고 테스트 및 확장이 어려웠습니다.


* **해결 (Resolution)**
* `OrderCalculator`를 정적 클래스에서 스프링 빈(`@Component`) 방식으로 전환하여 IoC 컨테이너를 통한 의존성 주입이 가능하도록 아키텍처를 개선했습니다.
* 이를 통해 계산기 내부에 쿠폰 유효성 검증 로직을 매끄럽게 내재화하고 서비스 계층 간 결합도를 최적화했습니다.



## 3. 도메인 개념 괴리 해결 (`Menu` -> `Product` 리네이밍)

* **문제 상황 (Issue)**
* 커머스 도메인임에도 불구하고 초기 설계 시 엔티티 명이 `Menu`로 작성되어, 할인율 및 다중 이미지 등 커머스 상품 고유의 스펙을 다루기에 도메인 개념이 맞지 않았습니다.


* **해결 (Resolution)**
* `Menu` 관련 클래스와 엔드포인트(`/api/products`)를 커머스 규격인 `Product`로 전면 리네이밍하였습니다.
* `brand`, `originalPrice`, `discountRate`, `rating` 등 상세 스펙을 관리할 수 있도록 필드를 대폭 추가했습니다.
* 복잡도 해결을 위해 컬렉션 테이블(`product_sizes`, `product_detail_images`)을 도입하여 다중 옵션과 이미지 정보를 효율적으로 관리하도록 스키마(`schema.sql`)를 재작성했습니다.



## 4. JPA 쿼리 메서드 최적화 및 에러 대응

* **문제 상황 (Issue)**
* 주문 내역을 조회할 때 스프링 데이터 JPA의 쿼리 메서드 명명 규칙 문제로 인한 쿼리 생성 실패 및 런타임 에러 현상이 있었습니다.


* **해결 (Resolution)**
* 연관관계 엔티티(`User`)를 참조하여 정렬하기 위해, JPA 네이밍 룰에 맞춰 `findByUser_IdOrderByOrderDateDesc`로 쿼리 메서드를 올바르게 정비하여 컴파일 오류와 런타임 조회 오류를 완벽히 해결했습니다.



## 5. 인증(Auth) 도메인 분리 및 데이터 무결성 보강

* **문제 상황 (Issue)**
* 기존에는 회원가입 시 권한 구분이 없었고, 로그인 시 반환되는 데이터가 불충분했습니다. 또한 전화번호 형식 등 데이터 입력 포맷에 대한 검증(Validation)이 부재했습니다.


* **해결 (Resolution)**
* 비즈니스 로직을 일반 유저(`/signup/user`)와 관리자(`/signup/admin`)용 회원가입 엔드포인트로 명확하게 분리했습니다.
* 로그인 API 응답에 `accessToken`과 `refreshToken` 외에도 `UserInfo`라는 계층형 구조를 삽입하여 프론트엔드의 사용자 상태 관리가 용이하도록 개선했습니다.
* `User` 엔티티의 `phone` 필드에 `010-0000-0000` 형태의 정규식 검증을 적용하여 DB 수준의 데이터 무결성을 강화했습니다.

## 6. N+1 쿼리 문제로 인한 주문 조회 성능 저하

* **문제 상황 (Issue)**
  * 주문 목록 조회 시 `Order -> OrderItem -> Product` 연관관계를 따라가면서 N+1 쿼리가 대량으로 발생했습니다. 주문 10건 조회 시 `1 + 10(OrderItem) + 10(Product)` = 21회의 쿼리가 실행되었고, `Product`의 `@ElementCollection`(사이즈, 이미지)까지 포함하면 쿼리 수가 급격히 증가했습니다.

* **원인 (Cause)**
  * `OrderRepository`의 기본 쿼리 메서드가 Spring Data JPA의 기본 SELECT만 사용하여, 연관 엔티티 접근 시마다 개별 쿼리가 발생하는 전형적인 N+1 패턴이었습니다.

* **해결 (Resolution)**
  * `OrderRepository`에 `@Query` JPQL Fetch Join을 작성하여 `Order -> OrderItem -> Product`를 한 번의 쿼리로 로딩하도록 변경했습니다.
  * 주문 상세 조회 전용 `findByIdWithItems` Fetch Join 메서드를 추가했습니다.
  * `Product`의 `@ElementCollection` 필드에 `@BatchSize(size=20)`를 적용하여 IN 절 배치 로딩을 활성화했습니다.


## 7. JWT 필터 내 `ROLE_` 접두사 누락으로 인한 권한 인가 실패

* **문제 상황 (Issue)**
  * Spring Security의 `hasRole("ADMIN")` 권한 검사가 항상 실패하여, 올바른 JWT 토큰을 가진 관리자도 관리자 API에 접근할 수 없었습니다(403 Forbidden).

* **원인 (Cause)**
  * `JwtAuthenticationFilter`에서 `UserDetails` 생성 시 `authorities`를 `Collections.emptyList()`로 설정하고 있었습니다. Spring Security의 `hasRole()`은 내부적으로 `ROLE_` 접두사를 요구하는데, 토큰에서 role을 추출하여 authority에 할당하는 로직 자체가 누락되어 있었습니다.

* **해결 (Resolution)**
  * `jwtTokenProvider.getRole(token)`으로 토큰에서 역할 정보를 추출하고, `"ROLE_" + role` 형태로 `SimpleGrantedAuthority`를 생성하여 `UserDetails`의 authorities에 할당했습니다.
  * 이를 통해 `hasRole("ADMIN")` → 내부적으로 `ROLE_ADMIN` 확인 → 매칭 성공하는 구조가 완성되었습니다.


## 8. 토큰 만료와 토큰 무효를 구분하지 못하는 예외 처리 문제

* **문제 상황 (Issue)**
  * JWT 토큰이 만료되었을 때와 변조된 토큰일 때 동일한 응답이 반환되어, 클라이언트가 토큰 만료 시 Refresh Token 갱신 흐름을 태울 수 없었습니다.

* **원인 (Cause)**
  * `JwtTokenProvider.validateToken()`에서 `ExpiredJwtException`이 일반 `catch (Exception e)` 블록에 잡혀 다른 모든 오류와 동일하게 처리되고 있었습니다.

* **해결 (Resolution)**
  * `ExpiredJwtException`을 별도의 catch 블록으로 분리하여 만료 토큰을 명확하게 감지하도록 했습니다.
  * 이후 클라이언트가 refresh token으로 갱신 요청을 보낼 수 있는 구조를 마련했습니다.


## 9. 로그인 에러 메시지를 통한 사용자 열거 공격(User Enumeration) 방지

* **문제 상황 (Issue)**
  * 로그인 실패 시 "사용자를 찾을 수 없습니다"(`USER_NOT_FOUND`)와 "비밀번호가 일치하지 않습니다"(`INVALID_PASSWORD`)를 구분하여 응답하고 있어, 공격자가 특정 이메일의 가입 여부를 파악할 수 있는 사용자 열거(User Enumeration) 취약점이 존재했습니다.

* **원인 (Cause)**
  * `AuthService.login()`에서 이메일 미존재와 비밀번호 불일치를 서로 다른 에러 코드로 던지고 있었습니다.

* **해결 (Resolution)**
  * 두 경우 모두 동일한 `INVALID_LOGIN_ATTEMPT`("이메일 또는 비밀번호가 일치하지 않습니다") 에러 코드를 반환하도록 통일했습니다.
  * 추가로 `JwtAuthenticationFilter`에서 `@Component` 제거 후 `SecurityConfig`에서 직접 인스턴스를 생성하여 빈 순환 참조 문제도 함께 해결했습니다.


## 10. CORS 미설정으로 인한 프론트엔드 연동 실패

* **문제 상황 (Issue)**
  * 프론트엔드(React/Vite)에서 백엔드 API를 호출할 때 브라우저의 CORS 정책에 의해 모든 크로스 오리진 요청이 차단되었습니다.

* **원인 (Cause)**
  * `SecurityConfig`에 CORS 설정이 전혀 없었습니다. Spring Security는 기본적으로 CORS를 허용하지 않으므로, 프론트엔드 개발 서버(`localhost:3000`, `localhost:5173`)에서 오는 요청이 모두 차단되었습니다.

* **해결 (Resolution)**
  * `SecurityConfig`에 `CorsConfigurationSource` 빈을 등록하고 허용 오리진, 메서드, `allowCredentials(true)`, preflight 캐시 1시간을 설정했습니다.
  * `filterChain`에 `.cors(cors -> cors.configurationSource(corsConfigurationSource()))` 를 적용했습니다.


## 11. Domain 엔티티 `@Setter` 방치로 인한 캡슐화 위반

* **문제 상황 (Issue)**
  * `Menu`, `Order`, `OrderItem`, `Store`, `User` 등 도메인 엔티티에 Lombok `@Setter`가 선언되어 있어, 서비스 계층 어디에서든 엔티티 필드를 자유롭게 변경할 수 있었습니다. 도메인 불변식(invariant)이 깨질 위험이 있고 상태 변경 지점 추적이 어려웠습니다.

* **원인 (Cause)**
  * 초기 개발 시 편의를 위해 모든 엔티티에 `@Setter`를 일괄 적용한 것이 원인이었습니다.

* **해결 (Resolution)**
  * 5개 도메인 클래스에서 `@Setter` 애너테이션을 전면 제거했습니다.
  * 필요한 상태 변경은 비즈니스 의미가 담긴 메서드(`updateQuantity()`, `reduceStock()`, `cancel()` 등)를 통해서만 수행하도록 강제했습니다.


## 12. 코드 리뷰 피드백 반영 — 레이어 위반, 보안, Side Effect 정리

* **문제 상황 (Issue)**
  * 코드 리뷰에서 다수의 아키텍처/보안/코드 품질 문제가 발견되었습니다:
    1. `OrderController`와 `MyPageController`에 `Repository`가 직접 주입되어 계층 원칙(Controller → Service → Repository) 위반
    2. `SecurityUtil`에서 `UserDetails` 타입이 아닌 경우 `toString()` fallback으로 예상치 못한 값 반환 위험
    3. `AdminController`의 `@GetMapping("/**")` 와일드카드 매핑으로 관리자 아닌 경로까지 매칭
    4. `UserCoupon.validate()` 내부에서 `expire()`를 호출하여 조회성 메서드에서 상태 변경(side effect) 발생
    5. 쿠폰 만료 스케줄러가 모든 ACTIVE 쿠폰을 메모리에 로드 후 개별 업데이트하여 성능 저하
    6. Refresh Token을 평문으로 DB에 저장/비교하여 보안 취약

* **해결 (Resolution)**
  1. Controller에서 `Repository` 직접 주입 제거 → Service 계층 경유로 복원
  2. `SecurityUtil`에서 `toString()` fallback을 `throw new BusinessException(AUTH_REQUIRED)`로 변경
  3. `AdminController`의 `@GetMapping("/**")`를 `@GetMapping("/dashboard")`로 명시적 변경
  4. `UserCoupon.validate()`에서 `this.expire()` 호출 제거 — 검증과 상태 변경을 분리
  5. `CouponScheduler`를 `@Modifying @Query` 벌크 UPDATE로 교체하여 단일 SQL로 만료 처리
  6. `User` 엔티티에 SHA-256 해싱 메서드 추가, Refresh Token을 해싱하여 저장/비교하도록 개선


## 13. Cart API 전면 수정 — 도메인 모델 및 DTO 구조 재설계

* **문제 상황 (Issue)**
  * 장바구니 기능에 다수의 문제가 존재했습니다:
    1. `selectedSize` 필드가 없어 같은 상품의 사이즈별 장바구니 항목 구분이 불가능
    2. 조회 응답에 브랜드, 이미지, 할인율 등 프론트엔드 필수 정보 누락
    3. 삭제 API가 `@DeleteMapping`에 `@RequestBody`를 사용하여 REST 관례에 부적합
    4. 장바구니 수량 수정 API 자체가 부재
    5. DTO가 단일 패키지에 혼재하여 도메인별 구분 불가

* **해결 (Resolution)**
  1. `CartItem` 엔티티에 `selectedSize` 필드 추가 및 `(user_id, product_id, selected_size)` 복합 유니크 제약 설정
  2. `CartResponse` DTO에 brand, imageUrl, originalPrice, discountRate 등 확장. `CartSummaryResponse` DTO 신규 생성(소계/배송비/합계 포함)
  3. 삭제 API를 `@DeleteMapping("/{cartItemId}")` PathVariable 방식으로 변경, 수량 수정용 `@PatchMapping("/{cartItemId}")` 엔드포인트 추가
  4. DTO를 `dto/cart/`, `dto/login/`, `dto/order/`, `dto/product/`, `dto/user/` 하위 패키지로 분리
  5. `CartConstants` 클래스를 생성하여 무료 배송 기준 금액, 기본 배송비 등 매직 넘버를 상수로 추출


## 14. `/api/users/me` 응답에 프로필 정보 누락

* **문제 상황 (Issue)**
  * 마이페이지(`/api/users/me`) API 응답에 사용자의 기본 프로필 정보(id, email, userName, phone, address)가 포함되지 않아 프론트엔드에서 마이페이지 화면을 구성할 수 없었습니다.

* **원인 (Cause)**
  * `MyPageResponse` DTO 설계 시 통계 정보(role, couponCount, orderCount, createdAt)만 포함하고, 사용자 프로필 필드를 누락했습니다.

* **해결 (Resolution)**
  * `MyPageResponse` record에 `id`, `email`, `userName`, `phone`, `address` 필드를 추가하고, `UserService`에서 `User` 엔티티로부터 해당 필드들을 매핑하도록 수정했습니다.
