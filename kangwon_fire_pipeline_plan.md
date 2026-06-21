# 강원도 전봇대 산불 위험 예측 파이프라인

> **목적:** 전봇대(전주) 단위 산불 발화 위험도 예측 — 비지도 학습 기반 파이프라인 설계서

---

## 핵심 아이디어 — 장작 연결 비유

```
[상황 A] 장작이 듬성듬성                [상황 B] 장작이 빼곡히 연결

  🪵  .  .  🪵  .                        🪵-🪵-🪵-🪵-🪵
  .  .  🪵  .  .                        🪵-🪵-🪵-🪵-🪵
  🪵  .  .  .  🪵                        🪵-🪵-🪵-🪵-🪵

  → 불 붙여도 그 자리에서 꺼짐           → 한 곳에 불 붙으면
                                           전체로 번짐
```

개별 전봇대의 위험도(이상치 점수)만으로는 부족하다.  
**공간적으로 연결된 위험 클러스터** 안에 있을 때 실제 위험이 증폭된다.

---

## 설계 원칙 (Principles)

1. **비지도 학습 우선** — 전봇대별 화재 레이블 없음 → Isolation Forest 이상치 점수 = 위험도
2. **공간 연결성이 위험 증폭** — 격자 클러스터 연결이 실제 화재 전파를 반영
3. **위험 방향 단방향 피처** — 이상치 = 화재 위험이 되도록 FWI 계열 + 건조/강풍 지표만 투입
4. **화재 위험 시즌 필터링** — 강원도 건조·강풍 시즌인 11~5월만 학습 대상으로 제한
5. **다원 기상 신호 통합** — AWS + ASOS + 낙뢰 + FWI 병합으로 피처 풍부성 확보
6. **과거 산불로 검증** — precision/recall로 하이퍼파라미터 최적화, 근거 없는 튜닝 금지
7. **설명 가능성 유지** — Isolation Forest + Connected Components는 도메인 전문가에게 설명 가능

---

## 데이터 현황

### 1. 전봇대 좌표 + DEM 지형 데이터 (`전주데이터_DEM경사향추가.csv`)

- **전봇대 수:** 115,511개
- **결측:** aspect_1 234개 (slope=0인 완전 평지 → 중립값 처리)

| 컬럼 | 설명 |
|------|------|
| `pole_id` | 전봇대 고유 ID |
| `lon` | 경도 |
| `lat` | 위도 |
| `elev_1` | 해발고도 (m), 범위 49~923m |
| `slope_1` | 경사 (°), 범위 0~56.5°, 평균 11.3° |
| `aspect_1` | 향 (°), 0~360° (북=0, 동=90, 남=180, 서=270) |

> `test_hanjeon.csv`의 pole_id, lon, lat과 동일 키로 병합 가능. `전주데이터_terrain_score.csv`로 지형 위험 점수 사전 계산 후 파이프라인에 투입.

### 2. 화재 데이터 (`화재종별_신고재난_2022.csv`)

| 주요 컬럼 | 설명 |
|-----------|------|
| `ACDNT_OCRN_LAT` | 화재 발생 위도 |
| `ACDNT_OCRN_LOT` | 화재 발생 경도 |
| `GRNDS_CTPV_NM` | 광역자치단체명 (`강원도` 필터링) |
| `ACDNT_CS_NM` | 화재 원인 |
| `DCLR_YMD` | 신고 날짜 (YYYYMMDD) |
| `HR_UNIT_ARTMP` | 사고 당시 기온 |
| `HR_UNIT_WSPD` | 사고 당시 풍속 |
| `HR_UNIT_HUM` | 사고 당시 습도 |

> 검증 시 `강원도` 필터 후 위경도 좌표를 과거 산불 기준점으로 활용

### 3. AWS — 자동기상관측 (`aws_kangwon_2021_2025.csv`)

