# 🚲 자전거 대여 수요 예측 분석

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=Python&logoColor=white"> <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white"> <img src="https://img.shields.io/badge/LightGBM-00B300?style=for-the-badge&logo=lightgbm&logoColor=white"> <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=Jupyter&logoColor=white">

---

## 프로젝트 개요

### 분석 목표

자전거 대여 시스템 데이터를 활용하여 **대여 수요를 예측**하고, 수요 패턴을 분석해 인사이트를 도출한다.

* 일자별, 시간대별 수요 특성을 파악하여 **운영 효율화 방안** 제시
* 데이터 전처리, EDA, 모델링, 성능 평가 및 개선 과정을 포함한 **엔드투엔드 머신러닝 파이프라인 구현**

### 활용 데이터

* **데이터 출처**: Kaggle Bike Sharing Demand 데이터셋
* **주요 컬럼**: datetime, season, holiday, workingday, weather, temp, humidity, windspeed, casual, registered, count
* **데이터 수**: 약 17,000건의 대여 기록

---

## 분석 과정 및 주요 결과

### 데이터 탐색 (EDA)

* **연도별/월별/요일별/시간대별 분석**으로 수요 패턴 시각화
* 근무 여부, 날씨, 온도, 습도 등의 영향력 확인
* 이상치 검토 및 결측값 처리 전략 수립

### 특징 엔지니어링 (Feature Engineering)

* 날짜 변수(datetime) 분해 (연, 월, 일, 요일, 시간대 등)
* 범주형 변수 인코딩 및 필요 변수 선택
* 이상치 제거 및 결측값 대체

### 모델링 및 성능 평가

* **모델 사용**: RandomForest, XGBoost, LightGBM 등 앙상블 기반 모델
* **평가지표**: RMSE, R²
* Feature Selection 및 하이퍼파라미터 튜닝을 통한 성능 개선

### 주요 인사이트

1. **출퇴근 시간대(7-9시, 17-19시)** 수요가 집중적으로 발생
2. **날씨와 습도**가 수요 예측에 중요한 영향
3. 휴일과 근무일 패턴이 크게 다름 → 마케팅/운영 전략 차별화 필요

---

## 개선 및 추가 작업

* 모델 성능 고도화 (하이퍼파라미터 최적화, 추가 변수 도입)
* 실시간 예측 시스템으로 확장 가능성 검토
* 비정형 데이터(이벤트, 위치정보 등) 활용 시 수요 예측 정확도 향상 가능

---

## Directory Structure

```bash
├── README.md                     <- 프로젝트 요약 설명
├── ML_project.ipynb              <- 분석 통합 파일 (Jupyter Notebook)
├── reports                       <- 보고서 및 시각화 결과
│   ├── bike_demand_summary.pdf   <- 프로젝트 요약 보고서
│   └── visuals                   <- 분석 이미지/그래프 저장
│       ├── eda_plots.png
│       ├── feature_importance.png
│       └── model_performance.png
```

---

## 사용 기술 스택

* **언어**: Python (pandas, numpy, matplotlib, seaborn, scikit-learn, LightGBM)
* **환경**: Jupyter Notebook
* **주요 라이브러리**: scikit-learn, LightGBM, matplotlib, seaborn

---

## 참고 및 출처

* Kaggle Bike Sharing Demand Dataset
* Scikit-learn, LightGBM 공식 문서
