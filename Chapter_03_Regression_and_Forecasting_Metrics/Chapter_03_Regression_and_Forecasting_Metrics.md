**Volume 15. Evaluation and Benchmarking**


# 03. Regression and Forecasting Metrics

## 03.00 Regression Evaluation Basics

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

Regression evaluation is the systematic process of measuring how accurately a machine learning model predicts numerical target values. Unlike classification, where predictions are evaluated against discrete categories, regression requires an assessment of the magnitude, direction, and distribution of prediction errors. Its primary objective is to determine whether a model produces sufficiently accurate, reliable, and meaningful estimates under previously unseen conditions.

Regression problems arise in numerous artificial intelligence applications, including demand forecasting, energy consumption estimation, financial modeling, industrial process optimization, environmental monitoring, and robotic state estimation. Although these applications differ in their operational characteristics, they share the fundamental requirement of comparing predicted numerical outputs with observed reference values through appropriate evaluation metrics.

The foundation of regression evaluation is the prediction error, which represents the difference between an observed target value and its corresponding predicted value. When the error is defined as the actual value minus the predicted value, positive errors indicate underestimation, while negative errors indicate overestimation. The magnitude of an error describes the degree of deviation, whereas its sign provides information about the direction of prediction bias.

Individual prediction errors provide useful information about specific observations but cannot adequately characterize the overall performance of a regression model. Evaluation metrics aggregate errors across multiple observations to produce interpretable numerical summaries. Different aggregation methods emphasize different characteristics of prediction performance, including typical error magnitude, extreme deviations, systematic bias, and relative predictive accuracy.

Mean Absolute Error, commonly abbreviated as MAE, measures the average absolute difference between observed and predicted values. By treating positive and negative deviations equally, MAE provides a straightforward representation of typical prediction error. Its principal advantage is interpretability because the resulting metric retains the original measurement units of the target variable, making it particularly useful for communicating performance to domain experts.

Mean Squared Error, or MSE, calculates the average squared difference between observed and predicted values. Squaring individual errors increases the influence of large deviations, making MSE particularly sensitive to substantial prediction failures. This characteristic is valuable when large errors produce disproportionately serious consequences. However, the squared measurement units can make MSE less intuitive for direct operational interpretation.

Root Mean Squared Error, abbreviated as RMSE, addresses the interpretability limitation of MSE by calculating its square root. RMSE expresses prediction error in the original units of the target variable while preserving increased sensitivity to large deviations. Comparing MAE and RMSE can reveal important characteristics of the error distribution, particularly whether relatively infrequent but substantial prediction failures dominate overall model performance.

The coefficient of determination, commonly represented as R², evaluates prediction performance relative to a reference that predicts the mean of the observed target values. An R² value of one indicates perfect prediction, while zero indicates performance equivalent to this reference. Negative values indicate inferior performance. Although R² provides a scale-independent measure of relative fit, it does not directly describe the magnitude of operational prediction errors.

Adjusted R² extends the conventional coefficient of determination by accounting for the number of explanatory variables relative to the number of observations. In conventional multiple regression analysis, adding explanatory variables cannot decrease training-set R², even when those variables provide limited practical value. Adjusted R² introduces a complexity penalty, supporting more meaningful comparisons between regression models fitted to the same response data.

Absolute error metrics are often insufficient when regression tasks involve target variables with substantially different numerical scales. A prediction error of ten units may be insignificant for a target measured in thousands but unacceptable for a target measured in tens. Percentage-based evaluation metrics address this limitation by expressing prediction deviations relative to observed values, facilitating comparisons across products, systems, and operational environments.

Mean Absolute Percentage Error, or MAPE, measures the average absolute prediction error relative to the magnitude of observed target values. Its percentage-based representation is widely used in forecasting and business analytics because it provides an intuitive interpretation of relative accuracy. However, MAPE becomes undefined when observed values are zero and can become excessively sensitive when actual values approach zero.

Symmetric Mean Absolute Percentage Error, abbreviated as SMAPE, incorporates both observed and predicted magnitudes into its normalization process. This formulation can reduce certain limitations associated with conventional MAPE, although near-zero values remain challenging. Weighted Absolute Percentage Error, or WAPE, instead compares aggregated absolute errors with aggregated absolute observed values, providing another perspective on overall forecasting accuracy.

Regression evaluation must distinguish between random prediction errors and systematic prediction bias. A model may produce relatively small average absolute errors while consistently overestimating or underestimating particular outcomes. Mean Error and other signed error statistics help identify directional tendencies. Detecting systematic bias is especially important in applications where repeated deviations accumulate into significant operational or financial consequences.

Residual analysis provides a deeper understanding of regression model behavior beyond aggregated evaluation metrics. Residuals can be examined in relation to predicted values, input features, operating conditions, and temporal patterns. Systematic relationships within residuals may indicate missing explanatory variables, inappropriate model assumptions, nonlinear dependencies, changing error variance, or incomplete representation of the underlying data-generating process.

Heteroscedasticity describes a condition in which prediction error variance changes across different regions of the input or target distribution. For example, an industrial demand forecasting model may produce stable predictions during normal operating periods but substantially larger errors during peak demand. Evaluating performance across different target ranges and operating conditions helps identify such limitations that global error averages may conceal.

Reliable regression evaluation requires a clear separation between training, validation, and test datasets. Training data are used to estimate model parameters, validation data support model selection and hyperparameter optimization, and test data provide an independent assessment of predictive generalization. Evaluating a model exclusively on training observations can produce misleading conclusions because the model may have learned dataset-specific patterns or noise.

Cross-validation improves the reliability of regression evaluation by assessing model performance across multiple training and validation partitions. Each partition provides an additional observation of predictive performance, allowing practitioners to estimate both average accuracy and performance variability. However, the partitioning strategy must respect dependencies within the dataset, including temporal relationships, repeated measurements, and observations originating from shared physical systems.

Forecasting represents a specialized form of regression in which numerical predictions concern future observations. Unlike conventional regression involving independently sampled data, forecasting must account for temporal ordering, seasonality, trends, autocorrelation, and changing environmental conditions. Consequently, forecasting evaluation requires protocols that preserve the chronological relationship between historical information and future prediction targets.

Time series backtesting evaluates forecasting models by repeatedly generating predictions from historical observation windows and comparing those predictions with subsequently observed outcomes. Expanding-window and rolling-window evaluation strategies simulate different operational learning conditions. These approaches provide more realistic estimates of forecasting performance than randomly shuffled validation procedures, which may inadvertently introduce information from future observations.

Forecasting accuracy frequently depends on the prediction horizon, which represents the time interval between the forecast origin and the predicted future observation. Short-term predictions may achieve high accuracy because recent observations provide strong predictive information, whereas long-term predictions face greater uncertainty. Evaluating errors separately for each forecasting horizon helps determine whether a model satisfies specific operational planning requirements.

Point prediction metrics evaluate individual numerical estimates but do not directly characterize predictive uncertainty. Many real-world regression applications require information about the range of plausible future outcomes rather than a single expected value. Probabilistic regression and forecasting extend conventional prediction by estimating conditional distributions, quantiles, or prediction intervals that represent uncertainty associated with individual observations.

Quantile Loss, also known as Pinball Loss, evaluates predictions associated with specified conditional quantiles. Unlike symmetric absolute or squared error metrics, Quantile Loss assigns different penalties to overestimation and underestimation according to the selected quantile level. This asymmetric evaluation framework is particularly valuable when prediction errors have unequal consequences, such as inventory shortages, excess capacity, or resource allocation failures.

Prediction intervals provide lower and upper numerical boundaries intended to contain future observations at a specified probability level. Their evaluation requires consideration of both empirical coverage and interval width. A reliable prediction interval should achieve coverage consistent with its nominal confidence level while remaining sufficiently narrow to support meaningful decisions. Excessively wide intervals may achieve high coverage but provide limited practical information.

Baseline models establish essential reference points for interpreting regression and forecasting performance. Common regression baselines include predictions based on the training-set mean or median, while forecasting baselines may use the most recent observation or corresponding historical seasonal values. A sophisticated machine learning model should demonstrate meaningful improvements over appropriate baselines before its additional computational and operational complexity can be justified.

Regression evaluation metrics must ultimately reflect the practical consequences of prediction errors. In some applications, large deviations are disproportionately expensive, making squared error metrics appropriate. In other situations, typical absolute deviations provide a more relevant measure of operational quality. When underestimation and overestimation have different consequences, asymmetric loss functions or domain-specific cost metrics may provide more meaningful evaluation results.

Outliers and extreme observations require careful consideration during regression evaluation. Although unusual values may originate from measurement errors or data corruption, they may also represent genuine and operationally significant events. Automatically removing extreme observations can conceal important model weaknesses. Evaluation should distinguish invalid measurements from legitimate rare events and assess model performance under both typical and exceptional conditions.

Subgroup evaluation examines regression performance across meaningful categories of observations, such as geographic regions, equipment types, customer segments, environmental conditions, or production facilities. A model with excellent aggregate accuracy may perform poorly within particular subgroups. Reporting subgroup-specific metrics helps reveal hidden performance disparities and supports the development of more robust and dependable artificial intelligence systems.

Statistical uncertainty must also be considered when comparing regression models. Small differences in evaluation metrics may result from sampling variability rather than genuine improvements in predictive capability. Confidence intervals, repeated validation experiments, and appropriate statistical comparison procedures help determine whether observed performance differences are sufficiently reliable to support model selection and deployment decisions.

Regression evaluation should continue after a model has been deployed into a production environment. Changes in input distributions, target relationships, operating conditions, and measurement systems can gradually reduce predictive accuracy. Continuous monitoring of error metrics, prediction bias, subgroup performance, and uncertainty calibration enables early detection of performance degradation and supports appropriate model maintenance or retraining.

Reproducible regression benchmarking requires consistent datasets, preprocessing procedures, evaluation partitions, prediction horizons, metric definitions, and aggregation methods. Comparisons become unreliable when models are evaluated under different information availability conditions or incompatible metric implementations. Documenting evaluation configurations and preserving dataset and model versions ensures that experimental results remain interpretable, comparable, and independently verifiable.

Ultimately, regression evaluation is a multidimensional discipline that extends beyond calculating a single numerical error metric. A comprehensive framework combines absolute and squared errors, relative performance measures, percentage-based metrics, residual analysis, uncertainty assessment, temporal validation, and operational cost considerations. These foundations enable practitioners to select regression and forecasting models that deliver reliable predictions and meaningful real-world value.

회귀 평가(Regression Evaluation)는 머신러닝 모델(Machine Learning Model)이 수치형 목표값(Numerical Target Value)을 얼마나 정확하게 예측하는지를 측정하는 체계적인 과정이다. 예측 결과를 이산적인 범주(Discrete Category)와 비교하는 분류(Classification)와 달리, 회귀(Regression)는 예측 오차(Prediction Error)의 크기, 방향 및 분포를 평가해야 한다. 주요 목적은 모델이 이전에 관측하지 못한 조건에서도 충분히 정확하고 신뢰할 수 있으며 의미 있는 추정값(Estimate)을 생성하는지를 판단하는 것이다.

회귀 문제(Regression Problem)는 수요 예측(Demand Forecasting), 에너지 소비량 추정(Energy Consumption Estimation), 금융 모델링(Financial Modeling), 산업 공정 최적화(Industrial Process Optimization), 환경 모니터링(Environmental Monitoring), 로봇 상태 추정(Robotic State Estimation) 등 다양한 인공지능 응용 분야에서 발생한다. 이러한 응용 분야는 운영 특성이 서로 다르지만, 적절한 평가 지표(Evaluation Metric)를 통해 예측된 수치형 출력값과 관측된 기준값(Reference Value)을 비교해야 한다는 공통적인 요구사항을 가진다.

회귀 평가의 기초는 관측된 목표값과 이에 대응하는 예측값(Predicted Value)의 차이를 나타내는 예측 오차(Prediction Error)이다. 오차를 실제값에서 예측값을 뺀 값으로 정의하면, 양의 오차(Positive Error)는 과소 추정(Underestimation)을 의미하고 음의 오차(Negative Error)는 과대 추정(Overestimation)을 의미한다. 오차의 크기는 편차(Deviation)의 정도를 나타내며, 오차의 부호는 예측 편향(Prediction Bias)의 방향에 관한 정보를 제공한다.

개별 예측 오차는 특정 관측값에 관한 유용한 정보를 제공하지만, 회귀 모델(Regression Model)의 전체적인 성능을 충분히 설명할 수는 없다. 평가 지표(Evaluation Metric)는 여러 관측값에서 발생한 오차를 집계하여 해석 가능한 수치형 요약 정보(Numerical Summary)를 생성한다. 서로 다른 집계 방법(Aggregation Method)은 일반적인 오차 크기, 극단적인 편차, 체계적 편향(Systematic Bias), 상대적 예측 정확도(Relative Predictive Accuracy) 등 예측 성능의 다양한 특성을 강조한다.

평균 절대 오차(Mean Absolute Error, MAE)는 관측값과 예측값 사이의 절대 차이(Absolute Difference)의 평균을 측정한다. 양의 편차와 음의 편차를 동일하게 처리함으로써 MAE는 일반적인 예측 오차를 직관적으로 표현한다. 주요 장점은 해석 가능성(Interpretability)으로, 계산된 지표가 목표 변수(Target Variable)의 원래 측정 단위를 유지하기 때문에 도메인 전문가(Domain Expert)에게 모델 성능을 전달하는 데 특히 유용하다.

평균 제곱 오차(Mean Squared Error, MSE)는 관측값과 예측값 사이의 차이를 제곱한 값의 평균을 계산한다. 개별 오차를 제곱하면 큰 편차의 영향력이 증가하므로 MSE는 심각한 예측 실패(Prediction Failure)에 특히 민감하다. 이러한 특성은 큰 오차가 불균형적으로 심각한 결과를 초래하는 상황에서 유용하다. 그러나 측정 단위가 제곱된 형태로 표현되기 때문에 직접적인 운영 관점에서 MSE를 해석하기 어려울 수 있다.

평균 제곱근 오차(Root Mean Squared Error, RMSE)는 MSE의 제곱근(Square Root)을 계산하여 해석 가능성의 한계를 해결한다. RMSE는 큰 편차에 대한 높은 민감도(Sensitivity)를 유지하면서 목표 변수의 원래 측정 단위로 예측 오차를 표현한다. MAE와 RMSE를 비교하면 오차 분포(Error Distribution)의 중요한 특성을 파악할 수 있으며, 특히 상대적으로 드물지만 심각한 예측 실패가 전체 모델 성능을 지배하는지를 확인할 수 있다.

결정계수(Coefficient of Determination, R²)는 관측된 목표값의 평균을 예측하는 기준 모델(Reference Model)과 비교하여 예측 성능을 평가한다. R² 값이 1이면 완벽한 예측(Perfect Prediction)을 의미하며, 0이면 기준 모델과 동일한 성능을 나타낸다. 음수 값은 기준 모델보다 낮은 성능을 의미한다. R²는 측정 척도에 독립적인 상대적 적합도(Relative Fit)를 제공하지만, 실제 운영 환경에서 발생하는 예측 오차의 크기를 직접적으로 설명하지는 않는다.

수정 결정계수(Adjusted R²)는 관측값의 수에 대한 설명 변수(Explanatory Variable)의 수를 고려함으로써 기존 결정계수를 확장한다. 일반적인 다중 회귀 분석(Multiple Regression Analysis)에서는 설명 변수를 추가할 경우 해당 변수가 실질적인 가치를 거의 제공하지 않더라도 학습 데이터의 R²가 감소하지 않는다. 수정 결정계수는 복잡도 페널티(Complexity Penalty)를 도입하여 동일한 반응 변수 데이터(Response Data)에 적합된 회귀 모델 간의 더욱 의미 있는 비교를 지원한다.

회귀 문제가 서로 크게 다른 수치적 척도(Numerical Scale)를 가진 목표 변수를 포함하는 경우, 절대 오차 지표(Absolute Error Metric)만으로는 충분하지 않을 수 있다. 수천 단위로 측정되는 목표값에서 10단위의 예측 오차는 중요하지 않을 수 있지만, 수십 단위로 측정되는 목표값에서는 허용하기 어려울 수 있다. 백분율 기반 평가 지표(Percentage-Based Evaluation Metric)는 관측값에 대한 상대적인 예측 편차를 표현함으로써 제품, 시스템 및 운영 환경 간의 비교를 용이하게 한다.

평균 절대 백분율 오차(Mean Absolute Percentage Error, MAPE)는 관측된 목표값의 크기에 대한 절대 예측 오차의 평균적인 비율을 측정한다. 백분율 기반 표현(Percentage-Based Representation)은 상대적 정확도(Relative Accuracy)를 직관적으로 해석할 수 있도록 하므로 예측 및 비즈니스 분석(Business Analytics) 분야에서 널리 사용된다. 그러나 관측값이 0이면 MAPE를 정의할 수 없으며, 실제값이 0에 가까워질 경우 지나치게 민감해질 수 있다.

대칭 평균 절대 백분율 오차(Symmetric Mean Absolute Percentage Error, SMAPE)는 정규화(Normalization) 과정에 관측값과 예측값의 크기를 모두 반영한다. 이러한 계산 방식은 기존 MAPE의 일부 한계를 완화할 수 있지만, 0에 가까운 값은 여전히 문제가 될 수 있다. 가중 절대 백분율 오차(Weighted Absolute Percentage Error, WAPE)는 집계된 절대 오차와 집계된 절대 관측값을 비교하여 전체적인 예측 정확도(Forecasting Accuracy)에 대한 또 다른 관점을 제공한다.

회귀 평가에서는 무작위 예측 오차(Random Prediction Error)와 체계적 예측 편향(Systematic Prediction Bias)을 구분해야 한다. 모델은 상대적으로 작은 평균 절대 오차를 생성하면서도 특정 결과를 지속적으로 과대 추정하거나 과소 추정할 수 있다. 평균 오차(Mean Error)와 기타 부호 기반 오차 통계량(Signed Error Statistics)은 이러한 방향성 경향을 식별하는 데 도움을 준다. 체계적 편향을 탐지하는 것은 반복적인 편차가 누적되어 심각한 운영상 또는 재무적 결과를 초래하는 응용 분야에서 특히 중요하다.

잔차 분석(Residual Analysis)은 집계된 평가 지표를 넘어 회귀 모델의 동작 특성에 대한 더욱 깊은 이해를 제공한다. 잔차(Residual)는 예측값, 입력 특성(Input Feature), 운영 조건(Operating Condition), 시간적 패턴(Temporal Pattern)과의 관계를 통해 분석할 수 있다. 잔차에서 발견되는 체계적인 관계는 누락된 설명 변수, 부적절한 모델 가정(Model Assumption), 비선형 의존성(Nonlinear Dependency), 변화하는 오차 분산 또는 기저 데이터 생성 과정(Data-Generating Process)에 대한 불완전한 표현을 나타낼 수 있다.

이분산성(Heteroscedasticity)은 입력 또는 목표값 분포의 서로 다른 영역에서 예측 오차의 분산(Error Variance)이 변화하는 상태를 의미한다. 예를 들어 산업 수요 예측 모델(Industrial Demand Forecasting Model)은 정상적인 운영 기간에는 안정적인 예측을 생성하지만, 최대 수요 기간에는 훨씬 큰 오차를 발생시킬 수 있다. 서로 다른 목표값 범위와 운영 조건에 따라 성능을 평가하면 전체 평균 오차(Global Average Error)에 의해 감춰질 수 있는 이러한 한계를 식별할 수 있다.

신뢰할 수 있는 회귀 평가를 위해서는 학습 데이터셋(Training Dataset), 검증 데이터셋(Validation Dataset), 테스트 데이터셋(Test Dataset)을 명확하게 분리해야 한다. 학습 데이터는 모델 매개변수(Model Parameter)를 추정하는 데 사용되며, 검증 데이터는 모델 선택(Model Selection)과 하이퍼파라미터 최적화(Hyperparameter Optimization)를 지원한다. 테스트 데이터는 예측 일반화 성능(Predictive Generalization Performance)에 대한 독립적인 평가를 제공한다. 학습 관측값만으로 모델을 평가하면 데이터셋에 특화된 패턴이나 잡음(Noise)을 학습했을 가능성 때문에 잘못된 결론을 도출할 수 있다.

교차 검증(Cross-Validation)은 여러 학습 및 검증 데이터 분할(Data Partition)에서 모델 성능을 평가함으로써 회귀 평가의 신뢰성을 향상시킨다. 각 데이터 분할은 예측 성능에 대한 추가적인 관측 결과를 제공하여 평균 정확도와 성능 변동성(Performance Variability)을 모두 추정할 수 있도록 한다. 그러나 데이터 분할 전략(Partitioning Strategy)은 시간적 관계, 반복 측정(Repeated Measurement), 동일한 물리적 시스템에서 발생한 관측값 등 데이터셋 내부의 의존성(Dependency)을 고려해야 한다.

예측(Forecasting)은 미래 관측값에 대한 수치형 예측을 수행하는 특수한 형태의 회귀이다. 독립적으로 표본을 추출한 데이터를 사용하는 일반적인 회귀와 달리, 예측에서는 시간적 순서(Temporal Ordering), 계절성(Seasonality), 추세(Trend), 자기상관성(Autocorrelation), 변화하는 환경 조건을 고려해야 한다. 따라서 예측 평가(Forecasting Evaluation)는 과거 정보와 미래 예측 목표값 사이의 시간적 관계를 유지하는 평가 프로토콜(Evaluation Protocol)을 필요로 한다.

시계열 백테스팅(Time Series Backtesting)은 과거 관측 구간(Historical Observation Window)을 기반으로 반복적으로 예측값을 생성하고, 이를 이후에 관측된 실제 결과와 비교하여 예측 모델을 평가한다. 확장 윈도우(Expanding Window)와 이동 윈도우(Rolling Window) 평가 전략은 서로 다른 운영상의 학습 조건을 모사한다. 이러한 접근 방식은 미래 관측값의 정보를 의도치 않게 포함할 수 있는 무작위 셔플 기반 검증(Randomly Shuffled Validation)보다 더욱 현실적인 예측 성능 추정치를 제공한다.

예측 정확도(Forecasting Accuracy)는 예측 기준 시점(Forecast Origin)과 예측 대상 미래 관측 시점 사이의 시간 간격을 나타내는 예측 지평(Prediction Horizon)에 따라 달라지는 경우가 많다. 단기 예측(Short-Term Forecasting)은 최근 관측값이 강력한 예측 정보를 제공하기 때문에 높은 정확도를 달성할 수 있지만, 장기 예측(Long-Term Forecasting)은 더욱 큰 불확실성(Uncertainty)에 직면한다. 각 예측 지평에 대한 오차를 개별적으로 평가하면 모델이 특정 운영 계획 요구사항을 충족하는지를 판단할 수 있다.

점 예측 지표(Point Prediction Metric)는 개별 수치형 추정값을 평가하지만 예측 불확실성(Predictive Uncertainty)을 직접적으로 설명하지는 않는다. 많은 실제 회귀 응용 분야에서는 단일 기댓값(Expected Value)보다 발생 가능한 미래 결과의 범위에 관한 정보가 필요하다. 확률적 회귀 및 예측(Probabilistic Regression and Forecasting)은 개별 관측값과 관련된 불확실성을 표현하는 조건부 분포(Conditional Distribution), 분위수(Quantile), 예측 구간(Prediction Interval)을 추정함으로써 기존 예측 방식을 확장한다.

분위수 손실(Quantile Loss)은 핀볼 손실(Pinball Loss)이라고도 하며, 지정된 조건부 분위수(Conditional Quantile)에 해당하는 예측값을 평가한다. 대칭적인 절대 오차 또는 제곱 오차 지표와 달리, 분위수 손실은 선택된 분위수 수준(Quantile Level)에 따라 과대 추정과 과소 추정에 서로 다른 페널티를 부여한다. 이러한 비대칭 평가 프레임워크(Asymmetric Evaluation Framework)는 재고 부족(Inventory Shortage), 초과 용량(Excess Capacity), 자원 할당 실패(Resource Allocation Failure)처럼 예측 오차가 서로 다른 결과를 초래하는 상황에서 특히 유용하다.

예측 구간(Prediction Interval)은 지정된 확률 수준에서 미래 관측값을 포함하도록 설계된 수치형 하한값(Lower Bound)과 상한값(Upper Bound)을 제공한다. 예측 구간의 평가에서는 경험적 포함률(Empirical Coverage)과 구간 너비(Interval Width)를 모두 고려해야 한다. 신뢰할 수 있는 예측 구간은 명목 신뢰 수준(Nominal Confidence Level)에 부합하는 포함률을 달성하면서도 의미 있는 의사결정을 지원할 수 있을 정도로 좁아야 한다. 지나치게 넓은 예측 구간은 높은 포함률을 달성할 수 있지만 실질적인 정보 제공 능력은 제한적일 수 있다.

기준 모델(Baseline Model)은 회귀 및 예측 성능을 해석하기 위한 필수적인 비교 기준점을 설정한다. 일반적인 회귀 기준 모델에는 학습 데이터셋의 평균(Mean) 또는 중앙값(Median)을 기반으로 하는 예측이 포함되며, 예측 기준 모델은 가장 최근의 관측값이나 과거의 대응 계절값(Seasonal Value)을 사용할 수 있다. 복잡한 머신러닝 모델의 추가적인 계산 및 운영 복잡도(Operational Complexity)를 정당화하려면 적절한 기준 모델보다 의미 있는 성능 향상을 입증해야 한다.

회귀 평가 지표는 궁극적으로 예측 오차가 초래하는 실질적인 결과를 반영해야 한다. 일부 응용 분야에서는 큰 편차가 불균형적으로 높은 비용을 발생시키므로 제곱 오차 지표(Squared Error Metric)가 적합하다. 다른 상황에서는 일반적인 절대 편차(Absolute Deviation)가 운영 품질(Operational Quality)을 더욱 적절하게 나타낼 수 있다. 과소 추정과 과대 추정이 서로 다른 결과를 초래하는 경우, 비대칭 손실 함수(Asymmetric Loss Function) 또는 도메인 특화 비용 지표(Domain-Specific Cost Metric)가 더욱 의미 있는 평가 결과를 제공할 수 있다.

이상치(Outlier)와 극단적인 관측값(Extreme Observation)은 회귀 평가 과정에서 신중하게 고려해야 한다. 비정상적인 값은 측정 오차(Measurement Error) 또는 데이터 손상(Data Corruption)으로 인해 발생할 수 있지만, 실제로 존재하는 운영상 중요한 사건을 나타낼 수도 있다. 극단적인 관측값을 자동으로 제거하면 모델의 중요한 취약점이 감춰질 수 있다. 평가 과정에서는 유효하지 않은 측정값과 실제로 발생한 희귀 사건(Rare Event)을 구분하고, 일반적인 조건과 예외적인 조건 모두에서 모델 성능을 평가해야 한다.

하위 그룹 평가(Subgroup Evaluation)는 지리적 지역, 장비 유형, 고객 세그먼트(Customer Segment), 환경 조건 또는 생산 시설과 같이 의미 있는 관측값 범주별로 회귀 성능을 분석한다. 전체적인 정확도가 우수한 모델이라도 특정 하위 그룹에서는 낮은 성능을 나타낼 수 있다. 하위 그룹별 평가 지표(Subgroup-Specific Metric)를 보고하면 숨겨진 성능 격차(Performance Disparity)를 발견할 수 있으며, 더욱 강건하고 신뢰할 수 있는 인공지능 시스템의 개발을 지원한다.

회귀 모델을 비교할 때는 통계적 불확실성(Statistical Uncertainty)도 고려해야 한다. 평가 지표에서 나타나는 작은 차이는 실제 예측 능력의 향상이 아니라 표본 변동성(Sampling Variability)으로 인해 발생할 수 있다. 신뢰 구간(Confidence Interval), 반복 검증 실험(Repeated Validation Experiment), 적절한 통계적 비교 절차(Statistical Comparison Procedure)는 관측된 성능 차이가 모델 선택 및 배포 결정(Deployment Decision)을 지원할 수 있을 만큼 충분히 신뢰할 수 있는지를 판단하는 데 도움을 준다.

회귀 평가는 모델이 실제 운영 환경(Production Environment)에 배포된 이후에도 지속되어야 한다. 입력 분포(Input Distribution), 목표값 관계(Target Relationship), 운영 조건, 측정 시스템의 변화는 예측 정확도를 점진적으로 저하시킬 수 있다. 오차 지표, 예측 편향, 하위 그룹 성능, 불확실성 보정(Uncertainty Calibration)에 대한 지속적인 모니터링(Continuous Monitoring)은 성능 저하(Performance Degradation)를 조기에 탐지하고 적절한 모델 유지보수(Model Maintenance) 또는 재학습(Retraining)을 지원한다.

재현 가능한 회귀 벤치마킹(Reproducible Regression Benchmarking)을 위해서는 일관된 데이터셋, 전처리 절차(Preprocessing Procedure), 평가 데이터 분할(Evaluation Partition), 예측 지평, 평가 지표 정의 및 집계 방법이 필요하다. 서로 다른 정보 가용성 조건(Information Availability Condition)이나 호환되지 않는 평가 지표 구현(Metric Implementation)을 사용하여 모델을 평가하면 비교의 신뢰성이 저하된다. 평가 구성(Evaluation Configuration)을 문서화하고 데이터셋 및 모델 버전을 보존하면 실험 결과의 해석 가능성, 비교 가능성(Comparability), 독립적 검증 가능성(Independent Verifiability)을 확보할 수 있다.

궁극적으로 회귀 평가(Regression Evaluation)는 단일 수치형 오차 지표를 계산하는 것을 넘어서는 다차원적 학문 분야(Multidimensional Discipline)이다. 종합적인 평가 프레임워크(Comprehensive Evaluation Framework)는 절대 오차와 제곱 오차, 상대적 성능 측정, 백분율 기반 지표, 잔차 분석, 불확실성 평가(Uncertainty Assessment), 시간적 검증(Temporal Validation), 운영 비용 고려사항(Operational Cost Consideration)을 통합한다. 이러한 기초 개념은 실무자가 신뢰할 수 있는 예측 결과와 의미 있는 실제 가치를 제공하는 회귀 및 예측 모델을 선택할 수 있도록 지원한다.

## 03.01 MAE MSE RMSE [w/Code]

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

Mean Absolute Error (MAE), Mean Squared Error (MSE), and Root Mean Squared Error (RMSE) are fundamental evaluation metrics used to measure the predictive accuracy of regression models. These metrics quantify differences between observed target values and predicted numerical outputs. Although they share the objective of measuring prediction errors, their mathematical formulations emphasize different characteristics of error magnitude, distribution, and operational significance.

The foundation of these evaluation metrics is the prediction error, commonly expressed as eᵢ = yᵢ − ŷᵢ, where yᵢ represents the observed target value and ŷᵢ represents the corresponding predicted value for observation i. Positive errors indicate underestimation, whereas negative errors indicate overestimation. Directly averaging signed errors can conceal substantial prediction deviations because positive and negative values may cancel each other.

Mean Absolute Error calculates the arithmetic mean of the absolute differences between observed and predicted values. Its mathematical formulation is MAE = (1/n) Σ\|yᵢ − ŷᵢ\|, where n represents the total number of evaluated observations. By converting each prediction error into a nonnegative magnitude before aggregation, MAE prevents cancellation between positive and negative errors and provides a direct measure of typical prediction deviation.

The primary advantage of MAE is its straightforward interpretation. Because absolute errors retain the original measurement units of the target variable, the resulting metric can be directly understood within the application domain. For example, if a temperature prediction model achieves an MAE of 2 degrees Celsius, its predictions differ from observed temperatures by an average absolute magnitude of 2 degrees Celsius across the evaluated dataset.

MAE assigns a linear penalty to prediction errors, meaning that doubling the magnitude of an error doubles its contribution to the final metric. Consequently, individual extreme deviations have less influence on MAE than on squared error metrics. This characteristic makes MAE relatively robust to outliers and particularly appropriate when the practical consequences of prediction errors increase approximately in proportion to their magnitude.

From a statistical perspective, minimizing the expected absolute error leads to estimation of the conditional median of the target distribution. This property distinguishes absolute error optimization from squared error optimization, which targets the conditional mean. When target distributions are asymmetric or contain substantial extreme values, median-oriented predictions may provide a more representative estimate of typical outcomes.

Mean Squared Error calculates the arithmetic mean of squared prediction errors. Its mathematical formulation is MSE = (1/n) Σ(yᵢ − ŷᵢ)². Unlike MAE, which applies a linear penalty, MSE applies a quadratic penalty to prediction deviations. As a result, larger errors contribute disproportionately to the overall evaluation score, making MSE particularly sensitive to substantial prediction failures and extreme observations.

The quadratic behavior of MSE can be illustrated by comparing prediction errors of two and ten units. Under absolute error evaluation, the larger error contributes five times more than the smaller error. Under squared error evaluation, their respective contributions become four and one hundred, producing a twenty-five-fold difference. This property encourages models to reduce large deviations rather than focusing exclusively on typical prediction accuracy.

MSE is widely used as both an evaluation metric and a training loss function in machine learning. Its differentiable mathematical structure supports gradient-based optimization and enables efficient parameter estimation in numerous regression algorithms. Linear regression, neural networks, and various statistical learning methods frequently employ squared error objectives because their optimization properties are mathematically convenient.

From a statistical perspective, minimizing expected squared error produces an estimate of the conditional mean of the target variable. Under assumptions of independent Gaussian observation errors with constant variance, minimizing the sum of squared errors is also equivalent to maximum likelihood estimation of the conditional mean parameters. These relationships explain the central role of squared error in classical statistics and modern machine learning.

A significant limitation of MSE is that its measurement units correspond to the square of the original target units. For example, when predicting distances measured in meters, MSE is expressed in squared meters rather than meters. Although this representation is mathematically appropriate, it can complicate communication with operational stakeholders who require an intuitive understanding of the actual magnitude of prediction deviations.

Root Mean Squared Error addresses this interpretability limitation by calculating the square root of MSE. Its mathematical formulation is RMSE = √[(1/n) Σ(yᵢ − ŷᵢ)²]. The square root restores the original measurement units of the target variable while preserving the influence of large squared deviations. Consequently, RMSE combines practical interpretability with increased sensitivity to substantial prediction errors.

RMSE is especially useful in applications where large prediction errors have serious operational consequences. In industrial robotics, for example, a substantial positioning error may cause alignment failures, equipment damage, or unsuccessful task execution. An evaluation metric that emphasizes large deviations can therefore provide important information about system reliability that would otherwise be less apparent through average absolute error alone.

For a given set of prediction errors, RMSE is always greater than or equal to MAE. Equality occurs when all absolute prediction errors have the same magnitude. As the variability of error magnitudes increases, the difference between RMSE and MAE generally becomes more pronounced. Comparing these metrics therefore provides useful information about whether prediction errors are relatively consistent or concentrated around occasional substantial deviations.

Consider a regression model that produces absolute prediction errors of one, two, three, and ten units across four observations. The MAE is four units, while the MSE is 28.5 squared units and the RMSE is approximately 5.34 units. Although most observations exhibit relatively small errors, the largest deviation increases the squared error metrics substantially, demonstrating their sensitivity to extreme prediction failures.

