**Volume 15. Evaluation and Benchmarking**

# 04. Detection and CV Metrics

## 04.00 Computer Vision Evaluation Overview

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

컴퓨터 비전 평가(Computer Vision Evaluation)는 인공지능 모델이 시각적 정보(Visual Information)를 얼마나 정확하고 신뢰성 있으며 효율적으로 해석하는지를 측정하는 체계적인 과정이다. 일반적인 분류 평가(Classification Evaluation)와 달리 컴퓨터 비전 평가는 공간적 위치 추정(Spatial Localization), 기하학적 관계(Geometric Relationships), 픽셀 수준 예측(Pixel-Level Prediction), 시간적 일관성(Temporal Consistency), 3차원 이해(Three-Dimensional Understanding)를 포함하는 경우가 많다. 이러한 특성은 시각적 인식(Visual Perception)의 복잡성을 반영하는 평가 방법을 요구한다.

컴퓨터 비전 평가의 주요 목적은 모델이 대상 응용 분야에서 요구하는 기능적 요구사항(Functional Requirements)을 충족하는지 판단하는 것이다. 모델이 뛰어난 인식 정확도(Recognition Accuracy)를 달성하더라도 부정확한 객체 경계(Object Boundary), 불안정한 추적 결과(Tracking Result), 신뢰성이 낮은 공간 측정(Spatial Measurement)을 생성할 수 있다. 따라서 평가는 단일 수치 지표(Numerical Indicator)나 종합 벤치마크 점수(Aggregate Benchmark Score)에만 의존하지 않고 다양한 성능 차원을 고려해야 한다.

컴퓨터 비전(Computer Vision)은 이미지 분류(Image Classification), 객체 탐지(Object Detection), 의미론적 분할(Semantic Segmentation), 인스턴스 분할(Instance Segmentation), 파놉틱 분할(Panoptic Segmentation), 다중 객체 추적(Multi-Object Tracking), 깊이 추정(Depth Estimation), 광학 문자 인식(Optical Character Recognition) 등 여러 기본적인 작업 유형을 포함한다. 각 작업은 서로 다른 형태의 시각적 정보 표현(Visual Information Representation)을 생성한다. 따라서 평가 방법론(Evaluation Methodology)은 모델 출력 구조, 어노테이션 형식(Annotation Format), 운영 요구사항(Operational Requirements)에 따라 선택되어야 한다.

이미지 분류(Image Classification)는 컴퓨터 비전 평가의 가장 기본적인 형태로, 모델이 입력 이미지에 하나 이상의 범주 레이블(Category Label)을 할당하는 작업이다. 정확도(Accuracy), 정밀도(Precision), 재현율(Recall), F1 점수(F1-Score), 상위 K개 정확도(Top-K Accuracy)는 분류 성능을 정량화하기 위해 일반적으로 사용된다. 그러나 이러한 지표는 일반적으로 이미지 내부에서 객체가 어디에 존재하는지 또는 모델이 객체의 공간적 경계와 관계를 정확하게 이해하는지를 평가하지 않는다.

객체 탐지(Object Detection)는 모델이 객체의 범주를 식별하고 공간적 위치를 결정하도록 요구함으로써 분류 작업을 확장한다. 예측 결과는 일반적으로 경계 상자(Bounding Box), 클래스 레이블(Class Label), 신뢰도 점수(Confidence Score)로 구성된다. 성공적인 객체 탐지는 의미론적 정확성(Semantic Correctness)과 공간적 위치 추정 요구사항(Spatial Localization Requirements)을 모두 충족해야 한다. 따라서 평가는 사전에 정의된 기하학적 기준과 분류 기준에 따라 예측 객체와 실제 정답 어노테이션(Ground-Truth Annotation)을 매칭하는 과정을 포함한다.

교집합 대 합집합 비율(Intersection over Union, IoU)은 예측 영역과 실제 정답 영역 사이의 공간적 일치도(Spatial Agreement)를 측정하는 기본적인 지표이다. 이는 두 영역의 교집합 면적(Intersection Area)을 합집합 면적(Union Area)으로 나누어 계산한다. 높은 IoU 값은 강한 기하학적 일치성(Geometric Correspondence)을 나타내며, 낮은 값은 위치 추정 오류(Localization Error)를 나타낸다. IoU 임계값(IoU Threshold)은 예측 결과가 올바른 탐지로 인정받기 위해 필요한 최소한의 공간적 일치도를 정의한다.

IoU의 여러 확장 지표는 기존 중첩 측정(Overlap Measurement) 방식의 한계를 해결한다. 일반화된 교집합 대 합집합 비율(Generalized Intersection over Union, GIoU)은 두 영역을 포함하는 최소 포괄 영역(Enclosing Region)의 기하학적 특성을 반영하며, 거리 기반 교집합 대 합집합 비율(Distance Intersection over Union, DIoU)은 경계 상자 중심 사이의 거리를 고려한다. 완전 교집합 대 합집합 비율(Complete Intersection over Union, CIoU)은 종횡비 일관성(Aspect Ratio Consistency)을 추가로 고려한다. 이러한 지표는 상호 보완적인 기하학적 정보를 제공하며 학습 목적함수(Training Objective)로도 자주 사용된다.

정밀도(Precision)와 재현율(Recall)은 객체 탐지 평가에서도 핵심적인 개념이지만, 그 해석은 공간적 매칭(Spatial Matching)에 따라 달라진다. 정밀도는 전체 예측 탐지 결과 중 유효한 실제 정답 객체와 일치하는 탐지 결과의 비율을 측정하며, 재현율은 전체 어노테이션 객체 중 성공적으로 탐지된 객체의 비율을 측정한다. 중복 예측(Duplicate Prediction), 잘못된 분류(Incorrect Classification), 불충분한 공간적 중첩(Insufficient Spatial Overlap), 미탐지 객체(Missed Object)는 이러한 측정 결과에 영향을 미친다.

신뢰도 임계값(Confidence Threshold)은 평가 또는 실제 운영에 사용하기 위해 어떤 예측 탐지 결과를 유지할 것인지 결정한다. 신뢰도 임계값을 높이면 일반적으로 수용되는 예측 결과의 수가 감소하며, 재현율이 낮아지는 대신 정밀도가 향상될 수 있다. 반대로 임계값을 낮추면 추가적인 객체를 탐지할 수 있지만 거짓 양성(False Positive)이 증가할 수 있다. 따라서 임계값 선택(Threshold Selection)은 미탐지(Missed Detection)와 잘못된 예측(Incorrect Prediction)이 초래하는 상대적인 영향을 반영해야 한다.

평균 정밀도(Average Precision, AP)는 정밀도와 재현율의 관계(Precision-Recall Relationship)를 평가함으로써 다양한 신뢰도 임계값에서의 탐지 성능을 종합적으로 나타낸다. 평균 평균 정밀도(Mean Average Precision, mAP)는 객체 범주별 평균 정밀도 값을 평균하고, 평가 프로토콜(Evaluation Protocol)에 따라 여러 IoU 임계값에 대한 결과까지 평균함으로써 이러한 개념을 확장한다. 이러한 지표는 객체 탐지 아키텍처(Detection Architecture), 학습 전략(Training Strategy), 데이터셋 구성(Dataset Configuration)을 비교하기 위한 표준화된 측정 기준을 제공한다.

PASCAL VOC와 COCO 같은 벤치마킹 프로토콜(Benchmarking Protocol)은 객체 탐지 평가를 위한 널리 인정된 표준 규칙을 제공한다. PASCAL VOC는 전통적으로 0.50의 IoU 임계값을 사용하여 평균 정밀도(AP)를 평가하는 반면, COCO는 0.50부터 0.95까지 0.05 간격으로 설정된 여러 IoU 임계값에서 성능을 평가한다. 보고된 결과를 해석할 때는 보간 방식(Interpolation Method), 매칭 규칙(Matching Rule), 집계 절차(Aggregation Procedure)의 차이를 고려해야 한다.

객체 크기(Object Size)는 탐지 난이도가 공간 해상도(Spatial Resolution)에 따라 크게 달라지기 때문에 평가의 추가적인 차원을 형성한다. 소형 객체(Small Object)는 관측 가능한 특징(Observable Feature)이 적으며, 이미지 크기 조정(Image Resizing), 압축(Compression), 가려짐(Occlusion), 배경 간섭(Background Interference)에 특히 취약하다. 소형 객체(Small Object), 중형 객체(Medium Object), 대형 객체(Large Object)에 대한 개별 측정은 종합 탐지 지표(Aggregate Detection Metric)에서 드러나지 않을 수 있는 성능 특성을 파악할 수 있도록 한다.

의미론적 분할(Semantic Segmentation)은 모델이 이미지의 개별 픽셀에 의미론적 범주(Semantic Category)를 할당하도록 요구한다. 평가는 예측 분할 맵(Predicted Segmentation Map)과 실제 정답 픽셀 어노테이션(Ground-Truth Pixel Annotation) 사이의 일치성에 초점을 맞춘다. 픽셀 정확도(Pixel Accuracy)는 기본적인 측정 지표를 제공하지만, 배경 영역(Background Region)이 이미지의 대부분을 차지하는 경우 오해를 유발할 수 있다. 교집합 대 합집합 비율(IoU), 다이스 계수(Dice Coefficient), 평균 교집합 대 합집합 비율(Mean Intersection over Union, mIoU)은 영역 일치도(Regional Agreement)에 대해 더욱 유용한 측정 결과를 제공한다.

인스턴스 분할(Instance Segmentation)은 동일한 의미론적 범주에 속하는 개별 객체를 구분함으로써 의미론적 분할을 확장한다. 따라서 평가는 객체 식별(Object Identification), 인스턴스 분리(Instance Separation), 마스크 정확도(Mask Accuracy)를 동시에 고려해야 한다. 마스크 기반 평균 정밀도(Mask-Based Average Precision)는 공간적 중첩 기준(Spatial Overlap Criteria)을 사용하여 예측된 객체 영역의 품질을 측정한다. 이러한 접근 방식은 모델이 인접하거나 서로 겹쳐 있거나 부분적으로 가려진 객체를 구분할 수 있는지를 평가한다.

파놉틱 분할(Panoptic Segmentation)은 의미론적 분할과 인스턴스 분할을 통합하여 시각적 장면(Visual Scene)에 대한 통합된 표현을 생성한다. 이는 배경 영역에 의미론적 레이블(Semantic Label)을 할당하는 동시에 개별적으로 셀 수 있는 객체를 구분한다. 파놉틱 품질(Panoptic Quality, PQ)은 인식 품질(Recognition Quality)과 분할 품질(Segmentation Quality)을 결합하여 장면 해석(Scene Interpretation)에 대한 종합적인 측정 결과를 제공한다. 이러한 평가 프레임워크(Evaluation Framework)는 구조화된 환경 이해(Structured Environmental Understanding)가 필요한 응용 분야에서 특히 유용하다.

다중 객체 추적(Multi-Object Tracking)은 컴퓨터 비전 평가에 시간적 관계(Temporal Relationship)를 도입한다. 추적 시스템(Tracking System)은 연속적인 비디오 프레임(Video Frame)에서 객체를 탐지하는 동시에 객체가 관측되는 이동 궤적(Visible Trajectory) 전체에서 일관된 식별 정보(Identity)를 유지해야 한다. 평가는 미탐지(Missed Detection), 거짓 양성(False Positive), 식별 정보 전환(Identity Switch), 궤적 단절(Trajectory Fragmentation)을 고려해야 한다. 정확한 프레임 수준 탐지(Frame-Level Detection)만으로는 신뢰성 있는 추적 성능을 보장할 수 없다.

다중 객체 추적 정확도(Multiple Object Tracking Accuracy, MOTA)는 미탐지 객체, 거짓 양성, 식별 정보 전환과 관련된 추적 오류(Tracking Error)를 종합적으로 나타낸다. 식별 기반 F1 점수(Identity F1 Score, IDF1)는 식별 정보 기반 정밀도(Identity Precision)와 재현율(Identity Recall)을 통해 객체 식별 정보의 일관성을 평가한다. 고차 추적 정확도(Higher Order Tracking Accuracy, HOTA)는 평가 프레임워크에 위치 추정 품질(Localization Quality)을 반영하면서 탐지 성능(Detection Performance)과 연관 성능(Association Performance) 사이의 균형을 평가한다.

