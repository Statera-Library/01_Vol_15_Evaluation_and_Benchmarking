**Volume 15. Evaluation and Benchmarking**

# 12. Evaluation Toolkits and Implementation

## 12.00 Python Evaluation Stack [w/Code]

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

파이썬 평가 스택(Python Evaluation Stack)은 인공지능 평가 워크플로(AI Evaluation Workflow)를 구현하고 실행하며 관리하기 위한 포괄적인 기반을 제공한다. 수치 계산(Numerical Computing), 통계 분석(Statistical Analysis), 머신러닝 평가 지표(Machine Learning Metrics), 데이터 처리(Data Processing), 실험 추적(Experiment Tracking), 보고서 생성(Reporting) 기능을 통합된 프로그래밍 환경 내에서 결합한다. 이러한 구성 요소들은 이론적인 평가 원칙을 실용적이고 재현 가능한 엔지니어링 프로세스로 전환한다.

파이썬(Python)은 광범위한 과학 계산 생태계(Scientific Computing Ecosystem), 접근성이 높은 프로그래밍 인터페이스, 현대적인 머신러닝 프레임워크(Machine Learning Framework)와의 호환성으로 인해 인공지능 평가 분야에서 널리 채택되고 있다. 연구자와 엔지니어는 모든 수학적 연산을 처음부터 개발하지 않고도 평가 절차를 구현할 수 있다. 표준화된 라이브러리는 구현 오류를 줄이고 서로 다른 모델 간의 일관된 비교를 가능하게 한다.

효과적인 파이썬 평가 스택은 상호 연결된 여러 기능 계층(Functional Layer)으로 구성된다. 수치 계산 계층(Numerical Computation Layer)은 수학적 연산을 처리하고, 데이터 관리 계층(Data Management Layer)은 예측값, 레이블 및 평가 메타데이터를 구성한다. 평가 지표 라이브러리(Metric Library)는 성능 지표를 계산하고, 시각화 라이브러리(Visualization Library)는 결과 해석을 지원하며, 실험 관리 도구(Experiment Management Tool)는 후속 분석을 위한 평가 결과와 구성 정보를 보존한다.

NumPy는 다양한 파이썬 평가 워크플로의 수치 계산 기반을 형성한다. 다차원 배열(Multidimensional Array), 벡터화된 수학적 연산(Vectorized Mathematical Operation), 통계 함수(Statistical Function), 브로드캐스팅 메커니즘(Broadcasting Mechanism), 효율적인 수치 변환(Numerical Transformation)을 제공한다. 예측값, 실제 정답 레이블(Ground-Truth Label), 신뢰도 점수(Confidence Score), 잔차 오차(Residual Error), 중간 평가 결과를 배열로 표현함으로써 대규모 샘플 집합에 대한 효율적인 계산을 가능하게 한다.

벡터화 연산(Vectorized Computation)은 대규모 데이터셋을 평가할 때 특히 중요하다. 일반적인 파이썬 반복문은 상당한 계산 오버헤드(Computational Overhead)를 발생시킬 수 있기 때문이다. NumPy는 원소별 비교(Element-wise Comparison), 집계(Aggregation), 마스킹(Masking), 행렬 곱셈(Matrix Multiplication) 등의 연산을 최적화된 수치 계산 루틴을 통해 수행할 수 있도록 한다. 이러한 기능은 분류(Classification), 회귀(Regression), 분할(Segmentation), 유사도(Similarity) 평가 지표의 효율적인 구현을 지원한다.

SciPy는 통계 분포(Statistical Distribution), 가설 검정(Hypothesis Testing), 최적화 알고리즘(Optimization Algorithm), 거리 함수(Distance Function), 과학 계산 유틸리티(Scientific Computing Utility)를 제공함으로써 수치 평가 환경을 확장한다. 평가 엔지니어는 이러한 기능을 활용하여 관찰된 성능 차이가 통계적으로 유의미한지 조사할 수 있다. 신뢰구간(Confidence Interval), 상관관계 분석(Correlation Analysis), 유의성 검정(Significance Testing), 분포 비교(Distribution Comparison)는 평가 결론의 신뢰성을 강화한다.

Pandas는 평가 데이터셋과 실험 결과를 구성하는 데 필수적인 구조화된 데이터 관리(Structured Data Management) 기능을 제공한다. 데이터프레임(DataFrame) 추상화는 예측값, 참조 레이블(Reference Label), 샘플 식별자(Sample Identifier), 타임스탬프(Timestamp), 인구통계학적 속성(Demographic Attribute), 운영 메타데이터(Operational Metadata)를 공통의 표 형식 구조로 표현할 수 있도록 한다. 이러한 구성 방식은 다양한 평가 조건에서 필터링, 집계, 변환 및 비교 작업을 단순화한다.

데이터 정렬(Data Alignment)은 평가 스택의 핵심적인 책임 중 하나이다. 예측값과 실제 정답 관측값(Ground-Truth Observation)은 동일한 샘플, 클래스, 타임스탬프 또는 실험 조건에 대응해야 한다. 잘못된 데이터 정렬은 평가 지표의 구현이 수학적으로 정확하더라도 오해를 유발하는 성능 측정 결과를 생성할 수 있다. 명시적인 식별자(Explicit Identifier), 스키마 검증(Schema Validation), 통제된 병합 연산(Controlled Merging Operation)은 이러한 평가 실패를 방지하는 데 기여한다.

Scikit-learn은 전통적인 머신러닝 작업을 위한 표준화된 평가 함수 집합을 제공한다. 평가 지표 모듈(Metrics Module)은 분류(Classification), 회귀(Regression), 군집화(Clustering), 순위화(Ranking), 확률 보정(Probability Calibration), 다중 레이블 평가(Multilabel Evaluation)를 지원한다. 엔지니어는 일관되고 검증된 프로그래밍 인터페이스를 통해 정확도(Accuracy), 정밀도(Precision), 재현율(Recall), F1 점수(F1 Score), ROC-AUC, 평균 절대 오차(Mean Absolute Error) 및 다양한 성능 지표를 계산할 수 있다.

표준화된 평가 지표 구현(Standardized Metric Implementation)의 가치는 프로그래밍 편의성을 넘어선다. 검증된 라이브러리는 입력 규약(Input Convention), 평균화 전략(Averaging Strategy), 샘플 가중치 부여 메커니즘(Sample Weighting Mechanism), 예외 상황 처리 방식(Exceptional-Case Behavior)을 정의한다. 그러나 엔지니어는 이러한 규약을 적용하기 전에 충분히 이해해야 한다. 동일한 이름의 평가 지표라도 클래스 평균화, 임계값 선택, 레이블 순서 또는 결측값 처리 방식이 구성에 따라 달라지면 서로 다른 결과를 생성할 수 있다.

Scikit-learn은 데이터셋 분할(Dataset Splitting), 교차 검증(Cross-Validation), 점수 산정 인터페이스(Scoring Interface), 모델 선택 유틸리티(Model Selection Utility)를 통해 평가 프로토콜(Evaluation Protocol)의 구현도 지원한다. 이러한 구성 요소들은 통제된 실험 조건에서 후보 모델 간의 체계적인 비교를 가능하게 한다. 관측값 사이에 독립적이고 동일한 분포(Independent and Identically Distributed, IID)라는 전통적인 가정을 위반하는 의존성이 존재할 경우, 그룹 기반 분할(Group-Aware Splitting)과 시계열 검증(Time-Series Validation)이 특히 중요하다.

딥러닝 평가(Deep Learning Evaluation)는 텐서(Tensor), 하드웨어 가속(Hardware Acceleration), 분산 계산(Distributed Computation), 프레임워크별 실행 환경(Framework-Specific Execution Environment)과 관련된 추가적인 요구사항을 도입한다. PyTorch와 TensorFlow는 모델 출력에 직접 수치 연산을 수행할 수 있는 자체 메커니즘을 제공한다. 이러한 메커니즘은 평가 계산이 추론 프로세스(Inference Process)와 밀접하게 연결된 상태에서 수행되도록 하여 불필요한 데이터 변환 및 통신 오버헤드를 줄인다.

TorchMetrics는 PyTorch 기반 애플리케이션과의 통합을 위해 설계된 모듈형 평가 지표 프레임워크(Modular Metric Framework)를 제공한다. 상태 유지형 평가 지표 객체(Stateful Metric Object)는 여러 배치에 걸쳐 중간 통계량(Intermediate Statistics)을 누적하고, 전체 평가 데이터셋을 처리한 후 최종 결과를 계산할 수 있다. 이러한 접근 방식은 전체 예측값을 메모리에 저장할 수 없거나 학습 또는 추론 워크플로 전반에 걸쳐 지속적인 평가가 필요한 경우 유용하다.

상태 유지형 평가 지표 계산(Stateful Metric Computation)은 배치 수준 측정(Batch-Level Measurement)과 데이터셋 수준 측정(Dataset-Level Measurement)을 신중하게 구분해야 한다. 개별적으로 계산된 배치 점수를 평균하는 방식은 올바른 전역 평가 지표(Global Metric)를 반드시 재현하지는 않는다. 특히 F1 점수와 교집합 대비 합집합 비율(Intersection over Union, IoU)과 같은 비선형 지표(Nonlinear Metric)에서 이러한 문제가 발생한다. 평가 구현은 최종 집계 결과를 계산하기 전에 충분통계량(Sufficient Statistics)을 누적하거나 필요한 관측값을 유지해야 한다.

분산 평가(Distributed Evaluation)는 예측값과 중간 통계량이 여러 처리 장치에서 생성될 수 있기 때문에 추가적인 복잡성을 도입한다. 평가 지표 구현은 내부 상태(Internal State)를 적절하게 동기화(Synchronization)하고 동일한 샘플이 중복 집계되는 것을 방지해야 한다. 올바른 집계 방식(Correct Aggregation)은 동일한 평가 조건에서 분산 평가 결과가 단일 장치 실행(Single-Device Execution)을 통해 얻은 측정 결과와 비교 가능한 상태를 유지하도록 보장한다.

Hugging Face Evaluate는 머신러닝 애플리케이션, 특히 자연어 처리(Natural Language Processing, NLP) 분야의 평가 지표에 접근하고 이를 구현하기 위한 모듈형 접근 방식(Modular Approach)을 제공한다. 해당 인터페이스는 재사용 가능한 평가 모듈(Reusable Evaluation Module)과 데이터셋 중심 워크플로(Dataset-Oriented Workflow)의 통합을 지원한다. 엔지니어는 예측값 수집, 참조 데이터 준비, 평가 지표 구성, 결과 생성에 대한 일관된 절차를 유지하면서 제공되는 평가 지표 구현을 활용할 수 있다.

자연어 처리 평가(NLP Evaluation)는 전문화된 전처리(Preprocessing) 및 점수 산정 절차(Scoring Procedure)를 요구하는 경우가 많다. 토큰화(Tokenization), 텍스트 정규화(Text Normalization), 어간 추출(Stemming), 문장부호 처리(Punctuation Handling), 언어별 규약(Language-Specific Convention)은 보고되는 측정 결과에 상당한 영향을 미칠 수 있다. SacreBLEU, rouge-score, NLTK, BERTScore 등의 파이썬 라이브러리는 번역(Translation), 요약(Summarization), 의미적 유사도(Semantic Similarity), 텍스트 생성(Text Generation) 작업을 위한 다양한 평가 방법론을 지원한다.

컴퓨터 비전 평가(Computer Vision Evaluation)는 공간적 예측값(Spatial Prediction)과 구조화된 주석(Structured Annotation)을 처리할 수 있는 전문 도구를 요구한다. COCO API 및 관련 파이썬 라이브러리는 객체 검출(Object Detection), 인스턴스 분할(Instance Segmentation), 핵심점 추정(Keypoint Estimation)을 위한 표준화된 평가 절차를 지원한다. 이러한 도구는 매칭 규칙(Matching Rule), IoU 임계값(IoU Threshold), 신뢰도 기반 순위화(Confidence-Based Ranking), 객체 크기 범주(Object-Size Category), 평균 정밀도(Average Precision, AP) 계산을 구현한다.

파이썬 평가 스택은 대규모 언어 모델(Large Language Model, LLM)과 생성형 인공지능(Generative AI) 시스템을 위해 특별히 설계된 프레임워크를 점차 통합하고 있다. lm-evaluation-harness, Ragas, DeepEval 등의 평가 프레임워크는 벤치마크 실행(Benchmark Execution), 검색 평가(Retrieval Assessment), 응답 품질 측정(Response Quality Measurement), 모델 기반 판정(Model-Based Judging)을 지원한다. 이러한 도구의 적용 가능성은 대상 작업, 평가 프로토콜, 이용 가능한 참조 데이터 및 요구되는 신뢰성 수준에 따라 달라진다.

모듈형 평가 아키텍처(Modular Evaluation Architecture)는 실용적으로 가능한 경우 모델 추론(Model Inference)과 평가 지표 계산(Metric Computation)을 분리한다. 예측값은 프레임워크별 어댑터(Framework-Specific Adapter)를 통해 생성되고 표준화된 평가 레코드(Standardized Evaluation Record)로 변환될 수 있다. 이후 독립적인 평가 지표 구성 요소가 이러한 레코드를 처리함으로써 엔지니어는 비용이 많이 드는 추론 연산을 반복하거나 기반 모델의 구현을 수정하지 않고도 새로운 측정 지표를 도입할 수 있다.

표준화된 라이브러리가 도메인별 목표(Domain-Specific Objective)를 충분히 표현할 수 없는 경우 사용자 정의 평가 지표 구현(Custom Metric Implementation)이 필요하다. 산업 검사 시스템(Industrial Inspection System)은 결함 미검출률(Defect Escape Rate)을 요구할 수 있으며, 로보틱스 애플리케이션은 임무 완료(Mission Completion) 및 복구 성능(Recovery Performance)을 우선시할 수 있다. 생성형 인공지능 시스템은 구조화된 요구사항 준수 측정(Structured Compliance Measurement)을 필요로 할 수 있다. 파이썬은 이러한 전문화된 지표를 전통적인 평가 지표와 함께 구현할 수 있도록 한다.

사용자 정의 평가 지표(Custom Metric)는 수학적 의미(Mathematical Meaning), 예상 입력값(Expected Input), 집계 동작(Aggregation Behavior), 수치 정밀도(Numerical Precision), 예외 상황 처리(Exceptional-Case Handling)를 명시적으로 정의해야 한다. pytest와 같은 단위 테스트 프레임워크(Unit Testing Framework)는 예상 결과가 알려진 합성 예제(Synthetic Example)를 활용하여 평가 지표 구현을 검증할 수 있다. 빈 데이터셋, 누락된 클래스, 유효하지 않은 예측값, 극단적인 수치값과 관련된 경계 조건(Boundary Condition)은 검증 과정에서 특별한 주의를 기울여야 한다.

Matplotlib, Seaborn, Plotly와 같은 시각화 라이브러리(Visualization Library)는 성능 특성의 해석을 지원함으로써 수치 평가(Numerical Evaluation)를 보완한다. 혼동 행렬(Confusion Matrix), 정밀도-재현율 곡선(Precision-Recall Curve), 보정 그래프(Calibration Plot), 잔차 분포(Residual Distribution), 하위 집단 비교(Subgroup Comparison)는 집계된 측정값이 드러내지 못하는 모델의 행동 패턴을 밝혀낼 수 있다. 시각화는 독립적인 보고 프로세스로 기능하기보다는 검증된 평가 데이터와 연결된 상태를 유지해야 한다.

MLflow, Weights & Biases, TensorBoard와 같은 실험 추적 도구(Experiment Tracking Tool)는 평가 지표, 매개변수(Parameter), 산출물(Artifact), 실행 메타데이터(Execution Metadata)를 기록함으로써 평가 스택을 확장한다. 이러한 도구의 통합은 평가 결과가 특정 모델 버전(Model Version), 데이터셋 개정 버전(Dataset Revision), 구성 설정(Configuration Setting), 소프트웨어 환경(Software Environment)과 연계되도록 한다. 이러한 추적 가능성(Traceability)은 체계적인 비교, 디버깅(Debugging), 협업(Collaboration), 재현성(Reproducibility)을 지원한다.

재현성(Reproducibility)은 파이썬 실행 환경(Python Execution Environment)에 대한 명시적인 관리를 요구한다. 패키지 버전(Package Version), 의존성 관계(Dependency Relationship), 난수 시드(Random Seed), 수치 정밀도 설정(Numerical Precision Setting), 하드웨어 구성(Hardware Configuration), 평가 데이터셋 개정 버전은 문서화되어야 한다. 가상 환경(Virtual Environment), Conda 환경(Conda Environment), 의존성 잠금 파일(Dependency Lock File), 컨테이너 기반 실행(Containerized Execution)은 개발, 벤치마킹 및 운영 평가 시스템 사이의 불일치를 줄일 수 있다.

구성 기반 평가(Configuration-Driven Evaluation)는 실험 설정(Experimental Setting)과 구현 로직(Implementation Logic)을 분리함으로써 유지보수성(Maintainability)을 향상시킨다. YAML, JSON 또는 TOML 구성 파일(Configuration File)은 데이터셋 위치, 평가 지표 선택, 분류 임계값(Classification Threshold), 모델 식별자(Model Identifier), 보고서 생성 매개변수(Reporting Parameter)를 지정할 수 있다. 이러한 분리는 엔지니어가 최소한의 코드 수정으로 이전 평가를 재현하고, 대안적인 구성을 비교하며, 반복적인 벤치마크 실행을 자동화할 수 있도록 한다.

대규모 평가 워크플로(Large-Scale Evaluation Workflow)는 계산 효율성(Computational Efficiency)과 메모리 사용량(Memory Consumption)도 고려해야 한다. 배치 처리(Batch Processing), 점진적 집계(Incremental Aggregation), 병렬 실행(Parallel Execution), 효율적인 직렬화 형식(Serialization Format)은 자원 요구사항을 줄일 수 있다. PyArrow와 Polars 등의 라이브러리는 평가 레코드의 규모가 일반적인 메모리 내 분석(In-Memory Analysis)으로 처리하기 어려울 정도로 증가할 때 기존 데이터 처리 도구를 보완할 수 있다.

운영 환경 중심의 파이썬 평가 시스템(Production-Oriented Python Evaluation System)은 평가 지표 계산을 모니터링 인프라(Monitoring Infrastructure), 자동화 테스트(Automated Testing), 지속적 통합 파이프라인(Continuous Integration Pipeline)과 통합한다. 모델, 데이터셋, 프롬프트(Prompt) 또는 추론 구성이 변경될 때 평가 작업(Evaluation Job)이 자동으로 실행되도록 구성할 수 있다. 사전에 정의된 승인 임계값(Acceptance Threshold)과 성능 회귀 검사(Regression Check)는 성능이 저하된 모델 버전이 적절한 조사 없이 배포 환경으로 진행되는 것을 방지하는 데 기여한다.

궁극적으로 파이썬 평가 스택(Python Evaluation Stack)은 독립적인 소프트웨어 라이브러리의 집합이 아니라 통합된 엔지니어링 아키텍처(Integrated Engineering Architecture)로 이해되어야 한다. 그 효과는 올바른 평가 지표 선택(Metric Selection), 검증된 구현(Validated Implementation), 일관된 데이터 표현(Consistent Data Representation), 재현 가능한 실행(Reproducible Execution), 의미 있는 결과 해석(Meaningful Interpretation)에 의해 결정된다. 신중하게 설계된 평가 스택은 신뢰할 수 있는 벤치마킹(Trustworthy Benchmarking)과 지속적인 인공지능 시스템 개선(Continuous AI System Improvement)을 위한 기술적 기반을 확립한다.

## 12.01 Scikit Learn Metrics [w/Code]

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

Scikit-learn 평가 지표(Scikit-learn Metrics)는 분류(Classification), 회귀(Regression), 군집화(Clustering), 순위화(Ranking), 확률적 예측(Probabilistic Prediction) 작업 전반에서 머신러닝 모델을 평가하기 위한 표준화된 계산 기반을 제공한다. sklearn.metrics 모듈은 성능 지표의 수학적 정의와 실용적인 프로그래밍 인터페이스를 통합함으로써 연구자와 엔지니어가 기본적인 평가 지표 계산을 반복적으로 구현하지 않고도 체계적인 평가를 수행할 수 있도록 한다.

Scikit-learn 평가 지표의 주요 장점은 서로 다른 머신러닝 알고리즘과 구현 환경에서 일관성(Consistency)을 유지한다는 것이다. 평가 함수(Evaluation Function)는 일반적으로 특정 모델 아키텍처에 의존하지 않고 실제 정답 관측값(Ground-Truth Observation)과 모델 예측값(Model Prediction)을 기반으로 동작한다. 따라서 Scikit-learn 추정기(Estimator), PyTorch 모델, TensorFlow 신경망 또는 외부 추론 서비스(External Inference Service)에서 생성된 예측값을 공통의 측정 절차를 통해 평가할 수 있다.

일반적인 평가 워크플로(Evaluation Workflow)는 실제 정답 레이블(Ground-Truth Label)과 이에 대응하는 모델 출력(Model Output)을 준비하는 과정에서 시작된다. 선택된 평가 지표에 따라 예측값은 이산 클래스 레이블(Discrete Class Label), 연속 수치값(Continuous Numerical Value), 확률 추정값(Probability Estimate), 결정 점수(Decision Score)로 구성될 수 있다. 부적절한 예측값 표현을 입력하면 유효하지 않은 결과가 생성되거나 평가 함수가 정상적으로 실행되지 않을 수 있으므로 이러한 입력 요구사항(Input Requirement)을 이해하는 것이 필수적이다.

분류 평가(Classification Evaluation)는 실제 클래스와 예측 클래스 간의 관계를 요약하는 혼동 행렬(Confusion Matrix)에서 시작되는 경우가 많다. confusion_matrix 함수는 행이 실제 클래스를 나타내고 열이 예측 클래스를 나타내는 행렬로 이러한 관계를 구성한다. 이진 분류(Binary Classification)에서는 참 양성(True Positive, TP), 참 음성(True Negative, TN), 거짓 양성(False Positive, FP), 거짓 음성(False Negative, FN)을 식별하여 다양한 파생 성능 지표(Derived Performance Indicator)를 계산하기 위한 기반을 제공한다.

accuracy_score 함수는 평가 데이터셋에서 올바르게 분류된 샘플의 비율을 계산한다. 정확도(Accuracy)는 전반적인 분류 성능을 직관적으로 측정할 수 있지만, 클래스 분포(Class Distribution)가 심하게 불균형한 경우 중요한 성능상의 약점을 감출 수 있다. Scikit-learn은 클래스별 재현율의 평균을 계산하는 balanced_accuracy_score 함수도 제공한다. 균형 정확도(Balanced Accuracy)는 빈번하게 나타나는 클래스가 전체 평가 결과에 미치는 지배적인 영향을 줄인다.

정밀도(Precision), 재현율(Recall), F1 점수(F1 Score)는 분류 성능에 대한 상호 보완적인 관점을 제공한다. precision_score 함수는 양성으로 예측된 샘플 중 실제로 양성인 샘플의 비율을 측정하며, recall_score 함수는 실제 양성 샘플 중 올바르게 식별된 샘플의 비율을 측정한다. f1_score 함수는 정밀도와 재현율의 조화 평균(Harmonic Mean)을 계산하여 두 평가 목표 사이의 균형 잡힌 성능을 강조한다.

