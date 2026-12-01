# Self-Attention (셀프 어텐션)

## 1. 등장 배경

- **Seq2Seq**는 Encoder가 입력을 순서대로 처리하고 Decoder가 출력을 생성
- **Bahdanau Attention**은 Decoder의 출력 시점마다 필요한 Encoder 정보를 선택
- RNN 기반 Encoder는 이전 시점의 상태를 계산한 뒤 현재 시점의 상태를 계산
- 입력 시퀀스 안에서도 각 토큰이 다른 토큰의 정보를 참조할 수 있는 구조 필요

→ 같은 시퀀스 안의 토큰 사이 관계를 직접 계산\
→ 각 토큰에 관련된 문맥 정보를 반영한 표현 생성

## 2. 정의 및 핵심 원리

- **정의**는 동일한 시퀀스에서 Query, Key, Value를 만들어 토큰 간 관계를 계산하는 Attention
- **목적**은 각 토큰이 필요한 다른 토큰의 정보를 모아 문맥 표현 생성
- **핵심 원리**는 현재 위치의 Query와 각 위치의 Key를 비교하고, 그 결과로 Value를 가중합

**학습 예시**\
나는 / 사과를 / 먹는다

- ‘먹는다’ 위치는 ‘나는’, ‘사과를’, ‘먹는다’의 정보를 참고
- 각 위치의 참고 비율은 입력과 학습된 가중치에 따라 달라짐
- 같은 시퀀스의 모든 위치가 각각 Query가 되어 자신만의 문맥 표현 생성

![같은 입력에서 Q, K, V를 생성하고 스케일링과 마스크를 거쳐 Value의 가중합을 만드는 단일 헤드 Self-Attention 구조](assets/self-attention-flow.svg)

| 구성 요소 | 역할 |
| --- | --- |
| Query ($Q$) | 현재 위치에서 어떤 정보를 참고할지 비교하는 기준 |
| Key ($K$) | 각 위치가 Query와 비교할 특징 |
| Value ($V$) | 각 위치에서 실제로 전달할 정보 |
| Attention Weight | 각 Query가 Key 위치를 참고하는 비율 |
| Attention Output | 각 위치의 Value를 가중합하여 만든 문맥 표현 |

> Self-Attention의 Q, K, V는 같은 시퀀스에서 생성\
> Encoder–Decoder Attention에서는 Decoder의 표현과 Encoder의 표현을 함께 사용

## 3. Query, Key, Value 생성

**정의**\
입력 시퀀스의 각 토큰 표현을 서로 다른 학습 가중치로 변환하여 Q, K, V 생성

**계산 과정**

1. 토큰별 입력 벡터를 순서대로 쌓아 입력 행렬 $X$ 구성
2. $X$에 Query 가중치 행렬 $W_Q$를 곱하여 $Q$ 생성
3. $X$에 Key 가중치 행렬 $W_K$를 곱하여 $K$ 생성
4. $X$에 Value 가중치 행렬 $W_V$를 곱하여 $V$ 생성
5. 같은 역할의 가중치를 모든 토큰 위치에 적용

```math
Q = XW_Q, \qquad K = XW_K, \qquad V = XW_V
```

**토큰 세 개의 형태 예시**

| 데이터 | 행렬 형태 | 의미 |
| --- | --- | --- |
| 입력 $X$ | $(3, 4)$ | 토큰 3개, 토큰당 특징 4개 |
| $Q$, $K$, $V$ | 각각 $(3, 4)$ | 이 예시에서는 각 투영 결과의 특징도 4개 |

→ $Q$는 필요한 정보를 찾는 기준\
→ $K$는 비교 대상\
→ $V$는 최종 출력에 전달할 정보

> Q와 K의 특징 차원은 내적을 위해 같아야 함\
> V의 특징 차원은 Q와 K의 특징 차원과 달라도 됨

## 4. Scaled Dot-Product Attention

**정의**\
Query와 Key의 내적 점수를 조절하고, Softmax로 계산한 가중치로 Value를 결합하는 Attention

**계산 과정**

