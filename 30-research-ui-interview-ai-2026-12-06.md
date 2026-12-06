# 요즘 업무 도구 UI와 면접 AI 도구 조사

2026-12-06에 웹에서 찾아 정리한 것이다.

읽기 전에 알아 둘 것:

- 출처 대부분이 업체 블로그, 디자인 회사 블로그, 커뮤니티 글이다. 숫자는 확인되지 않은 것이 많아 대부분 뺐고, 여러 곳에서 겹치는 내용만 추렸다.
- 믿을 만한 출처는 Linear의 공식 글, 싱가포르국립대의 논문(InterPilot), 미국 Future of Privacy Forum 자료, 법률 사무소의 규제 정리다.
- 제품 기능은 각 회사가 스스로 밝힌 내용이다. 직접 써 보고 확인한 것이 아니다.

---

## 1. 요즘 업무 도구 UI

### 1.1 여러 곳에서 겹치는 방향

| 방향 | 내용 | 예 |
|---|---|---|
| 주의를 함부로 끌지 않는다 | 화면의 모든 것이 눈길을 끌려고 다투지 않게 한다. 색은 꾸밈이 아니라 뜻(정상, 주의, 문제)에만 쓴다 | Linear가 2026년 3월 화면을 고치며 내건 원칙이 "얻지 않은 주의를 두고 다투지 말 것"이다. Vercel은 거의 흑백에 상태 색(초록, 노랑, 빨강)만 쓴다 |
| 표가 중심이다 | 카드를 늘어놓지 않고 표를 주된 화면으로 둔다. 촘촘하고, 정렬할 수 있다 | Stripe의 거래 표 |
| 테두리와 상자를 줄인다 | 카드 위주의 흰 화면에서, 테두리가 적고 정보가 촘촘한 화면으로 간다는 글이 많다 | Linear |
| 필요할 때만 펼친다 | 처음에는 핵심만 보이고, 자세한 것은 눌렀을 때 나온다. 2026년 대시보드에서 가장 중요한 패턴으로 꼽는 글이 있다 | - |
| 역할마다 다른 첫 화면 | 같은 제품이라도 관리자는 전체 현황을, 실무자는 할 일 목록을 먼저 본다 | - |
| 기능이 아니라 일의 흐름대로 | 메뉴를 기능별로 나누지 않고, 실제 일하는 순서대로 화면을 잇는다 | - |
| 키보드로 빨리 | 빠른 이동 창(Ctrl+K)과 단축키로 마우스 없이 움직인다 | Linear |

### 1.2 AI를 화면에 넣는 방식

| 방향 | 내용 |
|---|---|
| 채팅창만 붙이지 않는다 | 끝없이 이어지는 채팅창은 낡았다는 평이 많다. 기존 화면에 입력 칸 하나를 더한다고 AI 제품이 되지 않는다는 지적도 있다 |
| 아는 일은 명령으로, 모호한 일은 AI로 | 빠른 이동 창은 사용자가 이미 아는 일(예: 새 항목 만들기)을 처리하고, AI는 모호한 질문을 맡는다. Linear가 이렇게 나눈다 |
| 그 자리에서 제안한다 | 따로 창을 열지 않고, 쓰고 있는 칸 안에서 흐린 글자나 작은 안내로 제안한다 |
| 틀렸을 때 고치는 길을 만든다 | AI의 결과는 매번 다르고 걸리는 시간도 다르다. 결과가 틀렸을 때 사용자가 어떻게 알아채고 고치는지를 따로 설계한다 |
| 화면을 그때그때 만든다 (생성형 UI) | AI가 필요에 맞춰 화면의 일부를 그 자리에서 골라 보여 준다. 닐슨 노먼 그룹이 2024년 3월에 정의를 냈다. 아직 널리 쓰인다는 근거는 찾지 못했다 |

### 1.3 글마다 엇갈리는 것

- **촘촘하게 갈지, 여백을 넓게 갈지**: "더 촘촘하게"라는 글과 "여백 많은 차분한 화면"이라는 글이 함께 있다. 둘 다 Linear를 예로 든다.
- **어두운 화면 먼저**: 하루 종일 쓰는 도구(Linear, Supabase, Vercel)는 어두운 화면을 먼저 만든다는 글이 있다. 개발자 도구 쪽 이야기다.
- **어떤 패턴이 실제로 효과가 있는지**: 측정된 근거를 찾지 못했다. 효과 숫자를 내건 글은 출처가 없었다.