다중 클래스 분류(Multiclass Classification)와 다중 레이블 분류(Multilabel Classification)는 평가 지표 집계(Metric Aggregation)와 관련된 추가적인 요구사항을 도입한다. Scikit-learn은 마이크로 평균(Micro Averaging), 매크로 평균(Macro Averaging), 가중 평균(Weighted Averaging), 그리고 다중 레이블 작업을 위한 샘플 기반 평균(Sample-Based Averaging)을 지원한다. 마이크로 평균은 개별 분류 결정을 전역적으로 집계하는 반면, 매크로 평균은 각 클래스의 평가 지표를 독립적으로 계산한 후 클래스 빈도와 관계없이 동일한 중요도를 부여한다.

가중 평균(Weighted Averaging)은 클래스별 성능 측정값을 결합할 때 클래스별 샘플 수(Class Support)를 반영한다. 이러한 접근 방식은 관측된 클래스 분포를 반영하지만 소수 클래스(Minority Class)에 영향을 미치는 성능상의 약점을 드러내기 어려울 수 있다. 샘플 기반 평균은 집계하기 전에 개별 샘플 수준에서 다중 레이블 예측값을 평가한다. 적절한 평균화 전략(Averaging Strategy)을 선택하려면 데이터셋 구조와 운영 평가 목표를 모두 이해해야 한다.

classification_report 함수는 개별 클래스에 대한 정밀도, 재현율, F1 점수 및 샘플 수를 통합된 형태로 제공한다. 또한 관련 집계 측정값(Aggregate Measurement)을 포함하여 엔지니어가 범주별 성능 차이를 식별할 수 있도록 한다. 구조화된 딕셔너리 출력(Structured Dictionary Output)을 반환하도록 구성하면 분류 보고서(Classification Report)를 자동화된 보고 시스템(Automated Reporting System), 실험 추적 플랫폼(Experiment Tracking Platform), 평가 대시보드(Evaluation Dashboard)에 통합할 수 있다.

임계값 독립적 분류 평가(Threshold-Independent Classification Evaluation)는 수신자 조작 특성(Receiver Operating Characteristic, ROC) 분석과 정밀도-재현율(Precision-Recall) 분석을 통해 지원된다. roc_curve 함수는 다양한 결정 임계값(Decision Threshold)에 대한 참 양성률(True Positive Rate, TPR)과 거짓 양성률(False Positive Rate, FPR)을 계산하며, roc_auc_score 함수는 ROC 곡선 아래 면적(Area Under the Curve, AUC)을 측정한다. 이러한 함수는 단일 분류 임계값을 사전에 정의하지 않고도 모델의 순위화 및 판별 능력(Discrimination Capability)을 평가한다.

정밀도-재현율 분석(Precision-Recall Analysis)은 희귀 양성 사건(Rare Positive Event)을 포함하는 애플리케이션에서 특히 유용하다. precision_recall_curve 함수는 다양한 결정 임계값에서 정밀도와 재현율을 계산하며, average_precision_score 함수는 재현율 변화량을 가중치로 사용하는 정밀도 값을 통해 성능을 요약한다. 평균 정밀도(Average Precision, AP)는 정밀도-재현율 곡선 아래 면적을 사다리꼴 적분법(Trapezoidal Integration)으로 계산한 결과와 적분 절차가 다르므로 자동으로 동일한 지표로 해석해서는 안 된다.

확률 기반 평가(Probability-Based Evaluation)는 예측 확률(Predicted Probability)이 불확실성(Uncertainty)을 얼마나 정확하게 표현하는지 조사한다. log_loss 함수는 실제 관측 결과에 할당된 확률의 음의 로그 가능도(Negative Log-Likelihood)를 측정하여 높은 확신을 가진 잘못된 예측에 큰 페널티를 부과한다. brier_score_loss 함수는 예측 확률과 실제 관측 결과 사이의 제곱 차이(Squared Difference)를 평가하여 확률적 예측의 전반적인 품질에 관한 정보를 제공한다.

확률 보정(Probability Calibration)은 sklearn.calibration 모듈에서 제공하는 calibration_curve 함수를 활용하여 조사할 수 있다. 이 함수는 예측 확률을 여러 구간으로 그룹화하고 평균 예측 신뢰도(Average Predicted Confidence)와 실제 관측된 양성 발생 빈도(Observed Positive Frequency)를 비교한다. 잘 보정된 예측(Well-Calibrated Prediction)은 확률 추정값이 위험 평가(Risk Assessment), 자원 할당(Resource Allocation), 운영 개입(Operational Intervention) 또는 기타 후속 의사결정 프로세스에 영향을 미치는 경우 특히 중요하다.

임계값 최적화(Threshold Optimization)는 분류 평가를 전통적인 기본 결정 경계(Default Decision Boundary) 이상으로 확장한다. 엔지니어는 후보 임계값 전반에서 정밀도, 재현율, F1 점수, 특이도(Specificity), 애플리케이션별 비용(Application-Specific Cost)을 계산할 수 있다. Scikit-learn 평가 지표 함수는 임계값이 적용된 예측값을 평가함으로써 이러한 분석을 지원한다. 이를 통해 기본 확률 임계값인 0.5에만 의존하지 않고 실제 운영 요구사항을 반영하는 운영 지점(Operating Point)을 선택할 수 있다.

회귀 평가(Regression Evaluation)는 연속적인 예측값과 실제 관측 수치값 사이의 차이에 초점을 맞춘다. mean_absolute_error 함수는 예측 오차의 절댓값 평균을 계산하여 목표 변수(Target Variable)와 동일한 단위로 표현되는 측정값을 제공한다. 평균 절대 오차(Mean Absolute Error, MAE)는 비교적 직관적으로 해석할 수 있으므로 산업 계측(Industrial Measurement), 수요 예측(Demand Forecasting), 금융 추정(Financial Estimation), 기타 연속값 예측 애플리케이션에서 유용하다.

mean_squared_error 함수는 예측값과 실제 관측값 사이의 제곱 차이 평균을 계산한다. 개별 오차를 제곱하면 큰 편차의 영향력이 증가하므로 평균 제곱 오차(Mean Squared Error, MSE)는 상당한 규모의 예측 실패에 특히 민감하다. 평균 제곱근 오차(Root Mean Squared Error, RMSE)는 이러한 민감도를 유지하면서 원래 측정 단위로 복원하며, 이를 지원하는 Scikit-learn 버전에서는 root_mean_squared_error 함수를 사용하여 계산할 수 있다.

r2_score 함수는 실제 관측된 목표값의 평균을 기반으로 하는 상수 기준선(Constant Baseline)과 비교하여 회귀 성능을 측정한다. 완벽한 예측은 결정계수(R-Squared, R²)가 1이 되며, 음수 값은 평균 기반 기준선(Mean-Based Baseline)보다 성능이 낮다는 것을 나타낸다. 특히 이전에 관측하지 않은 데이터셋에서 모델을 평가할 때 결정계수를 항상 일정한 범위로 제한되는 정확도 백분율(Accuracy Percentage)로 해석해서는 안 된다.

추가적인 회귀 평가 지표(Regression Metric)는 전문화된 평가 목표를 지원한다. median_absolute_error 함수는 극단적인 잔차(Extreme Residual)에 대한 민감도를 줄이며, mean_absolute_percentage_error 함수는 실제 관측된 목표값의 크기에 대한 상대적인 예측 오차를 표현한다. 백분율 기반 평가 지표(Percentage-Based Metric)는 실제 값이 0에 가까워질 때 특별한 주의가 필요하다. 작은 분모가 매우 크고 잠재적으로 오해를 유발하는 평가 결과를 생성할 수 있기 때문이다.

분위수 회귀(Quantile Regression)와 비대칭 오차 평가(Asymmetric Error Evaluation)는 mean_pinball_loss 함수를 사용하여 구현할 수 있다. 이 평가 지표는 지정된 분위수 수준(Quantile Level)에 따라 과소 예측(Underprediction)과 과대 예측(Overprediction)에 서로 다른 페널티를 부과한다. 이러한 특성은 재고 계획(Inventory Planning), 용량 추정(Capacity Estimation), 수요 예측(Demand Forecasting), 불확실성 인식 자원 관리(Uncertainty-Aware Resource Management)와 같이 예측 오차가 서로 다른 운영상의 결과를 초래하는 경우 유용하다.

다중 출력 회귀(Multioutput Regression)는 여러 목표 변수에 걸친 오차 집계 방식에 대한 명시적인 결정을 요구한다. Scikit-learn은 다양한 회귀 평가 지표에서 개별 목표 변수의 측정값을 반환하거나 균등 가중치(Uniform Weighting) 또는 사용자 정의 가중치(User-Defined Weighting) 전략을 통해 결합하는 방식을 지원한다. 목표 변수들이 서로 다른 단위나 수치적 규모를 갖는 경우, 엔지니어는 정규화(Normalization)와 운영상 중요성(Operational Significance)을 고려하지 않고 집계된 오차를 해석하는 것을 피해야 한다.

Scikit-learn은 비지도 학습(Unsupervised Learning)과 군집화(Clustering)를 위한 평가 지표도 제공한다. silhouette_score 함수는 샘플이 인접한 군집과 비교하여 자신이 할당된 군집에 얼마나 밀접하게 연관되어 있는지 평가한다. 데이비스-볼딘 지수(Davies-Bouldin Index)와 칼린스키-하라바츠 점수(Calinski-Harabasz Score)는 군집 응집도(Cluster Compactness)와 분리도(Cluster Separation)에 대한 추가적인 관점을 제공하여 외부에서 할당된 참조 레이블을 이용할 수 없는 경우에도 구조적 평가(Structural Evaluation)를 가능하게 한다.

참조 군집 할당(Reference Cluster Assignment)을 이용할 수 있는 경우 외부 군집화 평가 지표(External Clustering Metric)를 통해 예측된 그룹과 예상 그룹 사이의 일치도를 평가할 수 있다. 조정 랜드 지수(Adjusted Rand Index, ARI), 조정 상호 정보량(Adjusted Mutual Information, AMI), 동질성(Homogeneity), 완전성(Completeness), V-측정값(V-Measure)은 군집화 품질에 대한 서로 다른 관점을 제공한다. 이러한 평가 지표는 수치적인 군집 식별자가 임의적으로 지정되므로 레이블의 직접적인 일치 여부만으로 평가해서는 안 된다는 특성을 반영한다.

순위 중심 평가(Ranking-Oriented Evaluation)는 ndcg_score 및 label_ranking_average_precision_score와 같은 함수를 통해 지원된다. 정규화 할인 누적 이득(Normalized Discounted Cumulative Gain, NDCG)은 순위화된 시퀀스의 상위에 나타나는 관련 항목에 더 높은 중요도를 부여함으로써 순위 품질(Ranking Quality)을 측정한다. 이러한 기능은 예측 결과의 순서가 실질적인 유용성에 영향을 미치는 추천 시스템(Recommendation System), 정보 검색(Information Retrieval), 다중 레이블 순위화(Multilabel Ranking) 작업을 지원한다.

샘플 가중치 부여(Sample Weighting)는 평가 절차가 샘플별 중요도, 대표성 또는 운영상 결과의 차이를 반영할 수 있도록 한다. 많은 Scikit-learn 평가 지표 함수는 개별 관측값이 집계 결과에 기여하는 방식을 변경하는 sample_weight 인수를 지원한다. 그러나 가중 평가 결과(Weighted Evaluation Result)는 전통적인 비가중 측정값(Unweighted Measurement)과 서로 다른 통계적 목표(Statistical Objective)를 나타내므로 가중치 부여 전략을 명시적으로 문서화해야 한다.

예외 조건 처리(Exceptional Condition Handling)는 또 다른 중요한 구현 고려사항이다. 누락된 클래스(Missing Class), 정의되지 않은 정밀도 또는 재현율, 비어 있는 평가 부분집합(Empty Evaluation Subset), 일정한 회귀 목표값(Constant Regression Target)은 평가 지표의 동작에 영향을 미칠 수 있다. 지원되는 함수에서 zero_division 및 force_finite와 같은 매개변수는 특정 예외 결과를 제어하는 메커니즘을 제공한다. 엔지니어는 잠재적으로 오해를 유발하는 기본 결과를 그대로 수용하기보다 이러한 동작 특성을 이해해야 한다.

Scikit-learn은 독립형 평가 지표 함수(Standalone Metric Function)와 모델 선택에 사용되는 점수 산정 인터페이스(Scoring Interface)를 구분한다. cross_val_score 및 cross_validate와 같은 함수는 사전에 정의된 점수 산정 식별자(Scoring Identifier) 또는 호환 가능한 점수 산정 객체(Scorer Object)를 입력으로 받는다. make_scorer 유틸리티는 사용자 정의 평가 지표 함수를 추정기 기반 평가 워크플로(Estimator-Based Evaluation Workflow)에 적용할 수 있도록 하며, 애플리케이션별 성능 기준을 활용한 체계적인 비교 및 최적화를 지원한다.

점수 산정 인터페이스는 기반 평가 지표가 오차(Error) 또는 손실(Loss)을 나타내는 경우에도 일반적으로 값이 클수록 우수하다는 규약(Higher-Is-Better Convention)을 따른다. 따라서 neg_mean_squared_error와 같이 사전에 정의된 점수 산정 함수는 음수 형태의 오차값(Negative Error Value)을 반환하여 모델 선택 절차가 일관되게 점수를 최대화할 수 있도록 한다. 엔지니어는 교차 검증 결과를 해석하고, 실험을 비교하며, 평가 보고서를 생성할 때 이러한 부호 규약(Sign Convention)을 고려해야 한다.

신뢰할 수 있는 평가(Reliable Evaluation)는 평가 지표 계산과 데이터셋 분할(Dataset Partitioning) 사이의 신중한 통합을 요구한다. 교차 검증(Cross-Validation), 그룹 기반 검증(Grouped Validation), 시계열 분할(Time-Series Splitting)은 대상 애플리케이션에 필요한 통계적 관계를 보존해야 한다. 전처리(Preprocessing), 특성 선택(Feature Selection), 확률 보정(Probability Calibration), 임계값 최적화(Threshold Optimization)는 독립적인 테스트 관측값이 모델 개발 절차에 노출되지 않도록 수행되어야 하며, 이를 통해 평가 누출(Evaluation Leakage)을 줄일 수 있다.

Scikit-learn 파이프라인(Scikit-learn Pipeline)은 평가 과정에서 일관된 전처리와 추정기 실행을 유지하기 위한 실용적인 메커니즘을 제공한다. 데이터 변환(Transformation)과 모델 연산(Model Operation)을 통합된 파이프라인 내부에 캡슐화(Encapsulation)함으로써 엔지니어는 각 학습 분할(Training Partition) 내에서 전처리 매개변수가 독립적으로 학습되도록 보장할 수 있다. 이러한 접근 방식은 교차 검증과 체계적인 모델 비교를 수행할 때 데이터 누출 위험을 줄이고 재현성(Reproducibility)을 향상시킨다.

Scikit-learn 평가 결과를 해석할 때는 통계적 불확실성(Statistical Uncertainty)도 고려해야 한다. 개별 평가 지표 함수는 일반적으로 포괄적인 신뢰구간(Confidence Interval)보다는 점 추정값(Point Estimate)을 반환한다. 부트스트랩 재표본추출(Bootstrap Resampling), 반복 교차 검증(Repeated Cross-Validation), 적절한 통계적 검정(Statistical Testing)은 이러한 측정값을 보완할 수 있다. 이를 통해 엔지니어는 관찰된 성능 차이가 모델 선택 의사결정(Model Selection Decision)을 지원할 만큼 충분히 신뢰할 수 있는지 판단할 수 있다.

Scikit-learn 평가 지표는 구조화된 예측 레코드(Structured Prediction Record), 재사용 가능한 평가 함수(Reusable Evaluation Function), 구성 기반 평가 지표 선택(Configuration-Driven Metric Selection), 실험 추적 인터페이스(Experiment Tracking Interface)를 통해 자동화된 평가 아키텍처(Automated Evaluation Architecture)에 통합될 수 있다. 모델 식별자, 데이터셋 버전, 평가 지표 매개변수, 평균화 전략, 결정 임계값, 라이브러리 버전을 기록하면 보고된 측정값이 서로 다른 실행 환경에서도 해석 가능하고 재현 가능한 상태를 유지하도록 할 수 있다.

궁극적으로 Scikit-learn 평가 지표(Scikit-learn Metrics)는 실용적인 머신러닝 평가를 위한 다목적이고 신뢰할 수 있는 기반을 제공하지만, 그 효과는 단순한 함수 호출(Function Invocation)이 아니라 올바른 적용에 의해 결정된다. 엔지니어는 수학적 정의(Mathematical Definition), 입력 규약(Input Convention), 집계 전략(Aggregation Strategy), 통계적 가정(Statistical Assumption), 도메인별 요구사항(Domain-Specific Requirement)을 이해해야 한다. 표준화된 평가 지표 구현과 엄격한 평가 프로토콜(Rigorous Evaluation Protocol)을 결합함으로써 신뢰할 수 있는 벤치마킹(Benchmarking)과 지속적인 모델 개선(Continuous Model Improvement)을 위한 견고한 기반을 확립할 수 있다.

## 12.02 TorchMetrics [w/Code]

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

TorchMetrics는 PyTorch 생태계(PyTorch Ecosystem) 내에서 성능 측정(Performance Measurement)을 지원하도록 설계된 모듈형 평가 라이브러리(Modular Evaluation Library)이다. 분류(Classification), 회귀(Regression), 컴퓨터 비전(Computer Vision), 자연어 처리(Natural Language Processing), 오디오 처리(Audio Processing) 및 기타 머신러닝 애플리케이션을 위한 표준화된 평가 지표 구현을 제공한다. 이러한 아키텍처는 평가 지표 계산을 모델 학습, 검증, 테스트 및 분산 추론 워크플로(Distributed Inference Workflow)에 직접 통합할 수 있도록 한다.

주로 완성된 예측 데이터셋을 대상으로 동작하는 전통적인 평가 라이브러리와 달리, TorchMetrics는 연속적인 관측값 배치에 걸쳐 상태 유지형 평가 지표 계산(Stateful Metric Computation)을 지원한다. 이러한 기능은 대규모 데이터셋과 고차원 모델 출력(High-Dimensional Model Output)이 사용 가능한 메모리 용량을 초과할 수 있는 딥러닝 환경에서 특히 중요하다. 평가 지표가 이러한 집계 방식을 허용하는 경우 모든 예측값을 저장하지 않고도 중간 통계량(Intermediate Statistics)을 점진적으로 누적할 수 있다.

TorchMetrics는 함수형 구현(Functional Implementation)과 객체 지향형 구현(Object-Oriented Implementation)을 통해 두 가지 주요 프로그래밍 인터페이스를 제공한다. 함수형 인터페이스(Functional Interface)는 입력된 텐서(Tensor)로부터 평가 지표를 직접 계산하므로 즉각적인 측정과 독립적인 계산에 적합하다. 객체 지향형 인터페이스(Object-Oriented Interface)는 내부 평가 지표 상태를 유지하여 반복적인 업데이트, 데이터셋 수준 집계, 장치 관리 및 분산 처리 환경 전반의 동기화를 가능하게 한다.

객체 지향형 아키텍처(Object-Oriented Architecture)는 PyTorch 모듈 추상화(PyTorch Module Abstraction)를 확장하는 Metric 기본 클래스(Base Class)를 중심으로 구축된다. 개별 평가 지표 구현은 내부 상태(Internal State), 업데이트 절차(Update Procedure), 최종 계산 로직(Final Computation Logic)을 정의한다. 이러한 설계는 서로 다른 평가 작업에서 일관된 생명주기(Lifecycle)를 확립하여 엔지니어가 표준화된 평가 지표와 사용자 정의 평가 지표를 공통의 학습 및 추론 아키텍처에 통합할 수 있도록 한다.

평가 지표 생명주기(Metric Lifecycle)는 일반적으로 초기화(Initialization), 상태 업데이트(State Update), 최종 계산(Final Computation), 상태 초기화(State Resetting)로 구성된다. 초기화 과정에서는 작업별 요구사항에 따라 평가 지표 객체를 구성한다. 이후 update 메서드를 호출하여 새로운 예측값과 참조 관측값을 반영하며, compute 메서드는 집계된 결과를 계산한다. reset 메서드는 독립적인 평가가 시작되기 전에 내부 상태를 초기 상태로 복원한다.

forward 메서드는 평가 지표 상태 업데이트와 입력된 배치에 대한 값 계산을 결합하는 편리한 인터페이스를 제공한다. 이러한 동작 방식은 엔지니어가 후속 평가를 위한 누적 통계량(Accumulated Statistics)을 유지하면서 학습 과정의 중간 성능을 모니터링할 수 있도록 한다. 그러나 배치 수준 측정값(Batch-Level Value)은 데이터셋 수준 결과(Dataset-Level Result)와 구분되어야 한다. 데이터셋 수준 결과는 모든 관련 관측값을 처리한 후 compute 메서드를 통해 획득해야 한다.

상태 유지형 평가(Stateful Evaluation)는 비선형 성능 지표(Nonlinear Performance Indicator)와 관련된 중요한 수학적 한계를 해결한다. F1 점수(F1 Score), 정밀도(Precision), 재현율(Recall), 교집합 대비 합집합 비율(Intersection over Union, IoU)과 같은 평가 지표는 일반적으로 독립적으로 계산된 배치 점수를 평균하는 방식으로 정확하게 계산할 수 없다. TorchMetrics는 전체 평가 데이터셋에 걸쳐 이러한 지표를 계산하는 데 필요한 기반 계수(Underlying Count) 또는 충분통계량(Sufficient Statistics)을 누적할 수 있다.

분류 평가 지표(Classification Metric)는 TorchMetrics 생태계의 주요 구성 요소이다. 작업별 클래스(Task-Specific Class)와 구성 가능한 인터페이스(Configurable Interface)를 통해 이진 분류(Binary Classification), 다중 클래스 분류(Multiclass Classification), 다중 레이블 분류(Multilabel Classification)를 지원한다. 일반적인 평가 지표에는 정확도(Accuracy), 정밀도, 재현율, F1 점수, 특이도(Specificity), 혼동 행렬(Confusion Matrix), 수신자 조작 특성 곡선(ROC Curve), 평균 정밀도(Average Precision)가 포함되어 분류 동작에 대한 포괄적인 분석을 가능하게 한다.

분류 평가 지표 구성(Classification Metric Configuration)은 예측값 표현(Prediction Representation)과 작업의 의미적 특성(Task Semantics)을 신중하게 고려해야 한다. 모델 출력은 로짓(Logit), 확률 추정값(Probability Estimate), 이산 클래스 인덱스(Discrete Class Index)로 구성될 수 있다. TorchMetrics 구현은 필요한 경우 임계값 적용(Thresholding)이나 클래스 선택(Class Selection)을 포함하는 작업별 입력 처리를 수행한다. 텐서 형태(Tensor Shape)나 예측값 형식에 대한 잘못된 가정이 평가 결과를 변경할 수 있으므로 엔지니어는 이러한 규약을 검증해야 한다.

다중 클래스 평가와 다중 레이블 평가(Multilabel Evaluation)는 적절한 집계 전략(Aggregation Strategy)을 요구한다. 마이크로 평균(Micro Averaging)은 분류 통계량을 전역적으로 결합하며, 매크로 평균(Macro Averaging)은 개별 클래스에 동일한 중요도를 부여한다. 가중 평균(Weighted Averaging)은 클래스별 샘플 수(Class Support)를 반영하며, 클래스별 출력(Class-Specific Output)은 상세한 성능 정보를 보존한다. 선택된 평균화 전략은 단순히 집계 점수를 최대화하기보다 서로 다른 범주의 운영상 중요성을 반영해야 한다.

