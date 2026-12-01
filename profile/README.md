<div align="center">

  # Evenu
 
**대중교통 기반 공평한 만남 장소 추천 서비스**
 
Even + Venue, 모두에게 고른 약속 장소
 
건국대학교 컴퓨터공학부 졸업프로젝트
 
</div>

---
 

## 왜 Evenu인가요?
 
"중간"이 곧 "공평"은 아닙니다. 지도상 한가운데는 한강 위일 수도 있고, 직선 거리가 같아도 노선·환승·도보 구간에 따라 누구는 20분, 누구는 1시간이 걸립니다.
 
Evenu는 거리가 아니라 **체감 이동 부담**으로 장소를 평가합니다. 출발지만 입력하면 모두가 납득할 수 있는 약속 장소와 그 주변에서 할 거리까지 한 번에 추천합니다.
 
## 주요 기능
 
- **카카오톡으로 초대:** 방장이 약속방을 만들고 링크를 공유하면, 친구들은 로그인 없이 닉네임과 출발지만 입력해 참여해요.
- **실시간 대기실:** 누가 들어왔는지, 누가 출발지를 입력했는지 새로고침 없이 바로 보여요.
- **성격이 다른 Top 3:** 이동 부담이 가장 공평한 곳, 모임 목적에 잘 맞는 곳, 가장 빨리 모이는 곳을 함께 추천해요.
- **경로와 주변 장소:** 참여자별 경로를 비교하고, 추천 장소 주변의 맛집·카페·놀거리를 확인해요.
- **확정과 공유:** 방장이 장소를 확정하면 모두의 화면에 반영되고, 결과를 카카오톡으로 공유해요.
## 추천 방식
 
1. **후보 거점:** 공공데이터(상가정보, 승하차 인원, 환승 노선)를 K-means로 군집화해 서울 주요 역 약 40곳을 미리 골라요.
2. **체감 이동시간:** 사람마다 `차내 시간 + 도보·대기·환승 가중치`로 체감 시간을 계산해요.
3. **공평성 비용:** `평균 + α × 표준편차`가 낮을수록 부담이 고르게 나뉜 장소예요.
4. **가중치 학습:** 교통 연구값으로 시작해서, A/B 장소 선택 설문 데이터로 선호 학습(로짓 선택 모형)한 값으로 교체해요.
## 시스템 구성
 
```mermaid
flowchart LR
    U[사용자<br/>모바일 · 카카오톡 인앱] --> FE[Frontend<br/>Vercel]
    FE -- REST / SSE --> BE[Backend<br/>Spring Boot]
    BE --> DB[(MySQL)]
    BE --> R[(Redis)]
    BE --> K[Kakao API<br/>로그인 · 길찾기 · 장소]
    BE -- 내부 네트워크 --> AI[AI Server<br/>FastAPI]
    AI --> L[OpenAI]
```
 
## 기술 스택
 
| 파트 | 스택 |
| :--- | :--- |
| Frontend | React, TypeScript, Vite, Tailwind CSS, Kakao Maps SDK |
| Backend | Java 17, Spring Boot, Spring Security, JPA, MySQL, Redis, SSE |
| AI | Python, FastAPI, Pydantic, pandas, scikit-learn, OpenAI API |
| Infra | Docker, Nginx, AWS EC2, Vercel |
 
## 레포지토리
 
| 레포 | 설명 |
| :--- | :--- |
| [evenu-web](https://github.com/evenu-konkuk/evenu-web) | 프론트엔드 웹앱 |
| [evenu-server](https://github.com/evenu-konkuk/evenu-server) | 백엔드 API 서버 |
| [evenu-ai](https://github.com/evenu-konkuk/evenu-ai) | 추천 엔진 AI 서버 |
 
## 팀원
 
| 이름 | 파트 | 담당 |
| :--- | :--- | :--- |
| 김도은 | Frontend | 화면 설계 및 UI 구현, 카카오맵 연동, 결과 공유 |
| 문효진 | Backend | API 서버, DB 설계, 길찾기 연동, 배포 환경 |
| 강현수 | AI | 후보 거점 클러스터링, 선호 학습, 추천 엔진 |
| 이건희 | AI | 후보 거점 클러스터링, 선호 학습, 추천 엔진 |
 
## 문서
 
- 시스템 기획서 v2.0
- 요구사항 명세서 v2.0
- AI 파트 기능 정의 및 API 명세서 v1.0
- 백엔드 API 명세서 v0.1
- DB 설계 및 ERD v1.0
 
