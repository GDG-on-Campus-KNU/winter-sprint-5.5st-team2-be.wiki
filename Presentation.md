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
# 인증 아키텍처 설계
> ### 🛡️ 무한 확장을 위한 Stateless 인증 아키텍처
> 서버의 세션(Session) 저장 기능을 완전히 비활성화하여, 메모리를 전혀 사용하지 않는 **JWT 기반 무상태(Stateless) 아키텍처**를 구축했습니다.
> 
> * **Access Token (30분):** 매 요청 시 헤더(`Authorization: Bearer`)에 담아 전달하며, 서버는 별도 조회 없이 자체 서명을 검증합니다.
> * **Refresh Token (14일):** 보안 강화를 위해 서버 DB 저장 시 원본 대신 **SHA-256으로 해싱(단방향 암호화)**하여 저장합니다.
> * **인증 필터망:** 모든 요청은 컨트롤러 도달 전, **Security Filter**에서 유효성을 선검증하도록 설계하여 비즈니스 로직과 보안 책임을 분리했습니다.