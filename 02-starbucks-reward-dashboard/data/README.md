# 데이터 안내

이 폴더의 데이터 파일은 용량(원본 JSON 약 42MB, 전처리 CSV 약 43MB) 때문에 Git에 올리지 않았다 (`.gitignore`). 이 README만 추적한다.

## 출처

[Kaggle: Starbucks app customer reward program data](https://www.kaggle.com/datasets/blacktile/starbucks-app-customer-reward-program-data). 라이선스는 확인 필요.

내려받은 파일을 아래처럼 둔다.

```
data/
├── 원본 데이터/      portfolio.json, profile.json, transcript.json
└── 전처리 데이터/    portfolio_전처리.csv, profile_전처리.csv, transcript_전처리.csv, offer_instance_table.csv
```

## 테이블 설명

원본 JSON은 한 줄에 레코드 하나인 JSON Lines 형식이며 `pd.read_json(..., lines=True)`로 읽는다.

| 파일 | 행 수 | 내용 |
|---|---|---|
| `원본 데이터/portfolio.json` | 10 | 오퍼 정의: `reward`, `channels`, `difficulty`, `duration`(일), `offer_type`(bogo / discount / informational), `id` |
| `원본 데이터/profile.json` | 17,000 | 고객 프로필: `gender`, `age`, `id`, `became_member_on`, `income`. `age=118`은 결측 대체값으로 보이며 `gender`·`income`이 함께 비어 있는 2,175명과 같다 |
| `원본 데이터/transcript.json` | 306,534 | 이벤트 로그: `person`, `event`(offer received / viewed / completed, transaction), `value`, `time`(관찰 시작 후 경과 시간, 최대 714시간) |
| `전처리 데이터/portfolio_전처리.csv` | 10 | `channels` 원-핫(`채널_web`, `채널_mobile`, `채널_social`), `보상비율` 추가 |
| `전처리 데이터/profile_전처리.csv` | 17,000 | `프로필입력여부`, `성별_통계용`, `소득구간`, `가입경과일` 등 추가 |
| `전처리 데이터/transcript_전처리.csv` | 306,137 | 완전 중복 397건 제거 |
| `전처리 데이터/offer_instance_table.csv` | 76,277 | 오퍼 수신 1건 = 1행인 오퍼 인스턴스 테이블. `is_viewed`, `viewed_time`, `is_completed`, `completed_time`, `reward_received`, `matched_amount`, `is_capped`, `dup_transaction_flag` 등. `02_h1_free_rider_test.ipynb`의 입력. 생성 코드는 이 레포에 없음 |

행 수는 `notebooks/01_eda_preprocessing.ipynb` cell 2, 17 출력과 파일 줄 수 기준이다.
