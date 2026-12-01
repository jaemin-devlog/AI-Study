# Seq2Seq (Sequence-to-Sequence)

## 1. 등장 배경

- **RNN, LSTM, GRU**는 입력 토큰을 순서대로 처리하고 이전 정보를 Hidden State로 전달
- 번역에서는 원문과 번역문의 토큰 수와 순서가 달라질 수 있음
- 입력 시퀀스를 바탕으로 별도의 출력 시퀀스를 생성하는 구조 필요

→ 입력 시퀀스를 읽는 Encoder와 출력 시퀀스를 생성하는 Decoder 연결\
→ 입력 길이와 출력 길이가 다른 시퀀스 변환 수행

## 2. 정의 및 핵심 원리

- **정의**는 입력 시퀀스를 다른 출력 시퀀스로 변환하는 모델 구조
- **목적**은 입력 내용과 이전 출력 정보를 반영하여 출력 시퀀스 생성
- **핵심 원리**는 Encoder가 입력을 처리한 결과를 Decoder에 전달하고, Decoder가 한 시점에 한 토큰씩 생성

**적용 예시**

- 기계 번역은 원문을 번역문으로 변환
- 문장 요약은 긴 문서를 짧은 문장으로 변환
- 질의응답은 입력 질문을 바탕으로 답변 생성

![원문을 인코더가 읽고 최종 상태를 디코더에 전달해 출력 토큰을 생성하는 기본 Seq2Seq 흐름](assets/seq2seq-overview.svg)

**학습 예시**\
나는 / 사과를 / 먹는다 → I / eat / apples

| 구성 요소 | 역할 |
| --- | --- |
| Encoder | 입력 시퀀스를 순서대로 읽고 상태 갱신 |
| 최종 상태 | 입력을 처리한 결과를 Decoder에 전달 |
| Decoder | 전달받은 상태와 이전 출력 토큰을 이용하여 다음 토큰 예측 |
| Linear | Decoder의 Hidden State를 출력 어휘별 점수로 변환 |
| Softmax | 점수를 다음 토큰의 확률 분포로 변환 |
| BOS | Decoder의 시작을 나타내는 토큰 |
| EOS | 출력 시퀀스의 종료를 나타내는 토큰 |

> 아래 과정은 Attention을 사용하지 않는 기본 LSTM 기반 Encoder–Decoder 예시

## 3. Encoder (인코더)

**정의**\
입력 시퀀스를 순서대로 읽고 각 시점의 입력 정보를 상태에 반영하는 구조

**처리 과정**

1. 입력 문장을 Tokenization으로 토큰 단위로 분리
2. Vocabulary를 참조하여 각 토큰을 Token ID로 변환
3. Embedding Matrix에서 각 Token ID에 해당하는 임베딩 벡터 추출
4. 첫 토큰의 임베딩과 초기 Hidden State, Cell State 입력
5. 현재 입력과 이전 상태를 이용하여 Hidden State와 Cell State 갱신
6. 갱신된 상태를 다음 시점으로 전달
7. 마지막 토큰까지 반복 처리
8. 최종 Hidden State와 Cell State를 Decoder의 초기 상태로 전달

![세 토큰을 순서대로 읽은 LSTM 인코더가 마지막 은닉 상태와 셀 상태를 디코더 초기 상태로 전달하는 구조](assets/seq2seq-state.svg)

| 시점 | 입력 | 처리 결과 |
| --- | --- | --- |
| 1 | 나는 | 첫 토큰을 반영한 $h_1, c_1$ |
| 2 | 사과를 | 이전 상태와 현재 토큰을 반영한 $h_2, c_2$ |
| 3 | 먹는다 | 이전 상태와 현재 토큰을 반영한 $h_3, c_3$ |

→ 입력이 끝난 시점의 $h_3, c_3$을 Decoder의 초기 상태로 사용

## 4. Decoder (디코더)

**정의**\
Encoder에서 전달받은 상태와 이전 출력 토큰을 이용하여 출력 시퀀스를 생성하는 구조

**생성 과정**

1. Encoder의 최종 Hidden State와 Cell State로 Decoder 초기 상태 설정
2. 시작 토큰 BOS의 임베딩과 초기 상태 입력
3. Decoder LSTM에서 현재 Hidden State와 Cell State 생성
4. 현재 Hidden State를 Linear에 입력하여 출력 어휘별 점수(Logits) 계산
5. Softmax를 적용하여 다음 토큰의 확률 분포 계산
6. 출력 토큰을 선택하고 다음 시점의 입력으로 전달
7. 새 상태와 이전 출력 토큰을 이용하여 다음 토큰 예측
8. EOS를 생성하거나 최대 생성 길이에 도달할 때까지 반복

→ 출력 길이는 입력 길이와 다를 수 있음

**추론 예시**

| 시점 | Decoder 입력 | 생성 토큰 |
| --- | --- | --- |
| 1 | BOS | I |
| 2 | I | eat |
| 3 | eat | apples |
| 4 | apples | EOS |

> 이미 생성한 토큰을 다음 입력으로 사용하여 순차적으로 출력하는 방식을 자기회귀적 생성이라고 함

## 5. BOS와 EOS

- **BOS (Beginning of Sequence)**는 Decoder에 출력 시작을 알려 주는 토큰
- **EOS (End of Sequence)**는 출력 시퀀스의 종료를 나타내는 토큰
- 학습 시 정답 시퀀스에 EOS를 포함하여 생성 종료를 학습
- 추론 시 EOS가 생성되면 출력 생성을 종료

**토큰 구성**

- Decoder 입력은 BOS / I / eat / apples
- 정답은 I / eat / apples / EOS

