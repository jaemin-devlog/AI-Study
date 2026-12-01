# LSTM (Long Short-Term Memory)

## 1. 등장 배경

- **RNN**은 이전 시점의 정보를 Hidden State를 통해 전달
- 시퀀스가 길어질수록 초반 정보가 약해지거나 소실
- BPTT 과정에서 기울기 소실 및 폭주 발생
- 멀리 떨어진 단어 사이의 관계 학습에 어려움

→ 모든 정보를 Hidden State만으로 전달하는 구조에 한계\
→ 기존 정보를 장기간 유지할 수 있는 별도의 기억 공간 필요\
→ 중요한 정보는 유지하고 불필요한 정보는 제거하는 구조 필요

## 2. 정의 및 핵심 원리

- **정의**는 Cell State와 Gate를 이용하여 정보의 저장, 제거, 출력을 제어하는 순환 신경망
- **목적**은 RNN의 장기 의존성 문제와 기울기 소실 문제 완화

**핵심 원리**

- **Cell State**는 정보를 장기간 전달하는 기억 공간
- **Hidden State**는 현재 시점에서 외부 및 다음 시점으로 전달하는 상태 벡터
- **Gate**는 정보의 유지, 추가, 출력 정도를 제어하는 구조

![각 시점의 LSTM이 Cell State와 Hidden State를 다음 시점으로 전달하는 구조](assets/lstm-architecture.png)

![Forget, Input, Candidate, Output 연산과 Cell State 및 Hidden State의 전달 경로](assets/lstm-cell.png)

| 구성 요소 | 역할 |
| --- | --- |
| Cell State | 기존 기억을 유지하고 전달 |
| Hidden State | 현재 시점의 상태 및 출력 정보 전달 |
| Forget Gate | 기존 기억을 얼마나 유지할지 결정 |
| Input Gate | 새로운 기억 후보를 얼마나 저장할지 결정 |
| Candidate Cell State | 새롭게 저장할 기억 후보 생성 |
| Output Gate | Cell State의 정보를 얼마나 출력할지 결정 |

**입력 정보**

- $x_t$는 현재 입력 벡터
- $h_{t-1}$은 이전 Hidden State
- $C_{t-1}$은 이전 Cell State

**출력 정보**

- $h_t$는 현재 Hidden State
- $C_t$는 현재 Cell State

## 3. Forget Gate (망각 게이트)

![Forget Gate가 이전 Cell State의 유지 정도를 결정하는 구조](assets/lstm-forget-gate.png)

**정의**\
이전 Cell State의 각 원소를 얼마나 유지할지 결정하는 Gate

**계산 과정**

1. 현재 입력 벡터와 이전 Hidden State 입력
2. 두 벡터를 연결(Concatenation)
3. 연결된 벡터에 Forget Gate의 가중치 행렬($W_f$)을 곱하고 Bias를 더하여 가중합 계산
4. Sigmoid를 적용하여 각 원소를 0~1 사이의 값으로 변환
5. Forget Gate 벡터 생성
6. 이전 Cell State와 Forget Gate 벡터를 원소별 곱셈
7. 기존 기억 중 유지할 정보 결정

- 0에 가까울수록 기존 기억 제거
- 1에 가까울수록 기존 기억 유지

$$
f_t = \sigma(W_f[h_{t-1}, x_t] + b_f)
$$

## 4. Input Gate (입력 게이트)

![Input Gate와 기억 후보를 계산하는 구조](assets/lstm-input-gate.png)

**정의**\
새롭게 생성한 기억 후보의 각 원소를 얼마나 Cell State에 저장할지 결정하는 Gate

**계산 과정**

1. 현재 입력 벡터와 이전 Hidden State 입력
2. 두 벡터를 연결
3. 연결된 벡터에 Input Gate의 가중치 행렬($W_i$)을 곱하고 Bias를 더하여 가중합 계산
4. Sigmoid를 적용하여 각 원소를 0~1 사이의 값으로 변환
5. Input Gate 벡터 생성

