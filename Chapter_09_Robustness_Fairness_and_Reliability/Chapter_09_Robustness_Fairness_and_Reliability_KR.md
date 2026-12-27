**Volume 15. Evaluation and Benchmarking**

# 09. Robustness Fairness and Reliability

## 09.00 Reliability in AI Evaluation

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

인공지능 평가(AI Evaluation)에서 신뢰성(Reliability)이란 평가 절차가 명시된 조건에서 모델 성능에 대한 일관되고 신뢰할 수 있으며 재현 가능한 측정 결과를 생성하는 정도를 의미한다. 인공지능 시스템이 특정 벤치마크(Benchmark)에서 높은 점수를 달성했다는 이유만으로 신뢰할 수 있다고 판단해서는 안 된다. 반복 실험, 대표성 있는 데이터셋, 운영 환경 및 평가 방법론의 다양한 변화에서도 성능이 충분히 안정적으로 유지되어야 한다.

신뢰성(Reliability)과 타당성(Validity)의 구분은 인공지능 평가의 품질을 이해하는 데 있어 근본적으로 중요하다. 신뢰성은 측정 결과의 일관성과 관련되며, 타당성은 해당 측정 결과가 평가 대상의 능력이나 특성을 정확하게 반영하는지와 관련된다. 평가 절차가 부적절한 목표를 측정하면서도 일관되게 유사한 결과를 생성할 수 있다. 따라서 신뢰할 수 있는 측정은 인공지능 시스템에 대한 타당한 결론을 확립하기 위한 필요조건이지만 충분조건은 아니다.

신뢰성은 강건성(Robustness) 및 공정성(Fairness)과도 구분되어야 하지만, 이러한 개념들은 서로 밀접하게 연결되어 있다. 강건성은 교란(Perturbation)이나 변화하는 조건에서도 모델이 허용 가능한 성능을 유지하는 능력을 의미한다. 공정성은 개인과 인구 집단에 대한 형평성 있는 처리를 의미한다. 신뢰성은 강건성, 공정성, 정확도 및 기타 성능 특성에 대한 평가 결과를 신뢰할 수 있는지 판단하기 위한 보다 포괄적인 기반을 제공한다.

신뢰할 수 있는 평가 프레임워크(Evaluation Framework)는 평가 목표(Evaluation Objective)를 명확하게 정의하는 것에서 시작된다. 개발자는 의도된 응용 분야, 대상 모집단, 운영 제약조건, 허용 가능한 오류 수준 및 잘못된 예측으로 발생할 수 있는 결과를 식별해야 한다. 명확하게 정의된 목표가 없다면 평가 결과를 해석하거나 비교하기 어려워질 수 있다. 명시적인 평가 요구사항(Evaluation Requirements)은 성능 측정 결과가 의미 있고 신뢰할 수 있다고 판단되는 조건을 확립한다.

평가의 일관성(Consistency)은 기반 데이터셋(Dataset)의 품질과 대표성(Representativeness)에 크게 의존한다. 평가 표본은 입력 데이터의 품질, 인구통계학적 구성, 환경 조건 및 작업 복잡도의 관련 변화를 포함하여 실제 배포 환경의 특성을 반영해야 한다. 어렵거나 드물게 발생하는 상황을 체계적으로 제외한 데이터셋은 안정적이지만 오해를 유발하는 성능 추정치를 생성할 수 있으며, 실제 운영 신뢰성(Operational Reliability)을 제대로 반영하지 못할 수 있다.

표본 변동성(Sampling Variability)은 인공지능 평가에서 발생하는 주요 불확실성(Uncertainty)의 원인이다. 평가 대상 모델이 변경되지 않더라도 동일한 모집단에서 추출한 서로 다른 표본은 상이한 성능 추정치를 생성할 수 있다. 특히 규모가 작은 평가 데이터셋은 개별 관측값에 의해 발생하는 변동에 취약하다. 따라서 신뢰할 수 있는 평가를 위해서는 충분한 표본 크기(Sample Size), 적절한 표본 추출 전략(Sampling Strategy), 측정된 성능의 불확실성을 정량화하는 통계적 방법이 필요하다.

신뢰구간(Confidence Interval)은 평가 지표(Evaluation Metric)와 관련된 불확실성을 표현하기 위한 중요한 메커니즘을 제공한다. 정확도(Accuracy), 정밀도(Precision), 재현율(Recall) 또는 기타 측정값을 단일 수치로 보고하는 대신, 신뢰구간은 명시된 통계적 가정하에서 모집단 수준의 성능값으로 추정할 수 있는 범위를 나타낸다. 부트스트랩 재표본 추출(Bootstrap Resampling)과 해석적 추정 방법(Analytical Estimation Method)은 관측된 차이가 실질적인 것인지 표본 변동성에 기인한 것인지 판단하는 데 도움을 준다.

반복 평가(Repeated Evaluation)는 신뢰성 평가의 또 다른 필수 구성요소이다. 머신러닝 시스템은 무작위 매개변수 초기화(Random Parameter Initialization), 데이터 셔플링(Data Shuffling), 확률적 표본 추출(Probabilistic Sampling), 비결정적 연산(Nondeterministic Computation)과 같은 확률적 과정(Stochastic Process)을 빈번하게 포함한다. 따라서 단일 실험 결과는 모델의 동작 특성을 불완전하게 나타낼 수 있다. 통제된 조건에서 실험을 반복하면 기대 성능을 파악하고 독립적인 학습 또는 추론 실행 과정에서 발생하는 불안정성을 식별할 수 있다.

난수 시드 관리(Random Seed Management)는 평가 파이프라인(Evaluation Pipeline) 내에서 식별 가능한 무작위성의 원인을 제어함으로써 실험의 일관성을 지원한다. 그러나 고정된 난수 시드(Random Seed)를 사용한다고 해서 자동으로 신뢰성이 확립되는 것은 아니다. 다른 초기화 조건이나 표본 추출 조건에 대한 민감도가 가려질 수 있기 때문이다. 포괄적인 평가는 여러 난수 시드를 검토하고 평균 성능(Mean Performance), 표준편차(Standard Deviation), 관측 결과의 범위 등을 포함한 종합 통계량(Aggregate Statistics)을 보고해야 한다.

재현성(Reproducibility)은 문서화된 절차와 사용 가능한 자원을 활용하여 보고된 결과를 다시 얻을 수 있는지 검토함으로써 신뢰성의 범위를 최초 실험 환경 너머로 확장한다. 재현 가능한 평가를 위해서는 데이터셋 버전, 모델 구성(Model Configuration), 전처리 작업(Preprocessing Operation), 소프트웨어 의존성(Software Dependency), 하드웨어 환경 및 평가 매개변수에 대한 상세한 기록이 필요하다. 이러한 기록은 독립적인 검증(Independent Verification)을 가능하게 하고 보고된 성능 차이의 원인에 대한 불확실성을 감소시킨다.

측정 신뢰성(Measurement Reliability)은 정답 주석(Ground-Truth Annotation)의 일관성에도 의존한다. 지도학습(Supervised Learning)에서는 모델의 예측 결과를 참조 레이블(Reference Label)과 비교하여 평가 결과를 산출하지만, 이러한 레이블에는 오류, 모호성 또는 주관적인 판단이 포함될 수 있다. 일관되지 않은 주석은 측정 잡음(Measurement Noise)을 유발하고 모델 간 비교를 왜곡할 수 있다. 신뢰할 수 있는 참조 데이터셋을 구축하려면 명확한 주석 지침, 독립적인 검토 절차 및 체계적인 품질 관리(Quality Control)가 필요하다.

