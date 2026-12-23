# AI 기초 노트

유튜브 영상으로 짠 AI 커리큘럼을 차수별로 정리한 인터랙티브 공부 노트입니다. 각 차수는 원문 영상의 순서와 예시 숫자를 따르고, 영상에 없는 설명·그림은 (보충)으로 표시합니다.

## 파일

| 파일 | 내용 |
|---|---|
| `ai.html` | 첫 페이지. 차수 목록 |
| `ai-stage1.html` | 1차. 선형회귀와 경사하강법 (개요, 1~4장, 용어·기호) |
| `ai-stage2.html` | 2차. 역전파와 신경망 (개요, 1~4장, 용어·기호) |
| `ai-stage3.html` | 3차. 합성곱 신경망 (개요, 1~5장, 용어·기호) |
| `ai-stage4.html` | 4차. 오토인코더와 U-Net (개요, 1~5장, 용어·기호) |
| `ai-stage5.html` | 5차. VAE와 GAN (개요, 1~5장, 용어·기호) |
| `ai-stage6.html` | 6차. Transformer와 ViT (개요, 1~6장, 용어·기호) |
| `ai-stage7.html` | 7차. 디퓨전 (개요, 0~7장, 용어·기호) |
| `ai-stage8.html` | 8차. DiT와 MMDiT (개요, 0~7장, 용어·기호) |

모든 페이지 위쪽의 차수 메뉴로 다른 차수와 미적분 노트로 이동할 수 있습니다. 각 페이지는 한 파일 안에 CSS와 JS가 모두 들어 있습니다.

## 보는 법

- 그림 아래 ▶를 누르면 자막과 식이 바뀌며 장면별로 재생됩니다.
- ⏮ ⏭나 장면 점을 누르면 원하는 장면에서 멈춰 볼 수 있습니다.
- 색 뜻(1차): 파랑 = 측정한 데이터, 보라 = 모델(직선)과 예측값, 빨강 = 잔차·오차·손실, 초록 = 손실 곡선의 기울기, 주황 = 한 번에 움직이는 걸음(Step Size).
- 색 뜻(2차): 파랑 = 순전파 값, 초록 = 그래디언트, 주황 = 국소 그래디언트, 보라 = 가중치·바이어스, 빨강 = 손실.
- 색 뜻(3차): 파랑 = 입력, 보라 = 필터·가중치, 초록 = feature map, 주황 = 현재 위치·풀링, 빨강 = 오류율·문제점.
- 색 뜻(4차): 파랑 = 입력·복원, 보라 = 인코더·디코더·필터, 초록 = 잠재 표현·작은 입력, 주황 = 현재 위치·풀링, 빨강 = 오차·한계.
- 색 뜻(5차): 파랑 = 입력·진짜 데이터·복원, 보라 = 인코더·디코더·생성자·학습 중인 분포, 초록 = 잠재 공간·μ와 σ·판별자, 주황 = 무작위로 뽑는 값·확률, 빨강 = 손실·문제점.
- 색 뜻(6차): 파랑 = 토큰·임베딩(데이터), 보라 = 가중치 행렬 W, 주황 = 쿼리·키·어텐션 점수, 초록 = 값·업데이트·확률, 빨강 = 마스킹·문제점.
- 색 뜻(7차): 파랑 = 깨끗한 이미지 x₀·데이터, 주황 = 더하는 잡음 ε·무작위 값, 보라 = 신경망·예측값, 초록 = 시간 단계 t·잡음 스케줄·조건, 빨강 = 손실·문제점.
- 색 뜻(8차): 파랑 = 이미지·이미지 토큰(패치), 주황 = 텍스트·텍스트 토큰, 초록 = 시간·클래스 같은 조건과 γ·β·α, 보라 = 학습하는 층·가중치, 빨강 = 계산 비용·문제점.
- 글꼴: 본문 Pretendard, 수식 STIX Two Text.

## 이미지 출처

- 6·7·8차의 사진: NASA 우주비행사 사진(퍼블릭 도메인), scikit-image 라이브러리 내장본. 잡음은 노트의 식으로 직접 계산.
- 7차 5장 실험: scikit-learn 내장 손글씨 숫자(UCI, CC BY 4.0)로 직접 학습한 작은 DDPM의 생성 결과. 코드는 `src/stage7/ddpm_digits.py`.