- 0에 가까울수록 새로운 기억 후보를 저장하지 않음
- 1에 가까울수록 새로운 기억 후보를 많이 저장

$$
i_t = \sigma(W_i[h_{t-1}, x_t] + b_i)
$$

## 5. Candidate Cell State (기억 후보)

![현재 입력과 이전 Hidden State로 기억 후보를 만드는 과정](assets/lstm-candidate.png)

**정의**\
현재 입력과 이전 Hidden State의 정보를 바탕으로 Cell State에 새롭게 저장할 기억의 후보를 생성하는 과정

**계산 과정**

1. 현재 입력 벡터와 이전 Hidden State 입력
2. 두 벡터를 연결
3. 연결된 벡터에 기억 후보의 가중치 행렬($W_c$)을 곱하고 Bias를 더하여 가중합 계산
4. tanh를 적용하여 각 원소를 -1~1 사이의 값으로 변환
5. 새로운 기억 후보 벡터 생성
6. 기억 후보 벡터와 Input Gate 벡터를 원소별 곱셈
7. Cell State에 추가할 새로운 기억 결정

$$
\widetilde{C}_t = \tanh(W_c[h_{t-1}, x_t] + b_c)
$$

## 6. Cell State 갱신

![기존에 유지할 기억과 새롭게 저장할 기억을 결합하는 Cell State 갱신 구조](assets/lstm-cell-update.png)

**정의**\
기존 기억 중 유지할 정보와 새롭게 저장할 정보를 결합하여 현재 Cell State 생성

**갱신 과정**

1. 이전 Cell State와 Forget Gate 벡터를 원소별 곱셈하여 기존 기억 중 유지할 정보 생성
2. 새로운 기억 후보 벡터와 Input Gate 벡터를 원소별 곱셈하여 새롭게 저장할 정보 생성
3. 기존에 유지할 정보와 새롭게 저장할 정보를 더해 현재 시점의 Cell State 생성
4. 생성된 Cell State를 다음 시점으로 전달

$$
C_t = f_t \odot C_{t-1} + i_t \odot \widetilde{C}_t
$$

$\odot$는 원소별 곱셈

## 7. Output Gate (출력 게이트)

![LSTM 내부에서 각 게이트와 Cell State 및 Hidden State가 연결되는 구조](assets/lstm-output-gate.png)

**정의**\
현재 Cell State의 정보를 얼마나 Hidden State에 반영할지 결정하는 Gate

- **Output Gate**는 현재 기억을 얼마나 출력할지 결정
- **Hidden State**는 현재 Cell State의 정보를 선택적으로 반영한 상태 벡터

**계산 과정**

1. 현재 입력 벡터와 이전 Hidden State 입력
2. 두 벡터를 연결
3. 연결된 벡터에 Output Gate의 가중치 행렬($W_o$)을 곱하고 Bias를 더하여 가중합 계산
4. Sigmoid를 적용하여 각 원소를 0~1 사이의 값으로 변환
5. Output Gate 벡터 생성

- 0에 가까울수록 해당 기억을 Hidden State에 반영하지 않음
- 1에 가까울수록 해당 기억을 Hidden State에 많이 반영

$$
o_t = \sigma(W_o[h_{t-1}, x_t] + b_o)
$$

**Hidden State 생성 과정**

1. 현재 시점의 Cell State 입력
2. tanh를 적용하여 각 원소를 -1~1 사이의 값으로 변환
3. 변환된 Cell State와 Output Gate 벡터를 원소별 곱셈
4. 현재 시점의 Hidden State 생성
5. 생성된 Hidden State를 다음 시점 및 필요한 출력층으로 전달

$$
h_t = o_t \odot \tanh(C_t)
$$

![입력과 이전 상태에서 네 가지 계산을 거쳐 Cell State와 Hidden State를 생성하는 전체 흐름](assets/lstm-data-flow.png)

