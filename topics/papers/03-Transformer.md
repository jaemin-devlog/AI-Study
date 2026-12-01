# Transformer — Attention Is All You Need

> Self-Attention으로 토큰 사이의 관계를 계산하고, 이를 Encoder–Decoder 구조에 결합하여 번역하는 Transformer의 원리와 실험 결과를 살펴본다.

- **발표 논문:** Vaswani et al., [Attention Is All You Need](https://arxiv.org/abs/1706.03762), NIPS 2017
- **관련 연구:** Bahdanau, Cho, Bengio, [Neural Machine Translation by Jointly Learning to Align and Translate](https://arxiv.org/abs/1409.0473), 2014
- **정리 기준:** 논문 세미나 교안 「Transformer」 p.1–17. 아래 그림과 표는 해당 교안에 수록된 원 논문의 자료를 발췌한 것이다.

# 1. Transformer의 연구 배경과 핵심 아이디어

## 1.1 RNN 기반 Attention의 한계

**① 기존 Encoder–Decoder와 Attention**

- LSTM 기반 Seq2Seq는 입력 문장을 처리하고 출력 문장을 순차적으로 생성함.
- Bahdanau Attention은 Decoder가 필요한 입력 위치의 정보를 참조하도록 개선함.
- 하지만 입력 문장의 문맥 표현을 만드는 과정은 여전히 순차적으로 계산하는 RNN에 의존함.

**② 순차 연산의 제약**

- 이전 시점의 상태가 계산되어야 다음 시점의 상태를 계산할 수 있음.
- 시퀀스의 시간축을 따라 계산을 병렬화하기 어려움.
- 멀리 떨어진 토큰의 정보는 여러 시점을 거쳐 전달됨.

## 1.2 Transformer의 등장

Transformer는 순환 연산을 제거하고 **Attention을 중심으로 입력과 출력의 문맥 표현을 생성**하는 Encoder–Decoder 아키텍처를 제안함.

**Self-Attention:** 같은 시퀀스의 토큰 사이에서 관련성을 계산하여 각 토큰의 표현에 다른 토큰의 정보를 반영하는 방법.

→ 토큰 사이의 관계를 행렬 연산으로 함께 계산하고, 멀리 떨어진 토큰도 직접 참조할 수 있음.

# 2. Self-Attention의 핵심 연산

## 2.1 Query, Key, Value

입력 토큰이 다른 토큰의 정보를 얼마나 반영할지 계산하기 위해 입력 벡터를 세 가지 표현으로 변환함.

| 구성 요소 | 역할 |
| --- | --- |
| Query (Q) | 현재 토큰이 필요한 정보를 판단하는 데 사용하는 벡터 |
| Key (K) | Query와의 관련성을 계산하는 데 사용하는 벡터 |
| Value (V) | Attention Weight를 적용하여 실제로 결합하는 벡터 |

입력 토큰 벡터를 모은 행렬을 `X`라고 하면 다음과 같이 계산함.

$$
Q = XW_Q, \quad K = XW_K, \quad V = XW_V
$$

- `W_Q`, `W_K`, `W_V`는 서로 다른 학습 가능한 가중치 행렬.
- 가중치 행렬로 입력을 새로운 표현으로 변환하는 것을 **Linear Projection**이라고 함.
- Self-Attention에서 Q, K, V의 출처는 같은 입력 시퀀스지만, 투영 가중치는 서로 다름.

## 2.2 Scaled Dot-Product Attention

![Scaled Dot-Product Attention과 Multi-Head Attention의 연산 구조](assets/transformer-attention-heads.png)

*출처: 교안 p.8에 수록된 Vaswani et al. (2017), Figure 2. 왼쪽은 단일 Attention, 오른쪽은 Multi-Head Attention.*

논문은 Query와 Key의 내적으로 관련성을 계산하고, 그 결과로 Value를 결합함.

$$
\operatorname{Attention}(Q,K,V)=\operatorname{softmax}\left(\frac{QK^{\mathsf T}}{\sqrt{d_k}}\right)V
$$

`d_k`는 Query와 Key 벡터의 차원임. Mask가 필요한 경우 Softmax 전에 점수에 적용함.

**① MatMul — 관련성 점수 계산**

- 각 Query와 모든 Key의 내적을 계산하여 Attention Score 행렬 `QKᵀ` 생성.
- 한 행은 하나의 Query가 각 Key와 갖는 관련성 점수에 대응함.

**② Scale — 점수 크기 조정**

- 차원이 커지면 내적값의 크기도 커질 수 있음.
- Softmax가 지나치게 한쪽으로 치우쳐 기울기가 작아지는 현상을 완화하기 위해 `√dₖ`로 나눔.
- 필요한 위치를 참조하지 못하도록 제한하는 Mask는 Softmax 전에 적용함.

**③ Softmax — Attention Weight 계산**

- 각 Query에 대한 점수를 행별 확률 분포로 변환.
- 각 행은 해당 Query가 허용된 토큰들의 정보를 얼마나 반영할지 나타냄.

**④ MatMul — Value의 가중합**

- Attention Weight 행렬과 `V`를 곱하여 Value의 가중합 계산.
- 각 토큰에 다른 토큰의 정보가 반영된 새로운 표현을 얻음.

## 2.3 Self-Attention의 차원 변화

예시: `나는 / 커피를 / 마신다`의 세 토큰을 논문 기본 모델의 **한 Head**로 처리함.

| 연산 결과 | Shape |
| --- | --- |
| 입력 `X` | `(3, 512)` |
| `Q`, `K`, `V` | 각각 `(3, 64)` |
| `QKᵀ` | `(3, 3)` |
| Scale 및 Softmax | `(3, 3)` |
| Attention Weight와 `V`의 곱 | `(3, 64)` |

→ `(3, 3)`의 각 행에서 토큰 1개가 세 토큰을 참조하는 가중치를 구하고, `(3, 64)`의 문맥 표현을 얻음.

# 3. Self-Attention의 장점과 구조적 한계

## 3.1 RNN과 처리 방식 비교

논문 Table 1의 비교에서 `n`은 입력 토큰 수, `d`는 벡터 차원임.

| 구분 | Self-Attention | Recurrent (RNN) |
| --- | --- | --- |
| 계층별 연산량 | `O(n²d)` | `O(nd²)` |
| 순차 연산 단계 | `O(1)` | `O(n)` |
| 최대 정보 전달 경로 | `O(1)` | `O(n)` |

**① 병렬 처리**

- RNN은 이전 Hidden State가 계산되어야 다음 상태를 계산할 수 있음.
- Self-Attention은 토큰 사이의 관련성을 행렬 곱으로 함께 계산하므로 병렬 처리에 유리함.

**② 짧은 정보 전달 경로**

- RNN에서는 멀리 떨어진 두 토큰 사이의 정보가 여러 상태를 거침.
- Self-Attention에서는 허용된 토큰 사이의 관련성을 거리에 관계없이 직접 계산함.

**③ 긴 시퀀스의 비용**

- Self-Attention은 모든 토큰 쌍의 점수를 계산하여 토큰 수의 제곱에 따라 연산량과 점수 행렬 크기가 증가함.
- 논문의 계층별 복잡도 비교에서는 `n < d`일 때 Self-Attention이 유리하지만, 실제 속도는 구현과 하드웨어에도 영향을 받음.

## 3.2 단어 순서 정보의 필요성

Self-Attention 자체는 RNN처럼 토큰을 순서대로 처리하지 않으므로 위치 정보를 별도로 제공해야 함.

- `Dogs chase cats.`와 `Cats chase dogs.`는 단어가 같아도 순서에 따라 의미가 달라짐.
- Transformer는 위치 정보를 임베딩에 더하는 **Positional Encoding**을 사용함.

# 4. Multi-Head Attention

## 4.1 여러 Head를 사용하는 이유

**Head:** 독립적인 Attention 연산 단위.

Multi-Head Attention은 서로 다른 가중치로 여러 Attention을 병렬 수행하여 다양한 관계와 특징을 학습할 수 있도록 함.

**동작 과정**

1. **Linear:** Head마다 서로 다른 가중치로 Q, K, V 생성.
2. **Scaled Dot-Product Attention:** 각 Head에서 독립적으로 Attention 계산.
3. **Concat:** 각 Head의 출력 벡터를 이어 붙임.
4. **Linear:** 결합한 특징을 선형 변환하여 최종 출력 생성.

각 Head가 특정 종류의 관계를 반드시 담당하는 것은 아니며, 학습을 통해 서로 다른 표현을 얻을 수 있음.

## 4.2 논문 기본 모델의 차원

| 구성 요소 | 설정 |
| --- | --- |
| 모델 차원 `d_model` | 512 |
| Attention Head 개수 | 8 |
| Head별 Q, K, V 차원 | 각각 64 |
| Head 출력을 연결한 차원 | `8 × 64 = 512` |
| 최종 Linear 출력 차원 | 512 |

세 토큰을 처리하면 각 Head의 출력은 `(3, 64)`임. 8개를 연결해 `(3, 512)`를 만들고 최종 Linear에서 Head별 특징을 조합함.

# 5. Transformer의 Encoder–Decoder 아키텍처

![Transformer Encoder와 Decoder의 전체 구조](assets/transformer-architecture.png)

*출처: 교안 p.10에 수록된 Vaswani et al. (2017), Figure 1.*

- **Encoder:** 입력 시퀀스의 토큰별 문맥 표현 생성.
- **Decoder:** Encoder의 표현과 앞서 생성한 출력 토큰을 활용하여 다음 토큰 생성.
- 논문의 기본 모델은 Encoder와 Decoder Block을 각각 **6개** 쌓음.

## 5.1 Input Embedding과 Positional Encoding

토큰 임베딩과 같은 차원의 위치 벡터를 만들고 두 벡터를 원소별로 더해 입력 표현을 구성함.

논문은 서로 다른 주기의 sin과 cos 함수로 위치 벡터를 생성함.

$$
PE_{(pos,2i)}=\sin\left(\frac{pos}{10000^{2i/d_{model}}}\right), \quad
PE_{(pos,2i+1)}=\cos\left(\frac{pos}{10000^{2i/d_{model}}}\right)
$$

| 기호 | 의미 |
| --- | --- |
| `pos` | 시퀀스에서의 토큰 위치 |
| `i` | 짝수·홀수 차원 쌍을 결정하는 인덱스 |
| `d_model` | 모델의 벡터 차원 |

짝수 차원에는 sin, 홀수 차원에는 cos를 적용하여 위치마다 다른 벡터를 만듦.

## 5.2 Encoder의 구조와 동작 원리

**① Multi-Head Self-Attention**

- 같은 입력 시퀀스의 표현으로 Q, K, V를 생성.
- 각 토큰이 다른 토큰의 정보를 참조하여 문맥이 반영된 표현을 만듦.

**② Add & Norm**

- **Add (Residual Connection):** 하위 계층의 입력과 출력을 더해 기존 정보가 전달되도록 함.
- **Norm (Layer Normalization):** 각 토큰 벡터의 특징을 정규화하여 학습을 안정화함.
- 원 논문은 Residual Connection 이후 Layer Normalization을 수행함: `LayerNorm(x + Sublayer(x))`. 이해를 위한 표기이며, 원 논문의 실제 구성에는 하위 계층 출력에 적용하는 Dropout도 포함됨.

**③ Feed-Forward Network (FFN)**

- Attention이 만든 각 토큰의 문맥 표현을 비선형적으로 변환.
- 원 논문 기본 모델은 `Linear(512 → 2048) → ReLU → Linear(2048 → 512)` 사용.
- 모든 토큰에 동일한 가중치를 사용하지만 토큰별로 독립적으로 계산함.

**Encoder Block의 흐름**

```text
Multi-Head Self-Attention → Add & Norm → FFN → Add & Norm
```

6개 Block은 구조는 같지만 각기 다른 가중치를 학습함. 마지막 Encoder의 토큰별 출력은 Decoder의 Cross-Attention에 전달됨.

## 5.3 Decoder의 구조와 세 종류의 Attention

**① Masked Multi-Head Self-Attention**

- 학습 중에는 정답 출력열이 제공되므로 미래 위치를 미리 참조하지 못하도록 제한함.
- Softmax 전에 허용되지 않은 위치의 점수를 음의 무한대로 처리해 해당 가중치를 0으로 만듦.
- 현재 위치를 포함해 앞쪽 Decoder 입력만 참조할 수 있음. 정답 출력열은 한 칸 밀려 있으므로 예측 대상은 입력에 포함되지 않음.

**② Encoder–Decoder Attention (Cross-Attention)**

- Decoder의 현재 표현을 Query로 사용하여 Encoder의 입력 문장 표현을 참조함.
- 입력 토큰 중 현재 출력 생성에 필요한 정보를 반영할 수 있음.

| Attention 종류 | Q의 출처 | K, V의 출처 |
| --- | --- | --- |
| Encoder Self-Attention | Encoder 내부 표현 | Encoder 내부 표현 |
| Decoder Masked Self-Attention | Decoder 내부 표현 | Decoder 내부 표현 |
| Cross-Attention | Decoder의 Masked Self-Attention 및 Add & Norm 결과 | Encoder의 최종 출력 |

**Decoder Block의 흐름**

```text
Masked Multi-Head Self-Attention → Add & Norm → Cross-Attention
→ Add & Norm → FFN → Add & Norm
```

Decoder 역시 이 구조를 6개 쌓고, 마지막 출력에 Linear와 Softmax를 적용하여 다음 토큰의 확률 분포를 계산함.

## 5.4 학습과 출력 생성

**① 학습 (Training)**

정답 출력열을 오른쪽으로 한 칸 이동하여 Decoder 입력으로 사용함. 예시의 정답은 `I / drink / coffee / EOS`임.

| 위치 | Decoder 입력 | 예측할 정답 |
| --- | --- | --- |
| 1 | 시작 토큰 | I |
| 2 | I | drink |
| 3 | drink | coffee |
| 4 | coffee | EOS |

- 정답 토큰이 제공되므로 각 위치의 예측을 병렬로 계산할 수 있음.
- Shift Right와 미래 위치 Mask를 함께 사용하여 정답을 미리 보지 못하도록 함.
- 예측과 정답으로 손실을 계산하고 역전파하여 전체 모델의 가중치를 갱신함.

**② 추론 (Inference)**

- 정답 문장이 없으므로 이전에 생성한 토큰을 다음 입력에 사용함.
- `시작 토큰 → I → drink → coffee → EOS` 순서로 생성함.
- 한 토큰씩 생성하는 **자기회귀적 생성**이므로 출력 단계는 순차적으로 진행됨.

# 6. 주요 실험 결과와 연구의 의의

## 6.1 번역 성능과 학습 효율성

![WMT 2014 번역에서 Transformer와 기존 모델의 BLEU 및 학습 비용 비교](assets/transformer-translation-results.png)

*출처: 교안 p.15에 수록된 Vaswani et al. (2017), Table 2.*

연구자들은 WMT'14 기계 번역에서 생성 번역과 참조 번역의 일치 정도 등을 이용하는 **BLEU Score**로 성능을 평가함.

| 모델 | 영어 → 독일어 BLEU | 영어 → 프랑스어 BLEU |
| --- | ---: | ---: |
| ConvS2S Ensemble | 26.36 | 41.29 |
| Transformer Base | 27.3 | 38.1 |
| Transformer Big | 28.4 | 41.8 |

**결과 해석**

1. Transformer Big은 두 번역 방향에서 표에 제시된 기존 앙상블보다 높은 BLEU를 기록함.
2. 영어 → 독일어에서 Transformer Base는 27.3, Big은 28.4를 기록함.
3. 표의 Training Cost는 추정 학습 연산량을 FLOPs로 나타내며, Base는 논문에서 비용을 비교한 기존 경쟁 모델보다 적은 연산량으로 높은 번역 성능을 달성함.

이 수치는 논문의 특정 데이터셋·평가 설정에서 얻은 결과이며, 모든 작업이나 모든 하드웨어에서 같은 효율을 보장하는 것은 아님.

## 6.2 핵심 기여와 한계

**기여**

- 순환 연산 없이 Attention만으로 Encoder–Decoder 시퀀스 변환 구조를 구성함.
- Self-Attention으로 토큰 사이의 관계를 직접 계산하고 입력 처리의 병렬성을 높임.
- 대규모 기계 번역에서 높은 성능과 학습 효율을 보여줌.

**한계와 고려할 점**

- 일반적인 Self-Attention은 입력이 길어질수록 토큰 쌍별 점수의 계산과 저장 비용이 커짐.
- 순서 정보를 표현하려면 위치 정보가 필요함.
- 학습 위치는 병렬 계산할 수 있지만 자기회귀적 추론은 이전 출력에 의존함.

# 7. 핵심 개념 확인과 토론

## 7.1 핵심 개념 확인

| 질문 | 답 |
| --- | --- |
| Self-Attention에서 Q, K, V는 어떻게 사용되는가? | 같은 시퀀스를 서로 다르게 투영하고, Q와 K의 관련성으로 V를 가중합함. |
| 내적값을 `√dₖ`로 나누는 이유는? | 점수가 지나치게 커져 Softmax의 기울기가 작아지는 현상을 완화함. |
| Multi-Head Attention의 출력은? | 각 Head의 출력을 연결한 뒤 최종 Linear로 변환함. |
| Encoder의 Self-Attention과 FFN의 역할은? | 전자는 토큰 사이의 정보를 결합하고, 후자는 각 토큰의 특징을 독립적으로 변환함. |
| Decoder Cross-Attention의 Q와 K, V의 출처는? | Q는 Decoder, K와 V는 Encoder의 최종 출력에서 생성함. |

## 7.2 기술 토론

1. **관련성 계산:** Bahdanau 방식의 신경망 기반 점수와 Transformer의 내적 기반 점수를 표현 능력과 행렬 연산 효율 측면에서 어떻게 선택할 것인가?
2. **위치 정보:** 단어 순서가 중요한 번역과 단어 등장 여부가 중요한 분류에서 위치 정보가 각각 얼마나 필요한가?
3. **긴 시퀀스:** 병렬 처리와 짧은 전달 경로, 토큰 쌍의 연산량과 메모리를 고려할 때 Self-Attention이 항상 적합한가?
4. **Head 개수:** 모델 차원이 일정할 때 Head 수를 늘리면 Head별 차원과 표현 능력은 어떻게 달라지는가?
5. **구조 선택:** FFN의 표현 능력과 비용을 어떻게 비교할 것인가? 분류와 생성에서 Encoder와 Decoder를 반드시 함께 사용해야 하는가?

# 8. 핵심 정리

- Self-Attention은 Q와 K의 관련성으로 V를 가중합하여 각 토큰의 문맥 표현을 만듦.
- Multi-Head Attention은 여러 투영과 Attention을 병렬 수행한 결과를 결합함.
- 위치 인코딩을 임베딩에 더하고, Encoder와 Decoder의 여러 계층에서 Attention과 FFN을 적용함.
- Decoder는 학습 시 Shift Right와 미래 위치 Mask를 사용하며, 추론 시 토큰을 자기회귀적으로 생성함.
- Transformer는 번역 성능과 입력 처리의 병렬성을 보여줬지만 긴 입력의 Attention 비용과 순차적인 생성은 고려해야 함.

[논문 세미나 목차](README.md) | [Seq2Seq 정리](01-Word2Vec과-LSTM-기반-Seq2Seq.md) | [Self-Attention과 QKV 생성](../nlp/15-Self-Attention과-QKV-생성.md) | [Transformer 블록과 인코더–디코더](../nlp/18-Transformer-블록과-인코더-디코더.md)