---

## 2. 요즘 면접 AI 도구

크게 두 갈래다.

### 2.1 AI가 직접 면접을 보는 쪽

지원자가 사람 없이 AI와 면접한다. 주로 채용 초반에 걸러 내는 데 쓴다.

| 제품 | 알려진 내용 |
|---|---|
| 뷰인터HR (제네시스랩, 국내) | 평가는 두 축이다: 소통 능력과, 경험을 단계별로 캐묻는 방식(BEI)의 역량. "갈등을 해결한 경험이 있나요?"를 한 번에 묻지 않고 "그 상황이 왜 생겼나요?"처럼 이어서 묻는다. 2024년 4월에 직무 지식 평가를 더했고, 직무기술서를 분석해 질문을 만든다. 기업이 역량 항목과 평가 기준을 고른다 |
| 몬스터 (무하유, 국내) | 자기소개서와 인사 분야 글로 학습했다고 한다. 대기업과 금융권에서 쓴다고 소개된다. 질문 추천 기능의 자세한 내용은 찾지 못했다 |
| Greenhouse Voice AI (해외) | 채용 담당자가 질문, 채점 기준, 직무 맥락을 정한다. AI가 준 점수는 관리자가 고칠 수 있고, 이어서 물을 질문을 추천한다. 면접마다 기록과 감사 자료를 남기고 달마다 편향 점검을 한다고 밝힌다 |

### 2.2 면접위원을 돕는 쪽

사람이 면접을 보고, AI는 옆에서 돕는다. "인터뷰 인텔리전스", "면접 코파일럿"이라고 부른다.

**공통으로 내세우는 기능**

| 기능 | 내용 |
|---|---|
| 녹음과 받아 적기 | 면접을 녹음하고 글로 옮긴다. 시간 표시가 붙는다 |
| 자동 메모와 요약 | 면접위원이 받아 적지 않아도 되게 한다. 면접이 끝나면 요약을 준다 |
| 실시간 꼬리 질문 제안 | 지원자의 답을 듣고 이어서 물을 질문을 그 자리에서 보여 준다 |
| 평가표 초안 | 받아 적은 글에서 근거를 뽑아 평가표를 채운다. 지원자의 실제 발언 인용, 역량 표시, 대화 조각을 붙인다. 면접위원이 확인하고 고친 뒤 낸다 |
| 기준 지키기 | 정해진 평가 양식과 질문 계획을 따르도록 알려 준다 |

**제품마다 다른 점**

| 제품 | 알려진 특징 |
|---|---|
| BrightHire | 구조화된 채용에 무게를 둔다: 면접 계획, 하이라이트 모음, 면접위원 코칭. 채용 관리 시스템과 깊게 이어진다. 지금은 Zoom에 속한다 |
| Metaview | 가볍고 메모 중심이다. "채용 담당자를 위한 AI 메모 도구"에 가깝다는 평이 있다. 회사는 지원자 찾기, 서류 검토, 보고까지 한 제품으로 묶는다고 내세운다 |
| Greenhouse (자체 기능) | AI가 쓴 메모를 구조화된 평가표의 항목에 바로 잇는다. 평가는 면접위원이 한다는 점을 강조한다 |
| Pillar, BarRaiser 등 | 이름만 확인했다. 자세한 내용은 찾지 못했다 |

### 2.3 연구에서 나온 것: InterPilot

싱가포르국립대 등이 만든 면접위원용 도우미 연구다(2026년 2월, ACM 발표). 업체 자료가 아닌 것 가운데 가장 직접적인 자료다.

**화면 구성**

- 왼쪽: 실시간으로 받아 적은 글
- 오른쪽 위: AI가 만든 꼬리 질문
- 아래: 역량과 근거를 이은 그림. 지원자가 보여 준 역량과 아직 나오지 않은 역량을 구분해 보여 준다

**꼬리 질문을 만드는 세 가지 방식**

- 상황, 과제, 행동, 결과(STAR) 틀에 맞춘 질문
- 방향만 잡아 주는 일반 질문
- 면접위원이 고른 역량 하나를 겨냥한 질문

**알아낸 것**