임계값 의존적 분류 평가 지표(Threshold-Dependent Classification Metric)는 특정 결정 경계(Decision Boundary)에서의 평가를 가능하게 한다. 이진 분류와 다중 레이블 분류 작업에서는 거짓 양성(False Positive)과 거짓 음성(False Negative) 사이의 균형을 맞추기 위한 임계값 선택(Threshold Selection)이 필요한 경우가 많다. TorchMetrics는 적용 가능한 평가 지표의 임계값을 구성할 수 있도록 하여 운영 지점(Operating Point)에 대한 체계적인 조사를 지원한다. 임계값 최적화(Threshold Optimization)는 독립적인 최종 테스트 데이터셋이 아닌 검증 데이터를 사용하여 수행해야 한다.

TorchMetrics의 회귀 평가 지표(Regression Metric)는 평균 절대 오차(Mean Absolute Error, MAE), 평균 제곱 오차(Mean Squared Error, MSE), 평균 절대 백분율 오차(Mean Absolute Percentage Error, MAPE), 결정계수(R-Squared, R²) 등의 구현을 통해 연속값 예측 작업을 지원한다. 이러한 평가 지표는 여러 배치에 걸쳐 오차 통계량(Error Statistics)을 누적하고 평가가 완료된 후 집계된 성능을 계산할 수 있다. 텐서 중심 구현(Tensor-Oriented Implementation)은 CPU, GPU 및 기타 지원 장치에서 동작하는 신경망과의 통합을 용이하게 한다.

컴퓨터 비전 평가(Computer Vision Evaluation)는 이미지 분류(Image Classification), 객체 검출(Object Detection), 분할(Segmentation), 이미지 품질 평가(Image Quality Assessment)를 위한 전문화된 TorchMetrics 구현의 이점을 활용한다. 객체 검출 평가 지표에는 평균 정밀도의 평균(Mean Average Precision, mAP)과 평균 재현율의 평균(Mean Average Recall, mAR)이 포함되며, 분할 평가에는 IoU 및 다이스 기반 측정값(Dice-Based Measurement)을 적용할 수 있다. 이러한 도구는 경계 상자(Bounding Box), 신뢰도 점수(Confidence Score), 클래스 레이블(Class Label), 공간 마스크(Spatial Mask)를 포함하는 구조화된 예측값을 지원한다.

객체 검출 평가(Object Detection Evaluation)는 일반적인 분류 평가를 넘어서는 요구사항을 도입한다. 예측된 객체는 공간적 중첩(Spatial Overlap), 클래스 일치 여부(Class Identity), 신뢰도 기반 순위화(Confidence-Based Ranking)에 따라 참조 주석(Reference Annotation)과 매칭되어야 한다. TorchMetrics의 객체 검출 구현은 COCO 기반 평균 정밀도 계산을 포함하여 호환 가능한 백엔드(Backend)를 통한 표준화된 평가 절차를 지원함으로써 일관된 벤치마크 조건에서 객체 검출 모델을 평가할 수 있도록 한다.

이미지 품질 평가(Image Quality Evaluation)는 최대 신호 대 잡음비(Peak Signal-to-Noise Ratio, PSNR), 구조적 유사도(Structural Similarity, SSIM), 학습 기반 지각적 이미지 패치 유사도(Learned Perceptual Image Patch Similarity, LPIPS)와 같은 평가 지표를 통해 지원된다. 이러한 지표는 복원 정확도(Reconstruction Accuracy), 구조적 보존(Structural Preservation), 지각적 유사성(Perceptual Resemblance)에 대한 서로 다른 관점을 제공한다. 적용 가능성은 이미지 생성 또는 복원 작업, 예상 입력값 범위, 정규화 절차, 참조 이미지의 가용성에 따라 달라진다.

자연어 처리 평가 지표(Natural Language Processing Metric)는 TorchMetrics를 시퀀스 중심 평가 작업(Sequence-Oriented Evaluation Task)으로 확장한다. 구현에는 BLEU, ROUGE, 문자 오류율(Character Error Rate, CER), 단어 오류율(Word Error Rate, WER) 및 기타 텍스트 기반 측정값이 포함된다. 이러한 지표는 기계 번역(Machine Translation), 텍스트 요약(Text Summarization), 자동 음성 인식(Automatic Speech Recognition, ASR), 시퀀스 생성(Sequence Generation)과 같은 애플리케이션을 지원한다. 다만 전처리 요구사항과 집계 규약은 실험 전반에서 일관되게 유지되어야 한다.

평가 지표 컬렉션(MetricCollection) 추상화는 여러 평가 지표를 통합된 인터페이스(Unified Interface)를 통해 관리할 수 있도록 한다. 엔지니어는 모든 평가 지표에 대해 개별적인 업데이트, 계산, 상태 초기화 절차를 유지하는 대신 관련 평가 지표를 공통 컬렉션으로 구성할 수 있다. 이러한 접근 방식은 평가 코드를 단순화하고 구성의 일관성(Configuration Consistency)을 향상시키며, 포괄적인 성능 측정 기능을 복잡한 머신러닝 워크플로에 통합하는 작업을 용이하게 한다.

MetricCollection은 호환 가능한 평가 지표들이 중간 상태(Intermediate State)를 공유하는 경우 계산을 최적화할 수도 있다. 예를 들어 공통 혼동 통계량(Confusion Statistics)에서 파생되는 분류 평가 지표는 지원되는 구성에서 불필요한 상태 업데이트의 중복을 방지할 수 있다. 이러한 최적화는 평가 시스템이 다수의 지표를 동시에 모니터링할 때 유용하며, 특히 계산 효율성(Computational Efficiency)과 메모리 효율성(Memory Efficiency)이 중요한 대규모 학습 환경에서 높은 가치를 제공한다.

장치 호환성(Device Compatibility)은 PyTorch 생태계 내에서 TorchMetrics가 제공하는 근본적인 장점 중 하나이다. 평가 지표 객체와 등록된 상태(Registered State)는 익숙한 PyTorch 메커니즘을 사용하여 지원되는 장치 간에 이동할 수 있다. 평가 지표 계산을 모델 추론과 가까운 위치에서 수행하면 가속기 메모리(Accelerator Memory)와 호스트 메모리(Host Memory) 사이의 불필요한 데이터 전송을 줄일 수 있다. 다만 일부 전문화된 평가 지표는 CPU 기반 처리 또는 외부 계산 의존성(External Computational Dependency)을 요구할 수 있다.

분산 평가(Distributed Evaluation)는 TorchMetrics의 또 다른 핵심 기능이다. 모델이 여러 프로세스 또는 장치에 걸쳐 동작할 때 각 프로세스는 전체 데이터셋의 일부만 평가할 수 있다. TorchMetrics는 분산 작업자(Distributed Worker) 사이에서 평가 지표 상태를 동기화하기 위한 메커니즘을 제공한다. 이를 통해 최종 계산 결과는 개별적으로 분리된 지역 성능 측정값(Local Performance Measurement)이 아니라 전역적으로 누적된 관측값(Globally Accumulated Observation)을 반영할 수 있다.

올바른 분산 집계(Distributed Aggregation)는 각 평가 지표 상태의 수학적 특성에 따라 달라진다. 샘플 수와 누적 오차와 같은 가산적 통계량(Additive Statistics)은 일반적으로 합산(Summation)을 통해 결합할 수 있다. 다른 평가 지표는 예측값 연결(Concatenation), 적절한 통계량의 평균화(Averaging), 전문화된 축소 연산(Reduction Procedure)을 요구한다. TorchMetrics는 평가 지표 상태 등록 메커니즘(Metric State Registration Mechanism)을 통해 상태별 축소 동작(State-Specific Reduction Behavior)을 정의할 수 있도록 한다.

분산 동기화(Distributed Synchronization)가 모든 평가 편향(Evaluation Bias)의 원인을 자동으로 제거하는 것은 아니다. 데이터셋 크기가 처리 장치의 수와 적절하게 호환되지 않는 경우 분산 데이터 샘플러(Distributed Data Sampler)가 반복된 관측값을 도입할 수 있다. 엔지니어는 중복 샘플(Duplicated Sample), 불완전한 배치(Incomplete Batch), 일관되지 않은 평가 분할(Evaluation Partition)이 집계 결과를 왜곡하지 않도록 해야 한다. 특히 정확한 데이터셋 전체 범위 평가(Dataset Coverage)를 요구하는 벤치마크 점수를 보고할 때 이러한 사항이 중요하다.

메모리 사용량(Memory Consumption)은 서로 다른 TorchMetrics 구현에 따라 상당한 차이를 보인다. 고정 크기의 충분통계량(Fixed-Size Sufficient Statistics)을 기반으로 하는 평가 지표는 일반적으로 데이터셋 크기와 관계없이 제한된 메모리를 요구한다. 일부 AUROC 및 평균 정밀도 구성을 포함하는 정확한 순위 평가 지표(Exact Ranking Metric)는 예측 점수와 참조 레이블을 저장할 수 있다. 임계값 구간화 근사(Threshold-Binned Approximation)는 수치적 근사 오차가 허용되는 경우 메모리 요구사항을 줄일 수 있다.

수치 정밀도(Numerical Precision)는 딥러닝 평가에서 또 다른 중요한 고려사항이다. 혼합 정밀도 추론(Mixed-Precision Inference)은 계산 비용을 줄일 수 있지만, 낮은 정밀도의 누적 연산(Low-Precision Accumulation)은 반올림 오차(Rounding Error) 또는 수치적 불안정성(Numerical Instability)을 발생시킬 수 있다. 평가 지표 상태는 수학적 연산에 적합한 데이터 유형(Data Type)을 사용해야 하며, 민감한 평가 계산은 대규모 데이터셋과 장기간의 평가 과정에서 신뢰성을 유지하기 위해 더 높은 정밀도의 표현을 요구할 수 있다.

TorchMetrics는 일반적인 PyTorch 학습 루프(Training Loop) 및 Lightning과 같은 상위 수준 프레임워크(Higher-Level Framework)와 자연스럽게 통합된다. 평가 지표 객체는 검증 및 테스트 단계에서 업데이트될 수 있으며, 집계된 결과는 적절한 실행 경계(Execution Boundary)에서 기록될 수 있다. 서로 다른 실험 조건에서 수집된 관측값이 내부 상태에서 혼합되는 것을 방지하기 위해 학습, 검증, 테스트에 대해 각각 독립적인 평가 지표 인스턴스(Metric Instance)를 유지해야 한다.

사용자 정의 평가 지표 구현(Custom Metric Implementation)은 Metric 기본 클래스를 확장하는 방식으로 지원된다. 개발자는 add_state 메서드를 사용하여 지속적으로 유지되는 상태(Persistent State)를 정의하고, 입력되는 관측값이 이러한 상태를 어떻게 변경하는지 지정하며, 최종적인 수학적 계산을 구현한다. 이러한 아키텍처는 도메인별 성능 지표(Domain-Specific Performance Indicator)가 표준화된 평가 지표와 동일한 생명주기, 장치 관리, 분산 동기화 메커니즘에 참여할 수 있도록 한다.

사용자 정의 평가 지표(Custom Evaluation Metric)는 벤치마킹 시스템(Benchmarking System)에 통합되기 전에 엄격한 검증(Rigorous Verification)을 거쳐야 한다. 예상 결과가 알려진 합성 데이터셋(Synthetic Dataset)을 활용하여 수학적 정확성을 테스트할 수 있으며, 독립적인 구현과의 비교를 통해 불일치를 식별할 수 있다. 추가적인 테스트는 대표적인 조건에서 빈 입력값(Empty Input), 누락된 클래스(Missing Class), 반복 업데이트(Repeated Update), 상태 초기화, 장치 간 이동(Device Transfer), 분산 집계 동작을 조사해야 한다.

재현 가능한 TorchMetrics 평가(Reproducible TorchMetrics Evaluation)는 라이브러리 버전, 작업 구성(Task Configuration), 입력 변환(Input Transformation), 임계값, 평균화 전략, 동기화 설정(Synchronization Setting), 수치 정밀도에 대한 문서화를 요구한다. 평가 결과는 실험 추적 시스템(Experiment Tracking System)을 통해 모델 및 데이터셋 버전과 연계되어야 한다. 이러한 정보는 엔지니어가 실제 모델 성능 개선과 평가 지표 구성 또는 구현 차이로 인해 발생한 변화를 구분할 수 있도록 한다.

궁극적으로 TorchMetrics는 성능 측정을 현대적인 딥러닝 시스템의 계산 특성(Computational Characteristic)과 일치시키는 통합 평가 아키텍처(Integrated Evaluation Architecture)를 제공한다. 상태 유지형 설계(Stateful Design), 텐서 호환성(Tensor Compatibility), 분산 동기화(Distributed Synchronization), 평가 지표 컬렉션(Metric Collection), 확장성(Extensibility)은 확장 가능하고 유지보수가 용이한 평가 워크플로를 지원한다. 그러나 신뢰할 수 있는 적용은 수학적으로 정확한 집계, 검증된 구성(Validated Configuration), 통제된 평가 프로토콜(Controlled Evaluation Protocol), 보고된 결과에 대한 의미 있는 해석(Meaningful Interpretation)에 의해 결정된다.

## 12.03 HuggingFace Evaluate [w/Code]

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

Hugging Face Evaluate는 머신러닝 애플리케이션 전반에서 평가 절차(Evaluation Procedure)를 단순화하고 표준화하기 위해 설계된 모듈형 파이썬 라이브러리(Modular Python Library)이다. 데이터셋, 모델 추론 파이프라인(Model Inference Pipeline), 실험 워크플로(Experimental Workflow)에 통합할 수 있는 재사용 가능한 평가 구성 요소를 제공한다. 특히 자연어 처리(Natural Language Processing, NLP)와 밀접한 관련이 있지만, 해당 아키텍처는 컴퓨터 비전(Computer Vision), 오디오 처리(Audio Processing) 및 기타 머신러닝 도메인 전반의 평가 작업도 지원한다.

Hugging Face Evaluate의 주요 목표는 평가 로직(Evaluation Logic)을 모델 구현(Model Implementation) 및 데이터셋 관리(Dataset Management)로부터 분리하는 것이다. 엔지니어는 모든 실험에 대해 독립적인 평가 지표 계산을 개발하는 대신 일관된 프로그래밍 인터페이스를 통해 표준화된 평가 모듈(Standardized Evaluation Module)에 접근할 수 있다. 이러한 분리는 유지보수성(Maintainability)을 향상시키고 구현의 불일치를 줄이며, 서로 다른 모델과 실험 구성 사이의 의미 있는 비교를 용이하게 한다.

Hugging Face Evaluate는 Transformers, Datasets, Tokenizers, Accelerate 및 Hugging Face Hub를 포함하는 광범위한 생태계(Ecosystem)에 속한다. 이러한 구성 요소들은 데이터셋 준비(Dataset Preparation), 모델 추론(Model Inference), 분산 실행(Distributed Execution), 평가(Evaluation)를 종합적으로 지원한다. 그러나 Evaluate는 예측값이 반드시 Hugging Face 모델에서만 생성되어야 한다고 요구하지 않으므로 외부 프레임워크와 추론 서비스에서 생성된 출력도 동일한 인터페이스를 통해 평가할 수 있다.

이 라이브러리는 평가 모듈을 평가 지표(Metrics), 비교(Comparisons), 측정(Measurements)이라는 세 가지 주요 범주로 구성한다. 평가 지표는 참조 관측값에 대한 모델 성능을 정량화하고, 비교는 대안적인 예측값 또는 모델 출력 사이의 관계를 조사하며, 측정은 데이터셋이나 생성된 콘텐츠의 특성을 분석한다. 이러한 구분은 평가를 전통적인 정확도 계산(Accuracy Calculation)에서 모델 행동(Model Behavior)과 데이터 특성(Data Characteristic)에 대한 광범위한 분석으로 확장한다.

평가 모듈(Evaluation Module)은 일반적으로 사용 가능한 모듈을 가져오고 계산 인터페이스(Computational Interface)를 준비하는 evaluate.load 함수를 통해 초기화된다. 모듈은 검증된 기존 구현, 커뮤니티 기여(Community Contribution) 또는 로컬 평가 스크립트(Local Evaluation Script)에서 제공될 수 있다. 엔지니어는 로드된 모듈을 재현 가능한 벤치마킹 워크플로(Reproducible Benchmarking Workflow)에 통합하기 전에 출처(Provenance), 구현 세부사항, 의존성(Dependency), 버전 정보를 검증해야 한다.

각 평가 모듈은 의도된 목적, 예상 입력값(Expected Input), 출력 구조(Output Structure), 관련 구현 특성에 관한 설명형 메타데이터(Descriptive Metadata)를 제공한다. 이러한 정보는 엔지니어가 특정 모듈이 대상 평가 작업에 적합한지 판단할 수 있도록 지원한다. 서로 다른 구현이 유사한 평가 지표 이름을 사용하면서도 서로 다른 계산 규약(Computational Convention)을 따르는 경우, 평가 지표 정의(Metric Definition)와 입력 명세(Input Specification)를 검토하는 것이 특히 중요하다.

compute 메서드는 평가 모듈을 실행하기 위한 주요 인터페이스(Principal Interface)이다. 엔지니어는 예측값(Prediction), 참조 관측값(Reference Observation), 선택적인 평가 지표별 매개변수(Metric-Specific Parameter)를 제공하며, 이후 모듈은 구조화된 평가 결과(Structured Evaluation Result)를 반환한다. 이러한 인터페이스는 다양한 평가 작업에서 일관된 실행 패턴(Execution Pattern)을 확립하는 동시에 개별 모듈이 전문화된 수학적 절차와 입력 요구사항을 정의할 수 있도록 한다.

점진적 평가(Incremental Evaluation)는 최종 평가 지표 계산 전에 개별 관측값 또는 예측값 배치를 수집할 수 있도록 하는 add 및 add_batch 메서드를 통해 지원된다. 이러한 기능은 대규모 데이터셋에 대한 추론이 점진적으로 수행되는 경우 유용하다. 필요한 관측값이 모두 누적되면 compute 메서드는 수집된 평가 레코드(Evaluation Record)를 처리하고 이에 대응하는 집계 측정값(Aggregate Measurement)을 생성한다.

고정 크기의 수치 통계량(Fixed-Size Numerical Statistics)만을 유지하는 평가 지표 시스템과 달리, Hugging Face Evaluate는 Apache Arrow 기반 저장 메커니즘(Storage Mechanism)을 통해 평가 레코드를 유지할 수 있다. 이러한 아키텍처는 누적된 관측값의 효율적인 직렬화(Serialization)와 조정(Coordination)을 지원한다. 그러나 예측값을 점진적으로 저장한다고 해서 반드시 일정한 메모리 사용량(Constant Memory Consumption)이 보장되는 것은 아니다. 최종 계산 과정에서 수집된 데이터의 상당 부분에 접근해야 할 수도 있기 때문이다.

분류 평가(Classification Evaluation)는 Hugging Face Evaluate의 대표적이고 직접적인 적용 분야이다. 사용 가능한 모듈은 정확도(Accuracy), 정밀도(Precision), 재현율(Recall), F1 점수(F1 Score) 및 기타 전통적인 분류 평가 지표를 지원한다. 예측값과 참조 레이블(Reference Label)은 예상되는 데이터 표현(Data Representation)을 따라야 하며, 평균화 전략(Averaging Strategy), 양성 클래스 정의(Positive Class Definition), 레이블 해석(Label Interpretation)을 제어하는 매개변수는 해당되는 경우 명시적으로 구성해야 한다.

여러 평가 모듈은 evaluate.combine 인터페이스를 통해 결합될 수 있으며, 이를 통해 관련 평가 지표를 공통의 실행 절차(Common Execution Procedure)에서 계산할 수 있다. 예를 들어 정확도, 정밀도, 재현율, F1 점수를 하나의 통합된 분류 평가 구성(Consolidated Classification Evaluation Configuration)으로 그룹화할 수 있다. 이러한 접근 방식은 결합된 모듈들이 호환 가능한 예측값 및 참조 데이터 표현을 지원한다는 조건에서 평가 지표 관리를 단순화하고 일관된 보고(Consistent Reporting)를 지원한다.

자연어 생성 평가(Natural Language Generation Evaluation)는 이 라이브러리의 가장 중요한 적용 분야 중 하나이다. 생성된 시퀀스(Generated Sequence)는 여러 개의 유효한 정답을 허용하는 경우가 많으므로 정확한 레이블 일치(Exact Label Matching)만으로는 포괄적인 성능 평가를 수행하기 어렵다. Hugging Face Evaluate는 어휘적 중첩(Lexical Overlap), 시퀀스 유사도(Sequence Similarity), 의미적 관계(Semantic Relationship), 생성된 응답의 기타 특성을 조사하는 검증된 텍스트 생성 평가 지표(Text Generation Metric)에 대한 접근을 제공한다.

BLEU 기반 평가(BLEU-Based Evaluation)는 수정된 N-그램 정밀도(Modified N-Gram Precision)와 길이 부족 페널티(Brevity Penalty)를 통해 생성된 텍스트와 참조 시퀀스 사이의 유사도를 측정한다. 일반적으로 기계 번역 평가(Machine Translation Evaluation)와 밀접하게 관련되어 있다. Hugging Face Evaluate는 BLEU 관련 구현에 대한 접근을 제공하지만, 엔지니어는 실험 결과를 비교할 때 각 구현의 토큰화 절차(Tokenization Procedure), 평활화 방법(Smoothing Method), 참조 데이터 형식 요구사항(Reference Formatting Requirement), 수치 출력 범위(Numerical Output Scale)를 구분해야 한다.

SacreBLEU는 중요한 전처리 및 점수 산정 규약(Scoring Convention)을 통제함으로써 기계 번역 평가를 위한 표준화된 접근 방식(Standardized Approach)을 제공한다. 이를 활용하면 독립적으로 구현된 토큰화 절차로 인해 발생하는 불일치를 줄일 수 있다. 그러나 재현 가능한 보고(Reproducible Reporting)를 위해서는 보고된 점수와 함께 토큰화 설정(Tokenization Setting), 대소문자 처리(Case Handling), 평활화 방식(Smoothing Choice), 버전 정보를 포함하는 관련 SacreBLEU 구성을 기록해야 한다.

ROUGE 기반 평가(ROUGE-Based Evaluation)는 참조 문서와의 콘텐츠 중첩(Content Overlap)이 중요한 텍스트 요약(Text Summarization) 및 기타 생성 작업에 빈번하게 적용된다. ROUGE 변형(ROUGE Variant)은 유니그램 중첩(Unigram Overlap), 바이그램 중첩(Bigram Overlap), 최장 공통 부분 수열(Longest Common Subsequence, LCS)을 조사한다. Hugging Face Evaluate는 재사용 가능한 모듈을 통해 이러한 측정값을 지원함으로써 엔지니어가 생성된 콘텐츠의 포괄 범위(Content Coverage)와 어휘적 유사도(Lexical Similarity)에 대한 다양한 측면을 조사할 수 있도록 한다.

METEOR는 구현 방식과 언어 자원(Language Resource)에 따라 정확한 일치(Exact Match), 어간 추출(Stemming), 동의어 관계(Synonym Relationship)를 고려할 수 있는 정렬 메커니즘(Alignment Mechanism)을 통합함으로써 어휘 기반 평가(Lexical Evaluation)를 확장한다. 이는 엄격한 N-그램 매칭(N-Gram Matching)에 대한 대안적인 평가 관점을 제공한다. 엔지니어는 언어 호환성(Language Compatibility)과 외부 자원 요구사항(External Resource Requirement)을 검증해야 한다. 이러한 요소들은 METEOR 결과의 가용성과 해석에 모두 영향을 미치기 때문이다.

