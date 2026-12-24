## 안녕하세요, 김동현입니다

컴퓨터비전을 중심으로 공부하는 AI 엔지니어 지망생입니다.
모델을 돌려 보는 데서 멈추지 않고, **왜 그 방법을 골랐고 결과를 어떻게 믿을 수 있는지** 설명할 수 있는 엔지니어가 되려고 합니다.

### 이렇게 일합니다

- **기준선부터:** 단순한 규칙이나 모델의 점수를 먼저 재고, 그 점수를 넘는지로 개선 여부를 판단합니다.
- **한 번에 하나씩:** 같은 분할과 지표에서 한 요소씩 바꿔 비교합니다.
- **점수 뒤의 오답:** 전체 정확도보다 어떤 집단에서 예측이 틀렸는지를 먼저 봅니다.
- **한계도 기록:** 무엇이 안 됐고 다음에 무엇을 해 볼지까지 남깁니다.

### 대표 프로젝트

**[💊 알약 탐지와 분류](https://github.com/kimdonghyeon18/ai-portfolio/tree/main/projects/pill-detection)** (5인 팀, 모델 실험 담당)
- 학습 데이터에 없던 알약 18종을 찾아 보강하고, Kaggle Public 점수를 0.698에서 **1.000**으로 올렸습니다. Private 점수는 **0.99992**입니다.
- 비슷한 사진을 빼고 다시 학습해도 0.996임을 확인했습니다.
- `PyTorch` `YOLO11` `ResNet18` `OpenCV`

**[📄 문서 이미지 노이즈 제거](https://github.com/kimdonghyeon18/ai-portfolio/tree/main/projects/document-denoising)** (개인) · [웹 데모](https://huggingface.co/spaces/donyeon/document_denoising)
- U-Net 오토인코더로 검증 RMSE를 0.1551에서 **0.0128**로 낮췄습니다.
- 모델을 ONNX로 바꿔 서버 없이 브라우저에서 실행되게 배포했습니다.
- `PyTorch` `ONNX` `ONNX Runtime Web` `Gradio`

**그 밖의 프로젝트**
- [🚢 타이타닉 생존자 예측](https://github.com/kimdonghyeon18/ai-portfolio/tree/main/projects/titanic-survival): 과적합 원인을 오답에서 찾아 0.761에서 **0.787**로 개선
- [🏨 호텔 예약 취소 분석](https://github.com/kimdonghyeon18/ai-portfolio/tree/main/projects/hotel-cancellation): 예약 11만 건에서 취소 요인 5개를 찾아 대응 순서 제안

### 기술

- **딥러닝:** PyTorch (U-Net, 오토인코더, LSTM, ResNet), YOLO11 객체 탐지
- **데이터·머신러닝:** Python, NumPy, pandas, OpenCV, scikit-learn, matplotlib
- **배포:** ONNX, ONNX Runtime Web, Gradio, Hugging Face Spaces
- **협업:** Git, GitHub ([팀 프로젝트에서 PR 26건 병합](https://github.com/spy630-ux/AI_16_Part2/pulls?q=is%3Apr+author%3Akimdonghyeon18+is%3Amerged))

📚 전체 기록: [ai-portfolio](https://github.com/kimdonghyeon18/ai-portfolio)