The selection of MAE, MSE, or RMSE should reflect the objectives and operational requirements of the application. MAE is appropriate when typical prediction accuracy is the primary concern and error costs increase approximately linearly. MSE and RMSE are more suitable when large deviations deserve disproportionate penalties. No single metric universally provides the most meaningful representation of regression performance across all application domains.

All three metrics are nonnegative, with a value of zero indicating perfect agreement between observed and predicted values. Lower metric values generally represent better predictive performance when models are evaluated using identical datasets and target definitions. However, these metrics do not have a universal upper bound, and their numerical magnitudes depend on the measurement scale and distribution of the target variable.

Scale dependence represents an important limitation when comparing regression models across different datasets or target variables. An RMSE of ten units may represent excellent performance for a large-scale industrial demand prediction problem but unacceptable performance for a precision measurement task. Meaningful comparisons require consistent measurement units, appropriate normalization, or complementary scale-independent evaluation metrics.

Target normalization and standardization can influence the interpretation of regression metrics. Models are frequently trained using transformed target values to improve numerical stability and optimization efficiency. However, when operational interpretation is required, predictions should generally be transformed back into their original measurement units before calculating MAE, MSE, and RMSE. The evaluation scale must be explicitly documented to prevent misleading comparisons.

MAE, MSE, and RMSE measure prediction error magnitude but do not directly identify systematic overestimation or underestimation. A model that consistently predicts values above the actual observations may achieve the same error metrics as another model with equally large negative deviations. Consequently, signed error statistics, including Mean Error, should complement these metrics when directional prediction bias has practical significance.

Residual analysis provides additional information about the distribution and underlying structure of prediction errors. Two models with identical MAE or RMSE values may exhibit substantially different residual patterns across input features, target ranges, or operating conditions. Examining residual behavior helps identify systematic bias, nonlinear relationships, heteroscedasticity, missing explanatory variables, and other limitations concealed by aggregate evaluation scores.

Outlier handling is particularly important when interpreting differences between absolute and squared error metrics. Extreme observations may represent corrupted measurements, sensor failures, or genuine rare events. Removing these observations without appropriate justification can artificially improve evaluation results. A reliable evaluation framework distinguishes invalid data from operationally meaningful extreme cases and documents the criteria used for data exclusion.

Weighted error metrics extend conventional MAE and MSE by assigning different levels of importance to individual observations. Sample weights may reflect operational priorities, measurement reliability, economic consequences, or the frequency of particular conditions. Weighted RMSE can then be obtained by taking the square root of weighted MSE. Such extensions support evaluation frameworks in which prediction errors do not carry equal practical significance.

Multi-output regression introduces additional challenges because a model may simultaneously predict several numerical target variables. MAE, MSE, and RMSE can be calculated separately for each output and subsequently aggregated using uniform or application-specific weights. When outputs have different measurement units or numerical scales, direct aggregation may be misleading unless suitable normalization or domain-specific weighting is applied.

In time series forecasting, MAE, MSE, and RMSE are commonly calculated across historical forecast origins and prediction horizons. Forecasting errors often increase as the prediction horizon becomes longer because uncertainty accumulates over time. Reporting horizon-specific metrics provides a more detailed understanding of short-term and long-term predictive capabilities than relying exclusively on a single aggregated forecasting error.

Forecasting evaluation must also preserve the chronological ordering of observations. Randomly shuffling time series data can introduce information leakage and produce unrealistically favorable evaluation scores. Rolling-window and expanding-window backtesting procedures provide more representative estimates of forecasting performance by ensuring that predictions are generated using only information available at the corresponding historical forecast origin.

Baseline comparisons are essential for interpreting absolute and squared error metrics. A regression model should be evaluated against simple reference methods, such as predictions based on the training-set mean or median. Forecasting applications may additionally employ persistence and seasonal naive baselines. Improvements in MAE, MSE, and RMSE should be assessed relative to these references before increased model complexity is considered beneficial.

Cross-validation enables practitioners to evaluate the stability of regression metrics across multiple data partitions. Rather than reporting only a single MAE or RMSE value, evaluation results can include the average performance and variability across validation folds. However, aggregation procedures must remain consistent because averaging fold-level RMSE values is not necessarily equivalent to calculating RMSE across all combined out-of-fold predictions.

Statistical uncertainty should be considered when comparing models with similar evaluation scores. Small differences in MAE, MSE, or RMSE may arise from sampling variability rather than meaningful improvements in predictive capability. Confidence intervals, paired statistical comparisons, and appropriate bootstrap procedures can help determine whether observed performance differences are sufficiently reliable to justify model selection decisions.

Practical implementation of these metrics requires consistent alignment between observed and predicted values. Missing targets, invalid numerical outputs, mismatched observation identifiers, and inconsistent preprocessing can introduce substantial evaluation errors. Metric implementations should explicitly define how missing values, sample weights, numerical precision, multi-output aggregation, and invalid predictions are handled throughout the evaluation pipeline.

Production monitoring frequently incorporates MAE and RMSE to identify changes in deployed regression model performance. When actual outcomes become available, prediction errors can be calculated over predefined monitoring windows and compared with historical performance baselines. Increasing error magnitudes or widening differences between MAE and RMSE may indicate data drift, concept drift, emerging outliers, or deteriorating operational conditions.

Ultimately, MAE, MSE, and RMSE provide complementary perspectives on regression and forecasting performance. MAE emphasizes interpretable typical deviations, MSE emphasizes quadratic error penalties and mathematical optimization properties, and RMSE combines sensitivity to large errors with original measurement units. Their combined use, supported by residual analysis, baseline comparisons, and reliable validation protocols, establishes a comprehensive foundation for regression evaluation.

평균 절대 오차(Mean Absolute Error, MAE), 평균 제곱 오차(Mean Squared Error, MSE), 평균 제곱근 오차(Root Mean Squared Error, RMSE)는 회귀 모델(Regression Model)의 예측 정확도를 측정하는 데 사용되는 기본적인 평가 지표(Evaluation Metric)이다. 이러한 지표는 관측된 목표값과 예측된 수치형 출력값 사이의 차이를 정량화한다. 예측 오차를 측정한다는 공통적인 목적을 가지지만, 각각의 수학적 계산 방식은 오차의 크기, 분포 및 운영상 중요성에 대한 서로 다른 특성을 강조한다.

이러한 평가 지표의 기초는 예측 오차(Prediction Error)이며, 일반적으로 eᵢ = yᵢ − ŷᵢ로 표현된다. 여기서 yᵢ는 관측된 목표값(Observed Target Value)을 나타내고, ŷᵢ는 관측값 i에 대응하는 예측값(Predicted Value)을 나타낸다. 양의 오차(Positive Error)는 과소 추정(Underestimation)을 의미하며, 음의 오차(Negative Error)는 과대 추정(Overestimation)을 의미한다. 부호가 있는 오차를 직접 평균하면 양수와 음수가 서로 상쇄되어 상당한 예측 편차(Prediction Deviation)가 감춰질 수 있다.

평균 절대 오차(MAE)는 관측값과 예측값 사이의 절대 차이(Absolute Difference)에 대한 산술 평균(Arithmetic Mean)을 계산한다. 수학적 공식은 MAE = (1/n) Σ\|yᵢ − ŷᵢ\|이며, 여기서 n은 평가에 사용된 전체 관측값의 수를 나타낸다. 개별 예측 오차를 집계하기 전에 음이 아닌 크기로 변환함으로써 MAE는 양의 오차와 음의 오차 사이의 상쇄를 방지하고 일반적인 예측 편차에 대한 직접적인 측정값을 제공한다.

MAE의 주요 장점은 직관적인 해석 가능성(Interpretability)이다. 절대 오차(Absolute Error)는 목표 변수(Target Variable)의 원래 측정 단위를 유지하므로 계산된 평가 지표를 해당 응용 분야에서 직접적으로 이해할 수 있다. 예를 들어 온도 예측 모델(Temperature Prediction Model)이 섭씨 2도의 MAE를 달성했다면, 평가 데이터셋 전체에서 예측 온도와 실제 관측 온도 사이의 절대적인 차이가 평균적으로 섭씨 2도임을 의미한다.

MAE는 예측 오차에 선형 페널티(Linear Penalty)를 부여한다. 이는 오차의 크기가 두 배로 증가하면 최종 평가 지표에 대한 기여도 역시 두 배로 증가한다는 것을 의미한다. 따라서 개별적인 극단적 편차(Extreme Deviation)는 제곱 오차 지표보다 MAE에 상대적으로 작은 영향을 미친다. 이러한 특성으로 인해 MAE는 이상치(Outlier)에 비교적 강건하며, 예측 오차의 실질적인 결과가 오차 크기에 대략적으로 비례하여 증가하는 상황에 특히 적합하다.

통계적 관점(Statistical Perspective)에서 기대 절대 오차(Expected Absolute Error)를 최소화하면 목표값 분포의 조건부 중앙값(Conditional Median)을 추정하게 된다. 이러한 특성은 절대 오차 최적화(Absolute Error Optimization)를 조건부 평균(Conditional Mean)을 목표로 하는 제곱 오차 최적화(Squared Error Optimization)와 구분한다. 목표값 분포가 비대칭적이거나 상당한 극단값을 포함하는 경우, 중앙값 중심의 예측(Median-Oriented Prediction)은 일반적인 결과를 더욱 대표성 있게 추정할 수 있다.

평균 제곱 오차(MSE)는 제곱된 예측 오차의 산술 평균을 계산한다. 수학적 공식은 MSE = (1/n) Σ(yᵢ − ŷᵢ)²이다. 선형 페널티를 적용하는 MAE와 달리, MSE는 예측 편차에 이차 페널티(Quadratic Penalty)를 적용한다. 결과적으로 큰 오차는 전체 평가 점수에 불균형적으로 높은 기여도를 가지며, 이로 인해 MSE는 심각한 예측 실패(Prediction Failure)와 극단적인 관측값(Extreme Observation)에 특히 민감하다.

MSE의 이차적 특성(Quadratic Behavior)은 2단위와 10단위의 예측 오차를 비교하여 설명할 수 있다. 절대 오차 평가에서는 큰 오차가 작은 오차보다 5배 높은 기여도를 가진다. 제곱 오차 평가에서는 각각의 기여도가 4와 100이 되어 25배의 차이가 발생한다. 이러한 특성은 모델이 일반적인 예측 정확도에만 집중하기보다는 큰 편차를 감소시키도록 유도한다.

MSE는 머신러닝(Machine Learning)에서 평가 지표와 학습 손실 함수(Training Loss Function)로 널리 사용된다. 미분 가능한 수학적 구조(Differentiable Mathematical Structure)는 경사 기반 최적화(Gradient-Based Optimization)를 지원하며, 다양한 회귀 알고리즘에서 효율적인 매개변수 추정(Parameter Estimation)을 가능하게 한다. 선형 회귀(Linear Regression), 신경망(Neural Network), 다양한 통계적 학습 방법(Statistical Learning Method)은 수학적으로 편리한 최적화 특성 때문에 제곱 오차 목적 함수(Squared Error Objective Function)를 자주 사용한다.

통계적 관점에서 기대 제곱 오차(Expected Squared Error)를 최소화하면 목표 변수의 조건부 평균을 추정하게 된다. 일정한 분산(Constant Variance)을 가지는 독립적인 가우시안 관측 오차(Gaussian Observation Error)를 가정하면, 제곱 오차 합(Sum of Squared Errors)을 최소화하는 것은 조건부 평균 매개변수에 대한 최대 우도 추정(Maximum Likelihood Estimation)과도 동일하다. 이러한 관계는 고전 통계학(Classical Statistics)과 현대 머신러닝에서 제곱 오차가 핵심적인 역할을 수행하는 이유를 설명한다.

MSE의 중요한 한계는 측정 단위가 원래 목표값 측정 단위의 제곱으로 표현된다는 것이다. 예를 들어 미터 단위로 측정되는 거리를 예측하는 경우, MSE는 미터가 아닌 제곱미터 단위로 표현된다. 이러한 표현은 수학적으로 적절하지만, 실제 예측 편차의 크기를 직관적으로 이해해야 하는 운영 이해관계자(Operational Stakeholder)와의 의사소통을 복잡하게 만들 수 있다.

평균 제곱근 오차(RMSE)는 MSE의 제곱근(Square Root)을 계산함으로써 이러한 해석 가능성의 한계를 해결한다. 수학적 공식은 RMSE = √[(1/n) Σ(yᵢ − ŷᵢ)²]이다. 제곱근 연산은 큰 제곱 편차의 영향력을 유지하면서 목표 변수의 원래 측정 단위를 복원한다. 결과적으로 RMSE는 실질적인 해석 가능성과 심각한 예측 오차에 대한 높은 민감도(Sensitivity)를 결합한다.

RMSE는 큰 예측 오차가 심각한 운영상 결과를 초래하는 응용 분야에서 특히 유용하다. 예를 들어 산업용 로봇공학(Industrial Robotics)에서 상당한 위치 오차(Positioning Error)는 정렬 실패(Alignment Failure), 장비 손상(Equipment Damage), 작업 수행 실패(Task Execution Failure)를 초래할 수 있다. 따라서 큰 편차를 강조하는 평가 지표는 평균 절대 오차만으로는 명확하게 드러나지 않을 수 있는 시스템 신뢰성(System Reliability)에 관한 중요한 정보를 제공할 수 있다.

동일한 예측 오차 집합에 대해 RMSE는 항상 MAE보다 크거나 같다. 모든 절대 예측 오차의 크기가 동일한 경우에는 두 지표의 값이 같아진다. 오차 크기의 변동성(Variability)이 증가함에 따라 RMSE와 MAE 사이의 차이는 일반적으로 더욱 뚜렷해진다. 따라서 이러한 지표를 비교하면 예측 오차가 상대적으로 일관적인지 또는 간헐적으로 발생하는 상당한 편차에 집중되어 있는지에 관한 유용한 정보를 얻을 수 있다.

네 개의 관측값에서 각각 1, 2, 3, 10단위의 절대 예측 오차를 생성하는 회귀 모델을 고려해 보자. MAE는 4단위이며, MSE는 28.5제곱 단위이고, RMSE는 약 5.34단위이다. 대부분의 관측값은 상대적으로 작은 오차를 나타내지만, 가장 큰 편차는 제곱 오차 지표를 상당히 증가시킨다. 이는 제곱 오차 기반 평가 지표가 극단적인 예측 실패에 민감하게 반응한다는 것을 보여준다.

MAE, MSE 또는 RMSE의 선택은 응용 분야의 목적과 운영 요구사항(Operational Requirement)을 반영해야 한다. 일반적인 예측 정확도가 주요 관심사이고 오차 비용이 대략적으로 선형 증가하는 경우에는 MAE가 적합하다. 큰 편차에 불균형적으로 높은 페널티를 부여해야 하는 경우에는 MSE와 RMSE가 더욱 적합하다. 모든 응용 분야에서 회귀 성능을 가장 의미 있게 표현할 수 있는 보편적인 단일 평가 지표는 존재하지 않는다.

세 가지 평가 지표는 모두 음이 아닌 값(Nonnegative Value)을 가지며, 값이 0이면 관측값과 예측값이 완벽하게 일치한다는 것을 의미한다. 동일한 데이터셋과 목표값 정의를 사용하여 모델을 평가하는 경우, 일반적으로 낮은 평가 지표 값은 더욱 우수한 예측 성능(Predictive Performance)을 나타낸다. 그러나 이러한 지표에는 보편적인 상한값(Upper Bound)이 존재하지 않으며, 수치적 크기는 목표 변수의 측정 척도(Measurement Scale)와 분포에 따라 달라진다.

척도 의존성(Scale Dependence)은 서로 다른 데이터셋 또는 목표 변수에 대한 회귀 모델을 비교할 때 중요한 한계로 작용한다. 10단위의 RMSE는 대규모 산업 수요 예측(Industrial Demand Forecasting) 문제에서는 우수한 성능을 나타낼 수 있지만, 정밀 측정 작업(Precision Measurement Task)에서는 허용하기 어려운 성능일 수 있다. 의미 있는 비교를 위해서는 일관된 측정 단위, 적절한 정규화(Normalization) 또는 보완적인 척도 독립적 평가 지표(Scale-Independent Evaluation Metric)가 필요하다.

목표값 정규화(Target Normalization)와 표준화(Standardization)는 회귀 평가 지표의 해석에 영향을 미칠 수 있다. 모델은 수치적 안정성(Numerical Stability)과 최적화 효율성(Optimization Efficiency)을 향상시키기 위해 변환된 목표값을 사용하여 학습되는 경우가 많다. 그러나 운영상의 해석이 필요한 경우에는 일반적으로 MAE, MSE, RMSE를 계산하기 전에 예측값을 원래 측정 단위로 역변환(Inverse Transformation)해야 한다. 잘못된 비교를 방지하기 위해 평가 척도(Evaluation Scale)를 명확하게 문서화해야 한다.

MAE, MSE, RMSE는 예측 오차의 크기를 측정하지만 체계적인 과대 추정 또는 과소 추정을 직접적으로 식별하지는 않는다. 실제 관측값보다 지속적으로 높은 값을 예측하는 모델은 동일한 크기의 음의 편차를 발생시키는 다른 모델과 동일한 오차 지표 값을 가질 수 있다. 따라서 방향성 예측 편향(Directional Prediction Bias)이 실질적인 중요성을 가지는 경우에는 평균 오차(Mean Error)를 포함한 부호 기반 오차 통계량(Signed Error Statistics)을 이러한 지표와 함께 사용해야 한다.

잔차 분석(Residual Analysis)은 예측 오차의 분포와 기저 구조(Underlying Structure)에 관한 추가적인 정보를 제공한다. 동일한 MAE 또는 RMSE 값을 가진 두 모델이라도 입력 특성(Input Feature), 목표값 범위(Target Range), 운영 조건(Operating Condition)에 따라 상당히 다른 잔차 패턴(Residual Pattern)을 나타낼 수 있다. 잔차의 동작 특성을 분석하면 집계된 평가 점수에 의해 감춰진 체계적 편향(Systematic Bias), 비선형 관계(Nonlinear Relationship), 이분산성(Heteroscedasticity), 누락된 설명 변수(Missing Explanatory Variable) 및 기타 한계를 식별할 수 있다.

이상치 처리(Outlier Handling)는 절대 오차 지표와 제곱 오차 지표 사이의 차이를 해석할 때 특히 중요하다. 극단적인 관측값은 손상된 측정값(Corrupted Measurement), 센서 고장(Sensor Failure) 또는 실제로 발생한 희귀 사건(Rare Event)을 나타낼 수 있다. 적절한 근거 없이 이러한 관측값을 제거하면 평가 결과가 인위적으로 개선될 수 있다. 신뢰할 수 있는 평가 프레임워크(Evaluation Framework)는 유효하지 않은 데이터와 운영상 의미 있는 극단적 사례를 구분하고, 데이터 제외(Data Exclusion)에 사용된 기준을 문서화해야 한다.

가중 오차 지표(Weighted Error Metric)는 개별 관측값에 서로 다른 중요도를 부여함으로써 기존 MAE와 MSE를 확장한다. 표본 가중치(Sample Weight)는 운영 우선순위(Operational Priority), 측정 신뢰성(Measurement Reliability), 경제적 결과 또는 특정 조건의 발생 빈도를 반영할 수 있다. 가중 RMSE(Weighted RMSE)는 가중 MSE(Weighted MSE)의 제곱근을 계산하여 얻을 수 있다. 이러한 확장은 모든 예측 오차가 동일한 실질적 중요성을 가지지 않는 평가 프레임워크를 지원한다.

다중 출력 회귀(Multi-Output Regression)는 모델이 여러 수치형 목표 변수를 동시에 예측할 수 있기 때문에 추가적인 과제를 발생시킨다. MAE, MSE, RMSE는 각 출력값에 대해 개별적으로 계산한 후 균등 가중치(Uniform Weight) 또는 응용 분야별 가중치(Application-Specific Weight)를 사용하여 집계할 수 있다. 출력값이 서로 다른 측정 단위 또는 수치적 척도를 가지는 경우에는 적절한 정규화 또는 도메인 특화 가중치(Domain-Specific Weighting)를 적용하지 않으면 직접적인 집계가 잘못된 해석을 초래할 수 있다.

시계열 예측(Time Series Forecasting)에서는 일반적으로 과거의 예측 기준 시점(Forecast Origin)과 예측 지평(Prediction Horizon)에 걸쳐 MAE, MSE, RMSE를 계산한다. 시간이 지남에 따라 불확실성(Uncertainty)이 누적되므로 예측 지평이 길어질수록 예측 오차가 증가하는 경우가 많다. 예측 지평별 평가 지표(Horizon-Specific Metric)를 보고하면 단일 집계 예측 오차에만 의존하는 것보다 단기 및 장기 예측 능력에 대한 더욱 상세한 이해를 얻을 수 있다.

예측 평가(Forecasting Evaluation)는 관측값의 시간적 순서(Chronological Ordering)도 유지해야 한다. 시계열 데이터를 무작위로 섞으면 정보 누출(Information Leakage)이 발생하여 비현실적으로 우수한 평가 점수가 생성될 수 있다. 이동 윈도우(Rolling Window)와 확장 윈도우(Expanding Window) 백테스팅(Backtesting) 절차는 해당 과거 예측 기준 시점에 이용할 수 있었던 정보만을 사용하여 예측값을 생성하도록 보장함으로써 더욱 대표성 있는 예측 성능 추정치를 제공한다.

기준 모델 비교(Baseline Comparison)는 절대 오차 및 제곱 오차 지표를 해석하는 데 필수적이다. 회귀 모델은 학습 데이터셋의 평균(Mean) 또는 중앙값(Median)을 기반으로 하는 예측과 같은 단순한 기준 방법(Reference Method)과 비교하여 평가해야 한다. 예측 응용 분야에서는 지속성 기준 모델(Persistence Baseline)과 계절적 단순 예측 기준 모델(Seasonal Naive Baseline)을 추가적으로 사용할 수 있다. 모델 복잡도(Model Complexity)의 증가가 유익하다고 판단하기 전에 MAE, MSE, RMSE의 개선 정도를 이러한 기준 모델과 비교하여 평가해야 한다.

교차 검증(Cross-Validation)은 실무자가 여러 데이터 분할(Data Partition)에 걸쳐 회귀 평가 지표의 안정성(Stability)을 평가할 수 있도록 한다. 단일 MAE 또는 RMSE 값만을 보고하는 대신, 검증 폴드(Validation Fold) 전체의 평균 성능과 변동성을 평가 결과에 포함할 수 있다. 그러나 폴드별 RMSE 값의 평균을 계산하는 것이 모든 폴드 외부 예측값(Out-of-Fold Prediction)을 결합하여 RMSE를 계산하는 것과 반드시 동일하지는 않으므로, 집계 절차(Aggregation Procedure)의 일관성을 유지해야 한다.

유사한 평가 점수를 가진 모델을 비교할 때는 통계적 불확실성(Statistical Uncertainty)을 고려해야 한다. MAE, MSE 또는 RMSE에서 나타나는 작은 차이는 예측 능력의 의미 있는 향상이 아니라 표본 변동성(Sampling Variability)으로 인해 발생할 수 있다. 신뢰 구간(Confidence Interval), 대응 표본 통계적 비교(Paired Statistical Comparison), 적절한 부트스트랩 절차(Bootstrap Procedure)는 관측된 성능 차이가 모델 선택 결정(Model Selection Decision)을 정당화할 수 있을 만큼 충분히 신뢰할 수 있는지를 판단하는 데 도움을 준다.

이러한 평가 지표를 실제로 구현하려면 관측값과 예측값 사이의 일관된 정렬(Alignment)이 필요하다. 누락된 목표값(Missing Target), 유효하지 않은 수치형 출력값(Invalid Numerical Output), 불일치하는 관측값 식별자(Observation Identifier), 일관되지 않은 전처리(Preprocessing)는 상당한 평가 오차를 발생시킬 수 있다. 평가 지표 구현(Metric Implementation)에서는 평가 파이프라인(Evaluation Pipeline) 전체에 걸쳐 결측값(Missing Value), 표본 가중치, 수치 정밀도(Numerical Precision), 다중 출력 집계(Multi-Output Aggregation), 유효하지 않은 예측값을 처리하는 방법을 명확하게 정의해야 한다.

운영 모니터링(Production Monitoring)은 배포된 회귀 모델의 성능 변화를 식별하기 위해 MAE와 RMSE를 자주 활용한다. 실제 결과를 이용할 수 있게 되면 사전에 정의된 모니터링 구간(Monitoring Window)에 걸쳐 예측 오차를 계산하고 과거 성능 기준선(Historical Performance Baseline)과 비교할 수 있다. 오차 크기의 증가 또는 MAE와 RMSE 사이의 격차 확대는 데이터 드리프트(Data Drift), 개념 드리프트(Concept Drift), 새롭게 발생하는 이상치 또는 악화되는 운영 조건을 나타낼 수 있다.

궁극적으로 MAE, MSE, RMSE는 회귀 및 예측 성능(Regression and Forecasting Performance)에 대한 상호 보완적인 관점을 제공한다. MAE는 해석 가능한 일반적 편차를 강조하고, MSE는 이차적 오차 페널티와 수학적 최적화 특성을 강조하며, RMSE는 큰 오차에 대한 민감도와 원래 측정 단위를 결합한다. 잔차 분석, 기준 모델 비교, 신뢰할 수 있는 검증 프로토콜(Validation Protocol)을 기반으로 이러한 지표를 통합적으로 활용하면 종합적인 회귀 평가(Regression Evaluation)의 기반을 확립할 수 있다.

## 03.02 R2 and Adjusted R2 [w/Code]

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

The coefficient of determination, commonly represented as R², and the adjusted coefficient of determination, known as Adjusted R², are fundamental statistical metrics used to evaluate regression model performance. Unlike absolute error metrics such as MAE and RMSE, these measures assess how effectively a model accounts for variability in observed target values relative to a statistical reference, providing a dimensionless perspective on predictive performance.

The fundamental concept underlying R² is the decomposition of variability within the observed target variable. Numerical observations typically exhibit variation resulting from underlying relationships, environmental influences, measurement uncertainty, and random disturbances. A regression model attempts to capture predictable components of this variability through explanatory variables, leaving unexplained deviations represented by residual errors.

The Total Sum of Squares, commonly abbreviated as SST, measures the overall variability of observed target values around their arithmetic mean. Its mathematical formulation is SST = Σ(yᵢ − ȳ)², where yᵢ represents an individual observed target value and ȳ represents the mean of all observed target values. SST establishes a statistical reference against which the explanatory or predictive performance of a regression model can be evaluated.

The Residual Sum of Squares, abbreviated as RSS or SSE, measures the remaining variability after regression predictions have been generated. It is calculated as RSS = Σ(yᵢ − ŷᵢ)², where ŷᵢ represents the predicted value corresponding to observation i. Smaller residual sums of squares indicate closer agreement between observed and predicted values, although their absolute magnitudes depend on the measurement scale and dataset size.

The coefficient of determination is mathematically defined as R² = 1 − RSS/SST, provided that SST is greater than zero. This formulation compares the squared prediction errors of a regression model with the squared deviations associated with predicting the mean of the observed target values. As residual errors decrease relative to total target variability, R² increases, indicating improved performance against this reference.

An R² value of one indicates perfect agreement between observed and predicted values. An R² value of zero indicates that the model produces the same total squared error as predicting the mean of the evaluated target values. Negative R² values indicate that the model performs worse than this reference. These interpretations establish a relative evaluation framework that differs fundamentally from direct measurements of absolute prediction error.

For example, consider a regression dataset with a Total Sum of Squares of 1,000 and a Residual Sum of Squares of 200. The resulting coefficient of determination is R² = 1 − 200/1,000 = 0.8. This indicates that the model reduces squared prediction error by 80 percent relative to the observed-mean reference. In conventional least-squares regression with an intercept, this can also be interpreted as explaining 80 percent of observed target variability.

In ordinary least-squares regression with an intercept, total variability can be decomposed into explained variability and residual variability. The relationship is expressed as SST = SSR + RSS, where SSR represents the Regression Sum of Squares. Under these conditions, R² can alternatively be expressed as SSR/SST. However, this decomposition does not necessarily hold for arbitrary prediction models, constrained regression formulations, or independently evaluated test datasets.

A major advantage of R² is its dimensionless representation. Unlike MAE and RMSE, which retain the measurement units of the target variable, R² expresses performance as a relative quantity. Consistently rescaling observed and predicted values does not change R². This property supports comparisons across differently scaled regression problems, although differences in target distributions and evaluation conditions must still be considered.

Despite its widespread use, R² does not directly describe the practical magnitude of prediction errors. A model may achieve a high coefficient of determination while producing absolute deviations that exceed acceptable operational tolerances. Conversely, a model evaluated on a target variable with limited variability may achieve a relatively low R² despite small absolute errors. Complementary metrics such as MAE and RMSE are therefore essential.

R² should not be interpreted as the percentage of individual predictions that are correct. Regression outputs generally represent continuous numerical estimates, and the coefficient of determination measures relative squared error rather than the frequency of successful predictions. An R² value of 0.90 does not imply that 90 percent of predictions are accurate or that each prediction contains only a 10 percent error.

The interpretation of R² also depends on whether evaluation is performed using training data or previously unseen observations. Training-set R² measures how effectively a model fits the data used during parameter estimation. Test-set R² evaluates predictive performance on independent observations. A substantial difference between these values may indicate overfitting, distribution changes, or inadequate generalization capability.

Negative R² values are particularly important in practical machine learning evaluation. Although conventional ordinary least-squares regression with an intercept produces a nonnegative training-set R², independently evaluated predictions can yield negative values. Such results indicate that the model\'s squared prediction error exceeds the variability around the evaluated target mean, revealing inadequate predictive performance against the statistical reference.

Special consideration is required when all observed target values are identical. In this situation, SST becomes zero, making the conventional R² formulation mathematically undefined. Some evaluation libraries return special numerical values or substitute finite results for computational convenience. Practitioners must understand these implementation choices because constant-target datasets cannot support the usual interpretation of relative explained variability.

One important limitation of conventional training-set R² is its relationship with model complexity. In nested ordinary least-squares regression models fitted to identical observations, adding explanatory variables cannot increase the minimized residual sum of squares. Consequently, R² cannot decrease when additional predictors are introduced, even when those predictors contribute little meaningful information about the underlying target-generating process.

This behavior can encourage unnecessarily complex regression models. A model containing numerous irrelevant explanatory variables may achieve a higher training-set R² simply because additional parameters increase its ability to fit random fluctuations. Such improvements do not necessarily translate into better predictive generalization and may instead increase estimation uncertainty, computational complexity, and sensitivity to changes in the input distribution.

Adjusted R² addresses this limitation by introducing a correction based on the number of observations and explanatory variables. Its conventional formulation is Adjusted R² = 1 − (1 − R²)(n − 1)/(n − p − 1), where n represents the number of observations and p represents the number of explanatory variables, excluding the intercept. This formulation requires a positive residual degrees of freedom, meaning n must exceed p + 1.

The mathematical foundation of Adjusted R² involves comparing residual and total variability after accounting for their respective degrees of freedom. It can be expressed as Adjusted R² = 1 − [RSS/(n − p − 1)]/[SST/(n − 1)]. Unlike conventional R², which compares unadjusted sums of squares, this formulation incorporates the statistical cost associated with estimating additional regression parameters from a finite dataset.

Adjusted R² increases when an additional explanatory variable improves model fit sufficiently to compensate for the associated complexity penalty. If the reduction in residual error is too small, Adjusted R² decreases even though conventional R² remains unchanged or increases. This behavior makes Adjusted R² particularly useful when comparing nested linear regression models containing different numbers of explanatory variables.

Consider a regression model trained using 100 observations and five explanatory variables, achieving an R² value of 0.80. Its Adjusted R² is approximately 0.7894. If five additional variables increase R² to only 0.805, the resulting Adjusted R² becomes approximately 0.7831. Despite the improvement in conventional R², the adjusted metric decreases because the additional predictors provide insufficient improvement relative to their complexity.

The difference between R² and Adjusted R² becomes increasingly significant when the number of explanatory variables is large relative to the number of observations. In large datasets containing relatively few predictors, the complexity correction may be small. In limited datasets with many explanatory variables, however, Adjusted R² can substantially reduce the apparent quality of models that achieve high training-set fit through excessive parameterization.

Adjusted R² is generally less than or equal to conventional R² under its standard formulation with valid degrees of freedom. The two metrics become equal when there are no explanatory variables beyond the intercept or when the model achieves perfect fit. Adjusted R² can also become negative when the improvement over the observed-mean reference is insufficient to justify the number of estimated regression parameters.

Although Adjusted R² incorporates a complexity penalty, it should not be regarded as a complete solution to overfitting. A model with a high Adjusted R² may still generalize poorly to independent observations. The metric does not directly account for distribution shifts, feature selection bias, repeated experimentation, or information leakage. Independent validation and appropriately designed cross-validation remain necessary for reliable model selection.

The conventional Adjusted R² formulation is most appropriate for ordinary multiple linear regression, where the number of independently estimated explanatory coefficients can be clearly determined. Modern machine learning models, including decision trees, ensemble methods, regularized regression, and neural networks, often exhibit more complicated relationships between parameter count and effective model complexity, limiting the direct applicability of this adjustment.

Regularized regression illustrates why the nominal number of explanatory variables may not adequately represent model flexibility. Ridge regression constrains coefficient magnitudes, while Lasso regression can reduce selected coefficients to zero. Their effective degrees of freedom depend on the regularization procedure and fitted model characteristics. Applying conventional Adjusted R² without considering these properties may produce misleading comparisons of model complexity.

Multicollinearity represents another important consideration when interpreting regression evaluation results. Highly correlated explanatory variables may collectively produce a high R² while individual coefficient estimates remain unstable or difficult to interpret. Adjusted R² penalizes additional predictors but does not directly diagnose multicollinearity. Complementary techniques such as variance inflation factors and coefficient stability analysis are necessary for assessing these statistical limitations.

Neither R² nor Adjusted R² establishes a causal relationship between explanatory variables and the target variable. A regression model may achieve a high coefficient of determination by exploiting correlations, confounding factors, or indirect statistical associations. Establishing causality requires additional assumptions, appropriate experimental designs, or causal inference methods beyond conventional regression goodness-of-fit evaluation.

Residual analysis remains essential even when regression models achieve high R² and Adjusted R² values. Systematic residual patterns may reveal nonlinear dependencies, heteroscedasticity, autocorrelation, omitted variables, or inappropriate model assumptions. Aggregate goodness-of-fit metrics cannot independently determine whether residual errors satisfy the statistical assumptions required for reliable parameter inference and uncertainty estimation.

Outliers can substantially influence the coefficient of determination because both residual and total sums of squares are based on squared deviations. Extreme target values may increase total variability and potentially produce deceptively high R² values, while large prediction failures may increase residual variability and reduce the metric. Evaluating performance with complementary robust metrics helps identify these sensitivities.

