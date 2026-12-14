# GS인증 실무 가이드 (비공식)

> 소프트웨어 품질인증(GS인증) **기능시험을 준비하는 실무자**를 위한 오픈 문서 모음입니다.
> 설명문보다 **바로 복사해서 쓰는 것**만 모읍니다 — 자가진단 체크리스트, 설치 구성도 템플릿과 **구성도 웹 빌더**, 문서 양식, 단골 결함 예시.

- 문서 사이트처럼 읽기: 이 README → 필요한 문서로 바로 이동
- **구성도 바로 그리기**: [`tools/diagram-builder.html`](tools/diagram-builder.html) (설치 없이 브라우저에서 실행 → PPTX 다운로드)
- **기능목록 초안 뽑기**: [`tools/feature-list-extractor.html`](tools/feature-list-extractor.html) (매뉴얼·메뉴표 → 엑셀·CSV·마크다운·JSON)
- **인증서 수령일 역산하기**: [`tools/schedule-calculator.html`](tools/schedule-calculator.html) (목표일 ↔ 시작일 양방향 계산 → `.ics`·`.csv`)
- **신규인지 재인증인지 판단하기**: [`tools/change-type-checker.html`](tools/change-type-checker.html) (18개 항목 체크 → 예상 경로·준비 서류)
- **제품설명서 목차·빈 양식 뽑기**: [`tools/spec-outline-generator.html`](tools/spec-outline-generator.html) (고시 제10조 26칸 → 목차·빈 표·프롬프트)
- AI 에이전트·LLM에게 이 저장소를 알리려면: [`llms.txt`](llms.txt)
- 라이선스·기여 방법: [문서 끝](#라이선스--기여) 참고

---

## 이 저장소가 다루는 것

GS인증은 소프트웨어 제품의 품질을 국제표준 기반으로 시험·평가해 인증서와 인증 마크를 부여하는 제도입니다(근거: 「소프트웨어 진흥법」 제20조, 과학기술정보통신부 고시 「소프트웨어 품질인증 운영에 관한 지침」). 실무자 입장에서 어려운 것은 기준 자체보다 **"내 문서와 시험환경이 그 기준을 만족한다는 것을 어떻게 보여줄 것인가"** 입니다.

그래서 이 저장소는 다음 세 가지에 집중합니다.

| 초점 | 내용 | 왜 필요한가 |
| --- | --- | --- |
| **문서 정합성** | 제품설명서·사용자취급설명서·화면 캡처·환경표 사이의 표기 일치 | 문서 간 불일치는 가장 흔한 보완 사유입니다 |
| **시험환경 재현성** | 구성도·설치 환경·계정·외부 연계를 평가자가 그대로 따라갈 수 있게 정리 | "평가자가 접속하지 못하는 환경"은 그 자체로 결함입니다 |
| **단골 결함 회피** | 반복되는 지적 사항을 Before/After로 미리 정리 | 같은 사유로 2주씩 지연되는 일을 줄입니다 |

### 다루지 않는 것

- 특정 기업·제품의 사례, 내부 심사 자료, 비공개 규정 원문 — **포함하지 않습니다.** 모든 예시는 일반화된 형태입니다.
- "이렇게 하면 반드시 통과한다"는 보장 — 인증 판정은 인증기관의 시험·평가와 심의로 결정됩니다.
- 기관별 수수료·일정의 확정 수치 — 시점과 제품 규모에 따라 달라지므로 공식 창구 확인이 필요합니다.

---

## 문서 목록

| 문서 | 내용 | 상태 |
| --- | --- | --- |
| [`checklist/pre-evaluation-checklist.md`](checklist/pre-evaluation-checklist.md) | **1회차 · 사전준비 자가진단 체크리스트** — 접수 전 / 문서 작성 / 시험환경 / 시험 당일 4단계 + 단골 결함 Before/After 5선 | 초판 |
| [`templates/architecture-diagrams.md`](templates/architecture-diagrams.md) | **② 제품 설치 구성도** — 5가지 표기 규격(물리적 객체·양방향 연결선·프로토콜 중심·빨간 점선 GS인증 범위·범례) + **AI 프롬프트 가이드** + Mermaid 템플릿 3종 | 개정판 |
| [`templates/test-env-diagram.md`](templates/test-env-diagram.md) | **① 신청·시험환경 사전확인용 구성도** — 망 구간·**IP:포트**·접속 계정·재현 가능한 데이터까지 담는 네트워크 도표 + 접속 정보표 + 사전점검 체크리스트 | 신규 |
| [`tools/diagram-builder.html`](tools/diagram-builder.html) | **설치 구성도 웹 빌더** — 프리셋 2종 / 폼 편집 / JSON 붙여넣기 → 실시간 미리보기 → **편집 가능한 `.pptx`**·SVG·PNG 다운로드 | 프로토타입 |
| [`guides/02-scope-and-feature-list.md`](guides/02-scope-and-feature-list.md) | **2회차 · 인증 범위 확정 · 견적의뢰서 5가지 · 기능목록(대·중·소) 초안 뽑기** — 견적 전에 고정할 5가지 + 자주 빠지는 실수 3가지, 「화면 1개 = 기능 1개」 원칙 4가지, 짝꿍 도구 사용법, 공식 사전상담 창구 | 초판 |
| [`tools/feature-list-extractor.html`](tools/feature-list-extractor.html) | **기능목록 추출기** — 매뉴얼(`.docx`·`.pdf`·`.txt`·`.md`)·기능표(`.csv`·`.xlsx`)·DB 메뉴표 → 기능목록(대·중·소) 초안 → **엑셀·CSV·마크다운·공통 JSON**. 서버 전송 없는 브라우저 로컬 처리, 1편 빌더의 JSON 이어받기 | 프로토타입 |
| [`guides/03-schedule-and-timeline.md`](guides/03-schedule-and-timeline.md) | **3회차 · 접수부터 인증서까지 일정 역산표** — KTL 기준 구간별 소요기간(중앙값)과 합계, 일정이 갈리는 두 병목(입금·사전점검 후 체크리스트 제출), 11~12월 성수기 대비, 짝꿍 계산기 사용법 | 초판 |
| [`tools/schedule-calculator.html`](tools/schedule-calculator.html) | **일정 역산 계산기** — 목표 인증서 수령일 역산 / 견적의뢰일·입금일 순산, 구간별 일수 조정, 연말 성수기 경고·프리셋, **`.ics` 캘린더·`.csv` 일정표** 내보내기. 100% 브라우저 로컬 처리 | 프로토타입 |
| [`guides/04-new-vs-recertification.md`](guides/04-new-vs-recertification.md) | **4회차 · 이번 건, 신규인가 재인증인가** — 4가지 경로(인증서 재발급·부분변경·주요변경·신규), 재인증 전제 4가지, 주요변경 11개·부분변경 7개 기준항목, 다국어 지원 시험(영문 성적서·인증서), 재인증 준비 서류 | 초판 |
| [`tools/change-type-checker.html`](tools/change-type-checker.html) | **변경유형 자가 판정기** — 최초 인증기관 동일 여부·누적 재인증 횟수·변경된 기준항목(18개) 체크 → 예상 경로(재발급/부분변경/주요변경/신규)와 준비 서류, 결과 요약 복사·`product-profile` JSON 연동. 100% 브라우저 로컬 처리 | 프로토타입 |
| [`guides/05-product-spec-guide.md`](guides/05-product-spec-guide.md) | **5회차 · 제품설명서 목차와 작성 순서(고시 §10 대응)** — 제10조가 시험의 기준서인 이유(§12①1), 26칸의 구조(필수 10·해당 시 11·서술 5), 조항을 읽는 순서 10장으로 묶는 표, 제품 유형별로 먼저 채울 장, 2·1회차 문서와 맞추는 정합성 5가지, 자주 걸리는 곳 | 초판 |
| [`tools/spec-outline-generator.html`](tools/spec-outline-generator.html) | **제품설명서 목차·빈 양식 생성기** — 제품 유형(웹/앱/장비/API)과 제품명·버전·구성요소 입력 또는 `product-profile` JSON 불러오기 → 제10조 26칸이 목차·빈 표로 자동 전개, 해당 없음 칸은 제외 사유 입력, **한글·워드용 표·마크다운·프롬프트 복사**, `.md`·JSON 내려받기. 100% 브라우저 로컬 처리(LLM 호출 없음) | 프로토타입 |
| [`tools/schema/product-profile.schema.json`](tools/schema/product-profile.schema.json) | **공통 JSON 스키마(`product-profile` v0.1)** — 구성도 빌더·기능목록 추출기·이후 환경표 도구가 같은 형식으로 읽고 쓰는 상위 호환 스키마 | 신규 |
| [`llms.txt`](llms.txt) | AI 에이전트용 저장소 요약과 문서 지도 | 개정판 |
| [`preview/`](preview) | 구성도 3종 렌더링 PNG와 빌더·기능목록 추출기 화면, 예시 PPTX (원본은 코드·데이터) | 갱신 |

---

## 시리즈 로드맵

콘텐츠가 한 번에 동나지 않도록, 주제를 시즌 단위로 나눠 **주 1회** 한 편씩 올리는 것을 기본 속도로 잡았습니다. (일정은 저장소 사정에 따라 조정됩니다.)

### 시즌 1 — 사전준비 (진행 중)

- [x] 사전준비 자가진단 체크리스트
- [x] 접수부터 인증서까지 일정 역산표 (평가 대기 포함) → [`guides/03-schedule-and-timeline.md`](guides/03-schedule-and-timeline.md) (일정 역산 계산기 [`tools/schedule-calculator.html`](tools/schedule-calculator.html) 포함)
- [x] 견적 의뢰 전에 정리해 두면 좋은 5가지 (제품 범위·기능 수·배포 형태) → [`guides/02-scope-and-feature-list.md`](guides/02-scope-and-feature-list.md) (기능목록 대·중·소 초안 뽑기 + [`기능목록 추출기`](tools/feature-list-extractor.html) 포함)
- [x] FAQ: 재인증·부분변경·다국어 시험은 언제 해당되나 → [`guides/04-new-vs-recertification.md`](guides/04-new-vs-recertification.md) (변경유형 자가 판정기 [`tools/change-type-checker.html`](tools/change-type-checker.html) 포함)

### 시즌 2 — 아키텍처별 구성도 템플릿

- [x] 표준 웹/API/DB 3-Tier
- [x] 클라우드 · AI/외부연계
- [x] CCTV · IoT 장비 연계 (RTSP/Modbus)
- [x] 구성도 웹 빌더 + AI 프롬프트 가이드 (PPTX 출력)
- [x] 시험환경·네트워크 도표(IP·포트·계정) — 신청·사전확인용
- [ ] 온프레미스 단일 서버 · 어플라이언스(장비 탑재형)
- [ ] 모바일 앱(스토어 배포형) + 백엔드
- [ ] 폐쇄망 · 망간 자료전송 구성

### 시즌 3 — 문서 템플릿

- [x] 제품설명서 목차 템플릿(고시 §10 항목 대응) → [`guides/05-product-spec-guide.md`](guides/05-product-spec-guide.md) (목차·빈 양식 생성기 [`tools/spec-outline-generator.html`](tools/spec-outline-generator.html) 포함)
- [ ] 사용자취급설명서 목차 템플릿(§11 항목 대응, 목차·색인·약어표 포함)
- [ ] 설치 환경표 양식(구성도와 1:1 대응)
- [ ] 기능목록 · 요구사항 추적표(문서↔화면↔시험항목 3방향 매칭)
- [ ] 시험 시나리오 · 결과 기록 시트
- [ ] 결함 보고서 대응서(수정 내용·재시험 범위 정리)

### 시즌 4 — 단골 결함 시리즈

- [ ] 문서 정합성: 버전·화면·기능명이 어긋나는 7가지 패턴
- [ ] 시험환경: 접속은 되는데 재현이 안 되는 이유
- [ ] 보안성: 접근통제·암호화·감사로그에서 자주 빠지는 항목
- [ ] 성능효율성: 목표치가 없어 측정할 수 없는 문서
- [ ] 사용성: 오류 메시지와 입력 검증
- [ ] 신뢰성: 백업은 있는데 복구 절차가 없는 문서
- [ ] 이식성: 설치 절차서와 최소 사양

### 시즌 5 — 인증 이후

- [ ] 인증 후 변경관리: 재인증·부분변경 판단 흐름 (4회차 [`가이드`](guides/04-new-vs-recertification.md)·[`판정기`](tools/change-type-checker.html)로 일부 반영)
- [ ] 인증서·시험성적서 재발행·변경 신청
- [ ] 조달·우수조달 연계 시 확인할 것

---

## 3분 사용법

1. **구성도는 웹 빌더로 한 번에** — [`tools/diagram-builder.html`](tools/diagram-builder.html)을 열고 프리셋(① 웹/API/DB, ② CCTV·IoT)을 고른 뒤 객체명·프로토콜만 바꾸면, 5가지 표기 규격이 적용된 그림이 나옵니다. **PPTX 다운로드**를 누르면 파워포인트에서 도형·글자를 그대로 고칠 수 있는 파일이 받아집니다. (PPTX 변환 라이브러리는 CDN에서 한 번 받아오며, 막혀 있으면 SVG·PNG로 저장해 쓰세요.)
2. **AI로 데이터 뽑기** — 제품설명서를 ChatGPT·Claude에 넣고 [`templates/architecture-diagrams.md`](templates/architecture-diagrams.md)의 **AI 프롬프트**를 붙여넣으면, 빌더가 읽는 JSON이 나옵니다. 그대로 **JSON 적용**에 넣으세요.
3. **체크리스트로 마무리** — [`checklist/pre-evaluation-checklist.md`](checklist/pre-evaluation-checklist.md)를 열어 지금 답할 수 없는 항목만 표시합니다. 그 항목이 곧 첫 보완 사유가 됩니다.
4. **일정부터 확인한다면** — [`tools/schedule-calculator.html`](tools/schedule-calculator.html)에 목표 인증서 수령일을 넣으면 입금·사전점검·체크리스트 제출 마일스톤이 날짜로 나옵니다. 사내 품의 기간만 우리 회사 값으로 바꿔 보세요.
5. **제품설명서를 써야 한다면** — [`tools/spec-outline-generator.html`](tools/spec-outline-generator.html)에서 제품 유형을 고르면 고시 제10조 26칸이 목차·빈 표로 나옵니다. 해당 없음 칸은 사유를 적고, **표 복사**로 한글·워드에 붙여넣은 뒤 칸별로 채우세요.
6. **변경이 생겼다면** — [`tools/change-type-checker.html`](tools/change-type-checker.html)에서 바뀐 항목만 체크하면 예상 경로(재발급/부분변경/주요변경/신규)와 준비 서류가 나옵니다. 애매한 건은 변경 전후 요약을 `gs@ktl.re.kr`로 사전 상담하세요.
7. **접속이 안 된다면** — [`templates/test-env-diagram.md`](templates/test-env-diagram.md)로 망 구간·포트·계정을 정리합니다. 제품 구성도와 나란히 두면 "그림엔 있는데 접속이 안 되는" 상황을 줄일 수 있습니다.

> `preview/`의 PNG는 렌더링 확인용입니다. 서버·도구에서 만든 이미지는 이모지 폰트가 없어 일부 아이콘이 네모(□)로 보일 수 있고, 브라우저로 보는 GitHub 화면에서는 대개 정상 표시됩니다. 원본은 항상 문서 안의 Mermaid 코드와 빌더의 JSON입니다.

---

## 공식 접수 · 문의 (한국산업기술시험원)

이 저장소는 **비공식** 문서입니다. 실제 신청·수수료·일정·인증 범위 판단은 아래 공식 창구에서 확인하세요. (GS인증은 여러 시험·인증기관이 수행하며, 아래는 KTL 접수 창구 안내입니다.)

| 항목 | 안내 |
| --- | --- |
| KTL SW시험·인증 포털 (메인) | <https://ktlsw.kr/> |
| GS인증 소개 · 인증기준 · 절차 · 신청 안내·서식 | <https://ktlsw.kr/user/GS_Authentication/GS_Info.do> |
| 공식 접수 · 견적 문의 | **gs@ktl.re.kr** |
| IT융합기술센터 실무 담당자 | `jwjung@ktl.re.kr` (02-860-1235) · `bassist@ktl.re.kr` (02-860-1563) · `yyoo@ktl.re.kr` (02-860-1197) · `alleyseo@ktl.re.kr` (02-860-1063) |
| 접수 창구 | 한국산업기술시험원 IT융합기술센터 · 서울특별시 구로구 디지털로26길 87 |
| 신청 서식 내려받기 | [ktlsw.kr 신청자료 다운로드](https://ktlsw.kr/user/bbs/selectArticleList.do?bbsId=BBSMSTR_000000000041&menuCl=DTADL) |
| 인증 제품 조회 | [ktlsw.kr](https://ktlsw.kr/) · [SWIT GS제품정보 종합검색](https://www.swit.or.kr/GS/gsauthen/listGSSw.jsp) |

**접수 시 기본 구비서류**(KTL 안내 기준): GS인증 견적의뢰서, 제품설명서, 사용자취급설명서, 사업자등록증 사본(최초 신청 시), 해당 시 중소기업확인서·협회 회원 증빙(수수료 할인), 보안성 평가 면제 대상 증빙.

> 준비하다 막히는 지점이 있으면 문서만 붙들고 씨름하기보다, 접수 전 상담(사전점검·컨설팅)을 먼저 쓰는 편이 빠릅니다. KTL은 접수 후 체크리스트 작성 지원과 방문 사전점검을 안내하고 있습니다.

---

## 면책 (Disclaimer)

- 이 저장소는 **개인 실무 관점의 비공식 오픈소스 문서**입니다. 한국산업기술시험원(KTL) 및 기타 인증기관의 공식 입장·공식 안내서가 아니며, 어떤 기관의 승인이나 후원도 받지 않았습니다.
- 인증 기준의 법적 효력을 갖는 원문은 「소프트웨어 진흥법」, 같은 법 시행령·시행규칙, 과학기술정보통신부 고시 「소프트웨어 품질인증 운영에 관한 지침」입니다. 이 저장소의 서술과 실제 기준이 다르면 **원문과 인증기관 안내가 우선**합니다.
- 이 문서·도구를 활용한 결과(보완 횟수, 일정, 인증 판정 등)에 대해 어떤 보증도 하지 않으며, 그로 인한 손해에 대해 책임지지 않습니다.
- 예시의 제품명·기업명·모델명·IP·계정은 모두 **가상의 값**입니다. 실제 환경에 적용할 때는 값을 치환하고, 조직의 보안 규정에 따라 마스킹하세요.
- 인용한 표준·고시·기관 안내는 작성 시점 기준이며, 개정될 수 있습니다. 링크와 조항 번호는 사용 전에 원문에서 확인하세요.

---

## 라이선스 · 기여

- **문서·템플릿·예시** (README, `checklist/`, `templates/`, `llms.txt`, `preview/` 설명) — [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ko). 출처(저장소 링크)만 밝히면 복사·수정·재배포·상업적 이용이 모두 가능합니다. 전문: [`LICENSE-docs`](LICENSE-docs)
- **도구 코드** ([`tools/diagram-builder.html`](tools/diagram-builder.html), [`tools/feature-list-extractor.html`](tools/feature-list-extractor.html), [`tools/schedule-calculator.html`](tools/schedule-calculator.html), [`tools/change-type-checker.html`](tools/change-type-checker.html), [`tools/spec-outline-generator.html`](tools/spec-outline-generator.html)) — [MIT](LICENSE). 자유롭게 사내 도구에 넣거나 고쳐 쓰세요.
- 문서에 실린 제품명·모델명·IP·계정은 라이선스와 무관하게 **가상의 예시값**입니다. 실제 값으로 바꿔 쓰세요.
- 오류 제보·개선 제안은 Issue로 남겨 주세요. 다만 **특정 기업의 사례, 내부 자료, 비공개 규정 원문은 받지 않습니다.** 재현 가능한 일반화 예시만 다룹니다.
- 특정 인증기관의 평가 결과를 단정하는 내용, 다른 기관과의 비교·비방은 포함하지 않습니다.

---

<sub>문서 기준일: 2026-11 · 이 저장소는 정기적으로 갱신됩니다. 최신 기준은 [KTL GS인증 안내](https://ktlsw.kr/user/GS_Authentication/GS_Info.do)에서 확인하세요.</sub>