- **기간:** 2021-01-01 ~ 2025-12-31
- **지점 수:** 91개
- **총 건수:** 142,870건 (결측 1~2% → interpolate)
- **단위:** 일(日)

| 컬럼 | 단위 |
|------|------|
| 지점, 일시 | — |
| 평균기온, 최저기온, 최고기온 | °C |
| 일강수량 | mm |
| 최대 순간 풍속, 평균 풍속 | m/s |
| 최대 순간 풍속 풍향 | deg |

> 습도 일단위 없음 → ASOS로 대체

### 4. ASOS — 종관기상관측 (`asos_kangwon_2021_2025.csv`)

- **기간:** 2021-01-01 ~ 2025-12-31
- **지점 수:** 14개
- **총 건수:** 25,564건
- **총 컬럼:** 59개

**핵심 활용 컬럼:**

| 컬럼 | 결측 처리 |
|------|-----------|
| 최소 상대습도(%) | linear interpolate |
| 평균 상대습도(%) | linear interpolate |
| 합계 일조시간(hr) | linear interpolate |
| 일 최심신적설(cm) | NaN → 0 (눈 안온 날) |
| 평균 해면기압(hPa) | linear interpolate (양간지풍 분석 필수) |
| 합계 일사량(MJ/m²) | 지점+월 그룹 median imputation (~42% 결측) |
| 합계 대형증발량(mm) | 지점+월 그룹 median imputation |
| 합계 소형증발량(mm) | 지점+월 그룹 median imputation |
| 평균 지면온도(°C) | linear interpolate |

> `평균 현지기압` 이 아닌 **`평균 해면기압`** 사용 — 지형 고도 영향 제거 필수

### 5. 낙뢰 관측 데이터

- **기간:** 2021-01-15 ~ 2025-12-13
- **강원도 필터 건수:** 195,583건
- **단위:** 초(秒) 단위 시각

| 컬럼 | 설명 |
|------|------|
| 일시 | 낙뢰 발생 시각 (초 단위) |
| 위도, 경도 | 낙뢰 발생 좌표 |
| 낙뢰 종류 | 대지방전 등 |
| 낙뢰 강도 | kA (음수/양수 모두 존재) |

---

## 5단계 파이프라인

```
전봇대 좌표 + DEM (pole_id, lon, lat, slope_1, aspect_1, elev_1)
    ↓
[Step 0] DEM 지형 피처 계산 → terrain_weight (0.5~1.0) 전봇대별 사전 산출
    ↓
[Step 1] 기상+낙뢰 피처 → Isolation Forest → anomaly score (= 가연성 위험도)
    ↓
[Step 2] 100m 격자로 강원도 커버 → 각 셀 anomaly score → threshold T → binary grid
    ↓
    [[0,0,1,0,0],
     [0,1,1,1,0],   ← 연결된 1 무리 = 하나의 클러스터
     [0,0,1,0,0]]
    ↓
[Step 3] Connected Components → 격자 수 ≥ n → danger cluster 확정
    ↓
[Step 4] danger cluster 내 + adjusted_score(= anomaly × terrain_weight) 상위 K% → decision = 1
    ↓
[Step 5] 과거 산불 좌표 반경 기준 precision/recall → 최적 T, n, K 탐색
```

### Step 0 — DEM 지형 위험 점수 산출 (정적, 1회 실행)

- **입력:** `전주데이터_DEM경사향추가.csv` (115,511개 전봇대 × slope_1, aspect_1, elev_1)
- **구현:** `preprocessing/terrain_prep.py`
- **출력:** `전주데이터_terrain_score.csv` (전봇대별 terrain_weight 컬럼 추가)