The coefficient of determination can also be used in forecasting applications, but its interpretation requires careful consideration of temporal structure. Strong trends and seasonal patterns may produce high R² values even when a model provides limited improvement over simple forecasting methods. Comparisons with persistence, seasonal naive, and other operationally meaningful baselines are therefore important for establishing genuine forecasting value.

Cross-validation provides a more reliable framework for assessing the generalization performance of regression models. R² can be calculated separately across validation folds, revealing both average relative predictive performance and variability. However, averaging fold-specific R² values is not necessarily equivalent to calculating a single R² across all combined out-of-fold predictions because each fold may have a different target mean and total variability.

Statistical uncertainty should also be considered when interpreting differences between competing regression models. Small improvements in R² or Adjusted R² may result from sampling variability rather than meaningful improvements in model quality. Confidence intervals, repeated validation procedures, and appropriate statistical tests can provide additional evidence regarding the reliability of observed performance differences.

Practical implementation requires consistent definitions of observed targets, predictions, sample weights, and evaluation datasets. For weighted R², the weighted target mean and weighted sums of squares must be calculated consistently. Multi-output regression additionally requires explicit aggregation strategies because individual target variables may exhibit different variability and predictive difficulty. These choices should be documented to ensure reproducibility.

In production environments, R² can complement absolute error metrics when monitoring deployed regression models. Changes in target variability may alter R² even when absolute prediction errors remain relatively stable. Consequently, monitoring systems should evaluate R² together with MAE, RMSE, residual distributions, and operational performance indicators to distinguish genuine model degradation from changes in the characteristics of evaluated observations.

Ultimately, R² and Adjusted R² provide complementary perspectives on regression model quality. R² measures relative squared error reduction against an observed-mean reference, while Adjusted R² incorporates a statistical correction for model complexity in conventional regression settings. Their effective use requires appropriate validation protocols, awareness of mathematical assumptions, complementary error metrics, and careful interpretation within the operational context of the application.

결정계수(Coefficient of Determination)는 일반적으로 R²로 표현되며, 수정 결정계수(Adjusted Coefficient of Determination)는 Adjusted R²로 알려져 있다. 이들은 회귀 모델(Regression Model)의 성능을 평가하는 데 사용되는 기본적인 통계적 평가 지표(Statistical Evaluation Metric)이다. MAE와 RMSE 같은 절대 오차 지표(Absolute Error Metric)와 달리, 이러한 지표는 통계적 기준(Statistical Reference)에 비해 모델이 관측된 목표값의 변동성을 얼마나 효과적으로 설명하는지를 평가하며, 예측 성능에 대한 무차원적 관점(Dimensionless Perspective)을 제공한다.

R²의 기초가 되는 핵심 개념은 관측된 목표 변수(Target Variable) 내부의 변동성 분해(Decomposition of Variability)이다. 수치형 관측값은 일반적으로 기저 관계(Underlying Relationship), 환경적 영향(Environmental Influence), 측정 불확실성(Measurement Uncertainty), 무작위 교란(Random Disturbance)으로 인해 변동성을 나타낸다. 회귀 모델은 설명 변수(Explanatory Variable)를 통해 이러한 변동성의 예측 가능한 구성요소를 포착하고, 설명되지 않은 편차는 잔차 오차(Residual Error)로 남긴다.

총 제곱합(Total Sum of Squares, SST)은 관측된 목표값의 산술 평균(Arithmetic Mean)을 중심으로 전체적인 변동성을 측정한다. 수학적 공식은 SST = Σ(yᵢ − ȳ)²이며, 여기서 yᵢ는 개별적으로 관측된 목표값을 나타내고 ȳ는 모든 관측된 목표값의 평균을 나타낸다. SST는 회귀 모델의 설명 성능(Explanatory Performance) 또는 예측 성능(Predictive Performance)을 평가할 수 있는 통계적 기준을 설정한다.

잔차 제곱합(Residual Sum of Squares)은 RSS 또는 SSE로 약칭되며, 회귀 예측값이 생성된 이후에도 남아 있는 변동성을 측정한다. 수학적 공식은 RSS = Σ(yᵢ − ŷᵢ)²이며, 여기서 ŷᵢ는 관측값 i에 대응하는 예측값(Predicted Value)을 나타낸다. 잔차 제곱합이 작을수록 관측값과 예측값 사이의 일치도가 높다는 것을 의미하지만, 절대적인 크기는 측정 척도(Measurement Scale)와 데이터셋 크기(Dataset Size)에 따라 달라진다.

결정계수는 SST가 0보다 크다는 조건에서 R² = 1 − RSS/SST로 수학적으로 정의된다. 이러한 공식은 회귀 모델의 제곱 예측 오차(Squared Prediction Error)와 관측된 목표값의 평균을 예측할 때 발생하는 제곱 편차(Squared Deviation)를 비교한다. 전체 목표값 변동성에 대한 잔차 오차의 비율이 감소함에 따라 R²는 증가하며, 이는 해당 기준에 대한 성능이 향상되었음을 나타낸다.

R² 값이 1이면 관측값과 예측값이 완벽하게 일치한다는 것을 의미한다. R² 값이 0이면 모델이 평가 대상 목표값의 평균을 예측하는 경우와 동일한 전체 제곱 오차를 생성한다는 것을 의미한다. 음의 R² 값(Negative R² Value)은 모델이 이러한 기준보다 낮은 성능을 나타낸다는 것을 의미한다. 이러한 해석은 절대 예측 오차를 직접 측정하는 방식과 근본적으로 다른 상대적 평가 프레임워크(Relative Evaluation Framework)를 확립한다.

예를 들어 총 제곱합이 1,000이고 잔차 제곱합이 200인 회귀 데이터셋(Regression Dataset)을 고려해 보자. 계산된 결정계수는 R² = 1 − 200/1,000 = 0.8이다. 이는 모델이 관측값 평균 기준(Observed-Mean Reference)에 비해 제곱 예측 오차를 80% 감소시켰음을 나타낸다. 절편(Intercept)을 포함하는 일반적인 최소제곱 회귀(Least-Squares Regression)에서는 관측된 목표값 변동성의 80%를 설명하는 것으로도 해석할 수 있다.

절편을 포함하는 일반 최소제곱 회귀(Ordinary Least-Squares Regression)에서는 전체 변동성을 설명된 변동성(Explained Variability)과 잔차 변동성(Residual Variability)으로 분해할 수 있다. 이러한 관계는 SST = SSR + RSS로 표현되며, 여기서 SSR은 회귀 제곱합(Regression Sum of Squares)을 나타낸다. 이러한 조건에서 R²는 SSR/SST로도 표현할 수 있다. 그러나 이러한 분해 관계가 임의의 예측 모델, 제약 조건이 있는 회귀 공식(Constrained Regression Formulation), 독립적으로 평가된 테스트 데이터셋에서 반드시 성립하는 것은 아니다.

R²의 주요 장점은 무차원적 표현(Dimensionless Representation)이다. 목표 변수의 측정 단위를 유지하는 MAE 및 RMSE와 달리, R²는 성능을 상대적인 수치로 표현한다. 관측값과 예측값의 척도를 일관되게 변환하더라도 R²는 변화하지 않는다. 이러한 특성은 서로 다른 척도를 가진 회귀 문제 사이의 비교를 지원하지만, 목표값 분포(Target Distribution)와 평가 조건(Evaluation Condition)의 차이는 여전히 고려해야 한다.

R²는 널리 사용되지만 예측 오차의 실질적인 크기를 직접적으로 설명하지는 않는다. 모델은 높은 결정계수를 달성하면서도 허용 가능한 운영 공차(Operational Tolerance)를 초과하는 절대 편차(Absolute Deviation)를 생성할 수 있다. 반대로 변동성이 제한적인 목표 변수에 대해 평가된 모델은 작은 절대 오차에도 불구하고 상대적으로 낮은 R²를 달성할 수 있다. 따라서 MAE 및 RMSE와 같은 보완적 평가 지표(Complementary Evaluation Metric)가 필수적이다.

R²를 개별 예측값이 정확한 비율로 해석해서는 안 된다. 회귀 출력값(Regression Output)은 일반적으로 연속적인 수치형 추정값(Continuous Numerical Estimate)을 나타내며, 결정계수는 성공적인 예측의 빈도가 아닌 상대적 제곱 오차(Relative Squared Error)를 측정한다. R² 값이 0.90이라는 것은 전체 예측의 90%가 정확하거나 각각의 예측값이 단지 10%의 오차만을 포함한다는 것을 의미하지 않는다.

R²의 해석은 학습 데이터(Training Data)를 사용하여 평가하는지 또는 이전에 관측하지 못한 데이터로 평가하는지에 따라서도 달라진다. 학습 데이터셋 R²(Training-Set R²)는 모델이 매개변수 추정(Parameter Estimation)에 사용된 데이터에 얼마나 효과적으로 적합되는지를 측정한다. 테스트 데이터셋 R²(Test-Set R²)는 독립적인 관측값에 대한 예측 성능을 평가한다. 두 값 사이에 상당한 차이가 발생하면 과적합(Overfitting), 분포 변화(Distribution Change), 불충분한 일반화 능력(Generalization Capability)을 나타낼 수 있다.

음의 R² 값은 실제 머신러닝 평가(Machine Learning Evaluation)에서 특히 중요하다. 절편을 포함하는 일반적인 최소제곱 회귀는 음이 아닌 학습 데이터셋 R²를 생성하지만, 독립적으로 평가된 예측값에서는 음수 값이 발생할 수 있다. 이러한 결과는 모델의 제곱 예측 오차가 평가 대상 목표값의 평균을 중심으로 하는 전체 변동성을 초과한다는 것을 의미하며, 통계적 기준에 비해 예측 성능이 불충분하다는 사실을 보여준다.

관측된 모든 목표값이 동일한 경우에는 특별한 고려가 필요하다. 이러한 상황에서는 SST가 0이 되어 기존 R² 공식이 수학적으로 정의되지 않는다(Undefined). 일부 평가 라이브러리(Evaluation Library)는 계산상의 편의를 위해 특수한 수치값을 반환하거나 유한한 결과값(Finite Result)으로 대체한다. 상수 목표값 데이터셋(Constant-Target Dataset)에서는 상대적 설명 변동성(Relative Explained Variability)에 대한 일반적인 해석이 불가능하므로 실무자는 이러한 구현상의 선택을 이해해야 한다.

기존 학습 데이터셋 R²의 중요한 한계 중 하나는 모델 복잡도(Model Complexity)와의 관계이다. 동일한 관측값에 적합된 중첩 일반 최소제곱 회귀 모델(Nested Ordinary Least-Squares Regression Model)에서는 설명 변수를 추가하더라도 최소화된 잔차 제곱합이 증가하지 않는다. 결과적으로 추가된 예측 변수(Predictor)가 기저 목표값 생성 과정(Underlying Target-Generating Process)에 관한 의미 있는 정보를 거의 제공하지 않더라도 R²는 감소하지 않는다.

이러한 특성은 불필요하게 복잡한 회귀 모델의 개발을 유도할 수 있다. 관련성이 없는 다수의 설명 변수를 포함하는 모델은 추가적인 매개변수가 무작위 변동(Random Fluctuation)에 적합할 수 있는 능력을 증가시키기 때문에 더 높은 학습 데이터셋 R²를 달성할 수 있다. 이러한 개선이 반드시 더 우수한 예측 일반화(Predictive Generalization)로 이어지는 것은 아니며, 오히려 추정 불확실성(Estimation Uncertainty), 계산 복잡도(Computational Complexity), 입력 분포 변화에 대한 민감도를 증가시킬 수 있다.

수정 결정계수(Adjusted R²)는 관측값의 수와 설명 변수의 수를 기반으로 보정(Correction)을 도입하여 이러한 한계를 해결한다. 일반적인 공식은 Adjusted R² = 1 − (1 − R²)(n − 1)/(n − p − 1)이며, 여기서 n은 관측값의 수를 나타내고 p는 절편을 제외한 설명 변수의 수를 나타낸다. 이러한 공식은 양의 잔차 자유도(Residual Degrees of Freedom)를 요구하므로 n은 p + 1보다 커야 한다.

수정 결정계수의 수학적 기초는 각각의 자유도(Degrees of Freedom)를 고려한 후 잔차 변동성과 전체 변동성을 비교하는 것이다. 이는 Adjusted R² = 1 − [RSS/(n − p − 1)]/[SST/(n − 1)]로 표현할 수 있다. 보정되지 않은 제곱합(Unadjusted Sum of Squares)을 비교하는 기존 R²와 달리, 이러한 공식은 유한한 데이터셋(Finite Dataset)에서 추가적인 회귀 매개변수(Regression Parameter)를 추정하는 데 수반되는 통계적 비용(Statistical Cost)을 반영한다.

추가적인 설명 변수가 관련된 복잡도 페널티(Complexity Penalty)를 보상할 수 있을 만큼 모델 적합도(Model Fit)를 충분히 향상시키면 수정 결정계수는 증가한다. 잔차 오차의 감소가 지나치게 작으면 기존 R²가 유지되거나 증가하더라도 수정 결정계수는 감소한다. 이러한 특성으로 인해 수정 결정계수는 서로 다른 수의 설명 변수를 포함하는 중첩 선형 회귀 모델(Nested Linear Regression Model)을 비교할 때 특히 유용하다.

100개의 관측값과 5개의 설명 변수를 사용하여 학습되고 0.80의 R² 값을 달성한 회귀 모델을 고려해 보자. 이 모델의 수정 결정계수는 약 0.7894이다. 5개의 변수를 추가하여 R²가 단지 0.805로 증가한다면, 수정 결정계수는 약 0.7831이 된다. 기존 R²가 향상되었음에도 불구하고 추가적인 예측 변수가 복잡도에 비해 충분한 개선을 제공하지 못하기 때문에 수정된 평가 지표는 감소한다.

R²와 수정 결정계수 사이의 차이는 관측값의 수에 비해 설명 변수의 수가 많아질수록 더욱 중요해진다. 상대적으로 적은 예측 변수를 포함하는 대규모 데이터셋(Large-Scale Dataset)에서는 복잡도 보정(Complexity Correction)의 영향이 작을 수 있다. 그러나 많은 설명 변수를 포함하는 제한된 데이터셋(Limited Dataset)에서는 수정 결정계수가 과도한 매개변수화(Excessive Parameterization)를 통해 높은 학습 데이터 적합도를 달성한 모델의 표면적인 품질을 상당히 낮출 수 있다.

수정 결정계수는 유효한 자유도를 가지는 표준 공식(Standard Formulation)에서 일반적으로 기존 R²보다 작거나 같다. 절편 이외의 설명 변수가 존재하지 않거나 모델이 완벽한 적합도(Perfect Fit)를 달성하면 두 평가 지표의 값은 동일해진다. 관측값 평균 기준에 대한 성능 향상이 추정된 회귀 매개변수의 수를 정당화하기에 충분하지 않은 경우, 수정 결정계수 역시 음수 값이 될 수 있다.

수정 결정계수는 복잡도 페널티를 포함하지만 과적합에 대한 완전한 해결책으로 간주해서는 안 된다. 높은 수정 결정계수를 가진 모델도 독립적인 관측값에 대해 낮은 일반화 성능을 나타낼 수 있다. 이러한 지표는 분포 이동(Distribution Shift), 특성 선택 편향(Feature Selection Bias), 반복적인 실험(Repeated Experimentation), 정보 누출(Information Leakage)을 직접적으로 고려하지 않는다. 신뢰할 수 있는 모델 선택(Model Selection)을 위해서는 독립적인 검증(Independent Validation)과 적절하게 설계된 교차 검증(Cross-Validation)이 여전히 필요하다.

기존 수정 결정계수 공식은 독립적으로 추정된 설명 변수의 계수 수를 명확하게 결정할 수 있는 일반적인 다중 선형 회귀(Multiple Linear Regression)에 가장 적합하다. 의사결정나무(Decision Tree), 앙상블 방법(Ensemble Method), 정규화 회귀(Regularized Regression), 신경망(Neural Network)을 포함한 현대 머신러닝 모델은 매개변수의 수와 유효 모델 복잡도(Effective Model Complexity) 사이에서 더욱 복잡한 관계를 나타내는 경우가 많으므로 이러한 보정 방식의 직접적인 적용 가능성이 제한된다.

정규화 회귀(Regularized Regression)는 명목상 설명 변수의 수가 모델 유연성(Model Flexibility)을 충분히 표현하지 못할 수 있는 이유를 보여준다. 릿지 회귀(Ridge Regression)는 계수의 크기를 제한하며, 라쏘 회귀(Lasso Regression)는 선택된 계수를 0으로 감소시킬 수 있다. 이러한 모델의 유효 자유도(Effective Degrees of Freedom)는 정규화 절차와 적합된 모델의 특성에 따라 달라진다. 이러한 특성을 고려하지 않고 기존 수정 결정계수를 적용하면 모델 복잡도 비교에서 잘못된 결과가 발생할 수 있다.

다중공선성(Multicollinearity)은 회귀 평가 결과를 해석할 때 고려해야 하는 또 다른 중요한 요소이다. 높은 상관관계를 가진 설명 변수들은 집합적으로 높은 R²를 생성할 수 있지만, 개별 계수 추정값(Coefficient Estimate)은 불안정하거나 해석하기 어려울 수 있다. 수정 결정계수는 추가적인 예측 변수에 페널티를 부여하지만 다중공선성을 직접적으로 진단하지는 않는다. 이러한 통계적 한계를 평가하기 위해서는 분산 팽창 계수(Variance Inflation Factor, VIF)와 계수 안정성 분석(Coefficient Stability Analysis)과 같은 보완적 기법이 필요하다.

R²와 수정 결정계수는 모두 설명 변수와 목표 변수 사이의 인과관계(Causal Relationship)를 확립하지 못한다. 회귀 모델은 상관관계(Correlation), 교란 요인(Confounding Factor), 간접적인 통계적 연관성(Statistical Association)을 활용하여 높은 결정계수를 달성할 수 있다. 인과성(Causality)을 확립하려면 기존 회귀 적합도 평가(Regression Goodness-of-Fit Evaluation)를 넘어 추가적인 가정, 적절한 실험 설계(Experimental Design) 또는 인과 추론 방법(Causal Inference Method)이 필요하다.

회귀 모델이 높은 R²와 수정 결정계수 값을 달성하더라도 잔차 분석(Residual Analysis)은 여전히 필수적이다. 체계적인 잔차 패턴(Systematic Residual Pattern)은 비선형 의존성(Nonlinear Dependency), 이분산성(Heteroscedasticity), 자기상관성(Autocorrelation), 누락 변수(Omitted Variable), 부적절한 모델 가정(Model Assumption)을 나타낼 수 있다. 집계된 적합도 지표(Goodness-of-Fit Metric)만으로는 잔차 오차가 신뢰할 수 있는 매개변수 추론(Parameter Inference)과 불확실성 추정(Uncertainty Estimation)에 필요한 통계적 가정을 충족하는지 판단할 수 없다.

잔차 제곱합과 총 제곱합이 모두 제곱 편차를 기반으로 하기 때문에 이상치(Outlier)는 결정계수에 상당한 영향을 미칠 수 있다. 극단적인 목표값(Extreme Target Value)은 전체 변동성을 증가시켜 실제보다 높은 R² 값을 나타낼 수 있으며, 심각한 예측 실패는 잔차 변동성을 증가시켜 평가 지표를 감소시킬 수 있다. 보완적인 강건성 평가 지표(Robust Evaluation Metric)를 사용하여 성능을 평가하면 이러한 민감도(Sensitivity)를 식별하는 데 도움이 된다.

결정계수는 예측 응용 분야(Forecasting Application)에서도 사용할 수 있지만, 해석 과정에서 시간적 구조(Temporal Structure)를 신중하게 고려해야 한다. 강한 추세(Trend)와 계절적 패턴(Seasonal Pattern)은 모델이 단순한 예측 방법보다 제한적인 개선만을 제공하더라도 높은 R² 값을 생성할 수 있다. 따라서 지속성 기준 모델(Persistence Baseline), 계절적 단순 예측 기준 모델(Seasonal Naive Baseline), 기타 운영상 의미 있는 기준 모델과의 비교는 실질적인 예측 가치(Forecasting Value)를 확립하는 데 중요하다.

교차 검증은 회귀 모델의 일반화 성능(Generalization Performance)을 평가하기 위한 더욱 신뢰할 수 있는 프레임워크를 제공한다. R²는 각 검증 폴드(Validation Fold)에 대해 개별적으로 계산할 수 있으며, 이를 통해 평균 상대적 예측 성능과 변동성을 모두 파악할 수 있다. 그러나 각 폴드는 서로 다른 목표값 평균과 전체 변동성을 가질 수 있으므로 폴드별 R² 값의 평균을 계산하는 것이 모든 폴드 외부 예측값(Out-of-Fold Prediction)을 결합하여 단일 R²를 계산하는 것과 반드시 동일하지는 않다.

경쟁하는 회귀 모델 사이의 차이를 해석할 때는 통계적 불확실성(Statistical Uncertainty)도 고려해야 한다. R² 또는 수정 결정계수의 작은 개선은 모델 품질의 의미 있는 향상이 아니라 표본 변동성(Sampling Variability)으로 인해 발생할 수 있다. 신뢰 구간(Confidence Interval), 반복 검증 절차(Repeated Validation Procedure), 적절한 통계적 검정(Statistical Test)은 관측된 성능 차이의 신뢰성에 관한 추가적인 근거를 제공할 수 있다.

실제 구현(Practical Implementation)을 위해서는 관측된 목표값, 예측값, 표본 가중치(Sample Weight), 평가 데이터셋(Evaluation Dataset)에 대한 일관된 정의가 필요하다. 가중 결정계수(Weighted R²)의 경우 가중 목표값 평균(Weighted Target Mean)과 가중 제곱합(Weighted Sum of Squares)을 일관되게 계산해야 한다. 다중 출력 회귀(Multi-Output Regression)에서는 개별 목표 변수가 서로 다른 변동성과 예측 난이도를 나타낼 수 있으므로 명시적인 집계 전략(Aggregation Strategy)이 추가적으로 필요하다. 재현성(Reproducibility)을 확보하기 위해 이러한 선택 사항을 문서화해야 한다.

실제 운영 환경(Production Environment)에서 R²는 배포된 회귀 모델을 모니터링할 때 절대 오차 지표를 보완할 수 있다. 절대 예측 오차가 상대적으로 안정적으로 유지되더라도 목표값 변동성의 변화는 R²를 변화시킬 수 있다. 따라서 모니터링 시스템(Monitoring System)은 실제 모델 성능 저하(Model Degradation)와 평가 대상 관측값의 특성 변화를 구분하기 위해 R²를 MAE, RMSE, 잔차 분포(Residual Distribution), 운영 성능 지표(Operational Performance Indicator)와 함께 평가해야 한다.

궁극적으로 R²와 수정 결정계수는 회귀 모델 품질(Regression Model Quality)에 대한 상호 보완적인 관점을 제공한다. R²는 관측값 평균 기준에 대한 상대적인 제곱 오차 감소를 측정하며, 수정 결정계수는 일반적인 회귀 환경에서 모델 복잡도에 대한 통계적 보정(Statistical Correction)을 반영한다. 이러한 지표를 효과적으로 활용하려면 적절한 검증 프로토콜(Validation Protocol), 수학적 가정(Mathematical Assumption)에 대한 이해, 보완적 오차 지표(Complementary Error Metric), 응용 분야의 운영 맥락(Operational Context)을 고려한 신중한 해석이 필요하다.

## 03.03 MAPE SMAPE and WAPE [w/Code]

![](images/image7.png){width="7.268055555555556in" height="7.268055555555556in"}

Mean Absolute Percentage Error (MAPE), Symmetric Mean Absolute Percentage Error (SMAPE), and Weighted Absolute Percentage Error (WAPE) are widely used evaluation metrics for regression and forecasting models. Unlike absolute error metrics such as MAE and RMSE, these metrics express prediction deviations relative to numerical reference magnitudes, providing percentage-based interpretations that facilitate performance assessment across different measurement scales.

Percentage-based evaluation is particularly important when forecasting applications involve products, locations, equipment, or operational environments with substantially different target magnitudes. An absolute prediction error of ten units may be insignificant for a product with daily demand of several thousand units but unacceptable for a product with daily demand of twenty units. Relative error metrics provide a framework for interpreting these differences.

Mean Absolute Percentage Error calculates the arithmetic mean of absolute prediction errors normalized by the magnitude of their corresponding observed values. Its mathematical formulation is MAPE = (100/n) Σ\|yᵢ − ŷᵢ\|/\|yᵢ\|, where yᵢ represents the observed target value, ŷᵢ represents the predicted value, and n represents the number of evaluated observations. This conventional formulation requires every evaluated actual value to be nonzero.

The primary advantage of MAPE is its intuitive percentage-based interpretation. For example, a forecasting model with a MAPE of 8 percent produces absolute prediction deviations averaging 8 percent of the corresponding observed magnitudes. This representation allows business managers, engineers, and operational stakeholders to interpret forecasting performance without requiring detailed knowledge of the original measurement units or target scale.

MAPE assigns equal importance to the percentage error of each evaluated observation, regardless of its absolute magnitude. Consequently, an error of one unit for an actual value of ten contributes the same percentage error as an error of one hundred units for an actual value of one thousand. This characteristic is useful when relative accuracy across individual observations is more important than minimizing the total magnitude of prediction errors.

Consider three observed demand values of 100, 200, and 400 units, with corresponding predictions of 90, 220, and 360 units. Their absolute percentage errors are 10 percent, 10 percent, and 10 percent, respectively, producing a MAPE of 10 percent. Although the absolute deviations differ across observations, their relative magnitudes are identical, demonstrating how MAPE normalizes prediction errors according to observed target values.

A fundamental limitation of MAPE arises when observed target values are zero. Because the actual value appears in the denominator, the conventional mathematical formulation becomes undefined for such observations. This limitation is particularly problematic in intermittent demand forecasting, equipment failure prediction, energy generation forecasting, and other applications where zero-valued observations represent legitimate operating conditions.

Near-zero observed values introduce additional difficulties because even small absolute prediction errors can produce extremely large percentage errors. For example, predicting five units when the actual value is one unit results in an absolute percentage error of 400 percent. Such observations can dominate the aggregated MAPE score, potentially obscuring otherwise satisfactory forecasting performance across the remaining evaluation dataset.

Some practical implementations address division-by-zero problems by replacing zero denominators with a small positive constant, commonly referred to as epsilon. Although this approach prevents computational exceptions, it can generate extremely large numerical results and make evaluation sensitive to the selected constant. Any denominator adjustment or observation exclusion policy must therefore be explicitly documented to maintain transparency and reproducibility.

MAPE also exhibits an asymmetry between overestimation and underestimation when evaluated across different actual values or multiplicatively reciprocal deviations. For nonnegative targets and predictions, underestimating an observed value to zero produces an error of 100 percent, whereas overestimating that value can produce arbitrarily large percentage errors. This property can influence model selection and encourage systematically conservative forecasts.

When MAPE is used as a training objective rather than solely as an evaluation metric, observations with smaller actual magnitudes receive greater effective importance. Minimizing expected MAPE for strictly positive targets corresponds to minimizing an absolute error objective weighted by the inverse of actual values. Consequently, MAPE optimization may favor lower predictions, particularly when the target distribution contains substantial variability.

Symmetric Mean Absolute Percentage Error was introduced as an alternative formulation intended to reduce certain limitations associated with conventional MAPE. Instead of normalizing absolute prediction errors exclusively by observed target magnitudes, SMAPE incorporates both observed and predicted magnitudes into the denominator. This approach changes the relative contribution of individual deviations and produces a bounded percentage-based evaluation metric.

A commonly used mathematical formulation is SMAPE = (100/n) Σ[2\|yᵢ − ŷᵢ\|/(\|yᵢ\| + \|ŷᵢ\|)]. Under this definition, individual percentage errors range from zero to 200 percent whenever the denominator is positive. A value of zero indicates perfect prediction, while a value of 200 percent occurs when one value is zero and the other is nonzero, or when the observed and predicted values have opposite signs.

The symmetric characteristic of SMAPE refers primarily to its invariance when observed and predicted values are exchanged. For example, an actual value of 100 and a prediction of 150 produce the same SMAPE contribution as an actual value of 150 and a prediction of 100. Conventional MAPE produces different results because its normalization depends exclusively on the magnitude of the actual observation.

Despite its name, SMAPE does not necessarily assign identical penalties to equal absolute overestimation and underestimation around a fixed actual value. For an actual value of 100, predictions of 80 and 120 produce SMAPE contributions of approximately 22.22 percent and 18.18 percent, respectively. This difference arises because the predicted magnitude influences the denominator, demonstrating that symmetry must be interpreted carefully.

SMAPE reduces the unbounded error behavior associated with conventional MAPE when actual values approach zero. However, this bounded representation does not eliminate sensitivity to small numerical magnitudes. When both observed and predicted values are close to zero, relatively minor absolute deviations can still generate large percentage errors. Consequently, SMAPE should not automatically be regarded as a complete solution to near-zero evaluation problems.

When both observed and predicted values are zero, the conventional SMAPE formulation produces an undefined zero-over-zero expression. Many practical implementations assign a zero error contribution to such observations because the prediction exactly matches the actual value. Other implementations exclude these observations or introduce numerical stabilization constants. These choices can significantly affect comparisons involving sparse or intermittent target distributions.

Different SMAPE definitions exist across academic literature, forecasting competitions, and software libraries. Some formulations omit the factor of two, producing a numerical range from zero to 100 percent, while others use alternative denominator conventions. Reliable benchmarking therefore requires explicit documentation of the mathematical formula, scaling factor, zero-handling policy, and aggregation procedure rather than relying exclusively on the metric name.

Weighted Absolute Percentage Error provides another approach to percentage-based forecasting evaluation by aggregating absolute prediction errors before normalization. Its conventional mathematical formulation is WAPE = 100 × Σ\|yᵢ − ŷᵢ\|/Σ\|yᵢ\|. Unlike MAPE and SMAPE, which calculate individual relative errors before averaging, WAPE evaluates the total magnitude of absolute deviations relative to the total observed target magnitude.

WAPE is particularly useful in applications where the overall volume of demand, production, energy consumption, or resource utilization is more important than the relative accuracy of every individual observation. Larger-volume observations naturally receive greater effective importance when WAPE is interpreted as a weighted aggregation of percentage errors for nonzero actual values, aligning evaluation with aggregate operational requirements.

Consider three observed values of 10, 100, and 1,000 units, with corresponding predictions of 5, 90, and 950 units. Their absolute prediction errors are 5, 10, and 50 units. MAPE is approximately 21.67 percent, whereas WAPE is approximately 5.86 percent. The difference demonstrates how MAPE emphasizes individual relative deviations while WAPE reflects the aggregate magnitude of prediction errors.

An important advantage of WAPE is its ability to accommodate individual zero-valued observations without requiring separate denominator adjustments. Prediction errors associated with zero actual values remain included in the numerator, provided that the total absolute magnitude of observed values is greater than zero. This characteristic makes WAPE attractive for demand forecasting systems containing intermittent or sparse observations.

However, WAPE becomes mathematically undefined when every observed target value within the evaluation dataset or monitoring window is zero. It can also become unstable when the total observed magnitude is extremely small. Evaluation frameworks must therefore establish explicit policies for handling all-zero periods, low-volume groups, and insufficient observation windows while preserving meaningful comparisons across forecasting experiments.

WAPE is not inherently bounded by 100 percent. If the total absolute prediction error exceeds the total absolute observed magnitude, WAPE can produce values greater than 100 percent. Such results indicate that aggregate prediction deviations are larger than the total reference magnitude. Unlike classification accuracy, WAPE is an error measure rather than a proportion of correctly predicted observations.

Although WAPE is often described as a weighted version of MAPE, this interpretation requires careful consideration when actual values contain zeros. For strictly nonzero actual values, WAPE corresponds to an average of individual absolute percentage errors weighted by observed magnitudes. When zero-valued observations are present, their absolute prediction errors still contribute to the numerator even though their individual percentage errors are undefined.

The relationship between WAPE and MAE can be expressed as WAPE = 100 × MAE/Mean(\|y\|), where Mean(\|y\|) represents the average absolute magnitude of observed target values. This relationship demonstrates that WAPE normalizes aggregate absolute error by a dataset-level reference magnitude. On a fixed evaluation dataset with a positive denominator, MAE and WAPE therefore produce identical model rankings.

The choice between MAPE, SMAPE, and WAPE depends on the objectives and statistical characteristics of the forecasting problem. MAPE emphasizes relative accuracy across individual observations, SMAPE introduces a bounded normalization based on both actual and predicted magnitudes, and WAPE emphasizes aggregate absolute deviations relative to total observed volume. These differences can produce substantially different rankings of competing forecasting models.

Percentage-based metrics are invariant under consistent multiplicative rescaling of observed and predicted values. For example, converting energy consumption measurements from kilowatt-hours to megawatt-hours does not change these metrics. However, they are generally not invariant under additive transformations. Percentage-based evaluation is therefore most meaningful for quantities with a meaningful zero reference and interpretable numerical ratios.

Negative target values require particular attention when applying percentage-based evaluation metrics. Absolute denominator formulations can accommodate negative observations mathematically, but the resulting percentages may be difficult to interpret in applications involving net financial flows, signed physical measurements, or variables that frequently cross zero. Complementary absolute error metrics may provide more meaningful information under these conditions.

Forecasting evaluation across multiple products, geographic regions, or equipment categories introduces important aggregation decisions. Calculating a global WAPE across all observations emphasizes high-volume groups, whereas averaging group-specific WAPE values gives each group equal importance. Similarly, averaging individual percentage errors across an entire dataset may produce different results from averaging separately calculated group-level MAPE values.

Time series characteristics can significantly influence the interpretation of percentage-based metrics. Trends, seasonality, changing demand levels, and intermittent observations alter the denominator magnitudes used during evaluation. A declining WAPE value may result from increasing target volume rather than improved absolute forecasting accuracy. Consequently, percentage-based metrics should be interpreted together with absolute errors and changes in the underlying target distribution.

Forecasting performance should also be evaluated separately across different prediction horizons. Short-term and long-term forecasts may exhibit different relative error characteristics because target magnitudes and predictive uncertainty change over time. Horizon-specific MAPE, SMAPE, and WAPE provide more detailed information about forecasting capabilities than a single aggregate percentage calculated across all future prediction intervals.

Reliable benchmarking requires time series backtesting procedures that preserve chronological ordering and prevent information leakage. Rolling-window and expanding-window evaluation strategies allow percentage-based metrics to be calculated across multiple historical forecast origins. Consistent forecast horizons, observation alignment, denominator policies, and aggregation methods are essential for obtaining comparable and reproducible evaluation results.

Percentage-based metrics do not directly reveal systematic directional prediction bias because they aggregate absolute deviations. A forecasting model that consistently underestimates demand may achieve the same WAPE as another model that consistently overestimates demand by equivalent absolute amounts. Signed forecast bias metrics and residual analysis should therefore complement percentage-based evaluation when directional errors have important operational consequences.