임베딩 기반 평가(Embedding-Based Evaluation)는 생성된 시퀀스와 참조 텍스트 사이의 의미적 관계를 조사함으로써 상호 보완적인 접근 방식을 제공한다. BERTScore는 문맥 기반 토큰 표현(Contextual Token Representation)을 활용하여 유사도 기반 정밀도, 재현율, F1 측정값을 계산한다. Hugging Face Evaluate를 통한 통합은 의미적 평가(Semantic Assessment)를 생성 워크플로에 포함할 수 있도록 하지만, 결과 점수는 선택된 표현 모델(Representation Model)과 구성에 따라 달라진다.

질의응답 평가(Question Answering Evaluation)는 일반적으로 정확 일치(Exact Match, EM)와 토큰 수준 F1 측정값(Token-Level F1 Measurement)에 의존한다. SQuAD와 같은 데이터셋과 관련된 평가 모듈은 검증된 정규화(Normalization) 및 정답 비교 절차(Answer Comparison Procedure)를 구현한다. 이러한 구현은 구조화된 예측 레코드(Structured Prediction Record), 질문 식별자(Question Identifier), 복수의 허용 가능한 참조 정답을 요구할 수 있다. 이는 모든 입력 형식이 동일하다고 가정하기보다 벤치마크별 데이터 스키마(Benchmark-Specific Data Schema)를 준수하는 것이 중요함을 보여준다.

시퀀스 레이블링 작업(Sequence Labeling Task)은 예측값이 토큰, 레이블, 개체 경계(Entity Boundary) 사이의 관계를 보존해야 하므로 추가적인 평가 요구사항을 도입한다. seqeval 통합은 개체명 인식(Named Entity Recognition, NER) 및 관련 시퀀스 레이블링 애플리케이션의 평가를 지원한다. 개체 수준 정밀도(Entity-Level Precision), 재현율, F1 점수는 레이블 시퀀스의 올바른 재구성과 BIO 또는 IOB2와 같은 태깅 규약(Tagging Convention)의 일관된 해석에 의해 결정된다.

오디오 및 음성 인식 평가(Audio and Speech Recognition Evaluation)는 단어 오류율(Word Error Rate, WER)과 문자 오류율(Character Error Rate, CER) 등의 평가 지표를 사용하여 수행할 수 있다. 이러한 측정값은 삽입(Insertion), 삭제(Deletion), 치환(Substitution) 연산을 통해 예측된 전사 텍스트(Predicted Transcription)와 참조 텍스트 사이의 차이를 정량화한다. 텍스트 정규화(Text Normalization), 문장부호 처리(Punctuation Handling), 대소문자 변환(Case Conversion), 언어별 분할(Language-Specific Segmentation)은 보고되는 전사 성능에 상당한 영향을 미칠 수 있으므로 통제되어야 한다.

evaluator 인터페이스는 지원되는 작업 파이프라인(Task Pipeline), 평가 데이터셋(Evaluation Dataset), 평가 지표 모듈(Metric Module)을 연결하기 위한 상위 수준 추상화(Higher-Level Abstraction)를 제공한다. 엔지니어는 모든 추론 및 점수 산정 연산을 수동으로 조정하는 대신 작업별 평가기(Task-Specific Evaluator)를 사용하여 일반적인 평가 워크플로를 실행할 수 있다. 지원되는 작업과 입력 규약은 라이브러리 버전에 따라 달라지므로 호환성 검증(Compatibility Verification)은 구현 계획(Implementation Planning)의 중요한 부분이다.

Hugging Face Transformers와의 통합은 평가를 모델 학습 및 검증 워크플로(Model Training and Validation Workflow)에 포함할 수 있도록 한다. Trainer 인터페이스는 평가 모듈을 실행하기 전에 모델 출력을 적절한 예측값 표현으로 변환하는 사용자 정의 compute_metrics 함수를 호출할 수 있다. 분류 로짓(Classification Logit)은 클래스 선택(Class Selection)을 요구할 수 있으며, 시퀀스 생성 출력(Sequence Generation Output)은 평가 지표 계산 전에 디코딩(Decoding)과 정규화(Normalization)를 요구할 수 있다.

Hugging Face Datasets와의 통합은 평가 관측값(Evaluation Observation)과 참조 주석(Reference Annotation)의 관리를 단순화한다. 데이터셋 객체(Dataset Object)는 텍스트, 이미지, 오디오, 레이블 및 관련 메타데이터에 대한 구조화된 접근(Structured Access)을 제공한다. 엔지니어는 명시적인 데이터셋 스키마(Dataset Schema), 개정 버전 식별자(Revision Identifier), 예측값과 참조 관측값 사이의 일관된 관계를 유지하면서 통제된 전처리 변환(Controlled Preprocessing Transformation)을 적용하고 적절한 평가 분할(Evaluation Partition)을 선택할 수 있다.

분산 평가(Distributed Evaluation)는 대규모 모델 또는 광범위한 벤치마크 데이터셋이 여러 처리 장치를 요구하는 경우 특히 중요하다. Hugging Face Evaluate는 프로세스 식별자(Process Identifier), 공유 저장소(Shared Storage), 실험별 구성(Experiment-Specific Configuration)을 사용하여 분산 프로세스 사이의 평가 레코드를 조정하기 위한 메커니즘을 제공한다. 이러한 메커니즘은 여러 작업자(Worker)가 독립적으로 예측값을 생성하는 경우에도 중앙 집중식 최종 평가 지표 계산(Centralized Final Metric Computation)을 지원한다.

분산 실행(Distributed Execution)은 독립적으로 계산된 점수를 단순히 평균하는 방식으로 정확하게 계산할 수 없는 평가 지표에서 높은 가치를 제공한다. 코퍼스 수준 BLEU(Corpus-Level BLEU), 순위 측정값(Ranking Measurement), 일부 비선형 분류 평가 지표(Nonlinear Classification Metric)는 전역적으로 누적된 관측값(Globally Accumulated Observation) 또는 이에 상응하는 충분통계량(Sufficient Statistics)에 대한 접근을 요구한다. 최종 계산 전에 평가 레코드를 수집하면 분산 워크로드(Distributed Workload) 전반에서 이러한 측정값의 수학적 의미를 보존하는 데 도움이 된다.

평가 재현성(Evaluation Reproducibility)은 통계적 불확실성(Statistical Uncertainty)과 표본 변동성(Sampling Variability)에도 영향을 받는다. 지원되는 상위 수준 평가기 워크플로는 적절한 구성에서 부트스트랩 기반 신뢰구간 추정(Bootstrap-Based Confidence Interval Estimation)을 제공할 수 있다. 이러한 절차는 관찰된 성능 점수에 내재된 불확실성을 특성화하는 데 도움이 된다. 다만 그 타당성(Validity)은 표본추출 가정(Sampling Assumption), 데이터셋 구조, 재표본추출 반복 횟수(Number of Resampling Iterations), 선택된 평가 지표의 특성에 따라 달라진다.

사용자 정의 평가 모듈(Custom Evaluation Module)은 기존 평가 지표가 애플리케이션별 요구사항(Application-Specific Requirement)을 충분히 표현하지 못하는 경우 개발자가 라이브러리를 확장할 수 있도록 한다. 사용자 정의 평가 지표 구현(Custom Metric Implementation)은 일반적으로 EvaluationModule 또는 Metric 추상화를 통해 설명형 메타데이터, 예상 입력 특성(Expected Input Feature), 계산 로직(Computational Logic)을 정의한다. 이러한 아키텍처는 전문화된 평가 절차가 표준화된 모듈 로딩(Module Loading), 데이터 수집(Data Collection), 결과 생성(Result Generation) 워크플로에 참여할 수 있도록 한다.

커뮤니티 개발 평가 모듈(Community-Developed Evaluation Module)은 유연성(Flexibility)을 제공하지만 소프트웨어 품질(Software Quality), 의존성 관리(Dependency Management), 실행 보안(Execution Security)과 관련된 추가적인 고려사항을 도입한다. 외부에서 제공된 평가 스크립트를 로드하면 평가 환경 내부에서 파이썬 코드가 실행될 수 있다. 엔지니어는 커뮤니티 평가 지표를 민감한 워크로드 또는 운영 환경 중심 워크로드(Production-Oriented Workload)에 적용하기 전에 익숙하지 않은 구현을 검토하고, 신뢰할 수 있는 출처를 사용하며, 모듈 개정 버전을 통제하고, 수학적 정확성을 검증해야 한다.

Hugging Face Evaluate는 대규모 언어 모델 평가 워크플로(Large Language Model Evaluation Workflow)에 통합될 수 있지만, 전통적인 텍스트 유사도 평가 지표(Text Similarity Metric)만으로는 사실적 정확성(Factual Accuracy), 추론 품질(Reasoning Quality), 지시사항 준수(Instruction Compliance), 안전성(Safety)을 독립적으로 확립할 수 없다. 이러한 평가 차원(Evaluation Dimension)은 작업별 정확성 검사(Task-Specific Correctness Check), 구조화된 평가 기준표(Structured Assessment Rubric), 인간 평가(Human Evaluation), 신중하게 검증된 모델 기반 판정 절차(Model-Based Judging Procedure)를 포함하는 상호 보완적인 평가 방법을 요구한다.

평가 결과(Evaluation Result)는 구조화된 보고서(Structured Report)와 실험 추적 시스템(Experiment Tracking System)을 통해 보존되어야 한다. 관련 메타데이터에는 모델 식별자(Model Identifier), 데이터셋 개정 버전(Dataset Revision), 평가 모듈 버전(Evaluation Module Version), 전처리 절차(Preprocessing Procedure), 생성 매개변수(Generation Parameter), 평가 지표별 구성(Metric-Specific Configuration)이 포함된다. 이러한 세부사항을 기록하면 엔지니어는 실제 성능 개선과 평가 설정, 외부 의존성 또는 벤치마크 구현의 변경으로 인해 발생한 변화를 구분할 수 있다.

궁극적으로 Hugging Face Evaluate는 표준화된 머신러닝 평가 워크플로를 구현하기 위한 재사용 가능하고 확장 가능한 기반(Reusable and Extensible Foundation)을 제공한다. 모듈형 아키텍처(Modular Architecture), 데이터셋 통합(Dataset Integration), 점진적 데이터 수집(Incremental Data Collection), 분산 실행 지원(Distributed Execution Support), 사용자 정의 평가 기능(Custom Evaluation Capability)은 이론적인 성능 측정을 실용적인 엔지니어링 프로세스와 연결한다. 그러나 신뢰할 수 있는 적용을 위해서는 검증된 평가 지표(Validated Metric), 통제된 구성(Controlled Configuration), 재현 가능한 프로토콜(Reproducible Protocol), 도메인 특성을 고려한 평가 결과 해석(Domain-Aware Interpretation)이 요구된다.

## 12.04 COCO API and Detection Tools [w/Code]

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

COCO API는 컴퓨터 비전 시스템(Computer Vision System)에서 객체 검출(Object Detection), 인스턴스 분할(Instance Segmentation), 인간 키포인트 추정(Human Keypoint Estimation) 모델을 평가하기 위한 표준화된 기반을 제공한다. 원래 COCO(Common Objects in Context) 데이터셋을 위해 개발되었으며, 현재는 학술 연구와 산업 애플리케이션에서 널리 채택되는 평가 프레임워크(Evaluation Framework)로 자리 잡았다. 표준화된 주석 구조(Annotation Structure)와 평가 절차(Evaluation Procedure)는 서로 다른 객체 검출 아키텍처 간의 일관된 비교를 가능하게 한다.

객체 검출 평가(Object Detection Evaluation)는 모델이 이미지 내에 존재하는 여러 객체의 의미적 범주(Semantic Category)와 공간적 위치(Spatial Location)를 모두 식별해야 한다는 점에서 전통적인 분류 평가(Classification Evaluation)와 근본적으로 다르다. 예측값은 일반적으로 경계 상자(Bounding Box), 클래스 식별자(Class Identifier), 신뢰도 점수(Confidence Score)를 포함한다. 따라서 평가 과정에서는 위치 추정 정확도(Localization Accuracy), 분류 정확성(Classification Correctness), 신뢰도 기반 순위화(Confidence-Based Ranking), 예측 객체와 실제 정답 주석(Ground-Truth Annotation) 사이의 대응 관계를 종합적으로 분석해야 한다.

COCO 평가 생태계(COCO Evaluation Ecosystem)는 표준화된 데이터셋 표현(Dataset Representation), 주석 관리 인터페이스(Annotation Management Interface), 공간적 중첩 계산(Spatial Overlap Calculation), 객체 매칭 절차(Object Matching Procedure), 성능 집계 메커니즘(Performance Aggregation Mechanism)으로 구성된다. 이러한 구성 요소는 기반 객체 검출 아키텍처와 독립적으로 적용할 수 있는 공통 평가 프로토콜(Common Evaluation Protocol)을 확립한다. 따라서 합성곱 신경망(Convolutional Neural Network, CNN), 비전 트랜스포머(Vision Transformer, ViT), 멀티모달 아키텍처(Multimodal Architecture)를 기반으로 하는 모델을 동등한 조건에서 평가할 수 있다.

COCO API의 파이썬 구현(Python Implementation)은 일반적으로 pycocotools 패키지를 통해 접근할 수 있다. 주요 구성 요소에는 데이터셋 및 주석 관리를 위한 COCO 클래스, 성능 평가를 위한 COCOeval 클래스, 분할 관련 연산을 위한 마스크 유틸리티(Mask Utility)가 포함된다. 이러한 구성 요소들은 참조 주석 로딩(Reference Annotation Loading), 모델 예측값 처리(Model Prediction Processing), 공간적 관계 계산(Spatial Relationship Calculation), 벤치마크 결과 생성(Benchmark Result Generation)을 위한 재사용 가능한 기능을 제공한다.

COCO 주석 형식(COCO Annotation Format)은 이미지, 주석, 객체 범주를 설명하는 구조화된 JSON 레코드(Structured JSON Record)로 데이터셋 정보를 구성한다. 이미지 레코드(Image Record)는 식별자와 관련 이미지 메타데이터(Image Metadata)를 포함하며, 주석 레코드(Annotation Record)는 개별 객체를 이미지 식별자, 범주 식별자, 경계 상자, 분할 정보 및 기타 속성과 연결한다. 범주 레코드(Category Record)는 데이터셋 내에서 표현되는 의미적 클래스(Semantic Class)를 정의한다.

일관된 식별자 관리(Identifier Management)는 COCO 평가를 위한 데이터셋 준비 과정에서 필수적이다. 이미지 식별자(Image Identifier)는 예측값을 해당 참조 이미지와 정확하게 연결해야 하며, 범주 식별자(Category Identifier)는 데이터셋에서 정의된 의미적 관계(Semantic Relationship)를 보존해야 한다. 내부 모델 클래스 인덱스(Internal Model Class Index)와 외부 데이터셋 범주 식별자(External Dataset Category Identifier) 사이의 잘못된 매핑(Mapping)은 예측된 객체 위치가 정확한 경우에도 평가 결과를 상당히 왜곡할 수 있다.

표준 COCO 주석 형식에서 경계 상자(Bounding Box)는 수평 위치(Horizontal Position), 수직 위치(Vertical Position), 너비(Width), 높이(Height)를 사용하여 표현된다. 위치는 경계 상자의 좌측 상단 모서리(Upper-Left Corner)에 해당한다. 객체 검출 프레임워크는 모서리 기반 좌표(Corner-Based Coordinate) 또는 정규화된 중심점 기반 표현(Normalized Center-Based Representation)을 포함하는 대안적인 좌표 규약(Coordinate Convention)을 사용하는 경우가 많다. 따라서 예측값을 COCO 평가 인터페이스에 제출하기 전에 적절한 좌표 변환(Coordinate Conversion)이 필요하다.

객체 검출 결과 레코드(Detection Result Record)는 일반적으로 이미지 식별자, 범주 식별자, 경계 상자, 신뢰도 점수를 포함한다. 이러한 레코드는 개별 예측 객체(Predicted Object)를 표현하며 일반적으로 JSON 호환 구조(JSON-Compatible Structure)로 직렬화(Serialization)된다. COCO의 loadRes 메서드는 호환 가능한 예측 레코드로부터 결과 데이터셋(Result Dataset)을 구성할 수 있으며, 이를 통해 예측 객체와 참조 주석을 공통 평가 아키텍처(Common Evaluation Architecture)에서 처리할 수 있다.

교집합 대비 합집합 비율(Intersection over Union, IoU)은 COCO 경계 상자 평가와 인스턴스 분할 평가에서 사용되는 기본적인 공간적 중첩 측정값(Spatial Overlap Measurement)이다. 예측 영역(Predicted Region)과 참조 영역(Reference Region)의 교집합 면적(Intersection Area)을 합집합 면적(Union Area)으로 나눈 비율을 계산한다. 높은 값은 강한 공간적 일치(Spatial Agreement)를 나타내며, 낮은 값은 위치 추정 불일치(Localization Discrepancy)를 나타낸다. 이러한 중첩 측정값은 예측값이 지정된 위치 추정 기준(Localization Criterion)을 충족하는지 판단하는 기반이 된다.

COCO 평가는 단일 IoU 임계값(Intersection over Union Threshold)에만 의존하는 객체 검출 프로토콜과 다르다. 표준 경계 상자 및 분할 평가는 0.50부터 0.95까지 0.05 간격으로 구성된 총 10개의 임계값을 고려한다. 이러한 다중 임계값 접근 방식(Multi-Threshold Approach)은 점진적으로 엄격해지는 위치 추정 요구사항(Localization Requirement)에 따라 객체 검출 성능을 평가함으로써 공간적 예측 품질(Spatial Prediction Quality)에 대한 보다 포괄적인 평가를 제공한다.

매칭 절차(Matching Procedure)는 각 이미지와 객체 범주 내에서 예측 객체와 실제 정답 주석 사이의 대응 관계(Correspondence)를 확립한다. 예측값은 신뢰도 점수의 내림차순(Descending Order)에 따라 처리되며, 선택된 중첩 임계값(Overlap Threshold)에 따라 적격 참조 객체(Eligible Reference Object)와 매칭된다. 일반적인 실제 정답 객체는 하나의 검출 결과와만 매칭되는 반면, 군중 주석(Crowd Annotation)과 무시 대상 객체(Ignored Object)는 전문화된 매칭 및 평가 규칙을 따른다.

신뢰도 기반 순위화(Confidence-Based Ranking)는 객체 검출 성능을 결정하는 데 핵심적인 역할을 수행한다. 높은 신뢰도 점수를 가진 예측값은 낮은 신뢰도 점수를 가진 예측값보다 먼저 평가되며, 이는 결과적인 정밀도-재현율 관계(Precision-Recall Relationship)에 영향을 미친다. 올바른 검출 결과에 일관되게 높은 신뢰도를 할당하는 모델은 잘못된 예측값에 유사하거나 더 높은 신뢰도를 할당하는 모델보다 일반적으로 우수한 순위화 성능(Ranking Performance)을 달성한다.

정밀도(Precision)와 재현율(Recall)은 평가 이미지 전반에서 누적된 객체 검출 결과(Accumulated Detection Outcome)를 기반으로 계산된다. 정밀도는 평가된 검출 결과 중 올바르게 매칭된 결과의 비율을 측정하며, 재현율은 적격 참조 객체 중 성공적으로 검출된 객체의 비율을 측정한다. 서로 다른 신뢰도 수준(Confidence Level)에서 예측값을 고려함에 따라 두 지표의 관계가 변화하며, 이를 통해 객체 검출 성능을 특성화하는 정밀도-재현율 곡선(Precision-Recall Curve, PR Curve)이 생성된다.

평균 정밀도(Average Precision, AP)는 표준화된 보간 절차(Standardized Interpolation Procedure)를 통해 정밀도-재현율 관계를 요약한다. COCO 평가는 0부터 1까지의 범위에 걸쳐 총 101개의 재현율 임계값(Recall Threshold)을 사용하며, 순위화된 객체 검출 결과로부터 보간된 정밀도 값(Interpolated Precision Value)을 계산한다. 이러한 규약은 더 적은 수의 재현율 임계값이나 다른 수치 적분 방법(Numerical Integration Method)을 사용하는 대안적인 평균 정밀도 구현과 다르므로 평가 프로토콜의 일관성(Evaluation Protocol Consistency)이 필수적이다.

COCO의 주요 평균 정밀도 지표는 지정된 평가 설정에서 여러 IoU 임계값, 재현율 임계값, 객체 범주에 걸쳐 유효한 정밀도 측정값을 평균한다. 일반적으로 AP 또는 평균 정밀도의 평균(Mean Average Precision, mAP)으로 표현되는 이 지표는 분류 정확성, 위치 추정 품질(Localization Quality), 신뢰도 순위화(Confidence Ranking)를 표준화된 집계 측정값(Standardized Aggregate Measurement)으로 결합한다. 높은 값은 COCO 평가 프로토콜에 따른 전반적인 객체 검출 성능이 우수함을 나타낸다.

AP50은 IoU 임계값 0.50을 사용하여 계산된 평균 정밀도를 나타내며, AP75는 보다 엄격한 임계값인 0.75를 적용한다. 이러한 측정값을 비교하면 위치 추정 품질에 관한 유용한 정보를 얻을 수 있다. AP50과 AP75 사이에 상당한 차이가 존재한다면 객체 검출기가 올바른 객체를 빈번하게 식별하지만, 참조 주석과 밀접하게 정렬되지 않는 경계 상자를 생성하고 있음을 나타낼 수 있다.

COCO 평가는 공간적 크기(Spatial Size)에 따라 객체 검출 성능을 구분하기도 한다. 표준 면적 범위(Standard Area Range)는 32×32 및 96×96 픽셀 면적과 관련된 임계값을 사용하여 객체를 소형(Small), 중형(Medium), 대형(Large)으로 분류한다. 이러한 측정값은 크기 의존적 객체 검출 능력(Scale-Dependent Detection Capability)에 대한 통찰력을 제공한다. 다만 엔지니어는 이러한 평가가 단순히 이미지의 크기에 따라 객체를 분류하는 것이 아니라 주석 및 검출 결과의 면적값(Area Value)을 사용한다는 점을 인식해야 한다.

소형 객체 검출(Small-Object Detection)은 제한된 공간 해상도(Spatial Resolution)로 인해 사용 가능한 시각적 정보(Visual Information)의 양이 감소하므로 특히 어려운 작업이다. 특성 추출(Feature Extraction), 이미지 크기 조정(Image Resizing), 수용 영역 특성(Receptive Field Characteristic), 예측 해상도(Prediction Resolution)는 성능에 상당한 영향을 미칠 수 있다. 소형, 중형, 대형 객체의 평균 정밀도를 비교하면 엔지니어가 크기 의존적 성능 약점(Scale-Dependent Weakness)을 식별하고 다중 스케일 객체 표현(Multiscale Object Representation)을 목표로 하는 아키텍처 개선 효과를 평가할 수 있다.

평균 재현율(Average Recall, AR)은 지정된 평가 조건에서 객체 검출기가 적격 참조 객체를 얼마나 성공적으로 검출할 수 있는지 측정함으로써 상호 보완적인 관점을 제공한다. COCO 평가는 여러 중첩 임계값과 검출 개수 제한(Detection Limit)에 걸쳐 재현율 측정값을 보고한다. 이러한 지표는 불충분한 객체 검출 범위(Object Coverage)와 신뢰도 순위화, 거짓 양성 예측(False Positive Prediction), 정밀한 위치 추정 요구사항과 관련된 성능상의 약점을 구분하는 데 도움이 된다.