```python
# 남향 위험도: 남(180°)=1.0, 북(0°/360°)=0.0
aspect_rad   = np.radians(df['aspect_1'].fillna(180.0))
south_danger = (1 + np.cos(aspect_rad - np.pi)) / 2

# 서향 위험도: 서(270°)=1.0, 동(90°)=0.0  ← 강원 양간지풍 반영
west_danger  = (1 + np.cos(aspect_rad - 1.5 * np.pi)) / 2

# 평지(slope=0, aspect=NaN) → 방향 위험 중립(0.5)
aspect_danger = 0.6 * south_danger + 0.4 * west_danger
aspect_danger[df['aspect_1'].isnull()] = 0.5

slope_norm     = df['slope_1'] / df['slope_1'].max()        # 0~1 정규화
terrain_score  = 0.5 * slope_norm + 0.5 * aspect_danger    # 0~1
terrain_weight = 0.5 + 0.5 * terrain_score                  # 0.5~1.0
```

**실행 결과 (115,511개 전봇대):**

| 지표 | 최솟값 | 중앙값 | 최댓값 |
|------|--------|--------|--------|
| terrain_score | 0.070 | 0.368 | 0.873 |
| terrain_weight | 0.535 | 0.684 | 0.936 |

> 상위 위험 전봇대: slope 47~55° + aspect 217~232° (서남향 급경사) — 양간지풍 + 남향 일사 동시 해당

---

### Step 1 — 가연성 위험도 산출

- **시즌 필터:** 11월 ~ 익년 5월만 학습 대상 (강원도 건조·강풍 시즌)

```python
# 화재 위험 시즌 필터링 (11~5월)
df_train = df[df['월'].isin([11, 12, 1, 2, 3, 4, 5])].copy()
```

> 6~10월(하절기) 제외 이유: 장마·여름 호우가 이상치로 잡혀 화재와 무관한 노이즈 유입 방지

- **입력:** AWS 91개 지점 × 시즌 내 날짜별 피처 행렬 (약 91 × 210일 ≈ 19,000행/연)
- **모델:** `sklearn.ensemble.IsolationForest`
- **정규화:** `RobustScaler` (이상치에 강건)
- **contamination:** 초기 0.05 (시즌 필터 후 실제 위험일 비율 반영), 5-fold spatial CV로 탐색
- **출력:** 지점별 시즌 max anomaly score → 전봇대에 최근접 AWS 지점 score 배정

### Step 2 — 격자 이진화

- **투영계:** EPSG:5186 (한국 TM 좌표계)
- **해상도:** 100m × 100m
- **범위:** 강원도 bounding box
- **방법:** 각 격자 셀 → 최근접 전봇대 anomaly score → threshold T 적용 → 0/1

### Step 3 — 클러스터화

```python
from scipy.ndimage import label
labeled_grid, n_clusters = label(binary_grid)
# 연결 격자 수 >= n 인 클러스터 → danger cluster
```

- **8-connectivity** 사용 (대각선 포함)
- `min_cluster_size = n` (하이퍼파라미터, 탐색 범위: 5~100)

### Step 4 — 최종 판정

```python
# terrain_weight 병합 (Step 0 결과)
terrain = pd.read_csv('전주데이터_terrain_score.csv')
poles = poles.merge(terrain[['pole_id', 'terrain_weight']], on='pole_id')

# 지형 보정 anomaly score
poles['adjusted_score'] = poles['anomaly_score'] * poles['terrain_weight']

# 조건 1: 전봇대가 danger cluster 격자 위에 있음
# 조건 2: adjusted_score가 전체 전봇대 상위 K%
decision = (
    (poles['in_danger_cluster']) &
    (poles['adjusted_score'] >= poles['adjusted_score'].quantile(1 - K / 100))
)
```

> 기상 anomaly score가 같더라도 급경사·서남향 전봇대가 우선순위를 가짐

### Step 5 — 자체 검증

**반경 기준 (화재 규모별):**

| 화재 규모 | 검증 반경 |
|-----------|-----------|
| 소규모 (< 1ha) | 300m |
| 중규모 (1 ~ 100ha) | 500m |
| 대규모 (> 100ha) | 1,000m |

