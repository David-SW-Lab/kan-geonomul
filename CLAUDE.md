# 칸 건어물 (순천북부시장) 홈페이지

## 프로젝트 개요
- 순천북부시장 건어물 가게 "칸 건어물"의 소개 홈페이지. 정적 사이트(HTML/CSS/JS), 빌드 없음.
- 파일: `index.html`(내용), `style.css`(디자인), `script.js`(메뉴·탭·번호 복사), `img/`(webp 사진)
- 한국어 사이트. 말투는 담백하고 정중하게. 과장·허위 문구 금지(실제 확인되지 않은 수치, 인증, 산지 등 쓰지 않기).

## 반드시 지킬 것
- **온라인 구매/결제/장바구니 링크를 넣지 않는다.** 주문은 전화 문의로만 받는다(택배는 전화 주문 시에만 발송).
- 자원 경로는 **상대 경로**(`./img/...`, `./style.css`)를 쓴다. GitHub Pages 하위 경로(`/저장소/`)와 Cloudflare 루트 양쪽에서 동작해야 한다.
- 사진에 얼굴이 나오는 것은 가게 가족 본인(사진 속 분은 사장님의 남편, 즉 가게 어른. 가족 동의 받음)만 쓴다. 사진 속 분을 "사장님"이라고 부르지 않는다(사업자 대표는 따로 있음). 손님·이웃 상인·직원 등 다른 사람이 알아볼 수 있는 사진은 쓰지 않는다.
- 전화번호: 매장 061-751-6634 / 휴대전화 010-9083-6634 (061 은 간판 사진으로 확인됨). 번호를 바꿀 땐 `tel:` 링크와 표시 문구, JSON-LD를 함께 수정.
- 아직 모르는 정보(상세 주소, 영업시간)는 지어내지 말고 "전화로 확인" 문구 유지.

## 배포 작업 순서 (처음 한 번)
1. `gh auth status` 로 GitHub 로그인 확인. 계정은 `David-SW-Lab`.
2. 이 폴더에 git 이 없으면 `git init -b main` 후 커밋.
3. 저장소 생성 + 푸시: `gh repo create David-SW-Lab/kan-geonomul --public --source=. --remote=origin --push`
4. GitHub Pages 켜기: `gh api -X POST repos/David-SW-Lab/kan-geonomul/pages -f "source[branch]=main" -f "source[path]=/"`
5. 1~2분 뒤 `https://david-sw-lab.github.io/kan-geonomul/` 접속 확인(사진·CSS 깨짐 여부 포함).
6. 결과 주소를 사용자에게 알려준다.

## 이후 Cloudflare 연결 (사용자가 도메인을 정했을 때)
- 호스팅: Cloudflare 대시보드 → Workers & Pages → Git 연결 → 이 저장소 선택, 빌드 명령 없음, 출력 디렉터리 `/`.
- 도메인: Cloudflare Domain Registration 에서 구입(.kr 은 미지원), 프로젝트 Custom domains 에 추가.
- 도메인: `칸건어물.kr`(= `xn--z69a93zy0ho6i.kr`, 가비아 구매·Cloudflare 네임서버). `og:image`, canonical, JSON-LD, sitemap.xml 은 이 주소 기준으로 설정됨. 도메인이 바뀌면 함께 수정.
- 대시보드 조작은 사용자가 직접 하고, Claude 는 안내와 파일 수정만 한다.

## 수정 후 확인
- 로컬 미리보기: `python3 -m http.server 8000` → 모바일(390px)·데스크톱(1440px) 모두 확인.
- 변경 후 `git add -A && git commit && git push` (푸시 전에 사용자에게 변경 내용 요약).
