---

# 📝 Architecture Decision Records (ADR)

## ADR 1: DTO 구현체의 Java 21 `record` 도입

* **상태 (Status)**: 적용 완료
* **배경 (Context)**:
* 컨트롤러와 서비스 계층 간 데이터를 전달하는 DTO 객체가 일반 클래스(Class)로 구현되어 있어 불필요한 보일러플레이트 코드(Getter, Setter, 생성자 등)가 많았습니다.
* 데이터 바인딩 에러(`cartId`, `items` 필드명 불일치 등)가 잦았으며, 전송되는 데이터의 불변성(Immutability)이 보장되지 않아 사이드 이펙트 발생 위험이 있었습니다.


* **의사결정 (Decision)**:
* 모든 Request/Response DTO를 Java 21에서 정식 지원하는 **`record` 타입으로 전면 마이그레이션**합니다.


* **결과 및 영향 (Consequences)**:
* 코드가 간결해지고 가독성이 크게 향상되었습니다.
* 불변 객체로 데이터를 다루게 되어 비즈니스 로직 처리 중 데이터가 오염되는 것을 원천 차단했습니다.
* 필드명 불일치로 인한 바인딩 에러를 컴파일 타임에 효과적으로 방지할 수 있게 되었습니다.



## ADR 2: 금액 계산 로직(`OrderCalculator`)의 Spring Bean 전환

* **상태 (Status)**: 적용 완료
* **배경 (Context)**:
* 주문 금액을 계산하는 `OrderCalculator`가 정적(Static) 메서드로 구현되어 있었습니다.
* 이로 인해 `OrderService`와의 결합도가 너무 높았고, 할인/쿠폰 유효성 검사 등 외부 의존성(Repository)을 주입받아 처리하기가 매우 까다로웠습니다.


* **의사결정 (Decision)**:
* `OrderCalculator`를 정적 클래스에서 **스프링 컨테이너가 관리하는 빈(`@Component`)으로 전환**하고, IoC 컨테이너를 통한 의존성 주입(DI)을 받도록 아키텍처를 수정합니다.


* **결과 및 영향 (Consequences)**:
* 계산기 내부에 `UserCouponRepository` 등을 주입받아 쿠폰 유효성 검증 로직을 매끄럽게 내재화했습니다.
* `OrderService`는 금액 계산의 책임을 `OrderCalculator`에 온전히 위임하게 되어 서비스 계층의 단일 책임 원칙(SRP)과 테스트 용이성이 향상되었습니다.



## ADR 3: 도메인 명칭 일치 및 커머스 특화 스키마 도입 (`Menu` -> `Product`)

* **상태 (Status)**: 적용 완료
* **배경 (Context)**:
* 초기 도메인 설계 시 엔티티 명이 `Menu`로 명명되어, 커머스 도메인(브랜드, 할인율, 상세 이미지 등)을 표현하기에 도메인 언어(Ubiquitous Language)의 괴리가 발생했습니다.


* **의사결정 (Decision)**:
* `Menu` 관련 엔티티, 클래스, API 엔드포인트(`/api/products`)를 커머스 규격에 맞는 **`Product`로 전면 리네이밍**합니다.
* 사이즈 옵션과 다중 이미지를 효율적으로 관리하기 위해 별도의 엔티티 대신 **컬렉션 테이블(`@ElementCollection`)**을 도입합니다.


* **결과 및 영향 (Consequences)**:
* `brand`, `originalPrice`, `discountRate` 등의 커머스 필수 속성을 원활히 수용하게 되었습니다.
* `product_sizes`, `product_detail_images` 등 컬렉션 테이블을 통해 1:N 관계의 단순 값(Value) 데이터들을 복잡한 연관관계 매핑 없이 스키마 단에서 깔끔하게 관리할 수 있게 되었습니다.



## ADR 4: JWT 기반 Stateless 인증 아키텍처와 계층형 응답 분리

* **상태 (Status)**: 적용 완료
* **배경 (Context)**:
* 회원가입 시 사용자(User)와 관리자(Admin)의 권한 구분이 명확하지 않았으며, 세션 기반 또는 단순 로그인으로 인해 프론트엔드의 상태 관리가 어려웠습니다.