**지표:**
- `Precision` = decision=1인 전봇대 중 화재 반경 내 비율
- `Recall` = 화재 반경 내 전봇대 중 decision=1로 맞춘 비율
- **최적화 기준: F2 점수** (recall 2배 가중 — 미발견 화재가 더 위험)

---

## 피처 엔지니어링

### 기상 파생 피처

| 피처명 | 정의 |
|--------|------|
| `drought_days` | 일강수량 < 1mm 연속 일수 |
| `temp_range` | 최고기온 - 최저기온 (일교차) |
| `wind_ma3` | 평균풍속 3일 이동평균 |
| `wind_sin`, `wind_cos` | 풍향 sin/cos 변환 |
| `month_sin`, `month_cos` | 계절성 인코딩: sin/cos(month×2π/12) |

### 지형 위험 피처 (DEM 파생, 정적)

> 구현 완료: `terrain_prep.py` → `전주데이터_terrain_score.csv`

| 피처 | 범위 | 정의 |
|------|------|------|
| `south_danger` | 0~1 | `(1 + cos(aspect_rad - π)) / 2` — 남(180°)=1.0, 북=0.0 |
| `west_danger` | 0~1 | `(1 + cos(aspect_rad - 1.5π)) / 2` — 서(270°)=1.0, 동=0.0 |
| `aspect_danger` | 0~1 | `0.6×south + 0.4×west` (강원 양간지풍 반영), 평지=0.5 |
| `slope_norm` | 0~1 | `slope_1 / 56.5°` (경사 정규화) |
| `terrain_score` | 0~1 | `0.5×slope_norm + 0.5×aspect_danger` |
| `terrain_weight` | 0.5~1.0 | `0.5 + 0.5×terrain_score` — Step 4 판정 가중치 |

```
향 분포 (115,511개 전봇대):
  남향(135~225°): 31,026개 (26.9%)
  서향(225~315°): 29,710개 (25.7%)  ← 남+서 합계 52.6% = 위험 우세
  동향( 45~135°): 29,565개 (25.6%)
  북향(  0~ 45° / 315~360°): 25,210개 (21.8%)
```

---

### FWI (Fire Weather Index) — 국제 표준 산불기상지수

기상청 산불기상지수 기반, 캐나다 Canadian Forest Service 표준 공식 사용.  
**모든 구성 지수가 높을수록 위험** → Isolation Forest가 위험 방향 이상치를 올바르게 포착.

```
입력: 정오 기온(°C), 정오 상대습도(%), 정오 풍속(km/h), 전일 강수량(mm)
  ↓
FFMC  ← 낙엽·잔가지 건조도   (당일 빠른 반응, 0~101)
DMC   ← 이탄층 중층 건조도   (수일~수주 누적)
DC    ← 심층 토양 건조도     (수개월 누적)
  ↓
ISI   = f(FFMC, 풍속)        ← 초기 화재 확산 속도
BUI   = f(DMC, DC)           ← 연료 축적량
  ↓
FWI   = f(ISI, BUI)          ← 최종 산불 위험도 (높을수록 위험)
```

```python
# pip install cffdrs
from cffdrs import fwi as cffdrs_fwi

# 전처리: ASOS 정오(12시) 슬라이싱 또는 일 최고기온·최저습도 사용
def add_fwi_features(df):
    """df: 지점×날짜 행렬, 정오 기온/습도/풍속/강수 컬럼 필요"""
    result = cffdrs_fwi(
        temp=df['최고기온(°C)'],          # 정오 기온 근사
        rh=df['최소 상대습도(%)'],         # 정오 습도 근사 (최소값)
        ws=df['최대 순간 풍속(m/s)'] * 3.6,  # m/s → km/h 변환
        prec=df['일강수량(mm)']
    )
    df['FFMC'] = result['ffmc']
    df['ISI']  = result['isi']
    df['BUI']  = result['bui']
    df['FWI']  = result['fwi']
    return df
```

