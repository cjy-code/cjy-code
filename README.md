<div align="center">

# 안녕하세요, 백엔드 개발자 최진영입니다 👋

**낯선 도메인도 빠르게 파악하고, 느린 시스템을 빠르게 만드는 5년차 Java 백엔드 개발자**

공공 · 금융 · 커머스 등 13개 프로젝트에서 Spring 기반 백엔드를 개발하고 운영해 왔습니다.

<a href="https://mini-hawthorn-6e0.notion.site/DailyDevInsight-RSS-AI-3b8806eb2ec081d6be8fd464578b8f4e"><img src="https://img.shields.io/badge/Portfolio-000000?style=flat&logo=notion&logoColor=white" /></a> <a href="mailto:여기에-이메일"><img src="https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white" /></a>

</div>

---

### 💪 Strengths

**⚡ 성능 개선 — 숫자로 증명합니다**
- 조달 시스템 외부 연계 수집 모듈을 **멀티스레드 구조로 재설계 → 색인 시간 3일 → 1시간 이내**
- 자격 심사 시스템의 대량 데이터 조회 지연을 **SQL 구조 개선·튜닝**으로 해결

**🧩 구조 개선 — 유지보수하기 좋은 코드를 만듭니다**
- 페이지마다 제각각이던 기간 설정·목록·상세 조회 로직을 **공통 컴포넌트로 통합**해 수정 범위와 롤백을 줄임
- DB 기반 검색을 **REST API 연동 구조로 전환**해 성능과 확장성 개선

**🛡 운영 안정화 — 오픈 이후까지 책임집니다**
- 폐쇄망 운영 환경에서 장애·문의 대응, **JDK 보안 취약점 패치**와 빌드 환경(Node 12 → 16) 업그레이드 반영
- 챗봇 질의 **개인정보 마스킹** 연동, 오픈소스 취약점 분석 및 조치 계획 수립
- Linux 서버 배포·로그 분석·장애 원인 추적

**🔄 적응력 — 도메인이 바뀌어도 빠르게 성과를 냅니다**
- 대국민 서비스(국립국어원), 공공 조달, 카드사 상담 시스템, 커머스 플랫폼까지 업무 규칙과 데이터 구조를 빠르게 익혀 구현

---

### 🛠 Tech Stack

**Backend**<br/>
<img src="https://img.shields.io/badge/Java-000000?style=flat&logo=openjdk&logoColor=white" /> <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat&logo=springboot&logoColor=white" /> <img src="https://img.shields.io/badge/Spring%20MVC-6DB33F?style=flat&logo=spring&logoColor=white" /> <img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat&logo=springsecurity&logoColor=white" /> <img src="https://img.shields.io/badge/MyBatis-DC382D?style=flat" /> <img src="https://img.shields.io/badge/JPA-59666C?style=flat&logo=hibernate&logoColor=white" /> <img src="https://img.shields.io/badge/QueryDSL-2C3E50?style=flat" /> <img src="https://img.shields.io/badge/eGovFrame-005BAC?style=flat" />

**Database**<br/>
<img src="https://img.shields.io/badge/Oracle-F80000?style=flat&logo=oracle&logoColor=white" /> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white" /> <img src="https://img.shields.io/badge/MariaDB-003545?style=flat&logo=mariadb&logoColor=white" /> <img src="https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white" />

**Infra & Tools**<br/>
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=000" /> <img src="https://img.shields.io/badge/Apache%20Tomcat-F8DC75?style=flat&logo=apachetomcat&logoColor=000" /> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white" /> <img src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white" />

**Certificates** · 정보처리기사 · SQLD

---

### 📌 Projects

#### 📰 [Daily Dev Insight](https://github.com/cjy-code/Daily-Dev-Insight) — RSS 기반 AI 개발 인사이트 서비스
> 개발 뉴스를 RSS로 자동 수집하고, OpenAI API로 "오늘의 개발 트렌드"와 일일 학습 콘텐츠를 생성해 사용자 화면과 관리자 CMS로 제공

`Java 21` `Spring Boot 3.2` `Spring Security` `Spring Data JPA` `Oracle` `Redis` `OpenAI API` `Docker`

**구조** · RSS 수집(jsoup) → Oracle 저장 → AI 트렌드 요약 → 일일 지식 프롬프트에 자동 연동

**고민하고 개선한 것**
- 🔐 **보안** — 크롤링 경로 **SSRF/XXE 방어**, 비밀번호 **NoOp → BCrypt 마이그레이션**, 사용자/관리자 **보안 체인 분리**
- 🔁 **트랜잭션 설계** — 크롤링의 **DB 트랜잭션과 외부 I/O를 분리**하고 스케줄러 무한 재시도 버그 수정
- 🚀 **성능** — 사용자 조회에 **Redis 캐시** 적용, 페이지네이션·통계 캐시·**댓글 조회 인덱스** 개선
- 📝 **한계를 기록** — 다중 인스턴스 중복 방지, LLM 타임아웃·재시도 등 남은 과제를 문서로 관리

📎 [문제 해결 사례](https://github.com/cjy-code/Daily-Dev-Insight/blob/main/docs/portfolio/problem-solving.md) · [아키텍처·ERD](https://github.com/cjy-code/Daily-Dev-Insight/blob/main/docs/portfolio/architecture.md) · [시연 화면](https://github.com/cjy-code/Daily-Dev-Insight/blob/main/docs/portfolio/demo.md)
