# 📑 API 명세서 (API Specification)

> 현재 구현된 컨트롤러와 DTO를 바탕으로 정리한 프로젝트 API 명세입니다.

### 🟢 1. 공통 응답 형식 (Common Response)
모든 API 응답은 아래와 같은 일관된 형식을 유지합니다.

{
  "status": "SUCCESS",
  "message": "요청이 성공적으로 처리되었습니다.",
  "data": { ... }
}

### 🔐 2. 회원가입 및 인증 (Auth)

* 일반 유저 회원가입
  * 엔드포인트: POST /api/auth/signup/user
  * 인증 필요: X
  * 파라미터: UserSignupRequest (email, password, name, phone)

* 관리자 회원가입
  * 엔드포인트: POST /api/auth/signup/admin
  * 인증 필요: X
  * 파라미터: AdminSignupRequest (email, password, name, adminCode)

* 로그인
  * 엔드포인트: POST /api/auth/login
  * 인증 필요: X
  * 파라미터: LoginRequest (email, password)

* 토큰 갱신
  * 엔드포인트: POST /api/auth/refresh
  * 인증 필요: X
  * 파라미터: TokenRefreshRequest (refreshToken)

* 로그아웃
  * 엔드포인트: POST /api/auth/logout
  * 인증 필요: O

* 이메일 중복 확인
  * 엔드포인트: GET /api/auth/check-email
  * 인증 필요: X
  * 파라미터: email (Query String)

* 내 정보 조회
  * 엔드포인트: GET /api/users/me
  * 인증 필요: O

### 📦 3. 상품 (Product)

* 상품 목록 조회
  * 엔드포인트: GET /api/products
  * 인증 필요: X
  * 파라미터: category, search, sort (Optional)

* 상품 상세 조회
  * 엔드포인트: GET /api/products/{id}
  * 인증 필요: X
  * 파라미터: id (Path Variable)

* 상품 검색
  * 엔드포인트: GET /api/products/search
  * 인증 필요: X
  * 파라미터: q (Query String)

### 🛒 4. 장바구니 (Cart)

* 내 장바구니 조회
  * 엔드포인트: GET /api/cart
  * 인증 필요: O
  * 반환: CartSummaryResponse

* 장바구니 담기
  * 엔드포인트: POST /api/cart
  * 인증 필요: O
  * 파라미터: CartRequest (productId, quantity, selectedSize)

* 장바구니 항목 수정
  * 엔드포인트: PATCH /api/cart/{cartItemId}
  * 인증 필요: O
  * 파라미터: CartUpdateRequest (quantity)

* 개별 항목 삭제
  * 엔드포인트: DELETE /api/cart/{cartItemId}
  * 인증 필요: O

* 선택/전체 삭제
  * 엔드포인트: DELETE /api/cart
  * 인증 필요: O
  * 파라미터: List<Long> cartItemIds (Body, Optional)

### 💳 5. 주문 및 결제 (Order & Payment)

* 주문 생성
  * 엔드포인트: POST /api/orders
  * 인증 필요: O
  * 파라미터: OrderRequest (orderItems, shippingAddress)

* 주문 목록 조회
  * 엔드포인트: GET /api/orders
  * 인증 필요: O
  * 파라미터: page, size (Pageable)

* 주문 상세 조회
  * 엔드포인트: GET /api/orders/{id}
  * 인증 필요: O
  * 파라미터: id (Path Variable)

* 주문 취소
  * 엔드포인트: POST /api/orders/{orderId}/cancel
  * 인증 필요: O

* 결제 승인(최종)
  * 엔드포인트: POST /api/orders/payments/confirm
  * 인증 필요: X
  * 파라미터: OrderConfirmRequest (paymentKey, orderId, amount)

### 🎟️ 6. 쿠폰 (Coupon)

* 내 쿠폰함 조회
  * 엔드포인트: GET /api/coupons/me
  * 인증 필요: O

* 쿠폰 적용 시뮬레이션
  * 엔드포인트: POST /api/coupons/{couponId}/apply
  * 인증 필요: O
  * 파라미터: CouponApplyRequest (orderItems)

### 👤 7. 마이페이지 (MyPage)

* 내 주문 내역 조회
  * 엔드포인트: GET /api/my/orders
  * 인증 필요: O
  * 파라미터: page, size (Pageable)

* 내 주문 상세 조회
  * 엔드포인트: GET /api/my/orders/{id}
  * 인증 필요: O
  * 파라미터: id (Path Variable)

### 🛠️ 8. 관리자 (Admin)

* 관리자 통계 조회
  * 엔드포인트: GET /api/admin/**
  * 인증 필요: O
  * 비고: ROLE_ADMIN 권한 필요

### 💡 참고 사항
* 인증(Auth): O 표시된 API는 헤더에 Authorization: Bearer {JWT_ACCESS_TOKEN}을 포함해야 합니다.
* 목록 조회: 모든 목록 API는 기본적으로 page, size, sort 파라미터를 지원합니다.
* 에러 응답: 요청 실패 시 각 상황에 맞는 HTTP 상태 코드와 에러 메시지를 반환합니다.