1. Query와 각 Key를 내적하여 관련성 점수 계산
2. 내적 점수를 Key 특징 차원 $d_k$의 제곱근으로 나누어 스케일링
3. 필요한 경우 마스크로 참조할 수 없는 Key 위치의 점수 차단
4. 각 Query의 점수에 Softmax를 적용하여 Attention Weight 계산
5. 각 Value에 해당 Weight를 곱하여 가중합
6. 각 Query 위치의 Attention Output 생성

```math
\operatorname{Attention}(Q,K,V)
= \operatorname{softmax}\left(\frac{QK^{\mathsf T}}{\sqrt{d_k}} + M\right)V
```

- $d_k$는 Query와 Key의 특징 차원
- $M$은 차단할 위치의 점수를 제한하는 마스크
- Softmax는 각 Query 행에서 Key 위치별로 적용

### 4.1 스케일링이 필요한 이유

- 특징 차원이 커지면 내적 점수의 크기도 커질 수 있음
- 큰 점수 차이를 Softmax에 넣으면 가중치가 특정 위치에 지나치게 집중될 수 있음
- 가중치가 포화되면 작은 점수 변화에 대한 학습 신호가 약해질 수 있음

→ 내적 점수를 $\sqrt{d_k}$로 나누어 Softmax가 지나치게 포화되는 현상 완화

## 5. Attention Weight와 Value 가중합

**계산 예시**\
‘먹는다’ 위치의 Query로 세 Key를 비교한 결과

| 참고할 위치 | Query와 Key의 내적 점수 | 스케일링 후 점수 | Attention Weight |
| --- | ---: | ---: | ---: |
| 나는 | 2 | 1 | 약 0.212 |
| 사과를 | 4 | 2 | 약 0.576 |
| 먹는다 | 2 | 1 | 약 0.212 |

- $d_k=4$이므로 각 내적 점수를 $\sqrt{4}=2$로 나눔
- 세 점수에 Softmax를 적용한 Weight의 합은 반올림 전 기준 1
- 이 예시에서는 ‘사과를’의 Value를 가장 큰 비율로 반영

**Value 가중합 예시**

| 위치 | Value |
| --- | --- |
| 나는 | $[1, 0, 1, 1]$ |
| 사과를 | $[0, 1, 1, 0]$ |
| 먹는다 | $[1, 1, 0, 1]$ |

```math
\begin{aligned}
\mathrm{Output}_3 &\approx 0.212[1,0,1,1] + 0.576[0,1,1,0] + 0.212[1,1,0,1] \\
&= [0.424,0.788,0.788,0.424]
\end{aligned}
```

→ 각 Value의 같은 성분끼리 가중합하여 ‘먹는다’ 위치의 새 표현 생성\
→ 실제 Weight는 모델이 학습한 가중치와 입력에 따라 달라짐

## 6. 문장 전체의 행렬 계산

토큰 3개, 각 Q·K·V 벡터가 4차원인 경우

| 계산 단계 | 연산 | 결과 형태 |
| --- | --- | --- |
| Query와 Key 비교 | $QK^{\mathsf T}$ | $(3, 4) \times (4, 3) = (3, 3)$ |
| 스케일링과 Softmax | 각 Query 행의 점수를 Weight로 변환 | $(3, 3)$ |
| Value 가중합 | Attention Weight와 $V$ 결합 | $(3, 3) \times (3, 4) = (3, 4)$ |

- Attention Weight 행렬의 **행**은 정보를 찾는 Query 위치
- **열**은 참고 대상이 되는 Key와 Value 위치
- 세 번째 행과 두 번째 열은 ‘먹는다’가 ‘사과를’ 위치에 부여한 Weight
- 각 행의 Weight 합은 차단된 위치를 제외하고 1

→ 각 Query의 출력을 토큰 순서대로 모으면 토큰별 문맥 표현 완성

## 7. Masking (마스킹)

**정의**\
Query가 참고하면 안 되는 Key 위치를 제한하는 방법

**적용 과정**

1. Query와 Key의 내적 점수를 스케일링
2. 허용하지 않는 Key 위치의 점수에 음의 무한대에 해당하는 값 적용
3. Softmax로 허용된 위치에만 Weight 배분
4. 차단된 위치의 Value가 가중합에 반영되지 않도록 처리

### 7.1 Padding Mask

