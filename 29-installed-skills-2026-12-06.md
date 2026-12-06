# 설치된 Claude Code 스킬 목록

2026-12-06에 이 컴퓨터에서 직접 확인한 내용이다.

- 1장: 이 프로젝트(DSInterview)에서 쓰는 것
- 2장: 이 프로젝트에서 안 쓰는 것
- 3장: 아직 쓸지 정하지 않은 것
- 4장: Claude 앱과 Claude Code에 기본으로 들어 있는 것
- 5장: 설치 현황과 관리 명령

부르는 법: 대화창에 `/스킬이름`. 플러그인 스킬은 `/플러그인:스킬이름`.

---

## 1. 이 프로젝트에서 쓰는 것

### 1.1 그대로 쓰는 것

| 할 일 | 스킬 | 어디서 온 것 | 쓰는 법 |
|---|---|---|---|
| 코드 구조 보기 | `floorplan` | 플러그인 `floorplan` | 코드 전체를 지도 한 장으로 그린다. 코드가 바뀌면 "지도 고쳐 줘"라고 하면 바뀐 것만 다시 읽는다 |
| 화면 검토·다듬기 | `design-review` | 직접 만든 스킬 | 아래 1.2의 스킬들을 묶어서 부른다. 프로젝트 규칙을 먼저 읽고, 검토 결과를 보여 준 뒤 확인을 받고 고친다 |
| 화면 동작 확인 | `webapp-testing` | 따로 설치 | 화면을 띄우고 Playwright로 눌러 보며 캡처와 콘솔 기록을 본다 |
| API 문서와 코드 맞추기 | `api-doc-generator`의 `api-docs-check` | 플러그인 `api-doc-generator` | 서버의 실제 API 주소가 API 문서와 어긋난 곳을 찾는 데만 쓴다 |
| PR 여러 관점 검토 | `pr-review-toolkit`의 `review-pr` | 플러그인 `pr-review-toolkit` | 이름을 붙여 부를 때만 쓴다. 에이전트 6개(`code-reviewer`, `code-simplifier`, `comment-analyzer`, `pr-test-analyzer`, `silent-failure-hunter`, `type-design-analyzer`)가 나눠 본다 |
| 버그 잡기 | `systematic-debugging`, `verification-before-completion` | 플러그인 `superpowers` | 원인을 먼저 찾고, 끝났다고 하기 전에 돌려서 확인한다 |
| 문서에 넣을 그림 | `mermaid-visualizer`, `c4-architecture` | 따로 설치 | 결과가 Mermaid 글이라 문서(md)에 그대로 넣는다 |

### 1.2 `design-review`를 거쳐서 쓰는 것 (화면 디자인 스킬 7개)

직접 부르지 않고 `/design-review` 안에서 쓴다. 직접 부르면 색·간격·글꼴을 제 기준으로 바꾸려 한다.

| 스킬 | `design-review`에서 맡는 일 |
|---|---|
| `hallmark` | 검토 (audit) |
| `web-design-guidelines` | 검토 (접근성 포함) |
| `impeccable` | 검토 (critique, audit)와 고치기 (polish) |
| `unslop` | 검토와 가벼운 다듬기 |
| `ui-ux-pro-max` | 고치기 |
| `emil-design-eng` | 고치기 (세부 마감, 움직임) |
| `frontend-design` | 고치기 |

### 1.3 조심해서 쓰는 것

| 스킬 | 조심할 점 |
|---|---|
| `superpowers`의 `brainstorming`, `writing-plans`, `finishing-a-development-branch` | 설계 글·계획 글을 `docs/superpowers/` 아래에 만들고 커밋을 넣는다. 이 프로젝트는 커밋·푸시를 요청할 때만 한다 |
| `database-designer`, `database-designer-borghei`, `database-schema-designer`, `sql-database-assistant` | 표 구조 검토에는 쓸 수 있다. 네 스킬의 파일에 Oracle이라는 말이 없다(PostgreSQL 기준). 나온 SQL과 타입을 그대로 쓰지 않는다 |
| `quality-assurance-suite`의 `ln-57-persistence-auditor` | 쿼리·트랜잭션 점검. 위 DB 스킬과 같은 점을 조심한다 |

