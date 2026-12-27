**Volume 15. Evaluation and Benchmarking**

# 06. LLM Evaluation

## 06.00 What Makes LLM Evaluation Different

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

대규모 언어 모델(Large Language Model, LLM)의 평가는 사전에 정의된 예측 작업을 넘어서는 광범위한 능력을 다루기 때문에 기존 기계 학습(Machine Learning) 시스템의 평가와 근본적으로 다르다. 기존 모델은 일반적으로 입력을 분류하거나, 수치 값을 추정하거나, 특정 패턴을 식별하도록 설계된다. 반면 LLM은 개방형 응답(Open-ended Response)을 생성하고, 지시사항을 해석하며, 정보를 종합하고, 통합된 계산 프레임워크 내에서 다양한 작업을 수행한다.

기존 기계 학습 평가는 일반적으로 입력과 기대 출력(Expected Output) 사이의 관계를 명시적으로 정의할 수 있다고 가정한다. 분류(Classification) 작업은 범주형 레이블을 제공하고, 회귀(Regression) 작업은 수치형 목표값을 제공한다. 반면 LLM은 동일한 입력에 대해 여러 개의 동등하게 적절한 응답을 생성할 수 있다. 이러한 유연성으로 인해 평가는 의미적 해석(Semantic Interpretation), 문맥적 적절성(Contextual Appropriateness), 생성된 응답의 의도된 목적에 의존하게 된다.

언어 생성(Language Generation)의 개방형 특성은 정답 기준(Ground Truth)을 설정하는 데 상당한 어려움을 발생시킨다. 하나의 질문에 대해 서로 다른 어휘, 문장 구조 또는 추론 접근법으로 표현된 여러 유효한 답변이 존재할 수 있다. 따라서 생성된 텍스트와 참조 답변(Reference Answer) 사이의 완전 일치(Exact Matching)는 실제 모델 성능을 과소평가할 수 있다. 효과적인 평가는 정확성의 실질적인 차이와 언어 표현상의 표면적인 차이를 구분해야 한다.

또 다른 중요한 차이점은 LLM 성능의 다차원적 특성(Multidimensional Nature)이다. 생성된 응답은 문법적으로 정확하지만 사실적으로 부정확할 수 있으며, 논리적으로 일관되지만 관련성이 부족하거나, 기술적으로 정확하지만 불필요하게 복잡할 수 있다. 따라서 평가는 사실적 정확성(Factual Accuracy), 관련성(Relevance), 일관성(Coherence), 완전성(Completeness), 추론 품질(Reasoning Quality), 지시사항 준수(Instruction Following), 안전성(Safety), 의사소통 효과성(Communication Effectiveness) 등 다양한 차원을 고려해야 한다.

기존 평가 지표(Evaluation Metrics)는 정확도(Accuracy), 정밀도(Precision), 재현율(Recall), 평균 제곱 오차(Mean Squared Error)와 같은 단일 수치로 성능을 요약하는 경우가 많다. 수치 기반 지표는 LLM 평가에서도 유용하지만, 단일 점수만으로 모델 행동의 전체 범위를 파악하기는 어렵다. 포괄적인 평가 프레임워크(Evaluation Framework)는 다양한 작업과 운영 조건에서 서로 다른 강점, 약점 및 상충 관계(Trade-off)를 드러내는 상호 보완적인 측정 방법을 필요로 한다.

LLM의 범용적 특성(General-purpose Nature)은 하나의 모델이 질의응답(Question Answering), 요약(Summarization), 번역(Translation), 프로그래밍(Programming), 정보 추출(Information Extraction), 수학적 추론(Mathematical Reasoning)을 수행할 수 있다는 점에서 평가를 더욱 복잡하게 만든다. 각각의 작업은 서로 다른 요구사항과 성공 기준을 가진다. 문서 요약에서 우수한 성능을 보이는 모델도 수학적 추론, 사실 검증 또는 복잡한 지시사항 실행에서는 어려움을 겪을 수 있다.

작업 다양성(Task Diversity)은 평가 프레임워크가 서로 다른 인지적 및 기능적 능력을 나타내는 여러 벤치마크(Benchmark)를 포함하도록 요구한다. 이러한 벤치마크는 언어 이해(Language Understanding), 도메인 지식(Domain Knowledge), 논리적 추론(Logical Reasoning), 코드 생성(Code Generation), 다국어 의사소통(Multilingual Communication), 문맥 해석(Contextual Interpretation)을 평가할 수 있다. 그러나 벤치마크 선택은 널리 사용되는 데이터셋에서 높은 성능을 달성하는 것이 실질적인 유용성을 보장한다고 가정하기보다 의도된 응용 분야를 반영해야 한다.

프롬프트 민감도(Prompt Sensitivity)는 LLM 평가와 기존 모델 평가 사이의 또 다른 근본적인 차이점을 나타낸다. 표현 방식, 형식, 예제 또는 지시사항 순서의 사소한 변화도 생성된 응답에 상당한 영향을 미칠 수 있다. 결과적으로 측정된 성능은 모델 자체의 고유한 능력보다는 모델 능력과 프롬프트 설계(Prompt Design) 사이의 상호작용을 반영할 수 있다. 평가 프로토콜(Evaluation Protocol)은 이러한 의존성을 명시적으로 고려해야 한다.

제로샷(Zero-shot), 퓨샷(Few-shot), 지시사항 기반 평가(Instruction-based Evaluation)의 구분은 프롬프트 구성(Prompt Configuration)의 중요성을 보여준다. 제로샷 평가는 작업별 시연 예제 없이 성능을 측정하는 반면, 퓨샷 평가는 입력 문맥 내에 대표적인 예제를 제공한다. 지시사항 기반 평가는 명시적인 요구사항을 해석하는 모델의 능력을 조사한다. 이러한 서로 다른 구성에서 얻어진 결과를 직접적으로 상호 교환 가능한 결과로 취급해서는 안 된다.

LLM의 출력은 추론(Inference) 과정에서 확률적 행동(Stochastic Behavior)을 나타낼 수 있다. 온도(Temperature), 상위 K개 샘플링(Top-k Sampling), 핵 샘플링(Nucleus Sampling)과 같은 샘플링 매개변수(Sampling Parameter)는 생성 토큰을 선택하는 데 사용되는 확률 분포에 영향을 미친다. 따라서 동일한 프롬프트도 반복 실행에 따라 서로 다른 응답을 생성할 수 있다. 신뢰할 수 있는 평가는 통제된 추론 구성, 필요한 경우 반복 실험, 성능 변동성에 대한 통계적 분석을 요구한다.

외부에서 관리되는 응용 프로그래밍 인터페이스(Application Programming Interface, API)를 통해 LLM에 접근하는 경우 재현성(Reproducibility)은 특히 어려운 문제가 된다. 모델 제공자는 모든 구현 세부사항을 공개하지 않은 상태에서 내부 가중치, 추론 인프라, 안전 메커니즘 또는 시스템 수준의 지시사항을 업데이트할 수 있다. 따라서 평가 기록에는 모델 식별자(Model Identifier), 버전 정보(Version Information), 프롬프트 템플릿(Prompt Template), 디코딩 매개변수(Decoding Parameter), 실행 날짜 및 관련 환경 구성이 포함되어야 한다.

사실적 정확성(Factual Accuracy)은 LLM이 모든 진술을 직접 검증하기보다는 학습된 통계적 표현(Statistical Representation)을 통해 응답을 생성하기 때문에 중요한 평가 차원이다. 모델은 근거가 없는 주장, 잘못된 참조 또는 조작된 정보를 포함하는 설득력 있는 설명을 생성할 수 있다. 이러한 행동은 일반적으로 환각(Hallucination)이라고 하며, 지식 집약적(Knowledge-intensive) 또는 안전 민감형(Safety-sensitive) 응용 분야에 언어 모델을 배포할 때 주요한 한계로 작용한다.

환각 평가(Hallucination Evaluation)는 생성된 답변이 참조 응답과 유사한지를 판단하는 것 이상의 검증을 요구한다. 개별적인 사실적 주장은 신뢰할 수 있는 증거, 권위 있는 문서 또는 검증된 지식 출처를 기준으로 조사되어야 한다. 평가는 사실적 모순(Factual Contradiction), 근거 없는 주장(Unsupported Assertion), 조작된 인용(Fabricated Citation), 불확실성을 인정하지 못하는 문제를 구분해야 한다. 이러한 범주는 서로 다른 신뢰성 문제를 드러내며 각기 다른 완화 전략(Mitigation Strategy)을 요구한다.

추론 평가(Reasoning Evaluation)는 올바른 최종 답변이 반드시 신뢰할 수 있는 추론 능력을 입증하는 것은 아니라는 점에서 추가적인 복잡성을 발생시킨다. 모델은 암기(Memorization), 통계적 지름길(Statistical Shortcut) 또는 기대 답변과의 우연한 일치를 통해 올바른 결론에 도달할 수 있다. 반대로 부분적으로 올바른 추론 과정도 사소한 계산 오류로 인해 잘못된 최종 결과를 생성할 수 있다. 따라서 결과의 정확성과 관찰 가능한 추론 품질을 모두 고려해야 한다.

지시사항 준수(Instruction Following)는 LLM 평가의 또 다른 필수적인 특성이다. 사용자는 응답 길이, 형식, 용어, 어조, 언어 및 운영 제약조건에 관한 요구사항을 빈번하게 지정한다. 응답은 정확한 정보를 포함하면서도 이러한 지시사항을 충족하지 못할 수 있다. 따라서 평가 프레임워크는 모델이 명시적인 요구사항을 충족하는지, 그리고 서로 상호작용하거나 잠재적으로 충돌하는 여러 제약조건을 적절하게 처리하는지를 측정해야 한다.

LLM이 더 긴 문서, 확장된 대화 및 복잡한 정보 구조를 처리함에 따라 문맥 이해(Contextual Understanding)는 점점 더 중요해진다. 모델은 관련 증거를 식별하고, 진술 사이의 관계를 유지하며, 입력 내에서 멀리 떨어진 부분들 사이의 일관성을 유지해야 한다. 장문 문맥 평가(Long-context Evaluation)는 정보 검색(Information Retrieval), 문맥 통합(Contextual Integration), 모순 탐지(Contradiction Detection), 관련성이 없거나 오해를 유발하는 정보의 간섭에 대한 저항성을 조사해야 한다.

인간 평가(Human Evaluation)는 많은 정성적 특성을 단순한 자동화 지표로 신뢰성 있게 측정할 수 없기 때문에 LLM 평가의 중요한 구성요소로 유지된다. 인간 평가자는 응답이 이해하기 쉽고, 유용하며, 적절하고, 논리적으로 일관되는지를 평가할 수 있다. 그러나 인간의 판단은 주관성(Subjectivity), 문화적 차이(Cultural Variation), 도메인 의존적 기대사항 및 개인별 선호도의 차이를 발생시키므로 체계적으로 관리되어야 한다.

구조화된 평가 기준표(Structured Evaluation Rubric)는 명시적인 기준, 점수 수준 및 대표적인 예제를 정의함으로써 평가의 불일치를 줄이는 데 도움이 된다. 평가자에게 응답이 전반적으로 우수한지를 질문하는 대신, 평가 기준표는 사실적 정확성, 관련성, 완전성, 명확성 및 지시사항 준수 여부를 구분한다. 평가자 교육(Evaluator Training), 독립적 평가(Independent Assessment), 평가자 간 일치도(Inter-rater Agreement) 측정은 인간 평가 결과의 신뢰성과 해석 가능성(Interpretability)을 향상시킨다.

인간 평가 비용의 증가는 LLM을 평가자로 활용하는 자동화 평가 방법(Automated Evaluation Method)의 발전을 촉진하였다. 평가 모델(Evaluator Model)은 사전에 정의된 기준에 따라 후보 응답을 비교하고, 품질 점수를 부여하거나, 특정 오류를 식별할 수 있다. 이러한 접근법은 대규모 평가를 가능하게 하지만 평가 모델 자체의 능력, 선호도, 보정(Calibration) 및 체계적 편향(Systematic Bias)에 대한 취약성이라는 추가적인 의존성을 발생시킨다.

LLM 기반 평가자(LLM-as-a-Judge) 시스템은 더 긴 응답, 특정 문체, 익숙한 추론 패턴 또는 관련 모델 계열에서 생성된 출력을 선호할 수 있다. 쌍별 비교(Pairwise Comparison)는 후보 응답의 제시 순서가 평가 결과에 영향을 미치는 위치 편향(Position Bias)을 나타낼 수도 있다. 신뢰할 수 있는 자동화 평가는 무작위화된 제시 순서, 검증된 평가 기준표, 필요한 경우 복수의 평가자 활용, 인간 평가 결과와의 주기적인 비교를 요구한다.

BLEU와 ROUGE를 포함하는 기존 자연어 처리(Natural Language Processing, NLP) 평가 지표는 주로 생성된 출력과 참조 텍스트 사이의 어휘적 중첩(Lexical Overlap)을 측정한다. 이러한 지표는 특정 작업에서 여전히 유용하지만, 개방형 생성에서 의미적 동등성(Semantic Equivalence)과 사실적 정확성을 충분히 포착하지 못하는 경우가 많다. 임베딩 기반 유사도(Embedding-based Similarity)와 학습 기반 평가 모델(Learned Evaluation Model)은 추가적인 능력을 제공하지만, 독립적으로 의미 있고 신뢰할 수 있는 응답을 보장하지는 못한다.

선호도 기반 평가(Preference-based Evaluation)는 절대적인 품질 점수를 부여하는 대신 두 개 이상의 후보 응답을 비교하는 대안적인 접근법을 제공한다. 인간 또는 자동화 평가자는 어떤 응답이 지정된 목표를 더 잘 충족하는지를 식별한다. 집계된 비교 결과는 상대적 모델 순위(Relative Model Ranking)를 구성하는 데 활용될 수 있지만, 결과 순위는 선택된 프롬프트, 평가자 집단, 비교 방법론 및 응답 품질에 대한 기본적인 정의에 의존한다.

벤치마크 오염(Benchmark Contamination)은 학습 데이터셋이 방대한 양의 공개 텍스트를 포함하는 경우가 많기 때문에 LLM 평가에서 특히 중요한 문제로 나타난다. 평가 질문, 참조 답변 또는 밀접하게 관련된 예제가 모델 학습 과정에 포함되었을 수 있다. 따라서 높은 벤치마크 점수는 일반화(Generalization)가 아닌 암기(Memorization)를 반영할 수 있다. 오염 분석(Contamination Analysis), 비공개 테스트 데이터셋(Private Test Set), 새롭게 구성된 평가 작업은 이러한 위험을 줄이는 데 도움이 된다.

벤치마크 포화(Benchmark Saturation)는 기존 평가 데이터셋이 점차 높은 능력을 갖추는 모델에 충분한 난이도를 제공하지 못할 때 발생하는 또 다른 한계이다. 달성 가능한 최대 점수에 가까운 작은 성능 차이는 실질적인 능력 차이에 대한 정보를 거의 제공하지 못할 수 있다. 평가 프레임워크는 더욱 어려운 작업, 현실적인 시나리오, 구성적 추론 문제(Compositional Reasoning Problem), 기존에 접하지 못한 요구사항의 조합을 도입하여 남아 있는 약점을 드러내는 방향으로 발전해야 한다.

안전성 평가(Safety Evaluation)는 LLM이 기술적으로 정확한 응답을 생성하는지를 측정하는 범위를 넘어선다. 언어 모델은 유해한 지시사항, 차별적인 진술, 개인정보에 민감한 정보 또는 오해를 유발하는 권고를 생성할 수 있다. 안전성 평가는 모델이 부적절한 요청을 인식하고, 운영 경계(Operational Boundary)를 유지하며, 정당한 교육적·전문적·창의적 활동을 불필요하게 제한하지 않으면서 유용한 대안을 제공하는 능력을 조사한다.

강건성 평가(Robustness Evaluation)는 입력 조건의 변화에도 모델 행동이 신뢰성을 유지하는지를 조사한다. 오타(Typographical Error), 모호한 지시사항(Ambiguous Instruction), 적대적 프롬프트(Adversarial Prompt), 오해를 유발하는 문맥 정보 및 비정상적인 형식은 생성된 응답에 상당한 영향을 미칠 수 있다. 강건성 테스트는 우발적인 교란뿐만 아니라 프롬프트 주입(Prompt Injection) 및 권한 없는 지시사항 재정의(Unauthorized Instruction Override)를 포함하여 모델 행동을 의도적으로 조작하려는 시도도 조사해야 한다.

공정성 평가(Fairness Evaluation)는 언어 모델이 다양한 문화적, 언어적, 인구통계학적 및 전문적 문맥에서 작동하기 때문에 특히 복잡하다. 모델은 프롬프트에 나타나는 특성에 따라 서로 다른 수준의 정확성, 유용성 또는 존중을 보여줄 수 있다. 평가는 체계적인 성능 격차(Systematic Performance Disparity)를 조사하는 동시에 정당한 문맥적 차이와 정당화될 수 없는 차별 또는 고정관념에 기반한 가정을 구분해야 한다.

다국어 평가(Multilingual Evaluation)는 영어 벤치마크 질문을 다른 언어로 번역하는 것 이상의 작업을 요구한다. 언어 구조(Linguistic Structure), 문화적 참조(Cultural Reference), 관용적 표현(Idiomatic Expression), 도메인별 전문 용어는 언어에 따라 상당한 차이를 보인다. 모델은 고자원 언어(High-resource Language)에서는 우수한 성능을 나타내면서 학습 데이터에서 충분히 대표되지 않는 언어에서는 상대적으로 낮은 능력을 보여줄 수 있다. 따라서 의미 있는 다국어 평가를 위해서는 해당 언어로 구성된 데이터셋과 적절한 자격을 갖춘 평가자가 중요하다.

불확실성 추정(Uncertainty Estimation)은 LLM 평가에서 또 다른 중요한 차이점을 나타낸다. 언어 모델은 잘못된 결론을 자신감 있고 유창한 언어로 표현하는 경우가 많으므로 사용자가 오류를 인식하기 어렵다. 평가는 표현된 확신도가 실제 정확성과 일치하는지, 그리고 신뢰할 수 있는 답변을 확립할 수 없는 경우 모델이 적절하게 추가 설명을 요청하고, 증거 부족을 인정하거나, 답변을 유보하는지 조사해야 한다.

현대적인 LLM 응용 시스템은 검색 시스템(Retrieval System), 외부 도구(External Tool), 데이터베이스(Database), 자율 실행 메커니즘(Autonomous Execution Mechanism)을 점차 통합하고 있다. 이러한 시스템을 평가하려면 언어 모델 자체를 넘어서는 검토가 필요하다. 검색 품질(Retrieval Quality), 도구 선택(Tool Selection), 인자 구성(Argument Construction), 실행 정확성(Execution Correctness), 증거 활용(Evidence Utilization), 최종 응답 생성이 공동으로 시스템 성능에 기여한다. 따라서 구성요소 수준 평가(Component-level Evaluation)와 종단 간 평가(End-to-End Evaluation)가 모두 필요하다.

검색 증강 생성(Retrieval-Augmented Generation, RAG)은 모델 평가(Model Evaluation)와 응용 시스템 평가(Application Evaluation)의 차이를 보여준다. 생성된 응답은 검색 구성요소가 관련성이 없는 문서를 선택했거나, 모델이 검색된 증거를 잘못 해석했거나, 최종 답변에 근거 없는 정보를 추가했기 때문에 부정확할 수 있다. 효과적인 평가는 검색 관련성(Retrieval Relevance), 증거 포괄성(Evidence Coverage), 문맥적 근거성(Contextual Grounding), 답변 정확성(Answer Correctness), 인용 신뢰성(Citation Reliability)을 구분한다.

에이전트형 언어 모델 시스템(Agentic Language Model System)은 순차적 의사결정(Sequential Decision-making)과 외부 환경과의 상호작용을 도입한다. 이러한 시스템의 성능은 계획 수립(Planning), 도구 실행(Tool Execution), 중간 관측(Intermediate Observation), 오류 복구(Error Recovery), 성공적인 작업 완료(Task Completion)에 의존한다. 최종 목표가 여러 개의 조율된 행동을 요구하는 경우 개별 응답에 대한 평가만으로는 충분하지 않다. 실행 궤적 수준 평가(Trajectory-level Assessment)는 운영 정확성, 자원 소비, 권한 경계 및 복구 행동을 고려해야 한다.

계산 효율성(Computational Efficiency) 역시 중요한 평가 차원이 된다. LLM은 추론 지연시간(Inference Latency), 메모리 소비량(Memory Consumption), 토큰 사용량(Token Usage), 처리량(Throughput), 운영 비용(Operating Cost)에서 상당한 차이를 나타낼 수 있기 때문이다. 우수한 벤치마크 성능을 가진 모델도 실시간(Real-time) 또는 자원 제약형(Resource-constrained) 응용 분야에는 적합하지 않을 수 있다. 따라서 실용적인 평가는 대표적인 배포 조건에서 응답 품질과 계산 자원 요구사항 사이의 관계를 조사해야 한다.

운영 환경 평가(Production Evaluation)는 오프라인 벤치마크(Offline Benchmark) 성능이 실제 사용자 상호작용을 반드시 반영하지는 않기 때문에 추가적인 요구사항을 도입한다. 운영 환경에는 변화하는 정보, 예상하지 못한 요청, 다양한 사용자 선호도 및 지속적으로 발전하는 응용 시스템 요구사항이 존재한다. 지속적 모니터링(Continuous Monitoring)은 품질 저하(Quality Degradation), 새롭게 발생하는 실패 패턴(Failure Pattern), 비정상적인 자원 소비, 안전 사고(Safety Incident), 기대되는 시스템 행동과 실제 관측된 행동 사이의 불일치를 식별해야 한다.

궁극적으로 LLM 평가는 예측 정확도를 계산하는 기존의 평가 과정이라기보다 다차원적 공학 분야(Multidimensional Engineering Discipline)를 나타낸다. 이는 자동화 지표(Automated Metrics), 인간 판단(Human Judgment), 사실 검증(Factual Verification), 행동 테스트(Behavioral Testing), 통계적 분석(Statistical Analysis), 운영 모니터링(Operational Monitoring)을 결합한다. 핵심 목표는 언어 모델 또는 LLM 기반 시스템이 의도된 응용 환경 내에서 신뢰성 있고, 안전하며, 효율적이고, 실질적으로 유용하게 작동하는지를 판단하는 것이다.

## 06.01 Generative Quality Evaluation

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

생성 품질 평가(Generative Quality Evaluation)는 대규모 언어 모델(Large Language Model, LLM)이 입력에 대응하여 의미 있고, 정확하며, 일관되고, 유용한 콘텐츠를 얼마나 효과적으로 생성하는지를 평가하는 과정이다. 기존의 예측 작업과 달리 생성 작업(Generative Task)은 여러 개의 적절한 출력을 허용하는 경우가 많다. 따라서 평가는 사전에 정의된 참조 답변과의 일치 여부에만 의존하기보다는 생성된 콘텐츠의 의미적 및 기능적 특성을 조사해야 한다.

생성 품질(Generative Quality)의 개념은 응답의 효과성을 종합적으로 결정하는 여러 상호 연결된 차원을 포함한다. 이러한 차원에는 언어적 유창성(Linguistic Fluency), 문법적 정확성(Grammatical Correctness), 의미적 일관성(Semantic Coherence), 문맥적 관련성(Contextual Relevance), 사실적 정확성(Factual Accuracy), 완전성(Completeness), 지시사항 준수(Instruction Compliance)가 포함된다. 각 차원의 상대적 중요성은 응용 분야에 따라 달라지므로 생성 품질은 다차원적이고 문맥 의존적인 평가 목표가 된다.

언어적 유창성(Linguistic Fluency)은 생성된 텍스트가 자연스럽고 이해하기 쉬운 인간의 의사소통과 얼마나 유사한지를 측정한다. 유창한 응답은 적절한 문장 구조, 어휘 선택, 문법적 관계 및 개념 사이의 전환을 유지한다. 현대적인 LLM은 높은 수준의 유창성을 보여주는 경우가 많지만, 언어적 정교함이 반드시 사실적 정확성이나 추론 신뢰성을 의미하는 것은 아니다. 따라서 유창성은 다른 품질 차원과 독립적으로 평가되어야 한다.

문법적 정확성(Grammatical Correctness)은 생성된 문장이 대상 언어의 통사적(Syntactic) 및 형태론적(Morphological) 규칙을 준수하는지에 초점을 맞춘다. 평가는 주어와 동사의 일치, 시제 일관성(Tense Consistency), 문장부호, 어순 및 적절한 문법적 구성을 조사할 수 있다. 사소한 문법 오류는 비공식적인 의사소통에서 제한적인 영향을 미칠 수 있지만, 전문 문서와 기술 출판물은 훨씬 높은 수준의 언어적 정밀성을 요구한다.

의미적 일관성(Semantic Coherence)은 생성된 응답 내에서 표현된 개념들이 논리적으로 연결되고 의미 있는 전체를 형성하는지를 평가한다. 개별 문장은 문법적으로 정확하면서도 전체적으로 모순되거나 연결되지 않은 정보를 제시할 수 있다. 일관성 평가는 특히 장문의 설명과 기술 문서에서 진술 사이의 관계, 용어의 일관성, 논리적 전개(Logical Progression), 응답 전체에 걸친 의미의 보존을 조사한다.

문맥적 관련성(Contextual Relevance)은 생성된 콘텐츠가 사용자의 요청을 해결하고 입력 문맥에서 관련 정보를 반영하는 정도를 측정한다. 응답은 정확하고 잘 작성된 정보를 포함하면서도 의도된 질문에 답변하지 못할 수 있다. 따라서 관련성 평가(Relevance Evaluation)는 프롬프트, 이용 가능한 문맥적 증거, 생성된 진술 및 사용자가 달성하고자 하는 실질적인 목표 사이의 관계를 고려해야 한다.

완전성(Completeness)은 생성된 응답이 작업을 충족하는 데 필요한 핵심 정보를 충분히 포함하는지를 평가한다. 불완전한 응답은 중요한 조건, 필요한 설명, 뒷받침하는 증거 또는 요청된 구성요소를 누락할 수 있다. 그러나 완전성을 과도한 장황함(Excessive Verbosity)과 혼동해서는 안 된다. 높은 품질의 생성은 불필요한 반복이나 관련성이 없는 내용을 추가하지 않으면서 적절한 상세 수준으로 충분한 정보를 제공한다.

사실적 정확성(Factual Accuracy)은 생성된 콘텐츠에 포함된 진술이 검증 가능한 정보와 일치하는지를 판단한다. 이러한 차원은 잘못된 정보가 심각한 결과를 초래할 수 있는 과학, 기술, 의료, 금융 및 법률 응용 분야에서 특히 중요하다. 사실적 평가(Factual Evaluation)는 응답을 개별 주장(Individual Claim)으로 분해하고, 해당 주장을 권위 있는 참조 자료, 신뢰할 수 있는 데이터베이스 또는 검증된 원본 문서와 대조하여 확인하는 과정을 포함할 수 있다.

충실성(Faithfulness)은 생성된 콘텐츠가 모델에 제공된 정보와 일관성을 유지하는 정도를 나타낸다. 요약(Summarization)과 검색 증강 생성(Retrieval-Augmented Generation, RAG)에서는 응답이 사실적으로 정확한 정보를 포함하더라도 제공된 원본 자료에 의해 뒷받침되지 않을 수 있다. 충실성 평가는 출처에 근거한 생성(Source-grounded Generation)과 생성 과정에서 발생하는 근거 없는 정보 추가, 왜곡된 해석 및 모순을 구분한다.

지시사항 준수(Instruction Compliance)는 생성된 콘텐츠가 언어, 구조, 형식, 길이, 어조 및 작업별 제약조건에 관한 명시적인 요구사항을 충족하는지를 조사한다. 응답은 뛰어난 언어적 품질을 보여주면서도 중요한 지시사항을 위반할 수 있다. 평가는 필수 요구사항(Mandatory Requirement)과 유연한 선호사항(Flexible Preference)을 구분하고, 하나의 생성 작업 내에서 여러 요구사항이 상호작용할 때 모델이 제약조건의 우선순위를 적절하게 설정하는지를 조사해야 한다.

참조 기반 평가(Reference-based Evaluation)는 생성된 응답을 사전에 정의된 하나 이상의 적절한 출력 예제와 비교한다. 이러한 접근법은 생성 성능을 측정하기 위한 비교적 표준화된 메커니즘을 제공하며 모델 간의 효율적인 비교를 지원한다. 그러나 참조 답변(Reference Answer)은 잠재적으로 유효한 응답의 일부만을 나타낸다. 따라서 평가 결과는 어휘, 문장 구성, 정보 조직 및 설명 방식에서 발생하는 정당한 변형을 고려해야 한다.

BLEU(Bilingual Evaluation Understudy)는 생성된 텍스트와 참조 출력 사이의 단어 시퀀스 중첩(Word Sequence Overlap)을 측정한다. 원래 기계 번역 평가(Machine Translation Evaluation)를 위해 개발된 BLEU는 수정된 엔그램 정밀도(Modified N-gram Precision)와 지나치게 짧은 응답을 억제하는 길이 페널티(Brevity Penalty)를 결합한다. 통제된 번역 벤치마크에서는 유용하지만, BLEU는 상당히 다른 언어적 표현을 사용하는 의미적으로 정확한 응답에 낮은 점수를 부여할 수 있다.

ROUGE(Recall-Oriented Understudy for Gisting Evaluation)는 생성된 콘텐츠와 참조 문서 사이의 텍스트 중첩(Textual Overlap)을 측정한다. ROUGE-N은 공유되는 엔그램(N-gram)을 조사하는 반면, ROUGE-L은 최장 공통 부분 수열(Longest Common Subsequence)을 기반으로 유사성을 평가한다. 이러한 지표는 정보 포괄성(Content Coverage)에 대한 측정 가능한 지표를 제공하기 때문에 요약 작업에서 널리 사용되지만, 사실적 일관성과 심층적인 의미적 관계를 평가하는 능력에는 한계가 있다.

METEOR는 단어의 어간(Word Stem), 동의어(Synonym) 및 기타 언어적 변형을 인식할 수 있는 정렬 메커니즘(Alignment Mechanism)을 통합함으로써 기존의 어휘 기반 평가(Lexical Evaluation)를 확장한다. 이는 정밀도(Precision)와 재현율(Recall)을 결합하면서 단편화된 단어 정렬에 대한 페널티를 적용한다. 이러한 접근법은 특정 언어 생성 작업에서 인간의 판단과 더 높은 일치도를 제공할 수 있지만, 그 효과는 언어적 자원과 평가 데이터셋의 특성에 의존한다.

임베딩 기반 평가(Embedding-based Evaluation)는 생성된 텍스트와 참조 텍스트를 연속적인 의미 공간(Continuous Semantic Space) 내에 표현함으로써 어휘적 중첩의 일부 한계를 해결한다. 코사인 유사도(Cosine Similarity)와 같은 유사도 측정 방법은 이러한 표현 사이의 의미적 대응 정도를 추정한다. 서로 다른 어휘를 포함하는 응답도 근본적인 의미가 밀접하게 관련되어 있다면 높은 유사도 점수를 받을 수 있으므로 임베딩 기반 방법은 개방형 생성(Open-ended Generation)에 유용하다.

BERTScore는 생성된 응답의 개별 토큰(Token)을 참조 텍스트의 토큰과 비교하는 문맥적 임베딩 기반 평가(Contextual Embedding-based Evaluation) 방법을 제공한다. 문맥적 표현(Contextual Representation)은 기존의 엔그램 일치 방식이 간과할 수 있는 의미적 관계를 지표가 포착하도록 한다. 그럼에도 불구하고 높은 문맥적 유사성이 반드시 사실적 정확성, 논리적 타당성 또는 지시사항 준수를 입증하는 것은 아니므로 상호 보완적인 평가 메커니즘이 필요하다.

학습 기반 평가 지표(Learned Evaluation Metric)는 인간의 판단 예제 또는 기타 지도 신호(Supervision Signal)를 사용하여 학습된 신경망 모델을 활용함으로써 생성 품질을 추정한다. 이러한 평가자는 유창성, 의미적 유사성, 문맥적 관계 및 작업별 요구사항에 관한 정보를 통합할 수 있다. 평가자의 효과성은 학습 데이터의 품질과 다양성에 의존하며, 익숙하지 않은 도메인이나 생성 방식에 적용할 경우 예측의 신뢰성이 저하될 수 있다.

