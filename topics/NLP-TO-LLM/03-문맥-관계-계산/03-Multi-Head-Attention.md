# Multi-Head Attention (멀티헤드 어텐션)

## 1. 등장 배경

- **Self-Attention**은 각 토큰이 다른 토큰을 참고하여 문맥이 반영된 표현을 생성
- 하나의 Attention Head는 한 번의 가중합으로 토큰의 정보를 결합
- 같은 문장에서도 토큰 사이에 여러 종류의 관계가 존재할 수 있음

→ 입력을 서로 다른 표현 공간으로 변환하여 관계를 살펴볼 필요\
→ 여러 Attention Head의 결과를 함께 사용하는 Multi-Head Attention 등장

## 2. 정의 및 핵심 원리

- **정의**는 여러 Attention Head를 병렬로 계산하고 결과를 결합하는 구조
- **목적**은 서로 다른 표현 공간과 위치에서 가져온 정보를 함께 활용
- **핵심 원리**는 Head마다 별도의 가중치로 Query, Key, Value를 만들고 각 Attention 결과를 연결한 뒤 출력 변환

![같은 입력을 두 헤드의 서로 다른 Q, K, V 투영으로 처리하고 결과를 이어 붙여 출력하는 구조](assets/multihead-structure.svg)

| 구성 요소 | 역할 |
| --- | --- |
| Head별 투영 | 각 Head에 필요한 Query, Key, Value 생성 |
| Attention Head | 투영된 Q, K, V로 토큰 사이의 가중합 계산 |
| Concat | 같은 토큰 위치의 Head별 출력을 특징 축으로 연결 |
| Output Projection | 결합된 Head의 특징을 다시 조합하여 출력 생성 |

## 3. Head별 Query, Key, Value 생성

**입력 예시**\
나는 / 커피를 / 마신다

- 토큰 수는 3개
- 토큰 하나의 모델 차원은 4
- Head 수는 2개
- 입력 표현 $X$의 크기는 $(3, 4)$

**처리 과정**

1. 같은 입력 $X$를 각 Head에 전달
2. Head마다 별도로 학습하는 Query, Key, Value 가중치 준비
3. 각 가중치 행렬을 입력에 곱하여 Head별 Q, K, V 생성
4. 생성된 Q, K, V를 해당 Head의 Attention에 전달

| 구성 | 입력 | 가중치 크기 | 결과 크기 |
| --- | --- | --- | --- |
| Head 1의 Query, Key, Value | $(3, 4)$ | 각각 $(4, 2)$ | 각각 $(3, 2)$ |
| Head 2의 Query, Key, Value | $(3, 4)$ | 각각 $(4, 2)$ | 각각 $(3, 2)$ |

→ 각 Head는 세 토큰을 모두 처리\
→ 이 예제에서는 각 Head의 특징 차원이 2

## 4. Head별 Attention 계산

**계산 과정**

1. 각 Head에서 Query와 Key의 내적으로 토큰 사이의 점수 계산
2. Key 차원의 제곱근으로 점수를 나누어 Scaling
3. 필요한 경우 점수에 Mask 적용
4. Softmax로 각 Query가 참고할 위치의 가중치 계산
5. 가중치와 Value를 결합하여 해당 Head의 출력 생성

**크기 변화**

| 계산 | 크기 | 의미 |
| --- | --- | --- |
| Head의 Q, K, V | 각각 $(3, 2)$ | 토큰 3개의 2차원 표현 |
| Q와 K의 점수 | $(3, 3)$ | 각 Query가 세 Key를 비교 |
| Attention 출력 | $(3, 2)$ | 각 Query에 대응하는 Value의 가중합 |

→ 각 Head가 자체 Q, K, V를 사용하므로 서로 다른 가중치와 출력 생성 가능

**Mask의 역할**

- Padding Mask는 패딩 위치가 내용처럼 참조되는 것을 방지
- Causal Mask는 Decoder가 미래의 출력 토큰을 참조하지 못하도록 제한
- Mask는 각 Head의 Softmax 이전 점수에 적용

## 5. Concat과 Output Projection

**정의**

- **Concat**은 같은 토큰 위치의 Head별 출력을 특징 축으로 연결하는 연산
- **Output Projection**은 결합된 결과에 학습 가능한 출력 가중치를 적용하여 특징을 조합하는 연산

**계산 과정**

1. 두 Head가 각각 $(3, 2)$ 크기의 출력 생성
2. 각 토큰 위치에서 두 출력을 이어 붙여 $(3, 4)$ 생성
3. 결합된 결과에 출력 가중치 $W^O$ 적용
4. $(3, 4)$ 크기의 최종 출력 생성

**한 토큰의 출력 예시**

- Head 1의 출력은 $[0.3, 0.1]$
- Head 2의 출력은 $[0.2, 0.8]$
- Concat 결과는 $[0.3, 0.1, 0.2, 0.8]$

→ 이어 붙이는 과정에서는 토큰 수를 유지하고 특징 차원을 결합\
→ Output Projection으로 Head별 특징을 다시 조합

