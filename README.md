# 손글씨 이미지 분류 ML 프로젝트

> Colored MNIST 데이터셋 기반 손글씨 숫자 분류 모델 비교 분석 — CNN, Random Forest, KNN, SVM, SGD

## 프로젝트 개요

| 항목 | 내용 |
|------|------|
| **기간** | 2024.09 - 2024.12 |
| **팀 구성** | 5인 (팀 리더) |
| **과목** | 머신러닝 |
| **소속** | 숭실대학교 전자정보공학부 IT융합 |

## 주요 성과

- **Colored MNIST 데이터** 20,000장 생성 (전경/배경 색상 변환)
- EDA로 **4-9 간 혼동 패턴** 발견 → 회전/이동/노이즈 증강 전략 수립
- 5개 ML 모델 비교 분석: CNN, Random Forest, KNN, SVM, SGD
- 최종 정확도 **93.2% → 99.78%** 향상

## 기술 스택

- **Language**: Python
- **Deep Learning**: PyTorch, TensorFlow/Keras
- **Machine Learning**: scikit-learn (RandomForest, KNN, SVM, SGD)
- **Image Processing**: OpenCV, PIL, scikit-image
- **Visualization**: Matplotlib, Seaborn
- **Data**: NumPy, Pandas, SciPy

## 프로젝트 구조

```
├── notebook/
│   └── colored_mnist_classification.ipynb   # 전체 분석 노트북
├── requirements.txt
└── README.md
```

## 분석 파이프라인

```
데이터 생성 → 전경/배경 이진화 → 모델별 학습 → 성능 비교 → 증강 실험 → 최종 평가
```

### 1. Colored MNIST 데이터 생성
- `ColoredMNISTDataGenerator` 클래스로 20,000장 생성
- 전경(foreground) / 배경(background) 색상 분리
- 이진화 변환으로 색상 바이어스 제거

### 2. 모델 비교 실험

| 모델 | 전경 변환 정확도 | 배경 변환 정확도 |
|------|:---:|:---:|
| Random Forest | Baseline | Baseline |
| KNN | ○ | ○ |
| SVM | ○ | ○ |
| SGD | ○ | ○ |
| CNN (PyTorch) | **최고 성능** | **최고 성능** |

### 3. 데이터 증강 전략
- 회전 (rotation)
- 이동 (translation)
- 색상 배경 노이즈 추가
- 증강 후 재학습으로 모델 강건성 향상

## 실행 방법

```bash
pip install -r requirements.txt
jupyter notebook notebook/colored_mnist_classification.ipynb
```

## 핵심 발견

1. **색상 바이어스 문제**: 원본 Colored MNIST는 색상에 의존한 분류 발생 → 이진화로 해결
2. **4-9 혼동**: EDA 분석에서 필기체 숫자 4와 9의 형태적 유사성으로 인한 오분류 집중 발견
3. **CNN 우위**: 공간적 특성을 활용하는 CNN이 전통 ML 모델 대비 일관적으로 높은 성능
4. **증강 효과**: 데이터 증강이 모든 모델의 일반화 성능 향상에 기여