In production forecasting systems, MAPE, SMAPE, and WAPE can support continuous performance monitoring across predefined evaluation windows. Changes in these metrics may indicate deteriorating predictive accuracy, changing demand patterns, emerging outliers, or shifts in target magnitudes. Monitoring systems should additionally track denominator statistics, zero-value frequencies, absolute errors, and subgroup performance to support accurate diagnosis.

Ultimately, MAPE, SMAPE, and WAPE provide complementary perspectives on relative regression and forecasting accuracy. MAPE emphasizes individual percentage deviations, SMAPE provides bounded and exchange-symmetric normalization, and WAPE measures aggregate absolute errors relative to observed volume. Their effective application requires careful consideration of zero values, target distributions, aggregation strategies, operational objectives, and complementary evaluation metrics.

평균 절대 백분율 오차(Mean Absolute Percentage Error, MAPE), 대칭 평균 절대 백분율 오차(Symmetric Mean Absolute Percentage Error, SMAPE), 가중 절대 백분율 오차(Weighted Absolute Percentage Error, WAPE)는 회귀 및 예측 모델(Regression and Forecasting Model)에서 널리 사용되는 평가 지표(Evaluation Metric)이다. MAE 및 RMSE와 같은 절대 오차 지표(Absolute Error Metric)와 달리, 이러한 지표는 수치적 기준 크기에 대한 상대적인 예측 편차를 표현하며, 서로 다른 측정 척도에서 성능을 평가할 수 있도록 백분율 기반 해석(Percentage-Based Interpretation)을 제공한다.

백분율 기반 평가(Percentage-Based Evaluation)는 예측 응용 분야에서 제품, 지역, 장비 또는 운영 환경에 따라 목표값의 크기가 상당히 다른 경우에 특히 중요하다. 일일 수요량이 수천 단위인 제품에서는 10단위의 절대 예측 오차가 중요하지 않을 수 있지만, 일일 수요량이 20단위인 제품에서는 허용하기 어려울 수 있다. 상대 오차 지표(Relative Error Metric)는 이러한 차이를 해석하기 위한 프레임워크(Framework)를 제공한다.

평균 절대 백분율 오차(MAPE)는 각각의 관측값 크기로 정규화된 절대 예측 오차(Absolute Prediction Error)의 산술 평균(Arithmetic Mean)을 계산한다. 수학적 공식은 MAPE = (100/n) Σ\|yᵢ − ŷᵢ\|/\|yᵢ\|이며, 여기서 yᵢ는 관측된 목표값(Observed Target Value), ŷᵢ는 예측값(Predicted Value), n은 평가 대상 관측값의 수를 나타낸다. 이러한 일반적인 공식에서는 평가에 사용되는 모든 실제값이 0이 아니어야 한다.

MAPE의 주요 장점은 직관적인 백분율 기반 해석이다. 예를 들어 MAPE가 8%인 예측 모델(Forecasting Model)은 각각의 관측값 크기에 대해 평균적으로 8%의 절대 예측 편차를 생성한다. 이러한 표현 방식은 비즈니스 관리자(Business Manager), 엔지니어(Engineer), 운영 이해관계자(Operational Stakeholder)가 원래 측정 단위나 목표값 척도에 대한 상세한 지식 없이도 예측 성능(Forecasting Performance)을 해석할 수 있도록 한다.

MAPE는 절대적인 크기와 관계없이 평가 대상 개별 관측값의 백분율 오차(Percentage Error)에 동일한 중요도를 부여한다. 따라서 실제값이 10일 때 발생하는 1단위의 오차는 실제값이 1,000일 때 발생하는 100단위의 오차와 동일한 백분율 오차 기여도를 가진다. 이러한 특성은 전체 예측 오차의 크기를 최소화하는 것보다 개별 관측값에 대한 상대적 정확도(Relative Accuracy)가 중요한 경우에 유용하다.

100, 200, 400단위의 세 가지 관측 수요값과 이에 대응하는 90, 220, 360단위의 예측값을 고려해 보자. 각각의 절대 백분율 오차(Absolute Percentage Error)는 10%, 10%, 10%이며, 결과적으로 MAPE는 10%가 된다. 관측값마다 절대 편차(Absolute Deviation)는 서로 다르지만 상대적인 크기는 동일하다. 이는 MAPE가 관측된 목표값에 따라 예측 오차를 정규화(Normalization)하는 방식을 보여준다.

MAPE의 근본적인 한계는 관측된 목표값이 0인 경우에 발생한다. 실제값이 분모(Denominator)에 위치하기 때문에 이러한 관측값에 대해서는 일반적인 수학적 공식이 정의되지 않는다(Undefined). 이러한 한계는 간헐적 수요 예측(Intermittent Demand Forecasting), 장비 고장 예측(Equipment Failure Prediction), 에너지 발전량 예측(Energy Generation Forecasting) 및 0의 관측값이 정상적인 운영 조건을 나타내는 기타 응용 분야에서 특히 문제가 된다.

0에 가까운 관측값(Near-Zero Observed Value)은 작은 절대 예측 오차도 극단적으로 큰 백분율 오차를 생성할 수 있기 때문에 추가적인 어려움을 발생시킨다. 예를 들어 실제값이 1단위일 때 5단위를 예측하면 절대 백분율 오차는 400%가 된다. 이러한 관측값은 집계된 MAPE 점수를 지배할 수 있으며, 평가 데이터셋(Evaluation Dataset)의 나머지 관측값에서 나타나는 만족스러운 예측 성능을 감출 수 있다.

일부 실제 구현(Practical Implementation)에서는 0으로 나누는 문제(Division-by-Zero Problem)를 해결하기 위해 0인 분모를 일반적으로 엡실론(Epsilon, ε)이라고 하는 작은 양의 상수로 대체한다. 이러한 접근 방식은 계산 예외(Computational Exception)를 방지하지만, 극단적으로 큰 수치적 결과를 생성하고 선택된 상수에 대한 평가 민감도(Sensitivity)를 증가시킬 수 있다. 따라서 투명성(Transparency)과 재현성(Reproducibility)을 유지하기 위해 분모 조정 또는 관측값 제외 정책을 명확하게 문서화해야 한다.

MAPE는 서로 다른 실제값 또는 곱셈적으로 역수 관계에 있는 편차를 평가할 때 과대 추정(Overestimation)과 과소 추정(Underestimation) 사이의 비대칭성(Asymmetry)을 나타낸다. 음이 아닌 목표값과 예측값을 사용하는 경우, 관측값을 0으로 과소 추정하면 100%의 오차가 발생하지만, 해당 값을 과대 추정하면 제한 없이 큰 백분율 오차가 발생할 수 있다. 이러한 특성은 모델 선택(Model Selection)에 영향을 미치고 체계적으로 보수적인 예측(Conservative Forecast)을 유도할 수 있다.

MAPE를 단순한 평가 지표가 아닌 학습 목적 함수(Training Objective Function)로 사용하는 경우, 실제값의 크기가 작은 관측값에 더 높은 실질적 중요도가 부여된다. 양수인 목표값에 대해 기대 MAPE(Expected MAPE)를 최소화하는 것은 실제값의 역수(Inverse)를 가중치로 사용하는 절대 오차 목적 함수를 최소화하는 것과 동일하다. 결과적으로 MAPE 최적화(MAPE Optimization)는 특히 목표값 분포에 상당한 변동성이 존재하는 경우 더 낮은 예측값을 선호할 수 있다.

대칭 평균 절대 백분율 오차(SMAPE)는 기존 MAPE와 관련된 일부 한계를 완화하기 위한 대안적 공식(Alternative Formulation)으로 도입되었다. 절대 예측 오차를 관측된 목표값의 크기만으로 정규화하는 대신, SMAPE는 관측값과 예측값의 크기를 모두 분모에 포함한다. 이러한 접근 방식은 개별 편차의 상대적인 기여도를 변화시키고 상한이 존재하는 백분율 기반 평가 지표(Bounded Percentage-Based Evaluation Metric)를 생성한다.

일반적으로 사용되는 수학적 공식은 SMAPE = (100/n) Σ[2\|yᵢ − ŷᵢ\|/(\|yᵢ\| + \|ŷᵢ\|)]이다. 이러한 정의에서 분모가 양수이면 개별 백분율 오차는 0%에서 200% 사이의 범위를 가진다. 0%는 완벽한 예측(Perfect Prediction)을 의미하며, 두 값 중 하나가 0이고 다른 값이 0이 아니거나 관측값과 예측값이 서로 반대되는 부호(Opposite Sign)를 가지는 경우에는 200%의 값이 발생한다.

SMAPE의 대칭적 특성(Symmetric Characteristic)은 주로 관측값과 예측값을 서로 교환하더라도 결과가 변하지 않는 불변성(Invariance)을 의미한다. 예를 들어 실제값이 100이고 예측값이 150인 경우는 실제값이 150이고 예측값이 100인 경우와 동일한 SMAPE 기여도를 생성한다. 기존 MAPE는 정규화 과정이 실제 관측값의 크기에만 의존하기 때문에 서로 다른 결과를 생성한다.

SMAPE는 그 명칭에도 불구하고 고정된 실제값을 중심으로 동일한 절대 크기의 과대 추정과 과소 추정에 반드시 동일한 페널티(Penalty)를 부여하는 것은 아니다. 실제값이 100인 경우, 예측값 80과 120은 각각 약 22.22%와 18.18%의 SMAPE 기여도를 생성한다. 이러한 차이는 예측값의 크기가 분모에 영향을 미치기 때문에 발생하며, 대칭성(Symmetry)의 의미를 신중하게 해석해야 한다는 것을 보여준다.

SMAPE는 실제값이 0에 가까워질 때 기존 MAPE에서 발생하는 무제한적인 오차 증가(Unbounded Error Behavior)를 완화한다. 그러나 이러한 제한된 범위의 표현 방식이 작은 수치적 크기에 대한 민감도를 제거하는 것은 아니다. 관측값과 예측값이 모두 0에 가까운 경우, 상대적으로 작은 절대 편차도 큰 백분율 오차를 생성할 수 있다. 따라서 SMAPE를 0에 가까운 값의 평가 문제에 대한 완전한 해결책으로 간주해서는 안 된다.

관측값과 예측값이 모두 0이면 일반적인 SMAPE 공식은 정의되지 않는 0/0 표현(Zero-over-Zero Expression)을 생성한다. 많은 실제 구현에서는 예측값이 실제값과 정확하게 일치하므로 이러한 관측값의 오차 기여도를 0으로 지정한다. 다른 구현에서는 해당 관측값을 제외하거나 수치 안정화 상수(Numerical Stabilization Constant)를 도입한다. 이러한 선택은 희소하거나 간헐적인 목표값 분포(Sparse or Intermittent Target Distribution)를 포함하는 비교에 상당한 영향을 미칠 수 있다.

학술 문헌(Academic Literature), 예측 경진대회(Forecasting Competition), 소프트웨어 라이브러리(Software Library)에서는 서로 다른 SMAPE 정의가 존재한다. 일부 공식은 계수 2를 생략하여 0%에서 100% 사이의 수치적 범위를 생성하며, 다른 공식은 대안적인 분모 정의(Denominator Convention)를 사용한다. 따라서 신뢰할 수 있는 벤치마킹(Benchmarking)을 위해서는 평가 지표의 명칭에만 의존하지 않고 수학적 공식, 스케일링 계수(Scaling Factor), 0값 처리 정책(Zero-Handling Policy), 집계 절차(Aggregation Procedure)를 명확하게 문서화해야 한다.

가중 절대 백분율 오차(WAPE)는 정규화 이전에 절대 예측 오차를 집계함으로써 백분율 기반 예측 평가에 대한 또 다른 접근 방식을 제공한다. 일반적인 수학적 공식은 WAPE = 100 × Σ\|yᵢ − ŷᵢ\|/Σ\|yᵢ\|이다. 개별 상대 오차를 계산한 후 평균을 구하는 MAPE 및 SMAPE와 달리, WAPE는 관측된 목표값의 전체 크기에 대한 절대 편차의 총크기를 평가한다.

WAPE는 개별 관측값의 상대적 정확도보다 전체 수요량(Demand Volume), 생산량(Production Volume), 에너지 소비량(Energy Consumption), 자원 활용량(Resource Utilization)이 더욱 중요한 응용 분야에서 특히 유용하다. WAPE를 0이 아닌 실제값에 대한 백분율 오차의 가중 집계(Weighted Aggregation)로 해석하면, 규모가 큰 관측값에 자연스럽게 더 높은 실질적 중요도가 부여된다. 이를 통해 평가를 전체적인 운영 요구사항(Aggregate Operational Requirement)과 일치시킬 수 있다.

10, 100, 1,000단위의 세 가지 관측값과 이에 대응하는 5, 90, 950단위의 예측값을 고려해 보자. 각각의 절대 예측 오차는 5, 10, 50단위이다. MAPE는 약 21.67%인 반면, WAPE는 약 5.86%이다. 이러한 차이는 MAPE가 개별적인 상대 편차(Relative Deviation)를 강조하는 반면, WAPE는 예측 오차의 전체적인 크기(Aggregate Error Magnitude)를 반영한다는 것을 보여준다.

WAPE의 중요한 장점은 별도의 분모 조정(Denominator Adjustment) 없이 개별적인 0값 관측(Zero-Valued Observation)을 처리할 수 있다는 것이다. 관측값의 전체 절대 크기가 0보다 크다는 조건에서 실제값이 0인 관측값과 관련된 예측 오차도 분자(Numerator)에 포함된다. 이러한 특성으로 인해 WAPE는 간헐적 또는 희소 관측값(Intermittent or Sparse Observation)을 포함하는 수요 예측 시스템(Demand Forecasting System)에 적합한 평가 지표가 된다.

그러나 평가 데이터셋 또는 모니터링 구간(Monitoring Window) 내의 모든 관측 목표값이 0이면 WAPE는 수학적으로 정의되지 않는다. 또한 전체 관측값의 크기가 극단적으로 작은 경우에는 불안정해질 수 있다. 따라서 평가 프레임워크(Evaluation Framework)는 모든 값이 0인 기간(All-Zero Period), 저수량 그룹(Low-Volume Group), 불충분한 관측 구간(Insufficient Observation Window)을 처리하기 위한 명확한 정책을 수립하면서 예측 실험 간의 의미 있는 비교 가능성을 유지해야 한다.

WAPE는 본질적으로 100%의 상한값(Upper Bound)을 가지지 않는다. 전체 절대 예측 오차가 전체 절대 관측값의 크기를 초과하면 WAPE는 100%보다 큰 값을 생성할 수 있다. 이러한 결과는 집계된 예측 편차가 전체 기준 크기(Reference Magnitude)보다 크다는 것을 의미한다. 분류 정확도(Classification Accuracy)와 달리, WAPE는 정확하게 예측된 관측값의 비율이 아니라 오차 측정값(Error Measure)이다.

WAPE는 흔히 MAPE의 가중 버전(Weighted Version)으로 설명되지만, 실제값에 0이 포함되는 경우 이러한 해석에는 신중한 고려가 필요하다. 모든 실제값이 0이 아닌 경우, WAPE는 관측값의 크기를 가중치로 사용하는 개별 절대 백분율 오차의 평균에 해당한다. 0값 관측이 존재하는 경우에는 개별 백분율 오차가 정의되지 않더라도 해당 관측값의 절대 예측 오차는 여전히 분자에 기여한다.

WAPE와 MAE 사이의 관계는 WAPE = 100 × MAE/Mean(\|y\|)로 표현할 수 있으며, 여기서 Mean(\|y\|)는 관측된 목표값의 평균 절대 크기(Mean Absolute Magnitude)를 나타낸다. 이러한 관계는 WAPE가 데이터셋 수준의 기준 크기(Dataset-Level Reference Magnitude)를 사용하여 집계된 절대 오차를 정규화한다는 것을 보여준다. 따라서 양의 분모를 가지는 고정된 평가 데이터셋에서는 MAE와 WAPE가 동일한 모델 순위(Model Ranking)를 생성한다.

MAPE, SMAPE, WAPE의 선택은 예측 문제(Forecasting Problem)의 목적과 통계적 특성(Statistical Characteristic)에 따라 달라진다. MAPE는 개별 관측값에 대한 상대적 정확도를 강조하고, SMAPE는 실제값과 예측값의 크기를 모두 기반으로 하는 제한된 범위의 정규화(Bounded Normalization)를 도입하며, WAPE는 전체 관측량에 대한 집계된 절대 편차를 강조한다. 이러한 차이로 인해 경쟁하는 예측 모델의 순위가 상당히 달라질 수 있다.

백분율 기반 평가 지표는 관측값과 예측값에 일관된 곱셈적 척도 변환(Multiplicative Rescaling)을 적용하더라도 변하지 않는다. 예를 들어 에너지 소비량의 측정 단위를 킬로와트시(Kilowatt-Hour, kWh)에서 메가와트시(Megawatt-Hour, MWh)로 변환하더라도 이러한 평가 지표는 변화하지 않는다. 그러나 일반적으로 가산 변환(Additive Transformation)에 대해서는 불변성을 가지지 않는다. 따라서 백분율 기반 평가는 의미 있는 영점 기준(Zero Reference)과 해석 가능한 수치적 비율을 가진 물리량에서 가장 의미가 있다.

백분율 기반 평가 지표를 적용할 때 음의 목표값(Negative Target Value)은 특별한 주의를 요구한다. 절대값 분모 공식(Absolute Denominator Formulation)은 수학적으로 음의 관측값을 처리할 수 있지만, 순금융 흐름(Net Financial Flow), 부호가 있는 물리적 측정값(Signed Physical Measurement), 빈번하게 0을 통과하는 변수를 포함하는 응용 분야에서는 계산된 백분율을 해석하기 어려울 수 있다. 이러한 조건에서는 보완적인 절대 오차 지표가 더욱 의미 있는 정보를 제공할 수 있다.

여러 제품, 지리적 지역 또는 장비 범주에 대한 예측 평가에서는 중요한 집계 결정(Aggregation Decision)이 필요하다. 전체 관측값에 대해 전역 WAPE(Global WAPE)를 계산하면 규모가 큰 그룹이 강조되는 반면, 그룹별 WAPE(Group-Specific WAPE)의 평균을 계산하면 각 그룹에 동일한 중요도가 부여된다. 마찬가지로 전체 데이터셋의 개별 백분율 오차를 평균하는 것은 별도로 계산된 그룹 수준 MAPE(Group-Level MAPE)의 평균과 서로 다른 결과를 생성할 수 있다.

시계열 특성(Time Series Characteristic)은 백분율 기반 평가 지표의 해석에 상당한 영향을 미칠 수 있다. 추세(Trend), 계절성(Seasonality), 변화하는 수요 수준, 간헐적 관측값은 평가 과정에서 사용되는 분모의 크기를 변화시킨다. WAPE 값의 감소는 절대 예측 정확도의 향상이 아니라 목표값 규모의 증가로 인해 발생할 수 있다. 따라서 백분율 기반 평가 지표는 절대 오차 및 기저 목표값 분포(Underlying Target Distribution)의 변화와 함께 해석해야 한다.

예측 성능은 서로 다른 예측 지평(Prediction Horizon)에 대해서도 개별적으로 평가해야 한다. 목표값의 크기와 예측 불확실성(Predictive Uncertainty)이 시간에 따라 변화하기 때문에 단기 예측(Short-Term Forecasting)과 장기 예측(Long-Term Forecasting)은 서로 다른 상대 오차 특성을 나타낼 수 있다. 예측 지평별 MAPE, SMAPE, WAPE는 모든 미래 예측 구간에 걸쳐 계산된 단일 집계 백분율보다 예측 능력(Forecasting Capability)에 관한 더욱 상세한 정보를 제공한다.

신뢰할 수 있는 벤치마킹을 위해서는 시간적 순서(Chronological Ordering)를 유지하고 정보 누출(Information Leakage)을 방지하는 시계열 백테스팅(Time Series Backtesting) 절차가 필요하다. 이동 윈도우(Rolling Window)와 확장 윈도우(Expanding Window) 평가 전략은 여러 과거 예측 기준 시점(Historical Forecast Origin)에 걸쳐 백분율 기반 평가 지표를 계산할 수 있도록 한다. 비교 가능하고 재현 가능한 평가 결과를 얻기 위해서는 일관된 예측 지평, 관측값 정렬(Observation Alignment), 분모 처리 정책(Denominator Policy), 집계 방법(Aggregation Method)이 필수적이다.

백분율 기반 평가 지표는 절대 편차를 집계하기 때문에 체계적인 방향성 예측 편향(Systematic Directional Prediction Bias)을 직접적으로 나타내지 않는다. 수요를 지속적으로 과소 추정하는 예측 모델은 동일한 절대 크기만큼 지속적으로 과대 추정하는 다른 모델과 동일한 WAPE를 달성할 수 있다. 따라서 방향성 오차(Directional Error)가 중요한 운영상 결과를 초래하는 경우에는 부호 기반 예측 편향 지표(Signed Forecast Bias Metric)와 잔차 분석(Residual Analysis)을 백분율 기반 평가와 함께 사용해야 한다.

실제 운영 예측 시스템(Production Forecasting System)에서 MAPE, SMAPE, WAPE는 사전에 정의된 평가 구간(Evaluation Window)에 걸친 지속적인 성능 모니터링(Continuous Performance Monitoring)을 지원할 수 있다. 이러한 평가 지표의 변화는 예측 정확도 저하, 수요 패턴(Demand Pattern)의 변화, 새롭게 발생하는 이상치(Outlier), 목표값 크기의 변화를 나타낼 수 있다. 정확한 진단을 지원하기 위해 모니터링 시스템은 분모 통계량(Denominator Statistics), 0값 발생 빈도(Zero-Value Frequency), 절대 오차, 하위 그룹 성능(Subgroup Performance)을 추가적으로 추적해야 한다.

궁극적으로 MAPE, SMAPE, WAPE는 상대적 회귀 및 예측 정확도(Relative Regression and Forecasting Accuracy)에 대한 상호 보완적인 관점을 제공한다. MAPE는 개별 백분율 편차를 강조하고, SMAPE는 제한된 범위와 값 교환에 대한 대칭성을 가지는 정규화(Exchange-Symmetric Normalization)를 제공하며, WAPE는 전체 관측량에 대한 집계된 절대 오차를 측정한다. 이러한 지표를 효과적으로 적용하기 위해서는 0값, 목표값 분포, 집계 전략(Aggregation Strategy), 운영 목적(Operational Objective), 보완적 평가 지표(Complementary Evaluation Metric)를 신중하게 고려해야 한다.

## 03.04 Quantile Loss and Pinball Loss [w/Code]

![](images/image8.png){width="7.268055555555556in" height="7.268055555555556in"}

Quantile Loss, commonly known as Pinball Loss, is a fundamental evaluation metric and optimization objective used in quantile regression and probabilistic forecasting. Unlike conventional regression metrics that evaluate predictions of central tendencies, Quantile Loss assesses the accuracy of predictions associated with specific quantiles of a conditional target distribution. It provides a mathematical framework for evaluating asymmetric prediction errors and predictive uncertainty.

Traditional regression models typically estimate a single numerical value representing the conditional mean or median of a target variable. Although such point predictions are useful in many applications, they provide limited information about the distribution of possible outcomes. Quantile regression extends conventional regression by estimating multiple conditional quantiles, enabling models to represent different levels of uncertainty and support risk-sensitive decision-making.

A quantile represents a numerical threshold below which a specified proportion of observations is expected to occur. For example, the 0.50 quantile corresponds to the median, while the 0.90 quantile represents a threshold below which approximately 90 percent of observations are expected to fall. Conditional quantiles extend this concept by describing the distribution of a target variable given particular input features or available historical information.

Quantile regression estimates conditional quantiles directly rather than assuming that the entire target distribution follows a predefined probability distribution. This characteristic makes quantile regression particularly valuable when target distributions are asymmetric, exhibit changing variance, or contain complex statistical dependencies. Multiple quantile predictions can collectively describe the range and structure of plausible future outcomes.

The mathematical foundation of Quantile Loss is an asymmetric penalty applied to prediction errors. For a selected quantile level τ, where τ lies between zero and one, the prediction error is defined as e = y − ŷτ. Here, y represents the observed target value, while ŷτ represents the predicted conditional quantile. The sign of the prediction error determines which penalty coefficient is applied during loss calculation.

The conventional mathematical formulation of Pinball Loss is Lτ(y, ŷτ) = max[τ(y − ŷτ), (τ − 1)(y − ŷτ)]. When the observed value exceeds the predicted quantile, the loss becomes τ(y − ŷτ). When the predicted quantile exceeds the observed value, the loss becomes (1 − τ)(ŷτ − y). Both expressions produce nonnegative loss values, with zero loss occurring when the prediction exactly matches the observation.

The term Pinball Loss originates from the asymmetric, piecewise-linear shape of the loss function. The function consists of two linear segments that meet at zero prediction error, with their slopes determined by the selected quantile level. Unlike squared error functions, which increase quadratically with prediction deviation, Pinball Loss increases linearly while assigning different penalties to positive and negative prediction errors.

The quantile level determines the relative importance of underestimation and overestimation. For a quantile level of 0.90, underestimation receives a penalty coefficient of 0.90, while overestimation receives a coefficient of 0.10. Consequently, underestimating an observed value is penalized nine times more heavily than overestimating it by the same absolute magnitude, encouraging predictions toward the upper region of the conditional distribution.

Conversely, a quantile level of 0.10 assigns a penalty coefficient of 0.10 to underestimation and 0.90 to overestimation. This configuration encourages predictions toward the lower region of the conditional target distribution. Lower quantile predictions are particularly useful when decision-making requires conservative estimates of minimum expected production, available resources, system capacity, or other uncertain numerical outcomes.

Consider an observed target value of 100 units and a predicted 0.90 quantile of 80 units. The prediction error is 20 units, resulting in a Pinball Loss of 0.90 × 20 = 18. If the predicted quantile is instead 120 units, the loss becomes 0.10 × 20 = 2. Although both predictions have identical absolute deviations, their loss values differ substantially because the selected quantile emphasizes the consequences of underestimation.

When the quantile level is set to 0.50, Pinball Loss assigns equal penalties to positive and negative prediction errors. Under the conventional formulation, the resulting loss is equivalent to one-half of the absolute prediction error. Consequently, minimizing the expected Pinball Loss at the 0.50 quantile produces the same optimal predictions as minimizing expected absolute error, namely the conditional median of the target distribution.

The statistical foundation of Quantile Loss is its consistency as a scoring function for conditional quantiles. Under appropriate integrability conditions, minimizing expected Pinball Loss at quantile level τ produces a τ-quantile of the conditional target distribution. This property establishes a direct relationship between the optimization objective and the statistical quantity that a quantile regression model is intended to estimate.

Unlike Mean Squared Error, which targets the conditional mean, Quantile Loss allows practitioners to select the desired location within the conditional distribution. This flexibility is particularly important when the conditional mean does not adequately represent operational requirements. For asymmetric distributions, the mean, median, and upper quantiles may differ substantially, leading to different decisions regarding resource allocation and risk management.

Quantile Loss is closely related to asymmetric operational cost functions. In inventory management, for example, underestimating demand may result in stock shortages and lost sales, while overestimating demand may increase storage and holding costs. When these consequences differ significantly, symmetric error metrics may not accurately reflect business objectives. Quantile-based evaluation provides a framework for incorporating such asymmetric consequences.

The appropriate quantile level can be determined from the relative costs of underestimation and overestimation under a linear asymmetric cost model. If Cu represents the cost per unit of underestimation and Co represents the cost per unit of overestimation, the optimal quantile level is τ = Cu/(Cu + Co). Higher underestimation costs therefore lead to higher target quantiles, while higher overestimation costs favor lower target quantiles.

For example, suppose that underestimating demand incurs a cost of nine monetary units per missing product, while overestimating demand incurs a cost of one monetary unit per excess product. The corresponding optimal quantile level is 0.90. A forecasting model optimized for this quantile provides a decision-oriented prediction that reflects the relative economic consequences of inventory shortages and excess inventory.

Quantile Loss is widely used in probabilistic time series forecasting because future observations are inherently uncertain. Instead of generating only a single expected demand or production value, forecasting models can estimate multiple quantiles for each future time step. These predictions provide information about central tendencies, lower-bound scenarios, and upper-bound scenarios, supporting operational planning under uncertain future conditions.

A common probabilistic forecasting configuration includes predictions for the 0.10, 0.50, and 0.90 quantiles. The median prediction represents a central estimate, while the lower and upper quantiles define a central prediction interval with nominal coverage of 80 percent. Additional quantile levels can provide a more detailed representation of the conditional distribution and support decisions requiring different levels of risk tolerance.

When evaluating multiple quantile predictions, Pinball Loss is generally calculated separately for each quantile level and subsequently aggregated across observations. The mean Quantile Loss for a selected level is expressed as QLτ = (1/n) ΣLτ(yᵢ, ŷᵢ,τ), where n represents the number of evaluated observations. Lower values indicate better quantile prediction performance when the evaluation dataset and quantile level remain consistent.

Multi-quantile evaluation can aggregate individual quantile losses using uniform or application-specific weights. Uniform weighting assigns equal importance to all selected quantile levels, while customized weighting emphasizes quantiles associated with important operational risks. The resulting aggregate metric should explicitly document the evaluated quantile levels, weighting strategy, and aggregation procedure to ensure meaningful model comparisons.

Evaluating Pinball Loss across a dense range of quantile levels also provides a connection to the Continuous Ranked Probability Score, commonly abbreviated as CRPS. For a predictive distribution with a finite first moment, CRPS can be expressed as twice the integral of Pinball Loss over quantile levels between zero and one. Averaging appropriately scaled quantile losses can therefore approximate a comprehensive probabilistic forecasting score.

Quantile Loss measures predictive quality but should be complemented by calibration analysis. A well-calibrated 0.90 quantile should contain approximately 90 percent of observed outcomes at or below its predicted threshold when the conditional distribution is continuous. Empirical quantile coverage measures the observed frequency of such events, providing information about whether predicted quantiles correspond to their intended probability levels.

Calibration alone does not guarantee high-quality quantile predictions. A model may achieve satisfactory aggregate coverage while producing excessively conservative predictions or failing to represent uncertainty across different operating conditions. Pinball Loss complements calibration metrics by penalizing the magnitude of prediction deviations, encouraging quantile estimates that are both statistically meaningful and appropriately positioned relative to observed outcomes.

Quantile crossing represents an important challenge when multiple conditional quantiles are estimated independently. By definition, a lower quantile should not exceed a higher quantile for the same input conditions. However, independently trained regression models may produce inconsistent predictions in which the estimated 0.10 quantile exceeds the estimated 0.50 quantile, violating the expected ordering of the conditional distribution.

Several approaches can address quantile crossing, including joint multi-quantile training, monotonicity constraints, specialized neural network architectures, and post-processing procedures that enforce nondecreasing quantile predictions. Evaluation frameworks should monitor both Quantile Loss and the frequency or magnitude of quantile crossing because low individual loss values do not necessarily guarantee a coherent probabilistic prediction structure.

Quantile Loss is differentiable with respect to predicted values except at zero prediction error, where its two linear segments intersect. Nevertheless, subgradient-based optimization enables its effective application in modern machine learning systems. Gradient boosting algorithms, linear quantile regression, and neural networks can employ Pinball Loss as a training objective to estimate conditional quantiles directly from observed data.

Compared with squared error objectives, Pinball Loss exhibits relatively limited sensitivity to extreme residual magnitudes because its penalties increase linearly rather than quadratically. However, estimating extreme quantiles remains statistically challenging because relatively few observations provide direct information about distribution tails. Reliable upper and lower quantile estimation therefore requires sufficient representative data and appropriate model regularization.

Extreme quantile predictions, such as the 0.01 or 0.99 quantile, are particularly relevant in applications involving safety margins, financial risk, infrastructure capacity, and rare operational events. These predictions can provide valuable information about unlikely but consequential outcomes. However, low Pinball Loss alone cannot establish reliable tail estimation when evaluation datasets contain insufficient observations of extreme conditions.

Quantile regression is especially useful when prediction uncertainty varies across different input conditions, a statistical characteristic known as heteroscedasticity. For example, industrial demand may exhibit relatively narrow uncertainty during stable operating periods and substantially wider uncertainty during peak production. Conditional quantile predictions can adapt to these changing uncertainty patterns without requiring a constant error variance assumption.

Like MAE, conventional Pinball Loss retains the original measurement units of the target variable. Consequently, its numerical magnitude depends on the target scale, limiting direct comparisons across differently scaled forecasting problems. Normalized Quantile Loss can address this limitation by dividing aggregated quantile losses by an explicitly defined reference magnitude, such as total absolute observed demand, provided that the denominator is positive.

Different software libraries and forecasting benchmarks may apply different scaling conventions when reporting Quantile Loss. Some implementations multiply the conventional loss by two so that the median quantile loss corresponds directly to MAE. Others normalize losses using observed target magnitudes or baseline forecasting performance. These conventions must be documented because numerical scores obtained under different definitions are not directly comparable.

Time series evaluation using Quantile Loss must preserve the chronological relationship between historical information and future observations. Rolling-window and expanding-window backtesting enable practitioners to evaluate quantile predictions across multiple forecast origins. Each prediction must be generated using only information available at the corresponding forecast origin to prevent information leakage and obtain realistic probabilistic forecasting performance estimates.

Forecasting uncertainty generally changes across prediction horizons, making horizon-specific Quantile Loss particularly informative. Short-term quantile predictions may provide narrow and accurate uncertainty estimates, while longer-term predictions may require substantially wider distributions. Evaluating each quantile level across different forecasting horizons helps identify whether a model adequately represents uncertainty throughout the operational planning period.

In production environments, continuous monitoring of Quantile Loss can help identify changes in probabilistic forecasting performance. Increasing losses, deteriorating empirical coverage, and frequent quantile crossing may indicate distribution shifts, model degradation, or changing uncertainty characteristics. Monitoring should distinguish performance across quantile levels, prediction horizons, target magnitudes, and operational subgroups to support reliable diagnosis.

Ultimately, Quantile Loss and Pinball Loss establish a mathematical foundation for evaluating conditional quantile predictions and uncertainty-aware regression models. Their asymmetric penalty structure enables forecasting objectives to reflect unequal operational consequences while supporting probabilistic prediction and risk-sensitive decision-making. Combined with calibration analysis, prediction interval evaluation, and reliable validation protocols, these metrics support comprehensive forecasting assessment.

분위수 손실(Quantile Loss)은 일반적으로 핀볼 손실(Pinball Loss)이라고도 하며, 분위수 회귀(Quantile Regression)와 확률적 예측(Probabilistic Forecasting)에서 사용되는 기본적인 평가 지표(Evaluation Metric)이자 최적화 목적 함수(Optimization Objective Function)이다. 중심 경향성(Central Tendency)에 대한 예측을 평가하는 기존 회귀 지표와 달리, 분위수 손실은 조건부 목표값 분포(Conditional Target Distribution)의 특정 분위수에 해당하는 예측값의 정확도를 평가한다. 이는 비대칭 예측 오차(Asymmetric Prediction Error)와 예측 불확실성(Predictive Uncertainty)을 평가하기 위한 수학적 프레임워크를 제공한다.