최대 검출 매개변수(Maximum Detection Parameter)는 평가 과정에서 고려되는 예측값의 개수를 제어한다. 표준 COCO 경계 상자 및 분할 평가 요약은 일반적으로 최대 검출 개수 1개, 10개, 100개에 대한 재현율을 보고한다. 이러한 제한은 객체가 밀집된 장면(Densely Populated Scene)에서의 성능에 영향을 미치므로, 상당히 다른 수의 후보 예측값(Candidate Prediction)을 생성하는 객체 검출기들을 비교할 때 일관된 구성(Consistent Configuration)이 중요하다.

COCOeval 클래스는 evaluate, accumulate, summarize라는 세 가지 주요 메서드를 통해 평가 워크플로(Evaluation Workflow)를 구현한다. evaluate 메서드는 구성된 조건에서 이미지 수준 및 범주 수준 매칭(Image-Level and Category-Level Matching)을 수행한다. accumulate 메서드는 중간 평가 레코드(Intermediate Evaluation Record)를 집계된 정밀도 및 재현율 구조로 결합하며, summarize 메서드는 보고와 비교를 위한 표준화된 성능 지표(Standardized Performance Indicator)를 추출한다.

내부 평가 매개변수(Internal Evaluation Parameter)는 객체 검출 성능이 측정되는 조건을 정의한다. 이러한 매개변수에는 이미지 식별자, 범주 식별자, 중첩 임계값, 재현율 임계값, 객체 면적 범위, 최대 검출 개수, 평가 유형(Evaluation Type)이 포함된다. 이러한 설정을 변경하면 전문화된 분석(Specialized Analysis)을 수행할 수 있지만, 비표준 구성(Nonstandard Configuration)은 명시적으로 문서화하고 공식 COCO 벤치마크 결과(Official COCO Benchmark Result)와 구분해야 한다.

누적된 COCO 정밀도 구조(Accumulated COCO Precision Structure)는 중첩 임계값, 재현율 임계값, 객체 범주, 면적 범위, 최대 검출 설정에 대응하는 여러 차원을 포함한다. 이러한 다차원 표현(Multidimensional Representation)은 표준 요약 지표(Standard Summary Indicator)를 넘어서는 상세한 분석을 지원한다. 엔지니어는 범주별 성능(Category-Specific Performance), 임계값 의존적 측정값(Threshold-Dependent Measurement), 크기 의존적 동작(Scale-Dependent Behavior)을 추출하여 집계된 객체 검출 결과의 근본적인 원인을 조사할 수 있다.

범주별 평가(Per-Category Evaluation)는 객체 클래스가 불균등한 대표성(Unequal Representation)이나 서로 다른 운영상 중요성(Operational Significance)을 나타내는 경우 특히 중요하다. 집계 평균 정밀도(Aggregate Average Precision)는 희귀 범주(Rare Category) 또는 안전 필수 범주(Safety-Critical Category)의 낮은 성능을 감출 수 있다. 클래스별 정밀도 및 재현율 측정값을 추출하면 엔지니어가 체계적인 성능 약점(Systematic Weakness)을 식별하고 추가 학습 데이터의 우선순위를 설정하며 개별 객체 범주의 요구사항을 반영하는 수용 기준(Acceptance Criterion)을 확립할 수 있다.

군중 주석(Crowd Annotation)은 개별 인스턴스로 신뢰성 있게 주석을 지정하기 어려운 객체 집단을 포함하는 영역에 대해 전문화된 평가 동작(Specialized Evaluation Behavior)을 도입한다. COCO API는 군중 관련 속성(Crowd-Related Attribute)과 매칭 규약(Matching Convention)을 사용하여 특정 모호한 검출 결과(Ambiguous Detection)가 일반적인 거짓 양성(False Positive)으로 처리되는 것을 방지한다. 객체가 밀집되어 있거나 심하게 중첩된 객체 영역을 포함하는 데이터셋을 평가할 때는 군중 주석을 올바르게 처리하는 것이 필요하다.

인스턴스 분할 평가(Instance Segmentation Evaluation)는 COCO 프레임워크를 직사각형 경계 상자(Rectangular Bounding Box)에서 객체별 공간 마스크(Object-Specific Spatial Mask)로 확장한다. 예측된 분할 영역(Predicted Segmentation Region)은 마스크 기반 중첩 계산(Mask-Based Overlap Calculation)을 사용하여 참조 마스크(Reference Mask)와 비교된다. 이러한 접근 방식은 객체 형태(Object Shape)와 공간적 범위(Spatial Extent)의 정확성을 측정하며, 정밀한 객체 경계(Object Boundary)가 필요한 애플리케이션에서 경계 상자 평가보다 상세한 위치 추정 평가를 제공한다.

COCO 마스크 유틸리티(COCO Mask Utility)는 다각형 변환(Polygon Conversion), 런 길이 부호화(Run-Length Encoding, RLE), 마스크 디코딩(Mask Decoding), 면적 계산(Area Calculation), 공간적 중첩 계산을 지원한다. 런 길이 부호화는 이진 분할 마스크(Binary Segmentation Mask)의 압축된 표현(Compact Representation)을 제공하고 효율적인 마스크 처리를 가능하게 한다. 엔지니어는 분할 평가를 실행하기 전에 예측 마스크가 호환 가능한 차원(Dimension), 좌표계(Coordinate System), 인코딩 규약(Encoding Convention), 데이터 표현(Data Representation)을 사용하는지 확인해야 한다.

인간 키포인트 평가(Human Keypoint Evaluation)는 일반적인 경계 상자 IoU 대신 객체 키포인트 유사도(Object Keypoint Similarity, OKS)를 주요 매칭 측정값으로 사용한다. 객체 키포인트 유사도는 예측 키포인트와 참조 키포인트 사이의 거리, 객체 크기(Object Scale), 키포인트별 허용 오차 매개변수(Keypoint-Specific Tolerance Parameter), 주석 가시성 정보(Annotation Visibility Information)를 반영한다. 이러한 수식화(Formulation)는 다양한 객체 크기와 주석 조건에 걸쳐 인간 자세 추정(Human Pose Estimation)의 표준화된 평가를 지원한다.

Detectron2, MMDetection, Torchvision과 같은 객체 검출 프레임워크(Detection Framework)는 COCO 호환 절차(COCO-Compatible Procedure)와 통합되는 평가 유틸리티(Evaluation Utility)를 제공한다. 이러한 프레임워크는 모델 출력을 표준화된 객체 검출 레코드로 변환하는 과정을 단순화하고 평가 워크플로의 일부를 자동화한다. 그러나 엔지니어는 서로 다른 구현의 결과를 비교하기 전에 프레임워크별 기본 설정(Framework-Specific Default), 범주 매핑(Category Mapping), 예측값 필터링 절차(Prediction Filtering Procedure), 평가기 구성(Evaluator Configuration)을 검증해야 한다.

TorchMetrics는 호환 가능한 평가 백엔드(Evaluation Backend)를 통해 COCO 기반 평균 정밀도 및 평균 재현율 계산을 지원하는 객체 검출 평가 인터페이스(Detection Evaluation Interface)도 제공한다. PyTorch 학습 및 분산 실행 워크플로(Distributed Execution Workflow)와의 통합을 통해 모델 개발 과정에서 객체 검출 성능을 모니터링할 수 있다. 이러한 결과를 직접적인 COCO API 평가 결과와 비교할 때는 일관된 백엔드 선택(Backend Selection)과 매개변수 구성(Parameter Configuration)이 여전히 필요하다.

전문화된 객체 검출 분석 도구(Specialized Detection Analysis Tool)는 객체 검출 오류의 원인을 조사함으로써 표준화된 COCO 성능 지표를 보완한다. 예를 들어 TIDE는 성능 저하(Performance Degradation)를 분류 오류(Classification Error), 위치 추정 오류(Localization Error), 중복 검출(Duplicate Detection), 배경 오류(Background Error), 미검출(Missed Object)과 관련된 범주로 분해한다. 이러한 진단 분석(Diagnostic Analysis)은 집계 평균 정밀도만으로는 신뢰성 있게 추론하기 어려운 구체적이고 실행 가능한 개선 기회(Actionable Improvement Opportunity)를 엔지니어가 식별할 수 있도록 한다.

비최대 억제(Non-Maximum Suppression, NMS)와 신뢰도 필터링(Confidence Filtering)은 객체 검출 평가 결과에 상당한 영향을 미칠 수 있다. 과도한 억제(Excessive Suppression)는 중첩된 객체에 대한 유효한 예측값을 제거할 수 있으며, 불충분한 억제(Insufficient Suppression)는 중복 검출을 생성할 수 있다. 지나치게 강한 신뢰도 필터링은 잠재적으로 올바른 예측값을 제거함으로써 달성 가능한 재현율(Achievable Recall)을 감소시킬 수 있다. 따라서 이러한 후처리 매개변수(Postprocessing Parameter)는 적절한 검증 데이터셋(Validation Dataset)을 사용하여 통제하고 문서화하며 최적화해야 한다.

신뢰할 수 있는 객체 검출 평가(Reliable Detection Evaluation)는 일관된 이미지 전처리(Image Preprocessing)와 좌표 복원(Coordinate Reconstruction)을 요구한다. 추론 과정에서 적용된 크기 조정(Resizing), 패딩(Padding), 자르기(Cropping), 기하학적 변환(Geometric Transformation)은 예측값을 원래 주석 좌표계(Original Annotation Coordinate System)로 매핑할 때 올바르게 역변환되어야 한다. 객체 위치를 정확하게 복원하지 못하면 기반 모델의 실제 객체 검출 능력과 무관하게 측정된 위치 추정 성능(Localization Performance)이 감소할 수 있다.

분산 객체 검출 평가(Distributed Detection Evaluation)는 여러 처리 장치에 걸쳐 생성된 예측 레코드를 신중하게 집계해야 한다. 개별 데이터셋 분할(Dataset Partition)에서 평균 정밀도를 독립적으로 계산하고 결과 점수를 평균하는 방식은 일반적으로 전역적으로 순위화된 객체 검출 성능(Globally Ranked Detection Performance)을 재현하지 못한다. 예측값은 완전한 평가 표현(Complete Evaluation Representation)으로 수집되어야 하며, 반복된 이미지(Repeated Image), 중복 예측값(Duplicated Prediction), 누락된 관측값(Missing Observation)이 벤치마크 결과를 왜곡하지 않도록 해야 한다.

대규모 객체 검출 평가(Large-Scale Detection Evaluation)는 계산 및 메모리 관리 요구사항(Computational and Memory Management Requirement)도 도입한다. 다수의 이미지, 범주, 예측 객체, 중첩 임계값, 분할 마스크를 처리하면 상당한 양의 중간 데이터(Intermediate Data)가 생성될 수 있다. 효율적인 직렬화(Efficient Serialization), 최적화된 중첩 계산(Optimized Overlap Calculation), 통제된 예측 개수(Controlled Prediction Count), 호환 가능한 가속 평가 백엔드(Accelerated Evaluation Backend)는 측정 일관성(Measurement Consistency)을 불필요하게 저하시키지 않으면서 실행 효율성(Execution Efficiency)을 향상시킬 수 있다.

산업용 컴퓨터 비전 애플리케이션(Industrial Computer Vision Application)은 표준 COCO 지표를 넘어서는 평가 기준(Evaluation Criterion)을 요구하는 경우가 많다. 결함 검사(Defect Inspection), 자율 로보틱스(Autonomous Robotics), 물류창고 인지(Warehouse Perception), 안전 모니터링(Safety Monitoring)은 특정 객체 범주, 최소 위치 추정 허용 오차(Minimum Localization Tolerance), 거짓 음성률(False Negative Rate), 운영상 검출 임계값(Operational Detection Threshold)을 우선시할 수 있다. COCO 기반 평가는 표준화된 기준선(Standardized Baseline)을 확립할 수 있으며, 상호 보완적인 도메인별 측정값(Domain-Specific Measurement)은 실질적인 배포 요구사항(Deployment Requirement)을 반영할 수 있다.

재현 가능한 COCO 평가(Reproducible COCO Evaluation)는 데이터셋 버전, 주석 개정 버전(Annotation Revision), 범주 매핑, 좌표 규약, 전처리 변환(Preprocessing Transformation), 신뢰도 임계값(Confidence Threshold), 억제 설정(Suppression Setting), 평가 매개변수, 소프트웨어 버전에 대한 문서화를 요구한다. 가능한 경우 예측 레코드와 상세한 평가 출력(Detailed Evaluation Output)을 보존해야 하며, 이를 통해 독립적인 검증(Independent Verification), 회귀 테스트(Regression Testing), 연속적으로 개발되는 객체 검출 모델 버전의 체계적인 비교를 수행할 수 있다.

궁극적으로 COCO API와 관련 객체 검출 평가 도구(Detection Evaluation Tool)는 표준화된 공간적 예측 평가(Standardized Spatial Prediction Assessment)를 위한 포괄적인 계산 기반(Comprehensive Computational Foundation)을 제공한다. 주석 구조, 매칭 절차, 다중 임계값 측정(Multi-Threshold Measurement), 분할 유틸리티(Segmentation Utility), 진단 도구 통합(Diagnostic Integration)은 이론적인 객체 검출 평가 지표를 실용적인 엔지니어링 워크플로(Engineering Workflow)와 연결한다. 신뢰할 수 있는 적용은 일관된 평가 프로토콜, 정확한 데이터 변환(Accurate Data Conversion), 재현 가능한 구성(Reproducible Configuration), 도메인 특성을 고려한 성능 결과 해석(Domain-Aware Interpretation)에 의해 결정된다.

## 12.05 NLP Evaluation Toolkits [w/Code]

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

자연어 처리 평가 도구 모음(Natural Language Processing Evaluation Toolkit)은 언어 이해(Language Understanding), 언어 생성(Language Generation), 정보 검색(Information Retrieval), 시퀀스 예측(Sequence Prediction) 시스템의 성능을 측정하기 위한 표준화된 계산 자원(Computational Resource)을 제공한다. 이러한 도구 모음은 검증된 평가 지표, 텍스트 전처리 절차(Text Preprocessing Procedure), 참조 비교 메커니즘(Reference Comparison Mechanism), 보고 인터페이스(Reporting Interface)를 구현하여 연구자와 엔지니어가 일관되고 재현 가능한 평가를 수행할 수 있도록 한다.

자연어 처리 시스템의 평가는 전통적인 분류(Classification) 및 회귀(Regression) 작업을 넘어서는 다양한 과제를 도입한다. 언어는 의미적 모호성(Semantic Ambiguity), 문맥적 의존성(Contextual Dependency), 문법적 변이(Grammatical Variation), 동등한 정보를 표현하는 여러 허용 가능한 표현 방식을 포함한다. 따라서 자연어 처리 평가 도구 모음은 어휘적 유사도(Lexical Similarity), 의미적 일관성(Semantic Consistency), 구조적 정확성(Structural Correctness), 작업별 성능(Task-Specific Performance)을 포착하는 다양한 측정 전략을 지원해야 한다.

자연어 처리 평가 생태계(NLP Evaluation Ecosystem)는 범용 라이브러리(General-Purpose Library), 전문화된 평가 지표 구현(Specialized Metric Implementation), 벤치마크별 평가 스크립트(Benchmark-Specific Evaluation Script), 통합 평가 프레임워크(Integrated Assessment Framework)를 포함한다. 대표적인 도구에는 NLTK, SacreBLEU, rouge-score, seqeval, BERTScore, COMET, BLEURT, JiWER가 포함된다. 각 도구 모음은 특정 평가 요구사항을 충족하므로 대상 작업, 언어적 특성(Linguistic Characteristic), 성능 결과의 의도된 해석에 따라 선택해야 한다.

표준화된 자연어 처리 평가 워크플로(Standardized NLP Evaluation Workflow)는 모델 예측값과 이에 대응하는 참조 관측값(Reference Observation)을 수집하는 과정에서 시작된다. 예측값은 클래스 레이블(Class Label), 토큰 시퀀스(Token Sequence), 생성된 문서(Generated Document), 순위화된 문단(Ranked Passage), 구조화된 언어 주석(Structured Linguistic Annotation)으로 구성될 수 있다. 평가 도구 모음은 통제된 전처리, 평가 지표 계산, 집계(Aggregation), 결과 보고 절차를 통해 이러한 표현을 측정 가능한 결과(Measurable Outcome)로 변환한다.

텍스트 전처리(Text Preprocessing)는 자연어 처리 평가의 기본적인 구성 요소이다. 토큰화(Tokenization), 대소문자 정규화(Case Normalization), 문장부호 처리(Punctuation Handling), 공백 정규화(Whitespace Normalization), 유니코드 정규화(Unicode Normalization)는 평가 결과에 상당한 영향을 미칠 수 있다. 엔지니어는 특정 평가 지표에서 요구하는 전처리와 평가 파이프라인에서 도입하는 선택적 변환(Optional Transformation)을 구분하여 의미 있는 언어적 차이(Linguistic Difference)가 의도치 않게 제거되지 않도록 해야 한다.

자연어 도구 모음(Natural Language Toolkit, NLTK)은 언어 분석(Linguistic Analysis)과 전통적인 자연어 처리 평가를 위한 광범위한 자원을 제공한다. 주요 기능에는 토큰화, 어간 추출(Stemming), 어휘 분석(Lexical Analysis), 분류 평가(Classification Assessment), 여러 텍스트 생성 평가 지표(Text Generation Metric)의 구현이 포함된다. NLTK는 교육용 애플리케이션(Educational Application), 실험적 언어 처리(Experimental Linguistic Processing), 사용자 정의 평가 절차(Customized Evaluation Procedure) 개발에 특히 유용하다.

NLTK는 BLEU, METEOR, 편집 거리(Edit Distance) 및 기타 시퀀스 비교 측정값(Sequence Comparison Measurement)의 구현을 포함한다. 이러한 함수는 엔지니어가 검증된 수학적 정의(Mathematical Definition)를 사용하여 생성된 시퀀스와 참조 텍스트 사이의 관계를 조사할 수 있도록 한다. 그러나 실험 결과를 비교하기 전에 문장 수준 계산(Sentence-Level Computation)과 코퍼스 수준 계산(Corpus-Level Computation)의 차이, 토큰화 규약(Tokenization Convention), 선택적 매개변수(Optional Parameter)를 이해해야 한다.

BLEU 평가(BLEU Evaluation)는 기계 번역(Machine Translation) 및 기타 참조 기반 생성 작업(Reference-Based Generation Task)과 밀접하게 관련되어 널리 사용된다. 서로 다른 시퀀스 길이에 걸쳐 수정된 N-그램 정밀도(Modified N-Gram Precision)를 계산하고, 지나치게 짧은 출력을 방지하기 위해 길이 부족 페널티(Brevity Penalty)를 적용한다. BLEU는 어휘적 대응 관계(Lexical Correspondence)를 효율적으로 측정하지만 의미적 정확성(Semantic Correctness), 사실적 정확성(Factual Accuracy), 문법적 수용 가능성(Grammatical Acceptability)을 직접적으로 확립하지는 못한다.

SacreBLEU는 중요한 점수 산정 및 전처리 규약(Scoring and Preprocessing Convention)을 표준화함으로써 기계 번역 평가의 재현성(Reproducibility)을 향상시키기 위해 개발되었다. 독립적으로 토큰화된 참조 데이터셋에서 발생하는 불일치를 줄이며, BLEU, chrF, 번역 편집률(Translation Edit Rate, TER)의 구성 가능한 구현을 제공한다. 구조화된 평가 지표 서명(Structured Metric Signature)은 평가 조건에 대한 투명한 보고(Transparent Reporting)를 용이하게 한다.

SacreBLEU의 중요한 장점은 관련 계산 설정(Computational Setting)을 설명하는 평가 서명(Evaluation Signature)을 생성할 수 있다는 것이다. 이러한 서명에는 참조 텍스트의 개수(Number of References), 토큰화 방법(Tokenization Method), 대소문자 구분(Case Sensitivity), 평활화 절차(Smoothing Procedure), 소프트웨어 버전이 포함될 수 있다. 이러한 정보를 기록하면 연구자가 보고된 결과를 재현하고, 외견상 비교 가능한 점수들이 동등한 조건(Equivalent Condition)에서 생성되었는지 확인할 수 있다.

문자 기반 평가(Character-Based Evaluation)는 전통적인 단어 기반 매칭(Word-Based Matching)에 대한 대안적인 접근 방식을 제공한다. chrF 평가 지표는 문자 N-그램 정밀도(Character N-Gram Precision)와 재현율(Recall)을 계산하고 이를 F 점수 수식(F-Score Formulation)을 통해 결합한다. 이러한 접근 방식은 굴절 변이(Inflectional Variation)와 복합어 형성(Compound Word Formation)이 엄격한 단어 수준 대응 관계 측정의 효과를 감소시킬 수 있는 형태론적으로 풍부한 언어(Morphologically Rich Language)에서 특히 유용하다.

번역 편집률(Translation Edit Rate, TER)은 생성된 번역문을 참조 번역문으로 변환하는 데 필요한 편집 작업의 양을 평가한다. 계산 과정에는 삽입(Insertion), 삭제(Deletion), 치환(Substitution), 단어 또는 구문 이동(Word or Phrase Shift) 연산이 포함된다. 이러한 평가 지표는 번역 수정 노력(Translation Correction Effort)과 관련된 관점을 제공하지만, 수치 결과를 실제 인간 후편집 시간(Human Post-Editing Time)에 대한 직접적인 측정값으로 해석해서는 안 된다.

rouge-score 패키지는 텍스트 요약(Text Summarization) 및 관련 생성 작업을 평가하기 위한 재사용 가능한 ROUGE 평가 지표 구현을 제공한다. ROUGE-N은 N-그램 중첩(N-Gram Overlap)을 조사하며, ROUGE-L은 최장 공통 부분 수열(Longest Common Subsequence, LCS)을 기반으로 관계를 측정한다. 이러한 측정값은 생성된 요약문과 참조 문서 사이의 콘텐츠 포괄 범위(Content Coverage), 어휘적 대응 관계(Lexical Correspondence), 시퀀스 보존(Sequence Preservation)에 대한 상호 보완적인 관점을 제공한다.

ROUGE 평가는 토큰화, 어간 추출, 문장 경계(Sentence Boundary), 집계 절차(Aggregation Procedure)에 대한 신중한 구성을 요구한다. 서로 다른 구현은 평가 지표 이름이 동일하게 보이는 경우에도 서로 다른 결과를 생성할 수 있다. 특히 ROUGE-L과 요약 수준 ROUGE-Lsum(Summary-Level ROUGE-Lsum)은 서로 다른 시퀀스 비교 절차(Sequence Comparison Procedure)를 사용하므로 재현 가능한 요약 벤치마크(Reproducible Summarization Benchmark)를 위해 명시적인 평가 지표 식별(Metric Identification)이 중요하다.

METEOR는 추가적인 언어적 관계(Linguistic Relationship)를 통해 정확한 어휘 매칭(Exact Lexical Matching)을 확장하는 정렬 중심 평가 접근 방식(Alignment-Oriented Evaluation Approach)을 제공한다. 구현 방식에 따라 정밀도, 재현율, 단편화 페널티(Fragmentation Penalty)와 함께 어간 추출 및 동의어 매칭(Synonym Matching)을 통합할 수 있다. 이러한 메커니즘은 전통적인 N-그램 정밀도 측정에서 불일치(Mismatch)로 분류될 수 있는 특정 언어적 변이(Linguistic Variation)를 인식할 수 있다.

