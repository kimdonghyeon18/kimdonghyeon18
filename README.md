## 안녕하세요, 김동현입니다

AI 엔지니어 부트캠프에서 머신러닝과 딥러닝을 공부하고 있습니다.
모델을 돌려 보는 데서 멈추지 않고, **왜 그 방법을 골랐고 결과를 어떻게 믿을 수 있는지** 설명할 수 있는 엔지니어가 되려고 합니다.

### 이렇게 일합니다

- **기준선부터:** 단순한 규칙이나 모델의 점수를 먼저 재고, 그 점수를 넘는지로 개선 여부를 판단합니다.
- **한 번에 하나씩:** 같은 분할과 지표에서 한 요소씩 바꿔 비교합니다.
- **점수 뒤의 오답:** 전체 정확도보다 어떤 집단에서 예측이 틀렸는지를 먼저 봅니다.
- **한계도 기록:** 무엇이 안 됐고 다음에 무엇을 해 볼지까지 남깁니다.

### 프로젝트

| 프로젝트 | 한 줄 요약 |
| --- | --- |
| [💊 알약 탐지와 분류](https://github.com/kimdonghyeon18/ai-portfolio/tree/main/projects/pill-detection) (5인 팀) | 학습 데이터에 없던 알약 18종을 찾아 보강해 0.747 → **0.957**, 이후 Kaggle Public **1.000**을 기록하고 데이터 누수까지 검증 |
| [🏨 호텔 예약 취소 분석](https://github.com/kimdonghyeon18/ai-portfolio/tree/main/projects/hotel-cancellation) | 예약 11만 건에서 다른 요인으로 나눠 봐도 유지되는 취소 요인 5개를 찾아, 호텔별 대응 우선순위 제안 |
| [🚢 타이타닉 생존자 예측](https://github.com/kimdonghyeon18/ai-portfolio/tree/main/projects/titanic-survival) | 교차검증 1위 모델이 리더보드에서 기준선보다 낮았던 원인을 오답 분석으로 찾아, 0.761 → **0.787**로 개선 |
| [📄 문서 이미지 노이즈 제거](https://github.com/kimdonghyeon18/ai-portfolio/tree/main/projects/document-denoising) | 층을 늘린 모델이 "모두 흰색"에 갇힌 원인을 학습률에서 찾고, U-Net 오토인코더로 RMSE 0.1551 → **0.0128** (Kaggle 0.01837) |

### 기술

- **언어·분석:** Python · pandas · NumPy · matplotlib · seaborn
- **머신러닝:** scikit-learn (Pipeline, 교차검증, 하이퍼파라미터 튜닝, 앙상블)
- **딥러닝:** PyTorch (CNN 오토인코더 · U-Net · LSTM 오토인코더 · ResNet 분류), YOLO11 객체 탐지
- **배포:** Gradio 데모 앱

### 지금 배우는 것

딥러닝 기본기(PyTorch · CNN · RNN · AutoEncoder) ✅ → **컴퓨터비전**(분류 · 객체 인식 · 세그멘테이션) → 팀 프로젝트(알약 탐지) ✅

📚 학습 기록: [ai-portfolio](https://github.com/kimdonghyeon18/ai-portfolio)