| 구분 | 내용 |
|---|---|
| 출발점 | 인사 담당자 8명을 먼저 조사했다. 면접위원은 듣기, 평가하기, 메모하기, 다음 질문 생각하기를 한꺼번에 해야 해서 힘들다 |
| 실험 | 다른 인사 담당자 7명이 모의 면접에서 써 보았다 |
| 좋아진 것 | 메모 부담이 줄었다. 평가의 근거가 "남은 인상"이 아니라 기록으로 남았다 |
| 그대로인 것 | 전체 부담은 줄지 않았다. 화면을 보는 데 주의가 쓰인다 |
| 문제 | AI가 아주 구체적인 기술 질문을 주면, 면접위원이 믿어도 되는지 확인하기 어려워했다 |
| 연구진의 제안 | 완성된 질문을 주기보다, 대화에서 다시 물어볼 만한 지점을 짚어 준다. 표현과 판단은 면접위원에게 맡긴다 |

### 2.4 스스로 움직이는 AI(에이전트)로 가는 흐름

- 채용 책임자의 52%가 2026년에 AI 에이전트를 팀에 더할 계획이라는 설문이 있다(업체 설문).
- Future of Privacy Forum은 2026년 8월 자료에서, 이 분야가 "판단을 돕는 도구"에서 "스스로 일을 처리하는 시스템"으로 옮겨 가고 있다고 적었다. 에이전트에 맡기는 권한을 위험의 크기에 맞춰 정하라고 권한다.
- 효과는 엇갈린다. 업체 쪽은 채용 기간이 30~50% 줄었다고 하지만, 학계의 면접 연구는 효율이 조금만 늘었다고 보고했다.

### 2.5 규제와 공정성

| 곳 | 내용 |
|---|---|
| EU | AI법이 채용 AI를 고위험으로 분류한다. 편향 점검, 투명성, 사람의 감독을 요구한다 |
| 미국 뉴욕시 | 자동 채용 판단 도구에 해마다 독립된 편향 감사를 요구한다. 지원자에게 미리 알리고 감사 결과를 공개해야 한다 |
| 미국 일리노이 | 영상 면접을 AI로 분석하기 전에 알리고 동의를 받아야 한다 |
| 캐나다 온타리오 | 2026년 1월 1일부터, 직원 25명 이상인 곳은 채용 공고에 AI를 쓴다는 것을 밝혀야 한다 |
| 미국 연방 | 2025년 12월 행정명령은 AI 규제를 줄이는 방향이다. 그래도 주 단위 규제와 소송은 이어질 것으로 본다 |
| 영국 | 정보위원회가 2024년 11월 보고서에서, AI 채용 도구가 성별·인종 같은 특성으로 지원자를 거를 수 있다고 우려했다 |

**공정성에 대해 알려진 것**

- 편향된 채용 기록으로 학습한 AI는 그 편향을 모든 면접에서 되풀이한다는 경고가 있다.
- 지원자 설문에서, AI와 사람 면접위원에게 느낀 편향의 정도는 거의 같았다.
- 같은 설문에서 70%가 "AI를 쓴다는 것을 시작 전에 분명히 듣지 못했다"고 답했다.
- 법률·개인정보 쪽에서는 업체와 계약할 때 편향 점검 방법, 책임 조항, 감사할 권리를 넣으라고 권한다.

### 2.6 국내 시장

커뮤니티 글에 나온 숫자라 참고만 한다.

- 국내 상위 100대 기업의 약 73%가 AI 채용 도구를 들였거나 검토 중이라는 글이 있다.
- AI 면접 도구를 들인 기업이 700곳을 넘는다는 글이 있다.
- 국내 자료는 대부분 지원자가 AI 면접을 준비하는 법에 관한 것이다. 면접위원을 돕는 도구에 관한 국내 자료는 거의 찾지 못했다.

---

## 3. 찾지 못한 것

- 면접위원 코칭의 자세한 내용(말한 비율, 질문을 고르게 물었는지 같은 지표)
- Pillar, BarRaiser의 기능과 가격
- 무하유 몬스터의 질문 추천 기능
- 국내에서 면접위원을 돕는 도구의 사례
- UI 패턴마다의 측정된 효과
- Stripe, Vercel이 스스로 밝힌 디자인 원칙 (찾은 것은 제3자의 관찰이다)

---

## 4. 출처

**UI**