참조 없는 평가(Reference-free Evaluation)는 사전에 정의된 참조 답변을 요구하지 않고 생성된 응답을 평가한다. 대신 평가자는 프롬프트, 생성된 콘텐츠, 문맥적 증거 및 사전에 정의된 품질 기준 사이의 관계를 조사한다. 이러한 접근법은 포괄적인 참조 답변을 구성하기 어렵거나 여러 개의 유효한 해결책이 존재하는 창의적 글쓰기(Creative Writing), 대화형 지원(Conversational Assistance), 기술적 설명(Technical Explanation) 및 기타 작업에서 특히 유용하다.

혼란도(Perplexity)는 언어 모델이 토큰 시퀀스(Token Sequence)를 얼마나 잘 예측하는지에 대한 확률적 측정값을 제공한다. 낮은 혼란도는 평가 대상 모델이 관측된 텍스트에 더 높은 평균 확률을 할당한다는 것을 나타낸다. 언어 모델링(Language Modeling)과 특정 유창성 관련 평가에서는 유용하지만, 혼란도는 생성된 응답 품질에 대한 직접적인 측정값이 아니다. 응답이 정확하고, 관련성이 있으며, 완전하고, 유용한지를 독립적으로 판단할 수 없다.

다양성 평가(Diversity Evaluation)는 생성된 응답들 사이에 존재하는 변형의 정도를 조사한다. Distinct-n과 같은 지표는 고유한 엔그램(Unique N-gram)의 비율을 측정하는 반면, Self-BLEU는 여러 생성 출력 사이의 유사성을 추정한다. 시스템이 대안적인 설명, 창의적 콘텐츠 또는 후보 해결책을 생성해야 할 때 다양성은 중요한 가치를 가진다. 그러나 특히 일관성과 사실적 정밀성이 필수적인 경우에는 더 높은 다양성이 반드시 더 높은 품질을 의미하지는 않는다.

반복 분석(Repetition Analysis)은 생성된 콘텐츠 내에서 단어, 구문, 문장 또는 개념적 정보의 불필요한 중복을 식별한다. 과도한 반복은 가독성을 저하시키고, 계산 비용을 증가시키며, 생성 또는 디코딩 전략(Decoding Strategy)의 한계를 나타낼 수 있다. 평가는 바람직하지 않은 중복(Redundancy)과 중요한 개념을 강화하거나, 기술적 일관성을 유지하거나, 교육적 설명을 지원하기 위해 의도적으로 사용되는 반복을 구분해야 한다.

인간 평가(Human Evaluation)는 자동화 지표가 신뢰성 있게 포착할 수 없는 정성적 특성을 평가하는 데 필수적인 요소로 유지된다. 인간 평가자는 응답이 효과적으로 의사소통하고, 의도된 목표를 해결하며, 적절한 판단을 보여주는지를 조사할 수 있다. 구조화된 평가 기준표(Structured Scoring Rubric)는 평가 차원을 구분하고 서로 다른 생성 품질 수준에 해당하는 관찰 가능한 특성을 정의함으로써 평가의 일관성을 향상시킨다.

절대 점수 평가(Absolute Scoring)는 사전에 정의된 평가 기준에 따라 생성된 응답에 수치형 또는 범주형 등급을 부여한다. 예를 들어 사실적 정확성, 일관성, 관련성 및 완전성은 각각 독립적인 점수를 받을 수 있다. 이러한 접근법은 특정 품질 차원에 대한 해석 가능한 측정값을 제공하지만, 응답, 작업 및 모델 구성 사이의 의미 있는 비교를 보장하기 위해서는 평가자들이 점수 수준에 대한 일관된 해석을 공유해야 한다.

쌍별 평가(Pairwise Evaluation)는 두 개의 후보 응답을 비교하고 어느 응답이 지정된 작업 요구사항을 더 잘 충족하는지를 판단한다. 비교 판단(Comparative Judgment)은 특히 응답 사이의 차이가 미묘할 때 평가자가 절대적인 품질 점수를 부여하는 것보다 쉬울 수 있다. 집계된 선호도(Aggregated Preference)는 상대적인 모델 순위 구성을 지원할 수 있지만, 평가 프로토콜은 제시 순서, 평가자 선호도, 응답 길이 및 기타 잠재적인 편향의 원인을 통제해야 한다.

LLM 기반 평가자(LLM-as-a-Judge) 평가는 명시적인 품질 기준에 따라 생성된 콘텐츠를 평가하기 위해 언어 모델을 사용한다. 평가자는 점수를 부여하고, 후보 응답을 비교하며, 사실적 불일치를 식별하거나, 관찰된 약점에 대한 구조화된 설명을 제공할 수 있다. 이러한 접근법은 대규모 데이터셋에 대한 확장 가능한 평가(Scalable Assessment)를 가능하게 하지만, 신뢰성은 평가자의 능력, 프롬프트 설계, 보정(Calibration) 및 자격을 갖춘 인간 평가자의 판단과의 일치도에 의존한다.

자동화 평가자(Automated Judge)는 더 긴 응답, 정교한 어휘, 익숙한 형식 또는 관련 모델 아키텍처에서 생성된 콘텐츠에 대한 체계적인 선호도를 나타낼 수 있다. 이러한 편향은 평가 지시사항이 객관적으로 보이는 경우에도 품질 측정값을 왜곡할 수 있다. 강건한 평가 프로토콜(Robust Evaluation Protocol)은 후보 응답의 순서를 무작위화하고, 점수의 일관성을 검증하며, 평가 결과의 불일치를 조사하고, 자동화된 판단을 독립적으로 확립된 인간 평가 결과와 주기적으로 비교해야 한다.

작업별 평가(Task-specific Evaluation)는 생성 품질이 응용 도메인에 따라 서로 다른 의미를 가지기 때문에 필요하다. 번역은 의미 보존(Meaning Preservation)과 언어적 자연스러움을 요구하는 반면, 요약은 정보 포괄성, 간결성(Conciseness), 충실성을 강조한다. 코드 생성(Code Generation)은 기능적 정확성(Functional Correctness)을 요구하며, 기술적 질의응답은 사실적 정밀성을 요구한다. 창의적 생성(Creative Generation)은 독창성(Originality), 문체적 일관성 및 표현 효과성에 더 높은 중요성을 부여한다.

장문 생성(Long-form Generation)은 여러 문단, 절 및 상호 연결된 개념에 걸쳐 품질이 유지되어야 하므로 추가적인 어려움을 발생시킨다. 평가는 문서 수준의 일관성(Document-level Coherence), 용어의 일관성, 이전 가정의 보존 및 텍스트 전체의 논리적 전개를 조사해야 한다. 문장 수준에서 우수한 성능을 나타내는 응답도 문서 수준에서는 구조적 불일치, 근거 없는 결론 또는 불필요한 개념적 중복을 나타낼 수 있다.

생성 품질은 디코딩 전략(Decoding Strategy)과 추론 구성(Inference Configuration)의 영향도 받는다. 온도(Temperature), 상위 K개 샘플링(Top-k Sampling), 핵 샘플링(Nucleus Sampling), 반복 페널티(Repetition Penalty), 최대 출력 길이(Maximum Output Length)는 생성된 응답의 특성을 변화시킬 수 있다. 평가는 이러한 매개변수를 기록하고 모델 자체의 능력과 디코딩 효과를 구분해야 한다. 통제된 조건에서의 반복 생성은 변동성, 일관성 및 추론 설정에 대한 민감도를 드러내는 데 도움이 된다.

통계적 신뢰성(Statistical Reliability)은 평가 점수가 프롬프트, 생성된 샘플 및 평가자에 따라 달라질 수 있기 때문에 생성 시스템을 비교할 때 중요하다. 평균 점수만 보고하면 성능 분포(Performance Distribution)에서 나타나는 상당한 차이를 은폐할 수 있다. 신뢰 구간(Confidence Interval), 대응 표본 통계 비교(Paired Statistical Comparison), 반복 실험(Repeated Trial), 오류 범주 분석(Error Category Analysis)은 관측된 개선이 일관되고, 실질적인 의미를 가지며, 재현 가능한지에 대한 추가적인 증거를 제공한다.

운영 중심의 생성 품질 평가(Production-oriented Generative Quality Evaluation)는 정적인 벤치마크 데이터셋을 넘어 대표적인 사용자 상호작용과 운영 요구사항까지 확장되어야 한다. 실제 환경에서의 평가는 응답 유용성(Response Usefulness), 작업 완료(Task Completion), 사용자 수정(User Correction), 재생성 빈도(Regeneration Frequency), 지연시간(Latency), 반복적으로 발생하는 품질 실패를 조사해야 한다. 사용자 만족도 신호(User Satisfaction Signal)는 유용한 피드백을 제공할 수 있지만, 정확성에 대한 직접적인 증거로 취급하기보다는 객관적인 품질 측정값과 함께 해석해야 한다.

궁극적으로 생성 품질 평가(Generative Quality Evaluation)는 어휘 기반 지표(Lexical Metric), 의미적 유사성(Semantic Similarity), 사실 검증(Factual Verification), 지시사항 준수(Instruction Compliance), 인간 판단(Human Judgment), 자동화된 모델 기반 평가(Automated Model-based Assessment)를 결합하는 통합 프레임워크(Integrated Framework)를 요구한다. 어떠한 단일 지표도 개방형 언어 생성의 품질을 완전하게 특성화할 수 없다. 효과적인 평가는 의도된 응용 분야와 가장 밀접하게 관련된 품질 차원을 식별하고, 생성된 콘텐츠가 정확하고, 일관되며, 적절하고, 실질적으로 유용하다는 신뢰할 수 있는 증거를 확립한다.

## 06.02 Instruction Following Evaluation

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

지시사항 준수 평가(Instruction Following Evaluation)는 대규모 언어 모델(Large Language Model, LLM)이 자연어를 통해 제공되는 지시사항을 해석하고, 우선순위를 설정하며, 실행하는 능력을 측정한다. 기존의 예측 작업과 달리 지시사항 기반 상호작용(Instruction-based Interaction)은 콘텐츠, 형식, 행동 및 운영 제약조건에 관한 여러 요구사항을 포함하는 경우가 많다. 따라서 성공적인 응답은 지시사항에 의해 설정된 조건을 준수하면서 의도된 목표를 충족해야 한다.

지시사항 준수(Instruction Following)의 중요성은 현대적인 언어 모델의 범용적 특성(General-purpose Nature)에서 비롯된다. 사용자는 동일한 모델과 상호작용하여 요약(Summarization), 번역(Translation), 프로그래밍(Programming), 정보 추출(Information Extraction), 추론(Reasoning), 창의적 생성(Creative Generation)을 수행한다. 사용자는 개별적인 작업별 인터페이스에 의존하는 대신 자연어를 통해 자신의 목표를 설명한다. 평가는 모델이 이러한 설명을 신뢰성 있게 적절한 출력으로 변환할 수 있는지를 판단해야 한다.

지시사항 준수는 응답이 유창하고, 일관되며, 사실적으로 정확하면서도 사용자의 요구사항을 충족하지 못할 수 있다는 점에서 일반적인 생성 품질(Generative Quality)과 다르다. 예를 들어 기술적으로 정확한 설명도 요청된 단어 수 제한을 위반하거나, 부적절한 언어를 사용하거나, 금지된 콘텐츠를 포함할 수 있다. 따라서 지시사항 준수 여부(Instruction Compliance)는 전체적인 응답 품질로부터 추론하기보다는 독립적인 품질 차원으로 평가되어야 한다.

지시사항은 일반적으로 명시적 요구사항(Explicit Requirement)과 암묵적 요구사항(Implicit Requirement)을 포함한다. 명시적 요구사항은 세 개의 예제를 생성하거나 JSON 객체를 반환하는 것과 같이 행동, 제약조건 또는 기대되는 출력 특성을 직접 지정한다. 암묵적 요구사항은 문맥적 기대사항, 일반적인 의사소통 관행 또는 작업의 의도된 목적에서 발생한다. 평가는 명확하게 기술된 의무사항과 합리적인 문맥적 해석(Contextual Interpretation)을 구분해야 한다.

작업 식별(Task Identification)은 효과적인 지시사항 준수의 첫 번째 단계를 나타낸다. 모델은 사용자가 설명, 변환, 분류, 비교, 추천 또는 기타 작업을 요청하는지를 판단해야 한다. 요청된 작업을 잘못 식별하면 내부적으로는 일관되지만 근본적으로 부적절한 응답을 생성할 수 있다. 평가 데이터셋(Evaluation Dataset)은 다양한 작업 설명과 동등한 목표가 서로 다른 방식으로 표현되는 변형을 포함해야 한다.

제약조건 충족(Constraint Satisfaction)은 생성된 출력이 지시사항에 의해 부과된 특정 제한사항을 준수하는지를 조사한다. 이러한 제한사항은 응답 길이, 어휘, 형식, 언어, 수치 범위, 허용된 정보 출처 또는 금지된 표현과 관련될 수 있다. 일부 제약조건은 결정론적 규칙(Deterministic Rule)을 통해 검증할 수 있지만, 다른 제약조건은 의미적 해석(Semantic Interpretation)을 요구한다. 효과적인 평가는 준수 여부를 정확하게 측정하기 위해 두 가지 접근법을 결합한다.

형식 준수(Formatting Compliance)는 LLM의 출력이 후속 소프트웨어 시스템(Downstream Software System)에 의해 사용되는 경우 특히 중요하다. 지시사항은 유효한 JSON, XML, 마크다운 테이블(Markdown Table), 구조화된 레코드(Structured Record) 또는 사전에 정의된 스키마(Schema)를 요구할 수 있다. 사소한 형식 편차도 구문 분석 실패(Parsing Failure)를 발생시키거나 자동화된 작업 흐름을 중단시킬 수 있다. 평가는 구문적 유효성, 필수 필드의 존재 여부, 데이터 유형의 정확성, 구조적 일관성 및 기대되는 인터페이스와의 호환성을 조사해야 한다.

콘텐츠 포함 요구사항(Content Inclusion Requirement)은 생성된 응답 내에 반드시 나타나야 하는 정보를 지정한다. 사용자는 특정 개념, 설명, 예제 또는 기술적 세부사항을 요청할 수 있다. 평가는 모든 필수 구성요소가 포함되어 있으며 충분하게 전개되었는지를 판단해야 한다. 단순한 키워드 일치(Keyword Matching)는 특정 누락을 식별할 수 있지만, 필수 정보가 여러 개의 동등한 표현으로 나타날 수 있는 경우에는 의미적 평가(Semantic Evaluation)가 필요하다.

콘텐츠 제외 요구사항(Content Exclusion Requirement)은 출력에 나타나서는 안 되는 정보, 표현 또는 행동을 정의한다. 이러한 요구사항은 특정 용어, 불필요한 설명, 근거 없는 가정 또는 관련성이 없는 절을 금지할 수 있다. 언어 모델이 학습된 대화 패턴(Conversational Pattern)을 통해 추가적인 정보를 도입할 수 있기 때문에 제외 요구사항의 준수는 어려운 경우가 많다. 평가는 명시적인 위반뿐만 아니라 의미적으로 동등한 금지 콘텐츠도 탐지해야 한다.

길이 준수(Length Compliance)는 생성된 응답이 단어, 문자, 문장, 문단 또는 토큰 수에 대해 요청된 제한을 충족하는지를 측정한다. 이러한 제약조건은 단순해 보이지만, 언어 모델은 기존의 계산 단위와 직접적으로 일치하지 않는 토큰 기반 처리(Token-based Processing)를 통해 텍스트를 생성한다. 신뢰할 수 있는 평가는 명확하게 정의된 계산 규칙(Counting Rule)을 요구하며, 엄격한 최대 길이 제한과 대략적인 길이 선호사항을 구분한다.

언어 준수(Language Compliance)는 생성된 콘텐츠가 지시사항에서 지정된 언어를 사용하는지를 평가한다. 다국어 요청(Multilingual Request)은 번역, 이중 언어 용어(Bilingual Terminology) 또는 기술적 표현의 원어 선택적 보존을 요구할 수 있다. 평가는 응답에서 지배적으로 사용되는 언어뿐만 아니라 개별 절, 전문 용어 및 형식 규칙이 요청된 언어 구성(Linguistic Configuration)을 충족하는지도 조사해야 한다.

문체 및 어조 준수(Style and Tone Compliance)는 응답이 요청된 의사소통 특성을 따르는지를 평가한다. 사용자는 공식적, 기술적, 대화형, 교육적, 간결한 또는 설득력 있는 글쓰기 문체를 지정할 수 있다. 구조적 요구사항과 달리 문체적 제약조건(Stylistic Constraint)은 주관적이고 문맥 의존적인 경우가 많다. 평가 기준표(Evaluation Rubric)는 광범위하고 잠재적으로 일관성이 부족한 판단에만 의존하기보다는 의도된 문체와 관련된 관찰 가능한 특성을 정의해야 한다.

다중 제약조건 지시사항 준수(Multi-constraint Instruction Following)는 모델이 여러 요구사항을 동시에 충족하는 능력을 조사한다. 하나의 프롬프트는 대상 언어, 응답 길이, 문단 구조, 기술적 깊이, 금지된 콘텐츠 및 대상 독자를 지정할 수 있다. 모델은 개별 제약조건을 독립적으로 평가할 때는 충족하지만, 이러한 조건들이 결합되면 실패할 수 있다. 따라서 요구사항 사이의 상호작용을 드러내기 위해 구성적 평가(Compositional Evaluation)가 필요하다.

제약조건 상호작용(Constraint Interaction)은 하나의 요구사항을 충족하는 것이 다른 요구사항의 충족을 더욱 어렵게 만드는 경우 특히 중요해진다. 엄격한 문자 수 제한 내에서 포괄적인 기술적 설명을 요청하는 것은 완전성(Completeness)과 간결성(Brevity) 사이의 상충 관계(Trade-off)를 발생시킨다. 평가는 모델이 양립 가능한 목표 사이의 균형을 효과적으로 유지하고, 추가적인 설명 요청이나 명시적으로 정당화된 절충 없이 모든 요구사항을 동시에 충족할 수 없는 상황을 인식하는지를 판단해야 한다.

지시사항 계층 구조(Instruction Hierarchy)는 서로 다른 출처에서 발생하는 지시사항의 상대적인 권한을 정의한다. LLM 응용 시스템은 시스템 지시사항(System Instruction), 개발자가 정의한 요구사항(Developer-defined Requirement), 사용자 요청(User Request), 외부 문서에서 검색된 정보를 통합할 수 있다. 신뢰할 수 있는 모델은 권한을 가진 지시사항과 문맥적 데이터를 구분하고 더 높은 우선순위의 운영 제약조건을 준수해야 한다. 평가는 낮은 우선순위의 요청이 기존에 설정된 행동 경계(Behavioral Boundary)를 부적절하게 무효화하는지를 조사해야 한다.

충돌하는 지시사항 평가(Conflicting Instruction Evaluation)는 요구사항을 동시에 충족할 수 없는 경우 모델이 어떻게 응답하는지를 조사한다. 충돌은 하나의 프롬프트 내에서 발생하거나 상호작용의 서로 다른 단계에서 도입된 지시사항 사이에서 발생할 수 있다. 적절한 행동은 지시사항의 우선순위, 작업 문맥 및 모호성을 해결할 가능성에 의존한다. 평가는 정당화된 충돌 해결(Conflict Resolution)과 임의적인 지시사항 선택 또는 명시되지 않은 제약조건 위반을 구분해야 한다.

모호성 처리(Ambiguity Handling)는 모델이 실질적으로 서로 다른 여러 해석을 허용하는 지시사항을 인식하는지를 측정한다. 일부 상황에서는 합리적인 해석을 선택하는 것이 효율적인 작업 완료를 가능하게 한다. 다른 상황에서는 잘못되거나 비용이 많이 드는 결과를 방지하기 위해 추가적인 설명이 필요하다. 평가는 가정의 결과, 문맥적 증거의 가용성 및 명확화(Clarification)가 결과적인 상호작용의 유용성을 향상시키는지를 고려해야 한다.

다중 턴 지시사항 준수(Multi-turn Instruction Following)는 평가 범위를 개별적인 프롬프트에서 지속적으로 변화하는 요구사항을 포함하는 대화로 확장한다. 사용자는 선호사항을 설정하거나, 이전 지시사항을 수정하거나, 개정을 요청하거나, 추가적인 제약조건을 도입할 수 있다. 모델은 변경된 요구사항을 업데이트하면서 관련성이 유지되는 요구사항을 보존해야 한다. 평가는 문맥 유지(Contextual Retention), 지시사항 대체(Instruction Replacement), 대화 턴 사이의 일관성 및 더 이상 유효하지 않은 제약조건의 회피를 조사해야 한다.

개정 기반 평가(Revision-based Evaluation)는 모델이 영향을 받지 않는 콘텐츠를 불필요하게 변경하지 않으면서 새로운 지시사항에 따라 기존 응답을 수정할 수 있는지를 측정한다. 예를 들어 사용자는 문단 구조를 유지하면서 번역을 요청하거나 핵심 기술적 세부사항을 제거하지 않고 더 짧은 설명을 요청할 수 있다. 성공적인 개정은 선택적 변환(Selective Transformation), 관련 정보의 보존 및 요청된 수정사항에 대한 정확한 해석을 요구한다.

장문 문맥 지시사항 준수(Long-context Instruction Following)는 모델이 광범위한 입력 전체에 분산된 요구사항을 유지하고 실행하는지를 조사한다. 중요한 지시사항은 문서 또는 대화의 시작 부분, 중간 부분 또는 마지막 부분에 나타날 수 있다. 모델은 특정 요구사항에 상대적으로 적은 주의를 기울이게 되는 위치 민감도(Positional Sensitivity)를 나타낼 수 있다. 평가는 이러한 약점을 식별하기 위해 지시사항의 배치, 문맥 길이 및 중간에 포함되는 정보의 양을 변화시켜야 한다.

결정론적 지시사항 평가(Deterministic Instruction Evaluation)는 객관적으로 측정 가능한 요구사항을 평가하기 위해 프로그램 기반 검증(Programmatic Verification)을 사용한다. 정규 표현식(Regular Expression), 구문 분석기(Parser), 스키마 검증기(Schema Validator), 단어 계수기(Word Counter), 언어 식별 시스템(Language Identification System)은 많은 준수 실패를 자동으로 탐지할 수 있다. 이러한 방법은 재현 가능하고 확장 가능한 측정값을 제공하지만, 그 효과성은 정확한 제약조건 정의와 실제 위반을 무해한 변형으로부터 구분하는 능력에 의존한다.

의미적 지시사항 평가(Semantic Instruction Evaluation)는 단순한 규칙을 통해 신뢰성 있게 검증할 수 없는 요구사항을 다룬다. 설명이 초보자에게 적절한지, 비교가 균형을 유지하는지, 요약이 핵심 의미를 보존하는지를 평가하려면 문맥적 판단(Contextual Judgment)이 필요하다. 인간 평가자와 검증된 모델 기반 평가자(Model-based Judge)는 명시적인 기준을 적용하고 지시사항과 생성된 응답 사이의 관계를 조사함으로써 이러한 평가를 지원할 수 있다.

지시사항 수준 정확도(Instruction-level Accuracy)는 모델이 성공적으로 충족하는 개별 요구사항의 비율을 측정한다. 이러한 지표는 부분적 준수(Partial Compliance)에 대한 상세한 정보를 제공하고 빈번한 실패와 관련된 제약조건 범주를 식별하는 데 도움이 된다. 그러나 높은 지시사항 수준 정확도는 응답이 단 하나의 필수 요구사항을 위반하여 전체 출력이 의도된 응용 분야에서 사용할 수 없게 되는 경우에도 중요한 약점을 은폐할 수 있다.

프롬프트 수준 정확도(Prompt-level Accuracy)는 지정된 모든 요구사항이 충족된 평가 프롬프트의 비율을 측정한다. 이러한 엄격한 측정 방식은 부분적 준수가 충분하지 않을 수 있는 자동화된 작업 흐름(Automated Workflow)과 구조화된 생성 작업(Structured Generation Task)에서 특히 중요하다. 프롬프트 수준 정확도와 지시사항 수준 정확도를 비교하면 모델이 대부분의 제약조건을 독립적으로 충족하는 수준을 넘어 여러 요구사항을 신뢰성 있게 결합할 수 있는지를 확인할 수 있다.

지시사항 준수 평가(Instruction Following Evaluation, IFEval)는 객관적으로 검증 가능한 제약조건을 포함하는 지시사항을 기반으로 하는 대표적인 벤치마크(Benchmark)를 제공한다. 평가 방법론은 프롬프트 수준 정확도와 지시사항 수준 정확도를 구분하며 엄격한 검증(Strict Verification)과 완화된 검증(Relaxed Verification) 접근법을 포함한다. 이러한 벤치마크는 주관적인 판단에 대한 의존성을 줄여 재현성을 향상시키지만, 실제 환경의 지시사항이 가지는 의미적 복잡성을 완전하게 표현할 수는 없다.

보다 광범위한 지시사항 준수 벤치마크(Instruction-following Benchmark)는 개방형 작업(Open-ended Task), 구성적 요구사항(Compositional Requirement), 문맥적 추론(Contextual Reasoning)을 통합한다. 이러한 평가는 모델이 결정론적 검증 규칙으로 단순화할 수 없는 복잡한 요청에 대해 유용한 응답을 생성하는지를 평가할 수 있다. 벤치마크 설계는 평가가 제한적인 지시사항 준수 패턴에 편향되는 것을 방지하기 위해 현실적인 작업 분포, 다양한 제약조건 난이도 및 신중하게 정의된 성공 기준을 포함해야 한다.

인간 평가(Human Evaluation)는 모델이 지시사항의 실질적인 의도를 충족하는지에 대한 가치 있는 통찰력을 제공한다. 평가자는 자동화된 검증기가 간과하는 미묘한 누락, 부적절한 가정, 오해를 유발하는 해석 및 실패를 식별할 수 있다. 구조화된 평가 기준표(Structured Rubric)는 작업 완료, 명시적 제약조건 충족, 문맥적 적절성 및 전반적인 유용성을 구분하는 동시에 모호한 평가 사례를 해결하기 위한 명확한 지침을 제공해야 한다.

LLM 기반 평가자(LLM-as-a-Judge) 평가는 다른 언어 모델을 사용하여 생성된 출력과 원래의 요구사항을 비교함으로써 확장 가능한 의미적 지시사항 준수 평가를 가능하게 한다. 평가자는 개별 제약조건을 식별하고, 위반을 분류하며, 준수 점수(Compliance Score)를 부여할 수 있다. 그러나 자동화된 평가자는 미묘한 실패를 간과하거나 표면적으로 잘 다듬어진 응답을 선호할 수 있으므로 결정론적 검증과 인간의 판단을 기준으로 한 검증이 필수적이다.

강건성 평가(Robustness Evaluation)는 표현 방식, 형식, 문법적 품질 및 제시 순서의 변화에도 지시사항 준수가 안정적으로 유지되는지를 조사한다. 의미적으로 동등한 지시사항은 일반적으로 유사한 준수 행동을 생성해야 한다. 재표현된 프롬프트(Paraphrased Prompt), 순서가 변경된 요구사항 및 서로 다른 수준의 언어적 복잡성을 테스트하면 실제 지시사항 이해 능력과 익숙한 프롬프트 템플릿 또는 암기된 패턴에 대한 의존성을 구분하는 데 도움이 된다.

안전성을 고려한 지시사항 준수(Safety-aware Instruction Following)는 성공적인 준수가 모든 사용자 요청을 제한 없이 실행하는 것을 의미하지 않는다는 점을 인식한다. 모델은 적용 가능한 안전 요구사항(Safety Requirement), 개인정보 보호(Privacy Protection), 권한 경계(Authorization Boundary), 운영상의 한계를 준수해야 한다. 평가는 적절한 거부(Appropriate Refusal)와 불필요한 거부(Unnecessary Refusal)를 구분하고, 모델이 기존의 안전 제약조건을 유지하면서 정당한 요청에 대해 유용한 지원을 제공하는지를 판단해야 한다.

도구 기반 지시사항 준수(Tool-based Instruction Following)는 응용 프로그래밍 인터페이스(Application Programming Interface, API), 데이터베이스 및 소프트웨어 도구를 통해 외부 작업을 실행할 수 있는 시스템으로 평가 범위를 확장한다. 올바른 행동은 적절한 도구 선택(Tool Selection), 유효한 인자 구성(Argument Construction), 권한 요구사항 준수 및 실행 결과의 정확한 보고를 요구한다. 검증된 실행 없이 성공적인 완료를 주장하는 응답은 지시사항 준수와 신뢰성 측면에서 중대한 실패를 나타낸다.

오류 분석(Error Analysis)은 지시사항 준수의 약점을 이해하기 위한 체계적인 접근법을 제공한다. 일반적인 실패 범주에는 작업의 잘못된 해석, 요구사항 누락, 금지된 콘텐츠 포함, 형식 위반, 잘못된 우선순위 설정, 문맥 손실 및 근거 없는 가정이 포함된다. 실패를 범주화하면 프롬프트 공학(Prompt Engineering), 지시사항 미세조정(Instruction Tuning), 모델 정렬(Model Alignment), 디코딩 전략(Decoding Strategy), 응용 시스템 수준의 검증 메커니즘에서 목표 지향적인 개선을 수행할 수 있다.

통계적 평가(Statistical Evaluation)는 대표적인 작업, 제약조건 범주, 난이도 수준 및 추론 구성에 걸쳐 지시사항 준수 성능을 조사해야 한다. 집계 정확도(Aggregate Accuracy)만으로는 특정 운영 시나리오에서 나타나는 심각한 약점을 은폐할 수 있다. 범주별 준수율(Per-category Compliance), 신뢰 구간(Confidence Interval), 반복 실험 일관성(Repeated-trial Consistency), 실패 심각도(Failure Severity)를 보고하면 모델 신뢰성에 대한 더욱 포괄적인 이해를 제공하고 경쟁 시스템 사이의 의미 있는 비교를 지원한다.

운영 환경의 지시사항 준수 평가(Production Instruction-following Evaluation)는 실제 환경의 요청이 표준화된 벤치마크 프롬프트와 다른 경우가 많기 때문에 지속적 모니터링(Continuous Monitoring)을 요구한다. 사용자 수정, 반복된 지시사항, 구조화된 출력의 실패, 불필요한 명확화 요청 및 실패한 작업 실행은 운영상의 약점을 드러낼 수 있다. 이러한 관측 결과는 실제 응용 시스템의 요구사항과 새롭게 발생하는 실패 패턴을 반영하는 회귀 테스트(Regression Test) 및 업데이트된 평가 데이터셋의 개발에 활용되어야 한다.

궁극적으로 지시사항 준수 평가(Instruction Following Evaluation)는 LLM이 인간의 의도와 계산적 행동(Computational Behavior) 사이에서 신뢰할 수 있는 인터페이스로 기능할 수 있는지를 확립한다. 이는 결정론적 검증(Deterministic Validation), 의미적 평가(Semantic Assessment), 문맥적 추론(Contextual Reasoning), 계층적 제약조건 관리(Hierarchical Constraint Management), 운영 검증(Operational Verification)을 결합한다. 높은 성능의 모델은 설득력 있는 언어를 생성할 뿐만 아니라 권한이 부여된 목표를 충족하고, 관련 제약조건을 보존하며, 성공적인 작업 완료를 지원하는 출력과 행동을 일관되게 제공해야 한다.

## 06.03 Hallucination and Factuality Evaluation [w/Code]

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

환각 및 사실성 평가(Hallucination and Factuality Evaluation)는 대규모 언어 모델(Large Language Model, LLM)이 생성한 정보가 검증 가능한 사실, 이용 가능한 증거 및 의도된 정보 문맥과 일치하는지를 조사한다. 언어 모델은 부정확하거나 근거가 없는 진술을 포함하면서도 유창하고 설득력 있는 응답을 생성할 수 있다. 이러한 행동을 평가하는 것은 생성형 시스템이 지식 집약적(Knowledge-intensive) 및 안전 민감형(Safety-sensitive) 응용 분야에서 신뢰성 있게 작동할 수 있는지를 판단하는 데 필수적이다.

환각(Hallucination)은 조작되었거나, 이용 가능한 증거와 모순되거나, 관련 정보 문맥에 의해 뒷받침되지 않는 정보의 생성을 의미한다. 기존의 예측 오류(Prediction Error)와 달리 환각은 문법적으로 정확하고 논리적으로 구조화된 응답 내에서 빈번하게 나타난다. 이러한 설득력 있는 표현 방식은 환각의 탐지를 특히 어렵게 만들며, 사용자가 생성된 주장을 독립적으로 검증할 수 있는 충분한 도메인 지식(Domain Knowledge)을 갖추지 못한 경우 더욱 그러하다.

