# Bahdanau Attention — 정렬과 번역의 공동 학습

> 고정 길이 벡터를 사용하는 Seq2Seq의 한계를 살펴보고, Decoder가 각 출력 시점에 필요한 입력 정보를 참조하는 Attention의 원리와 번역 실험을 정리한다.

- **발표 논문:** Bahdanau, Cho, Bengio, [Neural Machine Translation by Jointly Learning to Align and Translate](https://arxiv.org/abs/1409.0473), 2014년 공개, ICLR 2015
- **관련 연구:** Sutskever, Vinyals, Le, [Sequence to Sequence Learning with Neural Networks](https://arxiv.org/abs/1409.3215), 2014
- **정리 기준:** 논문 세미나 교안 「Bahdanau Attention」 p.1–12. 아래 그림과 표는 교안에 수록된 원 논문의 자료를 발췌한 것이다.

# 1. Attention의 연구 배경과 핵심 아이디어

## 1.1 기존 Seq2Seq의 정보 전달 방식

기본 Encoder–Decoder는 입력 문장의 정보를 고정 크기의 최종 상태에 담아 Decoder에 전달함. 입력이 길고 복잡해질수록 필요한 정보를 제한된 크기의 상태에 보존하기 어려울 수 있음.

- 입력: `나는 / 커피를 / 마신다`
- 출력: `I / drink / coffee`

번역 시 `I`를 생성할 때와 `drink`를 생성할 때 필요한 입력 정보가 다름. 하지만 기본 구조에서는 매 시점에 입력 위치별 표현을 직접 참조하지 못함.

## 1.2 Attention의 등장

논문은 Encoder의 **각 입력 위치에 대한 표현을 보존**하고, Decoder가 출력 토큰을 생성할 때마다 각 표현의 관련성을 계산하도록 제안함.

- 각 출력 위치에 맞는 입력 정보의 비중을 계산.
- 여러 입력 표현을 가중합하여 해당 시점의 Context Vector 생성.
- 정렬 방식과 번역 모델을 번역 손실로 함께 학습.

→ 모든 정보를 하나의 고정 벡터에만 의존하지 않고 출력 시점에 필요한 정보를 반영함.

# 2. Attention 기반 Encoder–Decoder

![양방향 Encoder의 Annotation을 가중합하여 Decoder에 전달하는 구조](assets/bahdanau-architecture.png)

*출처: 교안 p.2에 수록된 Bahdanau et al. (2014), Figure 1.*

| 구성 요소 | 역할 |
| --- | --- |
| Encoder | 입력 토큰별로 양방향 문맥을 담은 Annotation 생성 |
| Attention | 현재 출력에 필요한 입력 표현을 서로 다른 비중으로 결합 |
| Decoder | 이전 출력과 상태, Context Vector를 이용해 다음 토큰 예측 |

논문의 모델은 Encoder와 Decoder에 GRU 기반 순환 신경망을 사용함. 이전 Seq2Seq 정리에서 살펴본 LSTM과는 다른 순환 구조임.

## 2.1 양방향 Encoder와 Annotation

입력 `나는 / 커피를 / 마신다`를 두 방향으로 처리함.

- **순방향:** `나는 → 커피를 → 마신다`
- **역방향:** `마신다 → 커피를 → 나는`

같은 위치의 두 Hidden State를 연결하여 해당 토큰의 **Annotation**을 만듦.

$$
h_j = [\overrightarrow{h_j};\overleftarrow{h_j}]
$$

`커피를`의 순방향 상태에는 앞쪽 문맥이, 역방향 상태에는 뒤쪽 문맥이 반영됨. 논문의 실험에서는 각 방향의 상태가 1,000차원이므로 Annotation은 **2,000차원**임.

## 2.2 고정 Context와 시점별 Context

| 구분 | 기본 Seq2Seq | Attention 기반 Seq2Seq |
| --- | --- | --- |
| 입력 정보 | Encoder의 최종 상태를 활용 | 입력 위치별 Annotation을 보존 |
| Context | 고정 크기 입력 요약에 의존 | 출력 시점마다 가중합을 다시 계산 |
| 입력 참조 | 최종 상태를 통해 전달 | 각 입력 위치의 표현을 직접 참조 |

Annotation은 개별 단어만의 표현이 아니라 양방향 문맥을 포함함. Attention Weight가 높다는 것은 특정 단어뿐 아니라 그 위치에 담긴 문맥 정보를 더 많이 반영한다는 뜻임.

# 3. Attention의 핵심 연산과 학습

## 3.1 Alignment Score — 입력별 관련성

출력 위치 `i`에서 Decoder의 **이전 Hidden State** `s_{i-1}`와 각 입력 위치의 Annotation `h_j`를 사용해 Alignment Score를 계산함.

$$
e_{ij} = a(s_{i-1}, h_j)
$$

| 기호 | 의미 |
| --- | --- |
| `i`, `j` | 각각 출력 위치와 입력 위치 |
| `s_{i-1}` | Decoder의 이전 Hidden State |
| `h_j` | Encoder의 `j`번째 Annotation |
| `a` | 관련성 점수를 계산하는 학습 가능한 Alignment Model |
| `e_{ij}` | 두 표현 사이의 Alignment Score |

논문의 Alignment Model은 다음과 같은 신경망을 사용함.

$$
e_{ij} = v_a^{\mathsf T}\tanh(W_a s_{i-1} + U_a h_j)
$$

1. 이전 Decoder 상태와 Annotation을 각각 학습 가능한 가중치로 변환.
2. 두 결과를 더하고 `tanh`를 적용.
3. 학습 가능한 벡터 `v_a`와 내적하여 스칼라 점수 하나를 계산.

두 표현을 변환한 뒤 더하여 점수를 계산하므로 **Additive Attention (가산 어텐션)**이라고 부름. 논문의 설정에서 Decoder 상태는 1,000차원, Annotation은 2,000차원이며 두 표현을 각각 1,000차원으로 변환해 더함.

## 3.2 Attention Weight — Softmax 정규화

현재 출력 위치에 대해 모든 입력 위치의 점수에 Softmax를 적용함.

$$
\alpha_{ij} = \frac{\exp(e_{ij})}{\sum_{k=1}^{T_x} \exp(e_{ik})}
$$

`T_x`는 입력 길이이며, `α_{ij}`는 `i`번째 출력을 만들 때 `j`번째 Annotation을 반영할 비중임. 각 출력 위치에서 입력별 가중치의 합은 1임.

예를 들어 `drink`를 예측할 때 점수가 다음과 같다고 가정함.

| 입력 토큰 | Annotation | Alignment Score | Attention Weight (반올림) |
| --- | --- | ---: | ---: |
| 나는 | `h₁` | 0 | 0.1 |
| 커피를 | `h₂` | 0 | 0.1 |
| 마신다 | `h₃` | 2.08 | 0.8 |

이는 계산을 설명하기 위한 가상 예시이며, 실제 가중치는 학습된 모델과 입력 문맥에 따라 달라짐.

## 3.3 Context Vector와 Decoder의 출력

각 Annotation에 Attention Weight를 곱해 더하면 해당 출력 시점의 Context Vector가 됨.

$$
c_i = \sum_{j=1}^{T_x}\alpha_{ij}h_j
$$

위 예시에서 `c₂ ≈ 0.1h₁ + 0.1h₂ + 0.8h₃`임. 모든 Annotation이 2,000차원이므로 가중합인 Context Vector도 2,000차원임.

하나의 입력 위치만 선택하지 않고 여러 위치의 정보를 서로 다른 비중으로 결합하는 방식을 **Soft Alignment**라고 함.

**Decoder의 상태 갱신**

$$
s_i = f(s_{i-1}, y_{i-1}, c_i)
$$

- `s_{i-1}`: 이전 Decoder 상태.
- `y_{i-1}`: 이전 출력 토큰의 임베딩.
- `c_i`: 현재 출력에 필요한 입력 정보를 결합한 Context Vector.
- `f`: 위 정보를 이용해 현재 상태를 계산하는 GRU 기반 연산.

Decoder는 갱신된 상태와 Context 등을 사용해 출력 어휘에 대한 확률을 계산함. 다음 출력 위치에서는 갱신된 Decoder 상태로 Attention을 다시 계산하므로 Context Vector도 달라질 수 있음.

```text
이전 Decoder 상태 + 각 Annotation → Alignment Score → Softmax
→ Attention Weight → Annotation의 가중합 → Context Vector
→ Decoder 상태 갱신과 출력 예측
```

## 3.4 정렬과 번역의 공동 학습

```text
Alignment Model → Attention Weight → Context Vector → 번역 예측 → 번역 손실
```

- 가중치가 바뀌면 Context Vector와 Decoder의 예측도 달라짐.
- Softmax와 가중합이 미분 가능하므로 번역 손실을 역전파할 수 있음.
- 별도의 정답 Attention Weight 없이 Encoder, Decoder, Alignment Model을 함께 학습함.

→ 논문 제목의 **Jointly Learning to Align and Translate**는 필요한 입력을 참조하는 방법과 번역하는 방법을 함께 학습한다는 뜻임.

# 4. 주요 실험 결과와 한계

## 4.1 기계 번역 성능

연구자들은 WMT'14 영어 → 프랑스어 기계 번역에서 생성 번역과 참조 번역의 일치 정도 등을 이용하는 **BLEU Score**로 모델을 평가함.

![기존 RNN Encoder–Decoder와 Attention 기반 모델의 번역 성능 비교](assets/bahdanau-translation-results.png)

*출처: 교안 p.7에 수록된 Bahdanau et al. (2014), Table 1.*

| 모델 | 구조 | 학습 문장의 최대 길이 | 전체 테스트 BLEU |
| --- | --- | ---: | ---: |
| RNNencdec-50 | 기존 RNN Encoder–Decoder | 50단어 | 17.82 |
| RNNsearch-50 | Attention 기반 모델 | 50단어 | 26.75 |

이 비교에서 Attention 기반 모델의 BLEU가 더 높았음. 다만 두 모델은 Attention 외에도 **양방향 Encoder 사용 여부**가 다르므로 점수 차이를 Attention만의 효과로 단정할 수 없음.

## 4.2 입력 문장 길이에 따른 성능

![입력 문장 길이에 따른 Attention 기반 모델과 기존 모델의 BLEU 비교](assets/bahdanau-sentence-length.png)

*출처: 교안 p.7–8에 수록된 Bahdanau et al. (2014), Figure 2.*

- 가로축은 입력 문장의 길이, 세로축은 BLEU Score임.
- 기존 RNN Encoder–Decoder는 문장이 길어질수록 성능이 크게 감소함.
- RNNsearch-50은 해당 실험에서 50단어 이상의 문장에도 비교적 안정적인 성능을 보임.

연구자들은 여러 입력 위치에 직접 접근하는 구조가 고정 길이 표현의 정보 압축 부담을 줄이는 데 도움이 된다고 해석함. 이는 논문의 데이터와 실험 조건에 대한 결과임.

## 4.3 Attention Weight 시각화

![영어 입력과 프랑스어 출력 사이의 Attention Weight 시각화](assets/bahdanau-alignment-visualization.png)

*출처: 교안 p.8–10에 수록된 Bahdanau et al. (2014), Figure 3.*

- 가로축은 영어 입력, 세로축은 생성된 프랑스어 출력임.
- 밝은 영역일수록 해당 출력에 대해 입력 위치의 가중치가 높음.
- Figure 3(a)의 `European Economic Area → zone économique européenne`에서는 출력 어순에 따라 높은 가중치가 나타나는 입력 위치가 달라짐.
- Figure 3(d)에서는 프랑스어 `l'`에 영어 `the`와 `man`의 정보가 함께 반영되는 사례를 볼 수 있음.

Attention Weight는 모델이 입력 표현을 결합하는 비중을 보여주지만, 그것만으로 번역 결과의 모든 원인을 설명한다고 단정해서는 안 됨.

## 4.4 구조적 한계

**① RNN의 순차 처리**

- Encoder와 Decoder 모두 이전 시점의 상태를 바탕으로 다음 상태를 계산함.
- 시퀀스의 시간축을 따라 연산을 병렬화하는 데 제약이 있음.

**② 입력과 출력 길이에 따른 Attention 비용**

- 출력 토큰마다 모든 입력 위치의 관련성 점수를 계산함.
- 입력 길이가 `T_x`, 출력 길이가 `T_y`라면 점수는 총 `T_x × T_y`개임.
- 두 시퀀스가 길어질수록 관련성 계산에 필요한 연산량이 증가함.

# 5. 핵심 개념 확인과 토론

## 5.1 핵심 개념 확인

| 질문 | 답 |
| --- | --- |
| Alignment Score는 무엇으로 계산하는가? | Decoder의 이전 Hidden State와 Encoder의 각 Annotation으로 계산함. |
| Context Vector를 만드는 순서는? | 점수 계산 → Softmax로 가중치 계산 → Annotation의 가중합. |
| Alignment Model에는 별도의 정답 가중치가 필요한가? | 필요하지 않음. 번역 손실을 이용해 Encoder 및 Decoder와 함께 학습함. |
| 출력 시점이 바뀌면 Context Vector도 바뀌는가? | 갱신된 Decoder 상태로 가중치를 다시 계산하므로 달라질 수 있음. |

## 5.2 기술 토론

1. **단일 선택과 가중합:** 가장 관련성이 높은 입력 하나를 선택하는 방식과 여러 입력을 가중합하는 방식의 문맥 표현 및 학습 방법을 어떻게 비교할 것인가?
2. **긴 문서 처리:** 모든 입력을 참조하는 방식과 Attention 범위를 제한하는 방식에서 번역 품질과 연산 비용은 어떻게 달라질까?
3. **RNN의 필요성:** RNN이 문맥과 순서를 표현하는 역할과 Attention의 정보 참조 역할을 고려할 때, Encoder를 유지하거나 다른 구조로 대체할 근거는 무엇인가?

# 6. 핵심 정리

- 기존 Seq2Seq는 고정 크기 상태에 입력 정보를 담는 반면, Attention은 입력 위치별 표현을 직접 참조함.
- 양방향 GRU Encoder는 앞뒤 문맥이 반영된 Annotation을 생성함.
- 이전 Decoder 상태와 각 Annotation으로 가산 Alignment Score를 계산하고 Softmax로 가중치를 구함.
- Annotation의 가중합으로 출력 시점별 Context Vector를 만들고 번역 손실로 전체 모델을 함께 학습함.
- 논문의 실험은 번역 성능과 긴 문장 처리 개선을 보여줬지만, 순차적인 RNN 처리와 입력·출력 길이에 따른 비용은 남아 있음.

[논문 세미나 목차](README.md) | [Word2Vec과 Seq2Seq 논문 정리](01-Word2Vec과-LSTM-기반-Seq2Seq.md) | [Transformer 논문 정리](03-Transformer.md) | [어텐션의 작동 원리](../nlp/14-1-어텐션의-작동-원리.md)
