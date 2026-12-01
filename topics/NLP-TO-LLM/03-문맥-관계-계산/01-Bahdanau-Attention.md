# Bahdanau Attention

## 1. 등장 배경

- **기본 Seq2Seq**는 Encoder가 입력을 읽은 최종 상태를 Decoder에 전달
- 입력이 길어져도 전달되는 상태의 크기는 일정
- 긴 문장에서 번역에 필요한 세부 정보가 최종 상태에 충분히 남지 않을 가능성 존재
- 출력 토큰마다 참고해야 할 입력 위치가 달라질 수 있음

→ 고정 크기 상태에 입력 정보를 압축하면서 생기는 정보 병목\
→ 출력 시점마다 필요한 입력 위치의 표현을 다시 참조하는 구조 필요

**핵심 질문**\
번역할 단어마다 원문의 어떤 부분을 참고해야 할까?

## 2. 정의 및 핵심 원리

- **정의**는 Decoder가 출력 토큰을 예측할 때 Encoder의 각 입력 위치에 서로 다른 가중치를 부여하는 Attention
- **목적**은 출력 시점마다 필요한 입력 정보를 직접 참조하여 고정 크기 상태의 정보 병목 완화
- **핵심 원리**는 이전 Decoder 상태와 각 Encoder 표현의 관련성을 계산하고, 가중합한 Context Vector를 출력에 사용

**학습 예시**\
나는 / 사과를 / 먹는다 → I / eat / apples

- I를 예측할 때와 apples를 예측할 때 필요한 입력 정보가 달라질 수 있음
- Encoder의 모든 위치를 보관하고 출력 토큰마다 가중치를 다시 계산

![양방향 Encoder의 입력 위치별 표현과 이전 Decoder 상태로 가중치를 계산해 문맥 벡터와 다음 토큰을 만드는 구조](assets/bahdanau-architecture.svg)

| 구성 요소 | 역할 |
| --- | --- |
| 양방향 Encoder | 입력 위치마다 앞뒤 문맥이 반영된 표현 생성 |
| Alignment Score | 현재 출력에 대해 각 입력 위치의 관련성 계산 |
| Attention Weight | 각 입력 표현을 얼마나 반영할지 결정 |
| Context Vector | 입력 표현을 가중합하여 현재 출력에 필요한 정보 구성 |
| Decoder | 이전 출력과 상태, Context Vector를 이용해 다음 토큰 예측 |

> 원 논문은 양방향 GRU Encoder와 GRU 기반 Decoder를 사용

## 3. 양방향 Encoder와 Annotation

**정의**\
입력 시퀀스를 양쪽 방향으로 읽고, 같은 입력 위치의 두 Hidden State를 연결하여 해당 위치의 표현을 만드는 구조

**처리 과정**

1. 입력 문장을 토큰화하여 Encoder에 전달
2. 순방향 Encoder가 첫 토큰부터 마지막 토큰까지 상태 계산
3. 역방향 Encoder가 마지막 토큰부터 첫 토큰까지 상태 계산
4. 각 입력 위치의 순방향 상태와 역방향 상태를 연결
5. 입력 위치별 표현인 Annotation 생성과 보관

| 입력 위치 | 토큰 | Annotation |
| --- | --- | --- |
| 1 | 나는 | $h_1$ |
| 2 | 사과를 | $h_2$ |
| 3 | 먹는다 | $h_3$ |

- $h_j$는 $j$번째 입력 위치의 양방향 문맥을 담은 표현
- 각 Annotation에는 해당 토큰과 앞뒤 문맥의 정보가 반영
- 같은 위치의 두 방향 상태를 연결하므로 Annotation의 수는 입력 토큰 수와 동일

→ Encoder의 마지막 상태뿐 아니라 각 입력 위치의 표현을 Attention에 제공

## 4. Alignment Score (정렬 점수)

**정의**\
현재 출력을 예측할 때 이전 Decoder 상태와 각 입력 위치가 얼마나 관련 있는지 나타내는 점수

**계산 과정**

1. 이전 Decoder Hidden State와 입력 위치별 Annotation 준비
2. 이전 Decoder 상태와 각 Annotation을 서로 다른 학습 가능한 가중치로 변환
3. 변환된 두 결과를 더하고 tanh 적용
4. 변환 결과로 입력 위치별 점수 하나씩 계산
5. 모든 입력 위치에 대해 같은 방식 반복

