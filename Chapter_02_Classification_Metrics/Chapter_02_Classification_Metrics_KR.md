**Volume 15. Evaluation and Benchmarking**

# 02. Classification Metrics

## 02.00 Classification Problem Types

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

분류(Classification)는 지도학습(Supervised Learning)의 기본적인 문제 유형 중 하나로, 입력 관측값을 사전에 정의된 클래스(Class) 또는 범주(Category)에 할당하는 것을 목표로 한다. 연속적인 수치 값을 예측하는 회귀(Regression)와 달리, 분류는 정체성, 조건, 사건 또는 상태를 나타내는 이산적인 결과(Discrete Outcome)를 생성한다. 분류 평가(Classification Evaluation)는 모델이 이러한 가능한 결과를 얼마나 정확하고 신뢰성 있게 구분하는지를 측정한다.

분류 문제(Classification Problem)는 일반적으로 입력 공간(Input Space) X와 목표 레이블 공간(Target Label Space) Y를 사용하여 정의된다. 각각의 관측값은 관련 특성을 나타내는 특징(Feature)으로 구성되며, 이에 대응하는 레이블(Label)은 올바른 범주 또는 범주들의 집합을 나타낸다. 분류 모델(Classification Model)은 학습 데이터를 사용하여 입력 공간에서 레이블 공간으로의 매핑(Mapping)을 학습하고, 이후 이전에 관측하지 못한 데이터에 해당 매핑을 적용한다.

분류 문제는 사용 가능한 클래스의 수, 각 관측값에 연결된 레이블의 수, 범주 간의 관계, 그리고 기저 데이터 분포(Data Distribution)의 특성에 따라 구분할 수 있다. 이러한 구조적 차이는 모델 아키텍처(Model Architecture), 학습 목적(Training Objective), 예측 메커니즘(Prediction Mechanism), 평가 방법론(Evaluation Methodology)에 영향을 미친다. 따라서 성능 지표(Performance Metric)를 선택하기 전에 문제 유형을 이해하는 것이 필수적이다.

이진 분류(Binary Classification)는 모든 관측값이 상호 배타적인 두 범주 중 하나에 속하는 가장 단순한 분류 문제이다. 대표적인 사례로는 스팸 탐지(Spam Detection), 사기 식별(Fraud Identification), 질병 선별 검사(Disease Screening), 장비 고장 예측(Equipment Failure Prediction), 산업용 결함 검사(Industrial Defect Inspection)가 있다. 두 범주는 일반적으로 양성 클래스(Positive Class)와 음성 클래스(Negative Class)로 표현되며, 각각 1과 0의 수치 레이블에 대응한다.

이진 분류 모델은 일반적으로 관측값이 양성 클래스에 속할 가능성을 나타내는 연속적인 예측 점수(Prediction Score) 또는 추정 확률(Estimated Probability)을 생성한다. 결정 임계값(Decision Threshold)은 이러한 출력을 이산적인 분류 결과로 변환한다. 확률 추정값에 대해 0.5의 임계값이 자주 사용되지만, 적절한 임계값은 운영 요구사항(Operational Requirement), 클래스 분포(Class Distribution), 잘못된 의사결정의 결과에 따라 달라진다.

이진 분류 평가는 기본적으로 참 양성(True Positive), 참 음성(True Negative), 거짓 양성(False Positive), 거짓 음성(False Negative)이라는 네 가지 예측 결과를 기반으로 한다. 이러한 결과는 혼동 행렬(Confusion Matrix)을 구성하며, 정확도(Accuracy), 정밀도(Precision), 재현율(Recall), 특이도(Specificity), 민감도(Sensitivity), F1 점수(F1 Score)의 기반이 된다. 각각의 지표는 분류 동작의 서로 다른 측면을 강조하며 다양한 평가 목적을 지원한다.

다중 클래스 분류(Multiclass Classification)는 이진 분류를 세 개 이상의 상호 배타적인 범주를 포함하는 문제로 확장한 것이다. 각각의 관측값은 사전에 정의된 클래스 집합 내에서 정확히 하나의 클래스에 속한다. 대표적인 응용 분야로는 손글씨 숫자 인식(Handwritten Digit Recognition), 제품 범주화(Product Categorization), 기계 고장 진단(Machine Fault Diagnosis), 교통 표지판 인식(Traffic Sign Recognition), 문서 분류(Document Classification), 객체 식별 인식(Object Identity Recognition)이 있다.

다중 클래스 분류 모델은 일반적으로 각 구성 요소가 하나의 가능한 범주에 대응하는 클래스 점수(Class Score) 또는 확률 벡터(Probability Vector)를 생성한다. 신경망 분류기(Neural Network Classifier)는 모든 클래스에 대한 정규화된 확률 분포(Normalized Probability Distribution)를 생성하기 위해 소프트맥스 함수(Softmax Function)를 일반적으로 사용한다. 예측 클래스는 가장 높은 예측 점수를 가진 범주를 식별하는 아그맥스 연산(Argmax Operation)을 통해 선택된다.

다중 클래스 평가는 다양한 범주 쌍 사이에서 분류 오류가 발생할 수 있기 때문에 추가적인 복잡성을 수반한다. 다중 클래스 혼동 행렬(Multiclass Confusion Matrix)은 실제 클래스와 예측 클래스 사이의 관계를 표현하여 체계적인 오분류(Misclassification) 패턴을 보여준다. 전체 정확도(Overall Accuracy)는 전반적인 성능 측정값을 제공하는 반면, 클래스별 정밀도, 재현율, F1 점수는 클래스별 인식 능력의 차이를 나타낸다.

마이크로 평균(Micro Averaging), 매크로 평균(Macro Averaging), 가중 평균(Weighted Averaging)은 다중 클래스 평가 결과를 집계하는 서로 다른 접근 방식이다. 마이크로 평균은 지표를 계산하기 전에 모든 클래스의 개별 분류 결과를 통합한다. 매크로 평균은 모든 클래스에 동일한 중요도를 부여하며, 가중 평균은 클래스별 빈도(Class Frequency)를 고려한다. 집계 방법(Aggregation Method)의 선택은 모델 성능의 해석에 상당한 영향을 미친다.

상위 K개 분류 평가(Top-K Classification Evaluation)는 모델이 다수의 가능한 범주에 대해 순위가 지정된 예측 결과를 생성할 때 특히 유용하다. 상위 K개 정확도(Top-K Accuracy)는 가장 높은 순위의 예측이 실제 클래스와 일치해야 한다는 조건 대신, 실제 클래스가 상위 K개의 후보에 포함되면 성공적인 예측으로 간주한다. 이러한 접근 방식은 대규모 이미지 인식(Large-Scale Image Recognition)과 후보 추천 시스템(Candidate Recommendation System)에 일반적으로 적용된다.

다중 레이블 분류(Multilabel Classification)는 하나의 관측값이 동시에 여러 범주에 속할 수 있다는 점에서 다중 클래스 분류와 근본적으로 다르다. 예를 들어 산업용 검사 이미지에는 긁힘(Scratch), 오염(Contamination), 표면 변형(Surface Deformation)이 동시에 존재할 수 있다. 마찬가지로 하나의 문서는 여러 주제와 연관될 수 있으며, 하나의 이미지에는 독립적인 식별이 필요한 여러 의미적 속성(Semantic Attribute)이 포함될 수 있다.

다중 레이블 분류 모델은 일반적으로 각각의 가능한 레이블에 대해 별도의 예측 점수를 생성한다. 시그모이드 활성화 함수(Sigmoid Activation Function)는 개별 레이블 확률의 합이 1이 되어야 한다는 제약 없이 각 레이블의 확률을 추정하는 데 자주 사용된다. 이후 각 레이블에 결정 임계값을 할당할 수 있으며, 이를 통해 모델은 관측값의 특성에 따라 가변적인 수의 양성 예측(Positive Prediction)을 생성할 수 있다.

다중 레이블 분류를 평가하려면 개별 레이블의 정확성과 전체 예측 레이블 집합(Predicted Label Set)의 정확성을 모두 고려해야 한다. 해밍 손실(Hamming Loss)은 잘못 할당된 레이블의 비율을 측정하며, 부분집합 정확도(Subset Accuracy)는 예측 레이블 집합과 실제 레이블 집합의 완전한 일치를 요구한다. 자카드 유사도(Jaccard Similarity), 레이블 기반 F1 점수(Label-Based F1 Score), 샘플 기반 평균(Sample-Based Averaging)은 예측 품질에 대한 상호 보완적인 관점을 제공한다.

레이블 의존성(Label Dependency)은 다중 레이블 분류에서 추가적인 문제를 발생시킨다. 특정 범주들은 빈번하게 동시에 나타날 수 있는 반면, 다른 범주들은 상호 배타성(Mutual Exclusivity) 또는 조건부 관계(Conditional Relationship)를 나타낼 수 있다. 독립적인 레이블 예측(Independent Label Prediction)은 간단한 구현 전략을 제공하지만, 이러한 의존성을 충분히 포착하지 못할 수 있다. 따라서 평가 과정에서는 예측된 레이블 조합이 도메인별 관계(Domain-Specific Relationship)와 일관성을 유지하는지도 고려해야 한다.

순서형 분류(Ordinal Classification)는 범주들이 의미 있는 자연적 순서를 가지는 문제를 나타낸다. 대표적인 사례로는 장비 열화 수준(Equipment Degradation Level), 제품 품질 등급(Product Quality Grade), 고객 만족도 평가(Customer Satisfaction Rating), 결함 심각도 분류(Defect Severity Classification)가 있다. 명목형 분류(Nominal Classification)와 달리, 순서형 분류는 인접한 범주 사이의 오류와 여러 심각도 단계만큼 떨어진 범주 사이의 오류를 구분한다.

