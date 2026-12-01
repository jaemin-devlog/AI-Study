# NLP → LLM 핵심 학습 로드맵

“나는 사과를 먹는다”를 숫자로 바꾸고, 영어로 옮기고, 일부를 가린 뒤 다시 예측해 보자.\
같은 문장을 따라가면 **모델이 볼 수 있는 입력**과 **학습에서 맞혀야 할 정답**이 어떻게 달라지는지 비교할 수 있다.

![수치 표현에서 순차 처리, 어텐션, 문맥 표현과 사전학습으로 이어지는 네 단계의 학습 지도](assets/course-map.svg)

## 학습 순서

| 단계 | 학습할 기술 | 마치면 설명할 수 있는 것 |
| --- | --- | --- |
| [STEP 1. 자연어의 수치적 표현](01-representations.md) | Tokenization, Vocabulary, One-hot Encoding, Bag of Words, TF-IDF, Word2Vec | 한 토큰의 ID, 단어 임베딩, 문서 벡터의 차이 |
| [STEP 2. 순차 데이터 처리](02-sequences.md) | RNN, LSTM, GRU, Seq2Seq | 토큰을 읽을 때마다 갱신되는 상태와 번역 디코더에 전달하는 값 |
| [STEP 3. 문맥 관계 계산](03-attention.md) | Bahdanau Attention, Self-Attention, Scaled Dot-Product Attention, Multi-Head Attention, Positional Encoding, Masking, FFN, Residual Connection, Layer Normalization, Transformer | 한 토큰이 다른 위치에서 정보를 가져와 다음 층으로 전달하는 경로 |
| [STEP 4. 문맥 표현과 사전학습](04-pretraining.md) | ELMo, Transfer Learning, Pre-training, GPT-1, BERT, Fine-tuning, Sentence-BERT, T5 | 같은 원문에서 학습 정답을 만드는 방법과 분류·검색·생성의 출력 차이 |

전체 지도의 화살표는 **공부 순서**다.\
각 장의 구조도에서는 상자 아래로 데이터 흐름을 따라가고, 갈라지는 지점에서는 같은 입력을 처리하는 여러 방법을 비교한다.\
각 장 끝의 확인 문제는 답을 펼치기 전에 직접 풀어 보자.

기존 학습 기록은 [NLP 강의 노트](../nlp/README.md)와 [논문 세미나](../papers/README.md)에서 이어 읽을 수 있다.