- 길이가 다른 시퀀스를 묶을 때 추가한 [PAD] 위치를 참고 대상에서 제외
- 예를 들어 ‘나는 / 사과를 / 먹는다 / [PAD]’에서 패딩에 해당하는 Key 열 차단
- 실제 토큰의 표현을 만들 때 패딩의 Value가 섞이지 않도록 조절

### 7.2 Causal Mask

- 현재 위치보다 뒤에 있는 토큰을 참조할 수 없도록 제한
- 다음 토큰 예측을 학습할 때 미래 정답을 미리 참조하지 않도록 조절
- 각 위치는 현재 토큰과 이전 토큰을 참고

![Query와 Key 위치를 표로 나타내고 각 Query에서 미래 토큰이 차단되는 범위를 보여 주는 Causal Mask](assets/self-attention-mask.svg)

**Causal Mask 예시**

| Query | 나는 | 사과를 | 먹는다 |
| --- | --- | --- | --- |
| 나는 | 참조 가능 | 차단 | 차단 |
| 사과를 | 참조 가능 | 참조 가능 | 차단 |
| 먹는다 | 참조 가능 | 참조 가능 | 참조 가능 |

→ 인코더의 양방향 Self-Attention은 패딩을 제외하고 앞뒤 문맥 참조 가능\
→ 자기회귀 디코더의 Self-Attention은 Causal Mask로 미래 위치 차단

## 8. 학습 및 추론에서의 정보 흐름

**학습 과정**

1. 토큰 ID를 임베딩으로 변환하고 위치 정보를 반영하여 입력 표현 구성
2. 입력 표현에서 Q, K, V 생성
3. 내적, 스케일링, 마스크, Softmax를 거쳐 Attention Weight 계산
4. Value 가중합으로 토큰별 문맥 표현 생성
5. 작업에 맞는 출력과 정답을 비교하여 Loss 계산
6. 역전파와 Optimizer를 통해 Q, K, V 투영 가중치를 포함한 모델의 가중치 갱신

**추론 과정**

1. 학습된 가중치로 새로운 입력의 Q, K, V 생성
2. 작업에 필요한 마스크를 적용하여 문맥 표현 계산
3. 분류나 다음 토큰 예측 등 작업에 맞는 출력 생성

→ 학습과 추론 모두 허용된 위치를 기준으로 Attention 계산\
→ 자기회귀 생성에서는 앞서 생성한 토큰을 이용해 다음 토큰을 순차적으로 생성

## 9. Self-Attention의 특징과 한계

**① 토큰 간 직접 참조**

- 같은 시퀀스 안에서 떨어진 위치도 한 Attention 연산에서 참조 가능
- 각 Query 위치가 다른 비율로 문맥 정보를 모을 수 있음

**② 행렬 기반 계산**

- 각 위치의 Q와 K 비교를 행렬 연산으로 함께 계산
- 전체 입력이 주어진 경우 RNN의 시점별 상태 갱신에 따른 순차 의존성 없이 처리 가능

**③ 위치 정보와 계산량**

- Attention만으로는 토큰의 순서를 구분하기 어려워 위치 정보 필요
- 토큰 수가 늘면 전체 토큰 쌍을 비교하는 Attention 점수 행렬도 커짐
- 자기회귀 생성에서는 이전 토큰이 생성된 뒤 다음 토큰을 선택하므로 생성 시점 간 순차 의존성 존재

## 다음 단계의 핵심 질문

하나의 Attention은 각 토큰이 참고할 정보를 하나의 가중합으로 모음

→ 서로 다른 표현 공간에서 여러 관계를 함께 계산할 수 없을까?\
→ [Multi-Head Attention](03-Multi-Head-Attention.md) 등장

## 참고 자료

- [Attention Is All You Need — Vaswani et al., 2017](https://arxiv.org/abs/1706.03762)
- [기존 Self-Attention과 QKV 학습 노트](../../nlp/15-Self-Attention과-QKV-생성.md)
- [기존 스케일 내적 어텐션과 마스크 학습 노트](../../nlp/16-스케일-내적-어텐션과-마스크.md)

[← Bahdanau Attention](01-Bahdanau-Attention.md) · [STEP 3 목차](README.md) · [Multi-Head Attention →](03-Multi-Head-Attention.md)
