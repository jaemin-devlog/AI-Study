# Transformer

## 1. 등장 배경

- **RNN 기반 Seq2Seq**는 입력 토큰을 순서대로 읽고 출력을 순서대로 생성
- **Bahdanau Attention**은 출력 시점마다 Encoder의 여러 위치를 참조
- RNN은 이전 상태가 계산되어야 다음 상태를 계산할 수 있어 입력 시점의 병렬 처리에 제약
- 긴 시퀀스에서 멀리 떨어진 위치 사이의 정보가 여러 시점을 거쳐 전달

→ 토큰 사이의 관계를 직접 계산하면서 입력 위치를 함께 처리하는 구조 필요\
→ Attention을 중심으로 Encoder와 Decoder를 구성한 Transformer 등장

## 2. 정의 및 핵심 원리

- **정의**는 Attention을 중심으로 시퀀스의 문맥을 처리하는 신경망 구조
- **목적**은 입력 위치 간 관계와 입력·출력 간 관계를 학습하여 시퀀스를 변환
- **핵심 원리**는 순환 상태 전달 대신 Attention으로 필요한 위치의 정보를 모으고, 각 토큰의 표현을 반복해서 갱신

**기본 구조**

- **Encoder**는 원문 전체를 읽어 각 위치의 문맥 표현 생성
- **Decoder**는 지금까지의 출력과 Encoder 표현을 이용하여 다음 토큰 예측
- **Positional Encoding**은 토큰 표현에 위치 정보 추가
- **Multi-Head Attention**은 여러 표현 공간에서 위치 사이의 정보 결합
- **FFN, Residual Connection, Layer Normalization**은 결합한 표현을 변환하고 각 블록의 학습을 보조

![원문과 목표 접두사의 두 경로가 교차 어텐션에서 만나는 Transformer 인코더와 디코더 구조](assets/transformer-architecture.svg)

> 위 그림은 2017년 원 논문의 Encoder–Decoder 구조를 간략화한 것.\
> 각 블록의 내부 순서를 보여 주며, 원 논문 기본 모델은 Encoder와 Decoder Block을 각각 6개 사용

## 3. 입력 임베딩과 위치 정보

**입력 구성**

1. 원문과 정답 출력을 토큰으로 분리하고 Token ID로 변환
2. 각 Token ID에 해당하는 임베딩 벡터 조회
3. 위치별 Positional Encoding을 같은 차원의 토큰 임베딩에 더함
4. 원문 표현은 Encoder에, 출력 쪽 표현은 Decoder에 입력

- 위치 정보를 함께 제공하여 토큰의 순서를 모델에 반영
- 원 논문은 사인과 코사인 함수를 이용하여 위치 벡터 생성
- Attention에서 참조할 범위는 Padding Mask와 Causal Mask로 제어

→ 위치 정보는 **어디에 있는지** 알려 주고, Mask는 **어느 위치를 참조할 수 있는지** 제한

## 4. Encoder Block (인코더 블록)

**정의**\
입력 문장의 각 위치가 다른 입력 위치를 참조하여 문맥 표현을 갱신하는 블록

**계산 과정**

1. 입력 표현에서 Query, Key, Value 생성
2. **Multi-Head Self-Attention**으로 원문 안의 유효한 앞뒤 위치를 참조
3. 하위층 입력을 출력에 더하고 Layer Normalization 적용
4. **FFN**으로 각 위치의 특징을 독립적으로 변환
5. FFN 입력을 출력에 더하고 Layer Normalization 적용
6. 다음 Encoder Block으로 결과 전달

→ 원문 세 토큰을 입력하면 마지막 Encoder에도 세 위치의 표현이 남음\
→ 각 위치의 최종 표현은 Decoder의 Cross-Attention에 전달

## 5. Decoder Block (디코더 블록)

**정의**\
이전 출력 토큰의 문맥과 Encoder의 원문 표현을 결합하여 다음 출력 토큰을 예측할 표현을 만드는 블록

**계산 과정**

1. **Masked Multi-Head Self-Attention**으로 현재 위치와 앞선 출력 위치 참조
2. 하위층 입력을 출력에 더하고 Layer Normalization 적용
3. **Cross-Attention**으로 Encoder가 만든 원문의 위치별 표현 참조
4. 하위층 입력을 출력에 더하고 Layer Normalization 적용
5. **FFN**으로 각 출력 위치의 특징 변환
6. 하위층 입력을 출력에 더하고 Layer Normalization 적용
7. 다음 Decoder Block으로 결과 전달

**세 가지 Attention의 입력**

| Attention | Query | Key와 Value | 역할 |
| --- | --- | --- | --- |
| Encoder Self-Attention | Encoder 입력 표현 | 같은 Encoder 입력 표현 | 원문 안의 관계 계산 |
| Decoder Masked Self-Attention | Decoder 입력 표현 | 같은 Decoder 입력 표현 | 허용된 출력 위치의 관계 계산 |
| Cross-Attention | Decoder의 현재 표현 | Encoder의 최종 출력 | 원문에서 출력에 필요한 정보 참조 |

→ Decoder의 Query가 원문 각 위치의 Key와 관계를 계산\
→ 그 가중치로 원문 위치별 Value를 결합

## 6. Feed-Forward Network (FFN)

**정의**\
Attention으로 결합한 각 토큰의 특징을 비선형적으로 변환하는 신경망

**계산 과정**

1. 각 토큰의 표현을 첫 번째 Linear에 입력
2. 특징 차원을 확장하고 ReLU 활성화 함수 적용
3. 두 번째 Linear로 모델 차원에 맞게 변환
4. 변환한 토큰별 표현을 다음 하위층에 전달