* **의사결정 (Decision)**:
* 회원가입 엔드포인트를 `/signup/user`와 `/signup/admin`으로 명확히 분리합니다.
* Spring Security와 JWT(jjwt)를 도입하여 **Stateless 기반의 Access/Refresh Token 구조**를 채택합니다.
* 로그인 응답 시 단순히 토큰만 내리지 않고, `UserInfo`라는 계층형 구조를 삽입하여 프론트엔드에 필요한 유저 컨텍스트를 한 번에 제공합니다.


* **결과 및 영향 (Consequences)**:
* 서버의 세션 메모리 부담이 사라지고 확장성이 확보되었습니다.
* 프론트엔드에서 로그인 직후 별도의 유저 정보 조회 API를 호출하지 않아도 상태(State) 관리를 즉시 할 수 있어 네트워크 비용이 절감되었습니다.

## ADR 5: Builder 패턴 제거 및 정적 팩토리 메서드 도입

* **상태 (Status)**: 적용 완료
* **배경 (Context)**:
  * 도메인 엔티티 생성 시 Lombok `@Builder` 애너테이션을 사용하고 있었으나, 빌더 패턴은 필수 필드의 누락을 컴파일 타임에 검증하지 못하는 문제가 있었습니다.
  * 또한 도메인 객체 생성 시 비즈니스 규칙(예: 할인가 자동 계산, 기본 Role 설정 등)을 적용할 명확한 진입점이 없었습니다.

* **의사결정 (Decision)**:
  * 각 도메인 엔티티에서 `@Builder` 애너테이션을 제거하고, **`createXxx()` 정적 팩토리 메서드**를 도입하여 객체 생성의 단일 진입점을 제공합니다.

* **결과 및 영향 (Consequences)**:
  * 객체 생성 시 필수 파라미터를 메서드 시그니처로 강제하여 누락을 방지합니다.
  * `Product.createProduct()`에서 할인가 자동 계산, `User.createUser()`에서 기본 Role 할당 등 생성 시점의 비즈니스 로직을 캡슐화할 수 있게 되었습니다.
  * `@NoArgsConstructor(access = AccessLevel.PROTECTED)`와 조합하여 JPA 프록시 생성은 허용하면서 외부에서의 무분별한 인스턴스 생성을 차단했습니다.


## ADR 6: 통합 API 응답 표준(`ApiResponse<T>`) 및 중앙 집중식 예외 처리

* **상태 (Status)**: 적용 완료
* **배경 (Context)**:
  * API 응답 형식이 컨트롤러마다 달라 프론트엔드에서 응답 파싱 로직이 파편화되었습니다.
  * 예외 발생 시 Spring 기본 에러 응답이 반환되어 클라이언트가 에러 유형을 구분하기 어려웠습니다.

* **의사결정 (Decision)**:
  * 모든 API 응답을 `ApiResponse<T>` 제네릭 엔벨로프(`success`, `data`, `error`)로 통일합니다.
  * `BusinessErrorCode` 열거형에 HTTP 상태 코드와 한국어 메시지를 매핑하고, `GlobalExceptionHandler(@RestControllerAdvice)`에서 `BusinessException`과 `MethodArgumentNotValidException`을 일괄 처리합니다.

* **결과 및 영향 (Consequences)**:
  * 프론트엔드에서 `success` 필드 하나로 성공/실패를 판단할 수 있어 처리 로직이 단순화되었습니다.
  * 에러 코드(`OUT_OF_STOCK`, `AUTH_REQUIRED` 등)를 통해 클라이언트가 상황별 UX 분기를 정확히 수행할 수 있습니다.
  * 새로운 에러 유형 추가 시 `BusinessErrorCode`에 항목만 추가하면 되어 확장이 용이합니다.


## ADR 7: `SecurityUtil` 정적 유틸 클래스 도입을 통한 인증 정보 접근 통일화

* **상태 (Status)**: 적용 완료
* **배경 (Context)**:
  * JWT 도입 이후, 각 Controller와 Service에서 현재 로그인 사용자의 email을 직접 파라미터로 전달하고 있었습니다.
  * 이로 인해 메서드 시그니처에 `email` 또는 `userId` 파라미터가 불필요하게 반복되었고, 인증 정보 접근 방식이 계층마다 달랐습니다.

