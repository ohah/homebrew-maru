# homebrew-maru

[maru](https://github.com/ohah/maru) 터미널의 Homebrew tap 이다.

| 패키지 | 무엇 | 설치 |
|---|---|---|
| `maru-chromium` | maru 브라우저 탭의 Chromium 엔진(CEF). macOS 13 이상 | `brew install ohah/maru/maru-chromium` |

- 전체 이름으로 설치한다. Homebrew 7 은 신뢰하지 않은 tap 의 패키지를 짧은 이름으로 불러오지 않는다.
- 소스에서 빌드한다. CEF 배포본(약 110 MB)과 Zig 를 내려받고, 설치하면 약 350 MB 를 쓴다.
- 설치한 뒤 maru 를 다시 켜면 `browser.engine = auto`(기본값)가 이 엔진을 쓴다.
- `--debug-symbols` 로 설치하지 않는다. 프레임워크 서명이 깨져 엔진이 뜨지 않는다.

maru 앱 자체는 아직 이 tap 에 없다.

formula 의 원본은 maru 저장소의 [`packaging/homebrew/maru-chromium.rb`](https://github.com/ohah/maru/blob/main/packaging/homebrew/maru-chromium.rb)다. 고칠 것이 있으면 그쪽을 고친다.
