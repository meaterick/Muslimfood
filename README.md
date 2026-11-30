# Muslimfood · 무슬림푸드

전 세계 어디서나 **무슬림이 먹을 수 있는 음식점(할랄·무슬림 친화)** 을 빠르게 찾는 웹사이트입니다.
GitHub Pages에서 동작하는 정적 사이트이며, 특히 **한국**에서 쓰기 좋도록 만들었습니다.

배포 후 주소: `https://meaterick.github.io/Muslimfood/`

[English summary below](#english)

## 주요 기능

- **내 주변 바로 찾기** — "내 주변" 한 번이면 가까운 순으로 정렬되고, 근처에 장소가 적으면 가장 가까운 곳들이 보이도록 지도를 맞춥니다.
- **할랄 신뢰도 표시** — 지도 마커의 색과 모양으로 근거를 구분합니다.
  | 표시 | 의미 |
  |---|---|
  | 초록 원 (+금색 인증 표식) | 할랄 인증 / 100% 할랄 / 할랄 메뉴 (오픈스트리트맵 `diet:halal`) |
  | 청록 원 | 관광 공공기관이 선정한 무슬림 친화 식당 |
  | 노랑 원 | 일부 할랄 메뉴 |
  | 점선 원 | 미확인 — 상호에 '할랄'이 있거나, 한국에서 보통 할랄인 음식 종류(튀르키예·우즈베키스탄·파키스탄 등) |
  | 연두 네모 | 전 메뉴 채식·비건 (고기·생선을 쓰지 않는 식당) |
  | 연두 테두리 네모 | 채식·비건 메뉴가 있는 일반 식당 |
- **할랄 식당이 없을 때의 대안: 채식·비건** — 고기를 쓰지 않는 음식은 할랄에서 가장 큰 걱정(도축 방식)을 피할 수 있어,
  근처에 할랄 식당이 없을 때 많은 무슬림이 채식·비건 식당을 찾습니다. 서울시 채식 인증 음식점, 수원시 비건 메뉴 취급 업소,
  오픈스트리트맵의 `diet:vegan`·`diet:vegetarian` 태그를 할랄과 구분되는 네모 마커로 보여 주고, 인증된 메뉴는 비건·락토·오보 같은
  식단 표시와 함께 보여 줍니다. 할랄 인증은 아니므로 소스의 술(맛술·주정) 등은 확인하라고 안내합니다.
  "보기" 필터로 **할랄 + 채식 / 할랄만 / 채식·비건만** 을 고를 수 있습니다.
- **프랜차이즈의 고기 없는 메뉴** — 롯데리아 미라클버거(100% 식물성 패티)처럼 체인 공통 메뉴에 비건·채식 메뉴가 있으면
  그 체인의 전국 지점을 모두 지도에 표시합니다. 체인과 메뉴는 `assets/js/core/brands.js` 한 곳에 공식 메뉴 링크·확인 날짜와 함께 적어 두고,
  지점 위치는 소상공인시장진흥공단 상가(상권)정보에서 가져옵니다(운영 회사 이름이 앞에 붙은 매장, 업종이 잘못 등록된 매장도 찾음).
  상가정보에 없는 역·공항·쇼핑몰 안 매장(예: 서울역 롯데리아)은 오픈스트리트맵에서 채웁니다(같은 체인 150m 안, 같은 지점명 1.5km 안이면 같은 매장으로 봄).
  지금은 다음 11개 체인의 지점 약 8,400곳이 나옵니다. 목록에서는 할랄 식당을 먼저, 채식 메뉴가 있는 곳을 그다음에 보여 줍니다.

  | 체인 | 고기 없는 메뉴 (공식 메뉴·알레르기 정보로 확인) |
  |---|---|
  | 롯데리아 | 미라클버거 (식물성 패티, 달걀·우유 없음) |
  | 파파존스 | 그린잇 식물성 마가리타·가든스페셜 (비건 치즈), 마가리타, 가든 스페셜 |
  | 써브웨이 | 베지, 에그마요 |
  | 도미노피자 | 치즈 피자 |
  | 피자스쿨 | 콘치즈피자, 야채퀘사디아피자, 트러플머쉬룸피자 (메뉴별 알레르기 정보에 고기 없음) |
  | 피자마루 | 이탈리안 치즈 피자, 트리플 치즈 폭탄 피자, 트러플 치즈 피자 (알레르기 정보에 고기 없음) |
  | 미스터피자 | 더블치즈, 베지테리안 (공식 알레르기·원산지 표에 고기 없음) |
  | 7번가피자 | 고르곤졸라 (공식 알레르기 표에 밀·대두·우유만; 더블치즈는 닭고기가 있어 제외) |
  | 스타벅스 | 바질 토마토 탕종 베이글 샌드, 트리플 치즈 베이글 (제품별 알레르기 정보에 고기 없음; 채소 이름의 다른 샌드위치에도 햄이 들어감) |
  | 샐러디 | 단호박 노릇두부 샐러디, 청양간장 두부 비빔밥 (공식 메뉴의 VEGAN 표시) |
  | 본죽 | 단팥죽, 단호박죽, 녹두죽, 명품잣죽, 흑임자죽 (알레르기 정보상 고기·우유·달걀 없음, 교차 오염 항목도 없음) |
- **무슬림이 먹을 수 있는 음식 종류별 식당** — 가이드의 "한국에서 무슬림이 먹을 수 있는 음식"에 종류를 정리하고, 종류마다 "지도에서 보기"로 바로 보여 줍니다.
  1. 할랄 인증·무슬림 운영 식당 (오픈스트리트맵, 관광공사 등)
  2. 무슬림 국가 음식 — 상가정보에서 상호에 할랄·케밥·우즈벡·사마르칸트·파키스탄·인도네시아·아랍·레바논·이집트·모로코·페르시아 등이 들어간 식당 약 300곳 (미확인으로 표시, 술집·돼지고기 업종과 "켄터키"·"산채식당" 같은 비슷한 이름은 제외)
  3. 채식·비건·사찰음식 — 서울시·수원시 공공데이터, 오픈스트리트맵, 상가정보에서 이름에 비건·채식·사찰음식이 들어간 곳
  4. 프랜차이즈의 고기 없는 메뉴 (아래 표)
  5. **해산물** — 상가정보의 횟집·해산물 구이/찜·복 요리·일식 회/초밥 약 5만 곳 (고기 메뉴 이름 제외). 생선은 도축이 필요 없어 할랄 식당이 없을 때 많은 무슬림이 찾지만, 하나피 학파는 새우·조개·오징어를 먹지 않으며 맛술·고기 육수는 확인해야 한다고 안내합니다.
     양이 많아 별도 파일(`data/sea/`)로 나누고 "보기" 필터의 **할랄 + 해산물** 또는 **전체**를 고르거나 "회", "초밥", "seafood", "명동 회"처럼 검색할 때만 받습니다.
  6. **파스타·피자·커리 등 고기 없이 먹기 쉬운 음식** — 상가정보에서 이름(파스타, 이탈리안·트라토리아·오스테리아·리조또·뇨끼 같은 이탈리아 식당, 샐러드·포케, 인도·네팔 커리, 멕시칸, 태국, 우동·소바, 죽, 콩국수, 산채, 보리밥, 도토리묵, 감자옹심이, 비빔밥, 두부, 떡볶이, 파전)이나 업종(피자, 스테이크·그릴 이름을 뺀 "파스타/스테이크", 서양식 업종의 비스트로)으로 찾은
     약 2만 8천 곳(체인 지점·고기 메뉴 이름 제외, "베이커리"·"케이커리"·"타코야끼"·"도시락" 같은 비슷한 이름 제외). 한 곳씩 확인한 것이 아니어서 **고기 없는 메뉴 가능**(점선 잎 네모)으로 표시하고,
     종류마다 "알리오올리오·토마토 파스타가 보통 있고 해산물·크림 소스엔 화이트 와인이 들어가는 경우가 많다"처럼 고를 메뉴와 주의할 점을 보여 줍니다.
     별도 파일(`data/dish/`)로 나눠 기본 화면과 "고기 없는 메뉴만"에서 불러오고, 확인된 곳 아래에 보여 줍니다. "파스타", "명동 피자", "커리" 같은 검색도 됩니다. 바지락·해물칼국수·잔치국수는 해산물로 분류합니다.
  7. **메뉴판으로 확인한 고기 없는 메뉴** — 공공데이터의 실제 메뉴에서 고기 없는 메뉴를 찾아 "확인"으로 표시합니다(`scripts/import-menus.mjs`, `scripts/lib/menu-dishes.mjs`).
     - [행정안전부_착한가격업소 현황](https://www.data.go.kr/data/3045247/fileData.do): 전국 음식점 약 1만 곳의 대표 메뉴 4개. 주소와 상호로 상가정보와 맞춰 위치를 찾습니다(약 78%).
     - [영등포구_다국어메뉴정보](https://www.data.go.kr/data/15076743/fileData.do) + [식당운영정보](https://www.data.go.kr/data/15099326/fileData.do): 영등포구 식당의 전체 메뉴 8만 7천 개. 2026년 상가정보에 아직 있는 식당만 씁니다.
     - 콩국수·비빔국수·팥칼국수·보리밥·산채비빔밥·감자전·도토리묵·알리오올리오 같은 메뉴는 **채식 메뉴 있음**, 바지락칼국수·회덮밥·고등어구이·우동처럼 생선만 있으면 **해산물**로 표시하고, 상세 화면에 메뉴판의 그 메뉴 이름을 보여 줍니다.
       된장찌개·칼국수·냉면·김밥·라면처럼 고기나 고기 육수가 자주 들어가는 메뉴, "(치킨)"·"탄두리"처럼 고기가 적힌 메뉴, 고깃집·족발·닭발 같은 식당은 넣지 않습니다.
     - 지금 약 660곳이 채식 메뉴, 약 1,270곳이 해산물 메뉴로 확인되어 있습니다. 매일 배포 때 새로 받습니다.
  8. 고기 없는 한식, 빵집·디저트(젤라틴·라드·술 확인), 할랄 마트 — 가이드에서 안내

  **기본 화면(할랄 + 고기 없는 메뉴)** 은 할랄 식당, 확인된 고기 없는 메뉴(체인 공식 메뉴, 채식 인증, 메뉴판), 고기 없는 메뉴 가능(미확인) 순서로 보여 줍니다.
  **확인된 곳만**을 켜면 미확인 할랄 후보와 미확인 고기 없는 메뉴를 모두 숨깁니다.
- **한국 특화**
  - 길찾기 버튼이 **네이버 지도 → 카카오맵 → 구글 지도** 순서 (한국에서는 구글 지도 도보·자동차 길찾기가 안 되기 때문)
  - MUFKO 공개 식당 목록과 공공데이터(경기관광공사 무슬림 친화 음식점, 한국문화정보원 세계 음식점, 서울시 채식 인증 음식점, 수원시 비건 메뉴 업소) 반영, 이슬람 성원·기도실 표시
  - **무슬림을 위한 한식 가이드**: 돼지고기가 보통 들어가는 음식, 숨어 있는 재료(맛술·주정·젤라틴·라드), 비교적 안심할 수 있는 음식
  - **필요한 한국어 문장** (발음 표기, 크게 보기, 한국어 음성 재생)
  - **식당 직원용 안내 카드** (한국어·日本語·中文·English·Français, 전체 화면)
- **검색하면 바로 지도가 이동** — 검색어를 입력하고 Enter만 누르면 결과를 고르지 않아도 지도가 움직입니다(`assets/js/core/searchplan.js`).
  - 지역·역 이름("이태원", "강남역", "Seoul Station", 전국 역 1,300여 곳): 그곳으로 이동하고 이름이 붙은 핀을 꽂습니다. 목록 제목이 "‘명동’ 주변"으로 바뀌고 거리도 핀에서 잽니다.
  - 식당 이름: 그 식당의 상세를 열고, 현재 위치를 지도 중심에 둡니다.
  - 메뉴·종류·체인("케밥", "할랄", "스타벅스"): 현재 위치를 먼저 확인하고, 그 위치를 중심으로 맞는 곳만 지도와 목록에 보여 줍니다. 처음 검색할 때 위치 권한을 요청하며, 위치를 받을 수 없으면 현재 보고 있는 지도를 기준으로 검색합니다.
  - "강남역 할랄", "halal itaewon"처럼 장소와 함께 쓰면 그 장소 주변의 결과를 보여 줍니다.
  - 그 밖의 주소·지명은 지오코더(Nominatim, 실패하면 Photon)로 찾아 첫 결과로 이동하고 나머지 후보를 목록으로 보여 줍니다.
  상세 화면에 출처가 있는 대표 메뉴나 메뉴 링크가 표시됩니다.
- **지도 사용성** — 축소했을 때 채식 대안 마커는 작게, 할랄 식당 이름은 먼저(줌 13.5부터) 보여 줘 할랄 식당이 묻히지 않습니다.
  "내 주변"을 누른 뒤에는 파란 점이 걸음을 따라 움직이고 위치 오차 범위를 원으로 보여 줍니다. 축척 막대, 목록에 마우스를 올리면 지도에 위치 표시(반대로도),
  지도에 장소가 없을 때 "가장 가까운 곳 보기", 먼 거리는 애니메이션 없이 바로 이동, 키보드 `/`로 검색창 이동.
- **역 기준 위치·지점 이름** — 한국의 장소에는 "역삼역 근처 / Near Yeoksam Stn." 처럼 600m 안의 가장 가까운 기차·지하철역을 보여 줍니다(오픈스트리트맵 역 정보, `data/stations.json`).
  한국어가 아닌 화면에서는 체인 지점 이름을 "Starbucks · 역삼역점" 처럼 영문 체인명과 간판의 지점명으로 보여 줘 지점을 구별할 수 있습니다.
- **처음 방문 안내** — 첫 방문 때 목록의 세 번째 식당 아래에 마커 읽는 법(인증·할랄·미확인·채식)을 작게 보여 주고, 닫으면 다시 나오지 않습니다.
- **화면 크기별 레이아웃** — 휴대폰은 지도 위로 끌어올리는 목록 시트(첫 화면에 식당이 바로 보이도록 안내 카드는 결과 사이·아래에 배치),
  720px 이상(태블릿, 가로로 돌린 휴대폰)은 지도 옆 목록 패널, 1024px·1280px에서 패널이 넓어집니다.
  터치 기기에서는 버튼·필터를 40px 이상으로 키우고, 작은 휴대폰에서는 길찾기 버튼을 한 줄로 줄여 상세 화면 첫 화면에 보이게 했습니다.
- **식당 등록 양식과 "이 정보가 맞나요?"** — 사장님이나 손님이 GitHub 계정 없이 메뉴의 "지도에 없는 장소 추가"로 식당을 보낼 수 있고,
  상세 화면에서 방문자가 정보가 맞는지(아니면 무엇이 틀렸는지) 알려 줄 수 있습니다. 구글 시트에 저장됩니다([설정 방법](docs/feedback/README.md)).
- **주변 식당 더 찾기** — 지도를 확대하고 버튼을 누르면 지도 중심 주변의 식당을 OpenStreetMap에서 추가로 찾습니다.
- **필터**: 보기(할랄 + 채식 / 할랄만 / 채식·비건만), 확인된 곳만, 영업 중, 음식 종류, 식당/패스트푸드/카페/마트, 기도 장소
- **7개 언어**: 한국어, English, العربية(오른쪽→왼쪽), Bahasa Indonesia, Bahasa Melayu, Türkçe, Français — 지도 글자도 언어에 맞게 표시
- **빠르고 가벼움**: 프레임워크 없는 순수 JS, 목록이 지도보다 먼저 뜸, 미리 만든 데이터 파일을 지역별로 나눠 필요한 것만 받음
- **앱처럼 설치 + 오프라인**: PWA, 본 지역의 지도와 데이터는 인터넷이 약해도 계속 보임
- 다크 모드, 키보드·스크린리더 접근성, 쿠키·광고 없음 (이용 통계는 쿠키 없는 익명 집계만, 설정할 때만)

## 설정: 이용 통계와 의견 받기

`assets/js/config.js`의 두 값만 채우면 됩니다. 비워 두면 해당 기능은 꺼진 상태로 동작합니다.

| 값 | 무엇 | 만드는 법 |
|---|---|---|
| `ANALYTICS.goatcounter` | 쿠키 없는 익명 이용 통계 ([GoatCounter](https://www.goatcounter.com), 비영리 무료) | goatcounter.com에서 가입하고 코드(예: `muslimfood`)를 정해 넣기 |
| `FEEDBACK_URL` | 식당 등록 양식과 "이 정보가 맞나요?" 투표를 받을 구글 시트 | [docs/feedback/README.md](docs/feedback/README.md) (Apps Script 웹 앱, 5분) |

### 측정 지표

- **핵심 지표**: 길찾기 클릭 `directions/naver|kakao|google|apple` (제목에 할랄 등급 또는 `chain-<체인>`) — 사이트가 실제로 식당 방문으로 이어진 횟수
- 보조 지표: 상세 보기 `view/<등급>`·`view/chain-<체인>`, `call`, `website`, `share`, `staff-card`, `official-menu`, `report`
- 검색: `search/place`, `search/area`, 결과 없음 `search/none` (제목에 검색어, 빠진 지역·식당을 찾는 데 사용)
- 참여: `owner-form/open`, `owner-form/sent`, `vote/yes`, `vote/no` (제목에 이유), `locate`, `filter/...`, `guide/<탭>`, `lang/<언어>`, `install`, `legend/ok|more`

브라우저의 "추적 안 함(Do Not Track/GPC)" 설정이 켜져 있거나 localhost에서는 아무것도 보내지 않습니다.

## GitHub Pages 배포 (처음 한 번)

1. 이 브랜치를 `main`에 병합합니다.
2. 저장소 **Settings → Pages → Build and deployment → Source** 를 **GitHub Actions** 로 바꿉니다.
3. **Actions** 탭에서 *Deploy to GitHub Pages* 워크플로가 끝나면 사이트가 열립니다. (바로 실행하려면 *Run workflow*)

이후에는 매일 04:17(KST)에 오픈스트리트맵과 MUFKO 식당 목록을 새로 받아 자동 배포합니다(5~10분, 대부분 공용 Overpass 서버를 기다리는 시간).
원본 서버가 잠시 안 되면 마지막으로 받은 데이터를 그대로 씁니다. MUFKO는 영어·한국어 목록의 모든 페이지를 가져오고,
일부 페이지만 내려오거나 목록이 갑자기 줄면 이전 목록을 유지합니다. 푸시 배포는 캐시와 저장소 중 더 최신 MUFKO 목록을 재사용합니다.
`main`에 코드를 푸시하면 마지막으로 받은 오픈스트리트맵·상가 데이터로 바로 다시 빌드해 약 2분 안에 배포합니다.
상가(상권)정보 원본(약 350MB)은 분기마다 새 판이 나올 때 한 번만 받고 GitHub Actions 캐시에 보관하므로,
`brands.js`에 체인을 추가해도 다시 받지 않고 30초 안에 지점을 다시 뽑습니다.

> "Deploy from a branch" 방식으로도 동작하지만, 그 경우 저장소에 들어 있는 한국 공공데이터만 미리 들어가고
> 그 밖의 지역은 브라우저가 오픈스트리트맵에 실시간으로 조회합니다(조금 느림).

## 데이터

| 출처 | 내용 | 라이선스 |
|---|---|---|
| [MUFKO 공개 식당 목록](https://app.mufko.com/restaurants) ([공개 API](https://api-v2.mufko.com/v1/places?kind=restaurant&limit=100)) | 한국 식당의 이름·좌표·주소·원본 등급. 2026-11-10 수집본 621건. 한국어·영문 이름으로 검색, 상세 화면에 원본 등급과 개별 MUFKO 페이지 표시 | 출처를 명시한 식당의 사실 정보만 사용 (사진·리뷰·설명문 제외) |
| [OpenStreetMap](https://www.openstreetmap.org/copyright) (Overpass API) | 전 세계 `diet:halal=yes/only/limited` 장소와 전 메뉴 채식·비건 식당(`diet:vegan=only`, `diet:vegetarian=only`), 한국의 이슬람 성원·기도실, 채식·비건 메뉴가 있는 식당, 이름·음식 종류로 보아 할랄 가능성이 높은 음식점 (할랄 인증 태그와 할랄 관련 분류도 검색하고, 실시간 검색에서는 이름·브랜드의 할랄 표시와 채식 태그도 확인) | ODbL, © OpenStreetMap contributors |
| [경기관광공사_경기도 무슬림 친화 음식점](https://www.data.go.kr/data/15099378/fileData.do) | 경기도 무슬림 친화 식당 51곳 (주소를 좌표로 변환) | 공공데이터포털 이용허락범위 제한 없음 |
| [경기관광공사_경기도 이슬람 예배당 및 예배소 현황](https://www.data.go.kr/data/15099380/fileData.do) | 경기도 성원·기도소 (정확한 위치를 찾은 곳만) | 이용허락범위 제한 없음 |
| [한국문화정보원_전국 세계 음식점 데이터](https://www.data.go.kr/data/15111398/fileData.do) | 할랄 가능성이 높은 음식 종류의 식당 (미확인으로 표시), 채식 메뉴가 있다고 등록된 식당 | 이용허락범위 제한 없음 |
| [서울특별시_식품안전정보 서비스_먹거리 지도정보 (채식음식점)](https://data.seoul.go.kr/dataList/OA-23126/S/1/datasetView.do) | 서울시 채식 인증 음식점 300곳: 채식전문(전 메뉴)·채식가능(일부 메뉴), 인증 메뉴와 비건·락토·오보 구분 | 이용허락범위 제한 없음 |
| [경기도 수원시_비건메뉴취급업소](https://www.data.go.kr/data/15129222/fileData.do) | 수원시 비건 메뉴 업소 26곳과 대표 비건 메뉴 | 이용허락범위 제한 없음 |
| [소상공인시장진흥공단_상가(상권)정보](https://www.data.go.kr/data/15083033/fileData.do) | `brands.js`에 있는 체인의 전국 지점 위치, 무슬림 국가 음식·채식 식당(상호명), 해산물 식당(업종) (음식점 업종만, 분기마다 갱신, `scripts/lib/registry-food.mjs`) | 이용허락범위 제한 없음 |
| 각 체인의 공식 메뉴 페이지 | 체인 공통 메뉴 가운데 고기 없는 메뉴와 식단 구분 (`brands.js`에 확인 날짜와 링크 기록) | 사실 정보, 출처 링크 |
| [한국관광공사 무슬림 친화 식당 가이드](https://english.visitkorea.or.kr/svc/thingsToDo/subMuslimFriendly.do) | 식당 9곳의 위치, 분류, 대표 메뉴 | 사실 정보 요약, 출처 표시 |
| [OpenFreeMap](https://openfreemap.org) | 지도 타일 | © OpenMapTiles, © OpenStreetMap contributors |

같은 식당이 두 출처에 한글 이름과 영문 이름으로 따로 올라온 경우("호지보보" / "Hojibobo Uzbek Restaurant")는 이름을 소리로 비교해 하나로 합칩니다
(`scripts/lib/phonetic.mjs`: 한글을 로마자로 바꾸고 모음과 "레스토랑" 같은 일반 단어를 뺀 뒤 자음 뼈대를 비교, 60m 안·같은 업종일 때만).
오픈스트리트맵에 두 번 등록된 가게(30m 안, 같은 이름이거나 소리가 같은 이름)도 하나로 합칩니다. 위치만으로는 합치지 않습니다(이태원에서는 다른 식당이 3m 간격).

공공데이터는 `scripts/import-kr.mjs`로 내려받아 `data/sources/*.json`에 저장합니다(출처·날짜 포함).
주소만 있는 데이터는 Nominatim·Photon으로 좌표를 찾았고, 건물 단위로 찾지 못한 곳은 앱에 "대략적인 위치"로 표시됩니다.

### 장소 추가·수정하기

- 가장 좋은 방법: [오픈스트리트맵](https://www.openstreetmap.org)에서 식당을 추가하고 `diet:halal=yes`(일부 할랄) 또는 `diet:halal=only`(전부 할랄) 태그를 답니다. 식당 메뉴 주소는 `website:menu`에 추가할 수 있습니다. 인증 기관은 `halal:certification=KMF` 처럼 적습니다. 다음 날 사이트에 반영됩니다.
- 또는 이 저장소의 이슈 양식 **Add a halal place / 할랄 식당 추가**, **Report a problem / 잘못된 정보 신고** 를 사용합니다.
- **프랜차이즈 메뉴 추가**: `assets/js/core/brands.js`에 체인 이름, 상호명 앞부분, 메뉴(이름·영문명·식단), 공식 메뉴 링크와 확인 날짜를 추가하면
  다음 배포 때 전국 지점이 나타납니다(새 체인이 생기면 상가정보를 자동으로 다시 받습니다). 직접 고치기 어렵다면 이슈 양식
  **Add a chain's meat-free dish / 프랜차이즈 비건·채식 메뉴 추가** 를 사용하세요. 확인한 지 6개월이 지난 메뉴는 빌드 로그에 경고가 나옵니다.

## 개발

```bash
npm ci
npm test                       # 단위 테스트 (영업시간 파서, 데이터 정규화, 번역 키, 사이트 구성 등)
npm run build:data:offline     # 한국 공공데이터만으로 data/ 생성 (네트워크 불필요)
npm run build:data             # 오픈스트리트맵 포함 전체 데이터 생성 (Overpass 필요, 수 분 소요)
npm run serve                  # http://localhost:8080
npm run import:kr              # data.go.kr 공공데이터 다시 받기 + 좌표 변환
npm run import:mufko           # MUFKO 전체 페이지 → data/sources/kr-mufko-restaurants.json
npm run import:chains          # 상가(상권)정보(약 350MB)에서 체인 지점 다시 뽑기 → data/sources/kr-chains.json
```

```
index.html, sw.js, manifest.webmanifest   앱 셸 / 서비스 워커 / PWA 설정
assets/js/core/      브라우저와 Node가 함께 쓰는 순수 로직 (정규화, 영업시간, 지도 링크, Overpass)
assets/js/ui/        화면 (지도, 목록·상세, 검색, 가이드, 다국어)
assets/i18n/         번역 (en, ko, ar, id, ms, tr, fr)
assets/vendor/       MapLibre GL JS 5.24.0, RTL 텍스트 플러그인 (라이선스 파일 포함)
data/sources/        한국 공공데이터 및 MUFKO 공개 식당 목록 (가공본)
data/index.json, data/cells/   배포용 데이터 (1°×1° 구역별 파일)
data/search.json              검색을 실행할 때만 받는 전체 식당 검색 데이터
data/stations.json            한국의 기차·지하철역 ("○○역 근처" 표시용, 빌드할 때 생성)
docs/feedback/       식당 등록·투표를 받는 구글 Apps Script (Code.gs)와 설정 방법
scripts/             데이터 빌드·가져오기·배포 조립 스크립트
.github/workflows/   pages.yml (매일 데이터 갱신 + 배포), ci.yml (테스트 + 한국 데이터 빌드)
```

새 언어를 추가하려면 `assets/i18n/en.json`을 복사해 번역하고 `assets/js/core/normalize.js`의 `UI_LANGS`와 `sw.js` 목록에 추가하면 됩니다. `npm test`가 빠진 키를 알려 줍니다.

### 알려진 한계

- MUFKO의 원본 등급을 보존하며 보수적으로 표시합니다. Muslim Certified(인증 플래그 있음)는 할랄 인증, Self Certified는 할랄 메뉴,
  Halal Meat는 일부 할랄, Veggie는 채식 메뉴로 표시합니다. Seafood·Salam 및 새 분류는 할랄 근거가 확인되지 않은 목록 등록으로 안내하며,
  해산물이나 채식 분류만으로 할랄 인증 또는 전 메뉴 채식이라고 판단하지 않습니다. 수집일은 할랄 확인일이 아닙니다.
- 한국의 오픈스트리트맵 할랄 태그는 아직 적습니다. 그래서 공공데이터, "미확인" 후보, 채식·비건 식당을 함께 보여 주며, 미확인 장소와 채식 식당은 필터로 숨길 수 있습니다.
- 한국관광공사의 무슬림 친화 식당 목록은 저작권이 있어 복사하지 않고, 가이드에서 공식 PDF로 연결합니다.
- 한국문화정보원 데이터는 2022년 기준이라 폐업한 곳이 있을 수 있습니다(상세 화면에 기준일 표시).
- 무슬림이 다수인 나라에서는 대부분의 음식이 할랄이라 따로 표시된 곳이 적습니다.
- 코드 라이선스 파일은 아직 없습니다. 공개 저장소로 공유하려면 원하는 라이선스(MIT 등)를 추가하세요. 데이터에는 위 표의 라이선스가 적용됩니다.

---

## English

**Muslimfood** is a fast, static website (GitHub Pages) for finding halal and Muslim-friendly food anywhere in the world, with extra depth for Korea.

- Map + list sorted by distance, "Near me", filters (show, confirmed only, open now, cuisine, category, prayer places)
- Search moves the map on Enter, with no second tap: restaurant and keyword searches ("kebab", "halal", "starbucks") first request the visitor's location and keep it at the map centre; a restaurant name also opens its details. Without location access, the current map is used. An explicit area or station gets a labelled pin and the list becomes "Around ‘Myeongdong’"; "halal gangnam" shows matches around that place; anything else goes to the geocoder and the map jumps to the first hit.
- Layout by screen size: a pull-up list sheet on phones with restaurants on the first screen (tips sit between and below the results), a side panel from 720 px (tablets, phones held sideways), wider panels at 1024 and 1280 px, and larger touch targets on touch devices.
- One restaurant listed in Korean by one source and in Latin letters by another ("호지보보" / "Hojibobo Uzbek Restaurant") is merged by comparing how the names sound (`scripts/lib/phonetic.mjs`), as are shops mapped twice in OpenStreetMap.
- Meat-free dishes read from real menus: the national "Good Price" shop list (about 10,000 eateries with four menu items each, placed through the store registry by address and name) and Yeongdeungpo's multilingual menus (87,000 items) mark about 660 places as having vegetarian dishes and 1,270 as serving fish dishes, with the dish names shown (`scripts/import-menus.mjs`). The default view now shows halal places, then checked meat-free places, then likely ones; "Confirmed only" hides everything not checked.
- Map usability: halal names and markers take priority over vegetarian alternatives when zoomed out, the blue dot follows you with an accuracy circle, a scale bar, list rows and markers highlight each other on hover, a "Show the nearest places" button where the map is empty, instant jumps for long distances and `/` to focus the search box. Use **Find more nearby** to look for additional OpenStreetMap listings around the map centre.
- Every place shows *how we know* it is halal (certified / 100% halal / halal menu / Muslim-friendly list / some halal / not confirmed) and its source and date
- Chains whose standard menu has a meat-free dish appear at every branch in Korea, about 8,100 places: Lotteria (plant-based Miracle Burger), Papa John's (plant-based and cheese pizzas), Subway (Veggie, Egg Mayo), Domino's (cheese pizza), Pizza School, Pizza Maru, Mr. Pizza and 7th Street Pizza (cheese and vegetable pizzas with no meat in their allergen lists), Starbucks (a cream cheese bagel sandwich and a cheese bagel), Salady (dishes marked vegan) and Bonjuk (porridges with no meat, milk or egg in the official allergen list). Shops the store registry misses, such as the Lotteria inside Seoul Station, come from OpenStreetMap. The chains, dishes, official menu links and check dates live in `assets/js/core/brands.js`; branch locations come from the national store registry and refresh each quarter. Halal places stay first in the list
- Kinds of food Muslims can eat, listed in the guide with a "Show on the map" button each: halal-certified and Muslim-run places; food from Muslim countries (about 300 more places found by name in the Korean store registry: halal, kebab, Uzbek, Pakistani, Indonesian, Arab, ...); vegetarian, vegan and temple food; meat-free chain dishes; **seafood** (about 50,000 raw fish, sushi, grilled fish and shellfish restaurants from the registry, with a note on the Hanafi view of shellfish, mirin and meat broth); meat-free Korean dishes, bakeries and halal marts. Seafood restaurants are a separate layer (`data/sea/`), loaded when **Halal + seafood** or **Everything** is chosen in **Show**, or after a search such as "seafood" or "sushi myeongdong". About 28,600 more restaurants whose usual dishes include meat-free ones (pasta, including Italian restaurants by name — trattoria, osteria, risotto, gnocchi — the registry's pasta/steak category without steak or grill names, and Western-food bistros; pizza, salad and poke, Indian and Nepali curry, Mexican, porridge, soybean noodles, bibimbap, tofu, tteokbokki, seafood pancakes) form a second layer (`data/dish/`, "Meat-free dishes likely", not checked one by one), with a note per dish on what to order and what to ask; search "pasta" or "pizza myeongdong"
- Vegetarian and vegan places as a fallback when there is no halal option nearby: square leaf markers (filled = whole menu meat-free, outlined = some dishes), with certified dishes and their diet labels (vegan, lacto, ovo) from Seoul City, Suwon City and OpenStreetMap. A **Show** filter switches between halal + vegetarian, halal only and vegetarian only
- Korea: Naver Map and Kakao Map directions first, Korean public datasets, mosques and prayer rooms, a guide to Korean dishes that usually contain pork or alcohol, key Korean phrases with audio, and a card to show restaurant staff (Korean, Japanese, Chinese, English, French)
- Places in Korea say which railway or subway station is within 600 m ("Near Yeoksam Stn."); outside the Korean UI, chain branches read "Starbucks · 역삼역점" so branches can be told apart and matched to the sign
- A first-visit key to the markers, an **Add a restaurant** form for owners and visitors (no GitHub account needed) and an **Is this information right?** vote on every place, both stored in a Google Sheet you own ([setup](docs/feedback/README.md))
- 7 UI languages (en, ko, ar with RTL, id, ms, tr, fr), localized map labels, dark mode, installable PWA with offline support, no cookies or ads

**Settings** (`assets/js/config.js`): `ANALYTICS.goatcounter` turns on cookie-free, anonymous counts with GoatCounter (main KPI: `directions/<app>` clicks; also `view/…`, `search/none`, `vote/…`, `owner-form/sent`; Do Not Track is respected). `FEEDBACK_URL` is the Apps Script web app for the form and votes. Both are off when empty.

**Deploy:** merge to `main`, then set *Settings → Pages → Source* to **GitHub Actions**. A push deploys in about two minutes from the last downloads; the daily run refreshes OpenStreetMap and, once a quarter, the Korean store registry.

**Contribute data:** add the place on OpenStreetMap with `diet:halal=yes|only` (it shows up within a day), or open an issue with the *Add a halal place* form.

Data © OpenStreetMap contributors (ODbL); Korean public data from data.go.kr (no usage restrictions); map tiles by OpenFreeMap / OpenMapTiles.
