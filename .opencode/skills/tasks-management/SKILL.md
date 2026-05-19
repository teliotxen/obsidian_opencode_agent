---
name: tasks-management
description: 테크노비즈 Vault의 Tasks 업무 관리 스킬. 카테고리 선택, 파일 생성, 상태 관리, Dataview Dashboard 조회 지침을 제공한다.
---

# Tasks 업무 관리 스킬

테크노비즈 Vault에서 Tasks 파일을 생성·관리·조회하기 위한 지침입니다.

---

## 1. Tasks 카테고리 선택 규칙

| 업무 유형 | category 태그 |
|---|---|
| 개발 관련 (플랫폼/앱/웹 개발, 유지보수) | `development` |
| 계약/예산 관련 | `계약` |
| 교육/홍보 관련 | `교육` |
| 조사, 기획 | `기획` |
| 인증/보안/규제 관련 | `인증` |
| 기타 사무 업무 | `기타` |

frontmatter에 `category: 태그명` 추가. 위키링크는 `Tasks/파일명` 형식 사용.

---

## 2. Tasks 파일 생성 규칙

### 2.1 템플릿 사용

- 개발 관련: `Template/개발 tasks.md` (Server, Gitlab, URL 필드 포함)
- 일반 업무: `Template/일반 tasks.md`

### 2.2 Frontmatter 양식

```yaml
---
Status: todo | doing | done | reopen
Priority: High | Medium | Low
due: YYYY-MM-DD
tags:
  - 태그1
  - 태그2
---
```

> **참고:** `Priority: High/Medium/Low`는 Tasks Plugin 내장값과 호환. Dataview로 조회 시 `priority = "High"` 형식 사용

### 2.3 Body 구조

```
## Todo list
 - [ ] 미완료 항목
 - [/] 진행중 항목 (Tasks Plugin 이모지)
 - [-] 취소 항목

## Note

## Logs (노트 가장 하단에 작성)
- YYYY-MM-DD: 변경 내용
```

### 2.4 규칙 요약

- Status 변경 시 Tasks Plugin 이모지 사용: `/` 진행중, `-` 취소
- Tags는 frontmatter 필드에서 `#` 접두사 없이 기록 (예: `tags:\n  - bi`)
- 본문 내 Obsidian 태그는 `#bi` 형식 사용
- 파일명은 한글 사용
- Todo list 항목에 `#task` 태그 추가: `- [ ] 작업내용 #task` (Tasks Plugin Global Filter용)

### 2.5 플러그인 통합

- `Status`, `Priority`, `category`는 **Dataview 플러그인**으로 처리 (Tasks Plugin이 frontmatter 필드를 직접 인식하지 않음)
- Tasks Plugin은 **inline checkbox** `- [ ] / - [x]`와 **이모지 속성**(📅🔁🆔⛔)만 인식
- Tasks Plugin 내장 우선순위: `Highest / High / Medium / None / Low / Lowest`

---

## 3. Tasks 상태 관리

- `todo`: 아직 시작하지 않은 업무
- `doing`: 진행 중인 업무
- `done`: 완료된 업무
- `reopen`: 재개 necessary한 업무

### 3.1 완료된 Tasks 보관 규칙

- `Status: done`인 Tasks 파일은 `Archieve/` 폴더로 이동
- 이동 후 `## Logs`에 이동 일시와 사유 기록 (예: `2026-05-07: Tasks 완료 → Archieve 이동`)
- 위키링크가 다른 문서에서 참조 중이면 Archieve 내 파일명 유지 (이름 변경 금지)
- 예: `Tasks/AI_솔루션_비교_분석.md` → `Archieve/AI_솔루션_비교_분석.md`

### 3.2 Dataview Dashboard 조회 규칙

Tasks 폴더에 `Dashboard.md` 파일을 생성하여 Dataview query로 업무 현황을 한눈에 확인:

```dataview
TABLE status, priority, due
FROM "Tasks"
WHERE status != "done"
SORT due ASC
```

**주요 query 예시:**

| 용도 | query |
|---|---|
| 미완료 작업 전체 | `TABLE priority, due FROM "Tasks" WHERE status != "done" SORT due ASC` |
| 높은 우선순위 | `TABLE due FROM "Tasks" WHERE priority = "High" AND status != "done"` |
| 이번 주 마감 | `TABLE FROM "Tasks" WHERE due >= date(today) AND due <= date(today) + 7 days` |
| 완료된 작업 | `TABLE category FROM "Tasks" WHERE status = "done" SORT file.mtime DESC LIMIT 10` |

**설치 전제:** Obsidian Dataview 커뮤니티 플러그인 필수 설치