- [Linear: Behind the latest design refresh](https://linear.app/now/behind-the-latest-design-refresh) — 공식 글
- [25 best dashboard design examples for 2026 (AdminLTE)](https://adminlte.io/blog/25-best-dashboard-design-examples-for-2026-real-products-principles/)
- [35 SaaS Dashboard Design Examples (925 Studios)](https://925studios.co/blog/saas-dashboard-design-examples-2026)
- [B2B SaaS design trends (UX Studio)](https://uxstudioteam.com/ux-blog/b2b-saas-design-trends)
- [The End of Clean UI? (Porto Theme)](https://www.portotheme.com/?p=48228)
- [The interface has left the building (UX Collective)](https://uxdesign.cc/the-interface-has-left-the-building-8fdb558d33a9)
- [Design Patterns For AI Interfaces (Smashing Magazine)](https://www.smashingmagazine.com/2025/07/design-patterns-ai-interfaces/)
- [7 Key Design Patterns for AI Interfaces (UX Planet)](https://uxplanet.org/7-key-design-patterns-for-ai-interfaces-893ab96988f6)
- [GenUI (Nielsen Norman Group)](https://nngroup.com/articles/genui-buttons-and-checkboxes)
- [Designing generative UI in an agent-native world (Builder.io)](https://www.builder.io/blog/designing-generative-ui-in-an-agent-native-world)
- [AI UX patterns (Lazarev)](https://www.lazarev.agency/articles/ai-ux-patterns)
- [AI-native UX design (Eleken)](https://www.eleken.co/blog-posts/ai-native-ux-design)

**면접 AI**

- [InterPilot 논문 (arXiv 2602.20891)](https://arxiv.org/abs/2602.20891) — 연구
- [Inside InterPilot (NUS)](https://www.comp.nus.edu.sg/features/inside-interpilot-an-ai-assistant-for-job-interviewers/) — 연구진의 요약
- [The 8 interview intelligence platforms to consider in 2026 (Greenhouse)](https://www.greenhouse.com/blog/interview-intelligence-platforms)
- [Top 12 Interview Intelligence Platforms for 2026 (SocialTalent)](https://www.socialtalent.com/blog/recruiting/top-12-interview-intelligence-platforms)
- [Interview intelligence platforms (Select Software Reviews)](https://www.selectsoftwarereviews.com/buyer-guide/interview-intelligence-platforms)
- [Metaview vs BrightHire (Noon)](https://www.noon.ai/compare/metaview-vs-brighthire)
- [BrightHire vs Metaview (G2)](https://www.g2.com/compare/brighthire-vs-metaview)
- [Greenhouse Voice AI](https://www.greenhouse.com/product-features/greenhouse-voice-ai)
- [Interview copilot guide (CultureMonkey)](https://www.culturemonkey.io/hummer-ai/interview-intelligence/interview-copilot/)
- [AI interview assistant (Recruiterflow)](https://recruiterflow.com/glossary/ai-interview-assistant/)
- [뷰인터HR 소개 (AceRound)](https://www.aceround.app/ko/blog/viewinter-ai-interview-korea/)
- [AI면접 지원자한텐 뭐가 좋나요 (잡플래닛)](https://www.jobplanet.co.kr/contents/news-6198/AI면접-지원자한텐-뭐가-좋나요)
- [국내 AI 채용 현황 글 (링커리어)](https://community.linkareer.com/best/6268424)

**규제와 공정성**

- [FPF 2026 Best Practices for AI and Workplace Tech](https://fpf.org/wp-content/uploads/2026/08/FPF-2026-Best-Practices-for-AI-and-WA-Tech-R3-1.pdf)
- [State AI hiring tool regulations (Reed Smith)](https://www.reedsmith.com/our-insights/blogs/employment-law-watch/102mqfg/state-ai-hiring-tool-regulations-filling-federal-void/)
- [Job interview bots: legal risks (HR Reporter)](https://www.hrreporter.com/focus-areas/automation-ai/job-interview-bots-the-hidden-legal-risks-of-ai-job-interviews/394450)
- [AI interview agents redefine the job application (Reworked)](https://reworked.co/employee-experience/ai-interview-agents-redefine-the-job-application/)
- [AI-powered recruitment (World Economic Forum)](https://www.weforum.org/stories/2025/09/ai-powered-recruitment-inclusion-transparency)
