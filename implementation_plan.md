# GitHub Pages 구조 개편 작업 계획서

## 1. 작업 목표 및 개요
- 기존 `https://kkant23.github.io/`에 배포되어 있던 **K-달력 (K-Calendar)** 소개 페이지(5개 국어)를 `https://kkant23.github.io/kcalendar/` 하위 경로로 이전 구현합니다.
- 기존 루트 주소인 `https://kkant23.github.io/` (및 `/en/`, `/ja/`, `/zh-hans/`, `/zh-hant/`)는 개발자 **Kant (Jung Gu Kim)**가 제작한 여러 iOS 앱(**K-달력**, **K-스도쿠** 등)을 한눈에 소개하는 **5개 국어 앱 포털(쇼케이스) 페이지**로 개편합니다.

## 2. 주요 변경 대상
1. **에셋 정리 (`kkant23.github.io`)**
   - K-달력 배너 이미지(`banner_ko.jpg`, `banner_en.jpg`, `banner_ja.jpg`)를 `/kcalendar/`로 복사하여 독립 경로화
   - 앱 아이콘 최적화본 생성: `/kcalendar/icon.png` (256×256), `/ksudoku/icon.png` (256×256)
2. **K-달력 전용 랜딩 페이지 (`/kcalendar/`)**
   - 생성: `/kcalendar/index.html`, `/kcalendar/en/index.html`, `/kcalendar/ja/index.html`, `/kcalendar/zh-hans/index.html`, `/kcalendar/zh-hant/index.html`
   - 수정: `/kcalendar/support*.html` (5종), `/kcalendar/privacy*.html` (5종)의 홈 돌아가기 링크를 `/kcalendar/...`로 변경
3. **K-스도쿠 페이지 포털 내비게이션 연동 (`/ksudoku/`)**
   - 수정: `/ksudoku/` 5개 국어 `index.html` 상단 바에 전체 앱 포털(`/`, `/en/` 등)로 돌아가는 링크 추가
4. **루트 앱 포털 페이지 (`/`)**
   - 개편: `/index.html`, `/en/index.html`, `/ja/index.html`, `/zh-hans/index.html`, `/zh-hant/index.html`
   - 5개 국어 지원, 한지·단청 브랜드 톤, K-달력 & K-스도쿠 쇼케이스 카드, App Store/지원/개인정보 링크, 향후 앱 확장 구조 반영
5. **문서 동기화 (`kCalendar`)**
   - `kCalendar/docs/APP_STORE_METADATA.md` 마케팅 URL을 `https://kkant23.github.io/kcalendar/...`로 최신화

## 3. 단계별 실행 계획
1. **1단계**: 작업 계획서 저장 및 배너·앱 아이콘 에셋 준비
2. **2단계**: `/kcalendar/` 5개 국어 메인 페이지 생성 및 기존 support/privacy 페이지 홈 링크 수정, `/ksudoku/` 상단 포털 링크 추가
3. **3단계**: `/` 루트 5개 국어 앱 포털(쇼케이스) 페이지 작성
4. **4단계**: `kCalendar/docs/APP_STORE_METADATA.md` 마케팅 URL 최신화
5. **5단계**: 전체 HTML 파일의 내부 링크·이미지 경로·hreflang 자동 검증 후 `kkant23.github.io` GitHub 커밋 및 푸시

## 4. 검증 및 테스트 방안
- Python 검증 스크립트로 모든 HTML 파일의 `href`, `src`, `hreflang` 링크가 실제 파일/디렉터리로 해석되는지 100% 검사
- 375px 소형 모바일(iPhone SE) ~ 데스크톱 해상도 대응 CSS 미디어쿼리 검토
- GitHub Pages 원격 저장소 푸시 및 반영 확인
