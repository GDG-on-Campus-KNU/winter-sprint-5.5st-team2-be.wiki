# 📋 요구사항 명세서 (Requirements)

> **프로젝트 명:** 이커머스 서비스 백엔드 (E-Commerce API)
> **개요:** 상품 탐색부터 장바구니, 쿠폰 적용, 주문/결제까지 지원하는 RESTful API 시스템입니다.

---

## 🎯 1. 기능적 요구사항 (Functional Requirements)

### 👤 1.1 회원 및 인증 (Auth & User)
- [ ] **회원가입:** 일반 유저(USER)와 관리자(ADMIN) 권한 구분 가입
- [ ] **중복 확인:** 가입 전 이메일 가용성 체크 기능
- [ ] **로그인:** JWT(Access & Refresh Token) 기반 인증 시스템 구축
- [ ] **토큰 갱신:** Refresh Token을 이용한 Access Token 재발급
- [ ] **로그아웃:** 서버 측 Refresh Token 무효화 처리
- [ ] **정보 조회:** 로그인된 사용자의 상세 프로필 조회

### 📦 1.2 상품 관리 (Product)
- [ ] **목록 조회:** 카테고리/검색어 필터링 및 최신순 등 정렬 기능
- [ ] **상세 조회:** 상품명, 가격, 설명, 재고 등 상세 데이터 반환
- [ ] **키워드 검색:** 상품명 기반의 키워드 검색 엔진 제공

### 🛒 1.3 장바구니 (Cart)
- [ ] **항목 관리:** 상품 추가, 수량 변경 및 옵션 수정 기능
- [ ] **항목 삭제:** 특정 상품 삭제, 선택 삭제, 전체 비우기 지원
- [ ] **장바구니 조회:** 담긴 상품 목록 및 실시간 총 합계 금액 계산

### 💳 1.4 주문 및 결제 (Order & Payment)
- [ ] **주문 생성:** 장바구니 데이터를 기반으로 주문서 생성
- [ ] **내역 조회:** 과거 주문 목록(Pageable) 및 주문 상세 정보 확인
- [ ] **주문 취소:** 결제 전/특정 단계에서의 주문 프로세스 중단
- [ ] **결제 승인:** 외부 PG 연동 정보를 통한 최종 결제 확정(Confirm)

### 🎫 1.5 쿠폰 시스템 (Coupon)
- [ ] **내 쿠폰함:** 사용 가능한 쿠폰 리스트 조회
- [ ] **금액 계산:** 쿠폰 적용 시 할인액 및 최종 결제액 미리보기(Preview)
- [ ] **자동 관리:** `Scheduler`를 이용한 만료 쿠폰 백그라운드 무효화

### 👑 1.6 관리자 기능 (Admin)
- [ ] **권한 제어:** 관리자 전용 API 엔드포인트 보안 설정
- [ ] **대시보드:** 시스템 현황 및 통계 데이터 확인용 엔드포인트

---

## ⚙️ 2. 비기능적 요구사항 (Non-Functional)

### 🔒 2.1 보안 (Security)
- **Spring Security:** 전역 인증/인가 필터 적용
- **JWT:** Stateless 방식의 사용자 인증 처리
- **Encryption:** `BCrypt` 등을 활용한 비밀번호 단방향 암호화 저장

### 💎 2.2 설계 및 품질
- **Standard:** RESTful API 디자인 가이드 준수
- **Response:** 공통 응답 객체(`ApiResponse<T>`)를 통한 일관된 인터페이스
- **Exception:** `GlobalExceptionHandler`를 통한 비즈니스 에러 코드 체계화
- **Docs:** Swagger(OpenAPI 3.0) 자동 문서화 연동

### 💾 2.3 데이터 정합성
- **Transaction:** `@Transactional`을 이용한 원자적 로직 처리 (주문/결제)
- **Persistence:** JPA 활용 및 `schema.sql`을 통한 데이터베이스 스키마 관리

---

## 🛠 기술 스택 (Tech Stack)
* **Framework:** Spring Boot 3.x
* **Security:** Spring Security, JWT
* **Data:** Spring Data JPA, MySQL/H2
* **Docs:** Springdoc-openapi (Swagger)

---
_최종 수정일: 2026-02-25_