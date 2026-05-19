# Atlassian Jira 연구 보고서

## 조사 개요
- **조사 일자:** 2025-05-18
- **조사 항목:** Jira (Atlassian) 15개 항목 상세 조사
- **출처:** Atlassian 공식 홈페이지, 신뢰 센터, 투자자 관계 페이지

---

## 1. Atlassian 회사 개요

| 항목                  | 내용                                        |
| ------------------- | ----------------------------------------- |
| **회사명**             | Atlassian Corporation Plc                 |
| **설립 연도**           | 2002년 (澳洲 시드니)                            |
| **창립자**             | Mike Cannon-Brookes, Scott Farquhar       |
| **본사**              | 호주 시드니 (George Place) + 미국 샌프란시스코         |
| **상장**              | NASDAQ: TEAM (2015년 12월 IPO)              |
| **법인 소재지**          | 2022년부터 미국 법인 (Atlassian Corporation Plc) |
| **직원 수**            | 약 13,813명 (2025년 기준), 14개국 운영             |
| **FY2025 연 매출**     | 52억 2천만 달러 (전년 대비 +20%)                   |
| **FY2025 클라우드 매출**  | 34억 5천만 달러 (전년 대비 +28%)                   |
| **고객 수**            | 30만 곳 이상, 200개국 이상                        |
| **Fortune 500 참여도** | 80% 이상 채택                                 |

**출처:**
- https://www.atlassian.com/ko/company (Atlassian 공식 한국 사이트)
- https://investors.atlassian.com (Atlassian IR)
- https://en.wikipedia.org/wiki/Atlassian

---

## 2. Jira의 핵심 기능

| 기능 | 설명 |
|------|------|
| **프로젝트 관리** | 보드, 리스트, 타임라인, 캘린더 뷰 등 다중 뷰 지원 |
| **애자릴 지원** | 스프린트, 칸반 보드, 번다운 차트 등 Scrum/Kanban 지원 |
| **이슈 추적** | 커스텀 필드, 워크플로우, 태스크 추적 |
| **자동화** | AI 기반 자동화 규칙 (Free: 월 100회, Standard: 월 1,700회, Premium: 사용자당 월 1,000회) |
| **Rovo AI** | Atlassian Intelligence 기반 AI 검색, 채팅, 에이전트 |
| **타이밍 의존성 관리** | 팀 간 계획 및 종속성 관리 (Premium 이상) |
| **보고서/대시보드** | 기본 보고서, Atlassian Analytics (Enterprise) |
| **양식(Form)** | 파트너 팀의 요청 수집 및 추적 |
| **승인 프로세스** | 사용자 지정 가능한 워크플로 승인 (Premium 이상) |
| **multi-region 데이터 보존** | 데이터 위치 지정 (Standard 이상) |
| **Jira Service Management** | ITSM, 서비스 데스크, SLA 관리 |
| **Jira Product Discovery** | 아이디어 수집 및 우선순위 지정 |

**출처:**
- https://www.atlassian.com/software/jira/features
- https://www.atlassian.com/ko/software/jira/pricing (한국어)

---

## 3. 기술 스택 및 아키텍처

| 항목 | 내용 |
|------|------|
| **백엔드** | Java, Spring Framework |
| **프론트엔드** | React, JavaScript |
| **클라우드 인프라** | AWS (Amazon Web Services) hosted |
| **아키텍처** | 마이크로서비스 기반 SaaS 클라우드 플랫폼 |
| **Atlassian Connect / Forge** | 앱 개발 프레임워크 (Connect → Forge 마이그레이션 진행 중) |
| **REST API** | v2 REST API (Jira Cloud 기준), JQL 지원 |
| **웹훅 (Webhooks)** | 이벤트 기반 실시간 알림 지원 |
| **Forge** | Cloud 앱 개발 플랫폼 (JavaScript/TypeScript 기반) |
| **Multi-region** | 미국, 유럽, 호주 등 지역별 데이터 센터 |
| **데이터 센터(Data Center)** | 사용자가 선택한 인프라에 배포 가능한 온프레미스 버전 (2029년 EoL 예정) |