* **의사결정 (Decision)**:
  * `SecurityContextHolder`에서 현재 인증된 사용자의 email을 추출하는 **`SecurityUtil` 정적 유틸 클래스**를 생성합니다.
  * Controller/Service 계층에서 email 파라미터를 제거하고 `SecurityUtil.getCurrentUserEmail()`을 호출하도록 전면 전환합니다.

* **결과 및 영향 (Consequences)**:
  * 메서드 시그니처가 간결해지고, 인증 정보 접근 방식이 프로젝트 전체에서 통일되었습니다.
  * 인증되지 않은 요청 시 `AUTH_REQUIRED` 예외를 한 곳에서 일관되게 던지므로 보안 누락 위험이 감소했습니다.


## ADR 8: Refresh Token의 SHA-256 해시 저장 전략

* **상태 (Status)**: 적용 완료
* **배경 (Context)**:
  * JWT Refresh Token을 DB에 평문으로 저장할 경우, 데이터베이스 탈취 시 토큰이 그대로 노출되어 공격자가 즉시 Access Token을 재발급받을 수 있는 위험이 있었습니다.

* **의사결정 (Decision)**:
  * Refresh Token을 DB에 저장할 때 **SHA-256 해시로 변환하여 저장**합니다.
  * 토큰 갱신 요청 시 클라이언트가 보낸 원본 토큰을 해시한 뒤 DB의 해시값과 비교하여 검증합니다.

* **결과 및 영향 (Consequences)**:
  * DB가 유출되더라도 원본 Refresh Token을 복원할 수 없어 보안이 강화되었습니다.
  * 비밀번호 해싱(BCrypt)과 유사한 방어 계층을 토큰 관리에도 적용하여 전반적인 보안 수준이 향상되었습니다.


## ADR 9: N+1 문제 해결을 위한 Fetch Join 및 `@BatchSize` 적용

* **상태 (Status)**: 적용 완료
* **배경 (Context)**:
  * `Product` 엔티티의 `@ElementCollection`(사이즈 옵션, 상세 이미지, 갤러리 이미지)을 조회할 때 N+1 쿼리 문제가 발생하여 상품 목록 조회 시 쿼리 수가 급격히 증가했습니다.
  * `@ManyToOne(fetch = LAZY)` 관계에서도 연관 엔티티 접근 시 추가 쿼리가 발생하는 문제가 있었습니다.

* **의사결정 (Decision)**:
  * `@ElementCollection` 필드에 **`@BatchSize(size = 20)`**을 적용하여 IN 절 배치 로딩을 활성화합니다.
  * 필요한 조회 쿼리에서는 **JPQL Fetch Join**을 사용하여 연관 엔티티를 한 번에 로딩합니다.

* **결과 및 영향 (Consequences)**:
  * 상품 목록 조회 시 쿼리 수가 `1 + N * 3`에서 `1 + 3`(BatchSize) 또는 `1`(Fetch Join)으로 대폭 감소했습니다.
  * 데이터베이스 부하가 줄어들고 API 응답 속도가 개선되었습니다.


## ADR 10: CORS 설정을 통한 프론트엔드 개발 환경 지원

* **상태 (Status)**: 적용 완료
* **배경 (Context)**:
  * 프론트엔드(React/Vite)가 `localhost:3000` 또는 `localhost:5173`에서 개발 서버를 운영하며, 백엔드 API(`localhost:8080`)에 요청 시 브라우저 CORS 정책에 의해 차단되는 문제가 발생했습니다.

* **의사결정 (Decision)**:
  * `SecurityConfig`에 **CORS 설정**을 추가하여 프론트엔드 개발 서버 Origin을 명시적으로 허용합니다.
  * `allowCredentials(true)`로 쿠키/인증 헤더 포함 요청을 허용하고, Preflight 캐시를 1시간으로 설정합니다.

* **결과 및 영향 (Consequences)**:
  * 프론트엔드 개발 시 프록시 없이 직접 API 호출이 가능해져 개발 생산성이 향상되었습니다.
  * 허용 Origin을 명시적으로 지정하여 와일드카드(`*`) 사용 대비 보안을 유지합니다.
  * 추후 운영 환경 배포 시 허용 Origin 목록을 환경 변수로 외부화할 필요가 있습니다.
