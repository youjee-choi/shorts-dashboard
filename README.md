# shorts-dashboard

GitHub Pages로 배포되는 AI 콘텐츠 1인 기업 공개 대시보드 및 산출물 보관소입니다.

## 구성
- `index.html`: 대시보드 UI (캐러셀·블로그·실시간 상태 조회)
- `assets/`: 대시보드 정적 이미지
- `public_data/live_status.json`: 실행 에이전트 실시간 상태
- `public_data/manifest.json`: 현재 보관 중인 콘텐츠 목록
- `public_data/carousels/`, `public_data/blogs/`: 생성된 캐러셀 이미지 및 블로그 원고

## 운영 원칙
- 자동화 엔진 코드와 시크릿은 비공개 저장소(`shorts-agency`)에서 관리합니다.
- `public_data/`의 만료된 산출물(48시간 초과)은 `shorts-agency`의 자동 정리 로직으로 삭제됩니다.
- 이 저장소는 GitHub Pages 용량 관리를 위해 `manifest.json`에 없는 고아 파일을 두지 않습니다.