> AWS에는 정오 시각 데이터가 없으므로 최고기온·최소습도로 근사 — 보수적(위험 과대평가) 방향이므로 산불 예측에 적합

---

### 건조 강풍 복합 위험 피처

실효습도·FWI 외에 "건조 + 강풍 동시" 조건을 명시적으로 포착.

```python
# 건조특보 기준: 실효습도 ≤ 35%, 풍속 임계
df['dry_wind_flag'] = (
    (df['effective_humidity'] <= 35) &
    (df['최대 순간 풍속(m/s)'] >= 7.0)
).astype(int)

# 위험 복합 연속일수 (dry_wind_flag 연속 1인 날)
df['dry_wind_streak'] = (
    df.groupby('지점')['dry_wind_flag']
    .transform(lambda s: s * (s.groupby((s != s.shift()).cumsum()).cumcount() + 1))
)
```

---

### 실효습도 (Effective Relative Humidity)

기상특보 실제 사용 공식. 실효습도 15% 이하 → 건조특보 기준.

```
실효습도 = (1 - r) × (H₀ + r·H₋₁ + r²·H₋₂ + r³·H₋₃ + ...)

  r  = 0.7  (전날 잔존 효과)
  H₀ = 오늘 상대습도
  H₋ᵢ = i일 전 상대습도
  lookback = 7일
```

```python
def effective_humidity(humidity_series, r=0.7, lookback=7):
    weights = [(1 - r) * (r ** i) for i in range(lookback)]
    return humidity_series.rolling(lookback).apply(
        lambda x: sum(w * h for w, h in zip(weights, x[::-1]))
    )
```

### 낙뢰 공간 집계 피처

```python
# BallTree (Haversine) 로 전봇대 반경 2km 낙뢰 집계
df['lightning_count_2km']        # 전주 반경 2km 내 연간 낙뢰 발생 횟수
df['lightning_max_intensity_2km'] # 전주 반경 2km 내 최대 낙뢰 강도 (kA)
df['lightning_dry_compound']      # 낙뢰 발생일 × 건조일(강수<1mm) 겹침 횟수
```

### Isolation Forest 입력 피처 전체 목록

모든 피처는 **높을수록 화재 위험** 방향으로 정의 — 이상치 = 위험 방향 극단값.

```python
FEATURES = [
    # FWI 계열 (국제 표준 산불기상지수, 모두 ↑ 위험)
    'FFMC',   # 낙엽·잔가지 건조도 (당일 발화 용이성)
    'ISI',    # 초기 확산 속도 (FFMC × 풍속)
    'BUI',    # 연료 축적량 (중·장기 건조 누적)
    'FWI',    # 종합 산불 위험도

    # 건조도 (↑ 위험 방향으로 변환)
    'dryness_index',      # 100 - 실효습도 (건조할수록 높음)
    'drought_days',       # 연속 건조일수 (강수 < 1mm 기준)
    'dry_wind_streak',    # 건조특보(습도≤35% + 풍속≥7m/s) 연속일수

    # 기온 (↑ 위험)
    '최고기온(°C)',
    'temp_range',         # 일교차 (높을수록 낮 건조 심화)

    # 풍속/풍향 (확산 위험)
    '최대 순간 풍속(m/s)',
    '평균 풍속(m/s)',
    'wind_ma3',           # 3일 이동평균 (지속 강풍)
    'wind_sin',
    'wind_cos',

    # 기압 (양간지풍 감지 — 강원 특수 지형풍)
    '평균 해면기압(hPa)',

    # 낙뢰 (↑ 위험)
    'lightning_count_2km',
    'lightning_max_intensity_2km',
    'lightning_dry_compound',

    # 계절성 (11~5월 내 위치 인코딩)
    'month_sin',
    'month_cos',
]

# 제거된 피처 및 이유
# '평균기온(°C)'        → 최고기온으로 대체 (위험 방향 더 명확)
# '일강수량(mm)'        → FWI(DC/DMC)에 내재화, 단독 입력 시 ↓위험 방향 혼재
# '평균 상대습도(%)'    → dryness_index(100-실효습도)로 방향 반전
# '최소 상대습도(%)'    → FWI FFMC 입력값으로 활용, 피처 중복
# '합계 일조시간(hr)'   → FWI에 간접 내재화, 방향 불명확
# '합계 일사량(MJ/m2)'  → 동일
# '평균 지면온도(°C)'   → 화재 위험 방향 불명확, 제거
```

