| Category | Tech Stack |
| :--- | :--- |
| **Framework & Data** | ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white) ![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=flat&logo=spring&logoColor=white) |
| **Auth & Security** | ![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat&logo=springsecurity&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white) |

***
# 👥 팀 구성 (R&R)
| 이름 | 역할 |
| :--- | :--- |
| **김재광** | BE 개발 |
| **장성준** | BE 개발 |

***
<html>
<body>
<!--StartFragment--><html><head></head><body>
비교 항목 | 🏦 Session (Stateful) | 🎫 JWT (Stateless)
-- | -- | --
저장 위치 | 서버 메모리 또는 DB | 클라이언트 (토큰 내 정보 포함)
서버 부하 | 접속자 비례 메모리 사용량 증가 | 메모리 사용 안 함 (검증만 수행)
확장성 | 세션 동기화 필요 (Scale-out 불리) | 매우 용이 (Secret Key만 공유)
무효화 | 서버에서 즉시 삭제 가능 | 만료 전까지 제어 어려움 (보안 보완 필요)

</body></html><!--EndFragment-->
</body>
</html>