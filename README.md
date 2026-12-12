# 구리시 생활정보 — `guri`

경기도 구리시(교문동·수택동·인창동·동구동·갈매동·아천동·토평동·사노동) 생활정보를 한 장에 모은 정적 사이트입니다.
`seosan-info` 지역 생활정보 사이트 공통 구조(9개 탭 · 2026-12-12 슬림화 UI)를 그대로 따릅니다.

- 주소(개통 후): `https://seosan-info.github.io/guri/`
- 상단 허브: `/gyeonggi/?me=1` (경기도 통합생활정보)
- 맨 위 띠배너: `https://seosan-info.github.io/hotdeal/` (`data-hotdeal-topbar="1"`)

## 탭과 수록량 (2026-12-13 기준)

| 탭 | 수량 | 출처 |
|---|---|---|
| 🏥 병의원·약국 | 476곳 (약국 114 · 치과 101 · 한의원·한방 74 … / 🌙야간진료 50 · 🗓일·공휴일 83) | 카카오맵 구리시 전수(489 수집) + 건강보험심사평가원·E-Gen·카카오 진료시간 교차 |
| 🛒 마트·편의 | 400곳 (편의점 174 · 동네마트·식자재 201 · 대형마트·슈퍼 12 · 전통시장 7 · 생활·편의 6) | 카카오맵 + 구리시 조례(매월 둘째·넷째 수요일 의무휴업) |
| 💪 운동·체육 | 325곳 (헬스 95 · 골프 90 · 태권도·무예 55 · 요가·필라테스 51 · 공공체육 34) | 카카오맵 |
| 🛝 놀이터·키즈 | 88곳 (근린공원·놀이터 81 · 키즈카페 7) | 카카오맵 |
| 🚗 나들이 | 946곳 (1시간 673 · 1~2시간 226 · 2~3시간 47) | 카카오맵 여행 카테고리 + OSRM 실제 도로 소요시간(구리시청 출발) |
| 🎉 축제·공연 | 8건 (공연 6 · 축제·행사 2) | 구리문화재단(구리아트홀·갤러리) 공식 일정 + KOPIS 공연 정보 + 구리시 문화행사 |
| 🎁 내주변할인 | 59개 브랜드 · 256개 지점 | 브랜드 공식 2026년 12월 이벤트 + 카카오맵 구리 매장 |
| 🚌 버스노선표 | 13개 노선 · 1,035개 정류장 | 국토교통부 TAGO(구리시 `31120`) 노선 + 경기버스정보 공개자료(정류장 순서·좌표) |
| 🔥 실시간핫딜 | 12카드 | `hotdeal/deals.json` 실시간 연동 |

## 파일

- `index.html` — 빌드 산출물(데이터 내장, 1.6MB)
- `index.template.html` — 템플릿(`const DATA = __DATA__;` 자리 표시자)
- `data-clinic.js` — 병의원·약국 분리 데이터(`window.GURI_CLINIC`)
- `routes.json` — 노선·정류장(노선도 모달)
- `guide/` — 탭별·동별 정적 SEO 페이지 17쪽(동 7곳), `sitemap.xml`(18 URL: 루트+17), `robots.txt`
- `banner.jpg` · `og.jpg` — 동구릉과 구리한강시민공원 수채화풍 일러스트(생성 이미지)
- `sw.js` · `manifest.json` · 아이콘 — 홈 화면 추가용
- `tools/gen_guide.py` — `index.html`의 `DATA`를 읽어 `guide/`와 `sitemap.xml`을 다시 만든다

## 빌드 (로컬 작업 폴더 `/workspace/gr`)

```bash
python3 build/clinic_harvest.py 0 28 20     # 병의원·약국 수집(카카오 검색)
python3 build/panel_fetch.py                # 진료시간 패널(심평원·E-Gen)
python3 build/clinic_build.py               # → guri/data-clinic.js
python3 build/cat_harvest.py mart big,small,market,cvs,life
python3 build/cat_harvest.py fit public,gym,yoga,golf,martial
python3 build/cat_harvest.py park play,kids
python3 build/tour_harvest.py 0 70          # 나들이 후보
python3 build/kids_build.py                 # OSRM 3시간 이내 선별
python3 build/kids_curate_gr.py             # 대표 명소 보강(동구릉·구리한강시민공원 등)
python3 build/events_build_gr.py            # → raw/events_final.json
python3 build/deals_harvest.py 0 70         # 할인 브랜드 매장
python3 build/routes_gbis.py                # → guri/routes.json
python3 build/data_build.py                 # → guri/index.html
cd guri && python3 tools/gen_guide.py       # → guide/ · sitemap.xml
```

## 원칙

- 개인 휴대전화(010)·개인 이메일·API 키는 페이지에 넣지 않는다(빌드 단계에서 제거). 약국·의원 전화가 010이면 번호를 비운다(2026-12-13).
- 나들이 탭에는 `무료주차` 필터·태그·문구를 넣지 않는다(확인되지 않은 정보 금지).
- 대형마트 의무휴업은 구리시 조례(매월 둘째·넷째 수요일, 공휴일과 겹치면 조정) 기준으로 표기한다.
- 지난 일정은 자동으로 숨긴다(종료일 < 오늘). 종료일이 2027-03-01 이후인 일정은 싣지 않는다(2027-03-01 포함 제외).
- 구리시는 자치구가 없어 동네 필터를 법정동(교문·수택·인창·동구동·갈매·아천·토평·사노)으로 둔다.
