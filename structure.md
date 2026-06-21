# 테스트 폴더 구조 설명

## 개요

강원도 전봇대(전주) 단위 산불 발화 위험도 예측 파이프라인 프로젝트.  
설계서 → 원본 데이터 → 파이프라인 코드 → 실행 결과물이 모두 포함된 완성된 프로젝트 폴더.

---

## 설계 문서

| 파일 | 내용 |
|------|------|
| `kangwon_fire_pipeline_plan.md` | 파이프라인 전체 설계서 (핵심 아이디어, 데이터 현황, 모듈 설계) |
| `고려사항.md` | 파이프라인 구현 시 고려해야 할 도메인/기술 사항 |
| `공간데이터설명.md` | DEM·경사·사면 등 공간 데이터 컬럼 설명 |
| `result.md` | 파이프라인 실행 결과 요약 (성능 지표, 출력 파일 목록) |
| `structure.md` | 폴더 전체 구조 설명 (현재 파일) |

---

## 원본 데이터

| 파일 | 내용 |
|------|------|
| `전주데이터_DEM경사향추가.csv` | 전봇대 115,511개 좌표 + DEM 지형 정보 (고도·경사·사면) |
| `전주데이터_terrain_score.csv` | 전봇대별 지형 위험 점수 (경사·사면 기반 사전 계산) |
| `화재종별_신고재난_2022.csv` | 검증용 과거 화재 신고 데이터 (강원도 필터링) |
| `test_hanjeon.csv` | **제출용** — pole_id, lon, lat, decision (35MB) |

---

## 파이프라인 코드 (`kangwon_fire/`)

```
kangwon_fire/
├── __init__.py
├── config.py                        # 경로·하이퍼파라미터 설정
├── main.py                          # 전체 파이프라인 실행 진입점
├── data/
│   ├── poles/                       # 전봇대 데이터 심볼릭 경로
│   └── wildfires/                   # 화재 데이터 심볼릭 경로
├── preprocessing/
│   ├── aws_prep.py                  # AWS 자동기상관측 데이터 전처리
│   ├── asos_prep.py                 # ASOS 종관기상관측 데이터 전처리
│   ├── fwi_prep.py                  # FWI (산불기상지수) 계산 — Van Wagner(1987)
│   ├── lightning_prep.py            # 낙뢰 피처 생성 (반경 2km 집계)
│   └── merge.py                     # AWS + ASOS + 낙뢰 병합 (IDW 보간)
├── model/
│   ├── isolation_forest.py          # Isolation Forest 학습 및 anomaly score 계산
│   └── grid_cluster.py              # 100m 격자 클러스터링 + decision 판정
└── validation/
    └── wildfire_eval.py             # 과거 화재로 Precision / Recall / F2 평가
```

### 모듈별 역할 요약

| 파일 | 역할 |
|------|------|
| `config.py` | 경로·하이퍼파라미터 중앙 관리 |
| `main.py` | 전체 파이프라인 순서대로 호출 |
| `preprocessing/aws_prep.py` | AWS 일별 기상 데이터 전처리 및 결측 보간 |
| `preprocessing/asos_prep.py` | ASOS 데이터 전처리, AWS와 IDW(k=3, 30km) 병합 |
| `preprocessing/fwi_prep.py` | FFMC→DMC→DC→ISI→BUI→FWI 순차 계산 |
| `preprocessing/lightning_prep.py` | 반경 2km 낙뢰 밀도·강도·건조복합 피처 생성 |
| `preprocessing/merge.py` | 전봇대-AWS 배정 + 기상·지형·낙뢰 피처 병합 |
| `model/isolation_forest.py` | RobustScaler + Isolation Forest(n=300, c=0.05) 학습 |
| `model/grid_cluster.py` | EPSG:5186 100m 격자 → Connected Components → danger 판정 |
| `validation/wildfire_eval.py` | 화재 중심 Precision/Recall/F2 평가 (반경 3km 기준) |

---

## 보조 스크립트

| 파일 | 역할 |
|------|------|
| `terrain_prep.py` | 지형 위험 점수 사전 계산 (파이프라인 실행 전 1회) |
| `run_eval.py` | 검증만 단독 실행 (파이프라인 재실행 없이 평가) |
| `run_gridsearch.py` | 하이퍼파라미터 그리드 서치 단독 실행 |

---

## 출력 파일 (`output/`)

| 파일 | 설명 |
|------|------|
| `aws_processed.parquet` | AWS 전처리 결과 |
| `asos_processed.parquet` | ASOS 전처리 결과 |
| `aws_fwi.parquet` | FWI 계산 결과 |
| `merged_full.parquet` | AWS+ASOS 병합 전체 |
| `merged_season.parquet` | 11~5월 시즌 필터 적용 |
| `poles_base.parquet` | 전봇대-AWS 배정 결과 |
| `poles_lightning.parquet` | 낙뢰 피처 추가 결과 |
| `poles_aws_score.parquet` | 전봇대별 AWS 기상 점수 |
| `season_scored.parquet` | 시즌 anomaly score 계산 결과 |
| `station_scores.parquet` | 지점별 max anomaly score |
| `isolation_forest.pkl` | 학습된 Isolation Forest 모델 |
| `scaler.pkl` | RobustScaler |
| `poles_decision.parquet` | **최종 판정 결과 (decision 0/1)** |
| `poles_decision.csv` | 최종 판정 결과 CSV 버전 |

---

## 실행 방법

```bash
# 지형 점수 사전 계산 (최초 1회)
python terrain_prep.py

# 전체 파이프라인 실행
cd kangwon_fire
python main.py

# 그리드 서치 제외 (빠른 실행)
python main.py --no-grid-search

# 검증만 단독 실행
python ../run_eval.py

# 그리드 서치만 단독 실행
python ../run_gridsearch.py
```

---

## 최종 성능 결과

- **분석 대상:** 강원도 전봇대 115,511개
- **모델:** Isolation Forest (비지도 이상치 탐지)
- **검증 데이터:** 화재종별_신고재난_2022.csv (강원도, 11~5월 야외화재 376건)

| 지표 | 값 | 목표 | 달성 |
|------|-----|------|------|
| Precision | 0.3779 | ≥ 0.20 | ✓ |
| Recall | **0.7087** | ≥ 0.40 | ✓ |
| F2 | **0.6032** | ≥ 0.30 | ✓ |

- 커버리지 내 화재 103건 중 **73건 감지** (Recall 70.87%)
- decision=1 전봇대: **20,604개 (17.84%)**
