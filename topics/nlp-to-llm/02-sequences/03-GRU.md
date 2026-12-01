# GRU (Gated Recurrent Unit)

## 1. 등장 배경

- **RNN**은 Hidden State를 통해 이전 정보를 전달하지만 긴 시퀀스에서 장기 의존성 학습에 어려움
- **LSTM**은 Cell State와 세 개의 Gate로 정보의 유지, 추가, 출력을 조절
- LSTM은 여러 Gate와 별도의 Cell State를 사용하므로 내부 구조와 연산이 복잡

→ 중요한 과거 정보를 유지하면서 더 간결하게 상태를 갱신하는 구조 필요\
→ 두 개의 Gate를 사용하는 GRU 등장

## 2. 정의 및 핵심 원리

- **정의**는 Reset Gate와 Update Gate를 이용하여 Hidden State를 갱신하는 순환 신경망
- **목적**은 이전 정보의 유지와 새 정보의 반영을 조절하여 장기 의존성 문제 완화
- **핵심 원리**는 이전 Hidden State와 현재 입력으로 후보 상태를 만들고, 이전 상태와 후보 상태의 반영 비율을 조절

**핵심 구성**

- **Hidden State**는 이전 정보를 담고 다음 시점으로 전달하는 상태 벡터
- **Reset Gate**는 후보 상태를 만들 때 이전 상태의 반영 정도를 조절
- **Update Gate**는 이전 상태의 유지와 후보 상태의 반영 비율을 조절
- **Candidate Hidden State**는 현재 입력과 이전 상태를 이용해 생성한 새로운 상태 후보

![세 시점의 GRU가 Hidden State를 순서대로 전달하고 같은 가중치를 공유하는 구조](assets/gru-architecture.svg)

![Reset Gate로 후보 상태를 만들고 Update Gate로 이전 상태와 결합하는 GRU 셀의 흐름](assets/gru-cell-flow.svg)

| 구성 요소 | 역할 |
| --- | --- |
| Hidden State | 현재 시점까지의 정보를 다음 시점으로 전달 |
| Reset Gate | 후보 상태 계산에 이전 정보를 얼마나 반영할지 결정 |
| Update Gate | 이전 상태와 후보 상태를 어느 비율로 결합할지 결정 |
| Candidate Hidden State | 새롭게 반영할 상태의 후보 생성 |

**입력 정보**

- $x_t$는 현재 입력 벡터
- $h_{t-1}$은 이전 Hidden State

**출력 정보**

- $h_t$는 현재 Hidden State
- $h_t$를 다음 시점의 상태와 필요한 출력층에 전달

> GRU는 별도의 Cell State 없이 Hidden State를 갱신하여 전달

## 3. Reset Gate (리셋 게이트)

**정의**\
후보 상태를 생성할 때 이전 Hidden State의 각 원소를 얼마나 사용할지 결정하는 Gate

**계산 과정**

1. 현재 입력 벡터와 이전 Hidden State 입력
2. 두 벡터를 연결(Concatenation)
3. 연결된 벡터에 Reset Gate의 가중치 행렬($W_r$)을 곱하고 Bias를 더하여 가중합 계산
4. Sigmoid를 적용하여 각 원소를 0~1 사이의 값으로 변환
5. Reset Gate 벡터 생성
6. Reset Gate와 이전 Hidden State를 원소별 곱셈
7. 후보 상태 계산에 사용할 이전 정보 결정

- 0에 가까울수록 후보 상태에 이전 정보를 적게 반영
- 1에 가까울수록 후보 상태에 이전 정보를 많이 반영

$$
r_t = \sigma(W_r[h_{t-1}, x_t] + b_r)
$$

$\sigma$는 Sigmoid 함수

## 4. Update Gate (업데이트 게이트)

**정의**\
현재 Hidden State를 생성할 때 이전 상태와 후보 상태를 어느 비율로 반영할지 결정하는 Gate

**계산 과정**

1. 현재 입력 벡터와 이전 Hidden State 입력
2. 두 벡터를 연결
3. 연결된 벡터에 Update Gate의 가중치 행렬($W_z$)을 곱하고 Bias를 더하여 가중합 계산
4. Sigmoid를 적용하여 각 원소를 0~1 사이의 값으로 변환
5. Update Gate 벡터 생성
6. Update Gate와 $1 - z_t$를 사용하여 이전 상태와 후보 상태의 반영 비율 결정

- 0에 가까울수록 후보 상태를 많이 반영
- 1에 가까울수록 이전 상태를 많이 유지

$$
z_t = \sigma(W_z[h_{t-1}, x_t] + b_z)
$$

> 이 문서에서 $z_t$는 이전 상태의 유지 비율

## 5. Candidate Hidden State (후보 은닉 상태)

**정의**\
현재 입력과 Reset Gate로 조절한 이전 Hidden State를 이용하여 생성하는 새로운 상태의 후보

**계산 과정**

1. Reset Gate와 이전 Hidden State를 원소별 곱셈
2. 조절된 이전 Hidden State와 현재 입력에 각각 가중치 행렬을 곱함
3. 두 연산 결과와 Bias를 더하여 가중합 계산
4. tanh를 적용하여 각 원소를 -1~1 사이의 값으로 변환
5. 후보 Hidden State 생성

$$
n_t = \tanh(W_n x_t + U_n(r_t \odot h_{t-1}) + b_n)
$$

- $W_n$은 현재 입력에 적용하는 가중치 행렬
- $U_n$은 조절된 이전 Hidden State에 적용하는 가중치 행렬
- $\odot$는 원소별 곱셈

> 후보 상태의 Reset Gate 적용 위치는 구현에 따라 다를 수 있음.\
> PyTorch의 GRU는 이전 상태에 가중치를 적용한 후 Reset Gate를 곱함.

