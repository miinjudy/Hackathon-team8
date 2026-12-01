# Data Attribution Notice | 데이터 출처 및 라이선스 고지

**확인 기준: 2026.12.01 · OSM 기반 데이터베이스: ODbL 1.0 / 시설 관찰 기록: 출처·확인 범위 별도 고지**

이 고지는 아래 데이터베이스의 출처·라이선스와 별도 시설 관찰 기록의 범위를 설명합니다. 서비스 소스코드 전체에 라이선스를 부여하거나 개별 내용물의 미확인 권리를 새로 허가하지 않습니다.

## OSM 유래 보행 데이터와 제공 범위

지도 데이터 출처: **© [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)**. 아래 OSM 기반 보행 데이터베이스와 파생 경사 인덱스는 **[Open Data Commons Open Database License 1.0 (ODbL)](https://opendatacommons.org/licenses/odbl/1-0/)**에 따라 제공합니다. 적용 범위는 데이터베이스이며 프로그램 전체나 원자료의 모든 권리를 일괄 허가하는 것은 아닙니다.

| 전체 파일 | 내용 | 고정 버전 무료 다운로드 |
|---|---|---|
| [nodes.json](nodes.json) | 보행 노드 1,030개 | [JSON](https://raw.githubusercontent.com/miinjudy/Hackathon-team8/7d934a6d80f39f8a431ca3f756a02d9da0c745a5/backend/nodes.json) |
| [edges.json](edges.json) | 보행 간선 2,956개·geometry와 DEM 경사 파생값 | [JSON](https://raw.githubusercontent.com/miinjudy/Hackathon-team8/7d934a6d80f39f8a431ca3f756a02d9da0c745a5/backend/edges.json) |
| [known-slope-segments.json](../app/static/data/known-slope-segments.json) | 화면용 좌표 구간·경사 인덱스 293개 | [JSON](https://raw.githubusercontent.com/miinjudy/Hackathon-team8/7d934a6d80f39f8a431ca3f756a02d9da0c745a5/app/static/data/known-slope-segments.json) |

서비스 기준은 `main 7d934a6`이며 이번 문서 보완에서 위 데이터는 변경하지 않았습니다. nodes.json·edges.json은 엔진이 읽는 전체 정적 그래프이며, 화면 인덱스나 API의 일부 경로 응답만으로 전체 DB 제공을 대신하지 않습니다.

제공 기준 커밋은 `7d934a6d80f39f8a431ca3f756a02d9da0c745a5`입니다. ODbL 4.6(a)의 전체 파생 DB 제공 방식을 사용하며, 2026-12-01 위 세 주소가 인증 없는 HTTPS 200으로 응답하고 다운로드 내용이 해당 Git 객체와 일치함을 확인했습니다. 이후 데이터가 바뀌면 제공 버전도 갱신합니다. 모든 변경 내용 또는 변경 방법과 추가 내용물을 제공하는 4.6(b)는 별도 선택지이며, 전체 DB 제공에 원본 OSM·DEM·생성 스크립트의 별도 업로드가 반드시 필요한 것으로 해석하지 않습니다.

## DEM 출처와 확인 수준

- **담당자 확인:** [국토정보플랫폼](https://map.ngii.go.kr/ms/map/NlipMap.do) 공개 DEM에서 **2025년 성동 37705**를 선택해 `37705.img`를 다운로드. 90m × 90m, EPSG:5179, 252 × 315픽셀이며 기존 보존 자료의 규격 기록과 일치합니다.
- **공식 페이지 확인:** [국토교통부 국토지리정보원_DEM](https://www.data.go.kr/data/15059920/fileData.do)은 IMG·무료·이용허락범위 제한 없음으로 안내합니다.
- **확인 한계·권장 보완:** 동적 화면의 당시 선택 상태를 독립 재현하지 못했으므로 담당자 확인과 공식 일반 안내를 구분합니다. 취득일·당시 고지 기록은 보완 권장 사항이며 그 부재만으로 현재 파생값의 공개 금지를 단정하지 않습니다. 원본 DEM은 저장소에 포함하지 않습니다.

## 휴식 공간 후보와 거리뷰 관찰

`backend/data/manual_rest_spots.json`의 꽃동네어린이공원 대표 좌표는 담당자 확인에 따르면 OSM GeoJSON에서 Shapely `representative_point()`로 추출했습니다. 놀이터 대표점이며 개별 벤치 좌표가 아닙니다.

벤치 2개·그네 2개는 **네이버지도 거리뷰를 육안 확인해 수동 기록한 시설물 정보**입니다. 거리뷰 원본 이미지의 복제·서비스 삽입이나 자동·대량 수집이 아니며, **명시적인 재이용 허락은 확인하지 못했습니다.** 별도 `streetview_lat/lng`의 취득 경위·관찰일 등은 추가 기록 대상입니다. 나머지 세 후보는 현장 관찰 기록이며 전체 파일을 일괄 ODbL 허가 대상으로 지정하지 않습니다.

기존 후보와 서비스는 유지합니다. 현재 확인 범위에서 이 소규모 수동 사실 기록 때문에 저장소 전체를 비공개로 전환하거나 서비스를 중단해야 할 구체적인 근거는 발견하지 못했으나, 이를 모든 권리의 허가 완료나 확정적인 법률 판단으로 표현하지 않습니다.

## 고지의 적용 범위

- 데이터베이스와 서비스 프로그램·개별 내용물의 권리는 별도입니다. 저장소 전체에 MIT 또는 ODbL을 적용하지 않습니다.
- JSON을 따로 전달할 때에도 이 고지와 상세 출처를 함께 제공합니다. 지도·경로·경사 이미지의 출처 표시도 유지합니다.
- 추가 기록·권리 확인의 미확인 부분을 전체 공개 금지로 동일시하지 않으며, OSM 원자료의 기존 ODbL 권리에 추가 제한을 부과하지 않습니다.
- 고지 자체가 네이버 거리뷰 관찰값이나 결합 내용물의 미확인 권리를 해결하지는 않습니다.

출처 대조, 이미지별 공개 유지 범위, 필수 고지와 권장 보완의 구분은 [Data Sources & Licenses](../docs/DATA_SOURCES.md)를 참고하세요. 이번 문서 수정의 원격 반영·커밋·푸시·재배포는 아직 수행하지 않았습니다.
