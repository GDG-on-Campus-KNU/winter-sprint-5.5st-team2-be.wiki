🛠 트러블슈팅 및 리팩토링 내역
1. DTO의 record 전환 중 발생한 필드 불일치 및 컴파일 오류 해결
문제 상황(Issue): 기존 클래스 기반 DTO들을 Java 21의 불변 객체인 record 타입으로 마이그레이션하는 과정에서 cartId, items 등 핵심 필드명에 불일치가 발생하여 컴파일 오류 및 데이터 바인딩 에러가 발생했습니다.

원인(Cause): DTO 스펙을 변경하면서 비즈니스 서비스 로직과의 동기화가 누락되었으며, 특히 주문 금액을 계산하는 결과 객체에 할인(쿠폰) 필드가 누락되어 주문 생성 정합성이 어긋났습니다.

해결(Resolution):

모든 Request/Response DTO를 record 타입으로 전환하여 불변성 및 가독성을 확보했습니다.

필드명 불일치 문제를 해결하기 위해 컨트롤러-서비스 계층 간 명세(필드명)를 완벽히 동기화했습니다.

CalculationResult 객체에 Coupon 필드를 추가하여 주문 생성 단계에서의 쿠폰 할인 정보 정합성을 맞추었습니다.

2. OrderCalculator 결합도 문제 개선
문제 상황(Issue): 주문 금액을 계산하는 OrderCalculator가 정적(Static) 메서드 방식으로 구현되어 있어, OrderService와의 결합도가 매우 높았고 확장이 어려웠습니다.

해결(Resolution):

OrderCalculator를 정적 클래스에서 스프링 빈(@Component) 방식으로 전환하여 IoC 컨테이너를 통한 의존성 주입이 가능하도록 아키텍처를 개선했습니다.

이를 통해 계산기 내부에 쿠폰 유효성 검증 로직을 매끄럽게 내재화하고 서비스 계층 간 결합도를 최적화했습니다.

3. 도메인 개념 괴리 해결 (Menu -> Product 리네이밍)
문제 상황(Issue): 커머스 도메인임에도 불구하고 초기 설계 시 엔티티 명이 Menu로 작성되어, 할인율 및 다중 이미지 등 커머스 상품 고유의 스펙을 다루기에 도메인 개념이 맞지 않았습니다.

해결(Resolution):

Menu 관련 클래스와 엔드포인트(/api/products)를 커머스 규격인 Product로 전면 리네이밍하였습니다.

brand, originalPrice, discountRate, rating 등 상세 스펙을 관리할 수 있도록 필드를 대폭 추가했습니다.

복잡도 해결을 위해 컬렉션 테이블(product_sizes, product_detail_images)을 도입하여 다중 옵션과 이미지 정보를 효율적으로 관리하도록 스키마(schema.sql)를 재작성했습니다.

4. JPA 쿼리 메서드 최적화 및 에러 대응
문제 상황(Issue): 주문 내역을 조회할 때 스프링 데이터 JPA의 쿼리 메서드 명명 규칙 문제로 인한 쿼리 생성 실패 현상이 있었습니다.

해결(Resolution): 연관관계 엔티티(User)를 참조하여 정렬하기 위해, JPA 네이밍 룰에 맞춰 findByUser_IdOrderByOrderDateDesc로 쿼리 메서드를 올바르게 정비하여 컴파일 오류와 런타임 조회 오류를 해결했습니다.

5. 인증 도메인 분리 및 데이터 무결성 보강
문제 상황(Issue): 회원가입의 권한 구분이 없었고, 로그인 시 반환되는 데이터가 불충분했으며, 전화번호 형식 등 데이터 입력 포맷에 대한 검증(Validation)이 부재했습니다.

해결(Resolution):

비즈니스 로직을 일반 유저(/signup/user)와 관리자(/signup/admin)용 회원가입 엔드포인트로 명확하게 분리했습니다.

로그인 API 응답에 accessToken과 refreshToken 외에도 UserInfo라는 계층형 구조를 삽입하여 프론트엔드의 사용자 상태 관리가 용이해졌습니다.

User 엔티티의 phone 필드에 010-0000-0000 형태의 정규식 검증을 적용하여 DB 무결성을 강화했습니다.