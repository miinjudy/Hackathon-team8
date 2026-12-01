# 나란히 백엔드 · Backend API

FastAPI가 경로 추천·이동 상태 분석·휴식 공간 후보 API와 HTML·정적 파일을 같은 출처에서 제공합니다. 프로젝트 소개, 팀 역할과 협업, Demo는 [루트 README](../README.md)를 참고하세요.

## 실행 · Run

모든 명령은 **저장소 루트**의 Windows PowerShell에서 실행합니다. Python 3.12가 PATH에 준비되어 있어야 합니다. 실제 검증 환경은 Python **3.12.14**이며, 다른 Python 버전 전체를 검증한 것은 아닙니다.

```powershell
python --version
python -m venv backend/.venv
.\backend\.venv\Scripts\python.exe -m pip install --index-url https://pypi.org/simple -r backend/requirements.txt
.\backend\.venv\Scripts\python.exe -m pip check
.\backend\.venv\Scripts\python.exe -B -m uvicorn main:app --app-dir backend --host 127.0.0.1 --port 8000
```

이미 `backend/.venv`가 있으면 가상환경 생성은 생략합니다. 활성화나 PowerShell 실행 정책 변경은 필요하지 않습니다. 서버는 로컬 `127.0.0.1`에만 바인딩하며, 종료할 때는 서버 터미널에서 `Ctrl+C`를 누릅니다. 포트가 사용 중이면 기존 프로세스를 확인하고 다른 로컬 포트를 선택하세요.

- 웹: <http://127.0.0.1:8000/>
- Swagger UI: <http://127.0.0.1:8000/docs>
- OpenAPI: <http://127.0.0.1:8000/openapi.json>

