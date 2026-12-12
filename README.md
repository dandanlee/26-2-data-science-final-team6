# 26-2.데이터과학특론 기말프로젝트 6조

## 통신 고객 이탈 예측 및 리텐션 타깃팅 수행 이력

[통합 노트북](telco_churn.ipynb) · [원본 데이터 및 출처](data/README.md) · [모델 파라미터](parameters/README.md) · [결과 검증표](results/verification.csv)

| 순서 | 수행 항목 | 주요 작업 | 결과 |
|---|---|---|---|
| 1 | 데이터 전처리 | 원본 7,043행 및 33열 검증, 결측치 처리, 누수 변수 제외, 8:2 층화 분할 | [전처리 내역](results/audit.csv) |
| 2 | EDA 및 가설검정 | 계약별 이탈률 비교, 월 요금 차이 검정, 추가 변수 17개 검정 및 Holm 보정 | [주가설](results/hypotheses.csv) · [추가 검정](results/exploratory_tests.csv) |
| 3 | 고객 유형 군집화 | PCA 적용, K-means와 DBSCAN 비교, 군집별 이탈률 검정 | [군집 특성](results/reference/cluster_profile.csv) |
| 4 | 모델링 | 파생변수 검증, 로지스틱 회귀·랜덤포레스트·XGBoost 학습, 중첩 교차검증 및 튜닝 | [검증 성능](results/reference/tuning_nested_oof.csv) |
| 5 | 평가 | 튜닝 전후 성능 비교, 최종 모델 선정, 정원별·고객군별 재현율 확인 | [테스트 성능](results/reference/tuning_test_final.csv) · [고객군별 평가](results/reference/segments.csv) |

## EDA 수행 내역

팀 전처리 및 EDA 자료 15~51쪽 기준으로 코드 재구성. [상세 결과표 41개](results/eda) 및 [주요 수치 대조 결과](results/eda/eda_verification.csv) 저장.

| 자료 위치 | 수행 항목 | 결과 예시 |
|---|---|---|
| 15~20쪽 | 전체·이탈 고객 구성비, 가입 기간 3구간 및 9구간, 계약별 Wilson 신뢰구간 산출 | [가입 기간 9구간](results/eda/eda_duration_nine.csv) |
| 21~28쪽 | 요금 사분위, 인터넷·결제·청구 교차분석, 상품 구성 표준화 | [월 요금 차이](results/eda/eda_fee_standardized.csv) |
| 29~37쪽 | 부가서비스 6종 및 회선별 비교, 계약과 가입 기간 표준화 전후 이탈률 검증 | [서비스별 격차](results/eda/eda_service_adjusted.csv) |
| 38~42쪽 | 성별·고령·가구 특성 비교, 도시 및 우편번호별 표본 수 확인 | [지역별 집계](results/eda/eda_geography.csv) |
| 43~44쪽 | 기존 점수·CLTV 사분위 및 계약별 이탈 사유 20종 집계 | [이탈 사유](results/eda/eda_reasons.csv) |
| 45~48쪽 | 주가설 2건 및 추가 변수 17개 검정, Holm 보정 | [검정 결과](results/exploratory_tests.csv) |
| 49~51쪽 | 조건별 이탈자 포착률 및 평가 기준 확인 | [조건별 집계](results/rule_funnel.csv) |

## 실행 조건 및 검증 내역

- 제한된 표본 활용을 위해 테스트 고객 1,409명을 분리한 뒤 학습 고객 5,634명에 층화 5겹 교차검증 적용
- 외부 학습 폴드 내 3겹 탐색 및 전체 학습 표본에서 5겹 재탐색 수행, 난수 시드 42 적용
- 로지스틱 회귀 대비 AP 차이의 95% 신뢰구간 하한이 0 초과이고 재현율 개선 폭이 3%p 이상인지 검증
- 튜닝 로지스틱 회귀 선정, 상위 282명에서 이탈자 187명 포착 및 재현율 50.0% 확인
- 팀 노트북 5개와 공통 모듈 2개, 고객군 검수 코드 통합
- 팀 정제본 및 분석 자료 기준으로 전처리와 EDA 재구현, 기존 결과표 21개 대조 완료

## 재현 방법

Python 3.14 환경에서 검증했다. 저장소에 원본 엑셀 파일과 탐색 결과가 포함돼 있어 별도 데이터 계정이나 API 키가 필요 없다.

```bash
git clone https://github.com/dandanlee/26-2-data-science-final-team6.git
cd 26-2-data-science-final-team6
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter lab telco_churn.ipynb
```

Windows PowerShell에서는 가상환경 활성화 줄을 `.\.venv\Scripts\Activate.ps1`로 바꾼다. macOS에서 XGBoost를 불러올 때 `libomp.dylib`를 찾지 못하면 Homebrew로 `brew install libomp`를 실행한다.

1. 저장소 최상위에서 노트북을 열고 **Restart Kernel and Run All Cells**를 실행한다.
2. 기본값 `RUN_SEARCH = False`는 저장한 폴드별 설정으로 모델을 모두 새로 학습한다. `True`는 후보 탐색까지 다시 수행하므로 시간이 더 걸린다.
3. 마지막 셀이 발표 결과표 20개와 고객군별 검수표 1개를 자동 대조한다. 정제본과 새로 계산한 CSV, JSON, 차트는 `runs/`에 생성된다. 발표 당시 파일은 덮어쓰지 않는다.