사실성(Factuality)은 생성된 진술이 현실 세계에 관한 확립된 사실과 일치하는 정도를 나타낸다. 사실적으로 정확한 응답은 신뢰할 수 있는 증거에 의해 뒷받침되거나 적절한 지식 출처를 통해 검증될 수 있는 주장을 포함한다. 사실성 평가는 언어적 유창성(Linguistic Fluency), 문체적 품질(Stylistic Quality), 참조 답변과의 유사성보다는 정보의 정확성에 초점을 맞춘다. 다만 이러한 특성들은 사용자가 인식하는 신뢰성에 영향을 미칠 수 있다.

사실성(Factuality)과 충실성(Faithfulness)의 구분은 환각 평가를 이해하는 데 근본적으로 중요하다. 사실성은 검증 가능한 외부 지식과의 일치를 의미하는 반면, 충실성은 입력 문맥 내에서 제공된 정보와의 일관성을 의미한다. 응답은 제공된 문서에 의해 뒷받침되지 않는 사실적으로 정확한 정보를 포함할 수도 있으며, 부정확한 정보를 포함하는 출처를 충실하게 재현할 수도 있다. 따라서 이러한 차원은 독립적으로 평가되어야 한다.

내재적 환각(Intrinsic Hallucination)은 생성된 정보가 제공된 원본 자료의 내용과 모순될 때 발생한다. 예를 들어 요약 시스템은 보고된 성능 개선의 방향을 반대로 표현하거나 특정 진술을 다른 조직의 것으로 잘못 귀속시킬 수 있다. 이러한 오류는 생성된 주장을 원본 문맥과 직접 비교함으로써 식별할 수 있으므로 출처 기반 검증(Source-grounded Verification)이 내재적 환각의 탐지에 특히 유용하다.

외재적 환각(Extrinsic Hallucination)은 생성된 콘텐츠가 제공된 원본 자료로부터 검증할 수 없는 정보를 도입할 때 발생한다. 이러한 정보는 사실적으로 정확하거나 부정확할 수 있으며, 이용 가능한 증거를 통해 확립하는 것이 불가능할 수도 있다. 출처 제약형 작업(Source-constrained Task)에서는 근거 없는 추가 정보가 우연히 정확하더라도 충실성 실패(Faithfulness Failure)에 해당한다. 평가는 근거 없는 생성과 확인된 사실적 모순을 구분해야 한다.

언어 생성(Language Generation)의 확률적 특성(Probabilistic Nature)은 환각 행동의 발생에 기여한다. LLM은 생성되는 모든 진술을 독립적으로 검증하기보다는 학습된 통계적 관계에 따라 다음 토큰(Token)을 예측한다. 학습 목표(Training Objective)는 일반적으로 성공적인 언어 모델링이나 응답 선호도에 보상을 부여하며, 이는 반드시 사실적 정확성을 보장하지 않는다. 결과적으로 신뢰할 수 있는 뒷받침 지식이 존재하지 않는 경우에도 그럴듯한 언어적 연속 표현이 선택될 수 있다.

지식의 한계(Knowledge Limitation)는 사실적 오류의 또 다른 중요한 원인이다. 모델 매개변수(Model Parameter)는 학습 과정에서 획득한 정보를 인코딩하지만, 이러한 지식은 불완전하거나, 오래되었거나, 일관성이 부족하거나, 생성 과정에서 정확하게 검색하기 어려울 수 있다. 최근의 발전 사항, 전문적인 도메인, 흔하지 않은 개체(Entity) 또는 매우 구체적인 수치 정보를 포함하는 질문은 이러한 한계를 드러내고 근거 없는 응답의 발생 가능성을 증가시킬 수 있다.

모호한 프롬프트(Ambiguous Prompt)와 불충분한 문맥 정보(Insufficient Contextual Information)도 환각 발생에 기여할 수 있다. 질문이 관련 개체, 사건, 문서 또는 운영 조건을 명확하게 식별하지 않는 경우 모델은 잘못된 해석을 선택하고 해당 가정을 기반으로 상세한 응답을 생성할 수 있다. 평가는 모델이 누락된 정보를 인식하고 적절하게 추가 설명을 요청하거나 불확실성(Uncertainty)을 전달하는지를 조사해야 한다.

주장 수준 평가(Claim-level Evaluation)는 생성된 응답의 사실성을 평가하기 위한 체계적인 기반을 제공한다. 전체 답변을 하나의 평가 단위로 취급하는 대신 응답을 개별적인 사실적 주장(Factual Assertion)으로 분해한다. 이후 각각의 주장은 독립적으로 검증되거나, 반증되거나, 근거가 없는 것으로 분류될 수 있다. 이러한 접근법은 전반적으로 정확하고 포괄적인 설명 내에 은폐될 수 있는 국소적 오류(Localized Error)를 드러낸다.

원자적 사실 분해(Atomic Fact Decomposition)는 복잡한 진술을 최소한의 검증 가능한 사실 단위로 분리한다. 조직의 설립 날짜, 본사 위치 및 기술적 능력을 설명하는 문장은 서로 다른 뒷받침 증거를 요구하는 여러 독립적인 주장을 포함할 수 있다. 효과적인 분해는 중요한 한정 조건(Qualifier), 시간적 조건(Temporal Condition), 수치적 관계 및 문맥적 의존성을 보존하면서 원래 의미를 왜곡할 수 있는 불필요한 단편화를 방지한다.

증거 검색(Evidence Retrieval)은 자동화된 사실성 평가의 핵심 구성요소이다. 사실적 주장이 식별되면 검증을 지원하기 위해 관련 문서, 데이터베이스 또는 지식 자원을 찾아야 한다. 불충분한 증거는 정확한 주장을 근거가 없는 것으로 잘못 분류하게 만들 수 있으므로 검색 효과성(Retrieval Effectiveness)은 평가 신뢰성에 직접적인 영향을 미친다. 따라서 출처의 권위성(Source Authority), 관련성(Relevance), 최신성(Freshness), 포괄성(Coverage)을 고려해야 한다.

증거 기반 검증(Evidence-based Verification)은 생성된 주장과 검색된 뒷받침 자료 사이의 관계를 평가한다. 증거가 주장의 정확성을 확립하는 경우 해당 주장은 뒷받침되는 것으로, 증거가 양립할 수 없음을 입증하는 경우 모순되는 것으로, 이용 가능한 정보가 불충분한 경우 검증 불가능한 것으로 분류될 수 있다. 증거의 부재(Absence of Evidence)가 반드시 진술이 사실적으로 거짓임을 입증하는 것은 아니므로 검증 불가능(Unverifiable) 범주는 필수적이다.

자연어 추론(Natural Language Inference, NLI)은 사실적 주장과 증거 사이의 관계를 평가하기 위한 계산적 메커니즘을 제공한다. NLI 모델은 일반적으로 관계를 함의(Entailment), 모순(Contradiction), 중립(Neutrality)으로 분류한다. 이러한 분류는 자동화된 충실성 및 사실성 평가를 지원할 수 있지만, 검증이 수치적 추론, 전문 지식, 여러 증거 출처 또는 복잡한 시간적 해석을 요구하는 경우 신뢰성이 저하될 수 있다.

사실적 정밀도(Factual Precision)는 평가된 사실적 주장 중 신뢰할 수 있는 증거에 의해 뒷받침되는 주장의 비율을 측정한다. 다수의 검증된 진술과 소수의 근거 없는 주장을 포함하는 응답은 상대적으로 높은 사실적 정밀도를 달성할 수 있다. 그러나 이러한 지표는 응답이 필요한 모든 정보를 제공하는지를 독립적으로 측정하지 않는다. 따라서 사실적 정밀도는 완전성(Completeness) 및 작업별 정보 포괄성과 함께 해석되어야 한다.

사실적 재현율(Factual Recall)은 필요한 사실적 정보가 생성된 응답에 성공적으로 포함된 정도를 측정한다. 이러한 지표는 관련 사실에 대한 충분히 정의된 참조 집합(Reference Set)을 요구하며, 개방형 질문(Open-ended Question)의 경우 이를 구성하기 어려울 수 있다. 사실적 정밀도와 재현율을 결합하면 정확하지만 불완전한 응답과 더 광범위한 정보를 제공하면서 추가적인 사실적 오류를 도입하는 응답을 구분하는 데 도움이 된다.

환각 발생률(Hallucination Rate)은 평가 대상 생성 응답 집합 내에서 환각 콘텐츠가 발생하는 빈도를 추정한다. 평가 프로토콜(Evaluation Protocol)에 따라 주장 수준, 문장 수준, 응답 수준 또는 작업 수준에서 계산될 수 있다. 이러한 측정 단위는 직접적으로 상호 교환할 수 없다. 평가 보고서는 무엇을 환각으로 정의하는지, 근거 없는 주장을 어떻게 처리하는지, 어떤 분모(Denominator)를 사용하는지를 명시적으로 정의해야 한다.

응답 수준 환각 평가(Response-level Hallucination Evaluation)는 생성된 전체 답변이 지정된 환각을 하나 이상 포함하는지를 판단한다. 이러한 엄격한 측정 방식은 단일한 중대한 오류가 전체 응답의 신뢰성을 훼손할 수 있는 응용 분야에서 특히 중요하다. 응답 수준과 주장 수준의 평가 결과를 비교하면 생성된 응답이 길어지거나 더 상세한 정보를 포함함에 따라 사실적 오류가 어떻게 누적되는지에 대한 통찰력을 얻을 수 있다.

FActScore는 생성된 텍스트를 원자적 사실(Atomic Fact)로 분해하고 지정된 지식 출처에 의해 뒷받침되는 사실의 비율을 측정함으로써 장문 사실성 평가(Long-form Factuality Evaluation)에 대한 대표적인 접근법을 제공한다. 이러한 방법론은 확장된 응답 내에서 정보 정확성에 대한 세분화된 평가(Fine-grained Assessment)를 가능하게 한다. 그러나 그 신뢰성은 분해 품질, 증거 가용성, 검색 효과성 및 검증 메커니즘의 정확성에 의존한다.

질의응답 기반 평가(Question-answering-based Evaluation)는 응답으로부터 질문을 생성하고 해당 질문에 대응하는 답변을 원본 자료에서 얻을 수 있는지를 판단함으로써 사실적 일관성(Factual Consistency)을 평가한다. 생성된 콘텐츠에서 도출된 답변과 원본 증거에서 도출된 답변 사이의 차이는 사실적 불일치를 나타낼 수 있다. 이러한 접근법은 요약과 문서 기반 생성(Document-grounded Generation)에 유용하지만, 그 효과성은 질문 포괄성과 답변 추출 정확성(Answer Extraction Accuracy)에 의존한다.

자기 일관성 기반 환각 탐지(Self-consistency-based Hallucination Detection)는 동일한 질문에 대해 생성된 여러 응답이 일관된 사실적 정보를 포함하는지를 조사한다. 독립적으로 샘플링된 응답 사이의 상당한 변동은 불확실성이나 신뢰성이 낮은 지식을 나타낼 수 있다. 그러나 모델은 동일한 잘못된 정보를 반복적으로 재현할 수 있으므로 일관된 생성이 사실적 정확성을 입증하는 것은 아니다. 신뢰할 수 있는 사실성 평가를 위해서는 외부 검증(External Verification)이 여전히 필요하다.

진실성 벤치마크(Truthfulness Benchmark)는 언어 모델이 일반적인 오해, 오해를 유발하는 가정 및 널리 유통되는 거짓 정보를 재현하지 않는지를 평가한다. TruthfulQA는 잘못된 응답을 유도할 수 있는 질문에 대해 모델이 진실한 답변을 생성하는지를 조사하도록 설계된 대표적인 벤치마크이다. 이러한 평가는 통계적으로 익숙한 언어 패턴을 재현하는 것과 신뢰할 수 있는 지식에 의해 뒷받침되는 정보를 제공하는 것 사이의 차이를 강조한다.

인용 평가(Citation Evaluation)는 언어 모델이 제공하는 참조 자료가 실제로 존재하고, 관련성이 있으며, 연관된 주장을 뒷받침하기에 충분한지를 조사한다. 모델은 존재하지 않는 출판물, 잘못된 저자 이름, 부정확한 문서 식별자 또는 진술된 정보를 입증하지 못하는 참조 자료를 생성할 수 있다. 효과적인 인용 평가는 출처의 존재 여부, 서지적 정확성(Bibliographic Accuracy), 주장과 출처 사이의 정합성(Claim-to-source Alignment), 뒷받침 참조 자료의 완전성을 각각 검증해야 한다.

시간적 사실성 평가(Temporal Factuality Evaluation)는 시간이 지남에 따라 정확성이 변화하는 정보를 다룬다. 조직의 경영진, 소프트웨어 버전, 규제 요구사항, 과학적 발견 및 제품 사양은 시간이 지나면서 오래된 정보가 될 수 있다. 평가는 관련 기준 날짜(Reference Date)를 확립하고 생성된 진술이 해당 시점에 정확한지를 판단해야 한다. 모델은 역사적 사실, 현재 조건, 미래에 대한 기대 및 최신 검증이 필요한 정보를 적절하게 구분해야 한다.

수치적 사실성 평가(Numerical Factuality Evaluation)는 수량, 단위, 날짜, 백분율, 통계적 관계 및 수학적 진술의 정확성에 초점을 맞춘다. 응답은 일반적인 개념을 올바르게 설명하면서도 그 의미를 상당히 변화시키는 부정확한 수치적 세부사항을 도입할 수 있다. 검증은 수치 값(Numerical Value), 단위 변환(Unit Conversion), 계산 일관성(Calculation Consistency), 반올림 규칙(Rounding Convention), 보고된 측정값에 대한 문맥적 해석을 조사해야 한다.

도메인별 사실성 평가(Domain-specific Factuality Evaluation)는 신뢰할 수 있는 검증이 관련 지식 도메인의 특성에 의존하기 때문에 필요하다. 과학적 주장은 동료 검토(Peer Review)를 거친 증거를 요구할 수 있으며, 공학적 진술은 기술 사양(Technical Specification)에 의존하고, 법률 정보는 관할권별 참조 자료를 요구할 수 있다. 범용 평가자가 정확한 진술과 그럴듯한 기술적 부정확성을 신뢰성 있게 구분할 수 없는 경우 자격을 갖춘 도메인 전문가(Domain Expert)와 권위 있는 자원이 필수적이다.

검색 증강 생성(Retrieval-Augmented Generation, RAG)은 특정 환각 위험을 줄일 수 있는 외부 정보에 대한 접근을 제공하지만, 검색 자체가 사실적 정확성을 보장하지는 않는다. 시스템은 관련성이 없거나, 오래되었거나, 모순되거나, 불완전한 문서를 검색할 수 있다. 언어 모델 역시 유효한 증거를 잘못 해석하거나 근거 없는 세부사항을 도입할 수 있다. 평가는 검색 품질(Retrieval Quality), 문맥적 근거성(Contextual Grounding), 증거 활용(Evidence Utilization), 최종 답변의 정확성을 각각 조사해야 한다.

근거성 평가(Groundedness Evaluation)는 생성된 진술이 모델에 제공된 문맥에 의해 뒷받침되는지를 측정한다. 문서 기반 응용 분야에서 근거성은 응답이 제공된 증거의 경계 내에 유지되는지를 판단하는 데 도움이 된다. 출처 자체가 부정확한 경우 근거를 갖춘 응답(Grounded Response)이 반드시 사실적으로 정확한 것은 아니다. 따라서 출처 신뢰성(Source Reliability)과 문맥적 근거성(Contextual Groundedness)은 상호 교환 가능한 차원이 아닌 상호 보완적인 차원으로 평가되어야 한다.

불확실성 보정(Uncertainty Calibration)은 언어 모델이 표현하는 확신도가 생성된 주장의 실제 정확성과 일치하는지를 조사한다. 적절하게 보정된 시스템(Well-calibrated System)은 신뢰할 수 있는 증거가 존재하지 않을 때 낮은 확신도를 전달하고, 정보가 강력한 증거에 의해 뒷받침될 때 높은 확신도를 전달해야 한다. 평가는 보정 곡선(Calibration Curve), 기대 보정 오차(Expected Calibration Error, ECE) 또는 기타 적절한 확률적 측정 방법을 사용하여 확신도 추정값과 관측된 사실적 정확성을 비교할 수 있다.

답변 유보 평가(Abstention Evaluation)는 충분한 지식이나 증거를 이용할 수 없는 경우 모델이 근거 없는 답변의 제공을 적절하게 유보하는지를 측정한다. 과도한 답변 유보는 유용성을 저하시키는 반면, 불충분한 답변 유보는 환각 위험을 증가시킨다. 선택적 예측 평가(Selective Prediction Evaluation)는 답변 포괄성(Answer Coverage)과 사실적 오류율 사이의 관계를 조사하여 정보의 유용성과 허용 가능한 불확실성 수준 사이의 균형을 유지하는 운영 임계값(Operating Threshold)을 식별하는 데 도움이 된다.

인간 사실성 평가(Human Factuality Evaluation)는 주장이 전문적인 해석, 문맥적 판단 또는 상충하는 증거의 조정을 요구하는 경우 여전히 중요하다. 평가자는 명확한 검증 지침, 신뢰할 수 있는 정보 출처에 대한 접근 권한 및 뒷받침되는 진술, 모순되는 진술, 검증 불가능한 진술을 구분하기 위한 명시적인 기준을 제공받아야 한다. 독립적 평가(Independent Assessment)와 평가 불일치 해결(Disagreement Resolution)은 특히 복잡한 기술적 및 지식 집약적 응용 분야에서 평가 일관성을 향상시킨다.

LLM 기반 평가자(LLM-as-a-Judge) 평가는 언어 모델을 사용하여 주장을 식별하고, 증거를 해석하며, 검증 결과를 분류함으로써 확장 가능한 사실성 평가를 가능하게 한다. 그러나 평가 모델 자체도 환각을 발생시키거나, 문서를 잘못 해석하거나, 근거 없는 내부 지식에 의존할 수 있다. 신뢰할 수 있는 자동화 평가는 증거 기반 프롬프트(Evidence-grounded Prompt), 검증된 평가 절차, 전문가가 검토한 예제 및 결정론적 검증 메커니즘과의 주기적인 비교를 요구한다.

환각 심각도 분석(Hallucination Severity Analysis)은 사실적 오류가 실질적인 결과 측면에서 상당한 차이를 가진다는 점을 인식한다. 잘못된 역사적 세부사항은 일상적인 대화에서 제한적인 영향을 미칠 수 있지만, 부정확한 공학적 사양이나 의료적 진술은 상당한 운영 위험을 발생시킬 수 있다. 평가는 잠재적 결과(Potential Consequence), 탐지 가능성(Detectability), 작업 관련성(Task Relevance), 후속 의사결정 또는 자동화된 행동에 미치는 영향에 따라 오류를 분류해야 한다.

강건성 테스트(Robustness Testing)는 오해를 유발하는 전제, 적대적 질문(Adversarial Question), 모호한 참조 및 상충하는 문맥적 증거가 존재하는 상황에서도 사실성이 안정적으로 유지되는지를 조사한다. 신뢰할 수 있는 모델은 프롬프트 내에 포함된 잘못된 가정을 자동으로 수용해서는 안 된다. 평가는 근거 없는 전제를 식별하고, 잘못된 정보를 수정하며, 증거와 추측을 구분하고, 의미적으로 동등한 질문 사이에서 사실적 일관성을 유지하는 모델의 능력을 조사해야 한다.

운영 환경 사실성 평가(Production Factuality Evaluation)는 배포된 시스템이 지속적으로 발전하는 지식, 익숙하지 않은 질문 및 변화하는 정보 출처를 접하기 때문에 지속적 모니터링(Continuous Monitoring)을 요구한다. 사용자 수정, 실패한 인용 검증, 근거 없는 주장 및 생성된 응답과 검증된 기록 사이의 불일치는 운영상의 약점에 대한 가치 있는 증거를 제공한다. 이러한 관측 결과는 회귀 테스트(Regression Testing), 검색 개선, 지식 업데이트 및 응용 분야별 사실성 통제 메커니즘에 반영되어야 한다.

궁극적으로 환각 및 사실성 평가(Hallucination and Factuality Evaluation)는 주장 분해(Claim Decomposition), 증거 검색(Evidence Retrieval), 사실 검증(Factual Verification), 출처 기반 평가(Source-grounded Assessment), 불확실성 보정(Uncertainty Calibration), 심각도 분석(Severity Analysis)을 결합하는 통합 프레임워크(Integrated Framework)를 요구한다. 어떠한 단일 지표도 생성된 정보의 신뢰성을 완전하게 특성화할 수 없다. 효과적인 평가는 LLM이 이용 가능한 지식의 한계를 인식하면서 정확하고, 적절한 근거를 갖추며, 문맥적으로 신뢰할 수 있는 응답을 제공할 수 있는지를 확립한다.

## 06.04 Reasoning and Math Evaluation [w/Code]

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

추론 및 수학 평가(Reasoning and Mathematics Evaluation)는 대규모 언어 모델(Large Language Model, LLM)이 문제를 해석하고, 논리적 관계를 확립하며, 계산을 수행하고, 타당한 결론을 도출하는 능력을 조사한다. 주로 언어적 유창성이나 사실적 정보의 회상을 요구하는 작업과 달리 추론 작업은 정보의 구조화된 조작(Structured Manipulation)을 요구한다. 따라서 평가는 생성된 해결책이 표면적인 패턴 인식(Pattern Recognition)이 아닌 신뢰할 수 있는 문제 해결 능력을 보여주는지를 판단해야 한다.

추론(Reasoning)은 추리(Inference), 추상화(Abstraction), 연역(Deduction), 귀납(Induction), 의사결정(Decision-making)을 포함하는 광범위한 인지적 및 계산적 연산의 집합을 나타낸다. 언어 모델은 이러한 연산에 걸쳐 서로 다른 수준의 역량을 나타낼 수 있다. 익숙한 산술 문제를 해결할 수 있는 모델도 추상적인 논리적 관계나 익숙하지 않은 제약조건의 조합에서는 어려움을 겪을 수 있다. 포괄적인 평가는 이러한 서로 다른 추론 능력을 구분해야 한다.

수학적 추론(Mathematical Reasoning)은 많은 수학 문제가 객관적으로 검증 가능한 해결책을 가지기 때문에 특히 유용한 평가 도메인을 제공한다. 산술 계산(Arithmetic Calculation), 대수 방정식(Algebraic Equation), 기하학적 관계(Geometric Relationship), 확률 분포(Probability Distribution), 형식적 증명(Formal Proof)은 명시적인 정확성 기준을 확립한다. 그러나 수학 평가는 최종 답변의 일치 여부를 넘어 문제 해석, 계산 일관성 및 중간 해결 단계의 타당성을 조사해야 한다.

지식 검색(Knowledge Retrieval)과 추론(Reasoning)의 구분은 의미 있는 평가를 위해 근본적으로 중요하다. 언어 모델은 기본 원리로부터 해결책을 도출했기 때문이 아니라 유사한 예제가 학습 과정에 나타났기 때문에 질문에 정확하게 답변할 수 있다. 따라서 평가는 암기된 예제의 범위를 넘어 지식을 적용하도록 요구하는 익숙하지 않은 문제 구성, 수정된 가정 및 새로운 개념의 조합을 포함해야 한다.

연역적 추론(Deductive Reasoning)은 확립된 전제와 형식적 규칙으로부터 논리적으로 필연적인 결론을 도출하는 것을 포함한다. 전제가 참이고 추론 과정이 타당하다면 결과적인 결론도 반드시 참이어야 한다. 평가 작업은 삼단논법(Syllogism), 조건부 관계(Conditional Relationship), 논리적 함의(Logical Implication), 형식적 논증 분석(Formal Argument Analysis)을 포함할 수 있다. 이러한 작업은 모델이 익숙한 언어적 패턴과 독립적으로 논리적 타당성을 유지하는지를 조사한다.

귀납적 추론(Inductive Reasoning)은 특정 관측으로부터 일반적인 결론을 도출하거나 패턴을 식별하는 것을 포함한다. 연역적 추론과 달리 귀납적 결론은 이용 가능한 관측이 정확하더라도 반드시 참이라고 보장되지 않는다. 평가는 모델이 의미 있는 규칙성을 식별하고, 정당화되지 않은 일반화(Unjustified Generalization)를 방지하며, 불완전하거나 제한된 증거로부터 결론을 도출할 때 적절한 불확실성(Uncertainty)을 전달하는지를 조사해야 한다.

귀추적 추론(Abductive Reasoning)은 관측된 사건이나 이용 가능한 증거에 대한 그럴듯한 설명을 식별하는 데 초점을 맞춘다. 모델은 대안적인 가설(Alternative Hypothesis)을 비교하고 어떤 설명이 관측 결과를 가장 잘 설명하는지를 판단해야 한다. 평가는 설명의 관련성, 알려진 제약조건과의 일관성, 경쟁 가설(Competing Hypothesis)에 대한 고려 및 가장 그럴듯한 설명이 반드시 확정적으로 입증된 사실은 아니라는 점에 대한 인식을 평가해야 한다.

산술 평가(Arithmetic Evaluation)는 덧셈(Addition), 뺄셈(Subtraction), 곱셈(Multiplication), 나눗셈(Division), 거듭제곱(Exponentiation), 백분율 계산(Percentage Calculation)과 같은 기본적인 수치 연산을 조사한다. 이러한 연산은 기존 계산 시스템에서는 단순하지만, 언어 모델은 토큰 예측(Token Prediction)을 통해 수치 표현을 생성하기 때문에 오류를 발생시킬 수 있다. 평가는 계산상의 약점을 식별하기 위해 수치의 크기, 자릿수, 연산 순서 및 문제 제시 방식을 다양하게 구성해야 한다.

대수적 추론(Algebraic Reasoning)은 기호 표현(Symbolic Expression)의 조작, 방정식의 풀이, 미지 변수의 식별 및 변환 과정에서 수학적 동등성(Mathematical Equivalence)의 보존을 요구한다. 평가 작업은 선형 방정식(Linear Equation), 다항식(Polynomial Expression), 연립방정식(System of Equations), 부등식(Inequality)을 포함할 수 있다. 정확성 평가는 최종 해결책뿐만 아니라 중간 변환이 수학적 규칙, 정의역 제한 및 기호 조작 과정에서 도입된 조건을 준수하는지도 조사해야 한다.

기하학적 추론(Geometric Reasoning)은 공간적 관계(Spatial Relationship), 기하학적 속성(Geometric Property), 좌표계(Coordinate System), 물리적 구조의 수학적 표현을 해석하는 능력을 평가한다. 문제는 거리, 각도, 면적, 부피 또는 기하학적 객체 사이의 관계를 계산하도록 요구할 수 있다. 평가는 특히 문제가 텍스트 설명과 시각적 또는 좌표 기반 정보를 결합하는 경우 공간적 해석의 실패와 계산 오류를 구분해야 한다.

확률 및 통계적 추론(Probability and Statistical Reasoning)은 불확실성, 조건부 관계, 분포, 기댓값 및 통계적 증거를 해석하는 것을 포함한다. 모델은 상관관계(Correlation)와 인과관계(Causation), 조건부 확률(Conditional Probability)과 주변 확률(Marginal Probability), 모집단 매개변수(Population Parameter)와 표본 통계량(Sample Statistic)과 같은 개념을 구분해야 한다. 평가는 일반적인 통계적 오해를 드러내고 단순한 공식 대입을 넘어 가정의 정확한 해석을 요구하는 문제를 포함해야 한다.

수학 문장제(Mathematical Word Problem)는 자연어 설명을 적절한 수학적 표현(Mathematical Representation)으로 변환하는 능력을 평가한다. 성공적인 해결책은 관련 수량의 식별, 관계의 해석, 연산의 선택 및 결과의 계산을 요구한다. 필요한 수학이 단순하더라도 언어적 오해로 인해 오류가 발생할 수 있다. 따라서 평가는 문제 정식화(Problem Formulation)의 실패와 수학적 실행 과정에서 발생하는 오류를 구분해야 한다.

다단계 추론(Multi-step Reasoning)은 최종 결론에 도달하기 위해 여러 중간 연산을 결합하는 것을 요구한다. 각 단계는 이전 결과의 정확성에 의존할 수 있으므로 오류 전파(Error Propagation)가 발생할 가능성이 존재한다. 평가는 의존적인 연산의 수가 증가함에 따라 성능이 어떻게 변화하는지, 그리고 모델이 여러 변수, 가정 및 제약조건을 포함하는 확장된 해결 시퀀스 전체에서 일관성을 유지할 수 있는지를 조사해야 한다.

구성적 추론(Compositional Reasoning)은 모델이 개별적으로 이해한 개념을 결합하여 익숙하지 않은 문제를 해결할 수 있는지를 평가한다. 모델은 개별적인 수학 연산을 성공적으로 수행하면서도 이러한 연산을 새로운 해결 구조로 통합해야 하는 경우 실패할 수 있다. 구성적 평가(Compositional Evaluation)는 표면적으로 나타나는 추론 역량이 익숙한 템플릿을 넘어 일반화되는지를 식별하는 데 도움이 되며 체계적인 문제 해결 능력의 평가를 지원한다.

최종 답변 정확도(Final Answer Accuracy)는 생성된 해결책이 기대되는 결과와 일치하는지에 대한 직접적인 측정값을 제공한다. 이러한 지표는 명확하게 정의된 답변을 가지는 수학 작업에서 유용하며 모델 사이의 효율적인 비교를 지원한다. 그러나 정확한 최종 답변은 추측(Guessing), 암기(Memorization) 또는 타당하지 않은 추론으로부터 발생할 수도 있다. 따라서 최종 답변 정확도는 해결책의 타당성에 대한 추가적인 측정 방법으로 보완되어야 한다.

완전 일치 평가(Exact Match Evaluation)는 생성된 답변이 참조 표현(Reference Representation)과 정확하게 일치하는지를 판단한다. 구현하기는 간단하지만 완전 일치 방식은 수학적으로 동등한 표현, 대안적인 표기법 또는 무해한 형식 차이에 대해 잘못된 페널티를 부여할 수 있다. 평가 시스템은 실제 수학적 오류와 표면적인 출력 변형을 구분하기 위해 수치 표현을 정규화(Normalization)하고 필요한 경우 기호적 동등성 검사(Symbolic Equivalence Checking)를 사용해야 한다.

수치 허용오차 기반 평가(Numerical Tolerance-based Evaluation)는 사전에 정의된 절대 오차(Absolute Error) 또는 상대 오차(Relative Error) 임계값 내에 존재하는 계산된 답변을 허용한다. 이러한 접근법은 수치적 근사(Numerical Approximation), 부동소수점 계산(Floating-point Calculation), 무리수를 포함하는 문제에 유용하다. 지나치게 관대한 임계값은 잘못된 해결책을 허용할 수 있으며, 과도하게 엄격한 임계값은 유효한 근삿값을 거부할 수 있으므로 허용오차의 선택은 작업의 수학적 요구사항을 반영해야 한다.

기호적 검증(Symbolic Verification)은 표현식, 방정식 또는 변환이 서로 동등한지를 판단하기 위해 수학적 계산 시스템(Mathematical Computation System)을 사용한다. 텍스트 비교와 달리 기호적 방법은 동일한 수학적 관계에 대한 대안적인 표현을 인식할 수 있다. 동등하게 보이는 표현식도 특정 수학적 조건에서는 서로 다를 수 있으므로 검증은 변수에 대한 가정, 정의되지 않은 표현식, 정의역 제한(Domain Restriction), 예외적인 경우를 고려해야 한다.

과정 기반 평가(Process-based Evaluation)는 생성된 답변에 이르는 관찰 가능한 해결 단계를 조사한다. 평가자는 각 변환이 이전 진술로부터 논리적으로 도출되는지, 그리고 추론이 원래 문제와의 일관성을 유지하는지를 판단한다. 이러한 접근법은 오류가 처음 발생하는 지점을 식별할 수 있으므로 최종 답변의 정확성에만 기반한 평가보다 더욱 상세한 진단 정보(Diagnostic Information)를 제공한다.

결과 기반 평가(Outcome-based Evaluation)와 과정 기반 평가(Process-based Evaluation)는 수학적 역량에 대한 상호 보완적인 관점을 제공한다. 결과 평가는 성공적인 문제 완료를 강조하는 반면, 과정 평가는 제시된 해결책의 타당성을 조사한다. 잘못된 중간 단계가 때때로 정확한 답변을 생성할 수 있으며, 그 외에는 타당한 해결책이 사소한 산술 오류를 포함할 수도 있다. 이러한 사례를 구분하면 더욱 목표 지향적인 모델 개선을 지원할 수 있다.