기존 회귀 모델(Regression Model)은 일반적으로 목표 변수(Target Variable)의 조건부 평균(Conditional Mean) 또는 조건부 중앙값(Conditional Median)을 나타내는 단일 수치값을 추정한다. 이러한 점 예측(Point Prediction)은 많은 응용 분야에서 유용하지만, 발생 가능한 결과의 분포에 관한 제한적인 정보만을 제공한다. 분위수 회귀는 여러 조건부 분위수(Conditional Quantile)를 추정함으로써 기존 회귀를 확장하며, 모델이 서로 다른 수준의 불확실성을 표현하고 위험 민감형 의사결정(Risk-Sensitive Decision-Making)을 지원할 수 있도록 한다.

분위수(Quantile)는 지정된 비율의 관측값이 그 이하에 위치할 것으로 예상되는 수치적 임계값(Numerical Threshold)을 나타낸다. 예를 들어 0.50 분위수는 중앙값(Median)에 해당하며, 0.90 분위수는 전체 관측값의 약 90%가 그 이하에 위치할 것으로 예상되는 임계값을 나타낸다. 조건부 분위수는 특정 입력 특성(Input Feature) 또는 이용 가능한 과거 정보(Historical Information)가 주어진 상황에서 목표 변수의 분포를 설명함으로써 이러한 개념을 확장한다.

분위수 회귀는 전체 목표값 분포가 사전에 정의된 확률 분포(Probability Distribution)를 따른다고 가정하는 대신 조건부 분위수를 직접적으로 추정한다. 이러한 특성으로 인해 분위수 회귀는 목표값 분포가 비대칭적이거나 변화하는 분산(Changing Variance)을 나타내거나 복잡한 통계적 의존성(Statistical Dependency)을 포함하는 경우에 특히 유용하다. 여러 분위수 예측값(Quantile Prediction)은 발생 가능한 미래 결과의 범위와 구조를 종합적으로 설명할 수 있다.

분위수 손실의 수학적 기초는 예측 오차에 적용되는 비대칭 페널티(Asymmetric Penalty)이다. 0과 1 사이에 위치하는 선택된 분위수 수준(Quantile Level) τ에 대해 예측 오차는 e = y − ŷτ로 정의된다. 여기서 y는 관측된 목표값(Observed Target Value)을 나타내며, ŷτ는 예측된 조건부 분위수(Predicted Conditional Quantile)를 나타낸다. 예측 오차의 부호는 손실 계산 과정에서 어떤 페널티 계수(Penalty Coefficient)가 적용되는지를 결정한다.

핀볼 손실의 일반적인 수학적 공식은 Lτ(y, ŷτ) = max[τ(y − ŷτ), (τ − 1)(y − ŷτ)]이다. 관측값이 예측된 분위수보다 크면 손실은 τ(y − ŷτ)가 된다. 예측된 분위수가 관측값보다 크면 손실은 (1 − τ)(ŷτ − y)가 된다. 두 표현식 모두 음이 아닌 손실값(Nonnegative Loss Value)을 생성하며, 예측값이 관측값과 정확하게 일치하는 경우에는 손실값이 0이 된다.

핀볼 손실이라는 명칭은 손실 함수(Loss Function)의 비대칭적이고 구간별 선형적인 형태(Piecewise-Linear Shape)에서 유래한다. 이 함수는 예측 오차가 0인 지점에서 만나는 두 개의 선형 구간(Linear Segment)으로 구성되며, 각각의 기울기(Slope)는 선택된 분위수 수준에 의해 결정된다. 예측 편차에 따라 이차적으로 증가하는 제곱 오차 함수(Squared Error Function)와 달리, 핀볼 손실은 선형적으로 증가하면서 양의 예측 오차와 음의 예측 오차에 서로 다른 페널티를 부여한다.

분위수 수준은 과소 추정(Underestimation)과 과대 추정(Overestimation)의 상대적 중요도를 결정한다. 분위수 수준이 0.90인 경우, 과소 추정에는 0.90의 페널티 계수가 부여되고 과대 추정에는 0.10의 페널티 계수가 부여된다. 결과적으로 관측값을 과소 추정하는 경우에는 동일한 절대 크기만큼 과대 추정하는 경우보다 9배 높은 페널티가 적용되며, 이는 예측값이 조건부 분포의 상위 영역(Upper Region)을 향하도록 유도한다.

반대로 분위수 수준이 0.10인 경우에는 과소 추정에 0.10의 페널티 계수가 부여되고 과대 추정에 0.90의 페널티 계수가 부여된다. 이러한 구성은 예측값이 조건부 목표값 분포의 하위 영역(Lower Region)을 향하도록 유도한다. 하위 분위수 예측(Lower Quantile Prediction)은 최소 예상 생산량(Minimum Expected Production), 가용 자원(Available Resource), 시스템 용량(System Capacity) 또는 기타 불확실한 수치적 결과에 대한 보수적 추정(Conservative Estimation)이 필요한 의사결정에서 특히 유용하다.

관측된 목표값이 100단위이고 예측된 0.90 분위수가 80단위인 경우를 고려해 보자. 예측 오차는 20단위이며, 핀볼 손실은 0.90 × 20 = 18이 된다. 반대로 예측된 분위수가 120단위이면 손실은 0.10 × 20 = 2가 된다. 두 예측값은 동일한 절대 편차(Absolute Deviation)를 가지지만, 선택된 분위수가 과소 추정의 결과를 더욱 강조하기 때문에 손실값은 상당한 차이를 나타낸다.

분위수 수준을 0.50으로 설정하면 핀볼 손실은 양의 예측 오차와 음의 예측 오차에 동일한 페널티를 부여한다. 일반적인 공식에서 계산된 손실은 절대 예측 오차(Absolute Prediction Error)의 절반과 동일하다. 따라서 0.50 분위수에서 기대 핀볼 손실(Expected Pinball Loss)을 최소화하는 것은 기대 절대 오차(Expected Absolute Error)를 최소화하는 것과 동일한 최적 예측값을 생성하며, 이는 목표값 분포의 조건부 중앙값에 해당한다.

분위수 손실의 통계적 기초는 조건부 분위수에 대한 점수 함수(Scoring Function)로서의 일관성(Consistency)에 있다. 적절한 적분 가능성 조건(Integrability Condition)에서 분위수 수준 τ에 대한 기대 핀볼 손실을 최소화하면 조건부 목표값 분포의 τ 분위수를 얻을 수 있다. 이러한 특성은 최적화 목적 함수와 분위수 회귀 모델이 추정하고자 하는 통계적 수량(Statistical Quantity) 사이의 직접적인 관계를 확립한다.

조건부 평균을 목표로 하는 평균 제곱 오차(Mean Squared Error, MSE)와 달리, 분위수 손실은 실무자가 조건부 분포 내에서 원하는 위치를 선택할 수 있도록 한다. 이러한 유연성(Flexibility)은 조건부 평균이 운영 요구사항(Operational Requirement)을 충분히 표현하지 못하는 경우에 특히 중요하다. 비대칭 분포(Asymmetric Distribution)에서는 평균, 중앙값, 상위 분위수 사이에 상당한 차이가 발생할 수 있으며, 이는 자원 할당(Resource Allocation)과 위험 관리(Risk Management)에 관한 서로 다른 의사결정으로 이어진다.

분위수 손실은 비대칭 운영 비용 함수(Asymmetric Operational Cost Function)와 밀접하게 관련되어 있다. 예를 들어 재고 관리(Inventory Management)에서 수요를 과소 추정하면 재고 부족(Stock Shortage)과 판매 기회 손실(Lost Sales)이 발생할 수 있으며, 수요를 과대 추정하면 보관 및 재고 유지 비용(Holding Cost)이 증가할 수 있다. 이러한 결과가 상당히 다른 경우 대칭 오차 지표(Symmetric Error Metric)는 비즈니스 목적을 정확하게 반영하지 못할 수 있다. 분위수 기반 평가(Quantile-Based Evaluation)는 이러한 비대칭적 결과를 반영하기 위한 프레임워크를 제공한다.

적절한 분위수 수준은 선형 비대칭 비용 모델(Linear Asymmetric Cost Model)에서 과소 추정과 과대 추정의 상대적 비용을 기반으로 결정할 수 있다. Cu가 단위당 과소 추정 비용(Underestimation Cost)을 나타내고 Co가 단위당 과대 추정 비용(Overestimation Cost)을 나타내면, 최적 분위수 수준(Optimal Quantile Level)은 τ = Cu/(Cu + Co)이다. 따라서 과소 추정 비용이 높을수록 높은 목표 분위수가 선택되며, 과대 추정 비용이 높을수록 낮은 목표 분위수가 선호된다.

예를 들어 수요를 과소 추정하면 부족한 제품당 9화폐 단위의 비용이 발생하고, 수요를 과대 추정하면 초과 제품당 1화폐 단위의 비용이 발생한다고 가정해 보자. 이에 대응하는 최적 분위수 수준은 0.90이다. 이러한 분위수에 최적화된 예측 모델(Forecasting Model)은 재고 부족과 초과 재고(Excess Inventory)의 상대적인 경제적 결과를 반영하는 의사결정 중심 예측(Decision-Oriented Prediction)을 제공한다.

분위수 손실은 미래 관측값이 본질적으로 불확실하기 때문에 확률적 시계열 예측(Probabilistic Time Series Forecasting)에서 널리 사용된다. 단일 예상 수요량 또는 생산량만을 생성하는 대신, 예측 모델은 각각의 미래 시간 단계(Future Time Step)에 대해 여러 분위수를 추정할 수 있다. 이러한 예측값은 중심 경향성, 하한 시나리오(Lower-Bound Scenario), 상한 시나리오(Upper-Bound Scenario)에 관한 정보를 제공하여 불확실한 미래 조건에서의 운영 계획(Operational Planning)을 지원한다.

일반적인 확률적 예측 구성(Probabilistic Forecasting Configuration)에는 0.10, 0.50, 0.90 분위수에 대한 예측이 포함된다. 중앙값 예측(Median Prediction)은 중심 추정값(Central Estimate)을 나타내며, 하위 분위수와 상위 분위수는 명목 포함률(Nominal Coverage)이 80%인 중앙 예측 구간(Central Prediction Interval)을 정의한다. 추가적인 분위수 수준은 조건부 분포에 대한 더욱 상세한 표현을 제공하고 서로 다른 위험 허용 수준(Risk Tolerance Level)을 요구하는 의사결정을 지원할 수 있다.

여러 분위수 예측값을 평가할 때 핀볼 손실은 일반적으로 각 분위수 수준에 대해 개별적으로 계산된 후 전체 관측값에 걸쳐 집계된다. 선택된 분위수 수준에 대한 평균 분위수 손실(Mean Quantile Loss)은 QLτ = (1/n) ΣLτ(yᵢ, ŷᵢ,τ)로 표현되며, 여기서 n은 평가 대상 관측값의 수를 나타낸다. 평가 데이터셋(Evaluation Dataset)과 분위수 수준이 일관되게 유지되는 경우, 낮은 손실값은 더욱 우수한 분위수 예측 성능(Quantile Prediction Performance)을 나타낸다.

다중 분위수 평가(Multi-Quantile Evaluation)는 균등 가중치(Uniform Weight) 또는 응용 분야별 가중치(Application-Specific Weight)를 사용하여 개별 분위수 손실을 집계할 수 있다. 균등 가중치는 선택된 모든 분위수 수준에 동일한 중요도를 부여하는 반면, 사용자 정의 가중치(Customized Weight)는 중요한 운영 위험(Operational Risk)과 관련된 분위수를 강조한다. 의미 있는 모델 비교를 보장하기 위해 집계된 평가 지표에는 평가 대상 분위수 수준, 가중치 전략(Weighting Strategy), 집계 절차(Aggregation Procedure)를 명확하게 문서화해야 한다.

조밀한 범위의 분위수 수준에 걸쳐 핀볼 손실을 평가하는 것은 연속 순위 확률 점수(Continuous Ranked Probability Score, CRPS)와도 관련된다. 유한한 1차 적률(Finite First Moment)을 가지는 예측 분포(Predictive Distribution)에 대해 CRPS는 0과 1 사이의 분위수 수준에 걸친 핀볼 손실 적분값의 두 배로 표현할 수 있다. 따라서 적절하게 스케일링된 분위수 손실의 평균을 계산하면 종합적인 확률적 예측 점수(Probabilistic Forecasting Score)를 근사할 수 있다.

분위수 손실은 예측 품질(Predictive Quality)을 측정하지만 보정 분석(Calibration Analysis)을 통해 보완해야 한다. 조건부 분포가 연속적인 경우, 적절하게 보정된 0.90 분위수는 관측 결과의 약 90%가 예측된 임계값 이하에 위치하도록 해야 한다. 경험적 분위수 포함률(Empirical Quantile Coverage)은 이러한 사건의 관측 빈도를 측정하며, 예측된 분위수가 의도된 확률 수준(Probability Level)에 대응하는지에 관한 정보를 제공한다.

보정(Calibration)만으로는 높은 품질의 분위수 예측을 보장할 수 없다. 모델은 만족스러운 전체 포함률(Aggregate Coverage)을 달성하면서도 지나치게 보수적인 예측값을 생성하거나 서로 다른 운영 조건에서 불확실성을 적절하게 표현하지 못할 수 있다. 핀볼 손실은 예측 편차의 크기에 페널티를 부여함으로써 보정 지표(Calibration Metric)를 보완하며, 분위수 추정값이 통계적으로 의미 있으면서도 관측 결과에 대해 적절한 위치를 가지도록 유도한다.

분위수 교차(Quantile Crossing)는 여러 조건부 분위수를 독립적으로 추정할 때 발생하는 중요한 문제이다. 정의에 따르면 동일한 입력 조건(Input Condition)에서 하위 분위수는 상위 분위수를 초과해서는 안 된다. 그러나 독립적으로 학습된 회귀 모델은 추정된 0.10 분위수가 추정된 0.50 분위수보다 높은 비일관적 예측값(Inconsistent Prediction)을 생성할 수 있으며, 이는 조건부 분포의 예상 순서(Expected Ordering)를 위반한다.

분위수 교차를 해결하기 위한 여러 접근 방식에는 공동 다중 분위수 학습(Joint Multi-Quantile Training), 단조성 제약 조건(Monotonicity Constraint), 특수 신경망 아키텍처(Specialized Neural Network Architecture), 비감소 분위수 예측(Nondecreasing Quantile Prediction)을 강제하는 후처리 절차(Post-Processing Procedure)가 포함된다. 낮은 개별 손실값이 반드시 일관된 확률적 예측 구조를 보장하는 것은 아니므로, 평가 프레임워크는 분위수 손실뿐만 아니라 분위수 교차의 발생 빈도와 크기도 모니터링해야 한다.

분위수 손실은 두 선형 구간이 교차하는 예측 오차 0의 지점을 제외하면 예측값에 대해 미분 가능(Differentiable)하다. 그럼에도 불구하고 부분경사 기반 최적화(Subgradient-Based Optimization)를 통해 현대 머신러닝 시스템(Machine Learning System)에 효과적으로 적용할 수 있다. 경사 부스팅 알고리즘(Gradient Boosting Algorithm), 선형 분위수 회귀(Linear Quantile Regression), 신경망(Neural Network)은 관측된 데이터로부터 조건부 분위수를 직접 추정하기 위한 학습 목적 함수로 핀볼 손실을 사용할 수 있다.

제곱 오차 목적 함수(Squared Error Objective Function)와 비교하면 핀볼 손실은 페널티가 이차적이 아닌 선형적으로 증가하기 때문에 극단적인 잔차 크기(Extreme Residual Magnitude)에 대해 상대적으로 제한된 민감도(Sensitivity)를 나타낸다. 그러나 상대적으로 적은 수의 관측값만이 분포의 꼬리 영역(Distribution Tail)에 관한 직접적인 정보를 제공하기 때문에 극단 분위수(Extreme Quantile)의 추정은 여전히 통계적으로 어렵다. 따라서 신뢰할 수 있는 상위 및 하위 분위수 추정을 위해서는 충분한 대표성 있는 데이터(Representative Data)와 적절한 모델 정규화(Model Regularization)가 필요하다.

0.01 또는 0.99 분위수와 같은 극단 분위수 예측(Extreme Quantile Prediction)은 안전 여유(Safety Margin), 금융 위험(Financial Risk), 인프라 용량(Infrastructure Capacity), 희귀 운영 사건(Rare Operational Event)을 포함하는 응용 분야에서 특히 중요하다. 이러한 예측값은 발생 가능성이 낮지만 상당한 결과를 초래하는 사건에 관한 유용한 정보를 제공할 수 있다. 그러나 평가 데이터셋에 극단적인 조건에 대한 관측값이 충분하지 않은 경우, 낮은 핀볼 손실만으로는 신뢰할 수 있는 꼬리 영역 추정(Tail Estimation)을 확립할 수 없다.

분위수 회귀는 예측 불확실성이 서로 다른 입력 조건에 따라 변화하는 경우에 특히 유용하며, 이러한 통계적 특성을 이분산성(Heteroscedasticity)이라고 한다. 예를 들어 산업 수요(Industrial Demand)는 안정적인 운영 기간에는 상대적으로 좁은 불확실성 범위를 나타내지만, 최대 생산 기간에는 상당히 넓은 불확실성 범위를 나타낼 수 있다. 조건부 분위수 예측은 일정한 오차 분산 가정(Constant Error Variance Assumption)을 요구하지 않으면서 이러한 변화하는 불확실성 패턴(Uncertainty Pattern)에 적응할 수 있다.

MAE와 마찬가지로 일반적인 핀볼 손실은 목표 변수의 원래 측정 단위(Original Measurement Unit)를 유지한다. 결과적으로 수치적 크기는 목표값 척도(Target Scale)에 의존하며, 서로 다른 척도를 가진 예측 문제 사이의 직접적인 비교가 제한된다. 정규화된 분위수 손실(Normalized Quantile Loss)은 분모가 양수라는 조건에서 전체 절대 관측 수요량(Total Absolute Observed Demand)과 같이 명확하게 정의된 기준 크기로 집계된 분위수 손실을 나누어 이러한 한계를 완화할 수 있다.

서로 다른 소프트웨어 라이브러리(Software Library)와 예측 벤치마크(Forecasting Benchmark)는 분위수 손실을 보고할 때 서로 다른 스케일링 규칙(Scaling Convention)을 적용할 수 있다. 일부 구현에서는 중앙값 분위수 손실이 MAE와 직접적으로 일치하도록 일반적인 손실값에 2를 곱한다. 다른 구현에서는 관측된 목표값의 크기 또는 기준 예측 성능(Baseline Forecasting Performance)을 사용하여 손실을 정규화한다. 서로 다른 정의에서 얻어진 수치적 점수는 직접적으로 비교할 수 없으므로 이러한 규칙을 문서화해야 한다.

분위수 손실을 사용하는 시계열 평가(Time Series Evaluation)는 과거 정보와 미래 관측값 사이의 시간적 관계(Chronological Relationship)를 유지해야 한다. 이동 윈도우(Rolling Window)와 확장 윈도우(Expanding Window) 백테스팅(Backtesting)은 실무자가 여러 예측 기준 시점(Forecast Origin)에 걸쳐 분위수 예측을 평가할 수 있도록 한다. 정보 누출(Information Leakage)을 방지하고 현실적인 확률적 예측 성능 추정치를 얻기 위해 각 예측값은 해당 예측 기준 시점에서 이용할 수 있었던 정보만을 사용하여 생성해야 한다.

예측 불확실성(Forecasting Uncertainty)은 일반적으로 예측 지평(Prediction Horizon)에 따라 변화하므로 예측 지평별 분위수 손실(Horizon-Specific Quantile Loss)은 특히 유용한 정보를 제공한다. 단기 분위수 예측(Short-Term Quantile Prediction)은 좁고 정확한 불확실성 추정값을 제공할 수 있지만, 장기 예측(Long-Term Prediction)은 상당히 넓은 분포를 요구할 수 있다. 서로 다른 예측 지평에 걸쳐 각 분위수 수준을 평가하면 모델이 전체 운영 계획 기간(Operational Planning Period)의 불확실성을 적절하게 표현하는지를 식별할 수 있다.

실제 운영 환경(Production Environment)에서 분위수 손실에 대한 지속적인 모니터링(Continuous Monitoring)은 확률적 예측 성능의 변화를 식별하는 데 도움을 줄 수 있다. 손실값의 증가, 경험적 포함률(Empirical Coverage)의 저하, 빈번한 분위수 교차는 분포 이동(Distribution Shift), 모델 성능 저하(Model Degradation), 불확실성 특성(Uncertainty Characteristic)의 변화를 나타낼 수 있다. 신뢰할 수 있는 진단을 지원하기 위해 모니터링은 분위수 수준, 예측 지평, 목표값 크기, 운영 하위 그룹(Operational Subgroup)에 따라 성능을 구분해야 한다.

궁극적으로 분위수 손실(Quantile Loss)과 핀볼 손실(Pinball Loss)은 조건부 분위수 예측과 불확실성 인식 회귀 모델(Uncertainty-Aware Regression Model)을 평가하기 위한 수학적 기반을 확립한다. 이러한 지표의 비대칭 페널티 구조(Asymmetric Penalty Structure)는 예측 목적 함수가 서로 다른 운영상 결과를 반영할 수 있도록 하면서 확률적 예측과 위험 민감형 의사결정을 지원한다. 보정 분석, 예측 구간 평가(Prediction Interval Evaluation), 신뢰할 수 있는 검증 프로토콜(Validation Protocol)과 결합하면 이러한 평가 지표는 종합적인 예측 평가(Comprehensive Forecasting Assessment)를 지원한다.

## 03.05 Prediction Intervals [w/Code]

![](images/image9.png){width="7.268055555555556in" height="7.268055555555556in"}

Prediction intervals are fundamental components of uncertainty-aware regression and probabilistic forecasting. Unlike conventional point predictions that provide a single numerical estimate, prediction intervals specify a range of plausible values for an individual future observation at a designated probability level. They enable practitioners to evaluate not only predictive accuracy but also the reliability and practical usefulness of estimated uncertainty.

Traditional regression evaluation frequently emphasizes metrics such as Mean Absolute Error, Mean Squared Error, and Root Mean Squared Error. Although these metrics quantify the magnitude of prediction deviations, they do not directly indicate how uncertain individual predictions are. Prediction intervals address this limitation by providing lower and upper numerical boundaries that reflect uncertainty associated with future outcomes.

A prediction interval is commonly represented as [L(x), U(x)], where L(x) denotes the predicted lower boundary and U(x) denotes the predicted upper boundary for a given input x. The nominal coverage level is expressed as 1 − α, where α represents the intended probability of an observation falling outside the interval. A 95 percent prediction interval therefore corresponds to a nominal coverage level of 0.95.

The statistical interpretation of a prediction interval requires careful consideration of the underlying estimation procedure. Under appropriate assumptions, a prediction interval with a nominal coverage of 95 percent should contain approximately 95 percent of future observations across repeated applications of the procedure. This interpretation does not imply that every individual prediction interval is guaranteed to contain its corresponding future observation.

Prediction intervals must be distinguished from confidence intervals, although both represent statistical uncertainty. A confidence interval typically describes uncertainty associated with an estimated population parameter or conditional mean. A prediction interval instead describes uncertainty associated with an individual future observation, incorporating variability that remains even when the underlying regression relationship is accurately estimated.

Prediction intervals are generally wider than corresponding confidence intervals for the conditional mean because individual future observations contain additional variability. For example, a regression model may estimate the average daily demand of a product with considerable precision while individual daily demand values fluctuate substantially. A narrow confidence interval around average demand does not necessarily imply a narrow prediction interval for future demand.

The uncertainty represented by prediction intervals can originate from multiple sources. Aleatoric uncertainty describes inherent variability in the data-generating process, including measurement noise and unpredictable environmental disturbances. Epistemic uncertainty arises from incomplete knowledge, limited training data, and uncertainty regarding model parameters or structure. Different prediction interval construction methods capture these uncertainty sources to different degrees.

Aleatoric uncertainty cannot generally be eliminated simply by collecting additional training observations because it reflects variability inherent in the prediction problem. Epistemic uncertainty, however, may decrease as representative training data become available and model estimation improves. Understanding the distinction between these uncertainty sources helps practitioners interpret prediction interval widths and identify appropriate strategies for improving predictive reliability.

Classical statistical regression constructs prediction intervals using assumptions about the distribution of residual errors and the uncertainty of estimated regression coefficients. In ordinary linear regression, prediction intervals frequently rely on normally distributed errors with constant variance. Under these assumptions, interval boundaries can be calculated using the predicted conditional mean, estimated residual variance, and an appropriate statistical distribution.

For a simple Gaussian predictive distribution, a central prediction interval can be expressed as ŷ ± zσ, where ŷ represents the predicted mean, σ represents the predictive standard deviation, and z corresponds to the desired coverage level. A central 95 percent prediction interval uses approximately z = 1.96 when the predictive distribution is normal and its parameters are known. Estimated parameters may require additional uncertainty corrections.

Consider a forecasting model that predicts daily demand of 500 units with a predictive standard deviation of 30 units. Assuming a Gaussian predictive distribution, the approximate central 95 percent prediction interval extends from 441.2 to 558.8 units. This interval provides information about plausible demand fluctuations beyond the point prediction, supporting inventory planning, production scheduling, and resource allocation.

The validity of Gaussian prediction intervals depends on the suitability of the underlying distributional assumptions. Real-world regression errors may exhibit asymmetry, heavy tails, changing variance, or complex dependencies that violate normality assumptions. In such situations, symmetric intervals constructed around the predicted mean may provide inadequate coverage or fail to represent the actual distribution of future observations.

Quantile regression provides a flexible alternative for constructing prediction intervals without requiring a predefined parametric distribution. A central prediction interval with nominal coverage of 1 − α can be constructed using the conditional quantiles at levels α/2 and 1 − α/2. For example, the 0.025 and 0.975 conditional quantiles define a central 95 percent prediction interval for a continuous predictive distribution.

Quantile-based prediction intervals can naturally represent asymmetric uncertainty because their lower and upper boundaries are estimated separately. This characteristic is valuable when future outcomes exhibit skewed distributions or unequal risks in different directions. For example, demand may have limited downward variability but substantial upward fluctuations during unexpected increases in customer activity, requiring an asymmetric representation of predictive uncertainty.

Conformal prediction provides another important framework for constructing prediction intervals with statistically grounded coverage guarantees. Instead of relying exclusively on distributional assumptions, conformal methods use observed prediction errors or other nonconformity scores from calibration data. Under exchangeability assumptions, appropriately constructed conformal intervals can achieve finite-sample marginal coverage guarantees for future observations.

Split conformal prediction separates available observations into model training and calibration datasets. After fitting the regression model, absolute prediction errors are calculated on the calibration dataset. An appropriately corrected empirical quantile of these errors determines the interval adjustment applied to future predictions. This approach can provide reliable marginal coverage without requiring normally distributed residuals or a correctly specified regression model.

Conformalized quantile regression combines conditional quantile estimation with conformal calibration. Initial lower and upper quantile predictions describe input-dependent uncertainty, while calibration scores are used to adjust the interval boundaries. This combination can improve coverage reliability while preserving the ability to generate different interval widths for observations associated with different levels of predictive uncertainty.

Prediction Interval Coverage Probability, commonly abbreviated as PICP, is a fundamental metric for evaluating prediction interval reliability. It measures the proportion of observed target values that fall within their corresponding predicted intervals. Its mathematical formulation is PICP = (1/n) ΣI(Lᵢ ≤ yᵢ ≤ Uᵢ), where I represents an indicator function and n denotes the number of evaluated observations.

For example, if 92 out of 100 evaluated observations fall within their corresponding nominal 95 percent prediction intervals, the empirical PICP is 0.92, or 92 percent. This result indicates that the observed coverage is below the intended nominal level. However, sampling variability must be considered before concluding that the prediction interval construction procedure is systematically underestimating uncertainty.

Coverage calibration describes the agreement between nominal prediction interval coverage and observed empirical coverage. A well-calibrated prediction interval procedure should produce empirical coverage values close to the intended probability levels across sufficiently representative evaluation datasets. Evaluating multiple nominal coverage levels, such as 50, 80, 90, and 95 percent, provides a more comprehensive assessment of uncertainty calibration.

Undercoverage occurs when empirical coverage is lower than the nominal coverage level. This condition may indicate that prediction intervals are excessively narrow, predictive uncertainty is underestimated, or the underlying model assumptions are inappropriate. In operational applications, persistent undercoverage can create false confidence in predictions and increase exposure to unexpected outcomes, resource shortages, and planning failures.

Overcoverage occurs when empirical coverage exceeds the nominal coverage level. Although this behavior may appear desirable from a reliability perspective, it can indicate that prediction intervals are unnecessarily conservative. Excessively wide intervals reduce the precision of available information and may lead to inefficient resource allocation, excessive safety margins, or operational decisions that fail to exploit predictable patterns.

Prediction Interval Width measures the numerical distance between the upper and lower boundaries of an interval. For observation i, the interval width is expressed as Wᵢ = Uᵢ − Lᵢ. Smaller widths indicate more precise uncertainty estimates, provided that the intended coverage level is maintained. Interval width therefore complements coverage metrics by evaluating the practical informativeness of predicted uncertainty ranges.

Mean Prediction Interval Width, abbreviated as MPIW, calculates the arithmetic mean of individual interval widths across the evaluation dataset. Its mathematical formulation is MPIW = (1/n) Σ(Uᵢ − Lᵢ). Because MPIW retains the original measurement units of the target variable, it provides an intuitive representation of the average numerical range within which future observations are expected to occur.

Coverage and interval width must be evaluated together because either metric can produce misleading conclusions when interpreted independently. A model can achieve perfect empirical coverage by generating extremely wide prediction intervals, while another model can achieve exceptionally narrow intervals by ignoring uncertainty. Reliable probabilistic forecasting requires an appropriate balance between coverage calibration and interval sharpness.

Sharpness describes the concentration of a predictive distribution or the narrowness of its prediction intervals. Unlike calibration, which requires comparisons with observed outcomes, sharpness is a property of the predictions themselves. The objective of probabilistic forecasting is generally to maximize sharpness subject to satisfactory calibration, ensuring that uncertainty estimates remain both statistically reliable and operationally informative.

The Interval Score provides a unified evaluation metric that combines interval width with penalties for observations falling outside predicted boundaries. For a central prediction interval with nominal coverage of 1 − α, the conventional formulation is ISα = (U − L) + (2/α)(L − y)I(y \< L) + (2/α)(y − U)I(y \> U). Lower Interval Score values indicate better overall prediction interval performance.

When an observed value falls within the predicted interval, the Interval Score equals the interval width. When the observation falls below the lower boundary or above the upper boundary, an additional penalty is applied according to the magnitude of the deviation. This structure discourages unnecessarily wide intervals while penalizing failures to contain actual observations, providing a balanced evaluation of uncertainty estimation.

Consider a nominal 90 percent prediction interval extending from 80 to 120 units. If the observed value is 100 units, the Interval Score is 40. If the observed value is instead 130 units, the score becomes 40 + (2/0.10) × 10 = 240. This example demonstrates how the Interval Score imposes a substantial penalty when an observation falls outside its predicted uncertainty range.

The penalty coefficient in the Interval Score depends on the selected nominal coverage level. Higher coverage levels correspond to smaller values of α and therefore larger penalties for observations outside the predicted interval. This mathematical relationship reflects the greater importance of coverage failures when a forecasting system claims to provide uncertainty ranges associated with high levels of predictive reliability.

The Interval Score is closely related to Pinball Loss because both evaluate quantile-based predictions. For central prediction intervals, the Interval Score can be expressed as a scaled sum of Pinball Loss values calculated at the corresponding lower and upper quantile levels. This relationship establishes a mathematical connection between individual quantile evaluation and comprehensive prediction interval assessment.

The Weighted Interval Score, commonly abbreviated as WIS, extends interval evaluation by combining scores across multiple central prediction intervals, typically together with an absolute error term for the median prediction. This metric provides a more comprehensive assessment of probabilistic forecasts and can approximate the Continuous Ranked Probability Score when a sufficiently dense set of quantile levels is evaluated with appropriate weights.

Prediction interval evaluation must also consider conditional coverage across different input characteristics and operating environments. A model may achieve satisfactory overall empirical coverage while producing unreliable intervals for specific equipment categories, geographic regions, target ranges, or environmental conditions. Subgroup coverage analysis helps identify these hidden weaknesses that aggregate evaluation metrics may conceal.

Heteroscedasticity represents an important challenge for prediction interval construction because predictive uncertainty may vary across different regions of the input distribution. A fixed-width prediction interval may be unnecessarily wide under stable conditions but excessively narrow during highly variable operating periods. Adaptive prediction intervals can address this limitation by estimating uncertainty according to the characteristics of individual observations.

In time series forecasting, prediction intervals frequently become wider as the prediction horizon increases. Longer forecasting horizons generally involve greater uncertainty regarding future observations, environmental changes, and accumulated prediction errors. Evaluating coverage and interval width separately for each prediction horizon helps determine whether the forecasting model adequately represents uncertainty throughout the operational planning period.

Reliable prediction interval benchmarking requires chronological validation procedures that prevent information leakage. Rolling-window and expanding-window backtesting allow practitioners to evaluate interval predictions across multiple historical forecast origins. Training, calibration, and evaluation datasets must be appropriately separated, ensuring that future observations do not influence interval construction before their corresponding forecast times.

Prediction intervals generated independently for multiple future time steps should not automatically be interpreted as simultaneous uncertainty guarantees for an entire forecast trajectory. Individual intervals may achieve satisfactory marginal coverage at each prediction horizon while the probability of all future observations remaining within their respective intervals is substantially lower. Joint prediction regions are necessary when simultaneous coverage is an operational requirement.

Production monitoring should continuously evaluate prediction interval coverage, average width, Interval Score, and subgroup calibration as actual outcomes become available. Changes in these metrics may reveal distribution shifts, deteriorating predictive accuracy, emerging operational disturbances, or inaccurate uncertainty estimation. Monitoring systems can support interval recalibration and model retraining when persistent deviations from expected coverage levels are identified.

Ultimately, prediction intervals extend regression and forecasting evaluation beyond point prediction accuracy by explicitly representing uncertainty associated with future observations. Their effective assessment requires coverage calibration, interval width analysis, proper scoring rules, conditional evaluation, and reliable temporal validation. Together, these techniques support statistically grounded uncertainty estimation, dependable probabilistic forecasting, and informed decision-making under uncertain operating conditions.

예측 구간(Prediction Interval)은 불확실성 인식 회귀(Uncertainty-Aware Regression)와 확률적 예측(Probabilistic Forecasting)의 기본적인 구성요소이다. 단일 수치적 추정값을 제공하는 기존 점 예측(Point Prediction)과 달리, 예측 구간은 지정된 확률 수준(Probability Level)에서 개별 미래 관측값이 위치할 수 있는 타당한 값의 범위를 지정한다. 이를 통해 실무자는 예측 정확도(Predictive Accuracy)뿐만 아니라 추정된 불확실성의 신뢰성과 실질적인 유용성도 평가할 수 있다.

