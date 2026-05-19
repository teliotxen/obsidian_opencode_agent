# TechBiz Vault - 현황판

> 기술전략본부 업무 관리를 위한 Dataview 기반 대시보드

## 현재 진행 중인 작업

```dataview
TABLE status as 상태, priority as 우선순위, due as 마감일
FROM "Tasks"
WHERE status != "done"
SORT due ASC
```

## 높은 우선순위 작업

```dataview
TABLE due as 마감일
FROM "Tasks"
WHERE priority = "High" AND status != "done"
SORT due ASC
```

## 이번 주 마감 작업

```dataview
TABLE status as 상태, priority as 우선순위
FROM "Tasks"
WHERE due >= date(2026-05-18) AND due <= date(2026-05-25) AND status != "done"
```

## 완료된 작업 (최근 10건)

```dataview
TABLE category as 카테고리
FROM "Tasks"
WHERE status = "done"
SORT file.mtime DESC
LIMIT 10
```

## 카테고리별 작업 현황

```dataview
TABLE length(rows) as 수
FROM "Tasks"
WHERE status != "done"
GROUP BY category
```

## 최근 업데이트된 Memo

```dataview
TABLE file.mtime as 수정일
FROM "Memo"
SORT file.mtime DESC
LIMIT 10
```

## 관련 링크

- [[Tasks]] 작업 목록 전체 보기
- [[Documents/TB SOP]] SOP 문서집
- [[Documents/Management]] 관리 문서

## Logs
- 2026-05-18: Dashboard 생성
