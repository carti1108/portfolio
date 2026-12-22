# Session Handoff: grep Example 앱 화면을 포트폴리오에 넣기

- **작성 시각 / 브랜치 / 기준 커밋**: 2026-12-23 새벽 / `main` / `32a314d`
- **제출 마감**: 2026-12-23 09:50

## 1. 최종 목표

- Example 앱 이야기를 KeyManage가 아니라 **grep**에서 보여 준다.
- Mac에서 grep의 `FeatureTerminalExample`을 띄워 화면 3장을 찍고, grep 01 케이스에 넣는다.
- 문체와 디자인 규칙은 `CLAUDE.md`, 색과 여백 값은 `DESIGN.md`를 따른다.

## 2. 완료된 작업

- `32a314d`: grep 케이스 순서 변경, 성과 `18 → 0`, 소개 문장, KeyManage 05에 Android Example 앱 화면 3장. 배포 확인 완료.
- 그림 스타일은 이미 있다. `index.html`의 `.fig-shots` 규칙과 모바일 규칙을 그대로 쓴다.
- 붙여 넣을 본보기: `index.html`의 `#km-case-5` 안 `<figure class="cs-fig">`.

## 3. 남은 작업

### 3-1. Example 앱 실행

Xcode와 Tuist 4가 필요하다. grep 레포의 `main`에서 실행한다. 확인한 커밋은 `ab8cb138`이다.

```sh
cd ios
tuist generate
```

1. Xcode에서 스킴 `FeatureTerminalExample`과 iPhone 17 시뮬레이터를 골라 실행한다. 다른 기기를 써도 되지만 3장 모두 같은 기기로 찍는다.
2. 서버와 `Secrets.xcconfig`는 필요 없다.

### 3-2. 화면 3장 찍기

상황 목록은 `ios/Features/Terminal/Example/TerminalExampleApp.swift`의 `TerminalDemoScenario`에 있고 27개다.

```sh
xcrun simctl status_bar booted override --time 9:41
xcrun simctl io booted screenshot list.png
```

| 파일 | 화면 | 제목 칸 글 |
|---|---|---|
| `list.png` | 시나리오 목록 첫 화면 | 상황 고르기 |
| `empty.png` | `검색 0건 (최근 저장 안내)` | 검색 결과 없음 |
| `denied.png` | `넘기기 실패 (클립보드 거부)` | 클립보드 거부 |

### 3-3. 이미지 만들기

- 저장 위치: `assets/grep-example-list.webp`, `grep-example-empty.webp`, `grep-example-denied.webp`
- 비율은 가로 27 대 세로 43, 크기는 600 x 956. 상태 표시줄과 홈 막대는 잘라 낸다.
- iPhone 17 화면이 1206 x 2622이면 자를 높이는 1921이다. `Y`는 내용이 잘 보이는 시작 높이로 정한다.

```sh
brew install webp
cwebp -q 88 -crop 0 Y 1206 1921 -resize 600 956 list.png -o assets/grep-example-list.webp
```

### 3-4. `index.html` 수정

1. `#grep-case-1`에서 전후 그림 다음, `결과` 행 앞에 새 `<figure class="cs-fig">`를 넣는다. 구조는 `#km-case-5`의 것을 복사하고 이미지 경로, `alt`, 제목 칸 글을 바꾼다.
2. 그림 설명: `터미널 화면만 띄우는 iOS Example 앱. 서버 대신 가짜 구현체를 연결`
3. `#grep-case-1`의 결과 끝에 붙일 문장: `터미널 화면만 띄우는 Example 앱에서는 서버 없이 27가지 상황을 골라 화면을 확인합니다.`
4. `#km-case-5`에서 `<figure>`와 결과의 마지막 문장 `기능별 Example 앱에서는 ... 확인합니다.`를 지운다.
5. `assets/km-example-*.webp` 3개를 지운다. **grep 이미지가 들어간 뒤에 지운다.** 그 전에는 지금 배포본을 유지한다.

### 3-5. 검증

- [ ] `python3 -m http.server 8793`으로 띄워 grep 01과 KeyManage 05를 펼쳐 본다.
- [ ] 1440px와 390px에서 가로 넘침, 잘림, 겹침이 없다.
- [ ] `grep -c km-example index.html` 결과가 0이다.
- [ ] 푸시 후 배포된 사이트에서 이미지 3장이 열린다.

### 3-6. 시연 영상

- 지금 영상에는 KeyManage 05의 Android 화면이 나온다. 사이트를 바꾸면 영상도 다시 찍어야 맞는다.
- 녹화 스크립트는 Windows PC에만 있다. Mac에서 푸시한 뒤 Windows 세션에 촬영을 요청한다.
- 시간이 모자라면 제출은 지금 배포본과 영상으로 한다. 둘은 서로 맞는다.

## 4. 핵심 결정과 막힌 경로

- **재시도 금지**: iOS Example 앱을 Windows에서 실행하는 방법은 없다. Xcode가 필요하다.
- **증분 빌드는 쓰지 않는다**: 잰 기록이 없다. grep `ADR-0018`에는 처음 빌드가 느려졌다고 적혀 있다.
- **"테스트했다"가 아니라 "화면을 확인한다"고 쓴다**: Example 앱은 사람이 눈으로 보는 용도다.
- **정확히 말할 것**: 앱은 가짜 Repository로 터미널 기능을 조립한다. 다만 위의 검색 0건과 클립보드 거부는 정해 둔 화면 상태를 뷰에 바로 그린다. `(실제 입력)`이 붙은 상황은 직접 입력해 볼 수 있다.
- 케이스에 화면마다 모듈을 나눴다는 이야기, 정책 기반 구현 이야기는 넣지 않는다.
- 이미지에 실제 계정이나 개인정보가 보이면 안 된다.

## 5. 워킹 트리와 검증 상태

- 기준 커밋에서 미커밋 변경 없음.
- 상세 페이지 14개 조합에서 가로 넘침과 잘림 없음. 실제 휴대폰은 확인하지 않음.
- 3-1의 실행 절차는 grep `ios/README.md`와 `ios/Project.swift`를 읽고 적었고, Mac에서 돌려 보지는 않았다.
- 이 문서는 작업이 끝나면 지운다.
