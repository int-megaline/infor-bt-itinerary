# APSSE Business Trip Itinerary

Megaline APSSE 조선소 출장(2026.12.08 ~ 12.10, 중국 안후이성 허페이 · 퉁링) 여정 정보 웹사이트 · PWA.

게시 주소: https://int-megaline.github.io/infor-bt-itinerary/

## 파일 구성
| 파일 | 역할 |
|---|---|
| `index.html` | 페이지 골격 (섹션, 내비게이션, PWA 메타태그) |
| `styles.css` | 라이트/다크 테마, 반응형 레이아웃 |
| `data.js` | 여정 데이터 (원본: Google Sheets "업데이트 R02") — **일정 변경 시 이 파일만 수정** |
| `app.js` | 렌더링, D-Day, 듀얼 시계, 진행 일정 하이라이트, 체크리스트, PWA 설치 |
| `manifest.json` | PWA 앱 정보 (이름, 아이콘, 테마 색상) |
| `sw.js` | 서비스워커 — 오프라인 캐시 |
| `images/` | 숙소 · 조선소 사진 |
| `icons/` | 파비콘 및 앱 아이콘 (SVG 원본 + PNG 192/512/maskable/apple-touch) |

## PWA 설치
- Android / PC Chrome · Edge: 상단 `앱 설치` 버튼 또는 주소창 설치 아이콘
- iPhone / iPad Safari: 공유 → 홈 화면에 추가 (사이트 상단 안내 카드 표시)
- 한 번 열어 두면 중국 현지 등 네트워크가 불안정해도 저장된 내용으로 열람 가능

## 업데이트 배포 시 주의
- `data.js` 등 파일 수정 후 **`sw.js`의 `VERSION` 값을 올려서** 커밋할 것 (예: `apsse-trip-v20` → `v21`, `index.html`의 `?v=` 값도 함께 변경)
- 페이지와 `data.js`는 네트워크 우선이라 온라인 상태에서는 바로 반영됨
- CSS · JS도 네트워크 우선이며, 새 서비스워커 적용 시 페이지가 1회 자동 새로고침됨

## 참고
- 중국 현지 접속 고려: 외부 웹폰트 · CDN 미사용, 지도 링크는 Google 지도 + Amap(高德) 병행
- 테마 설정은 각 기기 브라우저(localStorage)에만 저장됨 · 점검 체크 상태는 메모와 함께 Firebase로 공유됨 (`memos/check__{id}`)

## 특이사항 메모 공유 (Firebase)
- 중국 사전 입국신고 QR 이미지는 저장소에 두지 않고 Firestore `memos/qr__{정준택=chung, 남상태=nam, 최진욱=choi}` 문서(`img` data URL)에만 보관 — 로그인 사용자만 열람, 표시 후 기기 캐시
- 기타 탭 카드별 메모는 메가라인 Firebase 프로젝트(`megaline-htv-market-report`)의 Firestore에 저장되어 출장자 간 실시간 공유됨
- 저장 위치: `bt_itinerary/apsse-2026-12/memos/{카드키}` (text · label · by · at)
- 로그인: 기존 메가라인 대시보드 계정(Firebase Auth 이메일/비밀번호). 미로그인 · 오프라인 · 중국 현지망에서는 기기에 저장 후 연결 시 자동 업로드
- 최초 1회 콘솔 설정 필요
  1. Firestore Database 생성 여부 확인 (없으면 생성)
  2. Firestore 규칙에 `firestore.rules.txt`의 match 블록 추가
  3. Authentication → Settings → 승인된 도메인에 `int-megaline.github.io` 추가
  4. 출장자 계정이 없으면 Authentication → Users 에서 추가
