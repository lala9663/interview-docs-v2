# 올린 PR을 내부 코드에 넣는 순서

2026-12-07에 적었다. 담당자 레포(ah-boo)에 올린 PR 다섯 개를, 이미 반입된 내부 코드에 넣을 때의 순서와 방법이다.

- 내부에서 고친 것은 AI 모델 적용과 DB 적용뿐이라고 들었다. 내부 코드를 직접 보지는 못했다.
- PR은 모두 열려 있다. 담당자 레포에 합쳐진 것은 아직 없다.
- 네 화면 PR을 한꺼번에 합친 상태로 린트, 문서 검사, 빌드를 돌려 통과하는 것을 확인했다(2026-12-07, 임시 폴더에서).

---

## 1. 넣기 전에 볼 것

**내부 코드가 담당자 레포의 어느 커밋에서 반입됐는지 먼저 본다.** PR은 아래 커밋을 바탕으로 만들었다.

| 레포 | PR이 바탕으로 삼은 main 커밋 |
|---|---|
| 화면 (`interview-frontend-v2`) | `33597a7` perf: 검색 기다리기 · 폴링 줄이기 · 큰 목록 나눠 그리기, 경력 일정 쪽 |
| 서버 (`interview-backend-v2`) | `ebd91f6` perf: 지원자 한 명은 그 지원자만, 시즌 전체는 좁은 칸 · 집계로 읽기 |

내부 코드가 이보다 앞선 커밋이면, 그 사이의 커밋을 먼저 내부에 넣고 나서 PR을 얹는다.

---

## 2. 넣는 순서