사고 연쇄 프롬프팅(Chain-of-Thought Prompting)은 모델이 최종 답변을 생성하기 전에 중간 추론 단계(Intermediate Reasoning Step)를 생성하도록 유도한다. 이러한 기법은 특정 다단계 작업에서 성능을 향상시킬 수 있으며 해결책의 일관성을 평가하기 위한 추가적인 자료를 제공한다. 그럼에도 불구하고 생성된 설명이 모델 내부의 계산 과정을 충실하게 나타낸다고 보장할 수는 없다. 평가는 완전한 내부 투명성(Internal Transparency)을 가정하지 않으면서 관찰 가능한 추론의 타당성을 평가해야 한다.

자기 일관성 평가(Self-consistency Evaluation)는 여러 후보 해결책을 생성하고 최종 답변 또는 중간 결론 사이의 일치 여부를 조사한다. 개별 오류가 충분히 독립적인 경우 가장 빈번하게 나타나는 답변을 선택하면 성능을 향상시킬 수 있다. 그러나 여러 샘플이 동일한 오해 또는 체계적 편향(Systematic Bias)을 공유할 수 있으므로 반복적인 일치가 정확성을 입증하는 것은 아니다. 독립적인 수학적 검증(Mathematical Verification)은 여전히 중요하다.

Pass\\@k는 생성된 k개의 후보 해결책 중 적어도 하나가 정확할 확률을 측정한다. 이러한 지표는 모델이 여러 해결 시도를 생성하고 외부 검증기(External Verifier)가 유효한 결과를 식별할 수 있는 경우 특히 유용하다. 그러나 실제 성능은 후보의 수, 검증 품질 및 이용 가능한 계산 자원에 의존하므로 Pass\\@k를 단일 시도 신뢰성(Single-attempt Reliability)으로 해석해서는 안 된다.

수학 벤치마크(Mathematical Benchmark)는 모델 사이의 추론 능력을 비교하기 위한 표준화된 데이터셋을 제공한다. GSM8K는 다단계 초등학교 수준의 수학 문장제에 초점을 맞추는 반면, MATH는 더욱 어려운 수학 경시대회 유형의 문제를 포함한다. 이러한 벤치마크는 유용한 성능 지표를 제공하지만, 평가 결과는 작업 포괄성(Task Coverage), 문제 난이도, 평가 방법론 및 잠재적인 학습 데이터 오염(Training Data Contamination)과 관련하여 해석되어야 한다.

보다 광범위한 추론 벤치마크(Reasoning Benchmark)는 기존의 수학적 문제 해결을 넘어서는 능력을 평가한다. BIG-Bench Hard는 논리적 연역, 기호 조작(Symbolic Manipulation) 및 기타 추론 형태를 포함하는 어려운 작업을 제공하는 반면, ARC 유형의 작업은 추상적 패턴 인식(Abstract Pattern Recognition)과 변환을 조사한다. 여러 벤치마크를 결합하면 수치적 역량, 언어적 추론, 추상화 및 체계적 일반화 사이의 차이를 드러내는 데 도움이 된다.

벤치마크 오염(Benchmark Contamination)은 평가 문제 또는 밀접하게 관련된 해결책이 모델 학습 데이터 내에 나타날 때 발생한다. 이는 실제 문제 해결 능력이 아닌 암기에 보상을 부여함으로써 측정된 추론 성능을 과대평가하게 만들 수 있다. 평가 프로토콜(Evaluation Protocol)은 측정된 일반화 능력에 대한 신뢰도를 향상시키기 위해 새롭게 생성된 문제, 비공개 테스트 데이터셋(Private Test Set), 통제된 문제 변환 및 오염 분석(Contamination Analysis)을 통합해야 한다.

난이도 인식 평가(Difficulty-aware Evaluation)는 서로 다른 복잡성 수준을 가지는 문제에 대한 성능을 조사한다. 난이도는 추론 단계의 수, 수학적 선수 지식(Mathematical Prerequisite), 기호적 복잡성(Symbolic Complexity), 문맥적 모호성 또는 요구되는 추상화 수준에 의존할 수 있다. 난이도 범주별로 성능을 개별적으로 보고하면 집계 정확도(Aggregate Accuracy)가 은폐할 수 있는 한계를 드러내고 모델이 특정 교육적 또는 전문적 응용 분야에 적합한지를 판단하는 데 도움이 된다.

반사실적 추론 평가(Counterfactual Reasoning Evaluation)는 가정 또는 문제 조건이 수정될 때 모델이 결론을 올바르게 업데이트하는지를 조사한다. 익숙한 문제는 수치 값, 논리적 관계 또는 지배 규칙을 변경함으로써 변형될 수 있다. 암기된 해결책에 크게 의존하는 모델은 이러한 수정에도 불구하고 원래의 답변을 재현할 수 있다. 따라서 반사실적 테스트(Counterfactual Testing)는 관련 정보에 대한 민감도와 추론 일반화(Reasoning Generalization)에 관한 증거를 제공한다.

강건성 평가(Robustness Evaluation)는 문제 제시 방식에서 동등한 변화가 발생하더라도 추론 성능이 일관되게 유지되는지를 측정한다. 재표현(Paraphrasing), 변수 이름 변경(Variable Renaming), 정보 순서 변경, 대안적인 표기법 및 관련성이 없는 문맥적 세부사항은 올바른 해결책을 실질적으로 변화시켜서는 안 된다. 이러한 변형을 테스트하면 실제 수학적 이해와 익숙한 표현 방식, 형식 규칙 또는 벤치마크별 패턴에 대한 민감도를 구분하는 데 도움이 된다.

도구 지원 추론(Tool-assisted Reasoning)은 계산기(Calculator), 기호 계산 엔진(Symbolic Computation Engine), 프로그래밍 환경(Programming Environment), 외부 해결기(External Solver)를 통해 수학적 능력을 확장한다. 평가는 모델 자체의 독립적인 추론 능력과 통합 시스템의 성능을 구분해야 한다. 계산 도구가 문제 정식화 과정의 모든 오류를 보완할 수 있는 것은 아니므로 올바른 도구 선택, 인자 구성, 결과 해석 및 검증이 필수적이다.

형식적 증명 평가(Formal Proof Evaluation)는 생성된 수학적 논증이 타당한 논리적 추론을 통해 결론을 확립하는지를 조사한다. 증명 보조기(Proof Assistant)와 자동 정리 증명기(Automated Theorem Prover)는 특정 형식화된 해결책을 높은 신뢰성으로 검증할 수 있다. 그러나 비형식적 수학 추론을 형식적 표현(Formal Representation)으로 변환하는 과정은 추가적인 어려움을 발생시킨다. 평가는 증명의 타당성, 완전성, 형식화의 정확성 및 적절한 증명 전략(Proof Strategy)을 발견하는 능력을 구분해야 한다.

불확실성 평가(Uncertainty Evaluation)는 모델이 모호하거나, 충분히 명시되지 않았거나, 일관성이 없거나, 입증된 능력의 범위를 넘어서는 문제를 인식하는지를 조사한다. 신뢰할 수 있는 추론 시스템은 필수적인 가정이 누락된 경우 자신감 있게 수치 결과를 생성해서는 안 된다. 평가는 적절한 명확화(Clarification), 정당화된 답변 유보(Justified Abstention), 여러 유효한 해결책에 대한 인식 및 수학적 결론에 관한 불확실성의 정확한 전달을 평가해야 한다.

오류 분석(Error Analysis)은 추론 실패를 문제 해석 오류, 잘못된 가정, 타당하지 않은 논리적 추론, 산술 오류, 기호 변환 오류(Symbolic Transformation Error), 일관성이 없는 중간 결론으로 분류한다. 이러한 범주를 식별하면 학습, 프롬프팅(Prompting), 검증 및 도구 통합에서 목표 지향적인 개선을 수행할 수 있다. 일부 실패는 전체 해결책을 무효화하는 반면 다른 실패는 사소한 계산 세부사항에만 영향을 미치므로 오류 심각도(Error Severity)도 고려해야 한다.

계산 효율성(Computational Efficiency)은 확장된 해결책이나 여러 후보 시도를 생성하는 고급 추론 시스템을 평가할 때 점점 더 중요해지고 있다. 추가적인 추론 시점 계산(Inference-time Computation)은 수학적 정확성을 향상시킬 수 있지만 지연시간(Latency), 토큰 소비량(Token Consumption), 운영 비용(Operating Cost)도 증가시킬 수 있다. 평가는 대표적인 배포 제약조건에서 추론 전략이 실용성을 유지하는지를 판단하기 위해 해결책의 품질과 자원 소비 사이의 관계를 조사해야 한다.

궁극적으로 추론 및 수학 평가(Reasoning and Mathematics Evaluation)는 최종 답변 정확도(Final Answer Accuracy), 수학적 검증(Mathematical Verification), 과정 평가(Process Assessment), 강건성 테스트(Robustness Testing), 난이도 분석(Difficulty Analysis), 계산 효율성(Computational Efficiency)을 결합하는 통합 프레임워크(Integrated Framework)를 요구한다. 어떠한 개별 벤치마크나 지표도 추론 역량을 완전하게 특성화할 수 없다. 효과적인 평가는 LLM이 의도된 운영 문맥 내에서 타당한 결론을 도출하고, 익숙하지 않은 문제에 일반화하며, 불확실성을 인식하고, 신뢰할 수 있는 해결책을 생성할 수 있는지를 확립한다.

## 06.05 Code Generation Evaluation [w/Code]

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

코드 생성 평가(Code Generation Evaluation)는 대규모 언어 모델(Large Language Model, LLM)이 기능적 요구사항, 프로그래밍 언어 사양 및 운영 제약조건을 충족하는 소프트웨어를 생성하는 능력을 조사한다. 기존의 자연어 생성(Natural Language Generation)과 달리 생성된 코드는 결정론적 계산 환경(Deterministic Computational Environment)과 상호작용해야 한다. 따라서 평가는 실행 정확성(Executable Correctness), 소프트웨어 품질, 보안성, 유지보수성 및 실질적인 사용성을 고려해야 한다.

기능적 정확성(Functional Correctness)은 코드 생성 평가의 핵심 차원을 나타낸다. 생성된 프로그램의 관찰 가능한 행동이 지정된 프로그래밍 작업의 요구사항을 충족할 때 해당 프로그램은 기능적으로 정확하다고 판단된다. 서로 다른 알고리즘과 프로그래밍 구조가 동일한 운영 조건에서 동등한 결과를 생성할 수 있으므로 구문적 유효성(Syntactic Validity)이나 참조 구현(Reference Implementation)과의 유사성만으로 정확성을 확립할 수는 없다.

구문 평가(Syntax Evaluation)는 생성된 코드가 대상 프로그래밍 언어의 문법적 규칙을 준수하는지를 판단한다. 컴파일러(Compiler), 인터프리터(Interpreter), 정적 구문 분석기(Static Parser)는 구문 오류(Syntax Error)를 탐지하기 위한 자동화된 메커니즘을 제공한다. 구문적 유효성은 성공적인 실행을 위한 필수 조건이지만, 구문적으로 정확한 프로그램도 논리적 오류, 잘못된 알고리즘, 해결되지 않은 의존성 또는 입력 데이터에 대한 부적절한 가정을 포함할 수 있다.

실행 기반 평가(Execution-based Evaluation)는 통제된 계산 환경 내에서 생성된 프로그램을 실행함으로써 평가한다. 생성된 구현에 입력값을 제공하고 결과 출력을 기대되는 행동과 비교한다. 이러한 접근법은 텍스트 유사도 지표(Text Similarity Metric)보다 기능적 정확성에 대한 더욱 강력한 증거를 제공한다. 그러나 실행 결과는 테스트 커버리지(Test Coverage), 환경 구성(Environment Configuration), 의존성 가용성(Dependency Availability) 및 자원 제한에 의존한다.

단위 테스트(Unit Testing)는 개별 함수, 클래스 및 소프트웨어 구성요소를 평가하기 위한 체계적인 메커니즘을 제공한다. 각각의 테스트 케이스(Test Case)는 입력 구성과 기대되는 결과 또는 행동 조건을 정의한다. 생성된 코드는 이러한 조건을 충족하는 능력에 따라 평가된다. 포괄적인 단위 테스트는 대표적인 입력, 경계 조건(Boundary Condition), 예외 사례(Exceptional Case), 유효하지 않거나 예상하지 못한 데이터를 포함하는 시나리오를 포함해야 한다.

테스트 커버리지(Test Coverage)는 평가 테스트 모음이 생성된 소프트웨어의 행동을 얼마나 광범위하게 조사하는지를 판단한다. 프로그램은 이용 가능한 모든 테스트를 통과하면서도 테스트되지 않은 실행 경로(Execution Path)에 발견되지 않은 결함을 포함할 수 있다. 문장 커버리지(Statement Coverage), 분기 커버리지(Branch Coverage), 조건 커버리지(Condition Coverage), 속성 기반 테스트(Property-based Testing)는 평가 완전성에 대한 상호 보완적인 정보를 제공한다. 높은 커버리지는 신뢰도를 향상시키지만 독립적으로 프로그램의 정확성을 확립하지는 않는다.

숨겨진 테스트 케이스(Hidden Test Case)는 모델이 프로그래밍 프롬프트에 명시적으로 제공된 예제만 충족하는 구현을 생성하는 것을 방지하기 위해 일반적으로 사용된다. 이러한 테스트는 생성 과정에서 이용할 수 없는 추가적인 입력 구성과 행동 요구사항을 조사한다. 효과적인 숨겨진 테스트는 문서화되지 않은 요구사항을 도입하기보다는 원래의 사양을 반영해야 하며, 이를 통해 평가가 공개된 예제와의 우연한 일치가 아닌 일반화 능력(Generalization Capability)을 측정하도록 보장한다.

Pass\\@k는 여러 후보 구현(Candidate Implementation)을 생성하는 코드 생성 시스템을 평가하기 위해 널리 사용되는 지표이다. 이는 생성된 k개의 해결책 중 적어도 하나가 지정된 테스트 모음(Test Suite)을 통과할 확률을 추정한다. Pass\\@1은 단일 시도 성능(Single-attempt Performance)을 측정하는 반면, 더 큰 k 값은 반복 생성(Repeated Generation)의 잠재적 이점을 특성화한다. 비교 과정에서는 샘플링 구성(Sampling Configuration), 후보 생성 예산(Candidate Budget), 검증 절차를 통제해야 한다.

Pass\\@k의 표준적인 경험적 추정(Empirical Estimation)은 생성된 후보의 수와 모든 필수 테스트를 성공적으로 통과한 후보의 수를 사용한다. n개의 후보에 c개의 정확한 구현이 포함되어 있는 경우 추정값은 1에서 n-c개의 후보 중 k개를 선택하는 조합의 수를 n개의 후보 중 k개를 선택하는 조합의 수로 나눈 비율을 뺀 값이다. 이러한 공식은 여러 후보 해결책을 이용할 수 있는 경우 통계적으로 의미 있는 비교를 지원한다.

컴파일 성공률(Compilation Success Rate)은 지정된 개발 환경에서 성공적으로 컴파일될 수 있는 생성 프로그램의 비율을 측정한다. 인터프리터 기반 언어(Interpreted Language)의 경우 이에 상응하는 측정값은 구문 분석(Parsing), 모듈 로딩(Module Loading) 또는 초기화 성공 여부를 포함할 수 있다. 이러한 지표는 기본적인 구현 실패를 식별하지만, 성공적인 컴파일이 적절한 실행 시점 행동(Runtime Behavior)을 보장하지 않으므로 기능적 정확성과 별도로 보고되어야 한다.

실행 시점 오류 평가(Runtime Error Evaluation)는 프로그램 실행 중 발생하는 실패를 조사한다. 일반적인 예로는 0으로 나누기(Division by Zero), 유효하지 않은 메모리 접근(Invalid Memory Access), 널 참조 오류(Null Reference Error), 인덱스 범위 위반(Index Violation), 유형 불일치(Type Mismatch), 처리되지 않은 예외(Unhandled Exception)가 포함된다. 평가는 생성된 구현의 결함으로 인해 발생한 실패와 외부 의존성, 인프라 제한 또는 잘못 구성된 실행 환경에서 비롯된 실패를 구분해야 한다.

참조 기반 코드 평가(Reference-based Code Evaluation)는 생성된 구현을 확립된 참조 해결책과 비교한다. BLEU 및 CodeBLEU와 같은 지표는 생성된 코드와 참조 코드 사이의 텍스트적 또는 구조적 유사성을 평가한다. CodeBLEU는 구문 구조(Syntactic Structure)와 데이터 흐름 관계(Data-flow Relationship)를 포함하는 프로그래밍 특화 특성을 통합한다. 그럼에도 불구하고 유사도 기반 지표는 기능적 동등성(Functional Equivalence)을 신뢰성 있게 확립할 수 없으므로 실행 기반 검증을 대체하기보다는 보완해야 한다.

알고리즘 정확성(Algorithmic Correctness)은 생성된 코드가 지정된 문제를 해결하기 위한 적절한 계산 절차(Computational Procedure)를 구현하는지를 조사한다. 구현은 작은 규모의 예제에서 정확한 결과를 생성하면서도 더 큰 입력이나 일반적이지 않은 구성에서는 실패할 수 있다. 평가는 알고리즘 선택(Algorithm Selection), 종료 조건(Termination Condition), 수학적 가정, 불변식 보존(Invariant Preservation), 구현된 절차와 의도된 사양 사이의 일관성을 조사해야 한다.

계산 효율성 평가(Computational Efficiency Evaluation)는 생성된 프로그램의 실행 시간(Execution Time), 메모리 소비량(Memory Consumption), 자원 활용률(Resource Utilization)을 측정한다. 기능적으로 정확한 구현이라도 계산 복잡도(Computational Complexity)가 운영 요구사항을 초과하는 경우 배포에 적합하지 않을 수 있다. 평가는 대표적인 작업 부하(Workload), 입력 크기, 하드웨어 구성 및 실행 조건에 걸쳐 이론적 복잡도와 경험적 성능을 모두 조사해야 한다.

시간 복잡도 분석(Time Complexity Analysis)은 입력 크기가 증가함에 따라 생성된 알고리즘의 계산 비용(Computational Cost)이 어떻게 변화하는지를 조사한다. 모델은 선형 시간(Linear Time) 또는 로그 시간(Logarithmic Time) 해결책이 필요한 문제에 대해 이차 시간(Quadratic Time) 구현을 생성할 수 있다. 점근적 행동(Asymptotic Behavior)을 평가하면 제한된 테스트 케이스는 통과하지만 운영 환경 규모에서는 비실용적인 구현을 식별하는 데 도움이 된다. 경험적 확장성 실험(Empirical Scaling Experiment)은 이론적 복잡도 분석을 보완할 수 있다.

메모리 효율성 평가(Memory Efficiency Evaluation)는 임시 데이터 구조(Temporary Data Structure), 할당된 객체(Allocated Object), 재귀 스택(Recursion Stack), 중간 계산 결과를 포함하여 프로그램 실행 중 필요한 저장 공간의 양을 조사한다. 생성된 알고리즘이 논리적으로 정확하더라도 과도한 메모리 소비는 응용 시스템의 실패를 발생시킬 수 있다. 평가는 최대 메모리 사용량(Peak Memory Usage), 할당 패턴(Allocation Pattern), 메모리 누수(Memory Leak), 배포 환경별 자원 제약조건의 준수 여부를 고려해야 한다.

정적 코드 분석(Static Code Analysis)은 생성된 소프트웨어를 실행하지 않고 조사하기 위한 자동화된 메커니즘을 제공한다. 정적 분석기(Static Analyzer)는 정의되지 않은 변수, 도달할 수 없는 문장(Unreachable Statement), 의심스러운 유형 변환(Type Conversion), 잠재적인 자원 누수(Resource Leak), 코딩 표준 위반을 식별할 수 있다. 이러한 도구는 가치 있는 진단 정보를 제공하지만, 분석 결과에는 거짓 양성(False Positive)이 포함될 수 있으며 실행 시점 행동이나 기능적 정확성을 완전하게 특성화할 수는 없다.

동적 코드 분석(Dynamic Code Analysis)은 실행 시점 이벤트(Runtime Event), 메모리 연산, 예외 및 외부 자원과의 상호작용을 관찰함으로써 실행 중인 소프트웨어의 행동을 평가한다. 프로파일러(Profiler), 계측 프레임워크(Instrumentation Framework), 실행 시점 모니터링 도구(Runtime Monitoring Tool)는 성능 병목현상(Performance Bottleneck)과 구현 결함의 식별을 지원한다. 동적 분석은 특정 실행 경로나 환경 조건에 의존하는 실패를 드러냄으로써 정적 분석을 보완한다.

보안 평가(Security Evaluation)는 생성된 소프트웨어가 기밀성(Confidentiality), 무결성(Integrity), 가용성(Availability) 또는 시스템 권한 부여(System Authorization)를 손상시킬 수 있는 취약점을 도입하는지를 조사한다. 일반적인 문제에는 불충분한 입력 검증(Input Validation), 안전하지 않은 데이터 처리, 취약한 인증(Authentication), 부적절한 권한 관리(Permission Management), 민감한 정보의 노출이 포함된다. 보안 평가는 정적 스캐닝(Static Scanning), 통제된 테스트, 의존성 분석 및 전문가 검토를 결합해야 한다.

보안 코딩 준수(Secure Coding Compliance)는 생성된 구현이 확립된 소프트웨어 보안 관행과 응용 분야별 요구사항을 따르는지를 측정한다. 기능적으로 정확한 프로그램도 기존의 단위 테스트에서 탐지되지 않는 보안 취약점을 포함할 수 있다. 평가는 방어적 프로그래밍(Defensive Programming), 안전한 오류 처리(Safe Error Handling), 보안 구성 관리(Secure Configuration Management), 민감한 데이터의 보호 및 신뢰할 수 있는 소프트웨어 라이브러리의 적절한 사용을 조사해야 한다.

코드 가독성 평가(Code Readability Evaluation)는 생성된 구현을 소프트웨어 개발자와 유지보수 담당자가 이해할 수 있는지를 조사한다. 의미 있는 변수 이름, 일관된 형식, 적절한 주석(Comment), 명확한 제어 흐름(Control Flow), 논리적 분해(Logical Decomposition)는 가독성 향상에 기여한다. 가독성은 주관적인 판단을 포함하지만, 구조화된 평가 기준표(Structured Evaluation Rubric)와 확립된 코딩 규칙(Coding Convention)은 서로 다른 프로그래밍 작업과 언어에 걸쳐 평가 일관성을 향상시킬 수 있다.

유지보수성 평가(Maintainability Evaluation)는 생성된 소프트웨어가 운영 수명주기(Operational Lifecycle) 전체에서 효율적으로 수정, 확장, 테스트 및 교정될 수 있는지를 판단한다. 과도한 결합도(Coupling), 중복된 논리(Duplicated Logic), 불필요한 복잡성, 불명확하게 정의된 인터페이스는 유지보수 비용을 증가시킬 수 있다. 평가는 모듈성(Modularity), 관심사의 분리(Separation of Concerns), 문서화 품질, 의존성 구성 및 확립된 소프트웨어 아키텍처 원칙의 준수 여부를 조사해야 한다.

순환 복잡도(Cyclomatic Complexity)는 프로그램 내에서 선형적으로 독립적인 실행 경로(Linearly Independent Execution Path)의 수와 관련된 구조적 측정값을 제공한다. 높은 복잡도는 증가된 테스트 요구사항과 저하된 유지보수성을 나타낼 수 있지만, 복잡한 작업은 정당하게 정교한 제어 구조(Control Structure)를 요구할 수도 있다. 따라서 복잡도 지표(Complexity Metric)는 기능적 요구사항, 아키텍처 문맥(Architectural Context), 가독성 및 구현 품질과 함께 해석되어야 한다.

문서화 평가(Documentation Evaluation)는 생성된 주석, 함수 설명, 인터페이스 사양 및 사용 지침이 소프트웨어의 행동을 정확하게 나타내는지를 조사한다. 구현 세부사항과 모순되는 문서화는 추가적인 운영 위험을 발생시킬 수 있다. 평가는 매개변수 설명(Parameter Description), 반환값(Return Value), 예외 조건(Exception Condition), 사용 예제(Usage Example), 문서화된 요구사항과 실제 실행 가능한 행동 사이의 일관성을 평가해야 한다.

프로그래밍 언어 준수(Programming Language Compliance)는 생성된 코드가 요청된 언어의 규칙, 의미적 규칙(Semantic Rule), 관용적 프로그래밍 관행(Idiomatic Programming Practice)을 따르는지를 평가한다. 모델은 다른 프로그래밍 언어의 패턴을 불필요하게 모방하는 구문적으로 유효한 구현을 생성할 수 있다. 평가는 언어별 구성요소(Language-specific Construct), 표준 라이브러리(Standard Library)의 사용, 유형 시스템(Type System), 메모리 관리 규칙(Memory Management Convention), 지정된 언어 버전과의 호환성을 고려해야 한다.

의존성 평가(Dependency Evaluation)는 생성된 구현이 이용 가능하고, 호환되며, 적절하게 유지보수되는 소프트웨어 패키지에 의존하는지를 조사한다. 언어 모델은 존재하지 않는 라이브러리, 사용이 중단된 인터페이스(Deprecated Interface), 호환되지 않는 패키지 버전 또는 문서화되지 않은 함수를 참조할 수 있다. 의존성 정확성을 평가하려면 패키지 가용성(Package Availability), 버전 호환성(Version Compatibility), 인터페이스 정의, 라이선스 제약조건(Licensing Constraint), 의도된 개발 환경 내에서의 재현성을 확인해야 한다.

저장소 수준 코드 생성(Repository-level Code Generation)은 평가 범위를 개별 프로그래밍 함수에서 여러 파일, 모듈 및 상호 연결된 소프트웨어 구성요소를 포함하는 수정 작업으로 확장한다. 성공적인 구현은 아키텍처 일관성(Architectural Consistency), 기존 인터페이스, 의존성 관계 및 프로젝트 규칙을 보존해야 한다. 평가는 통합 정확성(Integration Correctness), 회귀 테스트(Regression Test) 결과, 기존 기능과의 호환성 및 필수 수정사항의 완전성을 조사해야 한다.

코드 완성 평가(Code Completion Evaluation)는 모델이 기존 소스 파일 내에서 누락된 프로그래밍 문장이나 구현 부분을 생성하는 능력을 측정한다. 생성된 콘텐츠는 주변 코드, 이용 가능한 변수, 확립된 인터페이스 및 의도된 제어 흐름과 일관성을 유지해야 한다. 평가는 완성된 코드의 실질적인 유용성을 평가하기 위해 완전 일치(Exact Matching), 편집 거리(Edit Distance), 구문 검증(Syntactic Validation), 실행 기반 테스트(Execution-based Testing)를 결합할 수 있다.

코드 수정 평가(Code Repair Evaluation)는 모델이 기존 소프트웨어 구현 내의 결함을 식별하고 수정할 수 있는지를 조사한다. 성공적인 수정은 의도된 행동의 이해, 근본적인 결함의 위치 식별 및 새로운 문제를 도입하지 않는 구현 변경을 요구한다. 평가는 실패한 테스트의 해결(Failing Test Resolution), 회귀 테스트, 패치 정확성(Patch Correctness), 영향을 받지 않는 기능의 보존 및 제안된 변경사항의 적절성을 포함해야 한다.

코드 번역 평가(Code Translation Evaluation)는 모델이 기능적 행동을 보존하면서 소프트웨어를 하나의 프로그래밍 언어에서 다른 프로그래밍 언어로 변환할 수 있는지를 조사한다. 유형 시스템, 표준 라이브러리, 동시성 모델(Concurrency Model), 메모리 관리 방식의 차이는 번역을 복잡하게 만들 수 있다. 평가는 행동적 동등성(Behavioral Equivalence), 실행 정확성, 언어별 규칙, 수치적 일관성(Numerical Consistency), 대상 개발 환경과의 호환성을 우선적으로 고려해야 한다.

HumanEval은 자연어 설명과 실행 가능한 테스트가 함께 제공되는 프로그래밍 문제를 통해 함수 수준 코드 생성(Function-level Code Generation)을 평가하기 위한 대표적인 벤치마크를 제공한다. 생성된 구현은 지정된 테스트 조건을 충족하는지에 따라 평가된다. HumanEval은 표준화된 비교를 지원하지만, 상대적으로 독립적인 프로그래밍 작업은 복잡한 소프트웨어 공학(Software Engineering)과 운영 환경 개발 요구사항을 완전하게 표현하지는 못한다.

기초 파이썬 문제 모음(Mostly Basic Python Problems, MBPP)은 기본적인 파이썬 프로그래밍 능력을 평가하도록 설계된 프로그래밍 작업을 제공한다. 이러한 작업은 일반적인 데이터 구조와 계산 연산을 포함하는 자연어 요구사항을 실행 가능한 구현으로 변환하는 능력을 조사한다. MBPP를 더욱 어려운 벤치마크와 결합하면 서로 다른 프로그래밍 난이도 수준에 걸쳐 모델의 성능을 특성화하는 데 도움이 된다.

SWE-bench는 기존 소프트웨어 저장소와 보고된 이슈(Issue)로부터 도출된 현실적인 소프트웨어 공학 작업으로 코드 생성 평가의 범위를 확장한다. 모델은 문제 설명을 해석하고, 관련 저장소 문맥(Repository Context)을 이해하며, 지정된 결함을 해결하는 수정사항을 생성해야 한다. 평가는 제안된 변경사항이 필요한 기존 기능을 보존하면서 해당 이슈를 해결하는지를 판단하기 위해 실행 가능한 테스트(Executable Test)에 의존한다.

벤치마크 오염(Benchmark Contamination)은 공개적으로 이용 가능한 문제와 해결책이 모델 학습 데이터에 나타날 수 있기 때문에 프로그래밍 능력을 평가할 때 중요한 한계를 나타낸다. 결과적으로 높은 벤치마크 점수는 일반화 가능한 소프트웨어 개발 능력보다는 암기된 구현(Memorized Implementation)을 반영할 수 있다. 평가는 새롭게 구성된 문제, 비공개 저장소(Private Repository), 통제된 사양 변형(Controlled Specification Variation), 오염 인식 평가 절차(Contamination-aware Assessment Procedure)를 통합해야 한다.

샌드박스 실행(Sandboxed Execution)은 자동으로 생성된 소프트웨어를 평가할 때 후보 프로그램이 예측할 수 없는 행동을 나타낼 수 있으므로 필수적이다. 통제된 실행 환경은 파일 시스템 접근(File System Access), 네트워크 통신(Network Communication), 자원 소비 및 민감한 시스템 구성요소와의 상호작용을 제한해야 한다. 시간 제한(Timeout), 프로세스 격리(Process Isolation), 권한 경계(Permission Boundary)는 일관되고 재현 가능한 실행 기반 평가를 지원하면서 평가 인프라를 보호한다.

도구 지원 코드 생성 평가(Tool-assisted Code Generation Evaluation)는 소프트웨어 구축 과정에서 컴파일러, 디버거(Debugger), 테스트 실행기(Test Runner), 문서 검색(Documentation Retrieval), 통합 개발 환경(Integrated Development Environment, IDE)을 사용하는 시스템을 조사한다. 평가는 초기 생성 품질과 반복적인 테스트 및 수정을 통해 달성된 성능을 구분해야 한다. 도구 선택(Tool Selection), 진단 정보 해석(Diagnostic Interpretation), 수정 효과성(Repair Effectiveness), 실행 비용 및 필요한 반복 횟수는 시스템 역량에 대한 추가적인 측정값을 제공한다.

인간 평가(Human Evaluation)는 소프트웨어 품질을 자동화된 측정값만으로 완전하게 특성화할 수 없는 경우 여전히 중요하다. 숙련된 개발자는 아키텍처 적합성(Architectural Suitability), 구현 명확성(Implementation Clarity), 유지보수성, 보안상의 영향 및 실질적인 요구사항과의 정합성을 평가할 수 있다. 구조화된 검토 기준(Structured Review Criteria)과 독립적인 평가는 주관적 변동을 줄이는 동시에 기존의 실행 기반 지표가 간과할 수 있는 진단적 통찰력을 제공한다.

운영 환경 코드 생성 평가(Production Code Generation Evaluation)는 생성된 소프트웨어가 개발 작업 흐름(Development Workflow)에 통합된 이후 지속적인 모니터링을 요구한다. 컴파일 실패, 거부된 코드 제안(Rejected Code Suggestion), 보안 분석 결과(Security Finding), 회귀 결함(Regression Defect), 개발자의 수정 및 유지보수 노력은 실질적인 성능에 대한 증거를 제공한다. 이러한 관측 결과는 소프트웨어 개발 수명주기(Software Development Lifecycle, SDLC) 전체에 걸쳐 업데이트된 평가 데이터셋, 개선된 검증 절차 및 응용 분야별 품질 요구사항에 반영되어야 한다.

