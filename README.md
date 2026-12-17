<div align="center">

![Jhsysng · Backend Engineer · DevOps](https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,100:0369A1&height=175&section=header&text=Jhsysng&fontSize=46&fontColor=FFFFFF&fontAlignY=34&desc=Backend%20Engineer%20%20%2F%20%20DevOps&descAlignY=57&descSize=18)

### 안녕하세요, 백엔드 개발자 조현성입니다 👋

Java와 Spring으로 매장의 주문 접수부터 취소, 매출 집계까지 개발합니다.  
Kubernetes에 서비스를 배포하고, 운영 중 생기는 문제를 로그와 데이터로 추적합니다.

[![Email](https://img.shields.io/badge/Email-ysng1118@naver.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ysng1118@naver.com)
[![Tech Blog](https://img.shields.io/badge/Tech_Blog-Tistory-000000?style=for-the-badge&logo=tistory&logoColor=white)](https://codedatasotrage.tistory.com)

</div>

## 🏆 Highlights

| [Reinput](https://github.com/9oormthon-univ/2024_BEOTKKOTTHON_TEAM_24_BE) | [백엔드 기여 기록](https://github.com/9oormthon-univ/2024_BEOTKKOTTHON_TEAM_24_BE/pulls?q=is%3Apr+author%3AJhsysng+is%3Amerged) | [수상 이력](#awards) |
| :---: | :---: | :---: |
| **SW개발공모전 최우수상** | **Reinput PR 31건 병합** | **대회 수상 4건** |

## ⚙️ Backend & DevOps

### 주문 처리와 데이터 정합성

- **주문 자동 접수** · 결제 확정이 늦어진 주문에 한해 재시도 간격을 지수적으로 늘렸습니다. 매번 최신 주문 상태를 확인해 접수 대상에서 벗어난 주문은 다시 요청하지 않도록 했습니다.
- **부분 취소** · 제휴사마다 다른 환불액 계산 규칙을 공통 취소 절차에서 분리했습니다. 예약 주문도 환불 요율에 따라 금액을 계산한 뒤 같은 절차로 처리합니다.
- **매출 집계** · 조회 SQL **6개**에 흩어진 주문 채널 분류 기준 **3가지**를 Java enum으로 통일했습니다. QueryDSL로 채널별 매출을 조회하고 변경 전후 결과를 비교하는 테스트를 작성했습니다.
- **상품 동기화** · 상품 변경과 삭제를 처리하는 API와 Kafka Consumer를 구현했습니다. 전체 상품을 동기화할 때는 데이터를 나누어 처리합니다.

### 배포와 운영

- **Kubernetes · Docker** · Java 애플리케이션을 컨테이너 이미지로 빌드하고 Kubernetes에 배포합니다.
- **RabbitMQ · Kibana** · 메시지 브로커의 접근 정책이 바뀔 때 서비스별 로그를 조회해 연결 오류가 발생하는지 확인했습니다.
- **AWS · Jenkins** · EC2, RDS, S3, ECS, ECR을 활용해 서비스를 배포하고 Jenkins로 CI/CD 파이프라인을 구축했습니다.

## 🚀 Featured Projects

### [Reinput](https://github.com/9oormthon-univ/2024_BEOTKKOTTHON_TEAM_24_BE) · 인사이트 관리와 리마인드

**2024.03 시작** · 백엔드 설계 및 개발 · 🏆 한국스마트정보교육원 SW개발공모전 최우수상

저장해 둔 인사이트를 다시 꺼내 볼 수 있도록 [폴더 관리](https://github.com/9oormthon-univ/2024_BEOTKKOTTHON_TEAM_24_BE/pull/83), [무작위 추천](https://github.com/9oormthon-univ/2024_BEOTKKOTTHON_TEAM_24_BE/pull/85), [리마인더](https://github.com/9oormthon-univ/2024_BEOTKKOTTHON_TEAM_24_BE/pull/88)를 구현했습니다.

- DDD를 적용해 도메인을 설계하고 QueryDSL로 동적 조회 쿼리를 최적화했습니다.
- GitHub Flow 기반 협업 절차를 구축했습니다. [직접 작성해 병합된 PR 31건 보기 →](https://github.com/9oormthon-univ/2024_BEOTKKOTTHON_TEAM_24_BE/pulls?q=is%3Apr+author%3AJhsysng+is%3Amerged)

`Spring Boot` `JPA` `QueryDSL` `AWS`

### [Pipe Workshop](https://github.com/Jhsysng/pipeworkshop) · AWS DevSecOps 파이프라인

**2023.11 – 2024.01** · 인프라 설계 및 구현

- Terraform으로 AWS 인프라를 정의하고 각 역할에 필요한 권한만 부여하도록 IAM 정책을 설계했습니다.
- Lambda로 로그 처리를 자동화하고 OpenSearch로 모니터링 환경을 구축했습니다.

`AWS IAM` `Terraform` `Lambda` `OpenSearch`

### [MealBuddy](https://github.com/Jhsysng/MealBuddy_Backend) · 실시간 식사 메이트 매칭

**2024.04 – 2024.05** · 백엔드 및 실시간 채팅 개발

- WebSocket과 STOMP로 실시간 채팅을 구현하고 MongoDB에 메시지를 저장했습니다.
- 도메인 이벤트를 활용해 사용자에게 실시간 알림을 전달했습니다.

`Spring Boot` `WebSocket` `STOMP` `MongoDB`

### Pavo · 기술 서적 스캔 자동화

**개인 프로젝트 · 개발 중**

스캔한 기술 서적을 검색 가능한 PDF로 변환하는 도구를 만들고 있습니다. 본문, 코드, 도식을 구분해 처리하고 원본과 대조해 작은 첨자가 사라지거나 도식의 연결선이 끊기는 문제를 추적합니다.

`OCR` `Document Layout Analysis` `PDF`

### ER_SENTINEL · 응급실 혼잡도 알리미

Spring 기반으로 응급실 혼잡도를 알려주는 서비스를 개발했습니다.

<a id="awards"></a>

## 🏅 Awards

| 시기 | 대회 | 수상 |
| --- | --- | --- |
| 2024.07 | 한국스마트정보교육원 SW개발공모전 · Reinput | **최우수상** |
| 2024.01 | FarmSystem 2nd 경진대회 | **우수상** |
| 2023.10 | 동국공대XAI융합대 아이디어 경진대회 | **장려상** |
| 2023.08 | SW중심대학 AI 경진대회 | **SW협의회장상** |

## 🎓 Education & Activities

- **동국대학교** · 컴퓨터공학전공 (2019.02 시작)
- **구름톤 유니브 2기** · Spring 백엔드 심화 프로젝트 (2024.02 – 2024.07)
- **KITRI 화이트햇 스쿨 1기** · 보안 전문가 과정 수료, AWS DevSecOps 보안 아키텍처 설계 실습
- **동국대학교 FarmSystem 2기** · Spring 백엔드 개발 프로젝트

## 💻 Tech Stack

### Backend & Infrastructure
<div align="center">

**Backend Development**  
![Java](https://img.shields.io/badge/Java-B45309?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![JPA](https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white)
![QueryDSL](https://img.shields.io/badge/QueryDSL-0769AD?style=flat-square&logo=java&logoColor=white)

**Infrastructure**  
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)

**Database**  
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
</div>

**Messaging & Observability**  
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![Kibana](https://img.shields.io/badge/Kibana-005571?style=flat-square&logo=kibana&logoColor=white)
![OpenSearch](https://img.shields.io/badge/OpenSearch-005EB8?style=flat-square&logo=opensearch&logoColor=white)

### 👀 Interests & Learning
<div align="center">

**Infrastructure & DevOps**  
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**Security & Monitoring**  
![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=flat-square&logo=sonarqube&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

**AI/ML**  
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
</div>

### 🛠️ Tools & Collaboration
<div align="center">

**Development Tools**  
![IntelliJ IDEA](https://img.shields.io/badge/IntelliJ-000000?style=flat-square&logo=intellij-idea&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=visual-studio-code&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)

**Collaboration**  
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-000000?style=flat-square&logo=notion&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white)
![Discord](https://img.shields.io/badge/Discord-5865F2?style=flat-square&logo=discord&logoColor=white)
![Slack](https://img.shields.io/badge/Slack-4A154B?style=flat-square&logo=slack&logoColor=white)
</div>

<details>
<summary><strong>기술별 구현 경험</strong></summary>

- **Spring Security** · 인증과 인가 처리
- **JPA · QueryDSL** · 도메인 모델링과 동적 쿼리 최적화
- **MySQL · PostgreSQL** · MySQL 스키마와 인덱스 설계, PostgreSQL 기반 데이터 조회 및 변경
- **MongoDB · Redis** · 채팅 메시지 저장, 캐싱과 세션 관리
- **Logback · OpenSearch** · 애플리케이션 로그 수집과 모니터링

</details>
