# BERT (Bidirectional Encoder Representations from Transformers)

## 1. 등장 배경

- **Word2Vec**은 같은 단어에 문맥과 관계없이 같은 벡터를 사용
- **ELMo**는 순방향과 역방향 LSTM 언어모델의 표현을 결합하여 문맥에 따라 달라지는 벡터 생성
- **GPT-1**은 이전 토큰을 이용하는 언어모델 목표로 Transformer Decoder를 학습
- 문장 이해에서는 특정 토큰의 앞쪽과 뒤쪽에 있는 정보가 모두 단서가 될 수 있음

→ Transformer의 각 계층에서 양쪽 문맥을 함께 반영하는 표현 필요\
→ 원래 토큰을 일부 가린 뒤 주변 문맥으로 예측하는 BERT 등장

**핵심 질문**\
같은 단어가 서로 다른 문장에서 사용될 때, 양쪽 문맥을 반영하여 어떤 표현을 만들 수 있을까?

## 2. 정의 및 핵심 원리

- **정의**는 Transformer Encoder를 쌓아 양방향 문맥 표현을 학습하는 모델
- **목적**은 대규모 텍스트에서 문맥을 반영한 언어 표현을 학습하고 다양한 자연어 처리 문제에 활용
- **핵심 원리**는 입력 위치가 Self-Attention으로 허용된 앞뒤 토큰을 함께 참고하고, 각 위치의 표현을 여러 Encoder 계층에서 갱신

**예시**

- 나는 배를 먹었다.
- 우리는 배를 탔다.

→ 같은 ‘배’라도 주변 단어에 따라 Encoder가 만든 최종 문맥 표현이 달라질 수 있음

**BERT의 두 학습 목표**

- **MLM**은 예측 대상으로 선택된 위치의 원래 토큰 예측
- **NSP**는 두 텍스트 구간이 원문에서 실제로 이어지는지 분류

![BERT 입력이 공유 Encoder를 통과하고 MLM 및 NSP 헤드에서 서로 다른 정답을 예측하는 구조](assets/bert-architecture.svg)

> 그림은 설명을 위한 단순한 예시.\
> 원래 BERT는 WordPiece 토큰화와 영어 말뭉치를 사용하여 MLM과 NSP를 함께 학습

## 3. Transformer Encoder 구조

**동작 과정**

1. 입력 텍스트를 WordPiece 토큰으로 분리
2. 각 토큰의 입력 표현에 위치와 문장 구간 정보 반영
3. Encoder의 Self-Attention으로 허용된 양쪽 문맥 참조
4. FFN과 Add & Norm을 거쳐 각 위치의 표현 갱신
5. 여러 Encoder 계층을 통과해 토큰별 최종 문맥 표현 생성

| 구성 요소 | 역할 |
| --- | --- |
| WordPiece Tokenizer | 텍스트를 어휘집의 토큰 단위로 분리 |
| Bidirectional Self-Attention | 같은 입력의 앞뒤 위치를 참고 |
| Encoder Block | Attention과 FFN으로 위치별 표현 갱신 |
| 출력 Head | Encoder 표현을 해당 학습 목표나 문제의 예측 결과로 변환 |

**원 논문의 모델 구성**

| 구성 | BERT Base | BERT Large |
| --- | ---: | ---: |
| Encoder 계층 | 12 | 24 |
| Hidden Size | 768 | 1,024 |
| Attention Head | 12 | 16 |

→ 토큰마다 하나의 최종 표현 생성\
→ BERT Base에서 토큰 위치가 10개이면 각 위치에 768차원 표현 생성

## 4. 입력 표현과 특수 토큰

**문장 쌍 입력 예시**

문장 A는 my dog is cute\
문장 B는 he likes playing

[CLS] my dog is cute [SEP] he likes play ##ing [SEP]

- **[CLS]**는 입력의 맨 앞에 놓이며 해당 위치의 최종 표현을 문장 단위 분류에 활용
- **[SEP]**는 문장 구간의 경계와 입력의 끝 표시
- **[MASK]**는 MLM의 예측 대상으로 선택한 일부 토큰을 가리는 특수 토큰
- **##ing**은 앞 토큰에 이어지는 WordPiece 서브워드

**세 가지 입력 임베딩**

| 구성 요소 | 역할 |
| --- | --- |
| Token Embedding | 해당 토큰의 정보 표현 |
| Segment Embedding | 문장 A와 B 중 어느 구간에 속하는지 표시 |
| Position Embedding | 시퀀스에서의 토큰 위치 표현 |

→ 같은 위치의 세 임베딩을 원소별로 더해 Encoder 입력 구성\
→ 원래 BERT의 Position Embedding은 학습 가능한 가중치\
→ Padding Mask는 길이를 맞추기 위해 추가한 [PAD] 위치를 내용처럼 참조하지 않도록 제한

## 5. MLM (Masked Language Modeling)

**정의**\
입력에서 예측 대상으로 선택한 위치의 원래 토큰을 주변 문맥으로 예측하는 학습 목표

**등장 배경**

- 양방향 Encoder가 모든 토큰을 그대로 보면 예측 위치에서 정답 토큰을 직접 읽을 수 있음
- 일부 입력을 바꾸고 해당 위치의 원래 토큰을 정답으로 사용
- 입력 텍스트에서 학습 정답을 만들 수 있음

**학습 예시**