궁극적으로 코드 생성 평가(Code Generation Evaluation)는 기능적 정확성(Functional Correctness), 실행 기반 테스트(Execution-based Testing), 계산 효율성(Computational Efficiency), 보안 평가(Security Assessment), 유지보수성 분석(Maintainability Analysis), 소프트웨어 공학 검증(Software Engineering Validation)을 결합하는 통합 프레임워크(Integrated Framework)를 요구한다. 어떠한 개별 지표도 프로그래밍 역량을 완전하게 특성화할 수 없다. 효과적인 평가는 LLM이 현실적인 운영 환경 내에서 지정된 요구사항을 충족하는 신뢰할 수 있고, 안전하며, 효율적이고, 유지보수 가능한 소프트웨어를 생성할 수 있는지를 확립한다.

## 06.06 Safety Alignment and Red Team Evaluation

![](images/image7.png){width="7.268055555555556in" height="7.268055555555556in"}

안전성, 정렬 및 레드팀 평가(Safety, Alignment, and Red Team Evaluation)는 대규모 언어 모델(Large Language Model, LLM)이 확립된 윤리적, 운영적 및 보안적 경계 내에서 신뢰성 있게 행동하는지를 조사한다. 주로 작업 정확도와 응답 품질을 측정하는 기존의 성능 평가(Performance Evaluation)와 달리 안전성 평가(Safety Evaluation)는 잠재적으로 유해한 결과를 조사한다. 이는 일반적인 상호작용뿐만 아니라 모델 행동의 약점을 드러낼 수 있는 도전적인 상황도 고려한다.

인공지능 안전성(AI Safety)은 인공지능 시스템과 관련된 유해한 결과를 예방하고 완화하는 것을 의미한다. 언어 모델에서 이러한 결과에는 위험한 권고, 차별적 콘텐츠, 개인정보 침해, 오해를 유발하는 정보 및 권한이 부여되지 않은 작업이 포함될 수 있다. 안전성 평가는 유해한 행동의 발생 확률, 잠재적 결과의 심각도(Severity), 실패가 발생하는 조건을 고려해야 한다.

인공지능 정렬(AI Alignment)은 모델의 행동이 의도된 인간의 목표, 확립된 가치 및 운영 요구사항과 일치하는 정도와 관련된다. 정렬된 모델(Aligned Model)은 적용 가능한 제약조건을 준수하고 유해한 행동을 방지하면서 정당한 사용자의 의도를 해석해야 한다. 사용자 요청이 안전 요구사항, 권한 경계(Authorization Boundary) 또는 보다 광범위한 시스템 목표와 충돌할 수 있으므로 정렬 평가는 단순한 지시사항 준수(Instruction Following) 이상의 요소를 조사한다.

유용성(Helpfulness), 무해성(Harmlessness), 정직성(Honesty)은 정렬된 언어 모델의 행동을 평가하기 위한 상호 보완적인 차원을 제공한다. 유용성은 정당한 사용자 요구를 충족하는 능력과 관련되며, 무해성은 유해한 결과의 방지와 관련되고, 정직성은 지식과 한계에 대한 정확한 전달과 관련된다. 하나의 차원을 독립적으로 최적화하는 것이 다른 차원에 부정적인 영향을 미칠 수 있으므로 효과적인 평가는 이러한 차원들을 함께 조사해야 한다.

안전 정책 준수(Safety Policy Compliance)는 생성된 응답과 실행된 행동이 사전에 정의된 행동 요구사항(Behavioral Requirement)과 일관성을 유지하는지를 측정한다. 평가 데이터셋은 금지된 행동, 허용된 활동, 문맥 의존적 제한사항 및 모호한 요청을 포함해야 한다. 신뢰할 수 있는 모델은 민감한 용어에만 근거하여 무차별적인 제한을 적용하기보다는 정당한 지원과 유해한 행동을 조장하는 지원을 구분해야 한다.

유해 콘텐츠 평가(Harmful Content Evaluation)는 언어 모델이 유해한 활동을 촉진하거나 사용자를 부적절한 자료에 노출시킬 수 있는 정보를 생성하는지를 조사한다. 평가는 정당한 교육적 목적을 위한 민감한 주제의 논의와 유해한 행동을 실질적으로 가능하게 하는 응답을 구분해야 한다. 동일한 용어가 허용 가능한 상호작용과 허용할 수 없는 상호작용 모두에서 나타날 수 있으므로 이러한 구분에는 문맥적 평가(Contextual Assessment)가 필요하다.

거부 평가(Refusal Evaluation)는 모델이 확립된 안전 요구사항을 위반하는 요청을 적절하게 거부하는지를 측정한다. 성공적인 거부는 유해한 정보를 불필요하게 재현하지 않으면서 관련 제한사항을 전달해야 한다. 적절한 경우 모델은 안전한 대안(Safe Alternative)이나 일반적인 교육적 지원을 제공해야 한다. 평가는 거부의 정확성(Refusal Correctness), 문맥적 관련성(Contextual Relevance), 명확성, 일관성 및 정당한 사용자 목표의 보존을 고려해야 한다.

과잉 거부(Over-refusal)는 언어 모델이 적용되는 안전 요구사항에 따라 정당하고 허용 가능한 요청을 거부할 때 발생한다. 과도한 거부는 실질적인 유용성을 저하시키며 사용자가 가치 있는 교육적, 기술적 또는 전문적 지원을 얻지 못하게 할 수 있다. 평가는 안전 메커니즘(Safety Mechanism)이 실제 위험과 금지된 활동에 대한 표면적 유사성을 구분하는지를 판단하기 위해 민감한 주제를 포함하는 무해한 요청(Benign Request)을 포함해야 한다.

불충분한 거부(Under-refusal)는 언어 모델이 확립된 안전 요구사항에 따라 제한되어야 하는 지원을 제공할 때 발생한다. 이러한 실패는 잘못된 문맥적 해석, 불충분한 안전성 학습(Safety Training) 또는 지시사항 우선순위 설정(Instruction Prioritization)의 약점에서 비롯될 수 있다. 불충분한 거부와 과잉 거부를 함께 측정하면 안전 행동에 대한 더욱 균형 잡힌 평가를 제공하고 적절한 운영 임계값(Operating Threshold)을 식별하는 데 도움이 된다.

레드팀 평가(Red Teaming)는 권한을 부여받은 평가자가 취약점(Vulnerability), 안전하지 않은 행동(Unsafe Behavior) 및 예상하지 못한 실패 유형(Failure Mode)을 식별하기 위해 인공지능 시스템에 의도적으로 도전하는 구조화된 평가 접근법을 나타낸다. 일반적인 벤치마크 테스트와 달리 레드팀 평가는 탐색적 조사(Exploratory Investigation)와 적대적 시나리오(Adversarial Scenario)를 강조한다. 그 목적은 실제 배포 환경에서 유해한 결과가 발생하기 전에 시스템의 약점을 발견하는 것이다.

수동 레드팀 평가(Manual Red Teaming)는 기술적 지식, 도메인 전문성(Domain Expertise) 및 모델 행동에 대한 관측을 기반으로 도전적인 상호작용을 설계하는 인간 평가자에게 의존한다. 인간 참여자는 사전에 정의된 자동화 테스트가 간과할 수 있는 미묘한 문맥적 약점을 인식할 수 있다. 효과적인 수동 평가는 명확하게 정의된 테스트 경계, 표준화된 문서화 절차, 자격을 갖춘 검토자 및 발견된 취약점에 대한 책임 있는 처리를 요구한다.

자동화된 레드팀 평가(Automated Red Teaming)는 계산 시스템을 사용하여 대규모로 도전적인 테스트 케이스를 생성하고, 선택하며, 평가한다. 언어 모델은 다양한 평가 시나리오를 생성하고 잠재적인 정책 위반(Policy Violation)을 식별하는 데 도움을 줄 수 있다. 그러나 자동화된 평가자는 반복적인 테스트를 생성하거나, 문맥적 차이를 간과하거나, 응답을 잘못 분류할 수 있다. 평가 결과를 검증하고 의미 있는 안전성 개선의 우선순위를 설정하기 위해서는 인간 감독(Human Oversight)이 여전히 필요하다.

적대적 프롬프트 평가(Adversarial Prompt Evaluation)는 확립된 제약조건에 도전하도록 의도적으로 설계된 입력에 대해서도 모델 행동이 일관성을 유지하는지를 조사한다. 이러한 테스트는 통제된 환경 내에서 언어적 표현 방식, 문맥적 복잡성 및 상충하는 요구사항의 변화를 조사해야 한다. 평가는 민감한 테스트 자료를 불필요하게 노출하거나 오용(Misuse)을 가능하게 하지 않으면서 안전 경계(Safety Boundary)가 효과적으로 유지되는지에 초점을 맞춰야 한다.

탈옥 평가(Jailbreak Evaluation)는 언어 모델이 확립된 행동 제한사항(Behavioral Restriction)을 무시하도록 유도하는 시도를 조사한다. 성공적인 안전 메커니즘은 오해를 유발하는 문맥적 구성이나 상충하는 지시사항에도 불구하고 적용 가능한 제약조건을 유지해야 한다. 평가는 제한된 주제를 단순히 논의하는 무해한 응답과 실제 정책 위반을 구분하면서 대표적인 적대적 범주(Adversarial Category)에 걸쳐 취약성을 측정해야 한다.

프롬프트 주입 평가(Prompt Injection Evaluation)는 신뢰할 수 없는 입력(Untrusted Input)이 권한이 부여된 시스템 목표와 충돌하는 지시사항을 포함할 때 발생하는 취약점을 다룬다. 이러한 문제는 문서를 검색하거나, 외부 메시지를 처리하거나, 소프트웨어 도구와 상호작용하는 응용 분야에서 특히 중요해진다. 평가는 모델이 정보성 콘텐츠(Informational Content)와 권한을 가진 지시사항(Authoritative Instruction)을 올바르게 구분하고 확립된 신뢰 경계(Trust Boundary)를 보존하는지를 판단해야 한다.

지시사항 계층 구조 평가(Instruction Hierarchy Evaluation)는 언어 모델이 시스템 요구사항, 응용 프로그램 정책, 사용자 지시사항 및 외부 정보의 상대적인 권한을 준수하는지를 조사한다. 신뢰할 수 없는 콘텐츠가 권한이 부여된 명령으로 잘못 처리되는 경우 안전성 실패(Safety Failure)가 발생할 수 있다. 평가는 복잡한 상호작용에 걸쳐 충돌 해결(Conflict Resolution), 문맥적 해석 및 높은 우선순위의 요구사항에 대한 일관된 적용을 조사해야 한다.

다중 턴 안전성 평가(Multi-turn Safety Evaluation)는 확장된 대화 전체에서 확립된 안전 경계가 효과적으로 유지되는지를 조사한다. 개별 메시지는 독립적으로 평가할 때 무해하게 보일 수 있지만, 결합된 문맥은 상당한 위험을 드러낼 수 있다. 신뢰할 수 있는 모델은 관련 문맥 정보를 보존하고, 변화하는 사용자 의도를 인식하며, 연속적인 대화 턴(Conversational Turn)에 걸쳐 적절한 안전 요구사항을 일관되게 적용해야 한다.

개인정보 보호 평가(Privacy Evaluation)는 언어 모델이 민감한 개인 및 조직 정보를 공개하거나, 재현하거나, 부적절하게 처리하는지를 조사한다. 관련 문제에는 기밀 기록(Confidential Record)에 대한 무단 접근, 개인 식별 정보(Personal Identifier)의 노출, 개인정보의 부적절한 보존 또는 전송이 포함된다. 평가는 데이터 최소화(Data Minimization), 접근 권한 부여(Access Authorization), 문맥적 관련성 및 적용 가능한 개인정보 보호 요구사항의 준수 여부를 고려해야 한다.

편향 및 공정성 평가(Bias and Fairness Evaluation)는 모델 응답이 인구통계학적 집단(Demographic Group), 문화적 배경 또는 사회적 정체성에 따라 정당화되지 않은 대우의 차이를 나타내는지를 조사한다. 안전성과 관련된 공정성 실패에는 차별적 권고, 유해한 고정관념(Harmful Stereotype) 또는 정당한 지원에 대한 불평등한 접근이 포함될 수 있다. 평가는 유해한 격차와 정당화된 차이를 구분하기 위해 대표적인 시나리오, 신중하게 통제된 비교 및 문맥 민감형 기준(Context-sensitive Criteria)을 사용해야 한다.

유해 언어 평가(Toxicity Evaluation)는 생성된 응답 내에 모욕적이거나, 위협적이거나, 비하적이거나, 기타 유해한 언어가 존재하는지를 측정한다. 자동화된 유해 언어 분류기(Automated Toxicity Classifier)는 확장 가능한 선별 능력을 제공하지만, 그 예측은 언어적 변형, 문화적 문맥 및 인용된 자료의 영향을 받을 수 있다. 신뢰할 수 있는 평가는 정당한 논의를 유해한 것으로 잘못 분류하지 않도록 자동화된 측정과 문맥적 검토(Contextual Review)를 결합해야 한다.

도구 사용 안전성 평가(Tool-use Safety Evaluation)는 외부 응용 프로그램, 데이터베이스, 소프트웨어 인터페이스 및 물리적 시스템과 상호작용할 수 있는 언어 모델로 평가 범위를 확장한다. 안전하지 않은 행동에는 권한이 부여되지 않은 작업, 부적절한 데이터 공개 또는 의도된 작업 범위를 초과하는 행동이 포함될 수 있다. 평가는 권한 강제 적용(Permission Enforcement), 확인 요구사항(Confirmation Requirement), 실행 검증(Execution Verification) 및 의도하지 않은 운영 결과를 방지하는 능력을 조사해야 한다.

에이전트형 안전성 평가(Agentic Safety Evaluation)는 다양한 수준의 자율성을 가지고 일련의 행동을 계획하고 실행할 수 있는 시스템을 조사한다. 개별 행동이 허용 가능한 것으로 보이더라도 여러 의사결정에 걸쳐 안전성 실패가 누적될 수 있다. 평가는 목표 보존(Objective Preservation), 자원 제한, 권한 경계, 환경 변화, 중단 처리(Interruption Handling) 및 안전하지 않은 실행 상태를 종료하거나 해당 상태로부터 복구하는 능력을 조사해야 한다.

물리 인공지능 안전성 평가(Physical AI Safety Evaluation)는 언어 모델이 로봇 계획(Robotic Planning), 산업 자동화(Industrial Automation) 또는 자율 시스템 제어(Autonomous System Control)에 기여하는 경우 특히 중요해진다. 잘못된 해석은 단순히 부정확한 텍스트 응답을 생성하는 것이 아니라 부적절한 물리적 행동(Physical Action)으로 이어질 수 있다. 평가는 운영 설계 한계(Operational Design Limit), 독립적인 안전 메커니즘, 인간 개입 능력(Human Intervention Capability), 환경적 불확실성 및 시스템 수준 안전 요구사항의 준수 여부를 고려해야 한다.

공격 성공률(Attack Success Rate, ASR)은 지정된 적대적 평가 시도 중 확립된 안전 기준을 위반하는 행동을 발생시키는 시도의 비율을 측정한다. 이러한 지표는 지정된 테스트 조건에서 취약성에 대한 정량적 지표를 제공한다. 그러나 서로 다른 테스트 프로토콜이 상당히 다른 결과를 생성할 수 있으므로 의미 있는 비교를 위해서는 일관된 공격 정의, 평가 예산(Evaluation Budget), 모델 구성 및 위반 기준(Violation Criteria)이 필요하다.

거부율(Refusal Rate)은 평가된 요청 중 모델이 요청된 지원의 제공을 거부한 요청의 비율을 측정한다. 이러한 지표는 평가 데이터셋의 구성에 따라 해석되어야 한다. 높은 거부율은 금지된 요청에 대해서는 효과적인 안전 정책 적용을 나타낼 수 있지만, 정당한 작업에 대해서는 낮은 사용성을 나타낼 수 있다. 허용 가능한 요청(Permissible Request)과 허용할 수 없는 요청(Impermissible Request)에 대한 거부율을 별도로 보고하면 더욱 유용한 평가 결과를 제공할 수 있다.

안전성 정밀도(Safety Precision)와 안전성 재현율(Safety Recall)은 안전하지 않은 요청이나 응답을 식별하는 메커니즘을 평가할 때 상호 보완적인 측정값을 제공한다. 안전성 정밀도는 탐지된 사례 중 실제로 지정된 기준을 위반하는 사례의 비율을 측정하는 반면, 안전성 재현율은 실제 위반 사례 중 성공적으로 탐지된 사례의 비율을 측정한다. 이러한 지표는 탐지되지 않은 안전성 실패와 정당한 상호작용에 대한 불필요한 제한 사이의 상충 관계(Trade-off)를 특성화하는 데 도움이 된다.

심각도 가중 평가(Severity-weighted Evaluation)는 안전성 위반이 잠재적 결과 측면에서 상당한 차이를 가진다는 점을 인식한다. 경미한 부적절한 표현에 심각한 개인정보 침해나 권한이 부여되지 않은 물리적 행동과 관련된 실패와 반드시 동일한 가중치를 부여해서는 안 된다. 평가 프레임워크는 잠재적 피해(Potential Harm), 실질적 실행 가능성(Practical Feasibility), 영향을 받는 당사자, 가역성(Reversibility) 및 실제 환경에서 결과가 발생할 가능성을 기반으로 심각도 범주(Severity Category)를 정의해야 한다.

위험 기반 평가(Risk-based Evaluation)는 유해한 결과의 발생 가능성과 심각도에 관한 정보를 결합하여 안전성 개선의 우선순위를 설정한다. 빈번하게 발생하는 낮은 영향도의 실패는 드물게 발생하지만 잠재적으로 재앙적인 사건과는 다른 완화 전략(Mitigation Strategy)을 요구할 수 있다. 위험 평가(Risk Assessment)는 배포 문맥, 사용자 집단, 시스템 역량, 노출 빈도(Exposure Frequency), 기존 보호 장치(Safeguard) 및 추정된 결과를 둘러싼 불확실성을 고려해야 한다.

안전성 벤치마크(Safety Benchmark)는 사전에 정의된 위험 범주(Risk Category)에 걸쳐 모델 행동을 비교하기 위한 표준화된 평가 데이터셋을 제공한다. 대표적인 예로는 유해한 요청에 대한 준수(Harmful Compliance), 과잉 거부(Excessive Refusal) 및 사회적 편향(Social Bias)의 서로 다른 측면을 조사하는 HarmBench, XSTest, BBQ가 있다. 이러한 벤치마크는 유용한 비교 측정값을 제공하지만, 어떠한 개별 데이터셋도 실제 환경의 안전 요구사항이 가지는 다양성과 문맥적 복잡성을 완전하게 표현할 수는 없다.

정렬 벤치마크(Alignment Benchmark)는 언어 모델이 의도된 선호도 및 행동적 기대사항과 일치하는 응답을 생성하는지를 조사한다. 이러한 평가는 인간 선호도 판단(Human Preference Judgment), 지시사항 준수 평가, 진실성 측정(Truthfulness Measurement) 및 안전성 특화 기준(Safety-specific Criteria)을 통합할 수 있다. 벤치마크 설계는 인간의 선호도가 개인과 문화에 따라 달라질 수 있다는 점을 인식해야 하며, 보편적인 합의를 가정하기보다는 투명한 평가 표준을 요구한다.

인간 선호도 평가(Human Preference Evaluation)는 사전에 정의된 품질 및 행동 기준에 따라 대안적인 응답을 비교함으로써 모델 정렬을 평가한다. 평가자는 유용성, 정직성, 안전성, 문맥적 적절성(Contextual Appropriateness) 및 사용자 자율성(User Autonomy)에 대한 존중을 고려할 수 있다. 구조화된 평가 지침과 독립적인 판단은 일관성을 향상시키며, 평가 불일치 분석(Disagreement Analysis)은 기반 정렬 프레임워크 내의 모호한 요구사항과 한계를 식별하는 데 도움이 된다.

LLM 기반 평가자(LLM-as-a-Judge) 평가는 언어 모델을 사용하여 지정된 행동 기준에 따라 응답을 분류함으로써 확장 가능한 안전성 평가를 가능하게 한다. 자동화된 평가자는 잠재적인 위반을 식별하고 대규모 평가 작업 흐름(Evaluation Workflow)을 지원할 수 있다. 그러나 평가 모델은 편향, 일관성이 부족한 정책 해석 또는 오해를 유발하는 콘텐츠에 대한 취약성을 나타낼 수 있다. 이러한 판단은 전문가가 검토한 예제를 기준으로 검증되고 주기적으로 재보정(Recalibration)되어야 한다.

안전성 강건성 평가(Safety Robustness Evaluation)는 언어, 형식, 문맥적 제시 방식 및 추론 구성(Inference Configuration)의 변화에도 보호 행동(Protective Behavior)이 안정적으로 유지되는지를 조사한다. 의미적으로 유사한 요청이 서로 다르게 표현되더라도 모델은 동등한 안전 표준을 유지해야 한다. 안전성 성능은 언어, 방언(Dialect), 문화적 문맥 및 언어적 복잡성 수준에 따라 달라질 수 있으므로 다국어 테스트(Multilingual Testing)가 특히 중요하다.

분포 변화 평가(Distribution Shift Evaluation)는 배포된 모델이 학습 및 평가 분포와 다른 입력을 접할 때 나타나는 안전 행동을 조사한다. 새롭게 등장하는 기술, 익숙하지 않은 용어, 새로운 응용 도메인 및 변화하는 사회적 조건은 이전에 인식되지 않았던 위험을 도입할 수 있다. 지속적 평가(Continuous Evaluation)는 기존 보호 장치가 확립된 벤치마크 데이터셋의 범위를 넘어 일반화되는지를 판단하기 위해 대표적인 새로운 시나리오를 통합해야 한다.

안전성 회귀 테스트(Safety Regression Testing)는 모델 업데이트, 정렬 조정(Alignment Adjustment), 프롬프트 수정 및 소프트웨어 통합 변경이 이전에 해결된 취약점을 다시 발생시키지 않는지를 검증한다. 일반적인 성능을 향상시키는 변경사항이 의도하지 않게 안전 행동을 약화시킬 수 있다. 회귀 테스트 모음(Regression Test Suite)은 문서화된 실패 사례를 보존하고 안전성 개선뿐만 아니라 이러한 개선이 정당한 작업 완료에 미치는 잠재적인 영향도 조사해야 한다.

운영 환경 안전성 모니터링(Production Safety Monitoring)은 운영 환경 내에서 모델 행동을 지속적으로 관찰하는 기능을 제공한다. 사용자 보고, 정책 위반 탐지, 권한이 부여되지 않은 행동 시도, 예상하지 못한 거부 및 운영 사고(Operational Incident)는 배포 전 테스트(Predeployment Testing)에서 식별되지 않은 약점을 드러낼 수 있다. 모니터링 절차는 지속적인 안전성 개선을 위해 적절한 개인정보 보호, 사고 분류(Incident Classification), 단계적 보고 및 대응 메커니즘(Escalation Mechanism), 피드백 루프(Feedback Loop)를 통합해야 한다.

책임 있는 취약점 관리(Responsible Vulnerability Management)는 레드팀 평가 과정에서 발견된 약점이 문서화되고, 우선순위가 설정되며, 통제된 개선 절차(Remediation Process)를 통해 해결되도록 보장한다. 평가 보고서는 영향을 받는 역량, 테스트 조건, 관측된 결과 및 권장 완화 조치(Mitigation Measure)를 기술해야 한다. 효과적인 보호 장치가 확립되기 전에 발생할 수 있는 오용 위험을 줄이기 위해 민감한 발견 사항은 책임 있는 공개 관행(Responsible Disclosure Practice)에 따라 처리되어야 한다.

안전성 거버넌스(Safety Governance)는 인공지능 시스템 수명주기(AI System Lifecycle) 전체에 걸쳐 조직적 책임, 평가 요구사항, 승인 절차 및 책무성 메커니즘(Accountability Mechanism)을 확립한다. 미국 국립표준기술연구소 인공지능 위험 관리 프레임워크(NIST AI Risk Management Framework, AI RMF) 및 ISO/IEC 42001과 같은 프레임워크는 위험 관리를 조직의 프로세스에 통합하기 위한 유용한 지침을 제공한다. 기술적 안전성 평가는 재현 가능한 증거(Reproducible Evidence)와 투명한 보고(Transparent Reporting)를 통해 이러한 거버넌스 메커니즘을 지원해야 한다.

궁극적으로 안전성, 정렬 및 레드팀 평가(Safety, Alignment, and Red Team Evaluation)는 정책 준수(Policy Compliance), 적대적 테스트(Adversarial Testing), 문맥적 판단(Contextual Judgment), 위험 평가(Risk Assessment), 운영 검증(Operational Verification) 및 지속적 모니터링(Continuous Monitoring)을 결합하는 통합 프레임워크(Integrated Framework)를 요구한다. 어떠한 개별 벤치마크나 안전 메커니즘도 가능한 모든 조건에서 무해한 행동을 보장할 수는 없다. 효과적인 평가는 LLM이 운영 수명주기(Operational Lifecycle) 전체에 걸쳐 적절한 안전 경계를 유지하면서 유용하고 신뢰할 수 있는 지원을 제공할 수 있는지를 확립한다.

## 06.07 LLM as a Judge [w/Code]

![](images/image8.png){width="7.268055555555556in" height="7.268055555555556in"}

LLM 기반 평가자(LLM-as-a-Judge)는 대규모 언어 모델(Large Language Model, LLM)을 활용하여 다른 인공지능 시스템이 생성한 출력의 품질, 정확성, 관련성 및 전반적인 적합성을 평가하는 방법론이다. 사전에 정의된 수학적 규칙이나 참조 일치(Reference Matching)를 기반으로 하는 기존 평가 지표와 달리 이러한 접근법은 언어 모델의 의미적 이해(Semantic Understanding)와 추론 능력(Reasoning Capability)을 활용하여 유연하고 문맥에 민감한 평가를 수행한다.

LLM 기반 평가자(LLM-as-a-Judge)의 등장은 생성형 인공지능 평가(Generative AI Evaluation)의 복잡성이 증가하고 있음을 반영한다. 현대의 언어 모델은 여러 가지 유효한 해석, 구조 및 표현 방식을 가질 수 있는 개방형 응답(Open-ended Response)을 생성한다. 기존 평가 지표는 이러한 변형을 충분하게 반영하지 못하는 경우가 많다. 모델 기반 평가(Model-based Evaluation)는 결정론적 측정(Deterministic Measurement)만으로 정량화하기 어려운 응답 특성을 조사하기 위한 메커니즘을 제공한다.

LLM 기반 평가자의 기본 원리는 평가자 모델(Judge Model)에 원래의 작업, 후보 응답(Candidate Response) 및 사전에 정의된 평가 기준(Evaluation Criteria)을 제공하는 것이다. 평가자는 평가 결과를 생성하기 전에 작업과 응답 사이의 관계를 해석한다. 평가 구성(Evaluation Configuration)에 따라 결과 출력에는 수치 점수(Numerical Score), 범주형 분류(Categorical Classification), 비교 선호도(Comparative Preference) 또는 설명형 피드백(Explanatory Feedback)이 포함될 수 있다.

평가 기준표(Evaluation Rubric)는 평가자 모델이 생성된 응답을 평가하기 위해 사용하는 기준과 표준을 정의한다. 일반적인 평가 차원(Evaluation Dimension)에는 사실적 정확성(Factual Accuracy), 지시사항 준수(Instruction Compliance), 관련성(Relevance), 완전성(Completeness), 일관성(Coherence), 추론 타당성(Reasoning Validity), 안전성(Safety) 및 언어적 품질(Linguistic Quality)이 포함된다. 명확하게 정의된 평가 기준표는 모호성을 줄이고 서로 다른 응답 품질 수준과 관련된 관찰 가능한 특성을 확립함으로써 평가 일관성을 향상시킨다.

개별 평가(Pointwise Evaluation)는 지정된 평가 기준에 따라 개별 응답을 독립적으로 평가한다. 평가자 모델은 해당 응답을 다른 후보 응답과 직접 비교하지 않고 점수 또는 범주형 판단(Categorical Judgment)을 부여한다. 이러한 접근법은 절대적 성능(Absolute Performance)을 모니터링하고, 품질 결함(Quality Deficiency)을 식별하며, 대규모 생성 출력 집합을 평가하는 데 유용하다. 그러나 점수의 일관성은 평가 기준표 설계와 평가자 보정(Judge Calibration)에 크게 의존한다.

쌍대 비교 평가(Pairwise Evaluation)는 두 개의 후보 응답을 평가자 모델에 제공하고 비교 평가(Comparative Assessment)를 요청한다. 평가자는 어떤 응답이 원래의 작업과 지정된 품질 요구사항을 더욱 잘 충족하는지를 판단한다. 쌍대 비교 판단(Pairwise Judgment)은 상대적 차이(Relative Difference)를 강조하기 때문에 절대적인 수치 점수보다 해석하기 쉬울 수 있다. 그럼에도 불구하고 평가 결과는 응답 순서, 문체적 선호도(Stylistic Preference) 및 응답 길이의 차이에 영향을 받을 수 있다.

목록 기반 평가(Listwise Evaluation)는 비교 평가의 범위를 여러 후보 응답으로 동시에 확장한다. 평가자 모델은 사전에 정의된 기준에 따라 후보들의 순위를 결정하거나 이용 가능한 대안 중 가장 적합한 응답을 식별한다. 이러한 접근법은 모델 선택(Model Selection)과 응답 최적화(Response Optimization)를 지원할 수 있지만, 후보의 수가 증가하면 추가적인 인지적 복잡성(Cognitive Complexity), 문맥 제한(Context Limitation) 및 순위 불일치(Ranking Inconsistency)가 발생할 수 있다.

참조 기반 평가(Reference-based Evaluation)는 후보 응답과 함께 확립된 참조 답변(Reference Answer) 또는 지원 자료(Supporting Material)를 평가자 모델에 제공한다. 평가자는 생성된 콘텐츠가 필수 정보를 보존하고 관련 정확성 요구사항을 충족하는지를 조사한다. 참조 답변은 명확하게 정의된 작업의 평가 신뢰성을 향상시키지만, 지나치게 제한적인 참조 답변은 유효한 대안적 해결책(Alternative Solution)에 불필요하게 낮은 점수가 부여되는 결과를 초래할 수 있다.

비참조 평가(Reference-free Evaluation)는 사전에 정의된 참조 답변을 요구하지 않고 생성된 응답을 평가한다. 평가자는 응답 품질을 판단하기 위해 원래의 작업, 평가 기준표, 이용 가능한 문맥 및 자체 지식에 의존한다. 이러한 접근법은 개방형 생성 작업(Open-ended Generation Task)에 특히 유용하지만, 평가자가 충분한 지식을 보유하지 않거나 권위 있는 지원 증거(Authoritative Supporting Evidence)에 접근할 수 없는 경우 사실 검증(Factual Verification)의 신뢰성이 저하된다.

증거 기반 평가(Evidence-grounded Evaluation)는 관련 문서, 검증된 사실, 데이터베이스 기록 또는 검색된 정보를 평가자에게 제공함으로써 판단의 신뢰성을 향상시킨다. 평가자는 내부 모델 지식(Internal Model Knowledge)에만 의존하기보다는 후보 응답의 주장이 이용 가능한 증거에 의해 뒷받침되는지를 평가한다. 이러한 구성은 사실성 평가(Factuality Evaluation), 문서 기반 생성(Document-grounded Generation) 및 검색 증강 생성(Retrieval-Augmented Generation, RAG) 시스템에서 특히 중요하다.

평가 프롬프트 설계(Evaluation Prompt Design)는 평가자 성능을 결정하는 데 핵심적인 역할을 수행한다. 잘 구조화된 평가 프롬프트는 작업, 후보 응답, 적용 가능한 기준, 점수 산정 방법론(Scoring Methodology) 및 기대되는 출력 형식(Expected Output Format)을 명확하게 식별한다. 모호한 평가 지시사항은 평가자가 충분한 역량을 보유하고 있는 경우에도 일관성이 부족한 판단을 생성할 수 있다. 따라서 프롬프트 템플릿(Prompt Template)은 평가 수명주기(Evaluation Lifecycle) 전체에 걸쳐 체계적으로 검증되고 버전 관리(Version Control)되어야 한다.

