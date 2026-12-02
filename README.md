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

## 다음에 올릴 문서

`blogs/index.json`의 `posts` 배열에서 `"status": "pending"` 또는 `"draft"`인 항목이 아직 안 올라간 문서다 — 여기 따로 다시 적지 않는다(두 곳에 적으면 한쪽이 낡는다). `note` 필드에 올릴 때 주의할 점(겹치는 문서 등)이 적혀 있다.

올릴 때마다: ① 새 파일을 `blogs/`에 만든다 ② `index.json`에서 해당 항목의 `status`를 `"published"`로, `path`를 실제 경로로 채운다 ③ `index.html`의 해당 `pending` 카드를 실제 링크(`blogs/파일명.html`)로 바꾼다.

## 배포 인프라

- 배포 스크립트: `scripts/deploy-research-site.sh` (워크스페이스 루트, `files/` 밖이라 배포 안 됨)
- GitHub 토큰: `.claude/settings.local.json`의 `CHAIRSIDE_GITHUB_DEPLOY_TOKEN` (fine-grained PAT, `human-ai-cognition-lab.github.io` 저장소 한정)
- 배포 대상: `https://github.com/human-ai-cognition-lab/human-ai-cognition-lab.github.io` — Pages Source는 "Deploy from a branch"(main, root). 예전 mdBook+Actions 파이프라인(research-book repo)은 2026-11-30에 걷어냈다.
