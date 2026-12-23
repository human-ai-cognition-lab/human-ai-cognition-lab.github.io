# webpages/ — 인간·AI 인지 연구팀 사이트 관리 문서

> 🔴 이 폴더가 그대로 `human-ai-cognition-lab.github.io`에 배포된다. 사람이 보는 실제 사이트다.
> 이 파일 자체는 페이지가 아니라 **유지보수 기록**이다 — 다음에 수정할 사람(AI든 사람이든)이 "이 페이지가 왜 이렇게 생겼는지" 알 수 있게 하는 용도.

## 원칙

- **DB 문서(chairside-doc)가 정본, 여기는 배포용 사본이다.** 내용을 바꾸려면 원칙적으로 정본을 먼저 고치고, 그 내용을 이 폴더의 해당 HTML에 옮겨 적는다.
- 🔴 **연구 문서(로드맵·리포트 등)는 `blogs/` 폴더 안에 둔다.** `index.html`만 루트에 남긴다 — 문서가 계속 늘어날 걸 대비해 처음부터 분리해뒀다(2026-12-02, Grayson 지시). 새 문서를 올릴 때도 `blogs/새문서.html`로 만든다.
- 🔴 **`blogs/` 안의 모든 글은 `blogs/blog.css` 하나를 공유한다.** 변수·기본 타이포(`body`·`h1`·`p`·`table`·`blockquote`·`footer`·`.eyebrow`·`.back-nav`)는 거기 있다 — 새 글의 `<head>`에 `<link rel="stylesheet" href="blog.css">`만 넣고, **그 글만의 고유한 다이어그램·카드 스타일만** `<style>`에 적는다. 공통 스타일을 다시 베껴 적지 않는다(두 군데 있으면 한쪽이 낡는다).
- 배포는 `./scripts/deploy-research-site.sh "커밋 메시지"` 하나로 한다 — `files/webpages/` 전체를 `human-ai-cognition-lab.github.io` 저장소로 push한다.
- 페이지 간 링크는 **상대경로**(`blogs/roadmap.html` 등)로 쓴다. `chairside-doc://` 주소는 이 사이트 방문자에게는 열리지 않는다.
- 아직 웹에 안 올라간 문서를 참조해야 할 때는 `<a>` 대신 `<div class="doc-card pending">` + "준비 중" 표시로 둔다(클릭 안 되는 상태를 솔직하게 보여준다). 실제로 올리게 되면 `<a href="파일명.html">`로 바꾼다.
- 🔴 **`blogs/index.json`이 목록 메타데이터(제목·설명·날짜·상태·축·정본 링크)의 정본이다.** `index.html`의 "연구 활동"·"활동 사항" 카드는 이 파일 내용을 손으로 옮겨 적은 것이다 — 빌드 스크립트는 없다. 새 글을 올리거나 상태가 바뀌면 **먼저 `index.json`을 고치고**, 그다음 `index.html`을 맞춘다. 이 README의 "페이지별 기록"은 각 페이지의 "왜·어떻게"(의도·정본과의 차이)를 설명하는 자리고, "무엇이 목록에 있나"는 `index.json`을 본다.
- 🔴 **md 정본을 그대로(별 가공 없이) HTML로 옮길 때는 `scripts/md-to-blog.mjs`를 쓴다.** 수식(LaTeX)이 섞인 연구계획서류 문서를 올릴 때 생긴 자체 변환기다 — 아래 "변환 도구" 참고.

## 변환 도구 — `scripts/md-to-blog.mjs`

- 위치: 워크스페이스 루트 `scripts/md-to-blog.mjs` (`files/` 밖이라 배포되지 않는다 — 배포 스크립트와 같은 자리).
- 외부 패키지 설치 없이 Node 표준 기능만으로 짠 자체 변환기다. 이 연구팀 문서들이 실제로 쓰는 마크다운 범위(`#`/`##`/`###`, `-` 목록, 표, `>` 인용, 굵게/기울임, 링크, 펜스 코드블록, LaTeX `$$...$$`/`$...$`)만 처리한다 — CommonMark 전체를 구현하지 않는다.
- 수식은 변환하지 않고 그대로 보존해 둔다. 대신 출력 HTML `<head>`에 KaTeX를 CDN `<script>`로 불러오는 태그를 넣어서, **방문자의 브라우저가 페이지를 열 때** 수식을 그려준다 — 이쪽은 설치가 필요 없다(일반 웹사이트가 구글 폰트를 CDN으로 불러오는 것과 같은 방식).
- 사용법: `node scripts/md-to-blog.mjs <입력.md> <출력.html> --eyebrow "..." --back "../index.html" --meta "정리: 날짜" --lookup '{"문서id":"상대경로.html"}'`
  - `--lookup`: 본문 속 `chairside-doc://` 링크를 만났을 때, id→상대경로 매핑이 있으면 `<a>`로 바꾸고 없으면 "· 준비 중" 비활성 표시로 바꾼다.
