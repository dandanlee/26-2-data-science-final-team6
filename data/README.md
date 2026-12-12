# 데이터 출처와 범위

[Telco_customer_churn.xlsx](Telco_customer_churn.xlsx)는 IBM Cognos Analytics의 가상 통신사 고객 예제입니다. 팀이 분석에 사용한 파일과 공개 배포본의 압축을 푼 엑셀 파일은 SHA-256 값이 같습니다. 원본의 행 순서까지 살려야 같은 고객이 평가 표본에 배정됩니다.

| 항목 | 내용 |
|---|---|
| 공개 배포본 | [Telco Customer Churn · Abdallah Wagih Ibrahim](https://www.kaggle.com/datasets/abdallahwagih/telco-customer-churn) · 버전 1 |
| 라이선스 표기 | [Kaggle 메타데이터](https://www.kaggle.com/api/v1/datasets/view/abdallahwagih/telco-customer-churn)의 Apache 2.0 · [전문](LICENSE.txt) |
| 원본 변경 | 없음 |
| SHA-256 | `1bcbc0ccc9b352175216979102628e579cfbde2c3ff57b005de168a433122640` |
| 관측 단위 | 가상 고객 한 명당 한 행, 총 7,043행 × 33열 |
| 결과변수 | `Churn Value`가 1이면 최근 한 달 이탈, 0이면 유지 |
| 금액 및 기간 | 요금은 미국 달러, 가입 기간은 개월 |

## 분석 입력

| 구분 | 열과 처리 방식 |
|---|---|
| 수치형 2개 | Tenure Months, Monthly Charges |
| 가구와 연령 | Senior Citizen, Partner, Dependents |
| 통신 서비스 | Phone Service, Multiple Lines, Internet Service |
| 부가서비스 | Online Security, Online Backup, Device Protection, Tech Support, Streaming TV, Streaming Movies |
| 계약과 청구 | Contract, Paperless Billing, Payment Method |
| 결과에 종속되거나 산출 시점이 불명확한 열 | Churn Label, Churn Reason, Churn Score를 학습에서 제외 |
| 식별자, 상수, 위치 | CustomerID, Count, Country, State, City, Zip Code, Lat Long, Latitude, Longitude를 학습에서 제외 |
| 기타 | Gender는 집단별 성능 점검에만 사용합니다. CLTV와 Total Charges는 기본 입력에서 제외합니다. 확장 입력 실험에서만 Total Charges로 요금 비율을 계산합니다. |

정제본은 노트북 1절에서 `runs/telco_clean_audit.csv`로 생성합니다. 누적 요금이 비어 있고 가입 기간이 0인 11명에게만 0을 넣고 `NoBillingHistory`를 추가합니다. 유지 고객의 해지 사유는 해당 사항이 없어 비워 둡니다. 이탈 이후 작성된 사유는 상담 가설을 세울 때만 사용합니다.

초기 검토에 쓰인 21열 CSV는 열 구성과 행 순서가 다릅니다. 이 분석에서 33열 엑셀 파일을 대체할 수 없습니다.
