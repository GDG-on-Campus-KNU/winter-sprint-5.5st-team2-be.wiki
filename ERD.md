# 📊 Database ERD 및 엔터티 설계서

이 문서는 시스템의 데이터베이스 구조와 주요 엔터티 간의 관계를 정의합니다.

## 1. ERD 시각화 (Mermaid)

```mermaid
erDiagram
    USER ||--o{ CART_ITEM : "has"
    USER ||--o{ ORDERS : "places"
    USER ||--o{ USER_COUPON : "owns"

    PRODUCT ||--o{ CART_ITEM : "added_to"
    PRODUCT ||--o{ ORDER_ITEM : "included_in"
    CATEGORY ||--o{ PRODUCT : "categorizes"
    STORE ||--o{ PRODUCT : "belongs_to"

    ORDERS ||--o{ ORDER_ITEM : "contains"

    COUPON ||--o{ USER_COUPON : "issued_as"
    USER_COUPON |o--o| ORDER_ITEM : "applied_to"

    USER {
        Long id PK
        String email UK
        String password
        String name
        String phone_number
        Enum role "USER, ADMIN"
    }

    PRODUCT {
        Long id PK
        String name
        String description
        Integer price
        Integer stock_quantity
        String image_url
        Long category_id FK
        Long store_id FK
    }

    CATEGORY {
        Long id PK
        String name
    }

    STORE {
        Long id PK
        String name
    }

    CART_ITEM {
        Long id PK
        Long user_id FK
        Long product_id FK
        Integer quantity
        String selected_size
    }

    ORDERS {
        Long id PK
        Long user_id FK
        LocalDateTime order_date
        Enum status "PENDING, PAID, CANCELLED"
        Integer total_amount
        Integer discount_amount
        Integer shipping_fee
        Integer final_amount
        String shipping_address
    }

    ORDER_ITEM {
        Long id PK
        Long order_id FK
        Long product_id FK
        Integer quantity
        Integer order_price
        String selected_size
        Long applied_user_coupon_id FK "Optional"
    }

    COUPON {
        Long id PK
        String name
        Enum discount_type "FIXED, PERCENT"
        Integer discount_value
        Integer min_order_amount
        Integer max_discount_amount
        LocalDateTime expiry_date
    }

    USER_COUPON {
        Long id PK
        Long user_id FK
        Long coupon_id FK
        Enum status "ACTIVE, USED, EXPIRED"
        LocalDateTime used_date
    }
```

---

## 📝 2. 주요 엔터티 및 관계 설명

### 👤 사용자 및 인증 (User)
* **User**: 시스템의 핵심 주체입니다. `Role` 필드를 통해 일반 사용자와 관리자 권한을 구분합니다.
* **관계**: 한 명의 사용자는 여러 개의 장바구니 품목(`CartItem`), 주문(`Orders`), 보유 쿠폰(`UserCoupon`)을 가질 수 있습니다.

### 📦 상품 및 상점 (Product, Category, Store)
* **Product**: 판매 상품 정보를 담고 있으며, 카테고리와 상점 정보를 외래키로 참조합니다.
* **Category / Store**: 상품의 분류와 입점 업체를 관리하는 마스터 테이블입니다.

### 🛒 장바구니 (CartItem)
* 사용자가 구매 전 단계에서 상품을 담아두는 중간 테이블입니다.
* `User`와 `Product`를 다대다(N:M) 관계로 연결하며, 선택한 수량과 옵션(사이즈)을 저장합니다.

### 💳 주문 및 내역 (Orders, OrderItem)
* **Orders**: 전체 주문의 요약 정보(총 결제액, 할인액, 배송지, 상태)를 관리합니다.
* **OrderItem**: 주문에 포함된 개별 상품의 상세 정보입니다.
    * **특이사항**: 쿠폰은 주문 전체가 아닌 **개별 상품 단위**(`applied_user_coupon_id`)로 적용되도록 설계되어 정밀한 할인이 가능합니다.

### 🎟️ 쿠폰 시스템 (Coupon, UserCoupon)
* **Coupon**: 쿠폰의 기본 정책(할인 방식, 금액, 최소 주문 조건, 만료일)을 정의합니다.
* **UserCoupon**: 실제 사용자에게 발급된 쿠폰 인스턴스로, 사용 여부(`status`)와 실제 사용 일시를 추적합니다.

---

## 💡 DB 설계의 기술적 특징

1. **데이터 정합성 및 스냅샷**: 상품 가격이 추후 변동되더라도 과거 주문 이력의 가격은 유지되어야 하므로, 주문 시점의 가격을 `ORDER_ITEM`의 `order_price`에 별도로 저장합니다.
2. **유연한 확장성**: `USER_COUPON`을 통해 개별 아이템 단위로 쿠폰을 매칭하는 구조는 상품별 전용 쿠폰이나 카테고리별 할인 등 복합적인 마케팅 정책 구현이 가능하게 합니다.
3. **무상태(Stateless) 지향**: DB 내에 세션 정보를 두지 않고 `User` 정보를 기반으로 한 JWT(JSON Web Token) 인증 방식을 전제로 설계되었습니다.