| 구성 요소 | 핵심 역할 |
| --- | --- |
| Forget Gate | 기존 기억을 얼마나 유지할까? |
| Input Gate | 새로운 기억을 얼마나 저장할까? |
| Candidate Cell State | 어떤 새로운 정보를 기억할까? |
| Cell State | 최종적으로 무엇을 기억할까? |
| Output Gate | 기억 중 얼마나 출력할까? |
| Hidden State | 현재 시점에서 어떤 정보를 전달할까? |

## 8. LSTM 학습 과정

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
5. 초기 Hidden State와 Cell State를 0으로 설정
6. 현재 입력 벡터와 이전 Hidden State 연결
7. Forget Gate를 통해 기존 기억의 유지 정도 결정
8. Input Gate와 Candidate Cell State를 통해 새롭게 저장할 정보 결정
9. 기존에 유지할 정보와 새롭게 저장할 정보를 더하여 Cell State 갱신
10. Output Gate와 현재 Cell State를 이용하여 Hidden State 생성
11. 생성된 Cell State와 Hidden State를 다음 시점으로 전달
12. 각 시점의 Hidden State와 출력 가중치 행렬을 곱하여 Vocabulary 내 모든 토큰에 대한 예측 점수(Logits) 계산
13. Softmax를 적용하여 각 토큰의 예측 점수를 확률로 변환
14. 예측 확률과 실제 다음 토큰을 비교하여 Cross-Entropy Loss 계산
15. 각 시점에서 발생한 Loss를 합산 또는 평균
16. BPTT를 통해 시간의 역순으로 기울기를 전달하고 가중치의 기울기 계산
17. Optimizer를 통해 Embedding Matrix, 각 Gate 및 기억 후보의 가중치와 Bias, 출력 가중치 갱신
18. 다양한 문장에 대해 반복 학습

→ 어떤 정보를 유지하고 제거하며 출력할지 학습

## 9. 장기 의존성 문제 완화 원리

**RNN**

- Hidden State를 통해 이전 정보 전달
- 매 시점에서 가중치 곱셈과 비선형 변환 반복
- BPTT 과정에서 기울기 소실 가능성 증가

**LSTM**

- 별도의 Cell State를 통해 기억 전달
- 원소별 곱셈과 덧셈을 이용하여 기존 기억 유지 및 새로운 기억 추가
- Forget Gate가 1에 가까울 경우 Cell State의 직접 전달 경로에서 기억과 기울기를 유지하기 유리

→ 장기 의존성 문제 및 기울기 소실 문제 완화

> 기울기 소실 문제를 완전히 해결하는 것은 아님

## 10. LSTM의 한계

**① 복잡한 내부 구조**

- Forget Gate, Input Gate, Output Gate 및 Candidate Cell State 연산 필요
- RNN보다 많은 가중치와 연산량 필요

**② 순차 처리 구조**

- 현재 시점의 연산에 이전 Hidden State와 Cell State 필요
- 시점 간 의존성으로 인해 병렬 처리에 제약

**③ 장기 의존성 문제**

- 기존 RNN보다 장기 기억에 유리
- 매우 긴 시퀀스에서는 여전히 정보 소실 가능성 존재

## 다음 단계의 핵심 질문

LSTM은 Cell State와 3개의 Gate를 이용하여 RNN의 장기 의존성 문제를 완화했지만, 내부 구조가 복잡하고 연산량이 증가

→ 별도의 Cell State 없이 더 간결한 Gate 구조로 장기 의존성 문제를 완화할 수 없을까?\
→ [GRU (Gated Recurrent Unit)](03-GRU.md) 등장

## 참고 자료

- [Long Short-Term Memory — Hochreiter and Schmidhuber, 1997](https://people.idsia.ch/~juergen/lstm1997-2024head.pdf)
- [Learning to Forget: Continual Prediction with LSTM — Gers, Schmidhuber and Cummins, 2000](https://sferics.idsia.ch/pub/juergen/FgGates-NC.pdf)
- [기존 LSTM과 GRU 학습 노트](../../nlp/13-LSTM과-GRU의-작동-원리.md)

[← RNN](01-RNN.md) · [STEP 2 목차](README.md) · [과정 목차](../README.md)