**출처:**
- https://developer.atlassian.com/cloud/jira/software/architecture-overview/
- https://developer.atlassian.com/cloud/jira/platform/rest/v2/intro/
- https://aws-quickstart.s3.amazonaws.com/quickstart-atlassian-jira/doc/jira-software-data-center-on-the-aws-cloud.pdf

---

## 4. 배포 방식

| 방식 | 설명 |
|------|------|
| **Atlassian Cloud (SaaS)** | 메인 배포 방식. 완전 관리형 SaaS. 자동 업데이트, 기본 보안, SLA 제공 |
| **Data Center (Self-managed)** | 전용 인프라에 배포. 2026년 3월 30일 신규 라이선스 판매 종료, 2029년 3월 28일 지원 종료 |
| **Server (종료)** | 2021년 2월 판매 중단, 2024년 2월 지원 완전 종료 |

**Cloud의 주요 장점:**
- 지속적 기능 업데이트
- 관리 부담 없음
- 재정적으로 보장되는 SLA (Standard: 99.9%, Premium/Enterprise: 99.95%)
- 기본 제공 플랫폼 보안 및 규정 준수

**출처:**
- https://www.atlassian.com/ko/software/jira/pricing
- https://www.atlassian.com/ko/migration

---

## 5. 통합 및 API 확장성

### REST API
- **REST API v2** 제공 (Jira Cloud 기준)
- 이슈, 프로젝트, 워크플로우, 사용자, 메타데이터 등 전체 CRUD operations
- **JQL (Jira Query Language)** 검색 지원
- Rate limiting 및 OAuth 2.0 기반 인증

### 웹훅 (Webhooks)
- 실시간 이벤트 기반 알림 (issue created, updated, transitioned 등)

### Forge & Atlassian Connect
- **Forge**: React 기반 Cloud 앱 개발 프레임워크
- **Connect**: 기존 앱 생태계 (Points to Forge로 마이그레이션 진행 중)

### Atlassian Marketplace
- **5,700개 이상** 앱/앱 통합 존재
- Slack, Figma, Microsoft Teams, Zoom, Google Drive, Salesforce, Miro, GitHub 등 주요 도구와 기본 통합

### GraphQL API (Document API)
- Jira Cloud의 신규 API 형태. 구조화된 쿼리 지원

**출처:**
- https://developer.atlassian.com/cloud/jira/platform/rest/v2/intro/
- https://marketplace.atlassian.com/
- https://www.atlassian.com/software/jira/features

---

## 6. 보안 인증

| 인증/표준 | 설명 |
|-----------|------|
| **ISO/IEC 27001:2022** | 정보 보안 관리 시스템 (ISMS) 인증 - 전 세계 모든 클라우드 제품 |
| **ISO/IEC 27018:2019** | 공공 클라우드에서 PII(개인식별정보) 보호 인증 |
| **SOC 2 Type II** | 보안, 사용성, 기밀성에 대한 독립 감사 통과 |
| **FedRAMP** | 미국 공공 부문 규정 준수 (연방 정부 고객 대상) |
| **GDPR** | 유럽 일반 개인정보 보호 규정 준수 |
| **SAML / SSO** | 단일 로그인 지원 (Enterprise 이상) |
| **Atlassian Guard** | 중앙 집중식 IAM, MFA, SCIM 지원 |
| **데이터 암호화** | 전송 중 암호화 (TLS), 저장소 암호화 (AES-256) |
| **Data Residency** | 데이터 위치 지정 기능 (Standard 이상) |

**출처:**
- https://www.atlassian.com/ko/trust/data-protection
- https://www.atlassian.com/ko/trust/compliance/resources/iso27001
- https://www.atlassian.com/ko/trust/compliance

---

## 7. 가격 모델 (Jira Software 기준)

> ※ 2025년 10월부터 가격 변경 예정. 아래는 현재 기준. (1달러 ≈ 1,400원 환산)

| 플랜 | 가격 (달러/월/사용자) | 가격 (원 환산) | 주요 특징 |
|------|----------------------|---------------|-----------|
| **Free** | $0 | 무료 | 최대 10명 사용자, 2GB 저장소, 기본 기능 |
| **Standard** | $7.91 | 약 11,000원 | Rovo AI, 사용자 역할, 외부 협업, 월 1,700회 자동화, 250GB 저장소 |
| **Premium** | $14.54 | 약 20,400원 | 팀 간 계획, 승인 프로세스, 무제한 저장소, 99.9% SLA |
| **Enterprise** | 연간 contracted | 문의 | Atlassian Analytics, 고급 IAM, 무제한 자동화, 최대 150개 사이트, 99.95% SLA |