- 출력은 그 자체로 끝이 아니라 **초안**이다 — 생성 후 반드시 눈으로 훑어보고(표·수식·링크가 맞게 짜였는지), 필요하면 `blogs/*.html`에 수동으로 다듬어 넣는다.

## 페이지별 기록

### `index.html` (2026-12-02 탭형으로 전면 개편)
- **참조한 정본**: 없음 — 홈페이지 전용으로 직접 작성. md 정본이 따로 없다.
- **의도**: 히어로(팀명·핵심 질문) + sticky 탭(연구 개요 / 연구 활동 / 멤버)로 구성된 블로그 홈.
- **구성**:
  - 히어로 — `assets/hero-bg.jpg`(AI 생성 이미지, 사람·AI 노드 모티프)를 배경으로, 왼쪽은 흰색 그라데이션으로 텍스트 가독성 확보. 멤버 이니셜 아바타 3개.
  - 탭 "연구 개요"(기본 선택) — 핵심 질문 + 연구 구조 4카드
  - 탭 "연구 활동" — 카드 그리드, 첫 카드(로드맵)는 2배 크기의 "대표 카드". 문서 있는 항목은 `<a>`, 없는 항목은 `pending`(클릭 안 됨)
  - 탭 "멤버" — 멤버 카드
  - 탭 전환은 JS(`<script>` 맨 아래) — 포털 미리보기에서는 안 눌리고 배포된 실제 사이트에서만 동작
- **주의**: 멤버·연구활동 카드 항목은 수작업으로 관리한다(자동 생성 아님) — 새 멤버·새 소식이 생기면 직접 추가.
- **옛 버전**: 탭형으로 바꾸기 전 "구조→문서→피드→멤버" 세로 나열형이었다. 리뉴얼 과정은 `home-renewal.html`이라는 별도 파일로 먼저 만들어 비교한 뒤 `index.html`에 합쳤다(그 임시 파일은 합친 뒤 삭제함).