---

## AWS-ASOS 최근접 지점 매칭

ASOS 14개 지점이 AWS 91개 지점의 습도/일사 데이터를 보완한다.

```python
from sklearn.neighbors import BallTree
import numpy as np

# ASOS 14개 지점 좌표로 BallTree 구성
asos_coords = np.radians(asos_meta[['lat', 'lon']].values)
tree = BallTree(asos_coords, metric='haversine')

# AWS 91개 지점 각각에 가장 가까운 ASOS 지점 1:1 매핑
aws_coords = np.radians(aws_meta[['lat', 'lon']].values)
_, indices = tree.query(aws_coords, k=1)
aws_meta['nearest_asos_id'] = asos_meta.iloc[indices.flatten()]['지점'].values

# 날짜 기준 LEFT JOIN
aws_df = aws_df.merge(
    asos_df[['지점', '일시', '평균 상대습도(%)', '최소 상대습도(%)',
             '합계 일조시간(hr)', '합계 일사량(MJ/m2)', '평균 해면기압(hPa)',
             '평균 지면온도(°C)', '합계 대형증발량(mm)']],
    left_on=['nearest_asos_id', '일시'],
    right_on=['지점', '일시'],
    how='left'
)
```

> 태백산맥 동서 지형 단절 주의 — 동해안 ASOS 지점이 내륙 AWS 지점에 잘못 매핑되는지 확인

---

## 모듈 구조

```
kangwon_fire/
├── data/
│   ├── poles/
│   │   └── test_hanjeon.csv          # pole_id, lon, lat, decision
│   ├── wildfires/
│   │   └── 화재종별_신고재난_2022.csv  # ACDNT_OCRN_LAT, ACDNT_OCRN_LOT, GRNDS_CTPV_NM
│   ├── aws/                          # AWS 원본 CSV
│   ├── asos/                         # ASOS 원본 CSV
│   └── lightning/                    # 낙뢰 원본 CSV
│
├── preprocessing/
│   ├── terrain_prep.py     # DEM slope/aspect → south/west/aspect_danger, terrain_score, terrain_weight (★구현완료)
│   ├── aws_prep.py         # interpolate + drought_days, temp_range, wind_ma3, wind_sin/cos
│   ├── asos_prep.py        # median imputation + 실효습도(r=0.7, 7일) + 적설 NaN→0
│   ├── fwi_prep.py         # cffdrs FWI 계산 → FFMC, ISI, BUI, FWI + dryness_index + dry_wind_streak
│   ├── lightning_prep.py   # BallTree 반경 2km 집계 → 3개 피처
│   └── merge.py            # AWS-ASOS Haversine 매칭 + 전봇대 병합 + month sin/cos + 11~5월 필터
│
├── model/
│   ├── isolation_forest.py # RobustScaler + IsolationForest + 지점별 max score
│   └── grid_cluster.py     # EPSG:5186, 100m grid, ndimage.label, danger cluster 필터
│
├── validation/
│   └── wildfire_eval.py    # 규모별 반경, F2 grid search (T × n × K), contour plot
│
└── main.py                 # 전체 파이프라인 오케스트레이션
```

---

## 하이퍼파라미터 탐색

