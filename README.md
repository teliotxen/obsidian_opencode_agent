# Obsidian-OpenCode LLM Wiki Vault - Workflow Harness

> Based on Andrej Karpathy's LLM Wiki pattern, this is a workflow automation harness that combines Obsidian Vault with OpenCode AI agent.
> Provides a reference implementation that can be modified and used for various organizations and purposes.

---

## Table of Contents

- [Project Overview](#project-overview)
  - [What is LLM Wiki](#what-is-llm-wiki)
  - [Purpose of This Harness](#purpose-of-this-harness)
- [Example Organization (Customize for Your Use)](#example-organization-customize-for-your-use)
- [Vault Structure](#vault-structure)
- [Usage](#usage)
  - [1. Obsidian Setup](#1-obsidian-setup)
  - [2. OpenCode Agent Setup](#2-opencode-agent-setup)
  - [3. Workflow](#3-workflow)
- [Folder Guide](#folder-guide)
  - [Tasks - Task Tracking](#tasks---task-tracking)
  - [Memo - Logs/Reports/Email Drafts](#memo---logsreportsemail-drafts)
  - [Documents - SOP/Management Docs](#documents---sopmanagement-docs)
  - [Template - Templates](#template---templates)
  - [Dashboard - Overview Board](#dashboard---overview-board)
- [Naming Rules](#naming-rules)
- [Linking Convention](#linking-convention)
- [Skills Guide](#skills-guide)
- [Git Management](#git-management)
- [Required/Optional Plugins](#requiredrequired-optional-plugins)

---

## Project Overview

This Vault provides an example of automating business workflows by combining Obsidian with OpenCode AI, based on Andrej Karpathy's LLM Wiki pattern.

### What is LLM Wiki

LLM Wiki is a knowledge base management pattern proposed by Andrej Karpathy, with the following core concepts:

| Concept | Description |
|---------|-------------|
| **Source Layer** | Raw materials curated by humans (immutable) |
| **Wiki Layer** | Knowledge compiled by LLM and maintained by humans |
| **Schema Layer** | Configuration file that defines LLM behavior (SCHEMA.md, etc.) |

Instead of RAG (Retrieval-Augmented Generation), knowledge is compiled into structured markdown files that the agent reads and maintains directly. There's no risk of embedding drift or chunk-boundary errors on each query.

> More info: [Karpathy's LLM Wiki Gist](https://github.com/karpathy/llm-wiki)

### Purpose of This Harness

This project is an **example implementation** of Karpathy's LLM Wiki pattern in an actual Obsidian + OpenCode environment. Use it for:

- **Personal Knowledge Management**: Accumulate reading notes, study materials, and ideas into a structured wiki
- **Organizational Workflow Management**: Replace the example organization with your own to build a workflow system
- **Agent Customization**: Customize OpenCode agent skills for organization-specific settings
- **Learning Project**: Experience LLM Wiki concepts and Obsidian-OpenCode integration

> This README and skill files are written for an example organization called "TechBiz", but you can modify all content to suit your own purpose.

### Tech Stack

- **Note App:** Obsidian
- **Agent:** OpenCode AI (`@opencode-ai/plugin`)
- **Model:** `vllm/qwen3.6-35b` (local deployment)
- **Plugins:** Tasks, Dataview (Community Plugins)
- **Version Control:** Git

---

## Example Organization (Customize for Your Use)

> The organization information used in this Vault is an **example**. Replace it with your own organization's information.

### TechBiz (TECHBIZ) - Technology Strategy Division (Example)

| Title | Person | Division |
|-------|--------|----------|
| Division Head (CTO) | Kim Cheolsu | Overall operations |
| Strategy Planning Lead | Lee Younghee | Planning & Consulting |
| Development Ops Lead | Park Jinwoo | Cloud & Development |
| Data Analysis Lead | Jeong Sujin | BI & Machine Learning |
| Security Management Lead | Han Jimin | Information Security & ISMS |

### Team Responsibilities (Example)

| Team | Key Responsibilities |
|------|---------------------|
| **Strategy Planning** | IT consulting strategy, customer requirement analysis, project schedule management, market trend analysis |
| **Development Ops** | Cloud-based solution development, CI/CD pipeline, microservices architecture, performance optimization |
| **Data Analysis** | BI dashboard development, machine learning model development, data pipeline, customer behavior analysis |
| **Security Management** | ISMS implementation, security vulnerability assessment, access control, security training |

> **How to Customize**: To replace organization info, edit these files:
> - `.opencode/agent/techbiz.md` - Organization structure and responsibilities
> - `.opencode/skills/info/SKILL.md` - Info skill
> - `README.md` - This file's organization section

---

## Vault Structure

```
.
├── .obsidian/              # Obsidian settings (excluded from Git)
├── .opencode/              # OpenCode AI settings and skills
│   ├── agent/
│   │   └── techbiz.md      # Agent instructions (customizable)
│   ├── skills/             # Workflow skills collection
│   │   ├── SKILL.md        # Root skill (index of sub-skills)
│   │   ├── tasks-management/SKILL.md
│   │   ├── memo-writing/SKILL.md
│   │   ├── sop-lookup/SKILL.md
│   │   ├── report-writing/SKILL.md
│   │   ├── naming-rules/SKILL.md
│   │   ├── info/SKILL.md
│   │   └── logs/SKILL.md
│   ├── package.json        # OpenCode dependencies
│   └── package-lock.json
├── Tasks/                  # Task tracking files (tag-based management)
├── Memo/                   # Logs / Reports / Email drafts
├── Template/               # Obsidian templates
│   ├── 개발 tasks.md       # Dev-related Tasks template
│   └── 일반 tasks.md       # General Tasks template
├── Documents/              # SOP / Management docs (excluded from Git)
│   ├── TB SOP/             # SOP documents (TB-XXX-NNN format)
│   │   ├── TB-OPS-001 기술전략본부 운영 매뉴얼.md
│   │   ├── TB-INF-001 시스템 아키텍처 가이드.md
│   │   ├── TB-SEC-001 보안 관리 가이드.md
│   │   └── TB-DR-001 재해복구 매뉴얼.md
│   └── Management/         # Management docs
│       └── 부서 업무 분장.md
├── Dashboard.md            # Dataview-based overview board
├── AGENT.md                # Legacy agent instructions (see techbiz.md)
├── opencode.json           # OpenCode main config
└── README.md               # This file
```

> **Customization Tip**: If you modify the folder structure, also update `.opencode/agent/techbiz.md` and `.opencode/skills/SKILL.md`.

---

## Usage

### 1. Obsidian Setup

#### Install Required Plugins

Install the following from Obsidian Community Plugins:

| Plugin | Purpose |
|--------|---------|
| **Tasks** | Checkbox-based task tracking, status management |
| **Dataview** | Automated overview board (Dashboard) generation |

#### Optional Plugins

| Plugin | Purpose |
|--------|---------|
| **Kanban** | Board visualization |
| **Templater** | Template automation |

#### Configuration Files

- `.obsidian/app.json` - Basic app settings
- `.obsidian/appearance.json` - Theme and style
- `.obsidian/core-plugins.json` - Core plugin settings
- `.obsidian/community-plugins.json` - Community plugin list
- `.obsidian/workspace.json` - Layout and window arrangement

### 2. OpenCode Agent Setup

#### Running the Agent

When you run OpenCode, the `techbiz` agent loads automatically.

```bash
opencode
```

The agent handles the following based on `.opencode/agent/techbiz.md` and `.opencode/skills/SKILL.md`:

- Task creation and status management
- Memo writing (meeting notes, reports, email drafts)
- SOP document lookup
- Report writing (comparative analysis, solution research)
- Automatic Logs recording

#### Customizing the Agent

To customize the agent for your own purpose:

1. **Edit agent instructions**: `.opencode/agent/techbiz.md` - Change role, organization info, system prompt
2. **Rename agent**: Modify `default_agent` and `agent.techbiz` section in `opencode.json`
3. **Change model**: Change the `model` field in `opencode.json` (e.g., `anthropic/claude-3.5-sonnet`, `openai/gpt-4o`, etc.)

#### Configuration Files

- `opencode.json` - Model, agent, and permission settings
- `.opencode/agent/techbiz.md` - Agent instructions and organization info

### 3. Workflow

#### Task Creation → Progress → Completion

```
1. Create file in Tasks folder (use templates)
2. Set frontmatter (Status, Priority, due, tags)
3. Write todo list (add #task tags)
4. In progress: Change Status to "doing"
5. Completed: Change Status to "done" → Move to Archieve folder
```

#### Memo Writing

```
1. Create file in Memo folder
2. Apply naming rules (YYYY-MM-DD.md or purpose_detail_YYYYMMDD.md)
3. Write content (meeting notes, reports, email drafts, etc.)
4. Record creation timestamp in ## Logs section
```

#### Report Writing

```
1. Create file in Memo folder
2. Record Priority, due, tags in frontmatter (exclude Status)
3. Start with Executive Summary
4. Add ## 관련문서, ## Logs sections
```

---

## Folder Guide

### Tasks - Task Tracking

A folder for tracking and managing work items.

#### Customization Guide

The Tasks folder purpose should be adjusted to fit your organization's workflow. For example:

| Use Case | Customization Point |
|----------|-------------------|
| Personal study | Change category tags to "study", "reading", "project" |
| Project management | Add due date, priority, assignee fields |
| Bug tracking | Add Status values like "bug-fix", "in-review" |

#### Category Tags (Example)

| Work Type | category tag |
|-----------|-------------|
| Development | `development` |
| Contract/Budget | `계약` |
| Education/Promotion | `교육` |
| Research, Planning | `기획` |
| Certification/Security/Regulation | `인증` |
| Other admin | `기타` |

#### Status Values

| Status | Meaning |
|--------|---------|
| `todo` | Not yet started |
| `doing` | In progress |
| `done` | Completed |
| `reopen` | Needs re-opening |

#### Completed Tasks Archive

- Files with `Status: done` are moved to `Archieve/` folder
- When moving, record timestamp and reason in `## Logs`
- Example: `Tasks/AI_솔루션_비교_분석.md` → `Archieve/AI_솔루션_비교_분석.md`

#### Templates

| Type | Template File |
|------|-------------|
| Development | `Template/개발 tasks.md` (includes Server, Gitlab, URL fields) |
| General | `Template/일반 tasks.md` |

### Memo - Logs/Reports/Email Drafts

A folder for leaving work-related records.

#### Customization Guide

The Memo folder serves as the **Wiki Layer** in Karpathy's LLM Wiki pattern:

1. **Curate raw materials**: Summarize and structure key points from reading materials into Memo
2. **Accumulate knowledge**: Connect related Memos with wiki-links to build a knowledge graph
3. **Regular review**: Periodically merge similar Memos and keep knowledge evolving

#### Naming Rules

| Type | Format | Example |
|------|--------|---------|
| Date-based | `YYYY-MM-DD.md` | `2026-05-18.md` |
| Task-based | `purpose_detail_YYYYMMDD.md` | `AI_Platform_Meeting_Notes_20260518.md` |
| Weekly Report | `WeeklyReport_YYYY-MM-DD.md` | `WeeklyReport_2026-05-15.md` |

#### Writing Items

- Meeting notes
- Reports
- Email drafts
- Work logs
- Research results

#### Common Rules

- Record timestamp and changes in `## Logs` when modifying documents
- Record related document links in `## 관련문서` section

### Documents - SOP/Management Docs

A folder for storing Standard Operating Procedures and management documents. **Read-only**.

#### Customization Guide

The Documents folder corresponds to the **Source Layer** in Karpathy's LLM Wiki pattern:

- Store read-only raw materials
- Save official organizational documents, manuals, and guides
- Exclude from Git to separate from personal settings

#### SOP Documents (Example)

| Doc Number | Document Name |
|------------|-------------|
| TB-OPS-001 | Technology Strategy Division Operations Manual |
| TB-INF-001 | System Architecture Guide |
| TB-SEC-001 | Security Management Guide |
| TB-DR-001 | Disaster Recovery Manual |

#### SOP Citation Rules

- Wiki-link: `[[Documents/TB SOP/TB-OPS-001 기술전략본부 운영 매뉴얼]]`
- Doc number notation: `[TB-OPS-001]` format
- Always check Logs before use for latest version

#### Management Docs

- `Documents/Management/부서 업무 분장.md` - Member responsibility allocation

### Template - Templates

Templates used for creating Tasks files.

| Template | Purpose |
|----------|---------|
| `개발 tasks.md` | Development-related Tasks (includes Server, Gitlab, URL fields) |
| `일반 tasks.md` | General Tasks |

### Dashboard - Overview Board

The `Dashboard.md` file in the root directory shows real-time task overview through Dataview queries.

#### Key Sections

- Currently in-progress tasks (Status != "done")
- High-priority tasks (Priority = "High")
- Due this week
- Completed tasks (last 10)
- Task status by category
- Recently updated Memos

---

## Naming Rules

| Item | Format | Example |
|------|--------|---------|
| Tasks filename | Korean | `주문_에러_분석.md` |
| Memo filename (date) | `YYYY-MM-DD.md` | `2026-05-18.md` |
| Memo filename (task) | `purpose_detail_YYYYMMDD.md` | `플랫폼_리팩토링_회의록_20260518.md` |
| Weekly report | `주간업무보고_YYYY-MM-DD.md` | `주간업무보고_2026-05-15.md` |
| SOP document | `TB-XXX-NNN documentname.md` | `TB-OPS-001 기술전략본부 운영 매뉴얼.md` |
| Attached file | `originalname_YYYYMMDD.extension` | `보고서_20260518.pdf` |

> **Customize**: Adjust to your organization's naming conventions or document numbering systems.

---

## Linking Convention

| Type | Format | Example |
|------|--------|---------|
| Obsidian Wiki-link | `[[filename]]` | `[[Tasks/AI_솔루션_비교_분석]]` |
| Attachment link (image) | `![[filename]]` | `![[media/image1.png]]` |
| External URL | Full URL | `https://example.com` |

---

## Skills Guide

The OpenCode agent uses a workflow system composed of 7 sub-skills. These skills correspond to the Schema Layer in Karpathy's LLM Wiki and define agent behavior.

### All skills are customizable!

Read the descriptions below and modify them for your own organization/purpose.

| Skill | Description | File | Customization Point |
|-------|-------------|------|-------------------|
| **tasks-management** | Tasks categories, file creation, status management, Dataview | `.opencode/skills/tasks-management/SKILL.md` | Categories, status values, template rules |
| **memo-writing** | Memo naming, meeting notes/reports/email drafting | `.opencode/skills/memo-writing/SKILL.md` | Naming rules, writing items, document format |
| **sop-lookup** | SOP document location and lookup rules | `.opencode/skills/sop-lookup/SKILL.md` | Document storage location, citation format |
| **report-writing** | Report writing (common/comparative analysis/solution research) | `.opencode/skills/report-writing/SKILL.md` | Report structure, investigation items, analysis method |
| **naming-rules** | Linking convention and file naming rules | `.opencode/skills/naming-rules/SKILL.md` | Naming rules, link format |
| **info** | Organization info, notes, Vault structure | `.opencode/skills/info/SKILL.md` | Org structure, roles, responsibilities |
| **logs** | Automatic Logs creation/update based on Git diff | `.opencode/skills/logs/SKILL.md` | Logs format, Git rules |

### How to Modify Skills

1. Directly edit the `.opencode/skills/<skill-name>/SKILL.md` file
2. Change organization name/purpose in the `description` field
3. Adjust skill rules to match your organization's workflow

---

## Git Management

### Excluded Folders

The following folders are excluded from Git management (see `.gitignore`):

| Folder | Reason |
|--------|--------|
| `.obsidian/` | User-specific settings |
| `Documents/Management/Server/` | Server-related sensitive info |
| `**/attachments/**` | Attachment files (prevent duplication) |
| `.opencode/node_modules/` | Package dependencies |

### Automatic Logs Recording

The `logs` skill automatically generates the `## Logs` section by analyzing Git diff.

```
1. Input note filename → search file path
2. Find last vault backup commit
3. Analyze changes with git diff (add/delete/modify)
4. Remove duplicates from existing Logs
5. Insert new entries into Logs section
```

---

## Required/Optional Plugins

### Required Plugins

| Plugin | Purpose |
|--------|---------|
| **Tasks** | Checkbox-based task tracking, status management, Global Filter |
| **Dataview** | Automated overview board (Dashboard) generation |

### Optional Plugins

| Plugin | Purpose |
|--------|---------|
| **Kanban** | Board visualization |
| **Templater** | Template automation |

---

## Writing Rules

1. **Language**: All output in Korean first (no Chinese/Japanese)
2. **No Hanja (Chinese characters)**: Write only in Korean or English
3. **Logs recording**: Record timestamp and changes in `## Logs` section when modifying documents
4. **Related documents**: Record wiki-links in `## 관련문서` section at document bottom
5. **Frontmatter**: `tags` field without `#` prefix

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-05-18 | Initial draft |

---

## Related Documents

- `[[Documents/TB SOP/TB-OPS-001 기술전략본부 운영 매뉴얼]]`
- `[[Documents/Management/부서 업무 분장]]`
- `.opencode/agent/techbiz.md` - Agent instructions
