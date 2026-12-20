# 칸 건어물 — 순천북부시장

정적 사이트입니다. 빌드 과정이 없고, 폴더 그대로 배포하면 됩니다.

```
index.html   내용 (문구, 전화번호, 품목)
style.css    디자인 (색상은 맨 위 :root 변수)
script.js    메뉴, 탭, 번호 복사
img/         사진 (webp)
```

## 자주 고치는 곳

| 바꾸고 싶은 것 | 위치 |
|---|---|
| 전화번호 | `index.html` 에서 `0617516634`, `01090836634`, `061-751-6634`, `010-9083-6634` 검색 후 일괄 변경 |
| 영업시간 / 상세 주소 | `index.html` 의 `id="visit"` 구역 |
| 사진 교체 | `img/` 안 파일을 같은 이름으로 교체 (가로 1400~1800px, webp 권장) |
| 색상 | `style.css` 맨 위 `:root` |
| 주문 안내 4단계 | `index.html` 의 `id="order"` 구역 |

## Cloudflare 로 배포하기

1. 이 폴더를 GitHub 저장소에 올린다.
2. Cloudflare 대시보드 → **Workers & Pages** → 새로 만들기 → **Git 연결(Connect to Git)** → 저장소 선택.
3. 빌드 명령은 비우고, 출력 디렉터리는 `/` (또는 비워둠). 저장.
4. 배포되면 `프로젝트명.pages.dev` 주소가 생긴다.
5. 도메인은 Cloudflare **Domain Registration** 에서 구입 후, 프로젝트의 **Custom domains** 에 연결.
   - Cloudflare 는 도매가(마진 없이)로 판매하지만 `.com`, `.net`, `.org` 등 일부만 지원하고 `.kr` 은 지원하지 않는다.
   - `.kr` 이 필요하면 가비아·후이즈 등에서 구입한 뒤 네임서버만 Cloudflare 로 돌릴 수 있다.

이후에는 GitHub 에 파일을 올릴 때마다 자동으로 사이트가 갱신된다.
