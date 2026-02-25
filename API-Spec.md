# 📑 API 명세서 (API Specification)

> **프로젝트 명:** 이커머스 서비스 (Back-end)
> **Base URL:** `http://localhost:8080`
> **인증 방식:** `Authorization: Bearer {JWT_ACCESS_TOKEN}`

---

### 🟢 1. 공통 응답 형식 (Common Response)

모든 API 응답은 아래와 같은 일관된 형식을 유지합니다.

```json
{
  "status": "SUCCESS",
  "message": "요청이 성공적으로 처리되었습니다.",
  "data": { ... }
}