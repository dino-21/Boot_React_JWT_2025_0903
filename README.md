## Boot_React_JWT_2025_0903 ##

<img width="1090" height="527" alt="15" src="https://github.com/user-attachments/assets/11287832-44f2-436f-93c0-a184da8eaffe" />


## JWT 작업환경 (Environment)

| 구분 | 사용 기술 / 버전 | 비고 |
|------|-----------------|------|
| **Backend** | Spring Boot **3.4.5** | Gradle 기반 빌드 |
| | Java **17** | JDK 17 설치 필요 |
| | Spring Security **6.4.5** | 인증/인가 처리 |
| | Spring Data JPA **3.4.5** | ORM 사용 |
| | MySQL Connector/J **9.1.0** | DB 연동 |
| | Lombok **1.18.38** | 코드 보일러플레이트 제거 |
| | JJWT **0.11.5** | JWT 토큰 생성/검증 라이브러리 |
| **Database** | MySQL **8.0** | Database: `member` |
| **Frontend** | React **18.x** | CRA or Vite 환경 |
| | React Router DOM **6.x** | 라우팅 처리 |
| | React-Bootstrap **2.x** | UI 컴포넌트 |
| | Axios **1.x** | API 통신 |
| **Build/Dev Tools** | IntelliJ IDEA 2025.1 | Backend IDE |
| | VS Code / WebStorm | Frontend IDE |
| | Babel / ESLint | React 빌드 및 린트 |
| **Token 규칙** | Algorithm: **HS256** | Secret Key ≥ 256bit(Base64 인코딩) |
| | Access Token 만료: **60분** | `application.yml`에서 설정 |
| | Header: `Authorization: Bearer <token>` | 요청 시 자동 첨부 (`axiosConfig.js`) |
