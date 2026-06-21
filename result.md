# 강원도 전봇대 산불 위험 예측 파이프라인 실행 결과

## 실행 환경

- 분석 대상: 강원도 전봇대 115,511개
- 분석 기간: 2021-01-01 ~ 2025-12-31 (기상 데이터 연속 계산)
- 화재 위험 시즌: 11월 ~ 5월 (동절기 건조 강풍 시즌)
- 모델: Isolation Forest (비지도 이상치 탐지)

---

## 데이터 처리 요약

### 기상 데이터
| 구분 | 지점 수 | 데이터 행 수 |
|------|---------|-------------|
| AWS (자동기상관측소) | 91개 | 166,166행 |
| ASOS (종관기상관측소) | 14개 | 25,564행 |
| 낙뢰 | - | 2,896,192건 |

### 전처리 결과
- AWS-ASOS IDW 매칭: k=3 최근접, 30km 임계값
- 전봇대 → AWS 배정: 전체 115,511개 전봇대 모두 20km 이내 AWS 배정 완료
- FWI (Fire Weather Index): Van Wagner (1987) 공식 직접 구현 (FFMC→DMC→DC→ISI→BUI→FWI)
- 시즌 필터 적용 후 학습 행렬: 96,551행

---

## 모델 학습 결과

### 사용 피처 (17개)
FFMC, ISI, BUI, FWI, dryness_index, drought_days, dry_wind_streak,
최고기온(°C), temp_range, 최대 순간 풍속(m/s), 평균 풍속(m/s), wind_ma3,
wind_sin, wind_cos, 평균 해면기압(hPa), month_sin, month_cos

> 낙뢰 3개 피처(lightning_count_2km, lightning_max_intensity_2km, lightning_dry_compound)는
> 전봇대 단위 공간 집계 후 terrain 가중치와 함께 최종 점수에 반영

### Isolation Forest 파라미터
- n_estimators: 300
- contamination: 0.05
- 스케일러: RobustScaler

### Anomaly Score 분포
| 통계 | 값 |
|------|-----|
| 최솟값 | 0.4870 |
| 중앙값 | 0.5442 |
| 최댓값 | 0.7156 |

---

## 공간 군집화 결과

- 방법: EPSG:5186 100m 격자 → Connected Components (8-connectivity)
- 파라미터: T_percentile=80, min_cluster_size=10, K=20

| 항목 | 결과 |
|------|------|
| 위험 격자 셀 수 | 2,582개 |
| 전체 클러스터 수 | 365개 |
| Danger Cluster 수 (≥10셀) | 54개 |
| **decision=1 전봇대 수** | **20,604개 (17.84%)** |

### adjusted_score 계산식
```
adjusted_score = max_anomaly_score × terrain_weight × (1 + 0.15 × lightning_norm)
  - terrain_weight: 경사·사면 기반 지형 위험 가중치 (0.535 ~ 0.936)
  - lightning_norm: 반경 2km 낙뢰 밀도 정규화 (0 ~ 1)
```

---

## 검증 결과

### 검증 데이터
- 출처: 화재종별_신고재난_2022.csv (강원도 + 강원특별자치도)
- 필터: 11~5월 / 야외화재(산불·들불·야외) 376건
- 평가 대상: 전봇대 커버리지 bbox ±10km 내 화재 103건

### 성능 지표 (반경 3km 기준)

| 지표 | 값 | 목표 | 달성 |
|------|-----|------|------|
| Precision | **0.3779** | ≥ 0.20 | ✓ |
| Recall | **0.7087** | ≥ 0.40 | ✓ |
| **F2** | **0.6032** | ≥ 0.30 | ✓ |

- 커버리지 내 화재 103건 중 **73건 감지** (Recall 70.87%)
- danger 전봇대 20,604개 중 7,787개가 화재 반경 3km 내 위치 (Precision 37.79%)

> **평가 방식**: 전봇대 데이터가 강원도 일부 지역(lat 37.66~38.08, lon 127.53~128.03)만
> 커버하므로, 화재 중심(fire-centric) 메트릭 적용:
> - Recall = 커버리지 내 화재 중 decision=1 전봇대가 반경 R 이내에 있는 비율
> - Precision = decision=1 전봇대 중 반경 R 이내 화재가 있는 비율

---

## 출력 파일

| 파일 | 설명 |
|------|------|
| `output/aws_processed.parquet` | AWS 전처리 결과 |
| `output/asos_processed.parquet` | ASOS 전처리 결과 |
| `output/aws_fwi.parquet` | FWI 계산 결과 |
| `output/merged_full.parquet` | AWS+ASOS 병합 전체 |
| `output/merged_season.parquet` | 11~5월 시즌 필터 |
| `output/poles_base.parquet` | 전봇대 AWS 배정 결과 |
| `output/poles_lightning.parquet` | 낙뢰 피처 추가 결과 |
| `output/station_scores.parquet` | 지점별 max anomaly score |
| `output/isolation_forest.pkl` | 학습된 IF 모델 |
| `output/scaler.pkl` | RobustScaler |
| `output/poles_decision.parquet` | **최종 판정 결과 (decision 0/1)** |
| `test_hanjeon.csv` | 제출용: pole_id, lon, lat, decision |

---

## 실행 방법

```bash
cd kangwon_fire
python main.py                   # 전체 파이프라인
python main.py --no-grid-search  # 그리드 서치 제외 (빠른 실행)
```