### 1.4 `superpowers`의 나머지 스킬

`superpowers`는 켜져 있어서 대화가 시작될 때마다 스스로 끼어든다. 1.1과 1.3에 적은 5개 말고 나머지 10개는 아래와 같다.

| 스킬 | 언제 나오는가 |
|---|---|
| `using-superpowers` | 대화를 시작할 때 |
| `executing-plans` | 계획을 이 대화에서 직접 실행할 때 |
| `subagent-driven-development` | 계획의 독립된 작업을 하위 에이전트로 실행할 때 |
| `dispatching-parallel-agents` | 서로 무관한 작업이 둘 이상일 때 |
| `test-driven-development` | 기능이나 버그 수정을 구현하기 전에 |
| `requesting-code-review` | 작업을 마치고 검토를 요청할 때 |
| `receiving-code-review` | 검토 의견을 받았을 때 |
| `using-git-worktrees` | 작업을 따로 떼어 놓을 폴더가 필요할 때 |
| `writing-skills` | 스킬을 만들거나 고칠 때 |
| `diagnosing-superpowers` | superpowers가 이상하게 굴었을 때 |

---

## 2. 이 프로젝트에서 안 쓰는 것

### 2.1 맞지 않아서 안 쓰는 것

| 스킬 | 이유 |
|---|---|
| `web-artifacts-builder` | React와 shadcn 기준이다. 이 프로젝트의 화면은 Vue다 |
| `api-doc-generator`의 `api-docs` | 코드에서 API 문서를 새로 만든다. 이 프로젝트는 API 문서를 먼저 고치고 코드를 맞춘다 |
| `pm-skills` | 길잡이 스킬인데 넘겨받을 스킬(`senior-pm`, `scrum-master`, `jira-expert` 등)을 설치하지 않았다 |
| `ponytail` (플러그인, 스킬 6개) | 설치했다가 꺼 두었다. `superpowers`만 쓰기로 했다. 안의 스킬: `ponytail`, `ponytail-review`, `ponytail-audit`, `ponytail-debt`, `ponytail-gain`, `ponytail-help` |

### 2.2 이 프로젝트의 일과 관계없는 것

| 스킬 | 하는 일 |
|---|---|
| `canvas-design` | 포스터 같은 정지 그림을 PNG·PDF로 만든다 |
| `obsidian-canvas-creator` | 글을 Obsidian Canvas 파일로 만든다 |
| `last30days` | 최근 30일 동안의 내용을 조사한다 |

### 2.3 영상 만들기 — HyperFrames (9개)

| 스킬 | 하는 일 |
|---|---|
| `hyperframes` | HTML을 영상으로 만드는 HyperFrames의 기본 규칙 |
| `hyperframes-cli` | HyperFrames 명령줄 도구 (만들기, 미리 보기, 렌더, 공유) |
| `hyperframes-registry` | 미리 만들어 둔 블록 약 450개 (전환, 제목, 자막, 차트, 3D 등) |
| `media-use` | 영상에 넣을 음악, 효과음, 그림, 목소리, 자막 등을 구하거나 만든다 |
| `figma` | Figma 디자인을 영상에 가져온다 |
| `slideshow` | 직접 발표할 슬라이드를 만든다 |
| `style-sampling` | 검증된 영상 스타일로 새 주제의 영상을 만든다 |
| `reverse-any-video` | 있는 영상을 고칠 수 있는 HyperFrames 프로젝트로 다시 만든다 |
| `remotion-to-hyperframes` | 다른 도구로 만든 영상 코드를 HyperFrames로 옮긴다 |

