# 추론 통계 & 실험 설계 과제

주택 판매가격 데이터와 모바일 게임 A/B 테스트 데이터를 추론 통계로 분석하고, 결과를 바탕으로 업무 권고를 정리한 과제입니다.

## 파일 구성

| 파일 | 내용 | 사용 데이터 |
|---|---|---|
| `Part1_주방품질_두집단비교.ipynb` | Gd와 TA 등급의 가격 비교 (Welch t검정, Cohen's d) | `ames_housing.csv` |
| `Part2_주방품질_다집단비교.ipynb` | Ex, Gd, TA 등급의 가격 비교 (ANOVA, Tukey HSD) | `ames_housing.csv` |
| `Part3_건축연도_회귀분석.ipynb` | 건축연도와 가격의 단순선형회귀, 잔차 진단 | `ames_housing.csv` |
| `Part4_게임_AB테스트.ipynb` | 진행 제한 위치(gate_30, gate_40) A/B 테스트 | `cookie_cats.csv` |
| `의사결정_요약.md` | 업무별 핵심 결과와 권고, 심화 내용 | - |

## 실행 환경

| 항목 | 버전 |
|---|---|
| Python | 3.15.2 |
| numpy | 2.5.4 |
| pandas | 3.1.1 |
| scipy | 1.18.1 |
| statsmodels | 0.15.0 |
| matplotlib | 3.11.2 |
| seaborn | 0.13.2 |

```bash
pip install numpy==2.5.4 pandas==3.1.1 scipy==1.18.1 statsmodels==0.15.0 matplotlib==3.11.2 seaborn==0.13.2
```

노트북은 VS Code에서 작성했습니다.

## 데이터 저장 위치와 출처

데이터 파일은 저장소에 포함하지 않았습니다. 아래 폴더에서 CSV 두 개를 내려받아 **노트북과 같은 폴더**에 저장합니다.

- 출처: [과제 제공 데이터 폴더](https://drive.google.com/drive/folders/1f9J5ZA7Uk3I3TY17fBbRjXdoaWjuYmLI?usp=drive_link)
- `ames_housing.csv`: 주택 판매가격 데이터, 1,460행
- `cookie_cats.csv`: 모바일 게임 Cookie Cats의 A/B 테스트 데이터, 90,189행

## 실행 순서

1. 저장소를 내려받고 위의 라이브러리를 설치합니다.
2. CSV 두 개를 노트북과 같은 폴더에 넣습니다.
3. Part 1, Part 2, Part 3, Part 4 순서로 노트북을 엽니다.
4. 노트북마다 커널을 재시작하고 위에서 아래로 모두 실행합니다.

각 노트북은 데이터를 따로 불러오므로 하나씩 실행해도 됩니다. Part 2의 표본은 `random_state=18`로 고정되어 있어 다시 실행해도 결과가 같습니다.
