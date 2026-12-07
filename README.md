<div align="center">

# 안녕하세요, 백엔드 개발자 최진영입니다 👋

**사용자가 체감하는 속도와 안정성을 만드는 Java 백엔드 개발자**

커머스 · 대국민 서비스를 개발·운영하며 쌓은 5년의 경험으로,<br/>
직접 서비스를 만들고 개선하는 일을 좋아합니다.

<a href="https://mini-hawthorn-6e0.notion.site/DailyDevInsight-RSS-AI-3b8806eb2ec081d6be8fd464578b8f4e"><img src="https://img.shields.io/badge/Portfolio-000000?style=flat&logo=notion&logoColor=white" /></a> <a href="mailto:ggozxc@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white" /></a>

</div>

---

### 💪 What I Do Well

**⚡ 느린 걸 빠르게**
- 외부 데이터 수집 파이프라인을 **멀티스레드 구조로 재설계 → 처리 시간 3일 → 1시간 이내**, 사용자에게 최신 데이터를 더 빨리 제공
- 대량 데이터 조회 지연을 **SQL 구조 개선·튜닝**으로 해결

**🛒 커머스 서비스 경험**
- 커머스 플랫폼의 **상품·이벤트·기획전 통합 검색** 개발
- 정렬·필터, **인기검색어·연관검색어·추천** 등 사용자 탐색 경험을 높이는 기능 구현

**🧩 오래 쓸 수 있는 코드**
- 페이지마다 제각각이던 공통 로직을 **컴포넌트로 통합**해 수정 범위와 롤백을 줄임
- DB 직접 조회 구조를 **REST API 연동 구조로 전환**해 성능과 확장성 개선

**🛡 오픈 이후까지 책임지는 운영**
- 서비스 오픈 후 장애 대응, **JDK 보안 취약점 패치**, 빌드 환경 업그레이드 운영 반영
- 챗봇 질의 **개인정보 마스킹** 연동, Linux 서버 로그 분석·장애 원인 추적

---

### 🛠 Tech Stack

**Backend**<br/>
<img src="https://img.shields.io/badge/Java-000000?style=flat&logo=openjdk&logoColor=white" /> <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat&logo=springboot&logoColor=white" /> <img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat&logo=springsecurity&logoColor=white" /> <img src="https://img.shields.io/badge/JPA-59666C?style=flat&logo=hibernate&logoColor=white" /> <img src="https://img.shields.io/badge/QueryDSL-2C3E50?style=flat" /> <img src="https://img.shields.io/badge/MyBatis-DC382D?style=flat" />

**Data**<br/>
<img src="https://img.shields.io/badge/Oracle-F80000?style=flat&logo=oracle&logoColor=white" /> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white" /> <img src="https://img.shields.io/badge/MariaDB-003545?style=flat&logo=mariadb&logoColor=white" /> <img src="https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white" />

**Infra & Tools**<br/>
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=000" /> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white" /> <img src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white" />

**Certificates** · 정보처리기사 · SQLD

---

### 📌 Projects

#### 📰 [Daily Dev Insight](https://github.com/cjy-code/Daily-Dev-Insight) — 기획부터 운영 설계까지 혼자 만든 AI 개발 인사이트 서비스
> 개발 뉴스를 RSS로 자동 수집하고, OpenAI API로 "오늘의 개발 트렌드"와 일일 학습 콘텐츠를 생성해 제공하는 서비스

`Java 21` `Spring Boot 3.2` `Spring Security` `Spring Data JPA` `Oracle` `Redis` `OpenAI API` `Docker`

**사용자 기능** · 키워드·기간 검색, 좋아요·북마크, 댓글·대댓글, 마이페이지<br/>
**운영 기능** · 관리자 대시보드, 크롤링 스케줄·이력, 프롬프트 템플릿 관리, 통계

**서비스를 만들며 고민한 것**
- 🔁 **DB 커넥션 보호** — 외부 RSS 요청이 트랜잭션 안에서 실행돼 커넥션을 오래 점유하던 구조를 **외부 I/O와 저장 트랜잭션으로 분리**
- 💸 **장애 시 비용 폭주 방지** — AI 예약 생성 실패 시 매분 재시도되며 OpenAI 호출이 반복되던 문제를 **다음 예약 시점까지 대기**하도록 수정
- 🔐 **크롤러 보안** — 내부망 IP 차단, 리다이렉트마다 재검증, DOCTYPE·외부 엔티티 차단으로 **SSRF/XXE 방어**
- 👀 **권한 설계** — 데모 방문자용 열람 전용 **ADMIN_VIEWER** 권한을 추가하고, 화면이 아닌 **Spring Security 서버 단에서 차단** + 권한별 테스트로 검증
- 🚀 **캐시 전략** — 피드·인기글·통계에 **데이터 성격별 TTL(90초~20분)** Redis 캐시, 콘텐츠 변경 시 무효화
- ✅ **운영 흐름** — AI 생성 결과를 바로 게시하지 않고 **관리자 검토 후 저장**하도록 CMS 설계

📎 [문제 해결 사례](https://github.com/cjy-code/Daily-Dev-Insight/blob/main/docs/portfolio/problem-solving.md) · [아키텍처·ERD](https://github.com/cjy-code/Daily-Dev-Insight/blob/main/docs/portfolio/architecture.md) · [시연 화면](https://github.com/cjy-code/Daily-Dev-Insight/blob/main/docs/portfolio/demo.md)