### 2.4 따로 필요할 때만 쓰는 그림 스킬 (3개)

문서에 넣는 그림은 1.1의 Mermaid 스킬로 한다. 아래는 HTML이나 손그림 그림이 따로 필요할 때만 쓴다.

| 스킬 | 하는 일 |
|---|---|
| `archify` | 구조도, 흐름도, ERD 등을 눌러 볼 수 있는 HTML 한 장으로 만든다 |
| `archscribe` | 손으로 그린 느낌의 구조도를 만든다. 필요한 Python 꾸러미(Pillow, svg.path)를 설치하지 않았다 |
| `excalidraw-diagram` | 글에서 Excalidraw 그림을 만든다 |

---

## 3. 아직 쓸지 정하지 않은 것

이 프로젝트에서 돌려 본 적이 없고, 맞는지 내용을 읽어 확인하지 않았다.

### 3.1 `architecture-suite` (플러그인, 6개)

| 스킬 | 하는 일 |
|---|---|
| `ln-21-system-design-baseline-builder` | 설계 전에 구조의 목표와 제약을 정한다 |
| `ln-22-current-architecture-documenter` | 지금 구조를 구현 근거로 문서로 만든다 |
| `ln-23-system-design-proposal-builder` | 요구사항에서 목표 구조를 설계한다 |
| `ln-24-architecture-decision-recorder` | 구조 결정 하나를 대안, 결과와 함께 기록한다 |
| `ln-25-architecture-diagram-builder` | 근거가 있는 구조 그림을 만든다 |
| `ln-26-architecture-migration-planner` | 구조를 옮기는 계획을 세운다 (실행은 하지 않음) |

### 3.2 `engineering-foundation-suite` (플러그인, 9개)

| 스킬 | 하는 일 |
|---|---|
| `ln-91-engineering-baseline-builder` | 프로젝트의 기술 규칙과 반복 절차를 만든다 |
| `ln-92-container-engineer` | 컨테이너 이미지를 만들고 단단하게 한다 |
| `ln-93-configuration-engineer` | 설정의 소유, 검증, 비밀 값 경계를 잡는다 |
| `ln-94-authentication-engineer` | 로그인(신원 확인)과 세션을 구현하거나 고친다 |
| `ln-95-resource-authorization-engineer` | 권한과 자원 접근 범위를 구현한다 |
| `ln-96-error-handling-engineer` | 오류 처리와 복구 방식을 구현한다 |
| `ln-97-observability-engineer` | 로그, 추적, 지표를 구현한다 |
| `ln-98-mutation-reliability-engineer` | 트랜잭션, 중복 실행 방지, 중단된 작업 복구를 구현한다 |
| `ln-99-database-lifecycle-engineer` | 스키마 마이그레이션과 DB 역할을 준비하고 확인한다 |

### 3.3 `quality-assurance-suite`의 나머지 (6개)

| 스킬 | 하는 일 |
|---|---|
| `ln-51-acceptance-test-builder` | 인수 테스트를 만들고 고치고 실행을 확인한다 |
| `ln-52-delivery-reviewer` | 끝낸 변경 하나를 검토한다 (읽기만 함) |
| `ln-53-documentation-auditor` | 문서와 주석을 점검한다 (읽기만 함) |
| `ln-54-codebase-auditor` | 코드 전체의 건강, 보안, 유지보수성을 점검한다 |
| `ln-55-test-suite-auditor` | 있는 테스트를 점검한다 (테스트는 고치지 않음) |
| `ln-56-architecture-auditor` | 구현된 구조의 경계, 의존, 소유를 점검한다 |

### 3.4 `code-improver` (플러그인: 스킬 3개, 명령 1개, 에이전트 4개)