## 6. Hidden State 갱신

**정의**\
이전 Hidden State와 후보 Hidden State를 Update Gate의 비율에 따라 결합하여 현재 Hidden State 생성

![Update Gate가 이전 상태와 후보 상태의 반영 비율을 결정하고 두 결과를 더하는 구조](assets/gru-update.svg)

**갱신 과정**

1. Update Gate와 이전 Hidden State를 원소별 곱셈하여 유지할 이전 정보 생성
2. $1-z_t$와 후보 Hidden State를 원소별 곱셈하여 반영할 새로운 정보 생성
3. 두 결과를 더하여 현재 Hidden State 생성
4. 생성된 Hidden State를 다음 시점과 필요한 출력층으로 전달

$$
h_t = z_t \odot h_{t-1} + (1-z_t) \odot n_t
$$

**계산 예시**

이전 상태가 0.6, 후보 상태가 0.2, Update Gate가 0.75인 경우

$$
h_t = 0.75 \times 0.6 + 0.25 \times 0.2 = 0.5
$$

→ 이전 상태의 75%와 후보 상태의 25%를 반영

| 구성 요소 | 핵심 역할 |
| --- | --- |
| Reset Gate | 후보 상태에 이전 정보를 얼마나 반영할까? |
| Candidate Hidden State | 어떤 새로운 상태를 후보로 만들까? |
| Update Gate | 이전 상태를 얼마나 유지할까? |
| Hidden State | 현재 시점에서 어떤 정보를 전달할까? |

## 7. GRU 학습 과정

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
6. 현재 입력 벡터와 이전 Hidden State로 Reset Gate와 Update Gate 계산
7. Reset Gate로 조절한 이전 상태와 현재 입력을 이용하여 후보 Hidden State 생성
8. Update Gate를 이용하여 이전 상태와 후보 상태를 결합
9. 생성된 Hidden State를 다음 시점으로 전달
10. 각 시점의 Hidden State와 출력 가중치 행렬을 곱하여 Vocabulary 내 모든 토큰에 대한 예측 점수(Logits) 계산
11. Softmax를 적용하여 각 토큰의 예측 점수를 확률로 변환
12. 예측 확률과 실제 다음 토큰을 비교하여 Cross-Entropy Loss 계산
13. 각 시점에서 발생한 Loss를 합산 또는 평균
14. BPTT를 통해 시간의 역순으로 기울기를 전달하고 가중치의 기울기 계산
15. Optimizer를 통해 Embedding Matrix, 각 Gate와 후보 상태의 가중치 및 Bias, 출력 가중치 갱신
16. 다양한 문장에 대해 반복 학습

→ 어떤 이전 정보를 유지하고 어떤 새로운 정보를 반영할지 학습

## 8. 장기 의존성 문제 완화 원리

**RNN**

- 매 시점에서 이전 Hidden State에 가중치 곱셈과 비선형 변환을 반복
- BPTT 과정에서 이전 시점으로 전달되는 기울기가 작아질 가능성 존재

**GRU**

- Update Gate로 이전 Hidden State와 후보 상태의 반영 비율 조절
- Update Gate가 1에 가까울 경우 이전 상태가 직접 전달되는 경로에서 정보와 기울기를 유지하기 유리

→ 장기 의존성 문제 및 기울기 소실 문제 완화

> 기울기 소실 문제를 완전히 해결하는 것은 아님

## 9. RNN · LSTM · GRU 비교

| 구분 | RNN | LSTM | GRU |
| --- | --- | --- | --- |
| 전달 상태 | Hidden State | Cell State, Hidden State | Hidden State |
| Gate | 기본 RNN에는 없음 | Forget, Input, Output | Reset, Update |
| 상태 갱신 | 입력과 이전 상태를 변환 | 기존 Cell State와 새로운 기억을 결합 | 이전 Hidden State와 후보 상태를 결합 |
| 핵심 특징 | 순서에 따라 상태 갱신 | 별도 기억 경로와 세 Gate로 정보 조절 | 두 Gate로 정보의 유지와 반영을 조절 |

## 10. GRU의 한계

**① 순차 처리 구조**

- 현재 시점의 연산에 이전 Hidden State 필요
- 시점 간 의존성으로 인해 병렬 처리에 제약

**② 장기 의존성 문제**

- 기본 RNN보다 장기 정보 유지에 유리한 경로 존재
- 매우 긴 시퀀스에서는 여전히 정보와 기울기 소실 가능성 존재

**③ 모델 선택과 성능**

- LSTM과 GRU의 성능과 계산 효율은 데이터, 모델 크기, 구현 및 작업에 따라 달라짐
- 검증 데이터와 실제 처리 환경에서 비교 필요

## 다음 단계의 핵심 질문

RNN, LSTM, GRU는 시퀀스의 정보를 순서대로 처리하고 Hidden State로 전달

→ 입력 시퀀스를 읽은 뒤 길이가 다른 출력 시퀀스는 어떻게 생성할 수 있을까?\
→ [Seq2Seq (Sequence-to-Sequence)](04-Seq2Seq.md) 등장

## 참고 자료

- [GRU를 제안한 RNN Encoder–Decoder 논문](https://arxiv.org/abs/1406.1078)
- [PyTorch GRU의 게이트 및 후보 상태 계산](https://docs.pytorch.org/docs/stable/generated/torch.nn.GRU.html)
- [기존 LSTM과 GRU 학습 노트](../../nlp/13-LSTM과-GRU의-작동-원리.md)

[← LSTM](02-LSTM.md) · [STEP 2 목차](README.md) · [과정 목차](../README.md)