주석자 간 일치도(Inter-Annotator Agreement)는 사람이 생성한 평가 레이블의 일관성을 평가하기 위한 정량적 접근법을 제공한다. 코헨의 카파(Cohen\'s Kappa), 플라이스의 카파(Fleiss\' Kappa), 크리펜도르프의 알파(Krippendorff\'s Alpha)와 같은 지표는 서로 다른 평가자가 평가 기준을 일관되게 해석하는지 판단하는 데 도움을 준다. 낮은 일치도는 모호한 작업 정의, 불충분한 주석 지침 또는 보다 유연한 평가 방법이 필요한 본질적으로 주관적인 평가 목표를 나타낼 수 있다.

적절한 평가 지표(Evaluation Metric)의 선택은 성능에 대한 결론의 신뢰성에 직접적인 영향을 미친다. 클래스 분포(Class Distribution)가 심하게 불균형한 경우 정확도(Accuracy)는 불충분한 평가 결과를 제공할 수 있으며, 회귀 작업(Regression Task)에서는 평균 예측 오차(Mean Prediction Error)가 심각한 실패 사례를 은폐할 수 있다. 신뢰할 수 있는 평가를 위해서는 일반적으로 모델 동작의 다양한 측면을 포착하는 상호 보완적 지표(Complementary Metric)가 필요하며, 중요한 취약점이 양호한 종합 측정값에 의해 가려지지 않도록 해야 한다.

데이터 부분집합(Data Subset) 간 성능 변동성(Performance Variability)은 실제 환경에서의 신뢰성을 평가할 때 특히 중요하다. 모델은 전체적으로 우수한 성능을 달성하면서도 특정 인구통계학적 집단, 희귀 객체 범주, 환경 조건 또는 운영 시나리오에서 낮은 성능을 나타낼 수 있다. 하위 집단 평가(Subgroup Evaluation)는 평가 데이터셋을 의미 있는 부분집합으로 분할하여 성능 분포를 분석하고 관련 통계적 불확실성을 보고함으로써 이러한 숨겨진 취약점을 발견하는 데 도움을 준다.

분포 변화(Distribution Shift)는 실제 운영 데이터가 모델 개발 과정에서 사용된 데이터와 다를 수 있기 때문에 신뢰할 수 있는 인공지능 평가에 근본적인 도전 과제를 제시한다. 환경 조건, 사용자 행동, 센서 특성 또는 변수 간의 근본적인 관계 변화는 예측 성능(Predictive Performance)을 저하시킬 수 있다. 따라서 평가 프레임워크는 입력 데이터 분포(Input Data Distribution)와 운영 가정(Operational Assumption)의 현실적인 변화에 노출되었을 때에도 모델이 신뢰할 수 있는 상태를 유지하는지 조사해야 한다.

스트레스 테스트(Stress Testing)는 인공지능 시스템을 의도적으로 어려운 조건에 노출함으로써 기존의 벤치마크 평가를 보완한다. 이러한 조건에는 손상된 입력 데이터, 누락된 특징(Missing Feature), 센서 잡음(Sensor Noise), 비정상적인 객체 외형, 모호한 명령 또는 증가된 연산 작업 부하(Computational Workload) 등이 포함될 수 있다. 스트레스 테스트의 목적은 정상적인 조건에서 수행되는 평가 과정에서는 발견되지 않을 수 있는 성능 저하 패턴(Performance Degradation Pattern), 운영 한계(Operational Boundary), 실패 메커니즘(Failure Mechanism)을 식별하는 것이다.

보정(Calibration)은 예측 신뢰도(Predicted Confidence)가 실제 관측된 정답 비율과 일치해야 한다는 점에서 인공지능 신뢰성의 또 다른 중요한 측면이다. 특정 예측 집합에 대해 90%의 신뢰도를 부여하는 분류기(Classifier)는 이상적으로 해당 예측 집합에서 약 90%의 정답률을 나타내야 한다. 적절하게 보정되지 않은 모델은 확실성에 대한 잘못된 인식을 유발할 수 있으며, 예측 결과를 해석하기 어렵게 만들고 중대한 결과를 수반하는 의사결정(Decision-Making)에 부적합할 수 있다.

보정 평가(Calibration Assessment)는 일반적으로 신뢰성 곡선(Reliability Curve), 기대 보정 오차(Expected Calibration Error, ECE), 브라이어 점수(Brier Score), 음의 로그 가능도(Negative Log-Likelihood, NLL)를 활용한다. 이러한 측정 방법은 예측 확률(Predicted Probability)과 관측 결과(Observed Outcome) 사이의 관계에 대해 상호 보완적인 관점을 제공한다. 개발 과정에서 적절했던 신뢰도 추정값이 분포 변화 이후에는 잘못된 정보를 제공할 수 있으므로, 신뢰할 수 있는 평가는 관련 데이터 부분집합과 운영 조건 전반에 걸쳐 보정 상태를 검토해야 한다.

불확실성 추정(Uncertainty Estimation)은 인공지능 시스템이 자신의 예측 결과를 충분히 신뢰하기 어려운 상황을 인식하도록 지원함으로써 신뢰성을 더욱 강화한다. 우연적 불확실성(Aleatoric Uncertainty)은 관측값에 내재된 변동성이나 모호성에서 발생하는 반면, 인식론적 불확실성(Epistemic Uncertainty)은 모델 지식의 한계를 반영한다. 두 가지 형태의 불확실성을 평가하면 선택적 예측(Selective Prediction), 인간 개입(Human Intervention), 추가 정보 수집 및 익숙하지 않은 상황에 대한 적절한 대응을 지원할 수 있다.

신뢰할 수 있는 평가는 궁극적으로 오프라인 모델 평가(Offline Model Evaluation)를 넘어 지속적인 운영 환경 모니터링(Continuous Production Monitoring)으로 확장되어야 한다. 운영 신뢰성(Operational Reliability)은 모델, 데이터 파이프라인(Data Pipeline), 컴퓨팅 인프라(Computing Infrastructure), 외부 서비스 및 인간 운영자 간의 상호작용에 의존한다. 성능 저하, 예측 분포(Prediction Distribution), 지연시간(Latency), 자원 소비(Resource Consumption), 실패 이벤트(Failure Event)를 모니터링함으로써 조직은 새롭게 발생하는 문제를 탐지하고 인공지능 수명주기(AI Lifecycle) 전반에 걸쳐 허용 가능한 시스템 동작을 유지할 수 있다.

운영 신뢰성을 확보하기 위해서는 평가 결과를 배포 의사결정(Deployment Decision)과 연결하는 명확한 인수 기준(Acceptance Criteria)도 필요하다. 이러한 기준에는 최소 예측 성능, 최대 허용 오류율(Maximum Allowable Error Rate), 응답시간 제한(Response Time Limitation), 허용 가능한 불확실성 수준 등이 포함될 수 있다. 안전 필수 응용 분야(Safety-Critical Application)에서는 드물게 발생하는 실패조차 심각한 결과를 초래할 수 있으므로 평균 성능만으로는 충분하지 않다. 따라서 인수 임계값(Acceptance Threshold)은 시스템 운영과 관련된 실질적인 위험을 반영해야 한다.

실패 분석(Failure Analysis)은 인공지능 시스템이 잘못되거나 허용할 수 없는 결과를 생성하는 상황을 조사함으로써 평가 신뢰성을 개선하기 위한 체계적인 메커니즘을 제공한다. 모든 오류를 독립적인 통계적 사건으로 처리하는 대신, 실패 분석은 반복적으로 발생하는 패턴, 근본 원인(Root Cause), 시스템 구성요소 간의 의존성(Dependency)을 식별한다. 이러한 분석 결과는 학습 데이터, 모델 아키텍처(Model Architecture), 평가 절차 및 운영 안전장치(Operational Safeguard)에 대한 목표 지향적인 개선을 지원한다.

평가 신뢰성은 인공지능 개발 수명주기(AI Development Lifecycle) 전반에 걸친 추적성(Traceability) 및 책임성(Accountability)과 밀접하게 관련되어 있다. 보고되는 모든 측정값은 특정 모델 버전(Model Version), 데이터셋 구성(Dataset Configuration), 평가 절차 및 실행 환경(Execution Environment)으로 추적할 수 있어야 한다. 포괄적인 실험 기록(Experiment Record)과 감사 추적 기록(Audit Trail)을 유지하면 개발자는 예상하지 못한 결과를 조사하고, 확립된 요구사항의 준수 여부를 검증하며, 실제 성능 개선과 실험 과정의 불일치를 구분할 수 있다.

성숙한 평가 프레임워크(Mature Evaluation Framework)는 신뢰성을 일회성 실험 성과가 아닌 지속적인 공학적 목표(Continuous Engineering Objective)로 다룬다. 통계적 일관성(Statistical Consistency), 재현성(Reproducibility), 대표성 있는 데이터셋, 강건성 평가(Robustness Assessment), 공정성 분석(Fairness Analysis), 불확실성 추정(Uncertainty Estimation), 운영 모니터링(Operational Monitoring)은 종합적으로 인공지능 성능에 대한 신뢰를 확립한다. 이러한 요소들을 통합함으로써 조직은 배포 이전과 이후에 시스템의 능력, 한계 및 실패 조건을 충분히 이해할 수 있는 인공지능 시스템을 개발할 수 있다.

## 09.01 Out of Distribution Evaluation [w/Code]

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

분포 외 평가(Out-of-Distribution Evaluation)는 인공지능 시스템이 학습 과정에서 관측된 데이터 분포와 다른 데이터를 접했을 때의 신뢰성(Reliability)을 평가하기 위한 근본적인 접근법이다. 기존의 머신러닝 평가에서는 일반적으로 학습 표본과 테스트 표본이 유사한 통계적 분포(Statistical Distribution)에서 생성된다고 가정한다. 그러나 실제 환경에서는 이러한 가정이 지속적으로 충족되는 경우가 드물기 때문에 신뢰할 수 있는 배포를 위해서는 분포 인식 평가(Distribution-Aware Evaluation)가 필수적이다.

분포 내 표본(In-Distribution Sample)은 모델 개발과 관련된 참조 분포(Reference Distribution)에서 생성된 관측값을 의미한다. 분포 외 표본(Out-of-Distribution Sample)은 다른 분포에서 생성되거나 참조 데이터에서 충분히 다루어지지 않은 특성을 나타내는 관측값이다. 이러한 구분은 개별 관측값의 고유한 속성이 아니라 정의된 학습 환경과 작업 가정(Task Assumption)에 상대적으로 결정된다.

독립 동일 분포 가정(Independent and Identically Distributed Assumption, IID)은 많은 기존 머신러닝 알고리즘과 평가 절차에 통계적 기반을 제공한다. 이러한 가정하에서 관측값은 서로 독립적이며 동일한 기저 확률분포(Underlying Probability Distribution)에서 생성된다. 이러한 가정은 이론적 분석과 실험 설계를 단순화하지만, 인공지능 시스템이 동적이고 이질적이며 예측하기 어려운 환경에서 운영되는 경우에는 충분하지 않은 경우가 많다.

분포 변화(Distribution Shift)는 운영 데이터의 통계적 특성이 참조 데이터의 특성과 달라질 때 발생한다. 이러한 변화에는 입력 특징(Input Feature), 출력 레이블(Output Label), 변수 간의 관계 또는 이러한 요소들의 조합이 포함될 수 있다. 분포 외 평가는 이러한 차이가 예측 정확도(Predictive Accuracy), 신뢰도 추정(Confidence Estimation), 의사결정 안정성(Decision Stability), 배포된 인공지능 시스템의 전반적인 신뢰성에 어떠한 영향을 미치는지 조사한다.

공변량 변화(Covariate Shift)는 입력 변수의 분포가 변화하지만 입력과 목표 출력 사이의 조건부 관계(Conditional Relationship)는 변하지 않는 상황을 의미한다. 예를 들어, 통제된 조명 조건에서 촬영된 이미지로 학습한 산업용 비전 시스템(Industrial Vision System)은 배포 과정에서 서로 다른 조명 패턴을 접할 수 있다. 근본적인 인식 작업은 변하지 않지만, 변화된 입력 분포로 인해 모델 성능이 크게 저하될 수 있다.

레이블 변화(Label Shift)는 각 클래스가 주어졌을 때 입력 특징의 조건부 분포(Conditional Distribution)는 안정적으로 유지되지만 목표 클래스의 주변분포(Marginal Distribution)가 변화하는 상황에서 발생한다. 제조 공정의 변화로 불량 제품의 발생 빈도가 달라지면 결함 탐지 시스템(Defect Detection System)은 레이블 변화를 경험할 수 있다. 서로 다른 클래스 발생 비율 조건에서의 평가는 예측 임계값, 확률 추정값 및 의사결정 정책이 여전히 적절한지 판단하는 데 도움을 준다.

개념 변화(Concept Shift)는 입력 변수와 목표 출력 사이의 조건부 관계가 변화하는 것을 의미한다. 공변량 변화와 달리 개념 변화는 모델이 학습한 근본적인 예측 관계(Predictive Relationship)를 변화시킨다. 예를 들어, 장비 유지보수 절차의 변화는 센서 측정값과 고장 확률(Failure Probability) 사이의 관계를 변화시킬 수 있다. 개념 변화의 영향을 받는 모델은 학습 목표를 갱신하거나 대표성 있는 관측값을 활용하여 재학습(Retraining)을 수행해야 할 수 있다.

의미론적 분포 변화(Semantic Distribution Shift)는 모델이 기존 학습 환경에서 표현되지 않았던 범주, 객체, 개념 또는 상황을 접할 때 발생한다. 정해진 산업용 부품 집합을 식별하도록 학습된 객체 인식 모델(Object Recognition Model)은 이전에 알려지지 않은 장비를 접할 수 있다. 신뢰할 수 있는 동작을 위해서는 익숙한 범주에 근거 없는 예측을 할당하는 대신 시스템이 자신이 학습한 지식의 한계를 인식해야 한다.

분포 외 평가는 일반적으로 익숙하지 않은 입력의 탐지와 변화된 조건에서의 예측 성능 측정이라는 두 가지 상호 보완적인 목표를 다룬다. 탐지(Detection)는 관측값이 참조 분포와 충분히 다른지 판단하는 반면, 일반화 평가(Generalization Assessment)는 모델이 여전히 의도된 작업을 수행할 수 있는지 검토한다. 익숙하지 않은 입력이 반드시 잘못된 예측으로 이어지는 것은 아니므로 이러한 목표는 서로 분리하여 평가해야 한다.

의미 있는 평가 실험을 설계할 때는 근거리 분포 표본(Near-Distribution Sample)과 원거리 분포 표본(Far-Distribution Sample)을 구분하는 것이 중요하다. 근거리 분포 표본은 익숙한 데이터와 비교하여 상대적으로 미세한 차이를 나타내므로 기존 탐지 방법을 사용하여 구별하기 어렵다. 원거리 분포 표본은 보다 뚜렷한 차이를 가지므로 상대적으로 식별하기 쉬울 수 있다. 두 가지 범주를 모두 평가하면 모델의 민감도(Sensitivity)와 운영 한계(Operational Limitation)를 보다 포괄적으로 이해할 수 있다.

분포 외 평가를 위한 벤치마크 구축(Benchmark Construction)에는 학습, 검증 및 테스트 환경을 신중하게 분리하는 과정이 필요하다. 평가 데이터셋은 대표성 있는 분포 내 관측값과 체계적으로 선택된 분포 외 사례를 함께 포함해야 한다. 데이터셋 선택은 익숙하지 않은 표본을 비현실적으로 쉽게 식별할 수 있도록 만드는 인위적인 차이에만 의존하기보다는 실제 운영 환경에서 발생할 가능성이 있는 변화를 반영해야 한다.

합성 교란(Synthetic Perturbation)은 통제된 분포 변화를 생성하기 위한 실용적인 방법을 제공한다. 이미지 손상(Image Corruption), 가우시안 잡음(Gaussian Noise), 특징 마스킹(Feature Masking), 압축 왜곡(Compression Artifact), 기하학적 변환(Geometric Transformation), 신호 품질 변화 등을 활용하여 배포 과정에서 발생하는 다양한 변화를 모사할 수 있다. 교란의 심각도(Perturbation Severity)를 체계적으로 조절함으로써 평가자는 성능 저하를 측정하고 모델 예측의 신뢰성이 점차 감소하는 조건을 식별할 수 있다.

자연적 분포 변화(Natural Distribution Shift)는 실제 운영 환경에서 발생하는 변화를 반영함으로써 상호 보완적인 평가 근거를 제공한다. 이러한 변화는 지리적 차이, 계절적 변동, 장비 교체, 사용자 행동의 변화 또는 데이터 수집 절차의 변경으로 인해 발생할 수 있다. 합성 교란은 실제 환경 변화의 복잡성과 상호작용을 완전하게 재현할 수 없으므로 자연적으로 분포가 변화한 데이터셋을 활용하는 평가는 특히 중요하다.

시간적 평가(Temporal Evaluation)는 서로 다른 기간에 수집된 데이터를 활용하여 모델 성능을 검토한다. 관측값을 학습 데이터셋과 테스트 데이터셋으로 무작위 분할하는 대신, 시간적 분할(Temporal Splitting)은 시간 순서를 유지하면서 이후에 수집된 관측값을 활용하여 모델을 평가한다. 이러한 접근법은 통계적 관계가 시간에 따라 지속적으로 변화할 수 있는 예측(Forecasting), 예지보전(Predictive Maintenance), 금융 모델링(Financial Modeling) 및 기타 응용 분야에서 특히 중요하다.

도메인 일반화 평가(Domain Generalization Evaluation)는 하나 이상의 원천 도메인(Source Domain)을 활용하여 학습된 모델이 이전에 관측하지 못한 목표 도메인(Target Domain)에서도 허용 가능한 성능을 유지할 수 있는지 조사한다. 이러한 도메인은 서로 다른 공장, 지리적 지역, 센서 구성 또는 응용 환경에 해당할 수 있다. 신뢰할 수 있는 실험 설계에서는 적응(Adaptation)이 명시적으로 허용되지 않는 한 목표 도메인의 정보가 모델 학습이나 하이퍼파라미터 선택(Hyperparameter Selection)에 영향을 미치지 않도록 해야 한다.

신뢰도 기반 탐지(Confidence-Based Detection)는 잠재적인 분포 외 입력을 식별하기 위한 가장 단순한 접근법 중 하나이다. 익숙하지 않은 관측값은 익숙한 관측값보다 낮은 예측 신뢰도를 나타낼 수 있으므로 최대 소프트맥스 확률(Maximum Softmax Probability, MSP)이 탐지 점수(Detection Score)로 빈번하게 사용된다. 그러나 신경망은 알려지지 않은 입력에 대해서도 매우 높은 신뢰도를 가진 예측을 생성할 수 있으며, 이는 기존의 분류 확률이 반드시 신뢰할 수 있는 분포 소속 여부의 측정값을 제공하지는 않는다는 것을 보여준다.

에너지 기반 탐지(Energy-Based Detection)는 정규화된 분류 확률(Normalized Classification Probability)에만 의존하는 대신 모델의 출력 로짓(Output Logit)에서 도출된 점수를 활용하여 익숙하지 않은 관측값을 평가한다. 이러한 점수는 소프트맥스 정규화(Softmax Normalization) 과정에서 가려질 수 있는 정보를 보존할 수 있다. 평가에서는 에너지 기반 점수(Energy-Based Score)가 다양한 아키텍처, 데이터셋 및 분포 변화 조건에서 익숙한 관측값과 익숙하지 않은 관측값을 일관되게 구별하는지 조사해야 한다.

거리 기반 탐지(Distance-Based Detection)는 입력되는 관측값과 참조 데이터로부터 학습된 표현(Representation) 사이의 관계를 측정한다. 유클리드 거리(Euclidean Distance), 마할라노비스 거리(Mahalanobis Distance), 최근접 이웃 관계(Nearest-Neighbor Relationship), 클래스 원형(Class Prototype)에 기반한 기법은 관측값이 익숙한 패턴과 얼마나 유사한지 추정한다. 이러한 방법의 효과는 표현 품질(Representation Quality), 특징 차원(Feature Dimensionality), 통계적 가정 및 학습된 임베딩(Embedding)이 의미 있는 작업 특성을 포착하는 정도에 의존한다.

밀도 기반 접근법(Density-Based Approach)은 관측값이 학습된 참조 분포에서 상대적으로 높은 확률을 가지는 영역으로부터 생성되었는지 추정한다. 생성 모델(Generative Model), 정규화 흐름(Normalizing Flow) 및 기타 확률적 방법은 이러한 목적을 위한 가능도 관련 측정값(Likelihood-Related Measurement)을 제공할 수 있다. 그러나 고차원 가능도(High-Dimensional Likelihood) 값이 의미론적 친숙성(Semantic Familiarity)과 직접적으로 일치하지 않을 수 있으므로 밀도 추정값을 신뢰할 수 있는 분포 소속 지표로 해석하기 전에 신중한 평가가 필요하다.

불확실성 기반 탐지(Uncertainty-Based Detection)는 예측 확실성(Predictive Certainty)의 한계를 측정함으로써 익숙하지 않은 관측값을 식별하고자 한다. 심층 앙상블(Deep Ensemble), 베이지안 근사(Bayesian Approximation), 몬테카를로 드롭아웃(Monte Carlo Dropout), 증거 기반 학습(Evidential Learning) 방법은 불확실성을 추정하기 위한 서로 다른 메커니즘을 제공한다. 이러한 접근법은 익숙하지 않은 조건에 대한 인식 능력을 향상시킬 수 있지만, 상당한 분포 변화에서는 불확실성 추정값의 보정 상태가 여전히 불량할 수 있으므로 실증적으로 신뢰성을 확립해야 한다.

수신자 조작 특성 곡선 아래 면적(Area Under the Receiver Operating Characteristic Curve, AUROC)은 분포 외 탐지를 평가하기 위해 널리 사용된다. 높은 점수가 더 높은 비친숙성을 의미할 때, 이 지표는 탐지 점수가 익숙한 관측값보다 익숙하지 않은 관측값에 더 높은 순위를 부여하는 능력을 측정한다. AUROC는 가능한 다양한 임계값에서의 판별 능력(Discrimination Ability)을 종합적으로 나타내지만, 탐지기가 특정 응용 분야의 운영 요구사항을 충족하는지 직접적으로 확립하지는 않는다.

정밀도-재현율 곡선 아래 면적(Area Under the Precision-Recall Curve, AUPRC)은 익숙한 관측값과 익숙하지 않은 관측값의 발생 빈도가 상당히 다를 때 상호 보완적인 정보를 제공한다. 이 지표의 해석은 어떤 범주를 양성 클래스(Positive Class)로 지정하는지와 해당 범주의 발생 비율(Prevalence)에 의존한다. 따라서 신뢰할 수 있는 평가 보고에서는 양성 클래스, 데이터셋 구성 및 정밀도-재현율 종합 측정값을 계산하는 데 사용된 적분 방법(Integration Method)을 명시해야 한다.

참양성률 95%에서의 거짓양성률(False Positive Rate at 95% True Positive Rate, FPR95)은 탐지 성능에 대한 특정 임계값 기반의 관점을 제공한다. 분포 외 관측값을 양성으로 지정하는 경우, 이 지표는 익숙하지 않은 관측값의 95%를 탐지하면서 익숙한 관측값을 잘못 거부하는 비율을 나타낸다. 다른 정의 방식도 사용되므로 평가 보고서에서는 양성 클래스 지정 규칙(Positive-Class Convention)을 명확하게 명시해야 한다.

임계값 선택(Threshold Selection)은 분포 외 탐지를 실제 의사결정 요구사항과 연결한다. 민감도가 매우 높은 탐지기는 다수의 유효한 관측값을 거부하여 시스템 가용성(System Availability)과 운영 효율성(Operational Efficiency)을 감소시킬 수 있다. 반대로 민감도가 불충분한 탐지기는 익숙하지 않은 관측값을 수용하고 신뢰할 수 없는 예측을 생성할 수 있다. 적절한 임계값은 독립적인 검증 데이터를 활용하여 선택하고, 잘못된 수용(False Acceptance)과 잘못된 거부(False Rejection)의 상대적인 결과에 따라 평가해야 한다.

선택적 예측(Selective Prediction)은 신뢰도 또는 친숙성이 허용 가능한 수준 이하로 감소할 때 모델이 예측을 보류하도록 허용함으로써 분포 관련 불확실성을 관리하는 메커니즘을 제공한다. 위험도-포괄률 곡선(Risk-Coverage Curve)은 수용된 관측값의 비율과 해당 관측값에서의 오류율(Error Rate) 사이의 관계를 나타낸다. 이러한 평가는 불확실한 입력을 거부하는 것이 나머지 예측 결과의 신뢰성을 실질적으로 향상시키는지 보여준다.

분포 변화하에서의 보정(Calibration under Distribution Shift)은 개발 과정에서 확립된 신뢰도 추정값이 익숙하지 않은 환경에서 신뢰할 수 없는 상태로 변할 수 있다는 점에서 또 다른 필수 고려사항이다. 모델은 비교적 양호한 분류 정확도를 유지하면서도 잘못된 예측에 대해 과도한 신뢰도를 나타낼 수 있다. 따라서 보정 지표(Calibration Metric)는 종합 측정값으로만 보고하는 것이 아니라 참조 분포, 분포가 변화한 데이터셋 및 관련 운영 하위 집단 전반에서 독립적으로 측정해야 한다.

분포 외 탐지(Out-of-Distribution Detection)는 이상 탐지(Anomaly Detection) 및 적대적 강건성 평가(Adversarial Robustness Evaluation)와도 구분되어야 한다. 이상값(Anomaly)은 정의된 참조 모집단에 비해 비정상적인 관측값을 의미하는 반면, 적대적 사례(Adversarial Example)는 모델의 동작에 영향을 미치도록 의도적으로 구성된 교란을 포함한다. 이러한 평가 영역은 서로 중첩되는 부분이 있지만 가정, 목표 및 실패 메커니즘이 서로 다르다. 포괄적인 신뢰성 프레임워크는 각각의 범주를 명시적으로 다루어야 한다.

물리적 인공지능(Physical AI)과 로보틱스(Robotics)에서는 조명 변화, 표면 상태, 센서 성능 저하, 예상하지 못한 장애물, 적재 하중 변화(Payload Variation), 익숙하지 않은 운영 환경으로 인해 분포 변화가 발생할 수 있다. 이러한 변화는 인지(Perception), 위치 추정(Localization), 계획(Planning), 제어(Control)에 동시에 영향을 미칠 수 있다. 따라서 평가는 개별 모델의 예측을 넘어 임무 완료(Mission Completion), 안전 정지(Safe Stopping), 복구 동작(Recovery Behavior), 시스템 수준의 운영 신뢰성까지 포함하도록 확장되어야 한다.

운영 환경 모니터링(Production Monitoring)은 인공지능 시스템이 배포된 이후 새롭게 발생하는 분포 변화를 조직이 탐지할 수 있도록 지원한다. 통계적 검정(Statistical Test), 임베딩 분포 비교(Embedding Distribution Comparison), 특징 모니터링(Feature Monitoring), 예측 빈도 분석(Prediction Frequency Analysis), 불확실성 추적(Uncertainty Tracking)은 변화하는 조건에 대한 조기 징후를 제공할 수 있다. 그러나 통계적 차이를 탐지하는 것이 자동으로 성능 저하를 입증하는 것은 아니므로 주기적인 정답 데이터 수집(Ground-Truth Collection)과 결과 기반 평가(Outcome-Based Evaluation)가 필요하다.

포괄적인 분포 외 평가 프레임워크(Out-of-Distribution Evaluation Framework)는 대표성 있는 데이터셋, 통제된 교란, 자연적 분포 변화, 탐지 지표, 보정 평가, 선택적 예측 및 운영 모니터링을 통합한다. 이러한 프레임워크의 목표는 상상할 수 있는 모든 조건에서 정확한 예측을 보장하는 것이 아니라 측정 가능한 운영 한계(Operating Boundary)와 익숙하지 않은 상황에 대한 신뢰할 수 있는 대응을 확립하는 것이다. 이러한 접근법은 인공지능 시스템의 강건성(Robustness), 투명성(Transparency), 신뢰성(Reliability)을 강화한다.

## 09.02 Adversarial Robustness [w/Code]

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

적대적 강건성(Adversarial Robustness)은 잘못된 예측이나 바람직하지 않은 동작을 유도하기 위해 의도적으로 조작된 입력에 노출되었을 때 인공지능 시스템이 허용 가능한 성능을 유지하는 능력을 의미한다. 자연적으로 발생하는 변화에 대한 일반적인 평가와 달리, 적대적 강건성 평가는 지능적인 공격자가 학습된 표현(Learned Representation), 결정 경계(Decision Boundary), 추론 메커니즘(Inference Mechanism)의 취약점을 악용할 때 발생할 수 있는 문제를 조사한다.

현대의 머신러닝 모델은 기존 벤치마크(Benchmark)에서 매우 우수한 성능을 달성하면서도 신중하게 구성된 입력 변형(Input Modification)에 민감한 경우가 많다. 이러한 변형은 인간 관찰자가 인식하기 어려울 수 있지만 모델의 예측 결과를 크게 변화시킬 수 있다. 이러한 동작 특성은 표준 평가 조건에서의 높은 예측 정확도(Predictive Accuracy)가 입력이 의도적으로 조작되는 상황에서도 신뢰할 수 있는 성능을 반드시 보장하지는 않는다는 것을 보여준다.

적대적 사례(Adversarial Example)는 머신러닝 모델이 잘못된 출력이나 의도하지 않은 출력을 생성하도록 의도적으로 변형된 입력 관측값이다. 이미지 분류(Image Classification)에서 적대적 사례는 시각적으로 원본 이미지와 유사하면서도 상당히 다른 분류 결과를 나타낼 수 있다. 이와 유사한 취약점(Vulnerability)은 자연어 처리(Natural Language Processing), 음성 인식(Speech Recognition), 센서 정보 해석(Sensor Interpretation), 멀티모달 인공지능 시스템(Multimodal AI System)에서도 발생할 수 있다.

적대적 교란(Adversarial Perturbation)과 자연적으로 발생하는 잡음(Natural Noise)을 구분하는 것은 의미 있는 강건성 평가를 위해 필수적이다. 자연적 잡음은 일반적으로 환경 변동성(Environmental Variability), 측정 한계(Measurement Limitation), 무작위 외란(Random Disturbance)으로부터 발생한다. 적대적 교란은 모델의 취약점을 악용하기 위해 의도적으로 선택된다. 따라서 무작위 잡음에 대해 강한 저항성을 나타내는 모델도 전략적으로 구성된 입력 데이터 변형에는 매우 취약할 수 있다.

적대적 강건성은 학습된 결정 경계(Decision Boundary)의 기하학적 구조(Geometry)와 밀접하게 관련되어 있다. 머신러닝 모델은 입력 공간(Input Space)이나 표현 공간(Representation Space)을 서로 다른 예측 결과와 관련된 영역으로 분할한다. 관측값이 불안정한 결정 경계 근처에 위치하면 상대적으로 작은 변형도 예측 결과에 상당한 변화를 일으킬 수 있다. 이상적으로 강건한 모델은 입력의 관련 의미론적 특성(Semantic Characteristic)을 보존하는 인접 영역(Neighborhood) 내에서 일관된 예측을 유지해야 한다.

위협 모델(Threat Model)은 적대적 강건성을 평가하는 데 적용되는 가정을 확립한다. 위협 모델은 공격자의 목표, 사용 가능한 지식, 허용되는 입력 변형, 연산 자원(Computational Resource), 평가 대상 시스템에 대한 접근 권한을 명시한다. 명확하게 정의된 위협 모델이 없다면 강건성 측정 결과를 해석하거나 비교하기 어려워진다. 평가 결론은 선택된 위협 모델에서 명시적으로 표현된 조건과 능력의 범위로 제한되어야 한다.

화이트박스 평가(White-Box Evaluation)는 공격자가 평가 대상 모델의 아키텍처(Architecture), 매개변수(Parameter), 연산 구조(Computational Structure) 등을 포함한 상세한 지식을 보유하고 있다고 가정한다. 이러한 설정은 광범위한 적대적 지식이 주어진 조건에서 모델의 취약점을 조사하기 위한 엄격한 평가 환경을 제공한다. 화이트박스 평가는 관측된 강건성이 실질적인 보호 기능에서 비롯된 것인지 제한된 공격자 접근 권한에서 비롯된 것인지 판단하는 데 도움을 주므로 내부 보안 평가(Internal Security Assessment)에서 특히 유용하다.

블랙박스 평가(Black-Box Evaluation)는 모델의 내부 구조와 매개변수에 공격자가 접근할 수 없다고 가정한다. 평가 설정에 따라 공격자는 예측 레이블(Predicted Label), 신뢰도 점수(Confidence Score) 또는 외부에서 접근 가능한 기타 출력을 관측할 수 있다. 이러한 접근법은 인공지능 시스템이 응용 프로그래밍 인터페이스(Application Programming Interface, API), 임베디드 장치(Embedded Device), 제한된 추론 서비스(Restricted Inference Service)를 통해 외부에 노출되는 다양한 실제 배포 환경을 반영한다.

그레이박스 평가(Gray-Box Evaluation)는 화이트박스 평가와 블랙박스 평가 사이의 중간 설정을 나타낸다. 공격자는 모델 아키텍처, 학습 절차(Training Procedure), 데이터셋 특성(Dataset Characteristic) 또는 관련 시스템에 대한 부분적인 정보를 보유할 수 있다. 이러한 설정은 실제 환경에서 완전한 기밀성(Secrecy)을 유지하기 어렵다는 사실을 반영한다. 다양한 수준의 적대적 지식을 평가하면 시스템이 조작에 노출될 가능성을 보다 포괄적으로 이해할 수 있다.

표적형 적대적 목표(Targeted Adversarial Objective)와 비표적형 적대적 목표(Untargeted Adversarial Objective)는 서로 다른 평가 형태를 나타낸다. 비표적형 목표는 조작된 입력이 결과적으로 어떤 잘못된 범주에 속하는지와 관계없이 예측 결과를 올바른 출력에서 벗어나게 할 수 있는지 검토한다. 표적형 목표는 조작이 사전에 정의된 특정 출력을 유도할 수 있는지 검토한다. 이러한 구분은 평가 난이도(Evaluation Difficulty), 성공 기준(Success Criterion), 측정된 적대적 강건성의 해석에 영향을 미친다.

교란 제약조건(Perturbation Constraint)은 적대적 평가 과정에서 허용되는 입력 변형의 크기와 특성을 정의한다. L1 노름(L1 Norm), L2 노름(L2 Norm), L-무한대 노름(L-Infinity Norm)과 같은 수학적 거리 측정 방법(Mathematical Distance Measure)은 원본 관측값과 변형된 관측값 사이의 차이를 특성화하는 데 일반적으로 사용된다. 그러나 수치적 근접성(Numerical Proximity)이 반드시 지각적 유사성(Perceptual Similarity)이나 의미론적 유사성(Semantic Similarity)과 일치하지는 않으므로 현실적인 강건성 평가를 위해서는 응용 분야별 제약조건이 필수적이다.

기울기 기반 평가 방법(Gradient-Based Evaluation Method)은 입력 특징의 변화가 모델 출력이나 최적화 목표(Optimization Objective)에 어떠한 영향을 미치는지 검토한다. 대표적인 방법에는 적대적 머신러닝 연구에서 널리 연구되는 고속 기울기 부호 방법(Fast Gradient Sign Method, FGSM)과 투영 기울기 하강법(Projected Gradient Descent, PGD)이 포함된다. 이러한 방법의 주요 평가 목적은 모델의 국소 민감도(Local Model Sensitivity)를 조사하고 명시된 교란 제약조건에서 학습된 결정 경계가 안정적으로 유지되는지 판단하는 것이다.

최적화 기반 적대적 평가(Optimization-Based Adversarial Evaluation)는 취약한 입력의 식별을 제약 최적화 문제(Constrained Optimization Problem)로 취급함으로써 상호 보완적인 관점을 제공한다. 이러한 접근법은 원본 관측값과 변형된 관측값 사이에 정의된 유사성 요구사항(Similarity Requirement)을 유지하면서 바람직하지 않은 예측이 발생할 수 있는지 검토한다. 평가 결과는 선택된 목표, 연산 예산(Computational Budget), 최적화 가정(Optimization Assumption), 적용된 제약조건의 적절성에 의존한다.

적대적 전이 가능성(Adversarial Transferability)은 하나의 모델에서 취약점을 드러내도록 구성된 입력이 다른 모델에도 영향을 미치는 현상을 의미한다. 유사한 데이터셋을 활용하여 학습된 서로 다른 아키텍처는 중첩되는 표현이나 의사결정 패턴(Decision Pattern)을 학습하여 공통된 취약점을 나타낼 수 있다. 모델을 교체하거나 내부 매개변수를 공개하지 않는다고 해서 적대적 조작에 대한 취약성이 반드시 제거되는 것은 아니므로 전이 가능성 평가(Transferability Evaluation)는 중요하다.

강건 정확도(Robust Accuracy)는 적대적 강건성을 평가하기 위한 핵심 지표이다. 이 지표는 명시된 적대적 조건에서 올바르게 분류된 상태를 유지하는 평가 표본의 비율을 측정한다. 변형되지 않은 관측값에 대한 성능을 측정하는 정상 입력 정확도(Clean Accuracy)와 달리, 강건 정확도는 의도적으로 구성된 외란에 대한 저항성을 반영한다. 일반적인 예측 성능과 적대적 회복탄력성(Adversarial Resilience) 사이의 관계를 특성화하기 위해 두 가지 측정값을 함께 보고해야 한다.

공격 성공률(Attack Success Rate, ASR)은 적대적 조작이 정의된 목표를 달성한 평가 관측값의 비율을 측정함으로써 또 다른 평가 관점을 제공한다. 이 지표의 해석은 목표가 표적형인지 비표적형인지, 평가 대상에 원래 올바르게 예측된 관측값만 포함하는지에 따라 달라진다. 서로 다른 분모 정의(Denominator Definition)는 상당히 다른 성공률을 생성할 수 있으므로 이러한 평가 규칙을 명확하게 보고하는 것이 필요하다.

강건성 곡선(Robustness Curve)은 허용되는 교란 크기(Perturbation Magnitude)가 증가함에 따라 모델 성능이 어떻게 변화하는지 특성화한다. 단일 제약 수준에서 모델을 평가하는 대신, 이러한 곡선은 적대적 외란에 대한 모델의 민감도를 보다 포괄적으로 보여준다. 점진적인 성능 저하(Performance Degradation)는 급격한 성능 악화보다 높은 안정성을 나타낼 수 있지만, 의미 있는 해석을 위해서는 실제 응용 환경의 조건에 부합하는 교란 수준이 필요하다.

적대적 평가에서는 취약한 평가 방법이 모델의 강건성을 과대평가(Overestimation)할 가능성을 고려해야 한다. 방어 메커니즘(Defense Mechanism)이 실제로 강한 저항성을 갖기 때문이 아니라 평가 절차가 기존 취약점을 식별하지 못하기 때문에 효과적인 것처럼 보일 수 있다. 따라서 포괄적인 평가는 상호 보완적인 평가 방법, 명확하게 문서화된 연산 가정(Computational Assumption), 보고된 강건성 측정값에 대한 독립적인 검증(Independent Verification)을 포함해야 한다.

기울기 마스킹(Gradient Masking)은 모델의 특성으로 인해 기울기 정보(Gradient Information)를 해석하거나 활용하기 어려워지지만 근본적인 취약점이 반드시 제거되지는 않는 상황을 의미한다. 미분 불가능한 변환(Nondifferentiable Transformation), 무작위 연산(Randomized Operation), 수치적 포화(Numerical Saturation)를 포함하는 방어 메커니즘은 강건성에 대한 잘못된 인식을 유발할 수 있다. 신뢰할 수 있는 평가는 의사결정 안정성의 실질적인 개선과 측정 절차 자체에서 발생하는 한계를 구분해야 한다.

적대적 학습(Adversarial Training)은 적대적으로 변형된 관측값을 학습 과정에 포함함으로써 모델의 강건성을 향상시키기 위해 널리 연구되는 접근법이다. 이러한 접근법의 목표는 학습 사례를 둘러싼 제약된 인접 영역(Constrained Neighborhood) 전반에서 안정적인 예측을 유도하는 것이다. 적대적 학습은 명시된 교란에 대한 저항성을 상당히 향상시킬 수 있지만, 그 효과는 학습 조건에 의존하며 다른 적대적 위협 모델에 대해서도 균일하게 일반화되지는 않을 수 있다.

표준 정확도(Standard Accuracy)와 적대적 강건성 사이의 관계는 중요한 공학적 고려사항이다. 적대적 교란에 대한 저항성을 향상시키는 과정에서 변형되지 않은 관측값에 대한 예측 성능이 감소하거나 연산 요구사항(Computational Requirement)이 증가할 수 있다. 평가는 강건성 향상이 모든 상황에서 유익하다고 가정하는 대신 이러한 상충관계(Trade-Off)를 특성화해야 한다. 바람직한 균형은 운영 위험(Operational Risk), 자원 제약(Resource Limitation), 응용 분야의 요구사항에 따라 달라진다.

인증된 강건성(Certified Robustness)은 명시적으로 정의된 교란 영역(Perturbation Region) 내에서 예측 안정성을 확립하기 위한 수학적 기반의 접근법을 제공한다. 선택된 적대적 사례를 검토하는 경험적 평가(Empirical Evaluation)와 달리, 인증(Certification)은 명시된 영역 내에서 허용되는 모든 변형을 포괄하는 보장을 확립하고자 한다. 이러한 보장은 평가 과정에서 사용되는 수학적 가정, 입력 제약조건, 모델 특성 및 인증 절차를 전제로 성립한다.

무작위 평활화(Randomized Smoothing)는 통제된 무작위 외란에서 나타나는 모델 동작을 종합함으로써 평활화된 예측 메커니즘(Smoothed Prediction Mechanism)을 구성하는 대표적인 인증 접근법이다. 적절한 통계적 및 수학적 가정하에서 이러한 메커니즘은 특정 유형의 교란에 대한 인증된 강건성을 확립할 수 있다. 평가에서는 인증 범위(Certification Coverage), 인증 정확도(Certified Accuracy), 신뢰수준 요구사항(Confidence Requirement), 반복 추론(Repeated Inference)에 수반되는 추가적인 연산 비용을 고려해야 한다.

자연어 처리(Natural Language Processing)에서의 적대적 강건성은 연속적인 이미지 영역(Continuous Image Domain)에서 사용되는 고려사항과 다른 요소를 요구한다. 텍스트는 이산적인 언어 구조(Discrete Linguistic Structure)로 구성되며, 겉보기에 작은 변형 이후에도 의미가 상당히 변화할 수 있다. 따라서 강건성 평가는 언어 모델(Language Model) 예측의 안정성을 검토할 때 문법적 정확성(Grammatical Correctness), 의미 보존(Semantic Preservation), 문맥적 일관성(Contextual Consistency), 작업별 제약조건(Task-Specific Constraint)을 고려해야 한다.

멀티모달 인공지능 시스템(Multimodal AI System)은 적대적 외란이 개별 모달리티(Modality) 또는 모달리티 간의 관계에 영향을 미칠 수 있기 때문에 추가적인 복잡성을 유발한다. 시각, 텍스트, 청각 및 센서 정보 사이의 불일치(Inconsistency)는 통합 표현(Integrated Representation)의 신뢰성에 영향을 미칠 수 있다. 평가에서는 멀티모달 융합 메커니즘(Multimodal Fusion Mechanism)이 상충되는 관측값을 인식하고 개별 정보원이 신뢰할 수 없는 상태로 변화했을 때에도 신뢰할 수 있는 동작을 유지하는지 검토해야 한다.

물리적 인공지능(Physical AI)과 로보틱스(Robotics)는 현실적인 센싱 및 환경 제약조건에서 적대적 강건성 평가를 수행해야 한다. 조작된 시각적 패턴, 오해를 유발하는 센서 관측값 또는 일관되지 않은 환경 정보는 인지(Perception), 위치 추정(Localization), 계획(Planning), 제어(Control)에 영향을 미칠 수 있다. 시스템 수준 평가(System-Level Evaluation)는 이러한 외란이 개별 구성요소 내부에서 억제되는지 또는 안전하지 않은 의사결정, 임무 실패(Mission Failure), 예상하지 못한 물리적 동작으로 전파되는지 판단해야 한다.

운영 안전장치(Operational Safeguard)는 신뢰할 수 없는 예측으로 발생하는 결과를 감소시킴으로써 모델 수준의 강건성을 보완한다. 독립적인 센서 검증(Independent Sensor Verification), 불확실성 추정(Uncertainty Estimation), 개연성 검사(Plausibility Checking), 제한된 운영 경계(Restricted Operating Boundary), 고장 안전 메커니즘(Fail-Safe Mechanism)은 모델 동작이 불안정해질 때 추가적인 보호 기능을 제공할 수 있다. 평가에서는 예측 강건성을 시스템 안전성(System Safety)의 유일한 측정 기준으로 취급하는 대신 이러한 안전장치가 적대적 조건에서도 효과적으로 유지되는지 평가해야 한다.

적대적 강건성 평가는 보다 포괄적인 인공지능 개발 수명주기(AI Development Lifecycle)에 통합되어야 한다. 모델 업데이트(Model Update), 데이터셋 변경, 소프트웨어 수정 및 배포 구성(Deployment Configuration)은 새로운 취약점을 유발하거나 이전에 확립된 강건성 특성을 변화시킬 수 있다. 지속적인 평가(Continuous Evaluation), 통제된 보안 테스트(Controlled Security Testing), 버전 추적(Version Tracking), 체계적인 사고 분석(Incident Analysis)은 인공지능 시스템이 시간에 따라 발전하는 과정에서 신뢰할 수 있는 성능을 유지하도록 지원한다.

포괄적인 적대적 강건성 프레임워크(Adversarial Robustness Framework)는 명시적인 위협 모델, 현실적인 교란 제약조건, 상호 보완적인 평가 방법, 강건 정확도 측정, 수학적 인증(Mathematical Certification), 운영 안전장치를 결합한다. 이러한 프레임워크의 목적은 발생 가능한 모든 조작에 대한 절대적인 면역성(Absolute Immunity)을 주장하는 것이 아니라 정의된 조건에서의 저항성에 대해 투명하고 측정 가능한 근거를 확립하는 것이다. 이러한 접근법은 인공지능 시스템의 보안성(Security), 안전성(Safety), 신뢰성(Reliability) 향상에 직접적으로 기여한다.

## 09.03 Noise and Corruption Benchmarks [w/Code]

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

잡음 및 손상 벤치마크(Noise and Corruption Benchmark)는 입력 데이터가 외란(Disturbance)에 의해 저하되었을 때 인공지능 모델이 신뢰할 수 있는 성능을 유지하는 능력을 평가하기 위한 표준화된 평가 환경을 제공한다. 기존 벤치마크가 주로 상대적으로 통제된 조건에서 예측 성능을 측정하는 반면, 잡음 및 손상 벤치마크는 실제 배포 과정에서 발생하는 도전 과제를 보다 정확하게 반영하는 불완전한 관측 조건에서 모델의 동작을 검토한다.

잡음(Noise)은 의미 있는 정보의 표현을 방해하는 관측 데이터의 불필요한 변동을 의미한다. 이러한 변동은 센서의 한계(Sensor Limitation), 전자기적 간섭(Electronic Interference), 환경적 외란(Environmental Disturbance), 전송 오류(Transmission Error), 확률적 측정 과정(Stochastic Measurement Process)으로부터 발생할 수 있다. 잡음에 대한 모델의 민감도를 평가하면 학습된 표현이 안정적인 기저 패턴을 포착하는지 또는 원본 학습 데이터의 취약한 특성에 과도하게 의존하는지 판단할 수 있다.

손상(Corruption)은 잡음뿐만 아니라 데이터 품질에 영향을 미치는 체계적인 변환을 포함하는 보다 포괄적인 입력 품질 저하(Input Degradation)의 범주를 나타낸다. 흐림(Blurring), 압축 왜곡(Compression Artifact), 관측값 누락(Missing Observation), 대비 감소(Reduced Contrast), 기하학적 왜곡(Geometric Distortion), 환경적 간섭(Environmental Interference)은 대표적인 손상 형태이다. 의도적으로 구성된 적대적 교란(Adversarial Perturbation)과 달리 일반적인 손상은 주로 정상적인 운영 조건, 장비의 한계 또는 데이터 수집 및 처리 과정의 불완전성에서 발생한다.

잡음 및 손상 벤치마킹(Noise and Corruption Benchmarking)의 주요 목적은 입력 품질이 변화함에 따라 발생하는 성능 저하(Performance Degradation)를 정량화하는 것이다. 이러한 벤치마크는 정상적인 평가 데이터셋에서의 모델 정확도만 보고하는 대신 다양한 손상 범주(Corruption Category)와 심각도 수준(Severity Level)에 걸쳐 성능을 측정한다. 이러한 접근법은 모델 강건성(Model Robustness)에 대한 보다 포괄적인 이해를 제공하고 양호한 조건에서 수행되는 기존 평가에서는 발견되지 않을 수 있는 취약점을 드러낸다.

표준화된 손상 벤치마크(Standardized Corruption Benchmark)는 일반적으로 상대적으로 깨끗하고 정확하게 주석이 부여된 관측값을 포함하는 참조 데이터셋(Reference Dataset)에서 시작된다. 이후 통제된 변환(Controlled Transformation)을 적용하여 원본 표본의 품질이 저하된 버전을 생성한다. 근본적인 의미론적 내용(Semantic Content)이 변하지 않는 경우 관련 참조 레이블을 유지함으로써 평가자는 입력 손상의 영향을 분리하고 일관된 실험 조건에서 모델의 예측 결과를 비교할 수 있다.

손상 심각도(Corruption Severity)는 적용된 품질 저하의 강도를 정의하며 모델의 민감도(Sensitivity)를 평가하기 위한 체계적인 메커니즘을 제공한다. 벤치마크는 경미한 외란에서부터 상당한 정보 손실에 이르기까지 여러 심각도 수준을 포함할 수 있다. 이러한 수준에 걸쳐 성능을 측정하면 평가자는 모델 정확도가 점진적으로 감소하는지, 특정 운영 범위(Operational Range) 내에서 안정적으로 유지되는지 또는 특정 임계값을 초과했을 때 급격하게 저하되는지 식별할 수 있다.

가우시안 잡음(Gaussian Noise)은 무작위 외란이 정규 확률분포(Normal Probability Distribution)를 따르는 일반적으로 사용되는 손상 모델이다. 가우시안 잡음은 다양한 측정 오류(Measurement Error)와 전자적 잡음 과정(Electronic Noise Process)에 대한 유용한 근사 모델을 제공한다. 서로 다른 가우시안 잡음 강도에서의 평가는 확률적 변동(Stochastic Fluctuation)에 대한 모델의 민감도를 특성화하는 데 도움을 준다. 그러나 가우시안 가정(Gaussian Assumption)은 복잡한 운영 환경에서 발생하는 구조화된 외란(Structured Disturbance)을 충분히 표현하지 못할 수 있다.

산탄 잡음(Shot Noise)은 물리적 측정 과정의 이산적인 통계적 특성에서 발생하며, 특히 광자 검출(Photon Detection)과 전하(Electrical Charge)를 포함하는 과정에서 나타난다. 영상 시스템에서 산탄 잡음은 사용 가능한 광자의 수가 제한되어 상대적인 측정 불확실성(Measurement Uncertainty)이 증가하는 저조도 조건(Low-Light Condition)에서 특히 중요하다. 평가 벤치마크에 산탄 잡음을 포함하면 센서 관측값에 신호 의존적 변동성(Signal-Dependent Variability)이 존재할 때 컴퓨터 비전 모델이 신뢰할 수 있는 상태를 유지하는지 평가할 수 있다.

충격성 잡음(Impulse Noise)은 개별 관측값이나 입력의 국소적인 영역에 영향을 미치는 갑작스러운 외란을 발생시킨다. 디지털 이미지에서 소금-후추 잡음(Salt-and-Pepper Noise)은 선택된 픽셀이 극단적인 밝기값을 가지는 대표적인 사례이다. 이러한 외란은 결함이 있는 센서 소자, 통신 오류(Communication Error), 하드웨어 오작동(Hardware Malfunction)으로부터 발생할 수 있다. 강건성 평가는 모델이 과도한 예측 오류를 발생시키지 않으면서 이러한 국소적 이상 현상(Localized Anomaly)을 견딜 수 있는지 검토한다.

흐림 손상(Blur Corruption)은 세밀한 공간 정보(Fine-Grained Spatial Information)의 가용성을 감소시키며 컴퓨터 비전 성능에 상당한 영향을 미칠 수 있다. 초점 흐림(Defocus Blur)은 불완전한 광학적 초점으로 인해 발생하는 반면, 움직임 흐림(Motion Blur)은 이미지 획득 과정에서의 상대적 움직임으로 인해 발생한다. 다른 형태의 흐림은 대기 산란(Atmospheric Scattering)이나 광학적 불완전성(Optical Imperfection)으로 인해 발생할 수 있다. 다양한 흐림 메커니즘을 평가하면 모델이 선명한 경계, 질감(Texture), 상세한 공간 특징(Spatial Feature)에 얼마나 강하게 의존하는지 파악할 수 있다.

기상 관련 손상(Weather-Related Corruption)은 시각적 인지와 센서 측정을 방해하는 환경 조건을 모사한다. 안개(Fog), 눈(Snow), 서리(Frost), 강수(Precipitation)는 가시성을 감소시키고 객체를 가리거나 관련 특징의 외형을 변화시킬 수 있다. 이러한 손상은 대기 조건을 일관되게 통제할 수 없는 환경에서 운영되는 자율주행 차량(Autonomous Vehicle), 이동 로봇(Mobile Robot), 실외 모니터링 시스템(Outdoor Monitoring System), 산업용 장비(Industrial Equipment)에서 특히 중요하다.

디지털 손상(Digital Corruption)은 연산 처리, 데이터 저장, 통신 및 표현 메커니즘에서 발생한다. 이미지 압축(Image Compression), 픽셀화(Pixelation), 양자화 오류(Quantization Error), 해상도 감소(Reduced Resolution)는 의미 있는 정보를 제거하거나 인위적인 패턴을 생성할 수 있다. 디지털 손상 조건에서의 평가는 대역폭 제한(Bandwidth Limitation)과 자원 제약(Resource Constraint)으로 인해 높은 수준의 데이터 압축이나 입력 품질 감소가 요구될 수 있는 엣지 컴퓨팅(Edge Computing) 및 분산 인공지능 시스템(Distributed AI System)에서 특히 중요하다.

광도학적 손상(Photometric Corruption)은 관측 데이터의 근본적인 의미론적 구조를 반드시 변화시키지는 않으면서 밝기와 색상 특성을 변경한다. 밝기 변화(Brightness Variation), 대비 감소(Contrast Reduction), 색상 변화(Color Shift), 노출 오류(Exposure Error)가 일반적인 사례이다. 이러한 변환은 시각 모델이 안정적인 의미론적 표현(Semantic Representation)을 학습했는지 또는 학습 환경에 특화된 조명 조건, 색상 분포(Color Distribution), 외형 특성(Appearance Characteristic)에 과도하게 의존하는지 평가하는 데 도움을 준다.

ImageNet-C는 일반적인 손상에 대한 이미지 분류 강건성(Image Classification Robustness)을 평가하기 위해 개발된 대표적인 벤치마크이다. 표준 구성은 잡음, 흐림, 기상, 디지털 범주로 분류된 15가지 손상 유형과 각 유형에 대한 5단계 심각도 수준을 포함한다. 이러한 변환을 ImageNet 검증 이미지(Validation Image)에 적용함으로써 해당 벤치마크는 서로 다른 이미지 분류 아키텍처(Image Classification Architecture)의 강건성을 비교하기 위한 일관된 평가 환경을 제공한다.

CIFAR-10-C와 CIFAR-100-C는 일반적인 손상 평가(Common Corruption Evaluation)를 보다 작은 규모의 이미지 분류 데이터셋으로 확장한다. 이러한 벤치마크는 상대적으로 적은 연산 요구사항(Computational Requirement)으로 통제된 강건성 실험을 수행할 수 있도록 하며, 아키텍처 선택(Architecture Selection), 데이터 증강(Data Augmentation), 학습 전략(Training Strategy)의 영향을 조사할 기회를 제공한다. 그러나 저해상도 이미지에서 얻은 결론을 고해상도 산업용 인지 작업이나 안전 필수 인지 작업(Safety-Critical Perception Task)에 자동으로 일반화해서는 안 된다.

ImageNet-P는 점진적으로 교란된 이미지 시퀀스에서 예측 안정성(Prediction Stability)을 검토함으로써 상호 보완적인 관점을 제공한다. 손상 벤치마크가 주로 품질이 저하된 관측값에서의 예측 정확도를 평가하는 반면, 교란 벤치마크(Perturbation Benchmark)는 연속적으로 발생하는 작은 변화가 일관되지 않은 모델 예측을 유발하는지 조사한다. 이러한 구분은 시간적 일관성(Temporal Consistency)이 추적(Tracking), 계획(Planning), 제어(Control) 성능에 영향을 미칠 수 있는 비디오 처리(Video Processing) 및 로봇 인지(Robotic Perception)에서 특히 중요하다.

손상 정확도(Corruption Accuracy)는 특정 손상 평가 데이터셋에서 올바르게 분류된 관측값의 비율을 측정한다. 각 손상 유형과 심각도 수준에 대한 정확도를 개별적으로 보고하면 종합 측정값(Aggregate Measurement)에 의해 가려질 수 있는 구체적인 취약점을 발견하는 데 도움을 준다. 또한 손상된 입력에 대한 정확도와 정상 입력 정확도(Clean Accuracy)를 비교하면 통제된 평가 조건에서 입력 품질의 변화로 인해 발생하는 성능 저하를 직접적으로 파악할 수 있다.

평균 손상 오류(Mean Corruption Error, mCE)는 여러 손상 범주에 걸친 분류 성능을 종합적으로 나타내기 위해 널리 사용되는 지표이다. 기존 ImageNet-C의 정의에서는 여러 심각도 수준에 걸쳐 누적된 손상 오류를 참조 AlexNet 모델의 해당 오류를 기준으로 정규화(Normalization)한다. 손상 유형 전반에 걸쳐 이러한 정규화된 값을 평균함으로써 확립된 벤치마크 프로토콜(Benchmark Protocol) 내에서 손상 난이도의 차이를 고려한 비교 측정값을 생성한다.

상대적 평균 손상 오류(Relative Mean Corruption Error, Relative mCE)는 정상 입력 분류 오류(Clean Classification Error)와 손상 입력 분류 오류(Corrupted Classification Error) 사이의 관계를 고려함으로써 추가적인 평가 관점을 제공한다. 이 지표의 목적은 손상으로 인한 성능 저하와 기준 예측 성능(Baseline Predictive Performance)의 차이를 구분하는 것이다. 정규화 규칙(Normalization Convention)은 비교 결과에 영향을 미칠 수 있으므로 평가 보고서에는 사용된 참조 모델, 집계 절차(Aggregation Procedure), 정확한 지표 정의(Metric Definition)를 명확하게 명시해야 한다.

성능 저하 곡선(Performance Degradation Curve)은 손상 심각도가 증가함에 따라 예측 정확도, 오류율 또는 기타 작업별 측정값(Task-Specific Measurement)이 어떻게 변화하는지 보여준다. 이러한 곡선은 비선형적 민감도(Nonlinear Sensitivity), 급격한 실패 전이(Abrupt Failure Transition), 손상 범주 간의 차이 등 단일 평균 점수에 의해 가려질 수 있는 정보를 제공한다. 또한 실제 운영 한계(Operating Boundary)와 허용 가능한 입력 품질 요구사항(Input Quality Requirement)을 식별하는 데 도움을 줄 수 있다.

손상 조건에서의 보정(Calibration under Corrupted Conditions)은 품질이 저하된 관측값이 예측 정확도와 예측 신뢰도에 서로 다른 영향을 미칠 수 있다는 점에서 신뢰성 평가의 중요한 측면이다. 모델은 점차 부정확해지면서도 높은 신뢰도를 가진 출력을 지속적으로 생성할 수 있다. 다양한 손상 심각도 수준에서 기대 보정 오차(Expected Calibration Error, ECE), 브라이어 점수(Brier Score), 음의 로그 가능도(Negative Log-Likelihood, NLL)를 평가하면 관측 품질이 저하될 때에도 신뢰도 추정값이 유용한 정보를 제공하는지 판단할 수 있다.

잡음 및 손상 평가는 이미지 분류를 넘어 객체 탐지(Object Detection), 의미론적 분할(Semantic Segmentation), 인스턴스 분할(Instance Segmentation)로 확장된다. 손상된 입력은 객체 위치 추정(Object Localization), 경계 상자 정확도(Bounding Box Accuracy), 분할 경계(Segmentation Boundary), 작거나 부분적으로 가려진 객체의 인식에 영향을 미칠 수 있다. 따라서 평가는 평균 정밀도의 평균(Mean Average Precision, mAP), 교집합 대 합집합 비율(Intersection over Union, IoU), 객체 범주 및 공간적 크기에 따른 성능 측정값 등 적절한 작업별 지표를 포함해야 한다.

음성 인식(Speech Recognition) 및 오디오 처리(Audio Processing) 시스템은 배경 잡음(Background Noise), 잔향(Reverberation), 신호 클리핑(Signal Clipping), 전송 왜곡(Transmission Distortion)과 같은 음향 손상(Acoustic Corruption)을 경험한다. 강건성 벤치마크는 인식 성능을 평가하기 위해 다양한 잡음 환경과 신호 대 잡음비(Signal-to-Noise Ratio, SNR)를 도입할 수 있다. 단어 오류율(Word Error Rate, WER)과 문자 오류율(Character Error Rate, CER) 같은 측정값은 음향 품질 저하가 음성 기반 인터페이스와 지능형 오디오 처리 응용 분야의 신뢰성에 어떠한 영향을 미치는지 보여준다.

시계열 분석(Time-Series Analysis)과 센서 기반 머신러닝(Sensor-Based Machine Learning)은 시간적 측정 과정(Temporal Measurement Process)을 반영하는 외란 조건에서의 평가를 필요로 한다. 표본 누락(Missing Sample), 불규칙한 표본 추출 간격(Irregular Sampling Interval), 신호 드리프트(Signal Drift), 충격성 외란(Impulsive Disturbance), 상관 잡음(Correlated Noise)은 관측 데이터 내부의 시간적 관계(Temporal Relationship)를 변화시킬 수 있다. 강건성 평가는 다양한 손상 조건에서 예측 정확도, 이상 탐지 성능(Anomaly Detection Performance), 의미 있는 시간적 패턴의 보존 여부를 검토해야 한다.

물리적 인공지능(Physical AI)과 로보틱스(Robotics)는 카메라, 라이다 센서(LiDAR Sensor), 관성 측정 장치(Inertial Measurement Unit, IMU), 위치 결정 시스템(Positioning System) 전반에서 동시에 발생하는 외란을 빈번하게 경험한다. 개별 센서 손상은 동기화 오류(Synchronization Error), 환경 변화, 기계적 진동(Mechanical Vibration)과 상호작용할 수 있다. 따라서 평가는 구성요소 수준의 성능과 함께 위치 추정 안정성(Localization Stability), 장애물 탐지 신뢰성(Obstacle Detection Reliability), 임무 완료(Mission Completion), 안전한 복구 동작(Safe Recovery Behavior)을 포함하는 시스템 수준의 결과를 조사해야 한다.

응용 분야별 손상 벤치마크(Application-Specific Corruption Benchmark)의 설계에는 현실적인 운영 조건에 대한 신중한 고려가 필요하다. 인위적인 변환은 임의적인 변형이 아니라 실제로 발생할 수 있는 센서 특성, 환경적 외란, 데이터 처리 한계를 반영해야 한다. 과도한 손상은 작업 관련 정보(Task-Relevant Information)를 파괴하고 기존 참조 레이블을 무효화할 수 있다. 의미 있는 심각도 범위(Severity Range)를 확립하면 평가 결과의 해석 가능성을 유지하고 실제 배포 요구사항과의 관련성을 확보할 수 있다.

데이터 증강(Data Augmentation), 잡음 주입(Noise Injection), 표현 정규화(Representation Regularization), 손상 인식 학습(Corruption-Aware Learning)과 같은 학습 전략은 품질이 저하된 조건에서 모델 성능을 향상시킬 수 있다. 그러나 평가에서는 일반화 가능한 강건성 개선과 특정 벤치마크 변환에 대한 적응(Adaptation)을 구분해야 한다. 독립적인 손상 유형, 이전에 관측하지 못한 심각도 수준, 자연적으로 품질이 저하된 데이터셋을 활용하면 관측된 성능 개선이 학습 과정에서 경험한 조건을 넘어 확장되는지 판단하는 데 도움을 준다.

벤치마크 오염(Benchmark Contamination)과 평가 누출(Evaluation Leakage)은 신뢰할 수 있는 손상 평가에 대한 중요한 위협을 나타낸다. 동일한 손상 테스트 데이터셋을 활용하여 모델 아키텍처나 하이퍼파라미터(Hyperparameter)를 반복적으로 조정하면 지나치게 낙관적인 성능 추정값이 생성될 수 있다. 비교 강건성 실험(Comparative Robustness Experiment)의 무결성(Integrity)을 유지하기 위해서는 독립적인 검증 절차, 명확하게 문서화된 학습 변환, 평가를 위해 별도로 유보된 손상 시나리오(Held-Out Corruption Scenario)가 필요하다.

포괄적인 잡음 및 손상 평가 프레임워크(Noise and Corruption Evaluation Framework)는 표준화된 벤치마크, 현실적인 품질 저하 모델(Degradation Model), 다양한 심각도 수준, 작업별 지표, 보정 평가(Calibration Assessment), 운영 검증(Operational Validation)을 통합한다. 이러한 프레임워크의 목적은 발생 가능한 모든 외란에 대한 면역성을 보장하는 것이 아니라 입력 품질과 시스템 성능 사이의 측정 가능한 관계를 확립하는 것이다. 이러한 관계는 강건하고 신뢰할 수 있으며 안정적으로 의존할 수 있는 인공지능 시스템을 개발하기 위한 실용적인 기반을 제공한다.

## 09.04 Fairness Metrics [w/Code]

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

공정성 지표(Fairness Metric)는 인공지능 시스템이 개인과 인구 집단 전반에 걸쳐 형평성 있는 결과를 생성하는지 평가하기 위한 정량적 메커니즘을 제공한다. 정확도(Accuracy)와 예측 오차(Prediction Error)와 같은 기존 성능 측정값은 주로 전반적인 예측 능력을 설명하지만 체계적인 격차(Systematic Disparity)를 은폐할 수 있다. 공정성 평가(Fairness Evaluation)는 예측, 의사결정 및 관련 오류가 해당 집단 사이에서 어떻게 분포하는지 조사함으로써 기존 모델 평가의 범위를 확장한다.

인공지능에서의 공정성(Fairness)은 응용 분야의 목표, 사회적 조건, 윤리적 원칙(Ethical Principle), 운영 요구사항에 의존하는 다차원적 개념(Multidimensional Concept)이다. 하나의 수학적 정의에 따라 공정하다고 판단된 모델이 다른 공정성 기준(Fairness Criterion)을 위반할 수 있다. 따라서 공정성 지표는 윤리적 수용 가능성(Ethical Acceptability)에 대한 보편적인 지표로 해석하기보다는 맥락에 따른 해석과 책임 있는 의사결정이 필요한 특정 속성의 형식적 측정값으로 해석해야 한다.

보호 속성(Protected Attribute)은 인공지능 시스템이 잠재적으로 차별적인 결과를 생성하는지 조사하기 위해 사용되는 특성이다. 이러한 속성에는 연령, 성별, 장애 여부, 민족적 배경 또는 응용 분야와 관련 규정에 해당하는 기타 특성이 포함될 수 있다. 공정성 평가에서는 적절한 개인정보 보호(Privacy Protection)와 데이터 거버넌스(Data Governance) 관행을 유지하면서 이러한 속성이 어떻게 수집되고 표현되며 보호되고 활용되는지 신중하게 고려해야 한다.

집단 공정성(Group Fairness)은 사전에 정의된 인구 집단 사이에서 모델 예측이나 의사결정의 통계적 특성(Statistical Property)이 서로 다른지 평가한다. 이러한 특성에는 양성 예측률(Positive Prediction Rate), 분류 오류(Classification Error), 예측 정확도(Predictive Accuracy), 추정 확률(Estimated Probability) 등이 포함될 수 있다. 집단 공정성 지표는 종합 성능 측정값에 가려진 체계적인 격차를 식별하는 데 특히 유용하지만 개인에 대한 처리 방식의 차이를 완전하게 포착하지는 못할 수 있다.

개인 공정성(Individual Fairness)은 관련 작업 특성 측면에서 유사한 개인들이 유사한 예측이나 의사결정 결과를 받는지에 초점을 맞춘다. 이러한 접근법은 개인 간의 어떠한 차이가 의미 있는지를 정의하는 적절한 유사도 함수(Similarity Function)에 의존한다. 유사성 정의에는 주관적인 가정(Subjective Assumption), 역사적 편향(Historical Bias), 근본적인 의사결정 맥락에 대한 불완전한 표현이 포함될 수 있으므로 이러한 함수를 확립하는 것은 어려운 과제가 될 수 있다.

인구통계학적 동등성(Demographic Parity)은 통계적 동등성(Statistical Parity)이라고도 하며, 양성 예측을 받을 확률이 관련 인구 집단 전반에서 동일해야 한다는 기준이다. 이러한 기준은 예측 결과가 보호 집단 소속 여부(Protected Group Membership)로부터 독립적인지 평가한다. 기회에 대한 형평성 있는 접근이 핵심 목표인 경우 유용할 수 있지만, 관측된 목표 분포(Target Distribution)나 개인별 자격 요건의 차이를 직접적으로 고려하지는 않는다.

통계적 동등성 차이(Statistical Parity Difference, SPD)는 지정된 두 인구 집단 사이의 양성 예측률 차이를 측정한다. 일반적으로 비교 집단(Comparison Group)의 양성 예측률에서 참조 집단(Reference Group)의 양성 예측률을 차감하여 계산한다. 0에 가까운 값은 해당 기준에서 유사한 선택률(Selection Rate)을 나타내며, 양수 또는 음수 값은 관측된 격차의 방향과 크기를 보여준다.

불균형 영향(Disparate Impact)은 지정된 집단 사이의 양성 예측률에 대한 절대적인 차이 대신 비율을 측정한다. 1에 가까운 비율은 유사한 선택률을 나타내는 반면, 상당한 편차는 불평등한 결과를 나타낼 수 있다. 고용 관련 맥락에서는 5분의 4 규칙(Four-Fifths Rule)이 선별 지침으로 사용되기도 하지만, 이러한 임계값을 충족하거나 위반한다는 사실만으로 법적 준수 여부(Legal Compliance)나 차별(Discrimination)이 독립적으로 확립되는 것은 아니다.

기회 균등(Equal Opportunity)은 서로 다른 인구 집단의 참양성률(True Positive Rate, TPR)에 초점을 맞춘다. 이러한 기준은 실제로 양성 목표 조건을 충족하는 개인들이 집단 소속 여부와 관계없이 유사한 확률로 양성 예측을 받아야 한다는 것을 요구한다. 거짓음성 예측(False Negative Prediction)으로 인해 자격을 갖춘 개인이 중요한 서비스, 기회 또는 유익한 개입(Beneficial Intervention)에 접근하지 못할 수 있는 경우에 특히 중요하다.

기회 균등 차이(Equal Opportunity Difference, EOD)는 인구 집단 사이의 참양성률 격차를 정량화한다. 0에 가까운 값은 모델이 평가 대상 집단 전반에서 유사한 비율로 양성 사례를 식별한다는 것을 나타낸다. 그러나 기회 균등은 거짓양성률(False Positive Rate, FPR)을 직접적으로 제한하지 않으므로 모델이 이러한 기준을 충족하면서도 잘못된 양성 예측과 그에 따른 결과를 불균등하게 발생시킬 수 있다.

균등화 오즈(Equalized Odds)는 인구 집단 전반에서 비교 가능한 참양성률과 거짓양성률을 요구함으로써 기회 균등의 개념을 확장한다. 이러한 기준은 실제 목표 결과가 주어졌을 때 모델 예측이 보호 집단 소속 여부와 조건부 독립(Conditional Independence) 관계를 가지는지 평가한다. 올바른 양성 예측과 잘못된 양성 예측을 모두 고려함으로써 균등화 오즈는 분류 동작(Classification Behavior)에서 발생하는 격차에 대한 보다 포괄적인 평가를 제공한다.

평균 오즈 차이(Average Odds Difference, AOD)는 참양성률과 거짓양성률의 격차를 집계된 측정값(Aggregated Measurement)을 통해 종합적으로 나타낸다. 이러한 지표는 편리한 개요를 제공하지만 부호가 있는 차이(Signed Difference)가 서로 부분적으로 상쇄되어 상당한 격차를 은폐할 수 있다. 따라서 신뢰할 수 있는 평가는 종합 측정값과 함께 개별 오류율 차이를 보고하고 부호 기반 집계(Signed Aggregation)와 절댓값 기반 집계(Absolute Aggregation) 규칙을 구분해야 한다.

예측 동등성(Predictive Parity)은 양성 예측도(Positive Predictive Value, PPV)가 인구 집단 전반에서 유사한지 검토한다. 양성 예측도는 모델이 양성 결과를 예측했을 때 해당 개인이 실제로 양성 목표 조건을 충족할 확률을 나타낸다. 이러한 기준은 양성 의사결정의 신뢰성이 집단 전반에서 비교 가능한 수준으로 유지되어야 하는 경우에 중요하며, 특히 중대한 결과를 수반하는 분류 작업에서 관련성이 높다.

거짓양성률 동등성(False Positive Rate Parity)은 양성 목표 조건을 충족하지 않는 개인들이 인구 집단 전반에서 비교 가능한 비율로 잘못 양성으로 분류되는지 평가한다. 이러한 기준은 잘못된 양성 예측이 상당한 부담이나 부정적인 결과를 초래할 때 특히 중요해진다. 거짓양성 격차(False Positive Disparity)를 평가하면 특정 집단이 유해한 분류 오류에 불균형적으로 노출되는지 식별하는 데 도움을 준다.

거짓음성률 동등성(False Negative Rate Parity)은 양성 목표 조건을 충족하는 개인들이 집단 전반에서 비교 가능한 비율로 잘못 음성으로 분류되는지 검토한다. 거짓음성률(False Negative Rate, FNR)은 1에서 참양성률을 차감한 값과 동일하므로 일관된 정의하에서 이러한 기준은 기회 균등과 수학적으로 동등하다. 이러한 해석은 탐지 누락(Missed Detection), 기회 박탈(Denied Opportunity), 간과된 유익한 개입의 불균등한 분포를 강조한다.

집단 내 보정(Calibration within Groups)은 예측 확률이 평가 대상 각 인구 집단에서 관측된 결과의 발생 빈도와 일치해야 한다는 것을 요구한다. 예를 들어, 70%의 예측 확률을 부여받은 개인들은 해당 집단 내에서 약 70%의 양성 결과를 나타내야 한다. 집단 보정(Group Calibration)은 단순히 유사한 종합 정확도를 달성하는 것을 넘어 확률 추정값이 서로 다른 모집단에서 비교 가능한 의미를 가지는지 판단하는 데 도움을 준다.

충분성(Sufficiency)과 분리성(Separation)은 일반적으로 사용되는 여러 공정성 기준에 통계적 기반을 제공한다. 충분성은 모델 예측이나 점수가 주어졌을 때 실제 결과가 보호 속성으로부터 조건부 독립적인지와 관련된다. 분리성은 실제 결과가 주어졌을 때 예측이 보호 속성으로부터 조건부 독립적인지와 관련된다. 이러한 개념은 예측 동등성, 보정 관련 기준(Calibration-Related Criterion), 균등화 오즈 및 기타 공정성 측정값의 기반이 되는 가정을 명확하게 한다.

인구 집단들이 서로 다른 기저 결과 발생 빈도(Underlying Outcome Frequency)를 나타내는 경우 공정성 기준은 수학적으로 양립할 수 없는 상태가 될 수 있다. 일반적으로 관련 기저 발생률(Base Rate)이 서로 다를 때 완벽하지 않고 퇴화하지 않은 분류기(Nondegenerate Classifier)는 모든 보정 관련 요구사항과 오류율 동등성(Error-Rate Parity) 요구사항을 동시에 충족할 수 없다. 이러한 비양립성(Incompatibility)은 공정성 평가가 단순히 사용 가능한 모든 지표를 최적화하는 것이 아니라 어떠한 격차가 가장 중요한지에 대한 실질적인 선택을 포함한다는 것을 보여준다.

반사실적 공정성(Counterfactual Fairness)은 적절한 인과 모델(Causal Model) 내에서 보호 속성에 대한 가상적 개입(Hypothetical Intervention)이 발생했을 때 개인의 예측 결과가 변하지 않고 유지되는지 평가한다. 이러한 접근법은 정당한 예측 관계와 보호 특성에 관련된 영향을 구분하고자 한다. 그러나 그 타당성은 인과적 가정(Causal Assumption), 구조적 관계(Structural Relationship), 반사실적 추론(Counterfactual Reasoning)을 뒷받침할 수 있는 충분한 근거의 가용성에 크게 의존한다.

교차적 공정성(Intersectional Fairness)은 각각의 보호 속성을 독립적으로 평가하는 대신 여러 특성의 조합으로 정의된 집단 사이의 격차를 검토한다. 모델은 연령이나 성별 범주에 대해 개별적으로 평가했을 때 형평성이 있는 것처럼 보이면서도 특정 특성 조합에서는 상당한 격차를 나타낼 수 있다. 교차적 분석(Intersectional Analysis)은 이러한 숨겨진 패턴을 발견하는 데 도움을 주지만, 작은 하위 집단 표본 크기(Subgroup Sample Size)는 상당한 통계적 불확실성을 유발할 수 있다.

최저 성능 집단 평가(Worst-Group Performance)는 관련 인구 집단에서 관측된 가장 낮은 예측 성능을 식별함으로써 상호 보완적인 관점을 제공한다. 이러한 접근법은 집단 평균 간의 차이에만 초점을 맞추는 대신 가장 신뢰성이 낮은 예측 결과를 받는 집단의 경험을 강조한다. 최저 성능 집단 정확도(Worst-Group Accuracy), 재현율(Recall) 또는 기타 작업별 측정값은 이질적인 모집단(Heterogeneous Population) 전반에서 허용 가능한 최소 성능 요구사항을 확립하는 데 도움을 줄 수 있다.

회귀 작업(Regression Task)에서의 공정성 평가는 이산적인 분류 의사결정이 아닌 연속적인 예측 결과를 반영하는 측정값을 필요로 한다. 평균 절대 오차(Mean Absolute Error, MAE), 평균 제곱 오차(Mean Squared Error, MSE), 체계적인 예측 편향(Systematic Prediction Bias), 잔차 분포(Residual Distribution)의 차이는 특정 집단이 지속적으로 낮은 정확도의 예측을 경험하는지 보여줄 수 있다. 또한 평가에서는 과대 추정(Overestimation)과 과소 추정(Underestimation)이 의도된 응용 환경에서 서로 다른 결과를 초래하는지 고려해야 한다.

순위화 및 추천 시스템(Ranking and Recommendation System)은 항목의 위치가 가시성(Visibility), 노출(Exposure), 잠재적인 기회에 영향을 미치기 때문에 추가적인 공정성 고려사항을 발생시킨다. 노출 동등성(Exposure Parity), 위치 가중 효용(Position-Weighted Utility), 집단별 관련성 측정값(Group-Specific Relevance Measurement)은 순위화 메커니즘이 관심을 형평성 있게 분배하는지 평가하는 데 도움을 줄 수 있다. 이러한 평가에서는 추천을 받는 사용자에 대한 공정성과 순위화된 콘텐츠에 포함된 개인이나 조직에 대한 공정성을 구분해야 한다.

통계적 불확실성(Statistical Uncertainty)은 공정성 지표를 해석할 때 필수적인 고려사항이다. 특히 평가 데이터셋에 소수 집단이나 과소 대표 집단(Underrepresented Group)의 관측값이 제한적으로 포함된 경우, 관측된 격차는 부분적으로 표본 변동성(Sampling Variability)에서 발생할 수 있다. 신뢰구간(Confidence Interval), 부트스트랩 재표본 추출(Bootstrap Resampling), 적절한 통계적 비교(Statistical Comparison)는 추정된 격차의 정밀도를 판단하는 데 도움을 준다. 통계적 유의성(Statistical Significance)은 관측된 차이의 실질적인 중요성과도 구분되어야 한다.

데이터 품질(Data Quality)과 주석 신뢰성(Annotation Reliability)은 공정성 측정의 타당성에 직접적인 영향을 미친다. 역사적 레이블(Historical Label)은 객관적인 목표 조건이 아니라 기존의 불평등, 일관되지 않은 제도적 의사결정(Institutional Decision), 불완전한 관측값을 반영할 수 있다. 따라서 이러한 레이블을 정확하게 재현하는 모델은 역사적 격차를 강화할 수 있다. 공정성 평가에서는 기록된 모든 레이블을 의심할 여지가 없는 정답(Ground Truth)으로 취급하는 대신 참조 결과(Reference Outcome)의 적절성을 검토해야 한다.

의사결정 임계값(Decision Threshold)은 예측 확률을 이산적인 결과로 변환하는 방법을 결정하기 때문에 공정성 지표에 상당한 영향을 미칠 수 있다. 집단별 점수 분포(Score Distribution)가 서로 다르면 공통 임계값(Common Threshold)이 서로 다른 오류율을 생성할 수 있다. 대안적인 임계값 정책(Threshold Policy)은 특정 격차를 감소시키면서 다른 공정성 기준, 예측 성능 또는 법적 요구사항에 영향을 미칠 수 있다. 따라서 임계값 평가에서는 의사결정 정책이 초래하는 보다 포괄적인 결과를 고려해야 한다.

공정성 인식 모델 개발(Fairness-Aware Model Development)은 데이터 준비, 모델 학습 또는 후처리(Post-Processing) 과정에서 식별된 격차를 감소시키기 위한 기법을 통합한다. 대표적인 접근법에는 표본 재가중(Sample Reweighting), 공정성 제약 최적화(Fairness-Constrained Optimization), 보정된 의사결정 정책(Calibrated Decision Policy)이 포함된다. 하나의 공정성 정의에서의 개선이 다른 기준이나 운영 조건에서는 불리한 결과를 초래할 수 있으므로 이러한 기법의 효과는 독립적인 데이터셋과 여러 관련 지표를 활용하여 평가해야 한다.

운영 환경 공정성 모니터링(Production Fairness Monitoring)은 운영 조건이 변화함에 따라 발생하는 격차를 검토함으로써 평가의 범위를 초기 모델 개발 이후로 확장한다. 모집단 구성(Population Composition), 데이터 수집 과정(Data Acquisition Process), 의사결정 정책, 모델 버전의 변화는 시간에 따라 공정성 특성을 변화시킬 수 있다. 주기적인 하위 집단 평가(Subgroup Assessment), 불확실성 분석(Uncertainty Analysis), 문서화된 검토 절차는 새롭게 발생하는 격차를 식별하고 시정 조치(Corrective Action)나 추가 조사가 필요한지 판단하는 데 도움을 준다.

포괄적인 공정성 평가 프레임워크(Fairness Evaluation Framework)는 맥락적 요구사항(Contextual Requirement), 집단 및 개인 공정성 기준, 교차적 분석, 통계적 불확실성, 데이터 품질 평가, 지속적인 운영 모니터링을 통합한다. 이러한 프레임워크의 목적은 윤리적 판단(Ethical Judgment)을 단일 수치 점수로 축소하는 것이 아니라 모델 결과와 오류의 분포에 대한 투명한 근거를 제공하는 것이다. 이러한 근거는 책임 있는 거버넌스(Responsible Governance)와 보다 형평성 있고 신뢰할 수 있는 인공지능 시스템의 개발을 지원한다.

## 09.05 Subgroup Evaluation [w/Code]

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

하위 집단 평가(Subgroup Evaluation)는 평가 모집단의 서로 다른 하위 집합에 걸쳐 인공지능 성능을 평가하기 위한 체계적인 접근법이다. 종합 지표(Aggregate Metric)는 모델의 전반적인 능력에 대한 유용한 개요를 제공하지만 서로 다른 특성을 가진 집단 사이의 상당한 성능 차이를 은폐할 수 있다. 하위 집단 평가는 이러한 숨겨진 변동을 드러내고 모델의 강건성(Robustness), 공정성(Fairness), 신뢰성(Reliability)에 대한 보다 상세한 이해를 확립한다.

하위 집단(Subgroup)은 평가 목표와 관련된 하나 이상의 사전 정의된 특성을 공유하는 관측값의 하위 집합(Subset)을 나타낸다. 이러한 특성에는 인구통계학적 속성(Demographic Attribute), 환경 조건(Environmental Condition), 지리적 위치(Geographical Location), 장치 구성(Device Configuration), 객체 범주(Object Category), 운영 시나리오(Operational Scenario) 등이 포함될 수 있다. 하위 집단의 정의는 사용 가능한 평가 데이터를 임의로 분할하는 것이 아니라 의도된 배포 환경 내에서 의미 있는 차이를 반영해야 한다.

종합 평가(Aggregate Evaluation)의 한계는 데이터셋에 포함된 집단들의 대표성 수준(Representation Level)이 상당히 다를 때 특히 명확하게 나타난다. 모델은 빈번하게 표현되는 관측값에서 효과적으로 동작함으로써 높은 전체 정확도(Overall Accuracy)를 달성하면서도 규모가 작은 집단에서는 신뢰할 수 없는 예측을 생성할 수 있다. 종합 측정값은 하위 집단의 구성 비율(Subgroup Prevalence)에 영향을 받기 때문에 다수 집단의 우수한 성능이 소수 집단에서 발생하는 중요한 실패를 은폐할 수 있다.

하위 집단 평가는 모델 성능이 달라질 수 있는 관련 평가 차원(Evaluation Dimension)을 식별하는 것에서 시작된다. 의료 응용 분야에서는 이러한 차원에 연령 범위, 임상적 상태(Clinical Condition), 의료 영상 장치(Medical Imaging Device)가 포함될 수 있다. 산업용 인지 시스템(Industrial Perception System)에서는 조명 조건, 객체 재질, 제조 구성(Manufacturing Configuration), 센서 특성(Sensor Characteristic) 등이 포함될 수 있다. 선택된 평가 차원은 실제 위험과 운영 요구사항(Operational Requirement)에 부합해야 한다.

인구통계학적 하위 집단 평가(Demographic Subgroup Evaluation)는 연령, 성별, 민족적 배경, 장애 여부와 같은 특성으로 정의된 모집단 사이에서 예측 성능이 서로 다른지 조사한다. 이러한 평가 형태는 인공지능 시스템이 서비스, 기회 또는 중대한 의사결정에 대한 접근에 영향을 미칠 때 특히 중요하다. 인구통계학적 정보의 분석에는 적절한 개인정보 보호(Privacy Protection), 윤리적 데이터 수집(Ethical Data Collection), 규제 준수(Regulatory Compliance)가 수반되어야 한다.

환경적 하위 집단 평가(Environmental Subgroup Evaluation)는 서로 다른 물리적 또는 맥락적 조건에서 모델 성능을 검토한다. 컴퓨터 비전 시스템(Computer Vision System)은 주간, 야간, 실내 조명, 안개, 비 또는 기타 환경적 변화 조건에서 개별적으로 평가될 수 있다. 이러한 분석은 모델이 의도된 운영 환경(Operational Environment) 전반에서 신뢰할 수 있는 성능을 유지하는지 또는 학습 데이터셋에서 지배적으로 나타나는 조건에 과도하게 의존하는지 판단하는 데 도움을 준다.

기술적 하위 집단 평가(Technical Subgroup Evaluation)는 하드웨어, 소프트웨어 및 데이터 획득 메커니즘(Data Acquisition Mechanism)과 관련된 변동에 초점을 맞춘다. 서로 다른 카메라 모델, 센서 해상도(Sensor Resolution), 통신 구성(Communication Configuration), 전처리 파이프라인(Preprocessing Pipeline)은 서로 다른 입력 분포(Input Distribution)를 생성할 수 있다. 이러한 기술적 하위 집단을 평가하면 호환성 문제(Compatibility Issue)를 식별하고 이질적인 인프라와 배포 구성 전반에서 모델 성능이 일관되게 유지되는지 판단할 수 있다.

하위 집단의 정의에는 범주형 속성(Categorical Attribute)이나 의미 있는 구간으로 분할된 연속형 변수(Continuous Variable)가 포함될 수 있다. 온도, 거리, 속도, 조명 강도(Illumination Intensity)와 같은 연속적인 특성은 신중하게 선택된 구간 경계(Interval Boundary)를 필요로 한다. 지나치게 넓은 구간은 중요한 성능 전이(Performance Transition)를 은폐할 수 있는 반면, 지나치게 좁은 구간은 불충분한 표본 크기(Sample Size)와 신뢰하기 어려운 통계적 추정값(Statistical Estimate)을 생성할 수 있다.

교차적 하위 집단 평가(Intersectional Subgroup Evaluation)는 여러 특성의 조합을 동시에 검토한다. 인지 모델(Perception Model)은 저조도 조건(Low-Light Condition)과 원거리 객체(Distant Object)를 각각 독립적으로 평가할 때 적절한 성능을 나타내면서도 두 조건이 동시에 발생하면 실패할 수 있다. 교차적 분석(Intersectional Analysis)은 개별적인 하위 집단 측정으로 식별할 수 없는 상호작용(Interaction)을 드러내고 복잡한 운영 환경에 대한 보다 현실적인 평가를 제공한다.

하위 집단별 지표(Subgroup-Specific Metric)의 선택은 근본적인 머신러닝 작업과 예측 오류로 인해 발생하는 결과에 부합해야 한다. 분류 시스템(Classification System)은 각 하위 집단에 대한 정확도(Accuracy), 정밀도(Precision), 재현율(Recall), 특이도(Specificity), F1 점수(F1 Score)를 필요로 할 수 있다. 회귀 시스템(Regression System)은 절대 오차(Absolute Error), 제곱 오차(Squared Error), 체계적 편향(Systematic Bias) 측정값을 필요로 할 수 있다. 객체 탐지 시스템(Object Detection System)은 위치 추정 정확도(Localization Accuracy)와 범주별 평균 정밀도(Category-Specific Average Precision)를 필요로 할 수 있다.

하위 집단 정확도(Subgroup Accuracy)는 평가 데이터셋에서 정의된 하위 집합 내의 올바르게 예측된 관측값 비율을 측정한다. 하위 집단 정확도를 비교하면 서로 다른 모집단이나 운영 조건에 걸친 성능 일관성(Performance Consistency)에 대한 초기 지표를 확보할 수 있다. 그러나 하위 집단 사이의 목표 분포(Target Distribution)가 상당히 다르면 정확도만으로는 잘못된 해석을 유발할 수 있으므로 상호 보완적인 클래스별 오류 측정(Class-Specific Error Measurement)이 필요하다.

혼동 행렬 분석(Confusion Matrix Analysis)은 각 하위 집단 내에서의 분류 동작(Classification Behavior)을 보다 상세하게 표현한다. 개별 혼동 행렬(Confusion Matrix)은 참양성(True Positive), 참음성(True Negative), 거짓양성(False Positive), 거짓음성(False Negative)의 분포를 보여준다. 이러한 측정값은 성능 차이가 탐지 누락(Missed Detection), 잘못된 경보(Incorrect Alarm) 또는 서로 다른 운영적·사회적 결과를 초래하는 기타 분류 오류에서 비롯되는지 판단하는 데 도움을 준다.

하위 집단 정밀도(Subgroup Precision)와 재현율(Recall)은 불균형한 목표 분포(Imbalanced Target Distribution)를 포함하는 작업을 평가할 때 특히 유용하다. 정밀도는 양성 예측(Positive Prediction)의 신뢰성을 설명하는 반면, 재현율은 실제 양성 관측값을 식별하는 능력을 측정한다. 이러한 지표를 하위 집단별로 개별적으로 검토하면 특정 모집단이나 운영 조건에서 잘못된 예측 또는 기회 상실(Missed Opportunity)이 불균형적으로 발생하는지 파악할 수 있다.

성능 격차 측정값(Performance Disparity Measure)은 하위 집단별 평가 결과 사이의 차이를 정량화한다. 절대 차이(Absolute Difference), 상대 차이(Relative Difference), 성능 비율(Performance Ratio)은 관측된 격차의 크기에 대한 상호 보완적인 설명을 제공한다. 서로 다른 비교 규칙(Comparison Convention)은 동일한 기저 결과에 대해서도 상당히 다른 해석을 생성할 수 있으므로 평가자는 참조 하위 집단(Reference Subgroup), 측정 방향(Measurement Direction), 집계 절차(Aggregation Procedure)를 명확하게 식별해야 한다.

최저 성능 집단 평가(Worst-Group Performance)는 사전에 정의된 평가 하위 집단에서 달성된 가장 낮은 성능을 측정한다. 이러한 지표는 평균적인 예측 능력에서 가장 신뢰성이 낮은 예측을 경험하는 조건이나 모집단으로 평가의 초점을 이동시킨다. 최저 집단 정확도(Worst-Group Accuracy), 최소 하위 집단 재현율(Minimum Subgroup Recall), 최대 하위 집단 예측 오차(Maximum Subgroup Prediction Error)는 안전 필수 응용 분야(Safety-Critical Application)나 사회적으로 중대한 결과를 수반하는 응용 분야의 최소 신뢰성 요구사항을 확립할 때 특히 유용하다.

하위 집단 성능의 매크로 평균(Macro-Averaged Subgroup Performance)은 표본 크기와 관계없이 평가 대상 각 하위 집단에 동일한 중요도를 부여한다. 반면 표본 가중 집계(Sample-Weighted Aggregation)는 더 많은 관측값을 포함하는 집단에 더 큰 영향력을 부여한다. 이러한 집계 전략을 비교하면 전체 성능이 빈번하게 표현되는 집단에 의해 지배되는지, 성능 개선이 보다 광범위한 평가 모집단 전반에 걸쳐 일관되게 확장되는지 판단하는 데 도움을 준다.

표본 크기(Sample Size)는 통계적 신뢰성(Statistical Reliability)이 사용 가능한 관측값의 수와 분포에 의존하기 때문에 하위 집단 평가의 근본적인 고려사항이다. 규모가 작은 하위 집단은 특히 평가 대상 결과가 드물게 발생하는 경우 변동성이 매우 높은 성능 추정값(Performance Estimate)을 생성할 수 있다. 성능 지표와 함께 하위 집단별 표본 수(Subgroup Sample Count) 및 클래스별 관측값 수(Class-Specific Observation Count)를 보고하는 것은 측정된 격차가 충분한 근거에 의해 뒷받침되는지 판단하기 위해 필수적이다.

신뢰구간(Confidence Interval)은 하위 집단 성능 추정값과 관련된 불확실성(Uncertainty)을 정량적으로 표현한다. 부트스트랩 재표본 추출(Bootstrap Resampling), 이항 신뢰구간(Binomial Confidence Interval), 기타 통계적 추정 방법(Statistical Estimation Method)은 관측된 측정값의 정밀도를 특성화하는 데 도움을 줄 수 있다. 평가 절차는 동일한 개인, 장치 또는 운영 환경에서 반복적으로 획득된 측정값과 같이 관측값 사이에 존재하는 의존성(Dependency)을 고려해야 한다.

하위 집단 사이의 통계적 비교(Statistical Comparison)는 의미 있는 성능 차이와 무작위 표본 추출(Random Sampling)에 기인하는 변동을 구분해야 한다. 가설 검정(Hypothesis Testing)과 적절한 불확실성 분석(Uncertainty Analysis)은 이러한 구분을 지원할 수 있지만 통계적 유의성(Statistical Significance)이 반드시 실질적인 중요성(Practical Importance)을 확립하는 것은 아니다. 반대로 사용 가능한 하위 집단 표본 크기가 불충분한 경우 잠재적으로 중대한 결과를 초래할 수 있는 격차도 통계적 유의성에 도달하지 못할 수 있다.

다수의 하위 집단을 동시에 평가하면 다중 비교 문제(Multiple Comparison Problem)가 발생한다. 검토 대상 집단의 수가 증가함에 따라 우연히 통계적으로 유의한 것처럼 보이는 차이를 식별할 확률도 증가한다. 적절한 통계적 보정(Statistical Correction), 사전에 정의된 평가 가설(Evaluation Hypothesis), 독립적인 확인 데이터셋(Independent Confirmation Dataset)은 예상하지 못한 모델 실패 패턴을 조사하는 능력을 유지하면서도 잘못된 결론을 도출할 가능성을 감소시키는 데 도움을 준다.

하위 집단 보정(Subgroup Calibration)은 예측 확률(Predicted Probability)이 개별 집단 내에서 관측된 결과의 발생 빈도(Observed Outcome Frequency)를 정확하게 반영하는지 평가한다. 모델은 전체적으로 만족스러운 보정 성능을 나타내면서도 특정 하위 집단에 대해서는 확률을 체계적으로 과대 추정(Overestimation)하거나 과소 추정(Underestimation)할 수 있다. 집단별 신뢰성 측정값(Group-Specific Reliability Measurement), 보정 오차(Calibration Error), 확률 점수 규칙(Probability Scoring Rule)은 이러한 차이를 드러내고 보다 신뢰할 수 있는 의사결정을 지원한다.

하위 집단 평가에서는 목표 발생률(Target Prevalence)과 기저 데이터 분포(Underlying Data Distribution)의 차이를 고려해야 한다. 관측된 성능의 변동은 작업 난이도(Task Difficulty), 측정 품질(Measurement Quality), 클래스 구성(Class Composition), 실질적인 모델 한계(Model Limitation)의 차이를 반영할 수 있다. 신중하게 통제된 비교(Controlled Comparison)와 층화 분석(Stratified Analysis)은 측정된 모든 격차를 차별적인 모델 동작의 근거로 자동 해석하지 않으면서 이러한 기여 요인들을 구분하는 데 도움을 준다.

데이터 대표성(Data Representation)은 하위 집단 평가의 효과를 결정하는 데 핵심적인 역할을 수행한다. 과소 대표된 모집단(Underrepresented Population)이나 운영 조건은 신뢰할 수 있는 결론을 뒷받침하기에 불충분한 관측값을 포함할 수 있다. 표적 데이터 수집(Targeted Data Collection), 주석 포괄 범위(Annotation Coverage)의 개선, 적절하게 설계된 평가 표본 추출(Evaluation Sampling)은 벤치마크 구성과 실제 배포 조건 사이의 관계에 대한 투명성을 유지하면서 하위 집단 분석을 강화할 수 있다.

슬라이스 기반 평가(Slice-Based Evaluation)는 메타데이터(Metadata), 입력 특성(Input Characteristic), 관측된 실패 패턴(Failure Pattern)의 조합에 따라 평가 하위 집합을 정의함으로써 기존 하위 집단 분석을 확장한다. 데이터 슬라이스(Data Slice)는 특정 운영 시나리오, 비정상적인 특징 조합(Feature Combination), 체계적으로 처리하기 어려운 관측값을 나타낼 수 있다. 이러한 접근법은 기존 인구통계학적 범주만으로는 취약점을 충분히 설명할 수 없는 복잡한 머신러닝 시스템을 조사할 때 특히 유용하다.

자동 슬라이스 발견 기법(Automated Slice Discovery Technique)은 비정상적으로 높은 예측 오류나 기타 바람직하지 않은 성능 특성을 나타내는 관측값의 하위 집합을 식별한다. 이러한 방법은 이전에 인식되지 않았던 취약점을 발견하기 위해 메타데이터, 학습된 표현(Learned Representation), 해석 가능한 특징 조합(Interpretable Feature Combination)을 분석할 수 있다. 자동으로 발견된 슬라이스는 우연한 상관관계(Chance Correlation)를 반영할 수 있으므로 독립적인 검증(Independent Validation)과 분야별 해석(Domain-Specific Interpretation)을 통해 그 신뢰성을 확립해야 한다.

물리적 인공지능(Physical AI)에서의 하위 집단 평가는 환경적, 기계적, 운영적 변동성(Variability)에 대한 고려를 필요로 한다. 이동 로봇(Mobile Robot)은 바닥 재질(Floor Material), 적재 하중 조건(Payload Condition), 이동 속도(Travel Velocity), 장애물 구성(Obstacle Configuration), 센서 가시성 수준(Sensor Visibility Level)에 따라 서로 다른 성능을 나타낼 수 있다. 이러한 하위 집단을 평가하면 명시된 운영 설계 영역(Operational Design Domain, ODD) 전반에서 항법(Navigation), 위치 추정(Localization), 인지(Perception), 제어(Control) 능력이 신뢰할 수 있는 상태로 유지되는지 확립하는 데 도움을 준다.

시스템 수준 하위 집단 평가(System-Level Subgroup Evaluation)는 개별 머신러닝 예측을 넘어 전체 운영 결과(Operational Outcome)로 분석 범위를 확장한다. 로봇 시스템(Robotic System)은 다양한 조건에서 허용 가능한 인지 정확도(Perception Accuracy)를 나타내면서도 서로 다른 임무 완료율(Mission Completion Rate)이나 복구 능력(Recovery Capability)을 나타낼 수 있다. 안전 개입(Safety Intervention), 위치 추정 실패(Localization Failure), 실행 지연시간(Execution Latency), 운영 가용성(Operational Availability)에 대한 하위 집단별 측정값은 배포된 시스템의 신뢰성에 대한 보다 포괄적인 평가를 제공한다.

하위 집단 분석(Subgroup Analysis)은 불충분한 성능과 관련된 조건을 식별함으로써 표적 모델 개선(Targeted Model Improvement)을 지원할 수 있다. 추가적인 학습 데이터, 특화된 데이터 증강(Specialized Augmentation), 표현 학습(Representation Learning), 수정된 최적화 목표(Optimization Objective)는 특정 취약점을 해결할 수 있다. 그러나 하나의 성능 결함을 수정하는 과정에서 새로운 격차가 발생하거나 이전에 만족스러웠던 조건에서 신뢰성이 감소하는지 판단하기 위해서는 모든 관련 하위 집단에 걸쳐 성능 개선을 평가해야 한다.

지속적인 하위 집단 모니터링(Continuous Subgroup Monitoring)은 배포 대상 모집단과 운영 환경이 시간에 따라 변화하기 때문에 필요하다. 사용자 인구통계학적 특성(User Demographics), 센서 구성(Sensor Configuration), 환경 조건, 데이터 수집 과정(Data Collection Process)의 변화는 하위 집단 성능 특성을 변화시킬 수 있다. 하위 집단별 지표, 표본 분포(Sample Distribution), 불확실성 추정값(Uncertainty Estimate)을 모니터링하면 새롭게 발생하는 취약점이 광범위한 운영 실패(Operational Failure)로 발전하기 전에 이를 탐지하는 데 도움을 준다.

포괄적인 하위 집단 평가 프레임워크(Subgroup Evaluation Framework)는 의미 있는 하위 집단 정의, 대표성 있는 평가 데이터(Representative Evaluation Data), 작업별 지표(Task-Specific Metric), 격차 측정(Disparity Measurement), 통계적 불확실성(Statistical Uncertainty), 지속적인 모니터링(Continuous Monitoring)을 통합한다. 이러한 프레임워크의 목적은 종합 측정값에만 의존하는 것이 아니라 이질적인 조건 전반에서 모델 성능에 대한 투명한 근거를 확립하는 것이다. 이러한 접근법은 전체 운영 수명주기(Operational Lifecycle)에 걸쳐 보다 공정하고 강건하며 신뢰할 수 있는 인공지능 시스템의 개발을 지원한다.

## 09.06 Uncertainty and Confidence

![](images/image7.png){width="7.268055555555556in" height="7.268055555555556in"}

불확실성(Uncertainty)과 신뢰도(Confidence)는 예측 정확도(Predictive Accuracy)만으로는 개별 예측의 신뢰성을 충분하게 설명할 수 없기 때문에 인공지능 시스템 평가에서 근본적인 개념을 나타낸다. 모델은 익숙한 조건에서 올바른 예측을 생성하면서도 익숙하지 않은 관측값에 대해서는 불확실성을 나타낼 수 있다. 불확실성과 신뢰도를 평가하면 시스템이 자체 예측 능력의 한계를 인식하고 있는지 판단하는 데 도움을 준다.

신뢰도(Confidence)는 일반적으로 특정 예측에 대해 모델이 표현하는 확신의 정도를 의미한다. 분류 작업(Classification Task)에서 신뢰도는 선택된 클래스와 관련된 예측 확률(Predicted Probability)로 표현되는 경우가 많다. 그러나 높은 신뢰도 점수(Confidence Score)가 반드시 예측의 정확성을 의미하는 것은 아니다. 신뢰할 수 있는 신뢰도 추정값(Confidence Estimate)은 관련 평가 조건에서 예측이 실제로 올바를 가능성과 일치해야 한다.

불확실성(Uncertainty)은 사용 가능한 정보, 학습된 표현(Learned Representation), 모델 매개변수(Model Parameter), 예측 결과(Predicted Outcome)와 관련된 한계를 설명한다. 일반적으로 특정 예측의 확신 정도를 표현하는 신뢰도와 달리, 불확실성은 대안적인 결과가 발생할 가능성이 어느 정도 존재하는지를 특성화한다. 이러한 차이를 이해하는 것은 불완전하거나 완벽하지 않은 정보 조건에서 신뢰할 수 있는 의사결정을 지원하는 평가 프레임워크(Evaluation Framework)를 개발하는 데 필수적이다.

우연적 불확실성(Aleatoric Uncertainty)은 관측 데이터와 기저 과정(Underlying Process)에 내재된 변동성(Variability)이나 무작위성(Randomness)에서 발생한다. 측정 잡음(Measurement Noise), 모호한 관측값(Ambiguous Observation), 불완전한 센서 정보(Incomplete Sensor Information), 예측할 수 없는 환경적 외란(Environmental Disturbance)이 대표적인 원인이다. 이러한 불확실성은 사용 가능한 관측값에 내재된 한계를 반영하기 때문에 측정 품질이나 정보 가용성(Information Availability)의 개선 없이 학습 데이터의 양을 증가시키는 것만으로는 반드시 제거되지 않는다.

인식론적 불확실성(Epistemic Uncertainty)은 기저 시스템(Underlying System)에 대한 불완전한 지식이나 모델 학습 과정에서 획득된 이해의 부족으로부터 발생한다. 학습 데이터셋에 제한된 관측값이 포함되어 있거나 중요한 운영 조건이 충분하게 표현되지 않거나 모델의 가정이 부적절할 때 발생할 수 있다. 제거할 수 없는 우연적 불확실성과 달리 인식론적 불확실성은 추가적인 유용한 데이터, 개선된 모델 표현(Model Representation), 보다 포괄적인 학습 절차를 통해 잠재적으로 감소시킬 수 있다.

우연적 불확실성과 인식론적 불확실성을 구분하는 것은 적절한 시정 조치(Corrective Action)를 선택할 때 특히 중요하다. 높은 우연적 불확실성은 추가적인 센서 정보나 개선된 측정 절차가 필요하다는 것을 나타낼 수 있다. 높은 인식론적 불확실성은 모델에 추가적인 학습이나 보다 광범위한 데이터 포괄 범위(Data Coverage)가 필요하다는 것을 의미할 수 있다. 이러한 불확실성의 원인을 분리하면 평가 결과를 실질적인 공학적 의사결정(Engineering Decision)과 연결하는 데 도움을 준다.

예측 불확실성(Predictive Uncertainty)은 머신러닝 모델이 생성하는 결과와 관련된 종합적인 불확실성을 나타낸다. 이는 관측값에 내재된 변동성과 모델이 학습한 지식의 한계를 모두 반영한다. 확률적 모델링(Probabilistic Modeling)에서 예측 분포(Predictive Distribution)는 대안적인 가능성에 대한 불확실성을 은폐하는 결정론적 예측(Deterministic Prediction)만을 생성하는 대신 발생 가능한 여러 결과를 표현하기 위한 메커니즘을 제공한다.

소프트맥스 확률(Softmax Probability)은 신경망 분류 시스템(Neural Network Classification System)에서 신뢰도 추정값으로 일반적으로 사용된다. 소프트맥스 함수(Softmax Function)는 출력 로짓(Output Logit)을 사용 가능한 클래스 전반에 분포하는 정규화된 확률값(Normalized Probability Value)으로 변환한다. 이러한 확률은 상대적인 클래스 선호도(Class Preference)를 편리하게 표현하지만, 특히 모델이 익숙하지 않거나 품질이 저하된 입력 관측값을 접할 때 그 수치가 자동으로 신뢰할 수 있는 불확실성 추정값(Uncertainty Estimate)을 구성하는 것은 아니다.

과신(Overconfidence)은 모델이 실제 예측 신뢰성(Predictive Reliability)을 초과하는 신뢰도 값을 부여할 때 발생한다. 분류기(Classifier)는 실제 경험적 정확도(Empirical Accuracy)가 상당히 낮으면서도 90% 이상의 신뢰도 점수를 가진 예측을 빈번하게 생성할 수 있다. 높은 신뢰도를 수반하는 잘못된 예측은 후속 시스템(Downstream System)이 검증이나 개입의 필요성을 인식하지 못하게 할 수 있으므로 이러한 동작은 안전 필수 응용 분야(Safety-Critical Application)에서 특히 문제가 된다.

과소 신뢰(Underconfidence)는 표현된 신뢰도가 관측된 예측 정확성보다 체계적으로 낮은 반대 상황을 나타낸다. 과소 신뢰는 과신보다 덜 위험해 보일 수 있지만 불필요한 검증, 과도한 예측 거부(Excessive Rejection), 피할 수 있는 인간 개입(Human Intervention)을 유발함으로써 운영 효율성(Operational Efficiency)을 감소시킬 수 있다. 따라서 신뢰할 수 있는 평가에서는 보수적인 예측(Conservative Prediction)이 항상 바람직하다고 가정하는 대신 두 가지 형태의 신뢰도 불일치(Confidence Misalignment)를 모두 검토해야 한다.

보정(Calibration)은 예측 확률과 경험적으로 관측된 결과 발생 빈도(Empirically Observed Outcome Frequency) 사이의 일치 정도를 설명한다. 적절하게 보정된 분류 모델(Well-Calibrated Classification Model)이 일련의 예측에 80%의 신뢰도를 부여한다면 해당 예측 집합 내에서 약 80%의 올바른 예측을 생성해야 한다. 보정 평가(Calibration Evaluation)는 수치적인 신뢰도 추정값이 단순히 예측 클래스의 상대적인 순서를 반영하는 것이 아니라 의미 있는 확률적 해석(Probabilistic Interpretation)을 가지는지 판단한다.

신뢰도 다이어그램(Reliability Diagram)은 예측 신뢰도(Predicted Confidence)와 관측 정확도(Observed Accuracy) 사이의 관계를 시각적으로 표현한다. 평가 표본은 일반적으로 여러 신뢰도 구간(Confidence Bin)으로 분할되며 각 구간 내에서 경험적 정확도를 계산한다. 이러한 측정값을 해당 평균 신뢰도 값과 비교하면 체계적인 과신이나 과소 신뢰를 발견하고 예측 신뢰성이 불충분해지는 신뢰도 범위(Confidence Range)를 식별하는 데 도움을 준다.

기대 보정 오차(Expected Calibration Error, ECE)는 사전에 정의된 신뢰도 구간 전반에서 예측 신뢰도와 경험적 정확도 사이의 불일치를 종합적으로 나타낸다. 각 구간은 전체 평가 표본에서 차지하는 비율에 따라 최종 측정값에 기여한다. 이러한 지표는 보정 품질(Calibration Quality)에 대한 편리한 종합 표현을 제공하지만 그 값은 선택된 구간 분할 전략(Binning Strategy), 표본 분포(Sample Distribution), 사용 가능한 평가 관측값의 수에 의존한다.

최대 보정 오차(Maximum Calibration Error, MCE)는 평가된 신뢰도 구간 가운데 평균 신뢰도와 경험적 정확도 사이에서 관측된 가장 큰 불일치를 측정한다. 평균적인 동작을 강조하는 기대 보정 오차와 달리 최대 보정 오차는 잠재적으로 심각한 국소적 보정 불일치(Local Miscalibration)를 강조한다. 그러나 상대적으로 적은 관측값을 포함하는 구간은 불안정한 추정값을 생성할 수 있으므로 해석 과정에서 적절한 표본 수와 통계적 불확실성 분석(Statistical Uncertainty Analysis)이 필요하다.

브라이어 점수(Brier Score)는 예측 확률과 관측된 결과 사이의 제곱 차이(Squared Difference)를 측정함으로써 확률적 예측(Probabilistic Prediction)을 평가한다. 일관된 평가 정의하에서 낮은 값은 보다 우수한 확률적 성능(Probabilistic Performance)을 나타낸다. 브라이어 점수는 보정 성능과 서로 다른 결과를 구분하는 능력을 모두 반영하기 때문에 주로 신뢰도 일치성(Confidence Alignment)에 초점을 맞추는 보정 오차 측정값에 대해 상호 보완적인 평가 관점을 제공한다.

음의 로그 가능도(Negative Log-Likelihood, NLL)는 모델이 관측된 목표 결과(Observed Target Outcome)에 부여한 확률을 평가한다. 높은 신뢰도를 수반하는 잘못된 예측은 실제 결과에 매우 낮은 확률이 부여될 때 특히 큰 페널티(Penalty)를 받는다. 이러한 특성은 음의 로그 가능도를 확률적 신뢰성(Probabilistic Reliability)을 평가하는 데 유용하게 만들지만, 수치적 안정성(Numerical Stability)과 극단적인 확률값의 적절한 처리 역시 중요한 고려사항이다.

예측 엔트로피(Predictive Entropy)는 발생 가능한 결과에 대한 확률분포(Probability Distribution)가 나타내는 불확실성의 정도를 측정한다. 하나의 결과에 집중된 분포는 상대적으로 낮은 엔트로피(Entropy)를 나타내는 반면, 여러 결과에 유사한 확률을 부여하는 분포는 높은 엔트로피를 나타낸다. 예측 엔트로피는 유용한 불확실성 지표(Uncertainty Indicator)를 제공하지만 모델이 체계적으로 과신하거나 익숙하지 않은 관측값을 접하는 경우 낮은 엔트로피가 예측의 정확성을 보장하지는 않는다.

베이지안 머신러닝(Bayesian Machine Learning)은 모델 매개변수와 예측의 불확실성을 표현하기 위한 확률적 프레임워크(Probabilistic Framework)를 제공한다. 베이지안 접근법(Bayesian Approach)은 단일 추정 매개변수 구성에만 의존하는 대신 가능한 매개변수 값에 대한 분포를 특성화한다. 이후 이러한 분포에 대한 적분(Integration)을 통해 예측 불확실성을 추정할 수 있으며, 이는 학습 과정에서 획득된 지식의 한계를 표현하기 위한 이론적 기반의 메커니즘을 제공한다.

몬테카를로 드롭아웃(Monte Carlo Dropout, MC Dropout)은 추론 과정에서도 확률적 드롭아웃 연산(Stochastic Dropout Operation)을 유지함으로써 베이지안 불확실성 추정(Bayesian Uncertainty Estimation)의 일부 특성을 근사한다. 여러 번의 순전파(Forward Pass)를 통해 예측값의 집합을 생성하고 이로부터 예측 평균(Predictive Mean)과 변동성을 추정할 수 있다. 이러한 접근법은 완전한 베이지안 신경망(Bayesian Neural Network)을 요구하지 않으면서 유용한 불확실성 정보를 제공할 수 있지만 그 신뢰성은 모델 아키텍처, 학습 절차 및 추론 구성(Inference Configuration)에 의존한다.

심층 앙상블(Deep Ensemble)은 독립적으로 학습된 여러 신경망의 예측을 결합함으로써 예측 불확실성을 추정한다. 앙상블 구성원(Ensemble Member) 사이의 차이는 모델 지식과 관련된 불확실성의 근거를 제공할 수 있으며, 결합된 예측 분포는 전반적인 신뢰성을 향상시킬 수 있다. 앙상블 방법(Ensemble Method)은 경험적으로 우수한 불확실성 추정 성능을 나타내는 경우가 많지만 추가적인 학습, 메모리 및 추론 요구사항(Inference Requirement)은 실제 배포를 제한할 수 있다.

온도 스케일링(Temperature Scaling)은 학습된 스칼라 온도 매개변수(Scalar Temperature Parameter)를 사용하여 분류 로짓(Classification Logit)을 조정하는 후처리 보정 기법(Post-Processing Calibration Technique)이다. 이러한 매개변수는 일반적으로 예측 확률과 관측 결과 사이의 일치성을 향상시키기 위해 독립적인 검증 데이터셋(Independent Validation Dataset)을 활용하여 추정된다. 온도 스케일링은 신뢰도 값을 변경하면서 클래스 로짓의 순서를 보존하지만 배포 데이터 분포가 보정 데이터(Calibration Data)의 분포와 다를 경우 그 효과가 저하될 수 있다.

회귀 작업(Regression Task)에서의 불확실성 추정(Uncertainty Estimation)은 이산적인 클래스 확률(Discrete Class Probability)이 아닌 연속적인 예측 분포(Continuous Predictive Distribution)에 대한 고려를 필요로 한다. 모델은 발생 가능한 목표값을 설명하기 위해 예측 평균, 분산(Variance), 분위수(Quantile), 예측 구간(Prediction Interval)을 생성할 수 있다. 평가에서는 이러한 불확실성 표현이 관측된 예측 오차를 정확하게 반영하는지, 모호하거나 익숙하지 않은 입력 조건에서 불확실성이 적절하게 증가하는지 검토해야 한다.

예측 구간 포함률(Prediction Interval Coverage)은 예측 구간 내에 포함되는 관측 목표값(Observed Target Value)의 비율을 측정한다. 명목상 95% 예측 구간(Nominal 95% Prediction Interval)은 그 타당성을 뒷받침하는 조건에서 이상적으로 관측 결과의 약 95%를 포함해야 한다. 지나치게 넓은 구간은 제한적인 실용적 정보만을 제공하면서도 높은 포함률(Coverage)을 달성할 수 있으므로 포함률은 구간 폭(Interval Width)과 함께 평가되어야 한다.

적합 예측(Conformal Prediction)은 일반적으로 교환 가능성(Exchangeability)을 포함하는 적절한 가정하에서 명시된 주변적 포함률 보장(Marginal Coverage Guarantee)을 갖는 예측 집합(Prediction Set)이나 예측 구간을 구성하기 위한 통계적 프레임워크를 제공한다. 분류 작업에서 적합 예측 방법은 단일 예측 대신 발생 가능한 여러 클래스를 반환할 수 있다. 평가에서는 경험적 포함률(Empirical Coverage), 예측 집합 크기(Prediction Set Size), 하위 집단 포함률(Subgroup Coverage), 분포 변화(Distribution Shift)가 포함률 보장의 타당성에 미치는 영향을 고려해야 한다.

분포 외 불확실성 평가(Out-of-Distribution Uncertainty Evaluation)는 모델이 학습 데이터 분포와 상당히 다른 관측값을 접했을 때 증가된 불확실성을 표현하는지 검토한다. 신뢰할 수 있는 시스템은 정당한 근거 없이 높은 신뢰도를 가진 예측을 생성하는 대신 익숙하지 않은 입력을 인식할 수 있어야 한다. 평가에서는 수신자 조작 특성 곡선 아래 면적(Area Under the Receiver Operating Characteristic Curve, AUROC)과 같은 판별 지표(Discrimination Metric)를 사용하여 분포 내(In-Distribution) 데이터셋과 분포 외(Out-of-Distribution, OOD) 데이터셋 사이의 불확실성 점수(Uncertainty Score)를 비교할 수 있다.

선택적 예측(Selective Prediction)은 신뢰도가 불충분할 때 모델이 확정적인 예측을 생성하지 않고 판단을 유보(Abstention)할 수 있도록 함으로써 불확실성을 의사결정에 통합한다. 거부된 관측값은 대체 모델(Alternative Model), 추가적인 센싱 절차(Additional Sensing Procedure), 인간 검토자(Human Reviewer)에게 전달될 수 있다. 이러한 접근법은 기존 운영 조건에서 일부 관측값을 허용 가능한 신뢰도로 처리할 수 없다는 사실을 명시적으로 인정하면서 시스템이 신뢰할 수 있는 예측을 우선시할 수 있도록 한다.

위험도-포괄률 곡선(Risk-Coverage Curve)은 예측 오류와 선택적 예측 시스템이 수용한 관측값의 비율 사이의 관계를 특성화한다. 수용 기준(Acceptance Criterion)이 더욱 엄격해짐에 따라 포괄률(Coverage)은 일반적으로 감소하며 예측 위험도(Prediction Risk) 역시 감소할 수 있다. 이러한 관계를 평가하면 불확실성 추정값이 신뢰할 수 없는 예측을 효과적으로 식별하는지, 판단 유보 정책(Abstention Policy)이 신뢰성과 운영 가용성(Operational Availability) 사이에서 허용 가능한 균형을 달성하는지 판단하는 데 도움을 준다.

물리적 인공지능(Physical AI)에서의 불확실성 및 신뢰도 평가는 예측 불확실성과 물리적 결과(Physical Consequence) 사이의 관계에 대한 고려를 필요로 한다. 이동 로봇(Mobile Robot)과 자율 시스템(Autonomous System)은 인지(Perception), 위치 추정(Localization), 장애물 탐지(Obstacle Detection), 동작 계획(Motion Planning)과 관련된 불확실성을 인식해야 한다. 부정확한 환경 표현(Environmental Representation)에 대한 과도한 신뢰는 부적절한 행동으로 이어질 수 있으므로 신뢰할 수 있는 물리적 운영을 위해서는 불확실성 인식 의사결정 메커니즘(Uncertainty-Aware Decision Mechanism)이 필수적이다.

멀티모달 시스템(Multimodal System)은 서로 다른 센싱 모달리티(Sensing Modality)로부터 획득된 정보가 서로 다른 수준의 신뢰성을 나타낼 수 있기 때문에 추가적인 불확실성 고려사항을 발생시킨다. 열악한 조명 조건에서는 카메라 관측값의 불확실성이 증가할 수 있는 반면, 라이다(LiDAR)나 관성 측정값(Inertial Measurement)은 여전히 유용한 정보를 제공할 수 있다. 모달리티별 불확실성(Modality-Specific Uncertainty)과 교차 모달 일관성(Cross-Modal Consistency)을 평가하면 센서 융합 메커니즘(Sensor Fusion Mechanism)이 품질이 저하되거나 상충되거나 불완전한 정보를 적절하게 고려하는지 판단하는 데 도움을 준다.

지속적인 불확실성 모니터링(Continuous Uncertainty Monitoring)은 운영 환경이 변화함에 따라 모델 신뢰도와 보정 특성이 변화할 수 있기 때문에 필요하다. 분포 변화, 센서 성능 저하(Sensor Degradation), 소프트웨어 업데이트(Software Update), 사용자 행동(User Behavior)의 변화는 신뢰도와 예측 정확성 사이의 관계를 변화시킬 수 있다. 불확실성 분포(Uncertainty Distribution), 보정 지표(Calibration Metric), 예측 거부율(Rejection Rate), 운영 결과(Operational Outcome)를 모니터링하면 전체 배포 수명주기(Deployment Lifecycle)에 걸쳐 새롭게 발생하는 신뢰성 문제를 식별하는 데 도움을 준다.

포괄적인 불확실성 및 신뢰도 평가 프레임워크(Uncertainty and Confidence Evaluation Framework)는 확률적 성능 지표(Probabilistic Performance Metric), 보정 분석(Calibration Analysis), 불확실성 분해(Uncertainty Decomposition), 예측 구간, 분포 변화 평가(Distribution Shift Assessment), 불확실성 인식 의사결정 정책(Uncertainty-Aware Decision Policy)을 통합한다. 이러한 프레임워크의 목적은 모든 불확실성의 원인을 제거하는 것이 아니라 불확실성이 정확하게 표현되고 적절하게 관리되도록 보장하는 것이다. 이러한 능력은 강건하고 투명하며 신뢰할 수 있는 인공지능 시스템을 개발하기 위한 기반을 제공한다.

## 09.07 Model Risk Assessment

![](images/image8.png){width="7.268055555555556in" height="7.268055555555556in"}

모델 위험 평가(Model Risk Assessment)는 인공지능 모델의 개발, 배포 및 운영과 관련된 잠재적인 부정적 결과를 식별하고 분석하며 평가하기 위한 체계적인 과정이다. 주로 예측 능력을 측정하는 기존 성능 평가(Performance Evaluation)와 달리, 모델 위험 평가는 모델의 한계, 잘못된 가정, 신뢰할 수 없는 예측 및 부적절한 사용이 개인, 조직 및 운영 시스템에 어떠한 영향을 미칠 수 있는지 검토한다.

모델 위험(Model Risk)은 모델이 부정확하거나 오해를 유발하거나 부적절한 출력을 생성할 가능성 또는 유효한 출력이 잘못 사용될 가능성에서 발생한다. 이러한 위험은 불충분한 학습 데이터(Training Data), 부적절한 모델링 가정(Modeling Assumption), 구현 결함(Implementation Defect), 분포 변화(Distribution Shift), 불충분한 운영 통제(Operational Control)에서 비롯될 수 있다. 이러한 위험의 원인을 이해하는 것은 기존의 예측 정확도 측정을 넘어서는 평가 절차를 확립하는 데 필수적이다.

모델 성능(Model Performance)과 모델 위험(Model Risk)을 구분하는 것은 높은 정확도를 가진 모델도 상당한 운영 위험(Operational Risk)을 초래할 수 있기 때문에 특히 중요하다. 99%의 정확도를 달성하는 모델이 심각한 결과를 초래하는 드문 오류를 생성할 수 있는 반면, 영향이 제한적인 환경에서 운영되는 상대적으로 정확도가 낮은 모델은 비교적 제한적인 위험을 나타낼 수 있다. 따라서 위험 평가는 실패 확률(Failure Probability)과 해당 실패에 수반되는 결과를 모두 고려해야 한다.

모델 위험 평가는 평가 대상 시스템의 의도된 응용 분야(Intended Application), 운영 환경(Operational Environment), 의사결정 책임(Decision-Making Responsibility)을 명확하게 정의하는 것에서 시작된다. 평가자는 어떤 의사결정이 모델 출력에 의존하는지, 이러한 출력이 후속 행동에 어떠한 영향을 미치는지, 어떤 개인이나 조직적 프로세스가 영향을 받을 수 있는지 이해해야 한다. 이러한 맥락적 이해(Contextual Understanding)는 관련 실패 시나리오(Failure Scenario)를 식별하고 적절한 평가 요구사항을 결정하기 위한 기반을 확립한다.

위험 식별(Risk Identification)은 전체 모델 수명주기(Model Lifecycle)에 걸쳐 잠재적인 실패 원인을 체계적으로 검토하는 과정이다. 데이터 수집(Data Collection), 전처리(Preprocessing), 특징 공학(Feature Engineering), 모델 학습(Model Training), 검증(Validation), 배포(Deployment), 유지보수(Maintenance)는 각각 서로 다른 취약점을 발생시킬 수 있다. 포괄적인 평가는 모델 내부의 기술적 결함뿐만 아니라 신뢰할 수 없는 예측의 결과를 증폭시킬 수 있는 광범위한 시스템 수준 조건(System-Level Condition)도 고려해야 한다.

데이터 관련 위험(Data-Related Risk)은 학습 또는 평가 데이터셋이 배포 과정에서 발생하는 조건을 충분하게 대표하지 못할 때 발생한다. 누락된 관측값(Missing Observation), 부정확한 주석(Inaccurate Annotation), 표본 추출 편향(Sampling Bias), 불충분한 하위 집단 대표성(Subgroup Representation), 오래된 정보는 모델 신뢰성(Model Reliability)을 감소시킬 수 있다. 위험 평가에서는 데이터셋의 한계가 체계적인 취약점을 발생시키는지, 이러한 취약점이 문서화된 성능 측정값에 적절하게 반영되는지 조사해야 한다.

모델 명세 위험(Model Specification Risk)은 입력 변수(Input Variable), 목표 결과(Target Outcome), 기저 과정(Underlying Process) 사이의 관계에 대한 부적절한 가정에서 발생한다. 모델은 실제 운영 조건에서 더 이상 유효하지 않은 가정에 의존하면서도 만족스러운 벤치마크 성능(Benchmark Performance)을 달성할 수 있다. 모델 명세 위험을 평가하려면 의도된 응용 분야에 대한 모델 아키텍처(Model Architecture), 학습 목표(Learning Objective), 특징 표현(Feature Representation), 통계적 가정(Statistical Assumption)의 적합성을 검토해야 한다.

구현 위험(Implementation Risk)은 의도된 모델 설계와 실제 소프트웨어 또는 하드웨어 구현 사이의 불일치와 관련된다. 전처리 파이프라인(Preprocessing Pipeline), 수치 계산(Numerical Computation), 모델 직렬화(Model Serialization), 의존성 관리(Dependency Management), 추론 구성(Inference Configuration)에서 발생하는 오류는 예상하지 못한 동작을 유발할 수 있다. 독립적인 구현 검증(Independent Implementation Verification)과 통제된 통합 시험(Controlled Integration Testing)은 배포된 모델이 개발 및 검증 과정에서 확립된 동작을 정확하게 재현하는지 판단하는 데 도움을 준다.

분포 변화(Distribution Shift)는 배포 데이터(Deployment Data)가 학습 과정에서 사용된 관측값과 상당히 다를 수 있기 때문에 모델 위험의 주요 원인을 나타낸다. 환경 조건, 모집단 특성(Population Characteristic), 센서 구성(Sensor Configuration), 운영 절차(Operational Procedure)의 변화는 이전에 확립된 성능 기대치를 무효화할 수 있다. 위험 평가는 발생 가능한 분포 변화에 대한 모델 예측의 민감도(Sensitivity)를 조사하고 적절한 탐지 메커니즘(Detection Mechanism)이 마련되어 있는지 판단해야 한다.

강건성 관련 위험(Robustness-Related Risk)은 상대적으로 작은 입력 외란(Input Disturbance)이 모델 동작에 상당한 변화를 발생시킬 때 나타난다. 측정 잡음(Measurement Noise), 일반적인 데이터 손상(Common Corruption), 누락된 정보(Missing Information), 적대적 섭동(Adversarial Perturbation)은 학습된 표현(Learned Representation)의 취약점을 드러낼 수 있다. 현실적인 외란 조건 전반에서 강건성을 평가하면 모델이 의도된 운영 경계(Operational Boundary) 내에서 허용 가능한 성능을 유지하는지, 이러한 경계를 벗어난 상황에서도 실패를 관리할 수 있는지 확립하는 데 도움을 준다.

공정성 관련 위험(Fairness-Related Risk)은 모델의 예측이나 의사결정이 개인 또는 모집단 집단에 걸쳐 체계적으로 불평등한 결과를 생성할 가능성과 관련된다. 종합 성능 측정값(Aggregate Performance Measurement)은 오류율(Error Rate), 선택 결과(Selection Outcome), 예측 신뢰성(Predictive Reliability)의 격차를 은폐할 수 있다. 모델 위험 평가에서는 잠재적으로 유해한 모델 동작의 차이를 식별하기 위해 관련 공정성 지표(Fairness Metric), 하위 집단 평가(Subgroup Evaluation), 교차적 분석(Intersectional Analysis), 맥락적 해석(Contextual Interpretation)을 통합해야 한다.

불확실성 관련 위험(Uncertainty-Related Risk)은 모델이 자체 예측 지식의 한계를 정확하게 표현하지 못할 때 발생한다. 과신된 예측(Overconfident Prediction)은 후속 시스템(Downstream System)이나 인간 운영자가 충분한 검증 없이 잘못된 출력을 수용하도록 유도할 수 있다. 보정 분석(Calibration Analysis), 불확실성 추정(Uncertainty Estimation), 선택적 예측 평가(Selective Prediction Evaluation)는 모델이 자체 한계를 적절하게 전달하고 불완전한 정보 조건에서 신뢰할 수 있는 의사결정을 지원하는지 판단하는 데 도움을 준다.

보안 관련 모델 위험(Security-Related Model Risk)은 악의적인 입력 조작(Malicious Input Manipulation), 무단 모델 접근(Unauthorized Model Access), 손상된 학습 데이터(Compromised Training Data), 민감한 정보의 부적절한 공개와 관련된 취약점을 포함한다. 이러한 취약점은 예측 무결성(Predictive Integrity), 기밀성(Confidentiality), 시스템 가용성(System Availability)에 영향을 미칠 수 있다. 위험 평가는 기존의 예측 정확도가 충분한 보안을 확립한다고 가정하지 않고 관련 위협 모델(Threat Model), 보안 통제(Security Control), 접근 제한(Access Restriction), 사고 대응 능력(Incident Response Capability)을 검토해야 한다.

운영 위험(Operational Risk)은 인공지능 모델과 해당 모델이 작동하는 광범위한 시스템 사이의 상호작용에서 발생한다. 통신 실패(Communication Failure), 하드웨어 한계(Hardware Limitation), 소프트웨어 통합 문제(Software Integration Problem), 자원 고갈(Resource Exhaustion), 부적절한 운영자 대응(Operator Response)은 일반적으로 관리 가능한 모델 오류를 증폭시킬 수 있다. 운영 위험을 평가하려면 모델을 고립된 계산 구성요소(Computational Component)로 취급하는 대신 전체 실행 작업 흐름(Execution Workflow)을 검토해야 한다.

모델 오용 위험(Model Misuse Risk)은 인공지능 모델이 의도된 목적, 검증된 운영 조건 또는 확립된 의사결정 권한(Decision-Making Authority)을 벗어나 적용될 때 발생한다. 특정 모집단, 환경 또는 작업을 위해 개발된 모델은 다른 맥락으로 이전될 때 신뢰할 수 없는 결과를 생성할 수 있다. 명확한 사용 제한(Usage Restriction), 문서화된 한계(Documented Limitation), 적절한 접근 통제(Access Control)는 부적절한 적용과 충분한 근거가 없는 운영 의사결정의 발생 가능성을 감소시키는 데 도움을 준다.

위험 발생 가능성(Risk Likelihood)은 명시된 운영 조건에서 바람직하지 않은 사건이 발생할 수 있는 추정 확률 또는 빈도를 설명한다. 과거 실패 관측값(Historical Failure Observation), 통제된 실험(Controlled Experiment), 시뮬레이션 결과(Simulation Result), 운영 모니터링 데이터(Operational Monitoring Data)는 발생 가능성 추정(Likelihood Estimation)을 지원할 수 있다. 그러나 제한된 근거와 변화하는 배포 조건은 특히 드물게 발생하는 실패나 이전에 관측되지 않은 시나리오를 평가할 때 상당한 불확실성을 발생시킬 수 있다.

위험 심각도(Risk Severity)는 특정 실패 사건(Failure Event)과 관련된 부정적 결과의 규모를 설명한다. 이러한 결과에는 재정적 손실(Financial Loss), 운영 중단(Operational Interruption), 신체적 부상(Physical Injury), 개인정보 침해(Privacy Violation), 차별적 결과(Discriminatory Outcome), 평판 손상(Reputational Damage)이 포함될 수 있다. 심각도 평가(Severity Assessment)는 실패가 상호 연결된 구성요소 전반으로 전파되거나 여러 이해관계자에게 영향을 미칠 수 있는지를 포함하여 즉각적인 영향과 잠재적인 후속 결과를 모두 고려해야 한다.

위험 노출도(Risk Exposure)는 개인, 조직적 프로세스 또는 물리적 시스템이 식별된 위험원(Hazard)과 관련된 조건에 노출되는 정도를 나타낸다. 드물게 접하는 운영 조건에서 빈번하게 발생하는 모델 실패는 지속적인 운영 조건에서 동일한 확률로 발생하는 실패와 서로 다른 전체 위험 프로파일(Risk Profile)을 형성할 수 있다. 노출도 분석(Exposure Analysis)은 기술적 실패 측정값을 현실적인 배포 패턴(Deployment Pattern) 및 운영상의 사용 방식과 연결하는 데 도움을 준다.

위험 매트릭스(Risk Matrix)는 추정된 발생 가능성과 심각도에 따라 식별된 위험을 분류하기 위한 구조화된 메커니즘을 제공한다. 이러한 차원에 정성적 또는 정량적 수준을 부여함으로써 평가자는 추가적인 조사나 완화 조치(Mitigation)가 필요한 시나리오의 우선순위를 결정할 수 있다. 그러나 위험 매트릭스의 분류는 범주 정의(Category Definition), 추정 품질(Estimation Quality), 맥락적 가정(Contextual Assumption)에 의존하기 때문에 이를 위험에 대한 정밀한 수학적 표현으로 해석해서는 안 된다.

고장 형태 및 영향 분석(Failure Mode and Effects Analysis, FMEA)은 잠재적인 고장 형태(Failure Mode), 근본적인 원인 및 그 결과를 식별하기 위한 체계적인 접근법을 제공한다. 이러한 방법을 인공지능 시스템에 적용하면 잘못된 분류(Incorrect Classification), 탐지 누락(Missed Detection), 불안정한 예측(Unstable Prediction), 유효하지 않은 신뢰도 추정값(Invalid Confidence Estimate), 추론 실패(Inference Failure)를 검토할 수 있다. 이는 취약점의 구조화된 문서화를 지원하고 어떤 고장 형태에 예방 조치(Preventive Measure)나 시정 조치(Corrective Measure)가 필요한지 판단하는 데 도움을 준다.

결함 트리 분석(Fault Tree Analysis, FTA)은 구성요소의 고장(Component Failure)과 운영 조건의 조합이 바람직하지 않은 시스템 수준 사건(System-Level Event)에 어떻게 기여할 수 있는지 검토한다. 이러한 접근법은 각각의 모델 오류를 독립적으로 고려하는 대신 여러 기여 요인(Contributing Factor) 사이의 인과관계(Causal Relationship)를 조사한다. 특히 인지(Perception), 통신(Communication), 계획(Planning), 제어(Control)의 실패가 상호작용하여 중대한 운영 결과를 발생시킬 수 있는 복잡한 인공지능 시스템에서 유용하다.

시나리오 기반 위험 평가(Scenario-Based Risk Assessment)는 잠재적인 위험원과 관련하여 명시적으로 정의된 운영 상황에서 모델의 동작을 평가한다. 시나리오는 정상 운영(Normal Operation), 성능이 저하된 센싱 조건(Degraded Sensing Condition), 비정상적인 환경 구성(Environmental Configuration), 여러 외란의 조합을 나타낼 수 있다. 이러한 상황을 평가하면 시스템이 새롭게 발생하는 실패를 인식하고 허용 가능한 성능을 유지하며 필요한 경우 적절한 보호 메커니즘(Protective Mechanism)을 활성화하는지 확립하는 데 도움을 준다.

스트레스 시험(Stress Testing)은 예상되는 운영 한계(Operational Limit)에 접근하거나 이를 초과하는 가혹한 조건에서 모델의 동작을 조사한다. 이러한 시험에는 심각한 입력 품질 저하(Input Degradation), 상당한 분포 변화, 증가된 계산 작업 부하(Computational Workload), 동시다발적인 구성요소 고장(Simultaneous Component Failure)이 포함될 수 있다. 그 목적은 실제 배포 과정에서 유사한 조건이 발생하기 전에 임계 성능 경계(Critical Performance Boundary), 예상하지 못한 실패 전이(Failure Transition), 복구 메커니즘(Recovery Mechanism)의 취약점을 식별하는 것이다.

물리적 인공지능(Physical AI)에서의 위험 평가는 모델 예측과 물리적 행동(Physical Action) 사이의 관계에 특별한 주의를 기울여야 한다. 부정확한 인지, 위치 추정(Localization), 장애물 탐지(Obstacle Detection), 동작 계획(Motion Planning)은 자율주행 차량(Autonomous Vehicle)과 로봇 시스템(Robotic System)의 동작에 영향을 미칠 수 있다. 따라서 평가에서는 예측 오류가 제어 메커니즘(Control Mechanism)을 통해 어떻게 전파되는지, 독립적인 안전 기능(Independent Safety Function)이 허용할 수 없는 물리적 결과를 방지하는지 고려해야 한다.

운영 설계 영역(Operational Design Domain, ODD)은 인공지능 시스템이 작동하도록 의도된 환경적, 기술적, 운영적 조건을 정의한다. 모델 위험 평가는 사용 가능한 평가 근거(Evaluation Evidence)가 이러한 조건을 충분하게 포괄하는지, 시스템이 검증된 영역(Validated Domain)을 벗어난 상황을 인식할 수 있는지 판단해야 한다. 명확하게 확립된 운영 경계는 모델의 능력과 배포 준비도(Deployment Readiness)에 대한 근거 없는 가정을 방지하는 데 도움을 준다.

위험 완화(Risk Mitigation)는 식별된 실패의 발생 가능성이나 결과를 감소시키는 조치를 구현하는 과정이다. 추가적인 학습 데이터, 개선된 모델 아키텍처, 불확실성 인식 의사결정 정책(Uncertainty-Aware Decision Policy), 독립적인 검증(Independent Verification), 중복 센싱(Redundant Sensing), 고장 안전 메커니즘(Fail-Safe Mechanism)이 대표적인 접근법이다. 추가적인 보호 메커니즘을 도입하는 것이 전체 시스템 위험의 감소를 자동으로 보장하지는 않으므로 완화 효과(Mitigation Effectiveness)는 경험적으로 평가되어야 한다.

잔여 위험(Residual Risk)은 적절한 위험 완화 조치가 구현된 이후에도 남아 있는 위험 수준을 나타낸다. 인공지능 시스템은 일반적으로 발생 가능한 모든 실패 시나리오를 제거할 수 없으므로 잔여 위험 평가는 배포 의사결정(Deployment Decision)의 필수적인 구성요소가 된다. 조직은 남아 있는 취약점을 문서화하고 확립된 기준에 따라 그 수용 가능성(Acceptability)을 평가하며 해결되지 않은 위험을 모니터링하고 관리하기 위한 명확한 책임을 부여해야 한다.

위험 수용 기준(Risk Acceptance Criteria)은 식별된 잔여 위험이 특정 응용 분야에서 허용 가능한 것으로 간주될 수 있는 조건을 정의한다. 이러한 기준은 운영 요구사항(Operational Requirement), 적용 가능한 규제(Applicable Regulation), 조직 정책(Organizational Policy), 실패로 인해 발생할 수 있는 잠재적인 결과를 반영해야 한다. 개별 실패 시나리오가 여전히 허용할 수 없는 수준에 있을 때 높은 종합 예측 성능이 확립된 안전 또는 신뢰성 요구사항보다 우선되어서는 안 된다.

독립적인 모델 검증(Independent Model Validation)은 위험 평가를 모델 개발 과정으로부터 분리함으로써 추가적인 보증 계층(Assurance Layer)을 제공한다. 독립적인 검토자는 모델링 가정, 데이터셋 품질(Dataset Quality), 평가 방법론(Evaluation Methodology), 구현 정확성(Implementation Correctness), 문서화된 한계를 검토할 수 있다. 이러한 분리는 확증 편향(Confirmation Bias)을 감소시키고 모델 승인(Model Approval), 배포 의사결정, 후속 운영 거버넌스(Operational Governance)를 지원하는 근거의 신뢰도를 향상시키는 데 도움을 준다.

모델 위험 문서화(Model Risk Documentation)는 식별된 위험원, 평가 결과, 가정, 완화 조치, 잔여 위험에 관한 의사결정의 추적 가능한 기록(Traceable Record)을 확립한다. 모델 카드(Model Card), 위험 등록부(Risk Register), 검증 보고서(Validation Report), 운영 명세서(Operational Specification)는 상호 보완적인 문서화 메커니즘을 제공할 수 있다. 이러한 기록을 유지하면 책무성(Accountability), 재현성(Reproducibility), 독립적인 검토(Independent Review), 기술팀과 조직의 의사결정자 및 관련 이해관계자 사이의 충분한 정보에 기반한 의사소통을 지원할 수 있다.

지속적인 모델 위험 모니터링(Continuous Model Risk Monitoring)은 전체 운영 수명주기(Operational Lifecycle)에 걸쳐 위험 특성이 변화할 수 있기 때문에 필요하다. 분포 변화, 소프트웨어 업데이트(Software Update), 센서 성능 저하(Sensor Degradation), 변화하는 사용자 행동(User Behavior), 진화하는 보안 위협(Security Threat)은 새로운 취약점을 발생시킬 수 있다. 성능 지표(Performance Indicator), 불확실성 분포(Uncertainty Distribution), 하위 집단 격차(Subgroup Disparity), 실패 사건, 운영 사고(Operational Incident)를 모니터링하면 새롭게 발생하는 위험이 중대한 시스템 실패(System Failure)로 발전하기 전에 이를 식별하는 데 도움을 준다.

포괄적인 모델 위험 평가 프레임워크(Model Risk Assessment Framework)는 위험 식별, 발생 가능성 및 심각도 추정(Likelihood and Severity Estimation), 강건성 평가(Robustness Evaluation), 공정성 분석(Fairness Analysis), 불확실성 평가(Uncertainty Assessment), 시나리오 시험(Scenario Testing), 완화 조치 검증(Mitigation Verification), 지속적인 모니터링(Continuous Monitoring)을 통합한다. 이러한 프레임워크의 목적은 모델에 위험이 전혀 존재하지 않는다는 것을 확립하는 것이 아니라 식별된 위험이 충분히 이해되고 적절하게 통제되며 전체 인공지능 수명주기(AI Lifecycle)에 걸쳐 관리되고 있다는 투명한 근거를 제공하는 것이다.