| 이름 | 종류 | 하는 일 |
|---|---|---|
| `code-improver` | 스킬 | 정한 대상(폴더, 모듈 등)을 검토하고 고치기를 반복한다 |
| `pr-improver` | 스킬 | 지금 브랜치의 변경을 PR 검토가 깨끗해질 때까지 반복해 고친다 |
| `skill-improver` | 스킬 | 스킬 하나를 검토가 깨끗해질 때까지 반복해 고친다 |
| `improve` | 명령 | 위 스킬들이 부르는 반복 실행 본체 |
| `fixer`, `skill-reviewer`, `naming-auditor`, `todo-auditor` | 에이전트 | 반복 과정에서 쓰이는 고치기·검토 담당 |

### 3.5 Orca 관련 (3개)

| 스킬 | 하는 일 |
|---|---|
| `orca-cli` | `orca` 명령으로 Orca의 작업 폴더(worktree), 터미널, 내장 브라우저를 다룬다 |
| `orca-computer-use` | `orca computer`로 다른 앱 창을 뒤에서 조작한다 (클릭, 입력, 화면 캡처) |
| `orchestration` | 일을 Orca의 다른 에이전트에게 나눠 맡기고 결과를 받는다 |

### 3.6 그 밖

| 스킬 | 하는 일 | 상태 |
|---|---|---|
| `find-skills` | 필요한 스킬을 찾아 설치하게 돕는다 | 프로젝트 일이 아니라 스킬 관리용이다 |
| `dsinterview-ui` | DSInterview 화면을 만들고 다듬고 검토할 때의 규칙 | `_old-folder-keep\.claude\skills`에만 있다. 지금 폴더로 가져올지 정하지 않았다 |
| `dsinterview-skills` | 설명이 비어 있어 목록에 이름만 나온다 | 위와 같다 |

---

## 4. Claude 앱과 Claude Code에 기본으로 들어 있는 것

직접 설치한 것이 아니다. 지우거나 끌 대상이 아니라 목록만 적는다. "이 프로젝트" 칸은 실제로 쓰는 것에만 표시했다.

### 4.1 Claude Code에 기본으로 든 스킬 (17개)

| 스킬 | 하는 일 | 이 프로젝트 |
|---|---|---|
| `code-review` | 지금 변경이나 PR의 버그를 찾는다. 세기를 고를 수 있다 | 씀 |
| `simplify` | 바뀐 코드를 더 단순하게 다듬는다 (버그는 찾지 않음) | 씀 |
| `security-review` | 보안 검토 | 씀 |
| `run` | 프로젝트의 앱을 띄워 변경이 실제로 되는지 본다 | |
| `init` | 코드를 읽고 `CLAUDE.md`를 새로 만든다 | |
| `dataviz` | 차트·그래프·대시보드를 만들 때의 규칙 | |
| `claude-api` | Claude API와 Anthropic SDK 참고 자료 | |
| `update-config` | `settings.json` 설정을 바꾼다 (훅, 권한, 환경 변수) | |
| `fewer-permission-prompts` | 자주 쓰는 읽기 전용 명령을 허용 목록에 넣어 허락 물음을 줄인다 | |
| `keybindings-help` | 단축키를 바꾼다 | |
| `loop` | 명령을 일정 간격으로 되풀이한다 | |
| `schedule` | 클라우드에서 정해진 시각에 돌아가는 작업을 만든다 | |
| `ship` | 커밋·푸시하고 PR을 연 뒤 합쳐질 때까지 지켜본다. 사용자가 직접 `/ship`을 쳐야만 시작된다 | |
| `steward` | 열린 PR을 지켜보며 CI 실패, 충돌, 검토 의견을 처리한다. 사용자가 직접 쳐야만 시작된다 | |
| `claude-approvals` | Claude Approvals 정책 파일을 만들거나 고칠 때 | |
| `workflow-authoring` | 여러 에이전트를 돌리는 워크플로 스크립트를 쓸 때의 참고 자료 | |
| `plugin-authoring` | Claude의 화면이나 동작을 바꾸는 모드(테마, 패널, 명령, 훅)를 만든다 | |