편집 거리 도구 모음(Edit Distance Toolkit)은 하나의 시퀀스를 다른 시퀀스로 변환하는 데 필요한 연산을 계산함으로써 시퀀스 사이의 차이를 정량화한다. 레벤슈타인 거리(Levenshtein Distance)는 일반적으로 삽입, 삭제, 치환 연산을 고려한다. 이러한 측정값은 명시적인 시퀀스 복원 오류(Sequence Reconstruction Error)가 시스템 성능에 관한 의미 있는 정보를 제공하는 철자 교정(Spelling Correction), 광학 문자 인식(Optical Character Recognition, OCR), 음성 전사(Speech Transcription) 및 기타 애플리케이션을 지원한다.

JiWER는 자동 음성 인식(Automatic Speech Recognition, ASR) 및 전사 시스템(Transcription System)을 위한 전문화된 평가 기능을 제공한다. 구성 가능한 텍스트 변환 파이프라인(Configurable Text Transformation Pipeline)을 통해 단어 오류율(Word Error Rate, WER), 문자 오류율(Character Error Rate, CER), 관련 오류 측정값(Error Measurement)을 지원한다. 이러한 기능은 엔지니어가 정규화 절차(Normalization Procedure), 토큰 경계(Token Boundary), 참조 데이터 형식(Reference Formatting)에 대한 명시적인 제어를 유지하면서 전사 오류(Transcription Error)를 분석할 수 있도록 한다.

단어 오류율(Word Error Rate, WER)은 단어 치환, 삭제, 삽입 횟수의 합을 참조 전사 텍스트(Reference Transcription)의 단어 수로 나누어 계산한다. 문자 오류율(Character Error Rate, CER)은 문자 수준(Character Level)에서 이에 대응하는 계산을 적용한다. 삽입 오류(Insertion Error)가 충분히 빈번하게 발생하면 두 측정값 모두 100%를 초과할 수 있으며, 이러한 결과의 해석은 일관된 텍스트 분할(Text Segmentation)과 정규화(Normalization)에 의존한다.

시퀀스 레이블링 평가(Sequence Labeling Evaluation)는 개별 토큰 예측값이 더 큰 언어적 구조(Linguistic Structure)를 구성하는 경우가 많으므로 전문화된 도구를 요구한다. 예를 들어 개체명 인식(Named Entity Recognition, NER)은 개체 범주(Entity Category)와 완전한 개체 경계(Entity Boundary)를 모두 식별해야 한다. 따라서 토큰 수준 분류 정확도(Token-Level Classification Accuracy)만으로는 시스템이 자연어 시퀀스 내에서 의미 있는 개체를 올바르게 인식하는지 충분히 평가하지 못할 수 있다.

seqeval 라이브러리는 개체명 인식 및 관련 시퀀스 레이블링 작업을 위한 개체 수준 평가(Entity-Level Evaluation)를 지원한다. 예측된 개체 범위(Predicted Entity Span)를 참조 개체 범위(Reference Entity Span)와 비교하여 정밀도, 재현율, F1 점수(F1 Score)를 계산한다. IOB2, IOBES, BILOU와 같은 태깅 체계(Tagging Scheme)에 대한 지원은 적절하게 구성된 경우 서로 다른 시퀀스 주석 규약(Sequence Annotation Convention) 전반에서 표준화된 평가를 가능하게 한다.

올바른 시퀀스 레이블링 평가는 원본 토큰(Original Token), 하위 단어 토큰(Subword Token), 참조 레이블(Reference Label), 예측 레이블(Predicted Label) 사이의 신중한 정렬(Alignment)을 요구한다. 트랜스포머 기반 토크나이저(Transformer-Based Tokenizer)는 개별 단어를 여러 하위 단어 단위로 분할하는 경우가 많다. 엔지니어는 개체 수준 평가 함수를 호출하기 전에 호환 가능한 레이블 시퀀스를 복원하고 패딩(Padding) 또는 무시 대상 위치(Ignored Position)를 제외하여 표현 불일치(Representation Mismatch)로 인해 발생하는 인위적인 오류(Artificial Error)를 방지해야 한다.

임베딩 기반 평가 도구 모음(Embedding-Based Evaluation Toolkit)은 생성된 시퀀스와 참조 시퀀스 사이의 의미적 관계(Semantic Relationship)를 조사함으로써 전통적인 어휘 기반 측정값을 확장한다. 이러한 방법은 정확한 단어 대응 관계를 요구하는 대신 학습된 표현(Learned Representation)을 사용하여 문맥적 유사도(Contextual Similarity)를 추정한다. 평가 효과는 기반 표현 모델(Representation Model)의 품질, 언어 포괄 범위(Language Coverage), 도메인 적합성(Domain Suitability), 구성(Configuration)에 따라 달라진다.

BERTScore는 사전 학습된 언어 모델(Pretrained Language Model)에서 생성된 토큰 임베딩(Token Embedding)을 사용하여 문맥적 유사도 측정값(Contextual Similarity Measurement)을 제공한다. 임베딩 유사도(Embedding Similarity)를 통해 예측 토큰과 참조 토큰을 비교하고 정밀도, 재현율, F1 점수를 생성한다. 이러한 접근 방식은 전통적인 어휘적 중첩 평가 지표(Lexical Overlap Metric)로 포착하기 어려운 특정 바꾸어 표현하기 관계(Paraphrasing Relationship)와 의미적 대응 관계(Semantic Correspondence)를 인식할 수 있다.

BERTScore 구성은 표현 모델, 선택된 계층(Selected Layer), 역문서 빈도 가중치(Inverse Document Frequency Weighting, IDF), 기준선 재조정 절차(Baseline Rescaling Procedure)에 따라 달라질 수 있다. 이러한 선택은 평가 결과의 수치적 분포(Numerical Distribution)와 해석에 영향을 미친다. 따라서 서로 다른 모델 구성을 사용하여 생성된 BERTScore 측정값을 생성 품질(Generation Quality)에 대한 직접적으로 비교 가능한 지표로 자동 해석해서는 안 된다.

BLEURT는 사전 학습된 언어 표현(Pretrained Language Representation)과 지도 학습(Supervised Learning)을 사용하여 텍스트 생성 품질(Text Generation Quality)을 추정하는 학습 기반 평가 접근 방식(Learned Evaluation Approach)을 나타낸다. 전통적인 어휘 기반 측정값이 간과할 수 있는 관계를 포착하도록 설계되었다. 그러나 평가 신뢰성(Reliability)은 선택된 체크포인트(Checkpoint), 학습 데이터 분포(Training Distribution), 지원 언어(Supported Language), 평가 사례와 해당 평가 지표가 개발된 조건 사이의 유사성에 따라 달라진다.

COMET은 주로 기계 번역 품질 평가(Machine Translation Quality Assessment)와 관련된 신경망 기반 평가 모델(Neural Evaluation Model)을 제공한다. 참조 기반 COMET 모델(Reference-Based COMET Model)은 원문 문장(Source Sentence), 생성된 번역문(Generated Translation), 참조 번역문(Reference Translation)을 통합할 수 있으며, 참조 비의존적 변형(Reference-Free Variant)은 참조 텍스트 없이 번역 품질을 추정한다. 이러한 기능은 생성된 시퀀스와 참조 시퀀스 사이의 어휘적 중첩에만 의존하는 방법보다 문맥에 더욱 민감한 평가(Context-Sensitive Evaluation)를 가능하게 한다.

학습 기반 평가 지표(Learned Evaluation Metric)는 추가적인 계산 및 방법론적 요구사항(Computational and Methodological Requirement)을 도입한다. 이러한 지표를 실행하려면 가속기 자원(Accelerator Resource), 사전 학습 모델 다운로드(Pretrained Model Download), 의존성 관리(Dependency Management), 통제된 추론 구성(Controlled Inference Configuration)이 필요할 수 있다. 또한 평가 예측값은 학습 데이터셋과 표현 모델로부터 상속된 편향(Inherited Bias)을 반영할 수 있으므로 익숙하지 않은 도메인이나 중대한 결과를 초래할 수 있는 애플리케이션(High-Consequence Application)에 적용할 때 독립적인 검증(Independent Validation)이 필요하다.

질의응답 평가(Question Answering Evaluation)는 정확 일치(Exact Match, EM)와 토큰 수준 F1 점수(Token-Level F1 Score)의 벤치마크별 구현에 의존하는 경우가 많다. SQuAD와 같은 데이터셋과 관련된 평가 스크립트(Evaluation Script)는 표준화된 정답 정규화(Answer Normalization) 및 참조 비교 절차(Reference Comparison Procedure)를 정의한다. 이러한 스크립트는 여러 개의 허용 가능한 정답을 처리하며, 유효한 정답이 존재하지 않는 질문에 대한 전문화된 처리 방식도 포함할 수 있다.

정보 검색 평가(Information Retrieval Evaluation)는 pytrec_eval 및 ir_measures와 같은 전문화된 도구 모음을 사용하여 순위 중심 성능 지표(Ranking-Oriented Performance Indicator)를 계산한다. 일반적인 측정값에는 평균 정밀도의 평균(Mean Average Precision, MAP), 평균 역순위(Mean Reciprocal Rank, MRR), 정규화 할인 누적 이득(Normalized Discounted Cumulative Gain, NDCG), 지정된 순위에서의 정밀도(Precision at K), 지정된 순위에서의 재현율(Recall at K)이 포함된다. 이러한 평가 지표는 검색 시스템이 관련 문서나 문단의 우선순위를 얼마나 효과적으로 설정하는지 평가한다.

검색 평가(Retrieval Evaluation)는 질의 식별자(Query Identifier), 문서 식별자(Document Identifier), 관련성 판단(Relevance Judgment), 순위 점수(Ranking Score)에 대한 일관된 관리를 요구한다. 표준화된 관련성 판단 파일(Standardized Relevance Judgment File)은 질의와 문서 사이의 예상 관계를 확립한다. 엔지니어는 검색 성능을 해석할 때 불완전한 관련성 주석(Incomplete Relevance Annotation), 동일한 순위 점수(Tied Ranking Score), 평가 깊이(Evaluation Depth), 관련성 판단이 이루어지지 않은 문서(Unjudged Document)의 처리 방식도 고려해야 한다.

Hugging Face Evaluate와 같은 통합 평가 라이브러리(Integrated Evaluation Library)는 다양한 전문화된 자연어 처리 평가 지표 구현에 대한 통합된 접근(Unified Access)을 제공한다. 모듈형 인터페이스(Modular Interface)는 평가 지표 로딩(Metric Loading), 예측값 수집(Prediction Collection), 결과 생성(Result Generation)을 단순화한다. 그러나 통합된 프로그래밍 인터페이스가 기반 평가 모듈 사이의 수학적 정의, 전처리 요구사항, 외부 의존성(External Dependency), 계산 동작(Computational Behavior)의 차이를 제거하는 것은 아니다.

포괄적인 자연어 처리 평가(Comprehensive NLP Evaluation)는 단일한 범용 성능 지표(Universal Performance Indicator)를 선택하기보다 여러 상호 보완적인 평가 지표를 결합해야 하는 경우가 많다. 예를 들어 텍스트 요약 시스템(Summarization System)은 ROUGE, BERTScore, 사실적 일관성 측정값(Factual Consistency Measurement), 인간 판단(Human Judgment)을 통해 평가할 수 있다. 이러한 조합은 개별 평가 방법의 한계에 대한 의존성을 줄이는 동시에 성능에 대한 다차원적 이해(Multidimensional Understanding)를 제공한다.

다국어 평가(Multilingual Evaluation)는 문자 체계(Writing System), 형태론적 구조(Morphological Structure), 단어 분할(Word Segmentation), 언어별 정규화(Language-Specific Normalization)와 관련된 추가적인 과제를 도입한다. 영어를 위해 설계된 평가 절차는 한국어, 중국어, 일본어, 아랍어 또는 기타 언어에 직접적으로 적용되지 않을 수 있다. 엔지니어는 평가 결과가 의미 있는 상태를 유지하도록 언어 호환 토크나이저(Language-Compatible Tokenizer), 언어 자원(Linguistic Resource), 표현 모델을 선택해야 한다.

코퍼스 수준 집계(Corpus-Level Aggregation)는 선택된 평가 지표의 수학적 정의를 보존해야 한다. 예를 들어 독립적으로 계산된 문장 수준 BLEU 점수(Sentence-Level BLEU Score)를 평균하는 방식은 일반적으로 코퍼스 수준 BLEU(Corpus-Level BLEU)를 재현하지 못한다. 마찬가지로 참조 시퀀스 길이(Reference Sequence Length)를 고려하지 않고 배치별 오류율을 평균하면 전체 전사 성능(Overall Transcription Performance)이 왜곡될 수 있다. 따라서 집계 절차는 평가 구현(Evaluation Implementation)의 필수적인 구성 요소이다.

자연어 처리 평가 결과를 해석할 때는 통계적 불확실성(Statistical Uncertainty)을 함께 고려해야 하며, 특히 경쟁 모델 사이의 성능 차이가 작은 경우 중요하다. 부트스트랩 재표본추출(Bootstrap Resampling), 대응 표본 유의성 검정(Paired Significance Testing), 신뢰구간 추정(Confidence Interval Estimation)은 측정 신뢰성(Measurement Reliability)에 관한 상호 보완적인 정보를 제공할 수 있다. 재표본추출 절차는 예측값, 참조 데이터, 문서, 평가 단위(Evaluation Unit) 사이의 관련 관계를 보존해야 한다.

자동화된 평가 도구 모음(Automated Evaluation Toolkit)은 자연어 품질(Natural Language Quality)의 모든 차원을 독립적으로 확립할 수 없다. 어휘적 및 의미적 유사도 측정값은 사실적 환각(Factual Hallucination), 근거 없는 주장(Unsupported Claim), 유해 콘텐츠(Harmful Content), 미묘한 추론 오류(Subtle Reasoning Error)를 식별하지 못할 수 있다. 이러한 차원이 중요한 운영 요구사항(Operational Requirement)에 해당하는 경우 인간 평가(Human Evaluation), 도메인별 정확성 검사(Domain-Specific Correctness Check), 검증된 평가 절차(Validated Assessment Procedure)가 여전히 필요하다.

재현 가능한 자연어 처리 평가(Reproducible NLP Evaluation)는 도구 모음 버전(Toolkit Version), 평가 지표 구성(Metric Configuration), 참조 데이터셋(Reference Dataset), 전처리 변환(Preprocessing Transformation), 토큰화 방법, 언어 설정(Language Setting), 모델 체크포인트(Model Checkpoint), 집계 절차에 대한 체계적인 문서화(Systematic Documentation)를 요구한다. 생성된 예측값과 중간 평가 레코드(Intermediate Evaluation Record)를 보존하면 독립적인 검증, 회귀 테스트(Regression Testing), 연속적인 모델 개발 주기(Model Development Cycle)에 걸친 의미 있는 비교를 수행할 수 있다.

궁극적으로 자연어 처리 평가 도구 모음(NLP Evaluation Toolkit)은 언어 평가 원칙(Linguistic Evaluation Principle)을 실용적인 엔지니어링 워크플로(Engineering Workflow)로 전환하는 데 필요한 계산 인프라(Computational Infrastructure)를 제공한다. 어휘적 측정(Lexical Measurement), 의미적 측정(Semantic Measurement), 구조적 측정(Structural Measurement), 순위 중심 측정(Ranking-Oriented Measurement)은 다양한 언어 처리 애플리케이션을 지원한다. 신뢰할 수 있는 평가는 적절한 도구 모음 선택(Toolkit Selection), 일관된 구현(Consistent Implementation), 검증된 평가 지표 구성(Validated Metric Configuration), 통계적 엄밀성(Statistical Rigor), 자동화된 언어 평가(Automated Language Assessment)의 한계에 대한 명확한 이해에 의해 결정된다.

## 12.06 LLM Evaluation Frameworks [w/Code]

![](images/image7.png){width="7.268055555555556in" height="7.268055555555556in"}

대규모 언어 모델 평가 프레임워크(Large Language Model Evaluation Framework)는 대규모 언어 모델(Large Language Model, LLM)의 능력(Capability), 한계(Limitation), 운영 신뢰성(Operational Reliability)을 평가하기 위한 구조화된 계산 환경(Structured Computational Environment)을 제공한다. 주로 사전에 정의된 수치적 평가 지표를 계산하는 전통적인 머신러닝 평가 도구와 달리, 이러한 프레임워크는 벤치마크 실행(Benchmark Execution), 프롬프트 구성(Prompt Construction), 응답 생성(Response Generation), 자동화된 점수 산정(Automated Scoring), 포괄적인 성능 분석(Comprehensive Performance Analysis)을 조정한다.

대규모 언어 모델의 평가는 개방형 생성(Open-Ended Generation), 문맥적 추론(Contextual Reasoning), 지시사항 준수(Instruction Following), 사실적 일관성(Factual Consistency), 행동 변동성(Behavioral Variability)과 관련된 다양한 과제를 도입한다. 여러 응답이 언어적 구조에서 상당한 차이를 보이면서도 동일한 작업 요구사항을 충족할 수 있다. 따라서 평가 프레임워크는 결정론적 정확성 측정(Deterministic Correctness Measurement)과 정성적 평가 절차(Qualitative Assessment Procedure)를 모두 수용해야 한다.

일반적인 대규모 언어 모델 평가 프레임워크는 벤치마크 관리(Benchmark Management), 모델 어댑터(Model Adapter), 프롬프트 템플릿(Prompt Template), 추론 실행 엔진(Inference Execution Engine), 응답 처리 구성 요소(Response Processing Component), 점수 산정 메커니즘(Scoring Mechanism), 보고 인터페이스(Reporting Interface)로 구성된다. 이러한 구성 요소들은 모델별 구현 세부사항을 표준화된 평가 절차로부터 분리하는 모듈형 평가 아키텍처(Modular Evaluation Architecture)를 확립하고 서로 다른 모델 사이의 체계적인 비교를 지원한다.

대표적인 평가 프레임워크에는 Language Model Evaluation Harness, HELM, OpenCompass, LightEval, lmms-eval, DeepEval, Ragas, promptfoo가 포함된다. 이러한 프레임워크는 표준화된 학술 벤치마킹(Academic Benchmarking)부터 애플리케이션별 평가(Application-Specific Assessment), 지속적인 운영 환경 테스트(Continuous Production Testing)에 이르기까지 서로 다른 평가 요구사항을 충족한다. 프레임워크의 선택은 의도된 평가 목표(Evaluation Objective), 계산 자원(Computational Resource), 배포 환경(Deployment Environment)을 반영해야 한다.

Language Model Evaluation Harness는 일반적으로 lm-evaluation-harness로 알려져 있으며, 다수의 검증된 벤치마크에 걸쳐 언어 모델을 평가하기 위한 재사용 가능한 프레임워크(Reusable Framework)를 제공한다. 원래 EleutherAI에서 개발되었으며, 구성 가능한 평가 작업(Configurable Evaluation Task), 다양한 모델 인터페이스(Model Interface), 표준화된 프롬프트 구성(Standardized Prompt Construction), 자동화된 결과 집계(Automated Result Aggregation)를 지원한다. 모듈형 아키텍처는 서로 다른 언어 모델 계열(Language Model Family) 간의 비교를 용이하게 한다.

Language Model Evaluation Harness 내부의 평가 작업(Evaluation Task)은 데이터셋 출처(Dataset Source), 입력 형식(Input Formatting), 예상 출력(Expected Output), 점수 산정 절차(Scoring Procedure), 집계 전략(Aggregation Strategy)을 정의한다. 구성 기반 작업 정의(Configuration-Driven Task Definition)는 연구자가 평가 로직을 반복적으로 구현하지 않고도 일관된 벤치마크 프로토콜(Benchmark Protocol)을 확립할 수 있도록 한다. 전문화된 도메인, 언어 또는 애플리케이션 요구사항을 충족하기 위해 사용자 정의 작업(Custom Task)을 도입할 수도 있다.

모델 어댑터(Model Adapter)는 평가 프레임워크와 기반 추론 시스템(Underlying Inference System) 사이에 표준화된 인터페이스(Standardized Interface)를 확립한다. 이러한 어댑터는 로컬에서 호스팅되는 모델(Locally Hosted Model), 트랜스포머 기반 구현(Transformer-Based Implementation), 최적화된 추론 엔진(Optimized Inference Engine), 원격 애플리케이션 프로그래밍 인터페이스(Remote Application Programming Interface, API)를 연결할 수 있다. 주요 목적은 추론 능력의 차이를 수용하면서 서로 다른 모델이 동등한 평가 워크플로에 참여할 수 있도록 하는 것이다.

가능도 기반 평가(Likelihood-Based Evaluation)는 토큰 수준 확률 정보(Token-Level Probability Information)를 제공하는 언어 모델을 위한 중요한 평가 방법이다. 평가 프레임워크는 주어진 입력 문맥(Input Context)에 대한 후보 정답(Candidate Answer)의 조건부 로그 가능도(Conditional Log-Likelihood)를 계산할 수 있다. 객관식 작업(Multiple-Choice Task)은 이러한 측정값을 사용하여 평가 대상 모델에서 가장 높은 확률을 부여받는 후보 응답을 결정하는 경우가 많다.

가능도 기반 점수 산정(Likelihood-Based Scoring)은 후보 정답의 길이와 토큰화 차이(Tokenization Difference)에 대한 신중한 고려를 요구한다. 더 긴 후보 시퀀스는 단순히 더 많은 토큰을 포함한다는 이유로 더 낮은 누적 로그 가능도(Cumulative Log-Likelihood)를 가질 수 있다. 따라서 평가 프레임워크는 길이 정규화 점수 산정 절차(Length-Normalized Scoring Procedure)를 지원할 수 있다. 다만 의미 있는 비교를 보존하기 위해 정규화 방식은 의도된 벤치마크 프로토콜을 따라야 한다.

생성 기반 평가(Generation-Based Evaluation)는 후보 가능도에만 의존하는 대신 자기회귀 디코딩(Autoregressive Decoding)을 통해 생성된 모델 응답을 평가한다. 모델은 작업별 프롬프트(Task-Specific Prompt)를 입력받고 텍스트 출력을 생성하며, 이후 생성된 출력에 대한 처리와 점수 산정이 수행된다. 이러한 접근 방식은 수학적 추론(Mathematical Reasoning), 코드 생성(Code Generation), 지시사항 준수, 질의응답(Question Answering), 개방형 언어 생성(Open-Ended Language Generation)에서 특히 중요하다.

생성 매개변수(Generation Parameter)는 평가 결과에 상당한 영향을 미칠 수 있다. 온도(Temperature), 상위 K개 샘플링(Top-K Sampling), 핵 샘플링(Nucleus Sampling), 최대 생성 길이(Maximum Generation Length), 종료 시퀀스(Stopping Sequence), 난수 시드(Random Seed)는 응답이 생성되는 방식을 결정한다. 평가 프레임워크는 이러한 설정을 명시적으로 기록해야 한다. 그렇지 않으면 성능 차이가 기반 모델의 실제 능력 차이가 아니라 디코딩 구성(Decoding Configuration)의 차이를 반영할 수 있기 때문이다.

프롬프트 구성(Prompt Construction)은 대규모 언어 모델 평가의 또 다른 기본적인 구성 요소이다. 시스템 지시사항(System Instruction), 작업 설명(Task Description), 문맥 정보(Contextual Information), 시범 예제(Demonstration Example), 응답 형식 요구사항(Response Formatting Requirement)은 모델 행동에 영향을 미친다. 표준화된 프롬프트 템플릿(Standardized Prompt Template)은 일관된 평가 조건을 확립하는 데 도움이 된다. 다만 서로 다른 모델 계열은 호환 가능한 대화 템플릿(Chat Template)이나 지시사항 형식 규약(Instruction Formatting Convention)을 요구할 수 있다.