→ 입력과 정답이 한 토큰씩 어긋나도록 구성

## 6. Teacher Forcing (교사 강요)

**정의**\
학습 시 Decoder의 이전 예측 대신 이전 시점의 실제 정답 토큰을 다음 입력으로 사용하는 방식

**학습 예시**

| 시점 | Decoder 입력 | 이번 시점의 정답 |
| --- | --- | --- |
| 1 | BOS | I |
| 2 | I | eat |
| 3 | eat | apples |
| 4 | apples | EOS |

![첫 시점의 예측이 틀렸을 때 학습은 이전 정답을, 추론은 이전 예측을 다음 입력으로 사용하는 과정](assets/seq2seq-teacher-forcing.svg)

**학습과 추론의 차이**

| 구분 | 학습 · Teacher Forcing | 추론 |
| --- | --- | --- |
| 정답 문장 | 제공됨 | 제공되지 않음 |
| 다음 입력 | 이전 정답 토큰 | 이전에 생성한 토큰 |
| 가중치 갱신 | 수행 | 수행하지 않음 |

→ 첫 시점의 예측이 We여도 학습 시 다음 입력은 정답 I\
→ 추론에서는 예측한 We가 다음 입력이므로 이후 출력에 영향 가능

## 7. 조건부 확률과 손실

**핵심 원리**\
입력 시퀀스와 이전 출력 토큰들을 조건으로 다음 출력 토큰의 확률 계산

```math
P(y_1,\ldots,y_T \mid x) = \prod_{t=1}^{T} P(y_t \mid x, y_1,\ldots,y_{t-1})
```

- $x$는 입력 시퀀스
- $y_t$는 시점 $t$의 정답 출력 토큰
- $T$는 EOS를 포함한 출력 길이

**학습 과정**

1. 각 시점의 출력 확률과 정답 토큰을 비교
2. Cross-Entropy Loss 계산
3. 각 시점의 Loss를 합산 또는 평균
4. BPTT를 통해 Decoder에서 시간의 역순으로 기울기 전달
5. Decoder의 초기 상태 연결을 거쳐 Encoder까지 기울기 전달
6. Optimizer를 통해 Encoder와 Decoder의 가중치 갱신

→ 입력 처리와 출력 생성을 하나의 목표로 함께 학습하는 End-to-End Learning

## 8. Seq2Seq 학습 및 추론 과정

**학습 과정**

1. 원문과 정답 번역문으로 이루어진 문장 쌍 입력
2. 원문과 번역문을 토큰화하고 각각의 Vocabulary로 Token ID 변환
3. 원문 토큰의 임베딩을 Encoder에 순서대로 입력
4. Encoder의 마지막 Hidden State와 Cell State를 Decoder의 초기 상태로 전달
5. BOS와 정답 번역문을 한 칸 이동하여 Decoder 입력 구성
6. Teacher Forcing으로 이전 정답 토큰을 각 시점에 입력
7. Decoder에서 시점별 다음 토큰 확률 분포 계산
8. 정답 토큰과 비교하여 시점별 Cross-Entropy Loss 계산
9. 시점별 Loss를 합산 또는 평균
10. BPTT로 Encoder와 Decoder의 가중치에 대한 기울기 계산
11. Optimizer를 통해 임베딩과 Encoder, Decoder 및 출력층의 가중치 갱신
12. 다양한 문장 쌍으로 반복 학습

**추론 과정**

1. 원문을 Encoder에 입력하고 최종 상태 계산
2. 최종 상태와 BOS를 이용해 첫 출력 토큰의 확률 분포 계산
3. 확률 분포에서 출력 토큰 선택
4. 선택한 토큰과 갱신된 상태로 다음 토큰 예측
5. EOS 또는 최대 생성 길이에 도달할 때까지 반복

→ 매 시점에서 확률이 가장 높은 토큰을 선택하는 방법은 Greedy Decoding\
→ 여러 후보 시퀀스를 유지하며 탐색하는 방법은 Beam Search

## 9. Seq2Seq의 한계

**① 고정 크기 상태의 정보 병목**

- 기본 Encoder–Decoder는 입력 정보를 Encoder의 최종 상태를 통해 전달
- 긴 입력에서 출력에 필요한 세부 정보가 최종 상태에 충분히 남지 않을 가능성 존재

**② 순차 처리 구조**

- RNN 기반 Encoder와 Decoder는 이전 시점의 상태를 이용해 현재 상태 계산
- 시점 간 의존성으로 인해 병렬 처리에 제약

**③ 추론 시 오류 전파**

- 추론에서는 이전에 생성한 토큰을 다음 시점에 사용
- 잘못 생성한 토큰이 이후 출력에 영향을 줄 가능성 존재

## 다음 단계의 핵심 질문

기본 Seq2Seq는 Encoder의 최종 상태를 이용하여 입력 정보를 Decoder에 전달

→ 출력 토큰마다 필요한 입력 위치를 다시 살펴볼 수 없을까?\
→ [Bahdanau Attention](../03-attention.md) 등장

## 참고 자료

- [Sequence to Sequence Learning with Neural Networks](https://arxiv.org/abs/1409.3215)
- [Neural Machine Translation by Jointly Learning to Align and Translate](https://arxiv.org/abs/1409.0473)
- [기존 Seq2Seq 학습 노트](../../nlp/14-Seq2Seq의-인코더와-디코더.md)
- [LSTM 기반 Seq2Seq 논문 세미나](../../papers/01-Word2Vec과-LSTM-기반-Seq2Seq.md)

[← GRU](03-GRU.md) · [STEP 2 목차](README.md) · [STEP 3 · 문맥 관계 계산 →](../03-attention.md)