기존 회귀 평가(Regression Evaluation)는 평균 절대 오차(Mean Absolute Error, MAE), 평균 제곱 오차(Mean Squared Error, MSE), 평균 제곱근 오차(Root Mean Squared Error, RMSE)와 같은 평가 지표를 주로 강조한다. 이러한 지표는 예측 편차(Prediction Deviation)의 크기를 정량화하지만 개별 예측값이 얼마나 불확실한지를 직접적으로 나타내지는 않는다. 예측 구간은 미래 결과와 관련된 불확실성을 반영하는 수치적 하한 및 상한 경계(Numerical Lower and Upper Boundary)를 제공함으로써 이러한 한계를 해결한다.

예측 구간은 일반적으로 [L(x), U(x)]로 표현되며, 여기서 L(x)는 주어진 입력 x에 대한 예측 하한 경계(Predicted Lower Boundary)를 나타내고 U(x)는 예측 상한 경계(Predicted Upper Boundary)를 나타낸다. 명목 포함률(Nominal Coverage Level)은 1 − α로 표현되며, 여기서 α는 관측값이 예측 구간 외부에 위치하도록 허용된 확률을 나타낸다. 따라서 95% 예측 구간은 0.95의 명목 포함률에 해당한다.

예측 구간의 통계적 해석(Statistical Interpretation)을 위해서는 기저 추정 절차(Underlying Estimation Procedure)를 신중하게 고려해야 한다. 적절한 가정하에서 95%의 명목 포함률을 가지는 예측 구간은 해당 절차를 반복적으로 적용할 때 미래 관측값의 약 95%를 포함해야 한다. 이러한 해석은 모든 개별 예측 구간이 각각에 대응하는 미래 관측값을 반드시 포함한다는 것을 의미하지 않는다.

예측 구간과 신뢰 구간(Confidence Interval)은 모두 통계적 불확실성(Statistical Uncertainty)을 표현하지만 서로 구분해야 한다. 신뢰 구간은 일반적으로 추정된 모집단 매개변수(Population Parameter) 또는 조건부 평균(Conditional Mean)과 관련된 불확실성을 설명한다. 반면 예측 구간은 개별 미래 관측값과 관련된 불확실성을 설명하며, 기저 회귀 관계(Underlying Regression Relationship)가 정확하게 추정되더라도 남아 있는 변동성(Variability)을 포함한다.

개별 미래 관측값에는 추가적인 변동성이 포함되기 때문에 예측 구간은 일반적으로 조건부 평균에 대응하는 신뢰 구간보다 넓다. 예를 들어 회귀 모델(Regression Model)은 제품의 평균 일일 수요량(Average Daily Demand)을 상당히 정밀하게 추정할 수 있지만, 개별 일일 수요량은 크게 변동할 수 있다. 평균 수요량을 중심으로 하는 좁은 신뢰 구간이 반드시 미래 수요량에 대한 좁은 예측 구간을 의미하는 것은 아니다.

예측 구간으로 표현되는 불확실성은 여러 원인에서 발생할 수 있다. 우연적 불확실성(Aleatoric Uncertainty)은 측정 잡음(Measurement Noise)과 예측 불가능한 환경적 교란(Environmental Disturbance)을 포함하여 데이터 생성 과정(Data-Generating Process)에 내재된 변동성을 설명한다. 인식론적 불확실성(Epistemic Uncertainty)은 불완전한 지식, 제한된 학습 데이터(Training Data), 모델 매개변수 또는 구조에 관한 불확실성에서 발생한다. 서로 다른 예측 구간 구성 방법(Prediction Interval Construction Method)은 이러한 불확실성의 원인을 서로 다른 정도로 포착한다.

우연적 불확실성은 예측 문제에 내재된 변동성을 반영하기 때문에 일반적으로 추가적인 학습 관측값을 수집하는 것만으로 제거할 수 없다. 그러나 인식론적 불확실성은 대표성 있는 학습 데이터(Representative Training Data)를 확보하고 모델 추정(Model Estimation)이 개선됨에 따라 감소할 수 있다. 이러한 불확실성의 원인 사이의 차이를 이해하면 실무자가 예측 구간 너비(Prediction Interval Width)를 해석하고 예측 신뢰성(Predictive Reliability)을 향상시키기 위한 적절한 전략을 식별하는 데 도움이 된다.

고전적 통계 회귀(Classical Statistical Regression)는 잔차 오차(Residual Error)의 분포와 추정된 회귀 계수(Regression Coefficient)의 불확실성에 관한 가정을 사용하여 예측 구간을 구성한다. 일반적인 선형 회귀(Linear Regression)에서는 일정한 분산(Constant Variance)을 가지는 정규분포 오차(Normally Distributed Error)에 의존하여 예측 구간을 구성하는 경우가 많다. 이러한 가정하에서 예측된 조건부 평균, 추정된 잔차 분산(Residual Variance), 적절한 통계적 분포(Statistical Distribution)를 사용하여 구간 경계를 계산할 수 있다.

단순한 가우시안 예측 분포(Gaussian Predictive Distribution)의 경우 중앙 예측 구간(Central Prediction Interval)은 ŷ ± zσ로 표현할 수 있다. 여기서 ŷ는 예측 평균(Predicted Mean)을 나타내고, σ는 예측 표준편차(Predictive Standard Deviation)를 나타내며, z는 원하는 포함률 수준에 대응한다. 예측 분포가 정규분포이고 해당 매개변수가 알려져 있는 경우, 중앙 95% 예측 구간에서는 약 z = 1.96을 사용한다. 추정된 매개변수를 사용하는 경우에는 추가적인 불확실성 보정(Uncertainty Correction)이 필요할 수 있다.

일일 수요량을 500단위로 예측하고 예측 표준편차가 30단위인 예측 모델(Forecasting Model)을 고려해 보자. 가우시안 예측 분포를 가정하면 근사적인 중앙 95% 예측 구간은 441.2단위에서 558.8단위까지 확장된다. 이러한 구간은 점 예측을 넘어 발생 가능한 수요 변동(Demand Fluctuation)에 관한 정보를 제공하며, 재고 계획(Inventory Planning), 생산 일정 관리(Production Scheduling), 자원 할당(Resource Allocation)을 지원한다.

가우시안 예측 구간(Gaussian Prediction Interval)의 타당성(Validity)은 기저 분포 가정(Underlying Distributional Assumption)의 적합성에 의존한다. 실제 환경의 회귀 오차(Regression Error)는 비대칭성(Asymmetry), 두꺼운 꼬리(Heavy Tail), 변화하는 분산(Changing Variance), 정규성 가정(Normality Assumption)을 위반하는 복잡한 의존성(Dependency)을 나타낼 수 있다. 이러한 상황에서 예측 평균을 중심으로 구성된 대칭 구간(Symmetric Interval)은 불충분한 포함률을 제공하거나 미래 관측값의 실제 분포를 적절하게 표현하지 못할 수 있다.

분위수 회귀(Quantile Regression)는 사전에 정의된 모수적 분포(Parametric Distribution)를 요구하지 않으면서 예측 구간을 구성할 수 있는 유연한 대안을 제공한다. 명목 포함률이 1 − α인 중앙 예측 구간은 α/2 및 1 − α/2 수준의 조건부 분위수(Conditional Quantile)를 사용하여 구성할 수 있다. 예를 들어 연속적인 예측 분포(Continuous Predictive Distribution)에서 0.025 및 0.975 조건부 분위수는 중앙 95% 예측 구간을 정의한다.

분위수 기반 예측 구간(Quantile-Based Prediction Interval)은 하한 및 상한 경계가 개별적으로 추정되기 때문에 비대칭적 불확실성(Asymmetric Uncertainty)을 자연스럽게 표현할 수 있다. 이러한 특성은 미래 결과가 편향된 분포(Skewed Distribution)를 나타내거나 서로 다른 방향에서 불균등한 위험(Unequal Risk)을 가지는 경우에 유용하다. 예를 들어 수요량은 제한적인 하향 변동성을 나타내지만 예상하지 못한 고객 활동의 증가로 인해 상당한 상향 변동성을 나타낼 수 있으므로 예측 불확실성에 대한 비대칭적 표현(Asymmetric Representation)이 필요하다.

적합 예측(Conformal Prediction)은 통계적 근거에 기반한 포함률 보장(Coverage Guarantee)을 제공하는 예측 구간을 구성하기 위한 또 다른 중요한 프레임워크이다. 적합 예측 방법은 분포 가정에만 의존하는 대신 보정 데이터(Calibration Data)에서 관측된 예측 오차 또는 기타 비적합성 점수(Nonconformity Score)를 사용한다. 교환 가능성 가정(Exchangeability Assumption)하에서 적절하게 구성된 적합 예측 구간은 미래 관측값에 대한 유한 표본 주변적 포함률 보장(Finite-Sample Marginal Coverage Guarantee)을 달성할 수 있다.

분할 적합 예측(Split Conformal Prediction)은 이용 가능한 관측값을 모델 학습 데이터셋(Model Training Dataset)과 보정 데이터셋(Calibration Dataset)으로 분리한다. 회귀 모델을 적합한 후 보정 데이터셋에 대한 절대 예측 오차(Absolute Prediction Error)를 계산한다. 이러한 오차에 대해 적절하게 보정된 경험적 분위수(Empirical Quantile)는 미래 예측값에 적용할 구간 조정값(Interval Adjustment)을 결정한다. 이러한 접근 방식은 정규분포 잔차 또는 올바르게 명세된 회귀 모델(Correctly Specified Regression Model)을 요구하지 않으면서 신뢰할 수 있는 주변적 포함률(Marginal Coverage)을 제공할 수 있다.

적합화 분위수 회귀(Conformalized Quantile Regression)는 조건부 분위수 추정(Conditional Quantile Estimation)과 적합 보정(Conformal Calibration)을 결합한다. 초기 하위 및 상위 분위수 예측은 입력 의존적 불확실성(Input-Dependent Uncertainty)을 설명하며, 보정 점수(Calibration Score)는 예측 구간의 경계를 조정하는 데 사용된다. 이러한 결합 방식은 서로 다른 수준의 예측 불확실성을 가지는 관측값에 대해 서로 다른 구간 너비를 생성하는 능력을 유지하면서 포함률의 신뢰성(Coverage Reliability)을 향상시킬 수 있다.

예측 구간 포함 확률(Prediction Interval Coverage Probability, PICP)은 예측 구간의 신뢰성을 평가하기 위한 기본적인 평가 지표(Evaluation Metric)이다. 이는 각각에 대응하는 예측 구간 내부에 위치하는 관측 목표값의 비율을 측정한다. 수학적 공식은 PICP = (1/n) ΣI(Lᵢ ≤ yᵢ ≤ Uᵢ)이며, 여기서 I는 지시 함수(Indicator Function)를 나타내고 n은 평가 대상 관측값의 수를 나타낸다.

예를 들어 평가 대상 관측값 100개 중 92개가 각각에 대응하는 명목 95% 예측 구간 내부에 위치한다면 경험적 PICP(Empirical PICP)는 0.92, 즉 92%이다. 이러한 결과는 관측된 포함률(Observed Coverage)이 의도된 명목 수준보다 낮다는 것을 나타낸다. 그러나 예측 구간 구성 절차가 체계적으로 불확실성을 과소 추정하고 있다고 결론을 내리기 전에 표본 변동성(Sampling Variability)을 고려해야 한다.

포함률 보정(Coverage Calibration)은 명목 예측 구간 포함률(Nominal Prediction Interval Coverage)과 관측된 경험적 포함률(Empirical Coverage) 사이의 일치도를 설명한다. 적절하게 보정된 예측 구간 절차는 충분한 대표성을 가지는 평가 데이터셋(Evaluation Dataset)에 걸쳐 의도된 확률 수준에 가까운 경험적 포함률을 생성해야 한다. 50%, 80%, 90%, 95%와 같은 여러 명목 포함률 수준을 평가하면 불확실성 보정(Uncertainty Calibration)에 대한 더욱 종합적인 평가를 수행할 수 있다.

과소 포함(Undercoverage)은 경험적 포함률이 명목 포함률보다 낮을 때 발생한다. 이러한 상태는 예측 구간이 지나치게 좁거나, 예측 불확실성이 과소 추정되었거나, 기저 모델 가정(Underlying Model Assumption)이 부적절하다는 것을 나타낼 수 있다. 운영 응용 분야(Operational Application)에서 지속적인 과소 포함은 예측에 대한 잘못된 확신(False Confidence)을 형성하고 예상하지 못한 결과, 자원 부족(Resource Shortage), 계획 실패(Planning Failure)에 대한 노출 위험을 증가시킬 수 있다.

과대 포함(Overcoverage)은 경험적 포함률이 명목 포함률을 초과할 때 발생한다. 이러한 특성은 신뢰성 관점에서 바람직하게 보일 수 있지만, 예측 구간이 불필요하게 보수적이라는 것을 나타낼 수 있다. 지나치게 넓은 예측 구간은 이용 가능한 정보의 정밀도(Precision)를 감소시키며, 비효율적인 자원 할당, 과도한 안전 여유(Safety Margin), 예측 가능한 패턴(Predictable Pattern)을 충분히 활용하지 못하는 운영 의사결정(Operational Decision-Making)으로 이어질 수 있다.

예측 구간 너비(Prediction Interval Width)는 예측 구간의 상한 경계와 하한 경계 사이의 수치적 거리를 측정한다. 관측값 i에 대한 구간 너비는 Wᵢ = Uᵢ − Lᵢ로 표현된다. 의도된 포함률 수준이 유지된다는 조건에서 더 작은 너비는 더욱 정밀한 불확실성 추정(Uncertainty Estimation)을 나타낸다. 따라서 구간 너비는 예측된 불확실성 범위의 실질적인 정보 유용성(Practical Informativeness)을 평가함으로써 포함률 지표(Coverage Metric)를 보완한다.

평균 예측 구간 너비(Mean Prediction Interval Width, MPIW)는 평가 데이터셋에 걸쳐 개별 예측 구간 너비의 산술 평균(Arithmetic Mean)을 계산한다. 수학적 공식은 MPIW = (1/n) Σ(Uᵢ − Lᵢ)이다. MPIW는 목표 변수(Target Variable)의 원래 측정 단위(Original Measurement Unit)를 유지하기 때문에 미래 관측값이 위치할 것으로 예상되는 평균적인 수치 범위(Average Numerical Range)를 직관적으로 표현한다.

포함률과 구간 너비는 독립적으로 해석할 경우 어느 지표든 잘못된 결론을 생성할 수 있으므로 함께 평가해야 한다. 하나의 모델은 극단적으로 넓은 예측 구간을 생성함으로써 완벽한 경험적 포함률을 달성할 수 있으며, 다른 모델은 불확실성을 무시함으로써 매우 좁은 예측 구간을 달성할 수 있다. 신뢰할 수 있는 확률적 예측을 위해서는 포함률 보정과 구간 첨예도(Interval Sharpness) 사이의 적절한 균형(Balance)이 필요하다.

첨예도(Sharpness)는 예측 분포의 집중도(Concentration) 또는 예측 구간이 얼마나 좁은지를 설명한다. 관측 결과와의 비교를 요구하는 보정(Calibration)과 달리, 첨예도는 예측 자체의 특성이다. 확률적 예측의 일반적인 목적은 만족스러운 보정을 충족하는 조건에서 첨예도를 최대화(Maximize Sharpness)하는 것이다. 이를 통해 불확실성 추정값이 통계적으로 신뢰할 수 있으면서도 운영상 유용한 정보를 제공하도록 보장한다.

구간 점수(Interval Score)는 예측 구간 너비와 예측 경계 외부에 위치하는 관측값에 대한 페널티(Penalty)를 결합하는 통합 평가 지표(Unified Evaluation Metric)를 제공한다. 명목 포함률이 1 − α인 중앙 예측 구간에 대한 일반적인 공식은 ISα = (U − L) + (2/α)(L − y)I(y \< L) + (2/α)(y − U)I(y \> U)이다. 더 낮은 구간 점수는 전반적으로 더욱 우수한 예측 구간 성능(Prediction Interval Performance)을 나타낸다.

관측값이 예측 구간 내부에 위치하면 구간 점수는 구간 너비와 동일하다. 관측값이 하한 경계보다 낮거나 상한 경계보다 높으면 편차의 크기에 따라 추가적인 페널티가 적용된다. 이러한 구조는 불필요하게 넓은 예측 구간을 억제하는 동시에 실제 관측값을 포함하지 못하는 실패에 페널티를 부여함으로써 불확실성 추정에 대한 균형 잡힌 평가(Balanced Evaluation)를 제공한다.

80단위에서 120단위까지 확장되는 명목 90% 예측 구간을 고려해 보자. 관측값이 100단위이면 구간 점수는 40이다. 반면 관측값이 130단위이면 구간 점수는 40 + (2/0.10) × 10 = 240이 된다. 이러한 예시는 관측값이 예측된 불확실성 범위(Predicted Uncertainty Range) 외부에 위치할 때 구간 점수가 상당한 페널티를 부여하는 방식을 보여준다.

구간 점수의 페널티 계수(Penalty Coefficient)는 선택된 명목 포함률 수준에 따라 달라진다. 더 높은 포함률 수준은 더 작은 α 값에 대응하며, 따라서 예측 구간 외부에 위치하는 관측값에 더 큰 페널티가 적용된다. 이러한 수학적 관계는 예측 시스템(Forecasting System)이 높은 수준의 예측 신뢰성과 관련된 불확실성 범위를 제공한다고 주장할 때 포함 실패(Coverage Failure)가 더욱 중요하다는 사실을 반영한다.

구간 점수는 분위수 기반 예측(Quantile-Based Prediction)을 평가한다는 점에서 핀볼 손실(Pinball Loss)과 밀접하게 관련되어 있다. 중앙 예측 구간의 경우 구간 점수는 각각에 대응하는 하위 및 상위 분위수 수준에서 계산된 핀볼 손실값의 스케일링된 합(Scaled Sum)으로 표현할 수 있다. 이러한 관계는 개별 분위수 평가(Individual Quantile Evaluation)와 종합적인 예측 구간 평가(Comprehensive Prediction Interval Assessment) 사이의 수학적 연결 관계(Mathematical Connection)를 확립한다.

가중 구간 점수(Weighted Interval Score, WIS)는 여러 중앙 예측 구간에 걸친 점수를 결합하고, 일반적으로 중앙값 예측(Median Prediction)에 대한 절대 오차 항(Absolute Error Term)을 함께 포함함으로써 구간 평가를 확장한다. 이러한 평가 지표는 확률적 예측에 대한 더욱 종합적인 평가를 제공하며, 충분히 조밀한 분위수 수준의 집합을 적절한 가중치(Weight)로 평가하는 경우 연속 순위 확률 점수(Continuous Ranked Probability Score, CRPS)를 근사할 수 있다.

예측 구간 평가는 서로 다른 입력 특성(Input Characteristic)과 운영 환경(Operating Environment)에 걸친 조건부 포함률(Conditional Coverage)도 고려해야 한다. 모델은 만족스러운 전체 경험적 포함률을 달성하면서도 특정 장비 범주(Equipment Category), 지리적 지역(Geographic Region), 목표값 범위(Target Range), 환경 조건(Environmental Condition)에 대해서는 신뢰할 수 없는 예측 구간을 생성할 수 있다. 하위 그룹 포함률 분석(Subgroup Coverage Analysis)은 집계된 평가 지표가 감출 수 있는 이러한 잠재적 취약점을 식별하는 데 도움이 된다.

이분산성(Heteroscedasticity)은 입력 분포(Input Distribution)의 서로 다른 영역에서 예측 불확실성이 변화할 수 있기 때문에 예측 구간 구성에서 중요한 문제를 나타낸다. 고정 너비 예측 구간(Fixed-Width Prediction Interval)은 안정적인 조건에서는 불필요하게 넓을 수 있지만, 변동성이 높은 운영 기간에는 지나치게 좁을 수 있다. 적응형 예측 구간(Adaptive Prediction Interval)은 개별 관측값의 특성에 따라 불확실성을 추정함으로써 이러한 한계를 해결할 수 있다.

시계열 예측(Time Series Forecasting)에서는 예측 지평(Prediction Horizon)이 증가함에 따라 예측 구간이 넓어지는 경우가 많다. 더 긴 예측 지평은 일반적으로 미래 관측값, 환경 변화(Environmental Change), 누적된 예측 오차(Accumulated Prediction Error)에 관한 더 큰 불확실성을 포함한다. 각 예측 지평에 대해 포함률과 구간 너비를 개별적으로 평가하면 예측 모델이 전체 운영 계획 기간(Operational Planning Period)의 불확실성을 적절하게 표현하는지를 판단할 수 있다.

신뢰할 수 있는 예측 구간 벤치마킹(Prediction Interval Benchmarking)을 위해서는 정보 누출(Information Leakage)을 방지하는 시간 순서 기반 검증 절차(Chronological Validation Procedure)가 필요하다. 이동 윈도우(Rolling Window)와 확장 윈도우(Expanding Window) 백테스팅(Backtesting)은 실무자가 여러 과거 예측 기준 시점(Historical Forecast Origin)에 걸쳐 구간 예측을 평가할 수 있도록 한다. 학습, 보정 및 평가 데이터셋은 적절하게 분리되어야 하며, 미래 관측값이 해당 예측 시점 이전에 예측 구간 구성에 영향을 미치지 않도록 해야 한다.

여러 미래 시간 단계(Future Time Step)에 대해 독립적으로 생성된 예측 구간을 전체 예측 궤적(Forecast Trajectory)에 대한 동시적 불확실성 보장(Simultaneous Uncertainty Guarantee)으로 자동 해석해서는 안 된다. 개별 예측 구간은 각 예측 지평에서 만족스러운 주변적 포함률을 달성할 수 있지만, 모든 미래 관측값이 각각의 예측 구간 내부에 유지될 확률은 상당히 낮을 수 있다. 동시 포함률(Simultaneous Coverage)이 운영 요구사항인 경우에는 결합 예측 영역(Joint Prediction Region)이 필요하다.

운영 환경 모니터링(Production Monitoring)은 실제 결과를 이용할 수 있게 됨에 따라 예측 구간 포함률, 평균 구간 너비, 구간 점수, 하위 그룹 보정(Subgroup Calibration)을 지속적으로 평가해야 한다. 이러한 평가 지표의 변화는 분포 이동(Distribution Shift), 예측 정확도 저하, 새롭게 발생하는 운영상 교란(Operational Disturbance), 부정확한 불확실성 추정을 나타낼 수 있다. 모니터링 시스템(Monitoring System)은 예상 포함률 수준으로부터 지속적인 편차가 식별되는 경우 예측 구간 재보정(Interval Recalibration)과 모델 재학습(Model Retraining)을 지원할 수 있다.

궁극적으로 예측 구간은 미래 관측값과 관련된 불확실성을 명시적으로 표현함으로써 회귀 및 예측 평가(Regression and Forecasting Evaluation)를 점 예측 정확도(Point Prediction Accuracy) 이상의 영역으로 확장한다. 효과적인 예측 구간 평가를 위해서는 포함률 보정, 구간 너비 분석(Interval Width Analysis), 적정 점수 규칙(Proper Scoring Rule), 조건부 평가(Conditional Evaluation), 신뢰할 수 있는 시간적 검증(Temporal Validation)이 필요하다. 이러한 기법은 통계적 근거에 기반한 불확실성 추정, 신뢰할 수 있는 확률적 예측, 불확실한 운영 조건에서의 정보 기반 의사결정(Informed Decision-Making)을 종합적으로 지원한다.

## 03.06 Time Series Backtesting [w/Code]

![](images/image10.png){width="7.268055555555556in" height="7.268055555555556in"}

Time series backtesting is a systematic evaluation methodology used to assess forecasting models by simulating historical prediction scenarios. Unlike conventional regression evaluation, which may randomly partition observations into training and testing datasets, time series backtesting preserves chronological ordering. This approach enables practitioners to estimate how forecasting models would have performed when applied to previously unseen future observations.

The fundamental principle of time series backtesting is that forecasting models must generate predictions using only information available at the time of prediction. Historical observations are used to estimate model parameters, while subsequent observations are reserved for performance evaluation. This temporal separation reproduces realistic forecasting conditions and prevents future information from artificially improving measured predictive performance.

Time series observations frequently exhibit temporal dependencies, including autocorrelation, trends, seasonality, and recurring operational patterns. These dependencies violate the assumptions underlying many conventional random sampling and validation procedures. Randomly distributing observations across training and testing datasets can expose forecasting models to future information, resulting in excessively optimistic estimates of generalization performance.

Information leakage represents one of the most significant risks in time series evaluation. Leakage occurs when information unavailable at the actual forecasting time influences model training, feature engineering, preprocessing, or prediction generation. Even relatively subtle leakage mechanisms can substantially inflate evaluation metrics, creating misleading conclusions regarding model accuracy and operational readiness.

A forecasting origin represents the specific historical time point at which a prediction is generated. All observations and external information used by the forecasting model must have been available at or before this origin. The forecasting horizon defines the temporal distance between the forecasting origin and the future observation being predicted, establishing the operational scope of the evaluation procedure.

For example, a forecasting model may use daily demand observations from January through September to generate predictions for October. The final day of September represents the forecasting origin, while the subsequent days of October constitute the evaluation horizon. Comparing these predictions with actual October observations provides an estimate of historical forecasting performance under the specified information constraints.

The simplest time series evaluation approach is chronological holdout validation. Under this methodology, historical observations are divided into an earlier training period and a subsequent testing period. The model is trained using the earlier observations and evaluated against the later observations. This approach is computationally efficient and preserves temporal ordering, making it suitable for preliminary forecasting experiments.

However, chronological holdout validation provides performance estimates based on only one historical forecasting scenario. The selected testing period may contain unusually stable conditions, exceptional disturbances, seasonal fluctuations, or structural changes. Consequently, evaluation results may depend heavily on the selected temporal boundary and may not adequately represent forecasting performance across different operating conditions.

Rolling-origin backtesting addresses this limitation by evaluating forecasting models across multiple historical forecasting origins. At each origin, the model generates predictions for a predefined future horizon using information available at that time. The forecasting origin is subsequently advanced, and the evaluation process is repeated, producing multiple sets of historical predictions and corresponding observed outcomes.

Expanding-window backtesting is a common implementation of rolling-origin evaluation. Under this approach, the starting point of the training dataset remains fixed while its ending point progressively advances. Newly available historical observations are incorporated into the training dataset at each iteration, allowing the forecasting model to benefit from an increasing amount of historical information.

Consider a time series containing 36 months of observations. An expanding-window procedure may initially train a model using the first 12 months and evaluate predictions for month 13. The next iteration uses the first 13 months to predict month 14. This process continues until the available evaluation period is exhausted, producing a sequence of historical forecasts generated from progressively larger training datasets.

Expanding-window evaluation is particularly appropriate when historical observations remain informative over extended periods. Forecasting models that benefit from larger training datasets can improve their parameter estimates as additional observations become available. However, incorporating increasingly old historical observations may reduce adaptability when the underlying data-generating process changes substantially over time.

Sliding-window backtesting, also commonly referred to as rolling-window backtesting, maintains a fixed training window length while advancing the forecasting origin. Older observations are removed as newer observations become available. This approach ensures that each forecasting iteration uses a consistent amount of historical information and places greater emphasis on recent operating conditions.

For example, a sliding-window evaluation procedure may use the most recent 12 months of observations to generate predictions for the following month. After advancing the forecasting origin by one month, the oldest month is removed and the newest available month is incorporated. The training window therefore remains fixed at 12 months throughout the entire backtesting procedure.

Sliding-window evaluation is particularly useful when forecasting applications exhibit concept drift, structural changes, or evolving operational environments. Restricting training data to recent observations can improve adaptability to changing relationships. Nevertheless, excessively short training windows may discard valuable seasonal information, reduce statistical reliability, and increase sensitivity to temporary fluctuations.

The selection between expanding-window and sliding-window backtesting should reflect the intended deployment strategy. If a production forecasting system continuously accumulates historical training data, expanding-window evaluation provides a realistic representation. If the system periodically retrains using only recent observations, sliding-window evaluation more accurately reproduces the operational learning and prediction process.

Training window length represents an important configuration parameter in time series backtesting. Longer windows provide more observations for estimating trends, seasonal patterns, and complex model parameters. Shorter windows may improve responsiveness to changing conditions but can reduce estimation stability. Appropriate window selection requires balancing historical information retention against the need for operational adaptability.

The initial training period must contain sufficient observations to support reliable model estimation. For forecasting problems involving annual seasonality, training windows containing multiple seasonal cycles are often preferable. Models requiring extensive feature engineering, large parameter sets, or complex temporal representations may require substantially longer initial training periods than simpler statistical forecasting methods.

Forecasting horizon selection should correspond directly to operational requirements. Inventory replenishment systems may require forecasts several weeks in advance, while industrial monitoring systems may require predictions over minutes or hours. Evaluating a model exclusively on one-step-ahead forecasts may provide misleading conclusions when its intended application requires accurate predictions across substantially longer horizons.

Multi-step forecasting introduces additional evaluation considerations because predictive uncertainty and error propagation may increase with forecasting horizon. Recursive forecasting methods generate successive predictions using previously predicted values, while direct forecasting methods estimate individual future horizons separately. Backtesting should reproduce the actual forecasting strategy to capture the corresponding error accumulation and uncertainty characteristics.

The step size between consecutive forecasting origins determines how frequently historical forecasts are generated. A step size of one observation provides detailed evaluation across consecutive time points, whereas larger step sizes reduce computational requirements. The selected step size should reflect the operational forecasting frequency and provide sufficient coverage of relevant historical conditions.

Overlapping forecasting horizons occur when consecutive forecasting origins generate predictions for some of the same future observations. Although this approach provides valuable information about forecasting performance at different lead times, the resulting prediction errors may exhibit statistical dependence. Evaluation procedures must account for this dependence when estimating uncertainty or comparing competing forecasting models.

Nonoverlapping evaluation windows provide an alternative when reducing repeated evaluation of the same observations is desirable. For example, a forecasting system producing seven-day predictions may advance its forecasting origin by seven days between iterations. This configuration reduces computational requirements and overlapping forecast errors but may provide less detailed information about performance across individual forecasting origins.

A temporal gap can be introduced between the training period and evaluation period when operational constraints prevent immediate access to recent observations. Data collection delays, reporting schedules, processing requirements, and target availability may create differences between observation timestamps and information availability. Incorporating these delays into backtesting helps reproduce realistic forecasting conditions.

Temporal gaps are also important when target variables represent outcomes accumulated over future intervals. Training observations may contain labels whose calculation depends on events occurring after the nominal training cutoff. Purging such observations prevents overlapping target information from entering the training process and ensures that evaluation data remain genuinely unavailable during model estimation.

Feature engineering must be performed with strict attention to temporal information availability. Lagged observations, rolling averages, historical statistics, and seasonal indicators are frequently used as forecasting features. These features must be calculated using only information available at the corresponding forecasting origin, rather than incorporating future observations through incorrectly aligned calculations.

Rolling statistics represent a common source of information leakage in time series pipelines. A centered moving average, for example, incorporates observations from both earlier and later time points. Although such statistics may be useful for retrospective analysis, they cannot be used directly as real-time forecasting features unless all required observations are genuinely available when predictions are generated.

Data preprocessing procedures must also respect the boundaries of each backtesting iteration. Normalization, standardization, missing-value imputation, dimensionality reduction, and feature selection should be fitted using only the corresponding training dataset. Applying preprocessing transformations estimated from the complete historical dataset can indirectly expose forecasting models to information from future evaluation periods.

External explanatory variables require careful consideration of their historical availability. Calendar information and scheduled events may be known in advance, while future weather conditions, market prices, and customer demand indicators may not be available at the forecasting origin. Backtesting must distinguish between genuinely known future covariates and variables that require separate forecasts or historical forecast archives.

Historical data revisions introduce another important challenge for realistic forecasting evaluation. Economic indicators, operational records, and sensor measurements may be corrected after their initial publication. Using revised historical values during backtesting can produce overly optimistic performance estimates if the original forecasting system would only have had access to preliminary or incomplete observations.

Point-in-time data management addresses this problem by preserving the versions of observations available at specific historical timestamps. Such datasets enable backtesting procedures to reconstruct the actual information environment associated with each forecasting origin. This capability is particularly important in financial forecasting, industrial operations, supply chain management, and other applications involving delayed or revised information.

Model retraining frequency should be explicitly represented within the backtesting configuration. Some forecasting systems retrain whenever new observations become available, while others update model parameters weekly, monthly, or only when performance degradation is detected. Evaluating models with more frequent retraining than would be feasible in production can overestimate their practical forecasting capabilities.

Hyperparameter optimization requires additional temporal separation to prevent evaluation bias. Selecting model configurations based on repeated examination of final backtesting results can indirectly overfit the evaluation period. Nested temporal validation provides a more reliable approach by performing hyperparameter selection within historical training periods while preserving separate outer evaluation windows for performance assessment.

A final chronological test period should ideally remain independent of model development, feature selection, and hyperparameter optimization. Once the forecasting methodology has been established, this untouched period provides an additional estimate of generalization performance. Repeatedly modifying the model in response to final test results undermines the independence of this evaluation and increases selection bias.

Baseline forecasting models provide essential reference points for interpreting backtesting results. Persistence forecasting predicts that future observations will remain equal to the most recent observed value, while seasonal naive forecasting uses observations from corresponding previous seasonal periods. More complex forecasting models should demonstrate meaningful improvements over these simple and computationally efficient alternatives.

Baseline comparisons are particularly important when time series exhibit strong trends or seasonal patterns. A sophisticated forecasting model may achieve apparently satisfactory error metrics while providing little improvement over a simple seasonal forecasting strategy. Evaluating relative performance against operationally meaningful baselines helps establish whether additional model complexity provides genuine forecasting value.

Mean Absolute Error, Mean Squared Error, and Root Mean Squared Error are commonly used to evaluate point predictions generated during backtesting. MAE measures average absolute deviations, while MSE and RMSE emphasize larger prediction errors through squared penalties. Selecting appropriate metrics requires consideration of target measurement units, operational tolerances, and the consequences of substantial forecasting failures.

Percentage-based metrics such as MAPE, SMAPE, and WAPE provide complementary perspectives on relative forecasting accuracy. These metrics are particularly useful when evaluation involves multiple products, geographic regions, or equipment categories with different target magnitudes. Their application requires consistent denominator definitions, zero-value handling policies, and aggregation strategies across all backtesting iterations.

Scale-independent evaluation can also be supported through Mean Absolute Scaled Error, commonly abbreviated as MASE. This metric normalizes forecasting MAE using the average absolute error of an appropriate naive forecasting method calculated from training observations. MASE facilitates comparisons across differently scaled time series while providing a meaningful reference to historical baseline forecasting performance.

Probabilistic forecasting models require evaluation methods that extend beyond conventional point prediction accuracy. Quantile Loss, Pinball Loss, prediction interval coverage, Interval Score, and Continuous Ranked Probability Score can be calculated across historical forecasting origins. These metrics assess whether predicted uncertainty distributions accurately represent observed outcomes and provide operationally informative uncertainty estimates.

