# Obsidian-OpenCode LLM Wiki Vault - 업무 워크플로우 하네스

> Andrej Karpathy의 LLM Wiki 패턴을 기반으로, Obsidian Vault와 OpenCode AI 에이전트를 연동한 업무 자동화 하네스입니다. 
> 다양한 조직과 사용자 목적에 맞게 수정하여 사용할 수 있는 예시 구현체를 제공합니다.

---

## 목차

- [프로젝트 개요](#프로젝트-개요)
  - [LLM Wiki란](#llm-wiki란)
  - [이 하네스의 목적](#이-하네스의-목적)
- [예시 조직 (커스터마이징 참조)](#예시-조직-커스터마이징-참조)
- [Vault 구조](#vault-구조)
- [사용 방법](#사용-방법)
  - [1. Obsidian 설정](#1-obsidian-설정)
  - [2. OpenCode 에이전트 설정](#2-opencode-에이전트-설정)
  - [3. 업무 워크플로우](#3-업무-워크플로우)
- [폴더별 사용 가이드](#폴더별-사용-가이드)
  - [Tasks - 업무 추적](#tasks---업무-추적)
  - [Memo - 일지/보고서/메일 초안](#memo---일지보고서메일-초안)
  - [Documents - SOP/관리 문서](#documents---sop관리-문서)
  - [Template - 템플릿](#template---템플릿)
  - [Dashboard - 현황판](#dashboard---현황판)
- [네이밍 규칙](#네이밍-규칙)
- [링크 방식](#링크-방식)
- [스킬(Skill) 안내](#스킬skill-안내)
- [Git 관리](#git-관리)
- [필수/선택 플러그인](#필수선택-플러그인)

---

## 프로젝트 개요

이 Vault는 Andrej Karpathy(Arundrej Karpathy의 LLM Wiki 패턴을 바탕으로, Obsidian과 OpenCode AI를 결합한 업무 워크플로우 자동화의 예시를 제공합니다. 

### LLM Wiki란

LLM Wiki는 Andrej Karpathy가 제안한 지식 베이스 관리 패턴으로, 다음과 같은 핵심 concepts를 가집니다:

| 개념 | 설명 |
|------|------|
| **소스 레이어** | 사람이 큐레이션한 원본 자료 (불변) |
| **위키 레이어** | LLM이 작성하고 사람이 읽는 지식 집적체 |
| **스키마 레이어** | LLM의 행동을 정의하는 설정 파일 (SCHEMA.md 등) |

RAG(검색 증강 생성) 대신, 구조화된 마크다운 파일에 지식을 컴파일해 두고 에이전트가 직접 읽고 유지관리합니다. 쿼리할 때마다 임베딩 드리프트나 청크 경계 오류가 발생할 위험이 없습니다.

> 더 많은 정보: [Karpathy의 LLM Wiki Gist](https://github.com/karpathy/llm-wiki)

### 이 하네스의 목적

이 프로젝트는 Karpathy의 LLM Wiki 패턴을 실제 Obsidian + OpenCode 환경에서 구현한 **예시**입니다. 다음을 위해 사용할 수 있습니다:

- **개인 지식 관리**: 읽은 자료, 공부한 내용, 아이디어를 구조화된 위키로 축적
- **조직 업무 관리**: 예시 조직을 자신의 조직으로替换하여 업무 체계 구축
- **에이전트 커스터마이징**: OpenCode 에이전트의 스킬을 조직별 맞춤 설정
- **학습 프로젝트**: LLM Wiki 개념과 Obsidian-OpenCode 연동을 체험

> 이 README와 스킬 파일들은 테크노비즈라는 예시 조직용으로 작성되었지만, 모든 내용을 자신의 목적에 맞게 수정·보완할 수 있습니다.

### 기술 스택

- **노트 앱:** Obsidian
- **에이전트:** OpenCode AI (`@opencode-ai/plugin`)
- **모델:** `vllm/qwen3.6-35b` (로컬 배포)
- **플러그인:** Tasks, Dataview (Community Plugins)
- **버전 관리:** Git

---

## 예시 조직 (커스터마이징 참조)

> 이 Vault에 사용된 조직 정보는 **예시**입니다. 자신의 조직 정보로 교체해야 합니다.

### 테크노비즈 (TECHBIZ) - 기술전략본부 (예시)

| 직급 | 담당자 | 부서 |
|------|--------|------|
| 본부장 (CTO) | 김철수 | 전체 업무 총괄 |
| 전략기획팀장 | 이영희 | 기획 및 컨설팅 |
| 개발운영팀장 | 박진우 | 클라우드 및 개발 |
| 데이터분석팀장 | 정수진 | BI 및 머신러닝 |
| 보안관리팀장 | 한지민 | 정보보호 및 ISMS |

### 팀별 주요 역할 (예시)

| 팀 | 주요 업무 |
|----|----------|
| **전략기획팀** | IT 컨설팅 전략 수립, 고객사 요구사항 분석, 프로젝트 일정 관리, 시장 동향 분석 |
| **개발운영팀** | 클라우드 기반 솔루션 개발, CI/CD 파이프라인, 마이크로서비스 아키텍처, 성능 최적화 |
| **데이터분석팀** | BI 대시보드 구축, 머신러닝 모델 개발, 데이터 파이프라인, 고객 행동 분석 |
| **보안관리팀** | ISMS 구축, 보안 취약점 진단, 접근 권한 관리, 보안 교육 |

> **커스터마이징 방법**: 조직 정보를 교체하려면 다음 파일을 수정하세요.
> - `.opencode/agent/techbiz.md` - 조직 구조 및 업무 설명
> - `.opencode/skills/info/SKILL.md` - 조직 정보 스킬
> - `README.md` - 이 파일의 조직 구성 섹션

---

## Vault 구조

```
.
├── .obsidian/              # Obsidian 설정 (Git 제외)
├── .opencode/              # OpenCode AI 설정 및 스킬
│   ├── agent/
│   │   └── techbiz.md      # 에이전트 지침 (커스터마이징 가능)
│   ├── skills/             # 워크플로우 스킬 모음
│   │   ├── SKILL.md        # 루트 스킬 (하위 스킬 인덱스)
│   │   ├── tasks-management/SKILL.md
│   │   ├── memo-writing/SKILL.md
│   │   ├── sop-lookup/SKILL.md
│   │   ├── report-writing/SKILL.md
│   │   ├── naming-rules/SKILL.md
│   │   ├── info/SKILL.md
│   │   └── logs/SKILL.md
│   ├── package.json        # OpenCode 의존성
│   └── package-lock.json
├── Tasks/                  # 업무 추적 파일 (태그 기반 관리)
├── Memo/                   # 일지 / 보고서 / 메일 초안
├── Template/               # Obsidian 템플릿
│   ├── 개발 tasks.md       # 개발 관련 Tasks 템플릿
│   └── 일반 tasks.md       # 일반 업무 Tasks 템플릿
├── Documents/              # SOP / 관리 문서 (Git 제외)
│   ├── TB SOP/             # SOP 문서집 (TB-XXX-NNN 형식)
│   │   ├── TB-OPS-001 기술전략본부 운영 매뉴얼.md
│   │   ├── TB-INF-001 시스템 아키텍처 가이드.md
│   │   ├── TB-SEC-001 보안 관리 가이드.md
│   │   └── TB-DR-001 재해복구 매뉴얼.md
│   └── Management/         # 관리 문서
│       └── 부서 업무 분장.md
├── Dashboard.md            # Dataview 기반 현황판
├── AGENT.md                # 레거시 에이전트 지침 (techbiz.md 참조)
├── opencode.json           # OpenCode 메인 설정
└── README.md               # 이 파일
```

> **커스터마이징 팁**: 폴더 구조를 수정하려면 `.opencode/agent/techbiz.md` 및 `.opencode/skills/SKILL.md`도 함께 업데이트하세요.

---

## 사용 방법

### 1. Obsidian 설정

#### 필수 플러그인 설치

Obsidian Community Plugins에서 다음을 설치하세요:

| 플러그인 | 용도 |
|---------|------|
| **Tasks** | 체크박스 기반 업무 추적, 상태 관리 |
| **Dataview** | 자동화된 업무 현황판 (Dashboard) 생성 |

#### 선택 플러그인

| 플러그인 | 용도 |
|---------|------|
| **Kanban** | 업무 보드 시각화 |
| **Templater** | 템플릿 자동화 |

#### 설정 파일

- `.obsidian/app.json` - 기본 앱 설정
- `.obsidian/appearance.json` - 테마 및 스타일
- `.obsidian/core-plugins.json` - 핵심 플러그인 설정
- `.obsidian/community-plugins.json` - 커뮤니티 플러그인 목록
- `.obsidian/workspace.json` - 레이아웃 및 창 배치

### 2. OpenCode 에이전트 설정

#### 에이전트 실행

OpenCode를 실행하면 `techbiz` 에이전트가 자동으로 로드됩니다.

```bash
opencode
```

에이전트는 `.opencode/agent/techbiz.md`와 `.opencode/skills/SKILL.md`를 기반으로 다음을 처리합니다:

- Tasks 생성 및 상태 관리
- Memo 작성 (회의록, 보고서, 메일 초안)
- SOP 문서 조회
- 보고서 작성 (비교 분석, 솔루션 조사)
- Logs 자동 기록

#### 커스터마이징 (에이전트 설정)

에이전트를 자신의 목적에 맞게 수정하려면:

1. **에이전트 지침 수정**: `.opencode/agent/techbiz.md` - 역할, 조직 정보, 시스템 프롬프트 변경
2. **에이전트 이름 변경**: `opencode.json`의 `default_agent` 및 `agent.techbiz` 섹션 수정
3. **모델 변경**: `opencode.json`의 `model` 필드 변경 (예: `anthropic/claude-3.5-sonnet`, `openai/gpt-4o` 등)

#### 설정 파일

- `opencode.json` - 모델, 에이전트, 권한 설정
- `.opencode/agent/techbiz.md` - 에이전트 지침 및 조직 정보

### 3. 업무 워크플로우

#### Tasks 생성 → 진행 → 완료

```
1. Tasks 폴더에 파일 생성 (템플릿 사용)
2. Frontmatter 설정 (Status, Priority, due, tags)
3. Todo list 작성 (#task 태그 추가)
4. 진행 중: Status를 "doing"으로 변경
5. 완료: Status를 "done"으로 변경 → Archieve 폴더로 이동
```

#### Memo 작성

```
1. Memo 폴더에 파일 생성
2. 파일명 규칙 적용 (YYYY-MM-DD.md 또는 목적_상세_YYYYMMDD.md)
3. 본문 작성 (회의록, 보고서, 메일 초안 등)
4. ## Logs 섹션에 작성 일시 기록
```

#### 보고서 작성

```
1. Memo 폴더에 파일 생성
2. Frontmatter에 Priority, due, tags 기록 (Status 제외)
3. Executive Summary로 핵심 내용 먼저 기술
4. ## 관련문서, ## Logs 섹션 추가
```

---

## 폴더별 사용 가이드

### Tasks - 업무 추적

업무 항목을 추적하고 관리하는 폴더입니다.

#### 커스터마이징 가이드

Tasks 폴더의 목적은 조직의 업무 체계에 맞춰 조정합니다. 예를 들어:

| 사용 사례 | 커스터마이징 포인트 |
|-----------|-------------------|
| 개인 공부 | category 태그를 "공부", "읽기", "프로젝트"로 변경 |
| 프로젝트 관리 | due 날짜, 우선순위, 담당자 필드 추가 |
| 버그 추적 | Status 값을 "bug-fix", "in-review" 등 추가 |

#### 카테고리 태그 (예시)

| 업무 유형 | category 태그 |
|----------|--------------|
| 개발 관련 | `development` |
| 계약/예산 관련 | `계약` |
| 교육/홍보 관련 | `교육` |
| 조사, 기획 | `기획` |
| 인증/보안/규제 관련 | `인증` |
| 기타 사무 업무 | `기타` |

#### 상태 값

| 상태 | 의미 |
|------|------|
| `todo` | 아직 시작하지 않은 업무 |
| `doing` | 진행 중인 업무 |
| `done` | 완료된 업무 |
| `reopen` | 재개 필요한 업무 |

#### 완료된 Tasks 보관

- `Status: done`인 파일은 `Archieve/` 폴더로 이동
- 이동 시 `## Logs`에 일시와 사유 기록
- 예: `Tasks/AI_솔루션_비교_분석.md` → `Archieve/AI_솔루션_비교_분석.md`

#### 템플릿

| 유형 | 템플릿 파일 |
|------|------------|
| 개발 관련 | `Template/개발 tasks.md` (Server, Gitlab, URL 필드 포함) |
| 일반 업무 | `Template/일반 tasks.md` |

### Memo - 일지/보고서/메일 초안

업무 관련 기록을 남기는 폴더입니다.

#### 커스터마이징 가이드

Memo 폴더는 LLM Wiki 패턴의 **위키 레이어** 역할을 합니다:

1. **원본 자료 큐레이션**: 읽은 자료의 핵심 내용을 Memo에 요약·구조화
2. **지식 축적**: 관련 Memo 간 위키링크로 연결하여 지식 그래프 구축
3. **정기 정제**: 주기적으로 유사한 Memo를 통합하고 지식이 진화하도록 유지

#### 파일명 규칙

| 유형 | 형식 | 예시 |
|------|------|------|
| 날짜 기반 | `YYYY-MM-DD.md` | `2026-05-18.md` |
| 작업 기반 | `목적_상세_YYYYMMDD.md` | `AI_플랫폼_도입_회의록_20260518.md` |
| 주간업무보고 | `주간업무보고_YYYY-MM-DD.md` | `주간업무보고_2026-05-15.md` |

#### 작성 항목

- 회의록
- 보고서
- 메일 초안
- 업무일지
- 조사 결과

#### 공통 규칙

- 문서 수정 시 `## Logs` 항목에 일시와 변경 내용 기록
- 관련문서 링크는 `## 관련문서` 섹션에 기록

### Documents - SOP/관리 문서

표준운영절차와 관리 문서를 보관하는 폴더입니다. **읽기 전용**입니다.

#### 커스터마이징 가이드

Documents 폴더는 LLM Wiki 패턴의 **소스 레이어**에 해당합니다:

- 읽기 전용 원본 자료를 보관
- 조직의 공식 문서, 매뉴얼, 가이드를 저장
- Git에서 제외하여 개인 설정과 분리

#### SOP 문서 (예시)

| 문서번호 | 문서명 |
|---------|--------|
| TB-OPS-001 | 기술전략본부 운영 매뉴얼 |
| TB-INF-001 | 시스템 아키텍처 가이드 |
| TB-SEC-001 | 보안 관리 가이드 |
| TB-DR-001 | 재해복구 매뉴얼 |

#### SOP 인용 규칙

- 위키링크: `[[Documents/TB SOP/TB-OPS-001 기술전략본부 운영 매뉴얼]]`
- 문서번호 표기: `[TB-OPS-001]` 형식
- Logs 확인 후 최신 버전 사용

#### 관리 문서

- `Documents/Management/부서 업무 분장.md` - 구성원별 담당 업무

### Template - 템플릿

Tasks 파일 생성 시 사용하는 템플릿입니다.

| 템플릿 | 용도 |
|--------|------|
| `개발 tasks.md` | 개발 관련 Tasks (Server, Gitlab, URL 필드 포함) |
| `일반 tasks.md` | 일반 업무 Tasks |

### Dashboard - 현황판

루트 디렉토리의 `Dashboard.md`는 Dataview 쿼리를 통해 실시간 업무 현황을 보여줍니다.

#### 주요 섹션

- 현재 진행 중인 작업 (Status != "done")
- 높은 우선순위 작업 (Priority = "High")
- 이번 주 마감 작업
- 완료된 작업 (최근 10건)
- 카테고리별 작업 현황
- 최근 업데이트된 Memo

---

## 네이밍 규칙

| 항목 | 형식 | 예시 |
|------|------|------|
| Tasks 파일명 | 한글 | `주문_에러_분석.md` |
| Memo 파일명 (날짜) | `YYYY-MM-DD.md` | `2026-05-18.md` |
| Memo 파일명 (작업) | `목적_상세_YYYYMMDD.md` | `플랫폼_리팩토링_회의록_20260518.md` |
| 주간업무보고 | `주간업무보고_YYYY-MM-DD.md` | `주간업무보고_2026-05-15.md` |
| SOP 문서명 | `TB-XXX-NNN 문서명.md` | `TB-OPS-001 기술전략본부 운영 매뉴얼.md` |
| 첨부파일 | `원본명_YYYYMMDD.확장자` | `보고서_20260518.pdf` |

> **커스터마이징**: 조직 명칭이나 문서 번호 체계에 맞게 변경하세요.

---

## 링크 방식

| 유형 | 형식 | 예시 |
|------|------|------|
| Obsidian 위키링크 | `[[파일명]]` | `[[Tasks/AI_솔루션_비교_분석]]` |
| 첨부 링크 (이미지) | `![[파일명]]` | `![[media/image1.png]]` |
| 외부 URL | 전체 URL | `https://example.com` |

---

## 스킬(Skill) 안내

OpenCode 에이전트는 7개의 하위 스킬로 구성된 워크플로우 시스템을 사용합니다. 이 스킬들은 Karpathy의 LLM Wiki 스키마 레이어에 해당하며, 에이전트의 행동을 정의합니다.

### 모든 스킬은 커스터마이징 가능합니다!

아래 설명을 읽고 자신의 조직/목적에 맞게 수정하세요.

| 스킬명 | 설명 | 파일 | 커스터마이징 포인트 |
|--------|------|------|-------------------|
| **tasks-management** | Tasks 카테고리, 파일 생성, 상태 관리, Dataview | `.opencode/skills/tasks-management/SKILL.md` | 카테고리, 상태 값, 템플릿 규칙 |
| **memo-writing** | Memo 파일 명명, 회의록/보고서/메일 초안 작성 | `.opencode/skills/memo-writing/SKILL.md` | 파일명 규칙, 작성 항목, 문서 형식 |
| **sop-lookup** | SOP 문서 위치 및 조회 규칙 | `.opencode/skills/sop-lookup/SKILL.md` | 문서 저장 위치, 인용 형식 |
| **report-writing** | 보고서 공통/비교분석/솔루션 조사 작성 | `.opencode/skills/report-writing/SKILL.md` | 보고서 구조, 조사 항목, 분석 방식 |
| **naming-rules** | 링크 방식 및 파일 네이밍 규칙 | `.opencode/skills/naming-rules/SKILL.md` | 네이밍 규칙, 링크 형식 |
| **info** | 조직 정보, 주의사항, Vault 구조 | `.opencode/skills/info/SKILL.md` | 조직 구조, 역할, 업무 설명 |
| **logs** | Git diff 기반 Logs 자동 작성·갱신 | `.opencode/skills/logs/SKILL.md` | Logs 형식, Git 규칙 |

### 스킬 수정 방법

1. `.opencode/skills/<스키름>/SKILL.md` 파일 직접 편집
2. 스킬의 `description` 필드에서 조직명/목적 변경
3. 스킬 내 규칙을 조직별 업무 flow에 맞게 조정

---

## Git 관리

### 제외 폴더

다음 폴더는 Git 관리에서 제외됩니다 (`.gitignore` 참조):

| 폴더 | 이유 |
|------|------|
| `.obsidian/` | 사용자별 설정 |
| `Documents/Management/Server/` | 서버 관련 민감 정보 |
| `**/attachments/**` | 첨부 파일 (중복 방지) |
| `.opencode/node_modules/` | 패키지 의존성 |

### Logs 자동 기록

`logs` 스킬은 Git diff를 분석하여 `## Logs` 섹션을 자동 생성합니다.

```
1. 노트 파일명 입력 → 파일 경로 탐색
2. 마지막 vault backup 커밋 찾기
3. git diff로 변경사항 분석 (추가/삭제/수정)
4. 기존 Logs와 중복 제거
5. Logs 섹션에 새 항목 삽입
```

---

## 필수/선택 플러그인

### 필수 플러그인

| 플러그인 | 용도 |
|---------|------|
| **Tasks** | 체크박스 기반 업무 추적, 상태 관리, Global Filter |
| **Dataview** | 자동화된 업무 현황판 (Dashboard) 생성 |

### 선택 플러그인

| 플러그인 | 용도 |
|---------|------|
| **Kanban** | 업무 보드 시각화 |
| **Templater** | 템플릿 자동화 |

---

## 작성 규칙

1. **언어:** 모든 출력은 한글 우선 (중국어/일본어 금지)
2. **한자 사용 금지:** 한글 또는 영어로만 작성
3. **Logs 기록:** 문서 수정 시 `## Logs` 섹션에 일시와 변경 내용 기록
4. **관련문서:** 문서 하단에 `## 관련문서` 섹션에 위키링크 기록
5. **Frontmatter:** `tags` 필드는 `#` 접두사 없이 기록

---

## 버전 이력

| 버전 | 일자 | 변경 내용 |
|------|------|----------|
| 1.0 | 2026-05-18 | 초안 작성 |

---

## 관련 문서

- `[[Documents/TB SOP/TB-OPS-001 기술전략본부 운영 매뉴얼]]`
- `[[Documents/Management/부서 업무 분장]]`
- `.opencode/agent/techbiz.md` - 에이전트 지침