검증 당시 설치 버전은 아래 [검증 환경](#검증-환경--environment)에 기록했습니다. `requirements.txt`는 버전 범위를 사용하므로 이후 설치 결과는 달라질 수 있습니다.

앱 실행 의존성은 FastAPI·Uvicorn·Pydantic·NetworkX입니다. OSMnx·Rasterio·PyProj·Shapely는 팀의 별도 데이터 수집·전처리 기술이며 현재 앱 실행 의존성이 아닙니다. Node.js는 Python 서버 실행에 필요하지 않습니다.

## API 목록 · Endpoints

| Method | Path | 기능 |
|---|---|---|
| GET | `/health` | 서버 생존 응답 |
| POST | `/api/routes` | 이동 조건을 반영한 보행 경로 1~3개 추천 |
| POST | `/api/conditions/parse` | 문장을 규칙 기반 이동 상태로 해석 |
| GET | `/api/rest-spots` | 정적 휴식 공간 후보 4곳 제공 |

`/`는 `/home.html`로 307 이동합니다. 서버는 `profile`, `home`, `result`, `route`, `check`의 HTML과 `/static` 자원을 제공합니다. `/health`의 200 응답만으로 그래프 데이터·지도·모든 기능의 정상 동작을 판정할 수는 없습니다.

두 번째 PowerShell 터미널에서 서버를 확인할 수 있습니다.

```powershell
Invoke-RestMethod http://127.0.0.1:8000/health
(Invoke-WebRequest http://127.0.0.1:8000/docs -UseBasicParsing).StatusCode
```

### 경로 추천 · `POST /api/routes`

```powershell
$routeBody = @{
    start = @{ lat = 37.6517; lng = 127.0149 }
    end = @{ lat = 37.6526; lng = 127.0174 }
    profile = @{ stairs = 'avoid' }
    today = @{ suitcase = $true }
} | ConvertTo-Json -Depth 6

Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8000/api/routes `
    -ContentType 'application/json' -Body $routeBody |
    ConvertTo-Json -Depth 8
```

| 요청 필드 | 계약 |
|---|---|
| `start`, `end` | 필수. 숫자 `lat`·`lng`를 가진 WGS84 좌표 객체 |
| `profile.stairs` | 필수. `allowed`, `avoid`, `blocked` |
| `profile.detourAllowed`, `gentleSlope`, `comfortFirst` | 선택 Boolean, 기본 `false` |
| `profile.crosswalks` | 선택. `allowed` 또는 `avoid`, 기본 `allowed` |
| `today` | 선택 객체 또는 `null`. 생략된 상태는 `false` |
| `today`의 상태 | `suitcase`, `tired`, `stroller`, `injuredLeg`, `avoidStairs`, `allowDetour` |
| `clientId` | 선택 문자열 또는 `null`. 사용자 프로필·이력을 서버 DB에 저장하지 않음 |

위도는 −90~90, 경도는 −180~180 범위입니다. 알 수 없는 필드, 비정상 숫자, 문자열·숫자를 Boolean으로 전달한 요청은 거부합니다. 프론트 프로필 UI의 계단 선택은 `allowed/avoid`이며, API의 `blocked`와 제공 범위가 다릅니다.

성공 응답은 `requestId`, `routes`, `sameRoute`, `warnings`를 포함합니다.

| 경로 필드 | 해석 |
|---|---|
| `id`, `label` | 반환된 경로 식별자·이름. 화면 역할을 배열 순서만으로 추정하지 않음 |
| `distanceM` | 보행 네트워크 구간 길이 합(m) |
| `ascentM`, `maxSlopePercent`, `crosswalkCount` | 필드는 존재하며 미확인 시 `null` |
| `gradeCoveragePercent` | 경사 정보가 확인 가능한 구간의 거리 비율(0~100%). 경사율과 다름 |
| `stairsCount` | 확인된 계단 **구간 수** |
| `coordinates` | `[lng, lat]` 순서의 좌표 목록 |
| `reason`, `warnings` | 추천 이유·경로별 주의사항. 최상위 경고와 함께 표시 |

`sameRoute`는 맞춤 경로와 거리 기준 경로의 간선 목록이 같은지 나타냅니다. `true`여도 다른 대안 경로가 함께 반환될 수 있습니다. 현재 API는 소요시간을 제공하지 않습니다.

입력 위치는 최근접 보행 노드에 연결하며 허용 거리는 250m입니다. 입력 지점과 해당 노드 사이의 실제 접근 동선은 별도 검증 대상이고, 그 직선거리를 경로 거리에 임의로 더하지 않습니다. `stairs:"blocked"` 또는 유모차 상태이면 확인된 계단을 탐색에서 제외합니다. `detourAllowed:false`는 모든 우회를 금지한다는 뜻이 아닙니다.

### 이동 상태 분석 · `POST /api/conditions/parse`

```powershell
$conditionBody = @{ text = '캐리어가 있고 다리가 아파요. 조금 돌아가도 괜찮아요.' } |
    ConvertTo-Json

Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8000/api/conditions/parse `
    -ContentType 'application/json; charset=utf-8' `
    -Body ([System.Text.Encoding]::UTF8.GetBytes($conditionBody)) |
    ConvertTo-Json -Depth 6
```

- 공백 문자를 제외한 1~500자 문장을 정규식·문맥 규칙으로 해석합니다. LLM을 호출하지 않습니다.
- 응답은 부분 객체 `today`, `recognizedTerms`, `warnings`, `requiresConfirmation:true`, `parserMethod:"rules"`입니다.
- 명시적 부정은 해당 상태의 `false`로 반환합니다. 미인식·모호·상충 상태는 해당 키를 생략하고 경고합니다. 이는 경로 지표의 `null`이나 경로 요청에서 미지정 상태에 적용하는 `false` 기본값과 다릅니다.
- 원문을 저장하지 않으며, 인식하지 못한 문장은 `today:{}`와 경고를 담은 200 응답일 수 있습니다.
- 프론트는 결과를 확인·수정받은 뒤 승인한 상태만 경로 API에 전달합니다. 사용자 확인은 브라우저 UI 흐름이며, 경로 API가 별도 승인 증명을 검증하거나 승인을 강제하지는 않습니다. 분석 API 자체는 경로를 계산하거나 프로필을 변경하지 않습니다.

### 휴식 공간 후보 · `GET /api/rest-spots`

```powershell
Invoke-RestMethod http://127.0.0.1:8000/api/rest-spots | ConvertTo-Json -Depth 8
```

`backend/data/manual_rest_spots.json`을 매 요청 읽고 검증하여 `restSpots`, `dataSource`, `warnings`를 반환합니다. 실행 시 외부 시설 검색 API를 호출하지 않습니다.

후보에는 이름·대표 좌표·시설 종류·확인 방식·벤치 수·설명이 포함됩니다. 현재 네 후보의 `accessibilityVerified`는 모두 `false`이며, 이는 접근 불가가 아닌 **접근성 미검증**입니다. `benchCount:null`도 벤치 부재를 뜻하지 않습니다. 설명 속 거리는 특정 시연 경로 기준의 직선거리로, 현재 경로의 보행 접근거리·우회거리로 사용할 수 없습니다.

## 오류 계약 · Errors

오류 응답은 다음 형태이며 내부 예외 상세를 그대로 반환하지 않습니다.

```json
{"error":{"code":"VALIDATION_ERROR","message":"출발지·도착지와 이동 조건을 확인해 주세요."}}
```

| HTTP | Code | 의미 |
|---|---|---|
| 422 | `VALIDATION_ERROR` | 경로 입력 검증 실패 또는 동일 보행 노드에 연결된 출발·도착 |
| 404 | `NO_ROUTE` | 조건에 맞는 경로 없음 |
| 503 | `DATA_UNAVAILABLE` | 보행 데이터·후보 자료 사용 불가 또는 지원 구역 밖 |
| 500 | `INTERNAL_ERROR` | 일반 내부 처리 오류 |
| 422 | `INVALID_TEXT` | 상태 분석 텍스트·요청 형식 오류 |
| 500 | `PARSER_FAILED` | 상태 분석 내부 오류 |
| 404 / 405 | `NOT_FOUND` / `METHOD_NOT_ALLOWED` | 없는 경로·지원하지 않는 요청 방식 |

경사 정보가 일부 미확인이라는 이유만으로 경로 계산을 실패시키지는 않습니다. 계산 가능한 경우 200 응답의 `null`과 경고로 한계를 전달합니다.

## 테스트와 기술 검증 · Testing & Validation

서비스 코드 검증 기준 커밋은 `main` 브랜치의 `7d934a6`입니다. 브라우저 결과는 최종 UI에 맞춘 `tests/browser_p5.cjs`의 기대값 갱신 후 기록이며, 서비스 코드는 변경하지 않았습니다.

### 검증 환경 · Environment

| 구분 | 실제 검증 버전 |
|---|---|
| OS / Python | Windows 11 / Python 3.12.14 |
| API / 서버 | FastAPI 0.165.0 / Uvicorn 0.54.0 |
| 검증 / 경로 탐색 | Pydantic 2.14.4 / NetworkX 3.7 |
| JavaScript | Node.js v24.22.1 |
| 브라우저 자동화 | Playwright 1.62.1 / Chrome 158.0.8127.37 |

### 정규 테스트 · Test Suites

서버를 별도로 켜지 않고 저장소 루트에서 실행합니다. 테스트가 loopback 임시 포트의 서버를 시작·종료합니다.

```powershell
.\backend\.venv\Scripts\python.exe -B -m unittest discover -s backend/tests -v
```

`main 7d934a6` 기준으로 정규 unittest **65/65 통과**를 확인했습니다(실패·오류·건너뜀 0). 검증 대상은 API 계약·오류 응답, 상태 파서, 휴식 후보 데이터 검증, HTML·정적 서빙 및 실제 경로 응답입니다. 예제 비교는 [`docs/example_input.json`](../docs/example_input.json)·[`docs/example_output.json`](../docs/example_output.json)을 읽습니다.

`backend/test_route_service_v02.py`는 별도 수동 스크립트입니다. 직접 실행하면 **`backend/example_input.json`, `backend/example_output.json`을 생성하거나 덮어쓸 수 있으므로** 위 정규 테스트 명령과 구분하세요.

JavaScript 테스트는 기존 Node.js 환경에서 다음 명령으로 실행했습니다. 별도 서버는 필요하지 않습니다.

```powershell
node --test tests/route_explanations.test.cjs
node --test tests/slope_comparison.test.cjs
```

| 검증 | 결과 | 범위 |
|---|---|---|
| Python unittest | 65/65 통과 | API 계약·오류 응답·파서·후보 데이터·웹 자원·경로 |
| JavaScript 경로 비교 설명 | 54/54 통과 | 경로 차이·추천 이유·데이터 한계 안내 |
| JavaScript 경사 비교 | 5/5 통과 | 경사 비교 모델·미확인 값 처리 |
| Playwright 기존 검사 | 18/18 통과 | 프로필·조건 확인·실제 API·지도·오류·모바일 가독성 |
| 별도 API·HTML·정적 리소스 검사 | 이전 단계 42/42 통과 | 임시 검증 스크립트 결과. 정규 테스트 수에 합산하지 않음 |

브라우저 검사는 기존 Playwright·Chrome이 준비된 환경에서 로컬 FastAPI 서버를 대상으로 실행했습니다. `tests/browser_p5.cjs`는 `NARANHI_TEST_URL`로 서버 주소, `NARANHI_TEST_ARTIFACTS`로 산출물 경로를 받습니다. 기본 주소는 `http://127.0.0.1:8001`이고 기본 산출물 경로는 Git 제외 대상인 `.p5-artifacts/p8-readability`입니다. 별도 모듈·Chrome 경로가 필요한 환경에서는 `NARANHI_PLAYWRIGHT_MODULE`, `NARANHI_CHROME_PATH` 설정도 필요합니다. Python 의존성 설치만으로 브라우저 테스트 환경이 준비되지는 않습니다.

앞의 실행 명령으로 8000번 포트에 서버를 켠 뒤, 별도 PowerShell 터미널에서 실행하는 예입니다. 주석의 경로는 각 환경의 **기존 설치 경로**가 필요할 때만 지정합니다.

```powershell
$env:NARANHI_TEST_URL = 'http://127.0.0.1:8000'
$env:NARANHI_TEST_ARTIFACTS = '.p5-artifacts/browser'
# $env:NARANHI_PLAYWRIGHT_MODULE = '<기존 Playwright 모듈 설치 경로>'
# $env:NARANHI_CHROME_PATH = '<기존 Chrome 실행 파일 경로>'
node tests/browser_p5.cjs
```

실제 API 응답, Leaflet 경로선, OSM 배경지도와 오류 화면을 확인했으며 배포 서비스의 가용성은 이 로컬 검증 결과에 포함하지 않습니다.

### 계단 조건 API 사례 · Stairs Preference

같은 출발·도착 테스트 노드에서 `profile.stairs`를 바꿨을 때 반환된 **맞춤 추천 경로**를 비교했습니다.

| API 조건 | `distanceM` | `stairsCount` |
|---|---:|---:|
| 계단 허용 (`allowed`) | 71.6m | 확인된 계단 1구간 |
| 계단 차단 (`blocked`) | 109.8m | 확인된 계단 0구간 |

이는 저장된 보행 네트워크로 계산한 API 검증 사례이며 실제 거리 실측이나 무장애 경로 인증 결과가 아닙니다. 두 응답의 경사 확인율은 0%였습니다.

### 브라우저 기대값 갱신 · UI Regression Check

[`dfb174a`](https://github.com/miinjudy/Hackathon-team8/commit/dfb174a)의 `Simplify slope comparison wording` 변경에서 `.slope-caution`의 화면 렌더링이 제거됐고, P11 최종 통합에서도 유지됐습니다. 경사 데이터 확인 비율·90m DEM 추정·미확인 구간 안내는 경로 비교의 데이터 안내 요소로 계속 제공됩니다.

브라우저 테스트는 제거된 요소를 요구하는 대신 실제 데이터 안내의 표시 여부, 제목·확인 비율·DEM 설명·미확인 항목, 글자 크기·행간·가로 넘침을 검증하도록 갱신했습니다. 기존 경사 선호와 비교 문구 검증도 유지했으며 검사를 삭제하거나 건너뛰어 통과시킨 결과가 아닙니다.

### 추가 검증에서 남은 이슈 · Open Issues

- **모바일 쉼터 마커:** 너비 390px·줌 15에서 일부 마커가 겹쳐 두 번째 마커 클릭이 다른 마커에 가로막혔습니다. 후보 4개의 이름·좌표와 API 응답의 일치 및 첫 팝업은 확인했으나, 모든 팝업과 줌·키보드 접근은 검증하지 못했습니다.
- **모의 GPS 갱신:** 실제 사용자 위치 대신 고정된 시연 좌표를 사용했습니다. 자동 추적이 시작되지 않는 것과 시작 버튼 후 첫 위치 표시는 확인했으나, 두 번째 모의 위치 반영은 15초 대기 후 timeout이 발생했습니다. 서비스 처리와 Chrome 모의 센서 전달 중 원인은 확정하지 못했습니다. 재중심·추적 중지와 위치의 저장·API 전송 여부에 대한 후속 동적 검증은 완료하지 못했습니다.

위 추가 검사는 기존 Playwright 18개 통과와 구분하며, 미완료 항목을 통과로 집계하지 않았습니다.

## 데이터 한계 · Data Limits

현재 그래프는 노드 1,030개·방향별 간선 2,956개이며, 80개 간선에 경사 추정값이 있습니다. 경사 확인율 0%는 평지라는 뜻이 아니며, 확인된 계단 0개도 무장애·보행 안전을 보장하지 않습니다. 실제 횡단 횟수·단차 등 미확인 데이터가 존재합니다.

담당자는 [국토정보플랫폼](https://map.ngii.go.kr/ms/map/NlipMap.do)에서 **2025년 성동 37705**를 선택해 공개 DEM `37705.img`를 받았다고 확인했습니다. 알려진 규격은 90m × 90m, EPSG:5179, 252 × 315픽셀입니다. [공식 상품](https://www.data.go.kr/data/15059920/fileData.do)의 IMG·무료·이용허락범위 제한 없음 표시는 독립 확인했으며, 당시 선택 상태·취득 파일과의 대응은 팀 확인 사실로 구분합니다.

꽃동네어린이공원 `lat/lng`는 OSM GeoJSON에서 Shapely `representative_point()`로 얻은 놀이터 대표 좌표입니다. 네이버지도 거리뷰를 육안 확인해 수동 기록한 벤치·그네 정보 및 별도 `streetview_lat/lng`와 구분합니다. 거리뷰 원본 이미지의 삽입이나 자동·대량 수집이 아니며 명시적 재이용 허락은 확인하지 못했습니다. 이 확인 범위를 고지하고 기존 데이터·API는 유지합니다.

[전체 노드](nodes.json)·[전체 간선](edges.json)은 엔진의 정적 입력이며 [경사 인덱스](../app/static/data/known-slope-segments.json)는 화면용 파생 자료입니다. 이 OSM 기반 데이터베이스 범위는 ODbL 1.0에 따라 제공하며 서비스 소스코드 전체의 라이선스와 구분합니다. 기준 버전 `7d934a6`의 전체 JSON 다운로드 주소를 [DATA_NOTICE.md](DATA_NOTICE.md)에 명시했고, 2026-12-01 익명 HTTPS 200 응답과 해당 Git 객체 일치를 확인했습니다. 향후 데이터 변경 시 제공 버전도 함께 갱신해야 합니다.

[Data Sources & Licenses](../docs/DATA_SOURCES.md)에 출처별 확인 수준, 이미지 6장의 공개 유지 범위와 **필요할 경우 선택할 관찰값 교체·후보 제외 방안**을 기록했습니다. 이 방안은 현재 공개 유지를 위한 의무적 삭제·개발 작업이 아닙니다. 필수 필드나 후보 수만 임의로 삭제하면 휴식 후보 API 전체가 503이 될 수 있습니다. JSON·서비스·테스트·이미지와 기존 검증 결과·미완료 항목은 그대로 유지했습니다.