- 같은 블록의 모든 위치에 동일한 FFN 가중치 적용
- FFN은 각 토큰을 독립적으로 변환
- 위치 사이의 정보 결합은 앞선 Attention에서 수행

**원 논문의 기본 모델**\
각 토큰의 특징 차원을 512 → 2048 → 512로 변환

## 7. Residual Connection과 Layer Normalization

**Residual Connection**

- 하위층의 입력을 해당 하위층의 출력에 더하는 연결
- 입력 정보와 학습 신호가 깊은 블록을 통과할 경로 제공
- 입력과 출력의 크기가 같아야 원소별 덧셈 가능

**Layer Normalization**

- 각 토큰 벡터의 특징 차원을 기준으로 값을 정규화
- 각 토큰의 표현 크기를 조정하여 학습 안정화 보조

![입력이 하위층을 우회하여 출력에 더해진 뒤 Layer Normalization을 거치는 과정](assets/transformer-residual.svg)

**원 논문의 Add & Norm**

1. Attention 또는 FFN 하위층의 출력 계산
2. 하위층 입력과 출력 결합
3. 결합 결과에 Layer Normalization 적용

→ Encoder의 두 하위층과 Decoder의 세 하위층 각각에 적용\
→ 원 논문은 학습 시 하위층 출력에 Dropout을 적용한 뒤 입력을 더함

## 8. 학습과 추론 과정

**학습 예시**\
나는 / 사과를 / 먹는다 → I / eat / apples

| 위치 | Decoder 입력 | 예측할 정답 |
| --- | --- | --- |
| 1 | BOS | I |
| 2 | I | eat |
| 3 | eat | apples |
| 4 | apples | EOS |

**학습 과정**

1. 원문과 정답 출력의 토큰 및 위치 정보를 준비
2. 원문 전체를 Encoder에 입력하여 위치별 표현 생성
3. 정답 출력을 한 칸 이동하여 Decoder 입력 구성
4. Causal Mask로 각 위치에서 미래 출력 토큰의 참조 제한
5. Decoder가 이전 출력 위치와 Encoder의 원문 표현을 참조
6. 마지막 Decoder 출력에 Linear와 Softmax를 적용하여 위치별 다음 토큰 확률 계산
7. 정답 토큰과 비교하여 Cross-Entropy Loss 계산
8. 역전파를 통해 Encoder, Decoder 및 출력층의 가중치 갱신

→ 정답 접두사와 Mask가 준비되므로 학습 시 출력 위치를 함께 계산할 수 있음

**추론 과정**

1. 원문을 Encoder에 입력하여 위치별 표현 생성
2. BOS와 Encoder 출력을 이용해 첫 토큰의 확률 계산
3. 선택한 토큰을 Decoder 입력에 추가
4. 지금까지 생성한 토큰과 Encoder 출력을 이용하여 다음 토큰 예측
5. EOS가 생성되거나 최대 길이에 도달할 때까지 반복

→ 추론에서는 생성된 토큰을 다음 입력으로 사용하므로 출력 토큰을 순서대로 생성

## 9. Transformer의 특징과 한계

**특징**

- 입력 위치 사이의 관계를 Self-Attention으로 직접 계산
- Encoder의 원문 위치별 출력을 Cross-Attention으로 참조
- 순환 연결 없이 학습 시 여러 위치를 병렬 처리

**한계**

- 기본 Self-Attention은 모든 위치 쌍을 비교하므로 시퀀스가 길어질수록 계산량과 메모리 사용량 증가
- 위치 정보와 참조 범위를 Positional Encoding 및 Mask로 지정해야 함
- 자기회귀 추론에서는 앞서 생성한 출력 토큰을 기다려야 함

## 10. STEP 3 종합 정리

| 기술 | 해결하려는 문제 | 핵심 구조 |
| --- | --- | --- |
| Bahdanau Attention | 출력에 필요한 원문 정보를 최종 상태 하나에서 찾기 어려움 | 출력 시점마다 Encoder 위치별 가중합 |
| Self-Attention | 같은 시퀀스의 위치 사이 정보를 결합 | 각 Query가 Key와 비교한 가중치로 Value 결합 |
| Multi-Head Attention | 한 번의 관계 계산으로 다양한 특징을 표현하기 어려움 | 여러 투영 공간에서 Attention을 수행하고 결합 |
| Transformer | 순환 처리의 시점별 의존성과 긴 정보 전달 경로 | Attention, 위치 정보, FFN, Add & Norm을 쌓은 Encoder–Decoder |

## 다음 단계의 핵심 질문

Transformer는 각 토큰의 문맥 표현을 만들고 입력과 출력 시퀀스를 연결

→ 대규모 텍스트에서 미리 학습한 표현을 새로운 문제에 어떻게 활용할 수 있을까?\
→ [STEP 4. 문맥 표현과 사전학습](../04-문맥-표현과-사전학습/README.md)

## 참고 자료

- [Attention Is All You Need — Vaswani et al., 2017](https://arxiv.org/abs/1706.03762)
- [기존 Transformer 블록과 인코더·디코더 학습 노트](../../nlp/18-Transformer-블록과-인코더-디코더.md)
- [기존 Transformer 입력부터 다음 토큰까지 학습 노트](../../nlp/18-1-Transformer-입력부터-다음-토큰까지.md)
- [Transformer 논문 세미나](../../papers/03-Transformer.md)

[← Multi-Head Attention](03-Multi-Head-Attention.md) · [STEP 3 목차](README.md) · [과정 목차](../README.md)