3차원 객체 탐지(Three-Dimensional Object Detection)는 2차원 이미지 평면(Image Plane)에만 국한되지 않고 공간 좌표계(Spatial Coordinate System) 내에서 평가를 수행해야 한다. 예측 결과에는 객체 위치(Object Position), 크기(Dimension), 방향(Orientation), 3차원 경계 상자(3D Bounding Box)가 포함될 수 있다. 평가 방법은 3차원 교집합 대 합집합 비율(3D Intersection over Union), 조감도 중첩(Bird\'s-Eye-View Overlap), 중심 거리 오차(Center-Distance Error), 방향 측정(Orientation Measurement)을 활용하여 공간 인식 정확도(Spatial Perception Accuracy)를 정량화한다.

깊이 추정 평가(Depth Estimation Evaluation)는 예측된 깊이 값과 보정된 센서(Calibrated Sensor) 또는 어노테이션 데이터셋(Annotated Dataset)에서 획득한 참조 측정값(Reference Measurement) 사이의 일치성을 측정한다. 일반적인 지표에는 평균 절대 오차(Mean Absolute Error, MAE), 평균 제곱근 오차(Root Mean Squared Error, RMSE), 절대 상대 오차(Absolute Relative Error), 임계값 기반 정확도(Threshold-Based Accuracy)가 포함된다. 평가는 유효 측정 범위(Valid Measurement Range), 누락된 참조 값(Missing Reference Value), 스케일 모호성(Scale Ambiguity), 근거리 인식(Near-Field Perception)과 원거리 인식(Far-Field Perception)의 차이를 고려해야 한다.

광학 문자 인식(Optical Character Recognition, OCR)과 문서 인공지능(Document AI)은 문자 인식과 문서 구조에 관련된 평가 요구사항을 도입한다. 문자 오류율(Character Error Rate, CER)과 단어 오류율(Word Error Rate, WER)은 치환(Substitution), 삭제(Deletion), 삽입(Insertion)을 통해 문자 전사 오류(Transcription Error)를 정량화한다. 문서 이해(Document Understanding)는 추가적으로 텍스트 위치 추정(Text Localization), 읽기 순서(Reading Order), 표 구조(Table Structure), 키-값 추출(Key-Value Extraction), 문서 요소 사이의 관계(Relationship)를 평가해야 한다.

실제 정답 품질(Ground-Truth Quality)은 컴퓨터 비전 평가의 근본적인 의존 요소이다. 부정확한 경계 상자(Bounding Box), 일관성이 부족한 분할 경계(Segmentation Boundary), 누락된 객체 어노테이션(Object Annotation), 잘못된 추적 식별 정보(Tracking Identity)는 측정된 성능을 왜곡할 수 있다. 어노테이션 지침(Annotation Guideline)은 모델 사이의 의미 있는 비교를 보장하기 위해 가려진 객체(Occluded Object), 모호한 범주(Ambiguous Category), 평가 제외 영역(Ignored Region), 최소 객체 크기(Minimum Object Size)에 대한 일관된 정의를 수립해야 한다.

평가 데이터셋(Evaluation Dataset)은 실제 배포 과정에서 발생하는 시각적 조건(Visual Condition)을 충분히 대표해야 한다. 조명(Illumination), 관측 각도(Viewing Angle), 카메라 해상도(Camera Resolution), 모션 블러(Motion Blur), 환경 조건(Environmental Condition), 객체 외형(Object Appearance)의 변화는 모델의 신뢰성에 영향을 미친다. 데이터셋 분할(Dataset Partitioning)은 학습 샘플과 테스트 샘플 사이의 정보 누출(Information Leakage)을 방지해야 하며, 특히 이미지가 서로 관련된 비디오 시퀀스(Video Sequence), 물리적 객체(Physical Object), 데이터 획득 환경(Acquisition Environment)에서 생성된 경우 더욱 중요하다.

강건성 평가(Robustness Evaluation)는 컴퓨터 비전 모델이 기존 학습 분포(Training Distribution)와 다른 시각적 조건에 어떻게 반응하는지를 조사한다. 이미지 손상(Image Corruption), 센서 잡음(Sensor Noise), 부분적 가려짐(Partial Occlusion), 환경 변화(Environmental Change), 익숙하지 않은 객체 외형(Unfamiliar Object Appearance)은 인식 품질을 크게 저하시킬 수 있다. 통제된 교란(Controlled Perturbation)과 대표적인 운영 시나리오(Operational Scenario)에서 성능을 평가하면 기존 벤치마크 점수가 간과할 수 있는 모델의 취약점을 식별하는 데 도움이 된다.

산업용 비전 평가(Industrial Vision Evaluation)는 벤치마크 성능 자체보다 실제 운영 결과(Operational Consequence)에 특별한 중요성을 부여한다. 제조 검사 시스템(Manufacturing Inspection System)은 정상 제품(Acceptable Product)의 불필요한 불합격 처리를 최소화하면서 결함 제품(Defective Product)을 신뢰성 있게 식별해야 한다. 거짓 음성(False Negative)은 결함 부품이 후속 생산 단계로 유입되도록 할 수 있으며, 거짓 양성(False Positive)은 검사 비용(Inspection Cost), 재료 낭비(Material Waste), 생산 지연(Production Delay)을 증가시킬 수 있다.

실시간 컴퓨터 비전 응용 분야(Real-Time Computer Vision Application)는 추가적으로 계산 효율성(Computational Efficiency)에 대한 평가를 요구한다. 추론 지연시간(Inference Latency), 처리량(Throughput), 메모리 사용량(Memory Consumption), 에너지 사용량(Energy Usage), 처리 안정성(Processing Stability)은 모델이 배포 제약조건(Deployment Constraint)을 충족할 수 있는지를 결정한다. 특히 임베디드 시스템(Embedded System), 자율 로봇(Autonomous Robot), 산업용 검사 장비(Industrial Inspection Equipment)의 종단 간 성능(End-to-End Performance)을 평가할 때는 전처리(Preprocessing), 모델 추론(Model Inference), 후처리(Postprocessing)를 모두 측정에 포함해야 한다.

종합적인 오류 분석(Comprehensive Error Analysis)은 정량적 평가 결과(Quantitative Evaluation Result)를 인식 실패(Perception Failure)의 근본적인 원인과 연결한다. 오류는 객체 범주(Object Category), 공간적 위치(Spatial Location), 환경 조건(Environmental Condition), 신뢰도 범위(Confidence Range), 운영 시나리오(Operational Scenario)에 걸쳐 분석되어야 한다. 분류 오류(Classification Error), 위치 추정 실패(Localization Failure), 미탐지(Missed Detection), 중복 예측(Duplicate Prediction), 연관 오류(Association Error)를 구분하면 데이터 품질(Data Quality), 모델 아키텍처(Model Architecture), 배포 구성(Deployment Configuration)에 대한 목표 지향적인 개선을 지원할 수 있다.

신뢰성 있는 컴퓨터 비전 평가(Reliable Computer Vision Evaluation)는 궁극적으로 작업별 특화 지표(Task-Specific Metric), 표준화된 벤치마킹 프로토콜(Standardized Benchmarking Protocol), 대표성 있는 데이터셋(Representative Dataset), 통계적 분석(Statistical Analysis), 운영 성능 요구사항(Operational Performance Requirements)을 통합해야 한다. 평가 프레임워크는 수치적 측정 결과(Numerical Measurement)와 실제 인식 능력(Practical Perception Capability) 사이의 명확한 관계를 확립해야 한다. 이러한 접근 방식은 재현 가능한 모델 비교(Reproducible Model Comparison), 근거에 기반한 공학적 의사결정(Engineering Decision-Making), 시각 지능 시스템(Visual Intelligence System)의 신뢰성 있는 배포를 지원한다.

## 04.01 Object Detection Basics

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

객체 탐지(Object Detection)는 객체 인식(Object Recognition)과 공간적 위치 추정(Spatial Localization)을 결합하는 컴퓨터 비전(Computer Vision)의 기본적인 작업이다. 전체 이미지에 범주 레이블(Category Label)을 할당하는 이미지 분류(Image Classification)와 달리, 객체 탐지는 개별 객체를 식별하고 시각적 환경(Visual Environment) 내에서 객체의 위치를 결정한다. 따라서 객체 탐지 모델은 어떤 객체가 존재하는지, 그리고 해당 객체가 입력 이미지의 어디에 위치하는지에 대한 두 가지 핵심적인 질문에 답해야 한다.

객체 탐지 모델(Object Detection Model)의 출력은 일반적으로 경계 상자 좌표(Bounding-Box Coordinate), 클래스 레이블(Class Label), 신뢰도 점수(Confidence Score)를 포함하는 예측 결과의 집합으로 구성된다. 각각의 예측은 이미지 내부에 존재할 가능성이 있는 객체 인스턴스(Object Instance)를 나타낸다. 이미지마다 객체의 수가 다르기 때문에 탐지 모델은 의미 있는 객체를 배경 영역(Background Region) 및 관련 없는 시각적 정보와 구분하면서 가변 길이의 최종 출력(Variable-Length Final Output)을 생성해야 한다.

경계 상자(Bounding Box)는 객체 위치에 대한 표준화된 기하학적 표현(Geometric Representation)을 제공한다. 2차원 경계 상자(Two-Dimensional Bounding Box)는 일반적으로 좌측 상단과 우측 하단의 좌표 또는 중심 좌표(Center Coordinate), 너비(Width), 높이(Height)를 사용하여 표현된다. 이러한 표현은 객체를 둘러싸는 직사각형 영역(Rectangular Region)을 나타내며, 평가 과정에서 예측 위치와 어노테이션된 참조 위치(Annotated Reference Location)를 비교하기 위한 기하학적 기반을 제공한다.

실제 정답 어노테이션(Ground-Truth Annotation)은 모델의 예측 결과를 평가하기 위한 기준 탐지 결과를 정의한다. 어노테이션된 각각의 객체는 일반적으로 범주 레이블과 경계 상자 좌표를 포함한다. 부정확한 객체 경계(Object Boundary), 누락된 어노테이션(Missing Annotation), 일관성이 부족한 범주 할당(Category Assignment)은 올바른 예측에 불이익을 주거나 잘못된 예측을 허용할 수 있으므로, 어노테이션 품질(Annotation Quality)은 평가 신뢰성(Evaluation Reliability)에 직접적인 영향을 미친다.

객체 탐지 평가(Object Detection Evaluation)는 공간적 대응 관계(Spatial Correspondence)를 확립하지 않고서는 예측 결과를 실제 정답 레이블(Ground-Truth Label)과 직접 비교할 수 없다는 점에서 일반적인 분류 평가(Classification Evaluation)와 다르다. 하나의 이미지에는 동일한 범주에 속하는 여러 인스턴스가 포함될 수 있으며, 모델은 단일 객체에 대해 여러 예측 결과를 생성할 수 있다. 따라서 평가는 개별 예측 결과를 적절한 실제 정답 객체와 연결하는 매칭 절차(Matching Procedure)를 요구한다.

교집합 대 합집합 비율(Intersection over Union, IoU)은 예측 경계 상자와 실제 정답 경계 상자 사이의 공간적 대응 관계를 측정하는 기본적인 기준을 제공한다. IoU는 두 경계 상자의 교집합 면적(Intersection Area)을 합집합 면적(Union Area)으로 나누어 계산한다. IoU 값의 범위는 0부터 1까지이며, 0은 공간적 중첩(Spatial Overlap)이 전혀 없음을 나타내고 1은 예측 영역과 참조 영역 사이의 완전한 기하학적 일치(Geometric Agreement)를 나타낸다.

IoU 임계값(IoU Threshold)은 예측 경계 상자가 성공적인 위치 추정(Successful Localization)으로 인정받기 위해 필요한 최소한의 공간적 중첩을 결정한다. 예를 들어, 0.50의 IoU 임계값을 사용하는 평가 프로토콜(Evaluation Protocol)은 전체 합집합 면적 대비 최소 50%의 교집합 면적을 요구한다. 더 높은 임계값은 더욱 엄격한 위치 추정 요구사항(Localization Requirements)을 적용하며, 부정확한 경계 상자의 위치와 크기에 대해 더욱 높은 민감도(Sensitivity)를 제공한다.

참 양성(True Positive, TP)은 예측 객체가 올바른 범주를 가지며, 요구되는 공간적 중첩 임계값을 충족하고, 평가 대상인 실제 정답 인스턴스와 성공적으로 매칭되는 경우에 발생한다. 이러한 조건을 충족하지 못하는 예측은 일반적으로 거짓 양성(False Positive, FP)으로 간주된다. 평가 절차가 완료된 이후에도 매칭되지 않은 실제 정답 객체는 거짓 음성(False Negative, FN)으로 간주되며, 이는 객체 탐지 실패를 의미한다.

일대일 매칭(One-to-One Matching)은 일반적인 객체 탐지 평가의 기본 원칙이다. 표준 매칭 프로토콜(Standard Matching Protocol)에서는 주어진 평가 임계값에서 각각의 평가 대상 실제 정답 객체가 하나의 참 양성 탐지 결과에만 기여할 수 있다. 여러 예측 결과가 동일한 객체에 대응하는 경우, 일반적으로 순위가 가장 높은 유효 예측 결과가 수용되며, 추가적으로 매칭되지 않은 예측 결과는 중복 거짓 양성(Duplicate False Positive)으로 계산된다.

참 음성(True Negative, TN)은 일반적인 객체 탐지 평가에서 명시적으로 계산되지 않는 경우가 많다. 이는 가능한 배경 영역의 수가 매우 많고 이를 일관되게 정의하기 어렵기 때문이다. 이진 분류(Binary Classification)와 달리 객체 탐지는 고정된 음성 인스턴스(Negative Instance)의 집합을 대상으로 동작하지 않는다. 따라서 탐지 성능(Detection Performance)을 계산할 때 평가는 주로 참 양성(True Positive), 거짓 양성(False Positive), 거짓 음성(False Negative)에 초점을 맞춘다.

신뢰도 점수(Confidence Score)는 개별 탐지 예측에 대한 모델의 추정 신뢰도를 나타낸다. 모델 아키텍처(Model Architecture)에 따라 이러한 점수는 객체 존재 가능성(Objectness), 범주 신뢰도(Category Confidence) 또는 여러 예측 구성요소의 조합을 반영할 수 있다. 신뢰도 점수는 예측 결과의 순위 결정(Ranking)과 필터링(Filtering)을 가능하게 하지만, 추가적인 검증 없이 성공적인 탐지에 대한 보정된 확률(Calibrated Probability)로 자동 해석해서는 안 된다.

신뢰도 임계값(Confidence Threshold)은 추론(Inference) 과정에서 유지되는 예측 결과의 수를 제어한다. 높은 신뢰도 임계값은 일반적으로 불확실한 탐지 결과를 제거하고 거짓 양성을 감소시킬 수 있지만, 올바르게 탐지된 객체까지 제거할 수 있다. 낮은 임계값은 더 많은 예측 결과를 유지하여 재현율(Recall)을 향상시킬 수 있지만 거짓 양성 탐지 결과를 증가시킬 수 있다. 적절한 임계값을 선택하려면 두 가지 오류 유형이 실제 운영에 미치는 영향을 이해해야 한다.

정밀도(Precision)는 유지된 전체 예측 결과 중 올바르게 탐지된 객체에 대응하는 예측 결과의 비율을 측정한다. 이는 참 양성의 수를 참 양성과 거짓 양성의 합으로 나누어 계산한다. 높은 정밀도는 모델이 상대적으로 적은 수의 잘못된 탐지 결과를 생성한다는 것을 의미한다. 따라서 거짓 경보(False Alarm)가 불필요한 운영 비용(Operational Cost)이나 개입(Intervention)을 발생시키는 응용 분야에서 특히 중요한 평가 지표이다.

재현율(Recall)은 평가 대상인 전체 실제 정답 객체 중 성공적으로 탐지된 객체의 비율을 측정한다. 이는 참 양성의 수를 참 양성과 거짓 음성의 합으로 나누어 계산한다. 높은 재현율은 모델이 대부분의 관련 객체를 성공적으로 식별한다는 것을 의미한다. 따라서 미탐지 객체(Missed Object)가 안전 위험(Safety Risk), 품질 실패(Quality Failure), 불완전한 환경 이해(Environmental Understanding)를 초래할 수 있는 응용 분야에서 특히 중요하다.

정밀도(Precision)와 재현율(Recall)은 일반적으로 신뢰도 임계값의 변화에 따라 상충 관계(Trade-Off)를 나타낸다. 거의 모든 잠재적 객체를 탐지하도록 구성된 모델은 과도한 거짓 양성을 생성할 수 있는 반면, 보수적으로 동작하는 모델은 중요한 객체를 놓칠 수 있다. 정밀도-재현율 곡선(Precision-Recall Curve)은 다양한 신뢰도 임계값에서 이러한 관계를 나타내며, 단일 임계값에서 수행한 개별 측정보다 탐지 동작(Detection Behavior)에 대한 더욱 종합적인 이해를 제공한다.

F1 점수(F1-Score)는 정밀도와 재현율을 조화 평균(Harmonic Mean)으로 결합하여 특정 운영 지점(Operating Point)에서 탐지 성능에 대한 균형 잡힌 측정 결과를 제공한다. 이 지표는 거짓 양성 탐지와 거짓 음성 탐지가 모두 중요한 경우 특히 유용하다. 그러나 F1 점수는 매칭 임계값을 충족하는지 여부를 넘어서는 위치 추정 품질(Localization Quality)을 독립적으로 설명하지 못하므로, 다른 탐지 지표와 함께 해석해야 한다.

평균 정밀도(Average Precision, AP)는 순위가 지정된 탐지 예측 결과 전반에 걸쳐 정밀도와 재현율의 관계를 종합적으로 나타낸다. 계산 방식은 평가 프로토콜에서 정의한 보간 규칙(Interpolation Rule)과 집계 규칙(Aggregation Rule)에 따라 달라진다. 평균 평균 정밀도(Mean Average Precision, mAP)는 객체 범주별 결과를 평균하고 일부 벤치마크에서는 여러 IoU 임계값에 대한 결과까지 평균함으로써 이러한 측정 방식을 확장한다. 이러한 지표는 객체 탐지 모델과 학습 구성(Training Configuration) 사이의 표준화된 비교를 지원한다.

객체 탐지 아키텍처(Object Detection Architecture)는 일반적으로 2단계 탐지기(Two-Stage Detector), 1단계 탐지기(One-Stage Detector), 트랜스포머 기반 탐지기(Transformer-Based Detector)로 분류된다. 2단계 탐지기는 일반적으로 후보 영역(Candidate Region)을 생성한 이후 분류와 경계 상자 정제(Bounding-Box Refinement)를 수행한다. 1단계 탐지기는 객체 위치와 범주를 더욱 직접적으로 예측한다. 트랜스포머 기반 탐지기는 객체 탐지를 집합 예측 문제(Set Prediction Problem)로 구성하여 기존 후보 영역 생성 메커니즘(Proposal Mechanism)에 대한 의존성을 감소시킬 수 있다.

객체 탐지 아키텍처는 내부 메커니즘(Internal Mechanism)에서 상당한 차이를 나타내지만, 표준화된 평가 프로토콜(Standardized Evaluation Protocol)을 사용하면 일관된 기준으로 출력 결과를 비교할 수 있다. 평가는 아키텍처의 복잡성(Architectural Complexity) 자체보다 최종 예측 결과의 품질에 초점을 맞추어야 한다. 그러나 아키텍처의 차이는 위치 추정 정확도(Localization Accuracy), 신뢰도 분포(Confidence Distribution), 중복 예측(Duplicate Prediction), 추론 지연시간(Inference Latency), 다양한 객체 크기에서의 성능에 영향을 미칠 수 있다.

앵커 기반 탐지 방법(Anchor-Based Detection Method)은 경계 상자 예측을 지원하기 위해 다양한 크기와 종횡비(Aspect Ratio)를 가진 사전 정의된 참조 상자(Reference Box)를 사용한다. 앵커 프리 탐지 방법(Anchor-Free Detection Method)은 사전 정의된 앵커 상자(Anchor Box)에 의존하지 않고 객체 위치를 추정하며, 일반적으로 객체 중심(Object Center)이나 다른 기하학적 표현을 활용한다. 두 접근 방식 모두 궁극적으로 공통적인 경계 상자 매칭 절차와 탐지 지표를 사용하여 평가할 수 있는 공간적 예측(Spatial Prediction)을 생성한다.

비최대 억제(Non-Maximum Suppression, NMS)는 중복 탐지(Duplicate Detection)를 감소시키기 위해 널리 사용되는 후처리 기법(Postprocessing Technique)이다. 일반적으로 높은 신뢰도를 가진 경계 상자를 유지하면서, 유지된 경계 상자와 과도하게 중첩되는 낮은 신뢰도의 예측 결과를 억제한다. 억제 임계값(Suppression Threshold)은 중복 제거(Duplicate Removal)와 객체 보존(Object Preservation) 사이의 균형에 영향을 미치며, 특히 서로 다른 객체가 상당히 중첩된 이미지 영역을 차지하는 밀집 환경(Crowded Environment)에서 중요하다.

일부 현대적인 객체 탐지 아키텍처는 기존 비최대 억제(Non-Maximum Suppression)의 필요성을 감소시키거나 제거하도록 설계된 예측 집합(Prediction Set)을 생성한다. 후처리 전략(Postprocessing Strategy)과 관계없이 평가는 최종 출력이 개별 객체 인스턴스를 올바르게 표현하는지 판단해야 한다. 따라서 모델 사이의 비교에서는 후처리 구성(Postprocessing Configuration)을 문서화해야 한다. 이러한 설정은 측정된 정밀도, 재현율, 평균 정밀도에 상당한 영향을 미칠 수 있기 때문이다.

객체 스케일(Object Scale)은 탐지 난이도(Detection Difficulty)의 중요한 변동 요인이다. 소형 객체(Small Object)는 상대적으로 적은 수의 이미지 픽셀을 차지하며 제한된 시각적 정보를 제공하는 반면, 대형 객체(Large Object)는 일반적으로 더욱 구별하기 쉬운 특징(Feature)을 포함한다. 소형 객체, 중형 객체(Medium Object), 대형 객체에 대한 탐지 성능을 개별적으로 평가하면 전체 성능 측정에서 드러나지 않을 수 있는 스케일 의존적 취약점(Scale-Dependent Weakness)을 식별하는 데 도움이 된다.

가려짐(Occlusion)은 객체가 다른 객체나 환경 구조물(Environmental Structure)에 의해 부분적으로 가려지는 경우에 발생한다. 잘림(Truncation)은 객체의 일부가 이미지 경계(Image Boundary)를 벗어나는 경우에 발생한다. 두 조건 모두 이용 가능한 시각적 정보를 감소시키고 공간적 위치 추정을 복잡하게 만든다. 평가 데이터셋(Evaluation Dataset)은 서로 다른 모델의 탐지 결과가 공정하게 해석될 수 있도록 부분적으로 보이는 객체(Partially Visible Object)에 대한 일관된 어노테이션 정책(Annotation Policy)을 정의해야 한다.

밀집 장면(Crowded Scene)은 여러 객체가 서로 가까이 나타나거나 상당히 중첩되거나 유사한 시각적 특성(Visual Characteristic)을 나타낼 수 있기 때문에 추가적인 문제를 발생시킨다. 탐지 모델은 인접한 객체를 하나의 예측으로 병합하거나 중복 탐지 결과를 생성하거나 개별 인스턴스를 구분하지 못할 수 있다. 밀집 환경을 평가하면 객체 분리(Object Separation), 신뢰도 순위 결정(Confidence Ranking), 후처리 전략의 한계를 파악하는 데 도움이 된다.

클래스 불균형(Class Imbalance)은 특정 범주가 다른 범주보다 훨씬 자주 나타나는 경우 객체 탐지 평가에 상당한 영향을 미칠 수 있다. 모델은 일반적인 객체를 성공적으로 탐지함으로써 높은 종합 성능(Aggregate Performance)을 달성할 수 있지만, 희소 범주(Rare Category)에 대해서는 낮은 성능을 나타낼 수 있다. 클래스별 정밀도(Per-Class Precision), 재현율(Recall), 평균 정밀도(Average Precision)는 범주별 동작(Category-Specific Behavior)에 대한 더욱 상세한 정보를 제공하며, 충분히 표현되지 않았거나 탐지하기 어려운 객체 클래스를 식별하는 데 도움이 된다.

입력 이미지 해상도(Input Image Resolution)는 탐지 정확도(Detection Accuracy)와 계산 효율성(Computational Efficiency) 모두에 영향을 미친다. 고해상도 이미지(High-Resolution Image)는 세부적인 시각적 정보를 보존하고 소형 객체의 인식 성능을 향상시킬 수 있지만, 일반적으로 더 많은 계산 자원(Computational Resource)을 요구한다. 저해상도 이미지(Low-Resolution Image)는 처리 요구사항을 감소시키는 동시에 중요한 특징을 제거할 가능성이 있다. 재현 가능한 모델 비교(Reproducible Model Comparison)를 지원하기 위해 평가는 입력 해상도와 이미지 크기 조정 절차(Resizing Procedure)를 문서화해야 한다.

경계 상자 회귀 오류(Bounding-Box Regression Error)는 예측된 객체의 위치나 크기가 실제 정답과 다른 경우에 발생한다. 이러한 오류에는 잘못된 중심 위치(Center Position), 불충분한 객체 포함 범위(Insufficient Coverage), 과도한 배경 포함(Excessive Background Inclusion), 부정확한 종횡비(Aspect Ratio)가 포함될 수 있다. 여러 IoU 임계값에서 위치 추정 성능(Localization Performance)을 평가하면 대략적인 객체 인식 능력(Coarse Object Recognition Capability)과 정밀한 공간적 위치 추정 능력(Precise Spatial Localization Capability)을 구분하는 데 도움이 된다.

분류 오류(Classification Error)는 모델이 객체 영역을 성공적으로 식별했지만 잘못된 의미론적 범주(Semantic Category)를 할당하는 경우에 발생한다. 위치 추정 오류(Localization Error)는 예측된 범주는 올바르지만 공간적 일치도가 불충분한 경우에 발생한다. 분석 과정에서 이러한 오류 유형을 분리하면 엔지니어가 의미론적 특징 학습(Semantic Feature Learning), 기하학적 회귀(Geometric Regression), 어노테이션 품질, 학습 데이터 구성(Training Data Composition) 중 어떤 부분에 개선을 집중해야 하는지 판단할 수 있다.

배경 거짓 양성(Background False Positive)은 모델이 관련 없는 이미지 영역을 유효한 객체로 잘못 해석하는 경우에 발생한다. 반복적인 텍스처(Repetitive Texture), 반사(Reflection), 그림자(Shadow), 구조적 패턴(Structural Pattern), 익숙하지 않은 환경적 특징(Environmental Feature)은 이러한 오류의 원인이 될 수 있다. 배경 거짓 양성을 분석하면 잘못된 시각적 상관관계(Visual Correlation)를 식별하는 데 도움이 되며, 더욱 대표성 있는 음성 샘플(Negative Sample)과 강건한 학습 전략(Robust Training Strategy)의 개발을 지원한다.

평가 프로토콜(Evaluation Protocol)은 평가 제외 어노테이션(Ignored Annotation), 탐지하기 어려운 객체(Difficult Object), 군집 영역(Crowd Region)을 어떻게 처리할 것인지 명시해야 한다. 일부 벤치마크는 특정 객체를 표준 매칭(Standard Matching)에서 제외하거나 평가 제외 영역과 중첩되는 예측 결과에 특수한 규칙을 적용한다. 이러한 규칙은 거짓 양성과 거짓 음성의 계산에 영향을 미친다. 서로 다른 평가 프레임워크(Evaluation Framework)에서 획득한 결과를 비교할 때는 일관된 구현(Consistent Implementation)이 필수적이다.

신뢰성 있는 객체 탐지 벤치마킹(Object Detection Benchmarking)은 표준화된 데이터셋(Standardized Dataset), 어노테이션 형식(Annotation Format), 매칭 규칙(Matching Rule), 신뢰도 순위 결정 절차(Confidence-Ranking Procedure), 지표 정의(Metric Definition)를 요구한다. PASCAL VOC와 COCO는 널리 인정된 평가 규칙을 제공하지만, 지표 집계 절차(Metric Aggregation Procedure)와 위치 추정 요구사항에는 차이가 있다. 보고된 탐지 점수(Detection Score)에는 의미 있는 해석을 보장하기 위해 항상 충분한 평가 프로토콜 정보가 함께 제공되어야 한다.

데이터셋 분할(Dataset Partitioning)은 탐지 이미지가 비디오 시퀀스(Video Sequence), 반복 검사(Repeated Inspection), 공유된 물리적 환경(Shared Physical Environment)에서 생성되는 경우 특히 중요하다. 매우 유사한 이미지를 학습 데이터셋과 테스트 데이터셋에 무작위로 분배하면 정보 누출(Information Leakage)이 발생하고 성능 측정 결과가 인위적으로 높아질 수 있다. 독립적인 평가 데이터 분할(Independent Evaluation Partition)은 대상 배포 환경(Deployment Environment)에서 요구되는 일반화 요구사항(Generalization Requirements)을 반영해야 한다.

산업용 객체 탐지 응용 분야(Industrial Object Detection Application)는 탐지 오류에 대해 비대칭적인 결과(Asymmetric Consequence)를 초래하는 경우가 많다. 자동화된 품질 검사(Automated Quality Inspection)에서 미탐지 결함(Missed Defect)은 결함 제품이 고객에게 전달되는 결과를 초래할 수 있으며, 거짓 경보는 불필요한 제품 불합격 처리와 검사 비용(Inspection Cost)을 증가시킬 수 있다. 따라서 평가는 정밀도, 재현율, 위치 추정 정확도, 신뢰도 임계값을 측정 가능한 운영 목표(Operational Objective) 및 허용 가능한 위험 수준(Acceptable Risk Level)과 연결해야 한다.

실시간 객체 탐지 시스템(Real-Time Object Detection System)은 추가적으로 계산 및 시간적 요구사항(Computational and Timing Requirements)을 충족해야 한다. 추론 지연시간(Inference Latency), 처리량(Throughput), 메모리 사용량(Memory Consumption), 에너지 효율성(Energy Efficiency)은 모델이 대상 하드웨어 환경(Target Hardware Environment)에서 동작할 수 있는지를 결정한다. 이러한 단계가 실제 시스템 응답성(System Responsiveness)에 영향을 미치는 경우, 종단 간 평가(End-to-End Evaluation)는 이미지 획득(Image Acquisition), 전처리(Preprocessing), 추론(Inference), 후처리(Postprocessing), 결과 전송(Result Transmission)을 모두 포함해야 한다.

객체 탐지 성능은 변화하는 환경 조건(Environmental Condition)에서도 평가되어야 한다. 조명(Illumination), 카메라 관측 시점(Camera Viewpoint), 모션 블러(Motion Blur), 센서 잡음(Sensor Noise), 객체 외형(Object Appearance), 배경 복잡성(Background Complexity)의 변화는 탐지 신뢰성(Detection Reliability)에 상당한 영향을 미칠 수 있다. 대표적인 시나리오(Representative Scenario) 전반에 걸친 강건성 평가(Robustness Evaluation)는 깨끗하고 통제된 벤치마크 데이터셋만을 사용한 테스트보다 모델의 능력에 대한 더욱 현실적인 평가를 제공한다.

효과적인 객체 탐지 평가(Effective Object Detection Evaluation)는 궁극적으로 의미론적 인식(Semantic Recognition), 공간적 위치 추정(Spatial Localization), 신뢰도 순위 결정(Confidence Ranking), 예측 매칭(Prediction Matching), 통계적 측정(Statistical Measurement), 운영 요구사항(Operational Requirements)을 통합해야 한다. 정밀도(Precision), 재현율(Recall), 교집합 대 합집합 비율(IoU), 평균 정밀도(AP), 평균 평균 정밀도(mAP)는 탐지 품질에 대한 상호 보완적인 관점을 제공한다. 이러한 지표의 통합적인 해석은 신뢰성 있는 벤치마킹(Reliable Benchmarking), 체계적인 오류 분석(Systematic Error Analysis), 객체 탐지 시스템의 실질적인 배포(Practical Deployment)를 위한 기반을 확립한다.

## 04.02 IoU GIoU DIoU CIoU [w/Code]

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

교집합 대 합집합 비율(Intersection over Union, IoU)과 그 확장 지표들은 컴퓨터 비전 시스템(Computer Vision System)에서 객체 위치 추정(Object Localization)을 평가하기 위한 기본적인 기하학적 측정 기준(Geometric Measurement)을 제공한다. 주로 의미론적 정확성(Semantic Correctness)을 측정하는 분류 지표(Classification Metric)와 달리, 이러한 지표는 예측 영역과 실제 정답 영역 사이의 공간적 관계(Spatial Relationship)를 정량화한다. 특히 객체 탐지(Object Detection), 경계 상자 회귀(Bounding-Box Regression), 인스턴스 분할(Instance Segmentation), 정확한 공간적 예측이 필요한 기타 작업에서 중요하다.

교집합 대 합집합 비율(Intersection over Union, IoU)은 두 공간 영역(Spatial Region) 사이의 중첩 정도를 측정한다. 객체 탐지에서 이러한 영역은 일반적으로 예측 경계 상자(Predicted Bounding Box)와 이에 대응하는 실제 정답 경계 상자(Ground-Truth Bounding Box)를 나타낸다. IoU는 두 영역의 교집합 면적(Intersection Area)을 합집합 면적(Union Area)으로 나누어 계산하며, 객체의 절대적인 크기와 관계없이 기하학적 일치도(Geometric Agreement)를 설명하는 정규화된 측정값(Normalized Measurement)을 제공한다.

IoU의 수학적 정의(Mathematical Definition)는 IoU = \|A ∩ B\| / \|A ∪ B\|로 표현되며, 여기서 A는 예측 영역(Predicted Region)을 나타내고 B는 실제 정답 영역(Ground-Truth Region)을 나타낸다. 합집합 면적은 두 영역의 개별 면적을 더한 후 교집합 면적을 빼서 계산한다. 양의 합집합 면적을 가진 유효 영역(Valid Region)의 경우, 계산된 IoU 값은 0부터 1까지의 범위를 가지며 공간적 대응 관계(Spatial Correspondence)의 정도를 나타낸다.

축 정렬 직사각형 경계 상자(Axis-Aligned Rectangular Bounding Box)의 경우, 교집합 영역(Intersection Region)은 좌측 좌표와 상단 좌표의 최댓값을 선택하고 우측 좌표와 하단 좌표의 최솟값을 선택하여 결정한다. 교집합의 너비(Intersection Width)와 높이(Intersection Height)는 음수가 아닌 값으로 제한된다. 이러한 두 차원을 곱하면 교집합 면적이 계산되며, 두 경계 상자가 어느 한 공간 차원에서라도 중첩되지 않으면 교집합 면적은 0이 된다.

IoU 값이 1이라는 것은 예측 영역과 실제 정답 영역 사이의 완전한 기하학적 일치(Perfect Geometric Agreement)를 의미하며, 값이 0이라는 것은 양의 면적을 가진 교집합이 존재하지 않음을 의미한다. 중간값은 부분적인 공간적 중첩(Partial Spatial Overlap)을 나타낸다. 예를 들어, 두 경계 상자의 교집합 면적이 60제곱 단위이고 합집합 면적이 100제곱 단위라면 IoU는 0.60이며, 이는 두 영역을 결합한 전체 영역 대비 60%의 중첩이 존재한다는 것을 나타낸다.

IoU는 객체 탐지 평가(Object Detection Evaluation)에서 주요 매칭 기준(Matching Criterion)으로 사용된다. 예측 결과는 일반적으로 예측된 범주가 올바르고 IoU가 사전에 정의된 임계값(Threshold) 이상일 때 참 양성 매칭(True-Positive Match)의 대상이 될 수 있다. 추가적인 매칭 규칙(Matching Rule)은 해당 실제 정답 객체가 이미 다른 예측에 할당되었는지를 결정한다. 이러한 조건을 충족하지 못하는 예측 결과는 거짓 양성(False Positive)으로 분류될 수 있다.

서로 다른 IoU 임계값(IoU Threshold)은 서로 다른 수준의 위치 추정 엄격성(Localization Strictness)을 나타낸다. 0.50의 IoU 임계값은 비교적 중간 수준의 공간적 불일치(Spatial Disagreement)를 허용하는 반면, 0.75의 임계값은 훨씬 더 정확한 위치 추정을 요구한다. 여러 임계값에서 탐지 성능(Detection Performance)을 평가하면 모델이 단순히 객체 영역을 식별할 수 있는지 또는 객체의 공간적 경계(Spatial Boundary)를 정확하게 추정할 수 있는지에 대한 더욱 종합적인 이해를 제공한다.

표준화된 벤치마크(Standardized Benchmark)는 평균 정밀도(Average Precision, AP)와 평균 평균 정밀도(Mean Average Precision, mAP)를 계산할 때 IoU 임계값을 자주 활용한다. PASCAL VOC는 전통적으로 0.50의 IoU 임계값을 사용하는 반면, COCO는 0.50부터 0.95까지의 여러 임계값에서 탐지 성능을 평가한다. 이러한 평가 규칙(Evaluation Convention)은 연구자가 일관된 조건에서 일반적인 객체 인식 능력(Object Recognition Capability)과 점차 정밀해지는 위치 추정 성능을 비교할 수 있도록 한다.

IoU의 중요한 장점 중 하나는 공통적인 기하학적 스케일링(Geometric Scaling)에 대한 스케일 불변성(Scale Invariance)이다. 예측 경계 상자와 실제 정답 경계 상자를 동일한 비율로 균일하게 확대하거나 축소하면 교집합 면적과 합집합 면적이 비례하여 변화하므로 IoU 값은 유지된다. 이러한 특성은 절대 좌표 오차(Absolute Coordinate Error)만 사용하는 것보다 다양한 객체 크기에서 위치 추정 품질(Localization Quality)을 비교하는 데 IoU를 더욱 적합하게 만든다.

실용적인 장점에도 불구하고 기존 IoU(Conventional IoU)는 여러 가지 한계를 가지고 있다. 예측 경계 상자와 실제 정답 경계 상자가 중첩되지 않으면 두 상자 사이의 거리와 관계없이 IoU는 0이 된다. 결과적으로 대상 객체로부터 상당히 다른 거리에 위치한 두 예측 결과 중 하나가 기하학적으로 목표 위치에 훨씬 더 가깝더라도 동일한 IoU 값을 받을 수 있다.

이러한 한계는 모델 학습(Model Training) 과정에서 IoU를 경계 상자 회귀 손실(Bounding-Box Regression Loss)로 사용할 때 특히 중요하다. 기존 IoU 손실(IoU Loss)은 L_IoU = 1 − IoU로 정의된다. 경계 상자가 중첩되지 않은 상태로 유지되면 이 손실값은 일정하게 유지되며, 일반적으로 두 상자의 공간적 분리 거리(Spatial Separation)를 감소시키는 데 유용한 기울기(Gradient)를 제공하지 못한다. 이러한 동작은 초기 예측이 대응하는 목표 위치에서 멀리 떨어져 있을 때 최적화(Optimization)를 방해할 수 있다.

일반화된 교집합 대 합집합 비율(Generalized Intersection over Union, GIoU)은 중첩되지 않는 영역(Nonoverlapping Region)에 대한 기존 IoU의 한계를 해결하기 위해 도입되었다. GIoU는 예측 경계 상자와 실제 정답 경계 상자를 모두 포함하는 최소 포괄 영역(Smallest Enclosing Region)에 대한 추가적인 정보를 반영한다. 이러한 기하학적 확장(Geometric Extension)은 기존 IoU에서 동일한 값을 생성하는 서로 다른 공간적 구성(Spatial Configuration)을 구분할 수 있도록 한다.

GIoU의 수학적 정의는 GIoU = IoU − (\|C\| − \|A ∪ B\|) / \|C\|로 표현되며, 여기서 C는 A와 B를 모두 포함하는 최소 포괄 영역을 나타낸다. 축 정렬 경계 상자(Axis-Aligned Bounding Box)의 경우 C는 두 경계 상자를 모두 포함하는 가장 작은 축 정렬 직사각형(Axis-Aligned Rectangle)이다. 추가적인 항(Additional Term)은 전체 포괄 영역 중 두 영역의 합집합이 차지하지 않는 부분의 비율을 측정한다.

GIoU 페널티(GIoU Penalty)는 포괄 영역(Enclosing Region) 내부에 상당한 빈 공간(Empty Space)이 존재할 때 증가한다. 예측 경계 상자와 실제 정답 경계 상자가 서로 멀리 떨어져 있으면 일반적으로 합집합 면적에 비해 포괄 영역이 커지면서 더 강한 페널티가 발생한다. 두 상자의 공간적 구성이 개선됨에 따라 이러한 페널티는 감소할 수 있으며, 이를 통해 GIoU는 기존 IoU보다 더욱 유용한 기하학적 측정값을 제공할 수 있다.

기존 IoU와 달리 GIoU는 음수 값(Negative Value)을 생성할 수 있다. 이론적인 값의 범위(Theoretical Range)는 -1부터 1까지이며, 1은 완전한 기하학적 일치를 나타낸다. 경계 상자가 공간적으로 분리되어 있거나 전체 포괄 영역에서 상대적으로 작은 비율을 차지하는 경우 음수 값이 발생할 수 있다. 이러한 값은 음의 확률(Negative Probability)이나 음의 탐지 정확도(Negative Detection Accuracy)가 아니라 기하학적 불일치(Geometric Disagreement)를 나타낸다.

이에 대응하는 GIoU 손실(GIoU Loss)은 L_GIoU = 1 − GIoU로 정의된다. 포괄 영역 페널티(Enclosing-Region Penalty)를 반영함으로써 예측 경계 상자와 실제 정답 경계 상자가 중첩되지 않는 경우에도 최적화 신호(Optimization Signal)를 제공할 수 있다. 따라서 GIoU 손실은 경계 상자 회귀를 위한 더욱 유용한 학습 목적함수(Training Objective)를 제공하며, 특히 위치 추정 예측이 상당히 부정확할 수 있는 초기 학습 단계(Early Training Stage)에서 유용하다.

그러나 GIoU는 추가적인 페널티가 경계 상자 중심 사이의 거리를 명시적으로 측정하지 않는다는 한계를 가진다. 특정 기하학적 구성은 중심 위치가 서로 다르더라도 유사한 GIoU 값을 생성할 수 있다. 하나의 경계 상자가 다른 경계 상자를 완전히 포함하는 경우 포괄 영역 페널티는 0이 되며, 이에 따라 GIoU는 기존 IoU와 동일해지고 위치 추정 오류(Localization Error)를 추가적으로 구분하는 능력이 제한된다.

거리 기반 교집합 대 합집합 비율(Distance Intersection over Union, DIoU)은 예측 경계 상자와 실제 정답 경계 상자 중심 사이의 정규화된 거리(Normalized Distance)를 명시적으로 반영함으로써 기존 IoU를 확장한다. 이러한 접근 방식은 중첩 측정(Overlap Measurement)과 포괄 영역 측정(Enclosing-Region Measurement)만으로는 완전히 설명할 수 없는 위치 추정 오류를 해결한다. 이를 통해 예측 결과가 더 높은 공간적 중첩과 더욱 정확한 중심 정렬(Center Alignment)을 동시에 달성하도록 유도한다.

DIoU의 수학적 정의는 DIoU = IoU − ρ²(b, b_gt) / c²로 표현되며, 여기서 b와 b_gt는 각각 예측 경계 상자와 실제 정답 경계 상자의 중심을 나타낸다. 함수 ρ는 유클리드 거리(Euclidean Distance)를 나타내며, c는 두 영역을 모두 포함하는 최소 포괄 경계 상자(Smallest Enclosing Bounding Box)의 대각선 길이(Diagonal Length)를 나타낸다. 이러한 정규화(Normalization)는 거리 페널티(Distance Penalty)를 무차원 값(Dimensionless Value)으로 변환한다.

중심 거리 페널티(Center-Distance Penalty)는 예측 경계 상자의 중심이 포괄 영역의 크기에 비해 실제 정답 중심으로부터 상당히 벗어나 있을 때 증가한다. 예측 중심이 목표 중심에 가까워짐에 따라 페널티는 감소한다. 두 중심이 일치하면 거리 페널티는 0이 되며, 경계 상자의 크기에 여전히 차이가 존재하더라도 DIoU는 기존 IoU와 동일한 값을 가지게 된다.

이에 대응하는 DIoU 손실(DIoU Loss)은 L_DIoU = 1 − IoU + ρ²(b, b_gt) / c²로 정의된다. 이러한 수식은 중첩 기반 목적함수(Overlap-Based Objective)와 직접적인 중심 정렬 목적함수(Center-Alignment Objective)를 결합한다. 경계 상자 회귀 과정에서 거리 구성요소(Distance Component)는 초기 경계 상자 사이에 공간적 교집합(Spatial Intersection)이 존재하지 않는 경우에도 예측 결과가 대응하는 목표 위치로 이동하도록 유도할 수 있다.

DIoU는 중심 변위(Center Displacement)를 수정하기 위한 더욱 직접적인 기하학적 신호(Geometric Signal)를 제공함으로써 위치 추정 최적화(Localization Optimization)를 개선할 수 있다. GIoU가 합집합과 포괄 영역 사이의 관계를 강조하는 반면, DIoU는 정규화된 중심 거리에 명시적인 페널티를 부여한다. 이러한 차이는 일부 객체 탐지 아키텍처(Detection Architecture)에서 더욱 빠른 수렴(Faster Convergence)을 지원할 수 있지만, 실제 개선 효과는 학습 구성(Training Configuration), 데이터셋(Dataset), 최적화 조건(Optimization Condition)에 따라 달라진다.

완전 교집합 대 합집합 비율(Complete Intersection over Union, CIoU)은 경계 상자의 종횡비 일관성(Aspect Ratio Consistency)을 반영함으로써 DIoU를 추가적으로 확장한다. 정확한 위치 추정은 충분한 공간적 중첩과 올바른 중심 위치뿐만 아니라 적절한 경계 상자 비율(Bounding-Box Proportion)도 요구한다. CIoU는 이러한 기하학적 고려사항을 하나의 통합된 수식(Unified Formulation)으로 결합하여 경계 상자 회귀를 위한 더욱 종합적인 목적함수를 제공하도록 설계되었다.

CIoU의 수학적 정의는 CIoU = IoU − ρ²(b, b_gt) / c² − αv로 표현되며, 첫 번째 페널티는 정규화된 중심 거리를 나타내고 두 번째 페널티는 종횡비 불일치(Aspect Ratio Disagreement)를 나타낸다. 변수 v는 예측 경계 상자와 실제 정답 경계 상자의 종횡비 사이의 차이를 측정하며, α는 이러한 기하학적 일관성 항(Geometric Consistency Term)의 상대적인 기여도를 결정한다.

종횡비 불일치(Aspect Ratio Discrepancy)는 일반적으로 v = (4/π²)[arctan(w_gt/h_gt) − arctan(w/h)]²로 정의된다. 여기서 w와 h는 예측 경계 상자의 너비와 높이를 나타내며, w_gt와 h_gt는 실제 정답 경계 상자의 크기를 나타낸다. 아크탄젠트 변환(Arctangent Transformation)은 종횡비 차이에 대한 제한된 범위의 표현(Bounded Representation)을 제공하며, 너비 대 높이 비율의 직접적인 차이 계산에만 의존하는 것을 방지한다.

가중치 계수(Weighting Coefficient) α는 일반적으로 α = v / (1 − IoU + v)로 정의된다. 이러한 적응형 가중치 메커니즘(Adaptive Weighting Mechanism)은 현재의 중첩 품질(Overlap Quality)과 종횡비 불일치에 따라 종횡비 일관성의 기여도를 조정한다. 중첩 품질이 향상됨에 따라 종횡비 수정(Aspect Ratio Correction)의 상대적인 중요성이 증가할 수 있다. 분모(Denominator)가 0에 가까워지는 경우 수치적 안전장치(Numerical Safeguard)가 필요하다.

이에 대응하는 CIoU 손실(CIoU Loss)은 L_CIoU = 1 − IoU + ρ²(b, b_gt) / c² + αv로 정의된다. 이러한 수식은 중첩 최대화(Overlap Maximization), 중심 거리 최소화(Center-Distance Minimization), 종횡비 일관성을 하나의 회귀 목적함수(Regression Objective)로 통합한다. 이는 상호 보완적인 최적화 신호를 제공하여 모델이 학습 과정에서 여러 기하학적 차원에 걸쳐 경계 상자 위치 추정 성능을 개선하도록 지원할 수 있다.

CIoU는 종횡비 구성요소(Aspect Ratio Component)가 절대적인 너비와 높이의 차이가 아니라 비율의 일관성(Proportional Consistency)을 측정하기 때문에 모든 경계 상자 오류가 독립적으로 해결되는 것을 보장하지 않는다. 두 경계 상자는 크기가 상당히 다르더라도 동일한 종횡비를 가질 수 있다. 이러한 경우 종횡비 페널티(Aspect Ratio Penalty)는 0이 되지만, IoU 구성요소(IoU Component)는 두 상자의 기하학적 불일치에 계속해서 페널티를 부여한다.

IoU, GIoU, DIoU, CIoU 사이의 차이는 복잡한 공간적 구성(Challenging Spatial Configuration)을 분석할 때 특히 명확하게 나타난다. IoU는 중첩만을 측정하고, GIoU는 포괄 영역 페널티를 추가하며, DIoU는 정규화된 중심 변위를 반영하고, CIoU는 종횡비 일관성을 추가적으로 고려한다. 각각의 수식은 서로 다른 기하학적 특성(Geometric Property)을 강조하며 경계 상자 위치 추정 오류에 대한 서로 다른 정보를 제공한다.

예측 경계 상자와 실제 정답 경계 상자가 동일한 경우 네 가지 지표는 모두 1의 값을 생성하며, 각각에 대응하는 손실값(Loss Value)은 0이 된다. 경계 상자가 중첩되지 않는 경우 기존 IoU는 0이 되는 반면, GIoU, DIoU, CIoU는 음의 유사도 값(Negative Similarity Value)과 1보다 큰 손실값을 생성할 수 있다. 이러한 확장된 측정값은 기존 IoU로는 구분하기 어려운 공간적 구성에 대한 추가적인 정보를 제공한다.

평가 지표(Evaluation Metric)와 학습 손실(Training Loss) 사이의 구분은 명확하게 유지되어야 한다. GIoU, DIoU, CIoU는 경계 상자 회귀 목적함수로 자주 사용되지만, 기존 IoU는 널리 사용되는 객체 탐지 벤치마크에서 표준 매칭 기준(Standard Matching Criterion)으로 유지된다. CIoU 손실을 사용하여 탐지기를 학습시켰다고 해서 표준화된 평균 정밀도(AP) 또는 평균 평균 정밀도(mAP)를 계산할 때 IoU를 CIoU로 대체해야 한다는 의미는 아니다.

DIoU는 중복 예측 필터링(Duplicate Prediction Filtering)을 개선하기 위해 비최대 억제(Non-Maximum Suppression, NMS)에 통합될 수도 있다. 기존 비최대 억제는 주로 예측 경계 상자 사이의 IoU에 의존하는 반면, 거리 인식 억제(Distance-Aware Suppression)는 경계 상자 중심 사이의 분리 거리도 추가적으로 고려한다. 이러한 기하학적 정보는 서로 다른 객체에 대응하면서 중첩되는 예측 결과를 구분하는 데 도움이 될 수 있으며, 특히 밀집되거나 부분적으로 가려진 환경(Partially Occluded Environment)에서 유용하다.

실제 구현(Practical Implementation)에서는 수치적 안정성(Numerical Stability)과 좌표 규칙(Coordinate Convention)을 신중하게 처리해야 한다. 경계 상자는 유효한 양의 너비와 높이를 가져야 하며, 계산 과정에서는 적절한 수치적 안전장치를 통해 0으로 나누는 연산(Division by Zero)을 방지해야 한다. 일관성이 부족한 좌표 형식(Coordinate Format), 유효하지 않은 어노테이션(Invalid Annotation), 잘못된 교집합 계산, 퇴화된 경계 상자(Degenerate Bounding Box)에 대한 부적절한 처리는 오해를 유발하는 지표 값과 불안정한 학습 동작(Unstable Training Behavior)을 발생시킬 수 있다.

IoU 기반 지표(IoU-Based Metric)의 효율적인 계산은 대규모 데이터셋을 평가하거나 현대적인 객체 탐지 모델을 학습할 때 필수적이다. 벡터화된 텐서 연산(Vectorized Tensor Operation)을 사용하면 여러 경계 상자 사이의 기하학적 관계를 동시에 계산할 수 있다. 쌍별 IoU 행렬(Pairwise IoU Matrix)은 예측 매칭(Prediction Matching)을 지원하며, 서로 대응하는 예측 결과와 목표 사이의 정렬된 계산(Aligned Computation)은 일반적으로 회귀 손실에 사용되어 불필요한 계산 오버헤드(Computational Overhead)를 감소시킨다.

IoU 기반 측정 방식은 기존 2차원 경계 상자(Two-Dimensional Bounding Box)를 넘어 확장될 수도 있다. 분할 평가(Segmentation Evaluation)는 예측 픽셀 영역과 실제 정답 픽셀 영역에 IoU를 적용하며, 3차원 객체 탐지(Three-Dimensional Object Detection)는 공간적 경계 상자 사이의 체적 중첩(Volumetric Overlap)을 평가한다. 그러나 축 정렬 직사각형을 대상으로 개발된 GIoU, DIoU, CIoU 수식을 회전 경계 상자(Rotated Bounding Box), 마스크(Mask), 3차원 객체(Three-Dimensional Object)에 적용하려면 적절한 기하학적 변형(Geometric Adaptation)이 필요하다.

적절한 위치 추정 손실(Localization Loss)을 선택하려면 모델 아키텍처(Model Architecture), 객체 특성(Object Characteristic), 데이터셋 구성(Dataset Composition), 배포 요구사항(Deployment Requirements)을 고려해야 한다. IoU는 표준화된 중첩 측정값을 제공하고, GIoU는 중첩되지 않는 공간적 구성을 처리하며, DIoU는 중심 정렬을 강조하고, CIoU는 종횡비 일관성을 반영한다. 비교 실험(Comparative Experiment)은 일관된 평가 조건에서 수렴 동작(Convergence Behavior), 위치 추정 정확도(Localization Accuracy), 계산 효율성(Computational Efficiency), 벤치마크 성능(Benchmark Performance)을 조사해야 한다.

신뢰성 있는 컴퓨터 비전 평가(Reliable Computer Vision Evaluation)는 궁극적으로 이러한 기하학적 지표의 수학적 특성(Mathematical Property)과 실질적인 한계(Practical Limitation)를 모두 이해하는 데 의존한다. IoU, GIoU, DIoU, CIoU는 공간적 일치도(Spatial Agreement)를 측정하고 최적화하기 위한 상호 보완적인 접근 방식을 제공한다. 이러한 지표를 적절하게 적용하면 정확한 경계 상자 회귀(Accurate Bounding-Box Regression), 재현 가능한 객체 탐지 벤치마킹(Reproducible Object Detection Benchmarking), 체계적인 위치 추정 오류 분석(Systematic Localization Error Analysis), 실제 인공지능 시스템에서의 신뢰성 있는 시각적 인식(Dependable Visual Perception)을 지원할 수 있다.

## 04.03 Precision Recall for Detection [w/Code]

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

정밀도(Precision)와 재현율(Recall)은 객체 탐지 시스템(Object Detection System)의 효과성을 측정하기 위한 기본적인 평가 지표(Evaluation Metric)이다. 일반적인 이미지 분류(Image Classification)와 달리 객체 탐지는 올바른 의미론적 식별(Semantic Identification)과 정확한 공간적 위치 추정(Spatial Localization)을 모두 요구한다. 정밀도는 예측된 탐지 결과의 신뢰성을 측정하는 반면, 재현율은 객체 발견의 완전성(Completeness)을 측정한다. 두 지표는 탐지 성능(Detection Performance)에 대한 상호 보완적인 관점을 제공한다.

객체 탐지에서 정밀도와 재현율의 계산은 예측 객체(Predicted Object)와 실제 정답 어노테이션(Ground-Truth Annotation) 사이의 대응 관계(Correspondence)를 확립하는 것에서 시작된다. 각각의 예측 결과는 일반적으로 경계 상자(Bounding Box), 클래스 레이블(Class Label), 신뢰도 점수(Confidence Score)를 포함한다. 실제 정답 어노테이션은 참조 위치(Reference Location)와 범주(Category)를 제공한다. 평가는 사전에 정의된 매칭 기준(Matching Criteria)에 따라 개별 예측 결과가 어노테이션된 객체를 올바르게 표현하는지 판단한다.

교집합 대 합집합 비율(Intersection over Union, IoU)은 공간적 대응 관계(Spatial Correspondence)를 확립하기 위한 주요 기하학적 기준(Geometric Criterion)을 제공한다. 이는 예측 경계 상자와 실제 정답 경계 상자 사이의 교집합 면적(Intersection Area)을 합집합 면적(Union Area)에 대한 비율로 측정한다. 예측된 범주가 참조 범주(Reference Category)와 일치하고 IoU가 요구되는 위치 추정 임계값(Localization Threshold)을 충족하는 경우, 해당 예측은 일반적으로 올바른 탐지의 후보로 인정된다.

참 양성(True Positive, TP)은 평가 프로토콜(Evaluation Protocol)에 따라 평가 대상인 실제 정답 객체와 성공적으로 매칭된 예측 결과를 나타낸다. 참 양성 탐지(True-Positive Detection)는 의미론적 정확성(Semantic Correctness), 충분한 공간적 중첩(Spatial Overlap), 적용 가능한 매칭 제한조건(Matching Restriction)을 충족해야 한다. 따라서 참 양성의 수는 단순한 분류 정확도(Classification Accuracy)가 아니라 탐지 모델의 인식 능력(Recognition Capability)과 위치 추정 능력(Localization Capability)을 결합하여 반영한다.

거짓 양성(False Positive, FP)은 지정된 평가 기준(Evaluation Criteria)에 따라 유효한 실제 정답 객체와 대응하지 않는 예측 탐지 결과를 나타낸다. 이러한 오류는 잘못된 범주 할당(Incorrect Category Assignment), 불충분한 경계 상자 중첩(Insufficient Bounding-Box Overlap), 중복 예측(Duplicate Prediction), 관련 없는 배경 영역(Background Region)의 탐지로 인해 발생할 수 있다. 거짓 양성은 탐지 출력(Detection Output)의 신뢰성을 감소시키며 실제 운영 시스템(Operational System)에서 불필요한 개입(Intervention)을 발생시킬 수 있다.

거짓 음성(False Negative, FN)은 객체 탐지 평가 절차(Detection Evaluation Procedure)가 완료된 이후에도 매칭되지 않은 평가 대상 실제 정답 객체를 나타낸다. 이러한 오류는 불충분한 신뢰도 점수(Insufficient Confidence Score), 부정확한 위치 추정(Inaccurate Localization), 잘못된 분류(Incorrect Classification), 객체 인식의 완전한 실패로 인해 발생할 수 있다. 거짓 음성은 불완전한 시각적 인식(Incomplete Visual Perception)을 나타내며, 미탐지 객체(Missed Object)가 중대한 운영상 결과(Operational Consequence)를 초래할 수 있는 응용 분야에서 특히 중요하다.

참 음성(True Negative, TN)은 가능한 배경 영역의 수가 사실상 제한되지 않기 때문에 일반적인 객체 탐지 평가에서 명시적으로 정의되지 않는 경우가 많다. 사전에 정의된 샘플(Predefined Sample)을 대상으로 하는 분류 작업(Classification Task)과 달리 객체 탐지는 연속적인 공간 영역(Continuous Spatial Region)에서 객체를 탐색한다. 따라서 정밀도와 재현율은 참 양성과 참 음성의 수에 기반하는 일반적인 정확도(Accuracy)보다 더욱 의미 있는 측정 결과를 제공한다.

정밀도(Precision)는 수학적으로 Precision = TP / (TP + FP)로 정의되며, 여기서 TP는 참 양성의 수를 나타내고 FP는 거짓 양성의 수를 나타낸다. 이 지표는 유지된 전체 예측 결과 중 올바른 탐지로 인정되는 예측 결과의 비율을 측정한다. 높은 정밀도 값은 보고된 객체의 대부분이 유효하다는 것을 의미하는 반면, 낮은 정밀도 값은 잘못된 예측(Incorrect Prediction)이 상대적으로 빈번하게 발생한다는 것을 나타낸다.

재현율(Recall)은 수학적으로 Recall = TP / (TP + FN)으로 정의되며, 여기서 FN은 거짓 음성의 수를 나타낸다. 이 지표는 평가 대상인 전체 실제 정답 객체 중 성공적으로 탐지된 객체의 비율을 측정한다. 높은 재현율은 포괄적인 객체 발견(Comprehensive Object Discovery)을 나타내는 반면, 낮은 재현율은 상당한 비율의 관련 객체가 탐지되지 않거나 요구되는 매칭 기준(Matching Criteria)을 충족하지 못한다는 것을 나타낸다.

100개의 실제 정답 객체를 포함하는 평가 데이터셋(Evaluation Dataset)을 고려해 보자. 객체 탐지 모델이 90개의 예측 결과를 생성하고 그중 80개가 올바르게 매칭되었다면, 참 양성은 80개, 거짓 양성은 10개, 거짓 음성은 20개가 된다. 이 경우 정밀도는 약 88.89%이며 재현율은 80%이다. 이러한 예시는 두 평가 지표가 동일한 탐지 결과(Detection Result)의 서로 다른 측면을 어떻게 설명하는지를 보여준다.

일대일 매칭(One-to-One Matching)은 중복 예측이 탐지 성능을 인위적으로 향상시키는 것을 방지하기 위해 필수적이다. 일반적인 평가 프로토콜에서는 주어진 IoU 임계값(IoU Threshold)에서 각각의 평가 대상 실제 정답 객체가 일반적으로 하나의 예측 결과와만 매칭될 수 있다. 특수한 벤치마크 규칙(Benchmark Rule)이 별도로 정의하지 않는 한, 이미 매칭된 객체에 대응하는 추가적인 예측 결과는 일반적으로 거짓 양성으로 계산된다.

평가 과정에서 예측 결과는 일반적으로 신뢰도 점수의 내림차순(Descending Order)으로 처리된다. 각각의 예측 결과는 동일한 범주와 이미지에 속하는 평가 대상 실제 정답 객체와 비교된다. 매칭 절차(Matching Procedure)는 충분한 중첩을 가지면서 아직 매칭되지 않은 참조 객체(Reference Object)가 존재하는지 판단한다. 이러한 신뢰도 기반 순위 결정 과정(Confidence-Ranked Process)은 평가 지표 계산(Metric Calculation)에 사용되는 참 양성과 거짓 양성 결과의 순서를 확립한다.

신뢰도 점수(Confidence Score)는 탐지 동작(Detection Behavior)을 제어하는 데 핵심적인 역할을 수행한다. 탐지 아키텍처(Detection Architecture)에 따라 이러한 점수는 객체 존재 가능성(Objectness), 범주 신뢰도(Category Confidence) 또는 여러 예측 구성요소(Prediction Component)의 조합을 나타낼 수 있다. 신뢰도 점수는 예측 결과의 순위를 결정하기 위한 기반을 제공하지만, 탐지 결과가 의미론적 및 기하학적으로 정확할 가능성에 대한 보정된 확률(Calibrated Probability)을 반드시 나타내는 것은 아니다.

신뢰도 임계값(Confidence Threshold)은 특정 운영 지점(Operating Point)에서 평가를 위해 어떤 예측 결과를 유지할 것인지 결정한다. 임계값을 높이면 일반적으로 낮은 신뢰도의 예측 결과가 제거되며, 재현율이 감소하는 대신 정밀도가 향상될 수 있다. 임계값을 낮추면 더 많은 예측 결과가 유지되고 추가적인 실제 정답 객체를 탐지할 수 있지만, 동시에 더 많은 거짓 양성 탐지(False-Positive Detection)가 발생할 수 있다.

정밀도와 재현율 사이의 관계는 객체 탐지의 근본적인 상충 관계(Trade-Off)를 반영한다. 보수적인 탐지기(Conservative Detector)는 높은 신뢰성을 가진 예측 결과를 생성하는 동시에 탐지하기 어려운 객체를 놓칠 수 있다. 더욱 허용적인 탐지기(Permissive Detector)는 더 높은 비율의 관련 객체를 식별할 수 있지만 추가적인 거짓 경보(False Alarm)를 발생시킬 수 있다. 바람직한 균형은 운영 목표(Operational Objective)와 탐지 오류(Detection Error)가 초래하는 상대적인 결과에 따라 달라진다.

정밀도-재현율 곡선(Precision-Recall Curve, PR Curve)은 다양한 신뢰도 임계값에서 탐지 성능을 체계적으로 표현한다. 일반적으로 재현율은 수평축(Horizontal Axis)에 표시되며, 정밀도는 수직축(Vertical Axis)에 표시된다. 각각의 지점은 순위가 지정된 예측 결과(Ranked Prediction)에서 도출된 특정 운영 조건(Operating Condition)에 대응한다. 이러한 곡선은 객체 발견이 더욱 포괄적으로 이루어짐에 따라 예측 신뢰성(Prediction Reliability)이 어떻게 변화하는지를 보여준다.

우수한 객체 탐지 모델은 일반적으로 넓은 재현율 범위에서 높은 정밀도를 유지한다. 이러한 동작은 과도한 거짓 양성 탐지를 발생시키지 않으면서 추가적인 객체를 발견할 수 있음을 나타낸다. 반대로 재현율이 증가함에 따라 정밀도가 급격하게 감소하는 것은 낮은 신뢰도의 예측 결과에 상당한 오류가 포함되어 있음을 의미한다. 이러한 패턴은 신뢰도 순위 결정(Confidence Ranking)과 탐지 신뢰성(Detection Reliability)에 대한 중요한 정보를 제공한다.

평균 정밀도(Average Precision, AP)는 정밀도와 재현율 사이의 관계를 하나의 수치적 측정값(Numerical Measurement)으로 요약한다. 계산 방식은 평가 프로토콜에서 지정한 보간 절차(Interpolation Procedure)와 적분 절차(Integration Procedure)에 따라 달라진다. 평균 평균 정밀도(Mean Average Precision, mAP)는 여러 객체 범주에 걸쳐 이러한 개념을 확장하며, 특정 벤치마크에서는 여러 IoU 임계값까지 고려한다. 따라서 정밀도와 재현율은 더욱 종합적인 객체 탐지 벤치마킹(Detection Benchmarking)을 위한 수학적 기반(Mathematical Foundation)을 확립한다.

F1 점수(F1-Score)는 정밀도와 재현율을 조화 평균(Harmonic Mean)을 사용하여 결합하며, F1 = 2 × Precision × Recall / (Precision + Recall)로 표현된다. 이러한 수식은 두 지표 사이의 상당한 불균형(Imbalance)에 페널티를 부여하며, 지정된 신뢰도 임계값과 IoU 임계값에서 유용한 종합 측정값을 제공한다. 그러나 F1 점수는 가능한 전체 운영 조건(Operating Condition)의 범위에서 나타나는 탐지 동작을 설명하지는 못한다.

F-베타 점수(F-Beta Score)는 정밀도와 재현율에 서로 다른 상대적 중요도(Relative Importance)를 부여함으로써 F1 점수를 일반화한다. 수식은 Fβ = (1 + β²) × Precision × Recall / (β² × Precision + Recall)로 표현된다. β가 1보다 크면 재현율을 강조하고, 1보다 작으면 정밀도를 강조한다. 이러한 유연성(Flexibility)은 서로 다른 탐지 오류가 비대칭적인 결과(Asymmetric Consequence)를 초래하는 응용 분야에서의 평가를 지원한다.

IoU 임계값(IoU Threshold)과 신뢰도 임계값(Confidence Threshold)은 객체 탐지 평가에서 서로 다른 목적을 수행한다. IoU 임계값은 예측 영역과 참조 영역 사이에서 허용되는 최소한의 기하학적 일치도(Geometric Agreement)를 정의하는 반면, 신뢰도 임계값은 어떤 예측 결과를 유지할 것인지 결정한다. 두 임계값 중 어느 하나를 변경하더라도 정밀도와 재현율에 영향을 미칠 수 있지만, 각각의 영향은 위치 추정 품질(Localization Quality)과 예측 선택(Prediction Selection)의 서로 다른 측면을 나타낸다.

IoU 임계값을 높이면 일반적으로 더욱 엄격한 위치 추정 요구사항(Localization Requirements)이 적용되며 성공적인 매칭의 수가 감소할 수 있다. 이전에 참 양성으로 분류되었던 예측 결과가 거짓 양성으로 변경될 수 있으며, 이에 대응하는 실제 정답 객체는 거짓 음성이 될 수 있다. 여러 IoU 임계값에서 정밀도와 재현율을 평가하면 대략적인 객체 인식(Coarse Recognition)과 정확한 공간적 위치 추정(Accurate Spatial Localization)을 구분하는 데 도움이 된다.

다중 클래스 객체 탐지(Multi-Class Object Detection)는 서로 다른 의미론적 범주(Semantic Category)에 걸쳐 정밀도와 재현율을 계산해야 한다. 클래스별 측정(Per-Class Measurement)은 탐지기가 여러 객체 유형에 대해 일관된 성능을 나타내는지 또는 범주별 취약점(Category-Specific Weakness)을 가지고 있는지를 보여준다. 모델은 자주 관측되는 범주에서 뛰어난 결과를 달성하는 동시에 희소하거나 시각적으로 모호하거나 탐지하기 어려운 객체 클래스에서 상당히 낮은 재현율 또는 정밀도를 나타낼 수 있다.

매크로 평균(Macro Averaging)은 각각의 평가 대상 객체 범주에 대해 정밀도 또는 재현율을 독립적으로 계산한 후 산술 평균(Arithmetic Mean)을 구하는 방식이다. 이러한 접근 방식은 개별 범주의 출현 빈도(Frequency)와 관계없이 동일한 중요도를 부여한다. 매크로 평균 측정값(Macro-Averaged Measurement)은 평가 데이터셋에서 드물게 나타나는 범주를 포함하여 모든 범주에서 신뢰성 있는 탐지가 중요한 경우 특히 유용하다.

마이크로 평균(Micro Averaging)은 정밀도와 재현율을 계산하기 전에 여러 범주의 참 양성, 거짓 양성, 거짓 음성을 통합하여 집계한다. 이러한 접근 방식은 더 많은 객체 또는 예측 결과를 제공하는 범주에 더 큰 영향력을 부여한다. 마이크로 평균 측정값(Micro-Averaged Measurement)은 전체적인 탐지 동작을 설명하지만, 평가 데이터셋에 상당한 클래스 불균형(Class Imbalance)이 존재하는 경우 충분히 표현되지 않은 범주(Underrepresented Category)의 낮은 성능을 감출 수 있다.

객체 크기(Object Size)는 소형 객체가 더 적은 관측 가능한 시각적 특징(Observable Visual Feature)을 포함하기 때문에 정밀도와 재현율에 상당한 영향을 미칠 수 있다. 소형 객체(Small Object)는 위치 추정 오류(Localization Error), 이미지 크기 조정(Image Resizing), 배경 간섭(Background Interference), 불충분한 신뢰도 점수에 더욱 취약하다. 서로 다른 객체 크기에 대해 정밀도와 재현율을 개별적으로 평가하면 스케일 의존적 한계(Scale-Dependent Limitation)를 식별하고 탐지 아키텍처와 입력 해상도(Input Resolution)의 개선을 지원할 수 있다.

가려짐(Occlusion)과 밀집 환경(Crowded Environment)은 신뢰성 있는 객체 탐지에 추가적인 어려움을 발생시킨다. 서로 중첩되는 객체는 중복 예측, 부정확한 경계 상자 또는 미탐지 인스턴스(Missed Instance)를 발생시킬 수 있다. 비최대 억제(Non-Maximum Suppression, NMS)는 중복 거짓 양성(Duplicate False Positive)을 감소시킬 수 있지만, 인접한 객체(Neighboring Object)에 대응하는 유효한 탐지 결과까지 억제할 수 있다. 이러한 상호작용(Interaction)은 복잡한 시각적 장면(Visual Scene)에서 정밀도와 재현율 사이의 균형에 직접적인 영향을 미친다.

오류 분석(Error Analysis)은 거짓 양성 탐지와 거짓 음성 탐지의 다양한 발생 원인을 구분해야 한다. 분류 오류(Classification Error), 위치 추정 실패(Localization Failure), 중복 예측(Duplicate Prediction), 배경 혼동(Background Confusion), 미탐지 객체(Missed Object)는 서로 다른 실패 메커니즘(Failure Mechanism)을 나타낸다. 이러한 메커니즘을 개별적으로 조사하면 엔지니어가 특징 추출(Feature Extraction), 경계 상자 회귀(Bounding-Box Regression), 신뢰도 추정(Confidence Estimation), 학습 데이터(Training Data), 후처리 전략(Postprocessing Strategy) 중 어떤 부분에 개선을 집중해야 하는지 판단할 수 있다.

정밀도와 재현율을 해석할 때는 통계적 신뢰성(Statistical Reliability)도 고려해야 한다. 소규모 평가 데이터셋이나 어노테이션된 객체의 수가 적은 범주에서 획득한 측정값은 상당한 불확실성(Uncertainty)을 나타낼 수 있다. 신뢰 구간(Confidence Interval)과 적절한 재표본화 방법(Resampling Method)은 평가 지표의 변동성(Metric Variability)을 추정하는 데 도움이 된다. 상관관계가 있는 비디오 프레임(Correlated Video Frame)이나 반복 검사(Repeated Inspection)의 경우, 재표본화는 샘플의 완전한 독립성(Sample Independence)을 가정하기보다 관련 그룹을 유지해야 한다.

평가 구현(Evaluation Implementation)은 정의되지 않은 지표 값(Undefined Metric Value)을 어떻게 처리할 것인지 명시적으로 정의해야 한다. 유지된 예측 결과가 하나도 없는 경우 정밀도는 수학적으로 정의되지 않으며, 평가 대상 실제 정답 객체가 존재하지 않는 경우 재현율은 정의되지 않는다. 평가 프레임워크(Evaluation Framework)는 0의 값을 할당하거나 해당 범주를 제외하거나 문서화된 다른 규칙을 적용할 수 있다. 재현 가능하고 의미 있는 비교(Reproducible and Meaningful Comparison)를 보장하기 위해서는 일관된 처리 방식(Consistent Handling)이 필요하다.

산업용 비전 시스템(Industrial Vision System)은 응용 분야별 정밀도 및 재현율 목표(Application-Specific Precision and Recall Target)를 요구하는 경우가 많다. 자동화된 결함 검사(Automated Defect Inspection)에서 높은 재현율은 결함 부품(Defective Component)을 식별하는 데 필수적이며, 높은 정밀도는 정상 제품(Acceptable Product)의 불필요한 불합격 처리를 감소시킨다. 적절한 운영 임계값(Operating Threshold)은 단순히 벤치마크 지표를 최대화하는 것이 아니라 제품 품질(Product Quality), 검사 비용(Inspection Cost), 생산 처리량(Production Throughput), 허용 가능한 결함 유출률(Acceptable Defect Escape Rate) 사이의 균형을 유지해야 한다.

자율 로봇공학(Autonomous Robotics)과 기타 실시간 인식 시스템(Real-Time Perception System)은 추가적인 운영상 고려사항(Operational Consideration)을 도입한다. 미탐지 장애물(Missed Obstacle)은 환경 이해(Environmental Understanding)를 저해할 수 있으며, 과도한 거짓 탐지(False Detection)는 불필요한 정지(Unnecessary Stopping) 또는 비효율적인 내비게이션(Inefficient Navigation)을 발생시킬 수 있다. 따라서 정밀도와 재현율은 대표적인 환경 조건(Representative Environmental Condition)에서 평가되어야 하며, 탐지 지연시간(Detection Latency), 위치 추정 정확도(Localization Accuracy), 시간적 안정성(Temporal Stability), 시스템 수준의 안전 요구사항(System-Level Safety Requirements)과 함께 해석되어야 한다.

임계값 최적화(Threshold Optimization)는 대상 배포 환경(Intended Deployment Environment)을 대표하는 독립적인 검증 데이터셋(Independent Validation Dataset)을 사용하여 수행되어야 한다. 테스트 데이터셋의 결과에서 신뢰도 임계값을 직접 선택하면 평가 편향(Evaluation Bias)이 발생하고 지나치게 낙관적인 성능 추정값(Performance Estimate)이 생성될 수 있다. 운영 임계값이 확립된 이후에는 고정된 평가 프로토콜(Fixed Evaluation Protocol)을 사용하여 독립적인 테스트 데이터셋(Independent Test Dataset)에서 최종 정밀도와 재현율을 측정해야 한다.

신뢰성 있는 객체 탐지 평가(Reliable Object Detection Evaluation)는 궁극적으로 정밀도와 재현율을 공간적 매칭 기준(Spatial Matching Criteria), 신뢰도 순위 결정(Confidence Ranking), 클래스 분포(Class Distribution), 환경 조건(Environmental Condition), 운영 목표(Operational Objective)와 함께 해석해야 한다. 이러한 지표는 예측 신뢰성(Prediction Reliability)과 탐지 완전성(Detection Completeness)에 대한 상호 보완적인 측정값을 제공한다. 이러한 지표의 체계적인 적용은 정밀도-재현율 분석(Precision-Recall Analysis), 평균 정밀도 벤치마킹(Average Precision Benchmarking), 임계값 최적화(Threshold Optimization), 신뢰성 있는 컴퓨터 비전 배포(Dependable Computer Vision Deployment)를 위한 기반을 확립한다.

## 04.04 AP mAP COCO and PASCAL VOC [w/Code]

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

평균 정밀도(Average Precision, AP)와 평균 평균 정밀도(Mean Average Precision, mAP)는 다양한 신뢰도 임계값(Confidence Threshold), 객체 범주(Object Category), 공간적 위치 추정 요구사항(Spatial Localization Requirements)에 걸쳐 객체 탐지 성능(Object Detection Performance)을 측정하기 위한 기본적인 평가 지표(Evaluation Metric)이다. 단일 운영 지점(Operating Point)에서 계산되는 정밀도(Precision)와 재현율(Recall)과 달리, 이러한 지표는 더욱 광범위한 탐지 동작(Detection Behavior)을 종합적으로 나타낸다. 또한 객체 탐지 모델, 학습 전략(Training Strategy), 벤치마크 결과(Benchmark Result)를 비교하기 위한 표준화된 수치적 측정값을 제공한다.

평균 정밀도(Average Precision, AP)는 순위가 지정된 탐지 예측 결과의 집합에서 정밀도와 재현율 사이의 관계를 측정한다. 추가적인 탐지 결과가 수용됨에 따라 모델이 예측 신뢰성을 유지하면서 실제 정답 객체(Ground-Truth Object)를 성공적으로 식별할 수 있는지를 평가한다. 높은 AP 값은 탐지기가 과도한 거짓 양성 탐지(False-Positive Detection)를 발생시키지 않으면서 높은 재현율을 달성한다는 것을 나타낸다.

평균 정밀도의 계산은 평가 데이터셋(Evaluation Dataset) 전체에서 탐지 예측 결과(Detection Prediction)를 수집하는 것으로 시작된다. 각각의 예측 결과는 일반적으로 이미지 식별자(Image Identifier), 예측 범주(Predicted Category), 경계 상자 좌표(Bounding-Box Coordinate), 신뢰도 점수(Confidence Score)를 포함한다. 예측 결과는 객체 범주에 따라 그룹화되며 신뢰도를 기준으로 순위가 결정된다. 이러한 순위 결정(Ranking)은 개별 탐지 결과가 정밀도-재현율 관계(Precision-Recall Relationship)에 기여하는 순서를 확립한다.

공간적 매칭(Spatial Matching)은 예측 경계 상자(Predicted Bounding Box)가 평가 대상 실제 정답 객체에 대응하는지 판단한다. 교집합 대 합집합 비율(Intersection over Union, IoU)은 예측 경계 상자와 참조 경계 상자 사이의 기하학적 일치도(Geometric Agreement)를 측정한다. 예측 결과는 일반적으로 범주가 올바르고 IoU가 요구되는 임계값을 충족하며 평가 프로토콜(Evaluation Protocol)에서 확립한 매칭 규칙(Matching Rule)을 준수할 때 참 양성(True Positive, TP)으로 인정된다.

매칭 기준(Matching Criteria)을 충족하지 못하는 예측 결과는 일반적으로 거짓 양성(False Positive, FP)으로 분류된다. 이러한 오류는 잘못된 분류(Incorrect Classification), 불충분한 공간적 중첩(Insufficient Spatial Overlap), 중복 탐지(Duplicate Detection), 배경 혼동(Background Confusion)으로 인해 발생할 수 있다. 매칭되지 않은 평가 대상 실제 정답 객체는 거짓 음성(False Negative, FN)의 수에 기여한다. 특수한 벤치마크 규칙(Benchmark Rule)은 특정 어노테이션이나 예측 결과를 평가에서 제외하여 일반적인 탐지 오류로 처리되지 않도록 할 수 있다.

예측 결과의 순위 결정과 매칭이 완료되면 누적 참 양성 수(Cumulative True-Positive Count)와 누적 거짓 양성 수(Cumulative False-Positive Count)가 계산된다. 순위가 지정된 예측 시퀀스(Ranked Prediction Sequence)의 각 위치에서 정밀도는 누적 참 양성의 수를 평가된 전체 예측 결과의 수로 나누어 계산한다. 재현율은 누적 참 양성의 수를 해당 범주에 속하는 평가 대상 실제 정답 객체의 전체 수로 나누어 계산한다.

정밀도-재현율 곡선(Precision-Recall Curve, PR Curve)은 점진적으로 낮은 신뢰도의 예측 결과가 포함됨에 따라 변화하는 탐지 성능을 나타낸다. 추가적인 예측 결과가 평가되면 재현율은 일반적으로 증가하거나 동일하게 유지되는 반면, 정밀도는 해당 예측 결과의 정확성에 따라 증가하거나 감소할 수 있다. 이러한 관계는 탐지기가 유효한 탐지 결과에 높은 신뢰도 점수를 할당하고 부정확하거나 신뢰성이 낮은 예측 결과에 낮은 신뢰도 점수를 할당하는지를 보여준다.

평균 정밀도(Average Precision)는 개념적으로 정밀도-재현율 곡선 아래 면적(Area Under the Precision-Recall Curve)과 관련된다. 연속적인 수학적 표현(Continuous Mathematical Representation)은 AP = ∫₀¹ p(r) dr로 나타낼 수 있으며, 여기서 p(r)은 재현율 수준 r에서의 정밀도를 나타낸다. 실제 탐지 결과는 연속 함수(Continuous Function)가 아니라 이산적인 관측값(Discrete Observation)을 생성하므로, 벤치마크 구현에서는 특정 보간(Interpolation), 샘플링(Sampling), 수치적 집계 절차(Numerical Aggregation Procedure)를 사용한다.

정밀도 보간(Precision Interpolation)은 관측된 정밀도-재현율 측정값으로부터 비증가 정밀도 포락선(Nonincreasing Precision Envelope)을 구성하기 위해 일반적으로 사용된다. 특정 재현율 수준에서의 보간된 정밀도(Interpolated Precision)는 해당 재현율 수준 또는 그보다 높은 재현율 수준에서 관측된 정밀도의 최댓값으로 정의된다. 이러한 절차는 국소적 변동(Local Fluctuation)의 영향을 감소시키며 순위가 지정된 탐지 결과 전반에 걸쳐 평균 정밀도를 계산하기 위한 표준화된 기반을 제공한다.

평균 정밀도의 수치적 값은 탐지 정확성(Detection Correctness)과 신뢰도 순위 결정(Confidence Ranking) 모두에 의존한다. 두 모델이 특정 신뢰도 임계값에서 동일한 수의 참 양성과 거짓 양성을 생성하더라도 서로 다른 AP 값을 달성할 수 있다. 올바른 탐지 결과를 잘못된 탐지 결과보다 일관되게 높은 순위에 배치하는 모델은 일반적으로 더 높은 평균 정밀도를 획득한다. 이는 재현율 누적(Recall Accumulation)의 초기 단계에서 더 높은 정밀도를 유지하기 때문이다.

평균 평균 정밀도(Mean Average Precision, mAP)는 여러 객체 범주에 걸쳐 성능을 집계함으로써 평균 정밀도의 개념을 확장한다. 고정된 IoU 임계값(Fixed IoU Threshold)을 사용하는 평가 프로토콜에서 mAP는 범주별 AP 값의 산술 평균(Arithmetic Mean)으로 계산된다. C가 평가 대상 범주의 수를 나타내는 경우 수학적 정의는 mAP = (1/C) × Σ AP_c로 표현되며, 여기서 AP_c는 범주 c의 평균 정밀도를 나타낸다.

범주 수준 평균화(Category-Level Averaging)는 일반적으로 평가 데이터셋 내에서의 출현 빈도(Frequency)와 관계없이 평가 대상 객체 클래스에 동일한 중요도를 부여한다. 따라서 자주 관측되는 범주가 최종 mAP 점수를 자동으로 지배하지 않는다. 이러한 특성은 다중 클래스 객체 탐지 시스템(Multi-Class Object Detection System)을 평가하는 데 mAP를 유용하게 만든다. 그러나 희소 객체(Rare Object)나 운영상 중요한 객체와 관련된 취약점을 식별하기 위해서는 개별 범주 점수(Category-Specific Score)가 여전히 필요하다.

PASCAL 시각 객체 클래스(PASCAL Visual Object Classes, PASCAL VOC)는 객체 탐지 평가를 위한 영향력 있는 표준 규칙(Evaluation Convention)을 확립하였다. 객체 탐지 벤치마크는 20개의 객체 범주를 포함하며, 전통적으로 성공적인 위치 추정(Successful Localization)을 판단하기 위해 0.50의 IoU 임계값을 사용한다. 계산된 범주별 평균 정밀도 값을 평균하여 지정된 평가 프로토콜에 따른 평균 평균 정밀도 측정값을 생성한다.

PASCAL VOC 2007 평가 프로토콜은 11점 보간 평균 정밀도 계산 방식(Eleven-Point Interpolated Average Precision Calculation)을 사용한다. 보간된 정밀도는 0.0부터 1.0까지 0.1 간격으로 설정된 11개의 사전 정의된 재현율 수준(Predefined Recall Level)에서 평가된다. 계산된 정밀도 값의 평균을 구하여 AP를 획득한다. 이러한 방법은 상대적으로 적은 수의 재현율 샘플링 지점(Recall Sampling Point)을 사용하여 정밀도-재현율 관계에 대한 표준화된 근사값(Standardized Approximation)을 제공한다.

VOC 2007 평균 정밀도의 수학적 수식(Mathematical Formulation)은 AP = (1/11) × Σ p_interp(r)로 표현되며, 여기서 r은 11개의 재현율 수준으로 구성된 집합에 속한다. 각각의 수준에서 보간된 정밀도는 해당 재현율 수준 또는 그보다 높은 수준에서 달성된 최대 정밀도를 나타낸다. 이러한 방식은 계산적으로 단순하지만 관측된 재현율의 모든 변화를 직접적으로 고려하지 않기 때문에 상대적으로 거친 추정값(Coarse Estimate)을 생성할 수 있다.

VOC 2010부터 시작된 이후의 PASCAL VOC 평가 프로토콜은 전체 지점 보간 방식(All-Point Interpolation Approach)을 채택하였다. 11개의 사전 정의된 재현율 수준에서 정밀도의 평균을 계산하는 대신, 관측된 재현율 변화에 걸쳐 보간된 정밀도 포락선(Interpolated Precision Envelope)을 적분한다. 이러한 방식은 특히 탐지 결과에 다수의 서로 다른 신뢰도 점수와 재현율 전이(Recall Transition)가 포함된 경우 정밀도-재현율 관계에 대한 더욱 상세한 표현을 제공한다.

VOC 2007과 이후 VOC 평가 절차 사이의 차이는 동일한 탐지 예측 결과에 대해서도 서로 다른 AP 값을 생성할 수 있다. 따라서 보간 방법(Interpolation Method)이 명시되지 않은 상태에서 결과를 단순히 VOC mAP로 보고하는 것은 충분하지 않을 수 있다. 재현 가능한 벤치마킹(Reproducible Benchmarking)을 위해서는 데이터셋 버전(Dataset Version), 평가 구현(Evaluation Implementation), IoU 임계값, 범주 정의(Category Definition), 탐지하기 어렵거나 평가에서 제외된 어노테이션의 처리 방식을 문서화해야 한다.

맥락 속의 일반 객체(Common Objects in Context, COCO)는 더욱 종합적인 객체 탐지 평가 프레임워크(Object Detection Evaluation Framework)를 도입하였다. COCO 객체 탐지 벤치마크는 80개의 객체 범주를 포함하며 여러 IoU 임계값에 걸쳐 위치 추정 성능(Localization Performance)을 평가한다. 이러한 설계는 상대적으로 허용적인 중첩 임계값(Overlap Threshold)에서의 성공적인 탐지에만 의존하지 않고 정확한 경계 상자 위치 추정(Accurate Bounding-Box Localization)에 더욱 높은 중요도를 부여한다.

COCO의 주요 평균 정밀도 지표(Primary Average Precision Metric)는 0.50부터 0.95까지 0.05 간격으로 설정된 10개의 IoU 임계값에서 탐지 성능을 평가한다. 평균 정밀도는 벤치마크에서 규정한 평가 절차를 사용하여 각각의 평가 대상 범주와 IoU 임계값에 대해 계산된다. 이후 이러한 측정값을 평균하여 의미론적 인식(Semantic Recognition)과 점차 엄격해지는 공간적 위치 추정 요구사항을 모두 반영하는 종합적인 점수(Comprehensive Score)를 생성한다.

COCO는 0.00부터 1.00까지 0.01 간격으로 설정된 101개의 사전 정의된 재현율 수준에서 보간된 정밀도를 평가한다. 이러한 샘플링 해상도(Sampling Resolution)는 VOC 2007에서 사용되는 11점 보간 방식(Eleven-Point Interpolation)보다 훨씬 정밀하다. 표준화된 재현율 그리드(Standardized Recall Grid)는 공식 COCO 평가 프레임워크에서 정의한 범주, 위치 추정 임계값(Localization Threshold), 객체 크기 범위(Object-Size Range), 기타 평가 구성(Evaluation Configuration)에 걸쳐 일관된 집계를 지원한다.

AP@[0.50:0.95]라는 표기법(Notation)은 흔히 mAP\\@0.5:0.95로 표현되며, 10개의 COCO IoU 임계값과 평가 대상 객체 범주에 걸쳐 집계된 평균 정밀도를 나타낸다. 공식 COCO 용어(Terminology)는 일반적으로 AP를 사용하지만, 많은 객체 탐지 프레임워크(Object Detection Framework)는 동일한 주요 지표를 mAP로 보고한다. 이러한 명명 규칙(Naming Convention)을 이해하는 것은 벤치마크 결과표(Benchmark Table)를 해석하고 서로 다른 구현에서 획득한 결과를 비교할 때 필수적이다.

COCO는 추가적으로 0.50의 IoU 임계값에서 평가된 평균 정밀도를 나타내는 AP50을 보고한다. 이러한 지표는 객체 인식(Object Recognition)과 위치 추정 성능에 대해 상대적으로 허용적인 측정 기준을 제공한다. 높은 AP50을 달성하는 탐지기는 일반적으로 객체 영역(Object Region)을 성공적으로 식별할 수 있다. 그러나 이러한 결과가 예측 경계 상자가 실제 정답 객체의 공간적 경계(Spatial Boundary)를 정확하게 재현한다는 것을 반드시 의미하지는 않는다.

AP75는 0.75의 IoU 임계값에서 평가된 평균 정밀도를 나타낸다. AP50과 비교하여 이 지표는 훨씬 더 엄격한 기하학적 매칭 요구사항(Geometric Matching Requirements)을 적용한다. AP50과 AP75 사이에 상당한 차이가 존재하는 경우, 모델이 객체를 성공적으로 인식하지만 정밀한 위치 추정(Precise Localization)에는 어려움을 겪고 있음을 나타낼 수 있다. 이러한 차이는 경계 상자 회귀 품질(Bounding-Box Regression Quality)과 탐지 예측 결과의 공간적 정확도(Spatial Accuracy)에 대한 유용한 정보를 제공한다.

AP50이 0.90이고 AP75가 0.65이며 COCO AP@[0.50:0.95]가 0.58인 가상의 객체 탐지 모델(Hypothetical Object Detection Model)을 고려해 보자. 이러한 결과는 상대적으로 허용적인 위치 추정 요구사항에서는 높은 성능을 나타내지만, 기하학적 매칭 요구사항이 더욱 엄격해짐에 따라 탐지 효과성(Detection Effectiveness)이 감소한다는 것을 보여준다. 개별 IoU 임계값별 측정값(IoU-Specific Measurement)을 조사하면 AP50만 보고할 때 드러나지 않을 수 있는 위치 추정 취약점(Localization Weakness)을 식별하는 데 도움이 된다.

COCO는 일반적으로 AP_S, AP_M, AP_L로 표시되는 객체 크기별 평균 정밀도 측정값(Object-Size-Specific Average Precision Measurement)도 제공한다. 이러한 지표는 사전에 정의된 어노테이션 면적 범위(Annotation-Area Range)에 따라 소형 객체(Small Object), 중형 객체(Medium Object), 대형 객체(Large Object)의 탐지 성능을 평가한다. 벤치마크의 면적 규칙(Area Convention)에 따라 소형 객체는 일반적으로 32 × 32 픽셀보다 작은 면적을 가지며, 중형 객체는 중간 범위의 면적을 차지하고, 대형 객체는 96 × 96 픽셀보다 큰 면적을 가진다.

평균 재현율(Average Recall, AR)은 COCO 평가 프레임워크 내에서 평균 정밀도를 보완한다. 이는 지정된 탐지 수 제한(Detection Limit)과 위치 추정 임계값에서 달성 가능한 최대 재현율(Maximum Achievable Recall)을 종합적으로 나타낸다. COCO는 일반적으로 평가 구성에 따라 이미지당 최대 탐지 수를 1개, 10개, 100개로 설정한 AR 값을 보고한다. 이러한 측정값은 객체 발견 능력(Object Discovery Capability)과 예측 효율성(Prediction Efficiency)에 대한 추가적인 정보를 제공한다.

평가되는 최대 탐지 수(Maximum Number of Evaluated Detections)는 객체 탐지 모델이 상당히 서로 다른 수의 후보 예측 결과(Candidate Prediction)를 생성할 수 있기 때문에 벤치마크 결과에 영향을 미친다. 표준 COCO 경계 상자 AP 평가(Standard COCO Bounding-Box AP Evaluation)는 이미지별 및 범주별 평가 구성(Per-Image, Per-Category Evaluation Configuration)에서 최대 100개의 탐지 결과를 사용한다. 이러한 제한은 과도한 예측 결과의 영향을 제한하며 서로 다른 객체 탐지 아키텍처(Object Detection Architecture)에 걸쳐 일관된 평가 조건을 확립한다.

PASCAL VOC와 COCO는 특수 어노테이션(Special Annotation)의 처리 방식에서도 차이를 나타낸다. VOC는 일반적인 양성 객체 수에서 제외되는 탐지하기 어려운 객체 어노테이션(Difficult-Object Annotation)을 포함하는 반면, COCO는 군집 어노테이션(Crowd Annotation), 평가 제외 인스턴스(Ignored Instance), 면적 기반 평가 제한(Area-Based Evaluation Restriction)을 반영한다. 이러한 규칙은 매칭 동작(Matching Behavior)에 영향을 미치며 평가 지표 계산 과정에서 특정 예측 결과가 참 양성 또는 거짓 양성의 수에 기여하는지를 결정한다.

VOC mAP와 COCO AP 사이의 직접적인 수치 비교(Direct Numerical Comparison)는 두 벤치마크가 데이터셋, 객체 범주, 위치 추정 임계값, 보간 방법, 어노테이션 정책(Annotation Policy)에서 서로 다르기 때문에 일반적으로 적절하지 않다. IoU 0.50에서의 VOC mAP와 COCO AP50조차 반드시 동일한 것은 아니다. 의미 있는 비교(Meaningful Comparison)를 위해서는 동일한 평가 데이터셋, 매칭 절차(Matching Procedure), 집계 규칙(Aggregation Rule), 평가 지표 구성(Metric Configuration)이 필요하다.

평가 이전에 적용되는 신뢰도 임계값(Confidence Threshold)은 평균 정밀도 계산에 상당한 영향을 미칠 수 있다. 낮은 신뢰도의 예측 결과를 지나치게 많이 제거하면 탐지기가 달성 가능한 최대 재현율에 도달하지 못할 수 있다. 따라서 벤치마크 평가는 일반적으로 규정된 탐지 수 제한을 준수하면서 충분히 넓은 범위의 예측 결과를 유지한다. 반면 실제 운영을 위한 배포 임계값(Deployment Threshold)은 실질적인 정밀도 및 재현율 요구사항에 따라 별도로 선택된다.

비최대 억제(Non-Maximum Suppression, NMS)와 같은 후처리 절차(Postprocessing Procedure)도 평균 정밀도와 평균 평균 정밀도에 영향을 미친다. 효과적인 억제는 중복 거짓 양성 탐지(Duplicate False-Positive Detection)를 감소시키고 신뢰도 기반 순위가 지정된 예측 결과의 품질을 향상시킬 수 있다. 지나치게 공격적인 억제(Overly Aggressive Suppression)는 인접한 객체에 대응하는 유효한 탐지 결과를 제거하여 달성 가능한 재현율을 감소시킬 수 있다. 따라서 재현 가능한 비교를 지원하기 위해 평가 과정에서는 억제 임계값(Suppression Threshold)과 기타 후처리 매개변수(Postprocessing Parameter)를 문서화해야 한다.

평균 정밀도는 신뢰도 점수의 절대적인 보정(Absolute Calibration)보다 신뢰도 순위 결정의 품질을 주로 측정한다. 예측 점수에 대한 엄격한 증가 변환(Strictly Increasing Transformation)은 예측 순서, 필터링(Filtering), 기타 평가 조건을 변경하지 않는 경우 일반적으로 AP 값을 유지한다. 결과적으로 높은 평균 정밀도를 가진 탐지기라도 성공적인 탐지 확률(Probability of Successful Detection)을 정확하게 나타내지 못하는 신뢰도 값을 생성할 수 있다.

AP와 mAP의 실제 구현(Practical Implementation)은 수치 정밀도(Numerical Precision), 동일한 신뢰도 점수(Confidence-Score Tie), 비어 있는 범주(Empty Category), 평가 제외 어노테이션(Ignored Annotation), 경계 상자 좌표 규칙(Bounding-Box Coordinate Convention)을 신중하게 처리해야 한다. 잘못된 매칭 로직(Matching Logic)이나 일관성이 부족한 보간 절차는 사용자 정의 평가 코드(Custom Evaluation Code)와 공식 벤치마크 구현(Official Benchmark Implementation) 사이에 상당한 차이를 발생시킬 수 있다. 계산 정확성(Computational Correctness)과 재현성(Reproducibility)을 보장하기 위해 검증된 평가 라이브러리(Evaluation Library)를 기준으로 결과를 검증하는 것이 필수적이다.

산업용 객체 탐지 응용 분야(Industrial Object Detection Application)는 평균 정밀도를 실제 운영 성능 요구사항(Operational Performance Requirements)과 함께 해석해야 한다. 높은 mAP 점수가 반드시 허용 가능한 결함 탐지율(Defect Detection Rate), 충분히 정확한 위치 추정 또는 특정 배포 임계값에서의 신뢰성 있는 성능을 보장하는 것은 아니다. 범주별 재현율(Category-Specific Recall), 거짓 양성 발생 빈도(False-Positive Frequency), 위치 추정 오차(Localization Error), 추론 지연시간(Inference Latency), 환경적 강건성(Environmental Robustness)은 특정 산업용 시스템에서 더욱 직접적으로 활용할 수 있는 측정값을 제공할 수 있다.

신뢰성 있는 객체 탐지 벤치마킹(Reliable Object Detection Benchmarking)은 궁극적으로 평균 정밀도의 수학적 기반(Mathematical Foundation), 범주 수준 집계(Category-Level Aggregation), 신뢰도 순위 결정(Confidence Ranking), 공간적 매칭(Spatial Matching), 표준화된 평가 프로토콜(Standardized Evaluation Protocol)을 이해해야 한다. PASCAL VOC는 객체 탐지 평가의 기본적인 표준 규칙을 제공하는 반면, COCO는 더욱 종합적인 위치 추정 및 객체 스케일 평가(Object-Scale Assessment)를 도입한다. 이러한 평가 방법의 적절한 적용은 재현 가능한 모델 비교(Reproducible Model Comparison), 체계적인 오류 분석(Systematic Error Analysis), 신뢰성 있는 컴퓨터 비전 배포(Dependable Computer Vision Deployment)를 지원한다.

## 04.05 Small Medium Large Object Metrics

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

객체 크기(Object Size)는 컴퓨터 비전 시스템(Computer Vision System)의 성능에 영향을 미치는 기본적인 요소이며, 특히 객체 탐지(Object Detection)와 인스턴스 분할(Instance Segmentation)에서 중요하다. 서로 다른 공간적 스케일(Spatial Scale)로 나타나는 객체는 서로 다른 양의 시각적 정보(Visual Information)를 제공하여 각기 다른 인식 및 위치 추정 문제를 발생시킨다. 크기별 평가 지표(Size-Specific Evaluation Metric)는 이러한 차이를 측정하고 전체 탐지 점수(Aggregate Detection Score)에서 드러나지 않을 수 있는 성능 한계를 식별한다.

소형 객체(Small Object), 중형 객체(Medium Object), 대형 객체(Large Object)는 일반적으로 실제 물리적 크기(Physical Dimension)가 아니라 이미지 내에서 어노테이션된 공간적 면적(Annotated Spatial Area)에 따라 분류된다. 물리적으로 큰 객체라도 상당히 먼 거리에서 관측하면 작게 나타날 수 있으며, 물리적으로 작은 객체라도 가까운 거리에서 촬영하면 이미지의 상당한 영역을 차지할 수 있다. 따라서 객체 스케일 평가(Object-Scale Evaluation)는 주로 이미지 좌표(Image Coordinate)에서 나타나는 객체의 겉보기 크기(Apparent Size)를 반영한다.

맥락 속의 일반 객체(Common Objects in Context, COCO) 벤치마크는 크기별 객체 탐지 평가(Size-Specific Object Detection Evaluation)를 위해 널리 채택되는 표준 규칙을 확립하였다. 소형 객체는 32 × 32 픽셀보다 작은 어노테이션 면적(Annotation Area)을 가지며, 중형 객체는 32 × 32 픽셀과 96 × 96 픽셀 사이의 면적 범위를 차지하고, 대형 객체는 96 × 96 픽셀을 초과하는 면적을 가진다. 이러한 임계값(Threshold)은 서로 다른 공간적 스케일에서 탐지 성능을 분석하기 위한 표준화된 참조 범위(Standardized Reference Range)를 제공한다.

이에 대응하는 면적 임계값(Area Threshold)은 각각 1,024제곱 픽셀과 9,216제곱 픽셀이다. 이러한 값은 경계 상자(Bounding Box)의 너비와 높이에 대한 독립적인 요구사항이 아니라 공간적 면적(Spatial Area)을 나타낸다. 예를 들어, 너비가 16픽셀이고 높이가 80픽셀인 길쭉한 객체(Elongated Object)는 1,280제곱 픽셀의 경계 상자 면적(Bounding-Box Area)을 가진다. 경계 상자 면적을 분류 기준으로 사용하는 경우, 이 객체는 상대적으로 좁은 너비에도 불구하고 중형 객체 범위에 속한다.

공식 COCO 평가(Official COCO Evaluation)에서 실제 정답 객체의 크기 범주(Ground-Truth Size Category)는 데이터셋 어노테이션에 저장된 면적 값을 사용하여 결정하며, 이러한 값은 일반적으로 분할 면적(Segmentation Area)을 나타낸다. 따라서 어노테이션 면적은 객체를 포함하는 경계 상자의 면적과 다를 수 있다. 다른 면적 정의를 사용하면 일관성이 부족한 크기별 벤치마크 결과가 생성될 수 있으므로, 평가 구현(Evaluation Implementation)은 이러한 규칙과 경계값 처리 규칙(Boundary-Handling Rule)을 유지해야 한다.

소형 객체 평균 정밀도(Average Precision for Small Objects, AP_S)는 소형 객체 면적 범위 내에서의 탐지 성능을 측정한다. 중형 객체 평균 정밀도(Average Precision for Medium Objects, AP_M)는 중간 면적 범위를 차지하는 객체를 평가하며, 대형 객체 평균 정밀도(Average Precision for Large Objects, AP_L)는 대형 객체의 탐지 성능을 측정한다. 이러한 지표는 표준 COCO 정밀도-재현율 평가 절차(Precision-Recall Evaluation Procedure)를 사용하면서 평가 대상을 해당 객체 크기 범위로 제한한다.

크기별 평균 정밀도(Size-Specific Average Precision)는 0.50부터 0.95까지 0.05 간격으로 설정된 10개의 교집합 대 합집합 비율(Intersection over Union, IoU) 임계값에서 계산된다. 각각의 임계값에서 예측 결과는 벤치마크 프로토콜에 따라 평가 대상 실제 정답 객체와 매칭된다. 보간된 정밀도(Interpolated Precision)는 101개의 재현율 수준(Recall Level)에서 평가되며, 유효한 측정값을 재현율 수준, 객체 범주, 위치 추정 임계값에 걸쳐 집계하여 AP_S, AP_M, AP_L을 생성한다.

평가 절차(Evaluation Procedure)는 선택된 면적 범위를 벗어나는 실제 정답 객체와 예측 결과를 고려해야 한다. 공식 COCO 평가는 관련 없는 객체 스케일이 일반적인 탐지 오류(Detection Error)로 처리되는 것을 방지하기 위해 평가 제외 규칙(Ignore Rule)을 적용한다. 경계 상자 면적이 선택된 범위를 벗어나는 모든 예측 결과를 단순히 제거하는 방식은 공식 평가 동작(Official Evaluation Behavior)을 반드시 재현하는 것은 아니며, 오해를 유발하는 성능 측정값(Performance Measurement)을 생성할 수 있다.

평균 재현율(Average Recall, AR)은 서로 다른 공간적 스케일에서 객체 발견(Object Discovery)에 대한 상호 보완적인 정보를 제공한다. 이에 대응하는 측정값은 일반적으로 소형 객체 평균 재현율(Average Recall for Small Objects, AR_S), 중형 객체 평균 재현율(Average Recall for Medium Objects, AR_M), 대형 객체 평균 재현율(Average Recall for Large Objects, AR_L)로 표시된다. 크기별 평균 정밀도가 예측 신뢰성과 탐지 완전성을 모두 반영하는 반면, 크기별 평균 재현율은 규정된 최대 탐지 수 제한(Maximum Detection Limit)에서 여러 위치 추정 임계값에 걸쳐 달성된 재현율을 종합적으로 나타낸다.

소형 객체 탐지(Small-Object Detection)는 작은 이미지 영역에 제한적인 시각적 정보만 포함되기 때문에 특히 어렵다. 세밀한 텍스처(Fine-Grained Texture), 구별 가능한 형태(Distinctive Shape), 범주별 특징(Category-Specific Feature)은 불과 몇 개의 픽셀만을 차지할 수 있다. 이미지 노이즈(Image Noise), 압축 왜곡(Compression Artifact), 모션 블러(Motion Blur), 조명 변화(Illumination Change)는 이러한 제한적인 관측 정보를 더욱 저하시킬 수 있다. 결과적으로 소형 객체는 분류 오류(Classification Error), 부정확한 위치 추정(Inaccurate Localization), 미탐지(Missed Detection)에 더욱 취약하다.

위치 추정 오류(Localization Error)는 소형 객체의 IoU 값에 불균형적으로 큰 영향을 미친다. 수평 방향으로 2픽셀만큼 이동한 두 개의 동일한 정사각형 경계 상자를 고려해 보자. 10 × 10 픽셀 크기의 경계 상자에서는 IoU가 약 0.667이 된다. 반면 100 × 100 픽셀 크기의 경계 상자에서는 동일한 변위(Displacement)가 약 0.961의 IoU를 생성한다. 이러한 예시는 동일한 절대 위치 추정 오차(Absolute Localization Error)가 얼마나 서로 다른 평가 결과를 발생시킬 수 있는지를 보여준다.

좌표 오차(Coordinate Error)에 대한 소형 객체 IoU의 민감도(Sensitivity)는 더욱 엄격한 위치 추정 임계값에서 특히 중요해진다. 소형 객체를 올바르게 식별한 예측 결과라도 사소한 경계 편차(Boundary Deviation)로 인해 0.75 또는 0.90의 IoU 임계값을 충족하지 못할 수 있다. 따라서 AP_S는 소형 객체를 인식하는 능력뿐만 아니라 객체의 공간적 경계(Spatial Boundary)를 충분히 높은 상대적 정밀도(Relative Precision)로 추정하는 능력도 반영한다.

합성곱 신경망(Convolutional Neural Network, CNN)은 스트라이드 합성곱(Strided Convolution)과 풀링 연산(Pooling Operation)을 통해 공간 해상도(Spatial Resolution)를 감소시키는 경우가 많다. 이러한 연산은 계산 효율성(Computational Efficiency)을 향상시키고 수용 영역(Receptive Field)을 확대하지만, 소형 객체 인식에 필요한 세밀한 정보를 제거할 수 있다. 입력 이미지에서 불과 몇 개의 픽셀을 차지하는 객체는 저해상도 특징 맵(Low-Resolution Feature Map)에서 불충분하게 표현되거나 사실상 사라질 수 있다.

특징 피라미드 네트워크(Feature Pyramid Network, FPN)는 여러 공간 해상도의 특징 맵(Feature Map)을 결합함으로써 스케일 의존적 표현 문제(Scale-Dependent Representation Challenge)를 해결한다. 고해상도 특징 맵(High-Resolution Feature Map)은 상세한 공간적 정보를 보존하는 반면, 저해상도 특징 맵은 더욱 강력한 의미론적 표현(Semantic Representation)과 광범위한 맥락 정보(Contextual Information)를 제공한다. 이러한 특징의 통합은 탐지 모델이 공간적 세부 정보와 의미론적 추상화(Semantic Abstraction)의 더욱 적절한 조합을 사용하여 서로 다른 스케일의 객체를 처리할 수 있도록 한다.

다중 스케일 특징 추출(Multi-Scale Feature Extraction)은 합성곱 기반 탐지 아키텍처(Convolutional Detection Architecture)에만 제한되지 않는다. 트랜스포머 기반 탐지기(Transformer-Based Detector)는 공간적 특징 활용(Spatial Feature Utilization)을 개선하기 위해 계층적 표현(Hierarchical Representation), 다중 스케일 어텐션 메커니즘(Multi-Scale Attention Mechanism), 변형 가능 어텐션(Deformable Attention)을 통합할 수 있다. AP_S, AP_M, AP_L을 개별적으로 평가하면 이러한 아키텍처 메커니즘이 단순히 전체 탐지 성능을 증가시키는 것이 아니라 여러 객체 스케일에서 의미 있는 개선을 생성하는지 판단할 수 있다.

입력 이미지 해상도(Input Image Resolution)는 소형 객체 탐지에 활용할 수 있는 시각적 정보의 양에 직접적인 영향을 미친다. 해상도를 높이면 세밀한 특징을 보존하고 위치 추정 정확도(Localization Accuracy)를 향상시킬 수 있지만, 계산 요구사항(Computational Requirement), 메모리 사용량(Memory Consumption), 추론 지연시간(Inference Latency)도 증가한다. 크기별 평가는 증가된 해상도가 추가적인 자원 소비(Resource Consumption)를 정당화할 만큼 충분한 탐지 성능 개선을 제공하는지 조사하기 위한 정량적 기반(Quantitative Basis)을 제공한다.

전처리(Preprocessing) 과정에서 수행되는 이미지 크기 조정(Image Resizing)은 탐지 모델에 입력되는 객체의 겉보기 크기를 크게 변화시킬 수 있다. 과도한 다운샘플링(Aggressive Downsampling)은 소형 객체를 거의 구별할 수 없는 이미지 영역으로 축소할 수 있으며, 업샘플링(Upsampling)은 원본 이미지에 존재하지 않는 정보를 완전히 복원할 수 없다. 표준화된 평가(Standardized Evaluation)를 위해서는 벤치마크 매칭 및 면적 규칙을 적용하기 전에 예측 결과를 원본 이미지 좌표계(Original Image Coordinate System)로 다시 변환해야 한다.

이미지 타일링(Image Tiling)은 고해상도 이미지(High-Resolution Imagery)에서 소형 객체 탐지를 개선하기 위한 또 다른 접근 방식이다. 전체 이미지를 낮은 해상도로 처리하는 대신, 이미지를 더욱 많은 국소적 세부 정보(Local Detail)를 유지하는 작은 영역으로 분할한다. 타일링은 소형 객체 인식을 개선할 수 있지만, 중첩 타일(Overlapping Tile), 경계 잘림(Boundary Truncation), 중복 예측(Duplicate Prediction), 계산 오버헤드(Computational Overhead), 전역적 맥락 보존(Global Context Preservation)과 관련된 추가적인 문제를 발생시킨다.

중형 객체(Medium-Sized Object)는 일반적으로 활용 가능한 공간적 세부 정보와 맥락 정보 사이에서 더욱 유리한 균형을 제공한다. 중형 객체의 시각적 특징(Visual Feature)은 매우 높은 입력 해상도를 요구하지 않으면서 여러 신경망 계층(Network Layer)에 걸쳐 충분하게 표현되는 경우가 많다. 그럼에도 불구하고 중형 객체 탐지 성능(Medium-Object Detection Performance)은 객체 외형(Object Appearance), 가려짐(Occlusion), 배경 복잡성(Background Complexity), 시점 변화(Viewpoint Variation), 학습 예제(Training Example)의 다양성에 여전히 민감하다.

대형 객체(Large Object)는 일반적으로 상당한 양의 시각적 정보를 제공하며, 이를 통해 더욱 신뢰성 있는 의미론적 인식(Semantic Recognition)과 공간적 위치 추정을 지원할 수 있다. 그러나 대형 객체 탐지(Large-Object Detection)가 본질적으로 단순한 것은 아니다. 광범위한 이미지 영역을 차지하는 객체는 부분적 가시성(Partial Visibility), 복잡한 내부 구조(Complex Internal Structure), 상당한 형태 변화(Shape Variation), 이미지 경계 잘림(Image-Boundary Truncation)을 나타낼 수 있다. 탐지 아키텍처는 객체의 전체 공간적 범위(Spatial Extent)를 포착하기 위해 충분히 광범위한 맥락적 표현(Contextual Representation)을 유지해야 한다.

수용 영역 특성(Receptive Field Characteristic)은 탐지 모델이 대형 객체를 처리하는 능력에 영향을 미친다. 맥락적 포괄 범위(Contextual Coverage)가 불충분한 특징 표현(Feature Representation)은 개별 객체 구성요소(Object Component)를 인식하면서도 전체 객체를 정확하게 식별하지 못할 수 있다. 다중 스케일 특징 융합(Multi-Scale Feature Fusion), 전역 어텐션(Global Attention), 적절한 수용 영역 확장(Receptive Field Expansion)은 대형 객체의 표현을 개선할 수 있으며, 특히 객체가 입력 이미지의 상당한 부분에 걸쳐 존재하는 경우 유용하다.

학습 데이터셋(Training Dataset) 내의 객체 크기 분포(Object-Size Distribution)는 스케일별 탐지 성능(Scale-Specific Detection Performance)에 상당한 영향을 미친다. 학습 과정에서 소형 객체가 충분히 표현되지 않으면 모델은 세밀한 시각적 패턴(Fine-Grained Visual Pattern)에 대한 불충분한 표현을 학습할 수 있다. 마찬가지로 대형 객체 또는 부분적으로 보이는 객체에 대한 제한적인 학습 경험은 위치 추정 신뢰성(Localization Reliability)을 감소시킬 수 있다. 따라서 데이터셋 분석(Dataset Analysis)은 범주 분포(Category Distribution) 및 환경 조건(Environmental Condition)과 함께 객체 크기별 출현 빈도를 조사해야 한다.

스케일 인식 데이터 증강(Scale-Aware Data Augmentation)은 모델이 더욱 광범위한 겉보기 객체 크기에 노출되도록 하여 탐지 강건성(Detection Robustness)을 향상시킬 수 있다. 무작위 크기 조정(Random Resizing), 이미지 자르기(Cropping), 다중 스케일 학습(Multi-Scale Training), 합성 이미지 증강(Composite-Image Augmentation)은 최적화 과정에서 접하게 되는 공간적 표현의 다양성을 증가시킬 수 있다. 그러나 과도한 다운스케일링(Excessive Downscaling)이나 부적절한 이미지 자르기는 필수적인 시각적 정보를 제거하거나 비현실적인 예제를 도입하거나 유효하지 않은 학습 어노테이션(Invalid Training Annotation)을 생성할 수 있다.

학습 샘플 할당(Training Sample Assignment)도 서로 다른 객체 스케일에서의 성능에 영향을 미친다. 앵커 기반 탐지기(Anchor-Based Detector)는 다양한 크기의 객체에 적합한 앵커 크기(Anchor Dimension)와 종횡비(Aspect Ratio)를 제공해야 하는 반면, 앵커 프리 탐지기(Anchor-Free Detector)는 효과적인 공간적 할당 전략(Spatial Assignment Strategy)을 요구한다. 부적절한 할당 규칙(Assignment Rule)은 소형 객체 또는 비정상적으로 큰 객체에 대해 불충분한 양성 학습 샘플(Positive Training Sample)을 생성하여 분류와 경계 상자 회귀(Bounding-Box Regression)의 품질을 감소시킬 수 있다.

후처리 메커니즘(Postprocessing Mechanism)은 추가적인 스케일 의존적 영향(Scale-Dependent Effect)을 발생시킬 수 있다. 소형 객체는 밀집된 그룹(Dense Group)으로 나타나는 경우가 많으므로, 해당 예측 결과는 비최대 억제(Non-Maximum Suppression, NMS)에 의해 제거되기 쉽다. 대형 객체는 서로 다른 가시적 구성요소(Visible Component)에 대응하는 여러 중첩 예측 결과(Overlapping Prediction)를 생성할 수 있다. 크기별 정밀도와 재현율을 평가하면 후처리가 유효한 객체 인스턴스(Object Instance)를 과도하게 억제하지 않으면서 중복 탐지를 제거하는지 판단할 수 있다.

신뢰도 점수 분포(Confidence-Score Distribution)는 객체 크기에 따라 상당히 달라질 수 있다. 소형 객체는 시각적 증거(Visual Evidence)가 제한적이기 때문에 낮은 신뢰도 점수(Confidence Score)를 받는 경우가 많으며, 대형 객체는 더욱 강한 의미론적 반응(Semantic Response)을 생성할 수 있다. 따라서 단일 신뢰도 임계값(Confidence Threshold)을 적용하면 서로 다른 공간적 스케일에서 불균등한 재현율 수준이 발생할 수 있다. 크기 인식 임계값 분석(Size-Aware Threshold Analysis)은 이러한 차이를 식별할 수 있지만, 배포 환경별 조정(Deployment-Specific Adjustment)은 독립적으로 검증되어야 한다.

전체 COCO AP가 0.52이고 AP_S가 0.24, AP_M이 0.55, AP_L이 0.71인 가상의 객체 탐지기(Hypothetical Object Detector)를 고려해 보자. 이러한 측정값은 전체 AP 점수(Aggregate AP Score)만으로는 명확하게 드러나지 않는 상당한 스케일 의존적 성능 차이(Scale-Dependent Performance Difference)를 보여준다. 상대적으로 낮은 AP_S는 소형 객체 표현(Small-Object Representation), 위치 추정 정확도 또는 신뢰도 순위 결정(Confidence Ranking)에 대한 추가적인 조사와 목표 지향적 개선(Targeted Improvement)이 필요하다는 것을 시사한다.

전체 COCO AP 점수(Overall COCO AP Score)를 AP_S, AP_M, AP_L의 산술 평균(Arithmetic Mean)으로 해석해서는 안 된다. 각각의 크기별 지표는 면적 제한(Area Restriction), 매칭 동작(Matching Behavior), 평가 제외 인스턴스(Ignored Instance), 평가 대상 범주(Eligible Category)를 포함하는 독립적인 평가 구성(Independent Evaluation Configuration)을 통해 계산된다. 전체 AP 측정값은 모든 객체 크기를 함께 평가하며, 세 가지 크기별 결과를 평균하는 것이 아니라 별도의 정밀도-재현율 관계(Precision-Recall Relationship)를 생성한다.

크기별 평가 지표를 비교할 때는 범주 구성(Category Composition)의 차이도 고려해야 한다. 소형 객체는 본질적으로 인식하기 어려운 범주에 주로 속할 수 있는 반면, 대형 객체는 시각적으로 구별하기 쉬운 범주를 나타낼 수 있다. 따라서 AP_S와 AP_L 사이의 차이가 항상 공간적 스케일에만 기인하는 것은 아니다. 범주별 평가(Per-Category Evaluation)와 크기 조건부 평가(Size-Conditioned Evaluation)는 이러한 기여 요인(Contributing Factor)을 분리하여 분석하는 데 도움이 된다.

개별 객체 크기 범위에 상대적으로 적은 수의 어노테이션된 인스턴스(Annotated Instance)가 포함되는 경우 통계적 신뢰성(Statistical Reliability)이 특히 중요하다. 소규모 평가 샘플(Small Evaluation Sample)은 개별 예측 오류에 매우 민감한 불안정한 AP 및 AR 측정값을 생성할 수 있다. 객체 수(Object Count), 범주 포괄 범위(Category Coverage), 적절한 신뢰 구간(Confidence Interval)을 함께 보고하면 관측된 차이가 의미 있는 성능 변화(Performance Change)를 나타내는지 또는 일반적인 통계적 변동(Statistical Variation)을 나타내는지 판단하는 데 도움이 된다.

산업용 비전 응용 분야(Industrial Vision Application)는 물리적 검사 요구사항(Physical Inspection Requirement)에 맞게 조정된 크기별 평가 임계값(Size-Specific Evaluation Threshold)을 요구하는 경우가 많다. 표면 결함(Surface Defect), 긁힘(Scratch), 균열(Crack), 오염(Contamination)은 운영상 중요성(Operational Significance)에도 불구하고 매우 작은 이미지 영역을 차지할 수 있다. 표준 COCO 크기 범주는 유용한 벤치마킹 규칙(Benchmarking Convention)을 제공하지만, 산업용 평가(Industrial Evaluation)에서는 픽셀, 밀리미터 또는 보정된 물리적 표면 면적(Calibrated Physical Surface Area)으로 표현되는 결함 크기(Defect Dimension)가 추가적으로 요구될 수 있다.

자율 로봇(Autonomous Robot)과 자율주행 차량(Autonomous Vehicle)은 거리와 시점에 따라 이미지 내 겉보기 크기가 지속적으로 변화하는 객체를 마주한다. 소형 객체 탐지는 원거리 장애물(Distant Obstacle)을 인식하는 데 필수적일 수 있으며, 중형 객체와 대형 객체는 접근(Approach) 및 상호작용(Interaction) 과정에서 점차 중요해진다. 따라서 크기별 지표는 탐지 거리(Detection Range), 카메라 보정(Camera Calibration), 환경 조건(Environmental Condition), 추론 지연시간(Inference Latency), 시스템 수준의 안전 요구사항(System-Level Safety Requirement)과 함께 해석되어야 한다.

신뢰성 있는 스케일별 평가(Reliable Scale-Specific Evaluation)를 위해서는 일관된 어노테이션 면적 정의(Annotation-Area Definition), 이미지 좌표계(Image Coordinate System), 매칭 규칙(Matching Rule), 탐지 수 제한(Detection Limit), 벤치마크 구현(Benchmark Implementation)이 필요하다. AP_S, AP_M, AP_L과 이에 대응하는 평균 재현율 측정값은 여러 공간적 스케일에서 객체 탐지 동작(Object Detection Behavior)에 대한 상호 보완적인 통찰을 제공한다. 이러한 지표의 체계적인 적용은 아키텍처 최적화(Architectural Optimization), 데이터셋 개선(Dataset Improvement), 해상도 선택(Resolution Selection), 컴퓨터 비전 시스템의 신뢰성 있는 배포(Dependable Deployment)를 지원한다.

## 04.06 Segmentation Metrics IoU Dice mIoU [w/Code]

![](images/image7.png){width="7.268055555555556in" height="7.268055555555556in"}

이미지 분할(Image Segmentation)은 이미지 내의 개별 픽셀에 의미론적 레이블(Semantic Label) 또는 객체 식별자(Object Identity)를 할당하는 기본적인 컴퓨터 비전 작업(Computer Vision Task)이다. 일반적으로 경계 상자(Bounding Box)를 사용하여 객체를 표현하는 객체 탐지(Object Detection)와 달리, 분할은 객체 영역(Object Region)과 경계(Boundary)에 대한 상세한 공간적 표현(Spatial Description)을 제공한다. 따라서 분할 성능을 평가하려면 픽셀 수준 분류 정확도(Pixel-Level Classification Accuracy)와 예측 영역 및 실제 정답 영역 사이의 기하학적 일치도(Geometric Agreement)를 측정하는 지표가 필요하다.

분할 평가(Segmentation Evaluation)는 의미론적 분할(Semantic Segmentation), 인스턴스 분할(Instance Segmentation), 파놉틱 분할(Panoptic Segmentation)을 포함하는 여러 관련 작업을 포괄한다. 의미론적 분할은 각 픽셀에 범주(Category)를 할당하는 반면, 인스턴스 분할은 동일한 범주에 속하는 개별 객체를 구분한다. 파놉틱 분할은 의미론적 표현과 인스턴스 수준 표현(Instance-Level Representation)을 결합한다. 교집합 대 합집합 비율(Intersection over Union, IoU), 다이스 계수(Dice Coefficient), 평균 교집합 대 합집합 비율(Mean Intersection over Union, mIoU)은 이러한 작업을 위한 기본적인 측정 기준을 제공한다.

평가 과정(Evaluation Process)은 예측 분할 마스크(Predicted Segmentation Mask)를 이에 대응하는 실제 정답 마스크(Ground-Truth Mask)와 비교하는 것으로 시작된다. 각각의 마스크는 전경 객체(Foreground Object), 배경 영역(Background Region), 의미론적 범주(Semantic Category)의 공간적 분포(Spatial Distribution)를 나타낸다. 신뢰성 있는 비교를 위해 예측 마스크와 참조 마스크(Reference Mask)는 일관된 공간적 크기(Spatial Dimension), 좌표계(Coordinate System), 범주 정의(Category Definition)를 공유해야 한다. 전처리(Preprocessing) 또는 크기 조정(Resizing) 과정에서 발생하는 정렬 불일치(Misalignment)는 인위적인 분할 오류(Segmentation Error)를 발생시킬 수 있다.

이진 분할(Binary Segmentation)은 전경 영역(Foreground Region)과 이에 대응하는 배경(Background)을 구분한다. 평가되는 각각의 픽셀은 참 양성(True Positive, TP), 거짓 양성(False Positive, FP), 거짓 음성(False Negative, FN), 참 음성(True Negative, TN)으로 분류될 수 있다. 참 양성 픽셀은 두 마스크에서 모두 전경에 속하며, 거짓 양성 픽셀은 전경으로 잘못 예측된 픽셀이고, 거짓 음성 픽셀은 누락된 전경 영역(Missed Foreground Region)을 나타낸다. 참 음성 픽셀은 배경으로 올바르게 식별된 픽셀이다.

교집합 대 합집합 비율(Intersection over Union, IoU)은 자카드 지수(Jaccard Index)라고도 하며, 예측 분할 영역과 실제 정답 분할 영역 사이의 공간적 중첩(Spatial Overlap)을 측정한다. 두 영역에 공통으로 속하는 픽셀의 수를 두 영역 중 어느 하나에 속하는 전체 픽셀의 수로 나누어 계산한다. 이러한 정규화된 측정값(Normalized Measurement)은 올바르게 분류된 배경 픽셀이 결과를 지배하지 않도록 하면서 분할 일치도(Segmentation Agreement)를 직접적으로 평가한다.

IoU의 수학적 정의(Mathematical Definition)는 IoU = \|P ∩ G\| / \|P ∪ G\|로 표현되며, 여기서 P는 예측 전경 영역(Predicted Foreground Region)을 나타내고 G는 실제 정답 전경 영역(Ground-Truth Foreground Region)을 나타낸다. 픽셀 수준 혼동 집계(Pixel-Level Confusion Count)를 사용하면 동일한 수식은 IoU = TP / (TP + FP + FN)으로 표현된다. 이 지표는 예측 관심 영역(Predicted Region of Interest)과 참조 관심 영역(Reference Region of Interest) 사이의 일치도에 초점을 맞추기 때문에 참 음성 픽셀은 계산에서 제외된다.

합집합이 비어 있지 않은 경우 IoU 값은 0부터 1까지의 범위를 가진다. 값이 1이면 예측 마스크와 실제 정답 마스크 사이의 완전한 일치(Perfect Agreement)를 나타내며, 값이 0이면 두 영역에 중첩되는 픽셀이 존재하지 않음을 나타낸다. 중간값은 부분적인 공간적 대응 관계(Partial Spatial Correspondence)를 반영한다. 두 마스크가 모두 비어 있는 경우 분모(Denominator)가 0이 되므로, 해당 사례가 집계 결과(Aggregate Result)에 어떻게 반영되는지를 결정하기 위해 명시적으로 정의된 평가 규칙(Evaluation Convention)이 필요하다.

800개의 참 양성 픽셀, 100개의 거짓 양성 픽셀, 200개의 거짓 음성 픽셀을 포함하는 이진 분할 예제(Binary Segmentation Example)를 고려해 보자. 교집합(Intersection)은 800개의 픽셀을 포함하며, 합집합(Union)은 1,100개의 픽셀을 포함한다. 계산된 IoU는 약 0.7273이다. 이러한 값은 예측 전경 영역과 실제 정답 전경 영역을 결합한 전체 영역의 약 72.73%가 두 분할 마스크에 의해 올바르게 공유되고 있음을 나타낸다.

다이스 계수(Dice Coefficient)는 쇠렌센-다이스 계수(Sørensen-Dice Coefficient) 또는 다이스 유사도 계수(Dice Similarity Coefficient)라고도 하며, 공간적 중첩을 측정하기 위해 널리 사용되는 또 다른 지표이다. 교집합 크기의 두 배를 예측 영역 크기와 실제 정답 영역 크기의 합으로 나누어 계산한다. 다이스 계수는 의료 이미지 분할(Medical Image Segmentation), 생물학적 이미지 분석(Biological Image Analysis), 산업용 결함 분할(Industrial Defect Segmentation), 상대적으로 작은 전경 영역을 포함하는 기타 응용 분야에서 특히 널리 사용된다.

다이스 계수의 수학적 정의는 Dice = 2\|P ∩ G\| / (\|P\| + \|G\|)로 표현된다. 픽셀 수준 혼동 집계를 사용하면 이러한 수식은 Dice = 2TP / (2TP + FP + FN)으로 표현된다. IoU와 마찬가지로 다이스 계수는 참 음성 픽셀을 제외하며 예측 전경 영역과 참조 전경 영역 사이의 일치도를 평가한다. 분모가 양수인 경우 다이스 계수의 값은 0부터 1까지의 범위를 가진다.

앞서 제시한 분할 예제를 사용하면 다이스 계수는 1,600을 1,900으로 나누어 계산하며, 약 0.8421의 값을 생성한다. 이러한 값은 대응하는 IoU 값인 0.7273보다 수치적으로 높지만, 두 지표는 동일한 기본 분할 결과(Underlying Segmentation Result)를 설명한다. 두 지표 사이의 수치적 차이(Numerical Difference)는 예측 분할 마스크가 실제로 개선되었기 때문이 아니라 각각의 수학적 수식(Mathematical Formulation)이 서로 다르기 때문에 발생한다.

IoU와 다이스 계수는 Dice = 2 × IoU / (1 + IoU) 및 IoU = Dice / (2 − Dice)라는 수식을 통해 수학적으로 연결된다. 동일한 비어 있지 않은 이진 분할 영역 쌍에 대해 다이스 계수는 항상 IoU보다 크거나 같은 값을 가진다. 두 지표는 0과 1에서 동일한 값을 생성하며, 단조 관계(Monotonic Relationship)를 가지므로 동일한 평가 조건에서 개별 분할 결과의 순위를 일관되게 결정한다.

다이스 계수와 F1 점수(F1-Score) 사이의 관계는 이진 분할 평가에서 특히 중요하다. 픽셀 수준 정밀도(Pixel-Level Precision)는 TP / (TP + FP)로 정의되며, 픽셀 수준 재현율(Pixel-Level Recall)은 TP / (TP + FN)으로 정의된다. 두 지표의 조화 평균(Harmonic Mean)은 수학적으로 다이스 계수와 동일하다. 따라서 다이스 계수는 전경 예측 신뢰성(Foreground Prediction Reliability)과 전경 탐지 완전성(Foreground Detection Completeness) 사이의 균형을 유지하는 공간적 중첩 측정값으로 해석할 수 있다.

IoU와 다이스 계수는 개별 마스크에 대해 밀접하게 관련되어 있지만, 집계된 값(Aggregated Value)은 일반적으로 서로 대체할 수 없다. 여러 이미지 또는 범주에 걸쳐 다이스 점수(Dice Score)의 평균을 계산한 후 그 결과를 IoU로 변환하더라도, 원래의 IoU 점수들을 평균한 값과 반드시 동일한 결과가 생성되는 것은 아니다. 이러한 차이는 두 지표 사이의 수학적 변환(Mathematical Transformation)이 비선형적(Nonlinear)이기 때문에 발생하며, 집계 절차(Aggregation Procedure)를 평가 지표 해석(Metric Interpretation)의 필수적인 요소로 만든다.

다중 클래스 의미론적 분할(Multi-Class Semantic Segmentation)은 평가되는 각각의 픽셀에 여러 의미론적 범주 중 하나를 할당함으로써 이진 분할을 확장한다. 각각의 범주를 전경으로 처리하고 나머지 모든 유효 범주를 배경으로 처리하여 범주별 성능을 독립적으로 측정할 수 있다. 이러한 일대다 방식(One-versus-Rest Formulation)은 분할 혼동 행렬(Segmentation Confusion Matrix)로부터 범주별 참 양성, 거짓 양성, 거짓 음성의 수를 계산할 수 있도록 한다.

분할 혼동 행렬(Segmentation Confusion Matrix)은 평가 데이터셋(Evaluation Dataset) 전체에서 예측 픽셀 범주와 실제 정답 픽셀 범주 사이의 관계를 요약한다. 행(Row)이 실제 정답 범주를 나타내고 열(Column)이 예측 범주를 나타내는 경우, 대각선 요소(Diagonal Element)는 올바르게 분류된 픽셀을 나타낸다. 비대각선 요소(Off-Diagonal Element)는 범주 혼동(Category Confusion)을 나타낸다. 이러한 행렬은 클래스별 IoU, 다이스 계수, 픽셀 정확도(Pixel Accuracy), 기타 분할 평가 지표를 계산하기 위한 효율적인 계산 기반(Computational Foundation)을 제공한다.

평균 교집합 대 합집합 비율(Mean Intersection over Union, mIoU)은 다중 클래스 의미론적 분할에서 가장 널리 채택되는 평가 지표 중 하나이다. 평가 대상 의미론적 범주에 걸쳐 IoU 값의 산술 평균(Arithmetic Mean)을 계산한다. 전체 픽셀 정확도(Overall Pixel Accuracy)와 달리 mIoU는 평가되는 개별 범주에 동일한 중요도를 부여함으로써 많은 수의 픽셀을 포함하는 범주가 최종 분할 성능 점수(Segmentation Performance Score)를 자동으로 지배하는 것을 방지한다.

mIoU의 수학적 정의는 mIoU = (1/C) × Σ IoU_c로 표현되며, 여기서 C는 평가 대상 의미론적 범주의 수를 나타내고 IoU_c는 범주 c의 교집합 대 합집합 비율을 나타낸다. 각각의 범주별 IoU(Category-Specific IoU)는 이에 대응하는 참 양성, 거짓 양성, 거짓 음성 픽셀 수를 사용하여 계산한다. 계산된 평균값은 여러 의미론적 범주에 걸친 분할 성능에 대한 표준화된 종합 측정값(Standardized Summary)을 제공한다.

0.90, 0.75, 0.60, 0.35의 IoU 값을 가진 네 개의 범주에서 평가되는 의미론적 분할 모델(Semantic Segmentation Model)을 고려해 보자. 이러한 값의 산술 평균을 계산하면 mIoU는 0.65가 된다. 전체 점수(Aggregate Score)는 중간 수준의 분할 성능을 나타내지만, 범주별 결과(Category-Specific Result)는 상당한 성능 편차(Performance Variation)를 보여준다. 이러한 차이는 전체 mIoU 값과 함께 개별 범주 측정값(Individual Category Measurement)이 여전히 중요한 이유를 보여준다.

평균 다이스(Mean Dice, mDice)는 다이스 계수에 유사한 범주 수준 평균화 절차(Category-Level Averaging Procedure)를 적용한다. 각각의 평가 대상 범주에 대해 독립적으로 다이스 점수를 계산하고, 이러한 점수들을 평균하여 전체 분할 성능을 종합적으로 나타낸다. mDice와 mIoU는 밀접하게 관련된 기하학적 특성(Geometric Property)을 평가하지만, 다이스 계수와 IoU가 서로 다른 정규화 수식(Normalization Formulation)과 비선형 변환(Nonlinear Transformation)을 사용하기 때문에 수치적 값은 서로 다르다.

픽셀 정확도(Pixel Accuracy)는 예측 범주가 실제 정답 범주와 일치하는 평가 대상 픽셀의 비율을 측정한다. 계산하기는 간단하지만 분할 데이터셋(Segmentation Dataset)에 상당한 클래스 불균형(Class Imbalance)이 존재하는 경우 이러한 지표는 오해를 유발할 수 있다. 예를 들어, 배경 픽셀이 이미지의 95%를 차지하는 경우 모든 픽셀을 배경으로 예측하면 전경 영역을 전혀 식별하지 못하더라도 95%의 픽셀 정확도를 달성하게 된다.

빈도 가중 교집합 대 합집합 비율(Frequency-Weighted Intersection over Union, FWIoU)은 평가된 실제 정답 픽셀 중 각 범주가 차지하는 빈도에 따라 범주별 IoU에 가중치를 부여하는 대안적인 집계 방법(Alternative Aggregation Method)을 제공한다. 이러한 접근 방식은 전체 픽셀 분포(Overall Pixel Distribution)에 대한 상대적인 분할 성능을 반영한다. 그러나 자주 나타나는 범주가 더 큰 영향력을 가지므로 운영상 또는 임상적으로 중요할 수 있는 희소 범주(Rare Category)의 낮은 성능을 감출 가능성이 있다.

분할 지표를 해석할 때 매크로 평균(Macro Averaging)과 마이크로 평균(Micro Averaging) 사이의 구분은 필수적이다. 매크로 평균은 범주별 측정값을 계산한 후 산술 평균을 구한다. 마이크로 평균은 지표를 계산하기 전에 관련 픽셀 수준 혼동 집계를 통합한다. 이러한 절차는 분할 성능의 서로 다른 측면을 강조하며, 범주 빈도(Category Frequency)와 영역 크기(Region Size)가 심하게 불균형한 경우 상당히 다른 결과를 생성할 수 있다.

분할 지표는 개별 이미지(Individual Image), 객체 인스턴스(Object Instance), 전체 데이터셋(Complete Dataset)을 포함하는 서로 다른 집계 수준(Aggregation Level)에서도 통합될 수 있다. 데이터셋 수준 클래스 IoU(Dataset-Level Class IoU)는 일반적으로 범주별 점수를 계산하기 전에 모든 평가 이미지의 혼동 집계를 누적하여 계산한다. 반면 이미지 수준 평균화(Image-Level Averaging)는 각각의 평가 대상 이미지에 동일한 영향력을 부여한다. 의미 있고 재현 가능한 비교(Reproducible Comparison)를 보장하기 위해 선택된 집계 절차를 명시적으로 문서화해야 한다.

비어 있는 분할 마스크(Empty Segmentation Mask)는 중요한 평가상 고려사항(Evaluation Consideration)을 발생시킨다. 예측 결과와 실제 정답 모두 전경 픽셀을 포함하지 않는 경우 IoU와 다이스 계수는 수학적으로 정의되지 않는다. 일부 평가 프로토콜(Evaluation Protocol)은 이러한 경우에 완전한 일치 값을 할당하는 반면, 다른 프로토콜은 평균 계산에서 해당 사례를 제외한다. 하나의 마스크만 비어 있는 경우 중첩 점수(Overlap Score)는 0이 된다. 이러한 규칙은 전경이 없는 이미지(Foreground-Free Image)를 다수 포함하는 데이터셋의 결과에 상당한 영향을 미칠 수 있다.

평가 제외 픽셀(Ignored Pixel)과 무효 레이블(Void Label)도 분할 평가 과정에서 일관되게 처리되어야 한다. 특정 데이터셋은 모호한 영역(Ambiguous Region), 레이블이 지정되지 않은 객체(Unlabeled Object), 불확실한 경계(Uncertain Boundary)를 지표 계산에서 제외하도록 지정한다. 벤치마크가 이러한 영역의 제외를 규정하는 경우 해당 영역 내의 예측 결과는 일반적인 혼동 집계에 기여해서는 안 된다. 평가 제외 픽셀을 잘못 처리하면 범주별 측정값이 왜곡되고 서로 다른 구현 사이의 비교 신뢰성이 저하될 수 있다.

예측 마스크가 원본 입력 이미지보다 낮은 해상도에서 생성될 수 있기 때문에 공간 해상도(Spatial Resolution)는 분할 평가에 영향을 미친다. 중첩 지표를 계산하기 전에 적절한 크기 조정 절차(Resizing Procedure)를 사용하여 예측 결과를 참조 마스크와 정렬해야 한다. 연속 확률 맵(Continuous Probability Map)은 범주 할당(Category Assignment) 이전에 보간(Interpolation)할 수 있는 반면, 이산 범주 마스크(Discrete Category Mask)는 유효하지 않은 중간 클래스 레이블(Intermediate Class Label)의 생성을 방지하기 위해 일반적으로 최근접 이웃 보간(Nearest-Neighbor Interpolation)을 사용해야 한다.

전경 영역이 작거나 기하학적으로 좁은 경우 분할 성능은 객체 경계(Object Boundary)에 특히 민감하다. 사소한 경계 변위(Boundary Displacement)도 얇은 구조(Thin Structure), 소형 결함(Small Defect), 길쭉한 객체(Elongated Object)에 속하는 상당한 비율의 픽셀에 영향을 미칠 수 있다. 반대로 유사한 경계 오류가 대형 영역의 IoU 또는 다이스 점수에는 상대적으로 작은 영향을 미칠 수 있다. 이러한 스케일 의존적 동작(Scale-Dependent Behavior)은 평가 지표를 해석하는 과정에서 고려되어야 한다.

중첩 기반 지표(Overlap-Based Metric)는 분할 오류의 서로 다른 공간적 분포(Spatial Distribution)를 명시적으로 구분하지 않는다. 두 예측 마스크는 경계 품질(Boundary Quality), 분리된 영역(Disconnected Region), 구조적 왜곡(Structural Distortion)에서 상당한 차이를 나타내더라도 동일한 IoU 또는 다이스 값을 달성할 수 있다. 따라서 높은 중첩 점수가 반드시 정확한 윤곽선(Accurate Contour), 객체 위상 구조(Object Topology)의 보존 또는 기하학적으로 중요한 구조(Geometrically Significant Structure)의 신뢰성 있는 표현을 보장하는 것은 아니다.

경계별 평가 지표(Boundary-Specific Metric)는 정밀한 윤곽선 추정(Precise Contour Estimation)이 중요한 경우 상호 보완적인 측정값을 제공한다. 경계 교집합 대 합집합 비율(Boundary IoU)은 분할 경계를 둘러싸는 영역 내의 중첩을 평가하는 반면, 경계 F 점수(Boundary F-Score)는 지정된 허용 오차(Specified Tolerance) 내에서 예측 윤곽선과 참조 윤곽선 사이의 일치도를 측정한다. 하우스도르프 거리(Hausdorff Distance)와 평균 표면 거리(Average Surface Distance)와 같은 거리 기반 측정값(Distance-Based Measurement)은 기존 영역 중첩 지표가 충분히 표현하지 못할 수 있는 공간적 불일치(Spatial Discrepancy)를 추가적으로 설명한다.

IoU와 다이스 계수는 분할 모델 학습(Segmentation Model Training)을 위한 미분 가능한 손실 함수(Differentiable Loss Function)로도 자주 변형되어 사용된다. 소프트 IoU 손실(Soft IoU Loss)과 소프트 다이스 손실(Soft Dice Loss)은 이산적인 이진 마스크 값을 연속적인 예측 확률(Continuous Predicted Probability)로 대체하여 기울기 기반 최적화(Gradient-Based Optimization)를 가능하게 한다. 이러한 수식은 예측 확률 분포(Predicted Probability Distribution)와 실제 정답 마스크 사이의 일치도를 향상시키도록 유도한다. 그러나 소프트 학습 손실(Soft Training Loss)은 범주 할당 이후 계산되는 하드 마스크 평가 지표(Hard-Mask Evaluation Metric)와 구분되어야 한다.

다이스 손실(Dice Loss)은 일반적으로 L_Dice = 1 − Dice로 표현되며, IoU 손실(IoU Loss)은 L_IoU = 1 − IoU로 표현된다. 실제 미분 가능한 구현(Differentiable Implementation)은 0으로 나누는 연산(Division by Zero)을 방지하고 수치적 안정성(Numerical Stability)을 향상시키기 위해 평활화 상수(Smoothing Constant)를 포함할 수 있다. 이러한 상수의 적용 위치와 크기는 최적화 동작(Optimization Behavior)에 영향을 미칠 수 있으며, 특히 개별 학습 샘플(Training Sample)에서 전경 영역이 매우 작거나 완전히 존재하지 않는 경우 중요하다.

중첩 기반 손실(Overlap-Based Loss)과 픽셀 수준 분류 손실(Pixel-Level Classification Loss)을 결합하는 것은 분할 모델 개발(Segmentation Model Development)에서 일반적인 전략이다. 교차 엔트로피 손실(Cross-Entropy Loss)은 개별 픽셀에서 정확한 범주 확률(Category Probability)을 생성하도록 유도하는 반면, 다이스 손실 또는 IoU 손실은 영역 수준 일치도(Region-Level Agreement)를 강조한다. 이러한 결합은 상호 보완적인 최적화 요구사항(Optimization Requirement)을 해결할 수 있지만, 그 효과는 클래스 분포(Class Distribution), 모델 아키텍처(Model Architecture), 손실 가중치(Loss Weighting), 대상 분할 작업(Target Segmentation Task)의 특성에 따라 달라진다.

산업용 비전 응용 분야(Industrial Vision Application)는 표면 결함(Surface Defect), 균열(Crack), 오염(Contamination), 제조 불규칙성(Manufacturing Irregularity)에 대한 정확한 분할을 요구하는 경우가 많다. IoU와 다이스 계수는 예측 결함 영역(Predicted Defect Region)의 일치도에 대한 유용한 측정값을 제공하며, 범주별 지표는 특정 결함 유형(Defect Type)과 관련된 취약점을 식별한다. 그럼에도 불구하고 실제 운영 평가(Operational Evaluation)는 결함 탐지 완전성(Defect Detection Completeness), 물리적 크기(Physical Dimension), 경계 정확도(Boundary Accuracy), 중요 결함의 미탐지 빈도(Frequency of Missed Critical Defects)에 대한 추가적인 측정을 요구할 수 있다.

자율 로봇공학(Autonomous Robotics)과 내비게이션 시스템(Navigation System)은 주행 가능 표면(Traversable Surface), 장애물(Obstacle), 구조적 요소(Structural Element), 환경적 경계(Environmental Boundary)를 식별하기 위해 의미론적 분할을 사용한다. 안전에 중요한 영역(Safety-Critical Region)에서 분할 오류가 발생하는 경우 높은 mIoU가 반드시 신뢰성 있는 내비게이션(Reliable Navigation)을 보장하는 것은 아니다. 따라서 평가는 범주별 성능(Category-Specific Performance), 공간적 오류 분포(Spatial Error Distribution), 시간적 일관성(Temporal Consistency), 환경적 강건성(Environmental Robustness), 추론 지연시간(Inference Latency), 시스템 수준에서 분할 실패가 초래하는 결과를 고려해야 한다.

신뢰성 있는 분할 벤치마킹(Reliable Segmentation Benchmarking)은 궁극적으로 일관된 마스크 표현(Mask Representation), 범주 정의(Category Definition), 공간적 정렬(Spatial Alignment), 혼동 집계 계산(Confusion-Count Calculation), 집계 규칙(Aggregation Convention)을 요구한다. IoU는 영역 중첩(Region Overlap)에 대한 정규화된 측정값을 제공하고, 다이스 계수는 공유된 전경 영역의 일치도(Shared Foreground Agreement)를 강조하며, mIoU는 범주 수준 분할 성능(Category-Level Segmentation Performance)을 종합적으로 나타낸다. 이러한 지표의 상호 보완적인 적용은 체계적인 오류 분석(Systematic Error Analysis), 재현 가능한 모델 비교(Reproducible Model Comparison), 효과적인 학습 최적화(Training Optimization), 신뢰성 있는 컴퓨터 비전 배포(Dependable Computer Vision Deployment)를 지원한다.

## 04.07 Instance and Panoptic Segmentation Metrics [w/Code]

![](images/image8.png){width="7.268055555555556in" height="7.268055555555556in"}

인스턴스 분할(Instance Segmentation)과 파놉틱 분할(Panoptic Segmentation)은 이미지 내 개별 객체의 식별 정보(Object Identity)와 공간적 관계(Spatial Relationship)에 대한 정보를 통합함으로써 기존의 의미론적 분할(Semantic Segmentation)을 확장한다. 이러한 작업을 평가하려면 의미론적 분류(Semantic Classification)와 인스턴스 수준의 공간적 정확도(Instance-Level Spatial Accuracy)를 모두 고려하는 지표가 필요하다. 단순한 픽셀 수준 평가(Pixel-Level Evaluation)와 달리 이러한 지표는 개별 객체가 올바르게 인식되고 분리되며 표현되는지를 판단해야 한다.

인스턴스 분할(Instance Segmentation)은 탐지된 각각의 객체에 의미론적 범주(Semantic Category)와 개별 분할 마스크(Individual Segmentation Mask)를 할당한다. 동일한 범주에 속하는 여러 객체는 공간적 영역이 중첩되거나 서로 가까이 위치하더라도 별도의 인스턴스(Instance)로 표현되어야 한다. 따라서 평가는 객체 인식(Object Recognition), 인스턴스 분리(Instance Separation), 마스크 정확도(Mask Accuracy), 신뢰도 순위 결정(Confidence Ranking), 평가 데이터셋(Evaluation Dataset) 전체에서의 객체 탐지 완전성(Object Detection Completeness)을 고려한다.

파놉틱 분할(Panoptic Segmentation)은 의미론적 분할과 인스턴스 분할을 결합하여 전체 이미지에 대한 통합 표현(Unified Representation)을 제공한다. 평가되는 모든 픽셀에는 의미론적 범주가 할당되며, 개수를 셀 수 있는 객체에는 추가적으로 개별 인스턴스 식별자(Instance Identifier)가 부여된다. 이러한 종합적인 표현(Comprehensive Representation)은 일관된 수학적 프레임워크(Mathematical Framework) 내에서 개별 객체 마스크와 연속적인 환경 영역(Continuous Environmental Region)의 품질을 모두 측정하는 평가 지표를 요구한다.

파놉틱 분할의 기본적인 구분은 개별 객체 범주(Thing Category)와 비정형 영역 범주(Stuff Category) 사이에 존재한다. 개별 객체 범주는 사람, 차량, 동물, 산업용 구성요소와 같이 개수를 셀 수 있는 객체(Countable Object)를 나타낸다. 비정형 영역 범주는 도로, 벽, 식생, 하늘과 같은 비정형 영역(Amorphous Region)을 나타낸다. 개별 객체 범주와 달리 비정형 영역 범주는 자연스럽게 개수를 셀 수 있는 객체로 분리되지 않기 때문에 일반적으로 개별 인스턴스 식별자를 요구하지 않는다.

마스크 교집합 대 합집합 비율(Mask Intersection over Union, Mask IoU)은 인스턴스 분할 평가를 위한 기하학적 기반(Geometric Foundation)을 제공한다. 예측 인스턴스 마스크(Predicted Instance Mask)와 이에 대응하는 실제 정답 마스크(Ground-Truth Mask)의 교집합을 합집합으로 나누어 측정한다. 경계 상자 교집합 대 합집합 비율(Bounding-Box IoU)과 달리 마스크 IoU는 객체가 실제로 차지하는 공간적 영역을 평가하므로 불규칙한 형태(Irregular Shape), 세밀한 윤곽선(Detailed Contour), 내부 분할 오류(Internal Segmentation Error)에 민감하다.

마스크 IoU의 수학적 정의(Mathematical Definition)는 IoU_mask = \|P ∩ G\| / \|P ∪ G\|로 표현되며, 여기서 P는 예측 인스턴스 마스크를 나타내고 G는 실제 정답 인스턴스 마스크(Ground-Truth Instance Mask)를 나타낸다. 예측 결과의 분할이 객체 경계(Object Boundary)를 부정확하게 표현하는 경우 높은 경계 상자 IoU를 달성하면서도 상대적으로 낮은 마스크 IoU를 생성할 수 있다. 이러한 구분은 정밀한 기하학적 정보(Precise Geometric Information)를 요구하는 응용 분야에서 특히 중요하다.

마스크 평균 정밀도(Mask Average Precision, AP_mask)는 인스턴스 분할을 위한 주요 평가 지표(Primary Evaluation Metric)이다. 계산 과정은 객체 탐지 평균 정밀도(Object Detection Average Precision)와 유사한 원리를 따르지만, 공간적 매칭(Spatial Matching)은 경계 상자가 아닌 분할 마스크를 사용하여 수행된다. 예측 결과는 신뢰도 점수(Confidence Score)에 따라 순위가 결정되고, 평가 대상 실제 정답 인스턴스와 매칭되며, 보간된 정밀도-재현율 관계(Interpolated Precision-Recall Relationship)를 통해 평가된다.

인스턴스 매칭(Instance Matching)은 일반적으로 예측 마스크가 올바른 의미론적 범주에 속하고 지정된 마스크 IoU 임계값(Mask IoU Threshold)을 충족할 것을 요구한다. 일반적인 매칭 조건에서 각각의 평가 대상 실제 정답 인스턴스는 최대 하나의 예측 결과에 할당될 수 있다. 이미 매칭된 인스턴스에 대응하는 추가적인 예측 결과는 일반적으로 거짓 양성(False Positive, FP)으로 분류되며, 매칭되지 않은 평가 대상 실제 정답 인스턴스는 거짓 음성(False Negative, FN)에 기여한다.

COCO 인스턴스 분할 벤치마크(COCO Instance Segmentation Benchmark)는 0.50부터 0.95까지 0.05 간격으로 설정된 10개의 IoU 임계값에서 마스크 평균 정밀도를 평가한다. 보간된 정밀도(Interpolated Precision)는 101개의 재현율 수준(Recall Level)에서 계산되며, 평가 대상 범주와 위치 추정 임계값(Localization Threshold)에 걸쳐 집계된다. 이러한 절차는 성공적인 인스턴스 인식(Instance Recognition)과 점차 엄격해지는 분할 마스크 정확도(Segmentation Mask Accuracy) 요구사항을 모두 평가한다.

COCO는 각각 0.50과 0.75의 마스크 IoU 임계값에서 평균 정밀도를 나타내는 마스크 AP50(Mask AP50)과 마스크 AP75(Mask AP75)도 보고한다. 이러한 측정값 사이에 상당한 차이가 존재하는 경우, 모델이 개별 객체를 성공적으로 식별하지만 정밀한 분할 마스크(Precise Segmentation Mask)를 생성하는 데 어려움을 겪고 있음을 나타낼 수 있다. 두 지표를 함께 조사하면 인스턴스 인식 능력(Instance Recognition Capability)과 기하학적 분할 품질(Geometric Segmentation Quality)에 대한 유용한 정보를 얻을 수 있다.

AP_S, AP_M, AP_L을 포함하는 크기별 마스크 평균 정밀도(Size-Specific Mask Average Precision)는 소형 객체(Small Object), 중형 객체(Medium Object), 대형 객체(Large Object)에 대한 분할 성능을 평가한다. 이러한 측정값은 제한적인 공간 해상도(Spatial Resolution), 부정확한 경계(Inaccurate Boundary), 부분적 가시성(Partial Visibility), 불충분한 특징 표현(Insufficient Feature Representation)과 관련된 스케일 의존적 취약점(Scale-Dependent Weakness)을 드러낸다. 소형 인스턴스 분할(Small-Instance Segmentation)은 사소한 픽셀 수준 오류도 마스크 IoU를 상당히 감소시킬 수 있기 때문에 특히 어렵다.

인스턴스 분할을 위한 평균 재현율(Average Recall, AR)은 지정된 마스크 IoU 임계값과 탐지 수 제한(Detection Limit)에 걸쳐 성공적으로 검출된 평가 대상 실제 정답 인스턴스의 비율을 측정함으로써 마스크 평균 정밀도를 보완한다. 마스크 AP와 평균 재현율을 비교하면 불완전한 인스턴스 발견(Incomplete Instance Discovery)을 신뢰성이 낮은 예측(Unreliable Prediction), 중복 탐지(Duplicate Detection), 부정확한 분할 마스크, 비효율적인 신뢰도 순위 결정(Ineffective Confidence Ranking)과 구분하는 데 도움이 된다.

인스턴스 분할 평가는 병합 오류(Merging Error)와 분리 오류(Splitting Error)를 구분해야 한다. 병합 오류는 여러 실제 정답 객체가 하나의 예측 마스크로 잘못 표현될 때 발생한다. 분리 오류는 하나의 실제 정답 객체가 여러 예측 마스크로 표현될 때 발생한다. 두 오류 모두 결합된 전경 픽셀(Foreground Pixel)이 참조 의미론적 분할(Reference Semantic Segmentation)과 매우 유사하더라도 인스턴스 수준의 이해(Instance-Level Understanding)를 저해한다.

mIoU와 다이스 계수(Dice Coefficient)와 같은 기존의 의미론적 분할 지표(Conventional Semantic Segmentation Metric)는 인스턴스 분리 오류(Instance Separation Error)를 충분히 설명하지 못할 수 있다. 예를 들어, 동일한 범주에 속하는 두 개의 인접한 객체가 하나의 예측 영역으로 병합되더라도 매우 높은 픽셀 수준 의미론적 일치도(Pixel-Level Semantic Agreement)를 유지할 수 있다. 인스턴스 분할 지표는 예측 객체 식별 정보와 실제 정답 객체 식별 정보 사이의 대응 관계(Correspondence)를 명시적으로 평가함으로써 이러한 한계를 해결한다.

파놉틱 품질(Panoptic Quality, PQ)은 파놉틱 분할을 위해 개발된 핵심 평가 지표이다. 의미론적 인식(Semantic Recognition), 인스턴스 식별(Instance Identification), 공간적 분할 정확도(Spatial Segmentation Accuracy)를 하나의 통합 측정값(Unified Measurement)으로 결합한다. 신뢰도 순위 기반 평균 정밀도(Confidence-Ranked Average Precision)와 달리 PQ는 평가되는 각각의 픽셀이 하나의 예측 세그먼트(Predicted Segment)에 속하는 완성된 파놉틱 분할 표현(Panoptic Segmentation Representation)을 평가한다.

파놉틱 매칭(Panoptic Matching)은 동일한 의미론적 범주에 속하는 예측 세그먼트와 실제 정답 세그먼트(Ground-Truth Segment) 사이에서 수행된다. 마스크 IoU가 0.50을 엄격하게 초과하는 경우 해당 쌍은 매칭된 것으로 간주된다. 각각의 파놉틱 표현 내에서 세그먼트가 서로 중첩되지 않기 때문에 이러한 임계값은 유효한 매칭 쌍(Matching Pair)의 유일성(Uniqueness)을 보장한다. 계산된 매칭 결과는 파놉틱 품질 계산에 사용되는 참 양성 세그먼트(True-Positive Segment)를 확립한다.

파놉틱 품질의 수학적 정의는 PQ = Σ IoU(p,g) / (\|TP\| + 0.5\|FP\| + 0.5\|FN\|)로 표현되며, 여기서 합산은 매칭된 모든 예측 세그먼트와 실제 정답 세그먼트 쌍을 포함한다. TP는 매칭된 세그먼트(Matched Segment)를 나타내고, FP는 매칭되지 않은 평가 대상 예측 결과(Unmatched Evaluated Prediction)를 나타내며, FN은 매칭되지 않은 평가 대상 실제 정답 세그먼트를 나타낸다. 분모(Denominator)는 불필요한 예측 결과(Unnecessary Prediction)와 누락된 세그먼트(Missed Segment) 모두에 페널티(Penalty)를 부여한다.

파놉틱 품질(Panoptic Quality)은 분할 품질(Segmentation Quality, SQ)과 인식 품질(Recognition Quality, RQ)이라는 두 가지 상호 보완적인 구성요소(Complementary Component)로 분해될 수 있다. 이러한 분해(Decomposition)는 PQ = SQ × RQ로 표현된다. 분할 품질은 성공적으로 매칭된 세그먼트의 기하학적 정확도(Geometric Accuracy)를 측정하는 반면, 인식 품질은 올바른 세그먼트를 식별하는 효과성(Effectiveness)을 측정한다. 이러한 구성요소는 함께 파놉틱 분할 성능에 대한 더욱 해석 가능한 표현(Interpretable Representation)을 제공한다.

분할 품질(Segmentation Quality, SQ)은 성공적으로 매칭된 세그먼트 쌍에 대한 IoU 값의 산술 평균(Arithmetic Mean)으로 계산된다. 수학적 표현(Mathematical Expression)은 SQ = Σ IoU(p,g) / \|TP\|이다. 높은 SQ 값은 매칭된 예측 세그먼트가 이에 대응하는 실제 정답 영역과 높은 수준으로 일치한다는 것을 나타낸다. 그러나 SQ만으로는 매칭되지 않은 예측 결과(Unmatched Prediction) 또는 누락된 실제 정답 세그먼트를 고려하지 않는다.

인식 품질(Recognition Quality, RQ)은 세그먼트 인식(Segment Recognition)과 매칭의 효과성을 측정한다. 수학적 정의는 RQ = \|TP\| / (\|TP\| + 0.5\|FP\| + 0.5\|FN\|)이다. 이러한 수식은 세그먼트 수준 정밀도(Segment-Level Precision)와 재현율(Recall)로부터 계산되는 F1 점수(F1-Score)와 동일하다. SQ와 달리 RQ는 매칭된 마스크의 정밀한 기하학적 일치도(Geometric Agreement)보다 성공적인 세그먼트 식별(Successful Segment Identification)을 강조한다.

8개의 매칭된 세그먼트, 2개의 매칭되지 않은 예측 세그먼트, 2개의 매칭되지 않은 실제 정답 세그먼트를 포함하는 가상의 파놉틱 분할 결과(Hypothetical Panoptic Segmentation Result)를 고려해 보자. 매칭된 세그먼트에 대한 IoU 값의 합이 6.4인 경우 분할 품질(SQ)은 0.80이고 인식 품질(RQ)은 0.80이다. 계산된 파놉틱 품질(PQ)은 0.64이며, 이는 인식 오류(Recognition Error)와 분할 부정확성(Segmentation Inaccuracy)이 전체 성능에 어떻게 복합적으로 영향을 미치는지를 보여준다.

파놉틱 품질은 일반적으로 범주 수준 평균화(Category-Level Averaging)를 수행하기 전에 각각의 평가 대상 의미론적 범주에 대해 독립적으로 계산된다. 이러한 집계 전략(Aggregation Strategy)은 광범위한 이미지 영역을 차지하는 범주가 최종 평가 점수(Final Evaluation Score)를 자동으로 지배하는 것을 방지한다. 관련 평가 대상 세그먼트가 존재하지 않는 범주는 벤치마크 프로토콜(Benchmark Protocol)에 따라 적절하게 처리되어야 하며, 이를 통해 정의되지 않은 값(Undefined Value)이 집계 측정값(Aggregate Measurement)을 왜곡하지 않도록 한다.

파놉틱 분할 벤치마크는 일반적으로 개별 객체 범주와 비정형 영역 범주에 대한 별도의 측정값을 보고하며, 각각 PQ_Th와 PQ_St로 표시한다. 전자는 개수를 셀 수 있는 객체 인스턴스(Countable Object Instance)를 평가하는 반면, 후자는 연속적인 의미론적 영역(Continuous Semantic Region)을 평가한다. 이러한 측정값을 비교하면 모델이 개별 객체 인식과 환경 영역 분할(Environmental Region Segmentation) 중 어느 영역에서 더욱 효과적으로 동작하는지 확인할 수 있으며, 더욱 목표 지향적인 아키텍처 개선(Targeted Architectural Improvement)을 지원한다.

파놉틱 분할의 비중첩 특성(Nonoverlapping Property)은 예측 마스크가 서로 중첩될 수 있는 기존의 인스턴스 분할과 구별된다. 파놉틱 예측 파이프라인(Panoptic Prediction Pipeline)은 최종 출력(Final Output)을 생성하기 전에 서로 경쟁하는 인스턴스 마스크와 의미론적 영역 사이의 충돌(Conflict)을 해결해야 한다. 부적절한 충돌 해결(Conflict Resolution)은 유효한 객체를 제거하거나 파편화된 영역(Fragmented Region)을 생성하거나 픽셀을 부적절한 범주에 할당하여 전체 파놉틱 품질을 감소시킬 수 있다.

무효 영역(Void Region), 군집 어노테이션(Crowd Annotation), 평가 제외 세그먼트(Ignored Segment)는 파놉틱 평가 과정에서 추가적인 고려사항을 발생시킨다. 공식 벤치마크 구현(Official Benchmark Implementation)은 세그먼트 중첩(Segment Overlap)을 계산하고 매칭되지 않은 예측 결과에 페널티를 부여할 것인지 판단할 때 특정 규칙을 적용한다. 이러한 규칙은 모호하거나 평가에서 제외된 영역이 일반적인 분할 오류(Segmentation Error)로 잘못 처리되는 것을 방지하며, 사용자 정의 평가 절차(Custom Evaluation Procedure)를 구현할 때 반드시 유지되어야 한다.

마스크 평균 정밀도(Mask Average Precision)와 파놉틱 품질(Panoptic Quality)은 분할 성능의 서로 다른 특성을 강조한다. 마스크 AP는 여러 위치 추정 임계값에 걸쳐 신뢰도 순위가 지정된 인스턴스 예측 결과(Confidence-Ranked Instance Prediction)를 평가하는 반면, PQ는 고정된 매칭 임계값(Fixed Matching Threshold)을 사용하여 최종적으로 완성된 분할 표현을 평가한다. 따라서 높은 마스크 AP 점수가 반드시 높은 PQ를 의미하는 것은 아니며, 특히 의미론적 영역 예측(Semantic Region Prediction) 또는 인스턴스 마스크 충돌 해결(Instance-Mask Conflict Resolution)의 신뢰성이 낮은 경우 이러한 차이가 두드러진다.

산업용 검사 시스템(Industrial Inspection System)과 자율 로봇(Autonomous Robot)은 실제 운영 요구사항(Operational Requirement)과 함께 인스턴스 분할 및 파놉틱 분할을 평가함으로써 이점을 얻을 수 있다. 인스턴스 수준 지표(Instance-Level Metric)는 개별 구성요소 식별(Individual Component Identification), 결함 분리(Defect Separation), 객체 조작(Object Manipulation)을 지원하는 반면, 파놉틱 지표(Panoptic Metric)는 더욱 광범위한 환경 이해(Environmental Understanding)를 설명한다. 신뢰성 있는 배포(Reliable Deployment)를 위해서는 중요 범주 재현율(Critical-Category Recall), 경계 정확도(Boundary Accuracy), 시간적 일관성(Temporal Consistency), 추론 지연시간(Inference Latency), 분할 실패가 초래하는 결과를 추가적으로 평가해야 한다.

효과적인 분할 벤치마킹(Effective Segmentation Benchmarking)은 일관된 범주 정의(Category Definition), 인스턴스 식별자(Instance Identifier), 마스크 표현(Mask Representation), 매칭 규칙(Matching Rule), 집계 절차(Aggregation Procedure)를 요구한다. 마스크 AP와 평균 재현율은 인스턴스 인식 및 공간적 정확도를 설명하는 반면, PQ, SQ, RQ는 통합 장면 분할(Unified Scene Segmentation)에 대한 상호 보완적인 측정값을 제공한다. 이러한 지표의 체계적인 적용은 재현 가능한 모델 비교(Reproducible Model Comparison), 상세한 오류 분석(Detailed Error Analysis), 컴퓨터 비전 시스템(Computer Vision System)의 목표 지향적인 개선(Targeted Improvement)을 가능하게 한다.

## 04.08 Tracking Metrics MOTA IDF1 HOTA [w/Code]

![](images/image9.png){width="7.268055555555556in" height="7.268055555555556in"}

객체 추적(Object Tracking)은 연속적인 비디오 프레임(Video Frame)에 걸쳐 일관된 객체 식별 정보(Object Identity)를 유지함으로써 기존의 객체 탐지(Object Detection)를 확장한다. 객체 탐지가 이미지 내에서 개별 객체가 올바르게 인식되고 위치가 추정되는지를 평가하는 반면, 객체 추적은 관측값 사이의 시간적 연관(Temporal Association)을 추가적으로 요구한다. 따라서 추적 평가는 탐지 정확도(Detection Accuracy), 위치 추정 품질(Localization Quality), 식별 일관성(Identity Consistency), 시간에 따른 객체 궤적(Object Trajectory)의 연속성을 측정해야 한다.

다중 객체 추적(Multiple Object Tracking, MOT)은 동적인 환경(Dynamic Environment) 내에서 여러 객체를 동시에 식별하고 추적하는 작업을 포함한다. 추적되는 각각의 객체에는 관측 가능한 전체 궤적에 걸쳐 일관되게 유지되어야 하는 고유 식별자(Unique Identifier)가 할당된다. 객체가 서로 상호작용하거나 중첩되거나 일시적으로 사라지거나 외형이 변화하거나 시각적으로 유사한 객체가 포함된 환경을 이동하는 경우 평가가 특히 어려워진다.

추적 평가(Tracking Evaluation)는 일반적으로 예측 궤적(Predicted Trajectory)을 어노테이션된 객체 위치와 식별 정보를 포함하는 실제 정답 궤적(Ground-Truth Trajectory)과 비교한다. 공간적 매칭(Spatial Matching)은 예측 관측값이 참조 객체에 대응하는지를 판단하는 반면, 시간적 연관은 이러한 대응 관계가 여러 프레임에 걸쳐 일관되게 유지되는지를 평가한다. 매칭 절차(Matching Procedure)는 공간적 중첩(Spatial Overlap), 의미론적 범주(Semantic Category), 가시성 조건(Visibility Condition), 벤치마크별 어노테이션 규칙(Benchmark-Specific Annotation Rule)을 고려해야 한다.

교집합 대 합집합 비율(Intersection over Union, IoU)은 일반적으로 예측 경계 상자(Predicted Bounding Box)와 실제 정답 경계 상자(Ground-Truth Bounding Box) 사이의 공간적 대응 관계(Spatial Correspondence)를 결정하는 데 사용된다. 예측 관측값은 IoU가 지정된 임계값을 충족하는 경우 매칭 대상으로 인정될 수 있다. 헝가리안 알고리즘(Hungarian Algorithm)과 같은 할당 알고리즘(Assignment Algorithm)은 예측 결과와 참조 관측값 사이의 일대일 대응 관계(One-to-One Correspondence)를 확립할 수 있지만, 정확한 매칭 전략(Matching Strategy)은 선택된 추적 평가 지표에 따라 달라진다.

다중 객체 추적 정확도(Multiple Object Tracking Accuracy, MOTA)는 CLEAR MOT 평가 프레임워크(CLEAR MOT Evaluation Framework) 내에서 개발된 기본적인 평가 지표이다. MOTA는 거짓 양성(False Positive), 거짓 음성(False Negative), 식별자 전환(Identity Switch)이라는 세 가지 주요 추적 오류 범주(Tracking Error Category)를 결합한다. 평가되는 비디오 시퀀스(Video Sequence) 전체의 실제 정답 객체 관측값 수를 기준으로 누적 추적 오류(Accumulated Tracking Error)에 대한 정규화된 측정값(Normalized Measurement)을 제공한다.

MOTA의 수학적 정의(Mathematical Definition)는 MOTA = 1 − Σ(FN_t + FP_t + IDSW_t) / Σ GT_t로 표현된다. 여기서 FN_t는 프레임 t에서의 거짓 음성을 나타내고, FP_t는 거짓 양성을 나타내며, IDSW_t는 식별자 전환을 나타내고, GT_t는 평가 대상 실제 정답 객체의 수를 나타낸다. 합산(Summation)은 평가되는 모든 프레임에 걸쳐 수행되며, 시퀀스 수준의 추적 정확도 측정값(Sequence-Level Tracking Accuracy Measurement)을 생성한다.

거짓 음성(False Negative, FN)은 평가 대상 실제 정답 객체가 예측 추적 관측값(Predicted Tracking Observation)과 매칭되지 못할 때 발생한다. 거짓 양성(False Positive, FP)은 예측 관측값이 평가 대상 실제 정답 객체에 대응하지 않을 때 발생한다. 식별자 전환(Identity Switch, IDSW)은 벤치마크의 시간적 매칭 규칙(Temporal Matching Rule)에 따라 실제 정답 객체가 이전과 다른 예측 식별자에 연결될 때 발생한다. 이러한 오류는 탐지와 시간적 연관에서 발생하는 서로 다른 한계를 반영한다.

1,000개의 실제 정답 객체 관측값, 80개의 거짓 음성, 40개의 거짓 양성, 10개의 식별자 전환을 포함하는 추적 시퀀스(Tracking Sequence)를 고려해 보자. 계산된 MOTA는 1 − (80 + 40 + 10) / 1,000으로 표현되며, 0.87 또는 87%의 값을 생성한다. 이러한 측정값은 누적 추적 오류를 종합적으로 나타내지만, 주요 취약점이 탐지 완전성(Detection Completeness), 예측 신뢰성(Prediction Reliability), 식별 일관성 중 어느 영역에 존재하는지를 독립적으로 보여주지는 않는다.

MOTA는 거짓 양성, 거짓 음성, 식별자 전환이 발생하지 않을 때 최댓값인 1을 달성한다. 그러나 최솟값은 0으로 제한되지 않는다. 누적 추적 오류가 실제 정답 관측값의 전체 수를 초과하는 경우 음수 MOTA 값(Negative MOTA Value)이 발생할 수 있다. 이러한 특성은 MOTA를 일반적으로 0부터 1까지의 범위로 제한되는 기존 정확도 지표(Conventional Accuracy Metric)와 구별한다.

MOTA의 중요한 한계는 연관 오류(Association Error)에 비해 탐지 오류(Detection Error)에 더욱 민감하다는 점이다. 거짓 양성과 거짓 음성은 수많은 비디오 프레임에 걸쳐 누적될 수 있는 반면, 식별자 전환은 일반적으로 규정된 식별자 변경(Identity Change)이 발생하는 시점에 집계된다. 결과적으로 추적기(Tracker)는 긴 객체 궤적 전체에서 상당한 식별 불일치(Identity Inconsistency)를 나타내더라도 상대적으로 높은 MOTA를 달성할 수 있다.

다중 객체 추적 정밀도(Multiple Object Tracking Precision, MOTP)는 매칭된 추적 관측값의 위치 추정 품질을 측정함으로써 MOTA를 보완한다. 벤치마크 구현(Benchmark Implementation)에 따라 MOTP는 평균 공간 거리(Average Spatial Distance) 또는 평균 중첩(Average Overlap)을 사용하여 표현될 수 있다. 따라서 높은 중첩은 더 우수한 위치 추정을 나타내는 반면 낮은 공간 거리는 더 우수한 위치 추정을 나타내므로, 지표를 해석할 때 기반 거리 규칙(Distance Convention)을 고려해야 한다.

식별 F1 점수(Identity F1-Score, IDF1)는 전체 궤적에 걸쳐 예측 객체 식별자의 일관성을 평가하기 위해 도입되었다. 개별 추적 오류를 집계하는 MOTA와 달리 IDF1은 예측 식별자가 시간에 따라 실제 정답 식별자(Ground-Truth Identity)에 얼마나 성공적으로 대응하는지를 측정한다. 이는 각각의 프레임에서 객체를 독립적으로 탐지하는 것보다 연속적인 객체 식별 정보(Continuous Object Identity)를 유지하는 것이 더욱 중요한 응용 분야에서 특히 유용하다.

IDF1 평가는 예측 궤적과 실제 정답 궤적 사이의 전역적 일대일 할당(Global One-to-One Assignment)을 확립한다. 이러한 할당은 평가 시퀀스 전체에서 공간적으로 유효한 대응 관계(Spatially Valid Correspondence)를 고려하고 식별 수준 매칭(Identity-Level Matching)을 최적화한다. 따라서 개별 프레임 수준의 관측값이 기하학적으로 정확하게 나타나더라도 하나의 예측 궤적이 여러 실제 정답 식별자에 자유롭게 대응할 수는 없다.

식별 참 양성(Identity True Positive, IDTP)은 전역적 궤적 할당(Global Trajectory Assignment)에 따라 올바르게 식별된 객체 관측값을 나타낸다. 식별 거짓 양성(Identity False Positive, IDFP)은 할당된 실제 정답 식별자에 대한 올바른 관측값으로 인정될 수 없는 예측 관측값을 나타낸다. 식별 거짓 음성(Identity False Negative, IDFN)은 이에 대응하는 식별자 할당(Identity Assignment)에 따라 올바르게 복원되지 않은 실제 정답 관측값을 나타낸다.

식별 정밀도(Identity Precision, IDP)는 IDP = IDTP / (IDTP + IDFP)로 계산되는 반면, 식별 재현율(Identity Recall, IDR)은 IDR = IDTP / (IDTP + IDFN)으로 계산된다. 식별 정밀도는 예측 식별자 할당의 신뢰성을 측정하며, 식별 재현율은 올바르게 식별된 실제 정답 관측값의 완전성을 측정한다. 이러한 측정값은 함께 평가되는 추적 시퀀스 전체에서 식별 정보 보존(Identity Preservation)의 효과성을 설명한다.

IDF1의 수학적 정의는 IDF1 = 2 × IDP × IDR / (IDP + IDR)로 표현된다. 이에 상응하는 수식(Equivalent Formulation)은 IDF1 = 2IDTP / (2IDTP + IDFP + IDFN)이다. 이러한 조화 평균(Harmonic Mean)은 식별 정밀도와 식별 재현율 사이의 균형을 유지하며, 하나의 구성요소에서 높은 성능을 달성하더라도 다른 구성요소의 상당히 낮은 성능을 완전히 보상할 수 없도록 한다.

850개의 식별 참 양성, 100개의 식별 거짓 양성, 150개의 식별 거짓 음성을 포함하는 추적 결과(Tracking Result)를 고려해 보자. 식별 정밀도는 약 0.8947이며, 식별 재현율은 0.85이다. 계산된 IDF1은 약 0.8718이다. 이러한 측정값은 예측 객체 관측값이 참조 궤적(Reference Trajectory)과 올바른 식별 대응 관계(Identity Correspondence)를 유지하는 정도를 나타낸다.

궤적 단편화(Trajectory Fragmentation)는 IDF1에 상당한 영향을 미칠 수 있다. 하나의 실제 정답 객체가 여러 개의 연속적인 예측 식별자로 표현되는 경우, 전역적 궤적 할당은 일반적으로 하나의 대응 예측 궤적만 올바른 것으로 인정한다. 나머지 관측값은 공간적 위치가 정확하더라도 식별 거짓 양성과 식별 거짓 음성에 기여할 수 있다. 따라서 IDF1은 지속적인 식별 단편화(Persistent Identity Fragmentation)에 대해 MOTA보다 더욱 직접적으로 페널티(Penalty)를 부여한다.

고차 추적 정확도(Higher Order Tracking Accuracy, HOTA)는 탐지, 연관, 위치 추정 성능에 대한 더욱 균형 잡힌 평가를 제공하기 위해 개발되었다. 이는 탐지 정확도 또는 식별 일관성 중 어느 한 측면을 불균형적으로 강조하는 지표와 관련된 한계를 해결한다. HOTA는 통합된 수학적 수식(Unified Mathematical Formulation)을 사용하여 올바르게 매칭된 관측값과 이에 연관된 궤적 사이의 관계를 평가한다.

HOTA 평가는 여러 위치 추정 임계값(Localization Threshold)에 걸쳐 수행된다. 표준 평가(Standard Evaluation)는 일반적으로 0.05부터 0.95까지 0.05 간격으로 설정된 19개의 IoU 임계값을 사용한다. 각각의 임계값에서 연관 인식 매칭 절차(Association-Aware Matching Procedure)를 사용하여 공간적으로 유효한 매칭을 확립한다. 이후 예측 관측값과 실제 정답 관측값 사이에서 생성된 대응 관계를 기반으로 탐지 및 연관 측정값(Detection and Association Measurement)을 계산한다.

탐지 정확도(Detection Accuracy, DetA)는 HOTA 프레임워크 내에서 객체 탐지 품질을 측정한다. 수학적 정의는 DetA = \|TP\| / (\|TP\| + \|FP\| + \|FN\|)로 표현되며, 여기서 TP, FP, FN은 각각 매칭된 관측값(Matched Observation), 매칭되지 않은 예측 결과(Unmatched Prediction), 매칭되지 않은 실제 정답 관측값(Unmatched Ground-Truth Observation)을 나타낸다. 이러한 수식은 자카드 지수(Jaccard Index)와 유사하며 탐지 완전성과 신뢰성을 평가한다.

연관 정확도(Association Accuracy, AssA)는 매칭된 관측값이 이에 대응하는 객체 궤적과 얼마나 일관되게 연결되는지를 측정한다. 각각의 참 양성 매칭(True-Positive Match)에 대해 HOTA는 시퀀스 전체에서 연관된 예측 식별자와 실제 정답 식별자 사이의 관계를 조사한다. 이러한 평가는 해당 궤적과 관련된 올바르게 유지된 연관(Correctly Maintained Association), 잘못된 연관(Incorrect Association), 누락된 연관(Missing Association)을 고려한다.

연관 참 양성(Association True Positive, TPA)은 동일한 예측 식별자와 실제 정답 식별자 사이의 대응 관계를 유지하는 매칭된 관측값을 나타낸다. 연관 거짓 양성(Association False Positive, FPA)은 예측 궤적에 속하지만 대응하는 실제 정답 궤적과 올바르게 연결되지 않은 관측값을 나타낸다. 연관 거짓 음성(Association False Negative, FNA)은 실제 정답 궤적에 속하지만 연관된 예측 궤적에 의해 올바르게 복원되지 않은 관측값을 나타낸다.

개별 참 양성 매칭 c에 대한 연관 정확도는 A(c) = \|TPA(c)\| / (\|TPA(c)\| + \|FPA(c)\| + \|FNA(c)\|)로 계산된다. TPA, FPA, FNA는 각각 연관 참 양성, 연관 거짓 양성, 연관 거짓 음성을 나타낸다. 전체 연관 정확도(Overall Association Accuracy, AssA)는 선택된 위치 추정 임계값에서 모든 참 양성 매칭에 대한 이러한 연관 점수(Association Score)의 평균을 계산하여 획득한다.

특정 위치 추정 임계값 α에서 HOTA는 HOTA_α = √(DetA_α × AssA_α)로 계산된다. 기하 평균(Geometric Mean)은 탐지 정확도와 연관 정확도 사이의 균형을 유지하며, 하나의 구성요소에서 높은 성능을 나타내면서 다른 구성요소에서는 낮은 성능을 나타내는 추적기에 페널티를 부여한다. 최종 HOTA 점수(Final HOTA Score)는 규정된 위치 추정 임계값에 걸쳐 임계값별 HOTA 측정값(Threshold-Specific HOTA Measurement)의 평균을 계산하여 획득한다.

특정 위치 추정 임계값에서 탐지 정확도 0.81과 연관 정확도 0.64를 달성한 추적기를 고려해 보자. 이에 대응하는 HOTA 값은 √(0.81 × 0.64)로 계산되며, 0.72의 값을 생성한다. 이러한 예시는 상대적으로 높은 탐지 정확도에도 불구하고 불완전한 연관 성능(Imperfect Association Performance)이 전체 추적 점수(Overall Tracking Score)를 어떻게 감소시키는지를 보여주며, 추적 동작(Tracking Behavior)에 대한 더욱 균형 잡힌 평가를 제공한다.

위치 추정 정확도(Localization Accuracy, LocA)는 HOTA 프레임워크 내에서 추가적인 진단 측정값(Diagnostic Measurement)을 제공한다. 이는 지정된 임계값에서 성공적으로 매칭된 관측값의 평균 위치 추정 유사도(Average Localization Similarity)를 나타낸다. LocA는 HOTA 수식의 독립적인 곱셈 구성요소(Multiplicative Component)는 아니지만, 위치 추정 품질은 매칭 적격성(Matching Eligibility)과 여러 공간적 유사도 임계값(Spatial Similarity Threshold)에 걸친 집계를 통해 HOTA에 영향을 미친다.

HOTA 프레임워크는 추가적으로 탐지 정밀도(Detection Precision, DetPr), 탐지 재현율(Detection Recall, DetRe), 연관 정밀도(Association Precision, AssPr), 연관 재현율(Association Recall, AssRe)을 제공한다. 이러한 측정값은 과도한 예측(Excessive Prediction)과 누락된 관측값(Missed Observation)을 구분하고, 잘못된 연관과 불완전한 궤적 복원(Incomplete Trajectory Recovery)을 구분하는 데 도움이 된다. 전체 HOTA 점수와 함께 이러한 진단 구성요소를 조사하면 탐지, 움직임 추정(Motion Estimation), 식별자 연관 메커니즘(Identity Association Mechanism) 내의 취약점을 체계적으로 식별할 수 있다.

MOTA, IDF1, HOTA는 추적 성능의 서로 다른 특성을 강조한다. MOTA는 누적 탐지 오류와 식별자 전환을 종합적으로 나타내고, IDF1은 전역적으로 일관된 식별 대응 관계(Globally Consistent Identity Correspondence)를 강조하며, HOTA는 여러 위치 추정 임계값에 걸쳐 탐지 및 연관 품질 사이의 균형을 유지한다. 결과적으로 이러한 지표는 동일한 비디오 시퀀스와 실제 정답 어노테이션(Ground-Truth Annotation)을 사용하여 평가하더라도 경쟁 추적 시스템(Competing Tracking System)의 순위를 서로 다르게 결정할 수 있다.

동일한 데이터셋에서 평가되는 두 개의 가상 추적기(Hypothetical Tracker)를 고려해 보자. 추적기 A는 MOTA 0.85, IDF1 0.60, HOTA 0.55를 달성하는 반면, 추적기 B는 MOTA 0.80, IDF1 0.78, HOTA 0.68을 달성한다. 추적기 A는 더 적은 정규화된 CLEAR MOT 오류(Normalized CLEAR MOT Error)를 생성하는 반면, 추적기 B는 더욱 강력한 식별 정보 보존과 더욱 균형 잡힌 탐지 및 연관 성능(Balanced Detection and Association Performance)을 나타낸다.

추가적인 추적 측정값(Tracking Measurement)에는 식별자 전환 횟수(Identity Switch Count), 궤적 단편화(Trajectory Fragmentation), 대부분 추적된 궤적(Mostly Tracked Trajectory, MT), 대부분 손실된 궤적(Mostly Lost Trajectory, ML)이 포함된다. 대부분 추적된 궤적은 일반적으로 평가 대상 관측값의 최소 80%가 성공적으로 추적된 경우를 나타내며, 대부분 손실된 궤적은 추적된 관측값이 20% 미만인 경우를 나타낸다. 이러한 측정값은 집계 점수(Aggregate Score)가 감출 수 있는 궤적 완전성(Trajectory Completeness)과 추적 연속성(Tracking Continuity)에 대한 상호 보완적인 정보를 제공한다.

탐지 기반 추적 아키텍처(Tracking-by-Detection Architecture)는 기반 객체 탐지기(Underlying Object Detector)의 품질에 크게 의존한다. 미탐지(Missed Detection)는 궤적 연속성(Trajectory Continuity)을 중단시키는 반면, 부정확한 경계 상자는 공간적 매칭 신뢰성(Spatial Matching Reliability)을 감소시킨다. 외형 임베딩(Appearance Embedding), 움직임 예측(Motion Prediction), 칼만 필터링(Kalman Filtering), 데이터 연관 알고리즘(Data Association Algorithm)은 여러 프레임에 걸쳐 식별 정보를 유지하는 데 도움이 된다. 추적 지표는 이러한 구성요소가 얼마나 효과적으로 함께 동작하는지에 대한 정량적 근거(Quantitative Evidence)를 제공한다.

가려짐(Occlusion)과 일시적 사라짐(Temporary Disappearance)은 다중 객체 추적에서 특히 어려운 조건을 나타낸다. 강건한 추적기(Robust Tracker)는 객체가 다시 보이기 시작할 때 다른 객체와 잘못 연결하지 않으면서 이전에 관측된 식별자를 복원해야 한다. 서로 다른 가려짐 조건(Occlusion Condition)에서 식별자 전환, IDF1, 연관 정확도를 평가하면 재식별(Re-Identification)과 장기 연관 메커니즘(Long-Term Association Mechanism)의 효과성을 설명하는 데 도움이 된다.

추적 시스템의 벤치마킹(Benchmarking Tracking System)은 일관된 프레임 속도(Frame Rate), 어노테이션 규칙(Annotation Convention), 공간적 매칭 임계값(Spatial Matching Threshold), 평가 제외 영역 정책(Ignored-Region Policy), 궤적 식별자 정의(Trajectory Identity Definition)를 요구한다. 평가 구성(Evaluation Configuration)의 변화는 지표 값에 상당한 영향을 미칠 수 있다. TrackEval과 같은 검증된 평가 라이브러리(Evaluation Library)는 CLEAR MOT, 식별 기반 지표(Identity-Based Metric), HOTA에 대한 표준화된 구현을 제공하여 서로 다른 추적 아키텍처 사이의 재현 가능한 비교(Reproducible Comparison)를 지원한다.

산업용 비전 시스템(Industrial Vision System)은 제품, 제조 구성요소(Manufacturing Component), 이동식 장비(Mobile Equipment), 자재 흐름(Material Flow)을 모니터링하기 위해 객체 추적을 자주 활용한다. 추적 관측값이 검사 기록(Inspection Record), 생산 이력(Production History), 개별 구성요소 식별자(Individual Component Identifier)와 연결되는 경우 식별 일관성이 특히 중요하다. 잘못된 식별자 연관이 추적성(Traceability)과 공정 모니터링(Process Monitoring)을 저해하는 경우 높은 탐지 정확도만으로는 신뢰성 있는 산업용 추적(Industrial Tracking)을 보장할 수 없다.

자율 로봇(Autonomous Robot)과 자율주행 차량(Autonomous Vehicle)은 보행자, 장애물, 차량, 기타 동적인 환경 객체(Dynamic Environmental Object)의 움직임을 추정하기 위해 추적 기술을 사용한다. 따라서 평가는 기존 벤치마크 점수를 넘어 궤적 연속성, 추적 지연시간(Tracking Latency), 움직임 추정 정확도(Motion Estimation Accuracy), 가려짐 복구(Occlusion Recovery), 변화하는 환경 조건에서의 성능을 포함해야 한다. 안전에 중요한 객체(Safety-Critical Object)와 관련된 오류는 전체 추적 지표에 대한 기여도에 비해 훨씬 심각한 결과를 초래할 수 있다.

신뢰성 있는 객체 추적 평가(Reliable Object Tracking Evaluation)는 궁극적으로 탐지 정확도, 공간적 위치 추정(Spatial Localization), 식별 정보 보존, 시간적 연관에 대한 상호 보완적인 측정값을 요구한다. MOTA는 누적 추적 오류에 대한 정규화된 요약 측정값을 제공하고, IDF1은 전역적 식별 일관성(Global Identity Consistency)을 측정하며, HOTA는 탐지 및 연관 성능에 대한 균형 잡힌 평가를 제공한다. 이러한 지표의 체계적인 적용은 재현 가능한 벤치마킹(Reproducible Benchmarking), 상세한 실패 분석(Detailed Failure Analysis), 추적 시스템의 신뢰성 있는 배포(Dependable Deployment)를 지원한다.

## 04.09 3D Detection and Depth Metrics [w/Code]

![](images/image10.png){width="7.268055555555556in" height="7.268055555555556in"}

3차원 객체 탐지(Three-Dimensional Object Detection)와 깊이 추정(Depth Estimation)은 기계가 물리적 환경(Physical Environment)의 공간 구조(Spatial Structure)를 이해할 수 있도록 하는 기본적인 컴퓨터 비전 작업(Computer Vision Task)이다. 기존의 2차원 객체 탐지(Two-Dimensional Object Detection)와 달리 이러한 작업은 객체 위치(Object Position), 물리적 크기(Physical Dimension), 방향(Orientation), 거리(Distance)에 대한 정확한 추정을 요구한다. 따라서 이러한 작업의 평가는 기하학적 정확도(Geometric Accuracy), 공간적 위치 추정(Spatial Localization), 탐지 신뢰성(Detection Reliability), 깊이 복원 품질(Depth Reconstruction Quality)을 포함한다.

3차원 객체 탐지(3D Object Detection)는 3차원 좌표계(Three-Dimensional Coordinate System) 내에서 객체를 식별하고 공간적 경계 상자(Spatial Bounding Box)를 사용하여 표현한다. 일반적인 3차원 경계 상자(3D Bounding Box)는 객체 중심 좌표(Object Center Coordinate), 길이(Length), 너비(Width), 높이(Height), 방향(Orientation)을 포함한다. 응용 분야에 따라 속도(Velocity)와 움직임 상태(Motion State) 등의 추가적인 속성(Attribute)도 추정할 수 있다. 평가 지표는 이러한 예측 결과가 대응하는 물리적 객체(Physical Object)를 정확하게 표현하는지를 판단해야 한다.

깊이 추정(Depth Estimation)은 카메라 또는 다른 참조 좌표계(Reference Coordinate System)를 기준으로 가시 표면(Visible Surface)의 거리 또는 깊이를 결정하는 데 초점을 맞춘다. 깊이 정보(Depth Information)는 단안 카메라(Monocular Camera), 스테레오 카메라(Stereo Camera), 라이다 센서(LiDAR Sensor), 구조광 시스템(Structured Light System), 비행시간 센서(Time-of-Flight Sensor)로부터 획득할 수 있다. 평가는 센서 특성(Sensor Characteristic), 공간 해상도(Spatial Resolution), 측정 불확실성(Measurement Uncertainty), 환경 조건(Environmental Condition)을 고려하면서 예측 깊이 값과 참조 측정값(Reference Measurement)을 비교한다.

신뢰성 있는 3차원 평가(Three-Dimensional Evaluation)는 일관된 좌표계(Coordinate System)와 기하학적 규칙(Geometric Convention)을 요구한다. 예측 객체와 실제 정답 객체(Ground-Truth Object)는 카메라 좌표계(Camera Coordinate System), 라이다 좌표계(LiDAR Coordinate System), 차량 좌표계(Vehicle Coordinate System), 세계 좌표계(World Coordinate System)와 같은 동일한 참조 좌표계(Reference Frame) 내에서 표현되어야 한다. 잘못된 좌표 변환(Coordinate Transformation), 보정 매개변수(Calibration Parameter), 차원 순서(Dimension Ordering), 방향 표현 규칙(Orientation Convention)은 실제 모델 성능과 관련 없는 상당한 평가 오류(Evaluation Error)를 발생시킬 수 있다.

3차원 교집합 대 합집합 비율(Three-Dimensional Intersection over Union, 3D IoU)은 예측 경계 상자와 실제 정답 경계 상자 사이의 체적 중첩(Volumetric Overlap)을 측정한다. 3차원 공간 내에서 객체의 기하학적 구조(Object Geometry)를 고려함으로써 기존의 2차원 IoU를 확장한다. 두 경계 상자의 교집합 체적(Intersection Volume)을 합집합 체적(Union Volume)으로 나누어 계산하며, 공간적 일치도(Spatial Agreement)에 대한 정규화된 측정값(Normalized Measurement)을 제공한다.

3D IoU의 수학적 정의(Mathematical Definition)는 IoU_3D = V(P ∩ G) / V(P ∪ G)로 표현된다. 여기서 P는 예측 경계 상자(Predicted Bounding Box)를 나타내고, G는 실제 정답 경계 상자(Ground-Truth Bounding Box)를 나타내며, V는 체적(Volume)을 의미한다. 값이 1이면 완전한 체적 일치(Complete Volumetric Agreement)를 나타내고, 값이 0이면 두 경계 상자가 중첩되지 않음을 나타낸다. 중간값은 위치, 물리적 크기, 방향에서 발생하는 복합적인 오류(Combined Error)를 반영한다.

각각 12세제곱미터와 10세제곱미터의 체적을 가지며 교집합 체적이 8세제곱미터인 두 개의 3차원 경계 상자를 고려해 보자. 두 경계 상자의 합집합 체적은 12 + 10 − 8 = 14세제곱미터로 계산된다. 계산된 3D IoU는 약 0.5714이다. 이러한 측정값은 예측 객체 표현(Predicted Object Representation)과 이에 대응하는 실제 정답 기하학적 구조(Ground-Truth Geometry) 사이의 체적 일치 정도(Degree of Volumetric Agreement)를 반영한다.

경계 상자가 서로 다른 방향을 가지는 경우 3D IoU 계산은 더욱 복잡해진다. 요 회전 방향 경계 상자(Yaw-Oriented Bounding Box)로 표현되는 직립 객체(Upright Object)의 경우, 평가는 일반적으로 수평 투영(Horizontal Projection)의 교집합 면적을 결정하고 여기에 수직 중첩(Vertical Overlap) 길이를 곱한다. 임의의 3차원 회전(Arbitrary Three-Dimensional Rotation)을 가지는 객체는 방향성을 가진 다면체(Oriented Polyhedron)의 중첩 체적을 계산할 수 있는 더욱 일반적인 기하학적 교차 알고리즘(Geometric Intersection Algorithm)을 요구한다.

조감도 교집합 대 합집합 비율(Bird\'s-Eye View Intersection over Union, BEV IoU)은 3차원 경계 상자의 수평 투영 사이의 중첩을 평가한다. 객체를 지면 평면(Ground Plane)에 투영함으로써 수직 변위(Vertical Displacement)와 높이 차이(Height Difference)를 무시하면서 수평 위치 추정(Horizontal Localization), 객체 점유 영역(Object Footprint), 진행 방향 정확도(Heading Accuracy)를 강조한다. BEV IoU는 자율주행(Autonomous Driving)과 이동 로봇공학(Mobile Robotics) 응용 분야에서 특히 유용하다.

BEV IoU와 3D IoU를 비교하면 위치 추정 오류(Localization Error)에 대한 유용한 진단 정보(Diagnostic Information)를 얻을 수 있다. 예측 객체는 높은 BEV IoU를 달성하면서도 추정된 높이 또는 수직 위치(Vertical Position)가 부정확하기 때문에 상당히 낮은 3D IoU를 생성할 수 있다. 두 측정값을 함께 평가하면 수평 위치 추정의 취약점(Horizontal Localization Weakness)을 수직 기하학적 구조(Vertical Geometry) 및 완전한 3차원 객체 표현(Complete Three-Dimensional Object Representation)과 관련된 오류로부터 구분하는 데 도움이 된다.

3차원 평균 정밀도(Three-Dimensional Average Precision, AP_3D)는 3차원 공간적 매칭 기준(Three-Dimensional Spatial Matching Criterion)을 사용하여 객체 탐지 성능(Object Detection Performance)을 평가한다. 예측 객체는 신뢰도 점수(Confidence Score)에 따라 순위가 결정되고 평가 대상 실제 정답 객체와 매칭된다. 이후 계산된 참 양성(True Positive)과 거짓 양성(False Positive)을 사용하여 정밀도-재현율 관계(Precision-Recall Relationship)를 계산하며, 매칭되지 않은 실제 정답 객체는 달성 가능한 재현율(Achievable Recall)을 제한한다.

3차원 객체 탐지 벤치마크(Three-Dimensional Object Detection Benchmark)는 객체 범주(Object Category)와 응용 분야 요구사항(Application Requirement)에 따라 서로 다른 매칭 임계값(Matching Threshold)을 적용할 수 있다. 예를 들어, KITTI 벤치마크(KITTI Benchmark)는 일반적으로 자동차에 대해 0.70의 3D IoU 임계값을 사용하고, 보행자와 자전거 이용자에 대해서는 0.50의 임계값을 사용한다. 이러한 범주 의존적 임계값(Category-Dependent Threshold)은 객체 크기의 차이와 소형 객체에서 위치 추정 오류에 대한 체적 중첩의 민감도(Sensitivity)를 반영한다.

중심 거리 매칭(Center-Distance Matching)은 3차원 객체 탐지에서 IoU 기반 매칭(IoU-Based Matching)에 대한 대안적인 방법을 제공한다. 지정된 체적 중첩을 요구하는 대신 예측 객체 중심과 실제 정답 객체 중심 사이의 거리에 따라 예측 결과를 매칭한다. 이러한 접근 방식은 객체 크기와 방향이 매칭 적격성(Matching Eligibility)에 미치는 영향을 감소시키며, 위치 추정 오류와 기하학적 속성 오류(Geometric Attribute Error)를 독립적으로 평가할 수 있도록 한다.

nuScenes 객체 탐지 벤치마크(nuScenes Detection Benchmark)는 평균 정밀도를 계산할 때 0.5미터, 1미터, 2미터, 4미터의 지면 평면 중심 거리 임계값(Ground-Plane Center-Distance Threshold)을 사용한다. 또한 위치 이동 오류(Translation Error), 크기 오류(Scale Error), 방향 오류(Orientation Error), 속도 오류(Velocity Error), 속성 오류(Attribute Error)를 추가적으로 평가한다. 이러한 평가 프레임워크(Evaluation Framework)는 성공적인 객체 탐지가 단일 체적 중첩 측정값만으로는 항상 충분히 표현할 수 없는 여러 기하학적 특성과 의미론적 특성(Semantic Property)을 포함한다는 점을 반영한다.

평균 위치 이동 오류(Average Translation Error, ATE)는 매칭된 예측 객체 중심과 실제 정답 객체 중심 사이의 공간적 변위(Spatial Displacement)를 측정한다. nuScenes 벤치마크에서는 이러한 변위를 수평 지면 평면(Horizontal Ground Plane)에서 측정한다. 평균 크기 오류(Average Scale Error, ASE)는 객체 중심과 방향을 정렬한 후 계산된 IoU를 1에서 빼는 방식으로 객체 크기의 차이를 평가하며, 이를 통해 크기 관련 부정확성(Scale-Related Inaccuracy)을 독립적으로 측정한다.

평균 방향 오류(Average Orientation Error, AOE)는 예측 객체 방향과 실제 정답 객체 방향 사이의 각도 차이(Angular Difference)를 측정한다. 평균 속도 오류(Average Velocity Error, AVE)는 예측 속도와 참조 속도(Reference Velocity) 사이의 차이를 평가하는 반면, 평균 속성 오류(Average Attribute Error, AAE)는 잘못된 속성 예측(Incorrect Attribute Prediction)을 측정한다. 이러한 상호 보완적인 지표(Complementary Metric)는 3차원 인지 성능(Three-Dimensional Perception Performance)을 구성하는 개별 요소에 대한 상세한 분석을 지원한다.

nuScenes 탐지 점수(nuScenes Detection Score, NDS)는 평균 평균 정밀도(mean Average Precision, mAP)와 위치 이동, 크기, 방향, 속도, 속성 오류로부터 도출된 정규화 점수(Normalized Score)를 결합한다. mAP는 전체 점수의 절반을 차지하며, 나머지 다섯 가지 구성요소는 collectively 전체 점수의 나머지 절반을 차지한다. 이러한 복합 측정값(Composite Measurement)은 객체 탐지 성능과 추가적인 객체 속성(Object Property)의 정확도 사이에서 균형을 유지한다.

깊이 추정 평가(Depth Estimation Evaluation)는 일반적으로 유효 픽셀 위치(Valid Pixel Location)에서 예측 깊이 값과 이에 대응하는 실제 정답 깊이 측정값(Ground-Truth Depth Measurement)을 비교한다. d_i가 픽셀 i의 실제 정답 깊이를 나타내고 d̂\\_i가 예측 깊이(Predicted Depth)를 나타낸다고 가정하자. 평가되는 픽셀 전체에서 수치적 오류(Numerical Error)를 계산하기 전에 일관된 측정 단위(Measurement Unit), 유효 깊이 범위(Valid Depth Range), 공간적 정렬(Spatial Alignment), 마스킹 규칙(Masking Rule)을 확립해야 한다.

평균 절대 오차(Mean Absolute Error, MAE)는 예측 깊이 값과 실제 정답 깊이 값 사이의 평균 절대 차이(Average Absolute Difference)를 측정한다. 수학적 정의는 MAE = (1/N) × Σ\|d̂\\_i − d_i\|로 표현되며, 여기서 N은 평가되는 유효 픽셀의 수를 나타낸다. MAE는 원래의 깊이 측정 단위(Depth Measurement Unit)를 유지하므로 물리적으로 의미 있는 거리 정확도(Physically Meaningful Distance Accuracy)를 요구하는 응용 분야에서 직관적으로 해석할 수 있다.

평균 제곱근 오차(Root Mean Squared Error, RMSE)는 깊이 예측 오차(Depth Prediction Error)의 제곱에 대한 평균값의 제곱근을 측정한다. 수학적 정의는 RMSE = √[(1/N) × Σ(d̂\\_i − d_i)²]로 표현된다. 개별 오차를 평균화하기 전에 제곱하기 때문에 RMSE는 큰 깊이 불일치(Large Depth Discrepancy)에 더욱 높은 중요도를 부여한다. 이러한 특성으로 인해 심각한 추정 실패(Severe Estimation Failure)를 식별하는 데 특히 유용하다.

절대 상대 오차(Absolute Relative Error, AbsRel)는 이에 대응하는 실제 정답 깊이로 정규화된 평균 절대 깊이 오차(Average Absolute Depth Error)를 측정한다. 수학적 표현은 AbsRel = (1/N) × Σ(\|d̂\\_i − d_i\| / d_i)이다. 이러한 정규화(Normalization)는 추정 정확도(Estimation Accuracy)에 대한 상대적인 측정값(Relative Measurement)을 제공하며, 실제 정답 깊이 값이 양수라는 조건에서 서로 다른 물리적 거리에서 발생하는 오차를 더욱 직접적으로 비교할 수 있도록 한다.

제곱 상대 오차(Squared Relative Error, SqRel)는 SqRel = (1/N) × Σ[(d̂\\_i − d_i)² / d_i]로 계산된다. 이러한 지표는 제곱 오차 페널티(Squared Error Penalization)와 실제 정답 깊이에 의한 정규화를 결합한다. 절대 상대 오차와 달리 제곱 상대 오차는 물리적 깊이 단위(Physical Depth Unit)를 유지하며 큰 추정 불일치(Large Estimation Discrepancy)에 더욱 민감하다. 이러한 특성으로 인해 상호 보완적인 진단 측정값(Complementary Diagnostic Measurement)으로 유용하게 활용된다.

로그 평균 제곱근 오차(Logarithmic Root Mean Squared Error, RMSE_log)는 예측 깊이 값과 실제 정답 깊이 값의 로그(Logarithm) 사이의 불일치를 평가한다. 수학적 정의는 RMSE_log = √[(1/N) × Σ(log d̂\\_i − log d_i)²]로 표현된다. 로그 공간(Logarithmic Space)에서 연산을 수행함으로써 이러한 지표는 배율에 따른 깊이 차이(Multiplicative Depth Difference)를 강조하며, 예측 깊이 값과 참조 깊이 값이 모두 엄격하게 양수(Strictly Positive)일 것을 요구한다.

임계값 정확도 지표(Threshold Accuracy Metric)는 예측 깊이 값이 지정된 배율 기반 오차 한계(Multiplicative Error Limit) 내에 포함되는 유효 픽셀의 비율을 평가한다. 일반적인 수식은 δ_i = max(d̂\\_i / d_i, d_i / d̂\\_i)로 정의된다. 표준 깊이 추정 벤치마크(Standard Depth Estimation Benchmark)는 일반적으로 δ_i가 각각 1.25, 1.25², 1.25³ 미만인 픽셀의 비율을 보고하며, 이는 점차 완화되는 정확도 요구사항(Accuracy Requirement)을 나타낸다.

스케일 불변 로그 오차(Scale-Invariant Logarithmic Error, SILog)는 전역적인 배율 차이(Global Multiplicative Scale Difference)에 대한 민감도를 감소시키면서 깊이 예측 일관성(Depth Prediction Consistency)을 평가한다. e_i = log d̂\\_i − log d_i로 정의하면, 완전한 스케일 불변 수식(Fully Scale-Invariant Formulation)은 평균 제곱 로그 오차(Mean Squared Logarithmic Error)에서 평균 로그 오차의 제곱(Squared Mean Logarithmic Error)을 뺀 값의 제곱근을 계산한다. 벤치마크별 스케일링 계수(Benchmark-Specific Scaling Factor)가 추가적으로 적용될 수도 있다.

스케일 모호성(Scale Ambiguity)은 단일 이미지가 절대적인 물리적 거리(Absolute Physical Distance)를 결정하기에 충분한 정보를 제공하지 못할 수 있기 때문에 단안 깊이 추정(Monocular Depth Estimation)에서 특히 중요하다. 일부 평가 프로토콜(Evaluation Protocol)은 깊이 지표를 계산하기 전에 중앙값 스케일링(Median Scaling) 또는 기타 정렬 절차(Alignment Procedure)를 적용한다. 그러나 스케일 정렬 평가(Scale-Aligned Evaluation)는 절대 거리 단위 기반 깊이 평가(Absolute Metric Depth Evaluation)와 구분되어야 하며, 특히 로봇 동작(Robotic Operation)에 물리적 거리 정확도가 요구되는 경우 더욱 중요하다.

깊이 추정 성능(Depth Estimation Performance)은 객체 거리에 따라 상당히 달라지는 경우가 많다. 근거리 객체(Near-Field Object)는 상대적으로 작은 절대 오차를 나타내면서도 상당한 상대 오차(Relative Error)를 가질 수 있는 반면, 원거리 객체(Distant Object)는 더욱 큰 절대 불일치(Absolute Discrepancy)를 생성할 수 있다. 사전에 정의된 거리 구간(Predefined Distance Interval) 내에서 깊이 지표를 평가하면 전체 깊이 범위에 대한 단일 집계 측정값(Aggregate Measurement)에만 의존하는 것보다 모델 동작(Model Behavior)을 더욱 상세하게 이해할 수 있다.

실제 정답 깊이 측정값은 유효하지 않은 픽셀(Invalid Pixel), 누락된 관측값(Missing Observation), 반사 표면 아티팩트(Reflective-Surface Artifact), 센서별 한계(Sensor-Specific Limitation)를 포함하는 경우가 많다. 라이다 기반 참조 깊이 맵(LiDAR-Derived Reference Depth Map)은 공간적으로 희소(Spatially Sparse)할 수도 있다. 평가 프로토콜은 유효 픽셀 마스크(Valid Pixel Mask), 최소 및 최대 깊이 한계(Depth Limit), 이미지 영역 잘라내기 절차(Cropping Procedure)를 정의해야 한다. 이러한 조건을 일관되지 않게 처리하면 서로 다른 깊이 추정 모델 사이의 비교 결과가 상당히 왜곡될 수 있다.

3차원 점군 평가(Three-Dimensional Point Cloud Evaluation)는 깊이 예측 결과가 복원된 공간적 표현(Reconstructed Spatial Representation)으로 변환되는 경우 추가적인 기하학적 측정값을 제공한다. 챔퍼 거리(Chamfer Distance)는 예측 점 집합(Predicted Point Set)과 참조 점 집합(Reference Point Set) 사이의 양방향 최근접 이웃 거리(Bidirectional Nearest-Neighbor Distance)를 측정한다. 점군 정밀도(Point Cloud Precision), 재현율(Recall), F 점수(F-Score)는 지정된 거리 허용 오차(Distance Tolerance) 내에서 기하학적 대응 관계(Geometric Correspondence)를 평가한다. 이러한 측정값은 기존의 픽셀 수준 깊이 평가(Pixel-Level Depth Evaluation)를 보완한다.

산업용 검사(Industrial Inspection), 자율 내비게이션(Autonomous Navigation), 로봇 조작(Robotic Manipulation)은 실제 운영 조건(Practical Operating Condition)을 반영하는 3차원 인지 지표(Three-Dimensional Perception Metric)를 요구한다. 높은 3차원 평균 정밀도가 반드시 정확한 파지 위치(Accurate Grasping Position), 신뢰성 있는 장애물 이격 거리(Reliable Obstacle Clearance), 정밀한 구성요소 정렬(Precise Component Alignment)을 보장하는 것은 아니다. 따라서 평가는 응용 분야별 위치 이동 허용 오차(Application-Specific Translation Tolerance), 방향 오류, 깊이 불확실성(Depth Uncertainty), 중요 객체 재현율(Critical-Object Recall), 실시간 추론 성능(Real-Time Inference Performance)을 포함해야 한다.

신뢰성 있는 3차원 객체 탐지 및 깊이 추정 평가(Reliable Evaluation of Three-Dimensional Detection and Depth Estimation)는 일관된 기하학적 표현(Geometric Representation), 좌표 변환(Coordinate Transformation), 센서 보정(Sensor Calibration), 매칭 절차(Matching Procedure), 집계 규칙(Aggregation Convention)을 요구한다. 3D IoU, BEV IoU, AP_3D, NDS, MAE, RMSE, AbsRel, 임계값 정확도(Threshold Accuracy)와 같은 지표는 공간 인지 품질(Spatial Perception Quality)에 대한 상호 보완적인 관점(Complementary Perspective)을 제공한다. 이러한 지표의 체계적인 적용은 재현 가능한 벤치마킹(Reproducible Benchmarking), 상세한 오류 분석(Detailed Error Analysis), 물리적 인공지능 시스템(Physical AI System)의 신뢰성 있는 배포(Dependable Deployment)를 지원한다.

## 04.10 OCR and Document AI Metrics [w/Code]

![](images/image11.png){width="7.268055555555556in" height="7.268055555555556in"}

광학 문자 인식(Optical Character Recognition, OCR)은 텍스트의 시각적 표현(Visual Representation)을 기계 판독 가능한 문자 시퀀스(Machine-Readable Character Sequence)로 변환한다. 문서 인공지능(Document AI)은 문서 레이아웃 분석(Document Layout Analysis), 의미론적 이해(Semantic Understanding), 정보 추출(Information Extraction), 구조화된 데이터 복원(Structured Data Reconstruction)을 통합함으로써 기존 OCR을 확장한다. 이러한 시스템을 평가하려면 텍스트 정확도(Textual Accuracy), 공간적 위치 추정(Spatial Localization), 구조적 일관성(Structural Consistency), 의미론적 정확성(Semantic Correctness)을 측정하는 상호 보완적인 지표가 필요하다.

기존의 OCR 시스템(Conventional OCR System)은 일반적으로 텍스트 탐지(Text Detection)와 텍스트 인식(Text Recognition) 구성요소로 이루어진다. 텍스트 탐지는 문자 정보를 포함하는 이미지 영역(Image Region)을 식별하는 반면, 텍스트 인식은 이러한 영역을 문자 시퀀스(Character Sequence)로 변환한다. 문서 인공지능 시스템(Document AI System)은 추가적으로 텍스트 요소 사이의 관계를 식별하고, 문서 구조(Document Structure)를 해석하며, 의미 있는 정보를 추출한다. 각각의 처리 단계(Processing Stage)는 서로 다른 평가 요구사항(Evaluation Requirement)과 잠재적인 오류 발생 원인(Potential Error Source)을 가진다.

텍스트 탐지 평가(Text Detection Evaluation)는 예측 텍스트 영역(Predicted Text Region)이 어노테이션된 실제 정답 영역(Ground-Truth Region)에 정확하게 대응하는지를 판단한다. 이러한 영역은 직사각형 경계 상자(Rectangular Bounding Box), 회전된 경계 상자(Rotated Bounding Box), 임의의 다각형(Arbitrary Polygon)을 사용하여 표현할 수 있다. 교집합 대 합집합 비율(Intersection over Union, IoU)은 일반적인 기하학적 매칭 기준(Geometric Matching Criterion)을 제공하지만, 특화된 텍스트 탐지 벤치마크(Text Detection Benchmark)는 불규칙한 텍스트 형태(Irregular Text Shape), 부분적으로 보이는 텍스트(Partially Visible Text), 그룹화된 텍스트 영역(Grouped Textual Region)에 대해 추가적인 규칙을 적용할 수 있다.

탐지 정밀도(Detection Precision)는 실제 정답 영역에 올바르게 대응하는 예측 텍스트 영역의 비율을 측정하는 반면, 탐지 재현율(Detection Recall)은 성공적으로 탐지된 실제 정답 텍스트 영역의 비율을 측정한다. 두 지표의 조화 평균(Harmonic Mean)은 탐지 F1 점수(Detection F1-Score)를 생성하며, 장면 텍스트 벤치마크(Scene Text Benchmark)에서는 일반적으로 H-mean이라고도 한다. 이러한 측정값은 인식 정확도(Recognition Accuracy)를 고려하기 전에 텍스트 위치 추정의 신뢰성(Text Localization Reliability)과 완전성(Completeness)을 설명한다.

문자 오류율(Character Error Rate, CER)은 OCR 인식 정확도를 평가하기 위한 기본적인 지표이다. 예측 텍스트 시퀀스(Predicted Text Sequence)를 실제 정답 참조 시퀀스(Ground-Truth Reference Sequence)로 변환하는 데 필요한 최소한의 문자 수준 편집 연산(Character-Level Editing Operation) 횟수를 측정한다. 이러한 연산에는 문자 치환(Character Substitution), 삭제(Deletion), 삽입(Insertion)이 포함된다. 계산된 오류 횟수(Error Count)는 참조 시퀀스(Reference Sequence)에 포함된 문자 수를 기준으로 정규화된다.

CER의 수학적 정의(Mathematical Definition)는 CER = (S + D + I) / N으로 표현된다. 여기서 S는 문자 치환 횟수를 나타내고, D는 문자 삭제 횟수를 나타내며, I는 문자 삽입 횟수를 나타내고, N은 실제 정답 텍스트(Ground-Truth Text)에 포함된 문자 수를 나타낸다. 최소 편집 비용(Minimum Editing Cost)은 일반적으로 최적의 시퀀스 정렬(Optimal Sequence Alignment)을 확립하기 위해 동적 프로그래밍(Dynamic Programming)을 적용하는 레벤슈타인 거리 알고리즘(Levenshtein Distance Algorithm)을 사용하여 결정된다.

100개의 문자를 포함하는 참조 텍스트(Reference Text)와 해당 참조 텍스트를 재현하기 위해 5회의 치환, 3회의 삭제, 2회의 삽입이 필요한 OCR 예측 결과(OCR Prediction)를 고려해 보자. 계산된 문자 오류율은 (5 + 3 + 2) / 100으로 표현되며, 0.10 또는 10%의 값을 생성한다. 이러한 측정값은 예측 텍스트 시퀀스 내에서 오류가 발생한 구체적인 위치와 관계없이 문자 수준 인식 오류(Character-Level Recognition Error)를 종합적으로 나타낸다.

문자 오류율은 예측 시퀀스와 참조 시퀀스가 완전히 동일할 때 최적값인 0을 달성한다. 그러나 과도한 문자 삽입(Excessive Character Insertion)은 참조 문자 수보다 더 많은 편집 연산을 발생시킬 수 있기 때문에 CER의 상한은 반드시 1로 제한되지 않는다. 따라서 문자 정확도(Character Accuracy)를 1에서 CER을 뺀 값으로 정의하는 경우 신중한 해석이 필요하며, 특히 인식 출력(Recognition Output)에 상당한 양의 추가 텍스트(Additional Text)가 포함된 경우 더욱 중요하다.

단어 오류율(Word Error Rate, WER)은 편집 거리 접근 방식(Edit-Distance Approach)을 개별 문자에서 완전한 단어 단위로 확장한다. 수학적 정의는 WER = (S_w + D_w + I_w) / N_w로 표현되며, 분자(Numerator)는 단어 수준 치환(Word-Level Substitution), 삭제, 삽입을 나타내고 분모(Denominator)는 참조 단어(Reference Word)의 수를 나타낸다. WER은 CER보다 언어학적으로 더욱 의미 있는 수준(Linguistically Meaningful Level)에서 인식 품질(Recognition Quality)을 평가한다.

문자 오류율과 단어 오류율은 인식 성능(Recognition Performance)의 서로 다른 측면을 강조한다. 잘못 인식된 하나의 문자는 CER에 작은 영향을 미칠 수 있지만, WER에서는 해당 단어 전체가 잘못된 것으로 분류될 수 있다. 두 측정값을 함께 평가하면 세부적인 문자 전사 오류(Fine-Grained Transcription Error)를 인식된 텍스트 정보의 가독성(Readability)과 실제 활용 가능성(Practical Usability)에 영향을 미치는 광범위한 인식 실패(Broader Recognition Failure)로부터 구분하는 데 도움이 된다.

단어 수준 평가(Word-Level Evaluation)는 토큰화 규칙(Tokenization Convention)에 크게 의존한다. 영어와 같은 언어는 일반적으로 단어 사이에 명시적인 공백 경계(Whitespace Boundary)를 제공하는 반면, 중국어와 일본어와 같은 언어는 특화된 단어 분할 절차(Word Segmentation Procedure)를 요구할 수 있다. 한국어 텍스트도 띄어쓰기(Spacing)와 형태론적 구조(Morphological Structure)에 대한 신중한 고려가 필요하다. 일관되지 않은 토큰화(Tokenization)는 동일한 인식 출력에 대해서도 상당히 다른 WER 값을 생성할 수 있다.

텍스트 정규화(Text Normalization)는 신뢰성 있는 OCR 벤치마킹(OCR Benchmarking)에서 중요한 역할을 수행한다. 평가 프로토콜(Evaluation Protocol)은 대문자와 소문자(Uppercase and Lowercase Character)를 동일하게 처리할 것인지, 문장부호(Punctuation)를 유지할 것인지, 공백(Whitespace), 유니코드 표현(Unicode Representation), 특수 기호(Special Symbol)를 어떻게 처리할 것인지를 규정할 수 있다. 의미 있는 문자를 제거하면 식별자(Identifier), 금융 데이터 값(Financial Value), 기술 사양(Technical Specification)과 관련된 오류가 감춰질 수 있으므로 이러한 정규화 결정은 응용 분야 요구사항(Application Requirement)을 반영해야 한다.

완전 일치 정확도(Exact Match Accuracy)는 지정된 정규화 규칙(Normalization Rule)에 따라 대응하는 참조 시퀀스와 완전히 동일한 평가 대상 텍스트 시퀀스의 비율을 측정한다. CER 및 WER과 달리 이러한 지표는 거의 정확한 예측 결과에 부분 점수(Partial Credit)를 부여하지 않는다. 완전 일치 정확도는 일련번호(Serial Number), 식별 코드(Identification Code), 제품 레이블(Product Label), 계정 참조 정보(Account Reference), 완전한 정확성(Complete Correctness)을 요구하는 기타 텍스트 필드를 인식할 때 특히 중요하다.

정규화 편집 거리(Normalized Edit Distance, NED)는 최소 편집 거리(Minimum Edit Distance)를 예측 시퀀스와 참조 시퀀스 중 더 긴 시퀀스의 길이로 나누어 텍스트 유사도(Textual Similarity)를 평가하기 위한 또 다른 측정값을 제공한다. 이에 대응하는 유사도 점수(Similarity Score)는 NED_sim = 1 − ED(P,G) / max(\|P\|, \|G\|)로 표현할 수 있다. 이러한 수식은 두 시퀀스가 동시에 비어 있지 않은 경우 0부터 1까지의 값을 생성하며, 서로 다른 길이를 가진 텍스트 시퀀스 사이의 비교를 용이하게 한다.

종단 간 OCR 평가(End-to-End OCR Evaluation)는 통합된 측정 절차(Unified Measurement Procedure) 내에서 텍스트 위치 추정과 인식을 결합한다. 일반적으로 예측 결과의 공간적 영역(Spatial Region)이 벤치마크의 매칭 요구사항(Matching Requirement)을 충족하고 인식된 텍스트가 지정된 전사 기준(Transcription Criterion)을 충족할 때 해당 예측 결과를 올바른 것으로 간주한다. 이러한 접근 방식은 잘못된 영역과 연결된 텍스트를 정확하게 인식하거나 텍스트 영역을 탐지했지만 내용을 올바르게 전사하지 못한 시스템에 완전한 점수(Full Credit)가 부여되는 것을 방지한다.

문서 레이아웃 분석(Document Layout Analysis)은 제목(Title), 문단(Paragraph), 표(Table), 그림(Figure), 머리글(Header), 바닥글(Footer), 양식 필드(Form Field)와 같은 구조적 구성요소(Structural Component)를 식별함으로써 텍스트 탐지를 확장한다. 평가는 일반적으로 범주별 정밀도(Category-Specific Precision), 재현율(Recall), 평균 정밀도(Average Precision), 공간적 중첩 측정값(Spatial Overlap Measurement)을 적용한다. 구조적 식별 오류(Structural Identification Error)가 읽기 순서 복원(Reading-Order Reconstruction), 정보 추출, 후속 문서 이해(Downstream Document Understanding) 과정으로 전파될 수 있기 때문에 정확한 레이아웃 분석은 필수적이다.

읽기 순서 평가(Reading-Order Evaluation)는 인식된 문서 요소(Document Element)가 의도된 논리적 순서(Logical Sequence)에 따라 배열되는지를 판단한다. 다중 열 문서(Multi-Column Document), 복잡한 양식(Complex Form), 과학 출판물(Scientific Publication), 내장된 표(Embedded Table)를 포함하는 문서는 단순한 위에서 아래로의 배열(Top-to-Bottom Arrangement)과 상당히 다른 읽기 순서를 가질 수 있다. 시퀀스 기반 편집 거리(Sequence-Based Edit Distance), 쌍별 순서 정확도(Pairwise Ordering Accuracy), 순위 상관 측정값(Rank Correlation Measurement)은 예측 문서 읽기 순서의 일관성을 설명할 수 있다.

핵심 정보 추출(Key Information Extraction, KIE)은 문서 내의 특정 의미론적 개체(Semantic Entity)와 이에 연관된 값(Associated Value)을 식별한다. 대표적인 예로 송장 번호(Invoice Number), 거래 날짜(Transaction Date), 고객 이름(Customer Name), 제품 수량(Product Quantity), 총 결제 금액(Total Payment Amount)이 포함된다. 평가는 일반적으로 정밀도, 재현율, F1 점수를 사용하여 예측 개체(Predicted Entity)와 어노테이션된 참조 개체(Annotated Reference Entity)를 비교하며, 개체 범주(Entity Category), 텍스트 값(Textual Value), 공간적 대응 관계(Spatial Correspondence)에 대한 명시적인 기준을 적용한다.

개체 수준 평가(Entity-Level Evaluation)는 완전 일치(Exact Matching)와 부분 일치(Partial Matching)를 구분할 수 있다. 완전 일치는 전체 예측 개체 값(Predicted Entity Value)이 참조 값에 대응할 것을 요구하는 반면, 부분 일치는 문자 중첩(Character Overlap), 토큰 중첩(Token Overlap), 정규화 편집 유사도(Normalized Edit Similarity)를 기반으로 부분 점수를 부여할 수 있다. 금액(Monetary Amount) 또는 고유 식별자(Unique Identifier)와 관련된 필드에서는 부분적인 정확성(Partial Correctness)이 충분하지 않을 수 있으므로 선택된 매칭 정책(Matching Policy)은 실제 운영 요구사항(Operational Requirement)을 반영해야 한다.

마이크로 평균 F1 점수(Micro-Averaged F1-Score)와 매크로 평균 F1 점수(Macro-Averaged F1-Score)는 문서 정보 추출 성능(Document Information Extraction Performance)에 대한 상호 보완적인 관점을 제공한다. 마이크로 평균(Micro Averaging)은 최종 점수를 계산하기 전에 평가되는 모든 개체 범주의 참 양성(True Positive), 거짓 양성(False Positive), 거짓 음성(False Negative)을 통합한다. 매크로 평균(Macro Averaging)은 범주별 F1 점수(Category-Specific F1-Score)를 계산하고 각각의 평가 대상 범주에 동일한 중요도를 부여함으로써 드물게 나타나는 문서 필드(Infrequently Occurring Document Field)와 관련된 취약점을 식별하는 데 도움이 된다.

문서 이해(Document Understanding)는 고립된 텍스트 값(Isolated Text Value)을 인식하는 것뿐만 아니라 추출된 개체(Extracted Entity) 사이의 관계를 식별해야 하는 경우가 많다. 키-값 연관 평가(Key-Value Association Evaluation)는 필드 레이블(Field Label)이 이에 대응하는 값과 올바르게 연결되는지를 판단한다. 관계 수준 정밀도(Relationship-Level Precision), 재현율, F1 점수는 이러한 의미론적 연결(Semantic Connection)의 정확도를 측정하며, 이는 양식(Form), 송장(Invoice), 구매 주문서(Purchase Order), 기타 구조화된 비즈니스 문서(Structured Business Document)를 복원하는 데 필수적이다.

표 인식(Table Recognition)은 정확한 텍스트 전사만으로는 정확한 표 복원(Table Reconstruction)을 보장할 수 없기 때문에 추가적인 평가 요구사항을 발생시킨다. 신뢰성 있는 시스템은 행(Row), 열(Column), 개별 셀(Individual Cell), 병합된 셀(Merged Cell), 그리고 이들의 구조적 관계(Structural Relationship)를 식별해야 한다. 따라서 표 평가(Table Evaluation)는 텍스트 인식 정확도와 잘못된 셀 할당(Incorrect Cell Assignment), 누락된 행(Missing Row), 부정확한 셀 확장 관계(Inaccurate Spanning Relationship)를 탐지할 수 있는 구조적 유사도 측정값(Structural Similarity Measurement)을 결합한다.

트리 편집 거리 기반 유사도(Tree Edit Distance-based Similarity, TEDS)는 예측 표와 참조 표를 계층적 트리 구조(Hierarchical Tree Structure)로 표현함으로써 표 복원 성능을 평가한다. 하나의 트리를 다른 트리로 변환하는 데 필요한 정규화된 편집 비용(Normalized Editing Cost)을 측정한다. 구현 방식(Implementation)에 따라 비교 과정은 구조적 요소(Structural Element)와 셀 텍스트(Cell Text)를 모두 포함할 수 있으며, 이를 통해 표 구성(Table Organization)과 텍스트 내용(Textual Content)을 하나의 통합 측정값(Unified Measurement)으로 평가할 수 있다.

격자 기반 표 유사도(Grid Table Similarity, GriTS)는 표 구조(Table Structure), 셀 위치 추정(Cell Localization), 텍스트 내용에 대한 상호 보완적인 측정값을 제공한다. 계층적 트리 표현(Hierarchical Tree Representation)에만 의존하는 대신 예측 표 격자(Predicted Table Grid)와 참조 표 격자(Reference Table Grid) 사이의 대응 관계를 평가한다. 이러한 측정값은 표의 위상 구조(Table Topology), 기하학적 셀 경계(Geometric Cell Boundary), 개별 표 항목(Individual Table Entry)의 잘못된 전사와 관련된 오류를 구분하는 데 도움이 된다.

문서 시각 질의응답(Document Visual Question Answering)은 시스템이 문서 내용을 해석하고 자연어 질문(Natural Language Question)에 대해 올바른 답변을 생성할 수 있는지를 평가한다. 일반적인 평가 지표에는 완전 일치 정확도(Exact Match Accuracy)와 평균 정규화 레벤슈타인 유사도(Average Normalized Levenshtein Similarity, ANLS)가 포함된다. ANLS는 충분히 유사한 텍스트 답변에 유사도 기반 점수(Similarity-Based Credit)를 부여하는 반면, 지정된 정규화 편집 거리 임계값(Normalized Editing-Distance Threshold)을 초과하는 예측 결과에는 0점을 부여한다.

생성형 문서 인공지능 시스템(Generative Document AI System)은 출력 결과에 원본 문서(Source Document)가 뒷받침하지 않는 의미론적으로 그럴듯한 정보(Semantically Plausible Information)가 포함될 수 있기 때문에 추가적인 문제를 발생시킨다. 따라서 평가는 사실적 일관성(Factual Consistency), 추출 완전성(Extraction Completeness), 근거 없는 콘텐츠 생성(Unsupported Content Generation), 요구되는 출력 스키마(Output Schema)에 대한 준수 여부를 측정해야 한다. 높은 텍스트 유사도만으로는 생성된 문서 해석(Generated Document Interpretation)이 기반 시각적 근거(Underlying Visual Evidence)에 충실하다는 것을 보장할 수 없다.

신뢰도 보정(Confidence Calibration)은 OCR 및 문서 인공지능 시스템이 자동화된 비즈니스 워크플로(Automated Business Workflow) 내에서 동작하는 경우 특히 중요하다. 예측 신뢰도 점수(Predicted Confidence Score)는 올바른 인식 또는 추출이 이루어질 실제 확률(Actual Probability)에 대응해야 한다. 보정 지표(Calibration Metric), 신뢰도 기반 정밀도-재현율 분석(Confidence-Based Precision-Recall Analysis), 선택적 예측 측정값(Selective Prediction Measurement)은 불확실한 결과를 언제 거부하거나 검증 대상으로 표시하거나 인간 검토자(Human Reviewer)에게 전달해야 하는지를 결정하는 데 도움이 된다.

산업용 OCR 응용 분야(Industrial OCR Application)는 제품 식별(Product Identification), 장비 레이블(Equipment Label), 제조 기록(Manufacturing Record), 구성요소 추적성(Component Traceability)을 포함하는 경우가 많다. 평가는 조명(Illumination), 표면 반사율(Surface Reflectivity), 움직임 흐림(Motion Blur), 인쇄 품질(Printing Quality), 관측 각도(Viewing Angle), 문자 열화(Character Degradation)의 변화를 고려해야 한다. 실제 운영 측정값(Operational Measurement)은 중요 필드 정확도(Critical-Field Accuracy), 잘못된 승인율(Incorrect Acceptance Rate), 수동 검증 요구사항(Manual Verification Requirement), 처리 지연시간(Processing Latency), 변화하는 환경 조건에서의 인식 신뢰성(Recognition Reliability)을 추가적으로 포함해야 한다.

신뢰성 있는 OCR 및 문서 인공지능 벤치마킹(Reliable OCR and Document AI Benchmarking)은 일관된 실제 정답 어노테이션(Ground-Truth Annotation), 텍스트 정규화, 토큰화, 공간적 매칭(Spatial Matching), 구조적 표현(Structural Representation), 집계 규칙(Aggregation Convention)을 요구한다. CER과 WER은 전사 오류(Transcription Error)를 설명하는 반면, 탐지 F1(Detection F1), 개체 수준 F1(Entity-Level F1), 완전 일치 정확도(Exact Match Accuracy), TEDS, GriTS, ANLS는 문서 이해의 상호 보완적인 측면을 평가한다. 이러한 지표의 체계적인 적용은 재현 가능한 벤치마킹(Reproducible Benchmarking), 상세한 실패 분석(Detailed Failure Analysis), 신뢰성 있는 문서 자동화(Dependable Document Automation)를 지원한다.

## 04.11 Industrial Vision Evaluation

![](images/image12.png){width="7.268055555555556in" height="7.268055555555556in"}

산업용 비전 평가(Industrial Vision Evaluation)는 컴퓨터 비전 시스템(Computer Vision System)이 실제 산업 운영 조건(Industrial Operating Condition)에서 검사(Inspection), 식별(Identification), 측정(Measurement), 모니터링(Monitoring) 작업을 신뢰성 있게 수행할 수 있는지를 판단하는 데 초점을 맞춘다. 범용 컴퓨터 비전 벤치마킹(General-Purpose Computer Vision Benchmarking)과 달리 산업용 평가는 제조 허용 오차(Manufacturing Tolerance), 생산 처리량(Production Throughput), 결함 심각도(Defect Severity), 환경 변동성(Environmental Variability), 운영 신뢰성(Operational Reliability), 잘못된 예측으로 인한 경제적 결과(Economic Consequence)를 고려해야 한다.

산업용 비전 시스템(Industrial Vision System)은 일반적으로 표면 결함 탐지(Surface Defect Detection), 치수 검사(Dimensional Inspection), 조립 검증(Assembly Verification), 제품 분류(Product Classification), 광학 문자 인식(Optical Character Recognition, OCR), 로봇 유도(Robotic Guidance)에 적용된다. 오류의 운영상 의미가 작업에 따라 달라지기 때문에 각각의 응용 분야는 서로 다른 평가 기준(Evaluation Criterion)을 요구한다. 누락된 표면 결함(Missed Surface Defect), 잘못된 치수 측정(Incorrect Dimensional Measurement), 부정확한 로봇 위치 결정 결과(Robotic Positioning Result)는 상당히 다른 결과를 초래할 수 있다.

분류 기반 산업용 검사(Classification-Based Industrial Inspection)는 일반적으로 불량 제품(Defective Product)과 양품(Acceptable Product)을 구분한다. 불량 제품을 양성 클래스(Positive Class)로 지정하는 경우 참 양성(True Positive, TP)은 올바르게 식별된 불량 제품을 나타내고, 참 음성(True Negative, TN)은 올바르게 승인된 양품을 나타낸다. 거짓 양성(False Positive, FP)은 불량품으로 잘못 분류된 양품에 해당하는 반면, 거짓 음성(False Negative, FN)은 양품으로 잘못 분류된 불량 제품을 나타낸다.

오수락률(False Acceptance Rate, FAR)은 검사 시스템(Inspection System)에 의해 잘못 승인된 불량 제품의 비율을 측정한다. 불량 제품을 양성 클래스로 구성하는 규칙에 따르면 FAR = FN / (TP + FN)으로 계산된다. 이러한 측정값은 거짓 음성률(False Negative Rate)에 해당하며, 탐지되지 않은 결함(Undetected Defect)이 제품 기능(Product Functionality), 고객 만족도(Customer Satisfaction), 운영 안전성(Operational Safety)을 저해할 수 있는 경우 특히 중요하다.

오거부율(False Rejection Rate, FRR)은 검사 시스템에 의해 잘못 거부된 양품의 비율을 측정한다. 동일한 분류 규칙(Classification Convention)에 따르면 FRR = FP / (TN + FP)로 계산된다. 과도한 오거부(False Rejection)는 불필요한 재검사(Reinspection), 자재 낭비(Material Waste), 생산 중단(Production Interruption), 제조 비용(Manufacturing Cost)을 증가시킨다. 따라서 산업용 평가는 결함 탐지 신뢰성(Defect Detection Reliability)과 불필요한 제품 거부(Unnecessary Product Rejection) 사이의 균형을 유지해야 한다.

100개의 불량 제품을 포함하는 10,000개의 제품을 평가하는 검사 시스템을 고려해 보자. 시스템이 95개의 불량 제품을 올바르게 탐지하면서 198개의 양품을 잘못 거부하는 경우 오수락률은 5%이고 오거부율은 2%이다. 전체 분류 정확도(Overall Classification Accuracy)가 97.97%에 도달하더라도 탐지되지 않은 5개의 불량 제품은 상당한 운영 위험(Operational Risk)을 초래할 수 있다.

결함 재현율(Defect Recall)은 결함 탐지 민감도(Defect Detection Sensitivity)라고도 하며, 실제 불량 제품 중 검사 시스템에 의해 성공적으로 식별된 제품의 비율을 측정한다. 높은 결함 재현율은 안전에 중요한 제조 응용 분야(Safety-Critical Manufacturing Application)에서 특히 중요하다. 결함 정밀도(Defect Precision)는 거부된 제품 중 실제로 불량인 제품의 비율을 측정하며, 거부 결정(Rejection Decision)의 신뢰성과 이에 수반되는 검증 작업량(Verification Workload)에 대한 상호 보완적인 정보를 제공한다.

클래스 불균형(Class Imbalance)은 불량 제품이 전체 생산량에서 매우 작은 비율만을 차지하는 경우가 많기 때문에 산업용 비전 평가에서 근본적인 문제를 나타낸다. 모든 제품을 양품으로 분류하는 모델은 실질적인 결함 탐지 능력(Defect Detection Capability)을 제공하지 못하면서도 매우 높은 전체 정확도를 달성할 수 있다. 정밀도-재현율 분석(Precision-Recall Analysis), 결함별 재현율(Defect-Specific Recall), 균형 정확도(Balanced Accuracy), 클래스별 오류율(Class-Specific Error Rate)은 이러한 조건에서 더욱 유용한 측정값을 제공한다.

모든 제조 결함(Manufacturing Defect)이 동일한 결과를 초래하는 것은 아니므로 결함 심각도(Defect Severity)도 산업용 평가에 포함되어야 한다. 외관상 결함(Cosmetic Imperfection)은 상대적으로 제한적인 운영 영향을 미칠 수 있는 반면, 구조적 균열(Structural Crack), 누락된 구성요소(Missing Component), 전기적 연결 실패(Electrical Connection Failure), 잘못된 조립(Incorrect Assembly)은 상당한 위험을 초래할 수 있다. 심각도별 평가(Severity-Specific Evaluation)는 서로 다른 결함 범주(Defect Category)의 기능적 중요도(Functional Importance)에 따라 검사 성능을 평가할 수 있도록 한다.

객체 탐지 지표(Object Detection Metric)는 산업용 검사에서 개별 제품 내의 여러 결함을 식별하고 위치를 추정해야 하는 경우 유용하다. 교집합 대 합집합 비율(Intersection over Union, IoU), 평균 정밀도(Average Precision, AP), 평균 평균 정밀도(mean Average Precision, mAP)는 예측 결함 영역(Predicted Defect Region)과 어노테이션된 참조 영역(Annotated Reference Region) 사이의 대응 관계를 측정한다. 그러나 기존 탐지 지표는 응용 분야별 위치 추정 허용 오차(Application-Specific Localization Tolerance)와 결함 수준 탐지 요구사항(Defect-Level Detection Requirement)으로 보완되어야 한다.

소형 결함 탐지(Small Defect Detection)는 긁힘(Scratch), 균열(Crack), 미세 구멍(Pinhole), 미세 오염(Microscopic Contamination)이 고해상도 산업용 이미지(High-Resolution Industrial Image) 내에서 몇 개의 픽셀만을 차지할 수 있기 때문에 특별한 어려움을 나타낸다. 작은 위치 추정 오류(Minor Localization Error)도 이러한 결함의 교집합 대 합집합 비율을 상당히 감소시킬 수 있다. 결함 크기 범주(Defect Size Category)에 걸쳐 탐지 성능을 평가하면 검사 시스템이 최소 탐지 가능 크기(Minimum Detectable Size)에 가까운 결함을 신뢰성 있게 식별할 수 있는지를 판단하는 데 도움이 된다.

분할 기반 산업용 검사(Segmentation-Based Industrial Inspection)는 결함 영역에 대한 상세한 픽셀 수준 표현(Pixel-Level Representation)을 제공한다. 교집합 대 합집합 비율, 다이스 계수(Dice Coefficient), 평균 교집합 대 합집합 비율(mean Intersection over Union, mIoU), 픽셀 수준 정밀도 및 재현율(Pixel-Level Precision and Recall)은 예측 결함 마스크(Predicted Defect Mask)의 정확도를 평가한다. 이러한 측정값은 결함 면적(Defect Area), 형태(Shape), 길이(Length), 방향(Orientation), 공간적 분포(Spatial Distribution)가 제품 승인 결정(Product Acceptance Decision)이나 후속 제조 작업(Subsequent Manufacturing Operation)에 영향을 미치는 경우 특히 유용하다.

경계 정확도(Boundary Accuracy)는 산업용 검사에서 결함의 기하학적 구조(Defect Geometry)를 정밀하게 특성화해야 하는 경우 중요해진다. 분할 모델(Segmentation Model)은 높은 영역 중첩(Regional Overlap)을 달성하면서도 부정확한 결함 경계(Defect Boundary)를 생성할 수 있다. 경계 F1 점수(Boundary F1-Score), 하우스도르프 거리(Hausdorff Distance), 평균 표면 거리(Average Surface Distance)는 윤곽선 정확도(Contour Accuracy)를 평가하기 위한 상호 보완적인 측정값을 제공하며, 특히 균열 전파(Crack Propagation), 가장자리 검사(Edge Inspection), 코팅 결함(Coating Defect), 정밀 제조(Precision Manufacturing)와 관련된 응용 분야에서 유용하다.

이상 탐지(Anomaly Detection)는 대표적인 불량 제품 사례를 확보하기 어려운 산업 환경(Industrial Environment)에서 널리 사용된다. 이러한 시스템은 일반적으로 양품의 특성을 학습하고 정상적인 시각적 패턴(Normal Visual Pattern)으로부터의 편차(Deviation)를 식별한다. 평가는 이상 식별(Anomaly Identification)과 위치 추정 성능(Localization Performance)을 모두 설명하기 위해 이미지 수준 AUROC(Image-Level AUROC), 픽셀 수준 AUROC(Pixel-Level AUROC), 평균 정밀도(Average Precision), 임계값 의존적 결함 탐지 측정값(Threshold-Dependent Defect Detection Measurement)을 포함할 수 있다.

영역별 중첩(Per-Region Overlap, PRO)은 예측 이상 영역(Predicted Anomaly Region)이 개별적으로 어노테이션된 결함 영역을 얼마나 완전하게 포함하는지를 평가한다. 전역적 픽셀 수준 중첩 측정값(Global Pixel-Level Overlap Measurement)과 달리 PRO는 물리적 크기와 관계없이 각각의 독립적인 결함 영역에 동일한 중요도를 부여할 수 있다. PRO 곡선 아래 면적(Area Under the PRO Curve, AUPRO)은 지정된 픽셀 수준 거짓 양성률(Pixel-Level False Positive Rate) 범위에 걸쳐 위치 추정 성능을 종합적으로 나타낸다.

치수 검사(Dimensional Inspection)는 물리적 측정 정확도(Physical Measurement Accuracy)를 직접적으로 나타내는 평가 지표를 요구한다. 예측 치수(Predicted Dimension)에는 구성요소 길이(Component Length), 너비(Width), 두께(Thickness), 직경(Diameter), 간극 크기(Gap Size), 표면 변위(Surface Displacement), 기하학적 정렬(Geometric Alignment)이 포함될 수 있다. 평균 절대 오차(Mean Absolute Error, MAE), 평균 제곱근 오차(Root Mean Squared Error, RMSE), 최대 절대 편차(Maximum Absolute Deviation), 측정 편향(Measurement Bias)은 비전 기반 측정값(Vision-Based Measurement)과 교정된 참조 측정값(Calibrated Reference Measurement) 사이의 차이에 대한 정량적 설명을 제공한다.

허용 오차 기반 정확도(Tolerance-Based Accuracy)는 사전에 정의된 공학적 승인 한계(Engineering Acceptance Limit) 내에 포함되는 예측 측정값의 비율을 측정한다. 예를 들어, 치수 검사 시스템(Dimensional Inspection System)은 측정 오차(Measurement Error)가 ±0.05밀리미터 이내로 유지될 것을 요구할 수 있다. 이러한 허용 오차를 충족하는 측정값의 비율을 보고하면 평균 오차(Average Error)에만 의존하는 것보다 운영상 더욱 의미 있는 정보를 제공할 수 있으며, 특히 개별 측정 실패(Individual Measurement Failure)가 잘못된 제품 승인(Incorrect Product Acceptance)을 초래할 수 있는 경우 중요하다.

측정 편향(Measurement Bias)은 예측 측정값과 참조 값 사이의 체계적 차이(Systematic Difference)를 설명한다. 양의 편향(Positive Bias)은 일관된 과대 추정(Overestimation)을 나타내는 반면, 음의 편향(Negative Bias)은 일관된 과소 추정(Underestimation)을 나타낸다. 측정 반복성(Measurement Repeatability)은 동일한 조건에서 동일한 객체를 반복적으로 측정할 때 관측되는 변동(Variation)을 설명한다. 두 특성을 함께 평가하면 체계적 교정 오류(Systematic Calibration Error)와 무작위 측정 불안정성(Random Measurement Instability)을 구분하는 데 도움이 된다.

측정 시스템 분석(Measurement System Analysis, MSA)은 산업용 비전 측정 시스템(Industrial Vision Measurement System)의 신뢰성을 평가하기 위한 더욱 포괄적인 프레임워크를 제공한다. 게이지 반복성 및 재현성(Gauge Repeatability and Reproducibility, Gauge R&R)은 반복 측정(Repeated Measurement)과 변화하는 측정 조건(Changing Measurement Condition)에 관련된 측정 변동(Measurement Variation)을 평가한다. 자동화된 비전 시스템(Automated Vision System)의 경우 재현성 요인(Reproducibility Factor)에는 서로 다른 카메라(Camera), 고정 장치(Fixture), 생산 스테이션(Production Station), 작업자(Operator), 환경 구성(Environmental Configuration)이 포함될 수 있다.

카메라 보정(Camera Calibration)과 기하학적 보정(Geometric Correction)은 산업용 측정 정확도에 직접적인 영향을 미친다. 렌즈 왜곡(Lens Distortion), 잘못된 내부 매개변수(Intrinsic Parameter), 부정확한 외부 좌표 변환(Extrinsic Transformation), 불안정한 카메라 장착(Camera Mounting)은 체계적인 공간 오차(Systematic Spatial Error)를 발생시킬 수 있다. 보정 평가(Calibration Evaluation)는 재투영 오차(Reprojection Error), 참조 표적 측정 정확도(Reference Target Measurement Accuracy), 시야각 영역(Field of View) 전체에서의 공간적 일관성(Spatial Consistency)을 포함할 수 있다. 낮은 재투영 오차만으로는 정확한 물리적 측정을 보장할 수 없다.

3차원 산업용 비전 시스템(Three-Dimensional Industrial Vision System)은 깊이 정확도(Depth Accuracy), 점군 품질(Point Cloud Quality), 객체 자세 추정(Object Pose Estimation), 공간적 정렬(Spatial Alignment)에 대한 추가적인 평가를 요구한다. 위치 이동 오차(Translation Error), 각도 오차(Angular Error), 깊이 평균 제곱근 오차(Depth RMSE), 기하학적 대응 측정값(Geometric Correspondence Measurement)은 이러한 시스템의 성능을 설명하는 데 도움이 된다. 비전 출력(Vision Output)이 로봇 조작(Robotic Manipulation), 정밀 조립(Precision Assembly), 구성요소 정렬(Component Alignment), 자동화된 치수 검사(Automated Dimensional Inspection)를 지원하는 경우 응용 분야별 승인 허용 오차(Application-Specific Acceptance Tolerance)가 특히 중요하다.

산업용 비전 시스템은 통제된 실험실 환경(Controlled Laboratory Environment)과 상당히 다른 조건에서 동작할 수 있으므로 환경 강건성(Environmental Robustness)은 핵심적인 요구사항이다. 조명(Illumination), 표면 반사율(Surface Reflectivity), 온도(Temperature), 진동(Vibration), 오염(Contamination), 관측 각도(Viewing Angle), 객체 방향(Object Orientation)의 변화는 예측 품질(Prediction Quality)을 저하시킬 수 있다. 따라서 평가는 대표적인 환경 조건(Representative Environmental Condition)에 걸쳐 성능을 측정하고 신뢰성 있는 시스템 운영(Reliable System Operation)의 한계 범위를 식별해야 한다.

생산 변동성(Production Variability)은 원자재(Raw Material), 제조 장비(Manufacturing Equipment), 제품 구성(Product Configuration), 공급업체(Supplier), 생산 배치(Production Batch)의 변화와 관련된 추가적인 문제를 발생시킨다. 평가 데이터셋(Evaluation Dataset)은 서로 다른 생산 기간(Production Period)과 운영 조건으로부터 획득한 대표 샘플(Representative Sample)을 포함해야 한다. 제품 인스턴스(Product Instance), 제조 배치(Manufacturing Batch), 데이터 획득 기간(Acquisition Period)을 기준으로 학습 데이터와 평가 데이터를 분리하면 데이터 누출(Data Leakage)과 지나치게 낙관적인 성능 추정(Overly Optimistic Performance Estimate)을 방지하는 데 도움이 된다.

실시간 처리 성능(Real-Time Processing Performance)은 산업용 비전 평가의 또 다른 필수 구성요소이다. 검사 시스템은 주어진 생산 주기(Production Cycle) 내에서 이미지 획득(Image Acquisition), 전처리(Preprocessing), 추론(Inference), 후처리(Postprocessing), 의사결정 생성(Decision Generation)을 완료해야 한다. 종단 간 지연시간(End-to-End Latency), 추론 지연시간(Inference Latency), 처리량(Throughput), 처리 기한 위반율(Deadline Violation Rate)은 전체 검사 파이프라인(Inspection Pipeline)이 운영 시간 요구사항(Operational Timing Requirement)을 충족하는지에 대한 상호 보완적인 측정값을 제공한다.

평균 지연시간(Average Latency)만으로는 생산 워크플로(Production Workflow)를 중단시키는 간헐적인 처리 지연(Occasional Processing Delay)이 감춰질 수 있다. P95 및 P99 지연시간과 같은 백분위수 기반 측정값(Percentile-Based Measurement)은 처리 시간(Processing Time)의 상위 범위를 설명한다. 지속적인 작업 부하(Sustained Workload)에서 지연시간 분포(Latency Distribution)를 평가하면 산업용 엣지 컴퓨팅 시스템(Industrial Edge Computing System)에 영향을 미칠 수 있는 연산 병목 현상(Computational Bottleneck), 메모리 한계(Memory Limitation), 통신 지연(Communication Delay), 열적 제약조건(Thermal Constraint)을 식별하는 데 도움이 된다.

시스템 가용성(System Availability)은 요구되는 운영 시간(Required Operating Time) 중 검사 시스템이 의도된 기능(Intended Function)을 수행할 수 있는 상태로 유지되는 시간의 비율을 측정한다. 산업용 평가는 카메라 장애(Camera Failure), 통신 중단(Communication Interruption), 추론 서비스 장애(Inference Service Failure), 복구 동작(Recovery Behavior)을 고려해야 한다. 평균 고장 간격(Mean Time Between Failures, MTBF), 평균 수리 시간(Mean Time to Repair, MTTR), 자동 복구 성공률(Automatic Recovery Success Rate)은 장기적인 운영 신뢰성(Long-Term Operational Reliability)에 대한 추가적인 정보를 제공한다.

신뢰도 보정(Confidence Calibration)은 예측 신뢰도 점수(Predicted Confidence Score)가 올바른 검사 결정(Correct Inspection Decision)의 확률을 정확하게 반영하는지를 판단하는 데 도움이 된다. 부적절하게 보정된 시스템(Poorly Calibrated System)은 잘못된 예측에 높은 신뢰도를 부여할 수 있으며, 이는 자동화된 제조 환경(Automated Manufacturing Environment)에서 상당한 위험을 초래한다. 보정 분석(Calibration Analysis)과 신뢰도 기반 거부 전략(Confidence-Based Rejection Strategy)은 추가적인 검사 또는 인간 검증(Human Verification)이 필요한 불확실한 사례(Uncertain Case)를 식별하는 것을 지원한다.

의사결정 임계값 최적화(Decision Threshold Optimization)는 서로 다른 검사 오류(Inspection Error)의 경제적 결과를 반영해야 한다. 단순화된 기대 검사 오류 비용(Expected Inspection Error Cost)은 C = C_FN × FN + C_FP × FP로 표현할 수 있으며, 여기서 C_FN과 C_FP는 각각 거짓 음성과 거짓 양성에 대한 비용을 나타낸다. 더욱 포괄적인 비용 모델(Cost Model)은 재작업 비용(Rework Expense), 생산 지연(Production Delay), 보증 청구(Warranty Claim), 수동 검사 비용(Manual Inspection Cost), 자재 손실(Material Loss)을 포함할 수 있다.

통계적 신뢰성(Statistical Reliability)은 산업용 검사 시스템이 매우 낮은 결함 유출률(Defect Escape Rate)을 입증해야 하는 경우 특히 중요하다. 제한된 수의 불량 샘플(Defective Sample)을 평가하는 것만으로는 매우 낮은 오류 확률(Error Probability)에서의 신뢰성 있는 성능을 입증할 수 없다. 신뢰구간(Confidence Interval), 대표성 있는 표본 추출(Representative Sampling), 반복 시험(Repeated Testing), 충분한 수의 결함별 관측값(Defect-Specific Observation)은 불확실성(Uncertainty)을 정량화하고 객관적인 근거를 갖춘 승인 결정(Defensible Acceptance Decision)을 지원하는 데 필요하다.

생산 인수 시험(Production Acceptance Testing)은 기계학습 모델(Machine Learning Model)만을 독립적으로 평가하는 것이 아니라 전체 산업용 비전 시스템을 평가해야 한다. 카메라, 조명 장치(Illumination Device), 트리거 메커니즘(Triggering Mechanism), 통신 인터페이스(Communication Interface), 엣지 컴퓨팅 하드웨어(Edge Computing Hardware), 프로그래머블 로직 컨트롤러(Programmable Logic Controller, PLC), 불량품 배출 메커니즘(Rejection Mechanism)은 신뢰성 있게 함께 동작해야 한다. 종단 간 시험(End-to-End Testing)은 올바른 시각적 예측(Visual Prediction)이 의도된 물리적 제조 동작(Physical Manufacturing Action)을 일관되게 생성하는지를 검증한다.

장기적인 산업용 비전 모니터링(Long-Term Industrial Vision Monitoring)은 제조 조건이 변화함에 따라 모델 성능이 저하될 수 있기 때문에 필요하다. 데이터 드리프트(Data Drift), 센서 열화(Sensor Degradation), 조명 변화(Illumination Change), 장비 마모(Equipment Wear), 새롭게 발생하는 결함 패턴(Emerging Defect Pattern)은 검사 신뢰성을 감소시킬 수 있다. 거부율(Rejection Rate), 신뢰도 분포(Confidence Distribution), 검증된 결함 결과(Verified Defect Outcome), 처리 지연시간(Processing Latency), 환경 조건에 대한 지속적인 모니터링(Continuous Monitoring)은 성능 저하(Performance Degradation)의 조기 식별을 지원한다.

신뢰성 있는 산업용 비전 평가(Reliable Industrial Vision Evaluation)는 궁극적으로 기존 컴퓨터 비전 지표와 제조 분야에 특화된 품질(Quality), 측정(Measurement), 시간적 요구사항(Timing Requirement), 신뢰성(Reliability), 경제적 요구사항(Economic Requirement)을 통합해야 한다. 분류 정확도(Classification Accuracy), 결함 재현율(Defect Recall), FAR, FRR, mAP, 분할 중첩(Segmentation Overlap), 치수 오차(Dimensional Error), 시스템 가용성(System Availability), 처리 지연시간(Processing Latency)은 상호 보완적인 관점을 제공한다. 이러한 지표의 체계적인 적용은 재현 가능한 검증(Reproducible Validation), 효과적인 품질 관리(Effective Quality Control), 신뢰성 있는 산업용 배포(Dependable Industrial Deployment)를 지원한다.
