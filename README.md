# 수능·모의고사 기출문제 다운로드

2022학년도(2021년 시행)부터 2027학년도(2026년 시행)까지, 통합 수능 체제의 **수능·모의평가·전국연합학력평가** 기출문제를
**연도 → 학년 → 시행월 → 과목** 순서로 골라 문제지·정답·해설·듣기 파일을 바로 내려받는 정적 웹사이트입니다.

- 시험 **90회** (2021~2026년 시행, 고1·고2·고3)
- 문항지 **1,955건** / 파일 **6,008개** (문제지 1,955 · 정답표 1,953 · 해설 1,913 · 영어 듣기 MP3 95 · 듣기 대본 93)
- 모든 링크는 **로그인 없이** 열립니다. 2026-12-11에 파일 하나하나에 실제 요청을 보내 상태코드와 Content-Type을 확인했습니다.

## 파일 구조

```
exam-archive/
  index.html          사이트 본체 (HTML+CSS+JS 한 파일, 외부 라이브러리 없음)
  data/
    index.json        연도·학년·시행월 선택용 요약 (약 20KB)
    2026.json ...     연도별 상세 데이터 (연도당 57~67KB, 4단계에서 그 해 파일만 불러옴)
  raw/                수집·검증 원본 (ebsi_entries_*.json, verify.json) — 배포 불필요
  crawl.py            EBSi 기출문제 목록 수집
  build.py            raw → data 변환 (검증 실패 링크 제외)
  verify.py           모든 파일 URL 실제 요청 검증 (Range 0-0)
  test_site.py        Playwright로 4단계 흐름·90회 전체·실제 링크 열기 테스트
  verification.md     링크 검증 기록
  preview-*.png       화면 캡처
```

## 데이터 출처

- **목록**: EBSi 기출문제 다운로드 (`https://www.ebsi.co.kr/ebs/xip/xipc/previousPaperList.ebs`, 공개·비로그인)
  - 내부 AJAX: `POST /ebs/xip/xipc/previousPaperListAjax.ajax` (targetCd `D100`=고1, `D200`=고2, `D300`=고3 / yearList / monthList)
- **파일**: `https://wdown.ebsi.co.kr/W61001/01exam` + 목록이 알려주는 경로
  - `Content-Type: application/pdf | image/png | audio/mpeg`, `Access-Control-Allow-Origin: *`, 쿠키·로그인 불필요
- **출제 기관**: 수능·모의평가 = 한국교육과정평가원, 전국연합학력평가 = 시·도교육청(서울·경기·인천·부산 순환). 문제지 게시는 EBSi가 담당합니다.
- **KICE(평가원) 원문**: `fileDown.do?fileSeq=...` 링크는 세션 없이 열면 404라서 직접 링크를 넣지 않았습니다. 대신 각 시험의 ‘공식 원문 보기’가 평가원 게시판으로 연결됩니다.

### 데이터 갱신

```bash
cd exam-archive
python3 crawl.py 고1 && python3 crawl.py 고2 && python3 crawl.py 고3   # 새 시험 추가 시
python3 verify.py 250        # 새로 생긴 URL만 검사 (이어서 실행)
python3 build.py             # data/*.json 재생성 (검증 실패 링크 자동 제외)
```

## 사이트 동작

- 4단계 스테퍼, 각 단계에서 뒤로 가기
- 시행월 카드는 **실제로 시행된 달만** 표시합니다. 학사일정 변경(2022년 4·8월, 2023년 12.19 시행 등)이 데이터에 반영되어 있습니다.
- 과목 탭: 전체 / 국어 / 수학 / 영어 / 한국사 / 사회탐구 / 과학탐구 / 직업탐구 / 제2외국어·한문
- 수능은 **홀수형·짝수형** 전환 (해설지는 홀수형만 제공)
- 과목 이름 검색, 학년별 최신 시험 바로가기
- 주소 해시로 공유: `index.html#2026/고3/11`, `#2025/고2/10`
- 모바일(390px)·태블릿(820px)·데스크톱(1280px) 확인. 데스크톱은 목록이 2단으로 표시됩니다.

## 테스트

```bash
cd exam-archive && python3 -m http.server 8811 &
python3 test_site.py     # 데이터 정합성 + 4단계 흐름 + 90회 전체 렌더 + 실제 PDF 열기
```

결과: 전 항목 통과 (2026-12-11).

## 저작권

문제지 저작권은 한국교육과정평가원과 시·도교육청에 있습니다. 개인 학습용으로만 사용하세요. 이 사이트는 파일을 보관하지 않고 EBSi 원본 링크로 연결합니다.