## 6. 여러 Head를 사용하는 이유

- Head마다 서로 다른 가중치를 학습하므로 입력을 다른 표현 공간으로 변환 가능
- 같은 Query 위치라도 Head마다 다른 Key 위치에 주목하고 다른 Value 정보를 결합 가능
- 여러 Head의 출력을 함께 사용하여 다양한 관계를 반영할 기회 제공

**예시**\
‘나는 / 커피를 / 마신다’에서 ‘마신다’를 처리하는 경우

- 한 Head는 ‘나는’과의 관계를 더 크게 반영할 수 있음
- 다른 Head는 ‘커피를’과의 관계를 더 크게 반영할 수 있음

> 각 Head가 특정 역할을 미리 배정받는 것은 아니며, 실제로 어떤 관계를 반영할지는 학습된 가중치에 따라 달라짐

## 7. Positional Encoding (위치 인코딩)

**등장 배경**

- 순서 정보가 없는 Self-Attention은 토큰의 위치 자체를 별도로 구분하기 어려움
- 단어의 등장 순서가 달라지면 문장의 의미도 달라질 수 있음

→ 각 토큰이 어느 위치에 있는지 입력에 반영할 필요

**정의**\
시퀀스의 각 위치에 대응하는 벡터를 만들어 토큰 표현에 위치 정보를 제공하는 방식

![토큰 임베딩과 위치 인코딩을 더한 결과를 멀티헤드 어텐션에 전달하는 구조](assets/multihead-position.svg)

**처리 과정**

1. Token ID를 Token Embedding으로 변환
2. 토큰 위치마다 모델 차원과 같은 크기의 위치 벡터 준비
3. 같은 위치의 토큰 벡터와 위치 벡터를 성분별로 덧셈
4. 위치 정보가 반영된 표현을 Attention 입력으로 전달

**계산 예시**

- 토큰 벡터가 $[0, 1, 0, 1]$
- 해당 위치의 벡터가 $[0.2, 0.1, 0.3, 0]$
- 두 벡터를 더한 결과는 $[0.2, 1.1, 0.3, 1]$

→ 덧셈 후에도 토큰당 특징 차원은 4

**원래 Transformer의 위치 인코딩**

- 위치와 차원별로 다른 사인·코사인 값을 이용해 위치 벡터 생성
- Encoder와 Decoder의 입력 임베딩에 각각 위치 벡터를 더함
- 위치 벡터를 학습하는 방식도 사용 가능

> 위치 정보는 입력 단계에서 더해지며, 이 문서의 앞쪽 Head별 투영과 Attention 계산은 위치 정보가 반영된 표현을 입력으로 사용하는 과정

## 8. Self-Attention과 Multi-Head Attention 비교

| 구분 | 단일 Head | Multi-Head |
| --- | --- | --- |
| Q, K, V 투영 | 하나의 투영 조합 | Head마다 별도의 투영 조합 |
| Attention 계산 | 하나의 가중합 결과 | 여러 Head가 병렬로 가중합 계산 |
| 최종 출력 | 한 Head의 결과 | Head별 결과를 연결하고 출력 변환 |
| 위치 정보 | 입력에 별도로 반영 가능 | 입력에 별도로 반영 가능 |

> Self-Attention은 Q, K, V의 출처가 같은 시퀀스임을 뜻함.\
> Multi-Head는 Attention을 여러 Head로 계산하고 결합하는 방식.\
> 같은 구조에서 Multi-Head Self-Attention을 사용할 수 있음.

## 9. Multi-Head Attention의 한계

**① 시퀀스 길이에 따른 계산량**

- 각 Head에서 Query 위치와 Key 위치 사이의 점수를 계산
- 시퀀스가 길어지면 점수 행렬의 크기와 계산량이 커질 수 있음

**② 순서 정보와 참조 범위**

- 위치 정보를 입력에 반영할 필요
- Decoder 생성에서는 미래 토큰을 참조하지 않도록 Causal Mask 필요

**③ Head 해석**

- Head별 가중치가 다르다고 해서 항상 뚜렷하게 구분되는 역할을 학습한다고 보장할 수 없음

## 다음 단계의 핵심 질문

Multi-Head Attention은 여러 표현 공간의 토큰 관계를 결합하여 새로운 문맥 표현 생성

→ Attention 결과를 어떻게 변환하고 여러 층으로 쌓아 문장을 처리할까?\
→ [Transformer](04-Transformer.md) 등장

## 참고 자료

- [Attention Is All You Need — Vaswani et al., 2017](https://arxiv.org/abs/1706.03762)
- [기존 멀티헤드 어텐션과 위치 정보 학습 노트](../../nlp/17-멀티헤드-어텐션과-위치-정보.md)
- [Transformer 논문 세미나](../../papers/03-Transformer.md)

[← Self-Attention](02-Self-Attention.md) · [STEP 3 목차](README.md) · [Transformer →](04-Transformer.md)