→ 두 표현을 변환한 뒤 더하므로 **Additive Attention(가산 어텐션)**

```math
e_{ij} = v_a^{\mathsf T} \tanh(W_a s_{i-1} + U_a h_j)
```

- $i$는 출력 위치, $j$는 입력 위치
- $s_{i-1}$은 이전 Decoder Hidden State
- $h_j$는 $j$번째 입력 위치의 Annotation
- $e_{ij}$는 두 표현으로 계산한 Alignment Score
- $W_a$, $U_a$, $v_a$는 학습 과정에서 갱신되는 값

> Alignment Score는 입력 위치별 관련성 점수.\
> 출력 어휘에서 다음 토큰을 선택하는 확률은 Decoder의 출력 단계에서 별도로 계산

## 5. Attention Weight (어텐션 가중치)

**정의**\
하나의 출력 시점에서 Encoder의 각 입력 위치를 얼마나 반영할지 나타내는 비중

**계산 과정**

1. 현재 출력 시점의 입력 위치별 Alignment Score 준비
2. 해당 점수들에 Softmax 적용
3. 각 입력 위치에 0과 1 사이의 Attention Weight 부여
4. 같은 출력 시점에서 모든 입력 위치의 가중치 합은 1

![입력 위치별 점수에 Softmax를 적용하고 가중합으로 Context Vector를 만드는 과정](assets/bahdanau-weighted-sum.svg)

**계산 예시**

apples를 예측할 때 다음 점수가 나왔다고 가정

| 입력 토큰 | Annotation | Alignment Score | Attention Weight |
| --- | --- | ---: | ---: |
| 나는 | $h_1$ | 0 | 약 0.1 |
| 사과를 | $h_2$ | 2.079 | 약 0.8 |
| 먹는다 | $h_3$ | 0 | 약 0.1 |

→ 이 예시에서는 사과를 위치의 표현을 가장 많이 반영\
→ 실제 가중치는 학습된 모델과 문맥에 따라 달라짐

## 6. Context Vector (문맥 벡터)

**정의**\
현재 출력 시점의 Attention Weight를 이용해 Encoder의 입력 위치별 표현을 가중합한 벡터

**생성 과정**

1. 입력 위치별 Attention Weight와 Annotation 준비
2. 각 Annotation에 같은 위치의 Attention Weight 곱셈
3. 곱한 결과를 벡터의 원소별로 합산
4. 현재 출력 시점에 사용할 Context Vector 생성
5. Context Vector를 Decoder에 전달

```math
c_i = \sum_{j=1}^{T_x} \alpha_{ij} h_j
```

- $c_i$는 $i$번째 출력에 사용할 Context Vector
- $\alpha_{ij}$는 $i$번째 출력에서 $j$번째 입력을 반영하는 비중
- $T_x$는 입력 토큰의 수
- 가중치는 입력 위치별로 다르지만 각 Annotation의 벡터 전체에 적용

**계산 예시**

- $h_1=[1,0]$, $h_2=[0,1]$, $h_3=[1,1]$이라고 가정
- 각 가중치를 0.1, 0.8, 0.1로 반올림하여 계산

```math
c_i \approx 0.1[1,0] + 0.8[0,1] + 0.1[1,1] = [0.2,0.9]
```

→ 여러 입력 표현의 정보를 서로 다른 비중으로 결합\
→ 가중치로 모든 입력 위치를 결합하는 방식을 **Soft Alignment**라고 함

## 7. Decoder의 출력 생성

**핵심 원리**\
이전 Decoder 상태, 이전 출력 토큰, 현재 시점의 Context Vector를 이용하여 현재 상태와 출력 확률 계산

**출력 생성 과정**

1. 이전 Decoder 상태를 기준으로 입력 위치별 Alignment Score 계산
2. Softmax와 가중합으로 현재 시점의 Context Vector 생성
3. 이전 출력 토큰과 이전 Decoder 상태, Context Vector를 Decoder에 입력
4. Decoder의 현재 Hidden State 갱신
5. 현재 상태와 Context 등을 이용해 출력 어휘별 다음 토큰 확률 계산
6. 다음 출력 시점에는 갱신된 상태로 Attention을 다시 계산

