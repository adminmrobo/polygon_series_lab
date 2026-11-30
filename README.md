**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 그릴 수 있는 등비급수 — 정다각형 속 나선의 넓이

정다각형의 각 변의 중점을 이으면 안에 같은 모양의 작은 정다각형이 생깁니다. 이것을 끝없이 되풀이하며 모서리 조각을 칠한 나선 하나로 **등비수열 → 로그 눈금 → 등비급수 → 단위 읽기**를 차례로 보는 데이터시각화 연구실 해설입니다. 연구실 스킬 ai-lab-explainer v1.19("낮의 연구실", 흰 배경)와 비전공자판 ai-lab-explainer-plain v1.5(원리 먼저 교수법 P1~P7 내장)를 따릅니다. **조수 하루와 인턴 시아가 서로 묻고 답하며** 나아가고, 박사·초파리 연구원·주판봇·인턴 모아·방청석 X1~X3가 돕습니다.

- 사이트: https://adminmrobo.github.io/polygon_series_lab/
- 글 · 안상선 ((주)M-Robo 대표) · [저자 소개](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 단계 | 내용 | 시각화 포인트 |
|---|---|---|
| ① 중점 | 변의 중점을 이으면 넓이 r = cos²(π/n)배인 닮은꼴 | 버블 차트: 반지름이 아니라 넓이로 |
| ② 등비수열 | 넓이 1, r, r², … | 로그 눈금이면 곧은 직선 |
| ③ 등비급수 | 부분합이 1/(1 − r)에 멈춤, 99% 도달 조각 수 | 누적 그래프 + 끝값 점선 + 기준선 |
| ④ 단위 | S는 "첫 조각 = 1" 단위, 실제 넓이는 언제나 도형의 **1/n** | 이중 축 대신 두 차트로 |
| AI 판단 코너 | AI가 쓴 보고 문장을 단위·가정·상식으로 점검 | 계산이 맞아도 결론은 틀릴 수 있음 |
| 대결 | 포스터를 가장 많이 칠하려면 몇 각형? → 초파리 승 (F), 심판 시아 | 축 제목 읽기 |
| 연습 | 정팔각형으로 r·S·실제 몫 계산 + 해석 문장 고르기 (자동 채점) | 보고서 한 줄 쓰기 |

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 원자료와 검산

- 바탕: matharium 인포그래픽 「A regular polygon is a geometric series you can draw」(사용자 제공 이미지, 원 게시물 주소·게시일 미확인). 원본 그림은 저장소에 넣지 않았고, 도형과 차트는 모두 새로 그렸습니다.
- 원자료의 r·S 예시 네 가지(삼각형 1/4·4/3, 정사각형 1/2·2, 정오각형 (3 + √5)/8·≈2.89, 정육각형 3/4·4)는 검산해 맞습니다.
- 고친 곳 두 가지: "꼭짓점을 잇는다" → "변의 중점을 잇는다"(꼭짓점끼리 이으면 n에 따라 다른 도형이 되거나, 정오각형처럼 닮은꼴이어도 넓이비가 약 0.146으로 달라짐), "색칠한 넓이 = 1/(1 − cos²(π/n))" → "첫 조각을 1로 둔 크기 S". 실제 넓이 = 도형의 1/n은 이 페이지에서 더한 결론입니다.
- 검산: `python3 code/check_numbers.py` (도형을 실제로 100단계 쪼개 넓이를 잼)

## 폴더

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

다시 만들기: `python3 build/kg_defs.py && node build/build.js`

## 교수법 자가 채점 (v2.0, plain v1.5 9-2장)

| 원칙 | 점수 | 근거 |
|---|---|---|
| P1 원리 먼저 | 3 | 단계마다 박사의 상황 질문과 "왜 이 방법을 쓰나"가 수식보다 앞 |
| P2 과정 한 번 보이기 | 3 | 단계마다 "숫자로 한 번 해 보기", 연습 문제에 단계별 풀이 |
| P3 기호는 말로 먼저 | 3 | 하루·시아 문답에서 cos·π·r<sup>k</sup>·S<sub>k</sub> 읽는 법과 뜻을 먼저 말함, 기호 풀이 접기 |
| P4 맥락과 연결 | 3 | 단계마다 "지금 위치" 줄, 이 단계의 한계 → 다음 단계, 30초 복습 두 곳 |
| P5 현장 연결 | 2 | 버블 차트·로그 눈금·누적 그래프·이중 축·보고서 문장 (실제 데이터 사례는 없음) |
| P6 AI 결과 판단력 | 3 | AI 판단 코너(단위·가정·상식 세 질문), 주판봇을 "AI 결과를 그대로 믿는 쪽"으로 |
| P7 존중하는 어조 | 3 | 안심 신호 단계마다, 금지 별칭·금지어 0건 |
| 합계 | **20 / 21** | 양호 |

캐릭터 이름·설정·그림은 저작권자 안상선의 허락 없이 사용할 수 없습니다.

---

<a id="en"></a>

# Drawable geometric series — the area of a spiral inside a regular polygon

Join the midpoints of the sides of a regular polygon and a smaller polygon of the same shape appears inside. Repeating this endlessly and shading the corner pieces gives a single spiral. This data-visualization lab explainer walks through **geometric sequence → logarithmic scale → geometric series → reading the units**, in order. It follows the lab skill ai-lab-explainer v1.19 ("Daytime Lab", white background) and the plain-language version ai-lab-explainer-plain v1.5 (principle-first teaching method P1–P7 built in). **The assistant Haru and intern Sia ask and answer each other** as the story moves on, with the Doctor, the Fruit Fly Researcher, AbaBot, intern Moa, and audience members X1–X3 helping along.

- Site: https://adminmrobo.github.io/polygon_series_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Steps | Content | Visualization points |
|---|---|---|
| ① Midpoints | Joining the midpoints gives a similar shape with area ratio r = cos²(π/n) | Bubble chart: by area, not by radius |
| ② Geometric sequence | Areas 1, r, r², … | On a log scale, a straight line |
| ③ Geometric series | Partial sums level off at 1/(1 − r); pieces needed to reach 99% | Cumulative graph + dotted line at the limit + reference line |
| ④ Units | S is in units where "the first piece = 1"; the real area is always **1/n** of the shape | Two charts instead of a dual axis |
| AI judgment corner | Check AI-written report sentences for units, assumptions, and common sense | The arithmetic can be right while the conclusion is wrong |
| Showdown | Which polygon covers the poster the most? → Fruit Fly wins (F), judge Sia | Reading axis labels |
| Practice | Compute r, S, and the real share for a regular octagon, then pick the right interpretation sentence (auto-graded) | Write one line for a report |

## Language

This series is available in the Korean original and six translations.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: on your first visit to the Korean page, if your browser language is supported, you are moved to that language version. If you open a translation URL, it opens as is.
- Add `?lang=en` (or similar) to the end of the address to open directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Source material and checks

- Based on the matharium infographic "A regular polygon is a geometric series you can draw" (image supplied by the user; original post URL and date not confirmed). The original image is not included in the repository; the shapes and charts were all redrawn from scratch.
- The four r and S examples in the source (triangle 1/4 and 4/3, square 1/2 and 2, regular pentagon (3 + √5)/8 ≈ 2.89, regular hexagon 3/4 and 4) check out correctly.
- Two corrections: "connect the vertices" → "connect the midpoints of the sides" (joining vertices produces different shapes depending on n, and even for a regular pentagon, which is similar, the area ratio comes out to about 0.146 instead), and "shaded area = 1/(1 − cos²(π/n))" → "size S with the first piece set to 1". The conclusion that the real area = 1/n of the shape is a conclusion drawn on this page.
- Check: `python3 code/check_numbers.py` (actually splits the shape into 100 steps and measures the area)

## Folder

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Rebuild: `python3 build/kg_defs.py && node build/build.js`

## Self-assessment of teaching method (v2.0, plain v1.5 chapter 9-2)

| Principle | Score | Basis |
|---|---|---|
| P1 Principle first | 3 | At each step, the Doctor's situational question and "why this method?" come before the formulas |
| P2 Show the process once | 3 | At each step, "try it once with numbers"; the practice problems include step-by-step solutions |
| P3 Say symbols in words first | 3 | In the Haru–Sia Q&A, the reading and meaning of cos, π, r<sup>k</sup>, and S<sub>k</sub> are stated first; symbol-level workings are collapsed |
| P4 Context and connections | 3 | Each step has a "where we are now" line, the limit of this step → next step, and 30-second review in two places |
| P5 Connection to the field | 2 | Bubble charts, logarithmic scales, cumulative graphs, dual axes, and report sentences (no real-data case studies included) |
| P6 Judging AI output | 3 | The AI judgment corner (three questions: units, assumptions, common sense); AbaBot is framed as the one who takes AI results at face value |
| P7 Respectful tone | 3 | Reassurance cues at each step; zero banned nicknames and banned words |
| Total | **20 / 21** | Good |

The character names, settings, and illustrations belong to the copyright holder Ahn Sangsun and may not be used without permission.

---

<a id="zh"></a>

# 可以画出的等比级数 — 正多边形中螺旋的面积

连接正多边形各边的中点，内部就会出现一个相似的小正多边形。把这个过程不断重复，并给边缘的碎片上色，就得到一条螺旋。本数据可视化实验室讲解依次看 **等比数列 → 对数刻度 → 等比级数 → 单位解读**。遵循研究室技能 ai-lab-explainer v1.19（“白天的研究室”，白底）与非专业版 ai-lab-explainer-plain v1.5（内置先讲原理的教学法 P1–P7）。**助手哈鲁与实习生西娅一边互相提问一边推进**，博士、果蝇研究员、算盘宝、实习生茉雅以及旁听席 X1–X3 从旁协助。

- 网站：https://adminmrobo.github.io/polygon_series_lab/index.zh.html
- 作者：安尚善（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 步 | 内容 | 可视化要点 |
|---|---|---|
| ① 中点 | 连接各边中点，得到面积比为 r = cos²(π/n) 的相似形 | 气泡图：按面积而非半径 |
| ② 等比数列 | 面积 1, r, r², … | 对数刻度下为一条直线 |
| ③ 等比级数 | 部分和趋于 1/(1 − r)，以及达到 99% 所需的碎片数 | 累积图 + 终值虚线 + 参考线 |
| ④ 单位 | S 是以“第一块碎片 = 1”为单位，实际面积始终是图形的 **1/n** | 用两张图代替双轴图 |
| AI 判断角 | 用单位、假设和常识检查 AI 写的报告语句 | 计算正确，结论也可能错误 |
| 对决 | 要把海报涂得最多，应选几边形？→ 果蝇胜 (F)，裁判西娅 | 读懂坐标轴标题 |
| 练习 | 用正八边形计算 r、S 与实际份额，并选出解释语句（自动评分） | 写一句报告 |

## 语言

本系列提供韩语原版及 6 种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为支持的语言，会跳转到对应语言版本。若直接打开译本地址，则保持原样。
- 在地址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 原始资料与验算

- 素材来源：matharium 信息图「A regular polygon is a geometric series you can draw」（用户提供的图片，原帖地址与发布日期未确认）。原图未收入仓库，图形与图表均为重新绘制。
- 原资料中的四个 r·S 示例（三角形 1/4·4/3，正方形 1/2·2，正五边形 (3 + √5)/8·≈2.89，正六边形 3/4·4）已验算无误。
- 修改两处：“连接顶点” → “连接各边中点”（若连接顶点，所得图形会随 n 变化；即使是正五边形，面积比也会变为约 0.146，不再相似），“着色面积 = 1/(1 − cos²(π/n))” → “以第一块碎片为 1 的大小 S”。实际面积 = 图形的 1/n 是本页推导出的结论。
- 验算：`python3 code/check_numbers.py`（将图形实际切分 100 步并测量面积）

## 文件夹

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

重新生成：`python3 build/kg_defs.py && node build/build.js`

## 教学法自评（v2.0，plain v1.5 第 9-2 章）

| 原则 | 得分 | 依据 |
|---|---|---|
| P1 先讲原理 | 3 | 每一步都先呈现博士的情境提问与“为什么用这种方法”，再给公式 |
| P2 展示过程 | 3 | 每一步都有“用数字试算一次”，练习题附分步解答 |
| P3 先用语言讲符号 | 3 | 哈鲁与西娅的问答中先说明如何读 cos、π、r<sup>k</sup>、S<sub>k</sub> 及其含义，符号推导折叠收起 |
| P4 联系语境 | 3 | 每一步都有“当前位置”提示、本步局限 → 下一步的衔接，以及两处 30 秒复习 |
| P5 联系实际 | 2 | 气泡图、对数刻度、累积图、双轴图、报告语句（无真实数据案例） |
| P6 AI 结果判断力 | 3 | AI 判断角（单位、假设、常识三问），把算盘宝塑造成“照单全收 AI 结果”的角色 |
| P7 尊重的语气 | 3 | 每一步都有安心提示，禁用别称与禁用词为 0 处 |
| 合计 | **20 / 21** | 良好 |

角色名称、设定与插画未经版权所有者安相善许可，不得使用。

---

<a id="ja"></a>

# 描ける等比級数 — 正多角形の中の螺旋の面積

正多角形の各辺の中点を結ぶと、内側に同じ形の小さな正多角形ができます。これを無限に繰り返し、角の欠片を塗った螺旋ひとつで**等比数列 → 対数目盛 → 等比級数 → 単位の読み方**を順に見るデータ可視化研究室の解説です。研究室スキル ai-lab-explainer v1.19（「昼の研究室」、白背景）と非専門家向け ai-lab-explainer-plain v1.5（原理先行の教授法 P1〜P7 内蔵）に従っています。**助手のハルとインターンのシアが互いに問い答えながら**進み、博士・ショウジョウバエ研究員・アバボット・インターンのモア・傍聴席 X1〜X3が手助けします。

- サイト: https://adminmrobo.github.io/polygon_series_lab/index.ja.html
- 執筆 · Ahn Sangsun（株式会社M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 段階 | 内容 | 可視化のポイント |
|---|---|---|
| ① 中点 | 辺の中点を結ぶと、面積が r = cos²(π/n) 倍の相似形になる | バブルチャート：半径ではなく面積で |
| ② 等比数列 | 面積 1, r, r², … | 対数目盛なら直線になる |
| ③ 等比級数 | 部分和が 1/(1 − r) に止まる、99%到達の欠片数 | 累積グラフ + 最終値の点線 + 基準線 |
| ④ 単位 | Sは「最初の欠片 = 1」の単位、実際の面積は常に図形の**1/n** | 二軸ではなく二つのチャートで |
| AIの判断コーナー | AIが書いた報告文を単位・仮定・常識で点検 | 計算が合っても結論は誤りうる |
| 対決 | ポスターを最も多く塗るには何角形？ → ショウジョウバエの勝ち (F)、審判はシア | 軸タイトルの読み方 |
| 演習 | 正八角形で r・S・実際の割合を計算し、解釈の文を選ぶ（自動採点） | 報告の一文を書く |

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて訪れた場合、ブラウザの言語が対応言語ならその言語版に移動します。翻訳版のアドレスで開けばそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 原資料と検算

- 素材：matharium のインフォグラフィック「A regular polygon is a geometric series you can draw」（ユーザー提供の画像、元投稿のアドレス・投稿日は未確認）。元の図は保存庫に入れておらず、図形とチャートはすべて新しく描き直しました。
- 原資料の r・S の例四つ（三角形 1/4・4/3、正方形 1/2・2、正五角形 (3 + √5)/8・≈2.89、正六角形 3/4・4）は検算して正しいことを確認しました。
- 直した点は二つ：「頂点を結ぶ」→「辺の中点を結ぶ」（頂点同士を結ぶと、nによって別の図形になったり、正五角形のように相似であっても面積比が約0.146と変わったりする）、「塗った面積 = 1/(1 − cos²(π/n))」→「最初の欠片を1とした大きさS」。実際の面積 = 図形の1/n は、このページで導いた結論です。
- 検算：`python3 code/check_numbers.py`（図形を実際に100段階に分けて面積を測る）

## フォルダ

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

作り直し：`python3 build/kg_defs.py && node build/build.js`

## 教授法の自己採点（v2.0、plain v1.5 9-2章）

| 原則 | 点数 | 根拠 |
|---|---|---|
| P1 原理先行 | 3 | 各段階で博士の状況の問いと「なぜこの方法を使うか」が数式より先 |
| P2 過程を一度見せる | 3 | 各段階で「数字で一度やってみる」、演習問題に段階ごとの解答 |
| 記号は言葉で先に | 3 | ハル・シアの問答で cos・π・r<sup>k</sup>・S<sub>k</sub> の読み方と意味を先に述べ、記号の解説は折りたたむ |
| P4 文脈とのつながり | 3 | 各段階に「今の位置」の行、その段階の限界 → 次の段階、30秒の復習が二か所 |
| P5 現場とのつながり | 2 | バブルチャート・対数目盛・累積グラフ・二軸・報告文（実データの事例はなし） |
| P6 AIの結果を判断する力 | 3 | AIの判断コーナー（単位・仮定・常識の三つの問い）、アバボットを「AIの結果をそのまま信じる側」に |
| P7 尊重する語り口 | 3 | 安心のシグナルを各段階に、禁止の別名・禁止語は0件 |
| 合計 | **20 / 21** | 良好 |

キャラクターの名前・設定・絵は著作権者 Ahn Sangsun の許諾なしに使用できません。

---

<a id="uz"></a>

# Chizsa boʻladigan geometrik qator — muntazam koʻpburchak ichidagi spiral yuzasi

Koʻpburchakning har bir tomoni oʻrtasini tutashtirsak, ichida oʻsha shaklda kichikroq koʻpburchak hosil boʻladi. Buni cheksiz takrorlab, burchak boʻlaklarini boʻyagan spiral bilan **geometrik ketma-ketlik → logarifmik shkala → geometrik qator → birlikni oʻqish** tartibida koʻrib chiqamiz. Bu maʼlumot vizualizatsiyasi laboratoriyasining izohidir. Laboratoriya skili ai-lab-explainer v1.19 ("Kun laboratoriyasi", oq fon) va oddiy-odamlar uchun ai-lab-explainer-plain v1.5 (avval tamoyil, oʻqitish usuli P1~P7 ichida) asosida. **Yordamchi Haru va stajyor Sia bir-biriga savol berib javob topadi**; doktor, meva pashshasi tadqiqotchisi, AbaBot, stajyor Moa va tomoshabinlar X1~X3 yordam beradi.

- Sayt: https://adminmrobo.github.io/polygon_series_lab/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Qadam | Mazmun | Vizualizatsiya nuqtalari |
|---|---|---|
| ① Oʻrta nuqtalar | Tomon oʻrtalarini tutashtirsak, yuzasi r = cos²(π/n) marta boʻlgan oʻxshash shakl hosil boʻladi | Pufakchali diagramma: radius emas, yuza boʻyicha |
| ② Geometrik ketma-ketlik | Yuzalar 1, r, r², … | Logarifmik shkalada toʻgʻri chiziq boʻladi |
| ③ Geometrik qator | Qisman yigʻindi 1/(1 − r) ga yaqinlashadi, 99% ga yetadigan boʻlaklar soni | Toʻplangan grafik + oxirgi qiymat nuqtali chizigʻi + chegara chizigʻi |
| ④ Birlik | S — "birinchi boʻlak = 1" birligi, haqiqiy yuza esa har doim shaklning **1/n** qismi | Ikki oʻqli grafik oʻrniga ikkita diagramma |
| AI hukm burchagi | AI yozgan hisobotni birlik, taxmin va sog‘lom fikr bo‘yicha tekshiring | Hisob toʻgʻri boʻlsa ham xulosa notoʻgʻri boʻlishi mumkin |
| Bellashuv | Plakatni eng koʻp boʻyash uchun nechta burchakli? → Pashsha gʻolib (F), hakam Sia | Oʻq sarlavhasini oʻqish |
| Mashq | Muntazam sakkizburchak bilan r·S·haqiqiy ulush hisoblash + izohni tanlash (avtomatik baholash) | Hisobotning bir qatorini yozish |

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash katagidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili bilan kirsangiz, u oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Manba maʼlumotlari va tekshiruv

- Asos: matharium infografikasi «A regular polygon is a geometric series you can draw» (foydalanuvchi taqdim etgan rasm, asl post manzili va sanasi aniqlanmagan). Asl rasm repozitoriyaga kiritilmagan, shakl va diagrammalar yangidan chizilgan.
- Manba misollarining r va S qiymatlari toʻrttasi (uchburchak 1/4·4/3, kvadrat 1/2·2, muntazam beshburchak (3 + √5)/8·≈2.89, muntazam oltiburchak 3/4·4) tekshirildi va toʻgʻri.
- Ikki joy tuzatildi: "uchlarini tutashtiring" → "tomonlarining oʻrtasini tutashtiring" (uchlarini tutashtirsak, n ga qarab boshqa shakl chiqadi yoki beshburchakda yuza nisbati ≈0.146 boʻladi), "boyalgan yuza = 1/(1 − cos²(π/n))" → "birinchi boʻlakni 1 deb olingan S". Haqiqiy yuza = shaklning 1/n qismi — bu sahifada chiqarilgan xulosa.
- Tekshirish: `python3 code/check_numbers.py` (shakl haqiqatda 100 bosqichda boʻlinib yuzasi oʻlchanadi)

## Papka

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Qayta yaratish: `python3 build/kg_defs.py && node build/build.js`

## Oʻqitish usulini oʻz-oʻzini baholash (v2.0, plain v1.5 9-2-bob)

| Tamoyil | Ball | Asos |
|---|---|---|
| P1 Avval tamoyil | 3 | Har bosqichda doktorning vaziyat savoli va "nega bu usul" formuladan oldin keladi |
| P2 Jarayonni bir marta koʻrsatish | 3 | Har bosqichda "raqamda bir marta sinab koʻring", mashqlarda bosqichma-bosqich yechim |
| P3 Belgilarni avval soʻz bilan | 3 | Haru va Sia savol-javobida cos·π·r<sup>k</sup>·S<sub>k</sub> ni oʻqish va maʼnosi avval aytiladi, belgi yechimi yigʻiladigan qilingan |
| P4 Kontekst va bogʻlanish | 3 | Har bosqichda "hozirgi oʻrin" qatori, bosqich chegarasi → keyingi bosqich, ikki joyda 30 soniyalik takrorlash |
| P5 Amaliyotga bogʻlash | 2 | Pufakchali diagramma, logarifmik shkala, toʻplangan grafik, ikki oʻqli grafik, hisobot jumlalari (haqiqiy maʼlumot misoli yoʻq) |
| P6 AI natijasini baholash | 3 | AI hukm burchagi (birlik, taxmin, sog‘lom fikr uchta savol), AbaBot "AI natijasiga koʻr-koʻrona ishonuvchi" tomonda |
| P7 Hurmat bilan ohang | 3 | Har bosqichda xavfsizlik signali, taqiqlangan taxallus va soʻzlar 0 ta |
| Jami | **20 / 21** | Yaxshi |

Qahramonlar nomi, sozlamasi va rasmlari mualliflik huquqi egasi Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

---

<a id="ru"></a>

# Geometric series you can draw — the area of spirals inside regular polygons

Соединив середины сторон правильного многоугольника, внутри получаем меньший многоугольник той же формы. Повторяя это без конца и закрашивая угловые куски, получаем одну спираль. Это лабораторный разбор по визуализации данных, который последовательно показывает **геометрическую последовательность → логарифмическую шкалу → геометрический ряд → чтение единиц**. Следует навыку ai-lab-explainer v1.19 («Дневная лаборатория», белый фон) и его версии для непрофессионалов ai-lab-explainer-plain v1.5 (сначала принцип, методика P1–P7). **Ассистент Ха́ру и стажёрка Сия спрашивают и отвечают друг другу**, а помогают доктор, исследователь-дрозофила, АбаБот, стажёрка Моа и зрители X1–X3.

- Сайт: https://adminmrobo.github.io/polygon_series_lab/index.ru.html
- Текст · Ан Сансун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Step | Содержание | Точки визуализации |
|---|---|---|
| ① Середины | Соединив середины сторон, получаем подобную фигуру с площадью r = cos²(π/n) | Пузырьковая диаграмма: по площади, а не по радиусу |
| ② Геометрическая последовательность | Площади 1, r, r², … | На логарифмической шкале — прямая линия |
| ③ Геометрический ряд | Частичные суммы стремятся к 1/(1 − r); число кусков для достижения 99% | Накопительный график + пунктир конечного значения + опорная линия |
| ④ Единицы | S — в единице «первый кусок = 1», а реальная площадь всегда **1/n** фигуры | Два графика вместо двойной оси |
| Уголок суждения ИИ | Проверяем текст отчёта ИИ по единицам, допущениям и здравому смыслу | Расчёт может быть верным, а вывод — ошибочным |
| Поединок | Какой многоугольник закрасит больше всего площади постера? → Победила дрозофила (F), судья — Сия | Чтение подписей осей |
| Упражнение | Вычислить r, S и реальную долю для правильного восьмиугольника + выбрать фразу-интерпретацию (автопроверка) | Написать одну строку отчёта |

## Язык

Этот цикл доступен в оригинале на корейском и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается браузером.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется переводная версия. Если вы зашли по адресу перевода, страница открывается как есть.
- Чтобы открыть сразу на нужном языке, добавьте в адрес, например, `?lang=en`.
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Исходные данные и проверка

- Основа: инфографика matharium «A regular polygon is a geometric series you can draw» (изображение, предоставленное пользователем; исходный адрес и дата публикации не установлены). Исходный рисунок не включён в репозиторий, все фигуры и графики нарисованы заново.
- Четыре примера r и S из исходных данных (треугольник 1/4 и 4/3, квадрат 1/2 и 2, правильный пятиугольник (3 + √5)/8 ≈ 2.89, правильный шестиугольник 3/4 и 4) проверены и верны.
- Две исправленные формулировки: «соединяем вершины» → «соединяем середины сторон» (соединение вершин даёт разные фигуры в зависимости от n, а для пятиугольника отношение площадей ≈ 0.146, хотя фигура подобна), «площадь закрашенной части = 1/(1 − cos²(π/n))» → «размер S при первом куске, равном 1». Вывод «реальная площадь = 1/n фигуры» сделан на этой странице.
- Проверка: `python3 code/check_numbers.py` (фигуры реально делятся на 100 шагов, площади измеряются)

## Папка

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Пересборка: `python3 build/kg_defs.py && node build/build.js`

## Самопроверка методики (v2.0, plain v1.5, глава 9-2)

| Принцип | Оценка | Основание |
|---|---|---|
| P1 Сначала принцип | 3 | На каждом этапе сначала ситуация доктора и «зачем этот метод», а формулы — после |
| P2 Показать процесс | 3 | На каждом этапе «попробуйте на числах», в упражнениях пошаговое решение |
| P3 Знаки сначала словами | 3 | В диалоге Ха́ру и Сии сначала объясняется, как читать cos, π, r<sup>k</sup>, S<sub>k</sub>, формулы свёрнуты |
| P4 Контекст и связь | 3 | В каждом шаге — строка «текущее положение», предел этого шага → следующий шаг, и два места для повторения за 30 секунд |
| P5 Связь с практикой | 2 | Пузырьковая диаграмма, логарифмическая шкала, накопительный график, двойная ось, фразы отчёта (реальных примеров данных нет) |
| P6 Умение судить о результатах ИИ | 3 | Уголок суждения ИИ (три вопроса: единицы, допущения, здравый смысл), АбаБот — тот, кто принимает результаты ИИ на веру |
| P7 Уважительный тон | 3 | Сигналы успокоения на каждом этапе, запрещённых псевдонимов и слов — 0 |
| Итого | **20 / 21** | Хорошо |

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

---

<a id="vi"></a>

# Cấp số nhân có thể vẽ — diện tích đường xoắn trong đa giác đều

Nối trung điểm các cạnh của một đa giác đều sẽ tạo ra một đa giác đều nhỏ đồng dạng bên trong. Lặp lại việc này không ngừng và tô màu các mảnh ở góc, bạn sẽ có một đường xoắn để xem lần lượt **cấp số nhân → thang logarit → chuỗi hình học → cách đọc đơn vị**. Đây là bài giải thích của phòng thí nghiệm trực quan hóa dữ liệu, theo kỹ năng ai-lab-explainer v1.19 ("Phòng thí nghiệm ban ngày", nền trắng) và ai-lab-explainer-plain v1.5 (nguyên lý trước, phương pháp P1~P7 tích hợp). **Trợ lý Haru và thực tập sinh Sia hỏi đáp lẫn nhau** để tiến lên; Tiến sĩ, Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Moa và khán giả X1~X3 cùng hỗ trợ.

- Trang web: https://adminmrobo.github.io/polygon_series_lab/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Bước | Nội dung | Điểm trực quan hóa |
|---|---|---|
| ① Trung điểm | Nối trung điểm các cạnh ta được hình đồng dạng có tỉ lệ diện tích r = cos²(π/n) | Biểu đồ bong bóng: dùng diện tích, không dùng bán kính |
| ② Cấp số nhân | Diện tích 1, r, r², … | Thang logarit cho đường thẳng |
| ③ Chuỗi hình học | Tổng riêng tiến tới 1/(1 − r), số mảnh đạt 99% | Biểu đồ lũy kế + đường chấm giá trị cuối + đường chuẩn |
| ④ Đơn vị | S là đơn vị "mảnh đầu tiên = 1", diện tích thực luôn là **1/n** của hình | Hai biểu đồ thay vì trục kép |
| Góc phán đoán AI | Kiểm tra câu báo cáo do AI viết theo đơn vị, giả định và lẽ thường | Phép tính đúng vẫn có thể cho kết luận sai |
| Đối đầu | Muốn tô được nhiều nhất trên poster, chọn đa giác nào? → Ruồi giấm thắng (F), trọng tài Sia | Đọc tiêu đề trục |
| Bài tập | Tính r·S·phần thực cho bát giác đều + chọn câu giải thích (chấm tự động) | Viết một dòng báo cáo |

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Dữ liệu gốc và kiểm tra

- Nguồn cảm hứng: infographic của matharium 「A regular polygon is a geometric series you can draw」 (hình do người dùng cung cấp, chưa xác nhận địa chỉ và ngày đăng gốc). Hình gốc không được đưa vào kho; mọi hình và biểu đồ đều được vẽ lại mới.
- Bốn ví dụ r·S trong tài liệu gốc (tam giác 1/4·4/3, vuông 1/2·2, ngũ giác (3 + √5)/8·≈2.89, lục giác 3/4·4) đã được kiểm tra và đúng.
- Hai chỗ đã sửa: "nối các đỉnh" → "nối trung điểm các cạnh" (nối đỉnh sẽ cho hình khác nhau tùy n, và dù đồng dạng như ngũ giác thì tỉ lệ diện tích cũng khác khoảng 0.146), và "diện tích tô màu = 1/(1 − cos²(π/n))" → "kích thước S với mảnh đầu tiên bằng 1". Diện tích thực = 1/n của hình là kết luận được rút ra trên trang này.
- Kiểm tra: `python3 code/check_numbers.py` (cắt hình thật thành 100 bước và đo diện tích)

## Thư mục

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Dựng lại: `python3 build/kg_defs.py && node build/build.js`

## Tự chấm phương pháp dạy (v2.0, plain v1.5 mục 9-2)

| Nguyên tắc | Điểm | Căn cứ |
|---|---|---|
| P1 Nguyên lý trước | 3 | Mỗi bước, câu hỏi tình huống của Tiến sĩ và "vì sao dùng cách này" đứng trước công thức |
| P2 Cho thấy quá trình | 3 | Mỗi bước có "thử bằng số", bài tập có lời giải từng bước |
| P3 Ký hiệu nói bằng lời trước | 3 | Trong hội thoại Haru–Sia có cách đọc cos·π·r<sup>k</sup>·S<sub>k</sub> và ý nghĩa nói trước, phần ký hiệu được thu gọn |
| P4 Bối cảnh và liên kết | 3 | Mỗi bước có dòng "vị trí hiện tại", giới hạn của bước sang bước sau, và ôn tập 30 giây ở hai chỗ |
| P5 Liên hệ thực địa | 2 | Biểu đồ bong bóng, thang logarit, biểu đồ lũy kế, trục kép, câu báo cáo (không có ví dụ dữ liệu thật) |
| P6 Đánh giá kết quả AI | 3 | Góc phán đoán AI (ba câu hỏi về đơn vị, giả định, lẽ thường); AbaBot đại diện cho việc "tin tuyệt đối kết quả AI" |
| P7 Giọng điệu tôn trọng | 3 | Có tín hiệu trấn an ở mỗi bước, 0 biệt danh và từ cấm |
| Tổng | **20 / 21** | Đạt |

Tên nhân vật, thiết lập và hình ảnh thuộc quyền của tác giả Ahn Sangsun; không được sử dụng khi chưa có sự cho phép.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Drawable geometric series — the area of a spiral inside a regular polygon

Join the midpoints of the sides of a regular polygon and a smaller polygon of the same shape appears inside. Repeating this endlessly and shading the corner pieces gives a single spiral. This data-visualization lab explainer walks through **geometric sequence → logarithmic scale → geometric series → reading the units**, in order. It follows the lab skill ai-lab-explainer v1.19 ("Daytime Lab", white background) and the plain-language version ai-lab-explainer-plain v1.5 (principle-first teaching method P1–P7 built in). **The assistant Haru and intern Sia ask and answer each other** as the story moves on, with the Doctor, the Fruit Fly Researcher, AbaBot, intern Moa, and audience members X1–X3 helping along.

- Site: https://adminmrobo.github.io/polygon_series_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Steps | Content | Visualization points |
|---|---|---|
| ① Midpoints | Joining the midpoints gives a similar shape with area ratio r = cos²(π/n) | Bubble chart: by area, not by radius |
| ② Geometric sequence | Areas 1, r, r², … | On a log scale, a straight line |
| ③ Geometric series | Partial sums level off at 1/(1 − r); pieces needed to reach 99% | Cumulative graph + dotted line at the limit + reference line |
| ④ Units | S is in units where "the first piece = 1"; the real area is always **1/n** of the shape | Two charts instead of a dual axis |
| AI judgment corner | Check AI-written report sentences for units, assumptions, and common sense | The arithmetic can be right while the conclusion is wrong |
| Showdown | Which polygon covers the poster the most? → Fruit Fly wins (F), judge Sia | Reading axis labels |
| Practice | Compute r, S, and the real share for a regular octagon, then pick the right interpretation sentence (auto-graded) | Write one line for a report |

## Language

This series is available in the Korean original and six translations.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: on your first visit to the Korean page, if your browser language is supported, you are moved to that language version. If you open a translation URL, it opens as is.
- Add `?lang=en` (or similar) to the end of the address to open directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Source material and checks

- Based on the matharium infographic "A regular polygon is a geometric series you can draw" (image supplied by the user; original post URL and date not confirmed). The original image is not included in the repository; the shapes and charts were all redrawn from scratch.
- The four r and S examples in the source (triangle 1/4 and 4/3, square 1/2 and 2, regular pentagon (3 + √5)/8 ≈ 2.89, regular hexagon 3/4 and 4) check out correctly.
- Two corrections: "connect the vertices" → "connect the midpoints of the sides" (joining vertices produces different shapes depending on n, and even for a regular pentagon, which is similar, the area ratio comes out to about 0.146 instead), and "shaded area = 1/(1 − cos²(π/n))" → "size S with the first piece set to 1". The conclusion that the real area = 1/n of the shape is a conclusion drawn on this page.
- Check: `python3 code/check_numbers.py` (actually splits the shape into 100 steps and measures the area)

## Folder

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Rebuild: `python3 build/kg_defs.py && node build/build.js`

## Self-assessment of teaching method (v2.0, plain v1.5 chapter 9-2)

| Principle | Score | Basis |
|---|---|---|
| P1 Principle first | 3 | At each step, the Doctor's situational question and "why this method?" come before the formulas |
| P2 Show the process once | 3 | At each step, "try it once with numbers"; the practice problems include step-by-step solutions |
| P3 Say symbols in words first | 3 | In the Haru–Sia Q&A, the reading and meaning of cos, π, r<sup>k</sup>, and S<sub>k</sub> are stated first; symbol-level workings are collapsed |
| P4 Context and connections | 3 | Each step has a "where we are now" line, the limit of this step → next step, and 30-second review in two places |
| P5 Connection to the field | 2 | Bubble charts, logarithmic scales, cumulative graphs, dual axes, and report sentences (no real-data case studies included) |
| P6 Judging AI output | 3 | The AI judgment corner (three questions: units, assumptions, common sense); AbaBot is framed as the one who takes AI results at face value |
| P7 Respectful tone | 3 | Reassurance cues at each step; zero banned nicknames and banned words |
| Total | **20 / 21** | Good |

The character names, settings, and illustrations belong to the copyright holder Ahn Sangsun and may not be used without permission.

---

<a id="en"></a>

# Drawable geometric series — the area of a spiral inside a regular polygon

Join the midpoints of the sides of a regular polygon and a smaller polygon of the same shape appears inside. Repeating this endlessly and shading the corner pieces gives a single spiral. This data-visualization lab explainer walks through **geometric sequence → logarithmic scale → geometric series → reading the units**, in order. It follows the lab skill ai-lab-explainer v1.19 ("Daytime Lab", white background) and the plain-language version ai-lab-explainer-plain v1.5 (principle-first teaching method P1–P7 built in). **The assistant Haru and intern Sia ask and answer each other** as the story moves on, with the Doctor, the Fruit Fly Researcher, AbaBot, intern Moa, and audience members X1–X3 helping along.

- Site: https://adminmrobo.github.io/polygon_series_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Steps | Content | Visualization points |
|---|---|---|
| ① Midpoints | Joining the midpoints gives a similar shape with area ratio r = cos²(π/n) | Bubble chart: by area, not by radius |
| ② Geometric sequence | Areas 1, r, r², … | On a log scale, a straight line |
| ③ Geometric series | Partial sums level off at 1/(1 − r); pieces needed to reach 99% | Cumulative graph + dotted line at the limit + reference line |
| ④ Units | S is in units where "the first piece = 1"; the real area is always **1/n** of the shape | Two charts instead of a dual axis |
| AI judgment corner | Check AI-written report sentences for units, assumptions, and common sense | The arithmetic can be right while the conclusion is wrong |
| Showdown | Which polygon covers the poster the most? → Fruit Fly wins (F), judge Sia | Reading axis labels |
| Practice | Compute r, S, and the real share for a regular octagon, then pick the right interpretation sentence (auto-graded) | Write one line for a report |

## Language

This series is available in the Korean original and six translations.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: on your first visit to the Korean page, if your browser language is supported, you are moved to that language version. If you open a translation URL, it opens as is.
- Add `?lang=en` (or similar) to the end of the address to open directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Source material and checks

- Based on the matharium infographic "A regular polygon is a geometric series you can draw" (image supplied by the user; original post URL and date not confirmed). The original image is not included in the repository; the shapes and charts were all redrawn from scratch.
- The four r and S examples in the source (triangle 1/4 and 4/3, square 1/2 and 2, regular pentagon (3 + √5)/8 ≈ 2.89, regular hexagon 3/4 and 4) check out correctly.
- Two corrections: "connect the vertices" → "connect the midpoints of the sides" (joining vertices produces different shapes depending on n, and even for a regular pentagon, which is similar, the area ratio comes out to about 0.146 instead), and "shaded area = 1/(1 − cos²(π/n))" → "size S with the first piece set to 1". The conclusion that the real area = 1/n of the shape is a conclusion drawn on this page.
- Check: `python3 code/check_numbers.py` (actually splits the shape into 100 steps and measures the area)

## Folder

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Rebuild: `python3 build/kg_defs.py && node build/build.js`

## Self-assessment of teaching method (v2.0, plain v1.5 chapter 9-2)

| Principle | Score | Basis |
|---|---|---|
| P1 Principle first | 3 | At each step, the Doctor's situational question and "why this method?" come before the formulas |
| P2 Show the process once | 3 | At each step, "try it once with numbers"; the practice problems include step-by-step solutions |
| P3 Say symbols in words first | 3 | In the Haru–Sia Q&A, the reading and meaning of cos, π, r<sup>k</sup>, and S<sub>k</sub> are stated first; symbol-level workings are collapsed |
| P4 Context and connections | 3 | Each step has a "where we are now" line, the limit of this step → next step, and 30-second review in two places |
| P5 Connection to the field | 2 | Bubble charts, logarithmic scales, cumulative graphs, dual axes, and report sentences (no real-data case studies included) |
| P6 Judging AI output | 3 | The AI judgment corner (three questions: units, assumptions, common sense); AbaBot is framed as the one who takes AI results at face value |
| P7 Respectful tone | 3 | Reassurance cues at each step; zero banned nicknames and banned words |
| Total | **20 / 21** | Good |

The character names, settings, and illustrations belong to the copyright holder Ahn Sangsun and may not be used without permission.

---

<a id="zh"></a>

# 可以画出的等比级数 — 正多边形中螺旋的面积

连接正多边形各边的中点，内部就会出现一个相似的小正多边形。把这个过程不断重复，并给边缘的碎片上色，就得到一条螺旋。本数据可视化实验室讲解依次看 **等比数列 → 对数刻度 → 等比级数 → 单位解读**。遵循研究室技能 ai-lab-explainer v1.19（“白天的研究室”，白底）与非专业版 ai-lab-explainer-plain v1.5（内置先讲原理的教学法 P1–P7）。**助手哈鲁与实习生西娅一边互相提问一边推进**，博士、果蝇研究员、算盘宝、实习生茉雅以及旁听席 X1–X3 从旁协助。

- 网站：https://adminmrobo.github.io/polygon_series_lab/index.zh.html
- 作者：安尚善（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 步 | 内容 | 可视化要点 |
|---|---|---|
| ① 中点 | 连接各边中点，得到面积比为 r = cos²(π/n) 的相似形 | 气泡图：按面积而非半径 |
| ② 等比数列 | 面积 1, r, r², … | 对数刻度下为一条直线 |
| ③ 等比级数 | 部分和趋于 1/(1 − r)，以及达到 99% 所需的碎片数 | 累积图 + 终值虚线 + 参考线 |
| ④ 单位 | S 是以“第一块碎片 = 1”为单位，实际面积始终是图形的 **1/n** | 用两张图代替双轴图 |
| AI 判断角 | 用单位、假设和常识检查 AI 写的报告语句 | 计算正确，结论也可能错误 |
| 对决 | 要把海报涂得最多，应选几边形？→ 果蝇胜 (F)，裁判西娅 | 读懂坐标轴标题 |
| 练习 | 用正八边形计算 r、S 与实际份额，并选出解释语句（自动评分） | 写一句报告 |

## 语言

本系列提供韩语原版及 6 种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为支持的语言，会跳转到对应语言版本。若直接打开译本地址，则保持原样。
- 在地址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 原始资料与验算

- 素材来源：matharium 信息图「A regular polygon is a geometric series you can draw」（用户提供的图片，原帖地址与发布日期未确认）。原图未收入仓库，图形与图表均为重新绘制。
- 原资料中的四个 r·S 示例（三角形 1/4·4/3，正方形 1/2·2，正五边形 (3 + √5)/8·≈2.89，正六边形 3/4·4）已验算无误。
- 修改两处：“连接顶点” → “连接各边中点”（若连接顶点，所得图形会随 n 变化；即使是正五边形，面积比也会变为约 0.146，不再相似），“着色面积 = 1/(1 − cos²(π/n))” → “以第一块碎片为 1 的大小 S”。实际面积 = 图形的 1/n 是本页推导出的结论。
- 验算：`python3 code/check_numbers.py`（将图形实际切分 100 步并测量面积）

## 文件夹

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

重新生成：`python3 build/kg_defs.py && node build/build.js`

## 教学法自评（v2.0，plain v1.5 第 9-2 章）

| 原则 | 得分 | 依据 |
|---|---|---|
| P1 先讲原理 | 3 | 每一步都先呈现博士的情境提问与“为什么用这种方法”，再给公式 |
| P2 展示过程 | 3 | 每一步都有“用数字试算一次”，练习题附分步解答 |
| P3 先用语言讲符号 | 3 | 哈鲁与西娅的问答中先说明如何读 cos、π、r<sup>k</sup>、S<sub>k</sub> 及其含义，符号推导折叠收起 |
| P4 联系语境 | 3 | 每一步都有“当前位置”提示、本步局限 → 下一步的衔接，以及两处 30 秒复习 |
| P5 联系实际 | 2 | 气泡图、对数刻度、累积图、双轴图、报告语句（无真实数据案例） |
| P6 AI 结果判断力 | 3 | AI 判断角（单位、假设、常识三问），把算盘宝塑造成“照单全收 AI 结果”的角色 |
| P7 尊重的语气 | 3 | 每一步都有安心提示，禁用别称与禁用词为 0 处 |
| 合计 | **20 / 21** | 良好 |

角色名称、设定与插画未经版权所有者安相善许可，不得使用。

---

<a id="ja"></a>

# 描ける等比級数 — 正多角形の中の螺旋の面積

正多角形の各辺の中点を結ぶと、内側に同じ形の小さな正多角形ができます。これを無限に繰り返し、角の欠片を塗った螺旋ひとつで**等比数列 → 対数目盛 → 等比級数 → 単位の読み方**を順に見るデータ可視化研究室の解説です。研究室スキル ai-lab-explainer v1.19（「昼の研究室」、白背景）と非専門家向け ai-lab-explainer-plain v1.5（原理先行の教授法 P1〜P7 内蔵）に従っています。**助手のハルとインターンのシアが互いに問い答えながら**進み、博士・ショウジョウバエ研究員・アバボット・インターンのモア・傍聴席 X1〜X3が手助けします。

- サイト: https://adminmrobo.github.io/polygon_series_lab/index.ja.html
- 執筆 · Ahn Sangsun（株式会社M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 段階 | 内容 | 可視化のポイント |
|---|---|---|
| ① 中点 | 辺の中点を結ぶと、面積が r = cos²(π/n) 倍の相似形になる | バブルチャート：半径ではなく面積で |
| ② 等比数列 | 面積 1, r, r², … | 対数目盛なら直線になる |
| ③ 等比級数 | 部分和が 1/(1 − r) に止まる、99%到達の欠片数 | 累積グラフ + 最終値の点線 + 基準線 |
| ④ 単位 | Sは「最初の欠片 = 1」の単位、実際の面積は常に図形の**1/n** | 二軸ではなく二つのチャートで |
| AIの判断コーナー | AIが書いた報告文を単位・仮定・常識で点検 | 計算が合っても結論は誤りうる |
| 対決 | ポスターを最も多く塗るには何角形？ → ショウジョウバエの勝ち (F)、審判はシア | 軸タイトルの読み方 |
| 演習 | 正八角形で r・S・実際の割合を計算し、解釈の文を選ぶ（自動採点） | 報告の一文を書く |

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて訪れた場合、ブラウザの言語が対応言語ならその言語版に移動します。翻訳版のアドレスで開けばそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 原資料と検算

- 素材：matharium のインフォグラフィック「A regular polygon is a geometric series you can draw」（ユーザー提供の画像、元投稿のアドレス・投稿日は未確認）。元の図は保存庫に入れておらず、図形とチャートはすべて新しく描き直しました。
- 原資料の r・S の例四つ（三角形 1/4・4/3、正方形 1/2・2、正五角形 (3 + √5)/8・≈2.89、正六角形 3/4・4）は検算して正しいことを確認しました。
- 直した点は二つ：「頂点を結ぶ」→「辺の中点を結ぶ」（頂点同士を結ぶと、nによって別の図形になったり、正五角形のように相似であっても面積比が約0.146と変わったりする）、「塗った面積 = 1/(1 − cos²(π/n))」→「最初の欠片を1とした大きさS」。実際の面積 = 図形の1/n は、このページで導いた結論です。
- 検算：`python3 code/check_numbers.py`（図形を実際に100段階に分けて面積を測る）

## フォルダ

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

作り直し：`python3 build/kg_defs.py && node build/build.js`

## 教授法の自己採点（v2.0、plain v1.5 9-2章）

| 原則 | 点数 | 根拠 |
|---|---|---|
| P1 原理先行 | 3 | 各段階で博士の状況の問いと「なぜこの方法を使うか」が数式より先 |
| P2 過程を一度見せる | 3 | 各段階で「数字で一度やってみる」、演習問題に段階ごとの解答 |
| 記号は言葉で先に | 3 | ハル・シアの問答で cos・π・r<sup>k</sup>・S<sub>k</sub> の読み方と意味を先に述べ、記号の解説は折りたたむ |
| P4 文脈とのつながり | 3 | 各段階に「今の位置」の行、その段階の限界 → 次の段階、30秒の復習が二か所 |
| P5 現場とのつながり | 2 | バブルチャート・対数目盛・累積グラフ・二軸・報告文（実データの事例はなし） |
| P6 AIの結果を判断する力 | 3 | AIの判断コーナー（単位・仮定・常識の三つの問い）、アバボットを「AIの結果をそのまま信じる側」に |
| P7 尊重する語り口 | 3 | 安心のシグナルを各段階に、禁止の別名・禁止語は0件 |
| 合計 | **20 / 21** | 良好 |

キャラクターの名前・設定・絵は著作権者 Ahn Sangsun の許諾なしに使用できません。

---

<a id="uz"></a>

# Chizsa boʻladigan geometrik qator — muntazam koʻpburchak ichidagi spiral yuzasi

Koʻpburchakning har bir tomoni oʻrtasini tutashtirsak, ichida oʻsha shaklda kichikroq koʻpburchak hosil boʻladi. Buni cheksiz takrorlab, burchak boʻlaklarini boʻyagan spiral bilan **geometrik ketma-ketlik → logarifmik shkala → geometrik qator → birlikni oʻqish** tartibida koʻrib chiqamiz. Bu maʼlumot vizualizatsiyasi laboratoriyasining izohidir. Laboratoriya skili ai-lab-explainer v1.19 ("Kun laboratoriyasi", oq fon) va oddiy-odamlar uchun ai-lab-explainer-plain v1.5 (avval tamoyil, oʻqitish usuli P1~P7 ichida) asosida. **Yordamchi Haru va stajyor Sia bir-biriga savol berib javob topadi**; doktor, meva pashshasi tadqiqotchisi, AbaBot, stajyor Moa va tomoshabinlar X1~X3 yordam beradi.

- Sayt: https://adminmrobo.github.io/polygon_series_lab/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Qadam | Mazmun | Vizualizatsiya nuqtalari |
|---|---|---|
| ① Oʻrta nuqtalar | Tomon oʻrtalarini tutashtirsak, yuzasi r = cos²(π/n) marta boʻlgan oʻxshash shakl hosil boʻladi | Pufakchali diagramma: radius emas, yuza boʻyicha |
| ② Geometrik ketma-ketlik | Yuzalar 1, r, r², … | Logarifmik shkalada toʻgʻri chiziq boʻladi |
| ③ Geometrik qator | Qisman yigʻindi 1/(1 − r) ga yaqinlashadi, 99% ga yetadigan boʻlaklar soni | Toʻplangan grafik + oxirgi qiymat nuqtali chizigʻi + chegara chizigʻi |
| ④ Birlik | S — "birinchi boʻlak = 1" birligi, haqiqiy yuza esa har doim shaklning **1/n** qismi | Ikki oʻqli grafik oʻrniga ikkita diagramma |
| AI hukm burchagi | AI yozgan hisobotni birlik, taxmin va sog‘lom fikr bo‘yicha tekshiring | Hisob toʻgʻri boʻlsa ham xulosa notoʻgʻri boʻlishi mumkin |
| Bellashuv | Plakatni eng koʻp boʻyash uchun nechta burchakli? → Pashsha gʻolib (F), hakam Sia | Oʻq sarlavhasini oʻqish |
| Mashq | Muntazam sakkizburchak bilan r·S·haqiqiy ulush hisoblash + izohni tanlash (avtomatik baholash) | Hisobotning bir qatorini yozish |

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash katagidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili bilan kirsangiz, u oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Manba maʼlumotlari va tekshiruv

- Asos: matharium infografikasi «A regular polygon is a geometric series you can draw» (foydalanuvchi taqdim etgan rasm, asl post manzili va sanasi aniqlanmagan). Asl rasm repozitoriyaga kiritilmagan, shakl va diagrammalar yangidan chizilgan.
- Manba misollarining r va S qiymatlari toʻrttasi (uchburchak 1/4·4/3, kvadrat 1/2·2, muntazam beshburchak (3 + √5)/8·≈2.89, muntazam oltiburchak 3/4·4) tekshirildi va toʻgʻri.
- Ikki joy tuzatildi: "uchlarini tutashtiring" → "tomonlarining oʻrtasini tutashtiring" (uchlarini tutashtirsak, n ga qarab boshqa shakl chiqadi yoki beshburchakda yuza nisbati ≈0.146 boʻladi), "boyalgan yuza = 1/(1 − cos²(π/n))" → "birinchi boʻlakni 1 deb olingan S". Haqiqiy yuza = shaklning 1/n qismi — bu sahifada chiqarilgan xulosa.
- Tekshirish: `python3 code/check_numbers.py` (shakl haqiqatda 100 bosqichda boʻlinib yuzasi oʻlchanadi)

## Papka

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Qayta yaratish: `python3 build/kg_defs.py && node build/build.js`

## Oʻqitish usulini oʻz-oʻzini baholash (v2.0, plain v1.5 9-2-bob)

| Tamoyil | Ball | Asos |
|---|---|---|
| P1 Avval tamoyil | 3 | Har bosqichda doktorning vaziyat savoli va "nega bu usul" formuladan oldin keladi |
| P2 Jarayonni bir marta koʻrsatish | 3 | Har bosqichda "raqamda bir marta sinab koʻring", mashqlarda bosqichma-bosqich yechim |
| P3 Belgilarni avval soʻz bilan | 3 | Haru va Sia savol-javobida cos·π·r<sup>k</sup>·S<sub>k</sub> ni oʻqish va maʼnosi avval aytiladi, belgi yechimi yigʻiladigan qilingan |
| P4 Kontekst va bogʻlanish | 3 | Har bosqichda "hozirgi oʻrin" qatori, bosqich chegarasi → keyingi bosqich, ikki joyda 30 soniyalik takrorlash |
| P5 Amaliyotga bogʻlash | 2 | Pufakchali diagramma, logarifmik shkala, toʻplangan grafik, ikki oʻqli grafik, hisobot jumlalari (haqiqiy maʼlumot misoli yoʻq) |
| P6 AI natijasini baholash | 3 | AI hukm burchagi (birlik, taxmin, sog‘lom fikr uchta savol), AbaBot "AI natijasiga koʻr-koʻrona ishonuvchi" tomonda |
| P7 Hurmat bilan ohang | 3 | Har bosqichda xavfsizlik signali, taqiqlangan taxallus va soʻzlar 0 ta |
| Jami | **20 / 21** | Yaxshi |

Qahramonlar nomi, sozlamasi va rasmlari mualliflik huquqi egasi Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

---

<a id="ru"></a>

# Geometric series you can draw — the area of spirals inside regular polygons

Соединив середины сторон правильного многоугольника, внутри получаем меньший многоугольник той же формы. Повторяя это без конца и закрашивая угловые куски, получаем одну спираль. Это лабораторный разбор по визуализации данных, который последовательно показывает **геометрическую последовательность → логарифмическую шкалу → геометрический ряд → чтение единиц**. Следует навыку ai-lab-explainer v1.19 («Дневная лаборатория», белый фон) и его версии для непрофессионалов ai-lab-explainer-plain v1.5 (сначала принцип, методика P1–P7). **Ассистент Ха́ру и стажёрка Сия спрашивают и отвечают друг другу**, а помогают доктор, исследователь-дрозофила, АбаБот, стажёрка Моа и зрители X1–X3.

- Сайт: https://adminmrobo.github.io/polygon_series_lab/index.ru.html
- Текст · Ан Сансун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Step | Содержание | Точки визуализации |
|---|---|---|
| ① Середины | Соединив середины сторон, получаем подобную фигуру с площадью r = cos²(π/n) | Пузырьковая диаграмма: по площади, а не по радиусу |
| ② Геометрическая последовательность | Площади 1, r, r², … | На логарифмической шкале — прямая линия |
| ③ Геометрический ряд | Частичные суммы стремятся к 1/(1 − r); число кусков для достижения 99% | Накопительный график + пунктир конечного значения + опорная линия |
| ④ Единицы | S — в единице «первый кусок = 1», а реальная площадь всегда **1/n** фигуры | Два графика вместо двойной оси |
| Уголок суждения ИИ | Проверяем текст отчёта ИИ по единицам, допущениям и здравому смыслу | Расчёт может быть верным, а вывод — ошибочным |
| Поединок | Какой многоугольник закрасит больше всего площади постера? → Победила дрозофила (F), судья — Сия | Чтение подписей осей |
| Упражнение | Вычислить r, S и реальную долю для правильного восьмиугольника + выбрать фразу-интерпретацию (автопроверка) | Написать одну строку отчёта |

## Язык

Этот цикл доступен в оригинале на корейском и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается браузером.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется переводная версия. Если вы зашли по адресу перевода, страница открывается как есть.
- Чтобы открыть сразу на нужном языке, добавьте в адрес, например, `?lang=en`.
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Исходные данные и проверка

- Основа: инфографика matharium «A regular polygon is a geometric series you can draw» (изображение, предоставленное пользователем; исходный адрес и дата публикации не установлены). Исходный рисунок не включён в репозиторий, все фигуры и графики нарисованы заново.
- Четыре примера r и S из исходных данных (треугольник 1/4 и 4/3, квадрат 1/2 и 2, правильный пятиугольник (3 + √5)/8 ≈ 2.89, правильный шестиугольник 3/4 и 4) проверены и верны.
- Две исправленные формулировки: «соединяем вершины» → «соединяем середины сторон» (соединение вершин даёт разные фигуры в зависимости от n, а для пятиугольника отношение площадей ≈ 0.146, хотя фигура подобна), «площадь закрашенной части = 1/(1 − cos²(π/n))» → «размер S при первом куске, равном 1». Вывод «реальная площадь = 1/n фигуры» сделан на этой странице.
- Проверка: `python3 code/check_numbers.py` (фигуры реально делятся на 100 шагов, площади измеряются)

## Папка

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Пересборка: `python3 build/kg_defs.py && node build/build.js`

## Самопроверка методики (v2.0, plain v1.5, глава 9-2)

| Принцип | Оценка | Основание |
|---|---|---|
| P1 Сначала принцип | 3 | На каждом этапе сначала ситуация доктора и «зачем этот метод», а формулы — после |
| P2 Показать процесс | 3 | На каждом этапе «попробуйте на числах», в упражнениях пошаговое решение |
| P3 Знаки сначала словами | 3 | В диалоге Ха́ру и Сии сначала объясняется, как читать cos, π, r<sup>k</sup>, S<sub>k</sub>, формулы свёрнуты |
| P4 Контекст и связь | 3 | В каждом шаге — строка «текущее положение», предел этого шага → следующий шаг, и два места для повторения за 30 секунд |
| P5 Связь с практикой | 2 | Пузырьковая диаграмма, логарифмическая шкала, накопительный график, двойная ось, фразы отчёта (реальных примеров данных нет) |
| P6 Умение судить о результатах ИИ | 3 | Уголок суждения ИИ (три вопроса: единицы, допущения, здравый смысл), АбаБот — тот, кто принимает результаты ИИ на веру |
| P7 Уважительный тон | 3 | Сигналы успокоения на каждом этапе, запрещённых псевдонимов и слов — 0 |
| Итого | **20 / 21** | Хорошо |

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

---

<a id="vi"></a>

# Cấp số nhân có thể vẽ — diện tích đường xoắn trong đa giác đều

Nối trung điểm các cạnh của một đa giác đều sẽ tạo ra một đa giác đều nhỏ đồng dạng bên trong. Lặp lại việc này không ngừng và tô màu các mảnh ở góc, bạn sẽ có một đường xoắn để xem lần lượt **cấp số nhân → thang logarit → chuỗi hình học → cách đọc đơn vị**. Đây là bài giải thích của phòng thí nghiệm trực quan hóa dữ liệu, theo kỹ năng ai-lab-explainer v1.19 ("Phòng thí nghiệm ban ngày", nền trắng) và ai-lab-explainer-plain v1.5 (nguyên lý trước, phương pháp P1~P7 tích hợp). **Trợ lý Haru và thực tập sinh Sia hỏi đáp lẫn nhau** để tiến lên; Tiến sĩ, Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Moa và khán giả X1~X3 cùng hỗ trợ.

- Trang web: https://adminmrobo.github.io/polygon_series_lab/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Bước | Nội dung | Điểm trực quan hóa |
|---|---|---|
| ① Trung điểm | Nối trung điểm các cạnh ta được hình đồng dạng có tỉ lệ diện tích r = cos²(π/n) | Biểu đồ bong bóng: dùng diện tích, không dùng bán kính |
| ② Cấp số nhân | Diện tích 1, r, r², … | Thang logarit cho đường thẳng |
| ③ Chuỗi hình học | Tổng riêng tiến tới 1/(1 − r), số mảnh đạt 99% | Biểu đồ lũy kế + đường chấm giá trị cuối + đường chuẩn |
| ④ Đơn vị | S là đơn vị "mảnh đầu tiên = 1", diện tích thực luôn là **1/n** của hình | Hai biểu đồ thay vì trục kép |
| Góc phán đoán AI | Kiểm tra câu báo cáo do AI viết theo đơn vị, giả định và lẽ thường | Phép tính đúng vẫn có thể cho kết luận sai |
| Đối đầu | Muốn tô được nhiều nhất trên poster, chọn đa giác nào? → Ruồi giấm thắng (F), trọng tài Sia | Đọc tiêu đề trục |
| Bài tập | Tính r·S·phần thực cho bát giác đều + chọn câu giải thích (chấm tự động) | Viết một dòng báo cáo |

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Dữ liệu gốc và kiểm tra

- Nguồn cảm hứng: infographic của matharium 「A regular polygon is a geometric series you can draw」 (hình do người dùng cung cấp, chưa xác nhận địa chỉ và ngày đăng gốc). Hình gốc không được đưa vào kho; mọi hình và biểu đồ đều được vẽ lại mới.
- Bốn ví dụ r·S trong tài liệu gốc (tam giác 1/4·4/3, vuông 1/2·2, ngũ giác (3 + √5)/8·≈2.89, lục giác 3/4·4) đã được kiểm tra và đúng.
- Hai chỗ đã sửa: "nối các đỉnh" → "nối trung điểm các cạnh" (nối đỉnh sẽ cho hình khác nhau tùy n, và dù đồng dạng như ngũ giác thì tỉ lệ diện tích cũng khác khoảng 0.146), và "diện tích tô màu = 1/(1 − cos²(π/n))" → "kích thước S với mảnh đầu tiên bằng 1". Diện tích thực = 1/n của hình là kết luận được rút ra trên trang này.
- Kiểm tra: `python3 code/check_numbers.py` (cắt hình thật thành 100 bước và đo diện tích)

## Thư mục

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Dựng lại: `python3 build/kg_defs.py && node build/build.js`

## Tự chấm phương pháp dạy (v2.0, plain v1.5 mục 9-2)

| Nguyên tắc | Điểm | Căn cứ |
|---|---|---|
| P1 Nguyên lý trước | 3 | Mỗi bước, câu hỏi tình huống của Tiến sĩ và "vì sao dùng cách này" đứng trước công thức |
| P2 Cho thấy quá trình | 3 | Mỗi bước có "thử bằng số", bài tập có lời giải từng bước |
| P3 Ký hiệu nói bằng lời trước | 3 | Trong hội thoại Haru–Sia có cách đọc cos·π·r<sup>k</sup>·S<sub>k</sub> và ý nghĩa nói trước, phần ký hiệu được thu gọn |
| P4 Bối cảnh và liên kết | 3 | Mỗi bước có dòng "vị trí hiện tại", giới hạn của bước sang bước sau, và ôn tập 30 giây ở hai chỗ |
| P5 Liên hệ thực địa | 2 | Biểu đồ bong bóng, thang logarit, biểu đồ lũy kế, trục kép, câu báo cáo (không có ví dụ dữ liệu thật) |
| P6 Đánh giá kết quả AI | 3 | Góc phán đoán AI (ba câu hỏi về đơn vị, giả định, lẽ thường); AbaBot đại diện cho việc "tin tuyệt đối kết quả AI" |
| P7 Giọng điệu tôn trọng | 3 | Có tín hiệu trấn an ở mỗi bước, 0 biệt danh và từ cấm |
| Tổng | **20 / 21** | Đạt |

Tên nhân vật, thiết lập và hình ảnh thuộc quyền của tác giả Ahn Sangsun; không được sử dụng khi chưa có sự cho phép.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 可以画出的等比级数 — 正多边形中螺旋的面积

连接正多边形各边的中点，内部就会出现一个相似的小正多边形。把这个过程不断重复，并给边缘的碎片上色，就得到一条螺旋。本数据可视化实验室讲解依次看 **等比数列 → 对数刻度 → 等比级数 → 单位解读**。遵循研究室技能 ai-lab-explainer v1.19（“白天的研究室”，白底）与非专业版 ai-lab-explainer-plain v1.5（内置先讲原理的教学法 P1–P7）。**助手哈鲁与实习生西娅一边互相提问一边推进**，博士、果蝇研究员、算盘宝、实习生茉雅以及旁听席 X1–X3 从旁协助。

- 网站：https://adminmrobo.github.io/polygon_series_lab/index.zh.html
- 作者：安尚善（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 步 | 内容 | 可视化要点 |
|---|---|---|
| ① 中点 | 连接各边中点，得到面积比为 r = cos²(π/n) 的相似形 | 气泡图：按面积而非半径 |
| ② 等比数列 | 面积 1, r, r², … | 对数刻度下为一条直线 |
| ③ 等比级数 | 部分和趋于 1/(1 − r)，以及达到 99% 所需的碎片数 | 累积图 + 终值虚线 + 参考线 |
| ④ 单位 | S 是以“第一块碎片 = 1”为单位，实际面积始终是图形的 **1/n** | 用两张图代替双轴图 |
| AI 判断角 | 用单位、假设和常识检查 AI 写的报告语句 | 计算正确，结论也可能错误 |
| 对决 | 要把海报涂得最多，应选几边形？→ 果蝇胜 (F)，裁判西娅 | 读懂坐标轴标题 |
| 练习 | 用正八边形计算 r、S 与实际份额，并选出解释语句（自动评分） | 写一句报告 |

## 语言

本系列提供韩语原版及 6 种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为支持的语言，会跳转到对应语言版本。若直接打开译本地址，则保持原样。
- 在地址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 原始资料与验算

- 素材来源：matharium 信息图「A regular polygon is a geometric series you can draw」（用户提供的图片，原帖地址与发布日期未确认）。原图未收入仓库，图形与图表均为重新绘制。
- 原资料中的四个 r·S 示例（三角形 1/4·4/3，正方形 1/2·2，正五边形 (3 + √5)/8·≈2.89，正六边形 3/4·4）已验算无误。
- 修改两处：“连接顶点” → “连接各边中点”（若连接顶点，所得图形会随 n 变化；即使是正五边形，面积比也会变为约 0.146，不再相似），“着色面积 = 1/(1 − cos²(π/n))” → “以第一块碎片为 1 的大小 S”。实际面积 = 图形的 1/n 是本页推导出的结论。
- 验算：`python3 code/check_numbers.py`（将图形实际切分 100 步并测量面积）

## 文件夹

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

重新生成：`python3 build/kg_defs.py && node build/build.js`

## 教学法自评（v2.0，plain v1.5 第 9-2 章）

| 原则 | 得分 | 依据 |
|---|---|---|
| P1 先讲原理 | 3 | 每一步都先呈现博士的情境提问与“为什么用这种方法”，再给公式 |
| P2 展示过程 | 3 | 每一步都有“用数字试算一次”，练习题附分步解答 |
| P3 先用语言讲符号 | 3 | 哈鲁与西娅的问答中先说明如何读 cos、π、r<sup>k</sup>、S<sub>k</sub> 及其含义，符号推导折叠收起 |
| P4 联系语境 | 3 | 每一步都有“当前位置”提示、本步局限 → 下一步的衔接，以及两处 30 秒复习 |
| P5 联系实际 | 2 | 气泡图、对数刻度、累积图、双轴图、报告语句（无真实数据案例） |
| P6 AI 结果判断力 | 3 | AI 判断角（单位、假设、常识三问），把算盘宝塑造成“照单全收 AI 结果”的角色 |
| P7 尊重的语气 | 3 | 每一步都有安心提示，禁用别称与禁用词为 0 处 |
| 合计 | **20 / 21** | 良好 |

角色名称、设定与插画未经版权所有者安相善许可，不得使用。

---

<a id="en"></a>

# Drawable geometric series — the area of a spiral inside a regular polygon

Join the midpoints of the sides of a regular polygon and a smaller polygon of the same shape appears inside. Repeating this endlessly and shading the corner pieces gives a single spiral. This data-visualization lab explainer walks through **geometric sequence → logarithmic scale → geometric series → reading the units**, in order. It follows the lab skill ai-lab-explainer v1.19 ("Daytime Lab", white background) and the plain-language version ai-lab-explainer-plain v1.5 (principle-first teaching method P1–P7 built in). **The assistant Haru and intern Sia ask and answer each other** as the story moves on, with the Doctor, the Fruit Fly Researcher, AbaBot, intern Moa, and audience members X1–X3 helping along.

- Site: https://adminmrobo.github.io/polygon_series_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Steps | Content | Visualization points |
|---|---|---|
| ① Midpoints | Joining the midpoints gives a similar shape with area ratio r = cos²(π/n) | Bubble chart: by area, not by radius |
| ② Geometric sequence | Areas 1, r, r², … | On a log scale, a straight line |
| ③ Geometric series | Partial sums level off at 1/(1 − r); pieces needed to reach 99% | Cumulative graph + dotted line at the limit + reference line |
| ④ Units | S is in units where "the first piece = 1"; the real area is always **1/n** of the shape | Two charts instead of a dual axis |
| AI judgment corner | Check AI-written report sentences for units, assumptions, and common sense | The arithmetic can be right while the conclusion is wrong |
| Showdown | Which polygon covers the poster the most? → Fruit Fly wins (F), judge Sia | Reading axis labels |
| Practice | Compute r, S, and the real share for a regular octagon, then pick the right interpretation sentence (auto-graded) | Write one line for a report |

## Language

This series is available in the Korean original and six translations.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: on your first visit to the Korean page, if your browser language is supported, you are moved to that language version. If you open a translation URL, it opens as is.
- Add `?lang=en` (or similar) to the end of the address to open directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Source material and checks

- Based on the matharium infographic "A regular polygon is a geometric series you can draw" (image supplied by the user; original post URL and date not confirmed). The original image is not included in the repository; the shapes and charts were all redrawn from scratch.
- The four r and S examples in the source (triangle 1/4 and 4/3, square 1/2 and 2, regular pentagon (3 + √5)/8 ≈ 2.89, regular hexagon 3/4 and 4) check out correctly.
- Two corrections: "connect the vertices" → "connect the midpoints of the sides" (joining vertices produces different shapes depending on n, and even for a regular pentagon, which is similar, the area ratio comes out to about 0.146 instead), and "shaded area = 1/(1 − cos²(π/n))" → "size S with the first piece set to 1". The conclusion that the real area = 1/n of the shape is a conclusion drawn on this page.
- Check: `python3 code/check_numbers.py` (actually splits the shape into 100 steps and measures the area)

## Folder

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Rebuild: `python3 build/kg_defs.py && node build/build.js`

## Self-assessment of teaching method (v2.0, plain v1.5 chapter 9-2)

| Principle | Score | Basis |
|---|---|---|
| P1 Principle first | 3 | At each step, the Doctor's situational question and "why this method?" come before the formulas |
| P2 Show the process once | 3 | At each step, "try it once with numbers"; the practice problems include step-by-step solutions |
| P3 Say symbols in words first | 3 | In the Haru–Sia Q&A, the reading and meaning of cos, π, r<sup>k</sup>, and S<sub>k</sub> are stated first; symbol-level workings are collapsed |
| P4 Context and connections | 3 | Each step has a "where we are now" line, the limit of this step → next step, and 30-second review in two places |
| P5 Connection to the field | 2 | Bubble charts, logarithmic scales, cumulative graphs, dual axes, and report sentences (no real-data case studies included) |
| P6 Judging AI output | 3 | The AI judgment corner (three questions: units, assumptions, common sense); AbaBot is framed as the one who takes AI results at face value |
| P7 Respectful tone | 3 | Reassurance cues at each step; zero banned nicknames and banned words |
| Total | **20 / 21** | Good |

The character names, settings, and illustrations belong to the copyright holder Ahn Sangsun and may not be used without permission.

---

<a id="zh"></a>

# 可以画出的等比级数 — 正多边形中螺旋的面积

连接正多边形各边的中点，内部就会出现一个相似的小正多边形。把这个过程不断重复，并给边缘的碎片上色，就得到一条螺旋。本数据可视化实验室讲解依次看 **等比数列 → 对数刻度 → 等比级数 → 单位解读**。遵循研究室技能 ai-lab-explainer v1.19（“白天的研究室”，白底）与非专业版 ai-lab-explainer-plain v1.5（内置先讲原理的教学法 P1–P7）。**助手哈鲁与实习生西娅一边互相提问一边推进**，博士、果蝇研究员、算盘宝、实习生茉雅以及旁听席 X1–X3 从旁协助。

- 网站：https://adminmrobo.github.io/polygon_series_lab/index.zh.html
- 作者：安尚善（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 步 | 内容 | 可视化要点 |
|---|---|---|
| ① 中点 | 连接各边中点，得到面积比为 r = cos²(π/n) 的相似形 | 气泡图：按面积而非半径 |
| ② 等比数列 | 面积 1, r, r², … | 对数刻度下为一条直线 |
| ③ 等比级数 | 部分和趋于 1/(1 − r)，以及达到 99% 所需的碎片数 | 累积图 + 终值虚线 + 参考线 |
| ④ 单位 | S 是以“第一块碎片 = 1”为单位，实际面积始终是图形的 **1/n** | 用两张图代替双轴图 |
| AI 判断角 | 用单位、假设和常识检查 AI 写的报告语句 | 计算正确，结论也可能错误 |
| 对决 | 要把海报涂得最多，应选几边形？→ 果蝇胜 (F)，裁判西娅 | 读懂坐标轴标题 |
| 练习 | 用正八边形计算 r、S 与实际份额，并选出解释语句（自动评分） | 写一句报告 |

## 语言

本系列提供韩语原版及 6 种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为支持的语言，会跳转到对应语言版本。若直接打开译本地址，则保持原样。
- 在地址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 原始资料与验算

- 素材来源：matharium 信息图「A regular polygon is a geometric series you can draw」（用户提供的图片，原帖地址与发布日期未确认）。原图未收入仓库，图形与图表均为重新绘制。
- 原资料中的四个 r·S 示例（三角形 1/4·4/3，正方形 1/2·2，正五边形 (3 + √5)/8·≈2.89，正六边形 3/4·4）已验算无误。
- 修改两处：“连接顶点” → “连接各边中点”（若连接顶点，所得图形会随 n 变化；即使是正五边形，面积比也会变为约 0.146，不再相似），“着色面积 = 1/(1 − cos²(π/n))” → “以第一块碎片为 1 的大小 S”。实际面积 = 图形的 1/n 是本页推导出的结论。
- 验算：`python3 code/check_numbers.py`（将图形实际切分 100 步并测量面积）

## 文件夹

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

重新生成：`python3 build/kg_defs.py && node build/build.js`

## 教学法自评（v2.0，plain v1.5 第 9-2 章）

| 原则 | 得分 | 依据 |
|---|---|---|
| P1 先讲原理 | 3 | 每一步都先呈现博士的情境提问与“为什么用这种方法”，再给公式 |
| P2 展示过程 | 3 | 每一步都有“用数字试算一次”，练习题附分步解答 |
| P3 先用语言讲符号 | 3 | 哈鲁与西娅的问答中先说明如何读 cos、π、r<sup>k</sup>、S<sub>k</sub> 及其含义，符号推导折叠收起 |
| P4 联系语境 | 3 | 每一步都有“当前位置”提示、本步局限 → 下一步的衔接，以及两处 30 秒复习 |
| P5 联系实际 | 2 | 气泡图、对数刻度、累积图、双轴图、报告语句（无真实数据案例） |
| P6 AI 结果判断力 | 3 | AI 判断角（单位、假设、常识三问），把算盘宝塑造成“照单全收 AI 结果”的角色 |
| P7 尊重的语气 | 3 | 每一步都有安心提示，禁用别称与禁用词为 0 处 |
| 合计 | **20 / 21** | 良好 |

角色名称、设定与插画未经版权所有者安相善许可，不得使用。

---

<a id="ja"></a>

# 描ける等比級数 — 正多角形の中の螺旋の面積

正多角形の各辺の中点を結ぶと、内側に同じ形の小さな正多角形ができます。これを無限に繰り返し、角の欠片を塗った螺旋ひとつで**等比数列 → 対数目盛 → 等比級数 → 単位の読み方**を順に見るデータ可視化研究室の解説です。研究室スキル ai-lab-explainer v1.19（「昼の研究室」、白背景）と非専門家向け ai-lab-explainer-plain v1.5（原理先行の教授法 P1〜P7 内蔵）に従っています。**助手のハルとインターンのシアが互いに問い答えながら**進み、博士・ショウジョウバエ研究員・アバボット・インターンのモア・傍聴席 X1〜X3が手助けします。

- サイト: https://adminmrobo.github.io/polygon_series_lab/index.ja.html
- 執筆 · Ahn Sangsun（株式会社M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 段階 | 内容 | 可視化のポイント |
|---|---|---|
| ① 中点 | 辺の中点を結ぶと、面積が r = cos²(π/n) 倍の相似形になる | バブルチャート：半径ではなく面積で |
| ② 等比数列 | 面積 1, r, r², … | 対数目盛なら直線になる |
| ③ 等比級数 | 部分和が 1/(1 − r) に止まる、99%到達の欠片数 | 累積グラフ + 最終値の点線 + 基準線 |
| ④ 単位 | Sは「最初の欠片 = 1」の単位、実際の面積は常に図形の**1/n** | 二軸ではなく二つのチャートで |
| AIの判断コーナー | AIが書いた報告文を単位・仮定・常識で点検 | 計算が合っても結論は誤りうる |
| 対決 | ポスターを最も多く塗るには何角形？ → ショウジョウバエの勝ち (F)、審判はシア | 軸タイトルの読み方 |
| 演習 | 正八角形で r・S・実際の割合を計算し、解釈の文を選ぶ（自動採点） | 報告の一文を書く |

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて訪れた場合、ブラウザの言語が対応言語ならその言語版に移動します。翻訳版のアドレスで開けばそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 原資料と検算

- 素材：matharium のインフォグラフィック「A regular polygon is a geometric series you can draw」（ユーザー提供の画像、元投稿のアドレス・投稿日は未確認）。元の図は保存庫に入れておらず、図形とチャートはすべて新しく描き直しました。
- 原資料の r・S の例四つ（三角形 1/4・4/3、正方形 1/2・2、正五角形 (3 + √5)/8・≈2.89、正六角形 3/4・4）は検算して正しいことを確認しました。
- 直した点は二つ：「頂点を結ぶ」→「辺の中点を結ぶ」（頂点同士を結ぶと、nによって別の図形になったり、正五角形のように相似であっても面積比が約0.146と変わったりする）、「塗った面積 = 1/(1 − cos²(π/n))」→「最初の欠片を1とした大きさS」。実際の面積 = 図形の1/n は、このページで導いた結論です。
- 検算：`python3 code/check_numbers.py`（図形を実際に100段階に分けて面積を測る）

## フォルダ

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

作り直し：`python3 build/kg_defs.py && node build/build.js`

## 教授法の自己採点（v2.0、plain v1.5 9-2章）

| 原則 | 点数 | 根拠 |
|---|---|---|
| P1 原理先行 | 3 | 各段階で博士の状況の問いと「なぜこの方法を使うか」が数式より先 |
| P2 過程を一度見せる | 3 | 各段階で「数字で一度やってみる」、演習問題に段階ごとの解答 |
| 記号は言葉で先に | 3 | ハル・シアの問答で cos・π・r<sup>k</sup>・S<sub>k</sub> の読み方と意味を先に述べ、記号の解説は折りたたむ |
| P4 文脈とのつながり | 3 | 各段階に「今の位置」の行、その段階の限界 → 次の段階、30秒の復習が二か所 |
| P5 現場とのつながり | 2 | バブルチャート・対数目盛・累積グラフ・二軸・報告文（実データの事例はなし） |
| P6 AIの結果を判断する力 | 3 | AIの判断コーナー（単位・仮定・常識の三つの問い）、アバボットを「AIの結果をそのまま信じる側」に |
| P7 尊重する語り口 | 3 | 安心のシグナルを各段階に、禁止の別名・禁止語は0件 |
| 合計 | **20 / 21** | 良好 |

キャラクターの名前・設定・絵は著作権者 Ahn Sangsun の許諾なしに使用できません。

---

<a id="uz"></a>

# Chizsa boʻladigan geometrik qator — muntazam koʻpburchak ichidagi spiral yuzasi

Koʻpburchakning har bir tomoni oʻrtasini tutashtirsak, ichida oʻsha shaklda kichikroq koʻpburchak hosil boʻladi. Buni cheksiz takrorlab, burchak boʻlaklarini boʻyagan spiral bilan **geometrik ketma-ketlik → logarifmik shkala → geometrik qator → birlikni oʻqish** tartibida koʻrib chiqamiz. Bu maʼlumot vizualizatsiyasi laboratoriyasining izohidir. Laboratoriya skili ai-lab-explainer v1.19 ("Kun laboratoriyasi", oq fon) va oddiy-odamlar uchun ai-lab-explainer-plain v1.5 (avval tamoyil, oʻqitish usuli P1~P7 ichida) asosida. **Yordamchi Haru va stajyor Sia bir-biriga savol berib javob topadi**; doktor, meva pashshasi tadqiqotchisi, AbaBot, stajyor Moa va tomoshabinlar X1~X3 yordam beradi.

- Sayt: https://adminmrobo.github.io/polygon_series_lab/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Qadam | Mazmun | Vizualizatsiya nuqtalari |
|---|---|---|
| ① Oʻrta nuqtalar | Tomon oʻrtalarini tutashtirsak, yuzasi r = cos²(π/n) marta boʻlgan oʻxshash shakl hosil boʻladi | Pufakchali diagramma: radius emas, yuza boʻyicha |
| ② Geometrik ketma-ketlik | Yuzalar 1, r, r², … | Logarifmik shkalada toʻgʻri chiziq boʻladi |
| ③ Geometrik qator | Qisman yigʻindi 1/(1 − r) ga yaqinlashadi, 99% ga yetadigan boʻlaklar soni | Toʻplangan grafik + oxirgi qiymat nuqtali chizigʻi + chegara chizigʻi |
| ④ Birlik | S — "birinchi boʻlak = 1" birligi, haqiqiy yuza esa har doim shaklning **1/n** qismi | Ikki oʻqli grafik oʻrniga ikkita diagramma |
| AI hukm burchagi | AI yozgan hisobotni birlik, taxmin va sog‘lom fikr bo‘yicha tekshiring | Hisob toʻgʻri boʻlsa ham xulosa notoʻgʻri boʻlishi mumkin |
| Bellashuv | Plakatni eng koʻp boʻyash uchun nechta burchakli? → Pashsha gʻolib (F), hakam Sia | Oʻq sarlavhasini oʻqish |
| Mashq | Muntazam sakkizburchak bilan r·S·haqiqiy ulush hisoblash + izohni tanlash (avtomatik baholash) | Hisobotning bir qatorini yozish |

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash katagidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili bilan kirsangiz, u oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Manba maʼlumotlari va tekshiruv

- Asos: matharium infografikasi «A regular polygon is a geometric series you can draw» (foydalanuvchi taqdim etgan rasm, asl post manzili va sanasi aniqlanmagan). Asl rasm repozitoriyaga kiritilmagan, shakl va diagrammalar yangidan chizilgan.
- Manba misollarining r va S qiymatlari toʻrttasi (uchburchak 1/4·4/3, kvadrat 1/2·2, muntazam beshburchak (3 + √5)/8·≈2.89, muntazam oltiburchak 3/4·4) tekshirildi va toʻgʻri.
- Ikki joy tuzatildi: "uchlarini tutashtiring" → "tomonlarining oʻrtasini tutashtiring" (uchlarini tutashtirsak, n ga qarab boshqa shakl chiqadi yoki beshburchakda yuza nisbati ≈0.146 boʻladi), "boyalgan yuza = 1/(1 − cos²(π/n))" → "birinchi boʻlakni 1 deb olingan S". Haqiqiy yuza = shaklning 1/n qismi — bu sahifada chiqarilgan xulosa.
- Tekshirish: `python3 code/check_numbers.py` (shakl haqiqatda 100 bosqichda boʻlinib yuzasi oʻlchanadi)

## Papka

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Qayta yaratish: `python3 build/kg_defs.py && node build/build.js`

## Oʻqitish usulini oʻz-oʻzini baholash (v2.0, plain v1.5 9-2-bob)

| Tamoyil | Ball | Asos |
|---|---|---|
| P1 Avval tamoyil | 3 | Har bosqichda doktorning vaziyat savoli va "nega bu usul" formuladan oldin keladi |
| P2 Jarayonni bir marta koʻrsatish | 3 | Har bosqichda "raqamda bir marta sinab koʻring", mashqlarda bosqichma-bosqich yechim |
| P3 Belgilarni avval soʻz bilan | 3 | Haru va Sia savol-javobida cos·π·r<sup>k</sup>·S<sub>k</sub> ni oʻqish va maʼnosi avval aytiladi, belgi yechimi yigʻiladigan qilingan |
| P4 Kontekst va bogʻlanish | 3 | Har bosqichda "hozirgi oʻrin" qatori, bosqich chegarasi → keyingi bosqich, ikki joyda 30 soniyalik takrorlash |
| P5 Amaliyotga bogʻlash | 2 | Pufakchali diagramma, logarifmik shkala, toʻplangan grafik, ikki oʻqli grafik, hisobot jumlalari (haqiqiy maʼlumot misoli yoʻq) |
| P6 AI natijasini baholash | 3 | AI hukm burchagi (birlik, taxmin, sog‘lom fikr uchta savol), AbaBot "AI natijasiga koʻr-koʻrona ishonuvchi" tomonda |
| P7 Hurmat bilan ohang | 3 | Har bosqichda xavfsizlik signali, taqiqlangan taxallus va soʻzlar 0 ta |
| Jami | **20 / 21** | Yaxshi |

Qahramonlar nomi, sozlamasi va rasmlari mualliflik huquqi egasi Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

---

<a id="ru"></a>

# Geometric series you can draw — the area of spirals inside regular polygons

Соединив середины сторон правильного многоугольника, внутри получаем меньший многоугольник той же формы. Повторяя это без конца и закрашивая угловые куски, получаем одну спираль. Это лабораторный разбор по визуализации данных, который последовательно показывает **геометрическую последовательность → логарифмическую шкалу → геометрический ряд → чтение единиц**. Следует навыку ai-lab-explainer v1.19 («Дневная лаборатория», белый фон) и его версии для непрофессионалов ai-lab-explainer-plain v1.5 (сначала принцип, методика P1–P7). **Ассистент Ха́ру и стажёрка Сия спрашивают и отвечают друг другу**, а помогают доктор, исследователь-дрозофила, АбаБот, стажёрка Моа и зрители X1–X3.

- Сайт: https://adminmrobo.github.io/polygon_series_lab/index.ru.html
- Текст · Ан Сансун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Step | Содержание | Точки визуализации |
|---|---|---|
| ① Середины | Соединив середины сторон, получаем подобную фигуру с площадью r = cos²(π/n) | Пузырьковая диаграмма: по площади, а не по радиусу |
| ② Геометрическая последовательность | Площади 1, r, r², … | На логарифмической шкале — прямая линия |
| ③ Геометрический ряд | Частичные суммы стремятся к 1/(1 − r); число кусков для достижения 99% | Накопительный график + пунктир конечного значения + опорная линия |
| ④ Единицы | S — в единице «первый кусок = 1», а реальная площадь всегда **1/n** фигуры | Два графика вместо двойной оси |
| Уголок суждения ИИ | Проверяем текст отчёта ИИ по единицам, допущениям и здравому смыслу | Расчёт может быть верным, а вывод — ошибочным |
| Поединок | Какой многоугольник закрасит больше всего площади постера? → Победила дрозофила (F), судья — Сия | Чтение подписей осей |
| Упражнение | Вычислить r, S и реальную долю для правильного восьмиугольника + выбрать фразу-интерпретацию (автопроверка) | Написать одну строку отчёта |

## Язык

Этот цикл доступен в оригинале на корейском и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается браузером.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется переводная версия. Если вы зашли по адресу перевода, страница открывается как есть.
- Чтобы открыть сразу на нужном языке, добавьте в адрес, например, `?lang=en`.
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Исходные данные и проверка

- Основа: инфографика matharium «A regular polygon is a geometric series you can draw» (изображение, предоставленное пользователем; исходный адрес и дата публикации не установлены). Исходный рисунок не включён в репозиторий, все фигуры и графики нарисованы заново.
- Четыре примера r и S из исходных данных (треугольник 1/4 и 4/3, квадрат 1/2 и 2, правильный пятиугольник (3 + √5)/8 ≈ 2.89, правильный шестиугольник 3/4 и 4) проверены и верны.
- Две исправленные формулировки: «соединяем вершины» → «соединяем середины сторон» (соединение вершин даёт разные фигуры в зависимости от n, а для пятиугольника отношение площадей ≈ 0.146, хотя фигура подобна), «площадь закрашенной части = 1/(1 − cos²(π/n))» → «размер S при первом куске, равном 1». Вывод «реальная площадь = 1/n фигуры» сделан на этой странице.
- Проверка: `python3 code/check_numbers.py` (фигуры реально делятся на 100 шагов, площади измеряются)

## Папка

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Пересборка: `python3 build/kg_defs.py && node build/build.js`

## Самопроверка методики (v2.0, plain v1.5, глава 9-2)

| Принцип | Оценка | Основание |
|---|---|---|
| P1 Сначала принцип | 3 | На каждом этапе сначала ситуация доктора и «зачем этот метод», а формулы — после |
| P2 Показать процесс | 3 | На каждом этапе «попробуйте на числах», в упражнениях пошаговое решение |
| P3 Знаки сначала словами | 3 | В диалоге Ха́ру и Сии сначала объясняется, как читать cos, π, r<sup>k</sup>, S<sub>k</sub>, формулы свёрнуты |
| P4 Контекст и связь | 3 | В каждом шаге — строка «текущее положение», предел этого шага → следующий шаг, и два места для повторения за 30 секунд |
| P5 Связь с практикой | 2 | Пузырьковая диаграмма, логарифмическая шкала, накопительный график, двойная ось, фразы отчёта (реальных примеров данных нет) |
| P6 Умение судить о результатах ИИ | 3 | Уголок суждения ИИ (три вопроса: единицы, допущения, здравый смысл), АбаБот — тот, кто принимает результаты ИИ на веру |
| P7 Уважительный тон | 3 | Сигналы успокоения на каждом этапе, запрещённых псевдонимов и слов — 0 |
| Итого | **20 / 21** | Хорошо |

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

---

<a id="vi"></a>

# Cấp số nhân có thể vẽ — diện tích đường xoắn trong đa giác đều

Nối trung điểm các cạnh của một đa giác đều sẽ tạo ra một đa giác đều nhỏ đồng dạng bên trong. Lặp lại việc này không ngừng và tô màu các mảnh ở góc, bạn sẽ có một đường xoắn để xem lần lượt **cấp số nhân → thang logarit → chuỗi hình học → cách đọc đơn vị**. Đây là bài giải thích của phòng thí nghiệm trực quan hóa dữ liệu, theo kỹ năng ai-lab-explainer v1.19 ("Phòng thí nghiệm ban ngày", nền trắng) và ai-lab-explainer-plain v1.5 (nguyên lý trước, phương pháp P1~P7 tích hợp). **Trợ lý Haru và thực tập sinh Sia hỏi đáp lẫn nhau** để tiến lên; Tiến sĩ, Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Moa và khán giả X1~X3 cùng hỗ trợ.

- Trang web: https://adminmrobo.github.io/polygon_series_lab/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Bước | Nội dung | Điểm trực quan hóa |
|---|---|---|
| ① Trung điểm | Nối trung điểm các cạnh ta được hình đồng dạng có tỉ lệ diện tích r = cos²(π/n) | Biểu đồ bong bóng: dùng diện tích, không dùng bán kính |
| ② Cấp số nhân | Diện tích 1, r, r², … | Thang logarit cho đường thẳng |
| ③ Chuỗi hình học | Tổng riêng tiến tới 1/(1 − r), số mảnh đạt 99% | Biểu đồ lũy kế + đường chấm giá trị cuối + đường chuẩn |
| ④ Đơn vị | S là đơn vị "mảnh đầu tiên = 1", diện tích thực luôn là **1/n** của hình | Hai biểu đồ thay vì trục kép |
| Góc phán đoán AI | Kiểm tra câu báo cáo do AI viết theo đơn vị, giả định và lẽ thường | Phép tính đúng vẫn có thể cho kết luận sai |
| Đối đầu | Muốn tô được nhiều nhất trên poster, chọn đa giác nào? → Ruồi giấm thắng (F), trọng tài Sia | Đọc tiêu đề trục |
| Bài tập | Tính r·S·phần thực cho bát giác đều + chọn câu giải thích (chấm tự động) | Viết một dòng báo cáo |

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Dữ liệu gốc và kiểm tra

- Nguồn cảm hứng: infographic của matharium 「A regular polygon is a geometric series you can draw」 (hình do người dùng cung cấp, chưa xác nhận địa chỉ và ngày đăng gốc). Hình gốc không được đưa vào kho; mọi hình và biểu đồ đều được vẽ lại mới.
- Bốn ví dụ r·S trong tài liệu gốc (tam giác 1/4·4/3, vuông 1/2·2, ngũ giác (3 + √5)/8·≈2.89, lục giác 3/4·4) đã được kiểm tra và đúng.
- Hai chỗ đã sửa: "nối các đỉnh" → "nối trung điểm các cạnh" (nối đỉnh sẽ cho hình khác nhau tùy n, và dù đồng dạng như ngũ giác thì tỉ lệ diện tích cũng khác khoảng 0.146), và "diện tích tô màu = 1/(1 − cos²(π/n))" → "kích thước S với mảnh đầu tiên bằng 1". Diện tích thực = 1/n của hình là kết luận được rút ra trên trang này.
- Kiểm tra: `python3 code/check_numbers.py` (cắt hình thật thành 100 bước và đo diện tích)

## Thư mục

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Dựng lại: `python3 build/kg_defs.py && node build/build.js`

## Tự chấm phương pháp dạy (v2.0, plain v1.5 mục 9-2)

| Nguyên tắc | Điểm | Căn cứ |
|---|---|---|
| P1 Nguyên lý trước | 3 | Mỗi bước, câu hỏi tình huống của Tiến sĩ và "vì sao dùng cách này" đứng trước công thức |
| P2 Cho thấy quá trình | 3 | Mỗi bước có "thử bằng số", bài tập có lời giải từng bước |
| P3 Ký hiệu nói bằng lời trước | 3 | Trong hội thoại Haru–Sia có cách đọc cos·π·r<sup>k</sup>·S<sub>k</sub> và ý nghĩa nói trước, phần ký hiệu được thu gọn |
| P4 Bối cảnh và liên kết | 3 | Mỗi bước có dòng "vị trí hiện tại", giới hạn của bước sang bước sau, và ôn tập 30 giây ở hai chỗ |
| P5 Liên hệ thực địa | 2 | Biểu đồ bong bóng, thang logarit, biểu đồ lũy kế, trục kép, câu báo cáo (không có ví dụ dữ liệu thật) |
| P6 Đánh giá kết quả AI | 3 | Góc phán đoán AI (ba câu hỏi về đơn vị, giả định, lẽ thường); AbaBot đại diện cho việc "tin tuyệt đối kết quả AI" |
| P7 Giọng điệu tôn trọng | 3 | Có tín hiệu trấn an ở mỗi bước, 0 biệt danh và từ cấm |
| Tổng | **20 / 21** | Đạt |

Tên nhân vật, thiết lập và hình ảnh thuộc quyền của tác giả Ahn Sangsun; không được sử dụng khi chưa có sự cho phép.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 描ける等比級数 — 正多角形の中の螺旋の面積

正多角形の各辺の中点を結ぶと、内側に同じ形の小さな正多角形ができます。これを無限に繰り返し、角の欠片を塗った螺旋ひとつで**等比数列 → 対数目盛 → 等比級数 → 単位の読み方**を順に見るデータ可視化研究室の解説です。研究室スキル ai-lab-explainer v1.19（「昼の研究室」、白背景）と非専門家向け ai-lab-explainer-plain v1.5（原理先行の教授法 P1〜P7 内蔵）に従っています。**助手のハルとインターンのシアが互いに問い答えながら**進み、博士・ショウジョウバエ研究員・アバボット・インターンのモア・傍聴席 X1〜X3が手助けします。

- サイト: https://adminmrobo.github.io/polygon_series_lab/index.ja.html
- 執筆 · Ahn Sangsun（株式会社M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 段階 | 内容 | 可視化のポイント |
|---|---|---|
| ① 中点 | 辺の中点を結ぶと、面積が r = cos²(π/n) 倍の相似形になる | バブルチャート：半径ではなく面積で |
| ② 等比数列 | 面積 1, r, r², … | 対数目盛なら直線になる |
| ③ 等比級数 | 部分和が 1/(1 − r) に止まる、99%到達の欠片数 | 累積グラフ + 最終値の点線 + 基準線 |
| ④ 単位 | Sは「最初の欠片 = 1」の単位、実際の面積は常に図形の**1/n** | 二軸ではなく二つのチャートで |
| AIの判断コーナー | AIが書いた報告文を単位・仮定・常識で点検 | 計算が合っても結論は誤りうる |
| 対決 | ポスターを最も多く塗るには何角形？ → ショウジョウバエの勝ち (F)、審判はシア | 軸タイトルの読み方 |
| 演習 | 正八角形で r・S・実際の割合を計算し、解釈の文を選ぶ（自動採点） | 報告の一文を書く |

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて訪れた場合、ブラウザの言語が対応言語ならその言語版に移動します。翻訳版のアドレスで開けばそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 原資料と検算

- 素材：matharium のインフォグラフィック「A regular polygon is a geometric series you can draw」（ユーザー提供の画像、元投稿のアドレス・投稿日は未確認）。元の図は保存庫に入れておらず、図形とチャートはすべて新しく描き直しました。
- 原資料の r・S の例四つ（三角形 1/4・4/3、正方形 1/2・2、正五角形 (3 + √5)/8・≈2.89、正六角形 3/4・4）は検算して正しいことを確認しました。
- 直した点は二つ：「頂点を結ぶ」→「辺の中点を結ぶ」（頂点同士を結ぶと、nによって別の図形になったり、正五角形のように相似であっても面積比が約0.146と変わったりする）、「塗った面積 = 1/(1 − cos²(π/n))」→「最初の欠片を1とした大きさS」。実際の面積 = 図形の1/n は、このページで導いた結論です。
- 検算：`python3 code/check_numbers.py`（図形を実際に100段階に分けて面積を測る）

## フォルダ

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

作り直し：`python3 build/kg_defs.py && node build/build.js`

## 教授法の自己採点（v2.0、plain v1.5 9-2章）

| 原則 | 点数 | 根拠 |
|---|---|---|
| P1 原理先行 | 3 | 各段階で博士の状況の問いと「なぜこの方法を使うか」が数式より先 |
| P2 過程を一度見せる | 3 | 各段階で「数字で一度やってみる」、演習問題に段階ごとの解答 |
| 記号は言葉で先に | 3 | ハル・シアの問答で cos・π・r<sup>k</sup>・S<sub>k</sub> の読み方と意味を先に述べ、記号の解説は折りたたむ |
| P4 文脈とのつながり | 3 | 各段階に「今の位置」の行、その段階の限界 → 次の段階、30秒の復習が二か所 |
| P5 現場とのつながり | 2 | バブルチャート・対数目盛・累積グラフ・二軸・報告文（実データの事例はなし） |
| P6 AIの結果を判断する力 | 3 | AIの判断コーナー（単位・仮定・常識の三つの問い）、アバボットを「AIの結果をそのまま信じる側」に |
| P7 尊重する語り口 | 3 | 安心のシグナルを各段階に、禁止の別名・禁止語は0件 |
| 合計 | **20 / 21** | 良好 |

キャラクターの名前・設定・絵は著作権者 Ahn Sangsun の許諾なしに使用できません。

---

<a id="en"></a>

# Drawable geometric series — the area of a spiral inside a regular polygon

Join the midpoints of the sides of a regular polygon and a smaller polygon of the same shape appears inside. Repeating this endlessly and shading the corner pieces gives a single spiral. This data-visualization lab explainer walks through **geometric sequence → logarithmic scale → geometric series → reading the units**, in order. It follows the lab skill ai-lab-explainer v1.19 ("Daytime Lab", white background) and the plain-language version ai-lab-explainer-plain v1.5 (principle-first teaching method P1–P7 built in). **The assistant Haru and intern Sia ask and answer each other** as the story moves on, with the Doctor, the Fruit Fly Researcher, AbaBot, intern Moa, and audience members X1–X3 helping along.

- Site: https://adminmrobo.github.io/polygon_series_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Steps | Content | Visualization points |
|---|---|---|
| ① Midpoints | Joining the midpoints gives a similar shape with area ratio r = cos²(π/n) | Bubble chart: by area, not by radius |
| ② Geometric sequence | Areas 1, r, r², … | On a log scale, a straight line |
| ③ Geometric series | Partial sums level off at 1/(1 − r); pieces needed to reach 99% | Cumulative graph + dotted line at the limit + reference line |
| ④ Units | S is in units where "the first piece = 1"; the real area is always **1/n** of the shape | Two charts instead of a dual axis |
| AI judgment corner | Check AI-written report sentences for units, assumptions, and common sense | The arithmetic can be right while the conclusion is wrong |
| Showdown | Which polygon covers the poster the most? → Fruit Fly wins (F), judge Sia | Reading axis labels |
| Practice | Compute r, S, and the real share for a regular octagon, then pick the right interpretation sentence (auto-graded) | Write one line for a report |

## Language

This series is available in the Korean original and six translations.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: on your first visit to the Korean page, if your browser language is supported, you are moved to that language version. If you open a translation URL, it opens as is.
- Add `?lang=en` (or similar) to the end of the address to open directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Source material and checks

- Based on the matharium infographic "A regular polygon is a geometric series you can draw" (image supplied by the user; original post URL and date not confirmed). The original image is not included in the repository; the shapes and charts were all redrawn from scratch.
- The four r and S examples in the source (triangle 1/4 and 4/3, square 1/2 and 2, regular pentagon (3 + √5)/8 ≈ 2.89, regular hexagon 3/4 and 4) check out correctly.
- Two corrections: "connect the vertices" → "connect the midpoints of the sides" (joining vertices produces different shapes depending on n, and even for a regular pentagon, which is similar, the area ratio comes out to about 0.146 instead), and "shaded area = 1/(1 − cos²(π/n))" → "size S with the first piece set to 1". The conclusion that the real area = 1/n of the shape is a conclusion drawn on this page.
- Check: `python3 code/check_numbers.py` (actually splits the shape into 100 steps and measures the area)

## Folder

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Rebuild: `python3 build/kg_defs.py && node build/build.js`

## Self-assessment of teaching method (v2.0, plain v1.5 chapter 9-2)

| Principle | Score | Basis |
|---|---|---|
| P1 Principle first | 3 | At each step, the Doctor's situational question and "why this method?" come before the formulas |
| P2 Show the process once | 3 | At each step, "try it once with numbers"; the practice problems include step-by-step solutions |
| P3 Say symbols in words first | 3 | In the Haru–Sia Q&A, the reading and meaning of cos, π, r<sup>k</sup>, and S<sub>k</sub> are stated first; symbol-level workings are collapsed |
| P4 Context and connections | 3 | Each step has a "where we are now" line, the limit of this step → next step, and 30-second review in two places |
| P5 Connection to the field | 2 | Bubble charts, logarithmic scales, cumulative graphs, dual axes, and report sentences (no real-data case studies included) |
| P6 Judging AI output | 3 | The AI judgment corner (three questions: units, assumptions, common sense); AbaBot is framed as the one who takes AI results at face value |
| P7 Respectful tone | 3 | Reassurance cues at each step; zero banned nicknames and banned words |
| Total | **20 / 21** | Good |

The character names, settings, and illustrations belong to the copyright holder Ahn Sangsun and may not be used without permission.

---

<a id="zh"></a>

# 可以画出的等比级数 — 正多边形中螺旋的面积

连接正多边形各边的中点，内部就会出现一个相似的小正多边形。把这个过程不断重复，并给边缘的碎片上色，就得到一条螺旋。本数据可视化实验室讲解依次看 **等比数列 → 对数刻度 → 等比级数 → 单位解读**。遵循研究室技能 ai-lab-explainer v1.19（“白天的研究室”，白底）与非专业版 ai-lab-explainer-plain v1.5（内置先讲原理的教学法 P1–P7）。**助手哈鲁与实习生西娅一边互相提问一边推进**，博士、果蝇研究员、算盘宝、实习生茉雅以及旁听席 X1–X3 从旁协助。

- 网站：https://adminmrobo.github.io/polygon_series_lab/index.zh.html
- 作者：安尚善（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 步 | 内容 | 可视化要点 |
|---|---|---|
| ① 中点 | 连接各边中点，得到面积比为 r = cos²(π/n) 的相似形 | 气泡图：按面积而非半径 |
| ② 等比数列 | 面积 1, r, r², … | 对数刻度下为一条直线 |
| ③ 等比级数 | 部分和趋于 1/(1 − r)，以及达到 99% 所需的碎片数 | 累积图 + 终值虚线 + 参考线 |
| ④ 单位 | S 是以“第一块碎片 = 1”为单位，实际面积始终是图形的 **1/n** | 用两张图代替双轴图 |
| AI 判断角 | 用单位、假设和常识检查 AI 写的报告语句 | 计算正确，结论也可能错误 |
| 对决 | 要把海报涂得最多，应选几边形？→ 果蝇胜 (F)，裁判西娅 | 读懂坐标轴标题 |
| 练习 | 用正八边形计算 r、S 与实际份额，并选出解释语句（自动评分） | 写一句报告 |

## 语言

本系列提供韩语原版及 6 种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为支持的语言，会跳转到对应语言版本。若直接打开译本地址，则保持原样。
- 在地址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 原始资料与验算

- 素材来源：matharium 信息图「A regular polygon is a geometric series you can draw」（用户提供的图片，原帖地址与发布日期未确认）。原图未收入仓库，图形与图表均为重新绘制。
- 原资料中的四个 r·S 示例（三角形 1/4·4/3，正方形 1/2·2，正五边形 (3 + √5)/8·≈2.89，正六边形 3/4·4）已验算无误。
- 修改两处：“连接顶点” → “连接各边中点”（若连接顶点，所得图形会随 n 变化；即使是正五边形，面积比也会变为约 0.146，不再相似），“着色面积 = 1/(1 − cos²(π/n))” → “以第一块碎片为 1 的大小 S”。实际面积 = 图形的 1/n 是本页推导出的结论。
- 验算：`python3 code/check_numbers.py`（将图形实际切分 100 步并测量面积）

## 文件夹

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

重新生成：`python3 build/kg_defs.py && node build/build.js`

## 教学法自评（v2.0，plain v1.5 第 9-2 章）

| 原则 | 得分 | 依据 |
|---|---|---|
| P1 先讲原理 | 3 | 每一步都先呈现博士的情境提问与“为什么用这种方法”，再给公式 |
| P2 展示过程 | 3 | 每一步都有“用数字试算一次”，练习题附分步解答 |
| P3 先用语言讲符号 | 3 | 哈鲁与西娅的问答中先说明如何读 cos、π、r<sup>k</sup>、S<sub>k</sub> 及其含义，符号推导折叠收起 |
| P4 联系语境 | 3 | 每一步都有“当前位置”提示、本步局限 → 下一步的衔接，以及两处 30 秒复习 |
| P5 联系实际 | 2 | 气泡图、对数刻度、累积图、双轴图、报告语句（无真实数据案例） |
| P6 AI 结果判断力 | 3 | AI 判断角（单位、假设、常识三问），把算盘宝塑造成“照单全收 AI 结果”的角色 |
| P7 尊重的语气 | 3 | 每一步都有安心提示，禁用别称与禁用词为 0 处 |
| 合计 | **20 / 21** | 良好 |

角色名称、设定与插画未经版权所有者安相善许可，不得使用。

---

<a id="ja"></a>

# 描ける等比級数 — 正多角形の中の螺旋の面積

正多角形の各辺の中点を結ぶと、内側に同じ形の小さな正多角形ができます。これを無限に繰り返し、角の欠片を塗った螺旋ひとつで**等比数列 → 対数目盛 → 等比級数 → 単位の読み方**を順に見るデータ可視化研究室の解説です。研究室スキル ai-lab-explainer v1.19（「昼の研究室」、白背景）と非専門家向け ai-lab-explainer-plain v1.5（原理先行の教授法 P1〜P7 内蔵）に従っています。**助手のハルとインターンのシアが互いに問い答えながら**進み、博士・ショウジョウバエ研究員・アバボット・インターンのモア・傍聴席 X1〜X3が手助けします。

- サイト: https://adminmrobo.github.io/polygon_series_lab/index.ja.html
- 執筆 · Ahn Sangsun（株式会社M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 段階 | 内容 | 可視化のポイント |
|---|---|---|
| ① 中点 | 辺の中点を結ぶと、面積が r = cos²(π/n) 倍の相似形になる | バブルチャート：半径ではなく面積で |
| ② 等比数列 | 面積 1, r, r², … | 対数目盛なら直線になる |
| ③ 等比級数 | 部分和が 1/(1 − r) に止まる、99%到達の欠片数 | 累積グラフ + 最終値の点線 + 基準線 |
| ④ 単位 | Sは「最初の欠片 = 1」の単位、実際の面積は常に図形の**1/n** | 二軸ではなく二つのチャートで |
| AIの判断コーナー | AIが書いた報告文を単位・仮定・常識で点検 | 計算が合っても結論は誤りうる |
| 対決 | ポスターを最も多く塗るには何角形？ → ショウジョウバエの勝ち (F)、審判はシア | 軸タイトルの読み方 |
| 演習 | 正八角形で r・S・実際の割合を計算し、解釈の文を選ぶ（自動採点） | 報告の一文を書く |

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて訪れた場合、ブラウザの言語が対応言語ならその言語版に移動します。翻訳版のアドレスで開けばそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 原資料と検算

- 素材：matharium のインフォグラフィック「A regular polygon is a geometric series you can draw」（ユーザー提供の画像、元投稿のアドレス・投稿日は未確認）。元の図は保存庫に入れておらず、図形とチャートはすべて新しく描き直しました。
- 原資料の r・S の例四つ（三角形 1/4・4/3、正方形 1/2・2、正五角形 (3 + √5)/8・≈2.89、正六角形 3/4・4）は検算して正しいことを確認しました。
- 直した点は二つ：「頂点を結ぶ」→「辺の中点を結ぶ」（頂点同士を結ぶと、nによって別の図形になったり、正五角形のように相似であっても面積比が約0.146と変わったりする）、「塗った面積 = 1/(1 − cos²(π/n))」→「最初の欠片を1とした大きさS」。実際の面積 = 図形の1/n は、このページで導いた結論です。
- 検算：`python3 code/check_numbers.py`（図形を実際に100段階に分けて面積を測る）

## フォルダ

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

作り直し：`python3 build/kg_defs.py && node build/build.js`

## 教授法の自己採点（v2.0、plain v1.5 9-2章）

| 原則 | 点数 | 根拠 |
|---|---|---|
| P1 原理先行 | 3 | 各段階で博士の状況の問いと「なぜこの方法を使うか」が数式より先 |
| P2 過程を一度見せる | 3 | 各段階で「数字で一度やってみる」、演習問題に段階ごとの解答 |
| 記号は言葉で先に | 3 | ハル・シアの問答で cos・π・r<sup>k</sup>・S<sub>k</sub> の読み方と意味を先に述べ、記号の解説は折りたたむ |
| P4 文脈とのつながり | 3 | 各段階に「今の位置」の行、その段階の限界 → 次の段階、30秒の復習が二か所 |
| P5 現場とのつながり | 2 | バブルチャート・対数目盛・累積グラフ・二軸・報告文（実データの事例はなし） |
| P6 AIの結果を判断する力 | 3 | AIの判断コーナー（単位・仮定・常識の三つの問い）、アバボットを「AIの結果をそのまま信じる側」に |
| P7 尊重する語り口 | 3 | 安心のシグナルを各段階に、禁止の別名・禁止語は0件 |
| 合計 | **20 / 21** | 良好 |

キャラクターの名前・設定・絵は著作権者 Ahn Sangsun の許諾なしに使用できません。

---

<a id="uz"></a>

# Chizsa boʻladigan geometrik qator — muntazam koʻpburchak ichidagi spiral yuzasi

Koʻpburchakning har bir tomoni oʻrtasini tutashtirsak, ichida oʻsha shaklda kichikroq koʻpburchak hosil boʻladi. Buni cheksiz takrorlab, burchak boʻlaklarini boʻyagan spiral bilan **geometrik ketma-ketlik → logarifmik shkala → geometrik qator → birlikni oʻqish** tartibida koʻrib chiqamiz. Bu maʼlumot vizualizatsiyasi laboratoriyasining izohidir. Laboratoriya skili ai-lab-explainer v1.19 ("Kun laboratoriyasi", oq fon) va oddiy-odamlar uchun ai-lab-explainer-plain v1.5 (avval tamoyil, oʻqitish usuli P1~P7 ichida) asosida. **Yordamchi Haru va stajyor Sia bir-biriga savol berib javob topadi**; doktor, meva pashshasi tadqiqotchisi, AbaBot, stajyor Moa va tomoshabinlar X1~X3 yordam beradi.

- Sayt: https://adminmrobo.github.io/polygon_series_lab/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Qadam | Mazmun | Vizualizatsiya nuqtalari |
|---|---|---|
| ① Oʻrta nuqtalar | Tomon oʻrtalarini tutashtirsak, yuzasi r = cos²(π/n) marta boʻlgan oʻxshash shakl hosil boʻladi | Pufakchali diagramma: radius emas, yuza boʻyicha |
| ② Geometrik ketma-ketlik | Yuzalar 1, r, r², … | Logarifmik shkalada toʻgʻri chiziq boʻladi |
| ③ Geometrik qator | Qisman yigʻindi 1/(1 − r) ga yaqinlashadi, 99% ga yetadigan boʻlaklar soni | Toʻplangan grafik + oxirgi qiymat nuqtali chizigʻi + chegara chizigʻi |
| ④ Birlik | S — "birinchi boʻlak = 1" birligi, haqiqiy yuza esa har doim shaklning **1/n** qismi | Ikki oʻqli grafik oʻrniga ikkita diagramma |
| AI hukm burchagi | AI yozgan hisobotni birlik, taxmin va sog‘lom fikr bo‘yicha tekshiring | Hisob toʻgʻri boʻlsa ham xulosa notoʻgʻri boʻlishi mumkin |
| Bellashuv | Plakatni eng koʻp boʻyash uchun nechta burchakli? → Pashsha gʻolib (F), hakam Sia | Oʻq sarlavhasini oʻqish |
| Mashq | Muntazam sakkizburchak bilan r·S·haqiqiy ulush hisoblash + izohni tanlash (avtomatik baholash) | Hisobotning bir qatorini yozish |

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash katagidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili bilan kirsangiz, u oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Manba maʼlumotlari va tekshiruv

- Asos: matharium infografikasi «A regular polygon is a geometric series you can draw» (foydalanuvchi taqdim etgan rasm, asl post manzili va sanasi aniqlanmagan). Asl rasm repozitoriyaga kiritilmagan, shakl va diagrammalar yangidan chizilgan.
- Manba misollarining r va S qiymatlari toʻrttasi (uchburchak 1/4·4/3, kvadrat 1/2·2, muntazam beshburchak (3 + √5)/8·≈2.89, muntazam oltiburchak 3/4·4) tekshirildi va toʻgʻri.
- Ikki joy tuzatildi: "uchlarini tutashtiring" → "tomonlarining oʻrtasini tutashtiring" (uchlarini tutashtirsak, n ga qarab boshqa shakl chiqadi yoki beshburchakda yuza nisbati ≈0.146 boʻladi), "boyalgan yuza = 1/(1 − cos²(π/n))" → "birinchi boʻlakni 1 deb olingan S". Haqiqiy yuza = shaklning 1/n qismi — bu sahifada chiqarilgan xulosa.
- Tekshirish: `python3 code/check_numbers.py` (shakl haqiqatda 100 bosqichda boʻlinib yuzasi oʻlchanadi)

## Papka

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Qayta yaratish: `python3 build/kg_defs.py && node build/build.js`

## Oʻqitish usulini oʻz-oʻzini baholash (v2.0, plain v1.5 9-2-bob)

| Tamoyil | Ball | Asos |
|---|---|---|
| P1 Avval tamoyil | 3 | Har bosqichda doktorning vaziyat savoli va "nega bu usul" formuladan oldin keladi |
| P2 Jarayonni bir marta koʻrsatish | 3 | Har bosqichda "raqamda bir marta sinab koʻring", mashqlarda bosqichma-bosqich yechim |
| P3 Belgilarni avval soʻz bilan | 3 | Haru va Sia savol-javobida cos·π·r<sup>k</sup>·S<sub>k</sub> ni oʻqish va maʼnosi avval aytiladi, belgi yechimi yigʻiladigan qilingan |
| P4 Kontekst va bogʻlanish | 3 | Har bosqichda "hozirgi oʻrin" qatori, bosqich chegarasi → keyingi bosqich, ikki joyda 30 soniyalik takrorlash |
| P5 Amaliyotga bogʻlash | 2 | Pufakchali diagramma, logarifmik shkala, toʻplangan grafik, ikki oʻqli grafik, hisobot jumlalari (haqiqiy maʼlumot misoli yoʻq) |
| P6 AI natijasini baholash | 3 | AI hukm burchagi (birlik, taxmin, sog‘lom fikr uchta savol), AbaBot "AI natijasiga koʻr-koʻrona ishonuvchi" tomonda |
| P7 Hurmat bilan ohang | 3 | Har bosqichda xavfsizlik signali, taqiqlangan taxallus va soʻzlar 0 ta |
| Jami | **20 / 21** | Yaxshi |

Qahramonlar nomi, sozlamasi va rasmlari mualliflik huquqi egasi Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

---

<a id="ru"></a>

# Geometric series you can draw — the area of spirals inside regular polygons

Соединив середины сторон правильного многоугольника, внутри получаем меньший многоугольник той же формы. Повторяя это без конца и закрашивая угловые куски, получаем одну спираль. Это лабораторный разбор по визуализации данных, который последовательно показывает **геометрическую последовательность → логарифмическую шкалу → геометрический ряд → чтение единиц**. Следует навыку ai-lab-explainer v1.19 («Дневная лаборатория», белый фон) и его версии для непрофессионалов ai-lab-explainer-plain v1.5 (сначала принцип, методика P1–P7). **Ассистент Ха́ру и стажёрка Сия спрашивают и отвечают друг другу**, а помогают доктор, исследователь-дрозофила, АбаБот, стажёрка Моа и зрители X1–X3.

- Сайт: https://adminmrobo.github.io/polygon_series_lab/index.ru.html
- Текст · Ан Сансун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Step | Содержание | Точки визуализации |
|---|---|---|
| ① Середины | Соединив середины сторон, получаем подобную фигуру с площадью r = cos²(π/n) | Пузырьковая диаграмма: по площади, а не по радиусу |
| ② Геометрическая последовательность | Площади 1, r, r², … | На логарифмической шкале — прямая линия |
| ③ Геометрический ряд | Частичные суммы стремятся к 1/(1 − r); число кусков для достижения 99% | Накопительный график + пунктир конечного значения + опорная линия |
| ④ Единицы | S — в единице «первый кусок = 1», а реальная площадь всегда **1/n** фигуры | Два графика вместо двойной оси |
| Уголок суждения ИИ | Проверяем текст отчёта ИИ по единицам, допущениям и здравому смыслу | Расчёт может быть верным, а вывод — ошибочным |
| Поединок | Какой многоугольник закрасит больше всего площади постера? → Победила дрозофила (F), судья — Сия | Чтение подписей осей |
| Упражнение | Вычислить r, S и реальную долю для правильного восьмиугольника + выбрать фразу-интерпретацию (автопроверка) | Написать одну строку отчёта |

## Язык

Этот цикл доступен в оригинале на корейском и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается браузером.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется переводная версия. Если вы зашли по адресу перевода, страница открывается как есть.
- Чтобы открыть сразу на нужном языке, добавьте в адрес, например, `?lang=en`.
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Исходные данные и проверка

- Основа: инфографика matharium «A regular polygon is a geometric series you can draw» (изображение, предоставленное пользователем; исходный адрес и дата публикации не установлены). Исходный рисунок не включён в репозиторий, все фигуры и графики нарисованы заново.
- Четыре примера r и S из исходных данных (треугольник 1/4 и 4/3, квадрат 1/2 и 2, правильный пятиугольник (3 + √5)/8 ≈ 2.89, правильный шестиугольник 3/4 и 4) проверены и верны.
- Две исправленные формулировки: «соединяем вершины» → «соединяем середины сторон» (соединение вершин даёт разные фигуры в зависимости от n, а для пятиугольника отношение площадей ≈ 0.146, хотя фигура подобна), «площадь закрашенной части = 1/(1 − cos²(π/n))» → «размер S при первом куске, равном 1». Вывод «реальная площадь = 1/n фигуры» сделан на этой странице.
- Проверка: `python3 code/check_numbers.py` (фигуры реально делятся на 100 шагов, площади измеряются)

## Папка

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Пересборка: `python3 build/kg_defs.py && node build/build.js`

## Самопроверка методики (v2.0, plain v1.5, глава 9-2)

| Принцип | Оценка | Основание |
|---|---|---|
| P1 Сначала принцип | 3 | На каждом этапе сначала ситуация доктора и «зачем этот метод», а формулы — после |
| P2 Показать процесс | 3 | На каждом этапе «попробуйте на числах», в упражнениях пошаговое решение |
| P3 Знаки сначала словами | 3 | В диалоге Ха́ру и Сии сначала объясняется, как читать cos, π, r<sup>k</sup>, S<sub>k</sub>, формулы свёрнуты |
| P4 Контекст и связь | 3 | В каждом шаге — строка «текущее положение», предел этого шага → следующий шаг, и два места для повторения за 30 секунд |
| P5 Связь с практикой | 2 | Пузырьковая диаграмма, логарифмическая шкала, накопительный график, двойная ось, фразы отчёта (реальных примеров данных нет) |
| P6 Умение судить о результатах ИИ | 3 | Уголок суждения ИИ (три вопроса: единицы, допущения, здравый смысл), АбаБот — тот, кто принимает результаты ИИ на веру |
| P7 Уважительный тон | 3 | Сигналы успокоения на каждом этапе, запрещённых псевдонимов и слов — 0 |
| Итого | **20 / 21** | Хорошо |

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

---

<a id="vi"></a>

# Cấp số nhân có thể vẽ — diện tích đường xoắn trong đa giác đều

Nối trung điểm các cạnh của một đa giác đều sẽ tạo ra một đa giác đều nhỏ đồng dạng bên trong. Lặp lại việc này không ngừng và tô màu các mảnh ở góc, bạn sẽ có một đường xoắn để xem lần lượt **cấp số nhân → thang logarit → chuỗi hình học → cách đọc đơn vị**. Đây là bài giải thích của phòng thí nghiệm trực quan hóa dữ liệu, theo kỹ năng ai-lab-explainer v1.19 ("Phòng thí nghiệm ban ngày", nền trắng) và ai-lab-explainer-plain v1.5 (nguyên lý trước, phương pháp P1~P7 tích hợp). **Trợ lý Haru và thực tập sinh Sia hỏi đáp lẫn nhau** để tiến lên; Tiến sĩ, Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Moa và khán giả X1~X3 cùng hỗ trợ.

- Trang web: https://adminmrobo.github.io/polygon_series_lab/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Bước | Nội dung | Điểm trực quan hóa |
|---|---|---|
| ① Trung điểm | Nối trung điểm các cạnh ta được hình đồng dạng có tỉ lệ diện tích r = cos²(π/n) | Biểu đồ bong bóng: dùng diện tích, không dùng bán kính |
| ② Cấp số nhân | Diện tích 1, r, r², … | Thang logarit cho đường thẳng |
| ③ Chuỗi hình học | Tổng riêng tiến tới 1/(1 − r), số mảnh đạt 99% | Biểu đồ lũy kế + đường chấm giá trị cuối + đường chuẩn |
| ④ Đơn vị | S là đơn vị "mảnh đầu tiên = 1", diện tích thực luôn là **1/n** của hình | Hai biểu đồ thay vì trục kép |
| Góc phán đoán AI | Kiểm tra câu báo cáo do AI viết theo đơn vị, giả định và lẽ thường | Phép tính đúng vẫn có thể cho kết luận sai |
| Đối đầu | Muốn tô được nhiều nhất trên poster, chọn đa giác nào? → Ruồi giấm thắng (F), trọng tài Sia | Đọc tiêu đề trục |
| Bài tập | Tính r·S·phần thực cho bát giác đều + chọn câu giải thích (chấm tự động) | Viết một dòng báo cáo |

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Dữ liệu gốc và kiểm tra

- Nguồn cảm hứng: infographic của matharium 「A regular polygon is a geometric series you can draw」 (hình do người dùng cung cấp, chưa xác nhận địa chỉ và ngày đăng gốc). Hình gốc không được đưa vào kho; mọi hình và biểu đồ đều được vẽ lại mới.
- Bốn ví dụ r·S trong tài liệu gốc (tam giác 1/4·4/3, vuông 1/2·2, ngũ giác (3 + √5)/8·≈2.89, lục giác 3/4·4) đã được kiểm tra và đúng.
- Hai chỗ đã sửa: "nối các đỉnh" → "nối trung điểm các cạnh" (nối đỉnh sẽ cho hình khác nhau tùy n, và dù đồng dạng như ngũ giác thì tỉ lệ diện tích cũng khác khoảng 0.146), và "diện tích tô màu = 1/(1 − cos²(π/n))" → "kích thước S với mảnh đầu tiên bằng 1". Diện tích thực = 1/n của hình là kết luận được rút ra trên trang này.
- Kiểm tra: `python3 code/check_numbers.py` (cắt hình thật thành 100 bước và đo diện tích)

## Thư mục

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Dựng lại: `python3 build/kg_defs.py && node build/build.js`

## Tự chấm phương pháp dạy (v2.0, plain v1.5 mục 9-2)

| Nguyên tắc | Điểm | Căn cứ |
|---|---|---|
| P1 Nguyên lý trước | 3 | Mỗi bước, câu hỏi tình huống của Tiến sĩ và "vì sao dùng cách này" đứng trước công thức |
| P2 Cho thấy quá trình | 3 | Mỗi bước có "thử bằng số", bài tập có lời giải từng bước |
| P3 Ký hiệu nói bằng lời trước | 3 | Trong hội thoại Haru–Sia có cách đọc cos·π·r<sup>k</sup>·S<sub>k</sub> và ý nghĩa nói trước, phần ký hiệu được thu gọn |
| P4 Bối cảnh và liên kết | 3 | Mỗi bước có dòng "vị trí hiện tại", giới hạn của bước sang bước sau, và ôn tập 30 giây ở hai chỗ |
| P5 Liên hệ thực địa | 2 | Biểu đồ bong bóng, thang logarit, biểu đồ lũy kế, trục kép, câu báo cáo (không có ví dụ dữ liệu thật) |
| P6 Đánh giá kết quả AI | 3 | Góc phán đoán AI (ba câu hỏi về đơn vị, giả định, lẽ thường); AbaBot đại diện cho việc "tin tuyệt đối kết quả AI" |
| P7 Giọng điệu tôn trọng | 3 | Có tín hiệu trấn an ở mỗi bước, 0 biệt danh và từ cấm |
| Tổng | **20 / 21** | Đạt |

Tên nhân vật, thiết lập và hình ảnh thuộc quyền của tác giả Ahn Sangsun; không được sử dụng khi chưa có sự cho phép.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Chizsa boʻladigan geometrik qator — muntazam koʻpburchak ichidagi spiral yuzasi

Koʻpburchakning har bir tomoni oʻrtasini tutashtirsak, ichida oʻsha shaklda kichikroq koʻpburchak hosil boʻladi. Buni cheksiz takrorlab, burchak boʻlaklarini boʻyagan spiral bilan **geometrik ketma-ketlik → logarifmik shkala → geometrik qator → birlikni oʻqish** tartibida koʻrib chiqamiz. Bu maʼlumot vizualizatsiyasi laboratoriyasining izohidir. Laboratoriya skili ai-lab-explainer v1.19 ("Kun laboratoriyasi", oq fon) va oddiy-odamlar uchun ai-lab-explainer-plain v1.5 (avval tamoyil, oʻqitish usuli P1~P7 ichida) asosida. **Yordamchi Haru va stajyor Sia bir-biriga savol berib javob topadi**; doktor, meva pashshasi tadqiqotchisi, AbaBot, stajyor Moa va tomoshabinlar X1~X3 yordam beradi.

- Sayt: https://adminmrobo.github.io/polygon_series_lab/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Qadam | Mazmun | Vizualizatsiya nuqtalari |
|---|---|---|
| ① Oʻrta nuqtalar | Tomon oʻrtalarini tutashtirsak, yuzasi r = cos²(π/n) marta boʻlgan oʻxshash shakl hosil boʻladi | Pufakchali diagramma: radius emas, yuza boʻyicha |
| ② Geometrik ketma-ketlik | Yuzalar 1, r, r², … | Logarifmik shkalada toʻgʻri chiziq boʻladi |
| ③ Geometrik qator | Qisman yigʻindi 1/(1 − r) ga yaqinlashadi, 99% ga yetadigan boʻlaklar soni | Toʻplangan grafik + oxirgi qiymat nuqtali chizigʻi + chegara chizigʻi |
| ④ Birlik | S — "birinchi boʻlak = 1" birligi, haqiqiy yuza esa har doim shaklning **1/n** qismi | Ikki oʻqli grafik oʻrniga ikkita diagramma |
| AI hukm burchagi | AI yozgan hisobotni birlik, taxmin va sog‘lom fikr bo‘yicha tekshiring | Hisob toʻgʻri boʻlsa ham xulosa notoʻgʻri boʻlishi mumkin |
| Bellashuv | Plakatni eng koʻp boʻyash uchun nechta burchakli? → Pashsha gʻolib (F), hakam Sia | Oʻq sarlavhasini oʻqish |
| Mashq | Muntazam sakkizburchak bilan r·S·haqiqiy ulush hisoblash + izohni tanlash (avtomatik baholash) | Hisobotning bir qatorini yozish |

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash katagidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili bilan kirsangiz, u oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Manba maʼlumotlari va tekshiruv

- Asos: matharium infografikasi «A regular polygon is a geometric series you can draw» (foydalanuvchi taqdim etgan rasm, asl post manzili va sanasi aniqlanmagan). Asl rasm repozitoriyaga kiritilmagan, shakl va diagrammalar yangidan chizilgan.
- Manba misollarining r va S qiymatlari toʻrttasi (uchburchak 1/4·4/3, kvadrat 1/2·2, muntazam beshburchak (3 + √5)/8·≈2.89, muntazam oltiburchak 3/4·4) tekshirildi va toʻgʻri.
- Ikki joy tuzatildi: "uchlarini tutashtiring" → "tomonlarining oʻrtasini tutashtiring" (uchlarini tutashtirsak, n ga qarab boshqa shakl chiqadi yoki beshburchakda yuza nisbati ≈0.146 boʻladi), "boyalgan yuza = 1/(1 − cos²(π/n))" → "birinchi boʻlakni 1 deb olingan S". Haqiqiy yuza = shaklning 1/n qismi — bu sahifada chiqarilgan xulosa.
- Tekshirish: `python3 code/check_numbers.py` (shakl haqiqatda 100 bosqichda boʻlinib yuzasi oʻlchanadi)

## Papka

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Qayta yaratish: `python3 build/kg_defs.py && node build/build.js`

## Oʻqitish usulini oʻz-oʻzini baholash (v2.0, plain v1.5 9-2-bob)

| Tamoyil | Ball | Asos |
|---|---|---|
| P1 Avval tamoyil | 3 | Har bosqichda doktorning vaziyat savoli va "nega bu usul" formuladan oldin keladi |
| P2 Jarayonni bir marta koʻrsatish | 3 | Har bosqichda "raqamda bir marta sinab koʻring", mashqlarda bosqichma-bosqich yechim |
| P3 Belgilarni avval soʻz bilan | 3 | Haru va Sia savol-javobida cos·π·r<sup>k</sup>·S<sub>k</sub> ni oʻqish va maʼnosi avval aytiladi, belgi yechimi yigʻiladigan qilingan |
| P4 Kontekst va bogʻlanish | 3 | Har bosqichda "hozirgi oʻrin" qatori, bosqich chegarasi → keyingi bosqich, ikki joyda 30 soniyalik takrorlash |
| P5 Amaliyotga bogʻlash | 2 | Pufakchali diagramma, logarifmik shkala, toʻplangan grafik, ikki oʻqli grafik, hisobot jumlalari (haqiqiy maʼlumot misoli yoʻq) |
| P6 AI natijasini baholash | 3 | AI hukm burchagi (birlik, taxmin, sog‘lom fikr uchta savol), AbaBot "AI natijasiga koʻr-koʻrona ishonuvchi" tomonda |
| P7 Hurmat bilan ohang | 3 | Har bosqichda xavfsizlik signali, taqiqlangan taxallus va soʻzlar 0 ta |
| Jami | **20 / 21** | Yaxshi |

Qahramonlar nomi, sozlamasi va rasmlari mualliflik huquqi egasi Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

---

<a id="en"></a>

# Drawable geometric series — the area of a spiral inside a regular polygon

Join the midpoints of the sides of a regular polygon and a smaller polygon of the same shape appears inside. Repeating this endlessly and shading the corner pieces gives a single spiral. This data-visualization lab explainer walks through **geometric sequence → logarithmic scale → geometric series → reading the units**, in order. It follows the lab skill ai-lab-explainer v1.19 ("Daytime Lab", white background) and the plain-language version ai-lab-explainer-plain v1.5 (principle-first teaching method P1–P7 built in). **The assistant Haru and intern Sia ask and answer each other** as the story moves on, with the Doctor, the Fruit Fly Researcher, AbaBot, intern Moa, and audience members X1–X3 helping along.

- Site: https://adminmrobo.github.io/polygon_series_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Steps | Content | Visualization points |
|---|---|---|
| ① Midpoints | Joining the midpoints gives a similar shape with area ratio r = cos²(π/n) | Bubble chart: by area, not by radius |
| ② Geometric sequence | Areas 1, r, r², … | On a log scale, a straight line |
| ③ Geometric series | Partial sums level off at 1/(1 − r); pieces needed to reach 99% | Cumulative graph + dotted line at the limit + reference line |
| ④ Units | S is in units where "the first piece = 1"; the real area is always **1/n** of the shape | Two charts instead of a dual axis |
| AI judgment corner | Check AI-written report sentences for units, assumptions, and common sense | The arithmetic can be right while the conclusion is wrong |
| Showdown | Which polygon covers the poster the most? → Fruit Fly wins (F), judge Sia | Reading axis labels |
| Practice | Compute r, S, and the real share for a regular octagon, then pick the right interpretation sentence (auto-graded) | Write one line for a report |

## Language

This series is available in the Korean original and six translations.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: on your first visit to the Korean page, if your browser language is supported, you are moved to that language version. If you open a translation URL, it opens as is.
- Add `?lang=en` (or similar) to the end of the address to open directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Source material and checks

- Based on the matharium infographic "A regular polygon is a geometric series you can draw" (image supplied by the user; original post URL and date not confirmed). The original image is not included in the repository; the shapes and charts were all redrawn from scratch.
- The four r and S examples in the source (triangle 1/4 and 4/3, square 1/2 and 2, regular pentagon (3 + √5)/8 ≈ 2.89, regular hexagon 3/4 and 4) check out correctly.
- Two corrections: "connect the vertices" → "connect the midpoints of the sides" (joining vertices produces different shapes depending on n, and even for a regular pentagon, which is similar, the area ratio comes out to about 0.146 instead), and "shaded area = 1/(1 − cos²(π/n))" → "size S with the first piece set to 1". The conclusion that the real area = 1/n of the shape is a conclusion drawn on this page.
- Check: `python3 code/check_numbers.py` (actually splits the shape into 100 steps and measures the area)

## Folder

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Rebuild: `python3 build/kg_defs.py && node build/build.js`

## Self-assessment of teaching method (v2.0, plain v1.5 chapter 9-2)

| Principle | Score | Basis |
|---|---|---|
| P1 Principle first | 3 | At each step, the Doctor's situational question and "why this method?" come before the formulas |
| P2 Show the process once | 3 | At each step, "try it once with numbers"; the practice problems include step-by-step solutions |
| P3 Say symbols in words first | 3 | In the Haru–Sia Q&A, the reading and meaning of cos, π, r<sup>k</sup>, and S<sub>k</sub> are stated first; symbol-level workings are collapsed |
| P4 Context and connections | 3 | Each step has a "where we are now" line, the limit of this step → next step, and 30-second review in two places |
| P5 Connection to the field | 2 | Bubble charts, logarithmic scales, cumulative graphs, dual axes, and report sentences (no real-data case studies included) |
| P6 Judging AI output | 3 | The AI judgment corner (three questions: units, assumptions, common sense); AbaBot is framed as the one who takes AI results at face value |
| P7 Respectful tone | 3 | Reassurance cues at each step; zero banned nicknames and banned words |
| Total | **20 / 21** | Good |

The character names, settings, and illustrations belong to the copyright holder Ahn Sangsun and may not be used without permission.

---

<a id="zh"></a>

# 可以画出的等比级数 — 正多边形中螺旋的面积

连接正多边形各边的中点，内部就会出现一个相似的小正多边形。把这个过程不断重复，并给边缘的碎片上色，就得到一条螺旋。本数据可视化实验室讲解依次看 **等比数列 → 对数刻度 → 等比级数 → 单位解读**。遵循研究室技能 ai-lab-explainer v1.19（“白天的研究室”，白底）与非专业版 ai-lab-explainer-plain v1.5（内置先讲原理的教学法 P1–P7）。**助手哈鲁与实习生西娅一边互相提问一边推进**，博士、果蝇研究员、算盘宝、实习生茉雅以及旁听席 X1–X3 从旁协助。

- 网站：https://adminmrobo.github.io/polygon_series_lab/index.zh.html
- 作者：安尚善（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 步 | 内容 | 可视化要点 |
|---|---|---|
| ① 中点 | 连接各边中点，得到面积比为 r = cos²(π/n) 的相似形 | 气泡图：按面积而非半径 |
| ② 等比数列 | 面积 1, r, r², … | 对数刻度下为一条直线 |
| ③ 等比级数 | 部分和趋于 1/(1 − r)，以及达到 99% 所需的碎片数 | 累积图 + 终值虚线 + 参考线 |
| ④ 单位 | S 是以“第一块碎片 = 1”为单位，实际面积始终是图形的 **1/n** | 用两张图代替双轴图 |
| AI 判断角 | 用单位、假设和常识检查 AI 写的报告语句 | 计算正确，结论也可能错误 |
| 对决 | 要把海报涂得最多，应选几边形？→ 果蝇胜 (F)，裁判西娅 | 读懂坐标轴标题 |
| 练习 | 用正八边形计算 r、S 与实际份额，并选出解释语句（自动评分） | 写一句报告 |

## 语言

本系列提供韩语原版及 6 种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为支持的语言，会跳转到对应语言版本。若直接打开译本地址，则保持原样。
- 在地址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 原始资料与验算

- 素材来源：matharium 信息图「A regular polygon is a geometric series you can draw」（用户提供的图片，原帖地址与发布日期未确认）。原图未收入仓库，图形与图表均为重新绘制。
- 原资料中的四个 r·S 示例（三角形 1/4·4/3，正方形 1/2·2，正五边形 (3 + √5)/8·≈2.89，正六边形 3/4·4）已验算无误。
- 修改两处：“连接顶点” → “连接各边中点”（若连接顶点，所得图形会随 n 变化；即使是正五边形，面积比也会变为约 0.146，不再相似），“着色面积 = 1/(1 − cos²(π/n))” → “以第一块碎片为 1 的大小 S”。实际面积 = 图形的 1/n 是本页推导出的结论。
- 验算：`python3 code/check_numbers.py`（将图形实际切分 100 步并测量面积）

## 文件夹

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

重新生成：`python3 build/kg_defs.py && node build/build.js`

## 教学法自评（v2.0，plain v1.5 第 9-2 章）

| 原则 | 得分 | 依据 |
|---|---|---|
| P1 先讲原理 | 3 | 每一步都先呈现博士的情境提问与“为什么用这种方法”，再给公式 |
| P2 展示过程 | 3 | 每一步都有“用数字试算一次”，练习题附分步解答 |
| P3 先用语言讲符号 | 3 | 哈鲁与西娅的问答中先说明如何读 cos、π、r<sup>k</sup>、S<sub>k</sub> 及其含义，符号推导折叠收起 |
| P4 联系语境 | 3 | 每一步都有“当前位置”提示、本步局限 → 下一步的衔接，以及两处 30 秒复习 |
| P5 联系实际 | 2 | 气泡图、对数刻度、累积图、双轴图、报告语句（无真实数据案例） |
| P6 AI 结果判断力 | 3 | AI 判断角（单位、假设、常识三问），把算盘宝塑造成“照单全收 AI 结果”的角色 |
| P7 尊重的语气 | 3 | 每一步都有安心提示，禁用别称与禁用词为 0 处 |
| 合计 | **20 / 21** | 良好 |

角色名称、设定与插画未经版权所有者安相善许可，不得使用。

---

<a id="ja"></a>

# 描ける等比級数 — 正多角形の中の螺旋の面積

正多角形の各辺の中点を結ぶと、内側に同じ形の小さな正多角形ができます。これを無限に繰り返し、角の欠片を塗った螺旋ひとつで**等比数列 → 対数目盛 → 等比級数 → 単位の読み方**を順に見るデータ可視化研究室の解説です。研究室スキル ai-lab-explainer v1.19（「昼の研究室」、白背景）と非専門家向け ai-lab-explainer-plain v1.5（原理先行の教授法 P1〜P7 内蔵）に従っています。**助手のハルとインターンのシアが互いに問い答えながら**進み、博士・ショウジョウバエ研究員・アバボット・インターンのモア・傍聴席 X1〜X3が手助けします。

- サイト: https://adminmrobo.github.io/polygon_series_lab/index.ja.html
- 執筆 · Ahn Sangsun（株式会社M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 段階 | 内容 | 可視化のポイント |
|---|---|---|
| ① 中点 | 辺の中点を結ぶと、面積が r = cos²(π/n) 倍の相似形になる | バブルチャート：半径ではなく面積で |
| ② 等比数列 | 面積 1, r, r², … | 対数目盛なら直線になる |
| ③ 等比級数 | 部分和が 1/(1 − r) に止まる、99%到達の欠片数 | 累積グラフ + 最終値の点線 + 基準線 |
| ④ 単位 | Sは「最初の欠片 = 1」の単位、実際の面積は常に図形の**1/n** | 二軸ではなく二つのチャートで |
| AIの判断コーナー | AIが書いた報告文を単位・仮定・常識で点検 | 計算が合っても結論は誤りうる |
| 対決 | ポスターを最も多く塗るには何角形？ → ショウジョウバエの勝ち (F)、審判はシア | 軸タイトルの読み方 |
| 演習 | 正八角形で r・S・実際の割合を計算し、解釈の文を選ぶ（自動採点） | 報告の一文を書く |

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて訪れた場合、ブラウザの言語が対応言語ならその言語版に移動します。翻訳版のアドレスで開けばそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 原資料と検算

- 素材：matharium のインフォグラフィック「A regular polygon is a geometric series you can draw」（ユーザー提供の画像、元投稿のアドレス・投稿日は未確認）。元の図は保存庫に入れておらず、図形とチャートはすべて新しく描き直しました。
- 原資料の r・S の例四つ（三角形 1/4・4/3、正方形 1/2・2、正五角形 (3 + √5)/8・≈2.89、正六角形 3/4・4）は検算して正しいことを確認しました。
- 直した点は二つ：「頂点を結ぶ」→「辺の中点を結ぶ」（頂点同士を結ぶと、nによって別の図形になったり、正五角形のように相似であっても面積比が約0.146と変わったりする）、「塗った面積 = 1/(1 − cos²(π/n))」→「最初の欠片を1とした大きさS」。実際の面積 = 図形の1/n は、このページで導いた結論です。
- 検算：`python3 code/check_numbers.py`（図形を実際に100段階に分けて面積を測る）

## フォルダ

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

作り直し：`python3 build/kg_defs.py && node build/build.js`

## 教授法の自己採点（v2.0、plain v1.5 9-2章）

| 原則 | 点数 | 根拠 |
|---|---|---|
| P1 原理先行 | 3 | 各段階で博士の状況の問いと「なぜこの方法を使うか」が数式より先 |
| P2 過程を一度見せる | 3 | 各段階で「数字で一度やってみる」、演習問題に段階ごとの解答 |
| 記号は言葉で先に | 3 | ハル・シアの問答で cos・π・r<sup>k</sup>・S<sub>k</sub> の読み方と意味を先に述べ、記号の解説は折りたたむ |
| P4 文脈とのつながり | 3 | 各段階に「今の位置」の行、その段階の限界 → 次の段階、30秒の復習が二か所 |
| P5 現場とのつながり | 2 | バブルチャート・対数目盛・累積グラフ・二軸・報告文（実データの事例はなし） |
| P6 AIの結果を判断する力 | 3 | AIの判断コーナー（単位・仮定・常識の三つの問い）、アバボットを「AIの結果をそのまま信じる側」に |
| P7 尊重する語り口 | 3 | 安心のシグナルを各段階に、禁止の別名・禁止語は0件 |
| 合計 | **20 / 21** | 良好 |

キャラクターの名前・設定・絵は著作権者 Ahn Sangsun の許諾なしに使用できません。

---

<a id="uz"></a>

# Chizsa boʻladigan geometrik qator — muntazam koʻpburchak ichidagi spiral yuzasi

Koʻpburchakning har bir tomoni oʻrtasini tutashtirsak, ichida oʻsha shaklda kichikroq koʻpburchak hosil boʻladi. Buni cheksiz takrorlab, burchak boʻlaklarini boʻyagan spiral bilan **geometrik ketma-ketlik → logarifmik shkala → geometrik qator → birlikni oʻqish** tartibida koʻrib chiqamiz. Bu maʼlumot vizualizatsiyasi laboratoriyasining izohidir. Laboratoriya skili ai-lab-explainer v1.19 ("Kun laboratoriyasi", oq fon) va oddiy-odamlar uchun ai-lab-explainer-plain v1.5 (avval tamoyil, oʻqitish usuli P1~P7 ichida) asosida. **Yordamchi Haru va stajyor Sia bir-biriga savol berib javob topadi**; doktor, meva pashshasi tadqiqotchisi, AbaBot, stajyor Moa va tomoshabinlar X1~X3 yordam beradi.

- Sayt: https://adminmrobo.github.io/polygon_series_lab/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Qadam | Mazmun | Vizualizatsiya nuqtalari |
|---|---|---|
| ① Oʻrta nuqtalar | Tomon oʻrtalarini tutashtirsak, yuzasi r = cos²(π/n) marta boʻlgan oʻxshash shakl hosil boʻladi | Pufakchali diagramma: radius emas, yuza boʻyicha |
| ② Geometrik ketma-ketlik | Yuzalar 1, r, r², … | Logarifmik shkalada toʻgʻri chiziq boʻladi |
| ③ Geometrik qator | Qisman yigʻindi 1/(1 − r) ga yaqinlashadi, 99% ga yetadigan boʻlaklar soni | Toʻplangan grafik + oxirgi qiymat nuqtali chizigʻi + chegara chizigʻi |
| ④ Birlik | S — "birinchi boʻlak = 1" birligi, haqiqiy yuza esa har doim shaklning **1/n** qismi | Ikki oʻqli grafik oʻrniga ikkita diagramma |
| AI hukm burchagi | AI yozgan hisobotni birlik, taxmin va sog‘lom fikr bo‘yicha tekshiring | Hisob toʻgʻri boʻlsa ham xulosa notoʻgʻri boʻlishi mumkin |
| Bellashuv | Plakatni eng koʻp boʻyash uchun nechta burchakli? → Pashsha gʻolib (F), hakam Sia | Oʻq sarlavhasini oʻqish |
| Mashq | Muntazam sakkizburchak bilan r·S·haqiqiy ulush hisoblash + izohni tanlash (avtomatik baholash) | Hisobotning bir qatorini yozish |

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash katagidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili bilan kirsangiz, u oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Manba maʼlumotlari va tekshiruv

- Asos: matharium infografikasi «A regular polygon is a geometric series you can draw» (foydalanuvchi taqdim etgan rasm, asl post manzili va sanasi aniqlanmagan). Asl rasm repozitoriyaga kiritilmagan, shakl va diagrammalar yangidan chizilgan.
- Manba misollarining r va S qiymatlari toʻrttasi (uchburchak 1/4·4/3, kvadrat 1/2·2, muntazam beshburchak (3 + √5)/8·≈2.89, muntazam oltiburchak 3/4·4) tekshirildi va toʻgʻri.
- Ikki joy tuzatildi: "uchlarini tutashtiring" → "tomonlarining oʻrtasini tutashtiring" (uchlarini tutashtirsak, n ga qarab boshqa shakl chiqadi yoki beshburchakda yuza nisbati ≈0.146 boʻladi), "boyalgan yuza = 1/(1 − cos²(π/n))" → "birinchi boʻlakni 1 deb olingan S". Haqiqiy yuza = shaklning 1/n qismi — bu sahifada chiqarilgan xulosa.
- Tekshirish: `python3 code/check_numbers.py` (shakl haqiqatda 100 bosqichda boʻlinib yuzasi oʻlchanadi)

## Papka

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Qayta yaratish: `python3 build/kg_defs.py && node build/build.js`

## Oʻqitish usulini oʻz-oʻzini baholash (v2.0, plain v1.5 9-2-bob)

| Tamoyil | Ball | Asos |
|---|---|---|
| P1 Avval tamoyil | 3 | Har bosqichda doktorning vaziyat savoli va "nega bu usul" formuladan oldin keladi |
| P2 Jarayonni bir marta koʻrsatish | 3 | Har bosqichda "raqamda bir marta sinab koʻring", mashqlarda bosqichma-bosqich yechim |
| P3 Belgilarni avval soʻz bilan | 3 | Haru va Sia savol-javobida cos·π·r<sup>k</sup>·S<sub>k</sub> ni oʻqish va maʼnosi avval aytiladi, belgi yechimi yigʻiladigan qilingan |
| P4 Kontekst va bogʻlanish | 3 | Har bosqichda "hozirgi oʻrin" qatori, bosqich chegarasi → keyingi bosqich, ikki joyda 30 soniyalik takrorlash |
| P5 Amaliyotga bogʻlash | 2 | Pufakchali diagramma, logarifmik shkala, toʻplangan grafik, ikki oʻqli grafik, hisobot jumlalari (haqiqiy maʼlumot misoli yoʻq) |
| P6 AI natijasini baholash | 3 | AI hukm burchagi (birlik, taxmin, sog‘lom fikr uchta savol), AbaBot "AI natijasiga koʻr-koʻrona ishonuvchi" tomonda |
| P7 Hurmat bilan ohang | 3 | Har bosqichda xavfsizlik signali, taqiqlangan taxallus va soʻzlar 0 ta |
| Jami | **20 / 21** | Yaxshi |

Qahramonlar nomi, sozlamasi va rasmlari mualliflik huquqi egasi Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

---

<a id="ru"></a>

# Geometric series you can draw — the area of spirals inside regular polygons

Соединив середины сторон правильного многоугольника, внутри получаем меньший многоугольник той же формы. Повторяя это без конца и закрашивая угловые куски, получаем одну спираль. Это лабораторный разбор по визуализации данных, который последовательно показывает **геометрическую последовательность → логарифмическую шкалу → геометрический ряд → чтение единиц**. Следует навыку ai-lab-explainer v1.19 («Дневная лаборатория», белый фон) и его версии для непрофессионалов ai-lab-explainer-plain v1.5 (сначала принцип, методика P1–P7). **Ассистент Ха́ру и стажёрка Сия спрашивают и отвечают друг другу**, а помогают доктор, исследователь-дрозофила, АбаБот, стажёрка Моа и зрители X1–X3.

- Сайт: https://adminmrobo.github.io/polygon_series_lab/index.ru.html
- Текст · Ан Сансун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Step | Содержание | Точки визуализации |
|---|---|---|
| ① Середины | Соединив середины сторон, получаем подобную фигуру с площадью r = cos²(π/n) | Пузырьковая диаграмма: по площади, а не по радиусу |
| ② Геометрическая последовательность | Площади 1, r, r², … | На логарифмической шкале — прямая линия |
| ③ Геометрический ряд | Частичные суммы стремятся к 1/(1 − r); число кусков для достижения 99% | Накопительный график + пунктир конечного значения + опорная линия |
| ④ Единицы | S — в единице «первый кусок = 1», а реальная площадь всегда **1/n** фигуры | Два графика вместо двойной оси |
| Уголок суждения ИИ | Проверяем текст отчёта ИИ по единицам, допущениям и здравому смыслу | Расчёт может быть верным, а вывод — ошибочным |
| Поединок | Какой многоугольник закрасит больше всего площади постера? → Победила дрозофила (F), судья — Сия | Чтение подписей осей |
| Упражнение | Вычислить r, S и реальную долю для правильного восьмиугольника + выбрать фразу-интерпретацию (автопроверка) | Написать одну строку отчёта |

## Язык

Этот цикл доступен в оригинале на корейском и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается браузером.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется переводная версия. Если вы зашли по адресу перевода, страница открывается как есть.
- Чтобы открыть сразу на нужном языке, добавьте в адрес, например, `?lang=en`.
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Исходные данные и проверка

- Основа: инфографика matharium «A regular polygon is a geometric series you can draw» (изображение, предоставленное пользователем; исходный адрес и дата публикации не установлены). Исходный рисунок не включён в репозиторий, все фигуры и графики нарисованы заново.
- Четыре примера r и S из исходных данных (треугольник 1/4 и 4/3, квадрат 1/2 и 2, правильный пятиугольник (3 + √5)/8 ≈ 2.89, правильный шестиугольник 3/4 и 4) проверены и верны.
- Две исправленные формулировки: «соединяем вершины» → «соединяем середины сторон» (соединение вершин даёт разные фигуры в зависимости от n, а для пятиугольника отношение площадей ≈ 0.146, хотя фигура подобна), «площадь закрашенной части = 1/(1 − cos²(π/n))» → «размер S при первом куске, равном 1». Вывод «реальная площадь = 1/n фигуры» сделан на этой странице.
- Проверка: `python3 code/check_numbers.py` (фигуры реально делятся на 100 шагов, площади измеряются)

## Папка

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Пересборка: `python3 build/kg_defs.py && node build/build.js`

## Самопроверка методики (v2.0, plain v1.5, глава 9-2)

| Принцип | Оценка | Основание |
|---|---|---|
| P1 Сначала принцип | 3 | На каждом этапе сначала ситуация доктора и «зачем этот метод», а формулы — после |
| P2 Показать процесс | 3 | На каждом этапе «попробуйте на числах», в упражнениях пошаговое решение |
| P3 Знаки сначала словами | 3 | В диалоге Ха́ру и Сии сначала объясняется, как читать cos, π, r<sup>k</sup>, S<sub>k</sub>, формулы свёрнуты |
| P4 Контекст и связь | 3 | В каждом шаге — строка «текущее положение», предел этого шага → следующий шаг, и два места для повторения за 30 секунд |
| P5 Связь с практикой | 2 | Пузырьковая диаграмма, логарифмическая шкала, накопительный график, двойная ось, фразы отчёта (реальных примеров данных нет) |
| P6 Умение судить о результатах ИИ | 3 | Уголок суждения ИИ (три вопроса: единицы, допущения, здравый смысл), АбаБот — тот, кто принимает результаты ИИ на веру |
| P7 Уважительный тон | 3 | Сигналы успокоения на каждом этапе, запрещённых псевдонимов и слов — 0 |
| Итого | **20 / 21** | Хорошо |

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

---

<a id="vi"></a>

# Cấp số nhân có thể vẽ — diện tích đường xoắn trong đa giác đều

Nối trung điểm các cạnh của một đa giác đều sẽ tạo ra một đa giác đều nhỏ đồng dạng bên trong. Lặp lại việc này không ngừng và tô màu các mảnh ở góc, bạn sẽ có một đường xoắn để xem lần lượt **cấp số nhân → thang logarit → chuỗi hình học → cách đọc đơn vị**. Đây là bài giải thích của phòng thí nghiệm trực quan hóa dữ liệu, theo kỹ năng ai-lab-explainer v1.19 ("Phòng thí nghiệm ban ngày", nền trắng) và ai-lab-explainer-plain v1.5 (nguyên lý trước, phương pháp P1~P7 tích hợp). **Trợ lý Haru và thực tập sinh Sia hỏi đáp lẫn nhau** để tiến lên; Tiến sĩ, Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Moa và khán giả X1~X3 cùng hỗ trợ.

- Trang web: https://adminmrobo.github.io/polygon_series_lab/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Bước | Nội dung | Điểm trực quan hóa |
|---|---|---|
| ① Trung điểm | Nối trung điểm các cạnh ta được hình đồng dạng có tỉ lệ diện tích r = cos²(π/n) | Biểu đồ bong bóng: dùng diện tích, không dùng bán kính |
| ② Cấp số nhân | Diện tích 1, r, r², … | Thang logarit cho đường thẳng |
| ③ Chuỗi hình học | Tổng riêng tiến tới 1/(1 − r), số mảnh đạt 99% | Biểu đồ lũy kế + đường chấm giá trị cuối + đường chuẩn |
| ④ Đơn vị | S là đơn vị "mảnh đầu tiên = 1", diện tích thực luôn là **1/n** của hình | Hai biểu đồ thay vì trục kép |
| Góc phán đoán AI | Kiểm tra câu báo cáo do AI viết theo đơn vị, giả định và lẽ thường | Phép tính đúng vẫn có thể cho kết luận sai |
| Đối đầu | Muốn tô được nhiều nhất trên poster, chọn đa giác nào? → Ruồi giấm thắng (F), trọng tài Sia | Đọc tiêu đề trục |
| Bài tập | Tính r·S·phần thực cho bát giác đều + chọn câu giải thích (chấm tự động) | Viết một dòng báo cáo |

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Dữ liệu gốc và kiểm tra

- Nguồn cảm hứng: infographic của matharium 「A regular polygon is a geometric series you can draw」 (hình do người dùng cung cấp, chưa xác nhận địa chỉ và ngày đăng gốc). Hình gốc không được đưa vào kho; mọi hình và biểu đồ đều được vẽ lại mới.
- Bốn ví dụ r·S trong tài liệu gốc (tam giác 1/4·4/3, vuông 1/2·2, ngũ giác (3 + √5)/8·≈2.89, lục giác 3/4·4) đã được kiểm tra và đúng.
- Hai chỗ đã sửa: "nối các đỉnh" → "nối trung điểm các cạnh" (nối đỉnh sẽ cho hình khác nhau tùy n, và dù đồng dạng như ngũ giác thì tỉ lệ diện tích cũng khác khoảng 0.146), và "diện tích tô màu = 1/(1 − cos²(π/n))" → "kích thước S với mảnh đầu tiên bằng 1". Diện tích thực = 1/n của hình là kết luận được rút ra trên trang này.
- Kiểm tra: `python3 code/check_numbers.py` (cắt hình thật thành 100 bước và đo diện tích)

## Thư mục

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Dựng lại: `python3 build/kg_defs.py && node build/build.js`

## Tự chấm phương pháp dạy (v2.0, plain v1.5 mục 9-2)

| Nguyên tắc | Điểm | Căn cứ |
|---|---|---|
| P1 Nguyên lý trước | 3 | Mỗi bước, câu hỏi tình huống của Tiến sĩ và "vì sao dùng cách này" đứng trước công thức |
| P2 Cho thấy quá trình | 3 | Mỗi bước có "thử bằng số", bài tập có lời giải từng bước |
| P3 Ký hiệu nói bằng lời trước | 3 | Trong hội thoại Haru–Sia có cách đọc cos·π·r<sup>k</sup>·S<sub>k</sub> và ý nghĩa nói trước, phần ký hiệu được thu gọn |
| P4 Bối cảnh và liên kết | 3 | Mỗi bước có dòng "vị trí hiện tại", giới hạn của bước sang bước sau, và ôn tập 30 giây ở hai chỗ |
| P5 Liên hệ thực địa | 2 | Biểu đồ bong bóng, thang logarit, biểu đồ lũy kế, trục kép, câu báo cáo (không có ví dụ dữ liệu thật) |
| P6 Đánh giá kết quả AI | 3 | Góc phán đoán AI (ba câu hỏi về đơn vị, giả định, lẽ thường); AbaBot đại diện cho việc "tin tuyệt đối kết quả AI" |
| P7 Giọng điệu tôn trọng | 3 | Có tín hiệu trấn an ở mỗi bước, 0 biệt danh và từ cấm |
| Tổng | **20 / 21** | Đạt |

Tên nhân vật, thiết lập và hình ảnh thuộc quyền của tác giả Ahn Sangsun; không được sử dụng khi chưa có sự cho phép.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Geometric series you can draw — the area of spirals inside regular polygons

Соединив середины сторон правильного многоугольника, внутри получаем меньший многоугольник той же формы. Повторяя это без конца и закрашивая угловые куски, получаем одну спираль. Это лабораторный разбор по визуализации данных, который последовательно показывает **геометрическую последовательность → логарифмическую шкалу → геометрический ряд → чтение единиц**. Следует навыку ai-lab-explainer v1.19 («Дневная лаборатория», белый фон) и его версии для непрофессионалов ai-lab-explainer-plain v1.5 (сначала принцип, методика P1–P7). **Ассистент Ха́ру и стажёрка Сия спрашивают и отвечают друг другу**, а помогают доктор, исследователь-дрозофила, АбаБот, стажёрка Моа и зрители X1–X3.

- Сайт: https://adminmrobo.github.io/polygon_series_lab/index.ru.html
- Текст · Ан Сансун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Step | Содержание | Точки визуализации |
|---|---|---|
| ① Середины | Соединив середины сторон, получаем подобную фигуру с площадью r = cos²(π/n) | Пузырьковая диаграмма: по площади, а не по радиусу |
| ② Геометрическая последовательность | Площади 1, r, r², … | На логарифмической шкале — прямая линия |
| ③ Геометрический ряд | Частичные суммы стремятся к 1/(1 − r); число кусков для достижения 99% | Накопительный график + пунктир конечного значения + опорная линия |
| ④ Единицы | S — в единице «первый кусок = 1», а реальная площадь всегда **1/n** фигуры | Два графика вместо двойной оси |
| Уголок суждения ИИ | Проверяем текст отчёта ИИ по единицам, допущениям и здравому смыслу | Расчёт может быть верным, а вывод — ошибочным |
| Поединок | Какой многоугольник закрасит больше всего площади постера? → Победила дрозофила (F), судья — Сия | Чтение подписей осей |
| Упражнение | Вычислить r, S и реальную долю для правильного восьмиугольника + выбрать фразу-интерпретацию (автопроверка) | Написать одну строку отчёта |

## Язык

Этот цикл доступен в оригинале на корейском и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается браузером.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется переводная версия. Если вы зашли по адресу перевода, страница открывается как есть.
- Чтобы открыть сразу на нужном языке, добавьте в адрес, например, `?lang=en`.
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Исходные данные и проверка

- Основа: инфографика matharium «A regular polygon is a geometric series you can draw» (изображение, предоставленное пользователем; исходный адрес и дата публикации не установлены). Исходный рисунок не включён в репозиторий, все фигуры и графики нарисованы заново.
- Четыре примера r и S из исходных данных (треугольник 1/4 и 4/3, квадрат 1/2 и 2, правильный пятиугольник (3 + √5)/8 ≈ 2.89, правильный шестиугольник 3/4 и 4) проверены и верны.
- Две исправленные формулировки: «соединяем вершины» → «соединяем середины сторон» (соединение вершин даёт разные фигуры в зависимости от n, а для пятиугольника отношение площадей ≈ 0.146, хотя фигура подобна), «площадь закрашенной части = 1/(1 − cos²(π/n))» → «размер S при первом куске, равном 1». Вывод «реальная площадь = 1/n фигуры» сделан на этой странице.
- Проверка: `python3 code/check_numbers.py` (фигуры реально делятся на 100 шагов, площади измеряются)

## Папка

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Пересборка: `python3 build/kg_defs.py && node build/build.js`

## Самопроверка методики (v2.0, plain v1.5, глава 9-2)

| Принцип | Оценка | Основание |
|---|---|---|
| P1 Сначала принцип | 3 | На каждом этапе сначала ситуация доктора и «зачем этот метод», а формулы — после |
| P2 Показать процесс | 3 | На каждом этапе «попробуйте на числах», в упражнениях пошаговое решение |
| P3 Знаки сначала словами | 3 | В диалоге Ха́ру и Сии сначала объясняется, как читать cos, π, r<sup>k</sup>, S<sub>k</sub>, формулы свёрнуты |
| P4 Контекст и связь | 3 | В каждом шаге — строка «текущее положение», предел этого шага → следующий шаг, и два места для повторения за 30 секунд |
| P5 Связь с практикой | 2 | Пузырьковая диаграмма, логарифмическая шкала, накопительный график, двойная ось, фразы отчёта (реальных примеров данных нет) |
| P6 Умение судить о результатах ИИ | 3 | Уголок суждения ИИ (три вопроса: единицы, допущения, здравый смысл), АбаБот — тот, кто принимает результаты ИИ на веру |
| P7 Уважительный тон | 3 | Сигналы успокоения на каждом этапе, запрещённых псевдонимов и слов — 0 |
| Итого | **20 / 21** | Хорошо |

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

---

<a id="en"></a>

# Drawable geometric series — the area of a spiral inside a regular polygon

Join the midpoints of the sides of a regular polygon and a smaller polygon of the same shape appears inside. Repeating this endlessly and shading the corner pieces gives a single spiral. This data-visualization lab explainer walks through **geometric sequence → logarithmic scale → geometric series → reading the units**, in order. It follows the lab skill ai-lab-explainer v1.19 ("Daytime Lab", white background) and the plain-language version ai-lab-explainer-plain v1.5 (principle-first teaching method P1–P7 built in). **The assistant Haru and intern Sia ask and answer each other** as the story moves on, with the Doctor, the Fruit Fly Researcher, AbaBot, intern Moa, and audience members X1–X3 helping along.

- Site: https://adminmrobo.github.io/polygon_series_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Steps | Content | Visualization points |
|---|---|---|
| ① Midpoints | Joining the midpoints gives a similar shape with area ratio r = cos²(π/n) | Bubble chart: by area, not by radius |
| ② Geometric sequence | Areas 1, r, r², … | On a log scale, a straight line |
| ③ Geometric series | Partial sums level off at 1/(1 − r); pieces needed to reach 99% | Cumulative graph + dotted line at the limit + reference line |
| ④ Units | S is in units where "the first piece = 1"; the real area is always **1/n** of the shape | Two charts instead of a dual axis |
| AI judgment corner | Check AI-written report sentences for units, assumptions, and common sense | The arithmetic can be right while the conclusion is wrong |
| Showdown | Which polygon covers the poster the most? → Fruit Fly wins (F), judge Sia | Reading axis labels |
| Practice | Compute r, S, and the real share for a regular octagon, then pick the right interpretation sentence (auto-graded) | Write one line for a report |

## Language

This series is available in the Korean original and six translations.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: on your first visit to the Korean page, if your browser language is supported, you are moved to that language version. If you open a translation URL, it opens as is.
- Add `?lang=en` (or similar) to the end of the address to open directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Source material and checks

- Based on the matharium infographic "A regular polygon is a geometric series you can draw" (image supplied by the user; original post URL and date not confirmed). The original image is not included in the repository; the shapes and charts were all redrawn from scratch.
- The four r and S examples in the source (triangle 1/4 and 4/3, square 1/2 and 2, regular pentagon (3 + √5)/8 ≈ 2.89, regular hexagon 3/4 and 4) check out correctly.
- Two corrections: "connect the vertices" → "connect the midpoints of the sides" (joining vertices produces different shapes depending on n, and even for a regular pentagon, which is similar, the area ratio comes out to about 0.146 instead), and "shaded area = 1/(1 − cos²(π/n))" → "size S with the first piece set to 1". The conclusion that the real area = 1/n of the shape is a conclusion drawn on this page.
- Check: `python3 code/check_numbers.py` (actually splits the shape into 100 steps and measures the area)

## Folder

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Rebuild: `python3 build/kg_defs.py && node build/build.js`

## Self-assessment of teaching method (v2.0, plain v1.5 chapter 9-2)

| Principle | Score | Basis |
|---|---|---|
| P1 Principle first | 3 | At each step, the Doctor's situational question and "why this method?" come before the formulas |
| P2 Show the process once | 3 | At each step, "try it once with numbers"; the practice problems include step-by-step solutions |
| P3 Say symbols in words first | 3 | In the Haru–Sia Q&A, the reading and meaning of cos, π, r<sup>k</sup>, and S<sub>k</sub> are stated first; symbol-level workings are collapsed |
| P4 Context and connections | 3 | Each step has a "where we are now" line, the limit of this step → next step, and 30-second review in two places |
| P5 Connection to the field | 2 | Bubble charts, logarithmic scales, cumulative graphs, dual axes, and report sentences (no real-data case studies included) |
| P6 Judging AI output | 3 | The AI judgment corner (three questions: units, assumptions, common sense); AbaBot is framed as the one who takes AI results at face value |
| P7 Respectful tone | 3 | Reassurance cues at each step; zero banned nicknames and banned words |
| Total | **20 / 21** | Good |

The character names, settings, and illustrations belong to the copyright holder Ahn Sangsun and may not be used without permission.

---

<a id="zh"></a>

# 可以画出的等比级数 — 正多边形中螺旋的面积

连接正多边形各边的中点，内部就会出现一个相似的小正多边形。把这个过程不断重复，并给边缘的碎片上色，就得到一条螺旋。本数据可视化实验室讲解依次看 **等比数列 → 对数刻度 → 等比级数 → 单位解读**。遵循研究室技能 ai-lab-explainer v1.19（“白天的研究室”，白底）与非专业版 ai-lab-explainer-plain v1.5（内置先讲原理的教学法 P1–P7）。**助手哈鲁与实习生西娅一边互相提问一边推进**，博士、果蝇研究员、算盘宝、实习生茉雅以及旁听席 X1–X3 从旁协助。

- 网站：https://adminmrobo.github.io/polygon_series_lab/index.zh.html
- 作者：安尚善（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 步 | 内容 | 可视化要点 |
|---|---|---|
| ① 中点 | 连接各边中点，得到面积比为 r = cos²(π/n) 的相似形 | 气泡图：按面积而非半径 |
| ② 等比数列 | 面积 1, r, r², … | 对数刻度下为一条直线 |
| ③ 等比级数 | 部分和趋于 1/(1 − r)，以及达到 99% 所需的碎片数 | 累积图 + 终值虚线 + 参考线 |
| ④ 单位 | S 是以“第一块碎片 = 1”为单位，实际面积始终是图形的 **1/n** | 用两张图代替双轴图 |
| AI 判断角 | 用单位、假设和常识检查 AI 写的报告语句 | 计算正确，结论也可能错误 |
| 对决 | 要把海报涂得最多，应选几边形？→ 果蝇胜 (F)，裁判西娅 | 读懂坐标轴标题 |
| 练习 | 用正八边形计算 r、S 与实际份额，并选出解释语句（自动评分） | 写一句报告 |

## 语言

本系列提供韩语原版及 6 种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为支持的语言，会跳转到对应语言版本。若直接打开译本地址，则保持原样。
- 在地址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 原始资料与验算

- 素材来源：matharium 信息图「A regular polygon is a geometric series you can draw」（用户提供的图片，原帖地址与发布日期未确认）。原图未收入仓库，图形与图表均为重新绘制。
- 原资料中的四个 r·S 示例（三角形 1/4·4/3，正方形 1/2·2，正五边形 (3 + √5)/8·≈2.89，正六边形 3/4·4）已验算无误。
- 修改两处：“连接顶点” → “连接各边中点”（若连接顶点，所得图形会随 n 变化；即使是正五边形，面积比也会变为约 0.146，不再相似），“着色面积 = 1/(1 − cos²(π/n))” → “以第一块碎片为 1 的大小 S”。实际面积 = 图形的 1/n 是本页推导出的结论。
- 验算：`python3 code/check_numbers.py`（将图形实际切分 100 步并测量面积）

## 文件夹

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

重新生成：`python3 build/kg_defs.py && node build/build.js`

## 教学法自评（v2.0，plain v1.5 第 9-2 章）

| 原则 | 得分 | 依据 |
|---|---|---|
| P1 先讲原理 | 3 | 每一步都先呈现博士的情境提问与“为什么用这种方法”，再给公式 |
| P2 展示过程 | 3 | 每一步都有“用数字试算一次”，练习题附分步解答 |
| P3 先用语言讲符号 | 3 | 哈鲁与西娅的问答中先说明如何读 cos、π、r<sup>k</sup>、S<sub>k</sub> 及其含义，符号推导折叠收起 |
| P4 联系语境 | 3 | 每一步都有“当前位置”提示、本步局限 → 下一步的衔接，以及两处 30 秒复习 |
| P5 联系实际 | 2 | 气泡图、对数刻度、累积图、双轴图、报告语句（无真实数据案例） |
| P6 AI 结果判断力 | 3 | AI 判断角（单位、假设、常识三问），把算盘宝塑造成“照单全收 AI 结果”的角色 |
| P7 尊重的语气 | 3 | 每一步都有安心提示，禁用别称与禁用词为 0 处 |
| 合计 | **20 / 21** | 良好 |

角色名称、设定与插画未经版权所有者安相善许可，不得使用。

---

<a id="ja"></a>

# 描ける等比級数 — 正多角形の中の螺旋の面積

正多角形の各辺の中点を結ぶと、内側に同じ形の小さな正多角形ができます。これを無限に繰り返し、角の欠片を塗った螺旋ひとつで**等比数列 → 対数目盛 → 等比級数 → 単位の読み方**を順に見るデータ可視化研究室の解説です。研究室スキル ai-lab-explainer v1.19（「昼の研究室」、白背景）と非専門家向け ai-lab-explainer-plain v1.5（原理先行の教授法 P1〜P7 内蔵）に従っています。**助手のハルとインターンのシアが互いに問い答えながら**進み、博士・ショウジョウバエ研究員・アバボット・インターンのモア・傍聴席 X1〜X3が手助けします。

- サイト: https://adminmrobo.github.io/polygon_series_lab/index.ja.html
- 執筆 · Ahn Sangsun（株式会社M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 段階 | 内容 | 可視化のポイント |
|---|---|---|
| ① 中点 | 辺の中点を結ぶと、面積が r = cos²(π/n) 倍の相似形になる | バブルチャート：半径ではなく面積で |
| ② 等比数列 | 面積 1, r, r², … | 対数目盛なら直線になる |
| ③ 等比級数 | 部分和が 1/(1 − r) に止まる、99%到達の欠片数 | 累積グラフ + 最終値の点線 + 基準線 |
| ④ 単位 | Sは「最初の欠片 = 1」の単位、実際の面積は常に図形の**1/n** | 二軸ではなく二つのチャートで |
| AIの判断コーナー | AIが書いた報告文を単位・仮定・常識で点検 | 計算が合っても結論は誤りうる |
| 対決 | ポスターを最も多く塗るには何角形？ → ショウジョウバエの勝ち (F)、審判はシア | 軸タイトルの読み方 |
| 演習 | 正八角形で r・S・実際の割合を計算し、解釈の文を選ぶ（自動採点） | 報告の一文を書く |

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて訪れた場合、ブラウザの言語が対応言語ならその言語版に移動します。翻訳版のアドレスで開けばそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 原資料と検算

- 素材：matharium のインフォグラフィック「A regular polygon is a geometric series you can draw」（ユーザー提供の画像、元投稿のアドレス・投稿日は未確認）。元の図は保存庫に入れておらず、図形とチャートはすべて新しく描き直しました。
- 原資料の r・S の例四つ（三角形 1/4・4/3、正方形 1/2・2、正五角形 (3 + √5)/8・≈2.89、正六角形 3/4・4）は検算して正しいことを確認しました。
- 直した点は二つ：「頂点を結ぶ」→「辺の中点を結ぶ」（頂点同士を結ぶと、nによって別の図形になったり、正五角形のように相似であっても面積比が約0.146と変わったりする）、「塗った面積 = 1/(1 − cos²(π/n))」→「最初の欠片を1とした大きさS」。実際の面積 = 図形の1/n は、このページで導いた結論です。
- 検算：`python3 code/check_numbers.py`（図形を実際に100段階に分けて面積を測る）

## フォルダ

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

作り直し：`python3 build/kg_defs.py && node build/build.js`

## 教授法の自己採点（v2.0、plain v1.5 9-2章）

| 原則 | 点数 | 根拠 |
|---|---|---|
| P1 原理先行 | 3 | 各段階で博士の状況の問いと「なぜこの方法を使うか」が数式より先 |
| P2 過程を一度見せる | 3 | 各段階で「数字で一度やってみる」、演習問題に段階ごとの解答 |
| 記号は言葉で先に | 3 | ハル・シアの問答で cos・π・r<sup>k</sup>・S<sub>k</sub> の読み方と意味を先に述べ、記号の解説は折りたたむ |
| P4 文脈とのつながり | 3 | 各段階に「今の位置」の行、その段階の限界 → 次の段階、30秒の復習が二か所 |
| P5 現場とのつながり | 2 | バブルチャート・対数目盛・累積グラフ・二軸・報告文（実データの事例はなし） |
| P6 AIの結果を判断する力 | 3 | AIの判断コーナー（単位・仮定・常識の三つの問い）、アバボットを「AIの結果をそのまま信じる側」に |
| P7 尊重する語り口 | 3 | 安心のシグナルを各段階に、禁止の別名・禁止語は0件 |
| 合計 | **20 / 21** | 良好 |

キャラクターの名前・設定・絵は著作権者 Ahn Sangsun の許諾なしに使用できません。

---

<a id="uz"></a>

# Chizsa boʻladigan geometrik qator — muntazam koʻpburchak ichidagi spiral yuzasi

Koʻpburchakning har bir tomoni oʻrtasini tutashtirsak, ichida oʻsha shaklda kichikroq koʻpburchak hosil boʻladi. Buni cheksiz takrorlab, burchak boʻlaklarini boʻyagan spiral bilan **geometrik ketma-ketlik → logarifmik shkala → geometrik qator → birlikni oʻqish** tartibida koʻrib chiqamiz. Bu maʼlumot vizualizatsiyasi laboratoriyasining izohidir. Laboratoriya skili ai-lab-explainer v1.19 ("Kun laboratoriyasi", oq fon) va oddiy-odamlar uchun ai-lab-explainer-plain v1.5 (avval tamoyil, oʻqitish usuli P1~P7 ichida) asosida. **Yordamchi Haru va stajyor Sia bir-biriga savol berib javob topadi**; doktor, meva pashshasi tadqiqotchisi, AbaBot, stajyor Moa va tomoshabinlar X1~X3 yordam beradi.

- Sayt: https://adminmrobo.github.io/polygon_series_lab/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Qadam | Mazmun | Vizualizatsiya nuqtalari |
|---|---|---|
| ① Oʻrta nuqtalar | Tomon oʻrtalarini tutashtirsak, yuzasi r = cos²(π/n) marta boʻlgan oʻxshash shakl hosil boʻladi | Pufakchali diagramma: radius emas, yuza boʻyicha |
| ② Geometrik ketma-ketlik | Yuzalar 1, r, r², … | Logarifmik shkalada toʻgʻri chiziq boʻladi |
| ③ Geometrik qator | Qisman yigʻindi 1/(1 − r) ga yaqinlashadi, 99% ga yetadigan boʻlaklar soni | Toʻplangan grafik + oxirgi qiymat nuqtali chizigʻi + chegara chizigʻi |
| ④ Birlik | S — "birinchi boʻlak = 1" birligi, haqiqiy yuza esa har doim shaklning **1/n** qismi | Ikki oʻqli grafik oʻrniga ikkita diagramma |
| AI hukm burchagi | AI yozgan hisobotni birlik, taxmin va sog‘lom fikr bo‘yicha tekshiring | Hisob toʻgʻri boʻlsa ham xulosa notoʻgʻri boʻlishi mumkin |
| Bellashuv | Plakatni eng koʻp boʻyash uchun nechta burchakli? → Pashsha gʻolib (F), hakam Sia | Oʻq sarlavhasini oʻqish |
| Mashq | Muntazam sakkizburchak bilan r·S·haqiqiy ulush hisoblash + izohni tanlash (avtomatik baholash) | Hisobotning bir qatorini yozish |

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash katagidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili bilan kirsangiz, u oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Manba maʼlumotlari va tekshiruv

- Asos: matharium infografikasi «A regular polygon is a geometric series you can draw» (foydalanuvchi taqdim etgan rasm, asl post manzili va sanasi aniqlanmagan). Asl rasm repozitoriyaga kiritilmagan, shakl va diagrammalar yangidan chizilgan.
- Manba misollarining r va S qiymatlari toʻrttasi (uchburchak 1/4·4/3, kvadrat 1/2·2, muntazam beshburchak (3 + √5)/8·≈2.89, muntazam oltiburchak 3/4·4) tekshirildi va toʻgʻri.
- Ikki joy tuzatildi: "uchlarini tutashtiring" → "tomonlarining oʻrtasini tutashtiring" (uchlarini tutashtirsak, n ga qarab boshqa shakl chiqadi yoki beshburchakda yuza nisbati ≈0.146 boʻladi), "boyalgan yuza = 1/(1 − cos²(π/n))" → "birinchi boʻlakni 1 deb olingan S". Haqiqiy yuza = shaklning 1/n qismi — bu sahifada chiqarilgan xulosa.
- Tekshirish: `python3 code/check_numbers.py` (shakl haqiqatda 100 bosqichda boʻlinib yuzasi oʻlchanadi)

## Papka

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Qayta yaratish: `python3 build/kg_defs.py && node build/build.js`

## Oʻqitish usulini oʻz-oʻzini baholash (v2.0, plain v1.5 9-2-bob)

| Tamoyil | Ball | Asos |
|---|---|---|
| P1 Avval tamoyil | 3 | Har bosqichda doktorning vaziyat savoli va "nega bu usul" formuladan oldin keladi |
| P2 Jarayonni bir marta koʻrsatish | 3 | Har bosqichda "raqamda bir marta sinab koʻring", mashqlarda bosqichma-bosqich yechim |
| P3 Belgilarni avval soʻz bilan | 3 | Haru va Sia savol-javobida cos·π·r<sup>k</sup>·S<sub>k</sub> ni oʻqish va maʼnosi avval aytiladi, belgi yechimi yigʻiladigan qilingan |
| P4 Kontekst va bogʻlanish | 3 | Har bosqichda "hozirgi oʻrin" qatori, bosqich chegarasi → keyingi bosqich, ikki joyda 30 soniyalik takrorlash |
| P5 Amaliyotga bogʻlash | 2 | Pufakchali diagramma, logarifmik shkala, toʻplangan grafik, ikki oʻqli grafik, hisobot jumlalari (haqiqiy maʼlumot misoli yoʻq) |
| P6 AI natijasini baholash | 3 | AI hukm burchagi (birlik, taxmin, sog‘lom fikr uchta savol), AbaBot "AI natijasiga koʻr-koʻrona ishonuvchi" tomonda |
| P7 Hurmat bilan ohang | 3 | Har bosqichda xavfsizlik signali, taqiqlangan taxallus va soʻzlar 0 ta |
| Jami | **20 / 21** | Yaxshi |

Qahramonlar nomi, sozlamasi va rasmlari mualliflik huquqi egasi Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

---

<a id="ru"></a>

# Geometric series you can draw — the area of spirals inside regular polygons

Соединив середины сторон правильного многоугольника, внутри получаем меньший многоугольник той же формы. Повторяя это без конца и закрашивая угловые куски, получаем одну спираль. Это лабораторный разбор по визуализации данных, который последовательно показывает **геометрическую последовательность → логарифмическую шкалу → геометрический ряд → чтение единиц**. Следует навыку ai-lab-explainer v1.19 («Дневная лаборатория», белый фон) и его версии для непрофессионалов ai-lab-explainer-plain v1.5 (сначала принцип, методика P1–P7). **Ассистент Ха́ру и стажёрка Сия спрашивают и отвечают друг другу**, а помогают доктор, исследователь-дрозофила, АбаБот, стажёрка Моа и зрители X1–X3.

- Сайт: https://adminmrobo.github.io/polygon_series_lab/index.ru.html
- Текст · Ан Сансун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Step | Содержание | Точки визуализации |
|---|---|---|
| ① Середины | Соединив середины сторон, получаем подобную фигуру с площадью r = cos²(π/n) | Пузырьковая диаграмма: по площади, а не по радиусу |
| ② Геометрическая последовательность | Площади 1, r, r², … | На логарифмической шкале — прямая линия |
| ③ Геометрический ряд | Частичные суммы стремятся к 1/(1 − r); число кусков для достижения 99% | Накопительный график + пунктир конечного значения + опорная линия |
| ④ Единицы | S — в единице «первый кусок = 1», а реальная площадь всегда **1/n** фигуры | Два графика вместо двойной оси |
| Уголок суждения ИИ | Проверяем текст отчёта ИИ по единицам, допущениям и здравому смыслу | Расчёт может быть верным, а вывод — ошибочным |
| Поединок | Какой многоугольник закрасит больше всего площади постера? → Победила дрозофила (F), судья — Сия | Чтение подписей осей |
| Упражнение | Вычислить r, S и реальную долю для правильного восьмиугольника + выбрать фразу-интерпретацию (автопроверка) | Написать одну строку отчёта |

## Язык

Этот цикл доступен в оригинале на корейском и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается браузером.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется переводная версия. Если вы зашли по адресу перевода, страница открывается как есть.
- Чтобы открыть сразу на нужном языке, добавьте в адрес, например, `?lang=en`.
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Исходные данные и проверка

- Основа: инфографика matharium «A regular polygon is a geometric series you can draw» (изображение, предоставленное пользователем; исходный адрес и дата публикации не установлены). Исходный рисунок не включён в репозиторий, все фигуры и графики нарисованы заново.
- Четыре примера r и S из исходных данных (треугольник 1/4 и 4/3, квадрат 1/2 и 2, правильный пятиугольник (3 + √5)/8 ≈ 2.89, правильный шестиугольник 3/4 и 4) проверены и верны.
- Две исправленные формулировки: «соединяем вершины» → «соединяем середины сторон» (соединение вершин даёт разные фигуры в зависимости от n, а для пятиугольника отношение площадей ≈ 0.146, хотя фигура подобна), «площадь закрашенной части = 1/(1 − cos²(π/n))» → «размер S при первом куске, равном 1». Вывод «реальная площадь = 1/n фигуры» сделан на этой странице.
- Проверка: `python3 code/check_numbers.py` (фигуры реально делятся на 100 шагов, площади измеряются)

## Папка

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Пересборка: `python3 build/kg_defs.py && node build/build.js`

## Самопроверка методики (v2.0, plain v1.5, глава 9-2)

| Принцип | Оценка | Основание |
|---|---|---|
| P1 Сначала принцип | 3 | На каждом этапе сначала ситуация доктора и «зачем этот метод», а формулы — после |
| P2 Показать процесс | 3 | На каждом этапе «попробуйте на числах», в упражнениях пошаговое решение |
| P3 Знаки сначала словами | 3 | В диалоге Ха́ру и Сии сначала объясняется, как читать cos, π, r<sup>k</sup>, S<sub>k</sub>, формулы свёрнуты |
| P4 Контекст и связь | 3 | В каждом шаге — строка «текущее положение», предел этого шага → следующий шаг, и два места для повторения за 30 секунд |
| P5 Связь с практикой | 2 | Пузырьковая диаграмма, логарифмическая шкала, накопительный график, двойная ось, фразы отчёта (реальных примеров данных нет) |
| P6 Умение судить о результатах ИИ | 3 | Уголок суждения ИИ (три вопроса: единицы, допущения, здравый смысл), АбаБот — тот, кто принимает результаты ИИ на веру |
| P7 Уважительный тон | 3 | Сигналы успокоения на каждом этапе, запрещённых псевдонимов и слов — 0 |
| Итого | **20 / 21** | Хорошо |

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

---

<a id="vi"></a>

# Cấp số nhân có thể vẽ — diện tích đường xoắn trong đa giác đều

Nối trung điểm các cạnh của một đa giác đều sẽ tạo ra một đa giác đều nhỏ đồng dạng bên trong. Lặp lại việc này không ngừng và tô màu các mảnh ở góc, bạn sẽ có một đường xoắn để xem lần lượt **cấp số nhân → thang logarit → chuỗi hình học → cách đọc đơn vị**. Đây là bài giải thích của phòng thí nghiệm trực quan hóa dữ liệu, theo kỹ năng ai-lab-explainer v1.19 ("Phòng thí nghiệm ban ngày", nền trắng) và ai-lab-explainer-plain v1.5 (nguyên lý trước, phương pháp P1~P7 tích hợp). **Trợ lý Haru và thực tập sinh Sia hỏi đáp lẫn nhau** để tiến lên; Tiến sĩ, Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Moa và khán giả X1~X3 cùng hỗ trợ.

- Trang web: https://adminmrobo.github.io/polygon_series_lab/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Bước | Nội dung | Điểm trực quan hóa |
|---|---|---|
| ① Trung điểm | Nối trung điểm các cạnh ta được hình đồng dạng có tỉ lệ diện tích r = cos²(π/n) | Biểu đồ bong bóng: dùng diện tích, không dùng bán kính |
| ② Cấp số nhân | Diện tích 1, r, r², … | Thang logarit cho đường thẳng |
| ③ Chuỗi hình học | Tổng riêng tiến tới 1/(1 − r), số mảnh đạt 99% | Biểu đồ lũy kế + đường chấm giá trị cuối + đường chuẩn |
| ④ Đơn vị | S là đơn vị "mảnh đầu tiên = 1", diện tích thực luôn là **1/n** của hình | Hai biểu đồ thay vì trục kép |
| Góc phán đoán AI | Kiểm tra câu báo cáo do AI viết theo đơn vị, giả định và lẽ thường | Phép tính đúng vẫn có thể cho kết luận sai |
| Đối đầu | Muốn tô được nhiều nhất trên poster, chọn đa giác nào? → Ruồi giấm thắng (F), trọng tài Sia | Đọc tiêu đề trục |
| Bài tập | Tính r·S·phần thực cho bát giác đều + chọn câu giải thích (chấm tự động) | Viết một dòng báo cáo |

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Dữ liệu gốc và kiểm tra

- Nguồn cảm hứng: infographic của matharium 「A regular polygon is a geometric series you can draw」 (hình do người dùng cung cấp, chưa xác nhận địa chỉ và ngày đăng gốc). Hình gốc không được đưa vào kho; mọi hình và biểu đồ đều được vẽ lại mới.
- Bốn ví dụ r·S trong tài liệu gốc (tam giác 1/4·4/3, vuông 1/2·2, ngũ giác (3 + √5)/8·≈2.89, lục giác 3/4·4) đã được kiểm tra và đúng.
- Hai chỗ đã sửa: "nối các đỉnh" → "nối trung điểm các cạnh" (nối đỉnh sẽ cho hình khác nhau tùy n, và dù đồng dạng như ngũ giác thì tỉ lệ diện tích cũng khác khoảng 0.146), và "diện tích tô màu = 1/(1 − cos²(π/n))" → "kích thước S với mảnh đầu tiên bằng 1". Diện tích thực = 1/n của hình là kết luận được rút ra trên trang này.
- Kiểm tra: `python3 code/check_numbers.py` (cắt hình thật thành 100 bước và đo diện tích)

## Thư mục

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Dựng lại: `python3 build/kg_defs.py && node build/build.js`

## Tự chấm phương pháp dạy (v2.0, plain v1.5 mục 9-2)

| Nguyên tắc | Điểm | Căn cứ |
|---|---|---|
| P1 Nguyên lý trước | 3 | Mỗi bước, câu hỏi tình huống của Tiến sĩ và "vì sao dùng cách này" đứng trước công thức |
| P2 Cho thấy quá trình | 3 | Mỗi bước có "thử bằng số", bài tập có lời giải từng bước |
| P3 Ký hiệu nói bằng lời trước | 3 | Trong hội thoại Haru–Sia có cách đọc cos·π·r<sup>k</sup>·S<sub>k</sub> và ý nghĩa nói trước, phần ký hiệu được thu gọn |
| P4 Bối cảnh và liên kết | 3 | Mỗi bước có dòng "vị trí hiện tại", giới hạn của bước sang bước sau, và ôn tập 30 giây ở hai chỗ |
| P5 Liên hệ thực địa | 2 | Biểu đồ bong bóng, thang logarit, biểu đồ lũy kế, trục kép, câu báo cáo (không có ví dụ dữ liệu thật) |
| P6 Đánh giá kết quả AI | 3 | Góc phán đoán AI (ba câu hỏi về đơn vị, giả định, lẽ thường); AbaBot đại diện cho việc "tin tuyệt đối kết quả AI" |
| P7 Giọng điệu tôn trọng | 3 | Có tín hiệu trấn an ở mỗi bước, 0 biệt danh và từ cấm |
| Tổng | **20 / 21** | Đạt |

Tên nhân vật, thiết lập và hình ảnh thuộc quyền của tác giả Ahn Sangsun; không được sử dụng khi chưa có sự cho phép.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Cấp số nhân có thể vẽ — diện tích đường xoắn trong đa giác đều

Nối trung điểm các cạnh của một đa giác đều sẽ tạo ra một đa giác đều nhỏ đồng dạng bên trong. Lặp lại việc này không ngừng và tô màu các mảnh ở góc, bạn sẽ có một đường xoắn để xem lần lượt **cấp số nhân → thang logarit → chuỗi hình học → cách đọc đơn vị**. Đây là bài giải thích của phòng thí nghiệm trực quan hóa dữ liệu, theo kỹ năng ai-lab-explainer v1.19 ("Phòng thí nghiệm ban ngày", nền trắng) và ai-lab-explainer-plain v1.5 (nguyên lý trước, phương pháp P1~P7 tích hợp). **Trợ lý Haru và thực tập sinh Sia hỏi đáp lẫn nhau** để tiến lên; Tiến sĩ, Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Moa và khán giả X1~X3 cùng hỗ trợ.

- Trang web: https://adminmrobo.github.io/polygon_series_lab/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Bước | Nội dung | Điểm trực quan hóa |
|---|---|---|
| ① Trung điểm | Nối trung điểm các cạnh ta được hình đồng dạng có tỉ lệ diện tích r = cos²(π/n) | Biểu đồ bong bóng: dùng diện tích, không dùng bán kính |
| ② Cấp số nhân | Diện tích 1, r, r², … | Thang logarit cho đường thẳng |
| ③ Chuỗi hình học | Tổng riêng tiến tới 1/(1 − r), số mảnh đạt 99% | Biểu đồ lũy kế + đường chấm giá trị cuối + đường chuẩn |
| ④ Đơn vị | S là đơn vị "mảnh đầu tiên = 1", diện tích thực luôn là **1/n** của hình | Hai biểu đồ thay vì trục kép |
| Góc phán đoán AI | Kiểm tra câu báo cáo do AI viết theo đơn vị, giả định và lẽ thường | Phép tính đúng vẫn có thể cho kết luận sai |
| Đối đầu | Muốn tô được nhiều nhất trên poster, chọn đa giác nào? → Ruồi giấm thắng (F), trọng tài Sia | Đọc tiêu đề trục |
| Bài tập | Tính r·S·phần thực cho bát giác đều + chọn câu giải thích (chấm tự động) | Viết một dòng báo cáo |

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Dữ liệu gốc và kiểm tra

- Nguồn cảm hứng: infographic của matharium 「A regular polygon is a geometric series you can draw」 (hình do người dùng cung cấp, chưa xác nhận địa chỉ và ngày đăng gốc). Hình gốc không được đưa vào kho; mọi hình và biểu đồ đều được vẽ lại mới.
- Bốn ví dụ r·S trong tài liệu gốc (tam giác 1/4·4/3, vuông 1/2·2, ngũ giác (3 + √5)/8·≈2.89, lục giác 3/4·4) đã được kiểm tra và đúng.
- Hai chỗ đã sửa: "nối các đỉnh" → "nối trung điểm các cạnh" (nối đỉnh sẽ cho hình khác nhau tùy n, và dù đồng dạng như ngũ giác thì tỉ lệ diện tích cũng khác khoảng 0.146), và "diện tích tô màu = 1/(1 − cos²(π/n))" → "kích thước S với mảnh đầu tiên bằng 1". Diện tích thực = 1/n của hình là kết luận được rút ra trên trang này.
- Kiểm tra: `python3 code/check_numbers.py` (cắt hình thật thành 100 bước và đo diện tích)

## Thư mục

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Dựng lại: `python3 build/kg_defs.py && node build/build.js`

## Tự chấm phương pháp dạy (v2.0, plain v1.5 mục 9-2)

| Nguyên tắc | Điểm | Căn cứ |
|---|---|---|
| P1 Nguyên lý trước | 3 | Mỗi bước, câu hỏi tình huống của Tiến sĩ và "vì sao dùng cách này" đứng trước công thức |
| P2 Cho thấy quá trình | 3 | Mỗi bước có "thử bằng số", bài tập có lời giải từng bước |
| P3 Ký hiệu nói bằng lời trước | 3 | Trong hội thoại Haru–Sia có cách đọc cos·π·r<sup>k</sup>·S<sub>k</sub> và ý nghĩa nói trước, phần ký hiệu được thu gọn |
| P4 Bối cảnh và liên kết | 3 | Mỗi bước có dòng "vị trí hiện tại", giới hạn của bước sang bước sau, và ôn tập 30 giây ở hai chỗ |
| P5 Liên hệ thực địa | 2 | Biểu đồ bong bóng, thang logarit, biểu đồ lũy kế, trục kép, câu báo cáo (không có ví dụ dữ liệu thật) |
| P6 Đánh giá kết quả AI | 3 | Góc phán đoán AI (ba câu hỏi về đơn vị, giả định, lẽ thường); AbaBot đại diện cho việc "tin tuyệt đối kết quả AI" |
| P7 Giọng điệu tôn trọng | 3 | Có tín hiệu trấn an ở mỗi bước, 0 biệt danh và từ cấm |
| Tổng | **20 / 21** | Đạt |

Tên nhân vật, thiết lập và hình ảnh thuộc quyền của tác giả Ahn Sangsun; không được sử dụng khi chưa có sự cho phép.

---

<a id="en"></a>

# Drawable geometric series — the area of a spiral inside a regular polygon

Join the midpoints of the sides of a regular polygon and a smaller polygon of the same shape appears inside. Repeating this endlessly and shading the corner pieces gives a single spiral. This data-visualization lab explainer walks through **geometric sequence → logarithmic scale → geometric series → reading the units**, in order. It follows the lab skill ai-lab-explainer v1.19 ("Daytime Lab", white background) and the plain-language version ai-lab-explainer-plain v1.5 (principle-first teaching method P1–P7 built in). **The assistant Haru and intern Sia ask and answer each other** as the story moves on, with the Doctor, the Fruit Fly Researcher, AbaBot, intern Moa, and audience members X1–X3 helping along.

- Site: https://adminmrobo.github.io/polygon_series_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Steps | Content | Visualization points |
|---|---|---|
| ① Midpoints | Joining the midpoints gives a similar shape with area ratio r = cos²(π/n) | Bubble chart: by area, not by radius |
| ② Geometric sequence | Areas 1, r, r², … | On a log scale, a straight line |
| ③ Geometric series | Partial sums level off at 1/(1 − r); pieces needed to reach 99% | Cumulative graph + dotted line at the limit + reference line |
| ④ Units | S is in units where "the first piece = 1"; the real area is always **1/n** of the shape | Two charts instead of a dual axis |
| AI judgment corner | Check AI-written report sentences for units, assumptions, and common sense | The arithmetic can be right while the conclusion is wrong |
| Showdown | Which polygon covers the poster the most? → Fruit Fly wins (F), judge Sia | Reading axis labels |
| Practice | Compute r, S, and the real share for a regular octagon, then pick the right interpretation sentence (auto-graded) | Write one line for a report |

## Language

This series is available in the Korean original and six translations.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: on your first visit to the Korean page, if your browser language is supported, you are moved to that language version. If you open a translation URL, it opens as is.
- Add `?lang=en` (or similar) to the end of the address to open directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Source material and checks

- Based on the matharium infographic "A regular polygon is a geometric series you can draw" (image supplied by the user; original post URL and date not confirmed). The original image is not included in the repository; the shapes and charts were all redrawn from scratch.
- The four r and S examples in the source (triangle 1/4 and 4/3, square 1/2 and 2, regular pentagon (3 + √5)/8 ≈ 2.89, regular hexagon 3/4 and 4) check out correctly.
- Two corrections: "connect the vertices" → "connect the midpoints of the sides" (joining vertices produces different shapes depending on n, and even for a regular pentagon, which is similar, the area ratio comes out to about 0.146 instead), and "shaded area = 1/(1 − cos²(π/n))" → "size S with the first piece set to 1". The conclusion that the real area = 1/n of the shape is a conclusion drawn on this page.
- Check: `python3 code/check_numbers.py` (actually splits the shape into 100 steps and measures the area)

## Folder

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Rebuild: `python3 build/kg_defs.py && node build/build.js`

## Self-assessment of teaching method (v2.0, plain v1.5 chapter 9-2)

| Principle | Score | Basis |
|---|---|---|
| P1 Principle first | 3 | At each step, the Doctor's situational question and "why this method?" come before the formulas |
| P2 Show the process once | 3 | At each step, "try it once with numbers"; the practice problems include step-by-step solutions |
| P3 Say symbols in words first | 3 | In the Haru–Sia Q&A, the reading and meaning of cos, π, r<sup>k</sup>, and S<sub>k</sub> are stated first; symbol-level workings are collapsed |
| P4 Context and connections | 3 | Each step has a "where we are now" line, the limit of this step → next step, and 30-second review in two places |
| P5 Connection to the field | 2 | Bubble charts, logarithmic scales, cumulative graphs, dual axes, and report sentences (no real-data case studies included) |
| P6 Judging AI output | 3 | The AI judgment corner (three questions: units, assumptions, common sense); AbaBot is framed as the one who takes AI results at face value |
| P7 Respectful tone | 3 | Reassurance cues at each step; zero banned nicknames and banned words |
| Total | **20 / 21** | Good |

The character names, settings, and illustrations belong to the copyright holder Ahn Sangsun and may not be used without permission.

---

<a id="zh"></a>

# 可以画出的等比级数 — 正多边形中螺旋的面积

连接正多边形各边的中点，内部就会出现一个相似的小正多边形。把这个过程不断重复，并给边缘的碎片上色，就得到一条螺旋。本数据可视化实验室讲解依次看 **等比数列 → 对数刻度 → 等比级数 → 单位解读**。遵循研究室技能 ai-lab-explainer v1.19（“白天的研究室”，白底）与非专业版 ai-lab-explainer-plain v1.5（内置先讲原理的教学法 P1–P7）。**助手哈鲁与实习生西娅一边互相提问一边推进**，博士、果蝇研究员、算盘宝、实习生茉雅以及旁听席 X1–X3 从旁协助。

- 网站：https://adminmrobo.github.io/polygon_series_lab/index.zh.html
- 作者：安尚善（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 步 | 内容 | 可视化要点 |
|---|---|---|
| ① 中点 | 连接各边中点，得到面积比为 r = cos²(π/n) 的相似形 | 气泡图：按面积而非半径 |
| ② 等比数列 | 面积 1, r, r², … | 对数刻度下为一条直线 |
| ③ 等比级数 | 部分和趋于 1/(1 − r)，以及达到 99% 所需的碎片数 | 累积图 + 终值虚线 + 参考线 |
| ④ 单位 | S 是以“第一块碎片 = 1”为单位，实际面积始终是图形的 **1/n** | 用两张图代替双轴图 |
| AI 判断角 | 用单位、假设和常识检查 AI 写的报告语句 | 计算正确，结论也可能错误 |
| 对决 | 要把海报涂得最多，应选几边形？→ 果蝇胜 (F)，裁判西娅 | 读懂坐标轴标题 |
| 练习 | 用正八边形计算 r、S 与实际份额，并选出解释语句（自动评分） | 写一句报告 |

## 语言

本系列提供韩语原版及 6 种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为支持的语言，会跳转到对应语言版本。若直接打开译本地址，则保持原样。
- 在地址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 原始资料与验算

- 素材来源：matharium 信息图「A regular polygon is a geometric series you can draw」（用户提供的图片，原帖地址与发布日期未确认）。原图未收入仓库，图形与图表均为重新绘制。
- 原资料中的四个 r·S 示例（三角形 1/4·4/3，正方形 1/2·2，正五边形 (3 + √5)/8·≈2.89，正六边形 3/4·4）已验算无误。
- 修改两处：“连接顶点” → “连接各边中点”（若连接顶点，所得图形会随 n 变化；即使是正五边形，面积比也会变为约 0.146，不再相似），“着色面积 = 1/(1 − cos²(π/n))” → “以第一块碎片为 1 的大小 S”。实际面积 = 图形的 1/n 是本页推导出的结论。
- 验算：`python3 code/check_numbers.py`（将图形实际切分 100 步并测量面积）

## 文件夹

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

重新生成：`python3 build/kg_defs.py && node build/build.js`

## 教学法自评（v2.0，plain v1.5 第 9-2 章）

| 原则 | 得分 | 依据 |
|---|---|---|
| P1 先讲原理 | 3 | 每一步都先呈现博士的情境提问与“为什么用这种方法”，再给公式 |
| P2 展示过程 | 3 | 每一步都有“用数字试算一次”，练习题附分步解答 |
| P3 先用语言讲符号 | 3 | 哈鲁与西娅的问答中先说明如何读 cos、π、r<sup>k</sup>、S<sub>k</sub> 及其含义，符号推导折叠收起 |
| P4 联系语境 | 3 | 每一步都有“当前位置”提示、本步局限 → 下一步的衔接，以及两处 30 秒复习 |
| P5 联系实际 | 2 | 气泡图、对数刻度、累积图、双轴图、报告语句（无真实数据案例） |
| P6 AI 结果判断力 | 3 | AI 判断角（单位、假设、常识三问），把算盘宝塑造成“照单全收 AI 结果”的角色 |
| P7 尊重的语气 | 3 | 每一步都有安心提示，禁用别称与禁用词为 0 处 |
| 合计 | **20 / 21** | 良好 |

角色名称、设定与插画未经版权所有者安相善许可，不得使用。

---

<a id="ja"></a>

# 描ける等比級数 — 正多角形の中の螺旋の面積

正多角形の各辺の中点を結ぶと、内側に同じ形の小さな正多角形ができます。これを無限に繰り返し、角の欠片を塗った螺旋ひとつで**等比数列 → 対数目盛 → 等比級数 → 単位の読み方**を順に見るデータ可視化研究室の解説です。研究室スキル ai-lab-explainer v1.19（「昼の研究室」、白背景）と非専門家向け ai-lab-explainer-plain v1.5（原理先行の教授法 P1〜P7 内蔵）に従っています。**助手のハルとインターンのシアが互いに問い答えながら**進み、博士・ショウジョウバエ研究員・アバボット・インターンのモア・傍聴席 X1〜X3が手助けします。

- サイト: https://adminmrobo.github.io/polygon_series_lab/index.ja.html
- 執筆 · Ahn Sangsun（株式会社M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 段階 | 内容 | 可視化のポイント |
|---|---|---|
| ① 中点 | 辺の中点を結ぶと、面積が r = cos²(π/n) 倍の相似形になる | バブルチャート：半径ではなく面積で |
| ② 等比数列 | 面積 1, r, r², … | 対数目盛なら直線になる |
| ③ 等比級数 | 部分和が 1/(1 − r) に止まる、99%到達の欠片数 | 累積グラフ + 最終値の点線 + 基準線 |
| ④ 単位 | Sは「最初の欠片 = 1」の単位、実際の面積は常に図形の**1/n** | 二軸ではなく二つのチャートで |
| AIの判断コーナー | AIが書いた報告文を単位・仮定・常識で点検 | 計算が合っても結論は誤りうる |
| 対決 | ポスターを最も多く塗るには何角形？ → ショウジョウバエの勝ち (F)、審判はシア | 軸タイトルの読み方 |
| 演習 | 正八角形で r・S・実際の割合を計算し、解釈の文を選ぶ（自動採点） | 報告の一文を書く |

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて訪れた場合、ブラウザの言語が対応言語ならその言語版に移動します。翻訳版のアドレスで開けばそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 原資料と検算

- 素材：matharium のインフォグラフィック「A regular polygon is a geometric series you can draw」（ユーザー提供の画像、元投稿のアドレス・投稿日は未確認）。元の図は保存庫に入れておらず、図形とチャートはすべて新しく描き直しました。
- 原資料の r・S の例四つ（三角形 1/4・4/3、正方形 1/2・2、正五角形 (3 + √5)/8・≈2.89、正六角形 3/4・4）は検算して正しいことを確認しました。
- 直した点は二つ：「頂点を結ぶ」→「辺の中点を結ぶ」（頂点同士を結ぶと、nによって別の図形になったり、正五角形のように相似であっても面積比が約0.146と変わったりする）、「塗った面積 = 1/(1 − cos²(π/n))」→「最初の欠片を1とした大きさS」。実際の面積 = 図形の1/n は、このページで導いた結論です。
- 検算：`python3 code/check_numbers.py`（図形を実際に100段階に分けて面積を測る）

## フォルダ

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

作り直し：`python3 build/kg_defs.py && node build/build.js`

## 教授法の自己採点（v2.0、plain v1.5 9-2章）

| 原則 | 点数 | 根拠 |
|---|---|---|
| P1 原理先行 | 3 | 各段階で博士の状況の問いと「なぜこの方法を使うか」が数式より先 |
| P2 過程を一度見せる | 3 | 各段階で「数字で一度やってみる」、演習問題に段階ごとの解答 |
| 記号は言葉で先に | 3 | ハル・シアの問答で cos・π・r<sup>k</sup>・S<sub>k</sub> の読み方と意味を先に述べ、記号の解説は折りたたむ |
| P4 文脈とのつながり | 3 | 各段階に「今の位置」の行、その段階の限界 → 次の段階、30秒の復習が二か所 |
| P5 現場とのつながり | 2 | バブルチャート・対数目盛・累積グラフ・二軸・報告文（実データの事例はなし） |
| P6 AIの結果を判断する力 | 3 | AIの判断コーナー（単位・仮定・常識の三つの問い）、アバボットを「AIの結果をそのまま信じる側」に |
| P7 尊重する語り口 | 3 | 安心のシグナルを各段階に、禁止の別名・禁止語は0件 |
| 合計 | **20 / 21** | 良好 |

キャラクターの名前・設定・絵は著作権者 Ahn Sangsun の許諾なしに使用できません。

---

<a id="uz"></a>

# Chizsa boʻladigan geometrik qator — muntazam koʻpburchak ichidagi spiral yuzasi

Koʻpburchakning har bir tomoni oʻrtasini tutashtirsak, ichida oʻsha shaklda kichikroq koʻpburchak hosil boʻladi. Buni cheksiz takrorlab, burchak boʻlaklarini boʻyagan spiral bilan **geometrik ketma-ketlik → logarifmik shkala → geometrik qator → birlikni oʻqish** tartibida koʻrib chiqamiz. Bu maʼlumot vizualizatsiyasi laboratoriyasining izohidir. Laboratoriya skili ai-lab-explainer v1.19 ("Kun laboratoriyasi", oq fon) va oddiy-odamlar uchun ai-lab-explainer-plain v1.5 (avval tamoyil, oʻqitish usuli P1~P7 ichida) asosida. **Yordamchi Haru va stajyor Sia bir-biriga savol berib javob topadi**; doktor, meva pashshasi tadqiqotchisi, AbaBot, stajyor Moa va tomoshabinlar X1~X3 yordam beradi.

- Sayt: https://adminmrobo.github.io/polygon_series_lab/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Qadam | Mazmun | Vizualizatsiya nuqtalari |
|---|---|---|
| ① Oʻrta nuqtalar | Tomon oʻrtalarini tutashtirsak, yuzasi r = cos²(π/n) marta boʻlgan oʻxshash shakl hosil boʻladi | Pufakchali diagramma: radius emas, yuza boʻyicha |
| ② Geometrik ketma-ketlik | Yuzalar 1, r, r², … | Logarifmik shkalada toʻgʻri chiziq boʻladi |
| ③ Geometrik qator | Qisman yigʻindi 1/(1 − r) ga yaqinlashadi, 99% ga yetadigan boʻlaklar soni | Toʻplangan grafik + oxirgi qiymat nuqtali chizigʻi + chegara chizigʻi |
| ④ Birlik | S — "birinchi boʻlak = 1" birligi, haqiqiy yuza esa har doim shaklning **1/n** qismi | Ikki oʻqli grafik oʻrniga ikkita diagramma |
| AI hukm burchagi | AI yozgan hisobotni birlik, taxmin va sog‘lom fikr bo‘yicha tekshiring | Hisob toʻgʻri boʻlsa ham xulosa notoʻgʻri boʻlishi mumkin |
| Bellashuv | Plakatni eng koʻp boʻyash uchun nechta burchakli? → Pashsha gʻolib (F), hakam Sia | Oʻq sarlavhasini oʻqish |
| Mashq | Muntazam sakkizburchak bilan r·S·haqiqiy ulush hisoblash + izohni tanlash (avtomatik baholash) | Hisobotning bir qatorini yozish |

## Til

Bu seriyani koreys tilidagi asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash katagidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili bilan kirsangiz, u oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Manba maʼlumotlari va tekshiruv

- Asos: matharium infografikasi «A regular polygon is a geometric series you can draw» (foydalanuvchi taqdim etgan rasm, asl post manzili va sanasi aniqlanmagan). Asl rasm repozitoriyaga kiritilmagan, shakl va diagrammalar yangidan chizilgan.
- Manba misollarining r va S qiymatlari toʻrttasi (uchburchak 1/4·4/3, kvadrat 1/2·2, muntazam beshburchak (3 + √5)/8·≈2.89, muntazam oltiburchak 3/4·4) tekshirildi va toʻgʻri.
- Ikki joy tuzatildi: "uchlarini tutashtiring" → "tomonlarining oʻrtasini tutashtiring" (uchlarini tutashtirsak, n ga qarab boshqa shakl chiqadi yoki beshburchakda yuza nisbati ≈0.146 boʻladi), "boyalgan yuza = 1/(1 − cos²(π/n))" → "birinchi boʻlakni 1 deb olingan S". Haqiqiy yuza = shaklning 1/n qismi — bu sahifada chiqarilgan xulosa.
- Tekshirish: `python3 code/check_numbers.py` (shakl haqiqatda 100 bosqichda boʻlinib yuzasi oʻlchanadi)

## Papka

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Qayta yaratish: `python3 build/kg_defs.py && node build/build.js`

## Oʻqitish usulini oʻz-oʻzini baholash (v2.0, plain v1.5 9-2-bob)

| Tamoyil | Ball | Asos |
|---|---|---|
| P1 Avval tamoyil | 3 | Har bosqichda doktorning vaziyat savoli va "nega bu usul" formuladan oldin keladi |
| P2 Jarayonni bir marta koʻrsatish | 3 | Har bosqichda "raqamda bir marta sinab koʻring", mashqlarda bosqichma-bosqich yechim |
| P3 Belgilarni avval soʻz bilan | 3 | Haru va Sia savol-javobida cos·π·r<sup>k</sup>·S<sub>k</sub> ni oʻqish va maʼnosi avval aytiladi, belgi yechimi yigʻiladigan qilingan |
| P4 Kontekst va bogʻlanish | 3 | Har bosqichda "hozirgi oʻrin" qatori, bosqich chegarasi → keyingi bosqich, ikki joyda 30 soniyalik takrorlash |
| P5 Amaliyotga bogʻlash | 2 | Pufakchali diagramma, logarifmik shkala, toʻplangan grafik, ikki oʻqli grafik, hisobot jumlalari (haqiqiy maʼlumot misoli yoʻq) |
| P6 AI natijasini baholash | 3 | AI hukm burchagi (birlik, taxmin, sog‘lom fikr uchta savol), AbaBot "AI natijasiga koʻr-koʻrona ishonuvchi" tomonda |
| P7 Hurmat bilan ohang | 3 | Har bosqichda xavfsizlik signali, taqiqlangan taxallus va soʻzlar 0 ta |
| Jami | **20 / 21** | Yaxshi |

Qahramonlar nomi, sozlamasi va rasmlari mualliflik huquqi egasi Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

---

<a id="ru"></a>

# Geometric series you can draw — the area of spirals inside regular polygons

Соединив середины сторон правильного многоугольника, внутри получаем меньший многоугольник той же формы. Повторяя это без конца и закрашивая угловые куски, получаем одну спираль. Это лабораторный разбор по визуализации данных, который последовательно показывает **геометрическую последовательность → логарифмическую шкалу → геометрический ряд → чтение единиц**. Следует навыку ai-lab-explainer v1.19 («Дневная лаборатория», белый фон) и его версии для непрофессионалов ai-lab-explainer-plain v1.5 (сначала принцип, методика P1–P7). **Ассистент Ха́ру и стажёрка Сия спрашивают и отвечают друг другу**, а помогают доктор, исследователь-дрозофила, АбаБот, стажёрка Моа и зрители X1–X3.

- Сайт: https://adminmrobo.github.io/polygon_series_lab/index.ru.html
- Текст · Ан Сансун (генеральный директор M-Robo) · [Об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Step | Содержание | Точки визуализации |
|---|---|---|
| ① Середины | Соединив середины сторон, получаем подобную фигуру с площадью r = cos²(π/n) | Пузырьковая диаграмма: по площади, а не по радиусу |
| ② Геометрическая последовательность | Площади 1, r, r², … | На логарифмической шкале — прямая линия |
| ③ Геометрический ряд | Частичные суммы стремятся к 1/(1 − r); число кусков для достижения 99% | Накопительный график + пунктир конечного значения + опорная линия |
| ④ Единицы | S — в единице «первый кусок = 1», а реальная площадь всегда **1/n** фигуры | Два графика вместо двойной оси |
| Уголок суждения ИИ | Проверяем текст отчёта ИИ по единицам, допущениям и здравому смыслу | Расчёт может быть верным, а вывод — ошибочным |
| Поединок | Какой многоугольник закрасит больше всего площади постера? → Победила дрозофила (F), судья — Сия | Чтение подписей осей |
| Упражнение | Вычислить r, S и реальную долю для правильного восьмиугольника + выбрать фразу-интерпретацию (автопроверка) | Написать одну строку отчёта |

## Язык

Этот цикл доступен в оригинале на корейском и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается браузером.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется переводная версия. Если вы зашли по адресу перевода, страница открывается как есть.
- Чтобы открыть сразу на нужном языке, добавьте в адрес, например, `?lang=en`.
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Исходные данные и проверка

- Основа: инфографика matharium «A regular polygon is a geometric series you can draw» (изображение, предоставленное пользователем; исходный адрес и дата публикации не установлены). Исходный рисунок не включён в репозиторий, все фигуры и графики нарисованы заново.
- Четыре примера r и S из исходных данных (треугольник 1/4 и 4/3, квадрат 1/2 и 2, правильный пятиугольник (3 + √5)/8 ≈ 2.89, правильный шестиугольник 3/4 и 4) проверены и верны.
- Две исправленные формулировки: «соединяем вершины» → «соединяем середины сторон» (соединение вершин даёт разные фигуры в зависимости от n, а для пятиугольника отношение площадей ≈ 0.146, хотя фигура подобна), «площадь закрашенной части = 1/(1 − cos²(π/n))» → «размер S при первом куске, равном 1». Вывод «реальная площадь = 1/n фигуры» сделан на этой странице.
- Проверка: `python3 code/check_numbers.py` (фигуры реально делятся на 100 шагов, площади измеряются)

## Папка

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Пересборка: `python3 build/kg_defs.py && node build/build.js`

## Самопроверка методики (v2.0, plain v1.5, глава 9-2)

| Принцип | Оценка | Основание |
|---|---|---|
| P1 Сначала принцип | 3 | На каждом этапе сначала ситуация доктора и «зачем этот метод», а формулы — после |
| P2 Показать процесс | 3 | На каждом этапе «попробуйте на числах», в упражнениях пошаговое решение |
| P3 Знаки сначала словами | 3 | В диалоге Ха́ру и Сии сначала объясняется, как читать cos, π, r<sup>k</sup>, S<sub>k</sub>, формулы свёрнуты |
| P4 Контекст и связь | 3 | В каждом шаге — строка «текущее положение», предел этого шага → следующий шаг, и два места для повторения за 30 секунд |
| P5 Связь с практикой | 2 | Пузырьковая диаграмма, логарифмическая шкала, накопительный график, двойная ось, фразы отчёта (реальных примеров данных нет) |
| P6 Умение судить о результатах ИИ | 3 | Уголок суждения ИИ (три вопроса: единицы, допущения, здравый смысл), АбаБот — тот, кто принимает результаты ИИ на веру |
| P7 Уважительный тон | 3 | Сигналы успокоения на каждом этапе, запрещённых псевдонимов и слов — 0 |
| Итого | **20 / 21** | Хорошо |

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

---

<a id="vi"></a>

# Cấp số nhân có thể vẽ — diện tích đường xoắn trong đa giác đều

Nối trung điểm các cạnh của một đa giác đều sẽ tạo ra một đa giác đều nhỏ đồng dạng bên trong. Lặp lại việc này không ngừng và tô màu các mảnh ở góc, bạn sẽ có một đường xoắn để xem lần lượt **cấp số nhân → thang logarit → chuỗi hình học → cách đọc đơn vị**. Đây là bài giải thích của phòng thí nghiệm trực quan hóa dữ liệu, theo kỹ năng ai-lab-explainer v1.19 ("Phòng thí nghiệm ban ngày", nền trắng) và ai-lab-explainer-plain v1.5 (nguyên lý trước, phương pháp P1~P7 tích hợp). **Trợ lý Haru và thực tập sinh Sia hỏi đáp lẫn nhau** để tiến lên; Tiến sĩ, Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh Moa và khán giả X1~X3 cùng hỗ trợ.

- Trang web: https://adminmrobo.github.io/polygon_series_lab/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Bước | Nội dung | Điểm trực quan hóa |
|---|---|---|
| ① Trung điểm | Nối trung điểm các cạnh ta được hình đồng dạng có tỉ lệ diện tích r = cos²(π/n) | Biểu đồ bong bóng: dùng diện tích, không dùng bán kính |
| ② Cấp số nhân | Diện tích 1, r, r², … | Thang logarit cho đường thẳng |
| ③ Chuỗi hình học | Tổng riêng tiến tới 1/(1 − r), số mảnh đạt 99% | Biểu đồ lũy kế + đường chấm giá trị cuối + đường chuẩn |
| ④ Đơn vị | S là đơn vị "mảnh đầu tiên = 1", diện tích thực luôn là **1/n** của hình | Hai biểu đồ thay vì trục kép |
| Góc phán đoán AI | Kiểm tra câu báo cáo do AI viết theo đơn vị, giả định và lẽ thường | Phép tính đúng vẫn có thể cho kết luận sai |
| Đối đầu | Muốn tô được nhiều nhất trên poster, chọn đa giác nào? → Ruồi giấm thắng (F), trọng tài Sia | Đọc tiêu đề trục |
| Bài tập | Tính r·S·phần thực cho bát giác đều + chọn câu giải thích (chấm tự động) | Viết một dòng báo cáo |

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/polygon_series_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Dữ liệu gốc và kiểm tra

- Nguồn cảm hứng: infographic của matharium 「A regular polygon is a geometric series you can draw」 (hình do người dùng cung cấp, chưa xác nhận địa chỉ và ngày đăng gốc). Hình gốc không được đưa vào kho; mọi hình và biểu đồ đều được vẽ lại mới.
- Bốn ví dụ r·S trong tài liệu gốc (tam giác 1/4·4/3, vuông 1/2·2, ngũ giác (3 + √5)/8·≈2.89, lục giác 3/4·4) đã được kiểm tra và đúng.
- Hai chỗ đã sửa: "nối các đỉnh" → "nối trung điểm các cạnh" (nối đỉnh sẽ cho hình khác nhau tùy n, và dù đồng dạng như ngũ giác thì tỉ lệ diện tích cũng khác khoảng 0.146), và "diện tích tô màu = 1/(1 − cos²(π/n))" → "kích thước S với mảnh đầu tiên bằng 1". Diện tích thực = 1/n của hình là kết luận được rút ra trên trang này.
- Kiểm tra: `python3 code/check_numbers.py` (cắt hình thật thành 100 bước và đo diện tích)

## Thư mục

```
.
├─ index.html                 완성 페이지 (build/에서 만듦, 외부 요청은 글꼴 하나)
├─ build/
│  ├─ p0.src.html             페이지 원본
│  ├─ common.css · common.js  공용 디자인·모듈 (optimization_3d_map과 같은 판)
│  ├─ kgx.js · backbone*.json 지식 색인·꾸러미 모듈(스킬 저장소 최신판)과 분야 뼈대(인공지능·수학·데이터)
│  ├─ sprites96.js            캐릭터 팩에서 고른 표정 그림
│  ├─ kg_defs.py              지식 그래프·참고문헌·페이지 서지 → kg_0 / refs_0 / meta_0.json
│  └─ build.js                조립: node build/build.js
├─ code/check_numbers.py      수치 검산
├─ img/                                  표지·장면 2장·공유 미리보기·썸네일 (WebP, 픽셀아트)
├─ COVER_PROMPTS_polygon_series_lab.md   표지·장면 Genspark 지시문 3장 (고해상도 16비트 픽셀아트, 2026-11-27 받아 반영)
├─ IMG_spec_polygon_series_lab.md        이미지 제작 명세서
└─ cover_manifest.json                   표지 현황판 연결
```

Dựng lại: `python3 build/kg_defs.py && node build/build.js`

## Tự chấm phương pháp dạy (v2.0, plain v1.5 mục 9-2)

| Nguyên tắc | Điểm | Căn cứ |
|---|---|---|
| P1 Nguyên lý trước | 3 | Mỗi bước, câu hỏi tình huống của Tiến sĩ và "vì sao dùng cách này" đứng trước công thức |
| P2 Cho thấy quá trình | 3 | Mỗi bước có "thử bằng số", bài tập có lời giải từng bước |
| P3 Ký hiệu nói bằng lời trước | 3 | Trong hội thoại Haru–Sia có cách đọc cos·π·r<sup>k</sup>·S<sub>k</sub> và ý nghĩa nói trước, phần ký hiệu được thu gọn |
| P4 Bối cảnh và liên kết | 3 | Mỗi bước có dòng "vị trí hiện tại", giới hạn của bước sang bước sau, và ôn tập 30 giây ở hai chỗ |
| P5 Liên hệ thực địa | 2 | Biểu đồ bong bóng, thang logarit, biểu đồ lũy kế, trục kép, câu báo cáo (không có ví dụ dữ liệu thật) |
| P6 Đánh giá kết quả AI | 3 | Góc phán đoán AI (ba câu hỏi về đơn vị, giả định, lẽ thường); AbaBot đại diện cho việc "tin tuyệt đối kết quả AI" |
| P7 Giọng điệu tôn trọng | 3 | Có tín hiệu trấn an ở mỗi bước, 0 biệt danh và từ cấm |
| Tổng | **20 / 21** | Đạt |

Tên nhân vật, thiết lập và hình ảnh thuộc quyền của tác giả Ahn Sangsun; không được sử dụng khi chưa có sự cho phép.
