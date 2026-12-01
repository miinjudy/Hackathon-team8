# 나란히 (NARANHI)

사용자의 이동 선호와 당일 상태를 반영한 **개인 맞춤형 보행 경로 추천 웹 서비스**입니다.

**🏆 덕성여자대학교 2026 디지털소프트웨어공학부 해커톤 (DEV:ON) 대상 · 2026.11.07**

- **기간:** 프로젝트 2026.10.28–11.07 · 실제 서비스 개발 2026.11.02–11.07
- **팀:** 경로당(5명) — 기획·디자인 1명, 프론트엔드 2명, 백엔드 2명
- **Demo:** [나란히 체험하기](https://naranhi.onrender.com/profile.html) · Render
- **Repository:** [miinjudy/Hackathon-team8](https://github.com/miinjudy/Hackathon-team8)

## Demo | 서비스 화면

프로필 설정 → 이동 상태 입력·확인 → 경로 비교 → 상세 지도 순서로 이용합니다. 아래는 **덕성여대 정문 → 기숙사**를 선택한 로컬 실행 화면입니다. 결과는 맞춤 경로 **933m**, 상세 지도·경사 그림은 선택한 대안 경로 **1,059.9m**입니다.

<table>
  <tr>
    <td width="33%" valign="top"><strong>1. 프로필 설정</strong><br><img src="docs/images/gate-dorm-profile.png" alt="계단·급경사 회피 등 이동 프로필 설정" width="260"></td>
    <td width="33%" valign="top"><strong>2. 이동 상태 입력</strong><br><img src="docs/images/gate-dorm-input.png" alt="정문에서 기숙사까지 장소와 캐리어·계단 회피 상태 입력" width="260"></td>
    <td width="33%" valign="top"><strong>3. 사용자 확인</strong><br><img src="docs/images/gate-dorm-confirmation.png" alt="규칙 기반 해석 결과를 확인하고 적용하는 화면" width="260"></td>
  </tr>
  <tr>
    <td width="33%" valign="top"><strong>4. 경로 비교</strong><br><img src="docs/images/gate-dorm-results.png" alt="정문에서 기숙사까지 맞춤 경로 933m와 대안의 거리 차이" width="260"></td>
    <td width="33%" valign="top"><strong>5. 상세 지도 · 대안 경로</strong><br><img src="docs/images/gate-dorm-map-route-2.png" alt="정문에서 기숙사까지 대안 경로 1059.9m와 OpenStreetMap 출처 표시" width="260"></td>
    <td width="33%" valign="top"><strong>6. 경사 추정값 비교</strong><br><img src="docs/images/gate-dorm-slope-comparison.png" alt="보행자와 삼각형으로 확인된 구간의 경사 추정값을 비교하는 그림" width="260"></td>
  </tr>
</table>

최종 발표에서도 정문 → 기숙사 경로와 보행자 경사 그림을 시연했습니다. 스크린샷의 경사 수치는 확인된 구간의 DEM 추정값입니다.

지도·경로의 OSM 데이터 출처는 © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)이며, OSM 기반 보행 데이터베이스와 파생 경사 인덱스는 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)에 따라 제공합니다. 전체 JSON의 고정 버전 다운로드는 [데이터 고지](backend/DATA_NOTICE.md)에 안내했습니다. 지도 화면의 출처와 갤러리 공통 고지를 유지하며, 기존 이미지 6장은 그대로 사용합니다. DEM·시설 관찰 정보의 확인 범위는 [데이터 출처 문서](docs/DATA_SOURCES.md)에서 구분합니다.

## Overview | 프로젝트 개요

캐리어·유모차·통증·피로도에 따라 같은 길의 이동 부담도 달라집니다. 나란히는 경로당 5명이 함께 개발한 해커톤 MVP로, 거리와 이동 조건, 데이터의 불확실성을 함께 보여줍니다. 서울 도봉구 쌍문동 일대를 대상으로 개발했으며, 최종 서비스 통합(P11)까지 발표 전에 완료했습니다.