제로샷 평가(Zero-Shot Evaluation)는 프롬프트 내부에 작업별 시범 예제를 제공하지 않은 상태에서 모델 성능을 측정한다. 퓨샷 평가(Few-Shot Evaluation)는 예상되는 작업 행동(Task Behavior)과 응답 형식(Response Format)을 설명하기 위해 제한된 수의 예제를 도입한다. 평가 프레임워크는 두 가지 접근 방식을 모두 지원하는 경우가 많으며, 이를 통해 연구자는 문맥 내 시범 예제(Contextual Demonstration)가 다양한 작업에서 모델 성능에 어떤 영향을 미치는지 조사할 수 있다.

퓨샷 평가는 시범 예제의 선택과 순서에 대한 통제(Controlled Selection and Ordering)를 요구한다. 서로 다른 예제는 모델 예측값에 상당한 영향을 미칠 수 있으며, 특히 작업이 모호한 지시사항(Ambiguous Instruction)이나 익숙하지 않은 추론 패턴(Unfamiliar Reasoning Pattern)을 포함하는 경우 이러한 영향이 커질 수 있다. 평가 프레임워크는 시범 예제 식별자(Demonstration Identifier), 선택 전략(Selection Strategy), 난수 시드를 보존하는 동시에 시범 예제가 평가 데이터셋으로부터의 정보 누출(Information Leakage)을 유발하지 않도록 해야 한다.

언어 모델의 총체적 평가(Holistic Evaluation of Language Models, HELM)는 다양한 평가 시나리오(Evaluation Scenario)에 걸친 다차원적 평가(Multidimensional Assessment)를 강조한다. 모델 품질(Model Quality)을 단일 수치적 특성으로 취급하는 대신, HELM은 적용 가능한 경우 정확도(Accuracy), 강건성(Robustness), 공정성(Fairness), 보정(Calibration), 효율성(Efficiency)을 포함하는 여러 성능 차원을 고려한다. 이러한 접근 방식은 언어 모델 행동과 관련 상충 관계(Trade-Off)에 대한 보다 폭넓은 이해를 지원한다.

OpenCompass는 여러 벤치마크 모음(Benchmark Collection)과 모델 구성(Model Configuration)에 걸쳐 언어 모델을 평가하기 위한 통합 평가 환경(Integrated Evaluation Environment)을 제공한다. 해당 아키텍처는 데이터셋 관리(Dataset Management), 추론 실행(Inference Execution), 평가 절차(Evaluation Procedure), 통합 보고(Consolidated Reporting)를 지원한다. 이러한 기능은 조직이 이기종 계산 환경(Heterogeneous Computational Environment)과 다양한 평가 작업에 걸쳐 다수의 모델 체크포인트(Model Checkpoint)를 비교해야 하는 경우 유용하다.

LightEval은 구성 가능한 작업과 호환 가능한 추론 백엔드(Inference Backend)를 통해 언어 모델 평가를 실행하기 위한 모듈형 프레임워크(Modular Framework)를 제공한다. 표준화된 벤치마크 실행을 지원하며 현대적인 언어 모델 생태계(Language Model Ecosystem) 내에서 개발된 모델의 효율적인 평가를 용이하게 할 수 있다. 작업 중심 아키텍처(Task-Oriented Architecture)는 연구자가 모델 능력과 실험 목표(Experimental Objective)에 따라 평가 절차를 구성할 수 있도록 한다.

멀티모달 평가 프레임워크(Multimodal Evaluation Framework)는 언어 모델 평가를 텍스트 전용 입력(Text-Only Input)을 넘어서는 영역으로 확장한다. lmms-eval과 같은 도구는 이미지, 텍스트 및 기타 지원되는 모달리티(Modality)의 조합을 포함하는 평가 작업을 지원한다. 이러한 프레임워크는 멀티모달 입력 준비(Multimodal Input Preparation), 모델별 처리(Model-Specific Processing), 응답 생성, 작업별 점수 산정(Task-Specific Scoring)을 조정하여 비전-언어 모델(Vision-Language Model, VLM)의 능력을 체계적으로 평가할 수 있도록 한다.

애플리케이션 중심 평가 프레임워크(Application-Oriented Evaluation Framework)는 독립적인 사전 학습 모델(Pretrained Model)보다 완전한 언어 모델 애플리케이션의 행동에 초점을 맞춘다. 이러한 시스템은 검색 구성 요소(Retrieval Component), 프롬프트 오케스트레이션(Prompt Orchestration), 외부 도구(External Tool), 구조화된 출력 생성(Structured Output Generation), 대화 메모리(Conversational Memory)를 통합할 수 있다. 완전한 애플리케이션을 평가하려면 이러한 구성 요소 사이의 상호작용과 최종 응답에 미치는 영향을 포착하는 측정값이 필요하다.

Ragas는 검색 증강 생성(Retrieval-Augmented Generation, RAG) 시스템 및 관련 언어 모델 애플리케이션과 연관된 평가 기능을 제공한다. 평가 방법은 응답 충실도(Response Faithfulness), 정답 관련성(Answer Relevance), 문맥 정밀도(Context Precision), 문맥 재현율(Context Recall)과 같은 차원을 조사할 수 있다. 이러한 측정값은 검색된 정보가 생성된 응답을 뒷받침하는지, 그리고 검색 구성 요소가 유용한 문맥적 근거(Contextual Evidence)를 제공하는지 엔지니어가 조사할 수 있도록 한다.

검색 증강 생성 평가(Retrieval-Augmented Generation Evaluation)는 검색 품질(Retrieval Quality)과 생성 품질(Generation Quality)을 구분해야 한다. 시스템은 관련 문서를 검색하고도 잘못된 정답을 생성할 수 있으며, 불충분한 근거를 검색했음에도 올바른 정답을 생성할 수 있다. 이러한 구성 요소를 독립적으로 평가하는 동시에 통합적으로 평가하면 성능 한계(Performance Limitation)가 문서 검색(Document Retrieval), 문맥 처리(Contextual Processing), 응답 생성 중 어느 영역에서 발생하는지 식별하는 데 도움이 된다.

DeepEval은 언어 모델 평가를 소프트웨어 테스트 관행(Software Testing Practice)과 통합하는 애플리케이션 중심 평가 프레임워크를 제공한다. 구성 가능한 평가 지표(Configurable Evaluation Metric), 테스트 사례(Test Case), 자동화된 평가 워크플로(Automated Assessment Workflow)를 지원한다. 이러한 접근 방식은 개발자가 언어 모델 품질 검사(Language Model Quality Check)를 개발 파이프라인(Development Pipeline), 회귀 테스트 절차(Regression Testing Procedure), 지속적 통합 환경(Continuous Integration Environment)에 포함할 수 있도록 한다.

Promptfoo는 언어 모델 프롬프트, 모델 제공자(Model Provider), 애플리케이션 행동(Application Behavior)에 대한 구성 가능한 평가 및 테스트 기능을 제공한다. 평가 워크플로는 대안적인 프롬프트 구성(Alternative Prompt Configuration)을 비교하고, 응답 검증 조건(Response Assertion)을 적용하며, 행동상의 약점(Behavioral Weakness)을 조사할 수 있다. 이러한 기능은 엔지니어가 배포 전에 프롬프트 수정(Prompt Modification)이나 모델 교체(Model Substitution)의 영향을 평가해야 하는 경우 특히 유용하다.

결정론적 점수 산정(Deterministic Scoring)은 평가 작업에 명확하게 정의된 정답이 존재하는 경우 여전히 선호되는 접근 방식이다. 정확 일치(Exact Match), 수치적 동등성(Numerical Equivalence), 구조화된 출력 검증(Structured Output Validation), 실행 가능한 테스트 사례(Executable Test Case)는 객관적인 정확성 측정값(Objective Correctness Measurement)을 제공할 수 있다. 이러한 방법은 주관적 판단(Subjective Judgment)과 추가적인 언어 모델 추론에 대한 의존성을 감소시키므로 평가 프레임워크는 적절한 경우 결정론적 검사를 적용해야 한다.

응답 추출(Response Extraction)과 정규화(Normalization)는 신뢰할 수 있는 자동화된 점수 산정을 위해 필수적이다. 생성된 응답은 설명, 형식 변이(Formatting Variation), 수학적 표현(Mathematical Expression), 예상 정답을 둘러싼 추가 텍스트를 포함할 수 있다. 평가 프레임워크는 관련 출력을 식별하기 위해 작업별 추출 절차(Task-Specific Extraction Procedure)를 사용하는 경우가 많다. 동시에 잘못된 응답을 의도치 않게 외견상 올바른 정답으로 변환하는 처리 방식은 피해야 한다.

코드 생성 평가(Code Generation Evaluation)는 구문적으로 타당해 보이는 코드가 반드시 기능적 명세(Functional Specification)를 충족하는 것은 아니므로 전문화된 요구사항을 도입한다. 평가 프레임워크는 사전에 정의된 테스트 사례에 대해 생성된 프로그램을 실행하고 pass\\@k와 같은 기능적 정확성 측정값(Functional Correctness Measurement)을 계산할 수 있다. 생성된 코드는 자원 제한(Resource Limit)을 강제하고 호스트 시스템(Host System)에 대한 무단 접근(Unauthorized Access)을 방지하는 격리 환경(Isolated Environment)에서 실행되어야 한다.

모델 기반 판정(Model-Based Judging)은 결정론적 점수 산정이 불충분한 작업으로 자동화된 평가를 확장한다. 평가자 언어 모델(Evaluator Language Model)은 후보 응답(Candidate Response), 평가 지시사항(Evaluation Instruction), 선택적인 참조 정보를 입력받은 후 점수 또는 정성적 판단(Qualitative Judgment)을 생성한다. 이러한 접근 방식은 관련성(Relevance), 일관성(Coherence), 지시사항 준수 및 기타 복잡한 응답 특성(Response Characteristic)에 대한 확장 가능한 평가(Scalable Assessment)를 가능하게 한다.

언어 모델 평가자(Language Model Judge)의 신뢰성은 해당 모델의 능력, 평가 프롬프트(Evaluation Prompt), 점수 산정 기준표(Scoring Rubric), 체계적 편향(Systematic Bias)에 대한 취약성에 따라 달라진다. 위치 편향(Position Bias), 장황함 선호(Verbosity Preference), 문체 선호(Stylistic Preference), 자기 선호(Self-Preference)는 평가 결과에 영향을 미칠 수 있다. 평가 프레임워크는 자동화된 판단(Automated Judgment)을 독립적인 인간 평가(Independent Human Assessment) 및 통제된 참조 예제(Controlled Reference Example)와 비교하는 검증 절차를 통합해야 한다.

쌍대 비교 평가(Pairwise Evaluation)는 두 개의 후보 응답을 비교하고 어떤 응답이 지정된 평가 기준(Evaluation Criterion)을 더 잘 충족하는지 결정한다. 이러한 접근 방식은 절대적 수치 점수 산정(Absolute Numerical Scoring)을 상대적 선호 판단(Relative Preference Judgment)으로 대체함으로써 주관적 평가를 단순화할 수 있다. 그러나 비교 성능 측정값(Comparative Performance Measurement)에서 체계적 왜곡(Systematic Distortion)을 줄이기 위해 제시 순서(Presentation Order), 응답 길이(Response Length), 평가자 일관성(Evaluator Consistency)을 통제해야 한다.

평가 기준표 기반 평가(Rubric-Based Evaluation)는 생성된 응답을 평가하기 전에 명시적인 평가 기준(Assessment Criterion)과 이에 대응하는 성능 수준(Performance Level)을 정의한다. 개별 기준은 사실적 정확성(Factual Correctness), 완전성(Completeness), 명확성(Clarity), 추론 품질(Reasoning Quality), 지시사항 준수를 다룰 수 있다. 잘 정의된 평가 기준표는 해석 가능성(Interpretability)을 향상시키고 모든 특성을 모호한 종합 점수(Overall Score)로 통합하는 대신 응답 품질의 서로 다른 원천을 구분하는 데 도움이 된다.

벤치마크 오염(Benchmark Contamination)은 대규모 언어 모델 평가에서 중요한 우려 사항이다. 모델은 사전 학습(Pretraining) 또는 후속 미세 조정(Fine-Tuning) 과정에서 벤치마크 질문, 참조 정답 또는 밀접하게 관련된 자료를 접했을 수 있다. 평가 프레임워크는 이러한 문제를 독립적으로 제거할 수 없으므로 데이터셋 출처 분석(Dataset Provenance Analysis), 비공개 테스트 세트(Private Test Set), 새롭게 구성된 평가 예제(Newly Constructed Evaluation Example)가 중요한 보완 수단이 된다.

안전성 및 강건성 평가 프레임워크(Safety and Robustness Evaluation Framework)는 어렵거나 예상하지 못한 입력 조건 또는 적대적 입력 조건(Adversarial Input Condition)에서 모델 행동을 조사한다. 평가 시나리오는 유해 콘텐츠 생성(Harmful Content Generation), 부적절한 응답 거부(Inappropriate Refusal), 개인정보 보호(Privacy Protection), 프롬프트 주입 저항성(Prompt Injection Resistance), 행동 일관성(Behavioral Consistency)을 조사할 수 있다. 이러한 평가는 정당한 작업 수행(Legitimate Task Completion)을 안전하지 않은 지시사항 준수(Unsafe Compliance) 및 허용 가능한 요청에 대한 불필요한 거부(Unnecessary Rejection)와 구분해야 한다.

에이전트형 언어 모델 평가(Agentic Language Model Evaluation)는 시스템이 여러 추론 단계(Reasoning Step)를 실행하고 외부 도구와 상호작용하며 환경 상태(Environmental State)를 변경할 수 있으므로 추가적인 복잡성을 도입한다. 평가는 작업 완료(Task Completion), 도구 선택(Tool Selection), 실행 정확성(Execution Correctness), 자원 소비(Resource Consumption), 실패 복구(Recovery from Failure)를 고려해야 한다. 최종 응답 품질(Final Response Quality)만으로는 자율 에이전트 워크플로(Autonomous Agent Workflow)의 신뢰성을 충분히 표현하지 못할 수 있다.

효율성 측정값(Efficiency Measurement)은 모델 능력 점수(Model Capability Score)와 함께 중요한 보완 정보를 제공한다. 평가 프레임워크는 추론 지연시간(Inference Latency), 토큰 생성 처리량(Token Generation Throughput), 입력 및 출력 토큰 소비량(Input and Output Token Consumption), 메모리 요구사항(Memory Requirement), 추정 실행 비용(Estimated Execution Cost)을 기록할 수 있다. 이러한 측정값은 조직이 벤치마크 정확도에만 의존하여 시스템을 선택하는 대신 현실적인 운영 제약조건(Operational Constraint)에서 모델을 비교할 수 있도록 한다.

대규모 평가(Large-Scale Evaluation)는 분산 추론(Distributed Inference), 비동기 요청 처리(Asynchronous Request Processing), 배치 처리(Batching), 캐싱(Caching)을 요구하는 경우가 많다. 평가 프레임워크는 실행 시간(Execution Time)과 계산 비용(Computational Expenditure)을 감소시키기 위해 이러한 메커니즘을 통합할 수 있다. 그러나 유효하지 않은 결과 재사용(Invalid Result Reuse)을 방지하기 위해 캐싱된 응답(Cached Response)은 올바른 모델 버전, 프롬프트 구성, 생성 매개변수, 평가 데이터셋과 지속적으로 연결되어 있어야 한다.

원격 모델 평가(Remote Model Evaluation)는 외부에서 호스팅되는 모델이 로컬 평가 구성의 변경 없이 수정될 수 있으므로 추가적인 재현성 문제(Reproducibility Challenge)를 도입한다. 서비스 가용성(Service Availability), 요청 제한(Request Limit), 모델 개정 버전(Model Revision), 비결정론적 추론 행동(Nondeterministic Inference Behavior)은 측정된 성능에 영향을 미칠 수 있다. 따라서 평가 레코드(Evaluation Record)는 제공자 정보(Provider Information), 모델 식별자(Model Identifier), 실행 날짜(Execution Date), 관련 요청 구성(Request Configuration)을 포함해야 한다.

대규모 언어 모델 사이의 성능 차이를 해석할 때는 통계적 분석(Statistical Analysis)이 필요하다. 벤치마크 점수의 작은 개선은 의미 있는 능력 향상(Capability Improvement)이 아니라 표본 변동성(Sampling Variability), 프롬프트 민감도(Prompt Sensitivity), 확률적 생성(Stochastic Generation)으로 인해 발생할 수 있다. 신뢰구간(Confidence Interval), 대응 비교(Paired Comparison), 반복 평가 실행(Repeated Evaluation Run), 작업 수준 성능 분포(Task-Level Performance Distribution)는 비교 결론(Comparative Conclusion)을 도출하기 위한 보다 신뢰할 수 있는 기반을 제공한다.

재현 가능한 평가(Reproducible Evaluation)는 벤치마크 버전(Benchmark Version), 모델 체크포인트, 프롬프트 템플릿, 시범 예제, 추론 매개변수(Inference Parameter), 점수 산정 구현(Scoring Implementation), 소프트웨어 의존성(Software Dependency)의 체계적인 보존(Systematic Preservation)을 요구한다. 독립적인 검증(Independent Verification)과 회귀 분석(Regression Analysis)을 지원하기 위해 가능한 경우 생성된 응답(Generated Response), 추출된 정답(Extracted Answer), 개별 평가 결과(Individual Evaluation Outcome), 집계 측정값(Aggregate Measurement)을 보존해야 한다.

궁극적으로 대규모 언어 모델 평가 프레임워크(Large Language Model Evaluation Framework)는 이론적인 평가 원칙(Theoretical Assessment Principle)을 반복 가능한 엔지니어링 프로세스(Repeatable Engineering Process)로 전환하는 데 필요한 계산 인프라(Computational Infrastructure)를 제공한다. 모듈형 작업 정의(Modular Task Definition), 모델 어댑터, 자동화된 점수 산정 메커니즘(Automated Scoring Mechanism), 애플리케이션 수준 테스트 기능(Application-Level Testing Capability), 보고 인터페이스는 검증된 평가 지표(Validated Metric), 통제된 실험 프로토콜(Controlled Experimental Protocol), 도메인 특성을 고려한 해석(Domain-Aware Interpretation)과 결합될 때 포괄적인 평가(Comprehensive Evaluation)를 지원한다.

## 12.07 Custom Metric Implementation [w/Code]

![](images/image8.png){width="7.268055555555556in" height="7.268055555555556in"}

사용자 정의 평가 지표 구현(Custom Metric Implementation)은 연구자와 엔지니어가 기존의 표준화된 평가 지표로 충분히 표현되지 않는 요구사항을 충족하는 평가 측정값을 개발할 수 있도록 한다. 검증된 평가 라이브러리(Evaluation Library)는 광범위한 계산 기능을 제공하지만, 전문화된 애플리케이션은 도메인별 목표(Domain-Specific Objective), 운영 제약조건(Operational Constraint), 비대칭 오류 비용(Asymmetric Error Cost), 복잡한 시스템 행동(System Behavior)을 반영하는 측정값을 요구하는 경우가 많다.

사용자 정의 평가 지표의 개발은 정확한 평가 목표(Evaluation Objective)를 식별하는 과정에서 시작된다. 평가 지표는 단순히 추가적인 수치 지표를 생성하는 것이 아니라 명확하게 정의된 모델 성능 특성(Model Performance Characteristic)을 정량화해야 한다. 측정값과 의도된 애플리케이션 사이의 관계를 확립하면 평가 결과가 모델 선택(Model Selection), 최적화(Optimization), 배포 의사결정(Deployment Decision)을 위한 의미 있는 정보를 제공하도록 할 수 있다.

잘 정의된 사용자 정의 평가 지표는 입력값, 계산 연산(Computational Operation), 출력 범위(Output Range), 해석(Interpretation)을 설명하는 명시적인 수학적 정식화(Mathematical Formulation)를 요구한다. 이러한 정식화는 높은 값과 낮은 값 중 어느 것이 더 우수한 성능을 나타내는지 식별하고 예외 조건(Exceptional Condition)이 처리되는 방식을 명시해야 한다. 수학적 명확성(Mathematical Clarity)은 일관된 구현(Consistent Implementation), 독립적인 검증(Independent Verification), 재현 가능한 평가(Reproducible Evaluation)를 위한 기반을 확립한다.

사용자 정의 평가 지표(Custom Metric)는 개별 관측값(Individual Observation), 배치(Batch), 전체 데이터셋(Complete Dataset), 모델 출력(Model Output), 통합 시스템 워크플로(Integrated System Workflow)를 포함하는 서로 다른 평가 수준(Evaluation Level)에서 동작할 수 있다. 관측값 수준 평가 지표(Observation-Level Metric)는 개별 예측값의 성능을 정량화하며, 데이터셋 수준 평가 지표(Dataset-Level Metric)는 집계된 행동을 특성화한다. 시스템 수준 평가 지표(System-Level Metric)는 여러 구성 요소, 환경 조건(Environmental Condition), 운영 결과(Operational Outcome) 사이의 상호작용을 반영할 수 있다.

사용자 정의 평가 지표의 입력 명세(Input Specification)는 예상되는 데이터 유형(Data Type), 차원(Dimension), 좌표계(Coordinate System), 수치 범위(Numerical Range), 관측값 사이의 의미적 관계(Semantic Relationship)를 정의해야 한다. 분류 평가 지표(Classification Metric)는 이산 레이블(Discrete Label)이나 확률 분포(Probability Distribution)를 요구할 수 있으며, 회귀 평가 지표(Regression Metric)는 일반적으로 연속적인 수치값(Continuous Numerical Value)에 대해 동작한다. 객체 검출 및 생성 평가 지표(Detection and Generation Metric)는 여러 관련 속성을 포함하는 구조화된 레코드(Structured Record)를 요구할 수 있다.

입력 검증(Input Validation)은 신뢰할 수 있는 평가 지표 구현의 필수적인 구성 요소이다. 유효하지 않은 레이블(Invalid Label), 호환되지 않는 텐서 형태(Incompatible Tensor Shape), 누락된 관측값(Missing Observation), 비유한 수치값(Nonfinite Numerical Value), 일관되지 않은 식별자(Inconsistent Identifier)는 오해를 유발하는 평가 결과를 생성할 수 있다. 명시적인 검증 절차(Explicit Validation Procedure)는 이러한 조건을 탐지하고 유효하지 않은 입력값을 거부하거나 측정값의 의도된 의미를 보존하는 문서화된 처리 정책(Documented Handling Policy)을 적용해야 한다.

출력 규약(Output Convention)은 평가 워크플로 전반에서 일관성을 유지해야 한다. 사용자 정의 평가 지표는 스칼라 값(Scalar Value), 관련 측정값의 집합(Collection of Related Measurements), 다차원 텐서(Multidimensional Tensor), 구조화된 진단 정보(Structured Diagnostic Information)를 반환할 수 있다. 명확한 명명 규약(Naming Convention)과 문서화된 출력 스키마(Output Schema)는 후속 보고 시스템(Downstream Reporting System), 실험 추적 플랫폼(Experiment Tracking Platform), 자동화된 평가 파이프라인(Automated Evaluation Pipeline)이 추가적인 모호성을 도입하지 않고 결과를 해석할 수 있도록 한다.

함수형 평가 지표 구현(Functional Metric Implementation)은 제공된 예측값과 참조 관측값(Reference Observation)으로부터 평가 결과를 직접 계산한다. 이러한 구현은 필요한 모든 데이터에 동시에 접근할 수 있고 계산 요구사항(Computational Requirement)이 관리 가능한 수준으로 유지되는 경우 적합하다. 함수형 인터페이스(Functional Interface)는 일반적으로 명시적인 입력값(Explicit Input)에서 평가 출력값(Evaluation Output)으로의 변환으로 동작을 정의할 수 있으므로 테스트와 통합이 비교적 간단하다.

