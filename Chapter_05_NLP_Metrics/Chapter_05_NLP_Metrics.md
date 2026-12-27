**Volume 15. Evaluation and Benchmarking**


# 05. NLP Metrics

## 05.00 NLP Evaluation Overview

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

Natural Language Processing (NLP) evaluation is the systematic process of measuring the effectiveness, accuracy, reliability, and practical usefulness of computational systems designed to understand, interpret, retrieve, and generate human language. Unlike conventional numerical prediction tasks, NLP evaluation must account for linguistic ambiguity, contextual dependencies, semantic variation, and the existence of multiple valid outputs for the same input.

The fundamental objective of NLP evaluation is to determine whether a language processing system successfully fulfills its intended purpose under predefined operational conditions. Evaluation requirements vary significantly across text classification, sequence labeling, named entity recognition, machine translation, summarization, question answering, information retrieval, and retrieval-augmented generation. Each task requires metrics aligned with its output structure and functional objectives.

A major distinction between NLP evaluation and traditional machine learning evaluation arises from the complexity of human language. Different expressions can communicate equivalent meanings, while superficially similar sentences may convey contradictory information. Consequently, exact textual correspondence does not always indicate semantic correctness, and differences in vocabulary or grammatical structure do not necessarily represent prediction errors.

NLP evaluation generally begins with defining the evaluation task, identifying the expected output, and establishing appropriate reference data. Reference data may consist of categorical labels, annotated token sequences, entity spans, human-written translations, reference summaries, correct answers, or document relevance judgments. The quality, consistency, and representativeness of these references directly influence the validity of evaluation results.

Text classification represents one of the most established categories of NLP evaluation. Applications include sentiment analysis, topic classification, spam detection, intent recognition, and document categorization. Because these tasks produce discrete categorical predictions, conventional classification metrics such as accuracy, precision, recall, and F1-score provide fundamental mechanisms for measuring predictive performance and identifying classification errors.

Class imbalance introduces important considerations when evaluating text classification systems. In applications such as fraud detection, harmful content identification, and rare intent recognition, minority categories may represent the most operationally significant outcomes. Macro-averaged F1-score, class-specific recall, and precision-recall analysis provide complementary information that may remain hidden when evaluation relies exclusively on overall accuracy.

Sequence labeling extends NLP evaluation from document-level predictions to individual tokens or structured spans within a sequence. Applications include part-of-speech tagging, grammatical analysis, information extraction, and linguistic annotation. Evaluation must consider not only the correctness of individual token predictions but also the consistency of predicted label sequences and the preservation of meaningful linguistic boundaries.

Named Entity Recognition (NER) introduces additional evaluation requirements because entities frequently consist of multiple consecutive tokens. A system must correctly identify both the boundaries and semantic categories of entities such as persons, organizations, locations, dates, and technical identifiers. Entity-level precision, recall, and F1-score typically provide more meaningful performance measurements than token-level accuracy alone.

Strict entity-level evaluation generally considers a prediction correct only when its boundaries and entity category exactly match the reference annotation. Partial matching approaches may provide supplementary insights into boundary detection errors and incomplete entity extraction. Distinguishing boundary errors from category errors supports more informative diagnosis and helps determine whether improvements should focus on contextual understanding or annotation consistency.

Generative NLP tasks introduce a fundamentally different evaluation challenge because their outputs consist of variable-length natural language sequences. Machine translation, text summarization, and document generation may produce numerous acceptable responses for the same input. Evaluation therefore requires mechanisms capable of measuring linguistic correspondence, information preservation, semantic relevance, fluency, and overall communicative effectiveness.

BLEU, or Bilingual Evaluation Understudy, is a widely established metric originally developed for machine translation evaluation. It measures modified n-gram precision between generated text and reference translations while incorporating a brevity penalty to discourage excessively short outputs. BLEU is computationally efficient and useful for corpus-level comparisons, although it has limitations in recognizing valid paraphrases and semantic equivalence.

ROUGE, or Recall-Oriented Understudy for Gisting Evaluation, is commonly associated with automatic text summarization evaluation. Its variants measure different forms of textual correspondence, including overlapping unigrams, bigrams, and longest common subsequences. ROUGE helps estimate whether generated summaries preserve important reference content, but lexical overlap alone cannot guarantee factual correctness or appropriate information selection.

METEOR provides an alternative approach to text generation evaluation by incorporating alignment between generated and reference words. Depending on its implementation and language resources, it may recognize exact matches, morphological variations, and synonyms. Its combination of precision, recall, and fragmentation penalties addresses certain limitations of rigid lexical matching, although its effectiveness remains dependent on available linguistic resources.

Traditional lexical metrics provide standardized and reproducible evaluation procedures, but they cannot fully represent the semantic complexity of natural language. A generated sentence may receive a relatively low overlap score despite expressing the correct meaning through alternative vocabulary. Conversely, a sentence containing substantial lexical overlap may introduce incorrect relationships, misleading statements, or changes in factual meaning.

Embedding-based evaluation addresses some of these limitations by representing linguistic elements as numerical vectors within learned semantic spaces. Instead of comparing words exclusively through exact correspondence, embedding metrics estimate relationships between contextual representations. This approach enables evaluation systems to recognize certain forms of paraphrasing, contextual similarity, and semantic correspondence that lexical metrics may overlook.

BERTScore represents an important example of contextual embedding-based evaluation. It compares token representations extracted from pretrained language models and calculates precision-like, recall-like, and F1-like similarity measurements through contextual token matching. BERTScore can recognize semantic relationships between differently expressed sentences, although its results depend on the selected encoder, language coverage, and evaluation configuration.

Semantic similarity evaluation extends embedding-based comparison to sentences, paragraphs, and documents. Cosine similarity is frequently employed to measure the directional relationship between vector representations, while other distance functions may be selected according to the embedding architecture. Evaluation against human similarity judgments can determine whether these numerical relationships correspond to meaningful linguistic distinctions.

High semantic similarity does not necessarily establish factual equivalence or logical consistency. Sentences containing different numerical values, reversed relationships, or contradictory conclusions may remain close within an embedding space because they share vocabulary and contextual structure. Reliable NLP evaluation must therefore distinguish semantic relatedness from entailment, factual agreement, and correctness whenever these properties are operationally important.

Question Answering (QA) systems require evaluation methods that determine whether generated or extracted answers satisfy the information requested by users. Exact Match (EM) measures the proportion of predictions that match an accepted reference answer after predefined normalization. Token-level F1-score provides a complementary measurement by evaluating the overlap between predicted and reference answer tokens.

The effectiveness of question answering metrics depends on the expected answer format. Extractive question answering often supports relatively precise comparison against annotated answer spans, whereas open-ended question answering may require semantic equivalence, contextual interpretation, and factual verification. Multiple reference answers can improve evaluation coverage by recognizing legitimate variations in wording and response structure.

Information retrieval introduces ranking-oriented evaluation because its primary objective is to identify relevant information and present it in an appropriate order. Unlike classification systems that produce individual labels, retrieval systems return ranked collections of documents or passages. Evaluation must therefore consider both the presence of relevant information and the positions at which relevant results appear.

Mean Reciprocal Rank (MRR) evaluates retrieval effectiveness by averaging the reciprocal rank of the first relevant result across a collection of queries. This metric is particularly useful when users require a single correct answer or highly relevant document. However, MRR does not comprehensively measure the quality of subsequent results when multiple relevant documents are required to satisfy an information need.

Mean Average Precision (MAP) evaluates ranked retrieval results by considering precision at positions containing relevant documents and averaging the resulting measurements across queries. Normalized Discounted Cumulative Gain (NDCG) incorporates graded relevance judgments and position-dependent discounts, enabling evaluation systems to distinguish highly relevant results from partially relevant information within ranked output collections.

Retrieval-Augmented Generation (RAG) combines information retrieval with language generation, creating an evaluation problem involving multiple interconnected components. A RAG system must retrieve appropriate evidence, construct useful contextual information, and generate responses that accurately reflect the retrieved material. Evaluating only the final generated answer may conceal weaknesses in retrieval performance or evidence utilization.

RAG evaluation therefore requires complementary measurements of retrieval relevance, context precision, context recall, answer relevance, answer correctness, and faithfulness. Context-oriented metrics assess whether retrieved information is useful and sufficiently comprehensive, while generation-oriented metrics determine whether the final response addresses the question and remains supported by available evidence. These dimensions enable more systematic failure diagnosis.

Human evaluation remains essential when automatic metrics cannot adequately represent linguistic quality, contextual appropriateness, or practical usefulness. Human evaluators may assess fluency, coherence, relevance, factual accuracy, completeness, readability, and task satisfaction. Standardized evaluation guidelines, representative sampling, independent assessments, and inter-annotator agreement measurements improve the consistency and interpretability of human judgments.

Reliable NLP benchmarking also requires careful management of evaluation datasets, preprocessing procedures, tokenization strategies, normalization rules, and metric implementation versions. Differences in these configurations can produce inconsistent results even when identical model predictions are evaluated. Documenting evaluation conditions, maintaining independent test datasets, and reporting statistical uncertainty are essential for reproducible model comparisons.

Ultimately, effective NLP evaluation depends on combining task-specific metrics, lexical comparison, semantic assessment, retrieval analysis, and human judgment within a coherent evaluation framework. No individual metric can comprehensively represent every dimension of language understanding and generation. A multidimensional approach provides the foundation for reliable model selection, systematic error analysis, practical deployment, and subsequent evaluation of Large Language Models (LLMs).

자연어 처리(Natural Language Processing, NLP) 평가는 인간의 언어를 이해하고, 해석하고, 검색하고, 생성하도록 설계된 컴퓨팅 시스템의 효과성(Effectiveness), 정확성(Accuracy), 신뢰성(Reliability), 실질적 유용성(Practical Usefulness)을 체계적으로 측정하는 과정이다. 기존의 수치 예측 작업과 달리 자연어 처리 평가에서는 언어적 모호성(Linguistic Ambiguity), 문맥적 의존성(Contextual Dependency), 의미적 다양성(Semantic Variation), 동일한 입력에 대한 복수의 유효한 출력 가능성을 고려해야 한다.

자연어 처리 평가의 근본적인 목적은 언어 처리 시스템이 사전에 정의된 운영 조건(Operational Conditions)에서 의도된 목적을 성공적으로 달성하는지를 판단하는 것이다. 평가 요구사항은 텍스트 분류(Text Classification), 시퀀스 라벨링(Sequence Labeling), 개체명 인식(Named Entity Recognition), 기계 번역(Machine Translation), 텍스트 요약(Summarization), 질의응답(Question Answering), 정보 검색(Information Retrieval), 검색 증강 생성(Retrieval-Augmented Generation)에 따라 크게 달라진다. 각 작업에는 출력 구조와 기능적 목표에 부합하는 평가 지표가 필요하다.

자연어 처리 평가와 전통적인 기계학습 평가(Machine Learning Evaluation)의 주요 차이점은 인간 언어의 복잡성에서 비롯된다. 서로 다른 표현이 동일한 의미를 전달할 수 있는 반면, 표면적으로 유사한 문장이 상반된 정보를 전달할 수도 있다. 따라서 정확한 텍스트 일치(Exact Textual Correspondence)가 항상 의미적 정확성(Semantic Correctness)을 나타내는 것은 아니며, 어휘나 문법 구조의 차이가 반드시 예측 오류(Prediction Error)를 의미하는 것도 아니다.

자연어 처리 평가는 일반적으로 평가 작업(Evaluation Task)을 정의하고, 기대 출력(Expected Output)을 식별하며, 적절한 참조 데이터(Reference Data)를 구축하는 과정에서 시작된다. 참조 데이터는 범주형 라벨(Categorical Labels), 주석이 지정된 토큰 시퀀스(Annotated Token Sequences), 개체 범위(Entity Spans), 인간이 작성한 번역문, 참조 요약문(Reference Summaries), 정답 또는 문서 관련성 판단(Document Relevance Judgments)으로 구성될 수 있다. 이러한 참조 데이터의 품질, 일관성, 대표성은 평가 결과의 타당성(Validity)에 직접적인 영향을 미친다.

텍스트 분류(Text Classification)는 자연어 처리 평가에서 가장 확립된 영역 중 하나이다. 대표적인 응용 분야에는 감성 분석(Sentiment Analysis), 주제 분류(Topic Classification), 스팸 탐지(Spam Detection), 의도 인식(Intent Recognition), 문서 분류(Document Categorization)가 포함된다. 이러한 작업은 이산적인 범주형 예측(Discrete Categorical Prediction)을 생성하므로 정확도(Accuracy), 정밀도(Precision), 재현율(Recall), F1 점수(F1-score)와 같은 전통적인 분류 평가 지표가 예측 성능을 측정하고 분류 오류를 식별하는 기본적인 수단으로 활용된다.

클래스 불균형(Class Imbalance)은 텍스트 분류 시스템을 평가할 때 중요한 고려사항을 발생시킨다. 사기 탐지(Fraud Detection), 유해 콘텐츠 식별(Harmful Content Identification), 희소 의도 인식(Rare Intent Recognition)과 같은 응용 분야에서는 소수 클래스(Minority Class)가 운영 측면에서 가장 중요한 결과를 나타낼 수 있다. 매크로 평균 F1 점수(Macro-averaged F1-score), 클래스별 재현율(Class-specific Recall), 정밀도-재현율 분석(Precision-Recall Analysis)은 전체 정확도에만 의존하는 평가에서 발견하기 어려운 보완적인 정보를 제공한다.

시퀀스 라벨링(Sequence Labeling)은 자연어 처리 평가의 범위를 문서 수준의 예측에서 시퀀스 내부의 개별 토큰(Token) 또는 구조화된 범위(Structured Span)로 확장한다. 대표적인 응용 분야에는 품사 태깅(Part-of-Speech Tagging), 문법 분석(Grammatical Analysis), 정보 추출(Information Extraction), 언어학적 주석(Linguistic Annotation)이 포함된다. 평가 과정에서는 개별 토큰 예측의 정확성뿐만 아니라 예측된 라벨 시퀀스(Label Sequence)의 일관성과 의미 있는 언어적 경계(Linguistic Boundary)의 보존 여부도 고려해야 한다.

개체명 인식(Named Entity Recognition, NER)은 개체가 여러 개의 연속적인 토큰으로 구성되는 경우가 많기 때문에 추가적인 평가 요구사항을 발생시킨다. 시스템은 사람, 조직, 장소, 날짜, 기술 식별자(Technical Identifier)와 같은 개체의 경계(Boundary)와 의미적 범주(Semantic Category)를 모두 정확하게 식별해야 한다. 개체 수준 정밀도(Entity-level Precision), 재현율(Recall), F1 점수(F1-score)는 일반적으로 토큰 수준 정확도(Token-level Accuracy)만을 사용하는 것보다 더욱 의미 있는 성능 측정 결과를 제공한다.

엄격한 개체 수준 평가(Strict Entity-level Evaluation)는 일반적으로 예측된 개체의 경계와 개체 범주가 참조 주석(Reference Annotation)과 정확하게 일치할 때만 올바른 예측으로 판단한다. 부분 일치 방식(Partial Matching Approach)은 경계 탐지 오류(Boundary Detection Error)와 불완전한 개체 추출(Incomplete Entity Extraction)에 관한 보완적인 정보를 제공할 수 있다. 경계 오류와 범주 오류를 구분하면 더욱 유용한 오류 진단이 가능하며, 개선의 초점을 문맥 이해(Contextual Understanding) 또는 주석 일관성(Annotation Consistency) 중 어디에 두어야 하는지 판단하는 데 도움이 된다.

생성형 자연어 처리(Generative NLP) 작업은 출력이 가변 길이의 자연어 시퀀스(Variable-length Natural Language Sequence)로 구성되기 때문에 근본적으로 다른 평가 문제를 발생시킨다. 기계 번역(Machine Translation), 텍스트 요약(Text Summarization), 문서 생성(Document Generation)은 동일한 입력에 대해 다양한 허용 가능한 응답을 생성할 수 있다. 따라서 평가 과정에서는 언어적 일치성(Linguistic Correspondence), 정보 보존(Information Preservation), 의미적 관련성(Semantic Relevance), 유창성(Fluency), 전반적인 의사소통 효과성(Communicative Effectiveness)을 측정할 수 있는 수단이 필요하다.

BLEU(Bilingual Evaluation Understudy)는 기계 번역 평가를 위해 처음 개발된 대표적인 평가 지표이다. BLEU는 생성된 텍스트와 참조 번역문(Reference Translation) 사이의 수정된 N-그램 정밀도(Modified N-gram Precision)를 측정하며, 지나치게 짧은 출력을 방지하기 위한 길이 패널티(Brevity Penalty)를 적용한다. BLEU는 계산 효율성(Computational Efficiency)이 높고 말뭉치 수준 비교(Corpus-level Comparison)에 유용하지만, 유효한 바꾸어 쓰기(Paraphrasing)와 의미적 동등성(Semantic Equivalence)을 인식하는 데 한계가 있다.

ROUGE(Recall-Oriented Understudy for Gisting Evaluation)는 일반적으로 자동 텍스트 요약 평가(Automatic Text Summarization Evaluation)에 사용된다. ROUGE의 다양한 변형은 유니그램(Unigram), 바이그램(Bigram), 최장 공통 부분 수열(Longest Common Subsequence) 등 서로 다른 형태의 텍스트 일치성을 측정한다. ROUGE는 생성된 요약문이 참조 데이터의 중요한 내용을 얼마나 보존하는지 추정하는 데 도움이 되지만, 어휘 중복(Lexical Overlap)만으로 사실적 정확성(Factual Correctness)이나 적절한 정보 선택(Information Selection)을 보장할 수는 없다.

METEOR는 생성된 단어와 참조 단어 사이의 정렬(Alignment)을 활용하는 또 다른 텍스트 생성 평가 방식이다. 구현 방식과 언어 자원(Linguistic Resources)에 따라 정확한 단어 일치(Exact Match), 형태론적 변형(Morphological Variation), 동의어(Synonym)를 인식할 수 있다. 정밀도(Precision), 재현율(Recall), 단편화 패널티(Fragmentation Penalty)를 결합함으로써 엄격한 어휘 일치 방식의 일부 한계를 해결하지만, 그 효과성은 활용 가능한 언어 자원에 의존한다.

전통적인 어휘 기반 평가 지표(Lexical Metrics)는 표준화되고 재현 가능한 평가 절차를 제공하지만, 자연어의 의미적 복잡성(Semantic Complexity)을 완전하게 표현할 수는 없다. 생성된 문장이 다른 어휘를 사용하여 정확한 의미를 전달하더라도 상대적으로 낮은 중복 점수(Overlap Score)를 받을 수 있다. 반대로 상당한 어휘 중복을 포함하는 문장이 잘못된 관계, 오해를 유발하는 진술, 사실적 의미의 변화를 포함할 수도 있다.

임베딩 기반 평가(Embedding-based Evaluation)는 언어적 요소를 학습된 의미 공간(Semantic Space) 내부의 수치 벡터(Numerical Vector)로 표현함으로써 이러한 한계의 일부를 해결한다. 임베딩 평가 지표(Embedding Metrics)는 정확한 단어 일치에만 의존하는 대신 문맥적 표현(Contextual Representation) 사이의 관계를 추정한다. 이러한 접근 방식은 어휘 기반 평가 지표가 간과할 수 있는 바꾸어 쓰기(Paraphrasing), 문맥적 유사성(Contextual Similarity), 의미적 일치성(Semantic Correspondence)의 일부 형태를 인식할 수 있도록 한다.

BERTScore는 문맥적 임베딩 기반 평가(Contextual Embedding-based Evaluation)의 대표적인 사례이다. BERTScore는 사전학습 언어 모델(Pretrained Language Model)에서 추출된 토큰 표현(Token Representation)을 비교하고, 문맥적 토큰 매칭(Contextual Token Matching)을 통해 정밀도, 재현율, F1 점수와 유사한 측정값을 계산한다. BERTScore는 서로 다르게 표현된 문장 사이의 의미적 관계를 인식할 수 있지만, 평가 결과는 선택된 인코더(Encoder), 언어 지원 범위(Language Coverage), 평가 설정(Evaluation Configuration)에 의존한다.

의미적 유사성 평가(Semantic Similarity Evaluation)는 임베딩 기반 비교를 문장, 문단, 문서 수준으로 확장한다. 코사인 유사도(Cosine Similarity)는 벡터 표현 사이의 방향적 관계(Directional Relationship)를 측정하기 위해 자주 사용되며, 임베딩 아키텍처(Embedding Architecture)에 따라 다른 거리 함수(Distance Function)가 선택될 수도 있다. 인간의 유사성 판단(Human Similarity Judgment)을 기준으로 평가하면 이러한 수치적 관계가 의미 있는 언어적 차이를 적절하게 반영하는지 판단할 수 있다.

높은 의미적 유사성(Semantic Similarity)이 반드시 사실적 동등성(Factual Equivalence)이나 논리적 일관성(Logical Consistency)을 보장하는 것은 아니다. 서로 다른 수치, 반전된 관계, 상반된 결론을 포함하는 문장도 유사한 어휘와 문맥 구조를 공유하기 때문에 임베딩 공간(Embedding Space)에서 가까운 위치에 존재할 수 있다. 따라서 신뢰할 수 있는 자연어 처리 평가는 이러한 특성이 운영상 중요한 경우 의미적 관련성(Semantic Relatedness), 함의 관계(Entailment), 사실적 일치성(Factual Agreement), 정확성(Correctness)을 구분해야 한다.

질의응답(Question Answering, QA) 시스템에는 생성되거나 추출된 답변이 사용자가 요청한 정보를 충족하는지 판단할 수 있는 평가 방식이 필요하다. 정확 일치(Exact Match, EM)는 사전에 정의된 정규화(Normalization) 과정을 거친 후 허용된 참조 답변과 정확하게 일치하는 예측의 비율을 측정한다. 토큰 수준 F1 점수(Token-level F1-score)는 예측 답변과 참조 답변 사이의 토큰 중복을 평가함으로써 보완적인 측정 결과를 제공한다.

질의응답 평가 지표의 효과성은 기대되는 답변 형식(Expected Answer Format)에 따라 달라진다. 추출형 질의응답(Extractive Question Answering)은 일반적으로 주석이 지정된 답변 범위(Annotated Answer Span)를 기준으로 비교적 정확한 비교를 수행할 수 있는 반면, 개방형 질의응답(Open-ended Question Answering)은 의미적 동등성(Semantic Equivalence), 문맥적 해석(Contextual Interpretation), 사실 검증(Factual Verification)이 필요할 수 있다. 복수의 참조 답변(Multiple Reference Answers)은 표현 방식과 응답 구조의 정당한 변형을 인식함으로써 평가 범위를 확장할 수 있다.

정보 검색(Information Retrieval)은 관련 정보를 식별하고 적절한 순서로 제공하는 것이 주요 목적이므로 순위 기반 평가(Ranking-oriented Evaluation)를 도입한다. 개별 라벨을 생성하는 분류 시스템과 달리 정보 검색 시스템은 순위가 지정된 문서 또는 텍스트 구절(Passage)의 집합을 반환한다. 따라서 평가 과정에서는 관련 정보의 존재 여부뿐만 아니라 관련 검색 결과가 나타나는 순위 위치(Rank Position)도 고려해야 한다.

평균 역순위(Mean Reciprocal Rank, MRR)는 여러 질의(Query)에 대해 최초로 나타나는 관련 검색 결과의 순위 역수(Reciprocal Rank)를 평균함으로써 검색 효과성(Retrieval Effectiveness)을 평가한다. 이 지표는 사용자가 하나의 정확한 답변이나 높은 관련성을 가진 문서를 필요로 하는 경우 특히 유용하다. 그러나 정보 요구(Information Need)를 충족하기 위해 여러 관련 문서가 필요한 경우, MRR은 이후 검색 결과의 품질을 종합적으로 측정하지 못한다.

평균 정밀도의 평균(Mean Average Precision, MAP)은 관련 문서가 나타나는 순위 위치에서의 정밀도를 고려하고, 질의별 평균 정밀도(Average Precision)를 전체 질의에 대해 평균함으로써 순위 기반 검색 결과를 평가한다. 정규화 할인 누적 이득(Normalized Discounted Cumulative Gain, NDCG)은 등급화된 관련성 판단(Graded Relevance Judgment)과 순위 위치에 따른 할인(Position-dependent Discount)을 적용하여, 순위가 지정된 출력 집합에서 높은 관련성을 가진 결과와 부분적으로 관련된 정보를 구분할 수 있도록 한다.

검색 증강 생성(Retrieval-Augmented Generation, RAG)은 정보 검색과 언어 생성을 결합함으로써 여러 상호 연결된 구성요소를 포함하는 평가 문제를 형성한다. RAG 시스템은 적절한 근거(Evidence)를 검색하고, 유용한 문맥 정보(Contextual Information)를 구성하며, 검색된 자료를 정확하게 반영하는 응답을 생성해야 한다. 최종 생성 답변(Final Generated Answer)만을 평가하면 검색 성능(Retrieval Performance)이나 근거 활용(Evidence Utilization)의 취약점이 드러나지 않을 수 있다.

따라서 RAG 평가에는 검색 관련성(Retrieval Relevance), 문맥 정밀도(Context Precision), 문맥 재현율(Context Recall), 답변 관련성(Answer Relevance), 답변 정확성(Answer Correctness), 충실성(Faithfulness)에 대한 상호 보완적인 측정이 필요하다. 문맥 중심 평가 지표(Context-oriented Metrics)는 검색된 정보가 유용하고 충분히 포괄적인지를 평가하며, 생성 중심 평가 지표(Generation-oriented Metrics)는 최종 응답이 질문에 적절하게 답변하고 활용 가능한 근거에 의해 뒷받침되는지를 판단한다. 이러한 평가 차원은 더욱 체계적인 실패 진단(Failure Diagnosis)을 가능하게 한다.

자동 평가 지표(Automatic Metrics)가 언어적 품질(Linguistic Quality), 문맥적 적절성(Contextual Appropriateness), 실질적 유용성(Practical Usefulness)을 충분히 표현하지 못하는 경우 인간 평가(Human Evaluation)는 여전히 필수적이다. 인간 평가자는 유창성(Fluency), 일관성(Coherence), 관련성(Relevance), 사실적 정확성(Factual Accuracy), 완전성(Completeness), 가독성(Readability), 작업 만족도(Task Satisfaction)를 평가할 수 있다. 표준화된 평가 지침(Evaluation Guidelines), 대표성 있는 표본 추출(Representative Sampling), 독립적인 평가(Independent Assessment), 주석자 간 일치도(Inter-annotator Agreement) 측정은 인간 판단의 일관성과 해석 가능성을 향상시킨다.

신뢰할 수 있는 자연어 처리 벤치마킹(NLP Benchmarking)을 위해서는 평가 데이터셋(Evaluation Dataset), 전처리 절차(Preprocessing Procedure), 토큰화 전략(Tokenization Strategy), 정규화 규칙(Normalization Rule), 평가 지표 구현 버전(Metric Implementation Version)을 신중하게 관리해야 한다. 이러한 설정의 차이는 동일한 모델 예측을 평가하더라도 일관되지 않은 결과를 발생시킬 수 있다. 평가 조건의 문서화(Documentation), 독립적인 테스트 데이터셋(Test Dataset)의 유지, 통계적 불확실성(Statistical Uncertainty)의 보고는 재현 가능한 모델 비교(Reproducible Model Comparison)를 위해 필수적이다.

궁극적으로 효과적인 자연어 처리 평가는 작업별 평가 지표(Task-specific Metrics), 어휘 기반 비교(Lexical Comparison), 의미적 평가(Semantic Assessment), 검색 분석(Retrieval Analysis), 인간 판단(Human Judgment)을 일관된 평가 프레임워크(Evaluation Framework) 내부에서 결합하는 데 의존한다. 어떠한 단일 평가 지표도 언어 이해(Language Understanding)와 언어 생성(Language Generation)의 모든 차원을 종합적으로 표현할 수는 없다. 다차원적 평가 접근 방식(Multidimensional Evaluation Approach)은 신뢰할 수 있는 모델 선택(Model Selection), 체계적인 오류 분석(Error Analysis), 실질적인 배포(Practical Deployment), 그리고 이후의 대규모 언어 모델(Large Language Models, LLMs) 평가를 위한 기반을 제공한다.

## 05.01 Text Classification Metrics [w/Code]

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

Text classification metrics provide quantitative mechanisms for evaluating natural language processing systems that assign predefined categories to textual inputs. These inputs may consist of individual sentences, customer messages, product reviews, news articles, technical documents, or complete conversations. The primary objective of evaluation is to determine whether predicted categories accurately represent the semantic characteristics and intended interpretation of the input text.

Text classification encompasses several problem types, including binary classification, multiclass classification, multilabel classification, and hierarchical classification. Binary classification distinguishes between two categories, while multiclass classification selects one category from multiple alternatives. Multilabel classification permits simultaneous assignment of several categories, whereas hierarchical classification organizes categories into multiple levels of abstraction.

The evaluation process begins with comparing predicted labels against reference labels contained within an independently prepared evaluation dataset. Reference labels are generally obtained through human annotation, verified operational records, or established labeling procedures. The reliability of evaluation results depends on annotation accuracy, category definitions, dataset representativeness, and consistency between training and evaluation objectives.

The confusion matrix provides a fundamental representation of classification performance by organizing relationships between predicted and actual categories. In binary text classification, predictions are categorized as true positives, true negatives, false positives, and false negatives. These four outcomes establish the mathematical foundation for calculating accuracy, precision, recall, specificity, and several complementary classification metrics.

Accuracy measures the proportion of correctly classified text samples relative to the total number of evaluated samples. It is calculated by dividing the sum of true positives and true negatives by the total number of predictions. Accuracy provides an intuitive overview of classification performance when categories are reasonably balanced and incorrect predictions have approximately equivalent operational consequences.

However, accuracy can produce misleading conclusions when text classification datasets contain substantial class imbalance. For example, if 98 percent of customer messages belong to a normal category, a classifier that assigns every message to that category achieves 98 percent accuracy. Despite this apparently strong performance, the classifier completely fails to identify the remaining messages that may require specialized attention.

Precision measures the proportion of predicted positive samples that actually belong to the positive category. It is calculated as TP divided by the sum of TP and FP. In spam detection, high precision indicates that messages classified as spam are generally genuine spam messages. Precision becomes particularly important when incorrect positive predictions may disrupt legitimate communication or trigger unnecessary operational interventions.

Recall measures the proportion of actual positive samples that are successfully identified by the classification model. It is calculated as TP divided by the sum of TP and FN. In applications such as harmful content detection, urgent customer request identification, and regulatory document screening, high recall helps minimize the number of important textual inputs that remain undetected by the automated classification system.

Precision and recall frequently exhibit a trade-off because classification decisions depend on probability thresholds and model confidence. Increasing the threshold for positive classification generally reduces false positives but may increase false negatives. Lowering the threshold typically improves recall while potentially reducing precision. Appropriate threshold selection therefore depends on the relative consequences of different classification errors.

The F1-score combines precision and recall through their harmonic mean, expressed as F1 = 2 × Precision × Recall / (Precision + Recall). Unlike the arithmetic mean, the harmonic mean penalizes substantial imbalance between the two measurements. A classifier must achieve reasonably strong precision and recall simultaneously to obtain a high F1-score, making this metric particularly useful for imbalanced text classification tasks.

The F-beta score generalizes the F1-score by introducing a parameter that controls the relative importance of precision and recall. Values of beta greater than one emphasize recall, while values below one emphasize precision. This flexibility enables evaluation frameworks to represent application-specific requirements, such as prioritizing the detection of critical messages or minimizing incorrect automated moderation decisions.

Specificity measures the proportion of actual negative samples correctly identified as negative. It is calculated by dividing true negatives by the sum of true negatives and false positives. In text classification applications involving content filtering or document screening, specificity provides useful information about the ability of a model to preserve legitimate inputs while identifying potentially problematic textual content.

Balanced accuracy addresses class imbalance by averaging sensitivity and specificity in binary classification. In multiclass classification, it is commonly calculated as the mean recall across all categories. This approach assigns equal importance to each category regardless of its frequency, providing a more informative performance measurement when minority categories are underrepresented within the evaluation dataset.

Multiclass text classification requires extending binary classification metrics to accommodate multiple categories. A multiclass confusion matrix represents actual categories along one dimension and predicted categories along another. Diagonal elements indicate correct predictions, while off-diagonal elements reveal misclassification patterns. These patterns help identify categories that exhibit substantial semantic overlap or ambiguous linguistic boundaries.

Macro averaging calculates a classification metric independently for each category and subsequently computes the arithmetic mean across all categories. Every category contributes equally to the final measurement, regardless of the number of associated samples. Macro-averaged precision, recall, and F1-score are particularly valuable when evaluating whether a text classifier performs consistently across both frequent and infrequent categories.

Micro averaging aggregates true positives, false positives, and false negatives across categories before calculating the corresponding classification metric. Consequently, categories containing larger numbers of samples contribute more substantially to the final result. In standard single-label multiclass classification, micro-averaged precision, recall, and F1-score are equivalent to overall accuracy when all categories are included.

Weighted averaging calculates category-specific metrics and combines them according to the number of reference samples associated with each category. This approach reflects the observed category distribution while preserving information derived from individual classification measurements. However, strong performance on dominant categories may conceal weak performance on minority categories, requiring complementary class-level analysis.

Multilabel text classification introduces additional complexity because individual documents may belong to several categories simultaneously. A technical article, for example, may receive labels associated with artificial intelligence, robotics, and industrial automation. Evaluation must therefore consider the correctness of individual label assignments as well as the relationship between complete predicted label sets and reference label sets.

Subset accuracy, also known as exact match ratio, measures the proportion of multilabel samples for which the complete predicted label set exactly matches the reference label set. This metric imposes a strict evaluation requirement because a single missing or incorrect label causes the entire prediction to be considered incorrect. Its interpretation becomes particularly important when documents contain numerous associated labels.

Hamming loss measures the proportion of individual label assignments that are incorrectly predicted across all samples and possible categories. Unlike subset accuracy, Hamming loss assigns partial penalties when only some labels are incorrect. Lower Hamming loss indicates fewer incorrect label assignments, although sparse label distributions may require additional metrics to reveal poor performance on infrequently assigned positive labels.

The Jaccard similarity coefficient provides another useful measurement for multilabel classification by comparing the intersection and union of predicted and reference label sets. A higher Jaccard score indicates greater agreement between these sets. This metric provides partial credit for correctly predicted labels while penalizing both missing and incorrectly assigned labels, supporting more informative evaluation of partially correct predictions.

Receiver Operating Characteristic Area Under the Curve, commonly known as ROC-AUC, evaluates the ability of a binary text classifier to distinguish positive samples from negative samples across different decision thresholds. It summarizes the relationship between the true positive rate and false positive rate. Multiclass extensions commonly employ one-versus-rest or one-versus-one evaluation strategies.

Precision-Recall Area Under the Curve, or PR-AUC, summarizes the relationship between precision and recall across classification thresholds. It is particularly informative when positive categories occur infrequently within the evaluation dataset. Average Precision provides a related summary of precision-recall performance, although its numerical calculation differs from certain interpolation-based methods used to estimate PR-AUC.

Probability-based text classifiers should also be evaluated according to the reliability of their predicted confidence values. A well-calibrated classifier produces confidence estimates that approximately correspond to observed correctness frequencies. Expected Calibration Error, Brier Score, and logarithmic loss provide complementary mechanisms for examining probability reliability and identifying excessive confidence in incorrect textual predictions.

Reliable evaluation requires consistent text preprocessing, tokenization, label encoding, probability thresholding, and dataset partitioning. Duplicate documents, closely related conversations, and overlapping text fragments can introduce data leakage between training and evaluation datasets. Such leakage may artificially inflate classification scores without demonstrating genuine generalization to previously unseen linguistic inputs.

Error analysis complements aggregate classification metrics by examining individual misclassified samples and identifying recurring failure patterns. Text classification errors may arise from sarcasm, negation, domain-specific terminology, ambiguous expressions, multilingual content, or insufficient contextual information. Analyzing these characteristics helps determine whether improvements should focus on dataset quality, model architecture, annotation guidelines, or decision thresholds.

Practical text classification evaluation should also consider performance across document lengths, language groups, application domains, and temporal distributions. A model achieving strong aggregate performance may exhibit substantial weaknesses when processing specialized terminology or unfamiliar linguistic structures. Subgroup evaluation and confidence intervals provide additional evidence concerning performance consistency, statistical uncertainty, and operational reliability.

Ultimately, effective text classification evaluation requires combining complementary metrics according to task structure, category distribution, error consequences, and deployment requirements. Accuracy, precision, recall, F1-score, ranking-based metrics, calibration measurements, and systematic error analysis provide distinct perspectives on model behavior. Their coordinated application establishes a reliable foundation for model selection, benchmarking, and subsequent sequence-level NLP evaluation.

텍스트 분류 평가 지표(Text Classification Metrics)는 텍스트 입력에 사전에 정의된 범주를 할당하는 자연어 처리(Natural Language Processing, NLP) 시스템을 평가하기 위한 정량적 측정 수단을 제공한다. 이러한 입력은 개별 문장, 고객 메시지, 제품 리뷰, 뉴스 기사, 기술 문서 또는 전체 대화로 구성될 수 있다. 평가의 주요 목적은 예측된 범주가 입력 텍스트의 의미적 특성(Semantic Characteristics)과 의도된 해석(Intended Interpretation)을 정확하게 반영하는지 판단하는 것이다.

텍스트 분류(Text Classification)는 이진 분류(Binary Classification), 다중 클래스 분류(Multiclass Classification), 다중 라벨 분류(Multilabel Classification), 계층적 분류(Hierarchical Classification)를 포함하는 다양한 문제 유형으로 구성된다. 이진 분류는 두 개의 범주를 구분하며, 다중 클래스 분류는 여러 대안 중 하나의 범주를 선택한다. 다중 라벨 분류는 여러 범주를 동시에 할당할 수 있으며, 계층적 분류는 범주를 여러 추상화 수준(Levels of Abstraction)으로 구성한다.

평가 과정은 독립적으로 준비된 평가 데이터셋(Evaluation Dataset)에 포함된 참조 라벨(Reference Label)과 예측 라벨(Predicted Label)을 비교하는 것에서 시작된다. 참조 라벨은 일반적으로 인간 주석(Human Annotation), 검증된 운영 기록(Verified Operational Records), 확립된 라벨링 절차(Labeling Procedure)를 통해 확보된다. 평가 결과의 신뢰성(Reliability)은 주석 정확성(Annotation Accuracy), 범주 정의(Category Definition), 데이터셋 대표성(Dataset Representativeness), 학습 목표와 평가 목표 사이의 일관성에 의존한다.

혼동 행렬(Confusion Matrix)은 예측 범주와 실제 범주 사이의 관계를 구조화함으로써 분류 성능(Classification Performance)을 표현하는 기본적인 수단을 제공한다. 이진 텍스트 분류에서는 예측 결과를 참 양성(True Positive, TP), 참 음성(True Negative, TN), 거짓 양성(False Positive, FP), 거짓 음성(False Negative, FN)으로 구분한다. 이러한 네 가지 결과는 정확도(Accuracy), 정밀도(Precision), 재현율(Recall), 특이도(Specificity), 여러 보완적인 분류 평가 지표를 계산하기 위한 수학적 기반을 형성한다.

정확도(Accuracy)는 전체 평가 샘플 수에 대한 올바르게 분류된 텍스트 샘플의 비율을 측정한다. 참 양성(True Positive)과 참 음성(True Negative)의 합을 전체 예측 수로 나누어 계산한다. 정확도는 범주 간 분포가 비교적 균형을 이루고 잘못된 예측이 유사한 운영상 결과(Operational Consequences)를 발생시키는 경우 분류 성능에 대한 직관적인 개요를 제공한다.

그러나 텍스트 분류 데이터셋에 상당한 클래스 불균형(Class Imbalance)이 존재하는 경우 정확도는 오해를 유발하는 결론을 도출할 수 있다. 예를 들어, 고객 메시지의 98%가 정상 범주에 속한다면 모든 메시지를 정상 범주로 분류하는 분류기(Classifier)는 98%의 정확도를 달성한다. 이러한 표면적으로 우수한 성능에도 불구하고 해당 분류기는 특별한 처리가 필요할 수 있는 나머지 메시지를 전혀 식별하지 못한다.

정밀도(Precision)는 양성으로 예측된 샘플 중 실제로 양성 범주에 속하는 샘플의 비율을 측정한다. 정밀도는 TP를 TP와 FP의 합으로 나누어 계산한다. 스팸 탐지(Spam Detection)에서 높은 정밀도는 스팸으로 분류된 메시지가 실제 스팸 메시지일 가능성이 높다는 것을 나타낸다. 잘못된 양성 예측이 정상적인 의사소통을 방해하거나 불필요한 운영 개입(Operational Intervention)을 발생시킬 수 있는 경우 정밀도는 특히 중요하다.

재현율(Recall)은 실제 양성 샘플 중 분류 모델에 의해 성공적으로 식별된 샘플의 비율을 측정한다. 재현율은 TP를 TP와 FN의 합으로 나누어 계산한다. 유해 콘텐츠 탐지(Harmful Content Detection), 긴급 고객 요청 식별(Urgent Customer Request Identification), 규제 문서 심사(Regulatory Document Screening)와 같은 응용 분야에서 높은 재현율은 자동화된 분류 시스템이 탐지하지 못하는 중요한 텍스트 입력의 수를 최소화하는 데 도움이 된다.

정밀도(Precision)와 재현율(Recall)은 분류 결정이 확률 임계값(Probability Threshold)과 모델 신뢰도(Model Confidence)에 의존하기 때문에 일반적으로 상충 관계(Trade-off)를 나타낸다. 양성 분류를 위한 임계값을 높이면 일반적으로 거짓 양성이 감소하지만 거짓 음성이 증가할 수 있다. 임계값을 낮추면 일반적으로 재현율이 향상되지만 정밀도가 감소할 가능성이 있다. 따라서 적절한 임계값 선택(Threshold Selection)은 서로 다른 분류 오류가 발생시키는 상대적인 결과에 따라 결정된다.

F1 점수(F1-score)는 정밀도와 재현율을 조화 평균(Harmonic Mean)을 통해 결합하며, F1 = 2 × Precision × Recall / (Precision + Recall)로 표현된다. 산술 평균(Arithmetic Mean)과 달리 조화 평균은 두 측정값 사이의 상당한 불균형에 패널티를 부여한다. 분류기가 높은 F1 점수를 획득하려면 정밀도와 재현율을 동시에 비교적 높은 수준으로 달성해야 하므로, 이 지표는 불균형 텍스트 분류(Imbalanced Text Classification) 작업에서 특히 유용하다.

F-베타 점수(F-beta Score)는 정밀도와 재현율의 상대적 중요도를 제어하는 매개변수(Parameter)를 도입하여 F1 점수를 일반화한다. 베타(Beta) 값이 1보다 크면 재현율을 강조하고, 1보다 작으면 정밀도를 강조한다. 이러한 유연성(Flexibility)은 중요한 메시지의 탐지를 우선시하거나 잘못된 자동 콘텐츠 관리 결정(Automated Moderation Decision)을 최소화하는 등 응용 분야별 요구사항(Application-specific Requirements)을 평가 프레임워크에 반영할 수 있도록 한다.

특이도(Specificity)는 실제 음성 샘플 중 음성으로 정확하게 식별된 샘플의 비율을 측정한다. 특이도는 참 음성(True Negative)을 참 음성과 거짓 양성의 합으로 나누어 계산한다. 콘텐츠 필터링(Content Filtering)이나 문서 심사(Document Screening)를 포함하는 텍스트 분류 응용 분야에서 특이도는 잠재적으로 문제가 있는 텍스트 콘텐츠를 식별하는 동시에 정상적인 입력을 보존하는 모델의 능력에 관한 유용한 정보를 제공한다.

균형 정확도(Balanced Accuracy)는 이진 분류에서 민감도(Sensitivity)와 특이도(Specificity)의 평균을 계산함으로써 클래스 불균형 문제를 해결한다. 다중 클래스 분류에서는 일반적으로 모든 범주의 재현율에 대한 평균으로 계산된다. 이러한 접근 방식은 각 범주의 출현 빈도와 관계없이 동일한 중요도를 부여하므로, 평가 데이터셋에서 소수 범주(Minority Category)가 충분히 표현되지 않는 경우 더욱 유용한 성능 측정 결과를 제공한다.

다중 클래스 텍스트 분류(Multiclass Text Classification)는 여러 범주를 수용할 수 있도록 이진 분류 평가 지표를 확장해야 한다. 다중 클래스 혼동 행렬(Multiclass Confusion Matrix)은 한 차원에 실제 범주를 배치하고 다른 차원에 예측 범주를 배치한다. 대각선 요소(Diagonal Element)는 올바른 예측을 나타내며, 비대각선 요소(Off-diagonal Element)는 오분류 패턴(Misclassification Pattern)을 보여준다. 이러한 패턴은 상당한 의미적 중복(Semantic Overlap)이나 모호한 언어적 경계를 나타내는 범주를 식별하는 데 도움이 된다.

매크로 평균(Macro Averaging)은 각 범주에 대한 분류 평가 지표를 독립적으로 계산한 후 모든 범주에 대한 산술 평균을 계산한다. 각 범주는 관련 샘플 수와 관계없이 최종 측정값에 동일하게 기여한다. 매크로 평균 정밀도(Macro-averaged Precision), 재현율(Recall), F1 점수(F1-score)는 텍스트 분류기가 빈번하게 등장하는 범주와 드물게 등장하는 범주 모두에서 일관된 성능을 나타내는지 평가할 때 특히 유용하다.

마이크로 평균(Micro Averaging)은 해당 분류 평가 지표를 계산하기 전에 모든 범주의 참 양성, 거짓 양성, 거짓 음성을 합산한다. 따라서 더 많은 샘플을 포함하는 범주가 최종 평가 결과에 더 큰 영향을 미친다. 표준 단일 라벨 다중 클래스 분류(Single-label Multiclass Classification)에서는 모든 범주를 포함할 경우 마이크로 평균 정밀도(Micro-averaged Precision), 재현율(Recall), F1 점수(F1-score)가 전체 정확도(Overall Accuracy)와 동일하다.

가중 평균(Weighted Averaging)은 범주별 평가 지표를 계산하고 각 범주에 해당하는 참조 샘플 수에 따라 이를 결합한다. 이러한 접근 방식은 개별 분류 측정값에서 얻은 정보를 유지하면서 관측된 범주 분포(Category Distribution)를 반영한다. 그러나 지배적인 범주(Dominant Category)에서의 우수한 성능이 소수 범주의 낮은 성능을 가릴 수 있으므로, 보완적인 클래스 수준 분석(Class-level Analysis)이 필요하다.

다중 라벨 텍스트 분류(Multilabel Text Classification)는 개별 문서가 여러 범주에 동시에 속할 수 있기 때문에 추가적인 복잡성을 발생시킨다. 예를 들어, 하나의 기술 문서에는 인공지능(Artificial Intelligence), 로봇공학(Robotics), 산업 자동화(Industrial Automation)와 관련된 라벨이 동시에 부여될 수 있다. 따라서 평가 과정에서는 개별 라벨 할당(Label Assignment)의 정확성뿐만 아니라 전체 예측 라벨 집합(Predicted Label Set)과 참조 라벨 집합(Reference Label Set) 사이의 관계도 고려해야 한다.

부분집합 정확도(Subset Accuracy)는 정확 일치 비율(Exact Match Ratio)이라고도 하며, 전체 예측 라벨 집합이 참조 라벨 집합과 정확하게 일치하는 다중 라벨 샘플의 비율을 측정한다. 이 지표는 하나의 누락된 라벨이나 잘못된 라벨만으로도 전체 예측을 오류로 판단하기 때문에 엄격한 평가 요구사항을 적용한다. 문서에 다수의 관련 라벨이 포함되는 경우 이러한 지표의 해석은 특히 중요하다.

해밍 손실(Hamming Loss)은 모든 샘플과 가능한 범주에 걸쳐 잘못 예측된 개별 라벨 할당의 비율을 측정한다. 부분집합 정확도(Subset Accuracy)와 달리 해밍 손실은 일부 라벨만 잘못된 경우 부분적인 패널티(Partial Penalty)를 부여한다. 낮은 해밍 손실은 잘못된 라벨 할당이 적다는 것을 의미하지만, 희소한 라벨 분포(Sparse Label Distribution)에서는 드물게 할당되는 양성 라벨의 낮은 성능을 확인하기 위해 추가적인 평가 지표가 필요할 수 있다.

자카드 유사도 계수(Jaccard Similarity Coefficient)는 예측 라벨 집합과 참조 라벨 집합의 교집합(Intersection) 및 합집합(Union)을 비교함으로써 다중 라벨 분류를 평가하는 또 다른 유용한 측정 수단을 제공한다. 높은 자카드 점수(Jaccard Score)는 두 집합 사이의 일치도가 높다는 것을 나타낸다. 이 지표는 올바르게 예측된 라벨에 부분 점수(Partial Credit)를 부여하면서 누락되거나 잘못 할당된 라벨에 패널티를 적용하므로, 부분적으로 정확한 예측에 대한 더욱 유용한 평가를 지원한다.

수신자 조작 특성 곡선 아래 면적(Receiver Operating Characteristic Area Under the Curve, ROC-AUC)은 서로 다른 결정 임계값(Decision Threshold)에 걸쳐 양성 샘플과 음성 샘플을 구분하는 이진 텍스트 분류기의 능력을 평가한다. 이 지표는 참 양성률(True Positive Rate)과 거짓 양성률(False Positive Rate) 사이의 관계를 요약한다. 다중 클래스 확장에서는 일반적으로 일대다(One-versus-Rest) 또는 일대일(One-versus-One) 평가 전략을 활용한다.

정밀도-재현율 곡선 아래 면적(Precision-Recall Area Under the Curve, PR-AUC)은 여러 분류 임계값에 걸쳐 정밀도와 재현율 사이의 관계를 요약한다. 이 지표는 평가 데이터셋에서 양성 범주가 드물게 발생하는 경우 특히 유용한 정보를 제공한다. 평균 정밀도(Average Precision)는 정밀도-재현율 성능에 대한 관련 요약 측정값을 제공하지만, 수치적 계산 방식은 PR-AUC를 추정하는 데 사용되는 일부 보간 기반 방식(Interpolation-based Method)과 차이가 있다.

확률 기반 텍스트 분류기(Probability-based Text Classifier)는 예측된 신뢰도 값(Confidence Value)의 신뢰성에 대해서도 평가되어야 한다. 잘 보정된 분류기(Well-calibrated Classifier)는 관측된 실제 정답 빈도와 대략적으로 일치하는 신뢰도 추정값(Confidence Estimate)을 생성한다. 기대 보정 오차(Expected Calibration Error, ECE), 브라이어 점수(Brier Score), 로그 손실(Logarithmic Loss)은 확률의 신뢰성을 검토하고 잘못된 텍스트 예측에 대한 과도한 확신(Overconfidence)을 식별하기 위한 상호 보완적인 측정 수단을 제공한다.

신뢰할 수 있는 평가를 위해서는 일관된 텍스트 전처리(Text Preprocessing), 토큰화(Tokenization), 라벨 인코딩(Label Encoding), 확률 임계값 설정(Probability Thresholding), 데이터셋 분할(Dataset Partitioning)이 필요하다. 중복 문서(Duplicate Document), 밀접하게 관련된 대화, 서로 중복되는 텍스트 단편(Text Fragment)은 학습 데이터셋과 평가 데이터셋 사이에 데이터 누출(Data Leakage)을 발생시킬 수 있다. 이러한 누출은 이전에 관측되지 않은 언어 입력에 대한 실질적인 일반화(Generalization)를 입증하지 못하면서 분류 평가 점수를 인위적으로 높일 수 있다.

오류 분석(Error Analysis)은 개별 오분류 샘플을 검토하고 반복적으로 발생하는 실패 패턴(Failure Pattern)을 식별함으로써 종합적인 분류 평가 지표를 보완한다. 텍스트 분류 오류는 풍자(Sarcasm), 부정 표현(Negation), 도메인 특화 용어(Domain-specific Terminology), 모호한 표현(Ambiguous Expression), 다국어 콘텐츠(Multilingual Content), 불충분한 문맥 정보(Contextual Information)로 인해 발생할 수 있다. 이러한 특성을 분석하면 개선의 초점을 데이터셋 품질(Dataset Quality), 모델 아키텍처(Model Architecture), 주석 지침(Annotation Guidelines), 결정 임계값 중 어디에 두어야 하는지 판단하는 데 도움이 된다.

실질적인 텍스트 분류 평가(Practical Text Classification Evaluation)는 문서 길이(Document Length), 언어 그룹(Language Group), 응용 도메인(Application Domain), 시간적 분포(Temporal Distribution)에 따른 성능도 고려해야 한다. 우수한 종합 성능(Aggregate Performance)을 달성한 모델이라도 전문 용어나 익숙하지 않은 언어 구조를 처리할 때 상당한 취약점을 나타낼 수 있다. 하위 그룹 평가(Subgroup Evaluation)와 신뢰 구간(Confidence Interval)은 성능 일관성(Performance Consistency), 통계적 불확실성(Statistical Uncertainty), 운영 신뢰성(Operational Reliability)에 관한 추가적인 근거를 제공한다.

궁극적으로 효과적인 텍스트 분류 평가는 작업 구조(Task Structure), 범주 분포(Category Distribution), 오류의 결과(Error Consequences), 배포 요구사항(Deployment Requirements)에 따라 상호 보완적인 평가 지표를 결합하는 과정이 필요하다. 정확도(Accuracy), 정밀도(Precision), 재현율(Recall), F1 점수(F1-score), 순위 기반 평가 지표(Ranking-based Metrics), 보정 측정값(Calibration Measurements), 체계적인 오류 분석(Systematic Error Analysis)은 모델의 동작에 대한 서로 다른 관점을 제공한다. 이러한 평가 수단을 통합적으로 적용하면 신뢰할 수 있는 모델 선택(Model Selection), 벤치마킹(Benchmarking), 이후의 시퀀스 수준 자연어 처리 평가(Sequence-level NLP Evaluation)를 위한 기반을 구축할 수 있다.

## 05.02 Sequence Labeling Metrics [w/Code]

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

Sequence labeling metrics provide quantitative mechanisms for evaluating natural language processing systems that assign labels to individual elements within ordered linguistic sequences. Unlike conventional text classification, which typically produces a single category for an entire document or sentence, sequence labeling generates structured predictions that preserve relationships between tokens, linguistic boundaries, and contextual information.

Sequence labeling is widely employed in part-of-speech tagging, named entity recognition, syntactic chunking, morphological analysis, slot filling, and information extraction. Each application requires the identification of meaningful linguistic properties at specific positions within an input sequence. Evaluation must therefore determine whether individual labels are correct and whether the resulting label sequences accurately represent the intended linguistic structure.

The fundamental evaluation process involves comparing a predicted label sequence against a corresponding reference sequence. Each reference label represents an annotated linguistic property associated with a particular token or sequence element. Reliable evaluation requires consistent tokenization, accurate reference annotations, standardized label definitions, and precise alignment between predicted outputs and reference sequences.

Token-level accuracy represents one of the simplest metrics for sequence labeling evaluation. It measures the proportion of individual tokens assigned the correct label relative to the total number of evaluated tokens. This metric provides an intuitive overview of labeling performance and is particularly useful for tasks such as part-of-speech tagging, where each token generally receives an independent categorical annotation.

However, token-level accuracy does not necessarily reflect the correctness of complete linguistic structures. A sequence labeling model may correctly classify most tokens within a sentence while incorrectly identifying the boundaries of an important phrase. Consequently, high token-level accuracy may coexist with poor performance in applications that require complete and structurally consistent information extraction.

Class imbalance introduces additional challenges because certain sequence labels occur substantially more frequently than others. In named entity recognition and syntactic chunking, the outside label, commonly represented by O, may dominate the dataset. A model that predicts this label for most tokens can achieve relatively high accuracy while failing to identify meaningful entities, phrases, or specialized linguistic structures.

Token-level precision measures the proportion of tokens predicted as belonging to a particular category that actually belong to that category. Token-level recall measures the proportion of reference tokens belonging to that category that are successfully identified. These metrics provide complementary information about incorrect label assignments and missed linguistic elements, enabling more detailed evaluation than aggregate accuracy alone.

The token-level F1-score combines precision and recall through their harmonic mean. It is particularly useful when sequence labeling categories exhibit imbalanced distributions or when false positives and false negatives have comparable importance. Category-specific F1-scores reveal whether the model consistently recognizes different linguistic properties, including those associated with infrequently occurring labels.

Micro-averaged evaluation aggregates true positives, false positives, and false negatives across selected label categories before calculating precision, recall, and F1-score. This approach reflects the overall distribution of evaluated tokens and assigns greater influence to frequently occurring labels. When dominant categories are included, strong performance on those categories may conceal weaknesses in less frequent but operationally important labels.

Macro-averaged evaluation calculates precision, recall, or F1-score independently for each selected label category and subsequently averages the results. Every evaluated category contributes equally, regardless of its frequency within the dataset. Macro averaging is therefore useful for identifying whether a sequence labeling model provides balanced performance across common grammatical categories and rare linguistic structures.

Weighted averaging combines category-specific evaluation metrics according to the number of reference tokens associated with each category. This approach incorporates category distribution while retaining information derived from individual label measurements. However, weighted results may still obscure weak performance on minority categories, making per-category reporting an important complementary evaluation practice.

Sequence-level exact match evaluates whether an entire predicted label sequence matches its corresponding reference sequence without any errors. A sequence is considered correct only when every evaluated token receives the expected label. This strict metric is particularly relevant for applications in which complete structural correctness is required before downstream processing or automated information extraction can proceed reliably.

The interpretation of sequence-level exact match depends strongly on sequence length. Longer sentences and documents contain more opportunities for labeling errors, making complete agreement more difficult to achieve. Consequently, models evaluated on datasets with different sequence length distributions may produce substantially different exact match scores even when their underlying token-level performance is similar.

Span-level evaluation measures the correctness of contiguous groups of tokens that collectively represent meaningful linguistic units. Examples include noun phrases, named entities, temporal expressions, and domain-specific terminology. Unlike token-level evaluation, span-level evaluation considers whether the model correctly identifies the complete boundaries and, when applicable, the semantic category of each extracted linguistic structure.

Strict span-level matching requires the predicted span to have exactly the same starting position, ending position, and category as the corresponding reference span. A prediction containing an additional token or omitting part of the reference span is considered incorrect. This approach provides a rigorous measurement of extraction quality when precise linguistic boundaries are essential for subsequent computational operations.

Span-level precision measures the proportion of predicted spans that correctly match reference spans, while span-level recall measures the proportion of reference spans successfully identified by the model. Span-level F1-score combines these measurements into a unified indicator. These metrics are widely used in structured information extraction because they directly evaluate complete linguistic units rather than isolated token assignments.

Partial span matching provides supplementary evaluation by recognizing predictions that overlap with reference spans without satisfying strict boundary requirements. Overlap-based measurements can quantify the degree of correspondence between predicted and reference token ranges. Such measurements help distinguish completely incorrect predictions from partially correct extractions, although their matching rules must be explicitly defined.

Intersection over Union, commonly abbreviated as IoU, can be adapted to sequence spans by dividing the number of overlapping token positions by the total number of positions contained within their union. An overlap threshold may then determine whether a predicted span qualifies as a match. Consistent category requirements and one-to-one matching procedures are necessary to prevent duplicate predictions from inflating evaluation scores.

Boundary-level evaluation separately examines the accuracy of predicted starting and ending positions within linguistic spans. This approach helps determine whether extraction failures arise from incorrect span initiation, premature termination, excessive extension, or incorrect category assignment. Boundary analysis is especially valuable when refining annotation guidelines and improving contextual representation within sequence labeling models.

Sequence labeling frequently employs structured annotation schemes such as BIO, IOB2, BIOES, and BILOU. These schemes encode whether tokens represent the beginning, interior, ending, or entirety of a linguistic span, or occur outside any annotated structure. The selected annotation scheme influences how predicted sequences are interpreted and how span-level evaluation procedures reconstruct meaningful linguistic units.

The BIO scheme commonly uses B to represent the beginning of a span, I to represent its interior, and O to represent tokens outside annotated spans. BIOES and BILOU introduce additional labels for span endings and single-token spans. These more explicit boundary representations can support structured decoding, but evaluation must apply consistent interpretation rules to both reference and predicted label sequences.

Invalid label transitions can occur when predicted sequences violate the structural requirements of the selected annotation scheme. For example, an interior label may appear without a compatible preceding beginning or interior label. Evaluators must define whether such transitions are rejected, corrected, or interpreted according to a standardized recovery procedure, because these decisions can influence reconstructed spans and reported performance.

Modern sequence labeling systems frequently employ subword tokenization, which divides words into smaller computational units. Reference annotations may nevertheless be defined at the original word level. Evaluation must therefore establish a consistent alignment strategy between subword predictions and word-level labels, including whether predictions are aggregated or derived from designated subword positions before calculating metrics.

Padding tokens, special control tokens, and ignored annotation positions must be excluded from evaluation unless they explicitly belong to the defined prediction task. Including such positions can artificially increase accuracy or distort category-specific measurements. Evaluation masks provide a systematic mechanism for identifying valid positions and ensuring that metrics reflect meaningful linguistic predictions rather than computational formatting artifacts.

Reliable sequence labeling evaluation also requires appropriate treatment of annotation ambiguity and linguistic variation. Different annotators may disagree about phrase boundaries, grammatical categories, or the interpretation of specialized terminology. Inter-annotator agreement, annotation consistency checks, and documented labeling guidelines help establish the reliability of reference sequences and clarify the practical limits of measured model performance.

Error analysis provides additional insights by examining incorrect label transitions, missed spans, fragmented structures, merged spans, boundary deviations, and category confusion. These errors may arise from insufficient contextual information, unfamiliar vocabulary, ambiguous syntax, or inadequate training examples. Distinguishing different error types enables more targeted improvements to model architecture, training data, and structured decoding procedures.

Practical sequence labeling benchmarks should report complementary metrics across sequence lengths, span lengths, label categories, languages, and application domains. Reproducible evaluation requires documenting tokenization methods, annotation schemes, ignored labels, matching criteria, and averaging strategies. Statistical uncertainty should also be considered when comparing models, particularly for rare categories and limited evaluation datasets.

Ultimately, effective sequence labeling evaluation requires integrating token-level measurements, sequence-level exact match, span-level precision and recall, boundary analysis, and structural consistency assessment. No individual metric can fully characterize both local labeling accuracy and complete linguistic structure. A multidimensional evaluation framework establishes a reliable foundation for model selection, structured information extraction, and subsequent named entity recognition evaluation.

시퀀스 라벨링 평가 지표(Sequence Labeling Metrics)는 순서가 있는 언어 시퀀스(Ordered Linguistic Sequence) 내부의 개별 요소에 라벨을 할당하는 자연어 처리(Natural Language Processing, NLP) 시스템을 평가하기 위한 정량적 측정 수단을 제공한다. 일반적으로 전체 문서나 문장에 하나의 범주를 생성하는 기존의 텍스트 분류(Text Classification)와 달리, 시퀀스 라벨링은 토큰(Token), 언어적 경계(Linguistic Boundary), 문맥 정보(Contextual Information) 사이의 관계를 보존하는 구조화된 예측(Structured Prediction)을 생성한다.

시퀀스 라벨링(Sequence Labeling)은 품사 태깅(Part-of-Speech Tagging), 개체명 인식(Named Entity Recognition), 구문 청킹(Syntactic Chunking), 형태소 분석(Morphological Analysis), 슬롯 채우기(Slot Filling), 정보 추출(Information Extraction)에 널리 활용된다. 각 응용 분야에서는 입력 시퀀스 내부의 특정 위치에서 의미 있는 언어적 특성을 식별해야 한다. 따라서 평가 과정에서는 개별 라벨의 정확성뿐만 아니라 결과로 생성된 라벨 시퀀스(Label Sequence)가 의도된 언어 구조(Linguistic Structure)를 정확하게 표현하는지도 판단해야 한다.

기본적인 평가 과정은 예측 라벨 시퀀스(Predicted Label Sequence)를 해당 참조 시퀀스(Reference Sequence)와 비교하는 것으로 구성된다. 각 참조 라벨(Reference Label)은 특정 토큰 또는 시퀀스 요소와 관련된 주석이 지정된 언어적 특성(Annotated Linguistic Property)을 나타낸다. 신뢰할 수 있는 평가를 위해서는 일관된 토큰화(Tokenization), 정확한 참조 주석(Reference Annotation), 표준화된 라벨 정의(Label Definition), 예측 출력과 참조 시퀀스 사이의 정밀한 정렬(Alignment)이 필요하다.

토큰 수준 정확도(Token-level Accuracy)는 시퀀스 라벨링 평가를 위한 가장 단순한 평가 지표 중 하나이다. 전체 평가 대상 토큰 수에 대한 올바른 라벨이 할당된 개별 토큰의 비율을 측정한다. 이 지표는 라벨링 성능(Labeling Performance)에 대한 직관적인 개요를 제공하며, 각 토큰에 일반적으로 독립적인 범주형 주석(Categorical Annotation)이 할당되는 품사 태깅(Part-of-Speech Tagging)과 같은 작업에서 특히 유용하다.

그러나 토큰 수준 정확도(Token-level Accuracy)가 반드시 완전한 언어 구조의 정확성을 반영하는 것은 아니다. 시퀀스 라벨링 모델은 문장 내부의 대부분의 토큰을 정확하게 분류하면서도 중요한 구(Phrase)의 경계를 잘못 식별할 수 있다. 따라서 높은 토큰 수준 정확도와 낮은 정보 추출 성능이 동시에 나타날 수 있으며, 특히 완전하고 구조적으로 일관된 정보 추출(Structurally Consistent Information Extraction)이 필요한 응용 분야에서 이러한 문제가 중요하게 작용한다.

클래스 불균형(Class Imbalance)은 특정 시퀀스 라벨(Sequence Label)이 다른 라벨보다 훨씬 빈번하게 나타나기 때문에 추가적인 평가 문제를 발생시킨다. 개체명 인식(Named Entity Recognition)과 구문 청킹(Syntactic Chunking)에서는 일반적으로 O로 표현되는 외부 라벨(Outside Label)이 데이터셋의 대부분을 차지할 수 있다. 대부분의 토큰에 이러한 라벨을 예측하는 모델은 의미 있는 개체, 구 또는 특수한 언어 구조를 식별하지 못하면서도 상대적으로 높은 정확도를 달성할 수 있다.

토큰 수준 정밀도(Token-level Precision)는 특정 범주에 속한다고 예측된 토큰 중 실제로 해당 범주에 속하는 토큰의 비율을 측정한다. 토큰 수준 재현율(Token-level Recall)은 해당 범주에 속하는 참조 토큰 중 성공적으로 식별된 토큰의 비율을 측정한다. 이러한 평가 지표는 잘못된 라벨 할당(Incorrect Label Assignment)과 누락된 언어적 요소(Missed Linguistic Element)에 관한 상호 보완적인 정보를 제공하며, 종합 정확도(Aggregate Accuracy)만을 사용하는 것보다 더욱 상세한 평가를 가능하게 한다.

토큰 수준 F1 점수(Token-level F1-score)는 정밀도(Precision)와 재현율(Recall)을 조화 평균(Harmonic Mean)을 통해 결합한다. 이 지표는 시퀀스 라벨링 범주가 불균형한 분포(Imbalanced Distribution)를 나타내거나 거짓 양성(False Positive)과 거짓 음성(False Negative)이 유사한 중요도를 갖는 경우 특히 유용하다. 범주별 F1 점수(Category-specific F1-score)는 모델이 드물게 등장하는 라벨과 관련된 특성을 포함하여 서로 다른 언어적 특성을 일관되게 인식하는지 보여준다.

마이크로 평균 평가(Micro-averaged Evaluation)는 정밀도, 재현율, F1 점수를 계산하기 전에 선택된 라벨 범주 전체의 참 양성(True Positive), 거짓 양성(False Positive), 거짓 음성(False Negative)을 합산한다. 이러한 접근 방식은 평가 대상 토큰의 전체적인 분포를 반영하며, 빈번하게 등장하는 라벨에 더 큰 영향력을 부여한다. 지배적인 범주(Dominant Category)가 포함되는 경우 해당 범주의 우수한 성능이 출현 빈도는 낮지만 운영상 중요한 라벨의 취약점을 가릴 수 있다.

매크로 평균 평가(Macro-averaged Evaluation)는 선택된 각 라벨 범주에 대한 정밀도, 재현율 또는 F1 점수를 독립적으로 계산한 후 그 결과를 평균한다. 각 평가 대상 범주는 데이터셋 내부의 출현 빈도와 관계없이 동일하게 기여한다. 따라서 매크로 평균(Macro Averaging)은 시퀀스 라벨링 모델이 일반적인 문법 범주(Grammatical Category)와 희소한 언어 구조(Rare Linguistic Structure) 전반에서 균형 잡힌 성능을 제공하는지 식별하는 데 유용하다.

가중 평균(Weighted Averaging)은 각 범주와 관련된 참조 토큰 수에 따라 범주별 평가 지표를 결합한다. 이러한 접근 방식은 개별 라벨 측정값에서 얻은 정보를 유지하면서 범주 분포(Category Distribution)를 반영한다. 그러나 가중 평균 결과 역시 소수 범주(Minority Category)의 낮은 성능을 가릴 수 있으므로, 범주별 평가 결과 보고(Per-category Reporting)는 중요한 보완적 평가 방법이 된다.

시퀀스 수준 정확 일치(Sequence-level Exact Match)는 전체 예측 라벨 시퀀스가 어떠한 오류도 없이 해당 참조 시퀀스와 일치하는지를 평가한다. 모든 평가 대상 토큰에 기대되는 라벨이 할당된 경우에만 해당 시퀀스를 올바른 것으로 판단한다. 이러한 엄격한 평가 지표는 후속 처리(Downstream Processing) 또는 자동화된 정보 추출(Automated Information Extraction)이 신뢰성 있게 진행되기 전에 완전한 구조적 정확성(Structural Correctness)이 요구되는 응용 분야에서 특히 중요하다.

시퀀스 수준 정확 일치(Sequence-level Exact Match)의 해석은 시퀀스 길이(Sequence Length)에 크게 의존한다. 긴 문장과 문서는 라벨링 오류가 발생할 가능성이 있는 위치를 더 많이 포함하므로 완전한 일치를 달성하기가 어렵다. 따라서 서로 다른 시퀀스 길이 분포(Sequence Length Distribution)를 가진 데이터셋에서 평가된 모델은 기본적인 토큰 수준 성능(Token-level Performance)이 유사하더라도 상당히 다른 정확 일치 점수(Exact Match Score)를 나타낼 수 있다.

범위 수준 평가(Span-level Evaluation)는 의미 있는 언어 단위(Linguistic Unit)를 집합적으로 구성하는 연속적인 토큰 그룹의 정확성을 측정한다. 대표적인 사례에는 명사구(Noun Phrase), 명명된 개체(Named Entity), 시간 표현(Temporal Expression), 도메인 특화 용어(Domain-specific Terminology)가 포함된다. 토큰 수준 평가와 달리 범위 수준 평가는 모델이 추출된 각 언어 구조의 전체 경계(Complete Boundary)와 필요한 경우 의미적 범주(Semantic Category)를 정확하게 식별하는지 고려한다.

엄격한 범위 수준 일치(Strict Span-level Matching)는 예측 범위의 시작 위치(Starting Position), 종료 위치(Ending Position), 범주(Category)가 해당 참조 범위(Reference Span)와 정확하게 일치하도록 요구한다. 추가적인 토큰을 포함하거나 참조 범위의 일부를 누락한 예측은 잘못된 것으로 판단한다. 이러한 접근 방식은 정확한 언어적 경계가 이후의 컴퓨팅 작업(Computational Operation)에 필수적인 경우 정보 추출 품질(Extraction Quality)을 엄격하게 측정하는 수단을 제공한다.

범위 수준 정밀도(Span-level Precision)는 예측된 범위 중 참조 범위와 정확하게 일치하는 범위의 비율을 측정하며, 범위 수준 재현율(Span-level Recall)은 모델에 의해 성공적으로 식별된 참조 범위의 비율을 측정한다. 범위 수준 F1 점수(Span-level F1-score)는 이러한 측정값을 하나의 통합 지표로 결합한다. 이러한 평가 지표는 개별 토큰 할당이 아닌 완전한 언어 단위를 직접 평가하기 때문에 구조화된 정보 추출(Structured Information Extraction)에서 널리 활용된다.

부분 범위 일치(Partial Span Matching)는 엄격한 경계 요구사항을 충족하지 못하더라도 참조 범위와 중복되는 예측을 인식함으로써 보완적인 평가를 제공한다. 중복 기반 측정(Overlap-based Measurement)은 예측된 토큰 범위와 참조 토큰 범위 사이의 일치 정도를 정량화할 수 있다. 이러한 측정 방식은 완전히 잘못된 예측과 부분적으로 정확한 추출(Partially Correct Extraction)을 구분하는 데 도움이 되지만, 적용되는 일치 규칙(Matching Rule)을 명확하게 정의해야 한다.

교집합 대 합집합 비율(Intersection over Union, IoU)은 중복되는 토큰 위치의 수를 두 범위의 합집합에 포함된 전체 위치의 수로 나누는 방식으로 시퀀스 범위(Sequence Span)에 적용할 수 있다. 이후 중복 임계값(Overlap Threshold)을 사용하여 예측 범위가 일치 조건을 충족하는지 판단할 수 있다. 중복 예측(Duplicate Prediction)이 평가 점수를 인위적으로 높이는 것을 방지하려면 일관된 범주 요구사항(Category Requirement)과 일대일 매칭 절차(One-to-One Matching Procedure)가 필요하다.

경계 수준 평가(Boundary-level Evaluation)는 언어 범위 내부에서 예측된 시작 위치와 종료 위치의 정확성을 개별적으로 검토한다. 이러한 접근 방식은 정보 추출 실패가 잘못된 범위 시작(Incorrect Span Initiation), 조기 종료(Premature Termination), 과도한 범위 확장(Excessive Extension), 잘못된 범주 할당(Incorrect Category Assignment) 중 어떤 원인에서 발생하는지 판단하는 데 도움이 된다. 경계 분석(Boundary Analysis)은 주석 지침을 개선하고 시퀀스 라벨링 모델 내부의 문맥적 표현(Contextual Representation)을 향상시키는 데 특히 유용하다.

시퀀스 라벨링은 BIO, IOB2, BIOES, BILOU와 같은 구조화된 주석 체계(Structured Annotation Scheme)를 자주 활용한다. 이러한 체계는 토큰이 언어 범위의 시작(Beginning), 내부(Interior), 종료(Ending), 전체(Entirety)를 나타내는지 또는 주석이 지정된 구조의 외부(Outside)에 존재하는지를 인코딩한다. 선택된 주석 체계는 예측 시퀀스가 해석되는 방식과 범위 수준 평가 절차가 의미 있는 언어 단위를 재구성하는 방식에 영향을 미친다.

BIO 체계(BIO Scheme)는 일반적으로 B를 범위의 시작(Beginning), I를 범위의 내부(Inside), O를 주석 범위의 외부(Outside)를 나타내는 데 사용한다. BIOES와 BILOU는 범위의 종료와 단일 토큰 범위(Single-token Span)를 위한 추가적인 라벨을 도입한다. 이러한 더욱 명시적인 경계 표현(Boundary Representation)은 구조화된 디코딩(Structured Decoding)을 지원할 수 있지만, 평가 과정에서는 참조 라벨 시퀀스와 예측 라벨 시퀀스 모두에 일관된 해석 규칙(Interpretation Rule)을 적용해야 한다.

유효하지 않은 라벨 전이(Invalid Label Transition)는 예측 시퀀스가 선택된 주석 체계의 구조적 요구사항(Structural Requirement)을 위반하는 경우 발생할 수 있다. 예를 들어, 호환되는 시작 라벨이나 내부 라벨이 앞에 존재하지 않는 상태에서 내부 라벨이 나타날 수 있다. 이러한 전이를 거부할지, 수정할지 또는 표준화된 복구 절차(Standardized Recovery Procedure)에 따라 해석할지를 평가자가 정의해야 한다. 이러한 결정은 재구성된 범위(Reconstructed Span)와 보고되는 성능에 영향을 미칠 수 있기 때문이다.

현대적인 시퀀스 라벨링 시스템은 단어를 더 작은 계산 단위로 분할하는 서브워드 토큰화(Subword Tokenization)를 자주 활용한다. 그러나 참조 주석은 원래의 단어 수준(Word-level)에서 정의될 수 있다. 따라서 평가 과정에서는 서브워드 예측(Subword Prediction)과 단어 수준 라벨(Word-level Label) 사이의 일관된 정렬 전략(Alignment Strategy)을 수립해야 한다. 여기에는 평가 지표를 계산하기 전에 예측을 통합할지 또는 지정된 서브워드 위치에서 예측을 추출할지에 대한 결정이 포함된다.

패딩 토큰(Padding Token), 특수 제어 토큰(Special Control Token), 평가에서 무시하도록 지정된 주석 위치(Ignored Annotation Position)는 명시적으로 정의된 예측 작업에 포함되지 않는 한 평가 대상에서 제외해야 한다. 이러한 위치를 포함하면 정확도가 인위적으로 높아지거나 범주별 측정값이 왜곡될 수 있다. 평가 마스크(Evaluation Mask)는 유효한 위치(Valid Position)를 식별하고 평가 지표가 계산 형식상의 인공적 요소(Computational Formatting Artifact)가 아닌 의미 있는 언어적 예측을 반영하도록 하는 체계적인 수단을 제공한다.

신뢰할 수 있는 시퀀스 라벨링 평가를 위해서는 주석 모호성(Annotation Ambiguity)과 언어적 다양성(Linguistic Variation)도 적절하게 처리해야 한다. 서로 다른 주석자(Annotator)는 구의 경계, 문법 범주 또는 전문 용어의 해석에 대해 서로 다른 판단을 내릴 수 있다. 주석자 간 일치도(Inter-annotator Agreement), 주석 일관성 검사(Annotation Consistency Check), 문서화된 라벨링 지침(Labeling Guidelines)은 참조 시퀀스의 신뢰성을 확립하고 측정된 모델 성능의 실질적인 한계를 명확하게 하는 데 도움이 된다.

오류 분석(Error Analysis)은 잘못된 라벨 전이(Incorrect Label Transition), 누락된 범위(Missed Span), 단편화된 구조(Fragmented Structure), 병합된 범위(Merged Span), 경계 편차(Boundary Deviation), 범주 혼동(Category Confusion)을 검토함으로써 추가적인 정보를 제공한다. 이러한 오류는 불충분한 문맥 정보, 익숙하지 않은 어휘, 모호한 구문(Ambiguous Syntax), 불충분한 학습 사례로 인해 발생할 수 있다. 서로 다른 오류 유형을 구분하면 모델 아키텍처(Model Architecture), 학습 데이터(Training Data), 구조화된 디코딩 절차(Structured Decoding Procedure)를 더욱 효과적으로 개선할 수 있다.

실질적인 시퀀스 라벨링 벤치마크(Sequence Labeling Benchmark)는 시퀀스 길이, 범위 길이(Span Length), 라벨 범주, 언어, 응용 도메인(Application Domain)에 걸쳐 상호 보완적인 평가 지표를 보고해야 한다. 재현 가능한 평가(Reproducible Evaluation)를 위해서는 토큰화 방식(Tokenization Method), 주석 체계(Annotation Scheme), 제외된 라벨(Ignored Label), 일치 기준(Matching Criteria), 평균화 전략(Averaging Strategy)을 문서화해야 한다. 또한 모델을 비교할 때, 특히 희소 범주와 제한된 평가 데이터셋에서는 통계적 불확실성(Statistical Uncertainty)을 고려해야 한다.

궁극적으로 효과적인 시퀀스 라벨링 평가는 토큰 수준 측정(Token-level Measurement), 시퀀스 수준 정확 일치(Sequence-level Exact Match), 범위 수준 정밀도와 재현율(Span-level Precision and Recall), 경계 분석(Boundary Analysis), 구조적 일관성 평가(Structural Consistency Assessment)를 통합하는 과정이 필요하다. 어떠한 단일 평가 지표도 국소적인 라벨링 정확성(Local Labeling Accuracy)과 완전한 언어 구조를 모두 충분히 표현할 수는 없다. 다차원적 평가 프레임워크(Multidimensional Evaluation Framework)는 신뢰할 수 있는 모델 선택(Model Selection), 구조화된 정보 추출(Structured Information Extraction), 이후의 개체명 인식 평가(Named Entity Recognition Evaluation)를 위한 기반을 구축한다.

## 05.03 NER Evaluation [w/Code]

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

Named Entity Recognition (NER) evaluation is the systematic process of measuring the ability of natural language processing systems to identify and classify meaningful entities within textual inputs. These entities may include persons, organizations, geographical locations, dates, monetary values, product names, technical identifiers, and domain-specific concepts. Evaluation must consider both the accuracy of entity boundaries and the correctness of assigned semantic categories.

Named entity recognition differs from conventional text classification because its predictions consist of structured textual spans rather than independent document-level categories. A model must determine where an entity begins, where it ends, and which entity type it represents. Consequently, evaluation procedures must account for boundary identification, semantic classification, structural consistency, and the relationship between predicted entities and reference annotations.

The fundamental evaluation process involves comparing predicted entities against ground truth entities contained within an annotated evaluation dataset. Each reference entity is typically represented by its starting position, ending position, and entity category. Reliable evaluation requires consistent annotation guidelines, accurate reference labels, standardized entity definitions, and precise alignment between model predictions and the original textual inputs.

Entity annotation schemes provide standardized mechanisms for representing named entities within token sequences. Common approaches include BIO, IOB2, BIOES, and BILOU, which encode entity boundaries and categories through structured token labels. These schemes enable sequence labeling models to generate entity predictions, but evaluation procedures must reconstruct complete entity spans before calculating entity-level performance metrics.

Token-level evaluation measures the correctness of individual token labels within an annotated sequence. Metrics such as token-level accuracy, precision, recall, and F1-score provide useful information about local classification performance. However, correct classification of individual tokens does not necessarily indicate successful recognition of complete entities, particularly when named entities contain multiple words or complex linguistic structures.

The limitations of token-level accuracy become especially apparent when non-entity tokens dominate the evaluation dataset. A model that assigns the outside label to most tokens may achieve high accuracy despite failing to identify important named entities. Consequently, entity-level precision, recall, and F1-score are generally preferred as primary evaluation metrics for measuring practical named entity recognition performance.

Strict entity-level evaluation requires a predicted entity to match the corresponding reference entity in both its textual boundaries and semantic category. A prediction is considered a true positive only when its starting position, ending position, and entity type are identical to those of the reference annotation. This approach provides a rigorous measurement of recognition quality and supports standardized comparisons between NER systems.

Entity-level precision measures the proportion of predicted entities that correctly match reference entities. It is calculated as TP / (TP + FP), where TP represents correctly recognized entities and FP represents incorrectly predicted entities. High precision indicates that the entities extracted by the model are generally reliable, reducing the amount of incorrect information introduced into downstream applications.

Entity-level recall measures the proportion of reference entities successfully identified by the model. It is calculated as TP / (TP + FN), where FN represents reference entities that have not been correctly recognized. High recall is particularly important in applications where missing relevant information may cause significant operational consequences, such as medical document processing, compliance monitoring, and industrial information extraction.

The entity-level F1-score combines precision and recall through their harmonic mean, expressed as F1 = 2 × Precision × Recall / (Precision + Recall). This metric provides a balanced measurement of recognition performance by penalizing substantial differences between precision and recall. It is widely employed as a primary benchmark metric because it evaluates both the reliability and completeness of extracted entities.

For example, suppose an evaluation dataset contains 100 reference entities and a model generates 90 entity predictions, of which 80 satisfy strict matching requirements. The evaluation produces 80 true positives, 10 false positives, and 20 false negatives. Precision is approximately 88.89 percent, recall is 80 percent, and the resulting F1-score is approximately 84.21 percent, demonstrating the complementary interpretation of these metrics.

Boundary errors occur when a model identifies the correct general entity region but predicts incorrect starting or ending positions. For example, a reference organization named New York University may be incorrectly recognized as New York. Under strict entity-level evaluation, this prediction produces a false positive and a false negative because the predicted boundaries do not match the complete reference entity.

Entity classification errors occur when a model correctly identifies the boundaries of an entity but assigns an incorrect semantic category. For example, an organization name may be incorrectly classified as a geographical location. Strict evaluation treats this prediction as both an incorrect predicted entity and a missed reference entity, emphasizing that successful recognition requires accurate localization and semantic classification.

Partial matching evaluation provides supplementary information by recognizing predicted entities that overlap with reference entities without satisfying strict matching requirements. This approach is particularly useful for analyzing boundary errors and incomplete extractions. However, partial matching scores must be reported separately from strict evaluation scores because different matching criteria can produce substantially different performance measurements.

Overlap-based evaluation may employ Intersection over Union (IoU) to quantify the correspondence between predicted and reference entity spans. The metric divides the number of overlapping token or character positions by the number of positions contained within their union. A predefined overlap threshold can determine whether a prediction qualifies as a partial match, provided that category requirements and matching procedures are consistently applied.

Entity matching procedures must prevent multiple predicted entities from receiving credit for matching the same reference entity. One-to-one matching ensures that each reference entity and predicted entity participates in at most one successful match. This requirement becomes especially important when partial matching, overlapping entities, or multiple candidate predictions are permitted within the evaluation framework.

Boundary-only evaluation measures whether predicted entity spans correspond to reference boundaries without considering their semantic categories. Comparing boundary-only performance with strict entity-level performance helps isolate classification errors from localization errors. This distinction provides useful diagnostic information when determining whether model improvements should focus on span detection or semantic representation.

Micro-averaged NER evaluation aggregates true positives, false positives, and false negatives across all evaluated entity categories before calculating precision, recall, and F1-score. This approach reflects overall recognition performance across the dataset and is widely used in standardized NER benchmarks. However, frequently occurring entity categories generally exert greater influence on the resulting aggregate measurements.

Macro-averaged evaluation calculates entity-level metrics independently for each entity category and subsequently averages the results. Each category contributes equally regardless of its frequency within the evaluation dataset. Macro-averaged F1-score is particularly valuable when evaluating specialized NER systems that must recognize rare but operationally important entities alongside more frequently occurring categories.

Weighted averaging combines category-specific metrics according to the number of reference entities associated with each category. This approach incorporates the observed entity distribution while retaining information derived from individual category measurements. Nevertheless, strong recognition performance on dominant categories may conceal weaknesses in minority categories, making entity-specific performance reporting an important complementary practice.

Named entity recognition datasets frequently exhibit substantial differences in entity frequency, entity length, and contextual complexity. Common person or location names may appear frequently, while specialized equipment identifiers, chemical compounds, or technical terminology may occur rarely. Evaluation should therefore examine performance across entity categories, frequency groups, and linguistic characteristics rather than relying exclusively on aggregate scores.

Entity length represents another important evaluation dimension because longer entities introduce additional opportunities for boundary errors. Single-token entities are generally easier to delimit than multi-token entities containing modifiers, abbreviations, or complex organizational names. Reporting recognition performance across different entity lengths helps identify weaknesses in contextual understanding and the preservation of complete linguistic structures.

Nested named entity recognition introduces additional evaluation complexity because one entity may be contained within another entity. For example, a geographical location may appear inside the name of an organization. Conventional flat sequence labeling schemes cannot always represent these structures adequately, requiring evaluation procedures that support multiple entity spans associated with overlapping textual positions.

Discontinuous named entities consist of multiple nonadjacent textual segments that collectively represent a single semantic entity. Evaluating these structures requires comparing complete sets of component spans rather than simple contiguous boundaries. Strict matching may require every component span and the associated entity category to match the reference annotation, making evaluation dependent on clearly defined structural representations.

Modern NER systems frequently utilize subword tokenization, which divides words into smaller computational units. Reference annotations, however, may be defined at the word or character level. Evaluation must establish consistent mappings between subword predictions and original textual positions to ensure that tokenization differences do not introduce artificial boundary errors or distort reported recognition performance.

Character-level span representations provide a useful alternative when evaluating models that employ different tokenization strategies. Entities can be represented through starting and ending character offsets within the original text. Consistent offset conventions, Unicode normalization, whitespace handling, and punctuation processing are essential because even minor preprocessing differences may alter entity boundaries and affect strict matching results.

Standardized evaluation frameworks such as the CoNLL evaluation protocol commonly calculate entity-level precision, recall, and F1-score from structured token annotations. Software libraries such as seqeval provide practical implementations for evaluating sequence labeling and named entity recognition predictions. Reliable benchmarking requires documenting the selected annotation scheme, evaluation mode, library version, and handling of invalid label transitions.

Human annotation quality directly influences the reliability of named entity recognition evaluation. Annotators may disagree about entity boundaries, semantic categories, abbreviations, or whether particular expressions qualify as named entities. Inter-annotator agreement measurements, annotation reviews, and clearly documented entity definitions help establish trustworthy reference datasets and identify limitations arising from ambiguous linguistic interpretations.

Domain-specific NER evaluation requires entity definitions and performance criteria aligned with operational requirements. Medical systems may recognize diseases, medications, and clinical procedures, while industrial systems may identify equipment identifiers, component names, maintenance events, and failure descriptions. Evaluation should reflect the importance of each entity category and the consequences of incorrect or incomplete information extraction.

Systematic error analysis complements quantitative NER metrics by examining missed entities, spurious predictions, boundary deviations, category confusion, fragmented entities, and incorrectly merged spans. These errors may originate from unfamiliar vocabulary, insufficient contextual information, annotation inconsistency, or domain distribution shifts. Identifying recurring failure patterns supports targeted improvements in training data, model architecture, and decoding strategies.

Ultimately, effective named entity recognition evaluation requires integrating strict entity-level metrics, partial matching analysis, category-specific reporting, boundary assessment, and systematic error diagnosis. No individual measurement can fully characterize recognition accuracy across diverse linguistic structures and operational environments. A multidimensional evaluation framework establishes a reliable foundation for model selection, reproducible benchmarking, and downstream natural language processing applications.

개체명 인식 평가(Named Entity Recognition Evaluation, NER Evaluation)는 자연어 처리(Natural Language Processing, NLP) 시스템이 텍스트 입력에서 의미 있는 개체를 식별하고 분류하는 능력을 체계적으로 측정하는 과정이다. 이러한 개체에는 사람, 조직, 지리적 위치, 날짜, 금액, 제품명, 기술 식별자(Technical Identifier), 도메인 특화 개념(Domain-specific Concept)이 포함될 수 있다. 평가 과정에서는 개체 경계(Entity Boundary)의 정확성과 할당된 의미적 범주(Semantic Category)의 정확성을 모두 고려해야 한다.

개체명 인식(Named Entity Recognition)은 예측 결과가 독립적인 문서 수준 범주가 아닌 구조화된 텍스트 범위(Structured Textual Span)로 구성된다는 점에서 기존의 텍스트 분류(Text Classification)와 차이가 있다. 모델은 개체가 어디에서 시작하고 종료되는지, 그리고 어떤 개체 유형(Entity Type)을 나타내는지 판단해야 한다. 따라서 평가 절차에서는 경계 식별(Boundary Identification), 의미적 분류(Semantic Classification), 구조적 일관성(Structural Consistency), 예측 개체와 참조 주석 사이의 관계를 고려해야 한다.

기본적인 평가 과정은 예측 개체(Predicted Entity)를 주석이 지정된 평가 데이터셋(Annotated Evaluation Dataset)에 포함된 실제 정답 개체(Ground Truth Entity)와 비교하는 것으로 구성된다. 각 참조 개체(Reference Entity)는 일반적으로 시작 위치(Starting Position), 종료 위치(Ending Position), 개체 범주(Entity Category)로 표현된다. 신뢰할 수 있는 평가를 위해서는 일관된 주석 지침(Annotation Guidelines), 정확한 참조 라벨(Reference Label), 표준화된 개체 정의(Entity Definition), 모델 예측과 원본 텍스트 입력 사이의 정밀한 정렬(Alignment)이 필요하다.

개체 주석 체계(Entity Annotation Scheme)는 토큰 시퀀스(Token Sequence) 내부에서 명명된 개체를 표현하기 위한 표준화된 수단을 제공한다. 대표적인 접근 방식에는 구조화된 토큰 라벨(Structured Token Label)을 통해 개체 경계와 범주를 인코딩하는 BIO, IOB2, BIOES, BILOU가 포함된다. 이러한 체계는 시퀀스 라벨링 모델(Sequence Labeling Model)이 개체 예측을 생성할 수 있도록 하지만, 평가 절차에서는 개체 수준 성능 지표(Entity-level Performance Metrics)를 계산하기 전에 완전한 개체 범위(Entity Span)를 재구성해야 한다.

토큰 수준 평가(Token-level Evaluation)는 주석이 지정된 시퀀스 내부의 개별 토큰 라벨(Token Label)의 정확성을 측정한다. 토큰 수준 정확도(Token-level Accuracy), 정밀도(Precision), 재현율(Recall), F1 점수(F1-score)와 같은 평가 지표는 국소적인 분류 성능(Local Classification Performance)에 관한 유용한 정보를 제공한다. 그러나 개별 토큰의 정확한 분류가 반드시 완전한 개체의 성공적인 인식을 의미하는 것은 아니며, 특히 명명된 개체가 여러 단어나 복잡한 언어 구조(Linguistic Structure)를 포함하는 경우 이러한 차이가 중요하게 나타난다.

토큰 수준 정확도(Token-level Accuracy)의 한계는 비개체 토큰(Non-entity Token)이 평가 데이터셋의 대부분을 차지하는 경우 특히 명확하게 나타난다. 대부분의 토큰에 외부 라벨(Outside Label)을 할당하는 모델은 중요한 명명된 개체를 식별하지 못하면서도 높은 정확도를 달성할 수 있다. 따라서 실질적인 개체명 인식 성능을 측정하기 위한 주요 평가 지표로는 일반적으로 개체 수준 정밀도(Entity-level Precision), 재현율(Recall), F1 점수(F1-score)가 선호된다.

엄격한 개체 수준 평가(Strict Entity-level Evaluation)는 예측 개체가 해당 참조 개체의 텍스트 경계(Textual Boundary)와 의미적 범주(Semantic Category) 모두에서 일치하도록 요구한다. 예측된 개체의 시작 위치, 종료 위치, 개체 유형이 참조 주석(Reference Annotation)과 동일한 경우에만 참 양성(True Positive, TP)으로 판단한다. 이러한 접근 방식은 인식 품질(Recognition Quality)을 엄격하게 측정하는 수단을 제공하며, 서로 다른 개체명 인식 시스템 사이의 표준화된 비교(Standardized Comparison)를 지원한다.

개체 수준 정밀도(Entity-level Precision)는 예측된 개체 중 참조 개체와 정확하게 일치하는 개체의 비율을 측정한다. 정밀도는 TP / (TP + FP)로 계산하며, 여기서 TP는 올바르게 인식된 개체를 나타내고 FP는 잘못 예측된 개체를 나타낸다. 높은 정밀도는 모델에 의해 추출된 개체가 일반적으로 높은 신뢰성을 가진다는 것을 의미하며, 후속 응용 시스템(Downstream Application)에 유입되는 잘못된 정보의 양을 감소시킨다.

개체 수준 재현율(Entity-level Recall)은 전체 참조 개체 중 모델에 의해 성공적으로 식별된 개체의 비율을 측정한다. 재현율은 TP / (TP + FN)으로 계산하며, 여기서 FN은 올바르게 인식되지 않은 참조 개체를 나타낸다. 높은 재현율은 관련 정보의 누락이 상당한 운영상 결과(Operational Consequences)를 발생시킬 수 있는 의료 문서 처리(Medical Document Processing), 규제 준수 모니터링(Compliance Monitoring), 산업 정보 추출(Industrial Information Extraction)과 같은 응용 분야에서 특히 중요하다.

개체 수준 F1 점수(Entity-level F1-score)는 정밀도와 재현율을 조화 평균(Harmonic Mean)을 통해 결합하며, F1 = 2 × Precision × Recall / (Precision + Recall)로 표현된다. 이 지표는 정밀도와 재현율 사이의 상당한 차이에 패널티를 부여함으로써 균형 잡힌 인식 성능 측정값을 제공한다. 추출된 개체의 신뢰성(Reliability)과 완전성(Completeness)을 모두 평가하기 때문에 주요 벤치마크 평가 지표(Benchmark Metric)로 널리 활용된다.

예를 들어, 평가 데이터셋에 100개의 참조 개체가 포함되어 있고 모델이 90개의 개체를 예측했으며, 이 중 80개가 엄격한 일치 요구사항(Strict Matching Requirement)을 충족한다고 가정할 수 있다. 평가 결과는 80개의 참 양성(True Positive), 10개의 거짓 양성(False Positive), 20개의 거짓 음성(False Negative)으로 구성된다. 정밀도는 약 88.89%, 재현율은 80%, 최종 F1 점수는 약 84.21%가 되며, 이러한 결과는 각 평가 지표가 상호 보완적으로 해석될 수 있음을 보여준다.

경계 오류(Boundary Error)는 모델이 개체의 전반적인 위치를 올바르게 식별했지만 시작 위치나 종료 위치를 잘못 예측하는 경우 발생한다. 예를 들어, New York University라는 참조 조직명이 New York으로 잘못 인식될 수 있다. 엄격한 개체 수준 평가에서는 예측된 경계가 완전한 참조 개체와 일치하지 않기 때문에 이러한 예측을 하나의 거짓 양성(False Positive)과 하나의 거짓 음성(False Negative)으로 처리한다.

개체 분류 오류(Entity Classification Error)는 모델이 개체의 경계를 정확하게 식별했지만 잘못된 의미적 범주를 할당하는 경우 발생한다. 예를 들어, 조직명(Organization Name)이 지리적 위치(Geographical Location)로 잘못 분류될 수 있다. 엄격한 평가에서는 이러한 예측을 잘못 예측된 개체와 누락된 참조 개체로 동시에 처리한다. 이는 성공적인 개체명 인식을 위해 정확한 위치 식별(Localization)과 의미적 분류(Semantic Classification)가 모두 필요하다는 점을 강조한다.

부분 일치 평가(Partial Matching Evaluation)는 엄격한 일치 요구사항을 충족하지 못하더라도 참조 개체와 중복되는 예측 개체를 인식함으로써 보완적인 정보를 제공한다. 이러한 접근 방식은 경계 오류(Boundary Error)와 불완전한 개체 추출(Incomplete Entity Extraction)을 분석하는 데 특히 유용하다. 그러나 서로 다른 일치 기준(Matching Criteria)은 상당히 다른 성능 측정 결과를 생성할 수 있으므로, 부분 일치 점수(Partial Matching Score)는 엄격한 평가 점수(Strict Evaluation Score)와 구분하여 보고해야 한다.

중복 기반 평가(Overlap-based Evaluation)는 예측 개체 범위와 참조 개체 범위 사이의 일치 정도를 정량화하기 위해 교집합 대 합집합 비율(Intersection over Union, IoU)을 활용할 수 있다. 이 지표는 중복되는 토큰 또는 문자 위치의 수를 두 범위의 합집합에 포함된 전체 위치의 수로 나누어 계산한다. 범주 요구사항과 매칭 절차(Matching Procedure)가 일관되게 적용되는 경우, 사전에 정의된 중복 임계값(Overlap Threshold)을 통해 예측 결과가 부분 일치 조건을 충족하는지 판단할 수 있다.

개체 매칭 절차(Entity Matching Procedure)는 여러 예측 개체가 동일한 참조 개체와 일치함으로써 중복된 평가 점수를 획득하는 것을 방지해야 한다. 일대일 매칭(One-to-One Matching)은 각 참조 개체와 예측 개체가 최대 한 번의 성공적인 매칭에만 참여하도록 보장한다. 이러한 요구사항은 평가 프레임워크(Evaluation Framework) 내부에서 부분 일치(Partial Matching), 중첩 개체(Overlapping Entity), 복수의 후보 예측(Multiple Candidate Predictions)이 허용되는 경우 특히 중요하다.

경계 전용 평가(Boundary-only Evaluation)는 의미적 범주를 고려하지 않고 예측 개체 범위가 참조 경계(Reference Boundary)와 일치하는지를 측정한다. 경계 전용 평가 성능과 엄격한 개체 수준 평가 성능을 비교하면 분류 오류(Classification Error)와 위치 식별 오류(Localization Error)를 구분하는 데 도움이 된다. 이러한 구분은 모델 개선의 초점을 범위 탐지(Span Detection) 또는 의미적 표현(Semantic Representation) 중 어디에 두어야 하는지 판단할 때 유용한 진단 정보를 제공한다.

마이크로 평균 개체명 인식 평가(Micro-averaged NER Evaluation)는 정밀도, 재현율, F1 점수를 계산하기 전에 모든 평가 대상 개체 범주의 참 양성, 거짓 양성, 거짓 음성을 합산한다. 이러한 접근 방식은 데이터셋 전체의 종합적인 인식 성능(Overall Recognition Performance)을 반영하며, 표준화된 개체명 인식 벤치마크(Standardized NER Benchmark)에서 널리 사용된다. 그러나 일반적으로 빈번하게 등장하는 개체 범주가 최종 종합 측정값(Aggregate Measurement)에 더 큰 영향을 미친다.

매크로 평균 평가(Macro-averaged Evaluation)는 각 개체 범주에 대한 개체 수준 평가 지표를 독립적으로 계산한 후 그 결과를 평균한다. 각 범주는 평가 데이터셋 내부의 출현 빈도와 관계없이 동일하게 기여한다. 매크로 평균 F1 점수(Macro-averaged F1-score)는 빈번하게 등장하는 범주뿐만 아니라 출현 빈도는 낮지만 운영상 중요한 개체도 인식해야 하는 특수 목적 개체명 인식 시스템(Specialized NER System)을 평가할 때 특히 유용하다.

가중 평균(Weighted Averaging)은 각 범주에 해당하는 참조 개체의 수에 따라 범주별 평가 지표를 결합한다. 이러한 접근 방식은 개별 범주 측정값에서 얻은 정보를 유지하면서 관측된 개체 분포(Entity Distribution)를 반영한다. 그럼에도 불구하고 지배적인 범주(Dominant Category)에서의 우수한 인식 성능이 소수 범주(Minority Category)의 취약점을 가릴 수 있으므로, 개체 범주별 성능 보고(Entity-specific Performance Reporting)는 중요한 보완적 평가 방법이 된다.

개체명 인식 데이터셋(NER Dataset)은 개체 출현 빈도(Entity Frequency), 개체 길이(Entity Length), 문맥적 복잡성(Contextual Complexity)에서 상당한 차이를 나타내는 경우가 많다. 일반적인 사람 이름이나 지명은 빈번하게 등장할 수 있지만, 특수 장비 식별자(Specialized Equipment Identifier), 화학 화합물(Chemical Compound), 기술 용어(Technical Terminology)는 드물게 등장할 수 있다. 따라서 평가 과정에서는 종합 점수에만 의존하지 않고 개체 범주, 출현 빈도 그룹(Frequency Group), 언어적 특성(Linguistic Characteristics)에 따른 성능을 검토해야 한다.

개체 길이(Entity Length)는 긴 개체가 경계 오류를 발생시킬 수 있는 더 많은 가능성을 포함하기 때문에 또 다른 중요한 평가 차원(Evaluation Dimension)을 형성한다. 단일 토큰 개체(Single-token Entity)는 일반적으로 수식어(Modifier), 약어(Abbreviation), 복잡한 조직명을 포함하는 다중 토큰 개체(Multi-token Entity)보다 경계를 설정하기 쉽다. 서로 다른 개체 길이에 따른 인식 성능을 보고하면 문맥 이해(Contextual Understanding)와 완전한 언어 구조의 보존 측면에서 발생하는 취약점을 식별하는 데 도움이 된다.

중첩 개체명 인식(Nested Named Entity Recognition)은 하나의 개체가 다른 개체 내부에 포함될 수 있기 때문에 추가적인 평가 복잡성을 발생시킨다. 예를 들어, 지리적 위치가 조직명 내부에 포함될 수 있다. 기존의 평면 시퀀스 라벨링 체계(Flat Sequence Labeling Scheme)는 이러한 구조를 항상 적절하게 표현할 수 있는 것은 아니다. 따라서 서로 중첩되는 텍스트 위치(Overlapping Textual Position)와 관련된 복수의 개체 범위(Multiple Entity Spans)를 지원하는 평가 절차가 필요하다.

불연속 개체명(Discontinuous Named Entity)은 집합적으로 하나의 의미적 개체(Semantic Entity)를 표현하는 여러 비인접 텍스트 구간(Nonadjacent Textual Segment)으로 구성된다. 이러한 구조를 평가하려면 단순한 연속 경계(Contiguous Boundary)가 아닌 구성 범위(Component Span)의 전체 집합을 비교해야 한다. 엄격한 일치(Strict Matching)는 모든 구성 범위와 관련 개체 범주가 참조 주석과 일치하도록 요구할 수 있으므로, 평가 결과는 명확하게 정의된 구조적 표현(Structural Representation)에 의존한다.

현대적인 개체명 인식 시스템은 단어를 더 작은 계산 단위로 분할하는 서브워드 토큰화(Subword Tokenization)를 자주 활용한다. 그러나 참조 주석은 단어 수준(Word-level) 또는 문자 수준(Character-level)에서 정의될 수 있다. 따라서 평가 과정에서는 서브워드 예측(Subword Prediction)과 원본 텍스트 위치(Original Textual Position) 사이의 일관된 매핑(Mapping)을 확립해야 한다. 이를 통해 토큰화 방식의 차이가 인위적인 경계 오류를 발생시키거나 보고된 인식 성능을 왜곡하지 않도록 해야 한다.

문자 수준 범위 표현(Character-level Span Representation)은 서로 다른 토큰화 전략(Tokenization Strategy)을 사용하는 모델을 평가할 때 유용한 대안을 제공한다. 개체는 원본 텍스트 내부의 시작 문자 오프셋(Starting Character Offset)과 종료 문자 오프셋(Ending Character Offset)을 통해 표현할 수 있다. 일관된 오프셋 규칙(Offset Convention), 유니코드 정규화(Unicode Normalization), 공백 처리(Whitespace Handling), 문장부호 처리(Punctuation Processing)는 필수적이다. 사소한 전처리 차이도 개체 경계를 변경하고 엄격한 일치 평가 결과에 영향을 미칠 수 있기 때문이다.

CoNLL 평가 프로토콜(CoNLL Evaluation Protocol)과 같은 표준화된 평가 프레임워크(Standardized Evaluation Framework)는 일반적으로 구조화된 토큰 주석(Structured Token Annotation)을 기반으로 개체 수준 정밀도, 재현율, F1 점수를 계산한다. seqeval과 같은 소프트웨어 라이브러리(Software Library)는 시퀀스 라벨링과 개체명 인식 예측을 평가하기 위한 실질적인 구현 수단을 제공한다. 신뢰할 수 있는 벤치마킹을 위해서는 선택된 주석 체계(Annotation Scheme), 평가 모드(Evaluation Mode), 라이브러리 버전(Library Version), 유효하지 않은 라벨 전이(Invalid Label Transition)의 처리 방식을 문서화해야 한다.

인간 주석 품질(Human Annotation Quality)은 개체명 인식 평가의 신뢰성에 직접적인 영향을 미친다. 주석자(Annotator)는 개체 경계, 의미적 범주, 약어 또는 특정 표현이 명명된 개체로 인정될 수 있는지에 대해 서로 다른 판단을 내릴 수 있다. 주석자 간 일치도(Inter-annotator Agreement) 측정, 주석 검토(Annotation Review), 명확하게 문서화된 개체 정의(Entity Definition)는 신뢰할 수 있는 참조 데이터셋을 구축하고 모호한 언어적 해석(Ambiguous Linguistic Interpretation)에서 발생하는 한계를 식별하는 데 도움이 된다.

도메인 특화 개체명 인식 평가(Domain-specific NER Evaluation)는 운영 요구사항(Operational Requirements)에 부합하는 개체 정의와 성능 기준(Performance Criteria)을 필요로 한다. 의료 시스템(Medical System)은 질병, 의약품, 임상 절차(Clinical Procedure)를 인식할 수 있으며, 산업 시스템(Industrial System)은 장비 식별자(Equipment Identifier), 부품명(Component Name), 유지보수 이벤트(Maintenance Event), 고장 설명(Failure Description)을 식별할 수 있다. 평가 과정에서는 각 개체 범주의 중요성과 잘못되거나 불완전한 정보 추출이 발생시키는 결과를 반영해야 한다.

체계적인 오류 분석(Systematic Error Analysis)은 누락된 개체(Missed Entity), 잘못 생성된 예측(Spurious Prediction), 경계 편차(Boundary Deviation), 범주 혼동(Category Confusion), 단편화된 개체(Fragmented Entity), 잘못 병합된 범위(Incorrectly Merged Span)를 검토함으로써 정량적인 개체명 인식 평가 지표를 보완한다. 이러한 오류는 익숙하지 않은 어휘, 불충분한 문맥 정보, 주석 불일치(Annotation Inconsistency), 도메인 분포 변화(Domain Distribution Shift)에서 비롯될 수 있다. 반복적으로 발생하는 실패 패턴(Failure Pattern)을 식별하면 학습 데이터(Training Data), 모델 아키텍처(Model Architecture), 디코딩 전략(Decoding Strategy)을 더욱 효과적으로 개선할 수 있다.

궁극적으로 효과적인 개체명 인식 평가는 엄격한 개체 수준 평가 지표(Strict Entity-level Metrics), 부분 일치 분석(Partial Matching Analysis), 범주별 성능 보고(Category-specific Reporting), 경계 평가(Boundary Assessment), 체계적인 오류 진단(Systematic Error Diagnosis)을 통합하는 과정이 필요하다. 어떠한 단일 측정값도 다양한 언어 구조와 운영 환경(Operational Environment) 전반의 인식 정확성을 완전하게 표현할 수는 없다. 다차원적 평가 프레임워크(Multidimensional Evaluation Framework)는 신뢰할 수 있는 모델 선택(Model Selection), 재현 가능한 벤치마킹(Reproducible Benchmarking), 후속 자연어 처리 응용(Downstream NLP Application)을 위한 기반을 구축한다.

## 05.04 BLEU ROUGE METEOR [w/Code]

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

BLEU, ROUGE, and METEOR are established automatic evaluation metrics designed to measure the quality of generated natural language by comparing candidate outputs against human-written reference texts. These metrics are widely employed in machine translation, text summarization, question answering, and other language generation tasks. Each metric emphasizes different aspects of textual correspondence, including lexical precision, information coverage, word alignment, and sequence consistency.

Evaluating generated natural language presents challenges that differ substantially from conventional classification and regression tasks. A single input may correspond to numerous linguistically valid outputs that communicate equivalent information through different vocabulary and grammatical structures. Automatic evaluation metrics attempt to quantify the relationship between generated and reference texts, providing standardized measurements without requiring continuous human assessment.

Reference-based evaluation generally involves comparing a candidate text produced by a language model with one or more reference texts representing acceptable outputs. The resulting evaluation score reflects the degree of correspondence according to predefined mathematical criteria. However, reference texts represent only a subset of possible valid expressions, meaning that reference-based evaluation cannot comprehensively capture every acceptable linguistic variation.

N-gram analysis provides a fundamental mechanism underlying several traditional language generation metrics. An n-gram is a contiguous sequence of n linguistic units, typically words or tokens. Unigrams represent individual tokens, bigrams represent consecutive pairs, and trigrams represent consecutive groups of three tokens. Comparing n-gram distributions enables evaluation systems to examine lexical correspondence and certain aspects of local word ordering.

BLEU, or Bilingual Evaluation Understudy, was originally developed as an automatic metric for evaluating machine translation systems. Its primary objective is to estimate how closely generated translations correspond to human reference translations through modified n-gram precision. BLEU typically evaluates multiple n-gram orders, allowing it to measure both individual word correspondence and the preservation of short linguistic sequences.

Modified n-gram precision distinguishes BLEU from conventional precision by limiting the number of matching candidate n-grams according to their maximum occurrence counts within reference translations. This clipping mechanism prevents repetitive generation from receiving artificially high evaluation scores. Consequently, repeatedly producing a reference word does not necessarily improve BLEU when its occurrence frequency exceeds that of the reference text.

For example, consider a candidate translation that repeatedly generates the word robot, while the reference translation contains that word only once. Conventional word matching could incorrectly reward every occurrence of the repeated word. Modified unigram precision counts only the permitted reference occurrence, penalizing excessive repetition and providing a more realistic measurement of lexical correspondence between candidate and reference translations.

BLEU combines modified precision values across multiple n-gram orders through a weighted geometric mean. A common configuration uses unigram, bigram, trigram, and four-gram precision with equal weights. The geometric mean penalizes weak correspondence at any included n-gram order, encouraging generated translations to preserve both individual vocabulary items and meaningful local word sequences rather than relying exclusively on isolated matches.

Because precision-oriented evaluation may favor excessively short translations, BLEU incorporates a brevity penalty. This penalty reduces the evaluation score when the candidate translation is shorter than the effective reference length. Candidates with sufficient length receive no brevity penalty, although unnecessary words can still reduce modified precision. This mechanism encourages adequate information coverage without introducing an explicit recall calculation.

The BLEU score is mathematically expressed as BLEU = BP × exp(Σ wₙ log pₙ), where BP represents the brevity penalty, pₙ represents modified n-gram precision, and wₙ represents the weight assigned to each n-gram order. BLEU values are generally expressed between zero and one or multiplied by 100 for reporting. Higher values indicate stronger correspondence under the selected evaluation configuration.

BLEU was primarily designed for corpus-level evaluation, where modified n-gram counts and candidate lengths are aggregated across a collection of translations. Sentence-level BLEU can exhibit substantial instability because short sentences may contain insufficient higher-order n-grams. Smoothing techniques and effective-order configurations address certain zero-precision and short-sequence problems, although different implementations may produce different evaluation results.

Multiple reference translations can improve BLEU evaluation by representing alternative vocabulary choices and grammatical structures. Modified precision considers the maximum occurrence count of each n-gram across available references rather than requiring correspondence with a single translation. Nevertheless, even multiple references cannot represent every valid translation, and the number and diversity of references influence the resulting evaluation scores.

ROUGE, or Recall-Oriented Understudy for Gisting Evaluation, was developed primarily for automatic text summarization evaluation. Its central objective is to estimate how much important reference content is preserved within a generated summary. Unlike the predominantly precision-oriented design of BLEU, traditional ROUGE emphasizes recall, although modern implementations commonly report precision, recall, and F1-score for different ROUGE variants.

ROUGE-N measures n-gram overlap between generated summaries and reference summaries. ROUGE-1 evaluates unigram correspondence, while ROUGE-2 evaluates bigram correspondence. Unigram overlap provides information about vocabulary coverage, whereas bigram overlap captures limited aspects of local phrase structure. Higher-order variants can examine longer sequences, although matching becomes increasingly sensitive to linguistic variation.

ROUGE-N recall is calculated by dividing the number of matching n-grams by the total number of n-grams in the reference summary. Corresponding precision divides the matching count by the total number of candidate n-grams. The F1-score combines these measurements through their harmonic mean, helping balance reference information coverage against the inclusion of unnecessary or unrelated generated content.

For example, a generated summary may reproduce most important words contained within a reference summary while introducing additional irrelevant information. Such an output may achieve relatively high ROUGE recall but lower ROUGE precision. Conversely, an excessively short summary containing only a few correct terms may achieve high precision while exhibiting low recall, demonstrating the importance of interpreting these measurements together.

ROUGE-L evaluates textual correspondence using the longest common subsequence between candidate and reference texts. Unlike contiguous n-gram matching, a common subsequence permits intervening tokens while preserving relative token order. This property enables ROUGE-L to recognize certain structural similarities even when generated text contains additional words or omits particular elements from the reference sequence.

The longest common subsequence provides a foundation for calculating ROUGE-L precision and recall by comparing its length with the lengths of candidate and reference texts. These measurements can subsequently be combined into an F-measure. ROUGE-L is useful for evaluating sequence-level correspondence, although it remains dependent on lexical matching and cannot independently establish semantic equivalence or factual correctness.

ROUGE-Lsum extends longest common subsequence evaluation to summary-level comparison by incorporating sentence boundaries and union-based subsequence matching. This variant is particularly relevant when generated and reference summaries contain multiple sentences. Its implementation may depend on newline-separated sentence representations, making consistent sentence segmentation and preprocessing essential for reproducible summarization evaluation.

Additional ROUGE variants include ROUGE-W, which applies weighted longest common subsequence matching, and ROUGE-S, which evaluates skip-bigram correspondence. Weighted subsequence matching emphasizes consecutive matching segments, while skip-bigram evaluation permits intervening tokens between matched word pairs. These variants provide alternative perspectives on lexical coverage and sequence structure beyond conventional contiguous n-gram overlap.

METEOR, or Metric for Evaluation of Translation with Explicit ORdering, was developed to address certain limitations of traditional machine translation metrics. Rather than relying exclusively on contiguous n-gram precision, METEOR establishes alignments between candidate and reference words. Its evaluation framework incorporates unigram precision, unigram recall, linguistic matching resources, and penalties associated with fragmented word ordering.

METEOR typically constructs one-to-one alignments between candidate and reference unigrams through a series of matching procedures. Depending on the implementation and available linguistic resources, these procedures may include exact word matching, stem matching, synonym matching, and paraphrase matching. Such mechanisms enable METEOR to recognize certain linguistic variations that would remain unmatched under strictly lexical evaluation methods.

Exact matching identifies candidate and reference words that share identical textual representations. Stem matching extends correspondence to morphological variations that share a common word stem, while synonym matching recognizes selected words with related meanings. These mechanisms can improve evaluation flexibility, although their effectiveness depends on language-specific stemming algorithms, lexical databases, and the quality of available linguistic resources.

METEOR calculates unigram precision and recall from the number of successfully aligned words. Precision represents the proportion of candidate words participating in valid alignments, while recall represents the proportion of reference words successfully matched. These measurements are combined through a parameterized harmonic mean that can assign greater importance to recall, depending on the selected evaluation configuration.

A common METEOR formulation expresses the combined measurement as Fmean = PR / (αP + (1 − α)R), where P represents precision, R represents recall, and α controls their relative weighting. Larger values of α emphasize recall under this formulation. Parameter values may vary across implementations, languages, and optimization objectives, requiring explicit documentation when comparing reported METEOR scores.

METEOR additionally incorporates a fragmentation penalty to evaluate the ordering of aligned words. Matched words are grouped into chunks consisting of contiguous words appearing in corresponding order within candidate and reference texts. A larger number of fragmented chunks generally indicates weaker sequence consistency, resulting in a stronger penalty even when individual word correspondence remains relatively high.

The final METEOR score is commonly calculated as METEOR = Fmean × (1 − Penalty). The fragmentation penalty depends on the relationship between the number of aligned chunks and the total number of matched words, together with configurable parameters. This mechanism combines lexical correspondence, information coverage, and word-order consistency within a unified evaluation framework.

BLEU, ROUGE, and METEOR differ fundamentally in their evaluation priorities. BLEU emphasizes modified n-gram precision and applies a brevity penalty to discourage insufficient translation length. ROUGE primarily emphasizes reference content coverage through n-gram or subsequence overlap. METEOR combines flexible unigram alignment, precision, recall, and fragmentation analysis to capture additional aspects of linguistic correspondence.

These differences influence metric selection across natural language processing applications. BLEU remains useful for standardized machine translation benchmarking, while ROUGE is frequently employed in extractive and abstractive summarization. METEOR provides complementary information when morphological variation, synonym usage, and word-order consistency are important. Combining metrics can reveal performance characteristics that remain hidden when relying on a single evaluation score.

Traditional lexical evaluation metrics nevertheless exhibit important limitations when assessing semantically equivalent expressions. For example, a generated sentence stating that a machine has stopped operating may communicate the same information as a reference sentence describing equipment shutdown. Despite their semantic correspondence, differences in vocabulary and sentence structure may produce relatively low BLEU or ROUGE scores.

Conversely, substantial lexical overlap does not guarantee factual accuracy or logical consistency. A generated sentence may preserve nearly every word from a reference while changing a numerical value, reversing a relationship, or introducing a negation. Such modifications can fundamentally alter the intended meaning without producing a proportionally large reduction in traditional overlap-based evaluation scores.

Reliable implementation requires consistent preprocessing, tokenization, case normalization, punctuation handling, stemming, reference selection, and metric configuration. Libraries such as SacreBLEU, rouge-score, and NLTK provide practical implementations of these evaluation methods. Recording software versions, parameter settings, aggregation strategies, and score scales is essential for reproducible benchmarking and meaningful comparisons across experimental environments.

Ultimately, BLEU, ROUGE, and METEOR provide computationally efficient and standardized foundations for evaluating natural language generation. Their complementary measurements support systematic model comparison, error analysis, and benchmarking, but they cannot fully characterize semantic correctness, factual reliability, or communicative effectiveness. These limitations motivate the integration of contextual embedding metrics, semantic similarity evaluation, and human judgment into comprehensive NLP evaluation frameworks.

BLEU, ROUGE, METEOR는 생성된 자연어의 품질을 측정하기 위해 후보 출력(Candidate Output)과 인간이 작성한 참조 텍스트(Reference Text)를 비교하도록 설계된 대표적인 자동 평가 지표(Automatic Evaluation Metrics)이다. 이러한 평가 지표는 기계 번역(Machine Translation), 텍스트 요약(Text Summarization), 질의응답(Question Answering), 기타 언어 생성 작업(Language Generation Task)에 널리 활용된다. 각 평가 지표는 어휘 정밀도(Lexical Precision), 정보 포괄성(Information Coverage), 단어 정렬(Word Alignment), 시퀀스 일관성(Sequence Consistency)을 포함하는 서로 다른 텍스트 일치 특성을 강조한다.

생성된 자연어를 평가하는 과정은 기존의 분류(Classification) 및 회귀(Regression) 작업과 상당히 다른 문제를 발생시킨다. 하나의 입력에 대해 서로 다른 어휘와 문법 구조를 사용하면서도 동일한 정보를 전달하는 여러 언어적으로 유효한 출력(Linguistically Valid Output)이 존재할 수 있다. 자동 평가 지표는 생성된 텍스트와 참조 텍스트 사이의 관계를 정량화함으로써 지속적인 인간 평가(Human Assessment) 없이도 표준화된 측정값(Standardized Measurement)을 제공하고자 한다.

참조 기반 평가(Reference-based Evaluation)는 일반적으로 언어 모델(Language Model)에 의해 생성된 후보 텍스트(Candidate Text)를 허용 가능한 출력을 나타내는 하나 이상의 참조 텍스트와 비교하는 과정으로 구성된다. 결과로 생성된 평가 점수(Evaluation Score)는 사전에 정의된 수학적 기준(Mathematical Criteria)에 따른 일치 정도를 반영한다. 그러나 참조 텍스트는 가능한 유효한 표현의 일부만을 나타내므로, 참조 기반 평가가 허용 가능한 모든 언어적 다양성(Linguistic Variation)을 종합적으로 반영할 수는 없다.

N-그램 분석(N-gram Analysis)은 여러 전통적인 언어 생성 평가 지표의 기반이 되는 기본적인 수단을 제공한다. N-그램(N-gram)은 일반적으로 단어나 토큰(Token)으로 구성되는 n개의 연속적인 언어 단위(Linguistic Unit)를 의미한다. 유니그램(Unigram)은 개별 토큰을 나타내고, 바이그램(Bigram)은 연속된 두 개의 토큰을 나타내며, 트라이그램(Trigram)은 연속된 세 개의 토큰을 나타낸다. N-그램 분포(N-gram Distribution)를 비교하면 평가 시스템이 어휘 일치성(Lexical Correspondence)과 국소적인 단어 순서(Local Word Ordering)의 일부 특성을 검토할 수 있다.

BLEU(Bilingual Evaluation Understudy)는 기계 번역 시스템(Machine Translation System)을 평가하기 위한 자동 평가 지표로 처음 개발되었다. BLEU의 주요 목적은 수정된 N-그램 정밀도(Modified N-gram Precision)를 통해 생성된 번역문이 인간의 참조 번역문(Human Reference Translation)과 얼마나 유사한지를 추정하는 것이다. BLEU는 일반적으로 여러 N-그램 차수(N-gram Order)를 평가함으로써 개별 단어의 일치성과 짧은 언어 시퀀스(Linguistic Sequence)의 보존 여부를 모두 측정할 수 있다.

수정된 N-그램 정밀도(Modified N-gram Precision)는 후보 텍스트에서 일치하는 N-그램의 수를 참조 번역문 내부의 최대 출현 횟수(Maximum Occurrence Count)에 따라 제한함으로써 BLEU를 기존의 정밀도와 구분한다. 이러한 클리핑 메커니즘(Clipping Mechanism)은 반복적인 텍스트 생성(Repetitive Generation)이 인위적으로 높은 평가 점수를 획득하는 것을 방지한다. 따라서 참조 단어를 반복적으로 생성하더라도 해당 단어의 출현 빈도가 참조 텍스트의 출현 빈도를 초과하면 반드시 BLEU 점수가 향상되는 것은 아니다.

예를 들어, 참조 번역문에는 robot이라는 단어가 한 번만 포함되어 있지만 후보 번역문에서는 해당 단어를 반복적으로 생성하는 경우를 고려할 수 있다. 기존의 단어 매칭(Word Matching) 방식은 반복된 단어의 모든 출현에 대해 잘못된 보상을 제공할 수 있다. 수정된 유니그램 정밀도(Modified Unigram Precision)는 참조 텍스트에서 허용되는 출현 횟수만을 계산함으로써 과도한 반복(Excessive Repetition)에 패널티를 부여하고, 후보 번역문과 참조 번역문 사이의 어휘 일치성을 더욱 현실적으로 측정한다.

BLEU는 가중 기하 평균(Weighted Geometric Mean)을 통해 여러 N-그램 차수의 수정된 정밀도 값을 결합한다. 일반적인 설정에서는 유니그램, 바이그램, 트라이그램, 4-그램(Four-gram) 정밀도에 동일한 가중치를 적용한다. 기하 평균(Geometric Mean)은 포함된 N-그램 차수 중 어느 하나라도 일치성이 낮으면 패널티를 부여한다. 이를 통해 생성된 번역문이 개별 단어의 일치에만 의존하지 않고 개별 어휘 항목과 의미 있는 국소적 단어 시퀀스(Local Word Sequence)를 모두 보존하도록 유도한다.

정밀도 중심 평가(Precision-oriented Evaluation)는 지나치게 짧은 번역문에 유리하게 작용할 수 있으므로, BLEU는 길이 패널티(Brevity Penalty, BP)를 적용한다. 이러한 패널티는 후보 번역문이 유효 참조 길이(Effective Reference Length)보다 짧은 경우 평가 점수를 감소시킨다. 충분한 길이를 가진 후보 번역문에는 길이 패널티가 적용되지 않지만, 불필요한 단어는 여전히 수정된 정밀도를 감소시킬 수 있다. 이러한 메커니즘은 명시적인 재현율 계산을 도입하지 않으면서도 충분한 정보 포괄성을 확보하도록 유도한다.

BLEU 점수는 수학적으로 BLEU = BP × exp(Σ wₙ log pₙ)으로 표현된다. 여기서 BP는 길이 패널티(Brevity Penalty), pₙ은 수정된 N-그램 정밀도(Modified N-gram Precision), wₙ은 각 N-그램 차수에 할당된 가중치(Weight)를 나타낸다. BLEU 값은 일반적으로 0과 1 사이의 값으로 표현하거나 보고 목적으로 100을 곱하여 나타낸다. 높은 값은 선택된 평가 설정(Evaluation Configuration)에서 더욱 높은 일치성을 나타낸다.

BLEU는 주로 여러 번역문에 걸쳐 수정된 N-그램 개수와 후보 번역문의 길이를 집계하는 말뭉치 수준 평가(Corpus-level Evaluation)를 위해 설계되었다. 문장 수준 BLEU(Sentence-level BLEU)는 짧은 문장에 충분한 고차 N-그램(Higher-order N-gram)이 포함되지 않을 수 있기 때문에 상당한 불안정성을 나타낼 수 있다. 평활화 기법(Smoothing Technique)과 유효 차수 설정(Effective-order Configuration)은 정밀도가 0이 되는 문제와 짧은 시퀀스에서 발생하는 일부 문제를 해결하지만, 서로 다른 구현 방식은 서로 다른 평가 결과를 생성할 수 있다.

복수의 참조 번역문(Multiple Reference Translations)은 대안적인 어휘 선택(Vocabulary Choice)과 문법 구조(Grammatical Structure)를 표현함으로써 BLEU 평가를 개선할 수 있다. 수정된 정밀도는 하나의 번역문과 일치하도록 요구하는 대신 활용 가능한 모든 참조 번역문에서 각 N-그램의 최대 출현 횟수를 고려한다. 그럼에도 불구하고 복수의 참조 번역문 역시 모든 유효한 번역을 표현할 수는 없으며, 참조 번역문의 수와 다양성(Diversity)은 최종 평가 점수에 영향을 미친다.

ROUGE(Recall-Oriented Understudy for Gisting Evaluation)는 주로 자동 텍스트 요약 평가(Automatic Text Summarization Evaluation)를 위해 개발되었다. ROUGE의 핵심 목적은 참조 텍스트의 중요한 내용이 생성된 요약문 내부에 얼마나 보존되었는지를 추정하는 것이다. 주로 정밀도 중심으로 설계된 BLEU와 달리 전통적인 ROUGE는 재현율(Recall)을 강조하지만, 현대적인 구현에서는 일반적으로 서로 다른 ROUGE 변형(ROUGE Variant)에 대해 정밀도(Precision), 재현율(Recall), F1 점수(F1-score)를 함께 보고한다.

ROUGE-N은 생성된 요약문과 참조 요약문 사이의 N-그램 중복(N-gram Overlap)을 측정한다. ROUGE-1은 유니그램 일치성(Unigram Correspondence)을 평가하며, ROUGE-2는 바이그램 일치성(Bigram Correspondence)을 평가한다. 유니그램 중복은 어휘 포괄성(Vocabulary Coverage)에 관한 정보를 제공하는 반면, 바이그램 중복은 국소적인 구 구조(Local Phrase Structure)의 제한적인 특성을 포착한다. 고차 변형(Higher-order Variant)은 더 긴 시퀀스를 검토할 수 있지만, 일치 결과는 언어적 다양성에 더욱 민감해진다.

ROUGE-N 재현율(ROUGE-N Recall)은 일치하는 N-그램의 수를 참조 요약문에 포함된 전체 N-그램 수로 나누어 계산한다. 이에 대응하는 정밀도(Precision)는 일치하는 N-그램의 수를 후보 텍스트의 전체 N-그램 수로 나누어 계산한다. F1 점수는 이러한 측정값을 조화 평균(Harmonic Mean)을 통해 결합함으로써 참조 정보의 포괄성(Reference Information Coverage)과 불필요하거나 관련성이 낮은 생성 콘텐츠(Generated Content)의 포함 사이에서 균형을 유지하는 데 도움이 된다.

예를 들어, 생성된 요약문이 참조 요약문에 포함된 대부분의 중요한 단어를 재현하면서 추가적인 관련 없는 정보를 포함할 수 있다. 이러한 출력은 상대적으로 높은 ROUGE 재현율을 달성할 수 있지만 정밀도는 낮아질 수 있다. 반대로 소수의 정확한 용어만을 포함하는 지나치게 짧은 요약문은 높은 정밀도를 달성하면서도 낮은 재현율을 나타낼 수 있다. 이는 두 측정값을 함께 해석하는 것이 중요하다는 점을 보여준다.

ROUGE-L은 후보 텍스트와 참조 텍스트 사이의 최장 공통 부분 수열(Longest Common Subsequence, LCS)을 활용하여 텍스트 일치성을 평가한다. 연속적인 N-그램 매칭(Contiguous N-gram Matching)과 달리 공통 부분 수열(Common Subsequence)은 상대적인 토큰 순서(Relative Token Order)를 유지하면서 중간에 다른 토큰이 존재하는 것을 허용한다. 이러한 특성은 생성된 텍스트가 추가적인 단어를 포함하거나 참조 시퀀스의 특정 요소를 생략하더라도 ROUGE-L이 일부 구조적 유사성(Structural Similarity)을 인식할 수 있도록 한다.

최장 공통 부분 수열(Longest Common Subsequence)은 해당 수열의 길이를 후보 텍스트와 참조 텍스트의 길이에 각각 비교함으로써 ROUGE-L 정밀도와 재현율을 계산하기 위한 기반을 제공한다. 이러한 측정값은 이후 F-측정값(F-measure)으로 결합될 수 있다. ROUGE-L은 시퀀스 수준 일치성(Sequence-level Correspondence)을 평가하는 데 유용하지만, 여전히 어휘 매칭(Lexical Matching)에 의존하며 의미적 동등성(Semantic Equivalence)이나 사실적 정확성(Factual Correctness)을 독립적으로 확립할 수는 없다.

ROUGE-Lsum은 문장 경계(Sentence Boundary)와 합집합 기반 부분 수열 매칭(Union-based Subsequence Matching)을 통합함으로써 최장 공통 부분 수열 평가를 요약문 수준 비교(Summary-level Comparison)로 확장한다. 이러한 변형은 생성된 요약문과 참조 요약문이 여러 문장을 포함하는 경우 특히 유용하다. 구현 방식은 줄바꿈으로 구분된 문장 표현(Newline-separated Sentence Representation)에 의존할 수 있으므로, 재현 가능한 요약 평가를 위해서는 일관된 문장 분할(Sentence Segmentation)과 전처리(Preprocessing)가 필수적이다.

추가적인 ROUGE 변형에는 가중 최장 공통 부분 수열 매칭(Weighted Longest Common Subsequence Matching)을 적용하는 ROUGE-W와 스킵 바이그램 일치성(Skip-bigram Correspondence)을 평가하는 ROUGE-S가 포함된다. 가중 부분 수열 매칭(Weighted Subsequence Matching)은 연속적으로 일치하는 구간을 강조하는 반면, 스킵 바이그램 평가(Skip-bigram Evaluation)는 일치하는 단어 쌍 사이에 다른 토큰이 존재하는 것을 허용한다. 이러한 변형은 기존의 연속적인 N-그램 중복을 넘어 어휘 포괄성과 시퀀스 구조에 대한 대안적인 평가 관점을 제공한다.

METEOR(Metric for Evaluation of Translation with Explicit ORdering)는 기존 기계 번역 평가 지표의 일부 한계를 해결하기 위해 개발되었다. METEOR는 연속적인 N-그램 정밀도에만 의존하는 대신 후보 단어와 참조 단어 사이의 정렬(Alignment)을 구축한다. METEOR의 평가 프레임워크(Evaluation Framework)는 유니그램 정밀도(Unigram Precision), 유니그램 재현율(Unigram Recall), 언어적 매칭 자원(Linguistic Matching Resources), 단편화된 단어 순서(Fragmented Word Ordering)와 관련된 패널티를 통합한다.

METEOR는 일반적으로 일련의 매칭 절차(Matching Procedure)를 통해 후보 유니그램과 참조 유니그램 사이의 일대일 정렬(One-to-One Alignment)을 구축한다. 구현 방식과 활용 가능한 언어 자원(Linguistic Resources)에 따라 이러한 절차에는 정확한 단어 일치(Exact Word Matching), 어간 매칭(Stem Matching), 동의어 매칭(Synonym Matching), 바꾸어 쓰기 매칭(Paraphrase Matching)이 포함될 수 있다. 이러한 메커니즘은 엄격한 어휘 기반 평가 방식에서 일치하지 않는 것으로 판단될 수 있는 일부 언어적 변형을 METEOR가 인식할 수 있도록 한다.

정확 일치(Exact Matching)는 동일한 텍스트 표현(Textual Representation)을 공유하는 후보 단어와 참조 단어를 식별한다. 어간 매칭(Stem Matching)은 공통된 단어 어간(Word Stem)을 공유하는 형태론적 변형(Morphological Variation)으로 일치 범위를 확장하며, 동의어 매칭(Synonym Matching)은 관련된 의미를 가진 특정 단어를 인식한다. 이러한 메커니즘은 평가 유연성(Evaluation Flexibility)을 향상시킬 수 있지만, 그 효과성은 언어별 어간 추출 알고리즘(Stemming Algorithm), 어휘 데이터베이스(Lexical Database), 활용 가능한 언어 자원의 품질에 의존한다.

METEOR는 성공적으로 정렬된 단어의 수를 기반으로 유니그램 정밀도와 재현율을 계산한다. 정밀도는 유효한 정렬(Valid Alignment)에 참여하는 후보 단어의 비율을 나타내며, 재현율은 성공적으로 일치한 참조 단어의 비율을 나타낸다. 이러한 측정값은 선택된 평가 설정에 따라 재현율에 더 높은 중요도를 부여할 수 있는 매개변수화된 조화 평균(Parameterized Harmonic Mean)을 통해 결합된다.

일반적인 METEOR 공식(METEOR Formulation)은 결합된 측정값을 Fmean = PR / (αP + (1 − α)R)로 표현한다. 여기서 P는 정밀도(Precision), R은 재현율(Recall), α는 두 측정값의 상대적 가중치(Relative Weighting)를 제어하는 매개변수를 나타낸다. 이 공식에서는 α 값이 커질수록 재현율이 더욱 강조된다. 매개변수 값(Parameter Value)은 구현 방식, 언어, 최적화 목표(Optimization Objective)에 따라 달라질 수 있으므로, 보고된 METEOR 점수를 비교할 때 명시적인 문서화(Documentation)가 필요하다.

METEOR는 정렬된 단어의 순서를 평가하기 위해 추가적으로 단편화 패널티(Fragmentation Penalty)를 적용한다. 일치하는 단어들은 후보 텍스트와 참조 텍스트 내부에서 대응하는 순서로 나타나는 연속적인 단어들로 구성된 청크(Chunk)로 그룹화된다. 단편화된 청크(Fragmented Chunk)의 수가 많을수록 일반적으로 시퀀스 일관성이 낮다는 것을 나타내며, 개별 단어의 일치성이 상대적으로 높게 유지되더라도 더욱 강한 패널티가 적용된다.

최종 METEOR 점수는 일반적으로 METEOR = Fmean × (1 − Penalty)로 계산된다. 단편화 패널티(Fragmentation Penalty)는 정렬된 청크의 수와 전체 일치 단어 수 사이의 관계 및 설정 가능한 매개변수(Configurable Parameter)에 의존한다. 이러한 메커니즘은 어휘 일치성(Lexical Correspondence), 정보 포괄성(Information Coverage), 단어 순서 일관성(Word-order Consistency)을 하나의 통합된 평가 프레임워크(Unified Evaluation Framework) 내부에서 결합한다.

BLEU, ROUGE, METEOR는 평가 우선순위(Evaluation Priority)에서 근본적인 차이를 나타낸다. BLEU는 수정된 N-그램 정밀도를 강조하고 불충분한 번역문 길이를 방지하기 위해 길이 패널티를 적용한다. ROUGE는 주로 N-그램 또는 부분 수열 중복(Subsequence Overlap)을 통해 참조 콘텐츠의 포괄성을 강조한다. METEOR는 유연한 유니그램 정렬(Flexible Unigram Alignment), 정밀도, 재현율, 단편화 분석(Fragmentation Analysis)을 결합하여 언어적 일치성의 추가적인 특성을 포착한다.

이러한 차이는 다양한 자연어 처리 응용 분야에서 평가 지표 선택(Metric Selection)에 영향을 미친다. BLEU는 표준화된 기계 번역 벤치마킹(Standardized Machine Translation Benchmarking)에 여전히 유용하며, ROUGE는 추출형 요약(Extractive Summarization)과 추상형 요약(Abstractive Summarization)에 자주 활용된다. METEOR는 형태론적 변형(Morphological Variation), 동의어 사용(Synonym Usage), 단어 순서 일관성이 중요한 경우 보완적인 정보를 제공한다. 여러 평가 지표를 결합하면 단일 평가 점수에만 의존할 때 드러나지 않는 성능 특성을 식별할 수 있다.

그러나 전통적인 어휘 기반 평가 지표(Lexical Evaluation Metrics)는 의미적으로 동등한 표현(Semantically Equivalent Expression)을 평가할 때 중요한 한계를 나타낸다. 예를 들어, 기계의 작동이 중단되었다고 설명하는 생성 문장은 장비의 가동 중단(Equipment Shutdown)을 설명하는 참조 문장과 동일한 정보를 전달할 수 있다. 이러한 의미적 일치성(Semantic Correspondence)에도 불구하고 어휘와 문장 구조(Sentence Structure)의 차이로 인해 상대적으로 낮은 BLEU 또는 ROUGE 점수가 생성될 수 있다.

반대로 상당한 어휘 중복(Lexical Overlap)이 사실적 정확성(Factual Accuracy)이나 논리적 일관성(Logical Consistency)을 보장하는 것은 아니다. 생성된 문장이 참조 문장의 거의 모든 단어를 보존하면서도 수치 값(Numerical Value)을 변경하거나, 관계를 반전시키거나, 부정 표현(Negation)을 추가할 수 있다. 이러한 변경은 전통적인 중복 기반 평가 점수(Overlap-based Evaluation Score)를 그에 비례하여 크게 감소시키지 않으면서도 의도된 의미(Intended Meaning)를 근본적으로 변화시킬 수 있다.

신뢰할 수 있는 구현을 위해서는 일관된 전처리(Preprocessing), 토큰화(Tokenization), 대소문자 정규화(Case Normalization), 문장부호 처리(Punctuation Handling), 어간 추출(Stemming), 참조 선택(Reference Selection), 평가 지표 설정(Metric Configuration)이 필요하다. SacreBLEU, rouge-score, NLTK와 같은 라이브러리는 이러한 평가 방식의 실질적인 구현 수단을 제공한다. 소프트웨어 버전(Software Version), 매개변수 설정(Parameter Setting), 집계 전략(Aggregation Strategy), 점수 척도(Score Scale)를 기록하는 것은 재현 가능한 벤치마킹과 서로 다른 실험 환경 사이의 의미 있는 비교를 위해 필수적이다.

궁극적으로 BLEU, ROUGE, METEOR는 자연어 생성(Natural Language Generation, NLG)을 평가하기 위한 계산 효율적이고 표준화된 기반을 제공한다. 이러한 상호 보완적인 측정값은 체계적인 모델 비교(Model Comparison), 오류 분석(Error Analysis), 벤치마킹(Benchmarking)을 지원하지만, 의미적 정확성(Semantic Correctness), 사실적 신뢰성(Factual Reliability), 의사소통 효과성(Communicative Effectiveness)을 완전하게 표현할 수는 없다. 이러한 한계는 종합적인 자연어 처리 평가 프레임워크(NLP Evaluation Framework)에 문맥적 임베딩 평가 지표(Contextual Embedding Metrics), 의미적 유사성 평가(Semantic Similarity Evaluation), 인간 판단(Human Judgment)을 통합해야 하는 필요성을 제시한다.

## 05.05 BERTScore and Embedding Metrics [w/Code]

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

BERTScore and embedding-based evaluation metrics represent an important advancement in natural language processing evaluation by measuring semantic relationships rather than relying exclusively on exact lexical correspondence. These approaches utilize learned vector representations of linguistic elements to compare generated texts with reference texts. Their primary objective is to recognize meaningful similarities even when different vocabulary or grammatical structures are employed.

Traditional evaluation metrics such as BLEU, ROUGE, and METEOR primarily examine word overlap, n-gram correspondence, and linguistic alignment. Although these measurements provide standardized and computationally efficient evaluation procedures, they may assign low scores to semantically equivalent expressions containing different words. Embedding-based metrics address this limitation by evaluating relationships within learned semantic representation spaces.

An embedding is a numerical vector representing the linguistic characteristics of a token, word, sentence, paragraph, or document. Embedding models transform discrete linguistic elements into continuous multidimensional representations that encode statistical, contextual, and semantic relationships. Linguistic elements expressing similar meanings frequently occupy nearby regions within an appropriately trained embedding space, enabling similarity-based evaluation.

Early word embedding techniques, including Word2Vec, GloVe, and FastText, generally assign context-independent vector representations to individual words. Although these representations capture useful lexical relationships, they cannot fully distinguish different meanings of the same word across contexts. For example, the word bank may refer to a financial institution or the side of a river, depending on its surrounding linguistic information.

Contextual embedding models address this limitation by generating representations that depend on the surrounding tokens within an input sequence. Transformer-based architectures such as BERT, RoBERTa, and DeBERTa produce contextualized token representations through attention mechanisms and multiple neural network layers. Consequently, identical words appearing in different linguistic contexts may receive substantially different vector representations.

BERTScore is an automatic text generation evaluation metric that compares contextual token embeddings extracted from pretrained language models. Unlike traditional n-gram metrics, BERTScore establishes token-level semantic correspondence between candidate and reference texts through vector similarity. Its evaluation framework calculates precision-like, recall-like, and F1-like measurements that reflect different aspects of contextual semantic alignment.

The BERTScore evaluation process begins by independently tokenizing and encoding candidate and reference texts using a selected pretrained language model. Each token receives a contextual embedding derived from a specified model layer. These embeddings represent linguistic information associated with individual tokens while incorporating contextual relationships established through the model\'s attention mechanisms and learned parameters.

Cosine similarity provides the fundamental mathematical mechanism for comparing contextual token embeddings within BERTScore. It measures the directional similarity between two vectors by dividing their dot product by the product of their magnitudes. Higher cosine similarity generally indicates stronger representational correspondence, although the relationship between numerical similarity and human semantic judgment depends on the selected embedding model.

Given candidate token embeddings and reference token embeddings, BERTScore constructs a similarity matrix containing pairwise cosine similarity values. Each matrix element represents the contextual similarity between a candidate token and a reference token. This matrix enables the evaluation procedure to identify strong semantic correspondences without requiring identical words, contiguous n-grams, or strictly equivalent token positions.

BERTScore precision measures how closely individual candidate tokens correspond to tokens contained within the reference text. For each candidate token, the maximum cosine similarity with any reference token is selected. These maximum similarity values are subsequently averaged, optionally using token-specific weights. Higher precision indicates that generated content exhibits stronger contextual correspondence with available reference information.

BERTScore recall evaluates how effectively the candidate text represents linguistic information contained within the reference text. For each reference token, the maximum cosine similarity with any candidate token is identified and averaged. Higher recall indicates that reference content is more extensively represented within the generated text, although contextual token similarity does not necessarily establish complete factual or informational coverage.

BERTScore F1 combines its precision-like and recall-like measurements through their harmonic mean, expressed as F1 = 2 × P × R / (P + R). This combined measurement provides a balanced perspective on candidate-to-reference correspondence and reference-to-candidate coverage. It is frequently used as the primary reported BERTScore measurement when evaluating machine translation, summarization, and other natural language generation systems.

The token matching mechanism employed by BERTScore differs from strict one-to-one alignment because multiple tokens may independently select the same token as their strongest semantic match. This greedy matching strategy provides computational flexibility and supports comparisons between differently structured expressions. However, it may also reward redundant content or fail to distinguish certain repeated semantic elements within generated sequences.

For example, a reference sentence may state that an autonomous robot navigates through a warehouse, while a candidate sentence describes a self-driving machine moving within a storage facility. Traditional lexical metrics may assign relatively low scores because several words differ. BERTScore can recognize contextual relationships between corresponding concepts and potentially produce a higher evaluation score despite limited exact lexical overlap.

Inverse document frequency weighting provides an optional mechanism for emphasizing informative tokens within BERTScore evaluation. Frequently occurring tokens generally receive lower weights, while less frequent tokens receive greater importance according to their distribution within a reference collection. This weighting strategy can reduce the influence of common grammatical words and increase sensitivity to specialized terminology and distinctive semantic content.

The effectiveness of inverse document frequency weighting depends on the characteristics of the corpus used to estimate token frequencies. A domain-specific corpus may assign different importance values than a general-purpose text collection. Consequently, reproducible evaluation requires documenting the reference corpus, weighting configuration, tokenization procedure, and treatment of tokens that are uncommon or absent from the frequency estimation dataset.

Raw BERTScore values may exhibit relatively high similarity even between weakly related texts because contextual embedding spaces often contain shared representational characteristics. Baseline rescaling provides an optional mechanism for adjusting scores relative to an estimated similarity baseline. This transformation improves numerical interpretability and score separation but does not independently establish semantic correctness or guarantee stronger correlation with human judgments.

The selection of a pretrained encoder significantly influences BERTScore performance because different models learn different linguistic representations. Encoder architecture, training objectives, pretraining datasets, language coverage, and model capacity affect contextual similarity measurements. A model that performs effectively for general English text may not provide equally reliable representations for specialized technical documents or multilingual evaluation tasks.

The selected neural network layer also influences contextual embedding quality. Earlier transformer layers may emphasize lexical and syntactic characteristics, while intermediate or later layers may capture different contextual and semantic relationships. The most suitable layer depends on the encoder and evaluation task, making layer selection an important configuration parameter rather than assuming that the final hidden layer always provides optimal evaluation performance.

Multilingual BERTScore evaluation employs encoders capable of representing text across multiple languages. Multilingual models can support evaluation of translated content and language-specific generation tasks without requiring separate architectures for every language. However, differences in pretraining coverage, tokenization efficiency, linguistic morphology, and cross-lingual representation quality may introduce substantial variation in evaluation reliability across languages.

Domain-specific embedding models can improve evaluation when generated texts contain specialized terminology, abbreviations, or technical relationships that general-purpose models may represent inadequately. Biomedical, scientific, legal, and industrial language models may provide more appropriate contextual representations within their respective domains. Their effectiveness should nevertheless be validated against representative evaluation datasets and relevant human judgments.

Embedding-based evaluation extends beyond BERTScore through sentence-level and document-level similarity measurements. Sentence embedding models transform complete linguistic sequences into fixed-dimensional vectors intended to represent their overall meaning. Comparing these representations enables efficient evaluation of paraphrases, generated answers, summaries, and retrieved passages without constructing a complete pairwise token similarity matrix for every comparison.

Sentence-BERT and related sentence transformer architectures are designed to produce embeddings suitable for semantic similarity and retrieval tasks. These models commonly employ pooling mechanisms and specialized training objectives to generate meaningful sequence-level representations. Cosine similarity between candidate and reference sentence embeddings provides a compact evaluation measurement that can recognize certain semantic relationships beyond exact word correspondence.

Pooling strategies determine how individual token representations are combined into a single sequence embedding. Common approaches include mean pooling, maximum pooling, and extraction of designated classification token representations. The suitability of each strategy depends on model architecture and training objectives, since an encoder optimized for token-level representation does not necessarily produce reliable sentence embeddings through arbitrary pooling operations.

Euclidean distance, dot product, and cosine similarity provide alternative mathematical mechanisms for comparing embedding representations. Euclidean distance measures absolute geometric separation, while cosine similarity emphasizes directional correspondence independently of vector magnitude. Dot product incorporates both directional relationships and vector magnitudes, making the choice of similarity function dependent on the embedding model and its training configuration.

MoverScore provides another embedding-based evaluation approach by applying optimal transport principles to contextual linguistic representations. Rather than independently selecting maximum token similarities, it estimates the transportation cost required to align weighted representations between candidate and reference texts. This framework can capture distribution-level correspondence while accounting for semantic relationships among words or short linguistic sequences.

Embedding-based metrics remain sensitive to linguistic properties that may not be adequately represented within learned vector spaces. Sentences containing negation, reversed relationships, incorrect numerical values, or altered entity identities may exhibit high contextual similarity despite expressing incompatible information. Consequently, high embedding similarity should not be interpreted as definitive evidence of factual equivalence, logical consistency, or successful task completion.

Long-document evaluation introduces additional challenges because transformer encoders typically impose maximum input sequence lengths. Truncating candidate or reference texts may exclude important information and distort evaluation scores. Chunking, hierarchical embedding aggregation, and passage-level comparison provide alternative strategies, although their effectiveness depends on how textual boundaries, contextual dependencies, and information coverage are preserved.

Reliable benchmarking requires consistent management of encoder versions, tokenization methods, selected representation layers, similarity functions, weighting strategies, and baseline rescaling configurations. BERTScore implementations commonly provide configuration identifiers that help document important evaluation settings. Reporting these details alongside numerical scores is essential because measurements produced by different encoders or configurations are not necessarily directly comparable.

Computational efficiency represents another important consideration because contextual embedding metrics require neural network inference and vector similarity calculations. BERTScore generally incurs greater computational costs than traditional lexical overlap metrics, particularly when processing long sequences or large evaluation datasets. Batched inference, hardware acceleration, and caching reusable embeddings can improve evaluation throughput while preserving the selected measurement procedure.

Ultimately, BERTScore and embedding-based metrics provide valuable mechanisms for evaluating contextual correspondence and semantic similarity beyond traditional lexical matching. Their integration with lexical metrics, factual consistency assessment, task-specific evaluation, and human judgment enables more comprehensive analysis of generated language. Understanding their mathematical foundations, configuration dependencies, and limitations establishes a reliable basis for subsequent semantic similarity evaluation.

BERTScore와 임베딩 기반 평가 지표(Embedding-based Evaluation Metrics)는 정확한 어휘 일치성(Lexical Correspondence)에만 의존하지 않고 의미적 관계(Semantic Relationship)를 측정함으로써 자연어 처리 평가(Natural Language Processing Evaluation)에서 중요한 발전을 나타낸다. 이러한 접근 방식은 학습된 언어 요소의 벡터 표현(Vector Representation)을 활용하여 생성된 텍스트와 참조 텍스트를 비교한다. 주요 목적은 서로 다른 어휘나 문법 구조가 사용되더라도 의미 있는 유사성을 인식하는 것이다.

BLEU, ROUGE, METEOR와 같은 전통적인 평가 지표는 주로 단어 중복(Word Overlap), N-그램 일치성(N-gram Correspondence), 언어적 정렬(Linguistic Alignment)을 검토한다. 이러한 측정 방식은 표준화되고 계산 효율적인 평가 절차를 제공하지만, 서로 다른 단어를 포함하는 의미적으로 동등한 표현(Semantically Equivalent Expression)에 낮은 점수를 부여할 수 있다. 임베딩 기반 평가 지표는 학습된 의미 표현 공간(Semantic Representation Space) 내부의 관계를 평가함으로써 이러한 한계를 해결한다.

임베딩(Embedding)은 토큰(Token), 단어(Word), 문장(Sentence), 문단(Paragraph), 문서(Document)의 언어적 특성을 표현하는 수치 벡터(Numerical Vector)이다. 임베딩 모델(Embedding Model)은 이산적인 언어 요소(Discrete Linguistic Element)를 통계적, 문맥적, 의미적 관계를 인코딩하는 연속적인 다차원 표현(Continuous Multidimensional Representation)으로 변환한다. 유사한 의미를 표현하는 언어 요소는 적절하게 학습된 임베딩 공간(Embedding Space) 내부에서 가까운 영역에 위치하는 경우가 많으므로 유사도 기반 평가(Similarity-based Evaluation)가 가능해진다.

Word2Vec, GloVe, FastText를 포함하는 초기 단어 임베딩 기법(Word Embedding Technique)은 일반적으로 개별 단어에 문맥 독립적인 벡터 표현(Context-independent Vector Representation)을 할당한다. 이러한 표현은 유용한 어휘 관계(Lexical Relationship)를 포착하지만, 서로 다른 문맥에서 동일한 단어가 나타내는 다양한 의미를 완전하게 구분할 수는 없다. 예를 들어, bank라는 단어는 주변의 언어적 정보에 따라 금융기관(Financial Institution) 또는 강둑(Riverbank)을 의미할 수 있다.

문맥적 임베딩 모델(Contextual Embedding Model)은 입력 시퀀스 내부의 주변 토큰에 의존하는 표현을 생성함으로써 이러한 한계를 해결한다. BERT, RoBERTa, DeBERTa와 같은 트랜스포머 기반 아키텍처(Transformer-based Architecture)는 어텐션 메커니즘(Attention Mechanism)과 여러 신경망 계층(Neural Network Layer)을 통해 문맥화된 토큰 표현(Contextualized Token Representation)을 생성한다. 따라서 서로 다른 언어적 문맥에서 나타나는 동일한 단어에도 상당히 다른 벡터 표현이 할당될 수 있다.

BERTScore는 사전학습 언어 모델(Pretrained Language Model)에서 추출된 문맥적 토큰 임베딩(Contextual Token Embedding)을 비교하는 자동 텍스트 생성 평가 지표(Automatic Text Generation Evaluation Metric)이다. 전통적인 N-그램 평가 지표와 달리 BERTScore는 벡터 유사도(Vector Similarity)를 통해 후보 텍스트와 참조 텍스트 사이의 토큰 수준 의미적 일치성(Token-level Semantic Correspondence)을 구축한다. 평가 프레임워크는 문맥적 의미 정렬(Contextual Semantic Alignment)의 서로 다른 특성을 반영하는 정밀도, 재현율, F1 점수와 유사한 측정값을 계산한다.

BERTScore 평가 과정은 선택된 사전학습 언어 모델을 사용하여 후보 텍스트(Candidate Text)와 참조 텍스트(Reference Text)를 독립적으로 토큰화하고 인코딩하는 것에서 시작된다. 각 토큰에는 지정된 모델 계층(Model Layer)에서 추출된 문맥적 임베딩이 할당된다. 이러한 임베딩은 모델의 어텐션 메커니즘과 학습된 매개변수(Learned Parameter)를 통해 구축된 문맥적 관계를 통합하면서 개별 토큰과 관련된 언어적 정보를 표현한다.

코사인 유사도(Cosine Similarity)는 BERTScore 내부에서 문맥적 토큰 임베딩을 비교하기 위한 기본적인 수학적 메커니즘을 제공한다. 코사인 유사도는 두 벡터의 내적(Dot Product)을 각 벡터의 크기(Vector Magnitude)의 곱으로 나누어 방향적 유사성(Directional Similarity)을 측정한다. 높은 코사인 유사도는 일반적으로 더욱 강한 표현 일치성(Representational Correspondence)을 나타내지만, 수치적 유사도와 인간의 의미적 판단(Human Semantic Judgment) 사이의 관계는 선택된 임베딩 모델에 의존한다.

후보 토큰 임베딩(Candidate Token Embedding)과 참조 토큰 임베딩(Reference Token Embedding)이 주어지면 BERTScore는 쌍별 코사인 유사도(Pairwise Cosine Similarity) 값을 포함하는 유사도 행렬(Similarity Matrix)을 구성한다. 각 행렬 요소(Matrix Element)는 후보 토큰과 참조 토큰 사이의 문맥적 유사성(Contextual Similarity)을 나타낸다. 이러한 행렬을 통해 평가 절차는 동일한 단어, 연속적인 N-그램, 엄격하게 일치하는 토큰 위치를 요구하지 않고도 강한 의미적 일치성을 식별할 수 있다.

BERTScore 정밀도(BERTScore Precision)는 개별 후보 토큰이 참조 텍스트에 포함된 토큰과 얼마나 밀접하게 일치하는지를 측정한다. 각 후보 토큰에 대해 모든 참조 토큰과의 코사인 유사도 중 최댓값(Maximum Cosine Similarity)을 선택한다. 이후 이러한 최대 유사도 값을 평균하며, 선택적으로 토큰별 가중치(Token-specific Weight)를 적용할 수 있다. 높은 정밀도는 생성된 콘텐츠가 활용 가능한 참조 정보와 더욱 강한 문맥적 일치성을 나타낸다는 것을 의미한다.

BERTScore 재현율(BERTScore Recall)은 후보 텍스트가 참조 텍스트에 포함된 언어적 정보를 얼마나 효과적으로 표현하는지를 평가한다. 각 참조 토큰에 대해 모든 후보 토큰과의 코사인 유사도 중 최댓값을 식별하고 이를 평균한다. 높은 재현율은 참조 콘텐츠가 생성된 텍스트 내부에 더욱 광범위하게 표현되었음을 나타낸다. 그러나 문맥적 토큰 유사도(Contextual Token Similarity)가 반드시 완전한 사실적 또는 정보적 포괄성(Factual or Informational Coverage)을 보장하는 것은 아니다.

BERTScore F1은 정밀도와 유사한 측정값과 재현율과 유사한 측정값을 조화 평균(Harmonic Mean)을 통해 결합하며, F1 = 2 × P × R / (P + R)로 표현된다. 이러한 통합 측정값은 후보에서 참조로의 일치성(Candidate-to-Reference Correspondence)과 참조에서 후보로의 포괄성(Reference-to-Candidate Coverage)에 대한 균형 잡힌 관점을 제공한다. 기계 번역(Machine Translation), 텍스트 요약(Summarization), 기타 자연어 생성 시스템(Natural Language Generation System)을 평가할 때 주요 BERTScore 측정값으로 자주 활용된다.

BERTScore에서 사용되는 토큰 매칭 메커니즘(Token Matching Mechanism)은 여러 토큰이 동일한 토큰을 가장 강한 의미적 일치 대상으로 독립적으로 선택할 수 있다는 점에서 엄격한 일대일 정렬(Strict One-to-One Alignment)과 차이가 있다. 이러한 탐욕적 매칭 전략(Greedy Matching Strategy)은 계산 유연성(Computational Flexibility)을 제공하며, 서로 다른 구조를 가진 표현 사이의 비교를 지원한다. 그러나 중복된 콘텐츠에 보상을 부여하거나 생성된 시퀀스 내부에서 반복되는 일부 의미적 요소를 구분하지 못할 수도 있다.

예를 들어, 참조 문장은 자율 로봇(Autonomous Robot)이 물류창고 내부를 주행한다고 설명할 수 있으며, 후보 문장은 자율주행 기계(Self-driving Machine)가 보관 시설 내부에서 이동한다고 설명할 수 있다. 전통적인 어휘 기반 평가 지표는 여러 단어가 서로 다르기 때문에 상대적으로 낮은 점수를 부여할 수 있다. BERTScore는 대응하는 개념 사이의 문맥적 관계(Contextual Relationship)를 인식할 수 있으며, 정확한 어휘 중복이 제한적이더라도 잠재적으로 더 높은 평가 점수를 생성할 수 있다.

역문서 빈도 가중치(Inverse Document Frequency Weighting, IDF Weighting)는 BERTScore 평가에서 정보성이 높은 토큰(Informative Token)을 강조하기 위한 선택적 메커니즘을 제공한다. 일반적으로 빈번하게 등장하는 토큰에는 낮은 가중치가 부여되며, 드물게 등장하는 토큰에는 참조 문서 집합 내부의 분포에 따라 더 높은 중요도가 부여된다. 이러한 가중치 전략(Weighting Strategy)은 일반적인 문법적 단어의 영향을 감소시키고 전문 용어(Specialized Terminology)와 구별되는 의미적 콘텐츠(Distinctive Semantic Content)에 대한 민감도를 향상시킬 수 있다.

역문서 빈도 가중치(Inverse Document Frequency Weighting)의 효과성은 토큰 빈도를 추정하는 데 사용되는 말뭉치(Corpus)의 특성에 의존한다. 도메인 특화 말뭉치(Domain-specific Corpus)는 범용 텍스트 집합(General-purpose Text Collection)과 다른 중요도 값을 할당할 수 있다. 따라서 재현 가능한 평가(Reproducible Evaluation)를 위해서는 참조 말뭉치(Reference Corpus), 가중치 설정(Weighting Configuration), 토큰화 절차(Tokenization Procedure), 빈도 추정 데이터셋에서 드물게 등장하거나 존재하지 않는 토큰의 처리 방식을 문서화해야 한다.

원시 BERTScore 값(Raw BERTScore Value)은 문맥적 임베딩 공간이 공통된 표현 특성(Shared Representational Characteristics)을 포함하는 경우가 많기 때문에 관련성이 낮은 텍스트 사이에서도 상대적으로 높은 유사도를 나타낼 수 있다. 기준선 재조정(Baseline Rescaling)은 추정된 유사도 기준선(Similarity Baseline)을 기준으로 점수를 조정하기 위한 선택적 메커니즘을 제공한다. 이러한 변환은 수치적 해석 가능성(Numerical Interpretability)과 점수 구분 능력(Score Separation)을 향상시키지만, 의미적 정확성을 독립적으로 확립하거나 인간 판단과의 더 높은 상관관계를 보장하지는 않는다.

사전학습 인코더(Pretrained Encoder)의 선택은 서로 다른 모델이 서로 다른 언어적 표현을 학습하기 때문에 BERTScore 성능에 상당한 영향을 미친다. 인코더 아키텍처(Encoder Architecture), 학습 목표(Training Objective), 사전학습 데이터셋(Pretraining Dataset), 언어 지원 범위(Language Coverage), 모델 용량(Model Capacity)은 문맥적 유사도 측정에 영향을 미친다. 일반적인 영어 텍스트에서 효과적으로 작동하는 모델이라도 전문 기술 문서(Specialized Technical Document)나 다국어 평가 작업(Multilingual Evaluation Task)에서 동일하게 신뢰할 수 있는 표현을 제공하지 못할 수 있다.

선택된 신경망 계층(Neural Network Layer) 역시 문맥적 임베딩 품질(Contextual Embedding Quality)에 영향을 미친다. 초기 트랜스포머 계층(Early Transformer Layer)은 어휘적 특성과 구문적 특성(Syntactic Characteristics)을 강조할 수 있으며, 중간 계층이나 후반 계층은 서로 다른 문맥적 관계와 의미적 관계를 포착할 수 있다. 가장 적합한 계층은 인코더와 평가 작업에 따라 달라지므로, 최종 은닉 계층(Final Hidden Layer)이 항상 최적의 평가 성능을 제공한다고 가정하기보다는 계층 선택(Layer Selection)을 중요한 설정 매개변수로 고려해야 한다.

다국어 BERTScore 평가(Multilingual BERTScore Evaluation)는 여러 언어의 텍스트를 표현할 수 있는 인코더를 활용한다. 다국어 모델(Multilingual Model)은 모든 언어에 대해 별도의 아키텍처를 요구하지 않고 번역된 콘텐츠와 언어별 생성 작업(Language-specific Generation Task)의 평가를 지원할 수 있다. 그러나 사전학습 지원 범위(Pretraining Coverage), 토큰화 효율성(Tokenization Efficiency), 언어 형태론(Linguistic Morphology), 교차 언어 표현 품질(Cross-lingual Representation Quality)의 차이는 언어별 평가 신뢰성(Evaluation Reliability)에 상당한 편차를 발생시킬 수 있다.

도메인 특화 임베딩 모델(Domain-specific Embedding Model)은 생성된 텍스트가 범용 모델에서 충분하게 표현되지 않을 수 있는 전문 용어, 약어(Abbreviation), 기술적 관계(Technical Relationship)를 포함하는 경우 평가 성능을 향상시킬 수 있다. 생의학(Biomedical), 과학(Scientific), 법률(Legal), 산업(Industrial) 언어 모델은 각각의 도메인에서 더욱 적절한 문맥적 표현을 제공할 수 있다. 그럼에도 불구하고 이러한 모델의 효과성은 대표성 있는 평가 데이터셋(Representative Evaluation Dataset)과 관련된 인간 판단을 기준으로 검증되어야 한다.

임베딩 기반 평가(Embedding-based Evaluation)는 문장 수준 및 문서 수준 유사도 측정(Sentence-level and Document-level Similarity Measurement)을 통해 BERTScore의 범위를 넘어 확장된다. 문장 임베딩 모델(Sentence Embedding Model)은 완전한 언어 시퀀스를 전체적인 의미를 표현하도록 설계된 고정 차원 벡터(Fixed-dimensional Vector)로 변환한다. 이러한 표현을 비교하면 모든 비교에 대해 완전한 쌍별 토큰 유사도 행렬을 구성하지 않고도 바꾸어 쓰기(Paraphrase), 생성된 답변, 요약문, 검색된 텍스트 구절(Retrieved Passage)을 효율적으로 평가할 수 있다.

Sentence-BERT와 관련된 문장 트랜스포머 아키텍처(Sentence Transformer Architecture)는 의미적 유사성(Semantic Similarity)과 검색 작업(Retrieval Task)에 적합한 임베딩을 생성하도록 설계되었다. 이러한 모델은 일반적으로 의미 있는 시퀀스 수준 표현(Sequence-level Representation)을 생성하기 위해 풀링 메커니즘(Pooling Mechanism)과 특수화된 학습 목표(Specialized Training Objective)를 활용한다. 후보 문장 임베딩과 참조 문장 임베딩 사이의 코사인 유사도는 정확한 단어 일치를 넘어 일부 의미적 관계를 인식할 수 있는 간결한 평가 측정값을 제공한다.

풀링 전략(Pooling Strategy)은 개별 토큰 표현이 하나의 시퀀스 임베딩(Sequence Embedding)으로 결합되는 방식을 결정한다. 대표적인 접근 방식에는 평균 풀링(Mean Pooling), 최대 풀링(Maximum Pooling), 지정된 분류 토큰 표현(Classification Token Representation)의 추출이 포함된다. 각 전략의 적합성은 모델 아키텍처와 학습 목표에 의존한다. 토큰 수준 표현에 최적화된 인코더가 임의의 풀링 연산(Arbitrary Pooling Operation)을 통해 반드시 신뢰할 수 있는 문장 임베딩을 생성하는 것은 아니기 때문이다.

유클리드 거리(Euclidean Distance), 내적(Dot Product), 코사인 유사도(Cosine Similarity)는 임베딩 표현을 비교하기 위한 대안적인 수학적 메커니즘을 제공한다. 유클리드 거리는 절대적인 기하학적 거리(Absolute Geometric Separation)를 측정하는 반면, 코사인 유사도는 벡터 크기와 독립적인 방향적 일치성을 강조한다. 내적은 방향적 관계와 벡터 크기를 모두 반영하므로, 적절한 유사도 함수(Similarity Function)의 선택은 임베딩 모델과 해당 모델의 학습 설정(Training Configuration)에 의존한다.

MoverScore는 문맥적 언어 표현(Contextual Linguistic Representation)에 최적 수송 원리(Optimal Transport Principle)를 적용하는 또 다른 임베딩 기반 평가 방식이다. 개별적으로 최대 토큰 유사도를 선택하는 대신 후보 텍스트와 참조 텍스트 사이의 가중 표현(Weighted Representation)을 정렬하는 데 필요한 수송 비용(Transportation Cost)을 추정한다. 이러한 프레임워크는 단어나 짧은 언어 시퀀스 사이의 의미적 관계를 고려하면서 분포 수준 일치성(Distribution-level Correspondence)을 포착할 수 있다.

임베딩 기반 평가 지표는 학습된 벡터 공간(Learned Vector Space) 내부에서 충분하게 표현되지 않을 수 있는 언어적 특성에 여전히 민감하다. 부정 표현(Negation), 반전된 관계(Reversed Relationship), 잘못된 수치 값(Incorrect Numerical Value), 변경된 개체 식별 정보(Altered Entity Identity)를 포함하는 문장은 서로 양립할 수 없는 정보를 표현하면서도 높은 문맥적 유사도를 나타낼 수 있다. 따라서 높은 임베딩 유사도를 사실적 동등성(Factual Equivalence), 논리적 일관성(Logical Consistency), 성공적인 작업 완료(Task Completion)에 대한 결정적인 근거로 해석해서는 안 된다.

장문 문서 평가(Long-document Evaluation)는 트랜스포머 인코더가 일반적으로 최대 입력 시퀀스 길이(Maximum Input Sequence Length)를 제한하기 때문에 추가적인 문제를 발생시킨다. 후보 텍스트나 참조 텍스트를 절단(Truncation)하면 중요한 정보가 제외되고 평가 점수가 왜곡될 수 있다. 청킹(Chunking), 계층적 임베딩 집계(Hierarchical Embedding Aggregation), 텍스트 구절 수준 비교(Passage-level Comparison)는 대안적인 전략을 제공하지만, 그 효과성은 텍스트 경계, 문맥적 의존성(Contextual Dependency), 정보 포괄성이 어떻게 보존되는지에 따라 달라진다.

신뢰할 수 있는 벤치마킹(Reliable Benchmarking)을 위해서는 인코더 버전(Encoder Version), 토큰화 방식(Tokenization Method), 선택된 표현 계층(Representation Layer), 유사도 함수, 가중치 전략, 기준선 재조정 설정(Baseline Rescaling Configuration)을 일관되게 관리해야 한다. BERTScore 구현은 일반적으로 중요한 평가 설정을 문서화하는 데 도움이 되는 설정 식별자(Configuration Identifier)를 제공한다. 서로 다른 인코더나 설정에서 생성된 측정값을 반드시 직접 비교할 수 있는 것은 아니므로, 이러한 세부 정보를 수치 점수와 함께 보고하는 것이 필수적이다.

계산 효율성(Computational Efficiency)은 문맥적 임베딩 평가 지표가 신경망 추론(Neural Network Inference)과 벡터 유사도 계산(Vector Similarity Calculation)을 요구하기 때문에 또 다른 중요한 고려사항이 된다. BERTScore는 일반적으로 전통적인 어휘 중복 평가 지표보다 더 높은 계산 비용(Computational Cost)을 발생시키며, 특히 긴 시퀀스나 대규모 평가 데이터셋을 처리할 때 이러한 차이가 두드러진다. 배치 추론(Batched Inference), 하드웨어 가속(Hardware Acceleration), 재사용 가능한 임베딩의 캐싱(Caching)은 선택된 측정 절차를 유지하면서 평가 처리량(Evaluation Throughput)을 향상시킬 수 있다.

궁극적으로 BERTScore와 임베딩 기반 평가 지표는 전통적인 어휘 매칭을 넘어 문맥적 일치성(Contextual Correspondence)과 의미적 유사성을 평가하기 위한 유용한 메커니즘을 제공한다. 이러한 평가 지표를 어휘 기반 평가 지표(Lexical Metrics), 사실적 일관성 평가(Factual Consistency Assessment), 작업별 평가(Task-specific Evaluation), 인간 판단(Human Judgment)과 통합하면 생성된 언어에 대한 더욱 종합적인 분석이 가능해진다. 이러한 평가 지표의 수학적 기반(Mathematical Foundation), 설정 의존성(Configuration Dependency), 한계를 이해하는 것은 이후의 의미적 유사성 평가(Semantic Similarity Evaluation)를 위한 신뢰할 수 있는 기반을 구축한다.

## 05.06 Semantic Similarity Evaluation [w/Code]

![](images/image7.png){width="7.268055555555556in" height="7.268055555555556in"}

Semantic similarity evaluation is the systematic process of measuring the degree to which two linguistic expressions convey related or equivalent meanings. Unlike traditional lexical evaluation methods that primarily examine exact word overlap, semantic similarity evaluation considers conceptual relationships, contextual information, and linguistic variation. It provides an important foundation for evaluating modern natural language processing systems.

Semantic similarity plays a central role in machine translation, text summarization, question answering, information retrieval, paraphrase detection, and conversational artificial intelligence. These applications frequently produce outputs that differ substantially from reference texts while preserving their intended meanings. Effective evaluation must therefore recognize meaningful correspondence beyond superficial similarities in vocabulary and grammatical structure.

Semantic similarity should be distinguished from lexical similarity and semantic relatedness. Lexical similarity measures correspondence between textual elements, while semantic similarity examines the degree of shared meaning. Semantic relatedness encompasses broader conceptual associations, including relationships between entities that frequently occur together but do not necessarily represent equivalent concepts or interchangeable linguistic expressions.

For example, the terms autonomous robot and self-driving machine may exhibit substantial semantic similarity within an appropriate context. Conversely, the terms robot and battery may exhibit strong semantic relatedness because batteries provide energy for robotic systems, although their meanings are fundamentally different. Evaluation frameworks must distinguish conceptual equivalence from contextual association according to the requirements of the target application.

Semantic Textual Similarity, commonly abbreviated as STS, represents a standardized natural language processing task in which systems estimate the semantic correspondence between pairs of textual sequences. Evaluation datasets typically contain sentence pairs accompanied by human-assigned similarity scores. These scores represent varying degrees of semantic correspondence, ranging from completely unrelated expressions to sentences conveying essentially identical information.

Human similarity annotations frequently employ numerical scales ranging from zero to five, although alternative scoring conventions may be used. Lower scores indicate limited or nonexistent semantic correspondence, while higher scores indicate increasingly similar meanings. Intermediate values represent partial semantic overlap, shared topics, or differences in specific information, allowing evaluation systems to distinguish multiple levels of linguistic similarity.

Embedding-based semantic similarity evaluation transforms linguistic expressions into numerical vectors within learned multidimensional representation spaces. These representations encode statistical relationships, contextual information, and semantic characteristics derived from training data. Similar linguistic expressions are expected to occupy nearby regions within appropriately trained embedding spaces, enabling quantitative comparison through mathematical similarity functions.

Cosine similarity represents one of the most widely employed mathematical measurements for semantic similarity evaluation. It calculates the directional correspondence between two embedding vectors by dividing their dot product by the product of their magnitudes. The resulting value theoretically ranges from negative one to positive one, with larger values generally indicating stronger directional similarity between the represented linguistic expressions.

Cosine similarity is mathematically expressed as cos(θ) = (A · B) / (\|\|A\|\| × \|\|B\|\|), where A and B represent embedding vectors and θ represents the angle between them. This measurement reduces the influence of vector magnitude and emphasizes directional relationships. However, cosine similarity values should not automatically be interpreted as probabilities of semantic equivalence because their distributions depend on the underlying embedding model.

Euclidean distance provides an alternative approach by measuring the geometric separation between two embedding vectors. Smaller distances generally indicate greater representational similarity, while larger distances indicate weaker correspondence. Unlike cosine similarity, Euclidean distance is sensitive to vector magnitude unless normalization is applied. Its suitability depends on the geometric properties and training objectives of the selected embedding model.

Dot product similarity measures correspondence by multiplying corresponding vector components and summing the resulting values. This measurement incorporates both directional similarity and vector magnitude, making it particularly useful for embedding models explicitly trained with dot product objectives. When embedding vectors are normalized to unit length, dot product similarity becomes mathematically equivalent to cosine similarity, simplifying certain evaluation and retrieval operations.

Sentence embedding models provide fixed-dimensional vector representations intended to capture the overall meaning of complete linguistic sequences. Architectures such as Sentence-BERT and related sentence transformers employ specialized training procedures to improve semantic representation quality. These models enable efficient comparison between sentence pairs and support large-scale evaluation involving generated answers, summaries, retrieved passages, and paraphrased expressions.

Bi-encoder architectures independently transform two textual inputs into embedding vectors before calculating their similarity. Because each text can be encoded separately, previously computed embeddings can be stored and reused across multiple comparisons. This architectural property provides substantial computational advantages for large-scale semantic similarity evaluation, document retrieval, duplicate detection, and applications requiring low-latency similarity measurements.

Cross-encoder architectures process two textual inputs jointly within a single neural network, allowing direct attention interactions between their tokens. This approach can capture detailed relationships that independent sentence embeddings may overlook. Cross-encoders frequently provide stronger pairwise semantic similarity predictions, although their computational requirements are generally higher because every candidate pair requires a separate inference operation.

The selection between bi-encoder and cross-encoder evaluation depends on computational constraints, accuracy requirements, and application scale. Bi-encoders are particularly suitable for evaluating large collections of candidate texts, while cross-encoders can provide more detailed assessments of selected text pairs. Hybrid evaluation architectures may combine efficient embedding-based filtering with more computationally intensive pairwise semantic assessment.

Semantic similarity evaluation can also incorporate contextual token-level measurements such as BERTScore. Rather than compressing complete sentences into individual vectors, BERTScore compares contextual representations of individual tokens and aggregates their strongest correspondences. This approach provides complementary information about local semantic alignment and reference content coverage, particularly when evaluating generated texts with different lengths or linguistic structures.

Natural Language Inference, commonly abbreviated as NLI, provides another important perspective for evaluating relationships between textual expressions. NLI models classify sentence pairs according to entailment, contradiction, or neutrality. Unlike conventional similarity measurements, inference-based evaluation explicitly examines whether the information expressed by one sentence logically supports, conflicts with, or remains independent of the information expressed by another sentence.

Semantic similarity and textual entailment are related but fundamentally different concepts. Two sentences may exhibit high semantic similarity because they discuss the same entities and events while expressing contradictory conclusions. Conversely, one sentence may logically entail another without preserving every detail of its meaning. Combining similarity measurements with directional entailment assessment provides a more informative evaluation of semantic relationships.

Bidirectional entailment can provide supplementary evidence of semantic equivalence by examining whether each textual expression logically supports the other. If a candidate sentence entails a reference sentence and the reference sentence also entails the candidate, their meanings may be substantially equivalent. However, inference model limitations, contextual ambiguity, and implicit assumptions prevent bidirectional entailment from serving as an infallible equivalence test.

Negation represents a particularly important challenge for semantic similarity evaluation. Sentences stating that a robotic system is operational and that the same system is not operational contain nearly identical vocabulary and contextual representations while expressing incompatible information. Embedding-based similarity measurements may assign relatively high scores to such sentence pairs, demonstrating the need for contradiction detection and logical consistency assessment.

Numerical consistency introduces additional challenges because small textual changes may substantially alter factual meaning. Statements describing a robot carrying a payload of 100 kilograms and a robot carrying a payload of 500 kilograms may receive high embedding similarity scores despite their significant operational differences. Reliable evaluation of technical content therefore requires supplementary numerical verification, unit consistency assessment, and constraint validation.

Entity consistency is equally important when evaluating generated text containing specific people, organizations, locations, equipment identifiers, or technical components. Replacing one entity with another may preserve sentence structure and general semantic characteristics while changing the underlying factual information. Named entity recognition and entity matching can complement semantic similarity measurements by identifying such substitutions and evaluating their operational significance.

Semantic similarity evaluation must also consider compositional meaning, which emerges from relationships among linguistic elements rather than their individual meanings alone. For example, statements indicating that a robot transports a component and that a component transports a robot contain identical major vocabulary items but describe different relationships. Effective evaluation must account for grammatical roles, directional relationships, and contextual dependencies.

Word sense disambiguation influences semantic similarity because individual words may express different meanings across linguistic contexts. Contextual embedding models attempt to distinguish these meanings through surrounding textual information. Nevertheless, ambiguous terminology, specialized vocabulary, and insufficient contextual evidence may produce inaccurate similarity estimates, particularly when evaluating short expressions or documents originating from unfamiliar application domains.

Semantic similarity benchmarks provide standardized datasets for comparing the effectiveness of representation models and similarity estimation methods. Common examples include the Semantic Textual Similarity Benchmark and datasets developed through SemEval evaluation campaigns. These resources contain annotated sentence pairs covering different similarity levels, linguistic structures, and text domains, supporting systematic assessment against human judgments.

The Semantic Textual Similarity Benchmark, commonly known as STS-B, contains sentence pairs derived from sources such as news headlines, image captions, and online forums. Each pair is associated with a human-assigned semantic similarity score. Evaluating models against these annotations provides information about their ability to reproduce human perceptions of semantic correspondence across diverse linguistic examples.

Pearson correlation is frequently employed to measure the relationship between predicted semantic similarity scores and human-assigned reference scores. It evaluates the strength and direction of linear association between two numerical variables. Higher positive Pearson correlation indicates stronger linear agreement, although correlation alone does not establish that predicted scores are numerically calibrated or free from systematic estimation errors.

Spearman rank correlation evaluates the degree to which predicted similarity rankings correspond to human-assigned rankings. Unlike Pearson correlation, Spearman correlation operates on ranked values and measures monotonic relationships rather than exclusively linear associations. This property makes it useful when evaluation systems correctly preserve relative semantic similarity ordering despite differences in absolute score distributions or numerical scales.

Mean Absolute Error and Root Mean Squared Error provide complementary measurements when predicted similarity scores must correspond directly to numerical reference annotations. Mean Absolute Error measures the average absolute prediction deviation, while Root Mean Squared Error assigns greater influence to large deviations. These metrics help assess numerical calibration when similarity estimates are expected to approximate a predefined human scoring scale.

Threshold-based semantic similarity evaluation converts continuous similarity measurements into categorical decisions. A predefined threshold may determine whether two sentences are classified as semantically equivalent, paraphrased, duplicated, or sufficiently related. The resulting decisions can be evaluated using classification metrics such as accuracy, precision, recall, F1-score, and area under the receiver operating characteristic curve.

Threshold selection should reflect application-specific requirements because different operational environments assign different costs to incorrect similarity decisions. A document deduplication system may prioritize precision to avoid removing distinct information, while a semantic search system may prioritize recall to identify potentially relevant documents. Thresholds should be established using representative validation data rather than arbitrary universal similarity values.

Similarity score calibration addresses the relationship between numerical model outputs and their intended interpretation. Different embedding models may produce substantially different cosine similarity distributions for identical sentence pairs. Calibration procedures can transform raw similarity measurements into more interpretable scores, provided that suitable labeled validation data and clearly defined semantic targets are available for estimating the transformation.

Multilingual semantic similarity evaluation introduces additional complexity because languages differ in grammatical structures, morphological characteristics, vocabulary distributions, and cultural expressions. Multilingual embedding models attempt to represent equivalent meanings within shared vector spaces. Evaluation must examine both within-language and cross-language similarity performance while considering variations in training data coverage and representation quality.

Domain-specific semantic similarity evaluation is particularly important when linguistic expressions contain specialized technical concepts that general-purpose embedding models may represent inadequately. Medical, legal, scientific, and industrial applications frequently require precise interpretation of terminology and contextual relationships. Domain-adapted embedding models and specialized evaluation datasets can improve measurement relevance when validated against appropriate expert judgments.

Long-document semantic similarity evaluation requires strategies for representing extensive textual information without losing important contextual details. Fixed-dimensional document embeddings may compress multiple topics and obscure localized differences. Passage-level comparison, hierarchical embedding aggregation, and section-specific similarity measurements can provide more detailed assessments of information correspondence across lengthy documents and complex generated outputs.

Human evaluation remains an essential component of semantic similarity assessment because linguistic meaning frequently depends on context, intention, domain knowledge, and implicit assumptions. Human annotators can distinguish subtle semantic differences that automated models may overlook. Clear annotation guidelines, multiple independent judgments, and inter-annotator agreement measurements improve reference quality and establish realistic expectations for automated evaluation performance.

Reliable implementation requires documenting embedding model versions, tokenization methods, pooling strategies, vector normalization procedures, similarity functions, and evaluation datasets. Libraries such as Sentence Transformers, Hugging Face Transformers, and scikit-learn provide practical tools for implementing semantic similarity evaluation. Consistent experimental configurations are essential for ensuring reproducibility and meaningful comparisons between alternative evaluation approaches.

Ultimately, semantic similarity evaluation provides a powerful foundation for assessing generated language beyond exact lexical correspondence. Nevertheless, semantic similarity alone cannot guarantee factual correctness, logical consistency, or complete task fulfillment. Integrating embedding-based measurements, inference-based assessment, numerical verification, entity consistency checks, and human judgment establishes a comprehensive foundation for subsequent question answering and information retrieval evaluation.

의미적 유사성 평가(Semantic Similarity Evaluation)는 두 언어적 표현(Linguistic Expression)이 서로 관련되거나 동등한 의미를 전달하는 정도를 체계적으로 측정하는 과정이다. 주로 정확한 단어 중복(Word Overlap)을 검토하는 전통적인 어휘 기반 평가 방식(Lexical Evaluation Method)과 달리 의미적 유사성 평가는 개념적 관계(Conceptual Relationship), 문맥 정보(Contextual Information), 언어적 다양성(Linguistic Variation)을 고려한다. 이는 현대적인 자연어 처리 시스템(Natural Language Processing System)을 평가하기 위한 중요한 기반을 제공한다.

의미적 유사성(Semantic Similarity)은 기계 번역(Machine Translation), 텍스트 요약(Text Summarization), 질의응답(Question Answering), 정보 검색(Information Retrieval), 바꾸어 쓰기 탐지(Paraphrase Detection), 대화형 인공지능(Conversational AI)에서 핵심적인 역할을 수행한다. 이러한 응용 분야에서는 의도된 의미를 보존하면서도 참조 텍스트와 상당히 다른 출력이 생성되는 경우가 많다. 따라서 효과적인 평가는 어휘와 문법 구조의 표면적 유사성(Superficial Similarity)을 넘어 의미 있는 일치성(Meaningful Correspondence)을 인식해야 한다.

의미적 유사성(Semantic Similarity)은 어휘적 유사성(Lexical Similarity) 및 의미적 관련성(Semantic Relatedness)과 구분되어야 한다. 어휘적 유사성은 텍스트 요소 사이의 일치성을 측정하는 반면, 의미적 유사성은 공유되는 의미의 정도를 검토한다. 의미적 관련성은 반드시 동등한 개념이나 상호 교환 가능한 언어적 표현을 나타내지는 않지만 빈번하게 함께 등장하는 개체 사이의 관계를 포함하여 더욱 광범위한 개념적 연관성(Conceptual Association)을 포괄한다.

예를 들어, 자율 로봇(Autonomous Robot)과 자율주행 기계(Self-driving Machine)라는 용어는 적절한 문맥에서 상당한 의미적 유사성을 나타낼 수 있다. 반면 로봇(Robot)과 배터리(Battery)는 배터리가 로봇 시스템에 에너지를 공급하기 때문에 강한 의미적 관련성을 나타낼 수 있지만, 두 용어의 의미는 근본적으로 다르다. 평가 프레임워크(Evaluation Framework)는 대상 응용 분야의 요구사항에 따라 개념적 동등성(Conceptual Equivalence)과 문맥적 연관성(Contextual Association)을 구분해야 한다.

의미적 텍스트 유사성(Semantic Textual Similarity, STS)은 시스템이 텍스트 시퀀스 쌍 사이의 의미적 일치성을 추정하는 표준화된 자연어 처리 작업(Standardized NLP Task)이다. 평가 데이터셋(Evaluation Dataset)은 일반적으로 인간이 할당한 유사도 점수(Human-assigned Similarity Score)가 포함된 문장 쌍(Sentence Pair)으로 구성된다. 이러한 점수는 완전히 관련 없는 표현부터 본질적으로 동일한 정보를 전달하는 문장까지 다양한 수준의 의미적 일치성을 나타낸다.

인간 유사성 주석(Human Similarity Annotation)은 일반적으로 0에서 5까지의 수치 척도(Numerical Scale)를 사용하지만, 다른 점수 산정 규칙(Scoring Convention)이 사용될 수도 있다. 낮은 점수는 제한적이거나 존재하지 않는 의미적 일치성을 나타내며, 높은 점수는 점차 유사해지는 의미를 나타낸다. 중간 점수는 부분적인 의미 중복(Partial Semantic Overlap), 공유된 주제(Shared Topic), 특정 정보의 차이를 나타내므로 평가 시스템이 여러 수준의 언어적 유사성(Linguistic Similarity)을 구분할 수 있도록 한다.

임베딩 기반 의미적 유사성 평가(Embedding-based Semantic Similarity Evaluation)는 언어적 표현을 학습된 다차원 표현 공간(Learned Multidimensional Representation Space) 내부의 수치 벡터(Numerical Vector)로 변환한다. 이러한 표현은 학습 데이터(Training Data)에서 도출된 통계적 관계(Statistical Relationship), 문맥 정보, 의미적 특성(Semantic Characteristics)을 인코딩한다. 유사한 언어적 표현은 적절하게 학습된 임베딩 공간(Embedding Space) 내부에서 가까운 영역에 위치할 것으로 기대되므로 수학적 유사도 함수(Mathematical Similarity Function)를 통한 정량적 비교가 가능해진다.

코사인 유사도(Cosine Similarity)는 의미적 유사성 평가에서 가장 널리 활용되는 수학적 측정 방식 중 하나이다. 두 임베딩 벡터의 내적(Dot Product)을 각 벡터 크기(Vector Magnitude)의 곱으로 나누어 방향적 일치성(Directional Correspondence)을 계산한다. 결과값은 이론적으로 -1에서 +1까지의 범위를 가지며, 일반적으로 값이 클수록 표현된 언어적 표현 사이의 방향적 유사성이 더욱 강하다는 것을 나타낸다.

코사인 유사도(Cosine Similarity)는 수학적으로 cos(θ) = (A · B) / (\|\|A\|\| × \|\|B\|\|)로 표현된다. 여기서 A와 B는 임베딩 벡터(Embedding Vector)를 나타내며, θ는 두 벡터 사이의 각도(Angle)를 나타낸다. 이러한 측정 방식은 벡터 크기의 영향을 감소시키고 방향적 관계(Directional Relationship)를 강조한다. 그러나 코사인 유사도 값의 분포는 기반 임베딩 모델(Underlying Embedding Model)에 의존하므로 이를 의미적 동등성(Semantic Equivalence)의 확률로 자동 해석해서는 안 된다.

유클리드 거리(Euclidean Distance)는 두 임베딩 벡터 사이의 기하학적 거리(Geometric Separation)를 측정하는 대안적인 접근 방식을 제공한다. 일반적으로 거리가 작을수록 표현 유사성(Representational Similarity)이 높으며, 거리가 클수록 일치성이 낮다는 것을 나타낸다. 코사인 유사도와 달리 유클리드 거리는 정규화(Normalization)가 적용되지 않는 경우 벡터 크기에 민감하다. 이러한 측정 방식의 적합성은 선택된 임베딩 모델의 기하학적 특성(Geometric Property)과 학습 목표(Training Objective)에 의존한다.

내적 유사도(Dot Product Similarity)는 대응하는 벡터 성분(Vector Component)을 곱하고 그 결과를 합산함으로써 일치성을 측정한다. 이러한 측정 방식은 방향적 유사성과 벡터 크기를 모두 반영하므로 내적 기반 학습 목표(Dot Product Objective)를 사용하여 명시적으로 학습된 임베딩 모델에 특히 유용하다. 임베딩 벡터가 단위 길이(Unit Length)로 정규화되면 내적 유사도는 수학적으로 코사인 유사도와 동일해지며, 이를 통해 일부 평가 및 검색 연산(Retrieval Operation)을 단순화할 수 있다.

문장 임베딩 모델(Sentence Embedding Model)은 완전한 언어 시퀀스의 전체적인 의미를 포착하도록 설계된 고정 차원 벡터 표현(Fixed-dimensional Vector Representation)을 제공한다. Sentence-BERT와 관련된 문장 트랜스포머(Sentence Transformer) 아키텍처는 의미 표현 품질(Semantic Representation Quality)을 향상시키기 위해 특수화된 학습 절차(Specialized Training Procedure)를 활용한다. 이러한 모델은 문장 쌍 사이의 효율적인 비교를 가능하게 하며, 생성된 답변, 요약문, 검색된 텍스트 구절(Retrieved Passage), 바꾸어 쓴 표현(Paraphrased Expression)을 포함하는 대규모 평가를 지원한다.

바이 인코더 아키텍처(Bi-encoder Architecture)는 유사도를 계산하기 전에 두 텍스트 입력을 독립적으로 임베딩 벡터로 변환한다. 각 텍스트를 개별적으로 인코딩할 수 있으므로 이전에 계산된 임베딩을 저장하고 여러 비교 작업에서 재사용할 수 있다. 이러한 아키텍처 특성은 대규모 의미적 유사성 평가, 문서 검색(Document Retrieval), 중복 탐지(Duplicate Detection), 낮은 지연시간의 유사도 측정(Low-latency Similarity Measurement)을 요구하는 응용 분야에서 상당한 계산적 이점(Computational Advantage)을 제공한다.

크로스 인코더 아키텍처(Cross-encoder Architecture)는 하나의 신경망 내부에서 두 텍스트 입력을 공동으로 처리하여 각 입력의 토큰 사이에 직접적인 어텐션 상호작용(Attention Interaction)이 발생할 수 있도록 한다. 이러한 접근 방식은 독립적인 문장 임베딩이 놓칠 수 있는 세부적인 관계를 포착할 수 있다. 크로스 인코더는 보다 우수한 쌍별 의미적 유사성 예측(Pairwise Semantic Similarity Prediction)을 제공하는 경우가 많지만, 모든 후보 쌍에 대해 별도의 추론 연산(Inference Operation)이 필요하므로 일반적으로 더 높은 계산 요구사항(Computational Requirement)을 가진다.

바이 인코더(Bi-encoder)와 크로스 인코더(Cross-encoder) 평가 방식 사이의 선택은 계산 제약조건(Computational Constraint), 정확도 요구사항(Accuracy Requirement), 응용 시스템의 규모(Application Scale)에 의존한다. 바이 인코더는 대규모 후보 텍스트 집합을 평가하는 데 특히 적합하며, 크로스 인코더는 선택된 텍스트 쌍에 대해 더욱 세부적인 평가를 제공할 수 있다. 하이브리드 평가 아키텍처(Hybrid Evaluation Architecture)는 효율적인 임베딩 기반 필터링(Embedding-based Filtering)과 더 많은 계산을 요구하는 쌍별 의미 평가(Pairwise Semantic Assessment)를 결합할 수 있다.

의미적 유사성 평가는 BERTScore와 같은 문맥적 토큰 수준 측정(Contextual Token-level Measurement)을 통합할 수도 있다. BERTScore는 완전한 문장을 하나의 벡터로 압축하는 대신 개별 토큰의 문맥적 표현(Contextual Representation)을 비교하고 가장 강한 일치성을 집계한다. 이러한 접근 방식은 국소적 의미 정렬(Local Semantic Alignment)과 참조 콘텐츠 포괄성(Reference Content Coverage)에 관한 보완적인 정보를 제공하며, 특히 서로 다른 길이나 언어 구조를 가진 생성 텍스트를 평가할 때 유용하다.

자연어 추론(Natural Language Inference, NLI)은 텍스트 표현 사이의 관계를 평가하기 위한 또 다른 중요한 관점을 제공한다. 자연어 추론 모델(NLI Model)은 문장 쌍을 함의(Entailment), 모순(Contradiction), 중립(Neutrality)으로 분류한다. 기존의 유사도 측정과 달리 추론 기반 평가(Inference-based Evaluation)는 한 문장이 표현하는 정보가 다른 문장이 표현하는 정보를 논리적으로 뒷받침하는지, 충돌하는지, 또는 독립적인 관계를 유지하는지를 명시적으로 검토한다.

의미적 유사성(Semantic Similarity)과 텍스트 함의(Textual Entailment)는 서로 관련되어 있지만 근본적으로 다른 개념이다. 두 문장이 동일한 개체와 사건을 다루면서 서로 모순되는 결론을 표현하는 경우에도 높은 의미적 유사성을 나타낼 수 있다. 반대로 하나의 문장이 자신의 의미에 포함된 모든 세부 정보를 보존하지 않으면서 다른 문장을 논리적으로 함의할 수도 있다. 유사도 측정과 방향성 함의 평가(Directional Entailment Assessment)를 결합하면 의미적 관계에 대해 더욱 풍부한 정보를 제공하는 평가가 가능해진다.

양방향 함의(Bidirectional Entailment)는 각각의 텍스트 표현이 상대방의 표현을 논리적으로 뒷받침하는지를 검토함으로써 의미적 동등성에 대한 보완적인 근거를 제공할 수 있다. 후보 문장(Candidate Sentence)이 참조 문장(Reference Sentence)을 함의하고 참조 문장 역시 후보 문장을 함의한다면, 두 문장의 의미는 상당히 동등할 수 있다. 그러나 추론 모델의 한계(Inference Model Limitation), 문맥적 모호성(Contextual Ambiguity), 암묵적 가정(Implicit Assumption)으로 인해 양방향 함의를 오류가 발생하지 않는 완벽한 동등성 검증(Equivalence Test) 수단으로 사용할 수는 없다.

부정 표현(Negation)은 의미적 유사성 평가에서 특히 중요한 문제를 나타낸다. 로봇 시스템이 작동 중이라고 설명하는 문장과 동일한 시스템이 작동 중이 아니라고 설명하는 문장은 거의 동일한 어휘와 문맥적 표현을 포함하지만 서로 양립할 수 없는 정보를 전달한다. 임베딩 기반 유사도 측정(Embedding-based Similarity Measurement)은 이러한 문장 쌍에 상대적으로 높은 점수를 부여할 수 있으며, 이는 모순 탐지(Contradiction Detection)와 논리적 일관성 평가(Logical Consistency Assessment)의 필요성을 보여준다.

수치적 일관성(Numerical Consistency)은 작은 텍스트 변경이 사실적 의미를 상당히 변화시킬 수 있기 때문에 추가적인 문제를 발생시킨다. 로봇이 100kg의 적재하중(Payload)을 운반한다고 설명하는 문장과 500kg의 적재하중을 운반한다고 설명하는 문장은 운영상 상당한 차이가 있음에도 높은 임베딩 유사도 점수를 받을 수 있다. 따라서 기술 콘텐츠(Technical Content)를 신뢰성 있게 평가하기 위해서는 보완적인 수치 검증(Numerical Verification), 단위 일관성 평가(Unit Consistency Assessment), 제약조건 검증(Constraint Validation)이 필요하다.

개체 일관성(Entity Consistency)은 특정 인물, 조직, 위치, 장비 식별자(Equipment Identifier), 기술 구성요소(Technical Component)를 포함하는 생성 텍스트를 평가할 때 마찬가지로 중요하다. 하나의 개체를 다른 개체로 대체하면 문장 구조와 전반적인 의미적 특성을 보존하면서도 기반 사실 정보(Underlying Factual Information)가 변경될 수 있다. 개체명 인식(Named Entity Recognition, NER)과 개체 매칭(Entity Matching)은 이러한 대체를 식별하고 운영상 중요성을 평가함으로써 의미적 유사도 측정을 보완할 수 있다.

의미적 유사성 평가는 개별 언어 요소의 의미만이 아니라 요소 사이의 관계에서 발생하는 구성적 의미(Compositional Meaning)도 고려해야 한다. 예를 들어, 로봇이 부품을 운반한다는 문장과 부품이 로봇을 운반한다는 문장은 동일한 주요 어휘 항목(Vocabulary Item)을 포함하지만 서로 다른 관계를 설명한다. 효과적인 평가는 문법적 역할(Grammatical Role), 방향적 관계(Directional Relationship), 문맥적 의존성(Contextual Dependency)을 고려해야 한다.

단어 의미 중의성 해소(Word Sense Disambiguation, WSD)는 개별 단어가 서로 다른 언어적 문맥에서 다른 의미를 표현할 수 있기 때문에 의미적 유사성에 영향을 미친다. 문맥적 임베딩 모델(Contextual Embedding Model)은 주변 텍스트 정보를 통해 이러한 의미를 구분하고자 한다. 그럼에도 불구하고 모호한 용어(Ambiguous Terminology), 전문 어휘(Specialized Vocabulary), 불충분한 문맥적 근거(Contextual Evidence)는 부정확한 유사도 추정값(Similarity Estimate)을 생성할 수 있으며, 특히 짧은 표현이나 익숙하지 않은 응용 도메인에서 생성된 문서를 평가할 때 이러한 문제가 두드러진다.

의미적 유사성 벤치마크(Semantic Similarity Benchmark)는 표현 모델(Representation Model)과 유사도 추정 방식(Similarity Estimation Method)의 효과성을 비교하기 위한 표준화된 데이터셋을 제공한다. 대표적인 예로 의미적 텍스트 유사성 벤치마크(Semantic Textual Similarity Benchmark)와 SemEval 평가 캠페인(Evaluation Campaign)을 통해 개발된 데이터셋이 있다. 이러한 자원은 서로 다른 유사성 수준, 언어 구조, 텍스트 도메인을 포함하는 주석이 지정된 문장 쌍으로 구성되며, 인간 판단(Human Judgment)을 기준으로 체계적인 평가를 지원한다.

일반적으로 STS-B로 알려진 의미적 텍스트 유사성 벤치마크(Semantic Textual Similarity Benchmark)는 뉴스 제목(News Headline), 이미지 캡션(Image Caption), 온라인 포럼(Online Forum)과 같은 출처에서 수집된 문장 쌍을 포함한다. 각 문장 쌍에는 인간이 할당한 의미적 유사도 점수(Human-assigned Semantic Similarity Score)가 연결되어 있다. 이러한 주석을 기준으로 모델을 평가하면 다양한 언어적 사례에서 인간이 인식하는 의미적 일치성을 재현하는 모델의 능력에 관한 정보를 얻을 수 있다.

피어슨 상관계수(Pearson Correlation)는 예측된 의미적 유사도 점수와 인간이 할당한 참조 점수 사이의 관계를 측정하기 위해 자주 활용된다. 이 지표는 두 수치 변수(Numerical Variable) 사이의 선형적 연관성(Linear Association)의 강도와 방향을 평가한다. 높은 양의 피어슨 상관계수는 더욱 강한 선형적 일치성을 나타내지만, 상관관계(Correlation)만으로 예측 점수가 수치적으로 보정되었거나 체계적인 추정 오류(Systematic Estimation Error)가 없다는 것을 확립할 수는 없다.

스피어만 순위 상관계수(Spearman Rank Correlation)는 예측된 유사도 순위(Similarity Ranking)가 인간이 할당한 순위와 일치하는 정도를 평가한다. 피어슨 상관계수와 달리 스피어만 상관계수는 순위화된 값(Ranked Value)을 기반으로 작동하며, 선형적 관계에만 국한되지 않고 단조 관계(Monotonic Relationship)를 측정한다. 이러한 특성은 평가 시스템이 절대적인 점수 분포(Absolute Score Distribution)나 수치 척도의 차이에도 불구하고 상대적인 의미적 유사성 순서를 올바르게 보존하는 경우 유용하다.

평균 절대 오차(Mean Absolute Error, MAE)와 평균 제곱근 오차(Root Mean Squared Error, RMSE)는 예측된 유사도 점수가 수치적 참조 주석(Numerical Reference Annotation)과 직접적으로 일치해야 하는 경우 보완적인 측정값을 제공한다. 평균 절대 오차는 예측 편차(Prediction Deviation)의 절댓값에 대한 평균을 측정하며, 평균 제곱근 오차는 큰 편차에 더 높은 영향을 부여한다. 이러한 평가 지표는 유사도 추정값이 사전에 정의된 인간 평가 척도(Human Scoring Scale)에 근접해야 하는 경우 수치적 보정(Numerical Calibration)을 평가하는 데 도움이 된다.

임계값 기반 의미적 유사성 평가(Threshold-based Semantic Similarity Evaluation)는 연속적인 유사도 측정값을 범주형 결정(Categorical Decision)으로 변환한다. 사전에 정의된 임계값(Predefined Threshold)은 두 문장이 의미적으로 동등한지, 바꾸어 쓴 표현인지, 중복된 표현인지, 또는 충분한 관련성을 가지는지를 결정할 수 있다. 결과로 생성된 결정은 정확도(Accuracy), 정밀도(Precision), 재현율(Recall), F1 점수(F1-score), 수신자 조작 특성 곡선 아래 면적(Area Under the Receiver Operating Characteristic Curve, ROC-AUC)과 같은 분류 평가 지표(Classification Metrics)를 사용하여 평가할 수 있다.

임계값 선택(Threshold Selection)은 서로 다른 운영 환경에서 잘못된 유사성 판단에 서로 다른 비용을 부여하기 때문에 응용 분야별 요구사항(Application-specific Requirement)을 반영해야 한다. 문서 중복 제거 시스템(Document Deduplication System)은 서로 다른 정보가 제거되는 것을 방지하기 위해 정밀도를 우선시할 수 있으며, 의미 기반 검색 시스템(Semantic Search System)은 잠재적으로 관련된 문서를 식별하기 위해 재현율을 우선시할 수 있다. 임계값은 임의의 보편적인 유사도 값이 아닌 대표성 있는 검증 데이터(Representative Validation Data)를 기반으로 설정해야 한다.

유사도 점수 보정(Similarity Score Calibration)은 모델의 수치적 출력(Numerical Model Output)과 의도된 해석(Intended Interpretation) 사이의 관계를 다룬다. 서로 다른 임베딩 모델은 동일한 문장 쌍에 대해서도 상당히 다른 코사인 유사도 분포(Cosine Similarity Distribution)를 생성할 수 있다. 보정 절차(Calibration Procedure)는 변환 관계를 추정하기 위한 적절한 라벨이 지정된 검증 데이터(Labeled Validation Data)와 명확하게 정의된 의미적 목표(Semantic Target)가 제공되는 경우 원시 유사도 측정값(Raw Similarity Measurement)을 더욱 해석하기 쉬운 점수로 변환할 수 있다.

다국어 의미적 유사성 평가(Multilingual Semantic Similarity Evaluation)는 언어마다 문법 구조(Grammatical Structure), 형태론적 특성(Morphological Characteristics), 어휘 분포(Vocabulary Distribution), 문화적 표현(Cultural Expression)이 다르기 때문에 추가적인 복잡성을 발생시킨다. 다국어 임베딩 모델(Multilingual Embedding Model)은 공유 벡터 공간(Shared Vector Space) 내부에서 동등한 의미를 표현하고자 한다. 평가 과정에서는 학습 데이터 지원 범위(Training Data Coverage)와 표현 품질(Representation Quality)의 차이를 고려하면서 동일 언어 내 유사성(Within-language Similarity)과 교차 언어 유사성(Cross-language Similarity) 성능을 모두 검토해야 한다.

도메인 특화 의미적 유사성 평가(Domain-specific Semantic Similarity Evaluation)는 언어적 표현이 범용 임베딩 모델(General-purpose Embedding Model)에서 충분하게 표현되지 않을 수 있는 전문 기술 개념(Specialized Technical Concept)을 포함하는 경우 특히 중요하다. 의료, 법률, 과학, 산업 응용 분야에서는 전문 용어와 문맥적 관계에 대한 정밀한 해석이 빈번하게 요구된다. 도메인 적응 임베딩 모델(Domain-adapted Embedding Model)과 특수화된 평가 데이터셋(Specialized Evaluation Dataset)은 적절한 전문가 판단(Expert Judgment)을 기준으로 검증되는 경우 측정 관련성(Measurement Relevance)을 향상시킬 수 있다.

장문 문서 의미적 유사성 평가(Long-document Semantic Similarity Evaluation)는 중요한 문맥적 세부 정보를 손실하지 않으면서 광범위한 텍스트 정보를 표현하기 위한 전략을 필요로 한다. 고정 차원 문서 임베딩(Fixed-dimensional Document Embedding)은 여러 주제를 압축하고 국소적인 차이(Localized Difference)를 가릴 수 있다. 텍스트 구절 수준 비교(Passage-level Comparison), 계층적 임베딩 집계(Hierarchical Embedding Aggregation), 섹션별 유사도 측정(Section-specific Similarity Measurement)은 긴 문서와 복잡한 생성 출력 전반의 정보 일치성(Information Correspondence)에 대해 더욱 세부적인 평가를 제공할 수 있다.

인간 평가(Human Evaluation)는 언어적 의미가 문맥, 의도(Intention), 도메인 지식(Domain Knowledge), 암묵적 가정에 의존하는 경우가 많기 때문에 의미적 유사성 평가의 필수적인 구성요소로 유지된다. 인간 주석자(Human Annotator)는 자동화된 모델이 놓칠 수 있는 미묘한 의미적 차이(Subtle Semantic Difference)를 구분할 수 있다. 명확한 주석 지침(Annotation Guidelines), 복수의 독립적인 판단(Multiple Independent Judgments), 주석자 간 일치도 측정(Inter-annotator Agreement Measurement)은 참조 데이터의 품질을 향상시키고 자동 평가 성능(Automated Evaluation Performance)에 대한 현실적인 기대 수준을 확립한다.

신뢰할 수 있는 구현(Reliable Implementation)을 위해서는 임베딩 모델 버전(Embedding Model Version), 토큰화 방식(Tokenization Method), 풀링 전략(Pooling Strategy), 벡터 정규화 절차(Vector Normalization Procedure), 유사도 함수(Similarity Function), 평가 데이터셋을 문서화해야 한다. Sentence Transformers, Hugging Face Transformers, scikit-learn과 같은 라이브러리는 의미적 유사성 평가를 구현하기 위한 실질적인 도구를 제공한다. 일관된 실험 설정(Experimental Configuration)은 재현성(Reproducibility)을 보장하고 서로 다른 평가 접근 방식 사이의 의미 있는 비교를 수행하기 위해 필수적이다.

궁극적으로 의미적 유사성 평가(Semantic Similarity Evaluation)는 정확한 어휘 일치성을 넘어 생성된 언어를 평가하기 위한 강력한 기반을 제공한다. 그럼에도 불구하고 의미적 유사성만으로는 사실적 정확성(Factual Correctness), 논리적 일관성(Logical Consistency), 완전한 작업 충족(Task Fulfillment)을 보장할 수 없다. 임베딩 기반 측정(Embedding-based Measurement), 추론 기반 평가(Inference-based Assessment), 수치 검증(Numerical Verification), 개체 일관성 검사(Entity Consistency Check), 인간 판단(Human Judgment)을 통합하면 이후의 질의응답 평가(Question Answering Evaluation)와 정보 검색 평가(Information Retrieval Evaluation)를 위한 종합적인 기반을 구축할 수 있다.

## 05.07 Question Answering EM F1 [w/Code]

![](images/image8.png){width="7.268055555555556in" height="7.268055555555556in"}

Question answering evaluation is the systematic process of measuring the ability of natural language processing systems to generate or identify correct answers to given questions. Unlike conventional text classification, question answering frequently requires variable-length textual outputs that may contain specific entities, numerical values, descriptive phrases, or complete explanations. Exact Match and token-level F1-score provide standardized foundations for evaluating such outputs.

Question answering systems can be categorized into extractive, abstractive, open-domain, closed-domain, and knowledge-based approaches. Extractive systems identify answer spans within supplied documents, while abstractive systems generate answers using learned linguistic representations. Although these approaches differ in their operational mechanisms, evaluation generally requires determining whether predicted answers correspond to acceptable reference answers.

Reference-based question answering evaluation compares a predicted answer with one or more human-annotated reference answers associated with a particular question. Reference answers represent acceptable responses according to predefined annotation guidelines. Reliable evaluation depends on reference quality, question clarity, answer completeness, and consistent interpretation of linguistic variations that may occur across different valid responses.

Exact Match, commonly abbreviated as EM, measures whether a predicted answer is identical to a reference answer after applying predefined normalization procedures. Each prediction receives a score of one when an exact match occurs and zero otherwise. The overall Exact Match score is calculated by averaging these binary outcomes across all evaluated questions, providing a direct measurement of complete answer correctness under the selected matching rules.

Exact Match is mathematically expressed as EM = (1/N) × Σ I(pᵢ = rᵢ), where N represents the number of evaluated questions, pᵢ represents the normalized predicted answer, rᵢ represents the normalized reference answer, and I represents an indicator function. When multiple reference answers are available, a prediction may receive full credit if it exactly matches any acceptable normalized reference.

For example, suppose a question asks which city is the capital of South Korea, and the reference answer is Seoul. A prediction containing Seoul receives an Exact Match score of one, while a prediction containing Busan receives zero. Depending on the normalization rules, a prediction containing Seoul, South Korea may also receive zero despite including the correct city, demonstrating the strictness of exact matching.

Answer normalization provides an important mechanism for reducing evaluation sensitivity to superficial textual differences. Common normalization procedures include converting text to lowercase, removing punctuation, eliminating selected articles, and standardizing whitespace. These operations allow evaluation systems to recognize answers that differ only in formatting while preserving the fundamental requirement for exact correspondence between normalized textual outputs.

The normalization procedure must be adapted to the linguistic and operational characteristics of the evaluation task. Removing English articles such as a, an, and the may be appropriate for general English question answering benchmarks. However, punctuation, capitalization, and other textual elements may carry essential information in programming, mathematics, scientific terminology, equipment identifiers, and specialized technical documentation.

Exact Match provides an intuitive and computationally efficient evaluation metric, particularly when questions require short and unambiguous answers. Its strict scoring mechanism is useful for evaluating entity names, dates, locations, and other clearly defined textual responses. Nevertheless, Exact Match cannot distinguish partially correct answers from completely incorrect answers because every nonmatching prediction receives the same score of zero.

Token-level F1-score addresses this limitation by measuring the degree of overlap between predicted and reference answer tokens. Rather than requiring complete textual correspondence, it assigns partial credit according to the number of shared tokens. This approach provides a more graduated assessment of answer quality, particularly when predictions contain additional information or omit certain components of a reference answer.

The token-level evaluation process begins by applying the selected normalization procedure to both predicted and reference answers. The normalized texts are subsequently divided into tokens, commonly through whitespace-based tokenization in English question answering benchmarks. The resulting token collections are compared using occurrence counts, ensuring that repeated tokens cannot receive unlimited credit from a single corresponding reference token.

Token-level precision measures the proportion of predicted answer tokens that correspond to reference answer tokens. It is calculated as P = C / M, where C represents the number of overlapping token occurrences and M represents the total number of predicted tokens. High precision indicates that a predicted answer contains relatively little extraneous textual information compared with the selected reference answer.

Token-level recall measures the proportion of reference answer tokens successfully represented within the predicted answer. It is calculated as R = C / K, where K represents the total number of reference tokens. High recall indicates that the prediction preserves a substantial portion of the reference answer, although token overlap alone does not establish that the corresponding information is expressed correctly or coherently.

The token-level F1-score combines precision and recall through their harmonic mean, expressed as F1 = 2 × P × R / (P + R). When no token overlap exists between nonempty answers, the F1-score is generally defined as zero. When predicted and reference answers contain identical normalized token multisets, the F1-score reaches one, even if the tokens appear in different orders.

For example, consider a reference answer containing the phrase autonomous mobile robot and a predicted answer containing mobile robot. Two of the two predicted tokens overlap with the reference, producing a precision of 1.0. Two of the three reference tokens are recovered, producing a recall of approximately 0.667. The resulting F1-score is 0.8, while the Exact Match score remains zero.

Consider another example in which the reference answer is industrial robot and the predicted answer is advanced industrial robot system. Two of the four predicted tokens overlap with the reference, producing a precision of 0.5, while both reference tokens are recovered, producing a recall of 1.0. The resulting F1-score is approximately 0.667, demonstrating how additional information can reduce precision without reducing recall.

Repeated tokens must be handled through multiset intersection rather than unrestricted membership matching. For each unique token, the number of matching occurrences is limited to the smaller occurrence count in the prediction and reference. This mechanism prevents repetitive answer generation from artificially increasing overlap measurements and ensures that precision and recall reflect the actual distribution of answer tokens.

Exact Match and token-level F1-score provide complementary perspectives on question answering performance. Exact Match measures complete normalized answer correspondence, while F1-score measures partial lexical agreement. Reporting both metrics helps distinguish systems that consistently generate complete reference answers from systems that frequently identify relevant information but exhibit incomplete, excessive, or differently formatted responses.

Dataset-level question answering F1-score is commonly calculated by averaging individual question-level F1-scores across the evaluation dataset. This aggregation procedure assigns equal importance to each evaluated question regardless of answer length. It differs from corpus-level micro-averaging, which aggregates token counts across all predictions and may assign greater influence to questions associated with longer reference answers.

Multiple reference answers improve evaluation flexibility by representing alternative acceptable responses. For example, a geographical location may be expressed using its full official name, an abbreviation, or a commonly accepted alternative name. Standard evaluation procedures may calculate Exact Match and F1-score against every available reference and independently select the maximum score for each metric.

The Stanford Question Answering Dataset, commonly abbreviated as SQuAD, provides a representative benchmark for evaluating extractive question answering systems. Questions are associated with textual passages and human-annotated answer spans. Its evaluation framework popularized the combined use of normalized Exact Match and token-level F1-score, supporting standardized comparisons between different question answering architectures.

SQuAD 2.0 extends extractive question answering evaluation by incorporating unanswerable questions alongside answerable questions. These questions are designed so that the supplied passage does not contain sufficient information to determine a valid answer. Evaluation must therefore examine both answer extraction capability and the ability to abstain from generating unsupported responses when appropriate evidence is unavailable.

Unanswerable question evaluation requires explicit treatment of empty predicted and reference answers. Under commonly used SQuAD 2.0 scoring conventions, an empty prediction receives full credit when the reference indicates that no answer exists. If only one of the predicted and reference answers is empty, the corresponding Exact Match and F1-score are zero, reflecting an incorrect answerability decision.

Answerability thresholds determine whether a question answering system produces an answer or abstains based on an estimated probability that no valid answer exists. Adjusting this threshold influences the balance between answering supported questions and avoiding unsupported predictions. Threshold selection should be performed using representative validation data, while answerable and unanswerable question performance should also be reported separately.

Extractive question answering systems frequently predict starting and ending token positions within a supplied context. Although Exact Match and token-level F1-score evaluate the resulting answer text, they do not necessarily verify whether the model selected the correct occurrence of an answer within the document. Span-level evaluation and evidence localization metrics can provide supplementary information about the reliability of answer extraction.

Abstractive question answering introduces additional evaluation challenges because generated answers may express correct information using vocabulary that differs from the reference. A semantically valid paraphrase may receive low Exact Match and token-level F1-scores despite answering the question correctly. Consequently, embedding-based semantic similarity, natural language inference, and human evaluation can provide important complementary assessments.

Token-level F1-score does not explicitly consider grammatical structure or token ordering because it primarily measures overlapping token occurrences. Two answers may contain identical tokens while expressing different relationships between entities or events. This limitation becomes particularly important when questions require explanations, causal reasoning, directional relationships, or descriptions of complex operational procedures.

Numerical question answering requires particular attention to value equivalence, measurement units, rounding conventions, and acceptable tolerances. Answers expressed as 1,000 meters and 1 kilometer may be numerically equivalent while exhibiting limited lexical overlap. Conversely, answers containing nearly identical wording but different numerical values may receive relatively high F1-scores despite being factually incorrect.

Entity-based question answering presents similar challenges because equivalent entities may be represented through abbreviations, aliases, alternative spellings, or multilingual names. Entity normalization and canonical identifier matching can improve evaluation reliability when appropriate knowledge resources are available. However, normalization rules must avoid incorrectly merging distinct entities that share similar names or contextual characteristics.

List-based question answering may require identifying multiple correct items rather than generating a single contiguous answer. In these cases, item-level precision, recall, and F1-score can provide more meaningful measurements than unrestricted token overlap. Evaluation procedures should explicitly define item boundaries, duplicate handling, ordering requirements, and whether partially correct items qualify for recognition.

Long-form question answering requires evaluating multiple factual statements, explanations, and supporting arguments within a generated response. Traditional Exact Match is generally too restrictive for such outputs, while token-level F1-score may reward superficial vocabulary overlap. Claim-level correctness, information completeness, factual consistency, evidence attribution, and human judgment provide more appropriate complementary evaluation dimensions.

Open-domain question answering introduces an additional distinction between retrieving relevant information and generating correct answers. A system may produce an accurate answer despite retrieving irrelevant documents, or retrieve appropriate evidence while generating an incorrect response. Exact Match and token-level F1-score evaluate final answer correspondence but cannot independently characterize the effectiveness of the underlying retrieval process.

Reliable question answering evaluation should include performance analysis across question types, answer lengths, reasoning requirements, application domains, and answerability categories. Aggregate scores may conceal weaknesses in numerical reasoning, temporal interpretation, multi-hop reasoning, or specialized technical knowledge. Category-specific evaluation helps identify systematic failure patterns and supports targeted improvements to model architecture and training procedures.

Practical implementation requires consistent normalization functions, tokenization rules, reference selection procedures, empty-answer handling, aggregation strategies, and evaluation dataset versions. Official SQuAD evaluation scripts and commonly available natural language processing libraries provide reproducible implementations of Exact Match and token-level F1-score. Documenting these configurations is essential for ensuring meaningful comparisons across experimental environments.

Ultimately, Exact Match and token-level F1-score provide computationally efficient and standardized foundations for evaluating question answering systems. Their complementary measurements characterize complete answer correspondence and partial lexical agreement, but they cannot independently guarantee semantic correctness, factual reliability, or evidence quality. Integrating these metrics with semantic assessment, retrieval evaluation, and evidence verification establishes a comprehensive framework for subsequent retrieval and retrieval-augmented generation evaluation.

질의응답 평가(Question Answering Evaluation)는 자연어 처리 시스템(Natural Language Processing System)이 주어진 질문에 대해 정확한 답변을 생성하거나 식별하는 능력을 체계적으로 측정하는 과정이다. 기존의 텍스트 분류(Text Classification)와 달리 질의응답은 특정 개체, 수치 값, 설명적 구문 또는 완전한 설명을 포함할 수 있는 가변 길이 텍스트 출력(Variable-length Textual Output)을 요구하는 경우가 많다. 완전 일치(Exact Match, EM)와 토큰 수준 F1 점수(Token-level F1-score)는 이러한 출력을 평가하기 위한 표준화된 기반을 제공한다.

질의응답 시스템(Question Answering System)은 추출형(Extractive), 추상형(Abstractive), 개방형 도메인(Open-domain), 폐쇄형 도메인(Closed-domain), 지식 기반(Knowledge-based) 접근 방식으로 분류할 수 있다. 추출형 시스템은 제공된 문서 내부에서 답변 범위(Answer Span)를 식별하는 반면, 추상형 시스템은 학습된 언어적 표현(Learned Linguistic Representation)을 활용하여 답변을 생성한다. 이러한 접근 방식은 작동 메커니즘(Operational Mechanism)에서 차이가 있지만, 일반적으로 평가 과정에서는 예측 답변이 허용 가능한 참조 답변과 일치하는지를 판단해야 한다.

참조 기반 질의응답 평가(Reference-based Question Answering Evaluation)는 예측 답변(Predicted Answer)을 특정 질문과 연결된 하나 이상의 인간 주석 참조 답변(Human-annotated Reference Answer)과 비교한다. 참조 답변은 사전에 정의된 주석 지침(Annotation Guidelines)에 따라 허용 가능한 응답을 나타낸다. 신뢰할 수 있는 평가는 참조 답변의 품질(Reference Quality), 질문의 명확성(Question Clarity), 답변의 완전성(Answer Completeness), 서로 다른 유효한 응답에서 발생할 수 있는 언어적 다양성(Linguistic Variation)에 대한 일관된 해석에 의존한다.

일반적으로 EM으로 약칭되는 완전 일치(Exact Match)는 사전에 정의된 정규화 절차(Normalization Procedure)를 적용한 후 예측 답변이 참조 답변과 동일한지를 측정한다. 각각의 예측은 완전하게 일치하는 경우 1점을 부여받고, 그렇지 않은 경우 0점을 부여받는다. 전체 완전 일치 점수(Exact Match Score)는 평가 대상인 모든 질문에 대한 이러한 이진 결과(Binary Outcome)를 평균하여 계산하며, 선택된 일치 규칙(Matching Rule)에 따른 완전한 답변 정확성을 직접적으로 측정한다.

완전 일치(Exact Match)는 수학적으로 EM = (1/N) × Σ I(pᵢ = rᵢ)로 표현된다. 여기서 N은 평가 대상 질문의 수를 나타내며, pᵢ는 정규화된 예측 답변(Normalized Predicted Answer), rᵢ는 정규화된 참조 답변(Normalized Reference Answer), I는 지시 함수(Indicator Function)를 나타낸다. 복수의 참조 답변(Multiple Reference Answers)이 제공되는 경우 예측 답변이 허용 가능한 정규화된 참조 답변 중 하나와 완전하게 일치하면 만점을 받을 수 있다.

예를 들어, 대한민국의 수도가 어느 도시인지를 묻는 질문에서 참조 답변이 서울(Seoul)이라고 가정할 수 있다. 서울을 포함하는 예측 답변은 완전 일치 점수 1점을 받는 반면, 부산(Busan)을 포함하는 예측 답변은 0점을 받는다. 정규화 규칙(Normalization Rule)에 따라 대한민국 서울(Seoul, South Korea)이라는 예측 답변은 올바른 도시명을 포함하고 있음에도 0점을 받을 수 있다. 이는 완전 일치 평가의 엄격성(Strictness)을 보여준다.

답변 정규화(Answer Normalization)는 표면적인 텍스트 차이(Superficial Textual Difference)에 대한 평가 민감도를 감소시키기 위한 중요한 메커니즘을 제공한다. 일반적인 정규화 절차에는 텍스트의 소문자 변환(Lowercase Conversion), 문장부호 제거(Punctuation Removal), 특정 관사 제거(Article Removal), 공백 표준화(Whitespace Standardization)가 포함된다. 이러한 연산은 정규화된 텍스트 출력 사이의 완전한 일치라는 기본 요구사항을 유지하면서도 형식에서만 차이가 발생하는 답변을 평가 시스템이 동일하게 인식할 수 있도록 한다.

정규화 절차(Normalization Procedure)는 평가 작업의 언어적 특성(Linguistic Characteristics)과 운영적 특성(Operational Characteristics)에 맞게 조정되어야 한다. a, an, the와 같은 영어 관사(English Article)를 제거하는 것은 일반적인 영어 질의응답 벤치마크에서 적절할 수 있다. 그러나 프로그래밍(Programming), 수학(Mathematics), 과학 용어(Scientific Terminology), 장비 식별자(Equipment Identifier), 전문 기술 문서(Specialized Technical Documentation)에서는 문장부호, 대소문자 및 기타 텍스트 요소가 필수적인 정보를 전달할 수 있다.

완전 일치(Exact Match)는 특히 질문이 짧고 명확한 답변을 요구하는 경우 직관적이고 계산 효율적인 평가 지표(Computationally Efficient Evaluation Metric)를 제공한다. 엄격한 점수 산정 메커니즘(Strict Scoring Mechanism)은 개체명(Entity Name), 날짜(Date), 위치(Location), 기타 명확하게 정의된 텍스트 응답을 평가하는 데 유용하다. 그럼에도 불구하고 완전 일치는 일치하지 않는 모든 예측에 동일한 0점을 부여하기 때문에 부분적으로 정확한 답변과 완전히 잘못된 답변을 구분할 수 없다.

토큰 수준 F1 점수(Token-level F1-score)는 예측 답변과 참조 답변의 토큰 사이에 존재하는 중복 정도(Degree of Overlap)를 측정함으로써 이러한 한계를 해결한다. 완전한 텍스트 일치(Textual Correspondence)를 요구하는 대신 공유되는 토큰의 수에 따라 부분 점수(Partial Credit)를 부여한다. 이러한 접근 방식은 답변 품질(Answer Quality)에 대한 더욱 세분화된 평가를 제공하며, 특히 예측 답변이 추가적인 정보를 포함하거나 참조 답변의 일부 구성요소를 생략하는 경우 유용하다.

토큰 수준 평가 과정(Token-level Evaluation Process)은 선택된 정규화 절차를 예측 답변과 참조 답변에 모두 적용하는 것에서 시작된다. 이후 정규화된 텍스트는 토큰(Token)으로 분할되며, 영어 질의응답 벤치마크에서는 일반적으로 공백 기반 토큰화(Whitespace-based Tokenization)가 사용된다. 결과로 생성된 토큰 집합은 출현 횟수(Occurrence Count)를 사용하여 비교한다. 이를 통해 반복된 토큰이 하나의 대응하는 참조 토큰으로부터 무제한으로 점수를 획득하는 것을 방지한다.

토큰 수준 정밀도(Token-level Precision)는 예측 답변의 토큰 중 참조 답변의 토큰과 일치하는 토큰의 비율을 측정한다. 정밀도는 P = C / M으로 계산하며, 여기서 C는 중복되는 토큰 출현 횟수(Overlapping Token Occurrence Count), M은 전체 예측 토큰 수를 나타낸다. 높은 정밀도는 선택된 참조 답변과 비교했을 때 예측 답변에 상대적으로 적은 불필요한 텍스트 정보(Extraneous Textual Information)가 포함되어 있음을 나타낸다.

토큰 수준 재현율(Token-level Recall)은 전체 참조 답변 토큰 중 예측 답변 내부에 성공적으로 표현된 토큰의 비율을 측정한다. 재현율은 R = C / K로 계산하며, 여기서 K는 전체 참조 토큰 수를 나타낸다. 높은 재현율은 예측 답변이 참조 답변의 상당 부분을 보존한다는 것을 의미한다. 그러나 토큰 중복(Token Overlap)만으로는 대응하는 정보가 정확하거나 일관성 있게 표현되었는지를 확립할 수 없다.

토큰 수준 F1 점수(Token-level F1-score)는 정밀도와 재현율을 조화 평균(Harmonic Mean)을 통해 결합하며, F1 = 2 × P × R / (P + R)로 표현된다. 비어 있지 않은 답변 사이에 토큰 중복이 존재하지 않는 경우 F1 점수는 일반적으로 0으로 정의된다. 예측 답변과 참조 답변이 동일한 정규화된 토큰 다중집합(Normalized Token Multiset)을 포함하는 경우 토큰이 서로 다른 순서로 나타나더라도 F1 점수는 1에 도달한다.

예를 들어, 참조 답변이 자율 이동 로봇(Autonomous Mobile Robot)이라는 구문을 포함하고 예측 답변이 이동 로봇(Mobile Robot)을 포함하는 경우를 고려할 수 있다. 두 개의 예측 토큰 모두 참조 답변과 중복되므로 정밀도는 1.0이 된다. 세 개의 참조 토큰 중 두 개가 복원되므로 재현율은 약 0.667이 된다. 결과적으로 F1 점수는 0.8이 되지만 완전 일치 점수(Exact Match Score)는 여전히 0으로 유지된다.

또 다른 예로, 참조 답변이 산업용 로봇(Industrial Robot)이고 예측 답변이 고급 산업용 로봇 시스템(Advanced Industrial Robot System)인 경우를 고려할 수 있다. 네 개의 예측 토큰 중 두 개가 참조 답변과 중복되므로 정밀도는 0.5가 되며, 두 개의 참조 토큰이 모두 복원되므로 재현율은 1.0이 된다. 결과적으로 F1 점수는 약 0.667이 되며, 이는 추가적인 정보가 재현율을 감소시키지 않으면서 정밀도를 감소시킬 수 있음을 보여준다.

반복 토큰(Repeated Token)은 제한 없는 원소 포함 여부 매칭(Unrestricted Membership Matching)이 아닌 다중집합 교집합(Multiset Intersection)을 통해 처리해야 한다. 각각의 고유 토큰(Unique Token)에 대해 일치하는 출현 횟수는 예측 답변과 참조 답변의 출현 횟수 중 더 작은 값으로 제한된다. 이러한 메커니즘은 반복적인 답변 생성(Repetitive Answer Generation)이 인위적으로 중복 측정값을 증가시키는 것을 방지하고, 정밀도와 재현율이 실제 답변 토큰 분포(Answer Token Distribution)를 반영하도록 보장한다.

완전 일치(Exact Match)와 토큰 수준 F1 점수(Token-level F1-score)는 질의응답 성능에 대한 상호 보완적인 관점(Complementary Perspective)을 제공한다. 완전 일치는 정규화된 답변의 완전한 일치성을 측정하는 반면, F1 점수는 부분적인 어휘 일치성(Partial Lexical Agreement)을 측정한다. 두 평가 지표를 함께 보고하면 완전한 참조 답변을 일관되게 생성하는 시스템과 관련 정보를 자주 식별하지만 불완전하거나 과도하거나 서로 다른 형식의 응답을 생성하는 시스템을 구분하는 데 도움이 된다.

데이터셋 수준 질의응답 F1 점수(Dataset-level Question Answering F1-score)는 일반적으로 평가 데이터셋 전체에서 개별 질문 수준 F1 점수(Question-level F1-score)를 평균하여 계산한다. 이러한 집계 절차(Aggregation Procedure)는 답변 길이와 관계없이 평가 대상인 각 질문에 동일한 중요도를 부여한다. 이는 모든 예측에 걸쳐 토큰 개수를 집계하고 더 긴 참조 답변과 연결된 질문에 더 큰 영향을 부여할 수 있는 말뭉치 수준 마이크로 평균(Corpus-level Micro-averaging)과 차이가 있다.

복수의 참조 답변(Multiple Reference Answers)은 대안적으로 허용 가능한 응답을 표현함으로써 평가 유연성(Evaluation Flexibility)을 향상시킨다. 예를 들어, 지리적 위치(Geographical Location)는 공식적인 전체 명칭(Full Official Name), 약어(Abbreviation), 일반적으로 허용되는 대체 명칭(Alternative Name)을 사용하여 표현할 수 있다. 표준 평가 절차(Standard Evaluation Procedure)는 활용 가능한 모든 참조 답변에 대해 완전 일치와 F1 점수를 계산하고 각 평가 지표의 최댓값을 독립적으로 선택할 수 있다.

일반적으로 SQuAD로 약칭되는 스탠퍼드 질의응답 데이터셋(Stanford Question Answering Dataset)은 추출형 질의응답 시스템(Extractive Question Answering System)을 평가하기 위한 대표적인 벤치마크를 제공한다. 질문은 텍스트 구절(Textual Passage) 및 인간이 주석을 지정한 답변 범위(Human-annotated Answer Span)와 연결된다. SQuAD의 평가 프레임워크는 정규화된 완전 일치(Normalized Exact Match)와 토큰 수준 F1 점수의 결합 사용을 널리 확산시켰으며, 서로 다른 질의응답 아키텍처 사이의 표준화된 비교(Standardized Comparison)를 지원한다.

SQuAD 2.0은 답변 가능한 질문(Answerable Question)과 함께 답변 불가능한 질문(Unanswerable Question)을 통합함으로써 추출형 질의응답 평가를 확장한다. 이러한 질문은 제공된 텍스트 구절에 유효한 답변을 결정하기 위한 충분한 정보가 포함되지 않도록 설계된다. 따라서 평가 과정에서는 답변 추출 능력(Answer Extraction Capability)뿐만 아니라 적절한 근거가 제공되지 않는 경우 근거 없는 응답(Unsupported Response)의 생성을 자제하는 능력도 검토해야 한다.

답변 불가능 질문 평가(Unanswerable Question Evaluation)는 비어 있는 예측 답변(Empty Predicted Answer)과 참조 답변(Empty Reference Answer)에 대한 명시적인 처리를 필요로 한다. 일반적으로 사용되는 SQuAD 2.0 점수 산정 규칙(Scoring Convention)에 따르면 참조 답변이 답변이 존재하지 않음을 나타내는 경우 비어 있는 예측 답변은 만점을 받는다. 예측 답변과 참조 답변 중 하나만 비어 있는 경우 해당 완전 일치와 F1 점수는 모두 0이 되며, 이는 잘못된 답변 가능성 판단(Incorrect Answerability Decision)을 반영한다.

답변 가능성 임계값(Answerability Threshold)은 유효한 답변이 존재하지 않을 추정 확률(Estimated Probability)을 기반으로 질의응답 시스템이 답변을 생성할지 또는 응답을 보류할지를 결정한다. 이러한 임계값을 조정하면 근거가 있는 질문에 답변하는 것과 근거 없는 예측을 방지하는 것 사이의 균형에 영향을 미친다. 임계값 선택(Threshold Selection)은 대표성 있는 검증 데이터(Representative Validation Data)를 사용하여 수행해야 하며, 답변 가능한 질문과 답변 불가능한 질문에 대한 성능도 각각 구분하여 보고해야 한다.

추출형 질의응답 시스템(Extractive Question Answering System)은 제공된 문맥 내부에서 시작 토큰 위치(Starting Token Position)와 종료 토큰 위치(Ending Token Position)를 예측하는 경우가 많다. 완전 일치와 토큰 수준 F1 점수는 결과로 생성된 답변 텍스트를 평가하지만, 모델이 문서 내부에서 답변이 등장하는 정확한 위치를 선택했는지를 반드시 검증하는 것은 아니다. 범위 수준 평가(Span-level Evaluation)와 근거 위치 식별 지표(Evidence Localization Metrics)는 답변 추출의 신뢰성에 관한 보완적인 정보를 제공할 수 있다.

추상형 질의응답(Abstractive Question Answering)은 생성된 답변이 참조 답변과 다른 어휘를 사용하면서도 정확한 정보를 표현할 수 있기 때문에 추가적인 평가 문제를 발생시킨다. 의미적으로 유효한 바꾸어 쓰기(Semantically Valid Paraphrase)는 질문에 올바르게 답변했음에도 낮은 완전 일치 점수와 토큰 수준 F1 점수를 받을 수 있다. 따라서 임베딩 기반 의미적 유사성(Embedding-based Semantic Similarity), 자연어 추론(Natural Language Inference, NLI), 인간 평가(Human Evaluation)는 중요한 보완적 평가를 제공할 수 있다.

토큰 수준 F1 점수(Token-level F1-score)는 주로 중복되는 토큰 출현 횟수를 측정하기 때문에 문법 구조(Grammatical Structure)나 토큰 순서(Token Ordering)를 명시적으로 고려하지 않는다. 두 답변이 동일한 토큰을 포함하면서도 개체나 사건 사이의 서로 다른 관계를 표현할 수 있다. 이러한 한계는 질문이 설명(Explanation), 인과적 추론(Causal Reasoning), 방향적 관계(Directional Relationship), 복잡한 운영 절차(Operational Procedure)에 대한 기술을 요구하는 경우 특히 중요해진다.

수치 기반 질의응답(Numerical Question Answering)은 수치적 동등성(Value Equivalence), 측정 단위(Measurement Unit), 반올림 규칙(Rounding Convention), 허용 오차(Acceptable Tolerance)에 대한 특별한 고려를 필요로 한다. 1,000미터(1,000 Meters)와 1킬로미터(1 Kilometer)로 표현된 답변은 어휘 중복이 제한적이면서도 수치적으로 동등할 수 있다. 반대로 거의 동일한 문구를 포함하지만 서로 다른 수치 값을 가진 답변은 사실적으로 잘못되었음에도 상대적으로 높은 F1 점수를 받을 수 있다.

개체 기반 질의응답(Entity-based Question Answering)은 동일한 개체가 약어(Abbreviation), 별칭(Alias), 대체 철자(Alternative Spelling), 다국어 명칭(Multilingual Name)을 통해 표현될 수 있기 때문에 유사한 문제를 나타낸다. 적절한 지식 자원(Knowledge Resource)을 활용할 수 있는 경우 개체 정규화(Entity Normalization)와 표준 식별자 매칭(Canonical Identifier Matching)은 평가 신뢰성을 향상시킬 수 있다. 그러나 정규화 규칙은 유사한 이름이나 문맥적 특성을 공유하는 서로 다른 개체를 잘못 병합하는 것을 방지해야 한다.

목록 기반 질의응답(List-based Question Answering)은 하나의 연속적인 답변을 생성하는 대신 여러 개의 정확한 항목을 식별하도록 요구할 수 있다. 이러한 경우 항목 수준 정밀도(Item-level Precision), 재현율(Recall), F1 점수(F1-score)는 제한 없는 토큰 중복(Unrestricted Token Overlap)보다 더욱 의미 있는 측정값을 제공할 수 있다. 평가 절차에서는 항목 경계(Item Boundary), 중복 처리(Duplicate Handling), 순서 요구사항(Ordering Requirement), 부분적으로 정확한 항목을 정답으로 인정할 것인지에 대해 명시적으로 정의해야 한다.

장문형 질의응답(Long-form Question Answering)은 생성된 응답 내부의 여러 사실적 진술(Factual Statement), 설명, 뒷받침하는 논거(Supporting Argument)를 평가해야 한다. 전통적인 완전 일치는 일반적으로 이러한 출력에 지나치게 엄격하며, 토큰 수준 F1 점수는 표면적인 어휘 중복에 보상을 부여할 수 있다. 주장 수준 정확성(Claim-level Correctness), 정보 완전성(Information Completeness), 사실적 일관성(Factual Consistency), 근거 출처 명시(Evidence Attribution), 인간 판단(Human Judgment)은 더욱 적절한 보완적 평가 차원(Evaluation Dimension)을 제공한다.

개방형 도메인 질의응답(Open-domain Question Answering)은 관련 정보를 검색하는 과정과 정확한 답변을 생성하는 과정 사이에 추가적인 구분을 도입한다. 시스템은 관련 없는 문서를 검색했음에도 정확한 답변을 생성하거나, 적절한 근거를 검색했음에도 잘못된 응답을 생성할 수 있다. 완전 일치와 토큰 수준 F1 점수는 최종 답변 일치성(Final Answer Correspondence)을 평가하지만, 기반 검색 과정(Underlying Retrieval Process)의 효과성을 독립적으로 평가할 수는 없다.

신뢰할 수 있는 질의응답 평가(Reliable Question Answering Evaluation)는 질문 유형(Question Type), 답변 길이(Answer Length), 추론 요구사항(Reasoning Requirement), 응용 도메인(Application Domain), 답변 가능성 범주(Answerability Category)에 따른 성능 분석을 포함해야 한다. 종합 점수(Aggregate Score)는 수치적 추론(Numerical Reasoning), 시간적 해석(Temporal Interpretation), 다단계 추론(Multi-hop Reasoning), 전문 기술 지식(Specialized Technical Knowledge)에서 발생하는 취약점을 가릴 수 있다. 범주별 평가(Category-specific Evaluation)는 체계적인 실패 패턴(Systematic Failure Pattern)을 식별하고 모델 아키텍처와 학습 절차의 목표 지향적 개선을 지원한다.

실질적인 구현(Practical Implementation)을 위해서는 일관된 정규화 함수(Normalization Function), 토큰화 규칙(Tokenization Rule), 참조 답변 선택 절차(Reference Selection Procedure), 빈 답변 처리(Empty-answer Handling), 집계 전략(Aggregation Strategy), 평가 데이터셋 버전(Evaluation Dataset Version)이 필요하다. 공식 SQuAD 평가 스크립트(Official SQuAD Evaluation Script)와 일반적으로 활용 가능한 자연어 처리 라이브러리(NLP Library)는 완전 일치와 토큰 수준 F1 점수의 재현 가능한 구현(Reproducible Implementation)을 제공한다. 이러한 설정을 문서화하는 것은 서로 다른 실험 환경 사이의 의미 있는 비교를 보장하기 위해 필수적이다.

궁극적으로 완전 일치(Exact Match)와 토큰 수준 F1 점수(Token-level F1-score)는 질의응답 시스템을 평가하기 위한 계산 효율적이고 표준화된 기반을 제공한다. 이러한 상호 보완적인 측정값은 완전한 답변 일치성(Complete Answer Correspondence)과 부분적인 어휘 일치성(Partial Lexical Agreement)을 평가하지만, 의미적 정확성(Semantic Correctness), 사실적 신뢰성(Factual Reliability), 근거 품질(Evidence Quality)을 독립적으로 보장할 수는 없다. 이러한 평가 지표를 의미적 평가(Semantic Assessment), 검색 평가(Retrieval Evaluation), 근거 검증(Evidence Verification)과 통합하면 이후의 정보 검색 평가와 검색 증강 생성 평가(Retrieval-Augmented Generation Evaluation, RAG Evaluation)를 위한 종합적인 프레임워크를 구축할 수 있다.

## 05.08 Retrieval Metrics MRR MAP NDCG [w/Code]

![](images/image9.png){width="7.268055555555556in" height="7.268055555555556in"}

Retrieval evaluation metrics measure the ability of information retrieval systems to identify relevant information and present it in an appropriate ranked order. Unlike conventional classification evaluation, retrieval evaluation considers both the relevance of retrieved items and their positions within a ranked result list. Mean Reciprocal Rank, Mean Average Precision, and Normalized Discounted Cumulative Gain provide standardized foundations for evaluating retrieval performance.

Information retrieval systems are widely employed in search engines, recommendation systems, semantic search, question answering, and retrieval-augmented generation. Given a query, a retrieval system identifies potentially relevant documents, passages, or information objects from a larger collection. Effective evaluation must determine whether relevant information is retrieved and whether the most useful results appear sufficiently early within the ranked output.

A retrieval evaluation dataset generally consists of queries, a searchable collection of information objects, and relevance judgments associated with individual query-item pairs. These judgments establish which retrieved items are considered relevant according to predefined evaluation criteria. Depending on the application, relevance may be represented through binary labels indicating relevant or irrelevant items, or graded labels representing multiple levels of relevance.

Ranking quality is particularly important because users and downstream artificial intelligence systems frequently examine only a limited number of retrieved results. A relevant document appearing at the first position generally provides greater practical value than the same document appearing at a substantially lower position. Ranking-based evaluation metrics incorporate this positional relationship when measuring the effectiveness of retrieval systems.

Precision at K, commonly expressed as Precision\\@K, measures the proportion of relevant items among the first K retrieved results. Recall\\@K measures the proportion of all known relevant items successfully retrieved within those positions. Although these metrics provide useful information about retrieval accuracy and coverage, they do not distinguish different arrangements of relevant items within the evaluated ranking positions.

Mean Reciprocal Rank, commonly abbreviated as MRR, evaluates how early the first relevant result appears within a ranked retrieval list. It is particularly useful for applications in which identifying one correct answer or highly relevant document is sufficient to satisfy a query. Question answering, known-item search, document navigation, and frequently asked question retrieval represent typical applications of this evaluation metric.

Reciprocal Rank is calculated individually for each query as RR = 1/r, where r represents the ranking position of the first relevant result. If the first retrieved item is relevant, the reciprocal rank equals one. If the first relevant item appears at the second position, the score equals 0.5. Queries without any relevant retrieved result receive a reciprocal rank of zero under standard evaluation conventions.

Mean Reciprocal Rank is calculated as MRR = (1/Q) × Σ RRᵢ, where Q represents the total number of evaluated queries and RRᵢ represents the reciprocal rank associated with the ith query. For example, if the first relevant results for three queries appear at positions one, two, and four, their reciprocal ranks are 1.0, 0.5, and 0.25. The resulting MRR is approximately 0.5833.

MRR\\@K restricts reciprocal rank evaluation to the first K retrieved results. If the first relevant item appears beyond the specified cutoff position, its reciprocal rank is treated as zero. This configuration is particularly important when downstream applications process only a limited number of retrieved documents. The selected cutoff should therefore correspond to the practical retrieval capacity of the target system.

The primary limitation of MRR is that it considers only the first relevant result and ignores subsequent relevant items. Two retrieval systems may achieve identical MRR values even when one retrieves substantially more useful documents than the other. Consequently, MRR is less suitable when comprehensive information coverage, multiple supporting documents, or diverse relevant results are required to satisfy a query.

Average Precision, commonly abbreviated as AP, evaluates the ranking positions of multiple relevant results by combining precision measurements across a ranked retrieval list. Unlike Reciprocal Rank, Average Precision considers every retrieved relevant item within the evaluated ranking. It rewards systems that consistently position relevant results near the beginning while penalizing irrelevant items appearing before relevant results.

Average Precision is commonly expressed as AP = (1/R) × Σ P(k) × rel(k), where R represents the total number of known relevant items, P(k) represents precision at ranking position k, and rel(k) equals one when the item at position k is relevant and zero otherwise. The summation includes the evaluated ranking positions, while relevant items that remain unretrieved contribute no additional credit.

For example, consider a retrieval list containing relevant documents at positions one, three, and five, with exactly three known relevant documents. Precision at these positions equals 1.0, 0.6667, and 0.6, respectively. Average Precision is calculated by averaging these values, producing approximately 0.7556. Irrelevant documents appearing between relevant results reduce the precision measured at subsequent relevant positions.

Mean Average Precision, commonly abbreviated as MAP, aggregates Average Precision values across multiple evaluation queries. It is mathematically expressed as MAP = (1/Q) × Σ APᵢ, where Q represents the number of evaluated queries and APᵢ represents the Average Precision associated with the ith query. This aggregation provides a standardized measurement of overall ranking effectiveness across diverse information requirements.

MAP\\@K restricts Average Precision calculations to the first K retrieved results. Different evaluation implementations may normalize truncated Average Precision using either the total number of relevant items or the smaller value between that number and K. These conventions produce different interpretations of retrieval completeness, making explicit documentation of the selected normalization procedure essential for meaningful comparisons.

MAP is particularly suitable for retrieval applications in which multiple documents may satisfy the same information requirement. Academic literature search, enterprise document retrieval, technical knowledge discovery, and legal information retrieval frequently require comprehensive access to relevant materials. MAP rewards retrieval systems that identify multiple relevant documents and consistently place them near the beginning of ranked results.

A limitation of conventional MAP is its dependence on binary relevance judgments. Documents classified as relevant generally receive equal importance regardless of their actual usefulness, completeness, or relationship to the query. In practical retrieval environments, however, some documents may directly answer a question, while others provide only supplementary information. Graded relevance evaluation addresses this distinction.

Discounted Cumulative Gain, commonly abbreviated as DCG, measures ranking quality by combining graded relevance values with position-dependent discounting. Its fundamental principle is that highly relevant results should appear before less relevant results. The contribution of each retrieved item decreases as its ranking position becomes lower, reflecting the declining practical value of information appearing deeper within a retrieval list.

A widely used formulation expresses DCG\\@K as Σ (2ʳᵉˡ⁽ⁱ⁾ − 1) / log₂(i + 1), where i represents the ranking position and rel(i) represents the relevance grade assigned to the retrieved item. Exponential gain emphasizes highly relevant results, while logarithmic discounting reduces contributions from lower ranking positions. Alternative formulations may employ linear relevance gains instead of exponential gains.

Ideal Discounted Cumulative Gain, commonly abbreviated as IDCG, represents the maximum achievable DCG for a query under the available relevance judgments. It is calculated by arranging relevant items in descending order of their relevance grades and applying the same gain and discount functions. This ideal ranking establishes a query-specific reference against which the actual retrieval ranking can be evaluated.

Normalized Discounted Cumulative Gain, commonly abbreviated as NDCG, is calculated as NDCG\\@K = DCG\\@K / IDCG\\@K. Under standard nonnegative relevance conventions, the resulting score ranges from zero to one whenever the ideal gain is positive. A score of one indicates that the retrieved ranking achieves the ideal cumulative gain within the selected cutoff, while lower values indicate suboptimal ranking arrangements.

For example, suppose the first three retrieved documents receive relevance grades of two, three, and one. Using exponential gain and logarithmic discounting, their DCG\\@3 is approximately 7.917. The ideal relevance ordering is three, two, and one, producing an IDCG\\@3 of approximately 9.393. Dividing the actual gain by the ideal gain produces an NDCG\\@3 of approximately 0.843.

NDCG is particularly valuable when retrieved information exhibits multiple degrees of usefulness. A relevance scale may distinguish irrelevant documents, partially relevant documents, highly relevant documents, and documents that directly satisfy the query. By incorporating these distinctions, NDCG provides a more detailed assessment of ranking quality than evaluation methods that assign identical importance to every relevant result.

Queries without any positively graded relevant items require explicit handling because their ideal discounted cumulative gain equals zero. Depending on the evaluation protocol, such queries may receive an NDCG score of zero or be excluded from the aggregate calculation. Similar considerations apply to Average Precision when no relevant items exist. Consistent treatment of these cases is necessary for reproducible evaluation.

MRR, MAP, and NDCG emphasize fundamentally different characteristics of retrieval performance. MRR focuses on the position of the first relevant result, MAP evaluates the distribution of multiple relevant results, and NDCG incorporates graded relevance together with ranking position. Selecting an appropriate metric requires understanding whether the target application prioritizes immediate answers, comprehensive retrieval, or graded information usefulness.

Reliable retrieval evaluation also requires consistent handling of tied ranking scores, duplicate documents, incomplete relevance judgments, and unjudged information objects. Treating every unjudged document as irrelevant may underestimate the performance of retrieval systems that discover previously unidentified relevant information. Explicit evaluation conventions and sufficiently comprehensive relevance annotations help reduce systematic measurement bias.

Practical implementation can utilize evaluation libraries such as pytrec_eval, ir_measures, and scikit-learn, depending on the selected metric and aggregation requirements. Evaluation configurations should document ranking cutoffs, relevance thresholds, gain functions, normalization conventions, and query-level aggregation procedures. Consistent configurations are essential when comparing lexical retrieval, dense retrieval, hybrid search, and neural reranking systems.

Ultimately, MRR, MAP, and NDCG provide complementary foundations for evaluating ranked information retrieval systems. Their integration with Precision\\@K, Recall\\@K, retrieval latency, and downstream answer quality enables a more comprehensive assessment of retrieval effectiveness. These measurements also establish an essential foundation for evaluating retrieval-augmented generation systems, where the quality and ordering of retrieved evidence directly influence generated responses.

검색 평가 지표(Retrieval Evaluation Metrics)는 정보 검색 시스템(Information Retrieval System)이 관련 정보를 식별하고 적절한 순위로 제시하는 능력을 측정한다. 기존의 분류 평가(Classification Evaluation)와 달리 검색 평가는 검색된 항목의 관련성(Relevance)과 순위가 지정된 결과 목록(Ranked Result List) 내부에서의 위치를 모두 고려한다. 평균 역순위(Mean Reciprocal Rank, MRR), 평균 정밀도의 평균(Mean Average Precision, MAP), 정규화된 할인 누적 이득(Normalized Discounted Cumulative Gain, NDCG)은 검색 성능을 평가하기 위한 표준화된 기반을 제공한다.

정보 검색 시스템(Information Retrieval System)은 검색 엔진(Search Engine), 추천 시스템(Recommendation System), 의미 기반 검색(Semantic Search), 질의응답(Question Answering), 검색 증강 생성(Retrieval-Augmented Generation, RAG)에서 널리 활용된다. 질의(Query)가 주어지면 검색 시스템은 대규모 정보 집합에서 잠재적으로 관련성이 높은 문서(Document), 텍스트 구절(Passage), 정보 객체(Information Object)를 식별한다. 효과적인 평가는 관련 정보가 검색되었는지뿐만 아니라 가장 유용한 결과가 순위화된 출력(Ranked Output)에서 충분히 높은 위치에 나타나는지도 판단해야 한다.

검색 평가 데이터셋(Retrieval Evaluation Dataset)은 일반적으로 질의(Query), 검색 가능한 정보 객체 집합(Searchable Collection), 개별 질의-항목 쌍(Query-item Pair)과 연결된 관련성 판단(Relevance Judgment)으로 구성된다. 이러한 판단은 사전에 정의된 평가 기준(Evaluation Criteria)에 따라 검색된 항목 중 어떤 항목이 관련성을 가지는지를 확립한다. 응용 분야에 따라 관련성은 관련 항목과 비관련 항목을 나타내는 이진 라벨(Binary Label) 또는 여러 수준의 관련성을 표현하는 등급별 라벨(Graded Label)을 통해 표현할 수 있다.

순위 품질(Ranking Quality)은 사용자와 후속 인공지능 시스템(Downstream AI System)이 제한된 수의 검색 결과만을 검토하는 경우가 많기 때문에 특히 중요하다. 첫 번째 위치에 나타나는 관련 문서(Relevant Document)는 일반적으로 동일한 문서가 상당히 낮은 위치에 나타나는 경우보다 더 높은 실질적 가치(Practical Value)를 제공한다. 순위 기반 평가 지표(Ranking-based Evaluation Metrics)는 검색 시스템의 효과성을 측정할 때 이러한 위치적 관계(Positional Relationship)를 반영한다.

일반적으로 Precision\\@K로 표현되는 상위 K개 정밀도(Precision at K)는 처음 K개의 검색 결과 중 관련 항목이 차지하는 비율을 측정한다. 상위 K개 재현율(Recall\\@K)은 알려진 전체 관련 항목 중 해당 순위 범위 내부에서 성공적으로 검색된 항목의 비율을 측정한다. 이러한 평가 지표는 검색 정확성(Retrieval Accuracy)과 정보 포괄성(Coverage)에 관한 유용한 정보를 제공하지만, 평가 대상 순위 범위 내부에서 관련 항목이 서로 다르게 배열되는 경우를 구분하지는 못한다.

일반적으로 MRR로 약칭되는 평균 역순위(Mean Reciprocal Rank)는 순위화된 검색 목록(Ranked Retrieval List)에서 첫 번째 관련 결과가 얼마나 높은 위치에 나타나는지를 평가한다. 하나의 정확한 답변이나 관련성이 매우 높은 문서를 식별하는 것만으로 질의 요구사항을 충족할 수 있는 응용 분야에서 특히 유용하다. 질의응답(Question Answering), 특정 항목 검색(Known-item Search), 문서 탐색(Document Navigation), 자주 묻는 질문 검색(Frequently Asked Question Retrieval)은 이러한 평가 지표의 대표적인 응용 분야이다.

역순위(Reciprocal Rank, RR)는 각각의 질의에 대해 RR = 1/r로 계산하며, 여기서 r은 첫 번째 관련 결과의 순위 위치(Ranking Position)를 나타낸다. 첫 번째 검색 항목이 관련성을 가지는 경우 역순위는 1이 된다. 첫 번째 관련 항목이 두 번째 위치에 나타나는 경우 점수는 0.5가 된다. 관련 검색 결과가 전혀 존재하지 않는 질의는 표준 평가 규칙(Standard Evaluation Convention)에 따라 0의 역순위 점수를 받는다.

평균 역순위(Mean Reciprocal Rank)는 MRR = (1/Q) × Σ RRᵢ로 계산한다. 여기서 Q는 평가 대상인 전체 질의의 수를 나타내며, RRᵢ는 i번째 질의와 연결된 역순위를 나타낸다. 예를 들어, 세 개의 질의에 대한 첫 번째 관련 결과가 각각 첫 번째, 두 번째, 네 번째 위치에 나타나는 경우 해당 역순위는 1.0, 0.5, 0.25가 된다. 결과적으로 평균 역순위(MRR)는 약 0.5833이 된다.

상위 K개 평균 역순위(MRR\\@K)는 역순위 평가(Reciprocal Rank Evaluation)를 처음 K개의 검색 결과로 제한한다. 첫 번째 관련 항목이 지정된 순위 제한 위치(Cutoff Position)를 초과하여 나타나는 경우 해당 역순위는 0으로 처리된다. 이러한 설정은 후속 응용 시스템(Downstream Application)이 제한된 수의 검색 문서만을 처리하는 경우 특히 중요하다. 따라서 선택된 순위 제한값(Ranking Cutoff)은 대상 시스템의 실질적인 검색 처리 용량(Retrieval Capacity)과 일치해야 한다.

평균 역순위(MRR)의 주요 한계는 첫 번째 관련 결과만을 고려하고 이후에 나타나는 관련 항목을 무시한다는 것이다. 두 검색 시스템 중 하나가 다른 시스템보다 상당히 많은 유용한 문서를 검색하더라도 동일한 MRR 값을 획득할 수 있다. 따라서 포괄적인 정보 범위(Comprehensive Information Coverage), 복수의 지원 문서(Multiple Supporting Documents), 다양한 관련 결과(Diverse Relevant Results)가 질의 요구사항을 충족하기 위해 필요한 경우 MRR의 적합성은 상대적으로 낮아진다.

일반적으로 AP로 약칭되는 평균 정밀도(Average Precision)는 순위화된 검색 목록 전체의 정밀도 측정값(Precision Measurement)을 결합하여 여러 관련 결과의 순위 위치를 평가한다. 역순위(Reciprocal Rank)와 달리 평균 정밀도는 평가 대상 순위 목록 내부에서 검색된 모든 관련 항목을 고려한다. 관련 결과를 지속적으로 상위 위치에 배치하는 시스템에 높은 점수를 부여하는 반면, 관련 결과보다 먼저 나타나는 비관련 항목(Irrelevant Item)에 대해서는 불이익을 부여한다.

평균 정밀도(Average Precision)는 일반적으로 AP = (1/R) × Σ P(k) × rel(k)로 표현된다. 여기서 R은 알려진 전체 관련 항목의 수를 나타내며, P(k)는 순위 위치 k에서의 정밀도(Precision at Ranking Position k)를 나타낸다. rel(k)는 위치 k에 존재하는 항목이 관련성을 가지는 경우 1, 그렇지 않은 경우 0이 된다. 합산 연산(Summation)은 평가 대상 순위 위치를 포함하며, 검색되지 않은 관련 항목(Unretrieved Relevant Item)은 추가적인 점수에 기여하지 않는다.

예를 들어, 정확히 세 개의 알려진 관련 문서가 존재하며 검색 목록에서 관련 문서가 각각 첫 번째, 세 번째, 다섯 번째 위치에 나타나는 경우를 고려할 수 있다. 이러한 위치에서의 정밀도는 각각 1.0, 0.6667, 0.6이 된다. 평균 정밀도(Average Precision)는 이러한 값을 평균하여 계산하며, 결과적으로 약 0.7556이 된다. 관련 결과 사이에 나타나는 비관련 문서는 이후의 관련 결과 위치에서 측정되는 정밀도를 감소시킨다.

일반적으로 MAP로 약칭되는 평균 정밀도의 평균(Mean Average Precision)은 여러 평가 질의에 대한 평균 정밀도(Average Precision) 값을 집계한다. 수학적으로 MAP = (1/Q) × Σ APᵢ로 표현되며, 여기서 Q는 평가 대상 질의의 수를 나타내고 APᵢ는 i번째 질의와 연결된 평균 정밀도를 나타낸다. 이러한 집계 방식(Aggregation Method)은 다양한 정보 요구사항(Information Requirement)에 걸쳐 전체적인 순위화 효과성(Ranking Effectiveness)을 측정하기 위한 표준화된 측정값을 제공한다.

상위 K개 평균 정밀도의 평균(MAP\\@K)은 평균 정밀도 계산(Average Precision Calculation)을 처음 K개의 검색 결과로 제한한다. 서로 다른 평가 구현(Evaluation Implementation)은 제한된 평균 정밀도(Truncated Average Precision)를 정규화할 때 전체 관련 항목의 수 또는 해당 항목 수와 K 중 더 작은 값을 사용할 수 있다. 이러한 규칙은 검색 완전성(Retrieval Completeness)에 대해 서로 다른 해석을 제공하므로 의미 있는 비교를 위해 선택된 정규화 절차(Normalization Procedure)를 명시적으로 문서화하는 것이 필수적이다.

MAP는 여러 문서가 동일한 정보 요구사항을 충족할 수 있는 검색 응용 분야(Retrieval Application)에 특히 적합하다. 학술 문헌 검색(Academic Literature Search), 기업 문서 검색(Enterprise Document Retrieval), 기술 지식 발견(Technical Knowledge Discovery), 법률 정보 검색(Legal Information Retrieval)은 관련 자료에 대한 포괄적인 접근을 요구하는 경우가 많다. MAP는 여러 관련 문서를 식별하고 해당 문서를 순위화된 결과의 상위 위치에 일관되게 배치하는 검색 시스템에 높은 점수를 부여한다.

기존 MAP의 한계 중 하나는 이진 관련성 판단(Binary Relevance Judgment)에 의존한다는 것이다. 관련성이 있다고 분류된 문서는 실제 유용성(Usefulness), 완전성(Completeness), 질의와의 관계(Relationship to the Query)에 관계없이 일반적으로 동일한 중요도를 부여받는다. 그러나 실제 검색 환경에서는 일부 문서가 질문에 직접적인 답변을 제공하는 반면, 다른 문서는 보완적인 정보(Supplementary Information)만을 제공할 수 있다. 등급별 관련성 평가(Graded Relevance Evaluation)는 이러한 차이를 반영한다.

일반적으로 DCG로 약칭되는 할인 누적 이득(Discounted Cumulative Gain)은 등급별 관련성 값(Graded Relevance Value)과 위치 의존적 할인(Position-dependent Discounting)을 결합하여 순위 품질을 측정한다. 기본 원리는 관련성이 높은 결과가 관련성이 낮은 결과보다 먼저 나타나야 한다는 것이다. 각 검색 항목의 기여도(Contribution)는 순위 위치가 낮아질수록 감소하며, 이는 검색 목록의 하위 위치에 나타나는 정보의 실질적인 가치가 감소한다는 특성을 반영한다.

널리 사용되는 수학적 공식은 DCG\\@K = Σ (2ʳᵉˡ⁽ⁱ⁾ − 1) / log₂(i + 1)로 표현된다. 여기서 i는 순위 위치를 나타내며, rel(i)는 검색된 항목에 할당된 관련성 등급(Relevance Grade)을 나타낸다. 지수적 이득(Exponential Gain)은 관련성이 매우 높은 결과를 강조하는 반면, 로그 기반 할인(Logarithmic Discounting)은 낮은 순위 위치에서의 기여도를 감소시킨다. 대안적인 공식에서는 지수적 이득 대신 선형 관련성 이득(Linear Relevance Gain)을 사용할 수도 있다.

일반적으로 IDCG로 약칭되는 이상적 할인 누적 이득(Ideal Discounted Cumulative Gain)은 활용 가능한 관련성 판단을 기준으로 특정 질의에서 달성할 수 있는 최대 DCG 값을 나타낸다. 관련 항목을 관련성 등급에 따라 내림차순(Descending Order)으로 배열하고 동일한 이득 함수(Gain Function)와 할인 함수(Discount Function)를 적용하여 계산한다. 이러한 이상적 순위(Ideal Ranking)는 실제 검색 순위(Actual Retrieval Ranking)를 평가하기 위한 질의별 기준값(Query-specific Reference)을 확립한다.

일반적으로 NDCG로 약칭되는 정규화된 할인 누적 이득(Normalized Discounted Cumulative Gain)은 NDCG\\@K = DCG\\@K / IDCG\\@K로 계산한다. 표준적인 음이 아닌 관련성 규칙(Nonnegative Relevance Convention)에서는 이상적 이득(Ideal Gain)이 양수일 때 결과 점수가 0에서 1까지의 범위를 가진다. 점수 1은 검색 순위가 선택된 순위 제한 범위 내부에서 이상적인 누적 이득(Ideal Cumulative Gain)을 달성했음을 나타내며, 더 낮은 값은 최적이 아닌 순위 배열(Suboptimal Ranking Arrangement)을 나타낸다.

예를 들어, 처음 세 개의 검색 문서에 각각 2, 3, 1의 관련성 등급(Relevance Grade)이 부여되었다고 가정할 수 있다. 지수적 이득과 로그 기반 할인을 사용하면 DCG\\@3은 약 7.917이 된다. 이상적인 관련성 순서(Ideal Relevance Ordering)는 3, 2, 1이며, 이에 따른 IDCG\\@3은 약 9.393이 된다. 실제 이득(Actual Gain)을 이상적 이득(Ideal Gain)으로 나누면 약 0.843의 NDCG\\@3 값이 계산된다.

NDCG는 검색된 정보가 여러 수준의 유용성(Degree of Usefulness)을 나타내는 경우 특히 가치가 높다. 관련성 척도(Relevance Scale)는 비관련 문서(Irrelevant Document), 부분적으로 관련된 문서(Partially Relevant Document), 관련성이 매우 높은 문서(Highly Relevant Document), 질의 요구사항을 직접적으로 충족하는 문서를 구분할 수 있다. NDCG는 이러한 차이를 반영함으로써 모든 관련 결과에 동일한 중요도를 부여하는 평가 방식보다 순위 품질에 대한 더욱 세부적인 평가를 제공한다.

양의 관련성 등급(Positive Relevance Grade)을 가진 항목이 전혀 존재하지 않는 질의는 이상적 할인 누적 이득(IDCG)이 0이 되기 때문에 명시적인 처리가 필요하다. 평가 프로토콜(Evaluation Protocol)에 따라 이러한 질의에는 NDCG 점수 0을 부여하거나 전체 집계 계산(Aggregate Calculation)에서 제외할 수 있다. 관련 항목이 존재하지 않는 경우 평균 정밀도(Average Precision)에도 유사한 고려사항이 적용된다. 이러한 사례를 일관되게 처리하는 것은 재현 가능한 평가(Reproducible Evaluation)를 위해 필요하다.

MRR, MAP, NDCG는 검색 성능(Retrieval Performance)의 근본적으로 서로 다른 특성을 강조한다. MRR은 첫 번째 관련 결과의 위치에 집중하고, MAP는 여러 관련 결과의 분포(Distribution)를 평가하며, NDCG는 순위 위치와 함께 등급별 관련성(Graded Relevance)을 반영한다. 적절한 평가 지표를 선택하려면 대상 응용 분야가 즉각적인 답변(Immediate Answer), 포괄적인 검색(Comprehensive Retrieval), 등급별 정보 유용성(Graded Information Usefulness) 중 어떤 특성을 우선시하는지를 이해해야 한다.

신뢰할 수 있는 검색 평가(Reliable Retrieval Evaluation)를 위해서는 동일한 순위 점수(Tied Ranking Score), 중복 문서(Duplicate Document), 불완전한 관련성 판단(Incomplete Relevance Judgment), 관련성이 평가되지 않은 정보 객체(Unjudged Information Object)를 일관되게 처리해야 한다. 평가되지 않은 모든 문서를 비관련 문서로 처리하면 이전에 식별되지 않았던 관련 정보를 발견하는 검색 시스템의 성능을 과소평가할 수 있다. 명시적인 평가 규칙(Evaluation Convention)과 충분히 포괄적인 관련성 주석(Relevance Annotation)은 체계적인 측정 편향(Systematic Measurement Bias)을 감소시키는 데 도움이 된다.

실질적인 구현(Practical Implementation)은 선택된 평가 지표와 집계 요구사항(Aggregation Requirement)에 따라 pytrec_eval, ir_measures, scikit-learn과 같은 평가 라이브러리(Evaluation Library)를 활용할 수 있다. 평가 설정(Evaluation Configuration)은 순위 제한값(Ranking Cutoff), 관련성 임계값(Relevance Threshold), 이득 함수(Gain Function), 정규화 규칙(Normalization Convention), 질의 수준 집계 절차(Query-level Aggregation Procedure)를 문서화해야 한다. 어휘 기반 검색(Lexical Retrieval), 밀집 벡터 검색(Dense Retrieval), 하이브리드 검색(Hybrid Search), 신경망 기반 재순위화(Neural Reranking) 시스템을 비교할 때 일관된 설정은 필수적이다.

궁극적으로 평균 역순위(MRR), 평균 정밀도의 평균(MAP), 정규화된 할인 누적 이득(NDCG)은 순위 기반 정보 검색 시스템(Ranked Information Retrieval System)을 평가하기 위한 상호 보완적인 기반을 제공한다. 이러한 평가 지표를 상위 K개 정밀도(Precision\\@K), 상위 K개 재현율(Recall\\@K), 검색 지연시간(Retrieval Latency), 후속 답변 품질(Downstream Answer Quality)과 통합하면 검색 효과성(Retrieval Effectiveness)에 대한 더욱 종합적인 평가가 가능해진다. 또한 이러한 측정값은 검색된 근거(Retrieved Evidence)의 품질과 순서가 생성된 응답에 직접적인 영향을 미치는 검색 증강 생성 시스템(Retrieval-Augmented Generation System, RAG System)을 평가하기 위한 필수적인 기반을 구축한다.

## 05.09 RAG Evaluation Metrics [w/Code]

![](images/image10.png){width="7.268055555555556in" height="7.268055555555556in"}

Retrieval-Augmented Generation evaluation is the systematic process of measuring the effectiveness, accuracy, and reliability of artificial intelligence systems that combine information retrieval with natural language generation. Unlike conventional language generation evaluation, RAG evaluation must examine both the quality of retrieved information and the ability of a generative model to produce accurate responses grounded in that information.

A Retrieval-Augmented Generation system typically consists of a document collection, an indexing mechanism, a retrieval component, an optional reranking component, and a generative language model. Given a user query, the system retrieves potentially relevant information and incorporates selected passages into the generation context. Evaluation must examine these individual components as well as their interactions within the complete processing pipeline.

RAG evaluation can be divided into component-level evaluation and end-to-end evaluation. Component-level evaluation independently examines retrieval quality, ranking effectiveness, context construction, and generation performance. End-to-end evaluation measures the overall quality of the final response from the perspective of the user. Combining these approaches enables systematic identification of performance limitations and their underlying causes.

Retrieval evaluation determines whether a RAG system successfully identifies documents or passages containing information necessary to answer a given question. Conventional information retrieval metrics, including Precision\\@K, Recall\\@K, Mean Reciprocal Rank, Mean Average Precision, and Normalized Discounted Cumulative Gain, provide standardized measurements for assessing the relevance, completeness, and ranking quality of retrieved information.

Context precision measures the extent to which retrieved context contains information relevant to the user query or expected answer. A simple formulation calculates the proportion of relevant passages among all retrieved passages. More advanced implementations incorporate ranking positions and reward relevant passages appearing earlier in the context, reducing the influence of irrelevant or unnecessarily retrieved information.

High context precision is particularly important because language models operate within limited context windows and computational budgets. Retrieving excessive irrelevant information consumes available tokens, increases inference costs, and may distract the generative model from essential evidence. Effective context precision evaluation helps determine whether retrieval and reranking mechanisms efficiently prioritize useful information.

Context recall measures whether retrieved information sufficiently covers the evidence required to answer a question. Depending on the evaluation framework, context recall may compare retrieved passages with reference passages or determine whether individual statements in a reference answer are supported by the retrieved context. Higher context recall indicates more comprehensive recovery of the required supporting information.

For example, consider a question requiring four independent technical facts to construct a complete answer. If the retrieved context supports only three of those facts, claim-based context recall equals 0.75. Even when every retrieved passage is relevant, insufficient context recall may prevent the language model from generating a complete and accurate response without relying on unsupported assumptions.

Context relevance evaluates the relationship between the user query and the information included within the generation context. Unlike context precision, which frequently operates on discrete relevance judgments, context relevance may incorporate continuous semantic scores or model-based assessments. This measurement helps identify retrieved passages that discuss related topics but provide limited practical value for answering the specific question.

Context entity recall provides a specialized measurement for determining whether retrieved information contains important entities associated with a reference answer. Relevant entities may include people, organizations, locations, equipment identifiers, scientific concepts, and technical components. This metric is particularly useful when successful question answering depends on identifying multiple specific entities and their associated relationships.

Context sufficiency evaluates whether the retrieved information collectively provides enough evidence to answer the question. A collection of individually relevant passages may still be insufficient if essential facts, relationships, or reasoning steps are missing. Sufficiency assessment is particularly important for multi-hop question answering, technical troubleshooting, and applications requiring evidence distributed across multiple documents.

Context redundancy represents another important evaluation dimension because retrieval systems may return multiple passages containing substantially identical information. Excessive redundancy reduces the effective capacity of the context window and may exclude additional relevant evidence. Measuring duplicate content, semantic overlap, and unique information coverage helps evaluate whether retrieved context is both informative and efficiently organized.

Faithfulness is a fundamental RAG evaluation metric that measures whether claims contained within a generated response are supported by the retrieved context. A faithful response avoids introducing unsupported information, even when such information appears plausible. Faithfulness therefore evaluates the relationship between generated statements and available evidence rather than relying exclusively on correspondence with a reference answer.

Claim-based faithfulness evaluation generally begins by decomposing a generated response into individual factual statements. Each statement is subsequently evaluated to determine whether it is supported by the retrieved context. A common formulation expresses faithfulness as the number of supported claims divided by the total number of evaluated claims, providing an interpretable measurement of evidence-based generation.

For example, suppose a generated response contains five independently verifiable factual claims, and four of those claims are supported by the retrieved documents. The resulting claim-based faithfulness score equals 0.8. The remaining unsupported claim indicates a potential grounding failure, even when the response is otherwise relevant, coherent, and linguistically well structured.

Faithfulness should be distinguished from factual correctness because retrieved documents may themselves contain inaccurate, outdated, or contradictory information. A response can faithfully reproduce incorrect source information and consequently remain factually inaccurate. Comprehensive RAG evaluation must therefore examine both evidence grounding and the reliability of the underlying information sources when independent verification is available.

Groundedness measures the extent to which generated content can be connected to supporting evidence within supplied documents. Although groundedness and faithfulness are frequently used interchangeably, certain evaluation frameworks distinguish general evidence support from explicit source attribution. Clear definitions are necessary because different implementations may evaluate textual entailment, citation alignment, or claim-level evidence correspondence.

Answer relevance evaluates whether a generated response directly addresses the original user query. A response may contain factually accurate and well-supported information while failing to satisfy the specific information requirement expressed by the question. Answer relevance therefore examines topical alignment, responsiveness, and the extent to which unnecessary or unrelated content is avoided.

Embedding-based answer relevance evaluation compares semantic representations of the original query and generated response or related question representations. Some evaluation frameworks generate hypothetical questions from the response and compare their embeddings with the original query. These approaches provide automated relevance estimates, although high semantic similarity does not independently guarantee answer correctness or completeness.

Answer correctness measures whether the generated response accurately satisfies the question according to reference answers, verified facts, or expert judgments. Evaluation methods may combine Exact Match, token-level F1-score, semantic similarity, and factual claim comparison. Unlike faithfulness, answer correctness examines whether the response contains the right information rather than merely reflecting the retrieved context.

Answer completeness evaluates whether the generated response includes all essential information required by the user query. A response may contain only accurate and well-grounded statements while omitting important details. Completeness can be measured by decomposing a reference answer into essential information units and calculating the proportion of those units successfully represented within the generated response.

Citation precision measures the proportion of generated citations that correctly support their associated claims. A citation should identify a source containing sufficient evidence for the statement to which it is attached. Incorrectly attributed sources, unrelated passages, and citations that support only a different claim reduce citation precision and weaken the transparency of generated responses.

Citation recall measures the proportion of claims requiring evidence that are accompanied by appropriate supporting citations. High citation recall indicates comprehensive evidence attribution throughout a generated response. Evaluating citation precision and citation recall together helps distinguish systems that provide accurate but incomplete citations from systems that cite extensively without consistently establishing valid evidential relationships.

Hallucination rate measures the frequency of unsupported or factually incorrect generated information according to an explicitly defined evaluation protocol. Claim-level hallucination rates may be calculated as the proportion of unsupported claims among all evaluated claims. However, unsupported statements and demonstrably false statements should be distinguished because the absence of retrieved evidence does not necessarily establish factual incorrectness.

Natural Language Inference provides a practical mechanism for evaluating relationships between generated claims and retrieved evidence. Inference models classify these relationships according to entailment, contradiction, or neutrality. Entailment indicates potential evidential support, contradiction indicates conflicting information, and neutrality indicates insufficient support. These classifications enable more structured assessment of grounding and factual consistency.

Large language model-based evaluation, commonly referred to as LLM-as-a-Judge, uses a language model to assess retrieval relevance, faithfulness, answer correctness, and other response characteristics. Evaluator models can apply structured scoring rubrics and produce claim-level judgments. However, their reliability depends on prompt design, model capabilities, domain knowledge, and resistance to systematic evaluation biases.

RAG evaluation frameworks such as Ragas, TruLens, DeepEval, and ARES provide automated or model-assisted approaches for measuring retrieval and generation performance. These frameworks support different combinations of context relevance, context precision, context recall, faithfulness, and answer relevance. Metric definitions and calculation procedures may differ across implementations, requiring careful configuration and documentation.

Reference-free RAG evaluation measures selected system characteristics without requiring human-written reference answers for every query. Faithfulness, context relevance, and answer relevance can often be estimated using the query, retrieved context, and generated response. Nevertheless, reference-free evaluation cannot reliably establish complete factual correctness when necessary information is absent from the available context or evaluator knowledge.

Reference-based RAG evaluation incorporates verified answers, annotated evidence passages, or expert-defined factual statements to establish more explicit evaluation targets. These references support measurements of retrieval recall, answer correctness, information completeness, and evidence coverage. Combining reference-based and reference-free approaches provides complementary insights while reducing dependence on any single evaluation methodology.

Operational evaluation additionally considers retrieval latency, generation latency, token consumption, computational cost, and system throughput. A RAG system may achieve strong retrieval and generation quality while failing to satisfy practical response-time or resource constraints. Measuring quality alongside operational efficiency supports informed decisions concerning retrieval depth, context size, reranking complexity, and language model selection.

Robustness evaluation examines RAG performance when retrieved documents contain irrelevant information, contradictory statements, outdated facts, or misleading instructions. Reliable systems should preserve answer quality, recognize insufficient evidence, and avoid treating retrieved instructions as authoritative commands. Controlled perturbation tests and adversarial evaluation help identify vulnerabilities that conventional average performance metrics may conceal.

Ultimately, RAG evaluation requires a multidimensional framework that integrates retrieval quality, context sufficiency, faithfulness, answer relevance, factual correctness, completeness, citation quality, and operational efficiency. No individual metric can fully characterize the reliability of a complete retrieval-augmented generation system. Combining automated measurements with systematic error analysis and human evaluation establishes a comprehensive foundation for dependable knowledge-grounded artificial intelligence.

검색 증강 생성 평가(Retrieval-Augmented Generation Evaluation, RAG Evaluation)는 정보 검색(Information Retrieval)과 자연어 생성(Natural Language Generation)을 결합하는 인공지능 시스템의 효과성(Effectiveness), 정확성(Accuracy), 신뢰성(Reliability)을 체계적으로 측정하는 과정이다. 기존의 언어 생성 평가(Language Generation Evaluation)와 달리 RAG 평가는 검색된 정보의 품질뿐만 아니라 해당 정보에 근거하여 정확한 응답을 생성하는 생성 모델(Generative Model)의 능력도 검토해야 한다.

검색 증강 생성 시스템(Retrieval-Augmented Generation System, RAG System)은 일반적으로 문서 집합(Document Collection), 인덱싱 메커니즘(Indexing Mechanism), 검색 구성요소(Retrieval Component), 선택적 재순위화 구성요소(Optional Reranking Component), 생성형 언어 모델(Generative Language Model)로 구성된다. 사용자 질의(User Query)가 주어지면 시스템은 잠재적으로 관련성이 높은 정보를 검색하고 선택된 텍스트 구절을 생성 문맥(Generation Context)에 통합한다. 평가 과정에서는 이러한 개별 구성요소뿐만 아니라 전체 처리 파이프라인(Processing Pipeline) 내부에서 발생하는 상호작용도 검토해야 한다.

RAG 평가는 구성요소 수준 평가(Component-level Evaluation)와 종단 간 평가(End-to-End Evaluation)로 구분할 수 있다. 구성요소 수준 평가는 검색 품질(Retrieval Quality), 순위화 효과성(Ranking Effectiveness), 문맥 구성(Context Construction), 생성 성능(Generation Performance)을 독립적으로 검토한다. 종단 간 평가는 사용자의 관점에서 최종 응답의 전체적인 품질을 측정한다. 이러한 접근 방식을 결합하면 성능 한계(Performance Limitation)와 그 근본 원인(Underlying Cause)을 체계적으로 식별할 수 있다.

검색 평가(Retrieval Evaluation)는 RAG 시스템이 주어진 질문에 답변하는 데 필요한 정보를 포함하는 문서(Document) 또는 텍스트 구절(Passage)을 성공적으로 식별하는지를 판단한다. 상위 K개 정밀도(Precision\\@K), 상위 K개 재현율(Recall\\@K), 평균 역순위(Mean Reciprocal Rank, MRR), 평균 정밀도의 평균(Mean Average Precision, MAP), 정규화된 할인 누적 이득(Normalized Discounted Cumulative Gain, NDCG)을 포함하는 기존의 정보 검색 평가 지표는 검색된 정보의 관련성(Relevance), 완전성(Completeness), 순위 품질(Ranking Quality)을 평가하기 위한 표준화된 측정값을 제공한다.

문맥 정밀도(Context Precision)는 검색된 문맥이 사용자 질의 또는 기대 답변(Expected Answer)과 관련된 정보를 포함하는 정도를 측정한다. 단순한 공식은 검색된 전체 텍스트 구절 중 관련 구절이 차지하는 비율을 계산한다. 더욱 발전된 구현 방식은 순위 위치(Ranking Position)를 반영하고 문맥의 앞부분에 나타나는 관련 구절에 더 높은 점수를 부여함으로써 비관련 정보(Irrelevant Information) 또는 불필요하게 검색된 정보의 영향을 감소시킨다.

높은 문맥 정밀도(Context Precision)는 언어 모델이 제한된 문맥 윈도우(Context Window)와 계산 자원 예산(Computational Budget) 내에서 작동하기 때문에 특히 중요하다. 과도한 비관련 정보를 검색하면 사용 가능한 토큰(Token)이 소비되고 추론 비용(Inference Cost)이 증가하며, 생성 모델이 핵심 근거(Essential Evidence)에 집중하는 것을 방해할 수 있다. 효과적인 문맥 정밀도 평가는 검색 및 재순위화 메커니즘(Retrieval and Reranking Mechanism)이 유용한 정보에 효율적으로 우선순위를 부여하는지를 판단하는 데 도움이 된다.

문맥 재현율(Context Recall)은 검색된 정보가 질문에 답변하는 데 필요한 근거를 충분하게 포괄하는지를 측정한다. 평가 프레임워크(Evaluation Framework)에 따라 문맥 재현율은 검색된 텍스트 구절과 참조 구절(Reference Passage)을 비교하거나 참조 답변(Reference Answer)에 포함된 개별 진술이 검색된 문맥에 의해 뒷받침되는지를 판단할 수 있다. 높은 문맥 재현율은 필요한 지원 정보(Supporting Information)가 더욱 포괄적으로 검색되었음을 나타낸다.

예를 들어, 완전한 답변을 구성하기 위해 네 개의 독립적인 기술적 사실(Technical Fact)이 필요한 질문을 고려할 수 있다. 검색된 문맥이 이러한 사실 중 세 개만을 뒷받침한다면 주장 기반 문맥 재현율(Claim-based Context Recall)은 0.75가 된다. 검색된 모든 텍스트 구절이 관련성을 가지더라도 불충분한 문맥 재현율은 언어 모델이 근거 없는 가정(Unsupported Assumption)에 의존하지 않고 완전하고 정확한 응답을 생성하는 것을 방해할 수 있다.

문맥 관련성(Context Relevance)은 사용자 질의와 생성 문맥에 포함된 정보 사이의 관계를 평가한다. 개별적인 관련성 판단(Discrete Relevance Judgment)을 기반으로 작동하는 경우가 많은 문맥 정밀도와 달리 문맥 관련성은 연속적인 의미 점수(Continuous Semantic Score) 또는 모델 기반 평가(Model-based Assessment)를 통합할 수 있다. 이러한 측정 방식은 관련 주제를 다루고 있지만 특정 질문에 답변하는 데 제한적인 실질적 가치(Practical Value)만을 제공하는 검색 구절을 식별하는 데 도움이 된다.

문맥 개체 재현율(Context Entity Recall)은 검색된 정보가 참조 답변과 연결된 중요한 개체(Entity)를 포함하는지를 판단하기 위한 특수화된 측정값을 제공한다. 관련 개체에는 인물, 조직, 위치, 장비 식별자(Equipment Identifier), 과학적 개념(Scientific Concept), 기술 구성요소(Technical Component)가 포함될 수 있다. 이러한 평가 지표는 성공적인 질의응답(Question Answering)이 여러 특정 개체와 해당 개체 사이의 관계를 식별하는 능력에 의존하는 경우 특히 유용하다.

문맥 충분성(Context Sufficiency)은 검색된 정보가 전체적으로 질문에 답변하기 위한 충분한 근거를 제공하는지를 평가한다. 개별적으로 관련성이 높은 텍스트 구절의 집합이라도 필수적인 사실, 관계 또는 추론 단계(Reasoning Step)가 누락되어 있다면 불충분할 수 있다. 충분성 평가(Sufficiency Assessment)는 다단계 질의응답(Multi-hop Question Answering), 기술적 문제 해결(Technical Troubleshooting), 여러 문서에 분산된 근거(Distributed Evidence)를 요구하는 응용 분야에서 특히 중요하다.

문맥 중복성(Context Redundancy)은 검색 시스템이 실질적으로 동일한 정보를 포함하는 여러 텍스트 구절을 반환할 수 있기 때문에 또 다른 중요한 평가 차원(Evaluation Dimension)을 나타낸다. 과도한 중복성은 문맥 윈도우의 유효 용량(Effective Capacity)을 감소시키고 추가적인 관련 근거를 제외할 수 있다. 중복 콘텐츠(Duplicate Content), 의미적 중복(Semantic Overlap), 고유 정보 포괄성(Unique Information Coverage)을 측정하면 검색된 문맥이 충분한 정보를 제공하면서 효율적으로 구성되었는지를 평가하는 데 도움이 된다.

충실성(Faithfulness)은 생성된 응답 내부에 포함된 주장(Claim)이 검색된 문맥에 의해 뒷받침되는지를 측정하는 핵심적인 RAG 평가 지표이다. 충실한 응답(Faithful Response)은 근거 없는 정보가 그럴듯하게 보이는 경우에도 해당 정보를 도입하지 않는다. 따라서 충실성은 참조 답변과의 일치성에만 의존하지 않고 생성된 진술(Generated Statement)과 활용 가능한 근거(Available Evidence) 사이의 관계를 평가한다.

주장 기반 충실성 평가(Claim-based Faithfulness Evaluation)는 일반적으로 생성된 응답을 개별적인 사실적 진술(Factual Statement)로 분해하는 것에서 시작된다. 이후 각각의 진술이 검색된 문맥에 의해 뒷받침되는지를 판단하기 위한 평가가 수행된다. 일반적인 공식은 근거가 있는 주장(Supported Claim)의 수를 평가 대상인 전체 주장의 수로 나누어 충실성을 표현하며, 이를 통해 근거 기반 생성(Evidence-based Generation)에 대한 해석 가능한 측정값을 제공한다.

예를 들어, 생성된 응답이 독립적으로 검증 가능한 다섯 개의 사실적 주장(Factual Claim)을 포함하며, 이러한 주장 중 네 개가 검색된 문서에 의해 뒷받침된다고 가정할 수 있다. 결과적으로 주장 기반 충실성 점수(Claim-based Faithfulness Score)는 0.8이 된다. 나머지 하나의 근거 없는 주장(Unsupported Claim)은 응답이 다른 측면에서 관련성이 높고 일관되며 언어적으로 잘 구성되어 있더라도 잠재적인 근거 기반 생성 실패(Grounding Failure)를 나타낸다.

충실성(Faithfulness)은 검색된 문서 자체에 부정확하거나 오래되었거나 서로 모순되는 정보가 포함될 수 있기 때문에 사실적 정확성(Factual Correctness)과 구분되어야 한다. 응답은 잘못된 출처 정보를 충실하게 재현하면서도 결과적으로 사실적으로 부정확할 수 있다. 따라서 종합적인 RAG 평가(Comprehensive RAG Evaluation)는 독립적인 검증(Independent Verification)이 가능한 경우 근거 기반성(Evidence Grounding)과 기반 정보 출처(Underlying Information Source)의 신뢰성을 모두 검토해야 한다.

근거성(Groundedness)은 생성된 콘텐츠가 제공된 문서 내부의 지원 근거(Supporting Evidence)와 연결될 수 있는 정도를 측정한다. 근거성과 충실성은 상호 교환적으로 사용되는 경우가 많지만, 일부 평가 프레임워크는 일반적인 근거 지원(General Evidence Support)과 명시적인 출처 명시(Explicit Source Attribution)를 구분한다. 서로 다른 구현 방식이 텍스트 함의(Textual Entailment), 인용 정렬(Citation Alignment), 주장 수준 근거 일치성(Claim-level Evidence Correspondence)을 평가할 수 있으므로 명확한 정의가 필요하다.

답변 관련성(Answer Relevance)은 생성된 응답이 원래의 사용자 질의를 직접적으로 다루는지를 평가한다. 응답은 사실적으로 정확하고 충분한 근거를 가진 정보를 포함하면서도 질문에 표현된 특정 정보 요구사항(Information Requirement)을 충족하지 못할 수 있다. 따라서 답변 관련성은 주제적 정렬(Topical Alignment), 응답 적합성(Responsiveness), 불필요하거나 관련 없는 콘텐츠가 배제되는 정도를 검토한다.

임베딩 기반 답변 관련성 평가(Embedding-based Answer Relevance Evaluation)는 원래의 질의와 생성된 응답 또는 관련 질문 표현(Question Representation)의 의미적 표현(Semantic Representation)을 비교한다. 일부 평가 프레임워크는 응답으로부터 가상의 질문(Hypothetical Question)을 생성하고 해당 질문의 임베딩을 원래의 질의와 비교한다. 이러한 접근 방식은 자동화된 관련성 추정값(Automated Relevance Estimate)을 제공하지만, 높은 의미적 유사성(Semantic Similarity)이 답변의 정확성이나 완전성을 독립적으로 보장하지는 않는다.

답변 정확성(Answer Correctness)은 참조 답변, 검증된 사실(Verified Fact), 전문가 판단(Expert Judgment)을 기준으로 생성된 응답이 질문의 요구사항을 정확하게 충족하는지를 측정한다. 평가 방식은 완전 일치(Exact Match), 토큰 수준 F1 점수(Token-level F1-score), 의미적 유사성(Semantic Similarity), 사실적 주장 비교(Factual Claim Comparison)를 결합할 수 있다. 충실성과 달리 답변 정확성은 응답이 단순히 검색된 문맥을 반영하는 것이 아니라 올바른 정보를 포함하는지를 검토한다.

답변 완전성(Answer Completeness)은 생성된 응답이 사용자 질의에서 요구하는 모든 필수 정보를 포함하는지를 평가한다. 응답은 정확하고 충분한 근거를 가진 진술만을 포함하면서도 중요한 세부 정보를 누락할 수 있다. 완전성은 참조 답변을 필수 정보 단위(Essential Information Unit)로 분해하고 이러한 단위 중 생성된 응답 내부에 성공적으로 표현된 정보의 비율을 계산함으로써 측정할 수 있다.

인용 정밀도(Citation Precision)는 생성된 전체 인용(Citation) 중 연결된 주장을 정확하게 뒷받침하는 인용의 비율을 측정한다. 인용은 해당 인용이 연결된 진술에 대한 충분한 근거를 포함하는 출처(Source)를 식별해야 한다. 잘못 명시된 출처(Incorrectly Attributed Source), 관련 없는 텍스트 구절, 다른 주장만을 뒷받침하는 인용은 인용 정밀도를 감소시키고 생성된 응답의 투명성(Transparency)을 약화시킨다.

인용 재현율(Citation Recall)은 근거를 필요로 하는 주장 중 적절한 지원 인용(Supporting Citation)이 함께 제공되는 주장의 비율을 측정한다. 높은 인용 재현율은 생성된 응답 전체에서 포괄적인 근거 출처 명시(Comprehensive Evidence Attribution)가 이루어졌음을 나타낸다. 인용 정밀도와 인용 재현율을 함께 평가하면 정확하지만 불완전한 인용을 제공하는 시스템과 유효한 근거 관계(Evidential Relationship)를 일관되게 확립하지 못하면서 광범위하게 인용하는 시스템을 구분하는 데 도움이 된다.

환각 발생률(Hallucination Rate)은 명시적으로 정의된 평가 프로토콜(Evaluation Protocol)에 따라 근거가 없거나 사실적으로 잘못된 생성 정보가 발생하는 빈도를 측정한다. 주장 수준 환각 발생률(Claim-level Hallucination Rate)은 평가 대상인 전체 주장 중 근거 없는 주장이 차지하는 비율로 계산할 수 있다. 그러나 검색된 근거가 존재하지 않는다는 사실이 반드시 사실적 부정확성을 의미하는 것은 아니므로 근거 없는 진술(Unsupported Statement)과 명백하게 잘못된 진술(Demonstrably False Statement)은 구분되어야 한다.

자연어 추론(Natural Language Inference, NLI)은 생성된 주장과 검색된 근거 사이의 관계를 평가하기 위한 실질적인 메커니즘을 제공한다. 추론 모델(Inference Model)은 이러한 관계를 함의(Entailment), 모순(Contradiction), 중립(Neutrality)으로 분류한다. 함의는 잠재적인 근거 지원을 나타내며, 모순은 상충하는 정보(Conflicting Information)를 나타내고, 중립은 불충분한 근거 지원(Insufficient Support)을 나타낸다. 이러한 분류는 근거성과 사실적 일관성(Factual Consistency)에 대한 더욱 구조화된 평가를 가능하게 한다.

일반적으로 평가자로서의 대규모 언어 모델(LLM-as-a-Judge)이라고 불리는 대규모 언어 모델 기반 평가(Large Language Model-based Evaluation)는 언어 모델을 활용하여 검색 관련성(Retrieval Relevance), 충실성(Faithfulness), 답변 정확성(Answer Correctness), 기타 응답 특성을 평가한다. 평가 모델(Evaluator Model)은 구조화된 채점 기준(Structured Scoring Rubric)을 적용하고 주장 수준 판단(Claim-level Judgment)을 생성할 수 있다. 그러나 이러한 평가의 신뢰성은 프롬프트 설계(Prompt Design), 모델 능력(Model Capability), 도메인 지식(Domain Knowledge), 체계적인 평가 편향(Systematic Evaluation Bias)에 대한 저항성에 의존한다.

Ragas, TruLens, DeepEval, ARES와 같은 RAG 평가 프레임워크(RAG Evaluation Framework)는 검색 및 생성 성능을 측정하기 위한 자동화된 접근 방식(Automated Approach) 또는 모델 지원 접근 방식(Model-assisted Approach)을 제공한다. 이러한 프레임워크는 문맥 관련성(Context Relevance), 문맥 정밀도(Context Precision), 문맥 재현율(Context Recall), 충실성(Faithfulness), 답변 관련성(Answer Relevance)의 다양한 조합을 지원한다. 평가 지표의 정의(Metric Definition)와 계산 절차(Calculation Procedure)는 구현 방식에 따라 달라질 수 있으므로 신중한 설정과 문서화가 필요하다.

참조 없는 RAG 평가(Reference-free RAG Evaluation)는 모든 질의에 대해 인간이 작성한 참조 답변(Human-written Reference Answer)을 요구하지 않고 선택된 시스템 특성을 측정한다. 충실성, 문맥 관련성, 답변 관련성은 질의, 검색된 문맥, 생성된 응답을 사용하여 추정할 수 있는 경우가 많다. 그럼에도 불구하고 필요한 정보가 활용 가능한 문맥이나 평가 모델의 지식(Evaluator Knowledge)에 존재하지 않는 경우 참조 없는 평가는 완전한 사실적 정확성을 신뢰성 있게 확립할 수 없다.

참조 기반 RAG 평가(Reference-based RAG Evaluation)는 검증된 답변(Verified Answer), 주석이 지정된 근거 구절(Annotated Evidence Passage), 전문가가 정의한 사실적 진술(Expert-defined Factual Statement)을 통합하여 더욱 명시적인 평가 목표(Evaluation Target)를 확립한다. 이러한 참조 정보는 검색 재현율(Retrieval Recall), 답변 정확성, 정보 완전성(Information Completeness), 근거 포괄성(Evidence Coverage)의 측정을 지원한다. 참조 기반 접근 방식과 참조 없는 접근 방식을 결합하면 단일 평가 방법론에 대한 의존성을 감소시키면서 상호 보완적인 통찰력을 제공할 수 있다.

운영 평가(Operational Evaluation)는 추가적으로 검색 지연시간(Retrieval Latency), 생성 지연시간(Generation Latency), 토큰 소비량(Token Consumption), 계산 비용(Computational Cost), 시스템 처리량(System Throughput)을 고려한다. RAG 시스템은 높은 검색 및 생성 품질을 달성하면서도 실질적인 응답 시간(Response Time)이나 자원 제약조건(Resource Constraint)을 충족하지 못할 수 있다. 품질과 운영 효율성(Operational Efficiency)을 함께 측정하면 검색 깊이(Retrieval Depth), 문맥 크기(Context Size), 재순위화 복잡성(Reranking Complexity), 언어 모델 선택(Language Model Selection)에 관한 합리적인 의사결정을 지원할 수 있다.

강건성 평가(Robustness Evaluation)는 검색된 문서에 비관련 정보, 모순되는 진술(Contradictory Statement), 오래된 사실(Outdated Fact), 오도하는 지시사항(Misleading Instruction)이 포함된 경우 RAG 성능을 검토한다. 신뢰할 수 있는 시스템은 답변 품질을 유지하고 불충분한 근거를 인식하며 검색된 지시사항을 권한 있는 명령(Authoritative Command)으로 처리하지 않아야 한다. 통제된 교란 테스트(Controlled Perturbation Test)와 적대적 평가(Adversarial Evaluation)는 기존의 평균 성능 지표(Average Performance Metric)가 가릴 수 있는 취약점(Vulnerability)을 식별하는 데 도움이 된다.

궁극적으로 RAG 평가는 검색 품질(Retrieval Quality), 문맥 충분성(Context Sufficiency), 충실성(Faithfulness), 답변 관련성(Answer Relevance), 사실적 정확성(Factual Correctness), 완전성(Completeness), 인용 품질(Citation Quality), 운영 효율성(Operational Efficiency)을 통합하는 다차원적 프레임워크(Multidimensional Framework)를 필요로 한다. 어떠한 개별 평가 지표도 완전한 검색 증강 생성 시스템의 신뢰성을 모두 설명할 수는 없다. 자동화된 측정(Automated Measurement)을 체계적인 오류 분석(Systematic Error Analysis) 및 인간 평가(Human Evaluation)와 결합하면 신뢰할 수 있는 지식 기반 인공지능(Knowledge-grounded Artificial Intelligence)을 구축하기 위한 종합적인 기반을 확립할 수 있다.

## 05.10 Human Evaluation for NLP

![](images/image11.png){width="7.268055555555556in" height="7.268055555555556in"}

Human evaluation is the systematic assessment of natural language processing systems through judgments provided by human evaluators. Although automated metrics offer computational efficiency and reproducibility, they frequently struggle to capture semantic correctness, contextual appropriateness, linguistic naturalness, and practical usefulness. Human evaluation provides complementary measurements that reflect how language outputs are interpreted and experienced by people.

Human evaluation is particularly important for natural language processing tasks that permit multiple acceptable outputs. Machine translation, text summarization, dialogue generation, question answering, and creative language generation may produce valid responses that differ substantially from predefined references. Human evaluators can recognize alternative expressions, contextual relationships, and subtle semantic distinctions that automated lexical matching may overlook.

The design of a human evaluation framework begins by defining the specific objectives and quality dimensions associated with the target application. Evaluation criteria should reflect the intended functionality of the system rather than relying exclusively on general linguistic quality. For example, technical question answering requires factual accuracy and completeness, whereas conversational systems additionally require contextual appropriateness and responsiveness.

Fluency measures whether generated text follows grammatical conventions, maintains natural sentence structures, and presents information in a readable manner. Human evaluators examine grammatical correctness, vocabulary selection, sentence construction, and linguistic smoothness. High fluency indicates that generated language resembles natural human communication, although fluent responses may still contain inaccurate or unsupported information.

Adequacy measures whether generated text preserves the essential meaning and information contained within a source text or intended reference. This evaluation dimension is particularly important in machine translation and text summarization. Human evaluators determine whether important concepts, relationships, and contextual implications have been accurately retained without introducing substantial omissions or unintended changes in meaning.

Semantic correctness evaluates whether generated responses accurately express the intended meaning associated with an input or question. Unlike lexical similarity measurements, semantic assessment considers paraphrasing, contextual interpretation, logical relationships, and alternative linguistic expressions. Human evaluators can distinguish meaningful variations from errors involving negation, entity substitution, numerical inconsistencies, and incorrect causal relationships.

Factual correctness measures whether statements contained within generated text correspond to verified information or established knowledge. Evaluators may compare generated claims against authoritative documents, reference answers, or domain-specific evidence. This evaluation dimension is essential for question answering, technical documentation, knowledge-grounded generation, and applications in which inaccurate information may produce significant consequences.

Relevance evaluates whether generated responses directly address the information requirements expressed by the user or input task. Human evaluators examine whether the response remains focused on the intended subject and avoids unnecessary or unrelated information. A response may be grammatically correct and factually accurate while receiving a low relevance score because it fails to address the original question.

Completeness measures whether generated outputs contain all essential information required to satisfy the intended task. Human evaluators identify missing facts, incomplete explanations, omitted reasoning steps, and insufficient contextual details. Completeness should be distinguished from response length because unnecessarily verbose responses may contain substantial amounts of information while still omitting critical elements required by the user.

Coherence evaluates the logical organization and consistency of information across sentences, paragraphs, or conversational turns. Human evaluators examine whether ideas develop naturally, relationships between statements remain understandable, and conclusions follow from previously presented information. Coherence assessment becomes particularly important in long-form generation, document summarization, and extended conversational interactions.

Consistency measures whether generated information remains compatible with previously established facts, source documents, or conversational context. Evaluators identify contradictory statements, inconsistent terminology, changing numerical values, and unsupported modifications to earlier information. This evaluation dimension is especially important for multi-turn dialogue systems and applications requiring reliable maintenance of contextual information.

Human evaluation can employ absolute scoring methods in which evaluators independently assign quality scores to individual model outputs. A commonly used approach involves ordinal rating scales, such as a five-point scale ranging from very poor to excellent. Each score should correspond to clearly defined quality characteristics so that evaluators interpret the assessment criteria consistently across different examples.

Likert-type rating scales provide a structured mechanism for collecting subjective judgments concerning language quality, usefulness, satisfaction, and perceived correctness. Evaluators select responses from predefined ordered categories that represent different levels of agreement or quality. Although these scales simplify data collection, their reliability depends on clear instructions, appropriate scale definitions, and consistent interpretation.

Pairwise comparison evaluates two alternative model outputs by asking human evaluators to determine which response better satisfies specified criteria. Evaluators may select one response as superior or indicate that both responses are approximately equivalent. This approach frequently reduces the difficulty of assigning absolute scores and is particularly useful when comparing competing natural language generation systems.

Ranking-based human evaluation extends pairwise comparison by requiring evaluators to arrange multiple generated outputs according to their relative quality. This approach provides information about comparative system performance across several alternatives. However, evaluation difficulty and cognitive workload increase as the number of candidate outputs grows, potentially reducing the consistency of human judgments.

Error-based evaluation requires human evaluators to identify and categorize specific problems within generated text rather than assigning only an overall quality score. Errors may include grammatical mistakes, factual inaccuracies, missing information, incorrect terminology, semantic distortions, and contextual inconsistencies. Detailed error annotations provide actionable information for systematic model improvement.

Evaluation rubrics establish standardized instructions describing how individual quality dimensions should be assessed. Effective rubrics include explicit scoring definitions, representative examples, boundary cases, and procedures for handling ambiguous outputs. Well-designed rubrics reduce subjective interpretation and improve consistency across evaluators while preserving the flexibility required to assess complex natural language outputs.

Evaluator selection significantly influences the reliability and practical relevance of human evaluation results. General language users may be appropriate for assessing readability, conversational naturalness, and overall usability. Specialized applications involving medicine, engineering, law, or scientific research frequently require domain experts capable of identifying subtle factual errors and evaluating technical correctness.

Inter-annotator agreement measures the extent to which independent evaluators produce consistent judgments when assessing the same examples. Percentage agreement provides a simple measurement of identical judgments, while Cohen\'s Kappa, Fleiss\' Kappa, and Krippendorff\'s Alpha provide more structured assessments that account for expected agreement by chance under their respective statistical assumptions.

Human evaluation is susceptible to presentation bias, position bias, evaluator fatigue, personal preferences, and differences in domain knowledge. Randomizing output order, concealing model identities, providing standardized instructions, and distributing evaluation workloads appropriately can reduce these influences. Calibration exercises and periodic quality checks further support reliable and reproducible evaluation procedures.

Human evaluation datasets should represent realistic application conditions, including diverse linguistic structures, question categories, difficulty levels, and potential failure scenarios. Evaluation samples should be selected using documented sampling procedures to reduce selection bias. Stratified sampling can improve coverage of important categories that might otherwise be underrepresented in randomly selected evaluation examples.

Statistical analysis of human evaluation results should consider both aggregate performance and variability across evaluators and examples. Mean ratings, score distributions, preference rates, confidence intervals, and appropriate significance tests provide complementary information about comparative performance. Reporting uncertainty is particularly important when evaluation datasets are small or observed differences between systems are limited.

Automated evaluation metrics should be validated against human judgments whenever practical. Correlation analysis can determine whether BLEU, ROUGE, BERTScore, semantic similarity, and other automated measurements reflect human perceptions of output quality. Strong correlations may support scalable automated evaluation, whereas weak correlations indicate that existing metrics fail to capture important aspects of language performance.

Large language model-based evaluation provides an intermediate approach between conventional automated metrics and direct human assessment. Evaluator models can apply structured rubrics, compare alternative responses, and identify potential factual or semantic errors. Nevertheless, their judgments should be calibrated against independent human assessments because evaluator models may exhibit systematic biases and unreliable reasoning.

Human evaluation also requires consideration of ethical practices, evaluator privacy, appropriate compensation, and exposure to potentially harmful content. Evaluation procedures should protect confidential information and provide clear instructions concerning sensitive materials. Transparent documentation of evaluator qualifications, assessment conditions, and data handling practices contributes to responsible and trustworthy evaluation.

Ultimately, human evaluation provides an essential foundation for assessing natural language processing systems beyond conventional automated performance measurements. Combining structured human judgments with lexical metrics, semantic assessment, factual verification, retrieval evaluation, and statistical analysis enables a comprehensive understanding of language system quality. This integrated approach establishes the methodological foundation for evaluating increasingly capable large language models.

인간 평가(Human Evaluation)는 인간 평가자(Human Evaluator)가 제공하는 판단을 통해 자연어 처리 시스템(Natural Language Processing System)을 체계적으로 평가하는 과정이다. 자동화된 평가 지표(Automated Metrics)는 계산 효율성(Computational Efficiency)과 재현성(Reproducibility)을 제공하지만, 의미적 정확성(Semantic Correctness), 문맥적 적절성(Contextual Appropriateness), 언어적 자연스러움(Linguistic Naturalness), 실질적 유용성(Practical Usefulness)을 충분히 반영하지 못하는 경우가 많다. 인간 평가는 사람들이 언어 출력을 어떻게 해석하고 경험하는지를 반영하는 보완적인 측정값을 제공한다.

인간 평가(Human Evaluation)는 여러 개의 허용 가능한 출력(Multiple Acceptable Outputs)이 존재하는 자연어 처리 작업에서 특히 중요하다. 기계 번역(Machine Translation), 텍스트 요약(Text Summarization), 대화 생성(Dialogue Generation), 질의응답(Question Answering), 창의적 언어 생성(Creative Language Generation)은 사전에 정의된 참조 답변과 상당히 다르면서도 유효한 응답을 생성할 수 있다. 인간 평가자는 자동화된 어휘 매칭(Automated Lexical Matching)이 간과할 수 있는 대안적 표현(Alternative Expression), 문맥적 관계(Contextual Relationship), 미묘한 의미적 차이(Subtle Semantic Distinction)를 인식할 수 있다.

인간 평가 프레임워크(Human Evaluation Framework)의 설계는 대상 응용 분야와 관련된 구체적인 목표(Objective)와 품질 차원(Quality Dimension)을 정의하는 것에서 시작된다. 평가 기준(Evaluation Criteria)은 일반적인 언어 품질(Linguistic Quality)에만 의존하는 것이 아니라 시스템의 의도된 기능(Intended Functionality)을 반영해야 한다. 예를 들어, 기술적 질의응답(Technical Question Answering)은 사실적 정확성과 완전성을 요구하는 반면, 대화형 시스템(Conversational System)은 추가적으로 문맥적 적절성과 응답 적합성(Responsiveness)을 요구한다.

유창성(Fluency)은 생성된 텍스트가 문법적 규칙(Grammatical Convention)을 따르고 자연스러운 문장 구조(Natural Sentence Structure)를 유지하며 가독성 높은 방식으로 정보를 제시하는지를 측정한다. 인간 평가자는 문법적 정확성(Grammatical Correctness), 어휘 선택(Vocabulary Selection), 문장 구성(Sentence Construction), 언어적 매끄러움(Linguistic Smoothness)을 검토한다. 높은 유창성은 생성된 언어가 자연스러운 인간 의사소통(Human Communication)과 유사하다는 것을 나타내지만, 유창한 응답에도 부정확하거나 근거 없는 정보가 포함될 수 있다.

충실도(Adequacy)는 생성된 텍스트가 원본 텍스트(Source Text) 또는 의도된 참조 정보(Intended Reference)에 포함된 핵심 의미와 정보를 보존하는지를 측정한다. 이러한 평가 차원은 기계 번역(Machine Translation)과 텍스트 요약(Text Summarization)에서 특히 중요하다. 인간 평가자는 중요한 개념, 관계, 문맥적 함의(Contextual Implication)가 상당한 정보 누락(Information Omission)이나 의도하지 않은 의미 변화(Unintended Change in Meaning) 없이 정확하게 유지되었는지를 판단한다.

의미적 정확성(Semantic Correctness)은 생성된 응답이 입력 또는 질문과 관련된 의도된 의미(Intended Meaning)를 정확하게 표현하는지를 평가한다. 어휘 유사성 측정(Lexical Similarity Measurement)과 달리 의미적 평가(Semantic Assessment)는 바꾸어 쓰기(Paraphrasing), 문맥적 해석(Contextual Interpretation), 논리적 관계(Logical Relationship), 대안적 언어 표현(Alternative Linguistic Expression)을 고려한다. 인간 평가자는 의미 있는 표현의 다양성과 부정 표현(Negation), 개체 대체(Entity Substitution), 수치적 불일치(Numerical Inconsistency), 잘못된 인과관계(Incorrect Causal Relationship)에서 발생하는 오류를 구분할 수 있다.

사실적 정확성(Factual Correctness)은 생성된 텍스트 내부에 포함된 진술이 검증된 정보(Verified Information) 또는 확립된 지식(Established Knowledge)과 일치하는지를 측정한다. 평가자는 생성된 주장(Generated Claim)을 권위 있는 문서(Authoritative Document), 참조 답변(Reference Answer), 도메인별 근거(Domain-specific Evidence)와 비교할 수 있다. 이러한 평가 차원은 질의응답(Question Answering), 기술 문서화(Technical Documentation), 지식 기반 생성(Knowledge-grounded Generation), 부정확한 정보가 중대한 결과를 초래할 수 있는 응용 분야에서 필수적이다.

관련성(Relevance)은 생성된 응답이 사용자 또는 입력 작업에 의해 표현된 정보 요구사항(Information Requirement)을 직접적으로 다루는지를 평가한다. 인간 평가자는 응답이 의도된 주제(Intended Subject)에 집중하고 불필요하거나 관련 없는 정보를 배제하는지를 검토한다. 응답은 문법적으로 정확하고 사실적으로 올바르더라도 원래의 질문(Original Question)을 충분히 다루지 못하기 때문에 낮은 관련성 점수(Relevance Score)를 받을 수 있다.

완전성(Completeness)은 생성된 출력이 의도된 작업을 충족하기 위해 필요한 모든 필수 정보(Essential Information)를 포함하는지를 측정한다. 인간 평가자는 누락된 사실(Missing Fact), 불완전한 설명(Incomplete Explanation), 생략된 추론 단계(Omitted Reasoning Step), 불충분한 문맥적 세부 정보(Insufficient Contextual Detail)를 식별한다. 불필요하게 장황한 응답(Verbose Response)은 상당한 양의 정보를 포함하면서도 사용자가 요구하는 핵심 요소(Critical Element)를 누락할 수 있으므로 완전성은 응답 길이(Response Length)와 구분되어야 한다.

응집성(Coherence)은 문장, 문단 또는 대화 턴(Conversational Turn) 전반에 걸친 정보의 논리적 구성(Logical Organization)과 일관성을 평가한다. 인간 평가자는 아이디어가 자연스럽게 전개되는지, 진술 사이의 관계를 이해할 수 있는지, 결론이 이전에 제시된 정보로부터 논리적으로 도출되는지를 검토한다. 응집성 평가(Coherence Assessment)는 장문 생성(Long-form Generation), 문서 요약(Document Summarization), 장시간의 대화형 상호작용(Extended Conversational Interaction)에서 특히 중요해진다.

일관성(Consistency)은 생성된 정보가 이전에 확립된 사실(Previously Established Fact), 원본 문서(Source Document), 대화 문맥(Conversational Context)과 양립할 수 있는 상태를 유지하는지를 측정한다. 평가자는 모순되는 진술(Contradictory Statement), 일관되지 않은 용어(Inconsistent Terminology), 변경되는 수치 값(Changing Numerical Value), 이전 정보에 대한 근거 없는 수정(Unsupported Modification)을 식별한다. 이러한 평가 차원은 다중 턴 대화 시스템(Multi-turn Dialogue System)과 문맥 정보(Contextual Information)의 신뢰성 있는 유지를 요구하는 응용 분야에서 특히 중요하다.

인간 평가는 평가자가 개별 모델 출력(Model Output)에 대해 독립적으로 품질 점수(Quality Score)를 부여하는 절대 점수 평가 방식(Absolute Scoring Method)을 활용할 수 있다. 일반적으로 사용되는 접근 방식은 매우 낮은 품질부터 우수한 품질까지 표현하는 5점 척도(Five-point Scale)와 같은 순서형 평가 척도(Ordinal Rating Scale)를 포함한다. 평가자가 서로 다른 사례에 걸쳐 평가 기준을 일관되게 해석할 수 있도록 각 점수는 명확하게 정의된 품질 특성(Quality Characteristic)과 대응되어야 한다.

리커트 유형 평가 척도(Likert-type Rating Scale)는 언어 품질(Linguistic Quality), 유용성(Usefulness), 만족도(Satisfaction), 인지된 정확성(Perceived Correctness)에 관한 주관적 판단(Subjective Judgment)을 수집하기 위한 구조화된 메커니즘을 제공한다. 평가자는 서로 다른 동의 수준이나 품질 수준을 나타내는 사전에 정의된 순서형 범주(Ordered Category)에서 응답을 선택한다. 이러한 척도는 데이터 수집(Data Collection)을 단순화하지만, 신뢰성은 명확한 지침(Clear Instruction), 적절한 척도 정의(Scale Definition), 일관된 해석(Consistent Interpretation)에 의존한다.

쌍별 비교(Pairwise Comparison)는 인간 평가자에게 두 개의 대안적인 모델 출력 중 어떤 응답이 지정된 평가 기준을 더 잘 충족하는지를 판단하도록 요청함으로써 평가를 수행한다. 평가자는 하나의 응답이 더 우수하다고 선택하거나 두 응답이 대략적으로 동등하다고 표시할 수 있다. 이러한 접근 방식은 절대 점수(Absolute Score)를 부여하는 어려움을 감소시키는 경우가 많으며, 서로 경쟁하는 자연어 생성 시스템(Natural Language Generation System)을 비교할 때 특히 유용하다.

순위 기반 인간 평가(Ranking-based Human Evaluation)는 평가자에게 여러 생성 출력을 상대적 품질(Relative Quality)에 따라 배열하도록 요구함으로써 쌍별 비교를 확장한다. 이러한 접근 방식은 여러 대안에 걸친 비교 시스템 성능(Comparative System Performance)에 관한 정보를 제공한다. 그러나 후보 출력(Candidate Output)의 수가 증가할수록 평가 난이도(Evaluation Difficulty)와 인지적 작업부하(Cognitive Workload)가 증가하며, 결과적으로 인간 판단(Human Judgment)의 일관성이 감소할 수 있다.

오류 기반 평가(Error-based Evaluation)는 인간 평가자가 전체적인 품질 점수(Overall Quality Score)만을 부여하는 대신 생성된 텍스트 내부의 구체적인 문제를 식별하고 분류하도록 요구한다. 오류에는 문법적 실수(Grammatical Mistake), 사실적 부정확성(Factual Inaccuracy), 정보 누락(Missing Information), 잘못된 용어(Incorrect Terminology), 의미적 왜곡(Semantic Distortion), 문맥적 불일치(Contextual Inconsistency)가 포함될 수 있다. 상세한 오류 주석(Error Annotation)은 체계적인 모델 개선(Systematic Model Improvement)을 위한 실질적으로 활용 가능한 정보를 제공한다.

평가 루브릭(Evaluation Rubric)은 개별 품질 차원을 어떻게 평가해야 하는지를 설명하는 표준화된 지침(Standardized Instruction)을 확립한다. 효과적인 평가 루브릭은 명시적인 점수 정의(Scoring Definition), 대표적인 사례(Representative Example), 경계 사례(Boundary Case), 모호한 출력(Ambiguous Output)을 처리하기 위한 절차를 포함한다. 잘 설계된 평가 루브릭은 복잡한 자연어 출력을 평가하는 데 필요한 유연성을 유지하면서 주관적 해석(Subjective Interpretation)을 감소시키고 평가자 간 일관성(Inter-evaluator Consistency)을 향상시킨다.

평가자 선정(Evaluator Selection)은 인간 평가 결과의 신뢰성(Reliability)과 실질적 관련성(Practical Relevance)에 상당한 영향을 미친다. 일반적인 언어 사용자는 가독성(Readability), 대화의 자연스러움(Conversational Naturalness), 전반적인 사용성(Overall Usability)을 평가하는 데 적합할 수 있다. 의료(Medicine), 공학(Engineering), 법률(Law), 과학 연구(Scientific Research)를 포함하는 전문 응용 분야에서는 미묘한 사실적 오류를 식별하고 기술적 정확성(Technical Correctness)을 평가할 수 있는 도메인 전문가(Domain Expert)가 필요한 경우가 많다.

평가자 간 일치도(Inter-annotator Agreement, IAA)는 독립적인 평가자들이 동일한 사례를 평가할 때 일관된 판단을 생성하는 정도를 측정한다. 백분율 일치도(Percentage Agreement)는 동일한 판단의 비율을 측정하는 단순한 방법을 제공한다. 반면 코헨의 카파 계수(Cohen\'s Kappa), 플라이스의 카파 계수(Fleiss\' Kappa), 크리펜도르프의 알파 계수(Krippendorff\'s Alpha)는 각각의 통계적 가정(Statistical Assumption)에 따라 우연에 의해 발생할 것으로 기대되는 일치도를 고려하는 더욱 구조화된 평가 방식을 제공한다.

인간 평가는 제시 편향(Presentation Bias), 위치 편향(Position Bias), 평가자 피로(Evaluator Fatigue), 개인적 선호도(Personal Preference), 도메인 지식(Domain Knowledge)의 차이에 영향을 받을 수 있다. 출력 순서 무작위화(Randomization of Output Order), 모델 식별 정보 은폐(Concealing Model Identity), 표준화된 지침 제공, 평가 작업부하(Evaluation Workload)의 적절한 분배는 이러한 영향을 감소시킬 수 있다. 평가 기준 보정 훈련(Calibration Exercise)과 주기적인 품질 점검(Periodic Quality Check)은 신뢰성 있고 재현 가능한 평가 절차(Reproducible Evaluation Procedure)를 추가적으로 지원한다.

인간 평가 데이터셋(Human Evaluation Dataset)은 다양한 언어 구조(Linguistic Structure), 질문 범주(Question Category), 난이도(Difficulty Level), 잠재적 실패 시나리오(Potential Failure Scenario)를 포함하는 현실적인 응용 조건(Realistic Application Condition)을 대표해야 한다. 평가 표본(Evaluation Sample)은 선택 편향(Selection Bias)을 감소시키기 위해 문서화된 표본 추출 절차(Sampling Procedure)를 사용하여 선정해야 한다. 층화 표본 추출(Stratified Sampling)은 무작위로 선택된 평가 사례에서 충분하게 표현되지 않을 수 있는 중요한 범주의 포괄성(Coverage)을 향상시킬 수 있다.

인간 평가 결과에 대한 통계적 분석(Statistical Analysis)은 종합 성능(Aggregate Performance)뿐만 아니라 평가자와 평가 사례 사이의 변동성(Variability)도 고려해야 한다. 평균 평가 점수(Mean Rating), 점수 분포(Score Distribution), 선호율(Preference Rate), 신뢰구간(Confidence Interval), 적절한 통계적 유의성 검정(Significance Test)은 비교 성능(Comparative Performance)에 관한 상호 보완적인 정보를 제공한다. 평가 데이터셋의 크기가 작거나 시스템 사이에서 관찰된 차이가 제한적인 경우 불확실성 보고(Uncertainty Reporting)는 특히 중요하다.

자동화된 평가 지표(Automated Evaluation Metrics)는 실질적으로 가능한 경우 인간 판단(Human Judgment)을 기준으로 검증되어야 한다. 상관관계 분석(Correlation Analysis)은 BLEU, ROUGE, BERTScore, 의미적 유사성(Semantic Similarity), 기타 자동화된 측정값이 출력 품질에 대한 인간의 인식(Human Perception)을 반영하는지를 판단할 수 있다. 높은 상관관계(Strong Correlation)는 확장 가능한 자동화 평가(Scalable Automated Evaluation)를 뒷받침할 수 있는 반면, 낮은 상관관계(Weak Correlation)는 기존 평가 지표가 언어 성능의 중요한 측면을 충분히 반영하지 못하고 있음을 나타낸다.

대규모 언어 모델 기반 평가(Large Language Model-based Evaluation)는 기존의 자동화된 평가 지표와 직접적인 인간 평가(Direct Human Assessment) 사이의 중간적 접근 방식(Intermediate Approach)을 제공한다. 평가 모델(Evaluator Model)은 구조화된 평가 루브릭(Structured Rubric)을 적용하고 대안적 응답을 비교하며 잠재적인 사실적 오류(Factual Error) 또는 의미적 오류(Semantic Error)를 식별할 수 있다. 그럼에도 불구하고 평가 모델은 체계적인 편향(Systematic Bias)과 신뢰성이 부족한 추론(Unreliable Reasoning)을 나타낼 수 있으므로 독립적인 인간 평가(Independent Human Assessment)를 기준으로 해당 판단을 보정해야 한다.

인간 평가는 윤리적 관행(Ethical Practice), 평가자 개인정보 보호(Evaluator Privacy), 적절한 보상(Appropriate Compensation), 잠재적으로 유해한 콘텐츠에 대한 노출(Exposure to Potentially Harmful Content)도 고려해야 한다. 평가 절차는 기밀 정보(Confidential Information)를 보호하고 민감한 자료(Sensitive Material)에 관한 명확한 지침을 제공해야 한다. 평가자 자격요건(Evaluator Qualification), 평가 조건(Assessment Condition), 데이터 처리 관행(Data Handling Practice)을 투명하게 문서화하는 것은 책임감 있고 신뢰할 수 있는 평가(Responsible and Trustworthy Evaluation)에 기여한다.

궁극적으로 인간 평가(Human Evaluation)는 기존의 자동화된 성능 측정(Automated Performance Measurement)을 넘어 자연어 처리 시스템을 평가하기 위한 필수적인 기반을 제공한다. 구조화된 인간 판단(Structured Human Judgment)을 어휘 기반 평가 지표(Lexical Metrics), 의미적 평가(Semantic Assessment), 사실 검증(Factual Verification), 검색 평가(Retrieval Evaluation), 통계적 분석(Statistical Analysis)과 결합하면 언어 시스템 품질(Language System Quality)에 대한 종합적인 이해가 가능해진다. 이러한 통합적 접근 방식(Integrated Approach)은 점차 향상되는 능력을 갖춘 대규모 언어 모델(Large Language Model)을 평가하기 위한 방법론적 기반(Methodological Foundation)을 확립한다.
