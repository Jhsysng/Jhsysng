# Hyunsung Jo (조현성)

실시간 O2O 주문 연동 백엔드, 대용량 배치, 운영 장애 분석을 맡고 있는 백엔드 개발자입니다.  
외부 장애가 핵심 DB 커밋 경로로 전파되지 않도록 경계를 분리하고, 로그와 데이터로 확인된 원인만 단순하게 고칩니다.

[![Email](https://img.shields.io/badge/Email-ysng1118@icloud.com-1E293B?style=flat-square&logo=icloud&logoColor=white)](mailto:ysng1118@icloud.com) [![Tech Blog](https://img.shields.io/badge/Tech_Blog-Tistory-000000?style=flat-square&logo=tistory&logoColor=white)](https://codedatasotrage.tistory.com)

---

### What I Work On
- **거래 정합성 · 계약 분리** — 1.0/2.0 레거시 계약 분리 통합, 결제 미확정 지수 재조회, 부분취소 `BigDecimal` 단수 보정 및 중복 차단
- **비동기 장애 격리** — DB 커밋 후 경량 비영속 RabbitMQ 발행과 조회 API 기준 복구, 비동기 동의 해제 API
- **대용량 배치 부하 제어** — Oracle 주문 이력 삭제 배치 월별 분할, 사전 아카이브 검증, 리두 로그 감속 제어
- **런타임 RCA · K8s · ELK** — Pinpoint·JVM 덤프 기반 게이트웨이 지연 규명, K8s 프로브 표준화, Elasticsearch ILM 최적화

### Tech Stack

**Backend**
<p>
<img src="https://img.shields.io/badge/Java-B45309?style=flat-square&logo=openjdk&logoColor=white" /> <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" /> <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" /> <img src="https://img.shields.io/badge/Spring_Batch-6DB33F?style=flat-square&logo=spring&logoColor=white" /> <img src="https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white" /> <img src="https://img.shields.io/badge/QueryDSL-0769AD?style=flat-square" />
</p>

**Database & Messaging**
<p>
<img src="https://img.shields.io/badge/Oracle-F80000?style=flat-square" /> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" /> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" /> <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" /> <img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white" />
</p>

**Infra & CI/CD**
<p>
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" /> <img src="https://img.shields.io/badge/Istio-466BB0?style=flat-square&logo=istio&logoColor=white" /> <img src="https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white" /> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" /> <img src="https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white" /> <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" />
</p>

**Observability (ELK & APM)**
<p>
<img src="https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white" /> <img src="https://img.shields.io/badge/Kibana-005571?style=flat-square&logo=kibana&logoColor=white" /> <img src="https://img.shields.io/badge/OpenSearch-005EB8?style=flat-square&logo=opensearch&logoColor=white" /> <img src="https://img.shields.io/badge/Pinpoint-22C55E?style=flat-square" />
</p>

**Preparing**
<p>
<img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" /> <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square" /> <img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white" />
</p>

### Public Projects
- **[Reinput Content Service](https://github.com/Jhsysng/reinput-content-service)** (`2024.03 – 2025.02`) — QueryDSL 조회 API, 외부 스토리지·서비스 인터페이스 분리, GitHub Actions·AWS ECR/EC2 배포 ([PR 31건](https://github.com/9oormthon-univ/2024_BEOTKKOTTHON_TEAM_24_BE/pulls?q=is%3Apr+author%3AJhsysng+is%3Amerged) · SW개발공모전 최우수상)
- **[ER_SENTINEL](https://github.com/Jhsysng/ER_SENTINEL_CtrlCV)** (`2023.08`) — Spring 기반 응급실 혼잡도 알리미 백엔드 (SW 개발보안 경진대회)

### Background
동국대학교 컴퓨터공학전공 졸업 (`2025.08`) · 정보처리기사 · TOPCIT 518점 · TOEIC Speaking IM3

<details>
<summary>수상 및 대외 활동</summary>

- `2024.07` 한국스마트정보교육원 SW개발공모전 최우수상 (Reinput)
- `2024.02 – 2024.07` 구름톤 유니브 2기 Spring 백엔드 심화
- `2024.01` FarmSystem 2nd 경진대회 우수상
- `2023.10` 동국공대×AI융합대 아이디어 경진대회 장려상
- `2023.08` SW중심대학 AI 경진대회 SW협의회장상
- `2023` KITRI 화이트햇 스쿨 1기 수료

</details>
