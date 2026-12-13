# 캠페인 반응 이력으로 7차 캠페인 예산 배분하기 (iFood)

**❓ 질문** 과거 캠페인에 반응한 고객은 다음 캠페인에도 반응할까? 그 효과는 세그먼트마다 다를까?  
**📌 결과** 과거 수락 고객의 6차 반응 오즈비 7.54배, 소비·인구통계를 통제해도 6.84배. 세그먼트 간 차이는 유의하지 않아(p=0.43) 수락 이력을 1차 기준으로 쓰고 세그먼트별로 예산을 나누자고 제안

> 모두의연구소 AIFFEL 데이터 인텔리전스 과정 · 프로젝트 1 (Insight Digging with ML, D025~D028)

| 기간 | 인원 / 내 역할 | 데이터 | 주요 도구 |
|---|---|---|---|
| 2026-08-21 ~ 08-25 | 팀 프로젝트 / 내 역할: 분석 설계와 분석 전반을 직접 수행 (분석 설계서 작성, 전처리, 로지스틱 회귀·통제변수 모형, k-prototypes 세그먼테이션, 교호작용 검정) | [Kaggle Marketing Campaign (iFood CRM)](https://www.kaggle.com/datasets/rodsaldanha/arketing-campaign), 원본 2,240행 → 전처리 후 2,036행 | Python, pandas, statsmodels(로지스틱 회귀), kmodes(k-prototypes), scikit-learn(PCA), matplotlib |

![k-prototypes 세그먼트 PCA 산점도](images/fig2_segments_pca.png)

**🎤 최종 발표자료**: [reports/presentation.pdf](reports/presentation.pdf) (20쪽, 7차 캠페인 예산 배분 제언 포함) · **📓 분석 노트북**: [notebooks/01_campaign_analysis.ipynb](notebooks/01_campaign_analysis.ipynb)

## 1. 문제 정의

CRM 팀이 7차 캠페인 대상을 고를 때, 6차 캠페인 반응(`Response`)이 "과거에 캠페인을 한 번이라도 수락한 경험(`AnyAccepted`)" 때문인지, 원래 반응성이 높은 고객 특성이 반영된 것인지 구분해야 한다. 이를 확인한 뒤 고객 세그먼트별로 이 연관이 다른지 보고, 세그먼트별 캠페인 예산 배분의 참고 근거를 얻는 것이 목표다. 과제의 가설(H1~H3)은 다음과 같이 노트북에 구현되어 있다.

- H1: 과거 수락 경험이 있으면 6차 반응의 오즈가 유의하게 높다.
- H2: 인구통계와 소비·채널 변수를 통제한 뒤에도 그 연관이 사라지지 않는다.
- H3: 그 연관이 세그먼트별로 다른가.

## 2. 데이터와 접근

- **데이터**: [Kaggle Marketing Campaign](https://www.kaggle.com/datasets/rodsaldanha/arketing-campaign). 고객 1명이 1행, 과거 5개 캠페인 수락 여부(`AcceptedCmp1~5`)와 6차 반응(`Response`)이 모두 있다. 원본 `marketing_campaign.csv`는 레포에 올리지 않았다 (`.gitignore`). 위 링크에서 받아 `data/raw/`에 둔다.
- **전처리** (노트북 cell 1 출력 기준)
  - 중복 201건(9.0%) 제거: 완전 중복 182건 삭제, `Response`만 상충하는 19건은 `Response=1` 행을 대표값으로 채택. 2,240행 → 2,039행.
  - `Income` 결측 24건과 이상치(>200,000) 1건은 중앙값(51,537)으로 대체. `Income=7500` 12건은 다른 컬럼 값이 서로 달라 중복이 아니라고 판단해 유지.
  - `Year_Birth<1940` 3건(114~121세) 제거. 2,036행.
  - `Education`의 2n Cycle은 Master로 편입, `Marital_Status` 재코딩 6건은 Single로 병합.
  - 파생변수: `Age`(2014년 기준), `Children`(Kidhome+Teenhome), `AnyAccepted`(과거 1~5차 중 1개 이상 수락).
  - 손익분기 반응률: 접촉비용 3 ÷ 매출 11 = 27.3% (`Z_CostContact`, `Z_Revenue` 값에서 계산).
- **방법**: 단순 로지스틱 회귀(H1) → 인구통계 통제 Model A → 소비·채널·참여도까지 통제한 Model B(H2) → 인구통계 기반 k-prototypes 세그먼트(k=4) → 세그먼트별 오즈비와 교호작용 모델·LR 검정(H3). p-value만 보지 않고 오즈비, 한계효과(%p), Cohen's d 환산값을 같이 봤다.
- **선택편향 접근**: 통제변수를 넣은 회귀 보정이다. **성향점수매칭(PSM)이나 이중차분법(DiD)은 수행하지 않았다** (노트북에 해당 코드 없음).

## 3. 결과

| 항목 | 수치 | 출처 (노트북 cell) |
|---|---|---|
| 전체 반응률 | 15.37% (손익분기 27.3%) | cell 1 |
| 과거 수락 경험 유무별 반응률 | 있음 41.4% / 없음 8.6% (차이 32.8%p) | cell 5 |
| H1 단순 로지스틱 오즈비 | 7.542 (95% CI 5.812~9.787), 한계효과 +22.7%p, Cohen's d 환산 1.114 | cell 4, 5, 6 |
| H2 Model A (인구통계 통제) | 오즈비 6.873 (95% CI 5.143~9.184), H1 대비 8.9% 감소 | cell 7 |
| H2 Model B (소비·채널·참여도 추가 통제) | 오즈비 6.840 (95% CI 4.868~9.609), H1 대비 9.3% 감소 | cell 8 |
| k-prototypes 선택 | k=4에서 silhouette 0.4633으로 최고 (k=2~8 비교) | cell 11 |
| 세그먼트별 오즈비 (H3) | 9.354 / 8.321 / 6.270 / 4.703 (4개 세그먼트 모두 p<0.0001) | cell 16 |
| 세그먼트 × AnyAccepted 교호작용 LR 검정 | LR=2.768, df=3, p=0.4288 (세그먼트 간 차이 유의하지 않음) | cell 17 |

![k 선택: Elbow와 Silhouette](images/fig1_kproto_elbow_silhouette.png)

세그먼트(`data/marketing_segmented.csv`의 `Segment_Name`, 반응률 기준 우선순위 순)

| 우선순위 | 세그먼트 | 인원 | 반응률 |
|---|---|---|---|
| 1 | VIP_Core_Customers | 423 | 24.3% |
| 2 | Senior_Stable_Customers | 574 | 15.7% |
| 3 | Low_Income_Young_Adults | 617 | 12.0% |
| 4 | Middle_Aged_MultiChild | 422 | 10.9% |

해석: 통제변수를 추가해도 오즈비가 7.5에서 6.8로 약 9%만 줄었다. 관측된 통제변수로 설명되는 선택 효과는 크지 않았다는 뜻이다. 다만 관측되지 않은 요인은 통제하지 못했다. 세그먼트별 오즈비 순서는 있으나 교호작용 검정이 유의하지 않아, 표본 규모로는 세그먼트 간 차이를 통계적으로 확정할 수 없다.

## 4. 제언

노트북에는 결론·제언 텍스트 셀이 없다 (마크다운 셀 0개). 최종 제언은 [발표자료](reports/presentation.pdf) 9~12쪽에 있다.

- 노트북 수치로 말할 수 있는 것: 과거 수락 이력이 있는 고객은 6차 반응률이 41.4%로 없는 고객(8.6%)보다 높고, 이 격차는 관측 변수를 통제해도 크게 줄지 않는다. 세그먼트별 차이는 통계적으로 확정되지 않았다.

## 5. 내가 한 일 · 한계

- **내가 한 일**: 분석 설계와 분석 전반을 직접 수행 (분석 설계서 작성, 전처리, 로지스틱 회귀·통제변수 모형, k-prototypes 세그먼테이션, 교호작용 검정).
- **한계**
  - 관측 데이터이며 PSM/DiD 등 준실험 설계를 쓰지 않았다. 관측되지 않은 교란은 통제되지 않는다.
  - Model B의 소비·채널 변수는 과거 수락의 결과일 수 있어(매개변수 위험), 오즈비를 "직접효과"로 단정할 수 없다 (cell 8 주석).
  - 노트북 cell 17의 기준 세그먼트 이름이 `high_Income_Young_Adults`로 쓰여 있으나 저장된 파일의 세그먼트명은 `VIP_Core_Customers`다. 코드가 의도대로 VIP를 기준으로 동작했는지(주석과 이름 불일치) 재확인이 필요하다.
  - 세그먼트 변수는 인구통계(Income, Age, Children, Education, Marital_Status)만 사용했다.

## 6. 폴더 구조 · 재현 방법

```
01-campaign-response-analysis/
├── README.md
├── reports/presentation.pdf           최종 발표자료 (20쪽)
├── notebooks/01_campaign_analysis.ipynb   분석 노트북 (실행 결과 저장, 마크다운 셀 없음)
├── data/
│   ├── marketing_clean.csv                전처리 완료본 (2,036행, 32컬럼)
│   ├── marketing_segmented.csv            + Cluster, Segment_Name, Segment_Priority (2,036행, 36컬럼)
│   └── raw/marketing_campaign.csv         원본 (Git 제외, Kaggle에서 내려받기)
└── images/                                README 그림 (노트북 출력에서 추출)
```

### 실행 환경

- 노트북 커널: Python 3.11.15 (`myenv`). `pip` 출력 기준 kmodes 0.12.2, numpy 2.4.6, scikit-learn 1.9.0, scipy 1.17.1 (노트북 cell 9 출력).
- 사용 패키지: pandas, numpy, statsmodels, scikit-learn, kmodes, matplotlib, scipy.
- 한글 폰트: cell 12는 `NanumGothic`, 다른 셀은 `Malgun Gothic`을 쓴다. 폰트가 없으면 그래프 한글이 깨진다 (Colab/Ubuntu: `apt-get install -y fonts-nanum` 후 런타임 재시작).

```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install pandas numpy scikit-learn statsmodels kmodes matplotlib scipy
```

### 실행 순서

셀은 위에서 아래로 순서대로 실행한다. 이전 셀의 변수(`df` 등)를 이후 셀이 재사용하므로 중간부터 실행하면 `NameError`가 난다.

| 셀 | 내용 | 산출물 |
|---|---|---|
| 0~1 | 폰트 설정, 원본 전처리 | `marketing_clean.csv` |
| 2~3 | 정제본 로드, `AnyAccepted` 정의 검증 | |
| 4~6 | H1 단순 로지스틱 회귀 (오즈비, 한계효과, Cohen's d) | 오즈비 7.542 |
| 7~8 | H2 Model A / Model B, VIF 점검 | 오즈비 6.873 / 6.840 |
| 9~14 | k-prototypes 준비, Elbow·Silhouette로 k 결정, k=4 클러스터링·PCA, gamma 실험 | 그림 2장 |
| 15 | 세그먼트 이름·우선순위 부여 후 저장 | `marketing_segmented.csv` |
| 16~17 | H3 세그먼트별 오즈비, 교호작용 모델, LR 검정 | LR p=0.4288 |

- 데이터 경로가 `C:\DI\[프로젝트1]\...`로 하드코딩되어 있다. 실행 전 `data/` 경로로 바꾼다.
- `pd.set_option('display.float_format', ...)`로 퍼센트 포맷을 켠 셀(cell 13, 14) 뒤에는 `pd.reset_option('display.float_format')`(cell 16)이 있어야 오즈비가 제대로 출력된다.
- k-prototypes 셀(Elbow, silhouette 거리행렬, gamma 실험)은 다른 셀보다 오래 걸린다.
- Restart & Run All 검증 여부는 확인되지 않았다 (확인 필요).
