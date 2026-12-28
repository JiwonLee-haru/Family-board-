# 우리 집 식탁 보드

아이패드 미니 레티나(iOS 12 사파리) 식탁 위에 띄워 두고, 아이폰에서 고치면 1분 안에 자동으로 반영되는 가족 보드 웹페이지입니다.

- 주소: https://jiwonlee-haru.github.io/Family-board-/
- 화면: 시계 · 실시간 서울 날씨/미세먼지(Open-Meteo) · 주간일정(이번 주+다음 주 2주, 월~일 7열×2행) · 하루 알림장 · 우리 집 할 일(5개씩 옆으로 넘김) · 우리 집 앨범(1:1 정사각형 4장)
- 제목 표기: `주간일정 (yy/mm/dd - yy/mm/dd)` (이번 주 월요일~다음 주 일요일, 2주 날짜 범위). 2주 밖의 일정은 달력 아래 `다른 날` 줄에 보입니다.
- 파일: `index.html` (보드 화면 하나, 외부 라이브러리 없음), `board-data.json` (보드 내용)

## 배포 구조

GitHub Pages는 이 저장소의 **`gh-pages` 브랜치 루트**에서 배포됩니다. (`main` 브랜치에도 같은 파일이 들어 있습니다.)
보드에서 편집한 내용은 `gh-pages` 브랜치의 `board-data.json`에 저장되므로, 코드를 고칠 때는 `main`과 `gh-pages` 두 브랜치에 모두 반영해 주세요.

## 아이폰에서 직접 수정하기 (⚙️ 동기화 설정)

1. 보드 오른쪽 아래 **⚙️ 동기화 설정**을 누릅니다.
2. GitHub → Settings → Developer settings → Personal access tokens → **Fine-grained tokens**에서 새 토큰을 만듭니다.
   - Repository access: Only select repositories → `Family-board-`
   - Repository permissions → **Contents: Read and write**
3. 만든 토큰(`github_pat_…`)을 붙여넣고 저장합니다. 토큰은 그 기기의 브라우저(localStorage)에만 저장됩니다.
4. 이제 그 기기에서 할 일 체크·추가·삭제, 일정 추가·삭제, 오늘의 알림장 저장, 사진 추가·삭제(최대 5장, 800px JPEG)를 하면 `board-data.json`이 바로 업데이트됩니다.

토큰이 없는 기기(식탁 위 아이패드)는 **보기 전용**으로, 페이지를 열 때와 60초마다 `board-data.json`을 다시 읽어 최신 내용을 보여 줍니다.

## 날씨

- Open-Meteo 무료 API(키 없음): `api.open-meteo.com` (서울 현재 날씨·시간별·오늘 최고/최저), `air-quality-api.open-meteo.com` (미세먼지 PM10·PM2.5)
- 30분마다 자동 갱신, 상단 새로고침 버튼으로 수동 갱신