## 8차 원문 자료

- 영상: Julia Turc, Diffusion Transformers (ViT, DiT, MMDiT)
- 논문: Peebles, Xie, Scalable Diffusion Models with Transformers (arXiv 2212.09748)
- 논문: Esser 외, Scaling Rectified Flow Transformers for High-Resolution Image Synthesis (arXiv 2403.03206)

## 미분

미분은 다시 설명하지 않고 [미적분학의 본질 노트](https://juhong-park0823.github.io/The-Essence-of-Calculus/calculus.html)의 해당 장으로 연결합니다.

## 7차 원문 영상

- [But how do AI images and videos actually work?](https://www.youtube.com/watch?v=iv-5mZ_9CPY) — Welch Labs (3Blue1Brown 게스트 영상)
- [Diffusion Models: DDPM | Generative AI Animated](https://www.youtube.com/watch?v=EhndHhIvWWw) — Deepia
- [The physics behind diffusion models](https://www.youtube.com/watch?v=R0uMcXsfo2o) — Julia Turc (추가 자료)

## 6차 원문 영상

- [트랜스포머, ChatGPT가 트랜스포머로 만들어졌죠. - DL5](https://www.youtube.com/watch?v=g38aoGttLhI) — 3Blue1Brown 한국어 (원본 wjZofJX0v4M)
- [그 이름도 유명한 어텐션 - DL6](https://www.youtube.com/watch?v=_Z3rXeJahMs) — 3Blue1Brown 한국어 (원본 eMlx5fFNoYc)
- [Vision Transformer](https://www.youtube.com/watch?v=vJF3TBI8esQ) — AGI Lambda

## 5차 원문 영상

- [Variational Autoencoders | Generative AI Animated](https://www.youtube.com/watch?v=qJeaCHQ1k2w) — Deepia
- [MIT 6.S191 Lecture 4: Deep Generative Modeling](https://www.youtube.com/watch?v=R8V8CbuxryI) — MIT 6.S191 (2026)

## 4차 원문 영상

- [Autoencoders | Deep Learning Animated](https://www.youtube.com/watch?v=hZ4a4NgM3u0) — Deepia
- [Transpose Convolutions](https://www.youtube.com/watch?v=qb4nRoEAASA) — Andrew Ng (DeepLearning.AI)
- [U-Net Architecture](https://www.youtube.com/watch?v=oQxrjl3INEY) — Andrew Ng (DeepLearning.AI)

## 3차 원문 영상

- [Neural Networks Part 8: Image Classification with Convolutional Neural Networks (CNNs)](https://www.youtube.com/watch?v=HGwBXDKFk9I) — StatQuest
- [Lecture 5: Image Classification with CNNs](https://www.youtube.com/watch?v=f3g1zGdxptI) — Stanford CS231n (2025)
- [Lecture 6: CNN Architectures](https://www.youtube.com/watch?v=aVJy4O5TOk8) — Stanford CS231n (2025)

## 2차 원문 영상

- [Lecture 4 | Introduction to Neural Networks](https://www.youtube.com/watch?v=d14TUNcbn1k) — Stanford CS231n (2017)
- [What is a Neuron?](https://www.youtube.com/watch?v=LHOLedaY2so) — Architecture Bytes - AI
- [Why Do We Need Activation Functions in Neural Networks?](https://www.youtube.com/watch?v=DaixewJTF8k) — NeuralNine
- 3Blue1Brown 한국어 DL1~4 (4장에서 링크)
- 3Blue1Brown 미적분학의 본질 4편 (미적분 노트로 대신)

## 1차 원문 영상

- [Linear Regression in 3 Minutes](https://youtu.be/3dhcmeOTZ_Q) — 3-Minute Data Science
- [38 Mean Squared Error](https://www.youtube.com/watch?v=RQqGEjeYnxc) — cantus
- 3Blue1Brown 미적분학의 본질 1~3편 (미적분 노트로 대신)
- [Gradient Descent, Step-by-Step](https://youtu.be/sDv4f4s2SB8) — StatQuest with Josh Starmer
