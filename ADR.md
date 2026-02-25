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