일반적인 분류 정확도는 모든 잘못된 예측을 동일하게 처리하므로 순서형 분류 성능을 충분히 표현하지 못할 수 있다. 중간 수준의 결함을 경미한 결함으로 예측하는 것은 치명적인 결함을 정상으로 예측하는 것과 상당히 다른 결과를 초래할 수 있다. 가중 코헨 카파(Weighted Cohen\'s Kappa), 순서형 범주 인덱스에 대한 평균 절대 오차(Mean Absolute Error), 거리 민감형 평가 방법(Distance-Sensitive Evaluation Method)은 이러한 차이를 반영할 수 있다.

계층적 분류(Hierarchical Classification)는 트리 구조(Tree Structure) 또는 보다 일반적인 계층적 관계(Hierarchical Relationship)를 사용하여 범주를 여러 추상화 수준으로 구성한다. 산업용 구성 요소는 먼저 장비 계열(Equipment Family)에 따라 분류되고, 이후 구성 요소 유형(Component Type)과 구체적인 고장 모드(Failure Mode)에 따라 분류될 수 있다. 계층적 분류는 상위 범주가 점차 전문화된 하위 범주를 포함하는 구조적 인식 작업(Structured Recognition Task)을 지원한다.

계층적 평가(Hierarchical Evaluation)는 예측 범주의 정확성뿐만 아니라 계층 구조 내에서 실제 범주와의 관계도 고려한다. 올바른 상위 범주(Parent Category) 내에서 잘못된 하위 클래스를 예측하는 것은 완전히 관련 없는 범주를 예측하는 것보다 덜 심각한 오류일 수 있다. 계층적 정밀도(Hierarchical Precision), 계층적 재현율(Hierarchical Recall), 분류 체계 기반 거리 측정(Taxonomy-Based Distance Measurement)은 구조적 분류 동작에 대해 더욱 유용한 평가 결과를 제공한다.

불균형 분류(Imbalanced Classification)는 사용 가능한 범주에 걸친 관측값의 분포가 상당히 불균등할 때 발생한다. 이러한 특성은 비정상적이거나 바람직하지 않은 사건이 상대적으로 드물게 발생하는 사기 탐지(Fraud Detection), 의료 진단(Medical Diagnosis), 예지 보전(Predictive Maintenance), 사이버 보안(Cybersecurity), 제조 검사(Manufacturing Inspection)에서 일반적으로 나타난다. 클래스 불균형(Class Imbalance)은 별도의 레이블 구조를 정의하기보다는 이진 분류, 다중 클래스 분류, 다중 레이블 분류 모두에 영향을 미칠 수 있다.

심각한 클래스 불균형 환경에서는 일반적인 정확도가 분류 품질에 대해 잘못된 결론을 유도할 수 있다. 소수 클래스(Minority Class)의 관측값이 전체 데이터셋의 1%에 불과한 경우, 항상 다수 클래스(Majority Class)를 예측하는 모델도 99%의 정확도를 달성할 수 있다. 그러나 이러한 모델은 분류 시스템의 주요 목적이 될 수 있는 희귀 사건(Rare Event)을 전혀 인식하지 못한다.

따라서 불균형 분류 평가에는 소수 클래스의 인식 능력을 충분히 표현할 수 있는 지표가 필요하다. 균형 정확도(Balanced Accuracy), 매크로 F1(Macro F1), 소수 클래스 재현율(Minority-Class Recall), 매튜스 상관계수(Matthews Correlation Coefficient), 정밀도-재현율 분석(Precision-Recall Analysis)은 이러한 환경에서 특히 유용하다. 또한 보고된 성능이 실제 배포 시나리오(Deployment Scenario)에서도 유효하도록 평가 데이터셋은 현실적인 운영 조건을 반영해야 한다.

비용 민감형 분류(Cost-Sensitive Classification)는 서로 다른 유형의 예측 오류가 불균등한 운영적, 재정적 또는 안전상의 결과를 초래하는 상황을 다룬다. 예를 들어 정상적인 제조 부품을 잘못 불합격 처리하면 불필요한 생산 비용이 발생할 수 있지만, 결함이 있는 부품을 합격 처리하면 장비 손상이나 고객 불만이 발생할 수 있다. 이러한 결과의 차이는 정확도만으로 충분히 표현할 수 없다.

비용 민감형 평가(Cost-Sensitive Evaluation)는 비용 행렬(Cost Matrix), 기대 의사결정 비용(Expected Decision Cost), 응용 분야별 효용 함수(Application-Specific Utility Function)를 통해 분류 결과의 상대적인 영향을 반영한다. 모든 올바른 예측의 수를 구분 없이 최대화하는 대신, 평가 과정은 모델의 의사결정이 바람직하지 않은 결과를 최소화하는지를 판단한다. 이후 이러한 운영 목적(Operational Objective)에 따라 결정 임계값을 최적화할 수 있다.

폐쇄 집합 분류(Closed-Set Classification)는 평가 과정에서 발생하는 모든 관측값이 사전에 정의된 레이블 공간에 포함된 범주 중 하나에 속한다고 가정한다. 이러한 가정은 모델이 모든 관측값에 대해 기존 범주를 선택하도록 요구하기 때문에 일반적인 분류 평가를 단순화한다. 그러나 실제 환경에는 익숙하지 않은 객체, 예상하지 못한 조건, 이전에 관측되지 않은 고장 패턴(Failure Pattern)이 빈번하게 존재한다.

개방 집합 분류(Open-Set Classification)는 모델이 알려진 범주를 인식하는 동시에 해당 범주에 속하지 않는 관측값을 식별하도록 요구함으로써 일반적인 분류를 확장한다. 신뢰할 수 있는 개방 집합 분류기는 익숙하지 않은 관측값을 근거 없이 높은 신뢰도로 알려진 클래스에 할당하는 것을 방지해야 한다. 따라서 평가 과정은 알려진 클래스의 인식 성능과 미지 클래스 탐지(Unknown-Class Detection) 및 거부 능력(Rejection Capability)을 결합한다.

선택적 분류(Selective Classification)는 모델의 신뢰도가 충분하지 않을 때 예측을 보류할 수 있는 추가적인 의사결정 선택지를 도입한다. 모든 관측값에 대해 강제로 분류 결과를 생성하는 대신, 불확실한 사례를 인간 운영자(Human Operator) 또는 대체 의사결정 시스템(Alternative Decision System)으로 전달할 수 있다. 평가 과정에서는 예측 커버리지(Prediction Coverage)와 수용된 예측의 오류율(Error Rate) 사이의 관계를 고려한다.

확률적 분류(Probabilistic Classification)는 이산적인 클래스 할당의 정확성뿐만 아니라 예측 확률(Predicted Probability)의 신뢰성도 강조한다. 모델은 높은 분류 정확도를 달성하면서도 과도하게 높은 신뢰도(Overconfidence) 또는 지나치게 낮은 신뢰도(Underconfidence)를 가진 예측을 생성할 수 있다. 보정 평가(Calibration Evaluation)는 브라이어 점수(Brier Score)와 기대 보정 오차(Expected Calibration Error) 등의 측정값을 사용하여 예측 확률이 실제 관측 결과의 빈도와 일치하는지를 검토한다.

분류 성능은 결정 임계값과의 관계에서도 평가되어야 한다. 기저 모델(Underlying Model)이 변경되지 않더라도 임계값을 변경하면 거짓 양성과 거짓 음성 사이의 균형이 달라진다. 수신자 조작 특성 분석(Receiver Operating Characteristic Analysis)과 정밀도-재현율 분석은 서로 다른 임계값에서 모델의 판별 능력(Discrimination Capability)을 검토하며, 특정 응용 분야의 요구사항에 적합한 운영 지점(Operating Point)의 선택을 지원한다.

분류 평가의 신뢰성은 정답 레이블(Ground-Truth Label)의 품질과 대표성(Representativeness)에 크게 의존한다. 어노테이션 불일치(Annotation Inconsistency), 모호한 범주 정의(Ambiguous Category Definition), 누락된 레이블(Missing Label), 잘못된 레이블 할당(Incorrect Label Assignment)은 측정된 성능을 왜곡할 수 있다. 명확한 레이블 명세(Label Specification), 독립적인 검증 데이터셋(Independent Validation Dataset), 어노테이션 품질 관리(Annotation Quality Control), 적절한 샘플링 절차(Sampling Procedure)는 의미 있는 분류 벤치마크(Classification Benchmark)를 생성하는 데 필수적이다.

궁극적으로 분류 문제는 레이블 구조(Label Structure), 클래스 분포, 예측 요구사항(Prediction Requirement), 운영 제약조건(Operational Constraint), 오류의 결과(Error Consequence)를 통해 정의되어야 한다. 어떠한 단일 평가 지표도 모든 분류 시나리오의 특성을 충분히 표현할 수 없다. 이러한 문제 특성을 체계적으로 식별하는 과정은 혼동 행렬 분석(Confusion Matrix Analysis), 분류 지표(Classification Metric), 확률 보정(Probability Calibration), 임계값 최적화(Threshold Optimization), 비용 민감형 평가의 기반을 확립한다.

## 02.01 Confusion Matrix [w/Code]

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

혼동 행렬(Confusion Matrix)은 예측된 클래스 레이블(Predicted Class Label)과 실제 정답 레이블(Ground-Truth Label)을 비교하여 분류 모델(Classification Model)의 성능을 분석하는 데 사용되는 기본적인 평가 도구이다. 단일 수치 성능 지표(Numerical Performance Metric)와 달리, 혼동 행렬은 올바른 예측과 잘못된 예측을 구조적으로 표현한다. 이를 통해 분류 모델이 사용 가능한 범주에 걸쳐 의사결정을 어떻게 분포시키는지 파악하고, 구체적인 분류 오류(Classification Error) 패턴을 식별할 수 있다.

혼동 행렬의 기본 원리는 실제 레이블(Actual Label)과 예측 레이블(Predicted Label) 사이의 관계에 따라 분류 결과를 구성하는 것이다. 각각의 관측값은 실제 클래스와 예측 클래스에 의해 결정되는 해당 행렬 요소(Matrix Element)에 반영된다. 평가 데이터셋(Evaluation Dataset) 전체에 걸쳐 이러한 관측값을 집계함으로써 혼동 행렬은 특정 운영 지점(Operating Point)에서의 분류 동작(Classification Behavior)을 종합적으로 표현한다.

이진 분류(Binary Classification)에서 혼동 행렬은 2×2 구조로 배열된 네 개의 요소로 구성된다. 일반적으로 행(Row)은 실제 클래스를 나타내며, 열(Column)은 예측 클래스를 나타낸다. 네 개의 요소는 각각 참 양성(True Positive), 참 음성(True Negative), 거짓 양성(False Positive), 거짓 음성(False Negative)에 대응한다. 일부 평가 프레임워크(Evaluation Framework)는 서로 다른 행렬 방향 규칙을 채택하지만, 실제 결과와 예측 결과 사이의 기본적인 관계는 동일하게 유지된다.

참 양성(True Positive)은 모델이 양성 클래스(Positive Class)에 속하는 관측값을 올바르게 식별할 때 발생한다. 예를 들어 산업용 결함 검사 시스템(Industrial Defect Inspection System)에서 결함이 있는 부품을 결함이 있는 것으로 올바르게 분류하면 참 양성에 해당한다. 참 양성의 수가 많다는 것은 모델이 관련 양성 관측값을 성공적으로 인식한다는 것을 의미하지만, 이 값은 전체 실제 양성 사례의 수와 비교하여 해석해야 한다.

참 음성(True Negative)은 모델이 음성 클래스(Negative Class)에 속하는 관측값을 올바르게 식별할 때 발생한다. 산업용 검사에서 정상적인 부품을 정상으로 올바르게 분류하면 참 음성에 해당한다. 참 음성은 정상 상태(Normal Condition)를 인식하고 불필요한 개입을 방지하는 모델의 능력에 대한 정보를 제공한다. 이러한 운영상의 중요성은 정상 관측값이 대부분을 차지하는 환경에서 특히 명확하게 나타난다.

거짓 양성(False Positive)은 모델이 음성 클래스에 속하는 관측값을 양성 클래스로 잘못 할당할 때 발생한다. 이러한 결과는 일반적으로 오경보(False Alarm), 불필요한 검사(Unnecessary Inspection), 잘못된 불합격 판정(Incorrect Rejection Decision), 부적절한 개입(Inappropriate Intervention)과 관련된다. 제조 환경에서 과도한 거짓 양성은 정상 제품을 불합격 처리하고, 검사 작업량을 증가시키며, 불필요한 운영 비용(Operational Cost)을 발생시켜 생산 효율성(Production Efficiency)을 저하시킬 수 있다.

거짓 음성(False Negative)은 모델이 양성 클래스에 속하는 관측값을 음성 클래스로 잘못 할당할 때 발생한다. 결함 탐지(Defect Detection)에서는 결함이 있는 부품을 정상으로 잘못 판정하여 합격 처리하는 경우에 해당한다. 거짓 음성은 잠재적으로 유해한 상태가 분류 시스템에 의해 탐지되지 않을 수 있기 때문에 안전 필수 응용 분야(Safety-Critical Application), 의료 선별 검사(Medical Screening), 장비 모니터링(Equipment Monitoring), 품질 보증(Quality Assurance)에서 심각한 결과를 초래할 수 있다.

거짓 양성과 거짓 음성의 상대적인 중요성은 응용 분야(Application Domain)와 운영 요구사항(Operational Requirement)에 따라 달라진다. 의료 선별 검사 시스템은 거짓 음성을 최소화하는 것을 우선시할 수 있는 반면, 대량 생산 제조 시스템(High-Volume Manufacturing System)은 거짓 양성에 대해서도 엄격한 제어를 요구할 수 있다. 혼동 행렬은 모든 분류 오류를 동일하게 취급하는 대신, 이러한 상충하는 목적(Competing Objective)을 검토하는 데 필요한 정보를 제공한다.

실제 양성 사례 100개와 실제 음성 사례 900개를 포함하는 총 1,000개의 관측값을 사용하여 평가되는 이진 분류 시스템을 고려해 보자. 모델이 85개의 양성 사례와 870개의 음성 사례를 올바르게 식별한다고 가정한다. 결과적으로 혼동 행렬은 85개의 참 양성, 870개의 참 음성, 30개의 거짓 양성, 15개의 거짓 음성으로 구성된다. 이러한 값은 전체 정확도(Overall Accuracy)만 사용하는 것보다 분류 동작에 대한 더욱 상세한 설명을 제공한다.

이러한 혼동 행렬 값을 사용하면 분류 정확도(Classification Accuracy)는 참 양성과 참 음성의 합을 전체 관측값의 수로 나누어 계산할 수 있다. 이 예제에서 정확도는 955를 1,000으로 나눈 값으로, 95.5%가 된다. 이러한 값은 전반적으로 우수한 분류 성능을 나타내지만, 양성 사례를 인식하거나 잘못된 양성 예측을 제어하는 모델의 능력을 독립적으로 보여주지는 못한다.

정밀도(Precision)는 양성으로 예측된 관측값 중 실제로 양성에 해당하는 관측값의 비율을 측정한다. 정밀도는 참 양성을 참 양성과 거짓 양성의 합으로 나누어 계산한다. 이 예제에서 정밀도는 85를 115로 나눈 값으로, 약 73.91%가 된다. 이러한 결과는 상대적으로 높은 전체 분류 정확도에도 불구하고 모델의 양성 예측 중 약 4분의 1이 잘못된 예측임을 나타낸다.

재현율(Recall)은 민감도(Sensitivity) 또는 참 양성률(True Positive Rate)이라고도 하며, 실제 양성 관측값 중 올바르게 식별된 관측값의 비율을 측정한다. 재현율은 참 양성을 참 양성과 거짓 음성의 합으로 나누어 계산한다. 이 예제에서 재현율은 85를 100으로 나눈 값으로, 85%가 된다. 이는 분류 모델이 실제 양성 관측값 중 15%를 식별하지 못한다는 것을 나타낸다.

특이도(Specificity)는 참 음성률(True Negative Rate)이라고도 하며, 실제 음성 관측값 중 올바르게 분류된 관측값의 비율을 측정한다. 특이도는 참 음성을 참 음성과 거짓 양성의 합으로 나누어 계산한다. 이 예제에서 특이도는 870을 900으로 나눈 값으로, 약 96.67%가 된다. 특이도는 불필요한 경보 또는 잘못된 불합격 판정을 최소화해야 하는 환경에서 특히 유용하다.

거짓 양성률(False Positive Rate)은 실제 음성 관측값 중 양성으로 잘못 분류된 관측값의 비율을 측정하며, 거짓 음성률(False Negative Rate)은 실제 양성 관측값 중 음성으로 잘못 분류된 관측값의 비율을 측정한다. 이러한 측정값은 각각 특이도와 민감도에 대해 상호 보완적인 관계를 가진다. 두 지표는 해당 실제 클래스를 기준으로 바람직하지 않은 분류 결과가 발생하는 빈도에 대한 직접적인 정보를 제공한다.

F1 점수(F1 Score)는 정밀도와 재현율을 조화 평균(Harmonic Mean)을 통해 결합하여 양성 클래스 인식 성능에 대한 균형 잡힌 측정값을 제공한다. 또한 참 양성의 두 배를 참 양성의 두 배와 거짓 양성 및 거짓 음성의 합으로 나누어 혼동 행렬 요소에서 직접 계산할 수 있다. 이 예제에서 F1 점수는 약 79.07%이며, 전체 정확도에 의해 가려진 성능상의 한계를 보여준다.

혼동 행렬 분석(Confusion Matrix Analysis)은 불균형 데이터 분포(Imbalanced Data Distribution) 환경에서 학습되거나 배포된 분류 모델을 평가할 때 특히 중요하다. 양성 관측값이 전체 데이터셋에서 매우 작은 비율을 차지하는 경우, 모델은 지속적으로 다수 클래스(Majority Class)를 예측함으로써 높은 정확도를 달성할 수 있다. 그러나 혼동 행렬은 많은 수의 참 음성과 매우 적거나 전혀 존재하지 않는 참 양성을 통해 이러한 동작을 즉시 드러낸다.

균형 정확도(Balanced Accuracy)는 이진 분류에서 민감도와 특이도의 산술 평균(Arithmetic Mean)을 계산함으로써 혼동 행렬에서 도출되는 대안적인 측정값을 제공한다. 일반적인 정확도와 달리 균형 정확도는 양성 클래스와 음성 클래스의 인식에 동일한 중요도를 부여한다. 이러한 특성은 소수 클래스(Minority Class)의 성능이 다수 클래스의 관측값에 의해 가려져서는 안 되는 분류 시스템을 평가할 때 유용하다.

K개의 상호 배타적인 범주를 포함하는 다중 클래스 분류(Multiclass Classification) 문제에서 혼동 행렬은 K×K 구조로 확장된다. 각각의 행렬 요소는 특정 실제 클래스에 속하는 관측값이 특정 예측 클래스로 할당된 횟수를 나타낸다. 대각선 요소(Diagonal Element)는 올바른 분류를 나타내며, 비대각선 요소(Off-Diagonal Element)는 서로 다른 범주 사이에서 발생한 잘못된 예측을 나타낸다.

다중 클래스 혼동 행렬(Multiclass Confusion Matrix)의 대각선 요소는 각 범주에서 올바르게 분류된 관측값의 수에 대한 정보를 제공한다. 주대각선(Main Diagonal)을 따라 관측값이 집중되는 현상은 일반적으로 효과적인 분류 성능을 나타낸다. 그러나 큰 클래스는 작은 클래스보다 자연스럽게 더 많은 관측값을 포함하므로, 정규화되지 않은 대각선 개수(Raw Diagonal Count)는 각 클래스의 실제 관측값 수와 비교하여 해석해야 한다.

비대각선 요소는 분류 오류 사이의 체계적인 관계에 대한 중요한 정보를 제공한다. 예를 들어 산업용 고장 진단 모델(Industrial Fault Diagnosis Model)은 베어링 마모(Bearing Wear)와 축 정렬 불량(Shaft Misalignment)이 유사한 진동 패턴(Vibration Pattern)을 생성하기 때문에 두 상태를 빈번하게 혼동할 수 있다. 이러한 반복적인 오분류(Misclassification)를 식별하면 특징 공학(Feature Engineering), 센서 선택(Sensor Selection), 데이터 수집(Data Collection), 어노테이션 품질(Annotation Quality), 모델 아키텍처(Model Architecture)를 개선하는 데 도움이 된다.

클래스별 평가 지표(Class-Specific Evaluation Metric)는 각 범주를 양성 클래스로 간주하고 나머지 모든 범주를 음성 클래스로 간주함으로써 다중 클래스 혼동 행렬에서 도출할 수 있다. 이러한 일대다 해석(One-versus-Rest Interpretation)은 개별 범주에 대한 정밀도, 재현율, 특이도, F1 점수의 계산을 가능하게 한다. 결과적으로 얻어지는 측정값은 집계된 성능 지표(Aggregated Performance Metric)에서 드러나지 않을 수 있는 클래스별 인식 능력의 차이를 보여준다.

정규화(Normalization)는 혼동 행렬의 원시 개수(Raw Count)를 비율로 변환하여 서로 다른 샘플 크기를 가진 범주 사이에서 더욱 의미 있는 비교를 가능하게 한다. 행 단위 정규화(Row-Wise Normalization)는 각 행렬 요소를 해당 실제 클래스의 전체 관측값 수로 나눈다. 결과적으로 대각선 값은 클래스별 재현율(Class-Specific Recall)에 대응하며, 비대각선 값은 다른 범주로 잘못 할당된 관측값의 비율을 나타낸다.

열 단위 정규화(Column-Wise Normalization)는 각 행렬 요소를 해당 예측 클래스에 할당된 전체 관측값 수로 나눈다. 결과적으로 대각선 값은 클래스별 정밀도(Class-Specific Precision)에 대응하며, 비대각선 값은 각 예측 범주 내에서 잘못된 예측이 어떻게 구성되는지를 보여준다. 반면 전체 정규화(Global Normalization)는 모든 행렬 요소를 전체 관측값 수로 나누어 각각의 결과를 전체 평가 데이터셋에 대한 비율로 표현한다.

다중 레이블 분류(Multilabel Classification)에서는 하나의 관측값이 동시에 여러 범주에 속할 수 있기 때문에 일반적인 다중 클래스 혼동 행렬만으로 모든 가능한 결과를 표현하기에는 충분하지 않다. 일반적인 접근 방식은 각 레이블에 대해 별도의 이진 혼동 행렬(Binary Confusion Matrix)을 구성하는 것이다. 각각의 행렬은 해당 레이블의 존재 여부와 관련된 참 양성, 참 음성, 거짓 양성, 거짓 음성을 독립적으로 기록한다.

다중 레이블 혼동 행렬(Multilabel Confusion Matrix)은 레이블별 성능 평가(Label-Specific Performance Evaluation)와 마이크로 평균(Micro Averaging), 매크로 평균(Macro Averaging), 가중 평균(Weighted Averaging)을 통한 집계를 지원한다. 마이크로 평균은 평가 지표를 계산하기 전에 모든 레이블의 분류 개수를 통합하며, 매크로 평균은 각 레이블에 대해 독립적으로 지표를 계산하고 동일한 중요도를 부여한다. 가중 평균은 레이블별 지원도(Label Support)를 반영하여 레이블 빈도가 상당히 다른 경우 대안적인 평가 관점을 제공한다.

혼동 행렬은 연속적인 모델 출력(Continuous Model Output)을 이산적인 클래스 예측(Discrete Class Prediction)으로 변환하는 데 사용되는 결정 임계값(Decision Threshold)의 직접적인 영향을 받는다. 양성 클래스 임계값을 낮추면 일반적으로 참 양성과 거짓 양성이 증가하며, 임계값을 높이면 일반적으로 참 음성과 거짓 음성이 증가한다. 따라서 혼동 행렬은 모델의 기저 판별 능력(Discrimination Capability) 전체를 표현하기보다는 특정 결정 임계값에서의 분류 성능을 설명한다.

여러 결정 임계값에 걸쳐 혼동 행렬을 구성하는 것은 수신자 조작 특성 곡선(Receiver Operating Characteristic Curve)과 정밀도-재현율 곡선(Precision-Recall Curve)의 기반을 제공한다. 각각의 임계값은 서로 다른 분류 결과의 조합을 생성하므로 평가자는 탐지 능력(Detection Capability)과 오경보 사이의 상충 관계(Trade-off)를 검토할 수 있다. 이러한 관계는 운영 제약조건(Operational Constraint), 허용 가능한 오류율(Acceptable Error Rate), 응용 분야별 성능 요구사항에 따른 임계값 최적화(Threshold Optimization)를 지원한다.

비용 민감형 평가(Cost-Sensitive Evaluation)는 개별 분류 결과에 서로 다른 비용을 할당함으로써 혼동 행렬 분석을 확장한다. 각각의 행렬 요소에 해당하는 운영적, 재정적 또는 안전 관련 비용을 곱하여 전체 의사결정 비용(Total Decision Cost)의 추정값을 생성할 수 있다. 이러한 접근 방식은 올바른 예측의 수에만 의존하는 대신, 실제적인 결과와 영향에 따라 분류 시스템을 평가할 수 있도록 한다.

순서형 분류(Ordinal Classification)에서는 실제 범주와 예측 범주 사이의 거리에 따라 혼동 행렬 요소를 해석할 수도 있다. 인접한 심각도 수준(Severity Level) 사이에서 발생하는 오류는 서로 멀리 떨어진 범주 사이에서 발생하는 오류보다 덜 심각할 수 있다. 순서형 관계(Ordinal Relationship)를 혼동 행렬 분석에 반영하면 거리 민감형 평가(Distance-Sensitive Evaluation)를 지원하고, 순서가 있는 의사결정 환경에서 분류 품질을 더욱 현실적으로 표현할 수 있다.

혼동 행렬 분석을 실제로 구현하려면 일관된 클래스 순서(Class Ordering), 신뢰할 수 있는 정답 레이블, 누락되거나 정의되지 않은 범주에 대한 적절한 처리가 필요하다. 사이킷런(Scikit-learn)과 같은 평가 라이브러리(Evaluation Library)는 이진, 다중 클래스, 다중 레이블 혼동 행렬을 구성하기 위한 표준화된 함수(Standardized Function)를 제공한다. 클래스 순서를 명시적으로 정의하면 서로 다른 데이터셋, 모델 버전(Model Version), 실험 조건(Experimental Condition)에 걸쳐 행렬 요소의 비교 가능성을 유지할 수 있다.

혼동 행렬의 결과는 항상 평가 데이터셋의 크기와 구성(Composition)을 함께 고려하여 해석해야 한다. 작은 샘플 크기(Sample Size)는 특히 희귀 범주(Rare Category)에 대해 불안정한 추정값(Unstable Estimate)을 생성할 수 있으며, 편향된 샘플링(Biased Sampling)은 분류 결과의 관측 빈도를 왜곡할 수 있다. 신뢰 구간(Confidence Interval), 반복 평가(Repeated Evaluation), 대표성 있는 테스트 데이터셋(Representative Test Dataset)은 혼동 행렬 측정값에서 도출된 결론의 신뢰성을 향상시킬 수 있다.

운영 환경(Production Environment)에서는 새롭게 수집된 관측값과 검증된 정답 레이블을 사용하여 혼동 행렬을 주기적으로 재구성할 수 있다. 서로 다른 운영 기간에 걸쳐 행렬을 비교하면 분류 동작의 변화, 새롭게 발생하는 오류 패턴, 데이터 드리프트(Data Drift) 또는 개념 드리프트(Concept Drift)에 의해 발생하는 잠재적인 성능 저하(Performance Degradation)를 식별할 수 있다. 클래스별 모니터링(Class-Specific Monitoring)은 중요 범주의 성능이 저하되더라도 전체 정확도가 안정적으로 유지되는 경우 특히 유용하다.

궁극적으로 혼동 행렬은 분류 평가(Classification Evaluation)와 벤치마킹(Benchmarking)의 구조적 기반으로 기능한다. 혼동 행렬은 개별 예측 결과를 집계된 성능 지표, 오류 분석(Error Analysis), 결정 임계값 최적화(Decision Threshold Optimization), 운영 비용 평가(Operational Cost Assessment)와 연결한다. 올바른 분류와 잘못된 분류를 모두 체계적으로 검토함으로써 엔지니어는 모델 동작(Model Behavior)을 더욱 깊이 이해하고, 보다 신뢰할 수 있으며 해석 가능하고 응용 분야 중심적인 평가 프레임워크(Application-Oriented Evaluation Framework)를 구축할 수 있다.

## 02.02 Accuracy Precision Recall F1 [w/Code]

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

![](images/image7.png){width="7.268055555555556in" height="7.268055555555556in"}

정확도(Accuracy), 정밀도(Precision), 재현율(Recall), F1 점수(F1 Score)는 기계학습(Machine Learning)과 인공지능(Artificial Intelligence)에서 분류 모델(Classification Model)을 평가하는 데 사용되는 기본적인 평가 지표(Evaluation Metric)이다. 이러한 지표는 예측 클래스 레이블(Predicted Class Label)과 실제 정답 레이블(Ground-Truth Label)을 비교하여 예측 품질의 서로 다른 측면을 정량화한다. 각각의 수학적 정의, 실질적인 해석, 한계를 이해하는 것은 신뢰할 수 있는 분류 평가 프레임워크(Classification Evaluation Framework)를 구축하는 데 필수적이다.

이러한 분류 지표의 수학적 기반은 예측 결과를 참 양성(True Positive), 참 음성(True Negative), 거짓 양성(False Positive), 거짓 음성(False Negative)으로 구성하는 혼동 행렬(Confusion Matrix)이다. 참 양성과 참 음성은 올바른 분류 결정을 나타내는 반면, 거짓 양성과 거짓 음성은 서로 다른 유형의 분류 오류(Classification Error)를 나타낸다. 각각의 평가 지표는 이러한 네 가지 기본 수량 사이의 특정 관계를 강조한다.

정확도(Accuracy)는 전체 평가 관측값 중 올바르게 분류된 관측값의 비율을 측정한다. 정확도는 Accuracy = (TP + TN) / (TP + TN + FP + FN)으로 계산되며, 여기서 TP, TN, FP, FN은 혼동 행렬의 네 가지 요소를 나타낸다. 정확도는 전체 분류 성능(Overall Classification Performance)에 대한 직관적인 측정값을 제공하며, 클래스 분포가 상대적으로 균형을 이루고 오류의 결과가 서로 유사한 경우에 특히 유용하다.

정확도의 주요 장점은 단순성과 해석 가능성(Interpretability)이다. 95%의 정확도는 평균적으로 평가된 관측값 100개 중 95개가 올바르게 분류되었음을 의미한다. 이러한 직관적인 해석으로 인해 정확도는 초기 모델 비교(Model Comparison), 벤치마크 보고(Benchmark Reporting), 실험 분석(Experimental Analysis)에 널리 사용되는 지표이다. 그러나 정확도는 서로 다른 유형의 분류 오류나 그에 따른 운영상의 결과를 구분하지 못한다.

기저 데이터셋(Underlying Dataset)이 상당한 클래스 불균형(Class Imbalance)을 나타내는 경우 정확도는 잘못된 해석을 유도할 수 있다. 10,000건의 거래 중 단 100건만 사기 거래인 사기 탐지 데이터셋(Fraud Detection Dataset)을 고려해 보자. 모든 거래를 정상 거래로 분류하는 모델은 어떠한 사기 거래도 식별하지 못하면서 99%의 정확도를 달성한다. 이러한 사례는 높은 전체 정확도가 중요한 소수 클래스(Minority Class)에 대한 효과적인 인식 능력을 반드시 의미하지는 않는다는 것을 보여준다.

균형 정확도(Balanced Accuracy)는 개별 클래스의 인식 성능에 동일한 중요도를 부여함으로써 일반적인 정확도의 일부 한계를 해결한다. 이진 분류(Binary Classification)에서 균형 정확도는 민감도(Sensitivity)와 특이도(Specificity)의 산술 평균(Arithmetic Mean)으로 계산된다. 다중 클래스 분류(Multiclass Classification)에서는 일반적으로 모든 클래스의 재현율에 대한 평균으로 계산된다. 이러한 접근 방식은 다수 클래스(Majority Class)의 관측값이 전체 성능 측정을 지배하는 것을 방지한다.

정밀도(Precision)는 양성으로 예측된 관측값 중 실제로 양성 클래스(Positive Class)에 속하는 관측값의 비율을 측정한다. 수학적 정의는 Precision = TP / (TP + FP)이다. 따라서 정밀도는 양성 클래스 탐지의 완전성보다는 양성 분류 결정(Positive Classification Decision)의 신뢰성을 평가한다. 높은 정밀도는 양성으로 분류된 전체 관측값 중 잘못된 양성 예측의 수가 상대적으로 적다는 것을 나타낸다.

정밀도는 거짓 양성 예측(False Positive Prediction)이 상당한 운영 비용(Operational Cost)을 발생시키는 응용 분야에서 특히 중요하다. 산업용 품질 검사(Industrial Quality Inspection)에서 정상 제품을 결함 제품으로 잘못 식별하면 불필요한 불합격률(Rejection Rate), 검사 작업량(Inspection Workload), 재료 낭비(Material Waste)가 증가할 수 있다. 높은 정밀도를 가진 분류 모델은 양성 예측의 신뢰성을 높이고 후속 개입의 타당성을 확보하는 데 도움이 된다.

재현율(Recall)은 실제 양성 관측값 중 분류 모델에 의해 올바르게 식별된 관측값의 비율을 측정한다. 수학적으로 Recall = TP / (TP + FN)으로 정의된다. 재현율은 민감도(Sensitivity) 또는 참 양성률(True Positive Rate)이라고도 한다. 양성 예측의 정확성을 평가하는 정밀도와 달리, 재현율은 전체 실제 양성 관측값에 대한 양성 클래스 인식의 완전성(Completeness)을 평가한다.

높은 재현율은 관련 양성 관측값을 놓치는 것이 심각한 결과를 초래할 수 있는 응용 분야에서 특히 중요하다. 의료 선별 검사(Medical Screening), 장비 고장 탐지(Equipment Failure Detection), 사이버 보안 모니터링(Cybersecurity Monitoring), 안전 필수 산업 검사(Safety-Critical Industrial Inspection)는 탐지되지 않은 양성 사례가 상당한 피해를 초래할 수 있기 때문에 재현율을 우선시하는 경우가 많다. 재현율이 충분하지 않은 모델은 양성 예측이 매우 정확하더라도 중요한 사건을 놓칠 수 있다.

정밀도와 재현율은 분류 성능에 대한 상호 보완적인 관점(Complementary Perspective)을 제공한다. 정밀도는 양성으로 예측된 관측값 중 얼마나 많은 관측값이 실제로 양성인지에 대한 질문에 답하며, 재현율은 실제 양성 관측값 중 얼마나 많은 관측값이 성공적으로 탐지되었는지에 대한 질문에 답한다. 모델은 의사결정 전략(Decision Strategy)과 예측 특성(Prediction Characteristic)에 따라 높은 정밀도와 낮은 재현율을 나타내거나, 높은 재현율과 낮은 정밀도를 나타낼 수 있다.

정밀도와 재현율 사이의 관계는 연속적인 예측 점수(Continuous Prediction Score)를 이산적인 클래스 할당(Discrete Class Assignment)으로 변환하는 데 사용되는 결정 임계값(Decision Threshold)의 영향을 크게 받는다. 양성 클래스 임계값을 낮추면 일반적으로 더 많은 양성 관측값을 식별하여 재현율이 증가하지만, 추가적인 음성 관측값이 양성으로 잘못 분류되면서 정밀도가 감소할 수 있다. 임계값을 높이면 일반적으로 반대 방향의 상충 관계(Trade-off)가 나타난다.

F1 점수(F1 Score)는 정밀도와 재현율을 조화 평균(Harmonic Mean)을 사용하여 하나의 평가 지표로 결합한다. 수학적 정의는 F1 = 2 × Precision × Recall / (Precision + Recall)이다. 산술 평균과 달리 조화 평균은 정밀도와 재현율 사이의 큰 차이에 불이익을 부여한다. 따라서 높은 F1 점수를 달성하려면 일반적으로 신뢰할 수 있는 양성 예측과 실제 양성 관측값에 대한 효과적인 인식 능력을 모두 확보해야 한다.

F1 점수는 F1 = 2TP / (2TP + FP + FN)이라는 수식을 사용하여 혼동 행렬에서 직접 계산할 수도 있다. 이러한 수식은 해당 지표가 참 음성을 제외하면서 참 양성, 거짓 양성, 거짓 음성을 명시적으로 고려한다는 것을 보여준다. 이러한 특성으로 인해 F1 점수는 양성 클래스 인식(Positive-Class Recognition)이 주요 평가 목적이며 음성 관측값이 데이터셋의 대부분을 차지하는 경우에 특히 유용하다.

실제 양성 관측값 100개와 실제 음성 관측값 900개를 포함하는 총 1,000개의 관측값으로 평가되는 이진 분류 모델을 고려해 보자. 모델이 80개의 참 양성, 850개의 참 음성, 50개의 거짓 양성, 20개의 거짓 음성을 생성한다고 가정한다. 이러한 혼동 행렬 값은 정확도, 정밀도, 재현율, F1 점수를 계산하고 각각의 서로 다른 해석을 검토하기 위한 일관된 수치적 기반(Numerical Foundation)을 제공한다.

이러한 값을 사용하면 정확도는 (80 + 850) / 1,000으로 계산되어 93%가 된다. 정밀도는 80 / (80 + 50)으로 계산되어 약 61.54%가 된다. 재현율은 80 / (80 + 20)으로 계산되어 80%가 된다. 이에 대응하는 F1 점수는 약 69.57%이며, 겉으로 보기에 높은 전체 정확도가 상당히 낮은 양성 클래스 인식 성능과 동시에 존재할 수 있음을 보여준다.

이러한 수치적 예제(Numerical Example)는 여러 분류 지표를 함께 검토해야 하는 이유를 보여준다. 정확도는 모델이 전체 데이터셋에 걸쳐 우수한 성능을 나타낸다는 것을 보여주는 반면, 정밀도는 양성 예측 중 상당한 비율이 잘못되었음을 나타낸다. 재현율은 모델이 대부분의 실제 양성 관측값을 탐지한다는 것을 보여주며, F1 점수는 양성 예측의 신뢰성과 양성 클래스 탐지의 완전성 사이의 균형을 요약한다.

F-베타 점수(F-beta Score)는 정밀도와 재현율의 상대적 중요성을 제어하는 가중치 매개변수(Weighting Parameter)를 도입하여 F1 점수를 확장한다. 수학적 정의는 F-beta = (1 + beta²) × Precision × Recall / (beta² × Precision + Recall)이다. 베타(Beta)가 1이면 일반적인 F1 점수와 동일해진다. 베타 값이 1보다 크면 재현율을 강조하며, 0과 1 사이의 값을 가지면 정밀도를 강조한다.

F2 점수(F2 Score)는 치명적인 결함 탐지(Critical Defect Detection) 또는 예비 선별 검사(Preliminary Screening)와 같이 정밀도보다 재현율이 중요한 경우에 일반적으로 고려된다. 반대로 F0.5 점수(F0.5 Score)는 정밀도를 강조하며, 거짓 양성 예측이 높은 비용이나 운영 중단을 초래하는 개입으로 이어지는 경우에 적합할 수 있다. 이러한 변형 지표는 정확도 또는 일반적인 F1 점수에만 의존하지 않고 서로 다른 운영 우선순위(Operational Priority)를 평가 목적에 반영할 수 있도록 한다.

다중 클래스 분류에서 정확도는 올바른 클래스에 할당된 관측값의 비율이라는 기본적인 정의를 유지한다. 그러나 정밀도, 재현율, F1 점수는 일대다 해석(One-versus-Rest Interpretation)을 채택함으로써 각 범주에 대해 독립적으로 계산할 수 있다. 각각의 클래스는 일시적으로 양성 클래스로 간주되며, 나머지 모든 범주는 음성 클래스로 처리된다. 이를 통해 상세한 클래스별 성능 분석(Class-Specific Performance Analysis)이 가능해진다.

매크로 평균(Macro Averaging)은 각 클래스에 대해 정밀도, 재현율 또는 F1 점수를 독립적으로 계산한 후 해당 값들의 산술 평균을 계산한다. 모든 클래스는 평가 데이터셋 내에서의 발생 빈도와 관계없이 동일한 중요도를 부여받는다. 매크로 평균은 드물게 발생하는 범주의 낮은 성능이 다수 클래스의 우수한 성능에 의해 완전히 가려질 수 없으므로 소수 클래스 인식이 중요한 경우에 특히 유용하다.

마이크로 평균(Micro Averaging)은 정밀도, 재현율 또는 F1 점수를 계산하기 전에 평가되는 모든 클래스의 참 양성, 거짓 양성, 거짓 음성을 집계한다. 이러한 접근 방식은 더 많은 관측값을 포함하는 클래스에 상대적으로 큰 영향력을 부여한다. 일반적인 단일 레이블 다중 클래스 분류(Single-Label Multiclass Classification)에서 모든 클래스가 포함되는 경우, 마이크로 평균 정밀도, 재현율, F1 점수는 수학적으로 전체 분류 정확도와 동일하다.

가중 평균(Weighted Averaging)은 클래스별 평가 지표를 계산하고 각 클래스에 해당하는 실제 관측값의 수에 따라 이를 결합한다. 이러한 관측값의 수는 일반적으로 클래스 지원도(Class Support)라고 한다. 가중 평균은 관측된 클래스 분포(Class Distribution)를 반영하는 종합적인 측정값을 제공하지만, 빈번하게 발생하는 범주의 높은 성능이 상대적으로 드문 클래스의 불충분한 인식 능력을 여전히 가릴 수 있다.

다중 레이블 분류(Multilabel Classification)에서는 정밀도, 재현율, F1 점수를 각 레이블에 대해 독립적으로 계산하거나 여러 레이블 및 개별 관측값에 걸쳐 집계할 수 있다. 샘플 기반 평균(Sample-Based Averaging)은 각 관측값에 대해 예측 레이블 집합(Predicted Label Set)과 실제 레이블 집합(Actual Label Set) 사이의 관계를 평가한 후 결과를 평균화한다. 이러한 접근 방식은 개별 레이블 할당에만 집중하는 대신 전체 다중 레이블 예측의 품질에 대한 정보를 제공한다.

분류 지표의 해석은 양성 클래스의 정의에도 영향을 받는다. 이진 분류에서 양성 클래스와 음성 클래스의 할당을 반대로 변경하면 정밀도, 재현율, F1 점수가 달라지지만 전체 정확도는 변경되지 않는다. 따라서 평가 보고서(Evaluation Report)는 양성 클래스를 명시적으로 식별해야 한다. 특히 선택된 범주가 결함, 비정상 상태(Abnormal Condition), 안전 관련 사건(Safety Event) 또는 기타 운영상 중요한 결과를 나타내는 경우에는 이러한 정의가 더욱 중요하다.

평가 지표의 분모(Denominator)가 0이 되는 경우에는 특별한 주의가 필요하다. 모델이 양성 예측을 전혀 생성하지 않으면 정밀도는 정의되지 않으며, 평가 데이터셋에 실제 양성 관측값이 존재하지 않으면 재현율은 정의되지 않는다. 평가 프레임워크는 설정에 따라 0, 결측값(Missing Value) 또는 경고(Warning)를 반환할 수 있다. 임의적인 수치 대체(Numerical Replacement)는 집계된 성능 측정값에 영향을 미칠 수 있으므로 이러한 사례는 명시적으로 문서화해야 한다.

분류 지표는 특정 클래스에 속하는 관측값의 비율을 나타내는 클래스 유병률(Class Prevalence)의 영향도 받는다. 모델의 민감도와 특이도가 일정하게 유지되더라도 양성 클래스의 발생 비율이 다른 환경에 모델을 배포하면 정밀도가 상당히 달라질 수 있다. 따라서 실제 배포 성능(Deployment Performance)을 추정하는 것이 목적이라면 평가 데이터셋은 현실적인 운영 조건(Operating Condition)을 반영해야 한다.

분류 평가의 실제 구현에는 일반적으로 사이킷런(Scikit-learn)과 같은 기계학습 라이브러리(Machine Learning Library)에서 제공하는 표준화된 함수(Standardized Function)가 사용된다. accuracy_score, precision_score, recall_score, f1_score 등의 함수는 실제 레이블과 예측 레이블을 사용하여 해당 평가 지표를 계산한다. 일관되고 재현 가능한 평가 결과를 확보하려면 양성 레이블, 평균화 방법(Averaging Method), 클래스 순서(Class Ordering), 미정의 값 처리(Undefined-Value Handling)를 적절하게 설정해야 한다.

신뢰할 수 있는 지표 보고(Metric Reporting)를 위해서는 개별 수치 값을 계산하는 것 이상의 작업이 필요하다. 평가 데이터셋은 학습 및 모델 선택 절차(Model Selection Procedure)로부터 독립적이어야 하며, 신뢰 구간(Confidence Interval)과 반복 실험(Repeated Experiment)은 통계적 불확실성(Statistical Uncertainty)을 정량화하는 데 도움이 된다. 또한 보고된 결과를 올바르게 해석하고 서로 다른 실험 사이에서 비교할 수 있도록 클래스 지원도, 결정 임계값, 데이터셋 버전(Dataset Version), 평균화 규칙(Averaging Convention)을 문서화해야 한다.

운영 분류 시스템(Production Classification System)에서는 신뢰할 수 있는 정답 레이블을 확보할 수 있을 때마다 정확도, 정밀도, 재현율, F1 점수를 모니터링해야 한다. 환경 조건(Environmental Condition), 클래스 분포, 센서 특성(Sensor Characteristic), 운영 프로세스(Operational Process)의 변화는 시간이 지남에 따라 분류 성능을 변화시킬 수 있다. 여러 상호 보완적인 지표를 모니터링하면 전체 정확도에만 의존할 때 발견되지 않을 수 있는 구체적인 성능 저하 패턴(Performance Degradation Pattern)을 식별할 수 있다.

궁극적으로 정확도, 정밀도, 재현율, F1 점수는 분류 평가(Classification Evaluation)와 벤치마킹(Benchmarking)을 위한 상호 보완적인 기반을 제공한다. 정확도는 전체적인 예측의 정확성을 나타내고, 정밀도는 양성 예측의 신뢰성을 측정하며, 재현율은 양성 클래스 탐지의 완전성을 측정하고, F1 점수는 이들 사이의 균형을 요약한다. 클래스 구조(Class Structure), 데이터 분포(Data Distribution), 오류의 결과(Error Consequence), 운영 목적(Operational Objective)에 따라 이러한 지표를 선택하고 해석하는 것은 신뢰할 수 있는 분류 시스템을 개발하는 데 필수적이다.

## 02.03 Specificity Sensitivity and FPR

![](images/image8.png){width="7.268055555555556in" height="7.268055555555556in"}

![](images/image9.png){width="7.268055555555556in" height="7.268055555555556in"}

특이도(Specificity), 민감도(Sensitivity), 거짓 양성률(False Positive Rate)은 모델이 양성 관측값과 음성 관측값을 얼마나 효과적으로 구분하는지를 나타내는 기본적인 분류 지표(Classification Metric)이다. 전체 정확도(Overall Accuracy)가 올바른 예측의 비율을 요약하는 반면, 이러한 지표는 탐지 능력(Detection Capability)과 오류 동작(Error Behavior)에 대한 클래스별 정보를 제공한다. 특히 서로 다른 분류 결과가 불균등한 운영상의 결과를 초래하는 응용 분야에서 중요하다.

특이도, 민감도, 거짓 양성률의 수학적 기반은 이진 혼동 행렬(Binary Confusion Matrix)이다. 이 행렬은 분류 결과를 참 양성(True Positive, TP), 참 음성(True Negative, TN), 거짓 양성(False Positive, FP), 거짓 음성(False Negative, FN)으로 구성한다. 각각의 지표는 이러한 수량 사이의 특정 관계를 검토함으로써 평가자가 성공적인 양성 클래스 탐지(Positive-Class Detection), 성공적인 음성 클래스 인식(Negative-Class Recognition), 잘못된 양성 예측을 구분할 수 있도록 한다.

민감도(Sensitivity)는 실제 양성 관측값 중 분류 모델(Classification Model)에 의해 올바르게 식별된 관측값의 비율을 측정한다. 수학적으로 Sensitivity = TP / (TP + FN)으로 정의된다. 민감도는 재현율(Recall) 또는 참 양성률(True Positive Rate, TPR)이라고도 한다. 민감도가 1에 가까울수록 모델이 거의 모든 실제 양성 관측값을 성공적으로 탐지한다는 것을 나타내며, 낮은 값은 많은 관련 양성 사례가 탐지되지 않고 남아 있음을 의미한다.

민감도는 양성 관측값을 인식하지 못하는 것이 상당한 운영상 또는 안전상의 결과를 초래할 수 있는 경우에 특히 중요하다. 대표적인 응용 분야로는 의료 선별 검사(Medical Screening), 산업용 결함 탐지(Industrial Defect Detection), 장비 고장 예측(Equipment Failure Prediction), 사이버 보안 모니터링(Cybersecurity Monitoring), 로봇 안전 시스템(Robotic Safety System)이 있다. 이러한 환경에서 거짓 음성은 더욱 심각한 결과가 발생할 때까지 위험하거나 바람직하지 않은 상태가 식별되지 않도록 할 수 있다.

결함이 있는 제조 부품을 식별하는 산업용 검사 시스템(Industrial Inspection System)을 고려해 보자. 평가 데이터셋(Evaluation Dataset)에 200개의 결함 부품이 포함되어 있으며 분류 모델이 이 중 190개를 올바르게 식별한다면, 민감도는 190을 200으로 나눈 값으로 95%가 된다. 나머지 10개의 결함 부품은 거짓 음성에 해당하며, 실제 결함 제품의 5%가 탐지되지 않았음을 나타낸다.

많은 응용 분야에서 높은 민감도가 바람직하지만, 민감도만으로는 분류 성능(Classification Performance)을 충분히 표현할 수 없다. 모든 관측값을 양성으로 분류하는 모델은 실제 양성 관측값이 존재하는 경우 완벽한 민감도를 달성한다. 그러나 이러한 모델은 정상 관측값(Normal Observation)과 비정상 관측값(Abnormal Observation)을 구분할 수 없으며, 허용할 수 없는 수준의 오경보(False Alarm) 또는 불필요한 개입(Unnecessary Intervention)을 발생시킬 수 있다.

특이도(Specificity)는 실제 음성 관측값 중 분류 모델에 의해 올바르게 식별된 관측값의 비율을 측정한다. 수학적 정의는 Specificity = TN / (TN + FP)이다. 특이도는 참 음성률(True Negative Rate, TNR)이라고도 한다. 높은 특이도는 모델이 음성 관측값을 효과적으로 인식하고, 이를 양성 클래스로 잘못 할당하는 것을 방지한다는 것을 나타낸다.

특이도는 잘못된 양성 예측이 상당한 운영 비용(Operational Cost)을 발생시키는 응용 분야에서 특히 중요하다. 제조 검사(Manufacturing Inspection)에서 정상적인 부품을 결함 부품으로 잘못 식별하면 재료 낭비(Material Waste), 생산 지연(Production Delay), 불필요한 수동 검사(Manual Inspection)가 증가할 수 있다. 마찬가지로 장비 모니터링 시스템(Equipment Monitoring System)에서 과도한 오경보는 정상적인 운영을 방해하고 자동화된 의사결정 프로세스(Automated Decision-Making Process)에 대한 신뢰를 저하시킬 수 있다.

산업용 분류 시스템이 800개의 정상 부품을 평가하고, 이 중 760개를 정상으로 올바르게 식별한다고 가정해 보자. 특이도는 760을 800으로 나눈 값으로 계산되며, 95%가 된다. 나머지 40개의 정상 부품은 결함이 있는 것으로 잘못 분류된다. 이러한 거짓 양성 결과는 음성 관측값이 빈번하게 발생하는 환경에서는 상대적으로 높은 특이도를 달성하더라도 상당한 운영 작업량(Operational Workload)이 발생할 수 있음을 보여준다.

거짓 양성률(False Positive Rate, FPR)은 실제 음성 관측값 중 양성으로 잘못 분류된 관측값의 비율을 측정한다. 수학적으로 FPR = FP / (FP + TN)으로 정의된다. 전체 양성 예측 관측값을 기준으로 잘못된 양성 예측의 영향을 평가하는 정밀도(Precision)와 달리, 거짓 양성률은 전체 실제 음성 관측값의 모집단(Population)을 기준으로 잘못된 양성 예측을 평가한다.

특이도와 거짓 양성률은 FPR = 1 − Specificity로 표현되는 직접적인 상호 보완 관계(Complementary Relationship)를 가진다. 마찬가지로 특이도는 Specificity = 1 − FPR로 계산할 수 있다. 따라서 98%의 특이도를 가진 분류 모델은 2%의 거짓 양성률을 가진다. 이러한 두 지표는 성공적인 인식과 잘못된 탐지라는 상호 보완적인 관점에서 동일한 음성 클래스 분류 동작(Negative-Class Classification Behavior)을 설명한다.

거짓 음성률(False Negative Rate, FNR)은 음성으로 잘못 분류된 실제 양성 관측값에 대한 대응 측정값을 제공한다. 수학적 정의는 FNR = FN / (FN + TP)이다. 거짓 음성률은 민감도와 상호 보완적인 관계를 가지며, FNR = 1 − Sensitivity의 관계를 따른다. 이러한 관계는 클래스별 분류 성공과 실패를 분석하기 위한 일관된 수학적 프레임워크(Mathematical Framework)를 확립한다.

민감도와 특이도는 서로 다른 기준 모집단(Reference Population)을 사용하여 분류 성능을 평가한다. 민감도는 실제 양성 관측값을 분모(Denominator)로 사용하며, 특이도는 실제 음성 관측값을 분모로 사용한다. 이러한 차이는 평가자가 양성 클래스 탐지와 음성 클래스 인식을 독립적으로 검토할 수 있도록 하며, 어느 한 클래스의 상대적인 빈도(Relative Frequency)가 해당 지표의 수학적 계산을 직접적으로 지배하는 것을 방지한다.

실제 양성 관측값 500개와 실제 음성 관측값 9,500개를 포함하는 총 10,000개의 관측값으로 평가되는 이진 분류 모델(Binary Classification Model)을 고려해 보자. 모델이 450개의 양성 관측값과 9,215개의 음성 관측값을 올바르게 식별한다고 가정한다. 결과적으로 혼동 행렬은 450개의 참 양성, 9,215개의 참 음성, 285개의 거짓 양성, 50개의 거짓 음성으로 구성되며, 종합적인 클래스별 평가(Class-Specific Evaluation)의 기반을 제공한다.

이러한 혼동 행렬 값을 사용하면 민감도는 450을 500으로 나눈 값으로 90%가 된다. 특이도는 9,215를 9,500으로 나눈 값으로 97%가 된다. 거짓 양성률은 3%이며, 거짓 음성률은 10%이다. 모델이 상대적으로 우수한 성능을 달성하더라도 여전히 50개의 실제 양성 관측값을 놓치고, 285개의 잘못된 양성 예측을 생성한다.

이러한 수치적 예제(Numerical Example)는 분류 비율(Classification Rate)을 절대 관측값 수(Absolute Observation Count)와 함께 해석하는 것이 중요하다는 것을 보여준다. 3%의 거짓 양성률은 상대적으로 작아 보일 수 있지만, 음성 관측값의 수가 양성 관측값보다 상당히 많기 때문에 285개의 오경보를 발생시킨다. 대규모 운영 환경(Large-Scale Production Environment)에서는 매우 낮은 오류율(Error Rate)이라도 수백만 개의 관측값에 적용될 경우 상당한 운영 비용을 발생시킬 수 있다.

민감도와 특이도는 실제 클래스 소속 여부(Actual Class Membership)를 조건으로 계산되기 때문에 일반적으로 정확도와 정밀도보다 클래스 발생 비율(Class Prevalence)의 직접적인 영향을 적게 받는다. 조건부 예측 동작(Conditional Prediction Behavior)이 변경되지 않는다면, 양성 클래스의 발생 비율 변화는 수학적으로 이러한 비율을 변경하지 않는다. 그러나 모집단 특성(Population Characteristic)이나 환경 조건(Environmental Condition)의 변화는 실제 배포 환경에서 관측되는 지표 값에 여전히 영향을 미칠 수 있다.

따라서 불균형 분류 시스템(Imbalanced Classification System)을 평가할 때 정밀도와 거짓 양성률을 신중하게 구분해야 한다. 실제 양성 관측값이 극히 드문 경우, 모델은 매우 낮은 거짓 양성률을 달성하면서도 상대적으로 낮은 정밀도를 나타낼 수 있다. 정밀도는 모델의 클래스별 오류율(Class-Specific Error Rate)과 양성 관측값의 발생 비율 모두에 의존하므로, 기저 클래스 분포(Underlying Class Distribution)의 변화에 특히 민감하다.

결정 임계값(Decision Threshold)은 민감도, 특이도, 거짓 양성률을 결정하는 데 핵심적인 역할을 한다. 분류 모델은 즉각적인 이산적 결정(Discrete Decision) 대신 연속적인 예측 점수(Continuous Prediction Score) 또는 추정 확률(Estimated Probability)을 생성하는 경우가 많다. 결정 임계값은 이러한 출력을 양성 또는 음성 클래스 할당(Class Assignment)으로 변환하여 해당 분류 지표를 계산할 수 있는 특정 운영 지점(Operating Point)을 설정한다.

양성 클래스의 결정 임계값을 낮추면 더 많은 관측값이 양성으로 분류되기 때문에 일반적으로 민감도가 증가한다. 그러나 이러한 조정은 거짓 양성률을 증가시키고 특이도를 감소시키는 경향도 있다. 임계값을 높이면 일반적으로 반대 방향의 동작이 발생하여 오경보가 감소하고 특이도가 증가하는 반면, 더 많은 실제 양성 관측값이 탐지되지 않고 남게 되어 민감도가 감소할 수 있다.

민감도와 거짓 양성률 사이의 관계는 수신자 조작 특성 분석(Receiver Operating Characteristic Analysis, ROC Analysis)의 수학적 기반을 형성한다. ROC 곡선(ROC Curve)은 서로 다른 결정 임계값에 걸쳐 거짓 양성률에 대한 참 양성률을 표현한다. 각각의 지점은 특정 운영 구성(Operating Configuration)에 대응하며, 평가자가 양성 클래스 탐지 능력과 잘못된 양성 예측 사이의 상충 관계(Trade-off)를 검토할 수 있도록 한다.

이상적인 분류 모델(Ideal Classification Model)은 민감도 1과 거짓 양성률 0을 달성하며, 이는 완벽한 양성 클래스 탐지와 완벽한 음성 클래스 인식에 해당한다. 실제 환경의 모델은 일반적으로 양성 관측값과 음성 관측값 사이에서 불완전한 분리(Imperfect Separation)를 나타낸다. ROC 분석은 이러한 분리 특성을 검토하고 여러 운영 임계값(Operating Threshold)에 걸쳐 분류 모델을 비교하기 위한 체계적인 메커니즘을 제공한다.

수신자 조작 특성 곡선 아래 면적(Area Under the Receiver Operating Characteristic Curve, ROC-AUC)은 여러 결정 임계값에 걸쳐 양성 관측값과 음성 관측값을 구분하는 모델의 능력을 요약한다. 그러나 높은 ROC-AUC 값이 특정 운영 임계값에서 만족스러운 민감도 또는 특이도를 반드시 보장하는 것은 아니다. 따라서 실제 평가에서는 임계값 독립적 판별 측정값(Threshold-Independent Discrimination Measurement)뿐만 아니라 실제 운영 지점도 함께 검토해야 한다.

유덴 J 통계량(Youden\'s J Statistic)은 민감도와 특이도를 결합한 측정값을 제공하며, 후보 분류 임계값(Candidate Classification Threshold)을 식별하는 데 자주 사용된다. 수학적으로 J = Sensitivity + Specificity − 1로 정의되며, 이는 TPR − FPR과 동일하다. 이러한 통계량을 최대화하면 성공적인 양성 클래스 탐지와 거짓 양성률 사이의 차이를 최대화하는 운영 지점을 식별할 수 있다.

균형 정확도(Balanced Accuracy)는 민감도와 특이도에서 도출되는 또 다른 결합 평가 지표(Combined Evaluation Metric)를 제공한다. 이진 분류에서는 Balanced Accuracy = (Sensitivity + Specificity) / 2로 계산된다. 이러한 수식은 양성 클래스 탐지와 음성 클래스 인식에 동일한 중요도를 부여하므로, 일반적인 정확도가 다수 클래스(Majority Class)에 속하는 관측값에 의해 지배될 수 있는 경우에 특히 유용하다.

적절한 운영 임계값의 선택은 궁극적으로 수학적 최적화 기준(Mathematical Optimization Criterion)에만 의존하기보다는 응용 분야별 요구사항(Application-Specific Requirement)을 반영해야 한다. 안전 필수 응용 분야(Safety-Critical Application)는 최소 허용 민감도(Minimum Acceptable Sensitivity)를 설정할 수 있으며, 자동화 제조 시스템(Automated Manufacturing System)은 최대 허용 거짓 양성률(Maximum Allowable False Positive Rate)을 설정할 수 있다. 이때 임계값 선택은 여러 성능 목적(Performance Objective)을 포함하는 제약 최적화 문제(Constrained Optimization Problem)가 된다.

다중 클래스 분류(Multiclass Classification)에서는 일대다 해석(One-versus-Rest Interpretation)을 사용하여 각 범주에 대한 민감도, 특이도, 거짓 양성률을 독립적으로 계산할 수 있다. 선택된 각각의 범주는 양성 클래스로 처리되며, 나머지 모든 범주는 음성 클래스로 처리된다. 이러한 접근 방식은 클래스별 인식 능력(Class-Specific Recognition Capability)에 대한 상세한 평가를 가능하게 하며, 과도한 오경보 또는 탐지 누락(Missed Detection)과 관련된 범주를 식별한다.

다중 레이블 분류(Multilabel Classification)는 개별 레이블에 대한 독립적인 이진 혼동 행렬을 구성함으로써 이러한 평가 원리를 확장한다. 민감도는 각각의 실제 레이블이 얼마나 효과적으로 탐지되는지를 측정하며, 특이도는 해당 레이블의 부재가 얼마나 효과적으로 인식되는지를 측정한다. 거짓 양성률은 빈번하게 잘못 할당되는 레이블을 식별하여 여러 범주를 포함하는 복잡한 관측값에 대한 예측 동작(Prediction Behavior)의 상세한 분석을 지원한다.

민감도와 특이도를 신뢰성 있게 추정하려면 충분한 수의 실제 양성 및 음성 관측값을 포함하는 대표성 있는 평가 데이터셋(Representative Evaluation Dataset)이 필요하다. 작은 샘플 크기(Sample Size)는 특히 양성 사건이 드물게 발생하는 경우 불안정한 추정값(Unstable Estimate)을 생성할 수 있다. 이항 비율(Binomial Proportion) 또는 적절한 재표본 추출 절차(Resampling Procedure)를 기반으로 하는 신뢰 구간(Confidence Interval)은 통계적 불확실성(Statistical Uncertainty)을 정량화하고 제한적인 평가 결과에 대한 과도한 확신을 방지하는 데 도움이 된다.

이러한 지표의 분모가 0이 되는 경우에는 특별한 주의가 필요하다. 평가 데이터셋에 실제 양성 관측값이 존재하지 않으면 민감도는 정의되지 않으며, 실제 음성 관측값이 존재하지 않으면 특이도와 거짓 양성률은 정의되지 않는다. 평가 프레임워크(Evaluation Framework)는 정의되지 않은 측정값(Undefined Measurement)을 잠재적으로 잘못된 해석을 유도할 수 있는 수치 값으로 조용히 대체하기보다는 이러한 조건을 명시적으로 문서화해야 한다.

운영 환경(Production Environment)에서는 검증된 정답 레이블(Ground-Truth Label)을 확보할 수 있을 때마다 민감도, 특이도, 거짓 양성률을 모니터링해야 한다. 센서 특성(Sensor Characteristic), 환경 조건, 제조 프로세스(Manufacturing Process), 데이터 분포(Data Distribution)의 변화는 클래스별 인식 성능을 변화시킬 수 있다. 지속적인 모니터링(Continuous Monitoring)은 새롭게 발생하는 탐지 실패(Detection Failure)와 증가하는 오경보 빈도(False Alarm Frequency)가 심각한 운영 문제로 발전하기 전에 이를 식별하는 데 도움이 된다.

궁극적으로 특이도, 민감도, 거짓 양성률은 전체 정확도를 넘어 분류 동작(Classification Behavior)을 이해하기 위한 상호 보완적인 기반을 제공한다. 민감도는 양성 클래스 탐지 능력을 나타내고, 특이도는 음성 클래스 인식 능력을 나타내며, 거짓 양성률은 잘못된 양성 결정을 정량화한다. 이러한 지표의 체계적인 해석은 ROC 분석, 임계값 최적화(Threshold Optimization), 비용 민감형 평가(Cost-Sensitive Evaluation), 신뢰할 수 있는 분류 시스템(Reliable Classification System)의 개발을 지원한다.

## 02.04 ROC AUC and PR AUC [w/Code]

![](images/image10.png){width="7.268055555555556in" height="7.268055555555556in"}

![](images/image11.png){width="7.268055555555556in" height="7.268055555555556in"}

수신자 조작 특성 곡선 아래 면적(Receiver Operating Characteristic Area Under the Curve, ROC-AUC)과 정밀도-재현율 곡선 아래 면적(Precision-Recall Area Under the Curve, PR-AUC)은 여러 결정 임계값(Decision Threshold)에 걸쳐 분류 모델(Classification Model)의 판별 능력(Discrimination Capability)을 평가하는 데 사용되는 기본적인 평가 지표(Evaluation Metric)이다. 특정 운영 지점(Operating Point)에서 계산되는 정확도(Accuracy), 정밀도(Precision), 재현율(Recall), F1 점수(F1 Score)와 달리, 이러한 지표는 사전에 결정된 분류 임계값 없이도 모델 성능에 대한 보다 포괄적인 정보를 제공한다.

분류 모델은 특정 관측값이 특정 클래스에 속할 가능성을 나타내는 연속적인 예측 점수(Continuous Prediction Score) 또는 추정 확률(Estimated Probability)을 생성하는 경우가 많다. 결정 임계값은 이러한 연속적인 출력을 이산적인 분류 결정(Discrete Classification Decision)으로 변환한다. 임계값을 변경하면 참 양성(True Positive), 참 음성(True Negative), 거짓 양성(False Positive), 거짓 음성(False Negative)의 수가 달라지며, 이에 따라 서로 다른 분류 성능 지표(Classification Performance Metric)의 조합이 생성된다.

수신자 조작 특성 분석(Receiver Operating Characteristic Analysis, ROC Analysis)은 서로 다른 결정 임계값에 걸쳐 참 양성률(True Positive Rate)과 거짓 양성률(False Positive Rate) 사이의 관계를 검토한다. 민감도(Sensitivity) 또는 재현율이라고도 하는 참 양성률은 실제 양성 관측값 중 올바르게 식별된 관측값의 비율을 측정한다. 거짓 양성률은 실제 음성 관측값 중 모델에 의해 양성으로 잘못 분류된 관측값의 비율을 측정한다.

ROC 분석의 수학적 기반은 이진 혼동 행렬(Binary Confusion Matrix)에서 도출된다. 참 양성률은 TPR = TP / (TP + FN)으로 계산되며, 거짓 양성률은 FPR = FP / (FP + TN)으로 계산된다. 각각의 결정 임계값은 이에 대응하는 TPR과 FPR 값의 쌍을 생성하며, 이는 성공적인 양성 클래스 탐지(Positive-Class Detection)와 잘못된 양성 예측(Incorrect Positive Prediction) 사이의 특정 균형을 나타낸다.

ROC 곡선(ROC Curve)은 가로축(Horizontal Axis)에 거짓 양성률을 표현하고, 세로축(Vertical Axis)에 참 양성률을 표현한다. 분류 임계값이 충분히 높으면 모든 관측값이 음성으로 분류되어 원점(Origin)에 해당하는 지점이 생성된다. 임계값이 감소함에 따라 추가적인 관측값이 양성으로 분류되며, 모든 관측값이 양성으로 분류되는 시점에는 두 비율이 모두 1에 도달한다.

이상적인 분류 모델(Ideal Classification Model)은 양성 관측값과 음성 관측값 사이에서 완전한 분리(Complete Separation)를 달성한다. 이러한 모델은 거짓 양성률을 0으로 유지하면서 참 양성률 1에 도달할 수 있다. 반면 실제 클래스 소속 여부와 독립적으로 점수를 생성하는 분류기는 기댓값의 관점에서 대각선 기준선(Diagonal Reference Line)을 따르는 ROC 곡선을 생성하며, 이는 무작위 순위화(Random Ranking)와 동일한 판별 성능을 나타낸다.

ROC-AUC라고 일반적으로 불리는 ROC 곡선 아래 면적(Area Under the ROC Curve)은 분류 모델의 판별 성능(Discrimination Performance)을 하나의 수치 값으로 요약한다. ROC-AUC의 범위는 0에서 1까지이며, 1은 완벽한 판별 능력을 나타내고 0.5는 무작위 순위화와 동일한 판별 능력을 나타낸다. 0.5보다 작은 값은 양성 관측값이 음성 관측값보다 낮은 점수를 부여받는 경향이 있음을 나타낸다.

ROC-AUC는 중요한 확률적 해석(Probabilistic Interpretation)도 제공한다. 이는 무작위로 선택된 양성 관측값이 무작위로 선택된 음성 관측값보다 높은 예측 점수를 부여받을 확률을 나타내며, 동일한 점수(Tied Score)에 대해서는 절반의 가중치를 부여한다. 이러한 해석은 ROC-AUC가 예측 확률의 수치적 정확성보다는 분류 모델의 순위화 능력(Ranking Capability)을 주로 평가한다는 것을 보여준다.

정상 제조 부품과 결함 제조 부품을 나타내는 관측값에 예측 점수를 할당하는 이진 분류 모델(Binary Classification Model)을 고려해 보자. 결함 부품이 정상 부품보다 일관되게 높은 점수를 부여받는다면 모델은 높은 ROC-AUC 값을 달성한다. 그러나 점수 분포(Score Distribution)가 서로 중첩되면 일부 정상 부품이 실제 결함 부품보다 높은 점수를 부여받기 때문에 순위화 성능(Ranking Performance)이 저하된다.

ROC-AUC는 고정된 결정 임계값(Fixed Decision Threshold)과 독립적으로 분류 모델을 비교하는 데 특히 유용하다. 두 모델이 0.5의 임계값에서 동일한 분류 정확도를 달성하더라도 다른 임계값에서는 상당히 다른 판별 능력을 나타낼 수 있다. ROC-AUC는 사용 가능한 점수 범위(Score Range) 전체에 걸쳐 양성 관측값과 음성 관측값의 상대적 순서(Relative Ordering)를 검토함으로써 더욱 포괄적인 평가 관점을 제공한다.

그러나 ROC-AUC는 확률 보정(Probability Calibration)을 직접적으로 측정하지 않는다. 모델은 우수한 ROC-AUC를 달성하면서도 지나치게 높은 신뢰도(Overconfidence) 또는 지나치게 낮은 신뢰도(Underconfidence)를 가진 확률 추정값을 생성할 수 있다. 예측 점수에 대한 모든 엄격한 단조 증가 변환(Strictly Increasing Transformation)은 상대적 순서를 유지하므로 ROC-AUC도 유지한다. 따라서 예측 확률을 위험 추정(Risk Estimation) 또는 의사결정(Decision-Making)에 사용하는 경우에는 보정 지표(Calibration Metric)를 별도로 검토해야 한다.

정밀도-재현율 분석(Precision-Recall Analysis, PR Analysis)은 여러 결정 임계값에 걸쳐 분류 성능을 평가하기 위한 대안적인 접근 방식을 제공한다. PR 분석은 참 양성률과 거짓 양성률 사이의 관계를 검토하는 대신 정밀도와 재현율 사이의 관계를 검토한다. 이러한 접근 방식은 양성 예측의 신뢰성(Positive Prediction Reliability)과 양성 클래스 탐지의 완전성(Positive-Class Detection Completeness)을 강조한다.

정밀도는 수학적으로 Precision = TP / (TP + FP)로 정의되며, 재현율은 Recall = TP / (TP + FN)으로 정의된다. 정밀도는 양성으로 예측된 관측값 중 실제로 양성인 관측값의 비율을 측정하는 반면, 재현율은 실제 양성 관측값 중 성공적으로 탐지된 관측값의 비율을 측정한다. 두 지표는 양성 클래스 인식(Positive-Class Recognition)의 효과에 대한 상호 보완적인 정보를 제공한다.

정밀도-재현율 곡선(Precision-Recall Curve, PR Curve)은 가로축에 재현율을 표현하고, 세로축에 정밀도를 표현한다. 각각의 지점은 특정 분류 임계값에 대응한다. 임계값이 감소하면 추가적인 관측값이 양성으로 분류되기 때문에 일반적으로 재현율이 증가한다. 정밀도는 추가적인 예측에 포함되는 실제 양성 관측값과 음성 관측값의 비율에 따라 증가하거나 감소할 수 있다.

PR-AUC라고 일반적으로 불리는 정밀도-재현율 곡선 아래 면적(Area Under the Precision-Recall Curve)은 여러 분류 임계값에 걸쳐 정밀도와 재현율 사이의 관계를 요약한다. 높은 PR-AUC는 모델이 상당한 비율의 실제 양성 관측값을 탐지하면서도 일반적으로 신뢰할 수 있는 양성 예측을 유지할 수 있음을 나타낸다. 이러한 특성으로 인해 PR-AUC는 양성 클래스 인식이 주요 평가 목적(Evaluation Objective)인 경우에 특히 유용하다.

ROC 분석과 달리 정밀도-재현율 분석의 기준 성능 수준(Baseline Performance Level)은 양성 클래스 발생 비율(Positive-Class Prevalence)에 의존한다. 무작위 순위화를 생성하는 분류기의 경우, 모집단 수준의 정밀도 기준선(Population-Level Precision Baseline)은 데이터셋에 포함된 실제 양성 관측값의 비율에 대응한다. 양성 관측값이 데이터셋의 1%를 차지한다면 해당 무작위 정밀도 기준선(Random Precision Baseline)은 0.5가 아닌 0.01이 된다.

정밀도-재현율 분석이 클래스 발생 비율에 의존한다는 특성은 불균형 분류 문제(Imbalanced Classification Problem)를 평가할 때 특히 중요하다. 사기 탐지(Fraud Detection), 산업용 결함 검사(Industrial Defect Inspection), 사이버 보안 모니터링(Cybersecurity Monitoring), 예지 보전(Predictive Maintenance)과 같은 응용 분야는 음성 관측값보다 훨씬 적은 수의 양성 관측값을 포함하는 경우가 많다. 이러한 조건에서 PR-AUC는 실제적인 양성 클래스 탐지 성능에 대해 더욱 유용한 통찰력을 제공할 수 있다.

실제 양성 관측값 1,000개와 실제 음성 관측값 99,000개를 포함하는 총 100,000개의 관측값으로 구성된 평가 데이터셋(Evaluation Dataset)을 고려해 보자. 분류 모델이 선택된 임계값에서 90%의 참 양성률과 1%의 거짓 양성률을 달성한다고 가정한다. 결과적으로 혼동 행렬은 900개의 참 양성, 990개의 거짓 양성, 98,010개의 참 음성, 100개의 거짓 음성으로 구성된다.

이에 대응하는 ROC 운영 지점(ROC Operating Point)은 양호해 보이지만, 정밀도는 900을 1,890으로 나눈 값으로 약 47.62%가 된다. 이는 상대적으로 낮은 거짓 양성률에도 불구하고 양성 예측의 절반 이상이 잘못되었음을 의미한다. 이러한 예제는 양성 관측값이 드물게 발생하는 경우 ROC 기반 측정값(ROC-Based Measurement)을 정밀도-재현율 분석으로 보완해야 하는 이유를 보여준다.

ROC 분석과 정밀도-재현율 분석 사이의 수학적 관계(Mathematical Relationship)는 p로 표시되는 양성 클래스 발생 비율을 사용하여 표현할 수 있다. 정밀도는 Precision = (TPR × p) / ((TPR × p) + (FPR × (1 − p)))이며, 재현율은 TPR과 동일하다. 이러한 관계는 동일한 참 양성률과 거짓 양성률이라도 기저 양성 관측값의 발생 비율이 변화하면 상당히 다른 정밀도 값을 생성할 수 있음을 보여준다.

ROC-AUC는 기저 비율이 실제 클래스 소속 여부를 조건으로 계산되기 때문에 일반적으로 클래스 발생 비율의 직접적인 영향을 상대적으로 적게 받는다. 그러나 PR-AUC는 정밀도가 양성 관측값과 음성 관측값의 상대적인 수에 의존하기 때문에 발생 비율에 민감하다. 따라서 클래스 분포(Class Distribution)가 상당히 다른 데이터셋 사이에서 PR-AUC를 비교하려면 신중한 해석과 적절한 맥락 정보(Contextual Information)가 필요하다.

ROC-AUC의 수치적 계산(Numerical Calculation)은 일반적으로 사다리꼴 공식(Trapezoidal Rule)을 사용하여 경험적 ROC 곡선(Empirical ROC Curve)을 적분하는 과정을 포함한다. 이러한 방법은 연속적인 운영 지점 사이의 연결 구간을 선형으로 처리하여 면적을 추정한다. 표준적인 경험적 ROC 구성 방법과 동일한 예측 점수에 대한 적절한 처리가 사용되는 경우, 결과적으로 얻어지는 측정값은 ROC-AUC의 순위 기반 해석(Ranking-Based Interpretation)과 동일하다.

PR-AUC 계산에서는 서로 다른 적분 규칙(Integration Convention)이 서로 다른 수치 결과를 생성할 수 있기 때문에 추가적인 주의가 필요하다. 사다리꼴 적분(Trapezoidal Integration)은 연속적인 지점 사이에서 선형 보간(Linear Interpolation)을 사용하여 정밀도-재현율 곡선 아래의 면적을 추정한다. 그러나 정밀도가 재현율에 따라 반드시 선형적으로 변화하는 것은 아니므로, 이러한 보간 방법은 특정 평가 시나리오에서 낙관적인 추정값(Optimistic Estimate)을 생성할 수 있다.

평균 정밀도(Average Precision, AP)는 정밀도-재현율 성능에 대한 대안적인 요약 지표를 제공한다. 평균 정밀도는 정밀도 값의 가중 합(Weighted Sum)을 계산하며, 각각의 가중치는 연속적인 임계값에서 달성된 재현율의 증가량에 대응한다. 이러한 비보간 방식(Non-Interpolated Formulation)은 사다리꼴 PR-AUC(Trapezoidal PR-AUC)와 다르다. 따라서 평가 보고서(Evaluation Report)는 평균 정밀도와 사다리꼴 PR-AUC를 수학적으로 동일한 측정값으로 취급하지 않고 명확하게 구분해야 한다.

실제 기계학습 구현(Machine Learning Implementation)에서 ROC-AUC와 PR-AUC는 일반적으로 이산적인 예측 클래스 레이블(Discrete Predicted Class Label)이 아닌 연속적인 예측 점수 또는 추정 확률을 사용하여 계산해야 한다. 이산적인 예측은 제한된 수의 운영 지점만을 제공하며 상대적인 예측 신뢰도(Prediction Confidence)에 대한 정보를 손실시킨다. 연속적인 점수를 유지하면 모델 판별 능력과 임계값 의존적 동작(Threshold-Dependent Behavior)을 더욱 종합적으로 분석할 수 있다.

사이킷런(Scikit-learn)과 같은 기계학습 라이브러리(Machine Learning Library)는 ROC 및 정밀도-재현율 평가를 구현하기 위한 표준화된 함수(Standardized Function)를 제공한다. roc_curve 함수는 여러 임계값에 걸쳐 거짓 양성률과 참 양성률을 계산하며, roc_auc_score 함수는 ROC-AUC를 계산한다. precision_recall_curve 함수는 정밀도와 재현율 값을 생성하며, average_precision_score 함수는 이에 대응하는 평균 정밀도 측정값을 계산한다.

다중 클래스 분류(Multiclass Classification)에서 ROC-AUC는 일대다 평가 전략(One-versus-Rest Evaluation Strategy)과 일대일 평가 전략(One-versus-One Evaluation Strategy)을 통해 확장할 수 있다. 일대다 접근 방식은 각 클래스를 나머지 모든 클래스와 비교하여 평가하는 반면, 일대일 접근 방식은 클래스 쌍(Class Pair)을 평가한다. 이후 매크로 평균(Macro Averaging)과 가중 평균(Weighted Averaging)을 사용하여 클래스별 또는 쌍별 결과를 요약할 수 있으며, 전체 다중 클래스 판별 성능에 대한 서로 다른 관점을 제공한다.

다중 클래스 분류와 다중 레이블 분류(Multilabel Classification)에서 정밀도-재현율 평가는 일반적으로 각 개별 클래스 또는 레이블에 대한 일대다 방식(One-versus-Rest Formulation)을 채택한다. 매크로 평균은 모든 클래스에 동일한 중요도를 부여하는 반면, 마이크로 평균(Micro Averaging)은 해당 평가 곡선을 구성하기 전에 개별 분류 결정을 집계한다. 가중 평균은 클래스별 평균 정밀도 값을 요약할 때 클래스 지원도(Class Support)를 반영할 수도 있다.

ROC-AUC와 PR-AUC는 여러 결정 임계값에 걸친 성능을 요약하지만, 어느 지표도 독립적으로 가장 적절한 운영 임계값(Operational Threshold)을 결정하지는 못한다. 높은 곡선 아래 면적 점수(Area-Under-Curve Score)를 가진 모델도 특정 응용 분야에서 요구하는 운영 영역(Operating Region) 내에서는 불충분한 성능을 나타낼 수 있다. 따라서 임계값 선택(Threshold Selection)은 최소 재현율 요구사항(Minimum Recall Requirement), 허용 가능한 거짓 양성률(Acceptable False Positive Rate), 운영 비용(Operational Cost), 안전 제약조건(Safety Constraint)을 고려해야 한다.

부분 ROC-AUC(Partial ROC-AUC)는 ROC 곡선의 제한된 부분 아래 면적을 계산함으로써 더욱 집중적인 평가 측정값을 제공한다. 예를 들어 산업용 검사 시스템은 1% 미만의 거짓 양성률만 허용할 수 있다. 이러한 제한된 운영 영역(Restricted Operating Region) 내에서 판별 성능을 평가하는 것은 전체 거짓 양성률 범위에 걸쳐 계산되는 일반적인 ROC-AUC보다 더욱 관련성 높은 정보를 제공할 수 있다.

정밀도-재현율 분석은 지정된 재현율 수준에서의 정밀도(Precision at a Specified Recall Level) 또는 지정된 정밀도 수준에서의 재현율(Recall at a Specified Precision Level)을 검토함으로써 운영 평가(Operational Evaluation)를 지원할 수도 있다. 이러한 측정값은 허용 가능한 검사 효율성(Inspection Efficiency)을 유지하면서 치명적인 결함의 최소 99%를 탐지하는 것과 같이 명시적인 성능 보장(Performance Guarantee)이 필요한 응용 분야에서 유용하다. 이를 통해 일반적인 판별 분석을 실제적인 의사결정 요구사항과 연결할 수 있다.

ROC-AUC와 PR-AUC를 신뢰성 있게 추정하려면 충분한 수의 양성 관측값과 음성 관측값을 포함하는 대표성 있는 평가 데이터셋(Representative Evaluation Dataset)이 필요하다. 작은 샘플 크기(Sample Size)는 특히 희귀 양성 사건(Rare Positive Event)에 대해 상당한 통계적 불확실성(Statistical Uncertainty)을 발생시킬 수 있다. 신뢰 구간(Confidence Interval), 층화 재표본 추출(Stratified Resampling), 적절한 부트스트랩 절차(Bootstrap Procedure)는 이러한 불확실성을 정량화하고 경쟁 분류 모델 사이에서 더욱 신뢰할 수 있는 비교를 지원한다.

평가 절차(Evaluation Procedure)는 데이터 누출(Data Leakage)과 부적절한 임계값 선택도 방지해야 한다. 모델 학습(Model Training), 하이퍼파라미터 최적화(Hyperparameter Optimization), 임계값 선택, 최종 성능 평가(Final Performance Assessment)는 적절하게 분리된 데이터셋 또는 검증 절차(Validation Procedure)를 사용하여 수행해야 한다. 최종 테스트 결과를 기반으로 모델이나 임계값을 선택하면 낙관적인 평가 편향(Optimistic Evaluation Bias)이 발생할 수 있으며, 보고된 분류 성능의 신뢰성을 저하시킬 수 있다.

운영 환경(Production Environment)에서는 새롭게 수집된 예측 점수와 검증된 정답 레이블(Ground-Truth Label)을 사용하여 ROC-AUC와 PR-AUC를 주기적으로 다시 계산할 수 있다. 환경 조건(Environmental Condition), 센서 특성(Sensor Characteristic), 클래스 발생 비율, 기저 데이터 관계(Underlying Data Relationship)의 변화는 판별 성능을 변화시킬 수 있다. 이러한 측정값을 임계값별 지표(Threshold-Specific Metric)와 함께 모니터링하면 순위화 성능 저하(Ranking Degradation)를 운영 조건 또는 결정 임계값의 변화와 구분하는 데 도움이 된다.

궁극적으로 ROC-AUC와 PR-AUC는 여러 결정 임계값에 걸쳐 분류 모델을 평가하기 위한 상호 보완적인 기반을 제공한다. ROC-AUC는 양성 관측값과 음성 관측값 사이의 판별 능력을 강조하는 반면, PR-AUC는 양성 예측의 신뢰성과 탐지의 완전성을 강조한다. 이러한 지표의 통합적인 해석(Combined Interpretation)은 확률 보정, 임계값 최적화(Threshold Optimization), 비용 민감형 평가(Cost-Sensitive Evaluation)와 함께 신뢰할 수 있으며 운영상 효과적인 분류 시스템(Classification System)의 개발을 지원한다.

## 02.05 Top K Accuracy [w/Code]

![](images/image12.png){width="7.268055555555556in" height="7.268055555555556in"}

![](images/image13.png){width="7.268055555555556in" height="7.268055555555556in"}

상위 K개 정확도(Top-K Accuracy)는 모델이 생성한 상위 K개의 예측 결과에 올바른 클래스가 포함되는지를 측정하는 분류 평가 지표(Classification Evaluation Metric)이다. 가장 높은 순위의 예측만을 고려하는 일반적인 정확도(Conventional Accuracy)와 달리, 상위 K개 정확도는 더욱 넓은 범위의 후보 예측 집합(Candidate Prediction Set)을 평가한다. 이러한 지표는 다수의 범주, 모호한 관측값, 여러 후보 솔루션을 요구하는 응용 분야를 포함하는 분류 문제에서 특히 유용하다.

현대적인 분류 모델(Classification Model)은 일반적으로 사용 가능한 모든 클래스에 대응하는 예측 점수(Prediction Score) 또는 추정 확률(Estimated Probability)의 벡터를 생성한다. 이러한 값은 관측값을 각각의 범주에 할당하는 모델의 상대적인 신뢰도(Relative Confidence)를 나타낸다. 예측 점수를 내림차순(Descending Order)으로 정렬하면 모델은 순위가 지정된 후보 클래스 시퀀스(Ranked Candidate Class Sequence)를 생성하며, 이를 통해 평가 방법은 가장 높은 확률을 가진 단일 예측을 넘어서는 성능을 검토할 수 있다.

일반적인 분류 정확도(Classification Accuracy)는 가장 높은 예측 점수에 대응하는 클래스만을 고려하기 때문에 상위 1개 정확도(Top-1 Accuracy)로 해석할 수 있다. 해당 클래스가 실제 정답 레이블(Ground-Truth Label)과 일치하면 올바른 예측으로 간주한다. 상위 K개 정확도는 실제 클래스가 순위화된 예측 시퀀스의 처음 K개 위치에 포함될 때마다 성공적인 예측으로 간주함으로써 이러한 원리를 일반화한다.

상위 K개 정확도의 수학적 정의는 평가된 관측값 중 정답 레이블이 상위 K개의 예측 클래스에 포함되는 관측값의 비율을 기반으로 한다. N개의 관측값을 포함하는 데이터셋에서 상위 K개 정확도는 이러한 조건을 충족하는 관측값의 수를 N으로 나눈 값과 같다. 각각의 관측값은 실제 클래스가 선택된 후보 집합(Candidate Set)에 포함되는지를 나타내는 이진 결과(Binary Outcome)를 제공한다.

매개변수 K(Parameter K)는 평가 과정에서 고려되는 후보 클래스의 수를 결정한다. K가 1이면 상위 K개 정확도는 일반적인 분류 정확도와 동일해진다. K가 증가함에 따라 추가적인 후보 예측이 고려되기 때문에 평가 기준(Evaluation Criterion)의 제한이 완화된다. 결과적으로 일관된 순위화(Ranking) 및 동점 처리 규칙(Tie-Breaking Convention)이 유지되는 경우, 상위 K개 정확도는 K에 대해 단조 비감소(Monotonically Nondecreasing) 특성을 가진다.

10개의 가능한 범주를 포함하며 모델이 개별 관측값에 대해 순위화된 예측 결과를 생성하는 분류 문제를 고려해 보자. 올바른 범주가 예측 순위(Prediction Ranking)의 세 번째 위치에 나타난다고 가정한다. 이러한 관측값은 상위 1개(Top-1) 및 상위 2개(Top-2) 평가에서는 잘못된 예측으로 간주되지만, 상위 3개(Top-3), 상위 5개(Top-5), 그리고 그보다 큰 유효한 K 값에 대한 평가에서는 올바른 예측으로 간주된다. 따라서 이 지표는 올바른 범주가 주요 후보에 포함되어 있는지를 포착한다.

상위 K개 정확도는 분류 문제가 수백 개 또는 수천 개의 가능한 범주를 포함하는 경우에 특히 중요하다. 이러한 환경에서는 시각적으로 또는 의미적으로 유사한 클래스가 비슷한 예측 점수를 부여받을 수 있으므로 정확한 첫 번째 순위 분류(First-Position Classification)가 어려울 수 있다. 여러 주요 예측 결과를 평가하면 모델이 가능한 범주를 관리 가능한 후보 집합(Manageable Candidate Set)으로 성공적으로 축소했는지에 대한 추가적인 정보를 얻을 수 있다.

대규모 이미지 인식(Large-Scale Image Recognition)은 상위 K개 정확도의 가장 대표적인 응용 분야 중 하나이다. 이미지넷(ImageNet)과 같은 이미지 분류 데이터셋(Image Classification Dataset)은 서로 밀접하게 관련된 동물 종(Animal Species), 차량 유형(Vehicle Type), 제조 제품(Manufactured Product)을 포함하여 다수의 객체 범주(Object Category)를 포함한다. 상위 1개 정확도와 상위 5개 정확도는 정확한 분류 성능과 여러 가능성 있는 예측 중 올바른 범주를 포함하는 능력을 나타내기 위해 함께 보고되는 경우가 많다.

예를 들어 이미지 분류 모델(Image Classification Model)이 시베리안 허스키(Siberian Husky)에 가장 높은 예측 점수를 할당하고, 실제 정답 범주인 알래스칸 말라뮤트(Alaskan Malamute)에 두 번째로 높은 점수를 할당할 수 있다. 이러한 예측은 상위 1개 평가에서는 잘못된 예측이지만, 상위 2개 및 상위 5개 평가에서는 성공적인 예측에 해당한다. 이러한 차이는 시각적으로 밀접하게 관련된 범주를 인식하는 모델의 능력에 대한 정보를 제공한다.

상위 K개 정확도는 다수의 가능한 고장 모드(Failure Mode)를 포함하는 산업용 고장 진단 시스템(Industrial Fault Diagnosis System)에도 적용할 수 있다. 서로 다른 기계적 또는 전기적 고장(Mechanical or Electrical Fault)은 유사한 센서 측정값(Sensor Measurement), 진동 패턴(Vibration Pattern), 열적 특성(Thermal Characteristic)을 생성할 수 있다. 분류 모델은 하나의 진단 결론만을 제공하는 대신 여러 후보 고장 모드를 생성하여 유지보수 엔지니어(Maintenance Engineer)가 가장 가능성 높은 원인을 체계적으로 조사할 수 있도록 한다.

100개의 가능한 범주에 걸쳐 10,000개의 관측값으로 평가되는 분류 모델을 고려해 보자. 올바른 클래스가 7,800개의 관측값에 대해서는 첫 번째 예측 위치에 나타나고, 9,000개의 관측값에 대해서는 처음 세 개의 위치에 포함되며, 9,400개의 관측값에 대해서는 처음 다섯 개의 위치에 포함된다고 가정한다. 이에 대응하는 상위 1개, 상위 3개, 상위 5개 정확도는 각각 78%, 90%, 94%가 된다.

이러한 수치 결과(Numerical Result)는 분류 동작(Classification Behavior)에 대한 상호 보완적인 관점을 제공한다. 상위 1개 정확도는 모델이 전체 관측값의 78%에 대해 올바른 범주를 즉시 식별한다는 것을 나타낸다. 상위 5개 정확도는 전체 관측값의 94%에 대해 올바른 범주가 다섯 개의 주요 후보에 포함된다는 것을 나타낸다. 이러한 차이는 잘못된 첫 번째 순위 예측 중 상당수가 상대적으로 작은 후보 집합 내에 여전히 올바른 클래스를 포함하고 있음을 보여준다.

상위 1개 정확도와 상위 K개 정확도 사이의 관계는 분류 모델의 순위화 품질(Ranking Quality)에 대한 유용한 정보를 제공할 수 있다. 상위 1개 정확도에서 상위 5개 정확도로의 상당한 향상은 모델이 관련 범주를 빈번하게 인식하지만 정확한 순서를 결정하는 데 어려움을 겪고 있음을 나타낼 수 있다. 반대로 제한적인 향상은 잘못된 예측에서 실제 정답 범주에 매우 낮은 점수가 할당되는 경우가 많다는 것을 나타낼 수 있다.

그러나 높은 상위 K개 정확도가 모델이 신뢰할 수 있는 첫 번째 순위 예측(First-Position Prediction)을 생성한다는 것을 반드시 의미하지는 않는다. 모델은 우수한 상위 5개 정확도를 달성하면서도 즉각적인 자율 의사결정(Autonomous Decision-Making)이 필요한 응용 분야에서는 불충분한 상위 1개 정확도를 나타낼 수 있다. 따라서 평가 지표의 선택은 시스템이 하나의 최종 결정을 생성하는지, 또는 후속 처리를 위해 여러 후보 예측을 제공하는지를 반영해야 한다.

상위 K개 정확도의 해석은 사용 가능한 전체 클래스 수(Total Number of Classes)에도 의존한다. 10개의 범주를 포함하는 분류 문제에서 95%의 상위 5개 정확도를 달성하는 것은 1,000개의 범주를 포함하는 문제에서 동일한 값을 달성하는 것과 서로 다른 의미를 가진다. 따라서 평가 보고서(Evaluation Report)는 선택된 K 값과 전체 분류 레이블 공간(Classification Label Space)의 크기를 모두 명시해야 한다.

상호 배타적인 C개의 클래스에 대해 균일한 무작위 순위(Uniformly Random Ranking)를 생성하는 분류기의 경우, K가 C를 초과하지 않는다는 조건에서 기대 상위 K개 정확도(Expected Top-K Accuracy)는 K를 C로 나눈 값과 같다. 이러한 관계는 모델 성능을 해석하기 위한 간단한 무작위 순위화 기준선(Random-Ranking Baseline)을 확립한다. 예를 들어 100개의 가능한 클래스를 포함하는 분류 문제에서 무작위 상위 5개 정확도는 5%가 된다.

K가 사용 가능한 전체 클래스 수와 동일한 경우, 모든 실제 클래스가 사전에 정의된 레이블 공간(Predefined Label Space)에 속한다는 조건에서 상위 K개 정확도는 반드시 100%에 도달한다. 이러한 특성은 지나치게 큰 K 값이 모델의 효과에 대해 잘못된 인상을 줄 수 있는 이유를 보여준다. 의미 있는 K 값은 보고된 정확도를 높이기 위한 임의적인 수단이 아니라 실제적인 후보 수 제한(Candidate Budget)을 나타내야 한다.

상위 K개 정확도는 예측 점수의 절대적인 수치 값(Absolute Numerical Value)보다는 상대적인 순서(Relative Ordering)를 주로 평가한다. 분류 모델은 원시 로짓(Raw Logit), 정규화된 확률(Normalized Probability), 또는 기타 연속적인 신뢰도 점수(Continuous Confidence Score)를 생성할 수 있다. 이러한 표현이 동일한 클래스 순위를 유지한다면 동일한 상위 K개 정확도 결과를 생성한다. 따라서 순위화된 클래스의 포함 여부를 평가하는 것이 목적이라면 확률 정규화(Probability Normalization)가 반드시 필요한 것은 아니다.

신경망 분류기(Neural Network Classifier)에서는 사용 가능한 범주에 걸쳐 정규화된 확률 분포(Normalized Probability Distribution)를 생성하기 위해 출력 로짓(Output Logit)에 소프트맥스 함수(Softmax Function)를 적용하는 경우가 많다. 소프트맥스는 로짓의 상대적인 순서를 유지하기 때문에 일반적으로 두 표현 중 어느 것을 사용하더라도 상위 K개 예측을 직접 얻을 수 있다. 이러한 특성은 클래스 순위만이 중요한 경우 추가적인 확률 변환(Probability Transformation) 없이 효율적인 평가를 가능하게 한다.

동일한 예측 점수(Tied Prediction Score)는 상위 K개 평가에서 중요한 구현상의 고려사항(Implementation Consideration)을 발생시킨다. 여러 범주가 K번째 순위 위치 근처에서 동일한 점수를 부여받는 경우, 서로 다른 정렬 또는 선택 규칙(Sorting or Selection Convention)은 서로 다른 후보 집합을 생성할 수 있다. 평가 프레임워크(Evaluation Framework)는 모델 구현, 하드웨어 플랫폼(Hardware Platform), 실험 조건(Experimental Condition)에 걸쳐 보고된 결과의 비교 가능성을 유지하기 위해 일관되고 재현 가능한 동점 처리 절차(Tie-Breaking Procedure)를 확립해야 한다.

상위 K개 정확도는 후보 집합 내에서 실제 클래스가 성공적으로 포함되는 모든 경우를 정확한 순위 위치(Exact Ranking Position)와 관계없이 동일하게 처리한다. 예를 들어 첫 번째 위치에 나타나는 올바른 클래스와 다섯 번째 위치에 나타나는 올바른 클래스는 상위 5개 정확도에 동일하게 기여한다. 이러한 특성은 평가를 단순화하지만, 허용된 후보 집합 내에서 서로 다른 순위화 품질을 구분하지 못하게 한다.

순위 민감형 평가 지표(Ranking-Sensitive Evaluation Metric)는 올바른 클래스의 정확한 위치가 중요한 경우 상호 보완적인 정보를 제공한다. 평균 역순위(Mean Reciprocal Rank, MRR)는 순위화된 시퀀스의 앞부분에 나타나는 올바른 클래스에 더 높은 중요도를 부여한다. 정규화 할인 누적 이득(Normalized Discounted Cumulative Gain, NDCG)을 포함한 기타 순위화 지표는 더욱 복잡한 예측 작업을 평가할 때 여러 관련 후보와 서로 다른 관련성 수준(Relevance Level)을 반영할 수 있다.

상위 K개 정확도는 정보 검색(Information Retrieval)과 추천 시스템(Recommendation System)에서 일반적으로 사용되는 상위 K개 적중률(Hit Rate at K)과 밀접한 관련이 있다. 두 측정값은 모두 관련 대상(Relevant Target)이 제한된 수의 순위화된 후보에 포함되는지를 판단한다. 그러나 일반적인 상위 K개 분류 정확도는 각 관측값에 대해 정확히 하나의 올바른 클래스가 존재한다고 가정하는 반면, 검색 및 추천 문제는 여러 관련 항목(Relevant Item)을 포함할 수 있다.

다중 레이블 분류(Multilabel Classification)에서는 하나의 관측값이 동시에 여러 범주에 속할 수 있으므로 일반적인 상위 K개 평가에 대한 수정이 필요하다. 상위 K개 정밀도(Precision at K)와 상위 K개 재현율(Recall at K)과 같은 지표는 상위 K개의 예측 결과에 포함된 관련 레이블(Relevant Label)의 수를 검토한다. 이러한 측정값은 선택된 후보 집합 내에 적어도 하나의 올바른 레이블이 나타나는지만 판단하는 것보다 더욱 상세한 정보를 제공한다.

상위 K개 정밀도는 선택된 K개의 후보 중 관련성이 있는 후보의 비율을 측정하며, 상위 K개 재현율은 전체 관련 대상 중 해당 후보 집합에 성공적으로 포함된 대상의 비율을 측정한다. 일반적인 상위 K개 정확도와 달리 이러한 지표는 여러 개의 올바른 레이블을 고려한다. 이러한 지표의 해석은 각각의 관측값에 연결된 관련 대상의 수와 선택된 후보 수 제한에 의존한다.

클래스 불균형(Class Imbalance)은 상위 K개 정확도의 해석에도 영향을 미칠 수 있다. 일반적인 상위 K개 정확도는 개별 관측값에 동일한 중요도를 부여하기 때문에 빈번하게 발생하는 클래스가 전체 결과에 더 큰 영향을 미친다. 따라서 보고된 상위 K개 정확도가 만족스러워 보이더라도 다수 클래스(Majority Class)의 우수한 순위화 성능이 희귀 범주(Rare Category)에 대한 불충분한 인식 능력을 가릴 수 있다.

클래스별 상위 K개 정확도(Class-Specific Top-K Accuracy)는 각각의 실제 클래스에 대해 성공적인 후보 포함 비율을 독립적으로 계산함으로써 이러한 한계를 해결할 수 있다. 이후 매크로 평균 상위 K개 정확도(Macro-Averaged Top-K Accuracy)는 이러한 클래스별 값의 평균을 계산하여 모든 클래스에 동일한 중요도를 부여한다. 이러한 접근 방식은 소수 클래스(Minority Class)의 인식이 중요하거나 클래스별 빈도가 상당히 다른 경우 더욱 균형 잡힌 평가 관점(Balanced Evaluation Perspective)을 제공한다.

상위 K개 평가의 실제 구현은 일반적으로 모든 관측값에 대해 가장 큰 K개의 예측 점수를 식별하고, 이에 대응하는 클래스 인덱스(Class Index)를 정답 레이블과 비교하는 과정을 포함한다. 기계학습 프레임워크(Machine Learning Framework)는 이러한 목적을 위한 효율적인 연산을 제공하며, 대표적으로 파이토치(PyTorch)의 topk와 텐서플로(TensorFlow)의 top_k_categorical_accuracy가 있다. 사이킷런(Scikit-learn)도 표준화된 분류 평가를 위한 top_k_accuracy_score 함수를 제공한다.

효율적인 상위 K개 계산(Top-K Computation)은 분류 모델이 매우 큰 출력 공간(Output Space)을 포함할 때 더욱 중요해진다. 제한된 수의 주요 후보만 필요한 경우 모든 클래스 점수를 완전히 정렬하는 것은 불필요한 계산 오버헤드(Computational Overhead)를 발생시킬 수 있다. 부분 정렬(Partial Sorting), 특수 선택 알고리즘(Specialized Selection Algorithm), 하드웨어 가속 상위 K개 연산(Hardware-Accelerated Top-K Operation)은 요구되는 후보 선택 동작을 유지하면서 평가 비용(Evaluation Cost)을 감소시킬 수 있다.

실제 응용 분야에서 K의 선택은 후속 처리 능력(Downstream Processing Capability)과 운영 제약조건(Operational Constraint)을 반영해야 한다. 진단 지원 시스템(Diagnostic Assistance System)은 인간의 검토를 위해 세 개 또는 다섯 개의 후보 고장 모드를 제공할 수 있는 반면, 자동화 인식 시스템(Automated Recognition System)은 하나의 최종 분류 결과를 요구할 수 있다. K를 증가시키면 후보 커버리지(Candidate Coverage)가 향상될 수 있지만, 검사 작업량(Inspection Workload), 계산 요구사항(Computational Requirement), 의사결정 복잡성(Decision-Making Complexity)도 증가할 수 있다.

상위 K개 정확도를 예측 신뢰도(Prediction Confidence) 또는 불확실성(Uncertainty)에 대한 직접적인 측정값으로 해석해서는 안 된다. 모델은 올바른 범주를 주요 예측 결과에 일관되게 포함하면서도 해당 범주에 부정확하게 보정된 확률(Poorly Calibrated Probability)을 할당할 수 있다. 신뢰도 추정값(Confidence Estimate)이 후속 의사결정에 영향을 미치는 경우에는 확률 보정 지표(Probability Calibration Metric)와 불확실성 평가 방법(Uncertainty Evaluation Method)을 상위 K개 분류 성능과 함께 검토해야 한다.

신뢰할 수 있는 벤치마킹(Benchmarking)을 위해서는 일관된 평가 데이터셋(Evaluation Dataset), 클래스 정의(Class Definition), 후보 선택 규칙(Candidate Selection Rule), K 값이 필요하다. 서로 다른 모델 사이의 비교에서는 동일한 평가 조건(Evaluation Condition)을 사용하고 전체 클래스 수를 보고해야 한다. 특히 작은 데이터셋 또는 상대적으로 드문 분류 범주를 평가할 때는 신뢰 구간(Confidence Interval)이나 적절한 재표본 추출 절차(Resampling Procedure)를 사용하여 통계적 불확실성(Statistical Uncertainty)을 추정할 수도 있다.

운영 환경(Production Environment)에서 시간의 흐름에 따라 상위 1개 정확도와 상위 K개 정확도를 모니터링하면 서로 다른 형태의 분류 성능 저하(Classification Performance Degradation)를 발견할 수 있다. 상위 K개 정확도가 안정적으로 유지되는 동안 상위 1개 정확도가 감소한다면 가능성 있는 범주의 순서에 변화가 발생했음을 나타낼 수 있다. 두 측정값이 동시에 감소하는 경우에는 데이터 드리프트(Data Drift), 센서 성능 저하(Sensor Degradation), 운영 조건(Operational Condition)의 변화에 의해 발생하는 더욱 광범위한 인식 실패(Recognition Failure)를 나타낼 수 있다.

궁극적으로 상위 K개 정확도는 올바른 범주가 제한된 주요 예측 집합(Leading Prediction Set)에 포함되는지를 검토함으로써 일반적인 분류 평가(Classification Evaluation)를 확장한다. 이러한 지표는 대규모 분류 공간(Large Classification Space)에서 후보 커버리지, 순위화 능력, 인식 성능(Recognition Performance)에 대한 중요한 정보를 제공한다. 일반적인 정확도, 클래스별 지표(Class-Specific Metric), 순위 민감형 측정값, 운영 제약조건과 함께 이를 체계적으로 해석하면 신뢰할 수 있으며 응용 분야 중심적인 분류 벤치마킹(Application-Oriented Classification Benchmarking)을 지원할 수 있다.

## 02.06 Multi Class Evaluation [w/Code]

![](images/image14.png){width="7.268055555555556in" height="7.268055555555556in"}

![](images/image15.png){width="7.268055555555556in" height="7.268055555555556in"}

다중 클래스 평가(Multiclass Evaluation)는 세 개 이상의 상호 배타적 범주(Mutually Exclusive Category)를 구분하도록 설계된 분류 모델을 검토하는 기계학습 평가(Machine Learning Assessment)의 기본 구성 요소이다. 양성 및 음성 결과만을 포함하는 이진 분류(Binary Classification)와 달리, 다중 클래스 분류(Multiclass Classification)는 여러 클래스 사이의 복잡한 관계를 표현하고, 범주별 취약점(Category-Specific Weakness)을 식별하며, 전체 인식 성능(Overall Recognition Performance)을 요약할 수 있는 평가 방법을 필요로 한다.

다중 클래스 분류에서 각각의 관측값은 사전에 정의된 레이블 공간(Predefined Label Space) 내의 정확히 하나의 범주에 속한다. 분류 모델(Classification Model)은 이산적인 클래스 예측(Discrete Class Prediction) 또는 사용 가능한 범주에 대응하는 예측 점수 벡터(Prediction Score Vector)를 생성한다. 일반적으로 가장 높은 예측 점수에 대응하는 범주가 최종 예측(Final Prediction)으로 선택되지만, 응용 분야의 요구사항에 따라 대안적인 결정 규칙(Alternative Decision Rule)이 적용될 수도 있다.

다중 클래스 혼동 행렬(Multiclass Confusion Matrix)은 여러 범주에 걸쳐 분류 성능을 평가하기 위한 수학적 기반을 제공한다. C개의 클래스를 포함하는 분류 문제에서 혼동 행렬(Confusion Matrix)은 C × C 행렬로 표현된다. 일반적으로 행(Row)은 실제 정답 클래스(Ground-Truth Class)에 대응하며, 열(Column)은 예측 클래스(Predicted Class)에 대응한다. 각각의 행렬 요소(Matrix Element)는 실제 범주와 예측 범주의 특정 조합에 해당하는 관측값의 수를 기록한다.

다중 클래스 혼동 행렬의 대각선 요소(Diagonal Element)는 올바르게 분류된 관측값을 나타내며, 비대각선 요소(Off-Diagonal Element)는 분류 오류(Classification Error)를 나타낸다. 이러한 비대각선 요소를 검토하면 평가자는 특정 범주 사이에서 발생하는 체계적인 혼동(Systematic Confusion)을 식별할 수 있다. 이러한 정보는 서로 다른 클래스가 유사한 시각적 특성(Visual Characteristic), 중첩되는 센서 측정값(Sensor Measurement), 또는 밀접하게 관련된 의미적 표현(Semantic Representation)을 나타낼 때 특히 유용하다.

정상 작동(Normal Operation), 기계적 고장(Mechanical Failure), 전기적 고장(Electrical Failure), 열적 이상(Thermal Abnormality)을 구분하도록 설계된 산업용 분류 시스템(Industrial Classification System)을 고려해 보자. 다중 클래스 혼동 행렬은 기계적 고장이 전기적 고장으로 빈번하게 잘못 분류되는지, 또는 열적 이상이 정상 작동 상태로 잘못 인식되는지를 보여줄 수 있다. 이러한 패턴은 모델 아키텍처(Model Architecture), 학습 데이터(Training Data), 특징 표현(Feature Representation)을 개선하기 위한 실질적인 정보를 제공한다.

전체 다중 클래스 정확도(Overall Multiclass Accuracy)는 실제 범주에 올바르게 할당된 관측값의 비율을 측정한다. 이는 혼동 행렬의 대각선 요소 합계를 평가된 전체 관측값의 수로 나누어 계산한다. 이러한 측정값은 분류 성능(Classification Performance)에 대한 직관적인 요약 정보를 제공하지만, 개별 범주가 서로 비교할 수 있는 수준의 신뢰성(Reliability)으로 인식되는지는 보여주지 못한다.

클래스 불균형(Class Imbalance)은 전체 다중 클래스 정확도를 해석할 때 중요한 문제를 발생시킨다. 특정 범주가 다른 범주보다 상당히 빈번하게 발생하는 경우, 다수 클래스(Majority Class)에 대한 분류 성능이 보고된 결과를 지배할 수 있다. 따라서 모델은 높은 전체 정확도를 달성하면서도 드물게 발생하지만 운영상 중요한 범주에 대해 불충분한 인식 능력을 나타낼 수 있으므로, 종합적인 성능 평가(Comprehensive Performance Assessment)를 위해 클래스별 평가(Class-Specific Evaluation)가 필수적이다.

일대다 접근 방식(One-versus-Rest Approach)은 이진 분류 지표(Binary Classification Metric)를 다중 클래스 문제로 확장하기 위한 체계적인 메커니즘을 제공한다. 이러한 접근 방식에서는 선택된 하나의 범주를 양성 클래스(Positive Class)로 처리하고, 나머지 모든 범주를 집합적으로 음성 클래스(Negative Class)로 처리한다. 이러한 변환을 통해 각각의 개별 범주에 대해 참 양성(True Positive), 참 음성(True Negative), 거짓 양성(False Positive), 거짓 음성(False Negative)을 독립적으로 계산할 수 있다.

클래스별 정밀도(Class-Specific Precision)는 특정 범주로 예측된 관측값 중 실제로 해당 범주에 속하는 관측값의 비율을 측정한다. 클래스별 재현율(Class-Specific Recall)은 해당 범주에 실제로 속하는 관측값 중 올바르게 식별된 관측값의 비율을 측정한다. 특이도(Specificity)는 다른 범주에 속하는 관측값 중 해당 범주에서 올바르게 제외된 관측값의 비율을 측정하여 범주별 판별 성능(Category-Specific Discrimination Performance)에 대한 추가적인 정보를 제공한다.

클래스별 F1 점수(Class-Specific F1 Score)는 정밀도와 재현율을 조화 평균(Harmonic Mean)을 통해 결합한다. 분모가 0이 아니라는 조건에서 수학적으로 F1 = 2 × Precision × Recall / (Precision + Recall)로 정의된다. 각각의 범주에 대해 독립적인 F1 점수를 계산하면 평가자는 모델이 낮은 예측 신뢰성(Prediction Reliability), 불충분한 탐지 능력(Detection Capability), 또는 이러한 특성 사이의 바람직하지 않은 균형을 나타내는 클래스를 식별할 수 있다.

클래스 지원도(Class Support)는 평가 데이터셋(Evaluation Dataset) 내에서 특정 범주에 실제로 속하는 관측값의 수를 의미한다. 지원도는 클래스별 성능 지표(Class-Specific Performance Metric)를 해석하기 위한 필수적인 맥락 정보(Contextual Information)를 제공한다. 비교 가능한 표본 추출 조건(Sampling Condition)을 가정하면, 수천 개의 관측값으로 계산된 재현율은 일반적으로 소수의 관측값만으로 계산된 동일한 재현율보다 더욱 강력한 통계적 근거(Statistical Evidence)를 제공한다.

매크로 평균(Macro Averaging)은 각각의 범주에 대해 평가 지표를 독립적으로 계산한 후, 이러한 클래스별 값의 산술 평균(Arithmetic Mean)을 계산함으로써 다중 클래스 성능을 요약한다. 모든 범주는 지원도와 관계없이 동일한 중요도를 부여받는다. 따라서 매크로 평균 정밀도(Macro-Averaged Precision), 매크로 평균 재현율(Macro-Averaged Recall), 매크로 평균 F1 점수(Macro-Averaged F1 Score)는 소수 클래스(Minority Class)의 신뢰할 수 있는 인식이 중요한 평가 목적인 경우에 특히 유용하다.

클래스별 F1 점수가 각각 0.95, 0.85, 0.60인 세 개의 범주를 포함하는 다중 클래스 분류 문제를 고려해 보자. 매크로 평균 F1 점수는 이러한 세 값의 합계를 3으로 나눈 값과 같으며, 결과적으로 0.80이 된다. 이러한 측정값은 세 번째 범주가 전체 평가 데이터셋에서 작은 비율만을 차지하더라도 해당 범주의 상대적으로 낮은 성능을 반영한다.

마이크로 평균(Micro Averaging)은 해당 평가 지표를 계산하기 전에 모든 범주에 걸쳐 참 양성, 거짓 양성, 거짓 음성을 집계(Aggregation)하는 서로 다른 접근 방식을 채택한다. 마이크로 평균은 개별 범주에 동일한 중요도를 부여하는 대신 실질적으로 개별 분류 결정(Individual Classification Decision)을 강조한다. 결과적으로 더 많은 관측값을 포함하는 범주가 최종 성능 측정값(Performance Measurement)에 더욱 크게 기여한다.

표준적인 단일 레이블 다중 클래스 분류(Single-Label Multiclass Classification)에서 각각의 잘못된 예측은 예측 범주에 대해 하나의 거짓 양성을 생성하고, 실제 범주에 대해 하나의 거짓 음성을 생성한다. 따라서 모든 클래스가 포함되는 경우 마이크로 평균 정밀도(Micro-Averaged Precision), 마이크로 평균 재현율(Micro-Averaged Recall), 마이크로 평균 F1 점수(Micro-Averaged F1 Score)는 수학적으로 전체 정확도와 동일하다. 이러한 관계는 마이크로 평균 평가 지표의 동작과 한계를 이해하는 데 유용하다.

가중 평균(Weighted Averaging)은 클래스별 지표를 계산하고 각각의 클래스 지원도 값에 따라 이를 결합함으로써 중간적인 평가 접근 방식(Intermediate Evaluation Approach)을 제공한다. 더 많은 실제 관측값을 포함하는 범주는 최종 계산에서 더 높은 가중치(Weight)를 부여받는다. 따라서 가중 평균은 독립적인 클래스별 성능 측정값에서 도출된 정보를 유지하면서 관측된 클래스 분포(Observed Class Distribution)를 반영한다.

세 개의 범주가 각각 0.95, 0.85, 0.60의 F1 점수를 가지며, 이에 대응하는 지원도 값이 각각 800개, 150개, 50개의 관측값이라고 가정해 보자. 가중 F1 점수(Weighted F1 Score)는 (800 × 0.95 + 150 × 0.85 + 50 × 0.60) / 1,000으로 계산되며, 결과적으로 0.9175가 된다. 이러한 값과 0.80의 매크로 F1 점수 사이의 차이는 클래스 분포가 집계된 성능 측정값(Aggregated Performance Measurement)에 어떠한 영향을 미치는지를 보여준다.

균형 정확도(Balanced Accuracy)는 다중 클래스 분류를 위한 또 다른 중요한 평가 지표를 제공한다. 이는 평가 데이터셋에 실제로 나타나는 모든 클래스의 재현율 값에 대한 산술 평균으로 계산된다. 일반적인 정확도(Conventional Accuracy)와 달리 균형 정확도는 모든 범주의 인식 능력(Recognition Capability)에 동일한 중요도를 부여하므로, 불균형 데이터셋(Imbalanced Dataset)을 사용하여 학습되고 평가되는 분류 모델을 평가하는 데 특히 유용하다.

정규화된 혼동 행렬(Normalized Confusion Matrix)은 다중 클래스 분류 동작(Multiclass Classification Behavior)에 대한 추가적인 관점을 제공한다. 행 정규화(Row Normalization)는 각각의 행렬 요소를 해당 실제 클래스에 속하는 전체 관측값의 수로 나누어 클래스별 예측 분포(Class-Specific Prediction Distribution)를 보여준다. 열 정규화(Column Normalization)는 각각의 요소를 해당 예측 클래스에 할당된 전체 예측의 수로 나누어 개별 예측 범주의 구성(Composition)과 신뢰성을 보여준다.

다중 클래스 수신자 조작 특성 분석(Multiclass Receiver Operating Characteristic Analysis)은 일대다(One-versus-Rest) 또는 일대일(One-versus-One) 전략을 통해 이진 ROC 평가(Binary ROC Evaluation)를 확장한다. 일대다 접근 방식은 연속적인 예측 점수(Continuous Prediction Score)를 사용하여 각각의 범주와 나머지 모든 범주 사이의 판별 능력(Discrimination Capability)을 평가한다. 이후 개별 ROC-AUC 값을 매크로 평균 또는 가중 평균을 통해 결합하여 전체 다중 클래스 판별 성능을 요약할 수 있다.

일대일 접근 방식(One-versus-One Approach)은 개별 범주 쌍(Category Pair) 사이의 판별 능력을 평가한다. C개의 범주를 포함하는 분류 문제에서는 C × (C − 1) / 2개의 서로 다른 클래스 쌍(Class Pair)이 존재한다. 쌍별 평가(Pairwise Evaluation)는 각각의 범주를 서로 이질적인 나머지 클래스의 집합과 비교할 때 가려질 수 있는 판별 취약점(Discrimination Weakness)을 보여줄 수 있다. 다만 범주의 수가 증가함에 따라 계산 요구사항(Computational Requirement)도 증가한다.

정밀도-재현율 분석(Precision-Recall Analysis)은 각각의 범주를 독립적인 이진 평가 문제(Binary Evaluation Problem)로 처리함으로써 다중 클래스 분류로 확장할 수 있다. 클래스별 정밀도-재현율 곡선(Class-Specific Precision-Recall Curve)과 평균 정밀도(Average Precision) 값은 양성 예측의 신뢰성(Positive Prediction Reliability)과 탐지의 완전성(Detection Completeness)에 대한 정보를 제공한다. 이러한 측정값은 전체 정확도 또는 ROC-AUC로 인식 성능이 충분히 표현되지 않을 수 있는 희귀 범주(Rare Category)에 대해 특히 유용하다.

상위 K개 정확도(Top-K Accuracy)는 다수의 범주를 포함하는 다중 클래스 문제에 대해 상호 보완적인 평가 관점(Complementary Evaluation Perspective)을 제공한다. 가장 높은 순위의 예측만을 고려하는 대신, 상위 K개 정확도는 실제 범주가 K개의 주요 예측 결과에 포함되는지를 판단한다. 이러한 측정값은 대규모 이미지 인식(Large-Scale Image Recognition), 진단 지원(Diagnostic Assistance), 여러 가능성 있는 후보 범주가 후속 의사결정을 지원할 수 있는 기타 응용 분야에서 유용하다.

확률적 다중 클래스 평가(Probabilistic Multiclass Evaluation)는 최종 클래스 할당(Class Assignment)만을 검토하는 대신 전체 예측 확률 분포(Predicted Probability Distribution)의 품질을 검토한다. 다중 클래스 로그 손실(Multiclass Logarithmic Loss)은 실제 범주에 할당된 확률의 음의 로그(Negative Logarithm)를 측정하고, 이를 전체 관측값에 대해 평균화한다. 이러한 지표는 지나치게 높은 신뢰도를 가진 잘못된 예측에 페널티(Penalty)를 부여하며, 일반적인 정확도와 순위 기반 측정값(Ranking-Based Measurement)이 포착할 수 없는 정보를 제공한다.

확률 보정(Probability Calibration)은 다중 클래스 평가에서 또 다른 중요한 고려사항이다. 잘 보정된 분류 모델(Well-Calibrated Classification Model)은 관측된 결과의 발생 빈도(Observed Outcome Frequency)에 적절하게 대응하는 확률 추정값(Probability Estimate)을 생성해야 한다. 클래스별 보정(Classwise Calibration), 신뢰도 기반 보정(Confidence-Based Calibration), 기대 보정 오차(Expected Calibration Error, ECE), 다중 클래스 브라이어 점수(Multiclass Brier Score)는 여러 범주에 걸쳐 예측 확률의 신뢰성을 검토하기 위한 상호 보완적인 접근 방식을 제공한다.

다중 클래스 평가에서는 분류 오류가 초래하는 운영상 결과(Operational Consequence)의 차이도 고려해야 한다. 치명적인 장비 고장(Critical Equipment Failure)을 정상 작동으로 잘못 식별하는 것은 두 개의 비치명적 고장 범주(Noncritical Failure Category)를 혼동하는 것보다 상당히 심각한 결과를 초래할 수 있다. 비용 민감형 평가(Cost-Sensitive Evaluation)는 분류 비용 행렬(Classification Cost Matrix)을 통해 이러한 차이를 반영함으로써 개별 예측 결과의 실제적인 영향을 기반으로 성능을 평가할 수 있도록 한다.

다중 클래스 평가를 구현하려면 클래스 레이블(Class Label), 예측 점수 열(Prediction Score Column), 정답 주석(Ground-Truth Annotation) 사이의 일관된 정렬(Consistent Alignment)이 필요하다. 사이킷런(Scikit-learn)과 같은 기계학습 라이브러리(Machine Learning Library)는 confusion_matrix, classification_report, precision_score, recall_score, f1_score, balanced_accuracy_score, roc_auc_score를 포함한 표준화된 함수를 제공한다. 올바른 해석을 보장하기 위해 적절한 평균화 매개변수(Averaging Parameter)와 다중 클래스 평가 전략(Multiclass Evaluation Strategy)을 명시적으로 선택해야 한다.

특정 범주가 평가 데이터셋에 존재하지 않거나 모델이 특정 범주를 전혀 예측하지 않는 경우에는 특별한 주의가 필요하다. 이러한 조건에서는 해당 분모(Denominator)가 0이 되기 때문에 클래스별 정밀도 또는 재현율이 수학적으로 정의되지 않을 수 있다. 평가 프레임워크(Evaluation Framework)는 정의되지 않은 측정값(Undefined Measurement)에 대한 처리 방식을 문서화하고, 신뢰할 수 있는 성능 추정(Performance Estimation)이 불가능한 범주를 명시적으로 식별해야 한다.

신뢰할 수 있는 다중 클래스 벤치마킹(Multiclass Benchmarking)을 위해서는 대표성 있는 평가 데이터셋(Representative Evaluation Dataset), 일관된 클래스 정의(Class Definition), 적절한 데이터셋 분리(Dataset Separation), 모든 관련 범주에 대한 충분한 관측값이 필요하다. 층화 표본 추출(Stratified Sampling)은 데이터셋 분할(Dataset Partitioning) 과정에서 클래스 분포를 유지하는 데 도움이 되며, 관측값 사이에 의존성(Dependency)이 존재하는 경우에는 그룹 기반 분할(Group-Based Splitting) 또는 시간 기반 분할(Temporal Splitting)이 필요할 수 있다. 신뢰 구간(Confidence Interval)과 적절한 재표본 추출 절차(Resampling Procedure)는 통계적 불확실성(Statistical Uncertainty)을 추가적으로 정량화할 수 있다.

운영 환경(Production Environment)에서는 집계된 지표(Aggregated Metric)와 클래스별 측정값(Class-Specific Measurement)을 모두 사용하여 다중 클래스 성능을 모니터링해야 한다. 클래스 발생 비율(Class Prevalence), 센서 특성(Sensor Characteristic), 환경 조건(Environmental Condition), 운영 프로세스(Operational Process)의 변화는 개별 범주에 서로 다른 영향을 미칠 수 있다. 혼동 행렬, 매크로 F1 점수, 균형 정확도, 클래스별 재현율을 모니터링하면 안정적인 전체 정확도 측정값에 가려져 있을 수 있는 새로운 인식 실패(Recognition Failure)를 식별하는 데 도움이 된다.

궁극적으로 다중 클래스 평가는 혼동 행렬 분석(Confusion Matrix Analysis), 클래스별 지표(Class-Specific Metric), 집계 전략(Aggregation Strategy), 판별 측정값(Discrimination Measurement), 확률 보정(Probability Calibration), 운영 비용 평가(Operational Cost Assessment)의 체계적인 결합을 필요로 한다. 어떠한 단일 지표도 복잡한 분류 공간(Classification Space) 전체에 걸친 성능을 완전하게 표현할 수 없다. 이러한 지표의 체계적인 해석은 신뢰할 수 있는 벤치마킹(Reliable Benchmarking), 목표 지향적 모델 개선(Targeted Model Improvement), 정보에 기반한 의사결정(Informed Decision-Making), 강건한 다중 클래스 분류 시스템(Robust Multiclass Classification System)의 개발을 지원한다.

## 02.07 Multi Label Evaluation [w/Code]

![](images/image16.png){width="7.268055555555556in" height="7.268055555555556in"}

![](images/image17.png){width="7.268055555555556in" height="7.268055555555556in"}

![](images/image18.png){width="7.268055555555556in" height="7.268055555555556in"}

다중 레이블 평가(Multilabel Evaluation)는 하나의 관측값에 여러 레이블을 할당할 수 있는 분류 모델을 검토하는 기계학습 평가(Machine Learning Assessment)의 전문적인 구성 요소이다. 각각의 관측값이 정확히 하나의 상호 배타적 범주(Mutually Exclusive Category)에 속하는 다중 클래스 분류(Multiclass Classification)와 달리, 다중 레이블 분류(Multilabel Classification)는 여러 범주가 동시에 존재하는 것을 허용한다. 이러한 특성은 개별 레이블 예측과 전체 레이블 조합을 모두 고려하는 평가 방법을 필요로 한다.

다중 레이블 분류는 문서 범주화(Document Categorization), 이미지 주석(Image Annotation), 의료 진단(Medical Diagnosis), 산업용 고장 탐지(Industrial Fault Detection), 의미적 장면 이해(Semantic Scene Understanding)를 포함한 다양한 실제 응용 분야에서 나타난다. 하나의 이미지에는 차량, 보행자, 건물, 교통 표지판이 동시에 포함될 수 있으며, 산업용 모니터링 시스템은 여러 장비 이상 상태를 동시에 탐지할 수 있다. 따라서 평가는 여러 관련 범주에 대한 동시 인식(Simultaneous Recognition)을 반영해야 한다.

다중 레이블 분류의 수학적 표현(Mathematical Representation)은 일반적으로 각각의 관측값에 대해 이진 지시 벡터(Binary Indicator Vector)를 사용한다. 분류 문제가 L개의 가능한 레이블을 포함하는 경우, 정답 표현(Ground-Truth Representation)은 각각의 레이블이 존재하는지 또는 존재하지 않는지를 나타내는 L개의 이진 값(Binary Value)으로 구성된다. 예측 표현(Predicted Representation)도 동일한 구조를 따르므로 개별 관측값에 걸쳐 실제 레이블 할당과 예측 레이블 할당을 직접 비교할 수 있다.

N개의 관측값과 L개의 가능한 레이블을 포함하는 평가 데이터셋(Evaluation Dataset)에서 정답 출력과 예측 출력은 N × L 차원의 두 이진 행렬(Binary Matrix)로 표현할 수 있다. 각각의 행(Row)은 하나의 관측값에 대응하며, 각각의 열(Column)은 특정 레이블에 대응한다. 이러한 표현은 관측값 기반 지표(Observation-Based Metric), 레이블 기반 지표(Label-Based Metric), 순위화 측정값(Ranking Measurement), 집계된 분류 성능(Aggregated Classification Performance)을 계산하기 위한 통합적인 기반을 제공한다.

부분집합 정확도(Subset Accuracy)는 완전 일치 정확도(Exact Match Accuracy)라고도 하며, 예측 레이블 집합(Predicted Label Set)이 실제 레이블 집합(Actual Label Set)과 완전히 일치하는 관측값의 비율을 측정한다. 모든 관련 레이블이 성공적으로 식별되고 모든 비관련 레이블이 올바르게 제외된 경우에만 해당 관측값을 올바르게 분류된 것으로 간주한다. 이러한 엄격한 평가 기준(Strict Evaluation Criterion)은 완전한 다중 레이블 예측의 신뢰성에 대한 정보를 제공한다.

실제 레이블 A, B, C와 연결된 하나의 관측값을 고려해 보자. 분류 모델이 레이블 A와 B를 예측하지만 C를 예측하지 못하는 경우, 부분집합 정확도는 해당 관측값 전체를 잘못 분류된 것으로 처리한다. 마찬가지로 A, B, C, D를 예측하는 경우에도 비관련 레이블(Irrelevant Label)이 포함되었기 때문에 잘못된 결과로 간주한다. 부분적인 인식(Partial Recognition)은 완전 일치 정확도에 긍정적으로 기여하지 않는다.

부분집합 정확도는 엄격한 평가 기준을 제공하지만, 가능한 레이블의 수와 레이블 조합(Label Combination)의 복잡성이 증가함에 따라 해석이 더욱 어려워진다. 모델이 거의 모든 관련 레이블을 올바르게 식별하더라도 개별 예측 오류(Individual Prediction Error)가 전체 관측값을 무효화하기 때문에 상대적으로 낮은 부분집합 정확도를 달성할 수 있다. 따라서 부분적인 예측 성공(Partial Prediction Success)을 표현하기 위해 상호 보완적인 평가 지표(Complementary Evaluation Metric)가 필요하다.

해밍 손실(Hamming Loss)은 평가 데이터셋 전체에 걸쳐 잘못 예측된 개별 레이블 할당(Individual Label Assignment)의 비율을 측정한다. 이는 누락된 관련 레이블과 잘못 할당된 비관련 레이블을 모두 고려한다. N개의 관측값과 L개의 가능한 레이블에 대해 해밍 손실은 잘못된 전체 이진 레이블 할당의 수를 N × L로 나눈 값과 같으며, 레이블 수준 분류 오류(Label-Level Classification Error)에 대한 정규화된 측정값(Normalized Measurement)을 제공한다.

다중 레이블 분류 데이터셋이 1,000개의 관측값과 20개의 가능한 레이블을 포함하여 총 20,000개의 개별 레이블 할당을 생성한다고 가정해 보자. 모델이 600개의 잘못된 할당을 생성하는 경우, 이에 대응하는 해밍 손실은 600을 20,000으로 나눈 값으로 0.03이 된다. 이러한 값은 오류가 관측값 사이에 어떻게 분포하는지와 관계없이 전체 개별 레이블 할당의 3%가 잘못되었음을 나타낸다.

해밍 정확도(Hamming Accuracy)는 해밍 손실의 상호 보완적인 측정값을 나타내며, Hamming Accuracy = 1 − Hamming Loss로 계산된다. 부분집합 정확도와 달리 해밍 정확도는 올바르게 예측된 개별 레이블에 대해 부분적인 점수(Partial Credit)를 제공한다. 그러나 대부분의 관측값에서 대부분의 레이블이 존재하지 않는 경우, 주로 음성 할당(Negative Assignment)을 예측하는 모델은 관련 레이블에 대한 인식 능력이 불충분하더라도 실제 성능을 과대평가하게 만드는 높은 해밍 정확도를 달성할 수 있다.

자카드 유사도 계수(Jaccard Similarity Coefficient)는 또 다른 중요한 관측값 기반 평가 지표(Observation-Based Evaluation Metric)를 제공한다. 이는 두 집합에 공통으로 나타나는 레이블의 수를 어느 한 집합에라도 나타나는 서로 다른 레이블의 수로 나누어 실제 레이블 집합과 예측 레이블 집합 사이의 유사성을 측정한다. 수학적 표현은 Jaccard Similarity = Intersection Size / Union Size이며, 레이블 집합 일치도(Label-Set Agreement)에 대한 직접적인 측정값을 제공한다.

예를 들어 실제 레이블 집합이 A, B, C를 포함하고, 예측 레이블 집합이 A, B, D를 포함한다고 가정해 보자. 교집합(Intersection)은 두 개의 레이블을 포함하며, 합집합(Union)은 네 개의 레이블을 포함한다. 결과적으로 자카드 유사도(Jaccard Similarity)는 2를 4로 나눈 값으로 0.5가 된다. 부분집합 정확도와 달리 이러한 측정값은 실제 레이블 집합과 예측 레이블 집합 사이의 부분적인 일치(Partial Agreement)를 명시적으로 반영한다.

자카드 유사도 계수는 각각의 관측값에 대해 독립적으로 계산한 후 전체 평가 데이터셋에 걸쳐 평균화할 수 있다. 이러한 접근 방식은 각각의 관측값에 연결된 레이블 집합의 차이를 고려하면서 개별 관측값에 동일한 중요도를 부여한다. 실제 레이블 집합과 예측 레이블 집합이 모두 공집합(Empty Set)인 경우, 평가 절차(Evaluation Procedure)는 결과적으로 발생하는 정의되지 않은 비율(Undefined Ratio)을 어떻게 처리할 것인지 명시적으로 정의해야 한다.

레이블 기반 평가(Label-Based Evaluation)는 각각의 개별 레이블을 독립적인 이진 평가 작업(Binary Evaluation Task)으로 처리함으로써 일반적인 이진 분류 지표(Binary Classification Metric)를 다중 레이블 문제로 확장한다. 각각의 레이블에 대해 모든 관측값에 걸쳐 참 양성(True Positive), 참 음성(True Negative), 거짓 양성(False Positive), 거짓 음성(False Negative)을 계산할 수 있다. 이러한 수량은 레이블별 정밀도, 재현율, 특이도, 거짓 양성률, F1 점수를 계산하기 위한 수학적 기반을 제공한다.

레이블별 정밀도(Label-Specific Precision)는 특정 레이블을 포함하는 것으로 예측된 관측값 중 실제로 해당 레이블을 포함하는 관측값의 비율을 측정한다. 레이블별 재현율(Label-Specific Recall)은 해당 레이블을 포함하는 관측값 중 성공적으로 식별된 관측값의 비율을 측정한다. 이러한 측정값은 개별 레이블 예측의 신뢰성(Reliability)과 완전성(Completeness)에 대한 상호 보완적인 정보를 제공하여 레이블별 인식 취약점(Label-Specific Recognition Weakness)을 상세하게 식별할 수 있도록 한다.

레이블별 F1 점수(Label-Specific F1 Score)는 정밀도와 재현율을 조화 평균(Harmonic Mean)을 사용하여 결합한다. 분모가 0이 아닌 경우 수학적으로 F1 = 2 × Precision × Recall / (Precision + Recall)로 정의된다. 각각의 레이블에 대해 독립적인 F1 점수를 계산하면 평가자는 과도한 거짓 양성 예측, 빈번한 탐지 실패(Detection Failure), 또는 정밀도와 재현율 사이의 바람직하지 않은 균형과 관련된 레이블을 식별할 수 있다.

마이크로 평균(Micro Averaging)은 정밀도, 재현율 또는 F1을 계산하기 전에 모든 레이블에 걸쳐 참 양성, 거짓 양성, 거짓 음성을 집계(Aggregation)한다. 이러한 접근 방식은 개별 레이블 결정(Individual Label Decision)에 중요도를 부여하며, 결과적으로 더욱 빈번하게 발생하는 레이블을 강조한다. 마이크로 평균 지표(Micro-Averaged Metric)는 대규모 다중 레이블 분류 데이터셋 전체에 걸친 집계된 양성 레이블 인식 성능(Aggregated Positive-Label Recognition Performance)을 평가하는 데 특히 유용하다.

표준적인 단일 레이블 다중 클래스 분류(Single-Label Multiclass Classification)와 달리, 다중 레이블 분류에서는 마이크로 평균 정밀도(Micro-Averaged Precision), 마이크로 평균 재현율(Micro-Averaged Recall), 마이크로 평균 F1 점수(Micro-Averaged F1 Score)가 반드시 전체 정확도와 동일하지는 않다. 모델은 서로 다른 관측값에 대해 서로 다른 수의 레이블을 예측할 수 있으며, 이에 따라 거짓 양성과 거짓 음성의 수가 서로 달라질 수 있다. 결과적으로 마이크로 평균 지표는 일반적인 정확도만으로는 표현할 수 없는 다중 레이블 예측 동작의 특성을 포착한다.

매크로 평균(Macro Averaging)은 각각의 레이블에 대해 평가 지표를 독립적으로 계산한 후 결과 값의 산술 평균(Arithmetic Mean)을 계산한다. 모든 레이블은 발생 빈도(Occurrence Frequency)와 관계없이 동일한 중요도를 부여받는다. 따라서 매크로 평균 정밀도(Macro-Averaged Precision), 매크로 평균 재현율(Macro-Averaged Recall), 매크로 평균 F1 점수(Macro-Averaged F1 Score)는 빈번하게 발생하지 않는 레이블의 신뢰할 수 있는 인식이 중요한 목적이거나 데이터셋에 상당한 레이블 불균형(Label Imbalance)이 존재하는 경우에 특히 유용하다.

가중 평균(Weighted Averaging)은 각각의 레이블에 연결된 실제 양성 발생 횟수에 따라 레이블별 평가 지표를 결합한다. 빈번하게 발생하는 레이블은 최종 계산에서 더 높은 가중치(Weight)를 부여받는다. 이러한 접근 방식은 관측된 레이블 분포(Observed Label Distribution)를 반영하지만, 빈번하게 발생하는 레이블이 상당히 우수한 분류 성능을 나타내는 경우 희귀 레이블(Rare Label)에 대한 불충분한 인식 능력을 가릴 수 있다.

샘플 평균(Sample Averaging)은 다중 레이블 분류와 특히 관련성이 높은 추가적인 집계 전략(Aggregation Strategy)을 제공한다. 샘플 평균은 각각의 레이블에 대해 독립적으로 지표를 계산하는 대신, 각각의 관측값에 대해 실제 레이블 집합과 예측 레이블 집합을 사용하여 정밀도, 재현율 또는 F1을 독립적으로 계산한다. 이후 결과적으로 얻어진 관측값별 값(Observation-Specific Value)을 전체 평가 데이터셋에 걸쳐 평균화함으로써 관측값 중심의 성능 관점(Observation-Centered Performance Perspective)을 제공한다.

네 개의 실제 레이블을 포함하는 하나의 관측값에 대해 분류 모델이 세 개의 레이블을 예측하고, 그중 두 개가 올바른 할당이라고 가정해 보자. 샘플별 정밀도(Sample-Specific Precision)는 2를 3으로 나눈 값과 같으며, 샘플별 재현율(Sample-Specific Recall)은 2를 4로 나눈 값과 같다. 이에 대응하는 F1 점수는 약 0.5714가 된다. 모든 관측값에 대해 이러한 계산을 반복하고 결과를 평균화하면 샘플 평균 F1 점수(Sample-Averaged F1 Score)를 얻을 수 있다.

레이블 카디널리티(Label Cardinality)와 레이블 밀도(Label Density)는 다중 레이블 데이터셋을 이해하기 위한 중요한 맥락적 측정값(Contextual Measurement)을 제공한다. 레이블 카디널리티는 각각의 관측값에 연결된 관련 레이블의 평균 개수를 나타낸다. 레이블 밀도는 레이블 카디널리티를 가능한 전체 레이블 수로 나누어 계산한다. 이러한 측정값은 평가 데이터셋 내 레이블 할당의 복잡성(Complexity)과 희소성(Sparsity)을 나타낸다.

예를 들어 100개의 가능한 레이블을 포함하고 각각의 관측값에 평균적으로 다섯 개의 관련 레이블이 연결된 데이터셋은 5의 레이블 카디널리티와 0.05의 레이블 밀도를 가진다. 이러한 데이터셋은 대부분 음성 레이블 할당(Negative Label Assignment)으로 구성된다. 따라서 해밍 정확도에만 의존하는 평가는 잘못된 결론을 도출할 수 있으므로, 정밀도, 재현율, F1과 같은 양성 레이블 지표(Positive-Label Metric)가 특히 중요하다.

결정 임계값(Decision Threshold)은 모델이 일반적으로 각각의 가능한 레이블에 대해 독립적인 예측 점수를 생성하기 때문에 다중 레이블 분류에서 핵심적인 역할을 한다. 일반적으로 최댓값 인덱스 연산(Argmax Operation)을 통해 하나의 범주를 선택하는 다중 클래스 분류와 달리, 다중 레이블 분류는 일반적으로 개별 레이블 점수를 하나 이상의 임계값과 비교한다. 결과적으로 동일한 관측값에 대해 여러 레이블이 선택될 수 있다.

전역 결정 임계값(Global Decision Threshold)은 모든 레이블에 동일한 임계값을 적용하여 구현과 평가를 단순화한다. 그러나 개별 레이블은 서로 다른 발생 빈도, 점수 분포(Score Distribution), 보정 특성(Calibration Characteristic), 운영 요구사항(Operational Requirement)을 나타낼 수 있다. 레이블별 임계값(Label-Specific Threshold)은 이러한 차이를 수용하고 잠재적으로 분류 성능을 향상시킬 수 있지만, 추가적인 최적화 및 검증 요구사항(Optimization and Validation Requirement)을 발생시킨다.

특정 레이블의 결정 임계값을 낮추면 일반적으로 재현율이 증가하지만, 추가적인 거짓 양성 예측을 생성함으로써 정밀도가 감소할 수 있다. 임계값을 높이면 일반적으로 반대의 효과가 발생한다. 따라서 임계값 최적화(Threshold Optimization)는 관련 레이블의 누락과 비관련 레이블의 할당 사이에서 요구되는 균형을 반영해야 하며, 특히 서로 다른 분류 오류가 불균등한 운영상 결과(Operational Consequence)를 초래하는 경우에 중요하다.

다중 레이블 ROC-AUC 평가(Multilabel ROC-AUC Evaluation)는 일반적으로 각각의 레이블을 독립적인 이진 판별 문제(Binary Discrimination Problem)로 처리한다. 개별 ROC-AUC 값은 특정 레이블을 포함하는 관측값에 해당 레이블을 포함하지 않는 관측값보다 높은 예측 점수를 할당하는 모델의 능력을 나타낸다. 이후 매크로, 마이크로, 가중 집계 전략(Weighted Aggregation Strategy)을 사용하여 전체 레이블 공간(Label Space)에 걸친 판별 성능(Discrimination Performance)을 요약할 수 있다.

정밀도-재현율 평가(Precision-Recall Evaluation)는 빈번하게 발생하지 않는 레이블을 다수 포함하는 다중 레이블 분류 문제에서 특히 중요하다. 레이블별 정밀도-재현율 곡선(Label-Specific Precision-Recall Curve)과 평균 정밀도(Average Precision) 값은 여러 결정 임계값에 걸쳐 양성 예측의 신뢰성과 탐지의 완전성 사이의 관계를 보여준다. 매크로 평균 평균 정밀도(Macro-Averaged Average Precision)는 개별 레이블을 동일하게 강조하는 반면, 마이크로 평균 평균 정밀도(Micro-Averaged Average Precision)는 통합된 레이블 수준의 예측 점수와 결과를 요약한다.

순위 기반 평가(Ranking-Based Evaluation)는 사전에 결정된 결정 임계값을 요구하는 대신 예측 레이블 점수의 상대적인 순서(Relative Ordering)를 검토함으로써 또 다른 평가 관점을 제공한다. 순위 손실(Ranking Loss)은 관련 레이블과 비관련 레이블의 쌍 중 잘못된 순서로 배치된 쌍의 비율을 측정한다. 낮은 순위 손실은 관련 레이블이 일반적으로 비관련 레이블보다 높은 점수를 부여받는다는 것을 나타내며, 효과적인 후보 선택(Candidate Selection)과 후속 의사결정(Subsequent Decision-Making)을 지원한다.

커버리지 오차(Coverage Error)는 하나의 관측값에 연결된 모든 실제 관련 레이블을 포함하기 위해 평가자가 예측 레이블 순위(Predicted Label Ranking)의 어느 위치까지 검토해야 하는지를 측정한다. 낮은 커버리지 오차는 관련 레이블이 순위화된 예측 시퀀스(Ranked Prediction Sequence)의 앞부분에 집중되어 있음을 나타낸다. 이러한 지표는 다중 레이블 분류 시스템이 인간의 검토(Human Review) 또는 후속 처리(Downstream Processing)를 위한 후보 목록(Candidate List)을 생성하는 경우에 특히 유용하다.

레이블 순위 평균 정밀도(Label Ranking Average Precision, LRAP)는 예측 순위 내에서 관련 레이블이 비관련 레이블보다 일관되게 앞에 나타나는지를 평가한다. 각각의 실제 관련 레이블에 대해 해당 레이블과 같거나 더 높은 순위를 가진 레이블 중 관련 레이블의 비율을 검토한다. 이러한 측정값은 고정된 예측 레이블 수 또는 사전에 결정된 분류 임계값 없이도 순위화 품질(Ranking Quality)에 대한 정보를 제공한다.

상위 K개 정밀도(Precision at K)와 상위 K개 재현율(Recall at K)은 다중 레이블 분류 시스템이 제한된 수의 후보 예측을 생성해야 하는 경우에 유용하다. 상위 K개 정밀도는 가장 높은 순위의 K개 레이블 중 관련성이 있는 레이블의 비율을 측정하며, 상위 K개 재현율은 전체 실제 관련 레이블 중 해당 후보에 포함된 레이블의 비율을 측정한다. 이러한 지표는 다중 레이블 평가를 실제적인 후보 선택 제약조건(Candidate Selection Constraint)과 연결한다.

레이블 의존성(Label Dependency)은 다중 레이블 분류의 중요한 특성을 나타낸다. 특정 레이블은 의미적 관계(Semantic Relationship), 물리적 상호작용(Physical Interaction), 또는 공유된 근본 원인(Shared Underlying Cause)으로 인해 빈번하게 동시에 존재할 수 있다. 독립적인 레이블 수준 지표(Label-Level Metric)는 예측된 레이블 조합이 논리적으로 일관되거나 운영상 의미가 있는지를 완전하게 포착하지 못할 수 있다. 관측값 기반 지표와 레이블 동시 발생 분석(Label Co-Occurrence Analysis)은 이러한 관계에 대한 추가적인 정보를 제공할 수 있다.

예를 들어 산업용 모니터링 시스템(Industrial Monitoring System)은 과도한 진동(Excessive Vibration)과 베어링 성능 저하(Bearing Degradation)가 물리적으로 관련되어 있기 때문에 두 가지 이상 상태를 모두 예측할 수 있다. 그러나 다른 레이블 조합은 사전에 정의된 운영 조건(Predefined Operating Condition)에서 서로 양립할 수 없을 수도 있다. 예측된 레이블 조합의 일관성(Consistency)을 평가하면 각각의 레이블을 독립적으로 평가할 때 탐지되지 않는 구조적 예측 오류(Structural Prediction Error)를 발견할 수 있다.

불완전하거나 불확실한 정답 주석(Ground-Truth Annotation)은 다중 레이블 평가에서 추가적인 문제를 발생시킨다. 하나의 관측값에는 주석 작성 과정(Annotation Process)에서 식별되지 않은 관련 레이블이 포함되어 있을 수 있다. 이러한 기록되지 않은 레이블에 대응하는 예측은 잘못하여 거짓 양성 수에 포함될 수 있다. 사용 가능한 주석 프레임워크(Annotation Framework)가 이러한 구분을 허용하는 경우, 평가 절차는 검증된 음성 레이블(Verified Negative Label)과 알 수 없거나 주석이 지정되지 않은 레이블(Unknown or Unannotated Label)을 구분해야 한다.

다중 레이블 평가를 실제로 구현하려면 정답 지시 행렬(Ground-Truth Indicator Matrix), 예측 레이블 행렬(Predicted Label Matrix), 연속적인 예측 점수 행렬(Continuous Prediction Score Matrix) 사이의 일관된 정렬(Consistent Alignment)이 필요하다. 사이킷런(Scikit-learn)과 같은 기계학습 라이브러리(Machine Learning Library)는 accuracy_score, hamming_loss, jaccard_score, multilabel_confusion_matrix, precision_score, recall_score, f1_score를 포함한 함수를 제공한다. 의도된 평가 관점에 따라 적절한 평균화 매개변수(Averaging Parameter)를 선택해야 한다.

average_precision_score, roc_auc_score, label_ranking_loss, coverage_error, label_ranking_average_precision_score와 같은 추가적인 함수는 임계값 독립적 평가(Threshold-Independent Evaluation)와 순위 기반 다중 레이블 평가(Ranking-Based Multilabel Evaluation)를 지원한다. 이러한 측정값이 필요한 경우 연속적인 예측 점수를 유지해야 하며, 이산적인 레이블 할당(Discrete Label Assignment)과 완전한 예측 레이블 집합을 평가하는 지표에는 임계값이 적용된 이진 지시 행렬(Thresholded Binary Indicator Matrix)을 사용해야 한다.

관측값에 관련 레이블이 전혀 포함되어 있지 않거나 특정 레이블이 평가 데이터셋에 존재하지 않는 경우에는 특별한 주의가 필요하다. 정밀도, 재현율, F1, 특정 순위화 측정값은 정의되지 않거나 특정 구현 규칙(Implementation Convention)을 필요로 할 수 있다. 평가 보고서(Evaluation Report)는 분모가 0인 경우의 처리(Zero-Denominator Handling), 공집합 레이블 처리(Empty Label-Set Treatment), 집계 계산에서 지원도가 없는 레이블(Unsupported Label)의 제외를 포함하여 이러한 조건을 명시적으로 문서화해야 한다.

신뢰할 수 있는 다중 레이블 벤치마킹(Multilabel Benchmarking)을 위해서는 대표성 있는 데이터셋(Representative Dataset), 일관된 주석 표준(Annotation Standard), 적절한 데이터셋 분리(Dataset Separation), 개별 레이블에 대한 충분한 양성 사례(Positive Example)가 필요하다. 다중 레이블 층화 기법(Multilabel Stratification Technique)은 데이터셋 분할(Dataset Partitioning) 과정에서 레이블 발생 빈도와 중요한 동시 발생 패턴(Co-Occurrence Pattern)을 유지하는 데 도움이 된다. 신뢰 구간(Confidence Interval)과 관측값 수준 재표본 추출(Observation-Level Resampling)은 개별 관측값 내 레이블 사이의 의존성을 유지하면서 통계적 불확실성(Statistical Uncertainty)을 추가적으로 정량화할 수 있다.

운영 환경(Production Environment)에서는 레이블별 측정값과 관측값 기반 측정값의 조합을 통해 다중 레이블 성능을 모니터링해야 한다. 레이블 발생 비율(Label Prevalence), 레이블 카디널리티, 환경 조건(Environmental Condition), 기저 레이블 관계(Underlying Label Relationship)의 변화는 예측 품질(Prediction Quality)의 서로 다른 측면에 영향을 미칠 수 있다. 부분집합 정확도, 해밍 손실, 매크로 F1, 마이크로 F1, 레이블별 재현율을 모니터링하면 새롭게 발생하는 분류 실패(Classification Failure)와 체계적인 예측 불일치(Systematic Prediction Inconsistency)를 식별하는 데 도움이 된다.

궁극적으로 다중 레이블 평가는 완전 일치 측정값(Exact Match Measurement), 부분적인 레이블 집합 유사도(Partial Label-Set Similarity), 레이블별 지표(Label-Specific Metric), 집계 전략(Aggregation Strategy), 순위 분석(Ranking Analysis), 임계값 최적화(Threshold Optimization)의 체계적인 결합을 필요로 한다. 어떠한 단일 지표도 복잡한 다중 레이블 예측 공간(Multilabel Prediction Space) 전체에 걸친 성능을 완전하게 표현할 수 없다. 이러한 지표의 체계적인 해석은 신뢰할 수 있는 벤치마킹(Reliable Benchmarking), 목표 지향적 모델 개선(Targeted Model Improvement), 운영상 의미 있는 의사결정(Operationally Meaningful Decision-Making), 강건한 다중 레이블 분류 시스템(Robust Multilabel Classification System)의 개발을 지원한다.

## 02.08 Imbalanced Classification Metrics [w/Code]

![](images/image19.png){width="7.268055555555556in" height="7.268055555555556in"}

![](images/image20.png){width="7.268055555555556in" height="7.268055555555556in"}

불균형 분류(Imbalanced Classification)는 서로 다른 클래스에 걸친 관측값의 분포가 상당히 불균등한 분류 문제를 의미한다. 하나 이상의 다수 클래스(Majority Class)는 사용 가능한 관측값의 상당 부분을 포함하는 반면, 소수 클래스(Minority Class)는 상대적으로 적은 사례를 포함한다. 이러한 불균형은 모델 학습(Model Training), 성능 평가(Performance Evaluation), 일반적인 분류 지표(Classification Metric)의 해석에 중요한 문제를 발생시킨다.

클래스 불균형(Class Imbalance)은 사기 탐지(Fraud Detection), 의료 진단(Medical Diagnosis), 사이버 보안(Cybersecurity), 산업용 고장 탐지(Industrial Fault Detection), 예측 유지보수(Predictive Maintenance)와 같은 실제 응용 분야에서 빈번하게 발생한다. 이러한 환경에서는 비정상적이거나 바람직하지 않은 이벤트가 일반적으로 정상 이벤트보다 적게 발생한다. 그럼에도 불구하고 이러한 희귀 이벤트(Rare Event)를 올바르게 식별하는 것이 분류 시스템의 주요 목적일 수 있으므로 소수 클래스 인식(Minority-Class Recognition)이 특히 중요하다.

일반적인 정확도(Conventional Accuracy)는 분류 데이터셋에 상당한 불균형이 존재할 때 잘못된 결과 해석을 유발할 수 있다. 10,000개의 관측값을 포함하는 데이터셋에서 9,900개는 정상 상태(Normal Condition)를 나타내고, 100개만 비정상 상태(Abnormal Condition)를 나타낸다고 가정해 보자. 모든 관측값을 정상으로 예측하는 분류기는 어떠한 비정상 관측값도 식별하지 못하면서 99%의 정확도를 달성한다. 이러한 성능은 이상 탐지(Abnormality Detection)에서 실질적인 가치가 거의 없다.

혼동 행렬(Confusion Matrix)은 불균형 분류 문제를 평가하기 위한 필수적인 기반을 제공한다. 참 양성(True Positive), 참 음성(True Negative), 거짓 양성(False Positive), 거짓 음성(False Negative)을 개별적으로 기록함으로써 클래스별 올바른 예측과 잘못된 예측의 분포를 보여준다. 전체 정확도(Overall Accuracy)와 달리 혼동 행렬 분석(Confusion Matrix Analysis)은 다수 클래스의 우수한 성능이 소수 클래스의 불충분한 인식 능력을 가리고 있는지를 평가자가 식별할 수 있도록 한다.

정밀도(Precision)는 양성 예측(Positive Prediction) 중 실제 양성 관측값(Actual Positive Observation)에 해당하는 비율을 측정한다. 이는 TP / (TP + FP)로 계산되며, 여기서 TP는 참 양성을 나타내고 FP는 거짓 양성을 나타낸다. 불균형 분류에서는 음성 클래스(Negative Class)가 양성 클래스(Positive Class)보다 상당히 많은 관측값을 포함하기 때문에 상대적으로 낮은 거짓 양성률(False Positive Rate)도 다수의 잘못된 경보(False Alert)를 생성할 수 있으므로 정밀도가 특히 중요하다.

재현율(Recall)은 민감도(Sensitivity) 또는 참 양성률(True Positive Rate, TPR)이라고도 하며, 실제 양성 관측값 중 올바르게 식별된 관측값의 비율을 측정한다. 이는 TP / (TP + FN)으로 계산되며, 여기서 FN은 거짓 음성을 나타낸다. 높은 재현율은 희귀 이벤트의 누락이 장비 손상(Equipment Damage), 재정적 손실(Financial Loss), 운영 중단(Operational Disruption), 또는 기타 심각한 결과를 초래할 수 있는 응용 분야에서 특히 중요하다.

특이도(Specificity)는 실제 음성 관측값(Actual Negative Observation) 중 올바르게 음성으로 분류된 관측값의 비율을 측정한다. 이는 TN / (TN + FP)로 계산되며, 여기서 TN은 참 음성을 나타낸다. 불균형 분류에서는 소수 클래스 인식이 빈번하게 강조되지만, 과도한 거짓 양성 예측은 운영 작업량(Operational Workload), 불필요한 검사(Unnecessary Inspection), 자원 소비(Resource Consumption)를 증가시킬 수 있으므로 특이도 역시 중요하다.

100개의 실제 고장과 9,900개의 정상 상태를 포함하는 10,000개의 관측값으로 평가되는 산업용 고장 탐지 모델(Industrial Fault Detection Model)을 고려해 보자. 모델이 80개의 고장을 올바르게 식별하고, 20개의 고장을 누락하며, 정상 관측값에 대해 198개의 잘못된 고장 경보(Fault Alert)를 생성한다고 가정한다. 결과적으로 혼동 행렬은 80개의 참 양성, 20개의 거짓 음성, 198개의 거짓 양성, 9,702개의 참 음성을 포함한다.

해당 모델은 97.82%의 전체 정확도, 80%의 재현율, 98%의 특이도, 약 28.78%의 정밀도를 달성한다. 높은 정확도와 특이도에도 불구하고 전체 고장 경보 중 실제 고장에 해당하는 비율은 3분의 1 미만이다. 이러한 사례는 정확도에만 의존하는 평가가 불균형 분류 시스템(Imbalanced Classification System)의 상당한 운영상 한계(Operational Limitation)를 가릴 수 있는 이유를 보여준다.

F1 점수(F1 Score)는 정밀도와 재현율을 조화 평균(Harmonic Mean)을 통해 결합하며, F1 = 2 × Precision × Recall / (Precision + Recall)로 계산된다. 조화 평균은 이러한 두 측정값 사이의 불균형에 불이익을 부여하기 때문에 F1 점수는 양성 클래스 인식 성능(Positive-Class Recognition Performance)에 대한 유용한 요약 정보를 제공한다. 앞서 설명한 사례에서 결과적인 F1 점수는 약 42.33%이다.

F-베타 점수(F-beta Score)는 정밀도와 재현율의 상대적인 중요도를 제어하는 매개변수(Parameter)를 도입함으로써 F1 점수를 일반화한다. 수학적 표현은 F-beta = (1 + β²) × Precision × Recall / (β² × Precision + Recall)이다. β 값이 1보다 크면 재현율을 강조하고, 0과 1 사이의 값을 가지면 정밀도를 강조하므로 평가 과정에서 서로 다른 운영 우선순위(Operational Priority)를 반영할 수 있다.

균형 정확도(Balanced Accuracy)는 개별 클래스의 인식 성능에 동일한 중요도를 부여함으로써 클래스 불균형 문제를 해결한다. 이진 분류(Binary Classification)에서 균형 정확도는 민감도와 특이도의 산술 평균(Arithmetic Mean)으로 계산된다. 앞서 설명한 고장 탐지 사례에서 균형 정확도는 (0.80 + 0.98) / 2로 계산되어 89%가 되며, 일반적인 정확도보다 더욱 균형 잡힌 평가 관점(Balanced Evaluation Perspective)을 제공한다.

기하 평균(Geometric Mean)은 일반적으로 G-Mean이라고 하며, 불균형 조건에서 분류 성능을 평가하기 위한 또 다른 접근 방식을 제공한다. 이진 분류에서는 민감도와 특이도의 곱에 대한 제곱근(Square Root)으로 계산된다. 이러한 측정값은 어느 한 클래스에서 낮은 성능을 나타내는 분류기에 불이익을 부여함으로써 다수 클래스와 소수 클래스 관측값에 대한 균형 잡힌 인식(Balanced Recognition)을 유도한다.

매튜스 상관계수(Matthews Correlation Coefficient, MCC)는 혼동 행렬의 네 가지 구성 요소를 모두 사용하여 실제 이진 분류 결과와 예측 이진 분류 결과 사이의 관계를 측정한다. 이는 (TP × TN − FP × FN)을 (TP + FP)(TP + FN)(TN + FP)(TN + FN)의 제곱근으로 나누어 계산한다. F1 점수와 달리 매튜스 상관계수는 참 음성 예측(True Negative Prediction)을 명시적으로 반영한다.

매튜스 상관계수는 분모가 0이 아닌 경우 −1에서 +1 사이의 범위를 가진다. +1은 완벽한 분류(Perfect Classification)를 나타내고, 0은 실제 분류와 예측 분류 사이에 측정된 상관관계(Correlation)가 없음을 나타내며, −1은 완전한 불일치(Complete Disagreement)를 나타낸다. 매튜스 상관계수는 혼동 행렬의 모든 구성 요소를 고려하기 때문에 클래스 분포가 상당히 불균등한 경우 유용한 상호 보완적 측정값(Complementary Measurement)을 제공한다.

수신자 조작 특성 분석(Receiver Operating Characteristic Analysis, ROC Analysis)은 서로 다른 분류 임계값(Classification Threshold)에 걸쳐 참 양성률과 거짓 양성률 사이의 관계를 평가한다. 일반적으로 ROC-AUC라고 하는 ROC 곡선 아래 면적(Area Under the ROC Curve)은 분류 모델의 순위화 능력(Ranking Capability)을 측정한다. ROC-AUC는 클래스 불균형 상황에서도 유용하지만, 거짓 양성 예측이 초래하는 실질적인 운영 부담을 충분하게 전달하지 못할 수 있다.

정밀도-재현율 분석(Precision-Recall Analysis)은 불균형 분류 문제에 대해 특히 유용한 평가 관점을 제공한다. 정밀도-재현율 곡선(Precision-Recall Curve)은 서로 다른 결정 임계값(Decision Threshold)에 걸쳐 정밀도와 재현율 사이의 관계를 나타낸다. 이러한 측정값은 양성 예측과 실제 양성 관측값에 직접적으로 초점을 맞추기 때문에 ROC 분석에서는 상대적으로 명확하게 나타나지 않을 수 있는 소수 클래스 인식 동작(Minority-Class Recognition Behavior)을 보여준다.

정밀도-재현율 곡선 아래 면적(Area Under the Precision-Recall Curve, PR-AUC)은 여러 분류 임계값에 걸친 정밀도와 재현율 사이의 관계를 요약한다. 평균 정밀도(Average Precision, AP)는 재현율 증가량(Recall Increment)과 이에 대응하는 정밀도 값을 기반으로 관련된 요약 측정값을 제공한다. 이러한 측정값은 빈번하게 함께 논의되지만 수치 계산 방법(Numerical Calculation Method)이 서로 다르므로 평가 보고서(Evaluation Report)에서 명시적으로 구분해야 한다.

무작위 순위화 기준선(Random-Ranking Baseline)의 기대 정밀도(Expected Precision)는 양성 클래스의 발생 비율(Positive-Class Prevalence)에 대응한다. 1%의 양성 관측값을 포함하는 데이터셋에서 기대 기준선 정밀도(Baseline Precision)는 약 0.01이다. 따라서 정밀도-재현율 측정값은 기저 클래스 분포(Underlying Class Distribution)를 기준으로 해석해야 하며, 특히 서로 다른 소수 클래스 발생 빈도를 가진 데이터셋 사이에서 분류 성능을 비교할 때 중요하다.

클래스 발생 비율(Class Prevalence)은 민감도, 특이도, 정밀도 사이의 관계에 직접적인 영향을 미친다. 양성 클래스의 발생 비율을 p로 나타내는 경우, 정밀도는 TPR × p / [TPR × p + FPR × (1 − p)]로 표현할 수 있다. 이러한 관계는 참 양성률과 거짓 양성률이 변화하지 않더라도 양성 이벤트(Positive Event)가 더욱 드물게 발생함에 따라 정밀도가 상당히 감소할 수 있음을 보여준다.

매크로 평균(Macro Averaging)은 불균형 다중 클래스 분류(Imbalanced Multiclass Classification)와 다중 레이블 분류(Multilabel Classification)를 위한 중요한 평가 전략을 제공한다. 이는 각각의 클래스 또는 레이블에 대해 성능 지표를 독립적으로 계산한 후 결과 값에 동일한 중요도를 부여한다. 매크로 평균 재현율(Macro-Averaged Recall)과 매크로 평균 F1 점수(Macro-Averaged F1 Score)는 집계된 측정값에 의해 가려질 수 있는 소수 범주(Minority Category)의 불충분한 인식 능력을 식별하는 데 특히 유용하다.

마이크로 평균(Micro Averaging)은 해당 성능 지표를 계산하기 전에 모든 클래스 또는 레이블에 걸쳐 분류 결과(Classification Outcome)를 집계한다. 반면 가중 평균(Weighted Averaging)은 관측된 클래스 지원도(Class Support)에 따라 클래스별 측정값을 결합한다. 두 접근 방식은 모두 집계된 성능(Aggregated Performance)에 대한 유용한 정보를 제공하지만, 클래스 분포가 상당히 불균형한 경우 빈번하게 발생하는 범주가 결과를 지배할 수 있다.

결정 임계값 선택(Decision Threshold Selection)은 불균형 분류 평가에서 핵심적인 역할을 한다. 일반적인 확률 임계값(Probability Threshold)인 0.5는 소수 클래스 탐지와 거짓 양성 예측 사이에서 적절한 균형을 제공하지 못할 수 있다. 낮은 임계값은 소수 클래스 재현율을 증가시킬 수 있으며, 높은 임계값은 잘못된 경보를 감소시킬 수 있다. 적절한 임계값 선택은 점수 분포(Score Distribution), 보정 품질(Calibration Quality), 운영 요구사항(Operational Requirement)에 의존한다.

임계값 최적화(Threshold Optimization)는 최종 테스트 데이터셋(Final Test Dataset)이 아니라 별도의 검증 데이터셋(Validation Dataset)을 사용하여 수행해야 한다. 응용 분야의 목적에 따라 적절한 임계값은 F-베타 점수, 균형 정확도 또는 매튜스 상관계수를 최대화할 수 있다. 또는 허용 가능한 거짓 양성률을 유지하면서 최소 재현율(Minimum Recall)을 달성하는 것과 같은 사전에 정의된 운영 제약조건(Predefined Operational Constraint)을 충족하도록 설정할 수 있다.

비용 민감형 평가(Cost-Sensitive Evaluation)는 분류 오류가 초래하는 불균등한 결과를 반영하기 위한 메커니즘을 제공한다. 많은 불균형 분류 응용 분야에서 거짓 음성과 거짓 양성은 상당히 서로 다른 운영 비용(Operational Cost)을 발생시킨다. 기대 분류 비용(Expected Classification Cost)은 각각의 예측 결과에 해당 비용을 곱하고, 이러한 값을 전체 평가 데이터셋에 걸쳐 집계함으로써 계산할 수 있다.

예를 들어 산업용 장비 고장(Industrial Equipment Failure)을 누락하는 것은 불필요한 검사를 수행하는 것보다 상당히 큰 재정적 손실을 초래할 수 있다. 따라서 전체 정확도가 약간 낮은 분류 모델이라도 더욱 많은 치명적인 고장(Critical Failure)을 탐지한다면 더 높은 운영 가치(Operational Value)를 제공할 수 있다. 비용 민감형 지표(Cost-Sensitive Metric)는 모든 분류 오류가 동일한 중요도를 가진다고 가정하는 대신 이러한 상충관계(Trade-Off)를 평가할 수 있도록 한다.

무작위 과대표본 추출(Random Oversampling), 무작위 과소표본 추출(Random Undersampling), 합성 소수 클래스 과대표본 추출 기법(Synthetic Minority Oversampling Technique, SMOTE)과 같은 재표본 추출 기법(Resampling Technique)은 학습 과정에서 클래스 불균형을 해결하기 위해 빈번하게 사용된다. 그러나 평가 데이터셋은 일반적으로 대표성 있는 운영 클래스 분포(Representative Operational Class Distribution)를 유지해야 한다. 테스트 데이터셋을 인위적으로 균형화하면 정밀도, 평균 정밀도, 기대 운영 비용을 포함한 발생 비율 민감형 측정값(Prevalence-Sensitive Measurement)이 왜곡될 수 있다.

재표본 추출 기법이 분류 작업 흐름(Classification Workflow)에 통합되는 경우 데이터 누출(Data Leakage)을 신중하게 방지해야 한다. 과대표본 추출 또는 합성 샘플 생성(Synthetic Sample Generation)은 각각의 검증 폴드(Validation Fold)에서 학습 파티션(Training Partition) 내부에서만 수행해야 한다. 데이터셋 분리 이전에 이러한 절차를 적용하면 중복되거나 밀접하게 관련된 관측값이 평가 파티션(Evaluation Partition)에 포함되어 분류 성능에 대한 지나치게 낙관적인 추정값(Overly Optimistic Estimate)을 생성할 수 있다.

소수 클래스가 상대적으로 적은 평가 관측값을 포함하는 경우 통계적 불확실성(Statistical Uncertainty)이 특히 중요해진다. 10개의 양성 사례로 계산된 높은 재현율은 수천 개의 양성 사례로 계산된 동일한 재현율보다 약한 통계적 근거(Statistical Evidence)를 제공한다. 신뢰 구간(Confidence Interval), 반복 검증(Repeated Validation), 적절한 부트스트랩 절차(Bootstrap Procedure)는 불확실성을 정량화하고 외견상 우수한 결과에 대한 과도한 해석을 방지하는 데 도움이 된다.

불균형 분류 평가의 실제 구현에서는 표준화된 기계학습 라이브러리(Machine Learning Library)를 활용할 수 있다. 사이킷런(Scikit-learn)은 balanced_accuracy_score, matthews_corrcoef, fbeta_score, average_precision_score, roc_auc_score, classification_report와 같은 함수를 제공한다. 불균형 학습 라이브러리(imbalanced-learn)는 불균형 데이터셋을 평가하기 위한 geometric_mean_score와 특화된 분류 보고서(Specialized Classification Report)를 추가적으로 제공한다.

운영 환경(Production Environment)에서는 클래스 발생 비율의 변화가 분류 지표의 운영상 해석(Operational Interpretation)에 상당한 영향을 미칠 수 있다. 안정적인 민감도와 특이도를 유지하는 모델이라도 비정상 이벤트가 더욱 드물게 발생함에 따라 정밀도가 감소할 수 있다. 클래스 분포(Class Distribution), 소수 클래스 재현율(Minority-Class Recall), 잘못된 경보 발생 빈도(False Alert Frequency), 확률 보정(Probability Calibration)을 모니터링하면 새롭게 발생하는 성능 한계(Performance Limitation)를 식별하는 데 도움이 된다.

궁극적으로 불균형 분류 평가(Imbalanced Classification Evaluation)는 클래스별 지표(Class-Specific Metric), 균형 측정값(Balanced Measurement), 정밀도-재현율 분석(Precision-Recall Analysis), 임계값 최적화(Threshold Optimization), 운영 비용 평가(Operational Cost Assessment)의 체계적인 결합을 필요로 한다. 어떠한 단일 지표도 불균등한 클래스 분포에서의 성능을 완전하게 표현할 수 없다. 이러한 지표의 체계적인 해석은 신뢰할 수 있는 벤치마킹(Reliable Benchmarking), 효과적인 소수 클래스 인식(Effective Minority-Class Recognition), 실제 기계학습 시스템에서의 강건한 의사결정(Robust Decision-Making)을 지원한다.

## 02.09 Calibration ECE and Brier Score [w/Code]

![](images/image21.png){width="7.268055555555556in" height="7.268055555555556in"}

확률 보정(Probability Calibration)은 예측 확률이 실제 결과의 관측된 발생 빈도를 정확하게 나타내는지를 검토하는 분류 평가(Classification Evaluation)의 기본적인 측면이다. 일반적인 분류 지표(Classification Metric)는 주로 예측의 정확성을 평가하는 반면, 보정 지표(Calibration Metric)는 예측과 관련된 신뢰도 추정값(Confidence Estimate)의 신뢰성을 평가한다. 이러한 구분은 예측 확률이 후속 의사결정(Subsequent Decision-Making)에 영향을 미치는 경우에 필수적이다.

잘 보정된 분류 모델(Well-Calibrated Classification Model)은 경험적 결과 발생 빈도(Empirical Outcome Frequency)에 대응하는 확률 추정값(Probability Estimate)을 생성한다. 예를 들어 약 0.80의 양성 클래스 확률이 할당된 충분히 많은 관측값 중 약 80%는 실제로 양성 클래스에 속해야 한다. 따라서 확률 보정은 개별 예측의 정확성보다는 예측 확률과 관측된 결과 사이의 통계적 관계(Statistical Relationship)를 나타낸다.

분류 정확도(Classification Accuracy)와 확률 보정은 모델 성능(Model Performance)의 서로 다른 특성을 나타낸다. 두 분류 모델이 동일한 예측 레이블(Predicted Label)을 생성하여 동일한 정확도, 정밀도, 재현율, F1 점수를 달성하면서도 상당히 다른 확률 추정값을 생성할 수 있다. 하나의 모델은 적절하게 보정된 확률(Calibrated Probability)을 할당하는 반면, 다른 모델은 예측에 대해 지속적으로 과도하거나 불충분한 신뢰도를 나타낼 수 있다.

과신(Overconfidence)은 모델이 양성 결과 또는 올바른 예측의 실제 관측 빈도보다 체계적으로 높은 확률을 할당할 때 발생한다. 예를 들어 모델은 실제로 80%만 올바른 예측에 대해 평균 0.95의 신뢰도를 할당할 수 있다. 이러한 동작은 신뢰할 수 없는 예측에 대한 과도한 신뢰를 형성하고 자동화된 의사결정 프로세스(Automated Decision-Making Process)에 상당한 위험을 초래할 수 있다.

과소신뢰(Underconfidence)는 반대되는 보정 문제(Calibration Problem)를 나타내며, 예측 확률이 해당 관측 빈도를 체계적으로 과소평가할 때 발생한다. 모델은 실제로 약 85%가 올바른 예측에 대해 평균 0.60의 신뢰도를 할당할 수 있다. 과소신뢰는 과신보다 문제가 적은 것처럼 보일 수 있지만, 불필요한 인간 개입(Human Intervention), 보수적인 의사결정(Conservative Decision-Making), 비효율적인 자원 활용(Resource Utilization)을 초래할 수 있다.

확률 보정은 의료 진단(Medical Diagnosis), 금융 위험 평가(Financial Risk Assessment), 자율 로보틱스(Autonomous Robotics), 산업용 고장 탐지(Industrial Fault Detection)를 포함하여 불확실성 인식 기반 의사결정(Uncertainty-Aware Decision-Making)이 필요한 응용 분야에서 특히 중요하다. 이러한 환경에서 예측 확률은 시스템이 자율적으로 행동을 실행할지, 추가적인 관측을 요청할지, 예방 유지보수(Preventive Maintenance)를 시작할지, 또는 의사결정 책임을 인간 운영자(Human Operator)에게 이전할지를 결정할 수 있다.

신뢰도 다이어그램(Reliability Diagram)은 확률 보정을 검토하기 위해 널리 사용되는 방법을 제공한다. 예측 확률은 일반적으로 신뢰도 구간(Confidence Bin)이라고 하는 여러 구간으로 분할된다. 각각의 구간에 대해 평균 예측 확률(Average Predicted Probability)과 이에 대응하는 관측 결과 발생 빈도(Observed Outcome Frequency)를 계산한다. 이러한 수량을 비교하면 모델이 서로 다른 신뢰도 수준(Confidence Level)에 걸쳐 확률을 체계적으로 과대평가하거나 과소평가하는지를 확인할 수 있다.

이진 분류(Binary Classification)에서 신뢰도 다이어그램은 일반적으로 수평축(Horizontal Axis)에 평균 예측 양성 클래스 확률을 나타내고, 수직축(Vertical Axis)에 관측된 양성 클래스 발생 빈도를 나타낸다. 완벽한 보정(Perfect Calibration)은 예측 확률과 관측 빈도가 동일한 대각선 관계(Diagonal Relationship)에 대응한다. 이러한 관계의 위쪽 또는 아래쪽으로 나타나는 편차(Deviation)는 양성 클래스 확률의 과소평가 또는 과대평가를 나타낸다.

기대 보정 오차(Expected Calibration Error, ECE)는 예측 신뢰도와 경험적 정확성(Empirical Correctness) 사이의 불일치에 대한 수치적 요약 정보를 제공한다. 이는 일반적으로 예측 결과를 신뢰도 구간으로 분할하고, 각각의 구간 내 평균 신뢰도(Average Confidence)와 관측 정확도(Observed Accuracy) 사이의 절대 차이(Absolute Difference)를 측정하여 계산한다. 이후 이러한 차이는 각각의 구간에 할당된 관측값의 비율에 따라 집계된다.

신뢰도 기반 기대 보정 오차(Confidence-Based ECE)의 수학적 표현은 ECE = Σ (nₘ / N) × \|accₘ − confₘ\|로 나타낸다. 여기서 N은 전체 관측값의 수를 나타내고, nₘ은 구간 m에 할당된 관측값의 수를 나타낸다. accₘ과 confₘ은 각각 해당 구간 내 경험적 분류 정확도(Empirical Classification Accuracy)와 평균 예측 신뢰도(Average Prediction Confidence)를 나타낸다. 관측값이 없는 빈 구간(Empty Bin)은 최종 계산에 0으로 기여한다.

세 개의 비어 있지 않은 신뢰도 구간에 분포된 1,000개의 관측값으로 평가되는 분류 모델을 고려해 보자. 첫 번째 구간은 평균 신뢰도 0.60과 관측 정확도 0.50을 가진 200개의 관측값을 포함한다. 두 번째 구간은 신뢰도 0.80과 정확도 0.75를 가진 300개의 관측값을 포함하며, 세 번째 구간은 신뢰도 0.95와 정확도 0.85를 가진 500개의 관측값을 포함한다.

이러한 사례의 기대 보정 오차는 (200 / 1,000) × \|0.50 − 0.60\| + (300 / 1,000) × \|0.75 − 0.80\| + (500 / 1,000) × \|0.85 − 0.95\|로 계산된다. 결과적인 기대 보정 오차는 0.085이며, 이는 8.5%포인트의 가중 평균 보정 불일치(Weighted Average Calibration Discrepancy)를 나타낸다. 세 개의 신뢰도 구간은 모두 과신을 나타내지만, 불일치의 크기(Magnitude of Discrepancy)는 구간마다 서로 다르다.

기대 보정 오차는 일반적으로 0에서 1 사이의 범위를 가지며, 낮은 값은 측정된 보정 불일치(Calibration Discrepancy)가 작다는 것을 나타낸다. 그러나 기대 보정 오차가 0이라는 것이 반드시 모든 가능한 관측값에 걸쳐 완벽한 보정이 이루어졌음을 의미하지는 않는다. 개별 구간 내 예측 결과는 서로 다른 보정 오차를 나타낼 수 있으며, 평균 신뢰도와 경험적 정확도를 계산하는 과정에서 이러한 오차가 서로 상쇄될 수 있다.

신뢰도 구간의 선택은 기대 보정 오차 추정(ECE Estimation)에 상당한 영향을 미친다. 동일 너비 구간화(Equal-Width Binning)는 확률 범위를 동일한 크기의 구간으로 분할하는 반면, 동일 빈도 구간화(Equal-Frequency Binning)는 각각의 구간에 대략 동일한 수의 관측값을 분포시키려고 한다. 동일 너비 구간화는 일관된 확률 구간(Probability Interval)을 제공하며, 동일 빈도 구간화는 관측값이 희소하게 분포된 신뢰도 영역(Confidence Region)과 관련된 문제를 감소시킬 수 있다.

지나치게 적은 수의 신뢰도 구간은 상당히 다른 신뢰도 특성(Confidence Characteristic)을 가진 예측 결과를 결합함으로써 국소적인 보정 오차(Localized Calibration Error)를 가릴 수 있다. 반대로 지나치게 많은 수의 구간은 개별 구간에 충분한 관측값이 포함되지 않기 때문에 불안정한 경험적 정확도 추정값을 생성할 수 있다. 따라서 평가 보고서(Evaluation Report)는 기대 보정 오차 계산에 사용된 구간화 전략(Binning Strategy), 구간의 수(Number of Bins), 샘플 분포(Sample Distribution)를 문서화해야 한다.

최대 보정 오차(Maximum Calibration Error, MCE)는 관측값이 존재하는 신뢰도 구간에 걸쳐 평균 예측 신뢰도와 관측 정확도 사이의 가장 큰 절대 불일치를 측정한다. 가중 평균 보정 동작을 요약하는 기대 보정 오차와 달리, 최대 보정 오차는 관측된 최악의 보정 영역(Worst Calibration Region)을 강조한다. 그러나 관측값이 희소하게 분포된 구간에 대한 민감성 때문에 특히 평가 데이터셋이 상대적으로 작은 경우에는 신중한 해석이 필요하다.

브라이어 점수(Brier Score)는 확률적 분류 예측(Probabilistic Classification Prediction)을 평가하기 위한 또 다른 중요한 지표를 제공한다. 원래 확률 예보(Probability Forecasting)를 위해 개발된 브라이어 점수는 예측 확률과 실제 이진 결과(Binary Outcome) 사이의 평균 제곱 차이(Mean Squared Difference)를 측정한다. 신뢰도 구간 기반 보정 지표(Confidence-Binned Calibration Metric)와 달리, 브라이어 점수는 관측값을 신뢰도 구간으로 분할할 필요 없이 개별 확률 예측을 직접 평가한다.

이진 분류에서 브라이어 점수는 수학적으로 BS = (1 / N) × Σ(pᵢ − yᵢ)²로 정의된다. 여기서 pᵢ는 관측값 i에 대한 예측 양성 클래스 확률을 나타내며, yᵢ는 해당 관측값의 실제 이진 결과를 나타낸다. 정답 결과(Ground-Truth Outcome)는 양성 이벤트가 발생하면 1이 되고, 그렇지 않으면 0이 된다. 낮은 브라이어 점수는 더욱 우수한 확률적 예측 성능(Probabilistic Prediction Performance)을 나타낸다.

예측 양성 클래스 확률이 각각 0.90, 0.70, 0.40, 0.10이고, 이에 대응하는 실제 결과가 1, 1, 0, 0인 네 개의 관측값을 고려해 보자. 브라이어 점수는 [(0.90 − 1)² + (0.70 − 1)² + (0.40 − 0)² + (0.10 − 0)²] / 4로 계산된다. 결과적인 값은 0.0675이며, 이는 평균 제곱 확률 예측 오차(Mean Squared Probability Prediction Error)를 반영한다.

이진 브라이어 점수(Binary Brier Score)는 표준 단일 확률 공식(Standard Single-Probability Formulation)에서 0부터 1까지의 범위를 가진다. 0은 완벽한 확률적 예측(Perfect Probabilistic Prediction)을 나타내며, 1은 모든 관측값에 대해 최대한 잘못된 예측을 나타낸다. 지속적으로 0.50의 확률을 할당하는 모델은 이진 결과의 분포와 관계없이 0.25의 브라이어 점수를 생성한다.

브라이어 점수는 엄격 적정 점수 규칙(Strictly Proper Scoring Rule)에 해당한다. 이는 예측 확률이 결과의 실제 조건부 확률(True Conditional Probability)에 대응할 때 브라이어 점수의 기댓값(Expected Value)이 최소화된다는 것을 의미한다. 이러한 특성은 인위적으로 예측 신뢰도를 증가시키는 대신 실제 확률에 충실한 추정(Honest Probability Estimation)을 유도한다. 또한 일관된 평가 조건에서 확률적 모델(Probabilistic Model)을 비교하는 데 브라이어 점수를 유용하게 만든다.

브라이어 점수는 신뢰성(Reliability), 분해능(Resolution), 불확실성(Uncertainty)으로 알려진 세 가지 개념적 구성 요소로 분해할 수 있다. 고전적인 분해 방식(Classical Decomposition)에서 브라이어 점수는 신뢰성에서 분해능을 빼고 불확실성을 더한 값과 같다. 이러한 관계는 확률적 성능이 보정 불일치, 서로 다른 이벤트 확률을 가진 관측값을 구분하는 능력, 또는 결과의 내재적 변동성(Inherent Variability)에 의해 영향을 받는지에 대한 통찰력을 제공한다.

신뢰성은 예측 확률(Forecast Probability)과 이에 대응하는 관측 이벤트 발생 빈도 사이의 불일치를 측정한다. 분해능은 서로 다른 결과 발생 빈도를 가진 관측값 집단을 전체 이벤트 발생 빈도와 구분하는 모델의 능력을 측정한다. 불확실성은 평가된 결과의 내재적 변동성을 반영하며, 이진 분류에서는 p × (1 − p)와 같다. 여기서 p는 관측된 양성 클래스 발생 비율(Positive-Class Prevalence)을 나타낸다.

기대 보정 오차와 달리 브라이어 점수는 확률 보정과 확률적 예측의 전반적인 품질을 모두 평가한다. 항상 전체 양성 클래스 발생 비율을 예측하는 모델은 우수한 보정 성능을 나타내면서도 제한적인 판별 능력(Discrimination Capability) 또는 분해능을 가질 수 있다. 따라서 낮은 보정 오차만으로는 분류 모델이 유용한 정보를 포함하는 예측(Informative Prediction)을 제공하거나 서로 다른 결과 범주를 효과적으로 구분한다는 것을 입증할 수 없다.

로그 손실(Logarithmic Loss)은 실제 결과에 할당된 확률의 음의 로그(Negative Logarithm)를 통해 불이익을 부여하는 상호 보완적인 확률적 평가 지표를 제공한다. 로그 손실과 브라이어 점수는 모두 엄격 적정 점수 규칙에 해당하지만, 로그 손실은 높은 신뢰도를 가진 잘못된 예측(Highly Confident Incorrect Prediction)에 점점 더 큰 불이익을 부여한다. 반면 브라이어 점수는 표준 이진 공식에서 상한이 존재하는 제곱 페널티(Bounded Quadratic Penalty)를 적용한다.

다중 클래스 분류(Multiclass Classification)에서는 최상위 레이블 신뢰도(Top-Label Confidence) 또는 개별 클래스 확률(Individual Class Probability)을 사용하여 확률 보정을 검토할 수 있다. 최상위 레이블 보정(Top-Label Calibration)은 가장 높은 예측 확률이 관측된 올바른 예측의 발생 빈도에 대응하는지를 평가한다. 클래스별 보정(Classwise Calibration)은 각각의 클래스에 대한 예측 확률을 관측된 발생 빈도와 독립적으로 비교함으로써 전체 확률 분포(Complete Probability Distribution)에 대한 더욱 상세한 평가를 제공한다.

다중 클래스 브라이어 점수(Multiclass Brier Score)는 모든 가능한 클래스에 걸쳐 제곱 차이(Squared Difference)를 계산함으로써 이진 분류 공식을 확장한다. N개의 관측값과 C개의 클래스에 대해 BS = (1 / N) × Σᵢ Σ꜀(pᵢ꜀ − yᵢ꜀)²로 표현되며, 여기서 yᵢ꜀는 원-핫 인코딩된 정답 결과(One-Hot Encoded Ground-Truth Outcome)를 나타낸다. 별도의 스케일 조정을 적용하지 않은 이러한 공식은 0에서 2까지의 범위를 가지지만, 대안적인 정규화 규칙(Normalization Convention)은 서로 다른 수치 범위를 생성할 수 있다.

다중 레이블 분류(Multilabel Classification)의 보정 평가는 여러 레이블이 동시에 존재할 수 있기 때문에 일반적으로 각각의 레이블에 대한 예측 확률을 독립적으로 검토한다. 이후 레이블별 브라이어 점수(Label-Specific Brier Score)와 보정 오차는 매크로 평균(Macro Averaging), 마이크로 평균(Micro Averaging), 지원도 기반 가중 평균(Support-Weighted Averaging)을 통해 집계할 수 있다. 빈번하게 발생하는 레이블이 희귀 레이블(Rare Label)의 낮은 확률 보정 성능을 가릴 수 있으므로 이러한 집계 전략(Aggregation Strategy)은 신중하게 선택해야 한다.

클래스 불균형(Class Imbalance)은 보정 지표를 해석할 때 추가적인 문제를 발생시킨다. 희귀 양성 이벤트(Rare Positive Event)에 대해 매우 낮은 확률을 예측하는 모델은 제한적인 소수 클래스 인식 능력을 제공하면서도 상대적으로 작은 브라이어 점수를 달성할 수 있다. 따라서 의미 있는 확률적 성능을 확인하기 위해서는 클래스별 보정 분석(Class-Specific Calibration Analysis), 정밀도-재현율 평가(Precision-Recall Evaluation), 발생 비율 기반 확률 예측(Prevalence-Based Probability Forecast)과의 비교가 중요하다.

브라이어 기술 점수(Brier Skill Score, BSS)는 기준 예측(Reference Forecast)과 비교한 확률적 성능의 상대적인 측정값을 제공한다. 이는 일반적으로 기준 브라이어 점수가 0이 아니라는 조건에서 BSS = 1 − BSmodel / BSreference로 계산된다. 양수 값은 기준 예측보다 향상된 성능을 나타내며, 0은 동일한 성능을 나타내고, 음수 값은 기준 예측보다 낮은 확률적 예측 성능을 나타낸다.

여러 후처리 기법(Post-Processing Technique)은 모델 전체를 다시 학습할 필요 없이 확률 보정을 개선할 수 있다. 플랫 스케일링(Platt Scaling)은 모델 점수에 학습된 시그모이드 변환(Sigmoid Transformation)을 적용하는 반면, 등위 회귀(Isotonic Regression)는 점수와 관측 확률 사이의 유연한 단조 매핑(Monotonic Mapping)을 학습한다. 온도 스케일링(Temperature Scaling)은 소프트맥스 함수(Softmax Function)를 적용하기 전에 학습된 양의 온도 매개변수(Positive Temperature Parameter)를 사용하여 신경망 로짓(Neural Network Logit)을 조정한다.

온도 스케일링은 결과적인 확률 분포를 수정하면서 클래스 로짓의 순서를 유지하기 때문에 다중 클래스 신경망 분류기(Multiclass Neural Network Classifier)에 특히 유용하다. 결과적으로 일반적으로 예측 클래스 레이블, 상위 1개 정확도(Top-1 Accuracy), 상위 K개 정확도(Top-K Accuracy)를 변경하지 않는다. 그럼에도 불구하고 과도한 신뢰도를 감소시키거나 체계적으로 불충분한 신뢰도를 교정함으로써 신뢰도 보정(Confidence Calibration)을 상당히 개선할 수 있다.

보정 매개변수(Calibration Parameter)는 최종 평가 데이터셋(Final Evaluation Dataset)과 분리된 데이터를 사용하여 추정해야 한다. 테스트 관측값에 직접 보정 변환(Calibration Transformation)을 적합시키면 데이터 누출(Data Leakage)이 발생하고 낙관적으로 편향된 성능 추정값(Optimistically Biased Performance Estimate)이 생성된다. 전용 보정 데이터셋(Dedicated Calibration Dataset) 또는 적절한 교차 검증 절차(Cross-Validation Procedure)를 사용한 후, 보정된 모델에 대한 독립적인 평가(Independent Evaluation)를 수행해야 한다.

보정 평가의 실제 구현에서는 표준화된 기계학습 라이브러리(Machine Learning Library)를 활용할 수 있다. 사이킷런(Scikit-learn)은 신뢰성 분석을 위한 calibration_curve, 확률적 평가를 위한 brier_score_loss, 로그 손실을 위한 log_loss, 확률 보정을 위한 CalibratedClassifierCV를 제공한다. 기대 보정 오차는 예측 신뢰도를 여러 구간으로 그룹화하고, 해당 구간의 가중 절대 불일치(Weighted Absolute Discrepancy)를 계산함으로써 구현할 수 있다.

운영 환경(Production Environment)에서는 일반적인 분류 정확도가 상대적으로 안정적으로 유지되더라도 확률 보정 성능이 저하될 수 있다. 클래스 발생 비율, 센서 특성(Sensor Characteristic), 환경 조건(Environmental Condition), 입력 분포(Input Distribution)의 변화는 예측 확률과 실제 결과 사이의 관계를 변경할 수 있다. 보정 오차, 브라이어 점수, 신뢰성 특성(Reliability Characteristic)을 지속적으로 모니터링하면 재보정(Recalibration) 또는 모델 재학습(Model Retraining)이 필요한 시점을 식별하는 데 도움이 된다.

궁극적으로 확률 보정, 기대 보정 오차, 브라이어 점수는 확률적 분류 예측의 신뢰성과 품질에 대한 상호 보완적인 관점을 제공한다. 판별 지표(Discrimination Metric), 클래스별 성능 측정값(Class-Specific Performance Measurement), 운영 의사결정 요구사항(Operational Decision Requirement)과 함께 이러한 지표를 체계적으로 해석하면 신뢰할 수 있는 기계학습 벤치마킹(Trustworthy Machine Learning Benchmarking), 불확실성 인식 기반 의사결정(Uncertainty-Aware Decision-Making), 분류 시스템의 강건한 배포(Robust Deployment)를 지원할 수 있다.

## 02.10 Threshold Optimization [w/Code]

![](images/image22.png){width="7.268055555555556in" height="7.268055555555556in"}

임계값 최적화(Threshold Optimization)는 연속적인 예측 점수(Continuous Prediction Score)를 이산적인 분류 결정(Discrete Classification Decision)으로 변환하는 방법을 결정하는 분류 평가(Classification Evaluation)의 기본적인 구성 요소이다. 학습된 분류 모델은 확률 또는 신뢰도 점수(Confidence Score)를 생성할 수 있지만, 이러한 출력은 빈번하게 실행 가능한 예측(Actionable Prediction)으로 변환되어야 한다. 적절한 결정 임계값(Decision Threshold)을 선택하면 분류 동작에 통계적 성능 목표(Statistical Performance Objective)와 실제 운영 요구사항(Operational Requirement)을 반영할 수 있다.

이진 분류(Binary Classification)에서 결정 임계값은 양성 예측(Positive Prediction)과 음성 예측(Negative Prediction) 사이의 경계를 정의한다. 예측된 양성 클래스 확률(Positive-Class Probability)이 선택된 임계값과 같거나 이를 초과하면 해당 관측값은 양성으로 분류된다. 그렇지 않으면 음성으로 분류된다. 일반적으로 0.5의 임계값이 기본 설정(Default Setting)으로 사용되지만, 이러한 값이 모든 응용 분야에서 반드시 가장 적절한 분류 성능을 제공하는 것은 아니다.

결정 임계값을 변경하면 혼동 행렬(Confusion Matrix) 내 참 양성(True Positive), 참 음성(True Negative), 거짓 양성(False Positive), 거짓 음성(False Negative)의 분포에 직접적인 영향을 미친다. 임계값을 낮추면 일반적으로 양성 예측의 수가 증가하여 재현율(Recall)이 향상될 수 있지만 거짓 양성도 증가한다. 임계값을 높이면 일반적으로 양성 예측이 감소하여 정밀도(Precision)가 향상될 수 있지만 누락된 양성 관측값의 수도 증가한다.

각각의 관측값에 장비 고장 확률(Equipment Failure Probability)을 할당하는 산업용 고장 탐지 시스템(Industrial Fault Detection System)을 고려해 보자. 0.5의 임계값은 많은 잠재적 고장을 식별하면서 다수의 불필요한 유지보수 경보(Maintenance Alert)를 생성할 수 있다. 임계값을 0.8로 높이면 잘못된 경보(False Alert)를 감소시킬 수 있지만 진행 중인 고장을 놓칠 수 있다. 따라서 적절한 임계값은 누락된 고장과 불필요한 검사(Unnecessary Inspection)가 초래하는 상대적인 결과에 의존한다.

임계값 최적화는 주요 평가 목표(Primary Evaluation Objective)를 정의하는 것에서 시작해야 한다. 서로 다른 응용 분야는 전체 정확도(Overall Accuracy), 소수 클래스 재현율(Minority-Class Recall), 예측 정밀도(Prediction Precision), 균형 정확도(Balanced Accuracy), 또는 운영 비용 절감(Operational Cost Reduction)을 우선시할 수 있다. 이러한 목표는 서로 다른 운영점(Operating Point)을 선호할 수 있으므로 임계값 선택을 의도된 응용 분야와 요구사항에 독립적인 보편적 수치 계산 절차로 취급해서는 안 된다.

체계적인 임계값 탐색(Systematic Threshold Search)은 다양한 후보 임계값(Candidate Threshold)에 걸쳐 분류 성능을 평가한다. 확률 기반 분류기(Probability-Based Classifier)의 경우 후보 임계값은 0과 1 사이의 구간에서 선택할 수 있다. 각각의 임계값에서 연속적인 예측 확률은 이진 예측(Binary Prediction)으로 변환되며, 이에 대응하는 평가 지표(Evaluation Metric)가 계산된다. 결과적인 측정값은 서로 다른 운영점에 걸쳐 분류 성능이 어떻게 변화하는지를 보여준다.

격자 탐색(Grid Search)은 0.01 단위의 증가량과 같이 사전에 정의된 간격에서 임계값을 평가함으로써 임계값 최적화를 위한 간단한 접근 방식을 제공한다. 이러한 방법은 구현하기 쉽지만, 지나치게 성긴 탐색 격자(Search Grid)는 잠재적으로 더욱 우수한 운영점을 놓칠 수 있다. 대안적인 접근 방식은 임계값이 특정 예측 점수를 통과할 때만 분류 할당(Classification Assignment)이 변경된다는 특성을 활용하여 고유한 예측 점수(Unique Prediction Score)를 후보 임계값으로 평가한다.

정확도 기반 임계값 최적화(Accuracy-Based Threshold Optimization)는 올바르게 분류된 관측값의 비율을 최대화하는 임계값을 선택한다. 이러한 접근 방식은 클래스 분포(Class Distribution)와 분류 오류 비용(Classification Error Cost)이 비교적 균형을 이루는 경우 적절할 수 있다. 그러나 심각한 불균형 분류 문제(Highly Imbalanced Classification Problem)에서는 정확도를 최대화하는 과정이 주로 다수 클래스(Majority Class)를 예측하는 임계값을 선호하여 중요한 소수 클래스 관측값에 대한 불충분한 인식으로 이어질 수 있다.

F1 기반 임계값 최적화(F1-Based Threshold Optimization)는 정밀도와 재현율의 조화 평균(Harmonic Mean)을 최대화하는 운영점을 식별한다. 이러한 접근 방식은 거짓 양성과 거짓 음성 예측을 모두 고려해야 하고 참 음성 예측이 평가 목표에서 상대적으로 덜 중요한 경우에 특히 유용하다. 그럼에도 불구하고 F1 점수(F1 Score)를 최대화하는 임계값이 반드시 운영 비용을 최소화하거나 응용 분야별 안전 요구사항(Application-Specific Safety Requirement)을 충족하는 것은 아니다.

F-베타 점수(F-beta Score)는 정밀도와 재현율에 서로 다른 상대적 우선순위(Relative Priority)를 부여할 수 있도록 임계값 최적화를 확장한다. 1보다 큰 베타(Beta) 값을 선택하면 재현율이 강조되므로 양성 이벤트의 누락이 특히 바람직하지 않은 응용 분야에 더욱 적합한 임계값을 생성한다. 0과 1 사이의 베타 값을 선택하면 정밀도가 강조되므로 과도한 거짓 양성 예측이 상당한 운영 부담(Operational Burden)을 초래하는 응용 분야를 지원한다.

균형 정확도(Balanced Accuracy)는 클래스 분포가 불균등한 경우 대안적인 최적화 목표(Optimization Objective)를 제공한다. 이진 분류에서 균형 정확도는 민감도(Sensitivity)와 특이도(Specificity)의 산술 평균(Arithmetic Mean)으로 계산된다. 균형 정확도를 최대화하는 임계값을 선택하면 양성 클래스와 음성 클래스의 인식에 동일한 중요도를 부여하여 일반적인 정확도 최적화(Accuracy Optimization)가 다수 클래스를 선호하는 경향을 감소시킨다.

유든 J 통계량(Youden\'s J Statistic)은 민감도와 특이도 사이의 관계를 기반으로 하는 임계값 선택 방법(Threshold Selection Method)을 제공한다. 이는 수학적으로 J = Sensitivity + Specificity − 1로 정의되며, TPR − FPR과 동일하다. 이러한 통계량을 최대화하면 수신자 조작 특성 곡선(Receiver Operating Characteristic Curve, ROC Curve)의 무작위 분류 대각선(Random-Classification Diagonal)으로부터 가장 큰 수직 거리(Vertical Separation)를 가지는 운영점을 식별할 수 있다.

유든 J 통계량을 최대화하는 것은 이진 균형 정확도(Binary Balanced Accuracy)를 최대화하는 것과 수학적으로 동일하다. 이는 균형 정확도가 (J + 1) / 2와 같기 때문이다. 그러나 두 최적화 목표 모두 클래스 발생 비율(Class Prevalence)이나 불균등한 운영 오류 비용(Unequal Operational Error Cost)을 명시적으로 반영하지 않는다. 따라서 이러한 방법을 통해 선택된 임계값은 운영 환경(Operational Environment)에 배포하기 전에 분류 결정이 초래하는 실제적인 결과를 기준으로 평가해야 한다.

수신자 조작 특성 분석(Receiver Operating Characteristic Analysis, ROC Analysis)은 임계값 의존적 분류 동작(Threshold-Dependent Classification Behavior)을 검토하기 위한 체계적인 프레임워크(Systematic Framework)를 제공한다. ROC 곡선의 각각의 점은 참 양성률(True Positive Rate, TPR)과 거짓 양성률(False Positive Rate, FPR) 사이의 특정 관계에 대응한다. 평가자는 사전에 정의된 응용 분야의 제약조건(Application Constraint)에서 양성 이벤트 탐지와 잘못된 양성 예측 사이의 허용 가능한 균형을 달성하는 운영점을 선택할 수 있다.

정밀도-재현율 분석(Precision-Recall Analysis)은 불균형 분류 문제에서 임계값 최적화를 수행하는 데 특히 유용하다. 정밀도-재현율 곡선(Precision-Recall Curve)은 여러 후보 임계값에 걸쳐 양성 예측의 신뢰성(Positive Prediction Reliability)과 탐지 완전성(Detection Completeness)이 어떻게 변화하는지를 보여준다. ROC 분석과 달리 정밀도에 대한 클래스 발생 비율의 영향을 직접적으로 반영하므로 양성 이벤트가 드물고 잘못된 경보가 상당한 운영 작업량(Operational Workload)을 발생시키는 경우 특히 유용한 정보를 제공한다.

100개의 양성 사례와 900개의 음성 사례를 포함하는 1,000개의 관측값으로 평가되는 분류 모델을 고려해 보자. 임계값이 0.3인 경우 모델은 90개의 참 양성을 식별하고 90개의 거짓 양성을 생성한다. 재현율은 90%, 정밀도는 50%, F1 점수는 약 64.29%가 된다. 이러한 운영점은 상대적으로 높은 잘못된 경보 발생 빈도(False Alert Frequency)를 허용하면서 탐지 완전성을 강조한다.

임계값이 0.6인 경우 동일한 모델이 80개의 참 양성을 식별하고 20개의 거짓 양성을 생성한다고 가정해 보자. 재현율은 80%로 감소하는 반면 정밀도는 80%로 증가하여 80%의 F1 점수를 생성한다. 이러한 임계값은 정밀도와 재현율 사이에서 더욱 우수한 균형을 제공하지만, 탐지된 양성 관측값의 감소는 엄격한 탐지 요구사항(Strict Detection Requirement)을 가진 응용 분야에서 여전히 허용되지 않을 수 있다.

임계값이 0.8인 경우 모델이 60개의 참 양성을 식별하고 5개의 거짓 양성을 생성한다고 가정해 보자. 정밀도는 약 92.31%로 증가하는 반면 재현율은 60%로 감소하여 약 72.73%의 F1 점수를 생성한다. 이러한 운영점을 비교하면 선호되는 임계값이 평가 목표에서 정밀도, 재현율 또는 두 지표의 결합된 성능(Combined Performance) 중 무엇을 강조하는지에 따라 달라진다는 것을 알 수 있다.

제약조건 기반 임계값 최적화(Constraint-Based Threshold Optimization)는 단순히 개별 지표를 최대화하는 대신 사전에 정의된 성능 요구사항(Predefined Performance Requirement)을 충족하는 운영점을 선택한다. 예를 들어 산업용 검사 시스템(Industrial Inspection System)은 불필요한 검사를 최소화하면서 최소 95%의 재현율을 요구할 수 있다. 최적화 절차는 재현율 요구사항을 충족하는 실행 가능한 임계값(Feasible Threshold)을 식별한 후, 가장 우수한 부차적 성능(Secondary Performance)을 제공하는 임계값을 선택한다.

비용 민감형 임계값 최적화(Cost-Sensitive Threshold Optimization)는 거짓 양성과 거짓 음성 예측이 초래하는 불균등한 결과를 반영한다. 올바른 예측에 대한 관련 비용이 0인 경우, 경험적 분류 비용(Empirical Classification Cost)은 Total Cost = C_FP × FP + C_FN × FN으로 표현할 수 있다. 여기서 C_FP와 C_FN은 각각 개별 거짓 양성 예측과 거짓 음성 예측에 관련된 비용을 나타낸다.

보정된 확률(Calibrated Probability)을 생성하는 이진 분류기의 경우 일정한 오분류 비용(Constant Misclassification Cost)을 가정하면 최적 결정 임계값(Optimal Decision Threshold)을 해석적으로 도출할 수 있다. 올바른 결정에 대한 비용이 0인 경우 임계값은 C_FP / (C_FP + C_FN)으로 계산된다. 거짓 음성의 비용이 거짓 양성 비용의 9배인 경우 결과적인 임계값은 0.1이 되며, 이는 양성 이벤트 누락을 방지하는 것이 더욱 중요하다는 점을 반영한다.

확률 보정(Probability Calibration)은 해석적으로 도출된 임계값(Analytically Derived Threshold)의 해석에 상당한 영향을 미친다. 0.8의 예측 확률은 비교 가능한 예측에서 약 80%의 관측 이벤트 발생 빈도(Observed Event Frequency)에 대응해야 한다. 확률 추정값이 제대로 보정되지 않은 경우 이론적인 비용 관계(Theoretical Cost Relationship)로부터 도출된 임계값은 부적절한 결정을 생성할 수 있다. 따라서 경험적 검증(Empirical Validation)과 확률 보정은 비용 기반 임계값 선택(Cost-Based Threshold Selection)과 함께 수행되어야 한다.

클래스 발생 비율은 결정 임계값의 운영상 적합성(Operational Suitability)에도 영향을 미친다. 민감도와 특이도가 변화하지 않더라도 양성 클래스 발생 비율이 감소하면 정밀도가 상당히 감소할 수 있다. 결과적으로 과거 데이터셋(Historical Dataset)을 사용하여 최적화된 임계값은 운영 클래스 분포(Operational Class Distribution)가 변화할 때 부적합해질 수 있다. 적절한 분류 동작을 유지하기 위해서는 대표성 있는 검증 데이터(Representative Validation Data)와 지속적인 성능 모니터링(Continuous Performance Monitoring)이 필수적이다.

다중 클래스 임계값 최적화(Multiclass Threshold Optimization)는 분류 모델이 일반적으로 가장 높은 예측 확률과 연결된 클래스를 선택하기 때문에 추가적인 복잡성을 발생시킨다. 가장 높은 점수를 가진 예측을 수락하거나 거부할지를 결정하기 위해 신뢰도 임계값(Confidence Threshold)을 적용할 수 있다. 클래스별 임계값(Class-Specific Threshold)도 사용할 수 있지만, 여러 클래스가 동시에 임계값을 충족하거나 어떠한 클래스도 충족하지 않는 상황을 해결하기 위한 명시적인 결정 규칙(Explicit Decision Rule)이 필요하다.

다중 레이블 분류(Multilabel Classification)에서는 여러 범주가 하나의 관측값에 동시에 적용될 수 있기 때문에 개별 레이블에 독립적인 결정 임계값(Independent Decision Threshold)을 할당할 수 있다. 전역 임계값(Global Threshold)은 구현을 단순화하는 반면, 레이블별 임계값(Label-Specific Threshold)은 레이블 발생 비율(Label Prevalence), 예측 분포(Prediction Distribution), 운영상 중요도(Operational Importance)의 차이를 수용한다. 그러나 다수의 독립적인 임계값을 최적화하면 특히 희귀 레이블(Rare Label)에 대한 검증 사례가 제한적인 경우 과적합 위험(Overfitting Risk)이 증가할 수 있다.

선택적 분류(Selective Classification)는 신뢰도가 불충분한 경우 모델이 예측을 보류(Abstention)할 수 있도록 함으로써 임계값 최적화를 확장한다. 수락 임계값(Acceptance Threshold)을 높이면 일반적으로 예측 커버리지(Prediction Coverage)가 감소하는 반면, 수락된 예측의 정확도는 향상될 수 있다. 위험-커버리지 분석(Risk-Coverage Analysis)은 이러한 관계를 평가하며, 불확실한 관측값에 대해 인간의 검토(Human Review) 또는 추가적인 정보를 요청할 수 있는 시스템에서 임계값 선택을 지원한다.

임계값 최적화는 최종 테스트 데이터셋(Final Test Dataset)과 독립적인 데이터를 사용하여 수행해야 한다. 테스트 결과로부터 직접 임계값을 선택하면 데이터 누출(Data Leakage)이 발생하고 낙관적으로 편향된 성능 추정값(Optimistically Biased Performance Estimate)이 생성된다. 신뢰할 수 있는 평가 작업 흐름(Evaluation Workflow)은 모델 학습(Model Training), 임계값 선택(Threshold Selection), 최종 테스트(Final Testing)를 분리하여 보고된 분류 성능이 이전에 확립된 결정 정책(Decision Policy)의 동작을 반영하도록 보장한다.

교차 검증(Cross-Validation)은 사용 가능한 데이터셋이 상대적으로 작은 경우 임계값 선택의 신뢰성을 향상시킬 수 있다. 폴드 외부 예측 점수(Out-of-Fold Prediction Score)는 각각의 학습 파티션(Training Partition)에서 제외된 관측값에 대해 평가된 모델로부터 수집할 수 있다. 이러한 점수는 학습 데이터에 대한 예측에 직접적으로 의존하지 않고 임계값 최적화를 지원한다. 모델 하이퍼파라미터(Model Hyperparameter)와 임계값을 모두 최적화해야 하는 경우 중첩 교차 검증(Nested Cross-Validation)은 더욱 엄격한 평가를 제공할 수 있다.

가장 높은 측정 성능과 연결된 임계값을 해석할 때는 통계적 불확실성(Statistical Uncertainty)을 고려해야 한다. 인접한 임계값 사이의 작은 차이는 의미 있는 성능 향상보다는 무작위 표본 변동(Random Sampling Variation)으로 인해 발생할 수 있다. 부트스트랩 재표본 추출(Bootstrap Resampling), 반복 검증(Repeated Validation), 신뢰 구간(Confidence Interval)은 안정적인 운영 영역(Stable Operating Region)을 식별하고 잠재적으로 신뢰성이 낮은 수치적 최적값(Numerical Optimum)에 대한 의존성을 감소시키는 데 도움이 된다.

임계값 최적화의 실제 구현에서는 사이킷런(Scikit-learn)과 같은 기계학습 라이브러리(Machine Learning Library)를 활용할 수 있다. roc_curve와 precision_recall_curve를 포함하는 함수는 임계값 의존적 평가 측정값(Threshold-Dependent Evaluation Measurement)을 제공하며, f1_score, fbeta_score, balanced_accuracy_score, matthews_corrcoef는 목표별 최적화(Objective-Specific Optimization)를 지원한다. TunedThresholdClassifierCV는 교차 검증 기반 이진 결정 임계값 조정(Cross-Validated Binary Decision Threshold Tuning)을 위한 통합적인 접근 방식을 제공한다.

구현 과정에서는 이전에 생성된 클래스 레이블(Class Label)에만 의존하는 대신 연속적인 예측 점수를 유지해야 한다. 후보 임계값은 임계값과 동일한 점수의 명시적인 처리를 포함하여 일관되게 적용되어야 한다. 평가 절차는 정의되지 않은 정밀도 값(Undefined Precision Value), 누락된 클래스(Missing Class), 동일한 예측 점수(Tied Prediction Score), 어떠한 후보 임계값도 요구되는 운영 제약조건(Operational Constraint)을 충족하지 못하는 상황도 처리해야 한다.

운영 환경(Production Environment)에서 임계값 최적화는 일회성 구성 절차(One-Time Configuration Procedure)가 아니라 분류 모델 수명주기(Classification Model Lifecycle)의 일부로 간주해야 한다. 입력 분포(Input Distribution), 클래스 발생 비율, 확률 보정, 운영 비용의 변화는 기존 임계값의 적합성을 변경할 수 있다. 혼동 행렬 구성 요소(Confusion Matrix Component), 경보 발생 빈도(Alert Frequency), 재현율, 정밀도, 기대 비용(Expected Cost)을 모니터링하면 임계값 조정(Threshold Adjustment)이 필요한 시점을 식별하는 데 도움이 된다.

궁극적으로 임계값 최적화는 통계적 예측 능력(Statistical Prediction Capability)과 운영상 분류 결정(Operational Classification Decision) 사이의 연결 관계를 확립한다. 효과적인 임계값 선택을 위해서는 평가 지표, 확률 보정, 클래스 불균형(Class Imbalance), 오류 비용(Error Cost), 통계적 불확실성, 배포 제약조건(Deployment Constraint)에 대한 통합적인 이해가 필요하다. 신중하게 검증된 결정 임계값은 신뢰할 수 있는 벤치마킹(Reliable Benchmarking), 의미 있는 성능 비교(Meaningful Performance Comparison), 강건한 응용 분야별 의사결정(Robust Application-Specific Decision-Making)을 지원한다.

## 02.11 Cost Sensitive Evaluation [w/Code]

![](images/image23.png){width="7.268055555555556in" height="7.268055555555556in"}

비용 민감형 평가(Cost-Sensitive Evaluation)는 서로 다른 예측 결과가 초래하는 불균등한 결과를 반영하는 분류 평가(Classification Assessment)의 전문적인 접근 방식이다. 일반적인 분류 지표(Classification Metric)는 실제적인 영향과 관계없이 잘못된 예측을 동일하게 중요한 것으로 취급하는 경우가 많다. 반면 비용 민감형 평가는 분류 결과(Classification Outcome)에 명시적인 비용을 할당함으로써 운영적, 경제적, 안전 관련 목표에 따라 모델 성능을 평가할 수 있도록 한다.

실제 기계학습 응용 분야(Machine Learning Application)에서는 서로 다른 분류 오류(Classification Error)가 상당히 다른 결과를 초래하는 경우가 많다. 누락된 장비 고장(Equipment Failure)은 고가의 수리 비용과 생산 중단(Production Interruption)을 초래할 수 있는 반면, 불필요한 유지보수 검사(Maintenance Inspection)는 상대적으로 적은 비용을 발생시킬 수 있다. 마찬가지로 잘못된 사기 탐지 결정(Fraud Detection Decision)은 재정적 손실(Financial Loss)이나 불필요한 거래 제한(Transaction Restriction)을 초래할 수 있다. 따라서 평가는 이러한 결과의 상대적인 중요도를 반영해야 한다.

혼동 행렬(Confusion Matrix)은 이진 분류(Binary Classification)에서 비용 민감형 평가를 수행하기 위한 기본적인 구조를 제공한다. 참 양성(True Positive), 참 음성(True Negative), 거짓 양성(False Positive), 거짓 음성(False Negative)이라는 네 가지 구성 요소는 서로 다른 예측 결과(Prediction Outcome)를 나타낸다. 각각의 구성 요소에 개별적인 비용을 할당함으로써 평가자는 통계적 정확성(Statistical Correctness)에만 의존하지 않고 일반적인 분류 결과를 운영상 결과(Operational Consequence)에 대한 정량적 측정값으로 변환할 수 있다.

이진 분류 비용 행렬(Binary Classification Cost Matrix)은 실제 클래스와 예측 클래스의 각각의 조합에 관련된 비용을 정의한다. 이러한 비용은 일반적으로 C_TP, C_TN, C_FP, C_FN으로 표현되며, 각각 참 양성, 참 음성, 거짓 양성, 거짓 음성 결과에 대응한다. 올바른 예측에는 빈번하게 0의 비용이 할당되지만, 실제 응용 분야에서는 올바른 결정에도 검사(Inspection), 개입(Intervention), 또는 처리 비용(Processing Expense)이 관련될 수 있다.

전체 분류 비용(Total Classification Cost)은 혼동 행렬의 각각의 구성 요소에 해당 비용을 곱하고 결과적인 값을 합산함으로써 계산된다. 수학적 표현은 Total Cost = C_TP × TP + C_TN × TN + C_FP × FP + C_FN × FN이다. 이러한 공식은 서로 다른 예측 결과(Heterogeneous Prediction Consequence)를 하나의 정량적 평가 측정값(Quantitative Evaluation Measurement)에 통합하기 위한 통합 프레임워크(Unified Framework)를 제공한다.

올바른 예측에 대한 관련 비용이 0인 경우 전체 비용 공식(Total Cost Formulation)은 Total Cost = C_FP × FP + C_FN × FN으로 단순화된다. 이러한 단순화된 표현은 평가가 오분류 결과(Misclassification Consequence)에만 초점을 맞추는 경우 특히 유용하다. 그러나 성공적인 탐지가 고가의 시정 조치(Corrective Action) 또는 추가적인 운영 자원(Operational Resource)을 필요로 하는 경우 올바른 예측에 대한 비용을 0으로 가정하는 것은 부적절할 수 있다.

100개의 실제 장비 고장과 9,900개의 정상 상태를 포함하는 10,000개의 관측값으로 구성된 산업용 고장 탐지 데이터셋(Industrial Fault Detection Dataset)을 고려해 보자. 모델 A는 80개의 고장을 올바르게 탐지하고, 20개의 고장을 누락하며, 50개의 잘못된 경보(False Alert)를 생성한다. 모델 B는 95개의 고장을 올바르게 탐지하고, 5개의 고장을 누락하며, 200개의 잘못된 경보를 생성한다. 이러한 모델은 탐지 완전성(Detection Completeness)과 잘못된 경보 발생 빈도(False Alert Frequency) 사이에서 서로 다른 상충관계(Trade-Off)를 보여준다.

누락된 각각의 장비 고장이 10,000달러의 추정 비용(Estimated Cost)을 발생시키고, 각각의 불필요한 검사(Unnecessary Inspection)에 100달러의 비용이 발생한다고 가정해 보자. 모델 A는 20 × 10,000 + 50 × 100의 전체 분류 비용을 생성하며, 결과적으로 205,000달러가 된다. 모델 B는 동일한 평가 조건(Evaluation Condition)에서 5 × 10,000 + 200 × 100의 전체 비용을 생성하며, 결과적으로 70,000달러가 된다.

모델 A는 99.30%의 전체 분류 정확도(Overall Classification Accuracy)를 달성하는 반면, 모델 B는 97.95%의 정확도를 달성한다. 더 낮은 정확도에도 불구하고 모델 B는 추정 분류 비용을 135,000달러만큼 절감하며, 이는 약 65.85%의 비용 절감에 해당한다. 이러한 사례는 일반적인 분류 정확도를 최대화하는 것이 반드시 경제적으로 가장 유리하거나 운영상 가장 적합한 분류 모델을 생성하는 것은 아니라는 점을 보여준다.

평균 분류 비용(Average Classification Cost)은 서로 다른 수의 관측값을 포함하는 평가 데이터셋(Evaluation Dataset) 사이의 비교를 용이하게 하는 정규화된 측정값(Normalized Measurement)을 제공한다. 이는 전체 분류 비용을 평가된 관측값의 수로 나누어 계산한다. 앞서 설명한 사례에서 모델 A는 관측값당 20.50달러의 평균 비용을 생성하는 반면, 모델 B는 관측값당 7달러의 평균 비용을 생성한다.

기대 분류 비용(Expected Classification Cost)은 서로 다른 예측 결과의 확률을 반영함으로써 경험적 비용 계산(Empirical Cost Calculation)을 확장한다. 올바른 예측에 대한 비용이 0인 이진 분류에서 관측값당 기대 비용은 C_FN × p × FNR + C_FP × (1 − p) × FPR로 표현할 수 있다. 여기서 p는 양성 클래스 발생 비율(Positive-Class Prevalence), FNR은 거짓 음성률(False Negative Rate), FPR은 거짓 양성률(False Positive Rate)을 나타낸다.

이러한 기대 비용 공식(Expected Cost Formulation)은 운영상 분류 비용이 모델 성능(Model Performance)과 기저 클래스 분포(Underlying Class Distribution)에 모두 의존한다는 것을 보여준다. 거짓 양성률과 거짓 음성률이 변화하지 않더라도 양성 클래스 발생 비율의 변화는 기대 비용을 상당히 변화시킬 수 있다. 따라서 비용 민감형 평가는 의도된 배포 환경(Deployment Environment)에서 예상되는 조건을 정확하게 나타내는 클래스 분포를 사용해야 한다.

비용 비율(Cost Ratio)은 서로 다른 분류 오류의 상대적인 중요도를 편리하게 표현하는 방법을 제공한다. 예를 들어 거짓 음성 비용(False Negative Cost)이 1,000달러이고 거짓 양성 비용(False Positive Cost)이 100달러인 경우 10 대 1의 비용 비율이 설정된다. 가정된 상대적 비용(Relative Cost)이 문서화되고 정당화된다면 이러한 비율은 정확한 금전적 추정값(Monetary Estimate)을 사용할 수 없는 경우에도 의미 있는 모델 비교(Model Comparison)를 지원할 수 있다.

결정 임계값 최적화(Decision Threshold Optimization)는 분류 임계값을 변경함으로써 거짓 양성과 거짓 음성 예측 사이의 균형을 수정하기 때문에 비용 민감형 평가에서 핵심적인 역할을 한다. 낮은 임계값은 일반적으로 양성 이벤트 탐지(Positive-Event Detection)를 증가시키면서 추가적인 잘못된 경보를 생성한다. 높은 임계값은 일반적으로 잘못된 경보를 감소시키면서 양성 이벤트가 누락될 가능성을 증가시킨다. 선호되는 운영점(Operating Point)은 기대 운영 비용(Expected Operational Cost)을 최소화한다.

보정된 확률(Calibrated Probability)을 생성하는 이진 분류기의 경우 일정한 오분류 비용(Constant Misclassification Cost)과 올바른 예측에 대한 비용이 0이라는 조건에서 최적 결정 임계값(Optimal Decision Threshold)을 도출할 수 있다. 임계값은 C_FP / (C_FP + C_FN)으로 계산된다. 거짓 음성 비용이 거짓 양성 비용보다 상당히 큰 경우 결과적인 임계값은 상대적으로 낮아지며, 더욱 빈번한 양성 분류(Positive Classification)를 유도한다.

예를 들어 거짓 음성에 900달러의 비용이 발생하고 거짓 양성에 100달러의 비용이 발생하는 경우, 이러한 가정에서 최적 확률 임계값(Optimal Probability Threshold)은 100 / (100 + 900)으로 계산되어 0.1이 된다. 따라서 예측 양성 클래스 확률(Predicted Positive-Class Probability)이 0.2인 관측값은 일반적인 0.5의 임계값에서는 음성 분류 결과를 생성하더라도 양성으로 분류되어야 한다.

올바른 예측에도 비용이 발생하는 경우 임계값 도출(Threshold Derivation)은 전체 비용 행렬(Complete Cost Matrix)을 고려해야 한다. 양성으로 예측하는 기대 비용은 p × C_TP + (1 − p) × C_FP이며, 음성으로 예측하는 기대 비용은 p × C_FN + (1 − p) × C_TN이다. 분류 결정(Classification Decision)은 더욱 낮은 조건부 기대 비용(Conditional Expected Cost)과 연결된 행동을 선택해야 한다.

확률 보정(Probability Calibration)은 분류 결정이 기대 비용 계산으로부터 도출되는 경우 특히 중요하다. 제대로 보정되지 않은 확률 추정값(Poorly Calibrated Probability Estimate)은 기저 분류 모델이 우수한 판별 성능(Discrimination Performance)을 나타내더라도 부적절한 결정을 생성할 수 있다. 따라서 예측 확률이 운영 의사결정(Operational Decision-Making)에 직접적인 영향을 미치는 경우 보정 기법(Calibration Technique)과 독립적인 검증(Independent Validation)을 비용 민감형 평가에 통합해야 한다.

비용 곡선(Cost Curve)은 서로 다른 비용 비율과 클래스 분포에 걸쳐 분류 성능을 검토하기 위한 프레임워크를 제공한다. 단일한 가정 비용 구성(Assumed Cost Configuration)에서 분류기를 평가하는 대신 비용 곡선은 대안적인 운영 조건(Alternative Operating Condition)에 따라 기대 비용이 어떻게 변화하는지를 보여준다. 이러한 접근 방식은 미래 운영 환경이나 분류 오류의 상대적인 결과가 불확실한 경우에 특히 유용하다.

수신자 조작 특성 분석(Receiver Operating Characteristic Analysis, ROC Analysis)도 비용 민감형 임계값 선택(Cost-Sensitive Threshold Selection)을 지원할 수 있다. 고정된 클래스 발생 비율과 일정한 오분류 비용에 대해 동일 기대 비용선(Lines of Equal Expected Cost)을 ROC 공간(ROC Space) 내에 표현할 수 있다. 이러한 선의 기울기(Slope)는 거짓 양성 비용, 거짓 음성 비용, 클래스 발생 비율 사이의 관계에 의존한다. 적절한 운영점은 사용 가능한 임계값 의존적 분류 결과(Threshold-Dependent Classification Outcome) 중 기대 비용을 최소화한다.

정밀도-재현율 분석(Precision-Recall Analysis)은 양성 이벤트가 드물고 잘못된 경보가 상당한 운영 비용을 발생시키는 경우 상호 보완적인 정보를 제공한다. 정밀도(Precision)와 재현율(Recall)은 경제적 비용(Economic Cost)을 직접적으로 나타내지는 않지만, 이러한 비용을 발생시키는 탐지 동작(Detection Behavior)을 설명하는 데 도움이 된다. 정밀도-재현율 측정값과 명시적인 비용 계산을 결합하면 소수 클래스 인식(Minority-Class Recognition)과 운영 효율성(Operational Efficiency)에 대한 더욱 포괄적인 평가를 제공할 수 있다.

비용 민감형 평가는 C × C개의 요소를 포함하는 비용 행렬을 통해 다중 클래스 분류(Multiclass Classification)로 확장할 수 있다. 여기서 C는 클래스의 수를 나타낸다. 각각의 행렬 요소(Matrix Element)는 관측값이 실제로 다른 클래스에 속할 때 특정 클래스로 예측하는 것과 관련된 비용을 지정한다. 이러한 표현은 서로 다른 유형의 오분류가 상당히 다른 결과를 초래하는 분류 문제를 수용한다.

예를 들어 산업용 진단 시스템(Industrial Diagnostic System)은 정상 작동(Normal Operation), 경미한 기계적 성능 저하(Minor Mechanical Degradation), 전기적 고장(Electrical Fault), 치명적인 장비 고장(Critical Equipment Failure)을 구분할 수 있다. 치명적인 고장을 정상으로 잘못 분류하면 심각한 결과를 초래할 수 있는 반면, 두 가지 경미한 고장 범주를 혼동하는 것은 상대적으로 제한적인 추가 비용을 발생시킬 수 있다. 다중 클래스 비용 행렬(Multiclass Cost Matrix)은 이러한 비대칭적 분류 결과(Asymmetric Classification Consequence)를 명시적으로 표현한다.

다중 클래스 확률 분포(Multiclass Probability Distribution)가 주어진 경우 특정 클래스를 예측하는 기대 비용은 실제 클래스 확률과 이에 대응하는 예측 비용의 곱을 합산함으로써 계산된다. 최적 예측(Optimal Prediction)은 사용 가능한 모든 클래스에 걸쳐 이러한 기대 비용을 최소화한다. 일반적인 최댓값 인덱스 분류(Argmax Classification)와 달리 이러한 결정 규칙(Decision Rule)은 가장 높은 예측 확률과 연결된 클래스가 아닌 다른 클래스를 선택할 수 있다.

다중 레이블 분류(Multilabel Classification)에서 비용 민감형 평가는 개별 레이블에 별도의 거짓 양성 비용과 거짓 음성 비용을 할당할 수 있다. 이러한 접근 방식은 특정 레이블 하나를 누락하는 것이 다른 레이블을 누락하는 것보다 상당히 큰 결과를 초래하는 상황을 수용한다. 레이블 수준 비용(Label-Level Cost)이 가산적(Additive)인 경우 전체 평가 비용(Total Evaluation Cost)은 모든 관측값과 레이블에 걸쳐 해당 비용을 집계함으로써 계산할 수 있다.

그러나 분류 오류의 조합이 상호작용하는 결과(Interacting Consequence)를 생성하는 경우 가산적 비용 공식(Additive Cost Formulation)은 불충분할 수 있다. 서로 관련된 두 가지 장비 이상 상태(Equipment Abnormality)를 동시에 누락하면 각각의 개별 비용을 합산한 것보다 상당히 큰 운영 비용이 발생할 수 있다. 이러한 상황에서는 레이블, 시스템 상태(System Condition), 운영 결과(Operational Outcome) 사이의 의존성을 명시적으로 표현하는 관측값별 비용 함수(Observation-Specific Cost Function) 또는 결합 비용 함수(Joint Cost Function)가 필요하다.

비용 민감형 평가와 비용 민감형 학습(Cost-Sensitive Learning)은 구분되어야 한다. 비용 민감형 학습은 클래스 가중치(Class Weight), 샘플 가중치(Sample Weight), 가중 손실 함수(Weighted Loss Function), 또는 비용이 높은 예측 오류를 강조하는 기타 메커니즘을 통해 모델 학습을 수정한다. 반면 비용 민감형 평가는 학습 이후 예측의 결과를 측정한다. 따라서 일반적인 방식으로 학습된 모델도 기존 학습 절차(Training Procedure)를 수정하지 않고 비용 민감형 프레임워크(Cost-Sensitive Framework)를 사용하여 평가할 수 있다.

학습 과정에서 클래스 가중치 적용(Class Weighting)이 자동으로 최소 운영 분류 비용(Minimum Operational Classification Cost)을 보장하는 것은 아니다. 가중 학습(Weighted Learning)은 비용이 높은 오류 범주의 인식 능력을 향상시키면서 동시에 확률 보정과 예측 분포(Prediction Distribution)에 영향을 미칠 수 있다. 따라서 비용 민감형 목표(Cost-Sensitive Objective)를 사용하여 학습된 모델도 대표성 있는 운영 조건에서 독립적인 평가, 필요한 경우 확률 보정, 결정 임계값 최적화를 수행해야 한다.

비용 추정(Cost Estimation)은 비용 민감형 평가에서 가장 어려운 측면 중 하나이다. 유지보수 인건비(Maintenance Labor Cost), 교체 부품(Replacement Component), 검사 자원(Inspection Resource)을 포함하는 직접 비용(Direct Expense)은 상대적으로 쉽게 정량화할 수 있다. 생산 중단, 고객 불만(Customer Dissatisfaction), 평판 손상(Reputational Damage), 장기적인 신뢰성 저하(Long-Term Reliability Degradation)와 같은 간접적 결과(Indirect Consequence)는 더욱 포괄적인 운영 분석(Operational Analysis)과 신중하게 문서화된 가정(Documented Assumption)을 필요로 할 수 있다.

모든 분류 결과를 금전적 가치(Monetary Value)로 의미 있게 표현할 수 있는 것은 아니다. 안전 필수 응용 분야(Safety-Critical Application)는 경제적 절감과 교환할 수 없는 의무적인 탐지 요구사항(Mandatory Detection Requirement), 규제 의무(Regulatory Obligation), 또는 허용할 수 없는 위험 경계(Unacceptable Risk Boundary)를 부과할 수 있다. 이러한 환경에서 비용 최소화(Cost Minimization)는 모든 가능한 결과를 상호 교환 가능한 재정적 수량으로 취급하는 대신 사전에 정의된 안전 및 성능 제약조건(Safety and Performance Constraint) 내에서 수행되어야 한다.

민감도 분석(Sensitivity Analysis)은 가정된 비용 매개변수(Cost Parameter)가 변화할 때 모델 선호도(Model Preference)와 최적 임계값이 어떻게 변화하는지를 검토한다. 평가자는 여러 가지 타당한 비용 비율, 클래스 발생 비율, 운영 시나리오(Operational Scenario)에 걸쳐 기대 분류 비용을 계산할 수 있다. 이러한 조건 전반에서 일관되게 우수한 성능을 나타내는 모델은 제한적으로 정의되고 불확실한 비용 구성에 최적화된 모델보다 더욱 높은 실제적 강건성(Practical Robustness)을 제공할 수 있다.

신뢰할 수 있는 비용 민감형 벤치마킹(Cost-Sensitive Benchmarking)을 위해서는 일관된 비용 가정(Consistent Cost Assumption), 대표성 있는 평가 데이터셋(Representative Evaluation Dataset), 독립적인 임계값 검증(Independent Threshold Validation)이 필요하다. 서로 다른 비용 행렬 또는 서로 다른 클래스 분포를 사용하여 모델을 비교하면 잘못된 결론을 도출할 수 있다. 또한 적절한 신뢰 구간(Confidence Interval) 또는 재표본 추출 절차(Resampling Procedure)를 통해 통계적 불확실성(Statistical Uncertainty)을 정량화해야 하며, 특히 드물지만 비용이 높은 분류 오류가 추정 운영 비용을 지배하는 경우에 중요하다.

비용 민감형 평가의 실제 구현에서는 사이킷런(Scikit-learn)에서 제공하는 confusion_matrix와 관련 함수를 활용할 수 있다. 넘파이(NumPy) 연산을 통해 혼동 행렬 요소에 대응하는 비용 행렬 요소를 곱하고 결과를 집계할 수 있다. 사용자 정의 점수 함수(Custom Scoring Function)는 분류 결과에 대한 일관된 정의를 유지하면서 비용 기반 교차 검증(Cost-Based Cross-Validation), 모델 선택(Model Selection), 임계값 최적화를 추가적으로 지원할 수 있다.

운영 환경(Production Environment)에서는 유지보수 비용(Maintenance Expense), 자원 가용성(Resource Availability), 장비 노후화(Equipment Aging), 클래스 발생 비율, 또는 변화하는 운영 우선순위(Operational Priority)로 인해 분류 비용이 변화할 수 있다. 예측 결과와 관련 비용을 지속적으로 모니터링하면 조직은 기존 결정 정책(Decision Policy)이 경제적으로 비효율적이거나 운영상 부적합해지는 시점을 식별할 수 있다. 비용 행렬과 임계값에 대한 주기적인 재평가(Periodic Reassessment)는 적응형 분류 관리(Adaptive Classification Management)를 지원한다.

궁극적으로 비용 민감형 평가는 통계적 분류 성능(Statistical Classification Performance)과 자동화된 결정(Automated Decision)이 초래하는 실제적인 결과 사이의 직접적인 관계를 확립한다. 혼동 행렬 분석(Confusion Matrix Analysis), 명시적인 비용 모델(Explicit Cost Model), 보정된 확률, 임계값 최적화, 운영 제약조건(Operational Constraint)을 통합함으로써 분류 시스템을 실제 응용 가치(Application Value)에 따라 평가할 수 있도록 한다. 이러한 접근 방식은 경제적으로 효율적이고 신뢰할 수 있으며 책임 있는 기계학습 배포(Responsible Machine Learning Deployment)를 지원한다.