| 순서 | PR | 내용 | 내부에서 할 일 |
|---|---|---|---|
| 1 | [서버 PR 1](https://github.com/ah-boo/interview-backend-v2/pull/1) | "만들기 전" 안내문에서 ‘다시 만들기’ 문장을 뺌 | 두 파일에서 문장 한 줄씩 |
| 2 | [화면 PR 1](https://github.com/ah-boo/interview-frontend-v2/pull/1) | 지원자 소리, "질문 만들기" 문구 | 패치로 넣는다. 기존 파일을 가장 많이 고친 PR이다 |
| 3 | [화면 PR 4](https://github.com/ah-boo/interview-frontend-v2/pull/4) | 모양 다듬기 | 새 파일 1개 복사 + `main.js` 한 줄 |
| 4 | [화면 PR 3](https://github.com/ah-boo/interview-frontend-v2/pull/3) | 빠른 이동 창, 설명 보기 | 새 파일 2개 복사 + 기존 파일 4곳에 23줄. 둘째 커밋은 골라서 |
| 5 | [화면 PR 2](https://github.com/ah-boo/interview-frontend-v2/pull/2) | [제안] 시스템 상태와 AI 모델 합치기 | **정해진 뒤에 넣는다** (아래 3.5) |

- 서버와 화면은 서로 기다리지 않는다. 서버 PR 1과 화면 PR 1은 같은 안내문을 다루지만 어느 쪽을 먼저 넣어도 화면이 깨지지 않는다.
- 화면 PR끼리는 **코드가 부딪히지 않는다.** 순서를 바꿔도 된다. 부딪히는 곳은 문서 한 군데뿐이다(4장).
- 화면 PR 1을 앞에 둔 것은 기존 파일을 직접 고친 PR이라, 다른 것을 얹기 전에 먼저 넣고 확인하는 편이 쉽기 때문이다.

---

## 3. PR마다 넣는 법

패치 파일은 PR 주소 뒤에 `.patch`를 붙여 받는다. 내부 레포에서 `git apply --3way <파일>` 또는 `git am <파일>`로 넣는다.

### 3.1 서버 PR 1 (커밋 `8ac9437`)

- 고친 파일: `newgrad/NewGradQuestions.java`, `experienced/ExpQuestions.java`
- 바뀐 것: `"아직 이 지원자의 질문을 만들지 않았습니다."` 뒤에 붙어 있던 `‘다시 만들기’로 만들 수 있습니다.`를 뺐다.
- DB 적용 때 이 두 파일을 고쳤다면 패치가 맞지 않을 수 있다. 그때는 그 문장만 손으로 바꾼다.

### 3.2 화면 PR 1 (커밋 `608505b`, `10b8baa`)

| 커밋 | 내용 | 고친 곳 |
|---|---|---|
| `608505b` | 화상 면접에서 지원자 소리를 마이크와 함께 보낸다 | 새 파일 `src/features/room/use-pc-sound.js`, 고친 파일 `RoomPage.vue`, `use-microphone.js`, `public/audio/pcm16-worklet.js`, 문서 |
| `10b8baa` | 한 번도 만들지 않은 질문은 "질문 만들기" | `src/lib/question-check.js`, 신입 · 경력 `ApplicantsTab.vue`, `RegenerateAllDialog.vue`, `ApplicantQuestionDialog.vue` |

- 두 커밋은 서로 다른 기능이다. 하나만 넣어도 된다.
- 화면 레포는 내부에서 고친 것이 없다고 했으므로 패치가 그대로 들어갈 것으로 본다.

### 3.3 화면 PR 4 (커밋 `52048ff`)

1. `src/styles/refresh.css`를 그대로 복사한다.
2. `src/main.js`에서 `import './styles/main.css'` 다음 줄에 `import './styles/refresh.css'`를 더한다.

- 화면 파일과 `main.css`는 고치지 않는다.
- 빼려면 그 import 한 줄을 지운다.

### 3.4 화면 PR 3 (커밋 `cabc316`, `c63f473`)

**첫 커밋 `cabc316` (꼭 필요)**

| 파일 | 할 일 |
|---|---|
| `src/components/QuickNav.vue` | 새 파일. 그대로 복사 |
| `src/components/QuickNavButtons.vue` | 새 파일. 그대로 복사 |
| `src/App.vue` | `import QuickNav`, `onMounted`에 `ui.applyHelp()`, 템플릿 끝에 `<QuickNav />` |
| `src/components/AppShell.vue` | `import QuickNavButtons`, 위쪽 줄 로고 다음에 `<QuickNavButtons />` |
| `src/stores/ui.js` | state에 `help` · `quickNav`, actions에 `applyHelp` · `toggleHelp` |
| `src/styles/main.css` | `.kbd` 위에 `html:not(.help-on) .help-note { display: none; }` |

**둘째 커밋 `c63f473` (골라서)**

- 24개 파일의 문단 38곳에 `help-note` 클래스를 하나씩 더한다.
- 맞지 않는 파일은 빼도 된다. 그 글만 늘 보인다.
- 이 커밋을 넣지 않으면 "설명 보기"를 눌러도 접히는 글이 없다.

### 3.5 화면 PR 2 (커밋 `a208874`)

- 지금은 **비교용**이다. 시스템 관리에 "시스템 상태(합친 안)" 탭을 하나 더 두어 지금 화면과 견주게 했다.
- 내부에는 합칠지 정해진 뒤에 넣는 편이 낫다. 지금 넣으면 탭이 하나 더 보인다.
- 합치기로 정해지면 따로 할 일이 있다: 합친 화면을 "시스템 상태"로 삼고, "AI 모델" 탭과 `MODEL_ROLE`을 정리한다. 이 일은 아직 하지 않았다.

---

## 4. 부딪히는 곳 (한 군데)

화면 PR 1과 화면 PR 4를 함께 넣으면 `AGENTS.md`의 폴더 설명에서 한 번 부딪힌다. 문서라서 화면 동작과는 상관없다.

두 PR이 같은 자리의 이웃한 줄을 고쳤기 때문이다. **두 줄을 모두 남기면 된다.**

```
  styles/main.css    색 토큰(CSS 변수)과 공용 클래스(.btn .card .badge .input .tab …)
  styles/refresh.css 모양 다듬기(2026-12-07). …                         ← 화면 PR 4의 줄
public/audio/pcm16-worklet.js   마이크(+ 화상 면접의 지원자 소리) → …   ← 화면 PR 1의 줄
```

그 밖에 `AGENTS.md`, `docs/architecture.md`, `docs/ui-guide.md`, 신입 · 경력 `ApplicantsTab.vue`는 여러 PR이 함께 고치지만 깃이 알아서 합친다(확인함).

---

## 5. 넣은 뒤 확인

화면 레포에서:

```
npm run check
```

린트, 문서 검사, 목업 빌드가 한 번에 돈다. 그다음 화면을 띄워 아래를 본다.

| PR | 볼 것 |
|---|---|
| 서버 PR 1 + 화면 PR 1 | 막 올린 시즌의 지원자 줄에 "질문 만들기"가 보이고, 줄이 다섯 줄로 꺾이지 않는다 |
| 화면 PR 1 | 화상 면접 방에서 지원자 소리 단추가 보이고 소리가 함께 잡힌다 |
| 화면 PR 4 | 표의 상자가 없어지고, 가로 스크롤이 생기지 않는다 |
| 화면 PR 3 | `Ctrl+K`로 빠른 이동 창이 열리고, `?`로 안내문이 펴지고 접힌다 |

---

## 6. 확인하지 못한 것

내부에 넣은 뒤 실제 환경에서 봐야 하는 것들이다.

- 실제 서버에 붙인 화면. 지금까지의 확인은 모두 가짜 데이터 화면(`npm run dev`)에서 했다.
- 내부의 AI 모델 · DB 적용과 함께 돌린 것.
- 화면 PR 1의 지원자 소리를 실제 화상 면접 프로그램과 함께 쓴 것.
- 화면 PR 4: 따로 뜨는 질문 창, 1366×768이 아닌 화면 크기. `:has()`를 쓰므로 사내 브라우저가 Chrome 105 / Edge 105보다 낮으면 표 목록의 여백 규칙만 걸리지 않는다.
- 화면 PR 3: 맥의 `⌘K`, 어두운 화면, 접은 38곳 가운데 세 화면 말고는 화면에서 보지 않았다.