## Key Features | 주요 기능

- **이동 프로필:** 계단·급경사·횡단 구간 회피와 편안한 길 선호 설정
- **상태 해석·확인:** 캐리어·유모차·다리 부상·피곤함·계단 회피·우회 허용을 규칙으로 해석하고 사용자가 확인·수정
- **경로 추천·비교:** 맞춤 경로와 거리 기준 경로·대안 1~3개, 거리·계단·경사 확인율·미확인 정보 안내
- **지도·보조 정보:** SVG 미리보기, Leaflet 경로선, 보행자 경사 비교 그림, 휴식 공간 후보 4곳, GPS 현재 위치 표시

## Tech Stack | 기술 스택

| 구분 | 기술 |
|---|---|
| Backend | Python, FastAPI, Uvicorn, Pydantic v2, NetworkX |
| Frontend | HTML, CSS, Vanilla JavaScript, Leaflet 1.9.4, Geolocation API |
| Data & State | JSON — 노드 1,030개·방향별 간선 2,956개, localStorage, sessionStorage |
| Team Data Preprocessing | OSMnx 2.1.1, Rasterio, PyProj, Shapely, NumPy |
| Testing | Python unittest, Node.js 기본 테스트, Playwright·Chrome |
| Collaboration | Git, GitHub |
| Deployment | Render |

