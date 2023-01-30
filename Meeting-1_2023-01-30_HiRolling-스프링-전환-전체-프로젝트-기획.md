# 1차 미팅 회의록

23년 1월 30일 18:30 - 21:00

장소: [서초] 2층 회의실 205호

팀원: 천현우, 정솔리, 박지우

서기: 박지우

# 회의 방식

---

- 깃허브 위키에 서기가 작성한 회의록 업로드하기
- 하루에 한 번 진행 상황 공유

---

# (노드 → 스프링 전환) 롤링페이퍼 프로젝트 스프린트 기간

---

### 회의: 스프린트마다 Sprint 회고, 매일 Daily Scrum(15분정도)

1차(1/30 2/22) 목표: 스프링 API 설계 완성

- Sprint 1: 1/30 2/7 (8d)
- Sprint 2: 2/7 2/15 (8d)
- Spring 3: 2/16 2/22 (7d)

---

# 기술 스택

---

- Java 17 이상
- Spring Boot 3.0 이상
- Spring Security
- Maria DB
- JPA + Query DSL
- TDD(JUnit)
- Rest Docs(API 명세화)
- Gradle
- lombok

---

# 프로젝트 세팅(배포 테스트 후 확정)

---

- Depoly Repo
    - (기존) Client(React)
    - (기존) Server(Node)
    - (New) Server(Spring)

---

# 프로젝트 우선순위 1차

---

1. 프로젝트 세팅
2. 점검
    1. DB 명세 점검(snake-case) 점검(DB에 만들어둔 ERD랑 ERD Cloud랑 비교. 대조)
    2. API 명세(camel case)점검 + request와 DTO 불일치 해결방안 check + req/res 명세 점검
3. 카카오 로그인(Access Token + Refresh Token) + 화면(Client)
4. 개인 롤링페이퍼 생성 / 조회 + 화면(Client)
5. 개인 포스트 생성 / 조회 + 화면(Client)

---

→ 여기까지 Sprint 2 예상

# 오늘 할 일

---

- 천현우: 도커로 프로젝트 세팅하기
- 정솔리: API 명세 점검(개인, 그룹 페이퍼)
- 박지우: 개인 API 명세 점검(개인, 그룹 포스트)