Horizon-specific evaluation calculates forecasting performance separately for each prediction horizon. A model may demonstrate excellent one-step-ahead accuracy while exhibiting substantial degradation at longer horizons. Reporting performance across individual horizons helps identify the temporal limitations of forecasting models and supports model selection according to specific operational planning requirements.

Aggregating backtesting results requires careful consideration of the evaluation structure. Metrics may be averaged across forecasting origins, calculated across all generated predictions, or weighted according to target volumes and operational priorities. Different aggregation methods can produce different model rankings, particularly when evaluation windows contain unequal numbers of observations or substantially different target distributions.

Backtesting should evaluate forecasting performance across relevant operational subgroups rather than relying exclusively on global aggregate metrics. Separate analyses of seasonal periods, product categories, equipment types, geographic regions, and demand levels can reveal systematic performance weaknesses. Such subgroup evaluation is essential when forecasting errors have different operational consequences across application environments.

Structural breaks and concept drift can substantially influence historical forecasting performance. A model that performs well during stable periods may deteriorate rapidly following changes in market conditions, production processes, or environmental characteristics. Backtesting across multiple historical regimes provides information about model robustness, adaptability, and sensitivity to changes in the underlying data-generating process.

Stress-oriented backtesting evaluates forecasting models during historically challenging periods, including demand surges, equipment disruptions, supply shortages, and unusual seasonal conditions. Although these periods may not represent typical operations, they provide valuable evidence regarding model behavior under adverse circumstances. Such evaluation complements average performance metrics by identifying potential operational vulnerabilities.

Statistical comparisons between forecasting models must account for temporal dependence among prediction errors. Conventional significance tests that assume independent observations may produce unreliable conclusions when errors are autocorrelated or forecasting horizons overlap. Methods such as the Diebold--Mariano test and block bootstrap procedures can support more appropriate assessments under suitable statistical assumptions.

Backtesting results remain subject to statistical uncertainty because historical evaluation periods represent limited samples of possible operating conditions. Confidence intervals around performance metrics can help distinguish meaningful model improvements from random variation. Dependence-aware uncertainty estimation is particularly important when the number of forecasting origins is limited or the underlying time series exhibits persistent temporal relationships.

Computational efficiency represents a practical consideration when backtesting complex forecasting models. Repeated model training across numerous historical forecasting origins can require substantial processing time and computational resources. Parallel evaluation, incremental learning, appropriate step-size selection, and efficient model caching can reduce evaluation costs without compromising the integrity of temporal validation.

Reproducible backtesting requires comprehensive documentation of dataset versions, forecasting origins, training window lengths, evaluation horizons, preprocessing procedures, model configurations, and metric definitions. Random seeds and software environment information should also be recorded where applicable. Consistent experimental configurations allow forecasting results to be independently verified and compared across different model development stages.

In production environments, historical backtesting should be complemented by ongoing evaluation of forecasts generated during actual operations. Predictions must be recorded before corresponding outcomes become available, enabling unbiased comparison with subsequently observed values. Continuous monitoring can identify performance degradation, emerging concept drift, calibration failures, and differences between historical evaluation assumptions and operational conditions.

Ultimately, time series backtesting establishes a rigorous foundation for evaluating forecasting models under realistic temporal constraints. By preserving chronological ordering, preventing information leakage, reproducing operational retraining strategies, and evaluating multiple historical forecasting scenarios, backtesting provides meaningful evidence of predictive reliability. Combined with appropriate baselines, complementary metrics, and continuous monitoring, it supports dependable forecasting systems and informed operational decision-making.

시계열 백테스팅(Time Series Backtesting)은 과거의 예측 시나리오(Historical Prediction Scenario)를 시뮬레이션하여 예측 모델(Forecasting Model)의 성능을 평가하는 체계적인 평가 방법론(Systematic Evaluation Methodology)이다. 관측값을 학습 데이터셋과 테스트 데이터셋으로 무작위 분할할 수 있는 기존 회귀 평가(Regression Evaluation)와 달리, 시계열 백테스팅은 시간적 순서(Chronological Ordering)를 유지한다. 이러한 접근 방식은 실무자가 이전에 관측하지 못한 미래 관측값에 예측 모델을 적용했을 때 어떠한 성능을 나타냈을지를 추정할 수 있도록 한다.

시계열 백테스팅의 기본 원칙은 예측 모델이 예측 시점에 이용 가능한 정보만을 사용하여 예측값을 생성해야 한다는 것이다. 과거 관측값(Historical Observation)은 모델 매개변수(Model Parameter)를 추정하는 데 사용되며, 이후의 관측값은 성능 평가(Performance Evaluation)를 위해 별도로 유지된다. 이러한 시간적 분리(Temporal Separation)는 현실적인 예측 조건을 재현하고 미래 정보가 측정된 예측 성능을 인위적으로 향상시키는 것을 방지한다.

시계열 관측값(Time Series Observation)은 자기상관성(Autocorrelation), 추세(Trend), 계절성(Seasonality), 반복적인 운영 패턴(Recurring Operational Pattern)을 포함한 시간적 의존성(Temporal Dependency)을 나타내는 경우가 많다. 이러한 의존성은 기존의 여러 무작위 표본 추출(Random Sampling) 및 검증 절차(Validation Procedure)의 기저 가정을 위반한다. 관측값을 학습 데이터셋과 테스트 데이터셋에 무작위로 분배하면 예측 모델이 미래 정보에 노출되어 일반화 성능(Generalization Performance)에 대한 지나치게 낙관적인 추정 결과가 발생할 수 있다.

정보 누출(Information Leakage)은 시계열 평가(Time Series Evaluation)에서 가장 중요한 위험 요소 중 하나이다. 정보 누출은 실제 예측 시점에 이용할 수 없는 정보가 모델 학습(Model Training), 특성 공학(Feature Engineering), 전처리(Preprocessing), 예측값 생성(Prediction Generation)에 영향을 미칠 때 발생한다. 상대적으로 미묘한 정보 누출 메커니즘도 평가 지표를 상당히 부풀릴 수 있으며, 예측 정확도(Predictive Accuracy)와 운영 준비도(Operational Readiness)에 관한 잘못된 결론을 초래할 수 있다.

예측 기준 시점(Forecasting Origin)은 예측값이 생성되는 특정 과거 시점을 나타낸다. 예측 모델에서 사용되는 모든 관측값과 외부 정보(External Information)는 해당 기준 시점 또는 그 이전에 이용할 수 있어야 한다. 예측 지평(Forecasting Horizon)은 예측 기준 시점과 예측 대상 미래 관측값 사이의 시간적 거리(Temporal Distance)를 정의하며, 평가 절차의 운영 범위(Operational Scope)를 설정한다.

예를 들어 예측 모델은 1월부터 9월까지의 일일 수요 관측값(Daily Demand Observation)을 사용하여 10월의 예측값을 생성할 수 있다. 9월의 마지막 날은 예측 기준 시점을 나타내며, 이후 10월의 날짜들은 평가 지평(Evaluation Horizon)을 구성한다. 이러한 예측값을 실제 10월의 관측값과 비교하면 지정된 정보 제약 조건(Information Constraint)하에서 과거 예측 성능(Historical Forecasting Performance)을 추정할 수 있다.

가장 단순한 시계열 평가 접근 방식은 시간 순서 기반 홀드아웃 검증(Chronological Holdout Validation)이다. 이러한 방법론에서는 과거 관측값을 이전 학습 기간(Training Period)과 이후 테스트 기간(Test Period)으로 분할한다. 모델은 이전 관측값을 사용하여 학습되고 이후 관측값을 기준으로 평가된다. 이러한 접근 방식은 계산 효율성(Computational Efficiency)이 높고 시간적 순서를 유지하므로 예비 예측 실험(Preliminary Forecasting Experiment)에 적합하다.

그러나 시간 순서 기반 홀드아웃 검증은 단일 과거 예측 시나리오에 기반한 성능 추정값만을 제공한다. 선택된 테스트 기간에는 비정상적으로 안정적인 조건, 예외적인 교란(Exceptional Disturbance), 계절적 변동(Seasonal Fluctuation), 구조적 변화(Structural Change)가 포함될 수 있다. 결과적으로 평가 결과는 선택된 시간적 경계(Temporal Boundary)에 크게 의존할 수 있으며, 서로 다른 운영 조건에 걸친 예측 성능을 충분히 표현하지 못할 수 있다.

이동 기준 시점 백테스팅(Rolling-Origin Backtesting)은 여러 과거 예측 기준 시점에 걸쳐 예측 모델을 평가함으로써 이러한 한계를 해결한다. 각 기준 시점에서 모델은 해당 시점에 이용 가능한 정보를 사용하여 사전에 정의된 미래 예측 지평에 대한 예측값을 생성한다. 이후 예측 기준 시점을 앞으로 이동시키고 평가 과정을 반복하여 여러 집합의 과거 예측값과 이에 대응하는 관측 결과(Observed Outcome)를 생성한다.

확장 윈도우 백테스팅(Expanding-Window Backtesting)은 이동 기준 시점 평가(Rolling-Origin Evaluation)의 일반적인 구현 방식이다. 이러한 접근 방식에서는 학습 데이터셋의 시작점(Starting Point)이 고정된 상태로 종료점(Ending Point)이 점진적으로 앞으로 이동한다. 각 반복 과정에서 새롭게 이용할 수 있게 된 과거 관측값이 학습 데이터셋에 통합되므로 예측 모델은 점차 증가하는 과거 정보의 양을 활용할 수 있다.

36개월의 관측값을 포함하는 시계열을 고려해 보자. 확장 윈도우 절차는 처음 12개월의 데이터를 사용하여 모델을 학습하고 13번째 달에 대한 예측값을 평가할 수 있다. 다음 반복에서는 처음 13개월의 데이터를 사용하여 14번째 달을 예측한다. 이러한 과정은 이용 가능한 평가 기간이 모두 소진될 때까지 계속되며, 점진적으로 증가하는 학습 데이터셋에서 생성된 일련의 과거 예측값(Historical Forecast)을 제공한다.

확장 윈도우 평가(Expanding-Window Evaluation)는 과거 관측값이 장기간에 걸쳐 유용한 정보를 유지하는 경우에 특히 적합하다. 더 큰 학습 데이터셋에서 이점을 얻는 예측 모델은 추가적인 관측값을 이용할 수 있게 됨에 따라 매개변수 추정(Parameter Estimation)을 개선할 수 있다. 그러나 기저 데이터 생성 과정(Underlying Data-Generating Process)이 시간에 따라 상당히 변화하는 경우, 점점 더 오래된 과거 관측값을 포함하는 것은 모델의 적응성(Adaptability)을 감소시킬 수 있다.

슬라이딩 윈도우 백테스팅(Sliding-Window Backtesting)은 일반적으로 이동 윈도우 백테스팅(Rolling-Window Backtesting)이라고도 하며, 예측 기준 시점을 앞으로 이동시키면서 고정된 학습 윈도우 길이(Fixed Training Window Length)를 유지한다. 새로운 관측값을 이용할 수 있게 되면 오래된 관측값은 제거된다. 이러한 접근 방식은 각 예측 반복 과정에서 일관된 양의 과거 정보를 사용하도록 보장하고 최근 운영 조건(Recent Operating Condition)에 더욱 높은 중요도를 부여한다.

예를 들어 슬라이딩 윈도우 평가 절차(Sliding-Window Evaluation Procedure)는 가장 최근 12개월의 관측값을 사용하여 다음 달의 예측값을 생성할 수 있다. 예측 기준 시점을 한 달 앞으로 이동시킨 후 가장 오래된 달의 데이터는 제거되고 새롭게 이용할 수 있는 달의 데이터가 통합된다. 따라서 전체 백테스팅 절차에 걸쳐 학습 윈도우(Training Window)는 12개월로 고정된다.

슬라이딩 윈도우 평가(Sliding-Window Evaluation)는 예측 응용 분야에서 개념 드리프트(Concept Drift), 구조적 변화, 진화하는 운영 환경(Evolving Operational Environment)이 나타나는 경우에 특히 유용하다. 학습 데이터를 최근 관측값으로 제한하면 변화하는 관계에 대한 적응성을 향상시킬 수 있다. 그럼에도 불구하고 지나치게 짧은 학습 윈도우는 유용한 계절적 정보(Seasonal Information)를 제거하고 통계적 신뢰성(Statistical Reliability)을 감소시키며 일시적인 변동(Temporary Fluctuation)에 대한 민감도(Sensitivity)를 증가시킬 수 있다.

확장 윈도우 백테스팅과 슬라이딩 윈도우 백테스팅 사이의 선택은 의도된 배포 전략(Deployment Strategy)을 반영해야 한다. 실제 운영 예측 시스템(Production Forecasting System)이 과거 학습 데이터를 지속적으로 축적한다면 확장 윈도우 평가는 현실적인 표현을 제공한다. 시스템이 최근 관측값만을 사용하여 주기적으로 재학습한다면 슬라이딩 윈도우 평가가 실제 운영 학습 및 예측 과정(Operational Learning and Prediction Process)을 더욱 정확하게 재현한다.

학습 윈도우 길이(Training Window Length)는 시계열 백테스팅에서 중요한 구성 매개변수(Configuration Parameter)를 나타낸다. 더 긴 윈도우는 추세, 계절적 패턴(Seasonal Pattern), 복잡한 모델 매개변수를 추정하기 위한 더 많은 관측값을 제공한다. 더 짧은 윈도우는 변화하는 조건에 대한 대응성(Responsiveness)을 향상시킬 수 있지만 추정 안정성(Estimation Stability)을 감소시킬 수 있다. 적절한 윈도우 선택을 위해서는 과거 정보의 유지(Historical Information Retention)와 운영 적응성에 대한 요구 사이의 균형을 고려해야 한다.

초기 학습 기간(Initial Training Period)은 신뢰할 수 있는 모델 추정을 지원하기에 충분한 관측값을 포함해야 한다. 연간 계절성(Annual Seasonality)을 포함하는 예측 문제에서는 여러 계절적 주기(Seasonal Cycle)를 포함하는 학습 윈도우가 선호되는 경우가 많다. 광범위한 특성 공학, 대규모 매개변수 집합(Parameter Set), 복잡한 시간적 표현(Temporal Representation)을 요구하는 모델은 단순한 통계적 예측 방법(Statistical Forecasting Method)보다 상당히 긴 초기 학습 기간을 요구할 수 있다.

예측 지평 선택(Forecasting Horizon Selection)은 운영 요구사항(Operational Requirement)에 직접적으로 대응해야 한다. 재고 보충 시스템(Inventory Replenishment System)은 수주 이후의 예측값을 요구할 수 있는 반면, 산업 모니터링 시스템(Industrial Monitoring System)은 수분 또는 수시간에 걸친 예측값을 요구할 수 있다. 모델의 의도된 응용 분야가 상당히 긴 예측 지평에 대한 정확한 예측을 요구하는 경우, 단일 단계 선행 예측(One-Step-Ahead Forecast)만을 평가하면 잘못된 결론을 초래할 수 있다.

다중 단계 예측(Multi-Step Forecasting)은 예측 지평에 따라 예측 불확실성(Predictive Uncertainty)과 오차 전파(Error Propagation)가 증가할 수 있기 때문에 추가적인 평가 고려사항을 도입한다. 재귀적 예측 방법(Recursive Forecasting Method)은 이전에 예측된 값을 사용하여 후속 예측값을 생성하는 반면, 직접 예측 방법(Direct Forecasting Method)은 개별 미래 예측 지평을 독립적으로 추정한다. 백테스팅은 이에 대응하는 오차 누적(Error Accumulation)과 불확실성 특성(Uncertainty Characteristic)을 포착하기 위해 실제 예측 전략을 재현해야 한다.

연속적인 예측 기준 시점 사이의 이동 간격(Step Size)은 과거 예측값이 얼마나 자주 생성되는지를 결정한다. 하나의 관측값에 해당하는 이동 간격은 연속적인 시간 지점에 걸친 상세한 평가를 제공하는 반면, 더 큰 이동 간격은 계산 요구사항(Computational Requirement)을 감소시킨다. 선택된 이동 간격은 실제 운영 예측 빈도(Operational Forecasting Frequency)를 반영하고 관련 과거 조건을 충분히 포함할 수 있어야 한다.

중첩 예측 지평(Overlapping Forecasting Horizon)은 연속적인 예측 기준 시점이 일부 동일한 미래 관측값에 대한 예측값을 생성할 때 발생한다. 이러한 접근 방식은 서로 다른 선행 시간(Lead Time)에서의 예측 성능에 관한 유용한 정보를 제공하지만, 결과적으로 발생하는 예측 오차는 통계적 의존성(Statistical Dependency)을 나타낼 수 있다. 평가 절차는 불확실성을 추정하거나 경쟁하는 예측 모델을 비교할 때 이러한 의존성을 고려해야 한다.

비중첩 평가 윈도우(Nonoverlapping Evaluation Window)는 동일한 관측값에 대한 반복적인 평가를 감소시키는 것이 바람직한 경우에 대안을 제공한다. 예를 들어 7일간의 예측값을 생성하는 예측 시스템은 각 반복 과정 사이에서 예측 기준 시점을 7일씩 앞으로 이동시킬 수 있다. 이러한 구성은 계산 요구사항과 중첩 예측 오차(Overlapping Forecast Error)를 감소시키지만, 개별 예측 기준 시점에 걸친 성능에 대해서는 상대적으로 덜 상세한 정보를 제공할 수 있다.

운영상 제약 조건(Operational Constraint)으로 인해 최근 관측값에 즉시 접근할 수 없는 경우, 학습 기간과 평가 기간 사이에 시간적 간격(Temporal Gap)을 도입할 수 있다. 데이터 수집 지연(Data Collection Delay), 보고 일정(Reporting Schedule), 처리 요구사항(Processing Requirement), 목표값 이용 가능성(Target Availability)은 관측 타임스탬프(Observation Timestamp)와 실제 정보 이용 가능 시점 사이에 차이를 발생시킬 수 있다. 이러한 지연을 백테스팅에 반영하면 현실적인 예측 조건을 재현하는 데 도움이 된다.

목표 변수가 미래 구간에 걸쳐 누적되는 결과를 나타내는 경우에도 시간적 간격은 중요하다. 학습 관측값에는 명목 학습 종료 시점(Nominal Training Cutoff) 이후에 발생하는 사건에 의존하여 계산되는 레이블(Label)이 포함될 수 있다. 이러한 관측값을 제거하는 퍼징(Purging)은 중첩된 목표값 정보(Overlapping Target Information)가 학습 과정에 유입되는 것을 방지하고 모델 추정 과정에서 평가 데이터를 실제로 이용할 수 없는 상태로 유지하도록 보장한다.

특성 공학(Feature Engineering)은 시간적 정보 이용 가능성(Temporal Information Availability)에 대한 엄격한 주의를 기울여 수행해야 한다. 지연 관측값(Lagged Observation), 이동 평균(Rolling Average), 과거 통계량(Historical Statistic), 계절성 지표(Seasonal Indicator)는 예측 특성(Forecasting Feature)으로 자주 사용된다. 이러한 특성은 잘못 정렬된 계산을 통해 미래 관측값을 포함하는 대신 해당 예측 기준 시점에 이용 가능한 정보만을 사용하여 계산해야 한다.

이동 통계량(Rolling Statistic)은 시계열 파이프라인(Time Series Pipeline)에서 정보 누출을 발생시키는 일반적인 원인이다. 예를 들어 중심 이동 평균(Centered Moving Average)은 이전 시간 지점과 이후 시간 지점의 관측값을 모두 포함한다. 이러한 통계량은 사후 분석(Retrospective Analysis)에 유용할 수 있지만, 예측값을 생성할 때 필요한 모든 관측값을 실제로 이용할 수 있는 경우가 아니라면 실시간 예측 특성(Real-Time Forecasting Feature)으로 직접 사용할 수 없다.

데이터 전처리 절차(Data Preprocessing Procedure)도 각 백테스팅 반복 과정의 경계를 준수해야 한다. 정규화(Normalization), 표준화(Standardization), 결측값 대체(Missing-Value Imputation), 차원 축소(Dimensionality Reduction), 특성 선택(Feature Selection)은 각각에 대응하는 학습 데이터셋만을 사용하여 적합해야 한다. 전체 과거 데이터셋에서 추정된 전처리 변환(Preprocessing Transformation)을 적용하면 예측 모델이 미래 평가 기간의 정보에 간접적으로 노출될 수 있다.

외부 설명 변수(External Explanatory Variable)는 과거 시점에서의 이용 가능성에 대한 신중한 고려를 요구한다. 달력 정보(Calendar Information)와 예정된 사건(Scheduled Event)은 사전에 알려져 있을 수 있지만, 미래 기상 조건(Future Weather Condition), 시장 가격(Market Price), 고객 수요 지표(Customer Demand Indicator)는 예측 기준 시점에 이용할 수 없을 수 있다. 백테스팅은 실제로 알려진 미래 공변량(Known Future Covariate)과 별도의 예측 또는 과거 예측 기록(Historical Forecast Archive)이 필요한 변수를 구분해야 한다.

과거 데이터 수정(Historical Data Revision)은 현실적인 예측 평가에서 또 다른 중요한 문제를 발생시킨다. 경제 지표(Economic Indicator), 운영 기록(Operational Record), 센서 측정값(Sensor Measurement)은 최초 공개 이후 수정될 수 있다. 실제 예측 시스템이 예비 관측값(Preliminary Observation) 또는 불완전한 관측값에만 접근할 수 있었던 경우, 백테스팅에서 수정된 과거 값을 사용하면 지나치게 낙관적인 성능 추정값을 생성할 수 있다.

시점 기준 데이터 관리(Point-in-Time Data Management)는 특정 과거 타임스탬프에서 이용할 수 있었던 관측값의 버전을 보존함으로써 이러한 문제를 해결한다. 이러한 데이터셋은 백테스팅 절차가 각 예측 기준 시점과 관련된 실제 정보 환경(Actual Information Environment)을 재구성할 수 있도록 한다. 이러한 기능은 금융 예측(Financial Forecasting), 산업 운영(Industrial Operation), 공급망 관리(Supply Chain Management), 지연되거나 수정되는 정보를 포함하는 기타 응용 분야에서 특히 중요하다.

모델 재학습 빈도(Model Retraining Frequency)는 백테스팅 구성에 명시적으로 반영되어야 한다. 일부 예측 시스템은 새로운 관측값을 이용할 수 있게 될 때마다 재학습을 수행하는 반면, 다른 시스템은 매주, 매월 또는 성능 저하(Performance Degradation)가 감지되는 경우에만 모델 매개변수를 업데이트한다. 실제 운영 환경에서 실행 가능한 빈도보다 더 자주 재학습하는 조건으로 모델을 평가하면 실질적인 예측 능력(Practical Forecasting Capability)을 과대 추정할 수 있다.

하이퍼파라미터 최적화(Hyperparameter Optimization)는 평가 편향(Evaluation Bias)을 방지하기 위해 추가적인 시간적 분리를 요구한다. 최종 백테스팅 결과를 반복적으로 검토하여 모델 구성을 선택하면 평가 기간에 간접적으로 과적합(Overfitting)될 수 있다. 중첩 시간적 검증(Nested Temporal Validation)은 과거 학습 기간 내부에서 하이퍼파라미터 선택(Hyperparameter Selection)을 수행하면서 성능 평가를 위한 별도의 외부 평가 윈도우(Outer Evaluation Window)를 유지함으로써 더욱 신뢰할 수 있는 접근 방식을 제공한다.

최종 시간 순서 기반 테스트 기간(Final Chronological Test Period)은 이상적으로 모델 개발(Model Development), 특성 선택, 하이퍼파라미터 최적화로부터 독립적으로 유지되어야 한다. 예측 방법론이 확립되면 이전에 사용되지 않은 이러한 기간은 일반화 성능에 대한 추가적인 추정값을 제공한다. 최종 테스트 결과에 대응하여 모델을 반복적으로 수정하면 해당 평가의 독립성(Independence)이 훼손되고 선택 편향(Selection Bias)이 증가한다.

기준 예측 모델(Baseline Forecasting Model)은 백테스팅 결과를 해석하기 위한 필수적인 참조 기준(Reference Point)을 제공한다. 지속성 예측(Persistence Forecasting)은 미래 관측값이 가장 최근 관측값과 동일하게 유지될 것으로 예측하는 반면, 계절적 단순 예측(Seasonal Naive Forecasting)은 이전의 대응하는 계절적 기간에서 관측된 값을 사용한다. 더욱 복잡한 예측 모델은 이러한 단순하고 계산 효율적인 대안에 비해 의미 있는 성능 향상을 입증해야 한다.

시계열이 강한 추세 또는 계절적 패턴을 나타내는 경우에는 기준 모델 비교(Baseline Comparison)가 특히 중요하다. 정교한 예측 모델은 표면적으로 만족스러운 오차 지표(Error Metric)를 달성하면서도 단순한 계절적 예측 전략에 비해 거의 개선되지 않은 성능을 제공할 수 있다. 운영상 의미 있는 기준 모델에 대한 상대적 성능(Relative Performance)을 평가하면 추가적인 모델 복잡도(Model Complexity)가 실질적인 예측 가치(Forecasting Value)를 제공하는지를 확립하는 데 도움이 된다.

평균 절대 오차(Mean Absolute Error, MAE), 평균 제곱 오차(Mean Squared Error, MSE), 평균 제곱근 오차(Root Mean Squared Error, RMSE)는 백테스팅 과정에서 생성된 점 예측(Point Prediction)을 평가하는 데 일반적으로 사용된다. MAE는 평균 절대 편차를 측정하는 반면, MSE와 RMSE는 제곱 페널티(Squared Penalty)를 통해 더 큰 예측 오차를 강조한다. 적절한 평가 지표를 선택하려면 목표값의 측정 단위, 운영 허용 오차(Operational Tolerance), 심각한 예측 실패(Forecasting Failure)의 결과를 고려해야 한다.

MAPE, SMAPE, WAPE와 같은 백분율 기반 평가 지표(Percentage-Based Metric)는 상대적 예측 정확도(Relative Forecasting Accuracy)에 대한 상호 보완적인 관점을 제공한다. 이러한 지표는 평가에 서로 다른 목표값 크기를 가지는 여러 제품, 지리적 지역 또는 장비 범주가 포함되는 경우에 특히 유용하다. 이러한 지표를 적용하려면 모든 백테스팅 반복 과정에 걸쳐 일관된 분모 정의(Denominator Definition), 0값 처리 정책(Zero-Value Handling Policy), 집계 전략(Aggregation Strategy)이 필요하다.

척도 독립적 평가(Scale-Independent Evaluation)는 평균 절대 척도화 오차(Mean Absolute Scaled Error, MASE)를 통해서도 지원할 수 있다. 이러한 평가 지표는 학습 관측값에서 계산된 적절한 단순 예측 방법(Naive Forecasting Method)의 평균 절대 오차를 사용하여 예측 MAE를 정규화한다. MASE는 과거 기준 예측 성능(Historical Baseline Forecasting Performance)에 대한 의미 있는 참조 기준을 제공하면서 서로 다른 척도를 가진 시계열 사이의 비교를 용이하게 한다.

확률적 예측 모델(Probabilistic Forecasting Model)은 기존 점 예측 정확도(Point Prediction Accuracy)를 넘어서는 평가 방법을 요구한다. 분위수 손실(Quantile Loss), 핀볼 손실(Pinball Loss), 예측 구간 포함률(Prediction Interval Coverage), 구간 점수(Interval Score), 연속 순위 확률 점수(Continuous Ranked Probability Score, CRPS)는 여러 과거 예측 기준 시점에 걸쳐 계산할 수 있다. 이러한 지표는 예측된 불확실성 분포(Uncertainty Distribution)가 관측 결과를 정확하게 표현하고 운영상 유용한 불확실성 추정값을 제공하는지를 평가한다.

예측 지평별 평가(Horizon-Specific Evaluation)는 각 예측 지평에 대한 예측 성능을 개별적으로 계산한다. 모델은 우수한 단일 단계 선행 예측 정확도(One-Step-Ahead Accuracy)를 나타내면서도 더 긴 예측 지평에서는 상당한 성능 저하를 나타낼 수 있다. 개별 예측 지평에 걸친 성능을 보고하면 예측 모델의 시간적 한계(Temporal Limitation)를 식별하는 데 도움이 되며, 특정 운영 계획 요구사항(Operational Planning Requirement)에 따른 모델 선택을 지원한다.

백테스팅 결과의 집계(Aggregation of Backtesting Results)는 평가 구조(Evaluation Structure)에 대한 신중한 고려를 요구한다. 평가 지표는 여러 예측 기준 시점에 걸쳐 평균을 계산하거나, 생성된 모든 예측값에 대해 계산하거나, 목표값의 규모와 운영 우선순위(Operational Priority)에 따라 가중치를 부여할 수 있다. 서로 다른 집계 방법(Aggregation Method)은 특히 평가 윈도우가 서로 다른 수의 관측값 또는 상당히 다른 목표값 분포를 포함하는 경우 서로 다른 모델 순위(Model Ranking)를 생성할 수 있다.

백테스팅은 전역 집계 지표(Global Aggregate Metric)에만 의존하는 대신 관련 운영 하위 그룹(Operational Subgroup)에 걸친 예측 성능을 평가해야 한다. 계절적 기간, 제품 범주, 장비 유형, 지리적 지역, 수요 수준에 대한 개별 분석은 체계적인 성능 취약점(Systematic Performance Weakness)을 드러낼 수 있다. 이러한 하위 그룹 평가(Subgroup Evaluation)는 예측 오차가 서로 다른 응용 환경에서 상이한 운영상 결과를 초래하는 경우에 필수적이다.

구조적 단절(Structural Break)과 개념 드리프트는 과거 예측 성능에 상당한 영향을 미칠 수 있다. 안정적인 기간에 우수한 성능을 나타내는 모델도 시장 조건(Market Condition), 생산 공정(Production Process), 환경 특성(Environmental Characteristic)이 변화한 이후에는 성능이 급격하게 저하될 수 있다. 여러 과거 체제(Historical Regime)에 걸친 백테스팅은 모델 강건성(Model Robustness), 적응성, 기저 데이터 생성 과정의 변화에 대한 민감도에 관한 정보를 제공한다.

스트레스 중심 백테스팅(Stress-Oriented Backtesting)은 수요 급증(Demand Surge), 장비 운영 중단(Equipment Disruption), 공급 부족(Supply Shortage), 비정상적인 계절적 조건을 포함하는 과거의 어려운 기간에 예측 모델을 평가한다. 이러한 기간은 일반적인 운영 상황을 대표하지 않을 수 있지만, 불리한 조건(Adverse Circumstance)에서 모델이 나타내는 동작에 관한 유용한 근거를 제공한다. 이러한 평가는 잠재적인 운영 취약점(Operational Vulnerability)을 식별함으로써 평균 성능 지표를 보완한다.

예측 모델 사이의 통계적 비교(Statistical Comparison)는 예측 오차 사이의 시간적 의존성을 고려해야 한다. 독립적인 관측값을 가정하는 기존 유의성 검정(Significance Test)은 오차에 자기상관성이 존재하거나 예측 지평이 중첩되는 경우 신뢰할 수 없는 결론을 생성할 수 있다. 디볼드-마리아노 검정(Diebold--Mariano Test)과 블록 부트스트랩 절차(Block Bootstrap Procedure) 같은 방법은 적절한 통계적 가정하에서 더욱 타당한 평가를 지원할 수 있다.

과거 평가 기간은 발생 가능한 운영 조건의 제한된 표본을 나타내므로 백테스팅 결과는 여전히 통계적 불확실성(Statistical Uncertainty)의 영향을 받는다. 성능 지표에 대한 신뢰 구간(Confidence Interval)은 의미 있는 모델 성능 향상과 무작위 변동(Random Variation)을 구분하는 데 도움이 된다. 의존성 인식 불확실성 추정(Dependence-Aware Uncertainty Estimation)은 예측 기준 시점의 수가 제한적이거나 기저 시계열이 지속적인 시간적 관계(Persistent Temporal Relationship)를 나타내는 경우에 특히 중요하다.

계산 효율성은 복잡한 예측 모델에 대한 백테스팅을 수행할 때 실질적인 고려사항을 나타낸다. 수많은 과거 예측 기준 시점에 걸친 반복적인 모델 학습은 상당한 처리 시간(Processing Time)과 계산 자원(Computational Resource)을 요구할 수 있다. 병렬 평가(Parallel Evaluation), 점진적 학습(Incremental Learning), 적절한 이동 간격 선택(Step-Size Selection), 효율적인 모델 캐싱(Model Caching)은 시간적 검증의 무결성(Integrity)을 훼손하지 않으면서 평가 비용(Evaluation Cost)을 감소시킬 수 있다.

재현 가능한 백테스팅(Reproducible Backtesting)을 위해서는 데이터셋 버전(Dataset Version), 예측 기준 시점, 학습 윈도우 길이, 평가 지평, 전처리 절차, 모델 구성(Model Configuration), 평가 지표 정의(Metric Definition)에 대한 종합적인 문서화(Documentation)가 필요하다. 해당되는 경우 난수 시드(Random Seed)와 소프트웨어 환경 정보(Software Environment Information)도 기록해야 한다. 일관된 실험 구성(Experimental Configuration)은 예측 결과를 독립적으로 검증하고 서로 다른 모델 개발 단계(Model Development Stage)에 걸쳐 비교할 수 있도록 한다.

실제 운영 환경(Production Environment)에서는 과거 백테스팅을 실제 운영 중에 생성된 예측값에 대한 지속적인 평가(Ongoing Evaluation)로 보완해야 한다. 예측값은 대응하는 결과를 이용할 수 있게 되기 전에 기록되어야 하며, 이를 통해 이후에 관측된 값과 편향 없는 비교(Unbiased Comparison)를 수행할 수 있다. 지속적인 모니터링(Continuous Monitoring)은 성능 저하, 새롭게 발생하는 개념 드리프트, 보정 실패(Calibration Failure), 과거 평가 가정과 실제 운영 조건 사이의 차이를 식별할 수 있다.

궁극적으로 시계열 백테스팅(Time Series Backtesting)은 현실적인 시간적 제약 조건(Temporal Constraint)하에서 예측 모델을 평가하기 위한 엄격한 기반을 확립한다. 시간적 순서를 유지하고, 정보 누출을 방지하며, 실제 운영 재학습 전략(Operational Retraining Strategy)을 재현하고, 여러 과거 예측 시나리오를 평가함으로써 백테스팅은 예측 신뢰성(Predictive Reliability)에 대한 의미 있는 근거를 제공한다. 적절한 기준 모델, 보완적 평가 지표(Complementary Evaluation Metric), 지속적인 모니터링과 결합하면 신뢰할 수 있는 예측 시스템(Dependable Forecasting System)과 정보 기반 운영 의사결정(Informed Operational Decision-Making)을 지원한다.

## 03.07 Forecasting Benchmarking [w/Code]

![](images/image11.png){width="7.268055555555556in" height="7.268055555555556in"}

Forecasting benchmarking is a systematic process for evaluating and comparing forecasting models under standardized experimental conditions. Its primary objective is to determine how effectively different forecasting methods predict future observations while maintaining consistency in datasets, evaluation protocols, forecasting horizons, and performance metrics. Benchmarking provides a reliable foundation for model selection and practical deployment.