### 4.2 Claude 앱에 든 스킬 (`anthropic-skills`, 17개)

| 스킬 | 하는 일 | 이 프로젝트 |
|---|---|---|
| `built-in-browser` | 앱 안의 브라우저 창을 쓰는 법 | 씀 (화면·목업 확인) |
| `docx` | Word 파일 | |
| `xlsx` | 엑셀·CSV 파일을 읽고 만들고 고친다 | |
| `pptx` | PowerPoint 파일을 읽고 만들고 고친다 | |
| `pdf` | PDF 파일 | |
| `deep-research` | 여러 자료를 조사해 긴 보고서로 정리한다 | |
| `explain-usage` | 이 대화에서 토큰이 어디에 쓰였는지 차트로 보여 준다 | |
| `consolidate-memory` | 기억 파일을 정리한다 (겹친 것 합치기, 낡은 것 고치기) | |
| `import-memory` | 다른 AI 도구에서 내보낸 기억을 가져온다 | |
| `artifact-emulator` | 만든 아티팩트가 실제로 어떻게 보이는지 확인한다 (클라우드에서만 동작) | |
| `chrome-browser` | 목록에 설명이 없다 | |
| `computer-use` | 목록에 설명이 없다 | |
| `docs` | 목록에 설명이 없다 | |
| `google-workspace` | 목록에 설명이 없다 | |
| `morning` | 목록에 설명이 없다 | |
| `setup-claude` | 목록에 설명이 없다 | |
| `skill-creator` | 목록에 설명이 없다 | |

---

## 5. 설치 현황과 관리 명령

### 5.1 따로 설치한 스킬 36개

위치: `C:\Users\lala9\.claude\skills`. 폴더를 지우면 없어진다.

`archify`, `archscribe`, `c4-architecture`, `canvas-design`, `database-designer`, `database-designer-borghei`, `database-schema-designer`, `design-review`, `emil-design-eng`, `excalidraw-diagram`, `figma`, `find-skills`, `frontend-design`, `hallmark`, `hyperframes`, `hyperframes-cli`, `hyperframes-registry`, `impeccable`, `last30days`, `media-use`, `mermaid-visualizer`, `obsidian-canvas-creator`, `orca-cli`, `orca-computer-use`, `orchestration`, `pm-skills`, `remotion-to-hyperframes`, `reverse-any-video`, `slideshow`, `sql-database-assistant`, `style-sampling`, `ui-ux-pro-max`, `unslop`, `web-artifacts-builder`, `web-design-guidelines`, `webapp-testing`

### 5.2 플러그인 9개

| 플러그인 | 상태 | 버전 | 들어 있는 것 |
|---|---|---|---|
| `superpowers` | 켜짐 | 7.0.2 | 스킬 15개 |
| `floorplan` | 켜짐 | 0.11.0 | 스킬 1개 |
| `pr-review-toolkit` | 켜짐 | 1.0.1 | 명령 1개, 에이전트 6개 |
| `api-doc-generator` | 켜짐 | 1.0.0 | 스킬 1개, 명령 2개 |
| `quality-assurance-suite` | 켜짐 | 809845957a79 | 스킬 7개 |
| `architecture-suite` | 켜짐 | 809845957a79 | 스킬 6개 |
| `engineering-foundation-suite` | 켜짐 | 809845957a79 | 스킬 9개 |
| `code-improver` | 켜짐 | 1.0.3 | 스킬 3개, 명령 1개, 에이전트 4개 |
| `ponytail` | **꺼짐** | 5.3.3 | 스킬 6개 |

### 5.3 관리 명령

```powershell
claude plugin list
```

```powershell
claude plugin disable 플러그인이름@마켓이름
```

```powershell
claude plugin enable 플러그인이름@마켓이름
```

```powershell
claude plugin uninstall 플러그인이름@마켓이름
```
