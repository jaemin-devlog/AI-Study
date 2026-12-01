# STEP 2. 순차 데이터 처리

**핵심 질문**\
단어의 순서와 이전 단어의 정보를 어떻게 기억하고 처리할까?

## 1. RNN (Recurrent Neural Network)

### 1.1 등장 배경

- **BoW, TF-IDF**는 단어의 순서와 문맥을 고려하기 어려움
- **Word2Vec**은 단어의 의미적 관계를 표현하지만 문장 내 순차적 관계를 학습하기 어려움

→ 단어의 등장 순서에 따라 문장의 의미가 달라질 수 있음\
→ 이전 단어의 정보를 기억하면서 현재 단어를 처리하는 구조 필요

### 1.2 정의 및 핵심 원리

- **정의**는 이전 시점의 정보를 Hidden State에 저장하고 다음 시점으로 전달하는 순환 신경망
- **목적**은 데이터의 순서와 이전 시점의 정보를 반영
- **핵심 원리**는 현재 입력과 이전 Hidden State를 이용하여 새로운 Hidden State 생성

![세 시점에 걸쳐 입력과 은닉 상태를 순차적으로 전달하며 같은 가중치를 공유하는 RNN 구조](assets/rnn-structure.png)

### 1.3 Hidden State

- **정의**는 이전 시점의 정보와 현재 입력의 정보를 결합하여 생성한 내부 상태 벡터
- **역할**은 이전 시점까지 처리한 정보를 다음 시점으로 전달

### 1.4 Hidden State 생성 과정

1. 현재 입력 벡터와 이전 Hidden State 입력
2. 현재 입력 벡터에 입력 가중치 행렬($W_x$) 곱셈
3. 이전 Hidden State에 은닉 가중치 행렬($W_h$) 곱셈
4. 두 연산 결과와 Bias를 더하여 가중합 계산
5. tanh 활성화 함수를 적용하여 비선형 변환
6. 현재 시점의 Hidden State 생성
7. 생성된 Hidden State를 다음 시점으로 전달

$$
h_t = \tanh(W_x x_t + W_h h_{t-1} + b)
$$

### 1.5 BPTT (Backpropagation Through Time)

**정의**\
시간 순서에 따라 연결된 RNN의 계산 구조를 따라 역전파를 수행하는 학습 방식

![각 시점에서 순전파와 손실을 계산하고 시간 역순으로 기울기를 전달하는 BPTT 구조](assets/bptt.png)

**학습 과정**

1. 각 시점의 Loss 계산
2. 시간 순서에 따라 펼쳐진 RNN 계산 구조를 역순으로 참조
3. 연쇄법칙을 이용하여 이전 시점으로 기울기 전달
4. 모든 시점에서 공유되는 가중치에 대한 기울기를 누적
5. Optimizer를 통해 가중치 갱신

### 1.6 RNN 학습 과정

**학습 예시**\
다음 단어 예측

| 입력 | 정답 |
| --- | --- |
| 나는 | 사과를 |
| 사과를 | 먹는다 |
| 먹는다 | EOS(문장 종료) |

1. 문장 입력
2. Tokenization을 통해 문장을 토큰 단위로 분리
3. Vocabulary를 참조하여 각 토큰을 Token ID로 변환
4. Embedding Matrix에서 각 Token ID에 해당하는 임베딩 벡터 추출
5. 초기 Hidden State를 0으로 설정
6. 첫 번째 토큰의 임베딩 벡터와 초기 Hidden State를 이용하여 새로운 Hidden State 생성
7. 생성된 Hidden State를 다음 시점으로 전달
8. 현재 토큰의 임베딩 벡터와 이전 Hidden State를 이용하여 새로운 Hidden State 생성
9. 각 시점의 Hidden State와 출력 가중치 행렬을 곱하여 Vocabulary 내 모든 토큰에 대한 예측 점수(Logits) 계산
10. Softmax를 적용하여 각 토큰의 예측 점수를 확률로 변환
11. 예측 확률과 실제 다음 토큰을 비교하여 Cross-Entropy Loss 계산
12. 각 시점에서 발생한 Loss를 합산 또는 평균
13. BPTT를 통해 시간의 역순으로 기울기를 전달하고 가중치의 기울기 계산
14. Optimizer를 통해 Embedding Matrix, 입력 가중치, 은닉 가중치, 출력 가중치 및 Bias 갱신
15. 다양한 문장에 대해 반복 학습

→ 단어의 순서와 이전 정보를 반영한 순차적 관계 학습

### 1.7 RNN의 한계

**① 장기 의존성 문제 (Long-term Dependency Problem)**

- 시점이 길어질수록 초반 정보가 약해지거나 소실될 가능성 증가
- 멀리 떨어진 단어 사이의 관계 학습에 어려움

**② 기울기 소실 및 폭주 (Vanishing / Exploding Gradient)**

- BPTT 과정에서 연쇄법칙에 의해 기울기가 반복적으로 곱해짐
- 기울기가 지나치게 작아지면 이전 시점과 관련된 관계 학습이 어려워짐
- 기울기가 지나치게 커지면 학습이 불안정해짐

**③ 순차 처리 구조**

- 시점 간 의존성으로 인해 병렬 처리에 제약
- 긴 시퀀스 처리 시 계산 시간 증가

### 다음 단계의 핵심 질문

RNN은 이전 정보를 기억할 수 있지만, 모든 정보를 하나의 Hidden State를 통해 전달하기 때문에 장기 기억에 한계가 존재

→ 중요한 정보는 장기간 유지하고 불필요한 정보는 제거할 수 없을까?\
→ [LSTM (Long Short-Term Memory)](02-LSTM.md) 등장

## 참고 자료

- [Finding Structure in Time — Elman, 1990](https://cogsci.ucsd.edu/~rik/courses/readings/elman90-fsit.pdf)
- [Backpropagation Through Time: What It Does and How to Do It — Werbos, 1990](https://www.cs.cmu.edu/~bhiksha/courses/deeplearning/Fall.2016/pdfs/Werbos.backprop.pdf)
- [기존 RNN 학습 노트](../../nlp/11-RNN의-구조와-순차-처리.md)

[STEP 2 목차](README.md) · [과정 목차](../README.md)