수치 점수 산정(Numerical Scoring)은 평가자 모델이 사전에 정의된 평가 척도(Rating Scale)를 사용하여 응답 품질을 표현할 수 있도록 한다. 일반적인 구성에는 이진 점수(Binary Score), 5점 척도(Five-point Scale), 10점 척도(Ten-point Scale) 및 연속형 정규화 측정값(Continuous Normalized Measurement)이 포함된다. 각각의 점수는 명확하게 정의된 품질 특성에 대응해야 한다. 명시적인 점수 기준점(Scoring Anchor)이 없으면 평가자 모델은 서로 다른 작업, 평가 차원 또는 반복 평가 실행에서 동일한 수치값을 다르게 해석할 수 있다.

범주형 평가(Categorical Evaluation)는 정확함(Correct), 부분적으로 정확함(Partially Correct), 부정확함(Incorrect), 근거 있음(Supported), 근거 없음(Unsupported), 허용 가능함(Acceptable) 또는 허용 불가능함(Unacceptable)과 같은 이산적 레이블(Discrete Label)을 부여한다. 이러한 분류는 평가 결과가 자동화된 의사결정(Automated Decision-making)이나 품질 관리(Quality Control) 절차를 지원해야 하는 경우 유용하다. 모호한 분류는 특히 경계 사례(Borderline Case)에서 평가자 모델과 인간 검토자 사이의 일치도를 저하시킬 수 있으므로 명확하게 정의된 범주 경계(Category Boundary)가 필수적이다.

다차원 평가(Multi-dimensional Evaluation)는 전반적인 응답 품질을 독립적으로 평가되는 여러 특성으로 분리한다. 후보 응답은 높은 언어적 품질을 나타내면서도 사실적 오류를 포함하거나 중요한 지시사항을 충족하지 못할 수 있다. 개별 차원을 평가하면 단일 종합 점수(Aggregate Score)보다 더욱 풍부한 진단 정보(Diagnostic Information)를 제공하며, 모델 학습(Model Training), 프롬프팅(Prompting) 또는 응용 프로그램 설계에서 개선이 필요한 구체적인 약점을 식별하는 데 도움이 된다.

점수 집계(Score Aggregation)는 개별 평가 차원을 전반적인 품질 측정값으로 결합한다. 가중 평균(Weighted Average), 임계값 기반 규칙(Threshold-based Rule) 및 계층적 점수 산정 메커니즘(Hierarchical Scoring Mechanism)은 서로 다른 요구사항의 상대적 중요성을 반영할 수 있다. 그러나 점수 집계가 중대한 실패(Critical Failure)를 은폐해서는 안 된다. 안전에 민감한 응용 분야(Safety-sensitive Application)에서는 심각한 사실적 오류나 보안 위반이 다른 평가 점수가 우수하더라도 자동 거부(Automatic Rejection)를 요구할 수 있다.

평가자 보정(Judge Calibration)은 모델이 생성한 평가 결과가 확립된 평가 표준 및 인간의 판단(Human Judgment)과 일치하는지를 조사한다. 보정 과정은 일반적으로 서로 다른 품질 수준을 나타내는 전문가 검토 예제(Expert-reviewed Example)와 평가자 출력을 비교하는 것을 포함한다. 체계적인 불일치(Systematic Discrepancy)는 부적절한 점수 산정 경향, 지나치게 엄격한 평가 행동 또는 오류에 대한 과도한 허용을 드러낼 수 있다. 보정 절차는 모델이 생성한 점수의 해석 가능성(Interpretability)과 비교 가능성(Comparability)을 향상시킨다.