상태 유지형 평가 지표 구현(Stateful Metric Implementation)은 최종 평가 결과를 생성하기 전에 여러 관측값 또는 배치에 걸쳐 정보를 누적한다. 이러한 접근 방식은 대규모 데이터셋(Large-Scale Dataset), 분산 추론(Distributed Inference), 지속적인 모니터링 시스템(Continuous Monitoring System)에서 특히 유용하다. 상태 유지형 평가 지표는 일반적으로 초기화(Initialization), 상태 갱신(State Update), 최종 계산(Final Computation), 초기화 복원(Reset) 연산을 정의하며, 이러한 연산은 평가 생명주기(Evaluation Lifecycle)를 종합적으로 관리한다.

배치 수준 집계(Batch-Level Aggregation)와 데이터셋 수준 집계(Dataset-Level Aggregation)의 구분은 사용자 정의 평가 지표 설계의 기본적인 요소이다. 독립적으로 계산된 배치 점수를 평균하는 방식이 반드시 이에 대응하는 전역 측정값(Global Measurement)을 재현하는 것은 아니다. 비율(Ratio), 비선형 변환(Nonlinear Transformation), 순위 관계(Ranking Relationship), 가변적인 관측값 개수(Variable Observation Count)를 포함하는 평가 지표는 최종 계산 전에 누적된 충분통계량(Accumulated Sufficient Statistics)이나 완전한 예측 레코드(Complete Prediction Record)를 요구하는 경우가 많다.

예를 들어 사용자 정의 가중 분류 정확도 평가 지표(Custom Weighted Classification Accuracy Metric)는 올바르게 분류된 관측값의 전체 가중치(Total Weight)와 평가된 모든 관측값의 전체 가중치를 누적할 수 있다. 이러한 누적 수량(Accumulated Quantity)을 나누면 전역 가중 정확도(Global Weighted Accuracy)가 생성된다. 각 배치의 전체 가중치를 고려하지 않고 배치 수준 가중 정확도(Batch-Level Weighted Accuracy)를 독립적으로 평균하면 잘못된 집계 결과(Incorrect Aggregate Result)가 생성될 수 있다.

비용 민감형 평가(Cost-Sensitive Evaluation)는 사용자 정의 평가 지표 구현의 대표적인 적용 사례이다. 전통적인 정확도(Accuracy)는 모든 분류 오류(Classification Error)에 동등한 중요성을 부여하지만, 실제 운영 애플리케이션은 거짓 양성(False Positive)과 거짓 음성(False Negative)에 상당히 다른 결과를 연관시킬 수 있다. 사용자 정의 비용 평가 지표(Custom Cost Metric)는 예측 결과(Prediction Outcome)를 사전에 정의된 오류 비용(Predefined Error Cost)과 결합하여 모델 의사결정의 예상 운영 영향(Expected Operational Impact)을 정량화할 수 있다.

사용자 정의 회귀 평가 지표(Custom Regression Metric)는 애플리케이션별 오류 허용 오차(Application-Specific Error Tolerance)와 비대칭 페널티(Asymmetric Penalty)를 통합할 수 있다. 예를 들어 필요한 재고량을 과소 추정(Underestimation)하는 것은 재고량을 과대 추정(Overestimation)하는 것과 다른 결과를 초래할 수 있다. 전문화된 회귀 평가 지표는 양의 예측 오차(Positive Prediction Error)와 음의 예측 오차(Negative Prediction Error)에 서로 다른 페널티를 할당함으로써 전통적인 대칭 오류 측정값(Symmetric Error Measurement)보다 운영 요구사항을 정확하게 반영할 수 있다.

임계값 기반 사용자 정의 평가 지표(Threshold-Based Custom Metric)는 모델 예측값이 사전에 정의된 수용 기준(Predefined Acceptance Criterion)을 충족해야 하는 경우 유용하다. 산업용 측정 시스템(Industrial Measurement System)은 예측 오차가 지정된 공학적 허용 오차(Engineering Tolerance) 이내로 유지되도록 요구할 수 있다. 허용 오차 충족률(Tolerance Satisfaction Rate)은 이러한 요구사항을 충족하는 관측값의 비율을 측정하여 실질적인 수용 조건(Practical Acceptance Condition)에 직접적으로 대응하는 해석 가능한 지표(Interpretable Indicator)를 제공할 수 있다.

사용자 정의 객체 검출 평가 지표(Custom Object Detection Metric)는 공간적 정확도(Spatial Accuracy), 범주 중요도(Category Importance), 신뢰도 요구사항(Confidence Requirement), 운영상 검출 제약조건(Operational Detection Constraint)을 통합할 수 있다. 산업용 검사 시스템(Industrial Inspection System)은 상대적으로 중요도가 낮은 객체 범주보다 치명적인 결함(Critical Defect)의 검출을 우선시할 수 있다. 따라서 전문화된 측정값은 결함 심각도(Defect Severity), 최소 위치 추정 정확도(Minimum Localization Accuracy), 애플리케이션별 수용 임계값(Application-Specific Acceptance Threshold)에 따라 검출 성능을 평가할 수 있다.

사용자 정의 자연어 처리 평가 지표(Custom Natural Language Processing Metric)는 어휘적 측정(Lexical Measurement), 의미적 측정(Semantic Measurement), 구조적 측정(Structural Measurement), 작업별 정확성 측정(Task-Specific Correctness Measurement)을 결합하는 경우가 많다. 문서 정보 추출 시스템(Document Extraction System)은 정확한 필드 값(Field Value), 유효한 출력 형식(Output Formatting), 완전한 정보 포괄 범위(Information Coverage)를 요구할 수 있다. 평가 절차는 이러한 차원을 독립적으로 계산하거나 의도된 애플리케이션 요구사항을 반영하는 명시적인 집계 규칙(Aggregation Rule)을 통해 결합할 수 있다.

대규모 언어 모델 애플리케이션(Large Language Model Application)은 사실적 일관성(Factual Consistency), 지시사항 준수(Instruction Compliance), 검색 근거성(Retrieval Grounding), 구조화된 출력 유효성(Structured Output Validity), 작업 완료(Task Completion)를 위한 사용자 정의 평가 지표를 요구할 수 있다. 객관적인 정확성 기준(Objective Correctness Criterion)을 사용할 수 있는 경우에는 결정론적 검증(Deterministic Validation)을 적용해야 한다. 주관적인 평가 차원(Subjective Assessment Dimension)은 명확하게 정의된 평가 기준표(Evaluation Rubric)에 의해 지원되는 인간 평가(Human Evaluation) 또는 검증된 모델 기반 판정 절차(Validated Model-Based Judging Procedure)를 요구할 수 있다.

복합 평가 지표(Composite Metric)는 여러 개별 측정값을 하나의 통합된 성능 지표(Unified Performance Indicator)로 결합한다. 이러한 평가 지표는 여러 평가 목표를 동시에 고려해야 하는 경우 모델 선택을 지원할 수 있다. 그러나 구성 요소 가중치(Component Weight), 정규화 절차(Normalization Procedure), 집계 함수(Aggregation Function)는 명시적으로 정의되어야 한다. 이러한 설계 선택(Design Choice)이 개별 성능 차원의 개선이나 저하가 복합 점수(Composite Score)에 어떤 영향을 미치는지 결정하기 때문이다.

가중 집계(Weighted Aggregation)는 추가적인 방법론적 고려사항(Methodological Consideration)을 도입한다. 서로 다른 수치 범위나 성능 해석 방향(Directional Interpretation)을 가진 측정값을 결합하면 특정 구성 요소가 의도치 않게 지배적인 영향을 미칠 수 있다. 정규화(Normalization)는 호환 가능한 척도(Compatible Scale)를 확립해야 하며, 가중 계수(Weighting Coefficient)는 구현 과정에서 도입된 임의적인 수치적 선호(Arbitrary Numerical Preference)가 아니라 정당한 애플리케이션 우선순위(Application Priority)를 반영해야 한다.

복합 평가 지표는 개별 구성 요소에 대한 보고를 대체해서는 안 된다. 높은 집계 점수(Aggregate Score)는 안전 필수 차원(Safety-Critical Dimension)이나 운영상 필수적인 차원(Operationally Essential Dimension)에서 허용할 수 없는 성능을 감출 수 있다. 복합 결과(Composite Result)와 구성 요소 수준 결과(Component-Level Result)를 모두 보고하면 해석 가능성(Interpretability)이 향상되고, 엔지니어는 단일 수치 지표 내부에 숨겨질 수 있는 상충 관계(Trade-Off)를 식별할 수 있다.

엄격한 수용 제약조건(Hard Acceptance Constraint)은 특정 요구사항이 전체 성능과 독립적으로 충족되어야 하는 경우 복합 평가 점수를 보완할 수 있다. 예를 들어 로봇 인지 시스템(Robotic Perception System)은 집계 검출 점수(Aggregate Detection Score)와 관계없이 중요 객체에 대한 최소 재현율(Minimum Critical-Object Recall)을 요구할 수 있다. 이러한 제약조건은 상대적으로 중요도가 낮은 차원의 성능 개선이 필수 능력(Essential Capability)에서 허용할 수 없는 성능을 상쇄하는 것을 방지한다.

파이썬 과학 계산 생태계(Python Scientific Computing Ecosystem)는 사용자 정의 평가 지표를 구현하기 위한 유연한 기반을 제공한다. NumPy는 효율적인 수치 연산(Numerical Operation)을 지원하며, SciPy는 수학적 및 통계적 기능(Mathematical and Statistical Functionality)을 제공한다. Pandas는 구조화된 평가 데이터 관리(Structured Evaluation Data Management)를 용이하게 하며, 머신러닝 프레임워크(Machine Learning Framework)는 전문화된 평가 워크플로에 적합한 텐서 연산(Tensor Operation)과 통합 인터페이스(Integration Interface)를 제공한다.

벡터화된 구현(Vectorized Implementation)은 반복적인 관측값 수준 반복문(Observation-Level Loop)을 배열 또는 텐서 연산(Array or Tensor Operation)으로 대체함으로써 계산 효율성(Computational Efficiency)을 향상시킨다. 이러한 접근 방식은 대규모 평가 데이터셋을 처리할 때 실행 오버헤드(Execution Overhead)를 상당히 감소시킬 수 있다. 그러나 최적화는 의도된 측정값을 변경하는 근사화(Approximation)를 도입하기보다 수학적 정확성(Mathematical Correctness), 수치적 안정성(Numerical Stability), 문서화된 동작(Documented Behavior)을 보존해야 한다.

Scikit-learn은 호출 가능한 평가 함수(Callable Evaluation Function)와 make_scorer 인터페이스를 통해 사용자 정의 평가 지표 통합(Custom Metric Integration)을 지원한다. 사용자 정의 점수 산정 함수(Custom Scoring Function)는 교차 검증(Cross-Validation), 하이퍼파라미터 최적화(Hyperparameter Optimization), 모델 선택 절차에 참여할 수 있다. 엔지니어는 일반적인 평가 지표 출력과 최적화 유틸리티(Optimization Utility)에서 사용되는 점수 산정 규약(Scoring Convention)을 구분해야 한다. 이러한 유틸리티는 일반적으로 더 큰 점수 값을 더 우수한 성능으로 해석한다.

TorchMetrics는 PyTorch 환경에서 상태 유지형 사용자 정의 평가 지표(Stateful Custom Metric)를 구현하기 위한 구조화된 접근 방식을 제공한다. 개발자는 Metric 추상화(Metric Abstraction)를 확장하고 add_state를 통해 누적 상태(Accumulated State)를 정의하며, update 및 compute 메서드를 구현할 수 있다. 적절한 축소 전략(Reduction Strategy)이 구성되면 결과적인 구현은 장치 관리(Device Management), 반복 평가(Repeated Evaluation), 분산 상태 동기화(Distributed State Synchronization)를 지원할 수 있다.

Hugging Face Evaluate는 입력 특성(Input Feature), 설명형 메타데이터(Descriptive Metadata), 계산 절차(Computational Procedure)를 정의하는 사용자 정의 평가 모듈(Custom Evaluation Module)을 지원한다. 개발자는 Metric 추상화를 통해 전문화된 평가 지표를 구현하고 이를 표준화된 데이터 수집 및 계산 인터페이스(Data Collection and Computation Interface)와 통합할 수 있다. 이러한 접근 방식은 사용자 정의 측정값이 재사용 가능한 자연어 처리 또는 멀티모달 평가 워크플로(Multimodal Evaluation Workflow)에 참여해야 하는 경우 유용하다.

분산 사용자 정의 평가 지표 구현(Distributed Custom Metric Implementation)은 여러 처리 장치에 걸쳐 평가 상태(Evaluation State)가 결합되는 방식에 대한 신중한 고려를 요구한다. 개수(Count)와 누적 오차(Accumulated Error)와 같은 가산적 수량(Additive Quantity)은 합산(Summation)을 통해 축소될 수 있는 경우가 많다. 반면 전역 순위화(Global Ranking), 분위수(Quantile), 복잡한 관계를 포함하는 평가 지표는 수학적 정의를 보존하기 위해 예측 레코드 수집(Prediction Record Gathering)이나 전문화된 분산 알고리즘(Specialized Distributed Algorithm)을 요구할 수 있다.

수치적 안정성(Numerical Stability)은 사용자 정의 평가 지표가 로그(Logarithm), 나눗셈(Division), 지수 함수(Exponential Function), 큰 누적값(Large Accumulated Value)을 포함하는 경우 특히 중요하다. 구현은 0인 분모(Zero Denominator), 부동소수점 정밀도(Floating-Point Precision), 오버플로(Overflow), 언더플로(Underflow), 극단적인 예측값(Extreme Prediction)을 고려해야 한다. 사소해 보이는 구현 선택도 예외 조건에서 평가 결과에 상당한 영향을 미칠 수 있으므로 수치적 보호 장치(Numerical Safeguard)를 문서화해야 한다.

정의되지 않은 평가 지표 값(Undefined Metric Value)은 명시적인 처리 정책(Explicit Handling Policy)을 요구한다. 양성 예측값(Positive Prediction)이나 양성 참조 관측값이 존재하지 않는 경우 분류 평가 지표가 정의되지 않을 수 있으며, 회귀 측정값은 0인 분모를 마주할 수 있다. 0, 결측값(Missing Value), 예외(Exception)를 반환하는 것은 서로 다른 의미적 선택(Semantic Choice)을 나타내므로 수학적 정의와 애플리케이션 요구사항에 따라 결정되어야 한다.

누락 데이터(Missing Data)와 무시 대상 관측값(Ignored Observation)도 일관되게 처리해야 한다. 평가 데이터셋은 불완전한 주석(Incomplete Annotation), 유효하지 않은 센서 측정값(Invalid Sensor Measurement), 불확실한 레이블(Uncertain Label), 사전에 정의된 기준에 의해 제외된 관측값을 포함할 수 있다. 사용자 정의 평가 지표는 이러한 관측값을 제거할지, 감소된 가중치(Reduced Weight)를 할당할지, 전문화된 절차를 통해 처리할지 명시해야 하며, 제외 정책(Exclusion Policy)이 오해를 유발하는 성능 추정값을 도입하지 않도록 해야 한다.

단위 테스트(Unit Testing)는 사용자 정의 평가 지표의 정확성을 검증하기 위한 기본적인 메커니즘을 제공한다. 수동으로 계산된 예상 결과(Manually Calculated Expected Result)를 가진 소규모 합성 데이터셋(Synthetic Dataset)은 기본적인 계산 동작(Computational Behavior)을 검증할 수 있다. 테스트 사례(Test Case)는 완벽한 예측값(Perfect Prediction), 완전히 잘못된 예측값(Completely Incorrect Prediction), 부분적으로 올바른 결과(Partially Correct Outcome), 빈 입력값(Empty Input), 극단적인 수치값(Extreme Numerical Value), 평가 지표 정의와 관련된 기타 경계 조건(Boundary Condition)을 포함해야 한다.

속성 기반 테스트(Property-Based Testing)는 다양한 입력값에 걸쳐 유효하게 유지되어야 하는 수학적 특성(Mathematical Property)을 조사함으로써 상호 보완적인 검증을 제공한다. 평가 지표에 따라 이러한 특성에는 유계성(Boundedness), 대칭성(Symmetry), 관측값 순서에 대한 불변성(Invariance to Observation Ordering), 단조성(Monotonicity), 동등한 데이터 변환(Equivalent Data Transformation)에서의 일관성이 포함될 수 있다. 이러한 테스트는 전통적인 예제 기반 테스트(Example-Based Testing)가 간과할 수 있는 구현 결함(Implementation Defect)을 식별하는 데 도움이 된다.

집계 일관성(Aggregation Consistency)은 전체 데이터셋으로부터 얻은 결과와 점진적 배치 처리(Incremental Batch Processing)를 통해 생성된 결과를 비교하여 검증해야 한다. 분산 구현(Distributed Implementation)도 이에 상응하는 단일 프로세스 계산(Single-Process Computation)과 비교되어야 한다. 이러한 테스트는 계산 자원, 배치 크기(Batch Size), 데이터 분할 전략(Data Partitioning Strategy)이 변경되는 경우 평가 결과가 예상치 못하게 변화하지 않도록 하는 데 도움이 된다.

동등한 수학적 측정값을 사용할 수 있는 경우 사용자 정의 평가 지표 구현은 검증된 참조 구현(Reference Implementation)과 비교되어야 한다. 이러한 비교는 정규화, 수치 정밀도(Numerical Precision), 평균화 전략(Averaging Strategy), 예외 사례 처리(Exceptional-Case Handling)와 관련된 불일치(Discrepancy)를 식별할 수 있다. 독립적인 구현(Independent Implementation)은 유용한 검증 수단을 제공하지만, 두 구현의 결과가 일치한다는 사실만으로 두 구현 모두 수학적으로 정확하다고 확립할 수는 없다.

평가 지표 타당성 검증(Metric Validation)은 소프트웨어 정확성(Software Correctness)을 넘어 해당 측정값이 의도된 성능 특성을 표현하는지 판단하는 과정으로 확장된다. 기술적으로 정확한 평가 지표라도 그 정식화가 실질적인 요구사항과 대응하지 않으면 오해를 유발하는 결론을 제공할 수 있다. 타당성 검증은 전문가 검토(Expert Review), 인간 판단(Human Judgment)과의 비교, 통제된 실험(Controlled Experiment), 관찰된 운영 결과(Observed Operational Outcome)와의 관계 분석을 포함할 수 있다.

민감도 분석(Sensitivity Analysis)은 사용자 정의 평가 지표가 예측값, 평가 데이터, 가중 계수, 구성 매개변수(Configuration Parameter)의 변화에 어떻게 반응하는지 조사한다. 유용한 평가 지표는 의미 있는 성능 개선(Meaningful Performance Improvement)에 적절하게 반응하는 동시에 관련성이 없는 변동(Irrelevant Variation)에 과도한 민감성을 나타내지 않아야 한다. 이러한 분석은 엔지니어가 불안정한 정식화(Unstable Formulation)를 식별하고 평가 지표 설계 의사결정(Metric Design Decision)의 결과를 이해하는 데 도움이 된다.

사용자 정의 평가 지표가 유한한 평가 데이터셋(Finite Evaluation Dataset)으로부터 계산되는 경우 통계적 불확실성(Statistical Uncertainty)을 고려해야 한다. 부트스트랩 재표본추출(Bootstrap Resampling), 신뢰구간 추정(Confidence Interval Estimation), 대응 비교 절차(Paired Comparison Procedure)는 관찰된 측정값의 신뢰성을 특성화할 수 있다. 재표본추출 방법(Resampling Method)은 관측값 사이의 관련 의존성(Dependency)을 보존해야 하며, 특히 순차적 데이터(Sequential Data), 반복 측정값(Repeated Measurement), 그룹화된 운영 시나리오(Grouped Operational Scenario)를 평가하는 경우 중요하다.

평가 지표 최적화(Metric Optimization)는 모델이 특정 평가 지표를 최대화하도록 명시적으로 학습되거나 선택되는 경우 의도하지 않은 행동적 결과(Unintended Behavioral Consequence)를 도입할 수 있다. 모델은 관심 대상인 기반 능력을 향상시키지 않고도 평가 지표 정식화의 약점을 이용할 수 있다. 일반적으로 평가 지표 편법 최적화(Metric Gaming) 및 굿하트의 법칙(Goodhart\'s Law)과 관련된 이러한 현상은 상호 보완적인 측정값(Complementary Measurement)과 독립적인 타당성 검증의 중요성을 강조한다.

운영 환경 모니터링(Production Monitoring)을 목적으로 하는 사용자 정의 평가 지표는 측정 품질(Measurement Quality), 계산 효율성, 운영상 가용성(Operational Availability) 사이의 균형을 유지해야 한다. 일부 평가 측정값은 실시간 추론(Real-Time Inference) 과정에서 사용할 수 없는 참조 레이블(Reference Label)을 요구한다. 이러한 상황에서는 대리 지표(Proxy Indicator)가 예비 모니터링 신호(Preliminary Monitoring Signal)를 제공할 수 있으며, 이후 실제 정답 기반 평가(Delayed Ground-Truth Evaluation)를 통해 실제 모델 성능이 허용 가능한 수준으로 유지되는지 확인할 수 있다.

지속적 평가 파이프라인(Continuous Evaluation Pipeline)은 표준화된 인터페이스, 통제된 구성(Controlled Configuration), 자동화된 보고 절차(Automated Reporting Procedure)를 통해 사용자 정의 평가 지표를 통합해야 한다. 평가 지표 구현은 회귀 테스트(Regression Testing), 모델 출시 승인 관문(Model Release Gate), 정기 벤치마킹(Scheduled Benchmarking), 운영 환경 모니터링에 참여할 수 있다. 버전 관리되는 평가 로직(Version-Controlled Evaluation Logic)은 관찰된 성능 변화가 측정 절차의 문서화되지 않은 수정이 아니라 모델 행동에서 비롯되도록 하는 데 도움이 된다.

포괄적인 평가 지표 문서화(Comprehensive Metric Documentation)는 평가 목표, 수학적 정의(Mathematical Definition), 예상 입력값(Expected Input), 출력 해석(Output Interpretation), 집계 방법(Aggregation Method), 예외 사례 처리 정책(Exceptional-Case Policy), 계산 요구사항, 알려진 한계(Known Limitation)를 설명해야 한다. 독립적인 검증과 장기적인 재현성(Long-Term Reproducibility)을 지원하기 위해 구현 버전(Implementation Version), 의존성 버전(Dependency Version), 구성 매개변수, 검증 결과(Validation Result)도 보존되어야 한다.

궁극적으로 사용자 정의 평가 지표 구현(Custom Metric Implementation)은 표준화된 평가 원칙(Standardized Evaluation Principle)을 전문화된 엔지니어링 및 운영 요구사항(Engineering and Operational Requirement)과 연결한다. 그 효과는 수학적으로 정당화된 정식화(Mathematically Justified Formulation), 신뢰할 수 있는 소프트웨어 구현(Reliable Software Implementation), 적절한 집계 전략(Appropriate Aggregation Strategy), 포괄적인 테스트(Comprehensive Testing), 통계적 타당성 검증(Statistical Validation), 투명한 문서화(Transparent Documentation)에 따라 결정된다. 잘 설계된 사용자 정의 평가 지표는 일관성(Consistency), 해석 가능성, 기반 평가 목표와의 정합성(Alignment)을 보존하면서 실질적인 개선 활동에 활용할 수 있는 성능 정보(Actionable Performance Information)를 제공해야 한다.