### `blogs/roadmap.html`
- **참조한 정본**: [Human-AI 협업 루프 연구 — 로드맵](chairside-doc://VcQSRlZjILIj) (md)
- **의도**: 로드맵 정본의 웹 배포본. 전체 구조는 정본과 같다.
- **정본과 다른 점**: `chairside-doc://` 링크 중 같은 `blogs/` 폴더에 같이 배포된 `decision-loop-report.html`은 상대경로로 바꿨고, 아직 웹에 없는 문서(개념 정리·원문근거판·비판적검토·연구계획서·컨조인트비판·OKR제안·평가방법)는 `pending` 카드로 바꿨다.
- **업데이트 방법**: 정본을 고친 뒤, 바뀐 부분만 이 파일에 수동으로 반영 → 아래 "다음에 올릴 문서" 중 하나가 새로 배포되면 해당 `pending` 카드를 `<a href="...">`로 바꾼다.

### `blogs/decision-loop-report.html`
- **참조한 정본**: [Human-AI 디시전 루프 — 개념 정리](chairside-doc://VcKvoBHlnb5K) (md) — ⚠️ 완전히 같은 내용은 아니다. 이 리포트는 개념 정리를 전체 문단·다이어그램으로 풀어쓴 확장판이라, 정본을 고쳐도 이 파일에 자동 반영되지 않는다. 정본을 크게 고치면 이 리포트도 같이 검토해야 한다.
- **의도**: 디시전 루프 개념을 처음 보는 사람도 읽을 수 있게 풀어쓴 전체 리포트.
- **정본과 다른 점**: 헤더·블록쿼트·푸터의 `chairside-doc://` 링크(원문·근거판·개념 정리·비판적 검토)는 아직 웹에 없어 전부 "준비 중" 텍스트로 바꿨다.

### `blogs/generative-conjoint-framework.html` (2026-12-02)
- **참조한 정본**: [LLM/VLM 기반 비정형 선택지 생성과 표현 학습 결합형 생성형 전략 의사결정 컨조인트 분석 프레임워크 개발 (연구계획서)](chairside-doc://VcLysQQf88Zc) (md, 최미령 연구원 작성)
- **의도**: 수식(LaTeX)이 많이 섞인 연구계획서를 "특별한 가공 없이" 웹에 올리는 첫 사례. 이때 만든 `scripts/md-to-blog.mjs`(위 "변환 도구" 참고)로 변환했다.
- **정본과 다른 점**: 본문 속 `chairside-doc://` 링크(로드맵)는 `roadmap.html`로 바꿨다. 그 외 구조·표·수식은 정본과 동일 — 수식은 변환하지 않고 그대로 두고, KaTeX(CDN)가 브라우저에서 렌더링하게 했다.
- **주의**: 변환기가 만든 결과를 눈으로 훑어본 뒤 그대로 썼다 — 표·목록·수식 블록 등 이 문서가 쓰는 마크다운 범위 안에서는 수작업 없이 깨끗하게 변환됐다. 더 복잡한 문법(중첩 목록, 인라인 코드 등)이 섞인 문서는 변환 후 직접 확인이 더 필요할 수 있다.

### `blogs/collab-health-method.html` (2026-12-06)
- **참조한 정본**: [AI-사람 간 협업 건강도 평가 방법 (Draft)](chairside-doc://VcLs1XXyd8bt) (md, Grayson 작성)
- **의도**: 워크스페이스 축 "코웍 관찰·평가"의 상세 평가 방법론을 웹에 올림. `scripts/md-to-blog.mjs`로 변환(수식 없음, 표·코드블록만).
- **정본과 다른 점**: 본문 속 `chairside-doc://` 링크(로드맵·디시전 루프 리포트)는 상대경로로 바꿨다. 정본의 14차에 걸친 전체 수정 이력은 요약 한 줄로 축약했다(전체 이력은 정본에서 본다).

### `blogs/paper-common-ground-benchmark.html` (2026-12-23)
- **참조한 정본**: [논문 상세 분석 — Common Ground 벤치마크](chairside-doc://VeaZWD13qVei)
- **정본과 다른 점**: "연구 모임 적용(AI 해석)" 절과 내부 링크는 공개 사이트에서 뺐다.

## 다음에 올릴 문서

`blogs/index.json`의 `posts` 배열에서 `"status": "pending"` 또는 `"draft"`인 항목이 아직 안 올라간 문서다 — 여기 따로 다시 적지 않는다(두 곳에 적으면 한쪽이 낡는다). `note` 필드에 올릴 때 주의할 점(겹치는 문서 등)이 적혀 있다.

올릴 때마다: ① 새 파일을 `blogs/`에 만든다(필요하면 `scripts/md-to-blog.mjs`로 초안을 뽑은 뒤 다듬는다) ② `index.json`에서 해당 항목의 `status`를 `"published"`로, `path`를 실제 경로로 채운다 ③ `index.html`의 해당 `pending` 카드를 실제 링크(`blogs/파일명.html`)로 바꾼다.

## 배포 인프라

- 배포 스크립트: `scripts/deploy-research-site.sh` (워크스페이스 루트, `files/` 밖이라 배포 안 됨)
- 변환 스크립트: `scripts/md-to-blog.mjs` (워크스페이스 루트, 위와 같은 이유로 배포 안 됨)
- GitHub 토큰: `.claude/settings.local.json`의 `CHAIRSIDE_GITHUB_DEPLOY_TOKEN` (fine-grained PAT, `human-ai-cognition-lab.github.io` 저장소 한정)
- 배포 대상: `https://github.com/human-ai-cognition-lab/human-ai-cognition-lab.github.io` — Pages Source는 "Deploy from a branch"(main, root). 예전 mdBook+Actions 파이프라인(research-book repo)은 2026-11-30에 걷어냈다.
