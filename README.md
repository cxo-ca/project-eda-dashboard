# 서울 출퇴근 EDA 대시보드

**CSV/XLSX 탐색과 SQLite 조회를 한 화면에 연결하고, 출근·퇴근 시간대의 평균속도를 비교하는 개인 프로젝트입니다.**

`Python` · `Pandas` · `SQL` · `SQLite` · `Streamlit`

[배포 데모](https://project-eda-dashboard-mdymcubfvmcmtygcqisq98.streamlit.app/) · [앱 코드](app/app.py) · [CSV 적재기](https://github.com/cxo-ca/project-etl-sql)

## 핵심 구현

| 사용자가 할 일 | 화면에서 확인할 결과 | 구현 |
|---|---|---|
| CSV/XLSX 업로드 | 데이터 크기·미리보기·숫자형 기술통계·라인 차트 | Pandas 읽기, CSV 인코딩 재시도 |
| SQLite DB 조회 | 최근 적재일·누적 행수·AM/PM 평균속도·막대차트 | SQL CTE·조건 분류·집계 |
| 조회 기간 선택 | 최근 1–30일의 출근·퇴근 평균속도 비교 | 현재 날짜 기준 SQL 필터 |
| 데이터 없이 시연 | 최근 14일, 08시·18시의 가상 속도 28행 생성 | DB 또는 `logs_road`가 없을 때만 생성 |

**파일 업로드와 DB 조회는 독립된 기능입니다.** 업로드 파일은 EDA에 사용하며 자동 적재하지 않습니다. CSV → SQLite 적재는 [별도 ETL 저장소](https://github.com/cxo-ca/project-etl-sql)가 담당합니다.

## 데모 사용 방법

1. [배포 화면](https://project-eda-dashboard-mdymcubfvmcmtygcqisq98.streamlit.app/)에서 CSV/XLSX를 업로드해 통계와 차트를 확인합니다.
2. **DB 불러오기**를 누르면 선택한 SQLite DB의 AM/PM 지표를 조회합니다.
3. 조회 일수를 바꿨다면 다시 **DB 불러오기**를 누릅니다.

DB 또는 `logs_road`가 없으면 **가상 샘플**을 생성합니다. 기존 테이블은 유지하며, 이미 만든 샘플의 날짜는 자동 갱신하지 않습니다. 데모의 속도는 실제 서울 교통 관측값이 아닙니다. 오래된 샘플에서 결과가 비어 있으면 로컬의 새 DB 경로로 시연할 수 있습니다.

## 지표 정의

| 지표 | SQL 계산 기준 |
|---|---|
| AM 평균속도 | `hour` 07–09시 행의 `AVG(speed)`, 소수점 1자리 |
| PM 평균속도 | `hour` 17–19시 행의 `AVG(speed)`, 소수점 1자리 |
| 분석 기간 | `date >= strftime('%Y%m%d', 'now', '-n day')` |
| 최근 적재일·누적 행수 | 선택한 DB 전체 행의 `MAX(date)`·`COUNT(*)` |

속도의 단위는 km/h이며, 동일한 조건에서는 낮은 속도를 혼잡 가능성의 신호로 볼 수 있습니다. 현재 지표는 **행 단순평균**이며 도로 길이·교통량 가중치나 구간별 혼잡도를 반영하지 않습니다. SQL의 `now`는 UTC 기준이므로 한국 날짜 경계에서 조회 범위에 차이가 날 수 있습니다.

## 로컬 실행

명령은 저장소 루트에서 실행합니다.

```bash
git clone https://github.com/cxo-ca/project-eda-dashboard.git
cd project-eda-dashboard
python -m pip install -r requirements.txt
python -m streamlit run streamlit_app.py
```

`python -m streamlit run app/app.py`로도 실행할 수 있습니다. `streamlit_app.py`는 같은 앱을 실행하는 배포용 진입점입니다.

브라우저가 열리면 파일을 업로드하거나 SQLite 경로를 입력합니다. 기본 경로는 `./data/app.db`이며 `APP_DB_PATH` 환경변수로 변경할 수 있습니다. `.env`는 자동으로 읽지 않습니다. DB 경로는 **Streamlit 서버의 파일 경로**이므로 배포 화면에서 개인 PC의 로컬 DB를 직접 읽을 수는 없습니다.

## ETL로 적재한 자료 조회

1. [project-etl-sql](https://github.com/cxo-ca/project-etl-sql)의 안내에 따라 CSV를 정규화·적재합니다.
2. 실제 자료에는 기존 가상 샘플과 섞이지 않도록 새 DB 경로를 사용합니다. 두 저장소가 같은 상위 폴더에 있다면 ETL 쪽에서 `APP_DB_PATH=../project-eda-dashboard/data/traffic.db`를 지정합니다.
3. 대시보드를 실행하고 `./data/traffic.db`를 입력한 뒤 **DB 불러오기**를 누릅니다.
4. 조회 기간에 자료의 날짜가 포함되어 있는지 확인합니다.

앱이 예상하는 테이블은 다음과 같습니다.

```sql
CREATE TABLE logs_road (
    date TEXT,     -- YYYYMMDD
    hour INTEGER,  -- 0–23
    speed REAL     -- km/h
);
```

API 수집기는 ETL 저장소에 템플릿으로 제공됩니다. 현재 기본 구성에 실제 공공데이터 자동 수집은 연결되어 있지 않습니다.

## 코드 탐색

| 경로 | 역할 |
|---|---|
| [`app/app.py`](app/app.py) | 업로드 EDA, 샘플 DB 생성, SQL 조회, KPI·차트 |
| [`streamlit_app.py`](streamlit_app.py) | Streamlit 배포용 진입점 |
| [`requirements.txt`](requirements.txt) | Streamlit·Pandas·NumPy·openpyxl 버전 |
| [`app/screenshot.png`](app/screenshot.png) | 저장된 화면 참고 이미지 |
| `data/` | 실행 시 생성하거나 ETL로 준비하는 DB, 저장소에 미포함 |

## 동작 확인·제한

- 업로드 CSV가 깨지면 **강제 CP949로 읽기**를 사용할 수 있습니다. 인코딩 대체 과정에서 일부 문자가 무시될 수 있습니다.
- DB 결과가 비면 경로·테이블·`YYYYMMDD` 형식·조회 기간을 확인합니다. 다른 경로를 선택하면 새 샘플 DB가 만들어질 수 있습니다.
- 현재 EDA는 기본 통계와 숫자형 차트를 제공합니다. 결측치 전용 요약, 날짜별 추이, 구간별 랭킹은 후속 개선 범위입니다.
- [현재 CI](.github/workflows/ci.yml)는 lint와 환경변수 출력 수준의 smoke 작업입니다. 전체 화면·DB 동작 검증을 대신하지 않습니다.

