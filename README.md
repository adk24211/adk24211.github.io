# adk24211.github.io

`https://adk24211.github.io/` 루트를 맡는 저장소입니다. **콘텐츠는 여기 없습니다.**
실제 사이트는 별도 저장소(`adk24211/walapp`)가 `/walapp/` 아래에 게시합니다.

## 왜 이 저장소가 필요한가

AdSense(및 IAB ads.txt 규격)는 `ads.txt` 를 **호스트 루트에서만** 읽습니다.

    조회하는 곳:  https://adk24211.github.io/ads.txt
    실제 사이트:  https://adk24211.github.io/walapp/

프로젝트 페이지는 항상 `/<저장소명>/` 아래에 놓이므로, walapp 저장소에 ads.txt 를
두면 `/walapp/ads.txt` 가 되어 **크롤러가 보는 자리가 아닙니다.** GitHub Pages 에서
계정 루트를 차지할 수 있는 것은 `<계정명>.github.io` 라는 이름의 저장소뿐이라,
이 저장소를 따로 둡니다.

## 파일

| 파일 | 역할 |
|------|------|
| `ads.txt` | 승인된 판매자 선언. 게시자 ID 가 바뀌면 여기도 바꿔야 합니다 |
| `index.html` | 루트로 들어온 방문자를 `/walapp/` 로 보냅니다. Google 은 사이트 이름과 파비콘을 호스트 루트에서 읽으므로, 사이트 전체의 파비콘 링크·`og:site_name`·WebSite JSON-LD(사이트 이름 '월앱')도 여기 둡니다 |
| `favicon.ico` | 사이트 전체의 파비콘(흰 '월', 바탕 #2A5B4B, 16·32·48px). walapp 저장소의 `assets/images/favicon.ico` 와 같은 파일이라, 바꿀 때는 두 곳을 함께 바꿉니다 |
| `.nojekyll` | Jekyll 처리를 건너뜁니다 — ads.txt 를 손대지 않고 그대로 서빙 |

## 주의

- **저장소 이름을 바꾸거나 지우지 마세요.** 이름이 정확히 `adk24211.github.io`
  일 때만 루트로 게시됩니다.
- 공개(public) 여야 합니다. 무료 플랜은 public 저장소만 Pages 를 게시합니다.
- `/walapp/` 사이트와는 서로 영향이 없습니다. 루트는 이 저장소가, `/walapp/` 는
  walapp 저장소가 각각 서빙합니다.
