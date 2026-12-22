# PATAYA_GOLF_GUIDEBOOK

파타야 지역 주요 골프장 스코어카드(JSON)와 홀별 레이아웃 이미지(.webp)를 정적 데이터로 관리하는 저장소입니다.

## 폴더 구조
- `courses.json` : 상위 10개 골프장 목록 및 메타데이터
- `scorecards/` : 골프장별 1~18홀 스코어카드 데이터 (`.json`)
- `layouts/` : 골프장별 홀 레이아웃 이미지 (`hole_01.webp` ~ `hole_18.webp`)
- `loader-example.html` : 데이터를 불러오는 기본 HTML 예제

## 외부 HTML 호출 주소 (GitHub Pages 활성화 후)
- 목록: `https://yunhwon.github.io/PATAYA_GOLF_GUIDEBOOK/courses.json`
- 스코어카드: `https://yunhwon.github.io/PATAYA_GOLF_GUIDEBOOK/scorecards/<course-id>.json`
- 홀 이미지: `https://yunhwon.github.io/PATAYA_GOLF_GUIDEBOOK/layouts/<course-id>/hole_01.webp`