Unlike isolated model evaluation, forecasting benchmarking emphasizes comparative performance against meaningful reference methods. A forecasting model may achieve apparently satisfactory prediction accuracy without demonstrating improvements over simpler alternatives. Benchmarking addresses this limitation by establishing common evaluation conditions that reveal whether additional model complexity produces genuine predictive and operational value.

A reliable forecasting benchmark begins with a clearly defined forecasting task. Important characteristics include the target variable, observation frequency, prediction horizon, available historical information, and operational constraints. These characteristics determine the appropriate evaluation methodology and ensure that competing forecasting models address the same prediction problem under equivalent information availability conditions.

Benchmark datasets should represent the statistical characteristics and operational environments relevant to the intended application. Important properties include trend, seasonality, autocorrelation, intermittent observations, missing values, structural changes, and varying uncertainty levels. Evaluating models across diverse time series helps determine whether their performance is robust or restricted to particular data characteristics.

Public forecasting competitions and benchmark datasets provide standardized environments for evaluating forecasting methodologies. Representative examples include the M4 and M5 forecasting competitions, the Monash Time Series Forecasting Archive, and datasets associated with the Tourism forecasting competition. These resources support comparative evaluation across multiple forecasting domains, observation frequencies, and prediction horizons.

The M4 forecasting competition illustrates the importance of evaluating forecasting methods across heterogeneous time series. Its dataset contains 100,000 time series representing different observation frequencies and application domains. Such large-scale evaluation helps identify forecasting approaches that demonstrate consistent performance across diverse statistical conditions rather than achieving exceptional results on narrowly selected datasets.

The M5 forecasting competition extends forecasting benchmarking into hierarchical retail demand prediction. Its evaluation framework incorporates multiple aggregation levels, intermittent demand patterns, and operationally relevant weighting strategies. This example demonstrates that forecasting benchmarks should reflect the structure of real-world decision problems rather than relying exclusively on isolated prediction accuracy measurements.

Baseline forecasting models constitute essential reference points within a benchmarking framework. Common baseline methods include historical mean forecasting, naive forecasting, seasonal naive forecasting, and drift forecasting. These methods are relatively simple to implement and computationally inexpensive, making them valuable for determining whether sophisticated forecasting models provide meaningful improvements over established reference strategies.

Naive forecasting assumes that future observations will remain equal to the most recently observed value. Seasonal naive forecasting instead predicts future observations using values from corresponding previous seasonal periods. Although these approaches are mathematically simple, they can achieve competitive performance when time series exhibit strong persistence or stable seasonal patterns, making them important benchmarking references.

Statistical forecasting models provide additional reference methods for evaluating modern machine learning approaches. Exponential smoothing, autoregressive integrated moving average models, and seasonal extensions of these techniques are widely used statistical forecasting methods. Their established mathematical foundations and relatively interpretable structures make them valuable benchmarks for assessing more complex forecasting architectures.

Machine learning forecasting benchmarks frequently include linear regression, random forests, gradient boosting, and neural network models. These methods can incorporate lagged observations, rolling statistics, external explanatory variables, and nonlinear relationships. Fair benchmarking requires that competing models receive equivalent information and that differences in feature availability do not artificially influence comparative performance.

Deep learning forecasting architectures include recurrent neural networks, temporal convolutional networks, Transformer-based models, and specialized architectures for multivariate time series prediction. Their ability to learn complex temporal representations can provide advantages in certain forecasting environments. However, their effectiveness must be established through systematic comparisons rather than assumed from architectural sophistication.

Time series foundation models introduce additional considerations into forecasting benchmarking because they may be pretrained on extensive collections of historical observations. Evaluation protocols should distinguish zero-shot forecasting, fine-tuned forecasting, and models trained entirely on benchmark-specific data. Potential overlap between pretraining datasets and benchmark evaluation periods must also be investigated and documented.

Forecasting benchmarks must preserve chronological ordering through appropriate temporal validation procedures. Randomly partitioning time series observations can introduce information leakage and produce misleading performance estimates. Rolling-origin backtesting, expanding-window evaluation, and sliding-window evaluation provide more realistic alternatives by ensuring that predictions are generated using only historically available information.

Consistent forecasting origins are essential for fair model comparison. Every competing model should generate predictions from equivalent historical cutoff points and be evaluated against the same future observations. Differences in forecasting origins, training periods, or information availability can introduce systematic advantages that obscure the actual predictive capabilities of individual forecasting methods.

The forecasting horizon should be standardized across all participating models and aligned with practical requirements. Short-term forecasting emphasizes immediate predictive accuracy, while longer-term forecasting requires reliable estimation of trends, seasonal patterns, and future uncertainty. Evaluating multiple horizons helps reveal differences in forecasting capabilities that may remain hidden within a single aggregate performance score.

Point forecasting benchmarks commonly employ Mean Absolute Error, Mean Squared Error, and Root Mean Squared Error. These metrics provide complementary information regarding average prediction deviations and sensitivity to large forecasting errors. Their interpretation must consider the measurement units and statistical characteristics of the target variable, particularly when comparing performance across differently scaled time series.

Percentage-based metrics, including MAPE, SMAPE, and WAPE, support additional comparisons of relative forecasting accuracy. However, these metrics exhibit different behaviors when observed values approach zero or when demand patterns are highly intermittent. Benchmarking protocols must establish consistent metric definitions, denominator handling procedures, and aggregation rules to prevent misleading comparisons between forecasting methods.

Mean Absolute Scaled Error, commonly abbreviated as MASE, provides a scale-independent evaluation metric by normalizing forecast errors against the historical errors of a naive forecasting method. Values below one indicate that the evaluated forecast has a lower mean absolute error than the training-based scaling reference. MASE is particularly useful when benchmarking collections of time series with different measurement units.

Root Mean Squared Scaled Error, abbreviated as RMSSE, extends scaled error evaluation by emphasizing larger forecasting deviations through squared penalties. The scaling denominator is calculated from historical naive forecast errors using training observations. RMSSE provides a useful alternative to MASE when substantial prediction failures have greater operational consequences than smaller, more frequent forecasting deviations.

Forecast skill scores quantify relative improvements over a specified baseline forecasting method. For an error metric where lower values indicate better performance, a skill score can be expressed as Skill = 1 − Error_model/Error_baseline, provided that the baseline error is positive. Positive values indicate improvement, zero indicates equivalent performance, and negative values indicate inferior performance relative to the baseline.

Probabilistic forecasting benchmarks extend evaluation beyond point prediction accuracy by assessing predicted uncertainty distributions. Quantile Loss, Pinball Loss, Interval Score, Weighted Interval Score, and Continuous Ranked Probability Score provide complementary methods for evaluating probabilistic predictions. These metrics help determine whether forecasting models generate statistically reliable and operationally informative uncertainty estimates.

Prediction interval benchmarking should consider both empirical coverage and interval width. A model may achieve high coverage by producing excessively wide intervals, while another model may generate narrow intervals that frequently exclude observed outcomes. Comparing calibration and sharpness together prevents forecasting models from receiving favorable evaluations based on only one dimension of uncertainty estimation.

Metric aggregation represents an important design decision in forecasting benchmarking. Macro-averaging assigns equal importance to individual time series, whereas pooled or volume-weighted evaluation can emphasize series containing more observations or greater operational significance. Different aggregation strategies may produce different model rankings, making transparent documentation of weighting procedures essential for reproducibility.

Hierarchical forecasting benchmarks evaluate predictions across multiple organizational or aggregation levels. For example, retail demand may be forecast at individual product, store, regional, and national levels. Evaluation should consider both forecasting accuracy and hierarchical coherence, ensuring that predictions generated at lower aggregation levels remain consistent with corresponding higher-level forecasts.

Intermittent demand forecasting requires specialized benchmarking considerations because many observations may contain zero values. Conventional percentage-based metrics can become undefined or unstable under these conditions. Scaled error metrics, aggregate demand errors, and inventory-oriented performance indicators can provide more meaningful assessments of forecasting models applied to sparse or irregular demand patterns.

Fair benchmarking also requires consistent hyperparameter optimization procedures. Models receiving substantially larger tuning budgets may achieve advantages unrelated to their underlying forecasting capabilities. Standardized computational budgets, documented search spaces, and temporally separated validation datasets help ensure that comparative results reflect model quality rather than unequal experimental resources.

Computational performance is an important dimension of practical forecasting benchmarking. Training duration, inference latency, memory consumption, hardware requirements, and model update costs should be measured alongside predictive accuracy. A forecasting model with marginally superior accuracy may be unsuitable for deployment if its computational requirements exceed available infrastructure or operational timing constraints.

Scalability benchmarking evaluates how forecasting systems perform as the number of time series, historical observations, input variables, and prediction horizons increases. Large-scale industrial forecasting applications may require thousands of predictions to be generated within limited processing windows. Measuring computational throughput and resource utilization helps determine whether forecasting methods remain practical under realistic workloads.

Robustness evaluation examines forecasting performance under challenging conditions such as missing observations, measurement noise, demand surges, structural breaks, and distribution shifts. Benchmarking across these conditions helps identify models that maintain acceptable performance when historical patterns change. Robustness assessments complement average accuracy measurements by revealing potential weaknesses in operational forecasting environments.

Statistical significance testing provides additional evidence when comparing forecasting models with relatively small performance differences. Methods such as the Diebold--Mariano test and dependence-aware bootstrap procedures can assess whether observed differences are consistent with genuine predictive improvements. Appropriate statistical assumptions must be considered because forecasting errors frequently exhibit temporal dependence and overlapping evaluation horizons.

Reproducible forecasting benchmarking requires comprehensive documentation of dataset versions, preprocessing procedures, temporal partitions, forecasting horizons, baseline definitions, model configurations, and evaluation metrics. Recording random seeds, software dependencies, and hardware specifications further improves experimental transparency and enables independent verification of reported forecasting performance.

Benchmark results should be interpreted within the context of their underlying datasets and evaluation assumptions. A model achieving the highest ranking on one benchmark may not demonstrate equivalent performance in another application domain. Differences in seasonality, data quality, operational constraints, and uncertainty characteristics can substantially influence relative model performance and practical suitability.

Production-oriented forecasting benchmarking extends comparative evaluation into operational decision-making. Forecasting accuracy should be considered alongside downstream indicators such as inventory availability, production efficiency, resource utilization, service reliability, and operational costs. This broader perspective helps determine whether improvements in statistical forecasting metrics translate into measurable practical benefits.

Continuous benchmarking enables organizations to reassess forecasting models as new observations, alternative architectures, and changing operational requirements emerge. Existing production models can be compared against candidate models using consistent temporal evaluation procedures. This approach supports controlled model replacement, performance monitoring, and systematic improvements throughout the forecasting system lifecycle.

Ultimately, forecasting benchmarking establishes a comprehensive framework for comparing predictive accuracy, uncertainty estimation, computational efficiency, robustness, and operational suitability. By combining standardized datasets, meaningful baselines, leakage-free backtesting, complementary evaluation metrics, and reproducible experimental procedures, benchmarking supports evidence-based model selection and dependable forecasting system development.

예측 벤치마킹(Forecasting Benchmarking)은 표준화된 실험 조건(Standardized Experimental Condition)에서 예측 모델(Forecasting Model)을 평가하고 비교하기 위한 체계적인 과정이다. 주요 목적은 데이터셋(Dataset), 평가 프로토콜(Evaluation Protocol), 예측 지평(Forecasting Horizon), 성능 지표(Performance Metric)의 일관성을 유지하면서 서로 다른 예측 방법이 미래 관측값을 얼마나 효과적으로 예측하는지를 판단하는 것이다. 벤치마킹은 모델 선택(Model Selection)과 실제 배포(Practical Deployment)를 위한 신뢰할 수 있는 기반을 제공한다.

개별 모델 평가(Isolated Model Evaluation)와 달리, 예측 벤치마킹은 의미 있는 참조 방법(Reference Method)에 대한 비교 성능(Comparative Performance)을 강조한다. 예측 모델은 단순한 대안에 비해 성능 향상을 입증하지 못하면서도 표면적으로 만족스러운 예측 정확도(Predictive Accuracy)를 달성할 수 있다. 벤치마킹은 추가적인 모델 복잡도(Model Complexity)가 실질적인 예측 가치(Predictive Value)와 운영 가치(Operational Value)를 제공하는지를 확인할 수 있는 공통 평가 조건(Common Evaluation Condition)을 확립함으로써 이러한 한계를 해결한다.

신뢰할 수 있는 예측 벤치마크(Forecasting Benchmark)는 명확하게 정의된 예측 작업(Forecasting Task)에서 시작된다. 중요한 특성에는 목표 변수(Target Variable), 관측 빈도(Observation Frequency), 예측 지평, 이용 가능한 과거 정보(Historical Information), 운영 제약 조건(Operational Constraint)이 포함된다. 이러한 특성은 적절한 평가 방법론(Evaluation Methodology)을 결정하며, 경쟁하는 예측 모델이 동등한 정보 이용 가능성 조건(Information Availability Condition)에서 동일한 예측 문제를 해결하도록 보장한다.

벤치마크 데이터셋(Benchmark Dataset)은 의도된 응용 분야와 관련된 통계적 특성(Statistical Characteristic)과 운영 환경(Operational Environment)을 대표해야 한다. 중요한 속성에는 추세(Trend), 계절성(Seasonality), 자기상관성(Autocorrelation), 간헐적 관측값(Intermittent Observation), 결측값(Missing Value), 구조적 변화(Structural Change), 다양한 불확실성 수준(Uncertainty Level)이 포함된다. 다양한 시계열에 걸쳐 모델을 평가하면 모델 성능이 강건한지 또는 특정 데이터 특성에만 제한되는지를 판단하는 데 도움이 된다.

공개 예측 경진대회(Public Forecasting Competition)와 벤치마크 데이터셋은 예측 방법론(Forecasting Methodology)을 평가하기 위한 표준화된 환경을 제공한다. 대표적인 사례로는 M4 및 M5 예측 경진대회(M4 and M5 Forecasting Competition), 모나시 시계열 예측 아카이브(Monash Time Series Forecasting Archive), 관광 예측 경진대회(Tourism Forecasting Competition)와 관련된 데이터셋이 있다. 이러한 자원은 여러 예측 도메인(Forecasting Domain), 관측 빈도, 예측 지평에 걸친 비교 평가(Comparative Evaluation)를 지원한다.

M4 예측 경진대회는 이질적인 시계열(Heterogeneous Time Series)에 걸쳐 예측 방법을 평가하는 것의 중요성을 보여준다. 해당 데이터셋은 서로 다른 관측 빈도와 응용 도메인(Application Domain)을 나타내는 100,000개의 시계열을 포함한다. 이러한 대규모 평가(Large-Scale Evaluation)는 제한적으로 선택된 데이터셋에서만 탁월한 결과를 달성하는 대신, 다양한 통계적 조건(Statistical Condition)에 걸쳐 일관된 성능(Consistent Performance)을 나타내는 예측 접근 방식을 식별하는 데 도움이 된다.

M5 예측 경진대회는 예측 벤치마킹을 계층적 소매 수요 예측(Hierarchical Retail Demand Forecasting)으로 확장한다. 해당 평가 프레임워크(Evaluation Framework)는 여러 집계 수준(Aggregation Level), 간헐적 수요 패턴(Intermittent Demand Pattern), 운영상 관련성이 높은 가중치 전략(Weighting Strategy)을 통합한다. 이러한 사례는 예측 벤치마크가 개별 예측 정확도 측정에만 의존하는 대신 실제 의사결정 문제(Real-World Decision Problem)의 구조를 반영해야 한다는 것을 보여준다.

기준 예측 모델(Baseline Forecasting Model)은 벤치마킹 프레임워크(Benchmarking Framework) 내에서 필수적인 참조 기준(Reference Point)을 구성한다. 일반적인 기준 방법에는 과거 평균 예측(Historical Mean Forecasting), 단순 예측(Naive Forecasting), 계절적 단순 예측(Seasonal Naive Forecasting), 드리프트 예측(Drift Forecasting)이 포함된다. 이러한 방법은 상대적으로 구현하기 쉽고 계산 비용(Computational Cost)이 낮으므로, 정교한 예측 모델이 기존 참조 전략에 비해 의미 있는 성능 향상을 제공하는지를 판단하는 데 유용하다.

단순 예측(Naive Forecasting)은 미래 관측값이 가장 최근에 관측된 값과 동일하게 유지된다고 가정한다. 반면 계절적 단순 예측(Seasonal Naive Forecasting)은 이전의 대응하는 계절적 기간에서 관측된 값을 사용하여 미래 관측값을 예측한다. 이러한 접근 방식은 수학적으로 단순하지만, 시계열이 강한 지속성(Persistence) 또는 안정적인 계절적 패턴(Stable Seasonal Pattern)을 나타내는 경우 경쟁력 있는 성능(Competitive Performance)을 달성할 수 있으므로 중요한 벤치마킹 참조 기준이 된다.

통계적 예측 모델(Statistical Forecasting Model)은 현대적인 머신러닝 접근 방식(Machine Learning Approach)을 평가하기 위한 추가적인 참조 방법을 제공한다. 지수 평활법(Exponential Smoothing), 자기회귀 누적 이동 평균 모델(Autoregressive Integrated Moving Average, ARIMA), 이러한 기법의 계절적 확장(Seasonal Extension)은 널리 사용되는 통계적 예측 방법이다. 확립된 수학적 기반(Mathematical Foundation)과 상대적으로 해석 가능한 구조(Interpretable Structure)는 이러한 모델을 더욱 복잡한 예측 아키텍처(Forecasting Architecture)를 평가하기 위한 유용한 벤치마크로 만든다.

머신러닝 예측 벤치마크(Machine Learning Forecasting Benchmark)는 선형 회귀(Linear Regression), 랜덤 포레스트(Random Forest), 경사 부스팅(Gradient Boosting), 신경망 모델(Neural Network Model)을 포함하는 경우가 많다. 이러한 방법은 지연 관측값(Lagged Observation), 이동 통계량(Rolling Statistic), 외부 설명 변수(External Explanatory Variable), 비선형 관계(Nonlinear Relationship)를 통합할 수 있다. 공정한 벤치마킹(Fair Benchmarking)을 위해서는 경쟁 모델에 동등한 정보가 제공되어야 하며, 특성 이용 가능성(Feature Availability)의 차이가 비교 성능에 인위적으로 영향을 미치지 않도록 해야 한다.

딥러닝 예측 아키텍처(Deep Learning Forecasting Architecture)에는 순환 신경망(Recurrent Neural Network, RNN), 시간적 합성곱 신경망(Temporal Convolutional Network, TCN), 트랜스포머 기반 모델(Transformer-Based Model), 다변량 시계열 예측(Multivariate Time Series Prediction)을 위한 특수 아키텍처(Specialized Architecture)가 포함된다. 복잡한 시간적 표현(Temporal Representation)을 학습하는 능력은 특정 예측 환경에서 이점을 제공할 수 있다. 그러나 이러한 모델의 효과성(Effectiveness)은 아키텍처의 정교함을 근거로 가정하는 것이 아니라 체계적인 비교(Systematic Comparison)를 통해 입증해야 한다.

시계열 기반 모델(Time Series Foundation Model)은 방대한 과거 관측값의 집합을 사용하여 사전 학습(Pretraining)될 수 있으므로 예측 벤치마킹에 추가적인 고려사항을 도입한다. 평가 프로토콜은 제로샷 예측(Zero-Shot Forecasting), 미세 조정 예측(Fine-Tuned Forecasting), 벤치마크 전용 데이터만을 사용하여 처음부터 학습된 모델을 구분해야 한다. 사전 학습 데이터셋(Pretraining Dataset)과 벤치마크 평가 기간(Benchmark Evaluation Period) 사이의 잠재적 중복(Potential Overlap)도 조사하고 문서화해야 한다.

예측 벤치마크는 적절한 시간적 검증 절차(Temporal Validation Procedure)를 통해 시간적 순서(Chronological Ordering)를 유지해야 한다. 시계열 관측값을 무작위로 분할하면 정보 누출(Information Leakage)이 발생하고 잘못된 성능 추정값(Performance Estimate)이 생성될 수 있다. 이동 기준 시점 백테스팅(Rolling-Origin Backtesting), 확장 윈도우 평가(Expanding-Window Evaluation), 슬라이딩 윈도우 평가(Sliding-Window Evaluation)는 과거 시점에 이용 가능한 정보만을 사용하여 예측값이 생성되도록 보장함으로써 더욱 현실적인 대안을 제공한다.

일관된 예측 기준 시점(Forecasting Origin)은 공정한 모델 비교(Model Comparison)를 위해 필수적이다. 모든 경쟁 모델은 동등한 과거 데이터 종료 시점(Historical Cutoff Point)에서 예측값을 생성하고 동일한 미래 관측값을 기준으로 평가되어야 한다. 예측 기준 시점, 학습 기간(Training Period), 정보 이용 가능성(Information Availability)의 차이는 개별 예측 방법의 실제 예측 능력(Predictive Capability)을 불분명하게 만드는 체계적인 이점(Systematic Advantage)을 발생시킬 수 있다.

예측 지평은 모든 참여 모델에 걸쳐 표준화되어야 하며 실제 요구사항(Practical Requirement)과 일치해야 한다. 단기 예측(Short-Term Forecasting)은 가까운 미래에 대한 예측 정확도를 강조하는 반면, 장기 예측(Long-Term Forecasting)은 추세, 계절적 패턴, 미래 불확실성(Future Uncertainty)에 대한 신뢰할 수 있는 추정을 요구한다. 여러 예측 지평을 평가하면 단일 집계 성능 점수(Aggregate Performance Score)에서는 드러나지 않을 수 있는 예측 능력의 차이를 확인하는 데 도움이 된다.

점 예측 벤치마크(Point Forecasting Benchmark)는 일반적으로 평균 절대 오차(Mean Absolute Error, MAE), 평균 제곱 오차(Mean Squared Error, MSE), 평균 제곱근 오차(Root Mean Squared Error, RMSE)를 사용한다. 이러한 지표는 평균 예측 편차(Average Prediction Deviation)와 큰 예측 오차에 대한 민감도(Sensitivity)에 관한 상호 보완적인 정보를 제공한다. 특히 서로 다른 척도를 가진 시계열에 걸쳐 성능을 비교하는 경우, 이러한 지표의 해석은 목표 변수의 측정 단위(Measurement Unit)와 통계적 특성을 고려해야 한다.

MAPE, SMAPE, WAPE를 포함하는 백분율 기반 평가 지표(Percentage-Based Metric)는 상대적 예측 정확도(Relative Forecasting Accuracy)에 대한 추가적인 비교를 지원한다. 그러나 이러한 지표는 관측값이 0에 가까워지거나 수요 패턴이 매우 간헐적인 경우 서로 다른 특성을 나타낸다. 벤치마킹 프로토콜(Benchmarking Protocol)은 예측 방법 사이의 잘못된 비교를 방지하기 위해 일관된 평가 지표 정의(Metric Definition), 분모 처리 절차(Denominator Handling Procedure), 집계 규칙(Aggregation Rule)을 확립해야 한다.

평균 절대 척도화 오차(Mean Absolute Scaled Error, MASE)는 단순 예측 방법의 과거 오차를 기준으로 예측 오차를 정규화(Normalization)함으로써 척도 독립적 평가 지표(Scale-Independent Evaluation Metric)를 제공한다. 1보다 작은 값은 평가 대상 예측의 평균 절대 오차가 학습 데이터 기반 척도화 참조값(Training-Based Scaling Reference)보다 작다는 것을 나타낸다. MASE는 서로 다른 측정 단위를 가진 시계열 집합을 벤치마킹할 때 특히 유용하다.

평균 제곱근 척도화 오차(Root Mean Squared Scaled Error, RMSSE)는 제곱 페널티(Squared Penalty)를 통해 더 큰 예측 편차를 강조함으로써 척도화 오차 평가(Scaled Error Evaluation)를 확장한다. 척도화 분모(Scaling Denominator)는 학습 관측값(Training Observation)을 사용하여 과거 단순 예측 오차로부터 계산된다. RMSSE는 심각한 예측 실패가 더 작고 빈번한 예측 편차보다 큰 운영상 결과(Operational Consequence)를 초래하는 경우 MASE에 대한 유용한 대안을 제공한다.

예측 기술 점수(Forecast Skill Score)는 지정된 기준 예측 방법에 대한 상대적인 성능 향상(Relative Performance Improvement)을 정량화한다. 낮은 값이 더 우수한 성능을 나타내는 오차 지표의 경우, 기준 오차(Baseline Error)가 양수라는 조건에서 기술 점수는 Skill = 1 − Error_model/Error_baseline으로 표현할 수 있다. 양수는 성능 향상을 나타내고, 0은 동등한 성능(Equivalent Performance)을 나타내며, 음수는 기준 모델에 비해 낮은 성능(Inferior Performance)을 나타낸다.

확률적 예측 벤치마크(Probabilistic Forecasting Benchmark)는 예측된 불확실성 분포(Predicted Uncertainty Distribution)를 평가함으로써 점 예측 정확도 이상의 영역으로 평가를 확장한다. 분위수 손실(Quantile Loss), 핀볼 손실(Pinball Loss), 구간 점수(Interval Score), 가중 구간 점수(Weighted Interval Score, WIS), 연속 순위 확률 점수(Continuous Ranked Probability Score, CRPS)는 확률적 예측을 평가하기 위한 상호 보완적인 방법을 제공한다. 이러한 지표는 예측 모델이 통계적으로 신뢰할 수 있고 운영상 유용한 불확실성 추정값(Uncertainty Estimate)을 생성하는지를 판단하는 데 도움이 된다.

예측 구간 벤치마킹(Prediction Interval Benchmarking)은 경험적 포함률(Empirical Coverage)과 구간 너비(Interval Width)를 모두 고려해야 한다. 하나의 모델은 지나치게 넓은 예측 구간을 생성함으로써 높은 포함률을 달성할 수 있으며, 다른 모델은 관측 결과를 빈번하게 포함하지 못하는 좁은 예측 구간을 생성할 수 있다. 보정(Calibration)과 첨예도(Sharpness)를 함께 비교하면 예측 모델이 불확실성 추정의 단일 측면만을 기반으로 유리한 평가를 받는 것을 방지할 수 있다.

평가 지표 집계(Metric Aggregation)는 예측 벤치마킹에서 중요한 설계 결정(Design Decision)을 나타낸다. 매크로 평균(Macro-Averaging)은 개별 시계열에 동일한 중요도를 부여하는 반면, 통합 평가(Pooled Evaluation) 또는 규모 가중 평가(Volume-Weighted Evaluation)는 더 많은 관측값을 포함하거나 운영상 중요성이 더 높은 시계열을 강조할 수 있다. 서로 다른 집계 전략(Aggregation Strategy)은 서로 다른 모델 순위(Model Ranking)를 생성할 수 있으므로, 재현성(Reproducibility)을 확보하기 위해 가중치 부여 절차(Weighting Procedure)를 투명하게 문서화하는 것이 필수적이다.

계층적 예측 벤치마크(Hierarchical Forecasting Benchmark)는 여러 조직 수준(Organizational Level) 또는 집계 수준에 걸쳐 예측값을 평가한다. 예를 들어 소매 수요(Retail Demand)는 개별 제품, 매장, 지역, 국가 수준에서 예측될 수 있다. 평가 과정에서는 예측 정확도와 계층적 정합성(Hierarchical Coherence)을 모두 고려해야 하며, 하위 집계 수준에서 생성된 예측값이 이에 대응하는 상위 수준의 예측값과 일관성을 유지하도록 보장해야 한다.

간헐적 수요 예측(Intermittent Demand Forecasting)은 많은 관측값이 0을 포함할 수 있기 때문에 특수한 벤치마킹 고려사항을 요구한다. 기존 백분율 기반 평가 지표는 이러한 조건에서 정의되지 않거나 불안정해질 수 있다. 척도화 오차 지표(Scaled Error Metric), 집계 수요 오차(Aggregate Demand Error), 재고 중심 성능 지표(Inventory-Oriented Performance Indicator)는 희소하거나 불규칙한 수요 패턴(Sparse or Irregular Demand Pattern)에 적용되는 예측 모델에 대해 더욱 의미 있는 평가를 제공할 수 있다.

공정한 벤치마킹은 일관된 하이퍼파라미터 최적화 절차(Hyperparameter Optimization Procedure)도 요구한다. 상당히 더 큰 튜닝 예산(Tuning Budget)을 제공받은 모델은 기저 예측 능력과 관련되지 않은 이점을 얻을 수 있다. 표준화된 계산 예산(Computational Budget), 문서화된 탐색 공간(Search Space), 시간적으로 분리된 검증 데이터셋(Temporally Separated Validation Dataset)은 비교 결과가 불균등한 실험 자원(Experimental Resource)이 아닌 모델 품질(Model Quality)을 반영하도록 보장하는 데 도움이 된다.

계산 성능(Computational Performance)은 실질적인 예측 벤치마킹에서 중요한 평가 차원(Evaluation Dimension)이다. 학습 소요 시간(Training Duration), 추론 지연 시간(Inference Latency), 메모리 소비량(Memory Consumption), 하드웨어 요구사항(Hardware Requirement), 모델 업데이트 비용(Model Update Cost)은 예측 정확도와 함께 측정되어야 한다. 근소하게 더 높은 정확도를 나타내는 예측 모델이라도 계산 요구사항이 이용 가능한 인프라 또는 운영 시간 제약 조건(Operational Timing Constraint)을 초과한다면 실제 배포에 적합하지 않을 수 있다.

확장성 벤치마킹(Scalability Benchmarking)은 시계열의 수, 과거 관측값, 입력 변수(Input Variable), 예측 지평이 증가함에 따라 예측 시스템이 어떠한 성능을 나타내는지를 평가한다. 대규모 산업 예측 응용 분야(Large-Scale Industrial Forecasting Application)는 제한된 처리 시간 내에 수천 개의 예측값을 생성해야 할 수 있다. 계산 처리량(Computational Throughput)과 자원 활용률(Resource Utilization)을 측정하면 현실적인 작업 부하(Realistic Workload)에서도 예측 방법이 실용성을 유지하는지를 판단하는 데 도움이 된다.

강건성 평가(Robustness Evaluation)는 관측값 누락(Missing Observation), 측정 잡음(Measurement Noise), 수요 급증(Demand Surge), 구조적 단절(Structural Break), 분포 이동(Distribution Shift)과 같은 어려운 조건에서의 예측 성능을 조사한다. 이러한 조건에 걸친 벤치마킹은 과거 패턴이 변화하더라도 허용 가능한 성능(Acceptable Performance)을 유지하는 모델을 식별하는 데 도움이 된다. 강건성 평가(Robustness Assessment)는 실제 운영 예측 환경에서 발생할 수 있는 잠재적 취약점(Potential Weakness)을 드러냄으로써 평균 정확도 측정(Average Accuracy Measurement)을 보완한다.

통계적 유의성 검정(Statistical Significance Testing)은 상대적으로 작은 성능 차이를 나타내는 예측 모델을 비교할 때 추가적인 근거를 제공한다. 디볼드-마리아노 검정(Diebold--Mariano Test)과 의존성 인식 부트스트랩 절차(Dependence-Aware Bootstrap Procedure)와 같은 방법은 관측된 성능 차이가 실질적인 예측 성능 향상과 일치하는지를 평가할 수 있다. 예측 오차는 시간적 의존성(Temporal Dependency)과 중첩된 평가 지평(Overlapping Evaluation Horizon)을 나타내는 경우가 많으므로 적절한 통계적 가정(Statistical Assumption)을 고려해야 한다.

재현 가능한 예측 벤치마킹(Reproducible Forecasting Benchmarking)을 위해서는 데이터셋 버전(Dataset Version), 전처리 절차(Preprocessing Procedure), 시간적 분할(Temporal Partition), 예측 지평, 기준 모델 정의(Baseline Definition), 모델 구성(Model Configuration), 평가 지표에 대한 종합적인 문서화(Comprehensive Documentation)가 필요하다. 난수 시드(Random Seed), 소프트웨어 의존성(Software Dependency), 하드웨어 사양(Hardware Specification)을 기록하면 실험 투명성(Experimental Transparency)을 더욱 향상시키고 보고된 예측 성능을 독립적으로 검증(Independent Verification)할 수 있다.

벤치마크 결과(Benchmark Result)는 기저 데이터셋과 평가 가정(Evaluation Assumption)의 맥락에서 해석해야 한다. 하나의 벤치마크에서 가장 높은 순위를 달성한 모델이 다른 응용 도메인에서도 동등한 성능을 나타내는 것은 아니다. 계절성, 데이터 품질(Data Quality), 운영 제약 조건, 불확실성 특성(Uncertainty Characteristic)의 차이는 상대적 모델 성능(Relative Model Performance)과 실질적인 적합성(Practical Suitability)에 상당한 영향을 미칠 수 있다.

운영 중심 예측 벤치마킹(Production-Oriented Forecasting Benchmarking)은 비교 평가를 실제 운영 의사결정(Operational Decision-Making) 영역으로 확장한다. 예측 정확도는 재고 가용성(Inventory Availability), 생산 효율성(Production Efficiency), 자원 활용률, 서비스 신뢰성(Service Reliability), 운영 비용(Operational Cost)과 같은 후속 성과 지표(Downstream Indicator)와 함께 고려해야 한다. 이러한 포괄적인 관점은 통계적 예측 지표의 개선이 측정 가능한 실질적 이점(Measurable Practical Benefit)으로 이어지는지를 판단하는 데 도움이 된다.

지속적인 벤치마킹(Continuous Benchmarking)은 새로운 관측값, 대안적 아키텍처(Alternative Architecture), 변화하는 운영 요구사항(Changing Operational Requirement)이 등장함에 따라 조직이 예측 모델을 재평가할 수 있도록 한다. 기존 운영 모델(Production Model)은 일관된 시간적 평가 절차(Temporal Evaluation Procedure)를 사용하여 후보 모델(Candidate Model)과 비교할 수 있다. 이러한 접근 방식은 예측 시스템 생애주기(Forecasting System Lifecycle) 전반에 걸쳐 통제된 모델 교체(Controlled Model Replacement), 성능 모니터링(Performance Monitoring), 체계적인 개선(Systematic Improvement)을 지원한다.

궁극적으로 예측 벤치마킹(Forecasting Benchmarking)은 예측 정확도, 불확실성 추정(Uncertainty Estimation), 계산 효율성(Computational Efficiency), 강건성(Robustness), 운영 적합성(Operational Suitability)을 비교하기 위한 종합적인 프레임워크(Comprehensive Framework)를 확립한다. 표준화된 데이터셋(Standardized Dataset), 의미 있는 기준 모델(Meaningful Baseline), 정보 누출 없는 백테스팅(Leakage-Free Backtesting), 상호 보완적인 평가 지표(Complementary Evaluation Metric), 재현 가능한 실험 절차(Reproducible Experimental Procedure)를 결합함으로써 벤치마킹은 근거 기반 모델 선택(Evidence-Based Model Selection)과 신뢰할 수 있는 예측 시스템 개발(Dependable Forecasting System Development)을 지원한다.