3차원 그리드 서치로 최적 조합 탐색:

| 파라미터 | 의미 | 탐색 범위 |
|----------|------|-----------|
| `T` (threshold) | anomaly score 상위 몇 %를 위험으로 볼지 | 10 ~ 50 percentile (step 5) |
| `n` (min_cluster_size) | danger cluster 최소 격자 수 | 5 ~ 100 (log scale) |
| `K` (top-K) | danger cluster 내 상위 K% 전봇대 선택 | 10 ~ 50% (step 5) |

```python
from itertools import product
from sklearn.metrics import fbeta_score

best = {'f2': 0, 'params': {}}
for T, n, K in product(T_range, n_range, K_range):
    predictions = predict(anomaly_scores, T, n, K)
    f2 = fbeta_score(ground_truth, predictions, beta=2)
    if f2 > best['f2']:
        best = {'f2': f2, 'params': {'T': T, 'n': n, 'K': K}}
```

---

## 수용 기준 (Acceptance Criteria)

| 지표 | 목표값 | 근거 |
|------|--------|------|
| Precision | ≥ 0.20 | 전봇대 점검 비용 감당 가능한 허위경보율 |
| Recall | ≥ 0.60 | 과거 산불의 60% 이상 포착 (안전 최우선) |
| **F2 Score** | **≥ 0.40** | Recall 2배 가중 — 미발견이 더 위험 |

> Recall 중시 이유: 전봇대 점검 비용 < 산불 진압 비용 × 피해 규모

---

## 알려진 리스크

| 리스크 | 심각도 | 완화 방안 |
|--------|--------|-----------|
| ASOS 14개 지점으로 광범위한 강원도 커버 한계 (동해안/태백산맥 단절) | 높음 | 매칭 후 거리 분포 시각화, 20km 초과 매칭 경고 |
| 하절기(6~10월) 이상치가 위험 신호 오염 | 높음 | **11~5월 시즌 필터**로 원천 차단 |
| FWI 입력값 근사 오류 (정오 데이터 부재) | 중간 | 최고기온·최소습도 사용 — 보수적 과대평가로 안전 방향 |
| 과거 산불 좌표가 발화점인지 소실 면적 중심인지 불명확 | 중간 | 데이터 출처 확인, 규모별 반경 조정으로 커버 |
| Voronoi 배정 방식의 지형 경계 부정확 | 낮음 | 매칭 거리 threshold 설정 (예: 30km 초과 제외) |
| 지형 가중치만으로 평지 전봇대 과소평가 | 낮음 | terrain_weight 하한 0.5 보장 — 평지도 기상 위험 반영 가능 |
| Isolation Forest의 시계열 구조 미반영 | 낮음 | month sin/cos + drought_days로 보완 |

---

## 구현 우선순위

```
0순위 (완료) ★
  preprocessing/terrain_prep.py   ← DEM slope/aspect → terrain_weight 산출 (115,511개 전봇대)
  출력: 전주데이터_terrain_score.csv

1순위 (Foundation)
  preprocessing/aws_prep.py      ← 결측 interpolate + 파생 피처
  preprocessing/asos_prep.py     ← 결측 처리 + 실효습도
  preprocessing/merge.py         ← AWS-ASOS Haversine 매칭 + 11~5월 시즌 필터

2순위 (Core Model)
  preprocessing/fwi_prep.py      ← FWI 계산 (FFMC/ISI/BUI/FWI) + dryness_index + dry_wind_streak
  preprocessing/lightning_prep.py ← BallTree 낙뢰 집계
  model/isolation_forest.py       ← IF 학습 + anomaly score

3순위 (Spatial)
  model/grid_cluster.py           ← EPSG:5186 격자화 + Connected Components

4순위 (Validation)
  validation/wildfire_eval.py     ← precision/recall + F2 grid search

5순위 (Integration)
  main.py                         ← 전체 파이프라인 연결
```
