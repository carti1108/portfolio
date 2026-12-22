# 박기석 포트폴리오

3차 프로젝트 포트폴리오 사이트와 문서 저장소입니다.

사이트 주소: https://portfolio-omega-henna-v5vz37x6zq.vercel.app/

## 폴더 구조
- `index.html` : 포트폴리오 사이트 메인
- `assets/` : 프로젝트 실행 화면 이미지와 시연 영상
- `DESIGN.md` : 공통 디자인 규칙
- `docs/track-a-ios/` : iOS Developer용 브랜드 정의와 역량 매트릭스
- `docs/track-b-ai-product/` : AI Product Engineer용 브랜드 정의와 역량 매트릭스
- `docs/위임로그/` : AI 위임과 수정 기록

## AI 사용 지도

| 부분 | 만든 도구 | 쓴 프롬프트와 자료 | 사람이 결정한 것 |
| :--- | :--- | :--- | :--- |
| 첫 화면과 사이트 뼈대 | Claude Code, Antigravity | DESIGN.md | 레이아웃 구조, 개인정보 제거, 반응형 수정 기준 |
| 타겟 공고와 역량 매트릭스 | Antigravity Browser | 2026-12-17 라이브 공고 8건 | iOS와 AI Product 두 트랙 병행, 판정 기준 |
| 브랜드와 문체 기준 | Antigravity, Claude Code | brand.md, 두 프로젝트의 정책과 모듈 구조 | 한 줄 소개, 대표 역량 3개, 첫 화면 직무 표기, 부사와 중복 조사 및 기호 제거 규칙 |
| 케이스 상세 | Claude Code | 케이스 초안, 두 프로젝트의 레포와 AI 활용 기록 | 문제와 해결 이유 중심 구성, 과정 칸 삭제, 제목 표기, 회고 내용 |
| 시연 영상과 화면 점검 | Claude Code, Playwright | 배포된 grep 화면, 로컬에서 실행한 KeyManage | 발표용 영상 대신 새 촬영, 시연 영역 크기와 배치 |
| 포트폴리오 소개 영상 | Claude Code, Playwright | 배포된 포트폴리오 사이트 | 자막 제외, 1분 길이, 첫 화면 노출 시간 |
| 발표 자료 | Claude Code | 발표 가이드, brand.md, 두 프로젝트의 레포 기록 | 한 줄 소개, 강점 3개와 그 이유, 다룰 케이스 |
