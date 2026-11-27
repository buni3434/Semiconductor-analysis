# Semiconductor-analysis
wafer-defect-prediction/
├── README.md                  # 프로젝트 개요, 결과 요약, 실행 방법
├── requirements.txt           # pandas, numpy, scikit-learn, shap, joblib
├── .gitignore
├── data/
│   ├── raw/                   # 공정별 원본 CSV 6개 (용량 큰 경우 제외)
│   └── merged_data.csv        # 용량 확인 후 포함 여부 결정
├── notebooks/
│   └── 불량_예측_모델4.ipynb    # 파일명을 defect_prediction_model.ipynb처럼 영문으로 바꾸는 것을 권장
├── models/                    # .pkl 파일 (용량 크면 제외)
├── dashboard/
│   └── wafer_defect_dashboard.html
└── docs/
    └── 최종_발표.pdf