팀은 2026.11.04 OSMnx 2.1.1로 쌍문동 보행 그래프를 생성했습니다. 담당자 확인에 따르면 [국토정보플랫폼](https://map.ngii.go.kr/ms/map/NlipMap.do)의 공개 DEM에서 **2025년 성동 37705**를 선택해 받은 `37705.img`를 사용했습니다. 180m 이상 구간에서 약 90m 간격으로 고도를 샘플링했습니다. [공식 상품 페이지](https://www.data.go.kr/data/15059920/fileData.do)의 일반 조건과 담당자가 확인한 규격·취득 경로는 [데이터 출처 문서](docs/DATA_SOURCES.md)에서 구분합니다.

전처리 도구는 별도 오프라인 작업에 사용했으며, 현재 앱 실행 의존성은 [backend/requirements.txt](backend/requirements.txt)에 정의되어 있습니다.

## Architecture | 시스템 구조

```mermaid
flowchart LR
    UI["Browser · HTML/CSS/JavaScript"]
    Store["localStorage: 프로필<br/>sessionStorage: 승인 상태·경로"]
    subgraph Server["FastAPI · 동일 출처"]
        Web["web.py · HTML /static"]
        Routes["POST /api/routes<br/>Pydantic 검증"]
        Engine["route_service_v02.py<br/>NetworkX 경로 탐색"]
        Parse["POST /api/conditions/parse<br/>규칙 기반 파서"]
        Rest["GET /api/rest-spots<br/>정적 자료 검증"]
    end
    Graph[("nodes.json · edges.json")]
    Spots[("manual_rest_spots.json")]
    Map["Leaflet CDN · OSM 타일"]
    GPS["브라우저 Geolocation API"]
    UI --> Web
    UI -->|fetch| Routes
    Routes --> Engine
    Engine --> Graph
    UI -->|fetch| Parse
    UI -->|fetch| Rest
    Rest --> Spots
    UI <--> Store
    UI --> Map
    GPS -->|사용자 요청 후 현재 위치| UI
```

서버 DB 없이 FastAPI 한 서버가 화면과 API를 제공합니다. 지도와 위치 표시는 브라우저에서 처리합니다.

## Team Roles & Collaboration | 팀 역할과 협업

이 저장소는 5명이 함께 개발한 공동 프로젝트입니다. 주요 담당 영역은 다음과 같으며, 기능별 피드백·수정·통합은 영역을 넘어 협업했습니다.

| 영역 | 인원 | 주요 역할 |
|---|---:|---|
| 기획·디자인 | 1명 | 서비스 기획, 화면과 사용 흐름 설계 |
| 프론트엔드 | 2명 | 프로필·상태 확인·결과·지도 화면 및 시각화 UI 구현 |
| 백엔드 | 2명 | 보행 경로 탐색, FastAPI API, 요청·응답 검증, 상태 분석 구현 |

Git/GitHub의 기능 브랜치와 PR을 활용하고 화면·API 계약을 함께 조정했습니다. 팀 데이터 전처리 결과를 서비스에 연결하고 지도·쉼터·GPS·경사 비교를 통합했으며, 자동화 검사·현장 확인·배포·발표를 협업으로 진행했습니다.

## Technical Implementation | 핵심 구현

- **API 계약:** 알 수 없는 필드·잘못된 자료형·좌표를 거부하고 일관된 오류 형식으로 응답합니다.
- **사용자 확인과 데이터 표현:** 브라우저에서 사용자가 확인·수정한 이동 상태를 경로 API에 전달합니다. 이 확인은 프론트엔드 흐름이며 경로 API가 별도 승인 증명을 검증하거나 승인을 강제하지는 않습니다. 파서의 미확정 항목 생략, 경로 지표의 `null`, 미지정 조건의 기본값 `false`를 구분하며 모호한 상태와 미확인 지표를 자동 확정하지 않습니다.
- **지도 연동:** `[lng, lat]`를 Leaflet의 `[lat, lng]`로 변환하고 경로 ID를 결과·상세 화면에 유지합니다. 지도 자원 실패 시에도 지표와 안내를 제공합니다.

## Testing & Validation | 검증

서비스 기준은 **main `7d934a6`**입니다. 브라우저 검사는 최종 UI에 맞게 기대값을 갱신한 뒤 실행했습니다.

| 검증 | 결과 |
|---|---|
| Python unittest | 65/65 통과 |
| JavaScript 경로 설명 / 경사 비교 | 54/54 · 5/5 통과 |
| Playwright 기존 검사 | 18/18 통과 |
| 별도 API·HTML·정적 리소스 검사 | 이전 단계 42/42 통과 — 정규 테스트 수와 합산하지 않음 |

**API 사례:** 기존 계단 테스트 구간에서 다음 계산 결과를 확인했습니다. 실제 거리 실측값은 아닙니다.

| 이동 조건 | API 경로 거리 | 확인된 계단 |
|---|---:|---:|
| 계단 허용 | 71.6m | 1구간 |
| 계단 차단 | 109.8m | 0구간 |

**현장 확인:** 팀은 같은 출발지·목적지에서 조건을 바꾸어 추천 경로를 비교하고, 직접 걸으며 지형·경사 특성을 확인했습니다. 정밀 경사 실측이나 정량적 정확도 평가는 수행하지 않았습니다.

테스트 환경·실행 명령·UI 기대값 갱신 근거와 추가 검사 기록은 [백엔드 문서](backend/README.md)에 정리했습니다. 위 결과는 로컬 검증이며 배포 서비스 가용성 평가를 포함하지 않습니다.

## Challenges & Limitations | 한계

- **지원 범위:** 제한된 지역과 고정 시연 장소 4곳을 지원하며 자유 주소 검색은 제공하지 않습니다.
- **데이터 부족:** 90m DEM 기반 경사 추정값은 방향별 간선 2,956개 중 80개에 있습니다. 계단·경사·단차 등 미확인 정보가 있어 무장애·보행 안전을 보장하지 않습니다.
- **휴식 공간:** 이용 가능성과 접근성이 미검증인 후보입니다. 추가 모바일 검사에서 마커 중첩으로 클릭이 차단돼 전체 팝업 검증은 미완료입니다.
- **GPS:** 현재 위치 표시 기능이며 턴바이턴 내비게이션이 아닙니다. 모의 위치의 최초 표시는 확인했지만 갱신 검사는 timeout으로 중단됐고 원인은 미확정입니다. 재중심·중지의 동적 검증도 남아 있습니다.
- **출처·이용 범위:** DEM 선택 항목·수집 경로와 공식 일반 조건을 기록하고, OSM 고지와 전체 데이터 다운로드를 제공합니다. 네이버지도 거리뷰에서 수동 기록한 시설물 정보의 명시적 재이용 허락은 확인하지 못했으며, 출처 기록과 추가 조건 확인을 계속합니다.

## How to Run | 로컬 실행

Python 3.12를 `python`으로 호출할 수 있는 Windows PowerShell에서 저장소 루트를 기준으로 실행합니다. 기존 가상환경이 있으면 생성은 생략합니다.

```powershell
python --version
python -m venv backend/.venv
.\backend\.venv\Scripts\python.exe -m pip install --index-url https://pypi.org/simple -r backend/requirements.txt
.\backend\.venv\Scripts\python.exe -m pip check
.\backend\.venv\Scripts\python.exe -B -m uvicorn main:app --app-dir backend --host 127.0.0.1 --port 8000
```

화면: `http://127.0.0.1:8000/` · API 문서: `http://127.0.0.1:8000/docs` · 종료: `Ctrl+C`

별도 프론트 빌드나 Node.js는 앱 실행에 필요하지 않습니다. 지도 CDN·타일에는 인터넷이, 위치 표시에는 보안 컨텍스트와 권한이 필요합니다. 의존성 버전 범위와 테스트 준비 방법은 [백엔드 문서](backend/README.md)를 참고하세요.

## Data Sources & Licenses | 출처와 이용 조건

보행 네트워크의 지도 데이터 출처는 **© OpenStreetMap contributors**이며, [공식 저작권 안내](https://www.openstreetmap.org/copyright)와 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) 조건을 따릅니다. 데이터베이스의 이용 조건과 서비스 소스코드의 라이선스 적용 범위는 구분하며, ODbL을 소스코드 전체의 라이선스로 표시하지 않습니다.

팀원 코드 공개 동의를 확보했고 SVG·아이콘·보행자 그림은 팀 자체 제작으로 확인했습니다. Leaflet 1.9.4는 BSD 2-Clause 조건을 따릅니다. 공식 DEM 상품은 IMG·무료·이용허락범위 제한 없음으로 안내하며, 담당자의 **2025년 성동 37705** 선택 확인과 공식 페이지에서 독립 확인한 일반 조건은 구분합니다.

꽃동네어린이공원의 대표 좌표는 OSM GeoJSON·Shapely `representative_point()`에서, 벤치 2개·그네 2개 기록은 네이버지도 거리뷰의 육안 관찰·수동 입력에서 왔습니다. 거리뷰 원본 이미지의 삽입이나 네이버 정보의 자동·대량 수집이 아니며, 명시적 재이용 허락을 확인한 것은 아닙니다. 기존 쉼터 데이터와 기능은 유지합니다.

`nodes.json`·`edges.json`과 화면용 경사 인덱스의 전체 파일은 고정 커밋으로 무료 제공하며 익명 다운로드와 버전 일치를 확인했습니다. 취득·관찰 기록의 추가 보완과 실제 공개 중단 사유를 구분하며, 현재 확인 범위에서 저장소 전체의 비공개 전환이나 서비스 중단을 요구할 구체적인 근거는 발견하지 못했습니다.

공식 출처·공개 유지 판단·남은 보완 사항은 [docs/DATA_SOURCES.md](docs/DATA_SOURCES.md), 데이터별 출처와 라이선스 고지는 [backend/DATA_NOTICE.md](backend/DATA_NOTICE.md)에 정리했습니다. 확인하지 않은 권리를 허가 완료로 표시하지 않으며, 저장소 전체에 단일 라이선스를 부여하지 않았습니다.