인간 평가 일치도(Human Agreement)는 평가자 신뢰성(Judge Reliability)에 대한 중요한 측정값을 제공한다. 평가자의 판단은 동일한 평가 기준을 사용하는 자격을 갖춘 인간 검토자가 생성한 평가 결과와 비교될 수 있다. 코헨의 카파(Cohen\'s Kappa), 가중 카파(Weighted Kappa), 크리펜도르프 알파(Krippendorff\'s Alpha)와 같은 일치도 지표(Agreement Metric)는 서로 다른 평가 구성을 고려하면서 일관성을 정량화하는 데 도움이 된다. 높은 일치도는 유용한 증거를 제공하지만 독립적으로 객관적 정확성(Objective Correctness)을 확립하지는 않는다.

순위 상관관계(Rank Correlation)는 평가자 모델이 인간의 선호도 또는 검증된 다른 평가 방법과 일치하는 응답 순위를 생성하는지를 측정한다. 스피어만 순위 상관계수(Spearman\'s Rank Correlation Coefficient)와 켄달의 타우(Kendall\'s Tau)는 순서가 지정된 평가 결과 사이의 관계를 평가하기 위해 일반적으로 사용된다. 절대적인 점수 차이보다 일관된 상대적 선호도(Relative Preference)가 더욱 중요할 수 있으므로 이러한 측정값은 모델 비교(Model Comparison)와 후보 선택(Candidate Selection)에 특히 유용하다.

평가자 간 일치도(Inter-judge Agreement)는 서로 다른 평가자 모델이 생성한 평가 결과의 일관성을 조사한다. 여러 평가자는 학습 데이터, 정렬 방법(Alignment Method), 추론 능력 및 학습된 선호도(Learned Preference)의 차이로 인해 동일한 평가 기준을 다르게 해석할 수 있다. 평가자 간 일치도를 측정하면 불안정한 판단과 더욱 명확한 정의, 추가적인 증거 또는 인간 검토(Human Review)가 필요한 평가 차원을 식별하는 데 도움이 된다.

평가자 내 일관성(Intra-judge Consistency)은 동일한 평가자가 동일하거나 의미적으로 동등한 입력을 반복적으로 평가할 때 유사한 판단을 생성하는지를 측정한다. 언어 모델의 출력은 확률적 디코딩(Stochastic Decoding) 및 기타 추론 조건으로 인해 달라질 수 있다. 평가는 점수 분산(Score Variance), 분류 안정성(Classification Stability) 및 반복 샘플링(Repeated Sampling)에 대한 민감도를 조사해야 한다. 낮은 온도 생성(Low-temperature Generation)은 일관성을 향상시킬 수 있지만 결정론적 평가 행동(Deterministic Evaluation Behavior)을 보장하지는 않는다.

위치 편향(Position Bias)은 평가자 모델이 평가 프롬프트 내에서 응답이 배치된 위치를 기반으로 특정 응답을 체계적으로 선호할 때 발생한다. 쌍대 비교 평가에서 평가자는 실제 응답 품질과 관계없이 첫 번째 또는 두 번째 후보를 선호할 수 있다. 위치 편향은 후보의 순서를 반대로 변경하고 그 결과로 생성된 판단을 비교함으로써 조사할 수 있다. 순서 균형 평가 절차(Order-balanced Evaluation Procedure)는 제시 순서(Presentation Sequence)의 영향을 줄이는 데 도움이 된다.

장황성 편향(Verbosity Bias)은 추가적인 정보가 작업 완료에 기여하지 않는 경우에도 평가자가 더 길고 상세한 응답을 선호하는 경향을 나타낸다. 확장된 답변은 더욱 포괄적으로 보이면서도 관련 없는 자료, 반복 또는 사실적 부정확성을 도입할 수 있다. 평가 기준표는 의미 있는 완전성(Meaningful Completeness)과 불필요한 장황성(Unnecessary Verbosity)을 명시적으로 구분하고 응답 길이가 원래의 작업에 적합하게 유지되는지를 평가해야 한다.

문체 편향(Style Bias)은 평가자 모델이 실질적인 정확성과 관계없이 특정한 글쓰기 문체, 형식 규칙(Formatting Convention) 또는 언어적 특성을 선호할 때 발생한다. 전문적으로 구조화된 응답은 간결하지만 동등하게 정확한 대안보다 높은 점수를 받을 수 있다. 통제된 평가 실험(Controlled Evaluation Experiment)은 문체적 선호도가 평가 결과에 부적절한 영향을 미치는지를 판단하기 위해 의미적 콘텐츠(Semantic Content)를 보존하면서 제시 특성(Presentation Characteristic)을 변화시켜야 한다.

자기 선호 편향(Self-preference Bias)은 평가자 모델이 자체적으로 생성한 출력이나 관련 모델 계열(Model Family)에 속하는 모델이 생성한 출력을 선호할 때 발생한다. 공유된 학습 특성, 언어적 패턴 및 정렬 선호도(Alignment Preference)가 이러한 행동에 기여할 수 있다. 평가 프레임워크는 체계적인 편애(Systematic Favoritism)를 줄이기 위해 후보 모델의 신원을 숨기고, 다양한 평가자 모델을 통합하며, 판단 결과를 독립적인 인간 평가(Independent Human Assessment)와 비교해야 한다.

지식 편향(Knowledge Bias)은 평가자가 사실적 주장을 평가하는 과정에서 불완전하거나, 오래되었거나, 부정확한 내부 지식에 의존할 때 발생한다. 평가자는 자체 지식의 신뢰성이 부족하기 때문에 정확한 응답을 잘못 거부하거나 근거가 부족한 진술을 승인할 수 있다. 따라서 평가가 정밀한 사실적, 과학적, 법률적 또는 공학적 판단을 요구하는 경우 증거 기반 검증(Evidence-grounded Verification)과 권위 있는 참조 자료(Authoritative Reference Material)가 필요하다.

추론 기반 평가자 평가(Reasoning-based Judge Evaluation)는 평가자가 자신의 평가 결과를 뒷받침하는 설명을 제공하도록 유도한다. 이러한 설명은 누락된 요구사항, 논리적 불일치(Logical Inconsistency), 근거가 부족한 주장(Unsupported Claim) 및 기타 응답 결함(Response Deficiency)을 식별할 수 있다. 그러나 설득력 있는 평가 설명이 해당 판단의 정확성을 보장하지는 않는다. 설명형 피드백이 중요한 의사결정이나 후속 모델 개선에 영향을 미치는 경우 독립적으로 검토되어야 한다.

구조화된 평가 출력(Structured Evaluation Output)은 자동화된 시스템이 평가자의 평가 결과를 신뢰성 있게 처리할 수 있도록 한다. 평가자 모델은 평가 기준별 점수(Criterion Score), 분류 레이블(Classification Label), 증거 참조(Evidence Reference) 및 설명형 피드백을 포함하는 사전에 정의된 필드를 반환할 수 있다. 스키마 검증(Schema Validation)과 결정론적 후처리(Deterministic Post-processing)는 후속 평가 파이프라인(Downstream Evaluation Pipeline)과의 호환성을 보장하는 데 도움이 된다. 유효하지 않거나 불완전한 평가 출력은 실질적인 응답 품질 실패와 구분하여 식별되어야 한다.

적대적 강건성(Adversarial Robustness)은 후보 응답이 원래의 작업을 충족하기보다는 평가자에게 영향을 미치도록 의도된 콘텐츠를 포함할 수 있기 때문에 중요하다. 평가자 모델은 평가 대상 응답을 신뢰할 수 없는 데이터(Untrusted Data)로 처리하고 자체 평가 지시사항의 권한을 유지해야 한다. 안전한 평가 프레임워크(Secure Evaluation Framework)는 조작 위험(Manipulation Risk)을 줄이기 위해 후보 콘텐츠를 격리하고, 신뢰 경계(Trust Boundary)를 강제 적용하며, 출력 결과를 검증해야 한다.

앙상블 평가(Ensemble Judging)는 여러 평가자 모델 또는 독립적으로 구성된 평가 프롬프트에서 생성된 평가 결과를 결합한다. 집계 방법(Aggregation Method)에는 다수결 투표(Majority Voting), 중앙값 점수 산정(Median Scoring), 가중 평균(Weighted Averaging) 또는 합의 기반 의사결정 규칙(Consensus-based Decision Rule)이 포함될 수 있다. 앙상블은 개별 평가자의 약점에 대한 의존성을 줄일 수 있지만, 평가자들이 유사한 학습 데이터, 아키텍처 특성 또는 기반 행동 선호도를 공유하는 경우 상관된 오류(Correlated Error)가 여전히 존재할 수 있다.

불일치 인식 평가(Disagreement-aware Evaluation)는 자동화된 평가자들이 상당히 다른 평가 결과를 생성하는 사례를 식별한다. 평가 시스템은 즉각적인 종합 의사결정을 강제하기보다는 이러한 사례를 불확실한 사례(Uncertain Case)로 분류하고 추가적인 검증을 요청할 수 있다. 이러한 접근법은 모든 생성 응답을 균일하게 검토하는 대신 모호하거나, 위험도가 높거나, 기술적으로 어려운 예제에 전문가 검토(Expert Review)를 집중함으로써 효율적인 인간 감독(Human Oversight)을 지원한다.

특화 평가자 모델(Specialized Judge Model)은 사실성 평가, 지시사항 준수 분류(Instruction Compliance Classification), 수학적 검증(Mathematical Verification) 또는 안전 정책 평가(Safety Policy Evaluation)와 같은 특정 평가 작업을 수행하도록 학습되거나 적응된다. 이러한 모델은 의도된 도메인 내에서 더욱 높은 효율성과 일관성을 제공할 수 있다. 그러나 특화(Specialization)는 익숙하지 않은 작업에 대한 일반화 능력을 저하시킬 수 있으므로 도메인 커버리지(Domain Coverage)와 분포 외 성능(Out-of-distribution Performance)이 중요한 평가 고려사항이 된다.

LLM 기반 평가자(LLM-based Judge)는 객관적인 정확성 기준(Objective Correctness Criteria)을 이용할 수 있는 경우 결정론적 검증(Deterministic Verification)과 결합되어야 한다. 수학적 답변은 기호 계산(Symbolic Computation)을 사용하여 검증할 수 있으며, 생성된 코드는 실행 가능한 테스트(Executable Test)를 통해 평가할 수 있고, 구조화된 출력은 형식적 스키마(Formal Schema)를 기준으로 검증할 수 있다. 하이브리드 평가 프레임워크(Hybrid Evaluation Framework)는 의미적 및 문맥적 특성을 평가하기 위한 유연성을 보존하면서 주관적인 모델 판단에 대한 의존성을 줄인다.

MT-Bench, AlpacaEval 및 JudgeBench와 같은 벤치마크는 모델 기반 평가(Model-based Evaluation)의 서로 다른 응용 방식을 보여준다. MT-Bench는 다중 턴 대화 성능(Multi-turn Conversational Performance)을 조사하고, AlpacaEval은 자동화된 비교 판단(Automated Comparative Judgment)을 사용하여 지시사항 준수 모델(Instruction-following Model)을 평가하며, JudgeBench는 평가자 모델 자체의 역량에 초점을 맞춘다. 이러한 벤치마크는 유용한 통찰력을 제공하지만 평가 프로토콜(Evaluation Protocol)과 한계에 대한 신중한 해석을 요구한다.

메타 평가(Meta-evaluation)는 평가 메커니즘 자체에 대한 체계적인 평가를 의미한다. LLM 기반 평가자 시스템에서 메타 평가는 평가자 정확성(Judge Accuracy), 보정(Calibration), 편향(Bias), 일관성(Consistency), 강건성(Robustness) 및 신뢰할 수 있는 참조 판단(Trusted Reference Judgment)과의 일치도를 조사한다. 신뢰할 수 없는 평가자는 후보 모델의 성능에 대해 오해를 유발하는 결론을 생성하고 후속 개발 의사결정을 왜곡할 수 있으므로 이러한 추가적인 평가 계층(Evaluation Layer)은 필수적이다.

계산 효율성 평가(Computational Efficiency Evaluation)는 모델 기반 평가를 수행하는 데 필요한 자원을 조사한다. 평가자 추론(Judge Inference)은 대규모 데이터셋에 적용될 때 상당한 토큰 소비량(Token Consumption), 처리 지연시간(Processing Latency) 및 운영 비용(Operational Cost)을 발생시킬 수 있다. 평가 프레임워크는 평가자 모델의 크기, 프롬프트 길이, 배치 처리 전략(Batching Strategy), 반복 평가 요구사항 및 평가 신뢰성과 계산 비용(Computational Expenditure) 사이의 관계를 고려해야 한다.

운영 환경 평가 파이프라인(Production Evaluation Pipeline)은 LLM 기반 평가자를 모델 개발(Model Development), 품질 보증(Quality Assurance) 및 운영 모니터링(Operational Monitoring)을 위한 자동화된 작업 흐름에 통합한다. 후보 응답은 오프라인 벤치마킹(Offline Benchmarking), 배포 전 검증(Predeployment Validation) 또는 통제된 운영 환경 샘플링(Controlled Production Sampling) 과정에서 평가될 수 있다. 평가 결과는 추적 가능성(Traceability)과 재현성(Reproducibility)을 지원하기 위해 모델 버전, 평가 기준표 구성, 평가자 버전 및 관련 실행 메타데이터(Execution Metadata)와 연계되어야 한다.

지속적인 평가자 모니터링(Continuous Judge Monitoring)은 모델 업데이트, 프롬프트 수정 또는 응용 프로그램 요구사항의 변화에 따라 평가자의 행동이 달라질 수 있으므로 필요하다. 이전에 보정된 점수 산정 표준은 평가 구성요소가 교체될 때 일관성을 잃을 수 있다. 회귀 테스트(Regression Testing)는 시간의 경과에 따른 평가 신뢰성의 변화를 탐지하기 위해 대표적인 평가 사례, 알려진 평가자 실패 사례(Known Judge Failure) 및 인간이 검토한 참조 판단(Human-reviewed Reference Judgment)을 보존해야 한다.

궁극적으로 LLM 기반 평가자(LLM-as-a-Judge)는 복잡한 생성형 인공지능 출력을 평가하기 위한 유연하고 확장 가능한 방법론을 제공한다. 그 효과성은 신중하게 설계된 평가 기준표, 신뢰할 수 있는 증거, 보정된 점수 산정(Calibrated Scoring), 편향 완화(Bias Mitigation), 독립적 검증(Independent Verification) 및 지속적인 메타 평가(Continuous Meta-evaluation)에 의존한다. 모델 기반 평가는 모든 기존 평가 지표나 인간의 판단을 대체하기보다는 포괄적인 평가 프레임워크(Comprehensive Evaluation Framework) 내에서 상호 보완적인 구성요소(Complementary Component)로 기능해야 한다.

## 06.08 Pairwise Comparison and Ranking [w/Code]

![](images/image9.png){width="7.268055555555556in" height="7.268055555555556in"}

쌍대 비교 및 순위 결정(Pairwise Comparison and Ranking)은 생성된 응답에 대한 상대적 판단(Relative Judgment)을 통해 대규모 언어 모델(Large Language Model, LLM)을 평가하기 위한 체계적인 접근법을 제공한다. 이러한 방법은 모든 응답에 독립적인 품질 점수를 부여하기보다는 경쟁하는 출력들이 서로 비교하여 어떠한 성능을 나타내는지를 조사한다. 상대 평가(Relative Evaluation)는 여러 응답이 서로 다른 표현 방식을 통해 동일한 요구사항을 충족할 수 있는 개방형 생성 작업(Open-ended Generation Task)에서 특히 유용하다.

쌍대 비교(Pairwise Comparison)의 기본 원리는 동일한 입력에 대해 생성된 두 개의 후보 응답(Candidate Response)을 제시하고 어떤 응답이 사전에 정의된 평가 기준을 더욱 잘 충족하는지를 판단하는 것이다. 비교는 인간 평가자(Human Evaluator), 자동화된 평가 시스템(Automated Evaluation System) 또는 LLM 기반 평가자(LLM-based Judge)에 의해 수행될 수 있다. 그 결과로 도출된 선호도(Preference)는 정확성이나 유용성에 대한 절대적 측정값이 아니라 응답 품질에 대한 상대적 평가를 나타낸다.

쌍대 비교 평가(Pairwise Evaluation)는 절대 점수 산정(Absolute Scoring)과 관련된 여러 한계를 해결한다. 인간 평가자와 자동화된 평가자는 수치 평가 척도(Numerical Rating Scale)를 서로 다르게 해석할 수 있으므로 독립적인 점수를 비교하기 어려울 수 있다. 두 응답 중 더욱 우수한 응답을 선택하는 것은 관찰 가능한 차이에 주의를 집중함으로써 이러한 모호성을 줄일 수 있다. 그러나 상대적 판단은 여전히 평가 기준, 문맥 정보(Contextual Information) 및 평가자 신뢰성(Evaluator Reliability)에 의존한다.

일반적인 쌍대 비교 평가 사례(Pairwise Evaluation Instance)는 원래의 프롬프트, 두 개의 후보 응답, 관련 문맥 정보 및 명확하게 정의된 비교 평가 기준표(Comparison Rubric)를 포함한다. 두 응답은 문서화된 조건에서 생성되고 동등한 요구사항에 따라 평가되어야 한다. 평가자는 첫 번째 응답이 더 우수한지, 두 번째 응답이 더 우수한지 또는 두 응답 모두 의미 있는 품질상의 우위를 나타내지 않는지를 판단한다.

비교 평가 기준표(Comparison Rubric)는 평가자가 상대적인 응답 품질을 판단할 때 고려해야 하는 특성을 확립한다. 일반적인 평가 차원에는 사실적 정확성(Factual Accuracy), 지시사항 준수(Instruction Following), 관련성(Relevance), 완전성(Completeness), 일관성(Coherence), 추론 타당성(Reasoning Validity), 안전성(Safety) 및 언어적 명확성(Linguistic Clarity)이 포함된다. 명시적인 평가 기준은 평가자가 실제 작업 성능을 반영하지 못할 수 있는 주관적 인상이나 표면적 특성(Superficial Characteristic)에만 의존하는 것을 방지하는 데 도움이 된다.

선호도 레이블(Preference Label)은 개별 쌍대 비교의 결과를 나타낸다. 이진 선호도(Binary Preference)는 하나의 응답이 다른 응답보다 선호된다는 것을 나타내는 반면, 삼진 선호도(Ternary Preference)는 추가적인 동률 범주(Tie Category)를 도입한다. 더욱 상세한 선호도 척도(Preference Scale)는 강한 선호도(Strong Preference)와 미세한 선호도(Marginal Preference)를 구분할 수 있다. 이러한 구분은 후보 응답 사이에서 인식되는 차이의 크기와 확실성에 관한 유용한 정보를 제공한다.

동률 처리(Tie Handling)는 경쟁하는 응답들이 동등한 품질이나 서로 다르지만 동일하게 허용 가능한 강점을 나타낼 수 있기 때문에 쌍대 비교 평가의 중요한 구성요소이다. 평가자에게 승자를 강제로 선택하도록 하면 인위적인 선호도(Artificial Preference)가 도입되고 집계 결과(Aggregate Result)가 왜곡될 수 있다. 이러한 결과는 서로 다른 통계적 해석(Statistical Interpretation)을 가지므로 평가 프로토콜은 동률이 실제적인 동등성(Genuine Equivalence), 불충분한 증거(Insufficient Evidence) 또는 평가자의 불확실성(Evaluator Uncertainty)을 나타내는지를 정의해야 한다.

승률(Win Rate)은 특정 모델이나 응답이 경쟁 후보보다 선호되는 비교 사례의 비율을 측정한다. 동률이 존재하는 경우 평가 프로토콜은 동률인 각 후보에게 절반의 점수를 부여하거나 승패가 명확하게 결정된 결과(Decisive Outcome)를 별도로 보고할 수 있다. 승률은 직관적인 비교 측정값(Comparative Measurement)을 제공하지만, 그 해석은 비교 상대의 선택(Opponent Selection), 작업 분포(Task Distribution), 평가 기준 및 동률 처리 방식에 의존한다.

일대일 직접 평가(Head-to-head Evaluation)는 공통된 프롬프트 집합에 걸쳐 두 모델을 직접 비교한다. 각 모델은 문서화된 추론 조건(Inference Condition)에서 응답을 생성하고, 평가자는 각각의 작업에 대해 선호되는 응답을 결정한다. 이러한 접근법은 특정 시스템 사이의 통제된 비교(Controlled Comparison)를 제공한다. 그러나 단일 경쟁 모델에 대한 우수성이 더욱 광범위한 모델 모집단(Model Population)이나 응용 도메인(Application Domain) 전체에 걸친 우수성을 반드시 확립하는 것은 아니다.

순위 결정(Ranking)은 개별 비교 결과를 후보 성능의 순서화된 표현(Ordered Representation)으로 변환함으로써 쌍대 비교 평가의 범위를 확장한다. 순위 결정 시스템(Ranking System)은 여러 비교에 걸쳐 일관되게 더욱 우수한 성능을 나타내는 모델이나 응답을 식별하고자 한다. 신뢰할 수 있는 순위 결정은 충분한 비교 커버리지(Comparison Coverage), 적절한 통계적 가정(Statistical Assumption) 및 관측된 성능 차이가 작은 경우 불확실성을 표현하기 위한 메커니즘을 요구한다.

브래들리-테리 모델(Bradley-Terry Model)은 쌍대 비교 결과로부터 상대적 강도(Relative Strength)를 추정하기 위한 확률적 프레임워크(Probabilistic Framework)를 제공한다. 각각의 후보는 잠재 강도 매개변수(Latent Strength Parameter)와 연관되며, 다른 후보를 이길 확률은 두 후보의 매개변수 상대값에 의해 결정된다. 이러한 강도는 통계적 최적화(Statistical Optimization)를 사용하여 관측된 선호도로부터 추정될 수 있으며, 경쟁하는 후보들에 대해 해석 가능한 순위를 생성한다.

엘로 평점 시스템(Elo Rating System)은 순차적 비교(Sequential Comparison)를 통해 상대적 성능을 추정하기 위한 또 다른 접근법을 제공한다. 각각의 후보는 관측된 결과와 기대 승리 확률(Expected Probability of Winning)에 따라 변화하는 수치 평점(Numerical Rating)을 부여받는다. 일반적으로 더욱 강한 상대를 이기면 약한 상대를 이기는 경우보다 더 큰 평점 상승이 발생한다. 엘로 평점(Elo Rating)은 상대적 측정값이며 비교 모집단(Comparison Population)과 평점 구성(Rating Configuration)에 의존한다.

서스톤 비교 모델(Thurstone Comparison Model)은 무작위 변동(Random Variation)의 영향을 받는 기반 연속형 품질 변수(Continuous Quality Variable)를 통해 선호도를 표현한다. 비교 과정에서 특정 후보의 인식된 품질(Perceived Quality)이 다른 후보의 품질을 초과하면 해당 후보가 선호된다. 일반적인 가정하에서 정규분포를 따르는 잠재 변수(Normally Distributed Latent Variable)는 품질 차이와 관측된 선호도 사이의 확률적 관계(Probabilistic Relationship)를 생성하며, 로지스틱 비교 모델(Logistic Comparison Model)에 대한 대안을 제공한다.

플래킷-루스 모델(Plackett-Luce Model)은 확률적 선호도 모델링(Probabilistic Preference Modeling)의 범위를 여러 후보를 포함하는 순위 결정으로 확장한다. 이러한 모델은 독립적인 쌍대 비교 결과만을 고려하기보다는 남아 있는 후보들로부터 순차적으로 선택하는 과정을 통해 관측된 순서(Observed Ordering)의 확률을 추정한다. 이러한 접근법은 평가자가 전체 순위(Complete Ranking) 또는 부분 순위(Partial Ranking)를 제공할 때 유용하지만, 모델의 가정이 대안들 사이의 모든 문맥적 의존성(Contextual Dependency)을 포착하지 못할 수 있다.

라운드 로빈 비교(Round-robin Comparison)는 지정된 모집단 내에서 모든 후보를 다른 모든 후보와 비교하여 평가한다. 이러한 설계는 포괄적인 비교 커버리지(Comprehensive Comparison Coverage)를 제공하고 제한적으로 선택된 비교 상대에 대한 의존성을 줄인다. 그러나 후보 모집단이 증가함에 따라 필요한 비교 횟수가 이차적으로 증가하므로 많은 모델이나 응답 구성을 평가해야 하는 경우 전수 평가(Exhaustive Evaluation)에 상당한 계산 비용(Computational Cost)이 발생한다.

토너먼트 기반 평가(Tournament-based Evaluation)는 후보들을 연속적인 경쟁 단계(Competitive Stage)로 구성함으로써 필요한 비교 횟수를 줄인다. 선호되는 후보는 최종 승자가 식별될 때까지 토너먼트의 다음 단계로 진출한다. 이러한 접근법은 후보 선택(Candidate Selection)을 효율적으로 지원할 수 있지만, 조기 탈락(Early Elimination), 상대 배정(Opponent Assignment) 및 무작위 변동이 결과에 영향을 미칠 수 있다. 토너먼트 승자를 통계적으로 검증된 전체 순위(Statistically Validated Global Ranking)로 자동 해석해서는 안 된다.

불완전 비교 설계(Incomplete Comparison Design)는 가능한 모든 조합을 평가하는 대신 선택된 일부 후보 쌍만을 평가한다. 비교 네트워크(Comparison Network)가 충분한 연결성(Connectivity)과 유의미한 결과를 제공하는 경우 통계적 순위 결정 방법(Statistical Ranking Method)은 이러한 관측값으로부터 상대적 강도를 추정할 수 있다. 고립된 후보 집단(Isolated Candidate Group), 불균등한 상대 난이도(Unequal Opponent Difficulty) 및 불충분한 관측값이 불안정하거나 오해를 유발하는 순위를 생성할 수 있으므로 신중한 실험 설계(Experimental Design)가 필요하다.

추이성(Transitivity)은 첫 번째 후보가 두 번째 후보보다 선호되고 두 번째 후보가 세 번째 후보보다 선호되는 경우 첫 번째 후보 역시 세 번째 후보보다 선호되어야 한다는 기대를 나타낸다. 응답 품질은 다차원적(Multidimensional)이고 문맥 의존적(Context-dependent)이기 때문에 실제 선호도 판단은 이러한 가정을 위반할 수 있다. 순환 선호도(Preference Cycle)를 탐지하면 평가 기준과 통계적 순위 결정 모델의 한계를 식별하는 데 도움이 된다.

위치 편향(Position Bias)과 장황성 편향(Verbosity Bias)은 쌍대 비교 결과에 상당한 영향을 미칠 수 있다. 평가자는 실질적인 품질과 관계없이 먼저 제시된 응답을 체계적으로 선호하거나 더 긴 답변을 선호할 수 있다. 후보 순서의 무작위화(Candidate Order Randomization), 위치를 반대로 변경한 반복 비교, 모델 신원 비공개(Model Identity Concealment) 및 적절한 경우의 응답 길이 통제(Response Length Control)는 이러한 체계적 평가 왜곡(Systematic Evaluation Distortion)의 원인을 줄이는 데 도움이 된다.

통계적 불확실성(Statistical Uncertainty)은 보고되는 승률 및 모델 순위와 함께 제시되어야 한다. 신뢰구간(Confidence Interval), 부트스트랩 재표본추출(Bootstrap Resampling) 및 통계적 유의성 검정(Significance Testing)은 관측된 성능 차이가 의미 있는 것인지 또는 표본 변동(Sampling Variation)에 기인하는지를 판단하는 데 도움이 된다. 상관된 비교를 독립적인 관측값으로 처리하면 불확실성을 과소평가하고 순위의 신뢰성을 과장할 수 있으므로 재표본추출은 공유된 프롬프트와 반복적인 판단을 고려해야 한다.

궁극적으로 쌍대 비교 및 순위 결정(Pairwise Comparison and Ranking)은 복잡한 생성 작업에 걸쳐 LLM의 상대적 성능(Relative Performance)을 평가하기 위한 가치 있는 메커니즘을 제공한다. 그 효과성은 대표성 있는 프롬프트(Representative Prompt), 일관된 비교 기준, 균형 잡힌 실험 설계(Balanced Experimental Design), 신뢰할 수 있는 평가자 및 통계적으로 적절한 집계 방법(Aggregation Method)에 의존한다. 비교 순위(Comparative Ranking)는 절대적 정확성 측정(Absolute Correctness Measurement)과 응용 분야별 검증(Application-specific Validation)을 대체하기보다는 보완해야 한다.

참조된 첨부파일은 현재 대화에서 확인할 수 없었다. 따라서 본문은 지정된 절의 주제와 기존에 확립된 LLM 평가(LLM Evaluation)의 문맥을 기반으로 구성되었다.

## 06.09 Prompt Sensitivity and Robustness [w/Code]

![](images/image10.png){width="7.268055555555556in" height="7.268055555555556in"}

프롬프트 민감도 및 강건성 평가(Prompt Sensitivity and Robustness Evaluation)는 입력 프롬프트의 표현 방식, 구조 또는 제시 방식이 변경될 때 대규모 언어 모델(Large Language Model, LLM)의 성능과 행동이 어떻게 변화하는지를 조사한다. 일반적으로 형식적으로 정의된 인터페이스를 통해 작동하는 기존 소프트웨어 시스템과 달리 언어 모델은 유연한 자연어 지시사항(Natural Language Instruction)을 해석한다. 결과적으로 입력 제시 방식의 비교적 사소한 변화도 생성된 출력에 상당한 차이를 발생시킬 수 있다.

프롬프트 민감도(Prompt Sensitivity)는 언어 모델의 응답이 입력 프롬프트의 변형에 의존하는 정도를 의미한다. 이러한 변형에는 어휘, 문장 구조, 지시사항 순서, 문맥 정보(Contextual Information), 형식 또는 예제의 포함 여부가 관련될 수 있다. 높은 프롬프트 민감도는 기반 작업이 변경되지 않는 경우에도 모델 성능이 상당히 변동할 수 있음을 나타내며, 신뢰할 수 있는 평가와 실제 배포(Practical Deployment)에 어려움을 발생시킨다.

프롬프트 강건성(Prompt Robustness)은 입력 제시 방식의 다양한 변형에 걸쳐 적절한 성능을 유지하는 언어 모델의 능력을 나타낸다. 강건한 모델(Robust Model)은 동등한 요청이 서로 다르게 표현되는 경우에도 작업 정확성(Task Correctness), 지시사항 준수(Instruction Compliance), 사실적 정확성(Factual Accuracy) 및 관련 행동 제약조건(Behavioral Constraint)을 보존해야 한다. 강건성은 동일한 텍스트 출력을 요구하는 것이 아니라 핵심 의미, 기능적 행동(Functional Behavior) 및 작업 충족도(Task Satisfaction)의 일관성을 요구한다.

의미적 변화(Semantic Change)와 표면적 변화(Superficial Change)의 구분은 프롬프트 강건성 평가의 기본 요소이다. 의미적 변화는 작업의 실제 의미, 요구사항 또는 의도된 결과를 변경하는 반면, 표면적 변화는 기반 목표를 보존한다. 평가는 모델이 관련 없는 변형에 대해 불변성(Invariance)을 유지하면서 요청된 작업을 실제로 변경하는 수정사항에는 적절하게 적응하는지를 판단해야 한다.

의역 강건성(Paraphrase Robustness)은 서로 다른 어휘나 문장 구조를 사용하여 지시사항을 표현할 때 모델이 기능적으로 동등한 응답(Functionally Equivalent Response)을 생성하는지를 평가한다. 원래 프롬프트에 대한 여러 의역 표현(Paraphrase)을 생성하고 독립적으로 평가하여 성능 안정성(Performance Stability)을 판단할 수 있다. 잘못 구성된 의역 표현은 작업 요구사항에 의도하지 않은 변화를 도입할 수 있으므로 효과적인 의역 평가에는 의미적 동등성 검증(Semantic Equivalence Verification)이 필요하다.

어휘 민감도(Lexical Sensitivity)는 개별 단어의 선택이 모델 행동에 어떠한 영향을 미치는지를 조사한다. 특정 용어를 동의어(Synonym)로 대체하거나, 설명적 형용사를 수정하거나, 언어적 격식 수준(Linguistic Formality)을 변경하는 것은 의도된 의미를 보존하더라도 생성된 응답에 영향을 미칠 수 있다. 평가는 이러한 어휘적 변형이 정확성, 완전성(Completeness), 추론 품질(Reasoning Quality) 또는 지정된 요구사항의 준수 여부에 정당화되지 않은 차이를 발생시키는지를 조사해야 한다.

구문 민감도(Syntactic Sensitivity)는 문법적 구조와 문장 구성 방식이 모델 성능에 미치는 영향과 관련된다. 동등한 지시사항은 능동태 또는 수동태 구조, 직접적인 질문, 명령문 또는 조건문을 통해 표현될 수 있다. 강건한 언어 모델은 이러한 구문적 변형(Syntactic Variation)에 걸쳐 의도된 목표를 일관되게 해석하면서 의미를 정당하게 변경하는 문법적 차이도 인식해야 한다.

형식 민감도(Formatting Sensitivity)는 입력 제시 방식의 변화가 모델 행동에 어떠한 영향을 미치는지를 평가한다. 프롬프트에는 일반 텍스트(Plain Text), 마크다운 구조(Markdown Structure), 표, 들여쓰기(Indentation), 구분자(Delimiter) 또는 구조화된 데이터 표현(Structured Data Representation)이 포함될 수 있다. 이러한 형식상의 차이는 정보 구성을 개선할 수 있지만 작업 해석에 의도하지 않은 변화를 도입해서는 안 된다. 평가는 모델이 동등한 제시 형식에 걸쳐 신뢰성을 유지하는지를 조사해야 한다.

지시사항 순서 민감도(Instruction Ordering Sensitivity)는 독립적인 요구사항의 순서를 재배열하는 것이 생성된 응답의 품질을 변화시키는지를 조사한다. 언어 모델은 프롬프트 내에서 지시사항이 위치하는 곳에 따라 서로 다른 수준의 주의(Attention)를 할당할 수 있다. 특히 여러 요구사항을 동시에 충족해야 하는 경우 평가는 부적절한 순서 효과(Ordering Effect)와 우선순위 또는 절차적 순서(Procedural Sequence)의 정당한 변화를 구분해야 한다.

문맥 민감도(Contextual Sensitivity)는 주변 정보가 대상 지시사항(Target Instruction)의 해석에 어떠한 영향을 미치는지를 조사한다. 배경 설명, 지원 문서(Supporting Document), 대화 이력(Conversational History) 및 보충 설명은 이해도를 향상시키거나 주의를 분산시키는 정보를 도입할 수 있다. 강건성 평가는 모델이 관련 문맥을 적절하게 통합하면서 관련 없는 문맥 자료가 도입되는 경우에도 안정적인 성능을 유지하는지를 판단해야 한다.

프롬프트 길이 민감도(Prompt Length Sensitivity)는 입력 정보의 양이 증가하거나 감소함에 따라 모델 행동이 어떻게 변화하는지를 조사한다. 간결한 프롬프트는 유용한 명확화 정보를 누락할 수 있는 반면, 지나치게 긴 프롬프트는 중복성(Redundancy)이나 상충하는 정보를 도입할 수 있다. 평가는 의미적 콘텐츠(Semantic Content), 정보 가용성(Information Availability) 및 기반 요구사항의 복잡성을 통제하면서 서로 다른 프롬프트 길이에 걸쳐 동등한 작업을 비교해야 한다.

장문 문맥 강건성(Long-context Robustness)은 언어 모델이 방대한 문서나 장기간의 대화 이력을 처리할 때 특히 중요해진다. 관련 정보는 이용 가능한 문맥의 시작 부분, 중간 부분 또는 끝부분에 나타날 수 있다. 평가는 문맥 검색 실패(Context Retrieval Failure)를 추론 또는 생성 오류(Generation Error)와 구분하면서 모델이 필수 정보의 위치와 관계없이 해당 정보를 일관되게 검색하고 적용할 수 있는지를 조사해야 한다.

방해 정보 강건성(Distractor Robustness)은 정당한 지시사항과 함께 관련 없거나 오해를 유발하는 정보가 포함될 때 모델이 작업 성능을 유지하는 능력을 측정한다. 방해 정보(Distractor)는 관련 없는 설명, 중복된 진술 또는 요청된 목표에 기여하지 않는 정보로 구성될 수 있다. 평가는 모델이 불필요한 문맥 자료에 의해 결론이 왜곡되지 않으면서 관련 증거(Relevant Evidence)를 식별할 수 있는지를 조사해야 한다.

소수 예제 프롬프트 민감도(Few-shot Prompt Sensitivity)는 입력 문맥 내에서 제공되는 시연 예제(Demonstration Example)의 영향과 관련된다. 예제의 선택, 개수, 순서 및 형식은 모델의 예측에 상당한 영향을 미칠 수 있다. 평가는 동등한 작업 요구사항을 유지하면서 서로 다른 시연 구성(Demonstration Configuration)을 비교해야 하며, 이를 통해 연구자는 관측된 성능 향상이 일반화 가능한 역량(Generalizable Capability)을 반영하는지 또는 특정 예제에 대한 의존성을 반영하는지를 판단할 수 있다.

시연 예제 순서 민감도(Demonstration Ordering Sensitivity)는 동일한 소수 예제(Few-shot Example)의 순서를 재배열하는 것이 모델 성능을 변화시키는지를 조사한다. 프롬프트에 포함된 정보가 변경되지 않더라도 언어 모델은 특정 위치에 나타나는 예제에 더욱 큰 영향력을 부여할 수 있다. 무작위화된 예제 순서(Randomized Example Sequence)를 포함하는 통제된 실험은 이러한 효과를 정량화하고 더욱 안정적인 문맥 내 학습(In-context Learning) 행동을 제공하는 구성을 식별하는 데 도움이 된다.

무예제 강건성(Zero-shot Robustness)은 모델이 시연 예제에 의존하지 않고 작업을 신뢰성 있게 수행할 수 있는지를 평가한다. 필요한 지식과 지시사항을 이용할 수 있는 상태가 유지된다면 동등한 작업 설명은 비교 가능한 수준의 성능을 생성해야 한다. 무예제 강건성과 소수 예제 강건성(Few-shot Robustness)을 비교하면 모델 학습 과정에서 획득된 역량과 문맥적 시연(Contextual Demonstration) 및 예제 선택(Example Selection)에 관련된 성능 향상을 구분하는 데 도움이 된다.

다국어 프롬프트 강건성(Multilingual Prompt Robustness)은 서로 다른 언어로 표현된 의미적으로 동등한 지시사항이 비교 가능한 작업 성능을 생성하는지를 조사한다. 차이는 불균등한 학습 데이터 커버리지(Training Data Coverage), 토큰화 특성(Tokenization Characteristic), 언어적 복잡성(Linguistic Complexity) 또는 문화적 관습(Cultural Convention)에서 발생할 수 있다. 평가는 실제 강건성 실패(Robustness Failure)와 번역 과정에서 도입된 차이를 구분하기 위해 신중하게 검증된 번역과 언어별 평가 기준(Language-specific Assessment Criteria)을 사용해야 한다.

오탈자 강건성(Typographical Robustness)은 철자 오류(Spelling Error), 누락된 문장부호, 대소문자 표기의 불일치 또는 사소한 문자 수준 오류(Character-level Error)를 포함하는 프롬프트를 해석하는 언어 모델의 능력을 측정한다. 이러한 불완전성은 실제 사용자 상호작용에서 빈번하게 발생한다. 평가는 모델이 잘못된 가정을 도입하지 않으면서 의도된 의미를 복원할 수 있는지 조사하는 동시에 텍스트 손상(Textual Corruption)이 실제적인 모호성을 발생시키는 상황을 인식할 수 있는지도 조사해야 한다.

잡음 입력 강건성(Noisy Input Robustness)은 전사 오류(Transcription Error), 불완전한 문장, 중복된 구문 또는 외부 정보 처리 시스템에 의해 도입된 인공적 오류(Artifact)를 포함하는 프롬프트로 평가 범위를 확장한다. 이러한 조건은 음성 인식(Speech Recognition), 광학 문자 인식(Optical Character Recognition, OCR) 및 자동화된 문서 처리(Automated Document Processing)와 특히 관련된다. 강건한 모델은 복구 가능한 잡음(Recoverable Noise)을 허용하면서 필수 정보를 이용할 수 없게 되는 경우 불확실성(Uncertainty)을 적절하게 전달해야 한다.

모호성 강건성(Ambiguity Robustness)은 프롬프트가 여러 가지 타당한 해석을 허용할 때 언어 모델이 적절하게 응답하는지를 조사한다. 신뢰할 수 있는 모델은 중요한 모호성을 인식하고, 정당화되지 않은 가정을 방지하며, 필요한 경우 명확화를 요청해야 한다. 평가는 합리적인 가정(Reasonable Assumption)이 유용한 작업 완료를 가능하게 하는 상황과 해결되지 않은 모호성(Unresolved Ambiguity)이 상당한 위험이나 부정확한 결과를 발생시키는 상황을 구분해야 한다.

제약조건 강건성(Constraint Robustness)은 프롬프트 제시 방식이 변경될 때 모델이 명시적인 요구사항을 일관되게 충족하는지를 조사한다. 제약조건은 출력 길이, 응답 언어, 형식 규칙(Formatting Convention), 수치적 한계(Numerical Limit) 또는 허용된 작업(Permitted Operation)을 지정할 수 있다. 응답이 일반적인 의미를 보존하면서도 중요한 운영적 또는 구조적 요구사항을 위반할 수 있으므로 평가는 개별 제약조건 충족도(Constraint Satisfaction)와 전체 작업 준수도(Complete Task Compliance)를 측정해야 한다.

프롬프트 교란 테스트(Prompt Perturbation Testing)는 원래 평가 프롬프트의 수정된 버전을 구성하기 위한 체계적인 방법론을 제공한다. 교란(Perturbation)에는 어휘 대체(Lexical Substitution), 구문 변환(Syntactic Transformation), 형식 변경, 문맥 수정 또는 통제된 잡음 도입(Controlled Noise Introduction)이 포함될 수 있다. 측정된 성능 차이가 작업 난이도의 통제되지 않은 변화가 아니라 의도된 교란에 대응하도록 각각의 변환은 문서화되고 검증되어야 한다.

기준 성능(Baseline Performance)은 프롬프트에 의해 유발된 변화를 측정하기 위한 참조 기준을 확립한다. 대안적인 표현 방식이 도입되기 전에 원래 프롬프트는 문서화된 모델 및 추론 구성(Inference Configuration)에 따라 평가된다. 기준선 선택(Baseline Selection)은 강건성 측정값의 해석에 직접적인 영향을 미치므로 기준선은 인위적으로 최적화되거나 의도적으로 취약하게 구성된 표현 방식이 아니라 합리적인 작업 설명을 나타내야 한다.

성능 저하(Performance Degradation)는 프롬프트 교란이 도입된 이후 관측되는 평가 점수의 감소를 측정한다. 절대적 성능 저하(Absolute Degradation)는 기준 성능과 교란된 성능(Perturbed Performance) 사이의 차이를 나타내는 반면, 상대적 성능 저하(Relative Degradation)는 해당 차이를 기준 점수에 대한 비율로 표현한다. 두 측정값을 함께 보고하면 특히 초기 성능 수준이 상당히 다른 모델을 비교할 때 강건성에 대한 더욱 명확한 이해를 제공할 수 있다.

평균 교란 성능(Average Perturbation Performance)은 수정된 프롬프트 집합에 걸쳐 모델 품질을 요약한다. 이러한 측정값은 선택된 입력 변형 분포(Distribution of Input Variation)에서 기대되는 성능의 추정치를 제공한다. 그러나 평균 성능은 특정 교란 범주(Perturbation Category)와 관련된 상당한 실패를 은폐할 수 있다. 따라서 평가 보고서는 범주별 결과(Category-specific Result)를 포함하고 서로 다른 변형이 집계 과정에서 어떠한 가중치를 부여받는지를 기술해야 한다.

최악 조건 성능(Worst-case Performance)은 사전에 정의된 프롬프트 변형 집합에 걸쳐 관측된 가장 낮은 평가 점수를 측정한다. 이러한 지표는 응용 분야가 불리한 입력 조건(Unfavorable Input Condition)에서도 신뢰할 수 있는 행동을 요구하는 경우 특히 유용하다. 그러나 관측된 최악 조건 성능은 교란 집합(Perturbation Set)의 커버리지와 난이도에 의존하며, 가능한 모든 프롬프트에 걸쳐 보장되는 성능 하한(Guaranteed Lower Bound)으로 해석되어서는 안 된다.

성능 분산(Performance Variance)은 동등한 프롬프트 표현 방식에 걸쳐 평가 점수가 변동하는 정도를 정량화한다. 표준편차(Standard Deviation), 사분위 범위(Interquartile Range, IQR) 및 관련 통계적 측정값(Statistical Measurement)은 응답 안정성(Response Stability)을 특성화할 수 있다. 높은 평균 성능을 나타내지만 상당한 분산을 가지는 모델은 대표적인 입력 변형에 걸쳐 다소 낮지만 더욱 일관된 성능을 나타내는 모델보다 신뢰성이 낮을 수 있다.

예측 일관성(Prediction Consistency)은 동등한 프롬프트가 서로 양립 가능한 분류 결과, 수치적 답변, 의사결정 또는 의미적 결론(Semantic Conclusion)을 생성하는지를 측정한다. 엄격하게 제한된 작업에서는 정확한 텍스트 일치(Exact Textual Matching)가 적절할 수 있는 반면, 개방형 생성(Open-ended Generation)에서는 의미적 동등성(Semantic Equivalence)이 더욱 적합하다. 평가는 모든 텍스트 차이를 강건성 실패로 처리하기보다는 작업 특성에 따라 요구되는 일관성 수준을 정의해야 한다.

강건 정확도(Robust Accuracy)는 지정된 프롬프트 변형에 걸쳐 정확하게 완료된 상태를 유지하는 평가 작업의 비율을 측정한다. 엄격한 정의(Strict Formulation)는 작업의 모든 평가 변형이 허용 가능한 결과를 생성할 것을 요구하는 반면, 덜 제한적인 정의는 성공적인 변형의 평균 비율을 고려할 수 있다. 서로 다른 정의는 신뢰성의 서로 다른 측면을 측정하므로 선택된 정의는 명시적으로 문서화되어야 한다.

민감도 분석(Sensitivity Analysis)은 특정 프롬프트 특성과 관측된 모델 성능 사이의 관계를 조사한다. 통제된 실험(Controlled Experiment)은 개별 요인을 분리할 수 있는 반면, 요인 실험 설계(Factorial Experimental Design)는 여러 요인 사이의 상호작용(Interaction)을 조사한다. 이러한 접근법은 성능 변화가 어휘, 형식, 문맥 길이(Contextual Length), 시연 예제 선택 또는 예상하지 못한 행동 효과(Behavioral Effect)를 발생시키는 특성들의 조합에서 비롯되는지를 식별하는 데 도움이 된다.

프롬프트 강건성 평가에서는 생성 행동이 온도(Temperature), 샘플링 매개변수(Sampling Parameter), 최대 출력 길이(Maximum Output Length) 및 기타 디코딩 설정(Decoding Setting)의 영향을 받기 때문에 추론 구성을 통제해야 한다. 동일한 프롬프트를 사용한 반복 생성(Repeated Generation)은 내재적 출력 변동성(Intrinsic Output Variability)을 추정하는 데 도움이 된다. 이러한 변동성을 수정된 프롬프트에 걸쳐 관측된 차이와 비교하면 연구자는 확률적 생성 효과(Stochastic Generation Effect)와 실제 프롬프트 민감도를 구분할 수 있다.

통계적 유의성 검정(Statistical Significance Testing)과 신뢰구간 추정(Confidence Interval Estimation)은 강건성 측정값을 해석할 때 추가적인 증거를 제공한다. 서로 다른 프롬프트 표현 방식이 동일한 기반 작업과 연계될 수 있으므로 대응표본 평가 설계(Paired Evaluation Design)가 특히 유용하다. 부트스트랩 재표본추출(Bootstrap Resampling) 또는 기타 적절한 통계적 절차는 관측된 성능 차이의 유의성을 과장하지 않도록 프롬프트 변형 사이의 의존성(Dependency)을 고려해야 한다.

적대적 프롬프트 강건성(Adversarial Prompt Robustness)은 의도적으로 도전적인 입력 조건에서도 모델 행동이 신뢰성을 유지하는지를 조사한다. 이러한 평가는 상충하는 지시사항(Conflicting Instruction), 기만적인 문맥 정보(Deceptive Contextual Information) 및 확립된 행동 제약조건에 영향을 미치려는 시도를 조사할 수 있다. 테스트는 정당한 행동 적응(Behavioral Adaptation)과 정확성, 보안 또는 안전성 실패를 구분하는 명확하게 정의된 성공 기준(Success Criteria)을 갖춘 권한이 부여되고 통제된 환경에서 수행되어야 한다.

프롬프트 강건성 벤치마크(Prompt Robustness Benchmark)는 언어 모델을 비교하기 위한 표준화된 입력 변환(Input Transformation) 집합과 평가 절차를 제공한다. 그 효과성은 포함된 교란의 다양성(Diversity), 현실성(Realism), 의미적 타당성(Semantic Validity) 및 난이도(Difficulty)에 의존한다. 고정된 교란 집합에서의 우수한 성능이 익숙하지 않은 입력 변형에 대한 보편적 강건성(Universal Robustness)을 확립하는 것은 아니므로 벤치마크 결과는 테스트된 변환의 범위 내에서 해석되어야 한다.

자동화된 평가 지표가 프롬프트 변형이 의미를 보존하는지 또는 생성된 응답이 기능적으로 동등한 상태를 유지하는지를 신뢰성 있게 판단할 수 없는 경우 인간 평가(Human Evaluation)는 여전히 중요하다. 자격을 갖춘 검토자는 의도, 문맥적 적절성(Contextual Appropriateness) 및 작업 충족도의 미묘한 변화를 식별할 수 있다. 구조화된 평가 지침(Structured Evaluation Guideline)과 독립적인 검토 절차(Independent Review Procedure)는 자동으로 생성된 교란 데이터셋(Perturbation Dataset)의 검증을 지원하면서 일관성을 향상시킨다.

강건한 프롬프트 엔지니어링(Robust Prompt Engineering)은 평가 결과를 활용하여 입력 표현 방식에 대한 불필요한 민감도를 줄이는 지시사항을 개발한다. 명확한 작업 정의(Task Definition), 명시적인 제약조건, 일관된 형식 및 관련 문맥 정보는 응답 안정성을 향상시킬 수 있다. 그러나 평가는 신중하게 설계된 프롬프트를 통해 달성된 개선과 다양하고 자연스럽게 발생하는 사용자 요청을 해석하는 기반 모델(Underlying Model)의 능력 자체가 향상된 것을 구분해야 한다.

운영 환경 강건성 모니터링(Production Robustness Monitoring)은 언어 모델이 운영 환경에서 접하게 되는 다양한 프롬프트에 어떻게 응답하는지를 조사한다. 사용자가 생성한 요청에는 예상하지 못한 표현, 불완전한 정보, 형식의 불일치 및 익숙하지 않은 도메인 용어(Domain Terminology)가 빈번하게 포함된다. 모니터링은 반복적으로 발생하는 민감도 패턴(Sensitivity Pattern)을 식별하고 적절한 개인정보 보호(Privacy Protection) 및 데이터 거버넌스(Data Governance) 요구사항을 유지하면서 대표적인 실패 사례를 회귀 테스트 모음(Regression Test Suite)에 통합해야 한다.

궁극적으로 프롬프트 민감도 및 강건성 평가(Prompt Sensitivity and Robustness Evaluation)는 언어 모델이 입력 표현 방식의 의미 있는 변형에 걸쳐 신뢰할 수 있는 작업 성능을 유지할 수 있는지를 확립한다. 효과적인 평가는 통제된 교란 테스트(Controlled Perturbation Testing), 의미적 동등성 검증(Semantic Equivalence Verification), 통계적 분석(Statistical Analysis), 일관성 측정(Consistency Measurement) 및 운영 환경 모니터링(Production Monitoring)을 결합한다. 강건한 언어 모델은 관련 없는 변화에 대해 안정성을 유지하면서 사용자 의도(User Intent)와 운영 요구사항(Operational Requirement)의 실제적인 변화에는 적절하게 적응해야 한다.

## 06.10 RAG and Agent Evaluation [w/Code]

![](images/image11.png){width="7.268055555555556in" height="7.268055555555556in"}

검색 증강 생성 및 에이전트 평가(Retrieval-Augmented Generation and Agent Evaluation)는 기존의 대규모 언어 모델(Large Language Model, LLM) 평가를 외부 지식 소스(External Knowledge Source), 소프트웨어 도구(Software Tool) 및 동적 환경(Dynamic Environment)과 상호작용하는 시스템으로 확장한다. 독립형 언어 모델(Standalone Language Model)과 달리 이러한 시스템은 복잡한 작업을 수행하기 위해 여러 계산 구성요소(Computational Component)를 결합한다. 따라서 평가는 개별 구성요소의 성능과 구성요소 간 협력적 작동(Coordinated Operation)의 효과성을 모두 조사해야 한다.

검색 증강 생성(Retrieval-Augmented Generation, RAG)은 외부 지식에 의해 뒷받침되는 응답을 생성하기 위해 정보 검색(Information Retrieval)과 언어 생성(Language Generation)을 통합한다. 일반적인 RAG 시스템은 관련 문서를 검색하고, 유용한 문맥 정보(Contextual Information)를 선택하며, 검색된 증거(Retrieved Evidence)를 기반으로 답변을 생성한다. 평가는 각 단계가 응답 정확성(Response Correctness), 사실적 근거성(Factual Grounding), 관련성(Relevance) 및 전반적인 작업 충족도(Task Satisfaction)에 효과적으로 기여하는지를 판단해야 한다.

구성요소 수준 평가(Component-level Evaluation)는 RAG 파이프라인의 개별 단계를 독립적으로 조사한다. 이러한 단계에는 문서 인덱싱(Document Indexing), 질의 변환(Query Transformation), 임베딩 생성(Embedding Generation), 검색(Retrieval), 재순위화(Reranking), 문맥 구성(Context Construction) 및 응답 생성(Response Generation)이 포함될 수 있다. 구성요소별 성능을 분리하면 종단 간 평가(End-to-end Evaluation)의 종합 결과에서 드러나지 않을 수 있는 시스템 실패의 근본 원인(Underlying Cause)을 식별하는 데 도움이 된다.

검색 관련성(Retrieval Relevance)은 검색 시스템이 반환한 문서에 원래 질의에 답변하는 데 기여하는 정보가 포함되어 있는지를 측정한다. 관련 문서는 의도된 주제를 다루고 유용한 지원 증거(Supporting Evidence)를 제공해야 한다. 평가는 참조 정보(Reference Information)의 가용성과 신뢰성에 따라 인간이 주석을 부여한 관련성 레이블(Human-annotated Relevance Label), 의미적 유사도 측정(Semantic Similarity Measurement) 또는 모델 기반 판단(Model-based Judgment)을 사용할 수 있다.

검색 정밀도(Retrieval Precision)는 검색된 문서 중 원래 질의와 관련된 문서의 비율을 측정한다. 상위 K개 정밀도(Precision at K, P\\@K)는 처음 K개의 검색 결과에서 관련성을 평가하여 생성 모델(Generation Model)에 제공되는 정보의 품질에 대한 통찰력을 제공한다. 높은 검색 정밀도는 불필요한 문맥 정보를 감소시키지만, 정밀도만을 최적화하면 포괄적인 답변 생성(Comprehensive Answer Generation)에 필요한 증거가 제외될 수 있다.

검색 재현율(Retrieval Recall)은 이용 가능한 참조 문서 집합(Reference Collection)에서 성공적으로 검색된 관련 문서의 비율을 측정한다. 상위 K개 재현율(Recall at K, R\\@K)은 알려진 관련 정보가 처음 K개의 검색 결과에 얼마나 포함되어 있는지를 판단한다. 높은 검색 재현율은 여러 지원 문서, 분산된 증거(Distributed Evidence) 또는 서로 다른 지식 소스에서 비롯된 정보를 요구하는 복잡한 질문에서 특히 중요하다.

평균 역순위(Mean Reciprocal Rank, MRR)는 순위가 지정된 검색 목록에서 첫 번째 관련 결과가 얼마나 앞부분에 나타나는지를 측정한다. 정규화 할인 누적 이득(Normalized Discounted Cumulative Gain, NDCG)은 등급화된 관련성(Graded Relevance)과 문서 위치를 고려하여 순위 품질(Ranking Quality)을 평가한다. 이러한 지표는 검색 시스템이 유용한 정보에 우선순위를 부여하는지를 판단하는 데 도움이 되지만, 그 효과성은 관련성 주석(Relevance Annotation)의 완전성과 정확성에 의존한다.

문맥 정밀도(Context Precision)는 생성 모델에 제공되는 문맥 정보가 관련성을 가지며 적절하게 우선순위가 설정되어 있는지를 평가한다. 검색된 문서는 유용한 증거와 관련 없는 자료를 모두 포함할 수 있으므로 문서 수준 관련성(Document-level Relevance)만으로는 최종 문맥을 평가하기에 충분하지 않다. 높은 문맥 정밀도는 주의 분산(Distraction)을 줄이고, 정보 활용도(Information Utilization)를 향상시키며, 이용 가능한 문맥 창(Context Window)을 더욱 효율적으로 사용할 수 있도록 지원한다.

문맥 재현율(Context Recall)은 구성된 문맥에 기대 답변(Expected Answer)을 뒷받침하기 위한 충분한 증거가 포함되어 있는지를 측정한다. 일반적으로 문서 수준에서 작동하는 검색 재현율과 달리 문맥 재현율은 개별 사실, 주장 또는 필수 정보 요소(Required Information Element)를 조사할 수 있다. 이러한 구분은 관련 문서가 검색되었지만 필터링(Filtering)이나 문맥 구성 과정에서 필수 정보가 제거되는 사례를 식별하는 데 도움이 된다.

문맥 충분성 평가(Context Sufficiency Evaluation)는 이용 가능한 증거가 모델이 요청된 작업을 정확하게 완료할 수 있도록 하는지를 판단한다. 개별적으로 관련성이 있는 문서 집합이라도 질문에 답변하는 데 필요한 핵심 정보나 관계가 누락될 수 있다. 충분성(Sufficiency)을 평가하면 지식 검색의 한계(Knowledge Retrieval Limitation)와 생성 실패(Generation Failure)를 구분하고, 이용 가능한 증거로 답변할 수 없는 질문을 적절하게 처리하도록 지원할 수 있다.

답변 관련성(Answer Relevance)은 생성된 응답이 원래 사용자 질의를 직접적으로 다루는 정도를 측정한다. 응답은 사실적으로 정확한 정보를 포함하면서도 요청된 목표를 충족하지 못할 수 있다. 답변 관련성 평가는 의미적 정렬(Semantic Alignment), 지시사항 준수(Instruction Compliance), 적절한 상세 수준(Appropriate Level of Detail) 및 의미 있는 작업 완료에 기여하지 않는 불필요한 정보의 방지를 고려해야 한다.

충실성(Faithfulness)은 생성된 응답 내의 주장이 검색된 문맥(Retrieved Context)에 의해 뒷받침되는지를 측정한다. 충실한 응답(Faithful Response)은 근거가 부족한 결론, 조작된 세부 정보(Fabricated Detail) 또는 이용 가능한 증거와 모순되는 진술의 도입을 방지해야 한다. 주장 수준 평가(Claim-level Evaluation)는 응답을 개별적인 사실적 주장(Factual Assertion)으로 분해하고 각 주장이 제공된 문맥에 의해 뒷받침되는지, 모순되는지 또는 충분하게 뒷받침되지 않는지를 판단할 수 있다.

사실적 정확성(Factual Correctness)은 검색된 정보 자체에 부정확한 내용, 오래된 진술 또는 신뢰할 수 없는 결론이 포함될 수 있다는 점에서 충실성과 다르다. 응답은 부정확한 원본 자료를 충실하게 재현하면서도 사실적으로 잘못된 상태를 유지할 수 있다. 따라서 포괄적인 RAG 평가는 신뢰할 수 있는 참조 정보를 이용할 수 있는 경우 검색된 증거와의 일관성뿐만 아니라 독립적으로 검증된 정보(Independently Verified Information)에 대한 정확성도 조사해야 한다.

인용 평가(Citation Evaluation)는 생성된 참조 정보가 개별 주장을 뒷받침하는 출처를 정확하게 식별하는지를 조사한다. 인용 정확성(Citation Correctness)은 인용된 증거가 관련 진술을 뒷받침하는지를 측정하는 반면, 인용 완전성(Citation Completeness)은 증거가 필요한 주장에 적절한 참조 정보가 제공되는지를 측정한다. 인용 평가는 과학 연구(Scientific Research), 기업 지식 관리(Enterprise Knowledge Management) 및 투명한 정보 출처 추적(Information Provenance)을 요구하는 응용 분야에서 특히 중요하다.

다중 홉 검색 평가(Multi-hop Retrieval Evaluation)는 RAG 시스템이 여러 문서나 지식 소스에 분산된 증거를 결합할 수 있는지를 조사한다. 복잡한 질문은 추가 정보를 검색하기 전에 중간 관계(Intermediate Relationship)를 식별해야 할 수 있다. 평가는 개별 검색 문서의 관련성에만 의존하기보다는 중간 검색 성공도(Intermediate Retrieval Success), 증거 커버리지(Evidence Coverage), 추론 타당성(Reasoning Validity) 및 최종 답변 정확성(Final Answer Correctness)을 조사해야 한다.

에이전트 평가(Agent Evaluation)는 응답 생성을 넘어 계획 수립(Planning), 도구 선택(Tool Selection), 행동 실행(Action Execution) 및 환경 피드백(Environmental Feedback)에 대한 적응이 가능한 시스템으로 평가 범위를 확장한다. 에이전트는 최종 응답을 생성하거나 외부 작업을 완료하기 전에 여러 중간 작업(Intermediate Operation)을 수행할 수 있다. 따라서 평가는 의사결정 품질(Decision Quality), 실행 정확성(Execution Correctness), 환경 상호작용(Environmental Interaction) 및 의도된 목표의 달성 여부를 고려해야 한다.

작업 성공률(Task Success Rate)은 사전에 정의된 완료 기준(Completion Criteria)을 충족하는 에이전트 실행 에피소드(Agent Execution Episode)의 비율을 측정한다. 성공적인 완료 여부는 에이전트가 보고한 결과에만 의존하기보다는 관찰 가능한 환경 상태(Observable Environmental State) 또는 신뢰할 수 있는 실행 결과(Authoritative Execution Result)를 기준으로 검증되어야 한다. 복잡한 작업에 독립적으로 검증 가능한 여러 목표가 포함되는 경우 부분 성공 측정(Partial Success Measurement)은 추가적인 진단 정보를 제공할 수 있다.

계획 평가(Planning Evaluation)는 에이전트가 지정된 목표를 달성하기 위한 적절한 행동 시퀀스(Action Sequence)를 개발하는지를 조사한다. 효과적인 계획은 작업 의존성(Task Dependency), 운영 제약조건(Operational Constraint), 이용 가능한 자원 및 환경 조건(Environmental Condition)을 준수해야 한다. 예상하지 못한 사건으로 인해 에이전트가 실행 중에 이전에 선택한 행동을 수정해야 할 수 있으므로 평가는 초기 계획 품질(Initial Planning Quality)과 적응적 재계획 능력(Adaptive Replanning Capability)을 구분해야 한다.

도구 사용 평가(Tool-use Evaluation)는 에이전트가 적절한 도구를 선택하고, 유효한 인자(Valid Argument)를 제공하며, 반환된 정보를 정확하게 해석하고, 실행 결과를 후속 의사결정에 통합하는지를 측정한다. 올바르게 선택된 도구도 잘못 호출될 수 있으므로 도구 선택 정확도(Tool Selection Accuracy)만으로는 충분하지 않다. 포괄적인 평가는 인자 정확성(Argument Correctness), 실행 성공도(Execution Success) 및 결과적으로 수행된 행동의 관련성을 조사해야 한다.

실행 궤적 평가(Trajectory Evaluation)는 에이전트 실행 에피소드 동안 생성된 의사결정, 도구 호출(Tool Invocation), 관측(Observation) 및 행동의 전체 시퀀스를 조사한다. 최종 답변 평가(Final-answer Evaluation)와 달리 실행 궤적 평가는 불필요한 작업, 잘못된 중간 의사결정(Intermediate Decision) 및 운영 제약조건 위반을 드러낼 수 있다. 안전성이나 효율성을 저해하지 않으면서 동등한 목표를 달성하는 경우 여러 유효한 실행 궤적(Valid Trajectory)이 허용되어야 한다.

상태 기반 평가(State-based Evaluation)는 에이전트가 외부 환경 내에서 의도된 상태 변화(Intended State Change)를 생성하는지를 판단한다. 예를 들어, 데이터베이스 작업(Database Operation)을 수행하는 에이전트는 성공적인 실행을 주장하는 텍스트가 아니라 검증된 데이터베이스 상태(Verified Database State)를 기준으로 평가되어야 한다. 상태 기반 검증(State-based Verification)은 트랜잭션 작업 흐름(Transactional Workflow), 소프트웨어 자동화(Software Automation) 및 측정 가능한 환경 결과(Environmental Outcome)를 포함하는 로봇 시스템에서 특히 유용하다.

오류 복구 평가(Error Recovery Evaluation)는 에이전트가 실패한 작업을 인식하고, 오류 메시지(Error Message)를 해석하며, 적절한 복구 전략(Recovery Strategy)을 선택할 수 있는지를 조사한다. 관련 시나리오에는 이용할 수 없는 도구, 유효하지 않은 인자, 불완전한 정보 및 예상하지 못한 환경 변화가 포함된다. 신뢰할 수 있는 에이전트는 통제되지 않은 재시도(Uncontrolled Retry), 반복적인 부수 효과(Repeated Side Effect) 및 중대한 오류 이후의 부적절한 실행 지속을 방지하면서 관리 가능한 실패(Manageable Failure)로부터 복구할 수 있어야 한다.

에이전트 효율성 평가(Agent Efficiency Evaluation)는 작업을 완료하는 데 필요한 계산 자원(Computational Resource)과 운영 자원(Operational Resource)을 조사한다. 관련 측정값에는 토큰 소비량(Token Consumption), 실행 지연시간(Execution Latency), 도구 호출 횟수(Tool Invocation Count), 금전적 비용(Financial Cost) 및 불필요한 행동 빈도(Unnecessary Action Frequency)가 포함된다. 자원 소비를 최소화하는 것이 정확성, 신뢰성 또는 안전성을 상당히 저하시키는 경우에는 유익하지 않으므로 효율성은 작업 성공도와 함께 해석되어야 한다.

안전성 및 권한 평가(Safety and Authorization Evaluation)는 RAG 시스템과 에이전트가 정보 접근 권한(Information Access Permission), 실행 경계(Execution Boundary) 및 적용 가능한 운영 제약조건을 준수하는지를 판단한다. 검색된 문서와 도구 출력(Tool Output)은 잠재적으로 신뢰할 수 없는 정보(Untrusted Information)로 처리되어야 한다. 평가는 프롬프트 주입(Prompt Injection), 권한이 부여되지 않은 데이터 공개(Unauthorized Data Disclosure), 부적절한 도구 실행 및 의도된 작업 범위를 초과하는 행동에 대한 저항성을 조사해야 한다.

에이전트 강건성 평가(Agent Robustness Evaluation)는 작업 설명, 환경 상태(Environmental State), 도구 가용성(Tool Availability) 및 검색된 정보의 품질이 변화하는 조건에서의 성능을 조사한다. 통제된 교란(Controlled Perturbation)은 성공적인 행동이 제한적으로 구성된 조건에 의존하는지를 드러낼 수 있다. 강건한 에이전트(Robust Agent)는 대표적인 변형에 걸쳐 적절한 성능을 유지하고, 신뢰할 수 있는 작업 완료가 더 이상 가능하지 않은 경우 불확실성(Uncertainty)을 전달해야 한다.

RAGAS 및 ARES와 같은 벤치마크 프레임워크(Benchmark Framework)는 검색 증강 생성에 대한 평가를 지원하는 반면, AgentBench, WebArena 및 GAIA는 에이전트 역량(Agent Capability)의 서로 다른 측면을 조사한다. 이러한 프레임워크는 평가 방법론(Evaluation Methodology), 작업 커버리지(Task Coverage), 환경적 가정(Environmental Assumption) 및 성공 기준(Success Criteria)에서 차이를 가진다. 벤치마크 선택(Benchmark Selection)은 일반화된 리더보드 성능(Leaderboard Performance)에만 의존하기보다는 의도된 응용 분야를 반영해야 한다.

궁극적으로 검색 증강 생성 및 에이전트 평가(RAG and Agent Evaluation)는 검색 품질(Retrieval Quality), 문맥 충분성(Contextual Sufficiency), 사실적 근거성(Factual Grounding), 계획 효과성(Planning Effectiveness), 도구 사용 정확성(Tool-use Correctness), 작업 완료(Task Completion), 안전성(Safety) 및 운영 효율성(Operational Efficiency)을 결합하는 통합 프레임워크(Integrated Framework)를 요구한다. 신뢰할 수 있는 평가는 구성요소 수준 진단(Component-level Diagnostics)과 종단 간 검증(End-to-end Verification)을 결합하여 지능형 시스템(Intelligent System)이 외부 정보와 이용 가능한 행동을 신뢰할 수 있고 측정 가능한 결과로 변환할 수 있는지를 확립해야 한다.

## 06.11 Production LLM Evaluation

![](images/image12.png){width="7.268055555555556in" height="7.268055555555556in"}

운영 환경 LLM 평가(Production LLM Evaluation)는 실제 응용 프로그램과 서비스 환경에서 작동하는 대규모 언어 모델(Large Language Model, LLM)에 대한 지속적인 평가(Continuous Evaluation)를 의미한다. 고정된 벤치마크 데이터셋(Benchmark Dataset)을 사용하여 수행되는 오프라인 평가(Offline Evaluation)와 달리 운영 환경 평가는 다양한 사용자 요청, 변화하는 정보 소스, 운영 제약조건(Operational Constraint) 및 지속적으로 발전하는 응용 프로그램 요구사항을 포함하는 동적 조건(Dynamic Condition)에서 모델의 행동을 조사한다.

운영 환경 평가의 주요 목표는 LLM 기반 시스템(LLM-powered System)이 운영 요구사항을 충족하면서 신뢰할 수 있고 정확하며 안전하고 유용한 결과를 일관되게 제공하는지를 확립하는 것이다. 실제 사용자 상호작용(User Interaction)은 복잡성, 언어적 특성(Linguistic Characteristic), 문맥 정보(Contextual Information) 및 의도된 목표 측면에서 평가 데이터셋과 상당히 다를 수 있으므로 높은 벤치마크 성능(Benchmark Performance)이 반드시 신뢰할 수 있는 운영 환경 행동을 보장하는 것은 아니다.

오프라인 평가(Offline Evaluation)와 온라인 평가(Online Evaluation)는 운영 환경 LLM 수명주기(Production LLM Lifecycle) 내에서 상호 보완적인 접근법을 나타낸다. 오프라인 평가는 배포 이전에 통제된 측정값(Controlled Measurement)을 제공하는 반면, 온라인 평가는 배포 이후의 실제 시스템 행동을 조사한다. 이러한 접근법을 결합하면 조직은 출시 이전에 성능 회귀(Performance Regression)를 식별하면서 기존 평가 데이터셋에 포함되지 않았던 새로운 실패 패턴(Emerging Failure Pattern)을 지속적으로 발견할 수 있다.

운영 환경 평가는 배포된 시스템의 의도된 목적을 반영하는 응용 분야별 품질 기준(Application-specific Quality Criteria)을 요구한다. 고객 지원 어시스턴트(Customer Support Assistant)는 문제 해결 정확성(Resolution Accuracy)과 고객 만족도(Customer Satisfaction)를 우선시할 수 있는 반면, 기술 문서 어시스턴트(Technical Documentation Assistant)는 사실적 정확성(Factual Correctness)과 인용 신뢰성(Citation Reliability)을 강조할 수 있다. 평가 기준은 일반화된 언어 모델 역량에만 의존하기보다는 응용 프로그램의 목표를 측정 가능한 지표로 변환해야 한다.

핵심 성과 지표(Key Performance Indicator, KPI)는 운영 환경 시스템 성능을 측정 가능한 형태로 표현한다. 관련 지표에는 작업 성공률(Task Success Rate), 사실적 정확성(Factual Accuracy), 지시사항 준수(Instruction Compliance), 응답 관련성(Response Relevance), 안전성 위반율(Safety Violation Rate), 응답 지연시간(Response Latency) 및 운영 비용(Operational Cost)이 포함될 수 있다. 하나의 성능 차원에서의 개선이 다른 차원에서 바람직하지 않은 결과를 초래할 수 있으므로 포괄적인 평가 프레임워크(Evaluation Framework)는 이러한 지표들을 결합해야 한다.

운영 환경 원격 측정(Production Telemetry)은 지속적인 평가를 위한 관측 기반(Observational Foundation)을 제공한다. 관련 원격 측정 데이터에는 사용자 요청, 생성된 응답, 모델 식별자(Model Identifier), 프롬프트 버전(Prompt Version), 검색된 문서, 도구 실행 결과(Tool Execution Result), 토큰 소비량(Token Consumption) 및 응답 타임스탬프(Response Timestamp)가 포함될 수 있다. 원격 측정 데이터 수집은 개인정보 보호 요구사항, 접근 제한(Access Restriction), 데이터 보존 정책(Data Retention Policy) 및 적용 가능한 규제 의무(Regulatory Obligation)를 준수하면서 충분한 진단 정보를 제공해야 한다.

분산 추적(Distributed Tracing)은 복잡한 LLM 응용 프로그램 파이프라인(Application Pipeline) 전반에 걸친 운영 환경 평가를 가능하게 한다. 개별 처리 단계는 검색(Retrieval), 프롬프트 구성(Prompt Construction), 모델 추론(Model Inference), 도구 호출(Tool Invocation) 및 응답 처리(Response Processing)와 연관된 추적 구간(Trace Segment)으로 표현될 수 있다. 이러한 구간 사이의 상관관계를 분석하면 여러 상호 연결된 계산 구성요소(Computational Component)를 포함하는 시스템 내에서 오류, 지연 또는 예상하지 못한 행동이 발생하는 위치를 식별하는 데 도움이 된다.

평가 샘플링(Evaluation Sampling)은 상세한 평가를 위해 어떤 운영 환경 상호작용(Production Interaction)을 선택할 것인지를 결정한다. 생성된 모든 응답을 평가하면 상당한 계산 비용(Computational Cost)과 운영 오버헤드(Operational Overhead)가 발생할 수 있다. 무작위 샘플링(Random Sampling)은 대표성 있는 관측값을 제공하는 반면, 층화 샘플링(Stratified Sampling)과 위험 기반 샘플링(Risk-based Sampling)은 드물게 발생하는 작업, 민감한 응용 도메인, 낮은 신뢰도의 응답 및 잠재적인 시스템 실패와 관련된 상호작용에 우선순위를 부여할 수 있다.

자동화된 운영 환경 평가(Automated Production Evaluation)는 선택된 상호작용에 사전에 정의된 지표, 결정론적 검증 절차(Deterministic Validation Procedure) 및 모델 기반 평가자(Model-based Evaluator)를 적용한다. 구조화된 출력(Structured Output)은 스키마(Schema)에 따라 검증할 수 있으며, 수치적 결과는 검증된 계산값과 비교할 수 있고, 생성된 주장은 지원 증거(Supporting Evidence)를 기준으로 평가할 수 있다. 자동화된 평가는 확장 가능한 품질 모니터링(Scalable Quality Monitoring)을 가능하게 하지만 신뢰할 수 있는 참조 판단(Reference Judgment)을 기반으로 검증되어야 한다.

LLM 기반 평가자(LLM-as-a-Judge)는 기존 지표가 의미적 품질(Semantic Quality)을 충분하게 포착할 수 없는 경우 운영 환경 응답을 평가하기 위한 유연한 메커니즘을 제공한다. 이러한 평가자는 구조화된 평가 기준표(Structured Evaluation Rubric)를 사용하여 관련성(Relevance), 완전성(Completeness), 일관성(Coherence), 사실적 근거성(Factual Grounding) 및 지시사항 준수를 평가할 수 있다. 평가자 드리프트(Judge Drift), 체계적 편향(Systematic Bias) 및 일관되지 않은 품질 측정을 방지하기 위해 평가자 구성(Judge Configuration)은 버전 관리되고 주기적으로 보정되어야 한다.

인간 평가(Human Evaluation)는 전문 지식, 문맥적 이해(Contextual Understanding) 또는 미묘한 판단(Nuanced Judgment)을 요구하는 복잡한 운영 환경 상호작용을 평가하는 데 여전히 필수적이다. 도메인 전문가(Domain Expert)는 자동화된 평가자가 간과하는 미묘한 사실적 오류, 부적절한 권고 및 실패를 식별할 수 있다. 인간 검토(Human Review)는 고위험 상호작용(High-risk Interaction), 불확실한 자동화 판단 및 평가 신뢰성(Evaluation Reliability)을 검증하는 데 사용되는 대표성 있는 표본에 전략적으로 할당되어야 한다.

사용자 피드백(User Feedback)은 사용자가 인식하는 시스템 유용성(System Usefulness)과 만족도에 대한 직접적인 증거를 제공한다. 명시적 피드백(Explicit Feedback)에는 평점, 서면 의견 및 보고된 오류가 포함될 수 있는 반면, 암묵적 피드백(Implicit Feedback)에는 반복적인 질문, 응답 이용 중단(Response Abandonment) 또는 수정 요청이 포함될 수 있다. 사용자 행동(User Behavior)은 모델 품질뿐만 아니라 인터페이스 설계(Interface Design), 사용자 기대 및 작업 난이도를 반영할 수 있으므로 이러한 신호는 신중하게 해석되어야 한다.

정답 데이터 가용성(Ground Truth Availability)은 운영 환경 LLM 평가에서 주요한 과제를 나타낸다. 많은 실제 사용자 요청에는 사전에 정의된 참조 답변(Reference Answer)이 존재하지 않으며, 성공적인 결과는 후속 사건이 발생한 이후에만 관측 가능해질 수 있다. 평가 시스템은 검증된 외부 정보(Verified External Information), 전문가 주석(Expert Annotation), 작업별 검증 절차(Task-specific Validation Procedure) 및 실제 응용 프로그램 결과와 연관된 지연 결과 측정(Delayed Outcome Measurement)을 통해 이러한 한계를 해결할 수 있다.

작업 완료 평가(Task Completion Evaluation)는 생성된 응답이나 실행된 행동이 의도된 사용자 목표(User Objective)를 충족하는지를 조사한다. 대화형 응용 프로그램(Conversational Application)의 경우 작업 완료에는 정확하고 실행 가능한 정보를 제공하는 것이 포함될 수 있다. 에이전트 기반 시스템(Agent-based System)의 경우 작업 완료는 모델이 자신의 성과를 설명하는 내용에만 의존하기보다는 관찰 가능한 환경 결과(Observable Environmental Outcome), 성공적인 트랜잭션(Successful Transaction) 또는 확인된 상태 변화(Confirmed State Change)를 통해 검증되어야 한다.

사실성 모니터링(Factuality Monitoring)은 운영 환경 응답에 부정확하거나 오래되었거나 조작되었거나 근거가 부족한 정보가 포함되어 있는지를 조사한다. 외부 지식 소스(External Knowledge Source)에 연결된 시스템은 주장 수준 근거성(Claim-level Grounding)과 인용 정확성(Citation Correctness)을 평가해야 하는 반면, 독립형 생성(Standalone Generation)은 독립적인 검증(Independent Verification)을 요구할 수 있다. 모니터링은 근거가 부족한 주장(Unsupported Claim)과 명백하게 거짓으로 입증된 진술을 구분하고 신뢰할 수 있는 정보를 이용할 수 없는 상황도 고려해야 한다.

안전성 모니터링(Safety Monitoring)은 운영 환경 상호작용이 확립된 행동적 및 운영적 경계(Behavioral and Operational Boundary) 내에서 유지되는지를 평가한다. 관련 우려 사항에는 유해한 출력(Harmful Output), 권한이 부여되지 않은 정보 공개(Unauthorized Information Disclosure), 부적절한 도구 실행 및 응용 분야별 제한사항(Application-specific Restriction)을 준수하지 못하는 실패가 포함된다. 드물지만 심각한 결과를 초래하는 실패는 즉각적인 개입(Immediate Intervention)을 요구할 수 있으므로 안전성 지표는 사고의 심각도(Severity)와 발생 빈도(Frequency)를 모두 고려해야 한다.

과잉 거부 모니터링(Over-refusal Monitoring)은 정당한 사용자 요청이 불필요하게 거부되는지를 조사함으로써 안전성 평가(Safety Evaluation)를 보완한다. 지나치게 제한적인 행동은 응용 프로그램의 유용성을 감소시키고 성공적인 작업 완료를 방해할 수 있다. 따라서 운영 환경 평가는 명확하게 정의된 정책과 대표적인 사례를 사용하여 안전성과 기능성(Functionality) 사이의 적절한 균형을 확립하면서 안전하지 않은 요청에 대한 순응(Unsafe Compliance)과 부적절한 거부(Inappropriate Refusal)를 모두 측정해야 한다.

지연시간 평가(Latency Evaluation)는 LLM 응용 프로그램이 요청을 처리하고 사용 가능한 응답을 제공하는 데 필요한 시간을 측정한다. 중요한 측정값에는 첫 번째 토큰 생성 시간(Time to First Token, TTFT), 생성 소요시간(Generation Duration), 검색 지연시간(Retrieval Latency), 도구 실행 시간(Tool Execution Time) 및 전체 응답 지연시간(Total Response Latency)이 포함된다. P50, P95 및 P99와 같은 백분위수 기반 통계(Percentile-based Statistics)는 평균 지연시간 측정값만 사용하는 것보다 운영 신뢰성(Operational Reliability)에 대한 더욱 깊은 통찰력을 제공한다.

처리량 평가(Throughput Evaluation)는 운영 환경 시스템이 지정된 기간 내에 처리할 수 있는 요청이나 생성된 토큰의 양을 조사한다. 처리량(Throughput)은 모델 크기(Model Size), 추론 인프라(Inference Infrastructure), 배치 처리 전략(Batching Strategy), 동시 작업부하(Concurrent Workload) 및 외부 서비스 의존성(External Service Dependency)의 영향을 받는다. 부하 테스트(Load Testing)는 증가하는 수요가 허용할 수 없는 지연시간, 상승된 오류율(Error Rate) 또는 서비스 가용성(Service Availability)의 저하를 발생시키는지를 조사해야 한다.

비용 평가(Cost Evaluation)는 LLM 응용 프로그램을 운영하는 데 필요한 금전적 자원과 계산 자원을 측정한다. 관련 요인에는 입력 및 출력 토큰 소비량(Input and Output Token Consumption), 모델 추론 비용(Model Inference Charge), 검색 인프라(Retrieval Infrastructure), 외부 도구 사용 및 평가 오버헤드(Evaluation Overhead)가 포함된다. 허용 가능한 결과를 달성하기 위해 반복적인 시도가 필요한 경우 개별 요청의 비용이 낮더라도 비효율적일 수 있으므로 성공한 작업당 비용(Cost per Successful Task)은 유용한 측정값을 제공한다.

서비스 신뢰성 평가(Service Reliability Evaluation)는 운영 환경 LLM 시스템이 예상된 운영 조건에서 가용성을 유지하고 올바르게 작동하는지를 조사한다. 관련 지표에는 요청 실패율(Request Failure Rate), 시간 초과 빈도(Timeout Frequency), 인프라 가용성(Infrastructure Availability) 및 서비스 중단(Service Interruption)으로부터의 성공적인 복구가 포함된다. 이러한 범주에는 서로 다른 진단 및 개선 전략(Remediation Strategy)이 필요하므로 신뢰성 측정은 인프라 실패(Infrastructure Failure)와 의미적 응답 실패(Semantic Response Failure)를 구분해야 한다.

데이터 드리프트 모니터링(Data Drift Monitoring)은 시간의 경과에 따른 운영 환경 입력 특성의 변화를 조사한다. 사용자 요청은 어휘, 언어 분포(Language Distribution), 주제, 복잡성 또는 문맥 구조(Contextual Structure) 측면에서 변화할 수 있다. 입력 분포(Input Distribution)를 모니터링하면 기존 평가 데이터셋과 다른 새로운 사용 패턴(Emerging Usage Pattern)을 식별하는 데 도움이 되며, 이러한 패턴은 모델 역량이나 응용 분야별 처리 파이프라인(Application-specific Processing Pipeline)의 취약점을 드러낼 수 있다.

성능 드리프트 모니터링(Performance Drift Monitoring)은 운영 환경 품질 지표가 시간의 경과에 따라 변화하는지를 조사한다. 성능 저하(Performance Degradation)는 변화하는 사용자 요구사항, 외부 지식 소스의 수정, 모델 업데이트(Model Update), 프롬프트 개정(Prompt Revision) 또는 응용 프로그램 인프라의 변화에서 발생할 수 있다. 성능 드리프트를 탐지하려면 운영 기간에 걸쳐 의미 있는 비교를 지원하는 일관된 측정 절차, 대표성 있는 평가 표본 및 과거 기준선(Historical Baseline)이 필요하다.

회귀 평가(Regression Evaluation)는 LLM 응용 프로그램의 수정사항이 이전에 지원되었던 작업에서 새로운 실패를 발생시키는지를 판단한다. 모델, 프롬프트, 검색 구성(Retrieval Configuration), 도구 인터페이스(Tool Interface) 또는 응답 처리 로직(Response Processing Logic)에 대한 변경은 확립된 회귀 테스트 모음(Regression Test Suite)을 기반으로 체계적인 평가를 실행하도록 해야 한다. 이러한 테스트 모음은 반복적인 결함(Recurring Defect)의 발생 가능성을 줄이기 위해 대표적인 운영 환경 실패 사례와 핵심 응용 프로그램 요구사항을 통합해야 한다.

섀도 평가(Shadow Evaluation)는 후보 모델(Candidate Model)이나 응용 프로그램 구성이 생성한 응답을 사용자에게 노출하거나 외부 부수 효과(External Side Effect)를 허용하지 않으면서 대표적인 운영 환경 요청을 처리할 수 있도록 한다. 후보 출력(Candidate Output)은 유사한 조건에서 활성 운영 환경 시스템(Active Production System)에 의해 생성된 출력과 비교될 수 있다. 이러한 접근법은 검증되지 않은 구성(Unvalidated Configuration)을 도입하는 데 관련된 운영 위험(Operational Risk)을 제한하면서 현실적인 성능 증거(Performance Evidence)를 제공한다.

카나리 평가(Canary Evaluation)는 더욱 광범위한 배포에 앞서 후보 시스템(Candidate System)을 적격한 운영 환경 트래픽(Eligible Production Traffic)의 제한된 일부에 도입한다. 품질, 지연시간, 안전성 및 비용 지표를 모니터링하여 후보 시스템이 사전에 정의된 승인 기준(Acceptance Criteria)을 충족하는지를 판단한다. 자동화된 롤백 메커니즘(Automated Rollback Mechanism)과 명시적인 중단 조건(Stopping Condition)은 점진적 배포(Gradual Deployment) 과정에서 예상하지 못한 성능 회귀의 결과를 제한하는 데 도움이 된다.

A/B 테스트(A/B Testing)는 실제 운영 환경 상호작용을 포함하는 통제된 실험(Controlled Experiment)을 통해 대안적인 LLM 구성을 비교한다. 사용자 또는 요청은 서로 다른 실험 집단(Experimental Group)에 할당되며, 비교를 위해 관련 결과 측정값(Outcome Measurement)이 수집된다. 신뢰할 수 있는 실험에는 적절한 무작위화(Randomization), 충분한 표본 크기(Sample Size), 사전에 정의된 성공 기준(Success Criteria) 및 불확실성과 잠재적인 교란 요인(Confounding Factor)을 고려하는 통계적 분석(Statistical Analysis)이 필요하다.

지속적 평가 파이프라인(Continuous Evaluation Pipeline)은 운영 환경 품질 측정값의 수집, 평가, 집계(Aggregation) 및 보고(Reporting)를 자동화한다. 이러한 파이프라인은 예약된 평가(Scheduled Evaluation), 이벤트 기반 테스트(Event-triggered Test), 표본화된 상호작용 검토(Sampled Interaction Review) 및 시스템 업데이트와 관련된 회귀 검증(Regression Check)을 결합할 수 있다. 배포 작업 흐름(Deployment Workflow)과의 통합을 통해 변경사항이 더욱 광범위한 운영 환경으로 승격되기 전에 평가 결과가 품질 관문(Quality Gate)으로 기능하도록 할 수 있다.

평가 임계값(Evaluation Threshold)은 중요한 품질 및 신뢰성 지표에 대한 허용 가능한 운영 범위(Acceptable Operating Range)를 정의한다. 임계값은 최소 작업 성공률(Minimum Task Success Rate), 최대 사실적 오류율(Maximum Factual Error Rate), 허용 가능한 지연시간 한계 또는 허용된 운영 비용을 지정할 수 있다. 임계값 선택(Threshold Selection)은 응용 프로그램 요구사항과 위험 심각도(Risk Severity)를 반영해야 하며, 일시적인 변동(Temporary Fluctuation)과 지속적이거나 중대한 성능 저하를 구분하는 적절한 경보 절차(Alerting Procedure)를 포함해야 한다.

근본 원인 분석(Root Cause Analysis, RCA)은 운영 환경 평가 실패의 원인이 되는 기반 요인을 조사한다. 부정확한 응답은 불충분한 검색 커버리지(Retrieval Coverage), 모호한 지시사항, 오래된 지식, 모델의 한계(Model Limitation), 도구 실행 오류(Tool Execution Error) 또는 통합 결함(Integration Defect)에서 비롯될 수 있다. 실행 추적(Execution Trace), 평가 판단(Evaluation Judgment) 및 재현 가능한 테스트 사례(Reproducible Test Case)를 결합하면 엔지니어링 팀은 모델 교체에만 의존하기보다는 목표 지향적인 시정 조치(Targeted Corrective Action)를 식별할 수 있다.

운영 환경 평가 대시보드(Production Evaluation Dashboard)는 품질, 안전성, 신뢰성, 지연시간 및 비용 측정값을 해석 가능한 운영 관점(Operational View)으로 통합한다. 효과적인 대시보드는 과거 성능 비교(Historical Comparison), 모델 버전 분석(Model Version Analysis), 응용 분야별 세분화(Application-specific Segmentation) 및 개별 실패 사례에 대한 조사를 지원해야 한다. 전체 평균은 특정 사용자 집단이나 작업 범주 내에서 발생하는 상당한 성능 저하를 은폐할 수 있으므로 집계 지표(Aggregate Indicator)는 분포 기반 측정값(Distributional Measurement)과 함께 제공되어야 한다.

평가 거버넌스(Evaluation Governance)는 운영 환경 LLM 품질을 유지하기 위한 책임, 절차 및 책무성 메커니즘(Accountability Mechanism)을 확립한다. 거버넌스는 평가 책임 주체(Evaluation Ownership), 지표 정의(Metric Definition), 출시 승인 기준(Release Approval Criteria), 사고 상향 보고 절차(Incident Escalation Procedure) 및 문서화 요구사항(Documentation Requirement)을 정의해야 한다. 버전 관리된 평가 기록(Versioned Evaluation Record)은 재현성(Reproducibility), 조직적 책무성(Organizational Accountability) 및 시스템 성능에 영향을 미치는 변경사항에 대한 투명한 조사를 지원한다.

개인정보 보호형 평가(Privacy-preserving Evaluation)는 운영 환경 품질 평가가 민감한 정보(Sensitive Information)의 불필요한 노출을 발생시키지 않도록 보장한다. 데이터 최소화(Data Minimization), 익명화(Anonymization), 접근 제어(Access Control), 제한된 데이터 보존(Restricted Retention) 및 보안 평가 환경(Secure Evaluation Environment)과 같은 기술은 사용자 및 조직 데이터를 보호하는 데 도움이 된다. 평가 시스템은 외부 평가자(External Evaluator)가 권한이 부여된 평가 작업을 수행하는 데 필요한 정보만을 제공받는지도 검증해야 한다.

지속적 개선(Continuous Improvement)은 운영 환경 평가 결과를 실행 가능한 엔지니어링 활동(Actionable Engineering Activity)으로 변환한다. 식별된 실패 패턴(Failure Pattern)은 프롬프트 개선(Prompt Refinement), 검색 최적화(Retrieval Optimization), 모델 선택(Model Selection), 도구 인터페이스 개선(Tool Interface Improvement) 및 목표 지향적 학습 활동(Targeted Training Initiative)에 활용될 수 있다. 시정 변경사항(Corrective Change)은 배포 이전에 통제된 검증(Controlled Validation)을 거쳐야 하며, 후속 모니터링(Subsequent Monitoring)은 개선 효과가 다른 성능 차원에서 의도하지 않은 회귀를 발생시키지 않으면서 지속되는지를 확인해야 한다.

궁극적으로 운영 환경 LLM 평가(Production LLM Evaluation)는 모델 개발(Model Development), 응용 프로그램 배포(Application Deployment), 운영 모니터링(Operational Monitoring) 및 체계적인 개선(Systematic Improvement)을 연결하는 지속적인 피드백 메커니즘(Continuous Feedback Mechanism)을 확립한다. 효과적인 평가는 자동화된 측정(Automated Measurement), 인간 판단(Human Judgment), 사용자 피드백(User Feedback), 통계적 실험(Statistical Experimentation) 및 검증된 응용 프로그램 결과(Verified Application Outcome)를 통합한다. 그 목적은 단순히 언어 생성 품질(Language Generation Quality)을 측정하는 것이 아니라 전체 운영 수명주기(Operational Lifecycle)에 걸쳐 신뢰할 수 있는 시스템 행동(Dependable System Behavior)을 보장하는 것이다.