- 원문은 my dog is cute
- 선택 위치는 dog
- 입력 예시는 my [MASK] is cute
- 정답은 원래 토큰 dog

![MLM 선택 위치를 마스크, 무작위 토큰, 원래 토큰으로 처리하고 원래 토큰을 예측하는 구조](assets/bert-mlm.svg)

**원 논문의 입력 구성**

전체 WordPiece 토큰 중 약 15%를 예측 대상으로 선택하고, 선택된 위치에 다음 비율을 적용

| 선택한 위치의 처리 | 비율 | 예시 입력 | 예측 정답 |
| --- | ---: | --- | --- |
| [MASK]로 변경 | 80% | my [MASK] is cute | dog |
| 무작위 토큰으로 변경 | 10% | my apple is cute | dog |
| 원래 토큰 유지 | 10% | my dog is cute | dog |

→ 세 경우 모두 선택 위치의 원래 토큰이 정답\
→ MLM 손실은 예측 대상으로 선택한 위치에서 계산\
→ 일부 입력을 그대로 두거나 바꾸어 일반적인 Fine-tuning 입력과의 차이를 완화

## 6. NSP (Next Sentence Prediction)

**정의**\
두 번째 텍스트 구간이 원문에서 첫 번째 구간 바로 뒤에 이어지는지 분류하는 학습 목표

**학습 데이터 구성**

| 문장 쌍 | 원 논문 비율 | 정답 |
| --- | ---: | --- |
| 실제로 이어지는 구간 | 50% | IsNext |
| 두 번째 구간을 무작위로 선택 | 50% | NotNext |

**동작 과정**

1. [CLS]와 [SEP]를 사용하여 문장 A와 B를 하나의 입력으로 구성
2. 공유 Encoder가 문장 쌍의 각 위치에 대한 문맥 표현 생성
3. [CLS] 위치의 최종 표현을 Pooler와 NSP Head에 전달
4. IsNext와 NotNext의 점수를 계산하고 정답 라벨과 비교

→ NSP는 문장 쌍에 대해 연결 관계를 분류\
→ 무작위로 선택한 문장이 우연히 이어질 가능성도 있으며 라벨은 구성 방식에 따라 지정

## 7. MLM과 NSP의 공동 학습

**학습 과정**

1. 문장 쌍과 NSP 정답을 준비
2. 일부 토큰을 MLM 예측 위치로 선택하고 입력을 구성
3. Token, Segment, Position Embedding을 더해 공유 Encoder에 입력
4. MLM Head가 선택 위치의 원래 토큰을 예측
5. NSP Head가 [CLS] 표현으로 문장 쌍 관계를 예측
6. 각 목표에서 발생한 Loss를 계산하고 함께 반영
7. 역전파를 통해 Encoder와 각 Head의 가중치 갱신

→ MLM은 선택된 토큰 위치의 손실을 사용\
→ NSP는 문장 쌍마다 하나의 관계 분류 손실을 사용\
→ 두 목표의 학습 신호가 공유 Encoder에 전달

## 8. BERT의 활용

사전학습한 Encoder의 가중치를 초기값으로 사용하고, 해결할 문제에 맞는 출력 Head를 붙여 추가 학습

| 문제 | 사용하는 표현 | 출력 예시 |
| --- | --- | --- |
| 문장 분류 | [CLS] 위치의 표현 | 리뷰의 긍정·부정 |
| 문장 쌍 분류 | 두 문장을 함께 처리한 [CLS] 표현 | 두 문장의 관계 |
| 개체명 인식 | 각 토큰 위치의 표현 | 인물·장소 분류 |
| 추출형 질의응답 | 각 토큰 위치의 표현 | 정답 구간의 시작·끝 |

→ 문제에 따라 필요한 출력 Head와 정답 형식이 달라짐\
→ 특정 문제의 정답으로 가중치를 조정하는 과정은 Fine-tuning에서 정리

## 9. BERT의 특징과 한계

**특징**

- 양방향 Self-Attention으로 앞뒤 문맥을 함께 반영
- 같은 Encoder를 분류와 토큰 단위 문제 등 여러 작업에 활용
- 모델을 쌓아 각 계층에서 토큰 표현 갱신

**한계**

- 사전학습 입력의 [MASK]와 일반 Fine-tuning 입력 사이에 차이 존재
- 기본 Self-Attention은 입력이 길어지면 위치 쌍의 계산과 메모리 사용량 증가
- 원 BERT는 MLM으로 표현을 학습하므로 GPT-1과 같은 다음 토큰 자기회귀 생성에 직접 맞춰진 구조가 아님

## 다음 단계의 핵심 질문

BERT는 대규모 텍스트로 문맥 표현을 학습하고 다양한 문제에 활용할 수 있음

→ 고객 문의 분류처럼 정답이 있는 특정 문제에 맞게 모델을 어떻게 조정할까?\
→ [Fine-tuning](04-Fine-Tuning.md)

## 참고 자료

- [BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding — Devlin et al., 2018](https://arxiv.org/abs/1810.04805)
- [기존 ELMo와 BERT 논문 세미나](../../papers/04-ELMo와-BERT.md)
- [기존 BERT 문맥 표현과 사전학습 학습 노트](../../nlp/19-BERT의-문맥-표현과-사전학습.md)

[← GPT-1](02-GPT-1.md) · [STEP 4 목차](README.md) · [Fine-tuning →](04-Fine-Tuning.md)
