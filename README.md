# 나린이의 쇼룸 — 링크인바이오 허브

AI 가상 인물 **나린**(@lovely.narin · 유튜브 '나린이의 쇼룸' @lovely_narin)의 프로필 링크용 정적 페이지.
빌드 없음 · 파일 몇 개뿐 · 다른 브랜드와 코드·계정·분석을 섞지 않는 독립 리포.

## 구조
| 파일 | 하는 일 |
|---|---|
| `index.html` | 화면 전부(글꼴 = Google Fonts 'Gowun Batang'·'Gowun Dodum' · 밝은/어두운 모드 자동). `products.json` 을 읽어 그림 |
| `products.json` | **유일한 데이터** — 프로필 · 제휴 고지(`disclosure`) · AI 안내(`ai_notice`) · 상품 목록(`products`) |
| `products.sample.json` | 가짜 상품 3개. `index.html?sample=1` 일 때만 읽음(**로컬 주소에서만** · 배포된 주소에선 무시) |
| `img/avatar.jpg` | 프로필 사진 480px |
| `_preview/` | 로컬 스크린샷·샘플 그림(git 에 안 올림) |

## 상품 넣는 법
`products.json` 의 `products` 배열에 한 줄씩. 비어 있으면 '첫 진열 준비 중' 화면이 나옴.
```json
{
  "no": 1,
  "cat": "신기템",
  "store": "쿠팡",
  "name": "상품 이름",
  "desc": "한 줄 설명 (판매 페이지 기준 사실만)",
  "price": "12,900원",
  "rating": 4.7,
  "reviews": 2381,
  "icon": "💡",
  "img": "img/p001.jpg",
  "link": "https://… 제휴 링크"
}
```
- `no` = 진열 번호(영상에서 'N번'으로 부르는 번호). 빼면 순서대로 매김.
- `cat` = 칩 이름. 상품이 있는 카테고리만, 2개 이상일 때만 칩이 뜸. 칩 순서는 `index.html` 의 `CAT_ORDER`.
- `img` 는 `img/` 안 상대 경로나 https 주소. 없거나 못 불러오면 `icon` 이모지가 진열대 위에 놓임.
- `link` 가 비면 카드는 '링크 준비 중'으로 눌리지 않음.
- 기준 = 별점 4.5↑ · 후기 100개↑. 써 본 후기처럼 쓰지 않기(`desc` 는 판매 페이지 기준).
- 채널 버튼 = `profile.links` 의 `instagram`·`threads`·`youtube`. 값이 비면 버튼이 안 보임.
- 고지 문구(`disclosure`)는 지우지 말 것. JSON 을 못 읽어도 같은 문장이 화면 맨 위에 박혀 있음.

## 유입 꼬리표
채널마다 프로필 링크 뒤에 붙임: `?from=instagram` · `?from=threads` · `?from=youtube` (ig·th·yt 줄임도 됨).
특정 상품 강조: `?pick=3` → 3번 카드가 맨 앞 + '영상 속 제품' 표시.

## 분석 (지금 꺼짐)
`index.html` 의 `const GOATCOUNTER_CODE = "";` 한 줄. 비어 있으면 분석 스크립트를 부르지 않음.
나린용 GoatCounter 사이트를 새로 만든 뒤 그 코드만 넣으면 켜짐(쿠키 없음 → 동의 배너 불필요).

## 로컬 미리보기
`file://` 로 열면 JSON 을 못 읽음. 폴더에서:
```
python -m http.server 8790 --bind 127.0.0.1
```
→ http://127.0.0.1:8790/ · 샘플은 http://127.0.0.1:8790/?sample=1

## 배포 (안 · 아직 안 함)
예정 주소 = **https://lovely-narin.github.io/** (GitHub 조직 `lovely-narin` + 리포 이름 `lovely-narin.github.io`, 브랜치 `main`, 루트 배포).
1. 조직·리포 만들기(사용자)
2. 이 폴더에서 첫 커밋 → `git remote add origin <리포 주소>` → `git push -u origin main`
3. 리포 Settings › Pages › Source = `main` / `(root)`
4. 1~2분 뒤 주소 열어 확인 → 각 채널 프로필 링크 칸에 꼬리표 붙인 주소 넣기
5. 쿠팡 파트너스 '웹사이트 목록'에 이 주소도 등록한 뒤에 제휴 링크 넣기

주소가 정해지면 넣을 만한 것: 링크 미리보기 그림(`og:image` 는 절대 주소가 필요해서 지금은 뺌).
