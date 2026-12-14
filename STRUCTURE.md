# STRUCTURE — heywaxing-sample (헤이뷰티 HEY BEAUTY)

배포: https://heywaxing-sample.lgt3232.workers.dev/ (Cloudflare Workers · 정적 자산)

## 파일
| 파일 | 역할 | 배포 |
|---|---|---|
| index.html | 단일 페이지(CSS · JS 인라인) · 방향성 A 「Gray Film」 | ✅ |
| hw-crumple-v01.webp | 구겨진 비닐 질감 배경 1200×1600(빌더 코드 생성 · 회색 126–148 중성) | ✅ |
| hw-room-v01.webp | 관리실 960×1200 (img 464298203 · 오른쪽 4:5 크롭 · 주황 깃발 포함) | ✅ |
| hw-hi-v01.webp | 입구 「Hi」 벽 900×900 (img 625673058) | ✅ |
| hw-jakarta-i-v01.woff2 | Plus Jakarta Sans Italic 700 · ASCII 서브셋(영문 제목) | ✅ |
| hw-jakarta-v01.woff2 | Plus Jakarta Sans 300–700 · ASCII 서브셋(작은 영문) | ✅ |
| hw-pretendard-v01.woff2 | Pretendard 400–700 서브셋(화면 글자 + ASCII 전부 · R-99) | ✅ |
| og-hw-v01.jpg | 공유 이미지 1200×630 | ✅ |
| favicon-hw-v01.png | 파비콘 180×180(회색 · 흰 H · 주황 점) | ✅ |
| wrangler.toml | name = heywaxing-sample | 설정 |
| .assetsignore | .git · 문서 · img/ · _old 제외 | 설정 |
| CHANGELOG.md · STRUCTURE.md | 문서(배포 제외) | ❌ |
| img/ | 사장님 원본 이미지 · _원문.md (배포 제외) | ❌ |

## 페이지 구조
.film(고정 비닐 질감 · z-index -1) → 헤더(sticky · 짙은 반투명 · HEY BEAUTY. · 카톡 예약 · 상담) → 히어로(왼쪽 정렬 큰 흰 이탤릭 HEY / BEAUTY · 알약 태그) → #hello(소개 + Hi 사진) → #sugaring(2줄 목록) → #care(3칸 · 선 구분 · 카드 없음) → #menu(행 목록) → #room(사진 + 태그) → #visit(정보 · 구글 지도 흑백) → 푸터(짙은 회색) → 모바일 하단 바(카톡 예약 · 상담 주황 · 네이버 플레이스 · 전화)

## 토큰
gray #888888(바탕) · white(큰 영문 제목만) · ink #111111(본문 · 버튼 글자) · orange #ED552C(주 버튼 · 점) · dark #2B2B2B(푸터 · 하단 바) · 선 rgba(255,255,255,.6) · 모서리 2px(알약 태그 999px 예외)