→ 출력 시점마다 Attention Weight와 Context Vector가 달라질 수 있음\
→ 같은 원문에서도 I와 apples를 예측할 때 서로 다른 위치를 더 많이 참고할 수 있음

## 8. 학습 및 추론 과정

**학습 예시**\
원문 나는 / 사과를 / 먹는다와 정답 I / eat / apples / EOS

**학습 과정**

1. 원문을 양방향 Encoder에 입력하고 위치별 Annotation 생성
2. Decoder에서 이전 상태와 각 Annotation의 Alignment Score 계산
3. Softmax로 가중치를 구하고 Annotation을 가중합하여 Context Vector 생성
4. 이전 정답 토큰과 Context Vector를 이용해 다음 토큰 확률 예측
5. 예측 확률과 현재 정답 토큰을 비교하여 Cross-Entropy Loss 계산
6. 각 출력 시점의 Loss를 합산 또는 평균
7. 역전파를 통해 Decoder, Alignment Model, Encoder에 기울기 전달
8. Optimizer로 각 구성 요소의 가중치를 함께 갱신
9. 다양한 문장 쌍으로 반복 학습

- **Teacher Forcing**은 이전 시점의 실제 정답 토큰을 다음 시점의 입력으로 사용
- Alignment Model에는 별도의 정답 Attention Weight 없이 번역 손실로 관련성 계산을 함께 학습
- 가중치와 Context Vector가 예측과 손실에 영향을 주므로 Alignment Model에도 학습 신호 전달

**추론 과정**

1. 원문에서 입력 위치별 Annotation 생성
2. 시작 토큰과 초기 Decoder 상태 준비
3. Attention과 Decoder를 이용해 다음 토큰 예측
4. 생성한 토큰을 다음 시점의 입력으로 사용
5. EOS 또는 최대 생성 길이까지 가중치 계산과 출력 생성 반복

## 9. 기본 Seq2Seq와 비교

| 구분 | 기본 Seq2Seq | Bahdanau Attention |
| --- | --- | --- |
| 입력 정보 전달 | Encoder의 최종 상태 활용 | 입력 위치별 Annotation을 추가로 보관 |
| 입력 참조 | 최종 상태에 담긴 정보 사용 | 출력 시점별로 각 입력 위치를 다시 참조 |
| Context | 고정 크기 입력 요약에 의존 | 가중치를 다시 계산해 시점별 Context 생성 |
| 핵심 목적 | 입력 시퀀스를 출력 시퀀스로 변환 | 각 출력에 필요한 입력 정보를 반영 |

## 10. Bahdanau Attention의 한계

**① 순차 처리 구조**

- 원 논문의 Encoder와 Decoder는 순환 구조로 시점별 상태 계산
- 이전 시점의 결과에 의존하므로 시간축 병렬 처리에 제약

**② 입력과 출력 길이에 따른 계산량**

- 출력 시점마다 입력 위치 전체와의 점수 계산
- 입력 길이가 $T_x$, 출력 길이가 $T_y$이면 관련성 점수는 총 $T_x \times T_y$개

**③ Attention Weight 해석**

- Attention Weight는 입력 표현을 결합하는 비중을 나타냄
- 가중치만으로 모델의 예측에 영향을 준 모든 원인을 단정하기 어려움

## 다음 단계의 핵심 질문

Bahdanau Attention은 Decoder가 Encoder의 여러 입력 위치를 참고

→ 같은 입력 시퀀스 안에서 각 토큰이 다른 토큰을 직접 참고하려면 어떻게 해야 할까?\
→ [Self-Attention](02-Self-Attention.md) 등장

## 참고 자료

- [Neural Machine Translation by Jointly Learning to Align and Translate — Bahdanau, Cho and Bengio, 2014](https://arxiv.org/abs/1409.0473)
- [기존 Bahdanau Attention 논문 세미나](../../papers/02-Bahdanau-Attention.md)
- [기존 어텐션 학습 노트](../../nlp/14-1-어텐션의-작동-원리.md)

[← STEP 2 · Seq2Seq](../02-순차-데이터-처리/04-Seq2Seq.md) · [STEP 3 목차](README.md) · [Self-Attention →](02-Self-Attention.md)