**결제:** 신용카드 (Visa, Mastercard, Amex), PayPal, 계좌이체 (연간), 수표
**할인:** 연간 구독 시 최대 17% 할인
**무료 평가판:** Standard/Premium 7일 무료

**Data Center 요금:** 문의 (엔터프라이즈 대상 자체 관리형)

**출처:**
- https://www.atlassian.com/ko/software/jira/pricing

---

## 8. 한국 시장 현황

### 한국 법인의 유무
Atlassian은 **직접적인 한국 법인(한국 지사)은 운영하지 않습니다.** instead 다음 경로로 한국 시장을 지원하고 있습니다:

### 파트너 생태계
- **Atlassian Solution Partner Program**을 통해 세계적으로 인증된 파트너들이 한국 고객을 지원
- 한국 내 Atlassian 전문 컨설팅/구축 파트너 존재 (예: 디무브 등)

### 한국 기업 고객 사례
- Atlassian은 전세계 30만 고객사 중 한국어 페이지를 자체 운영하고 있으며, 한국 기업들도 Jira/Confluence를 광범위하게 사용 중
- 주요 글로벌 기업 (NASA, Deutsche Bank, United Airlines, Bosch 등) 중 한국 사업부에서도 사용

### 파트너 디렉토리
- https://partnerdirectory.atlassian.com/ 에서 한국 지역 파트너 검색 가능
- 한국 내 Atlassian 도입을 위한 컨설팅, 교육, 구축 서비스 제공

### 시장 현황
- 한국 IT/개발 업계에서 Jira는 **事实上의 표준** 프로젝트 관리 도구
- 스타트업부터 대기업까지 광범위한 채택
- 2025년 10월부터 Cloud 요금 체계 변경 예정으로 한국 고객사들에게도 영향

**출처:**
- https://www.atlassian.com/ko/partners
- https://partnerdirectory.atlassian.com/
- https://dmove.tistory.com/entry/2025-10-atlassian-cloud-pricing-and-packaging-update

---

## 9. 한국어 지원 수준

| 항목 | 수준 |
|------|------|
| **UI 언어** | Jira 전체 UI를 한국어로 지원 (`https://www.atlassian.com/ko/software/jira`) |
| **공식 웹사이트** | 한국어 페이지 완전 지원 |
| **고객 지원** | **직접적인 한국어 고객 지원은 없음.** 영어 기준. Enterprise 고객은 우선 지원 채널 제공 |
| **문서** | 일부 문서는 한국어 제공, 대부분 영어 |
| **커뮤니티** | Atlassian Community에 한국어 사용자 존재 (국제 커뮤니티 내) |
| **로컬라이징** | 전체 UI의 매우 높은 비율이 한국어 번역됨 |

> **요약:** Atlassian은 Jira의 **프론트엔드 UI는 완벽하게 한국어로 로컬라이징**되어 있습니다. 사용자는 한국어로 로그인, 이슈 생성, 보드 관리 등 모든 작업이 가능합니다. 단, **고객 기술 지원은 영어**가 기본이며, 한국 전문 지원을 위해서는 한국 내 Solution Partner를 통한 간접 지원이 필요합니다.

**출처:**
- https://www.atlassian.com/ko/software/jira (한국어 UI 확인)
- https://support.atlassian.com/ (지원 채널)

---

## 관련문서

- **Atlassian 공식 홈페이지** - https://www.atlassian.com/ko
- **Jira 기능 페이지** - https://www.atlassian.com/ko/software/jira/features
- **Jira 가격 페이지** - https://www.atlassian.com/ko/software/jira/pricing
- **Atlassian Trust Center** - https://www.atlassian.com/ko/trust
- **Developer API 문서** - https://developer.atlassian.com/cloud/jira/platform/rest/v2/intro/
- **금융 정보 (IR)** - https://investors.atlassian.com
- **시장 파트너 디렉토리** - https://partnerdirectory.atlassian.com/
- **Wikipedia** - https://en.wikipedia.org/wiki/Atlassian
