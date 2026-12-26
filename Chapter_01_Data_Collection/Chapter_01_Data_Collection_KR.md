**Volume 13. Data Engineering for AI**

# 01. Data Collection

## 01.00 Data Collection Overview

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

데이터 수집(Data Collection)은 모든 인공지능(Artificial Intelligence, AI) 프로젝트의 기반이다. 이후의 모든 단계는 시스템에 들어오는 데이터에 의존하기 때문이다. 모델(Model)은 추상적인 목표만으로 학습하지 않고 관측값, 사례, 기록, 레이블(Label)에서 패턴을 학습한다. 수집된 데이터가 불완전하거나, 편향되었거나, 관련성이 낮거나, 부정확하거나, 문서화가 미흡하다면 정교한 모델도 신뢰할 수 없는 결과를 낼 수 있다. 따라서 우수한 데이터 수집은 어떤 정보가 왜 필요한지를 이해하는 데서 시작한다.

첫 번째 과제는 프로젝트 목표를 구체적인 데이터 요구사항(Data Requirements)과 연결하는 것이다. 팀은 시스템이 입력을 분류(Classification)할 것인지, 미래 값을 예측(Prediction)할 것인지, 콘텐츠를 생성(Generation)할 것인지, 객체를 식별할 것인지, 행동을 추천(Recommendation)할 것인지, 이상을 탐지(Anomaly Detection)할 것인지, 또는 사람의 의사결정을 지원할 것인지를 명확히 해야 한다. 이러한 정의는 입력에 포함되어야 할 정보, 기대되는 출력, 예측에 요구되는 속도, 그리고 배포 후 모델이 처리해야 하는 조건을 결정한다.

유용한 데이터 요구사항 설명은 목표 모집단(Target Population)과 실제 운영 환경(Operational Environment)을 식별한다. 예를 들어 의료 영상 시스템은 서로 다른 장비 유형, 기관, 연령대, 임상 조건에서 생성된 이미지를 필요로 할 수 있다. 고객 지원 시스템은 서로 다른 채널, 언어, 제품 범주, 긴급도 수준의 메시지를 필요로 할 수 있다. 운영 환경을 일찍 정의하면 데이터셋(Dataset)이 가장 편리하거나 쉽게 확보되는 사례만을 대표하는 문제를 방지할 수 있다.

데이터 수집은 관측 단위(Unit of Observation)도 정의해야 한다. 과제에 따라 하나의 레코드(Record)는 개인, 거래, 문서, 이미지, 문장, 장치 이벤트, 고객 상호작용, 제품, 시간 구간 또는 지리적 위치를 나타낼 수 있다. 명확한 관측 단위는 스키마(Schema)를 설계하고, 중복을 피하며, 레이블을 해석하고, 여러 레코드가 동일한 개체나 이벤트에 속하는지를 판단하는 데 도움을 준다.

인공지능 프로젝트는 정형 데이터(Structured Data), 반정형 데이터(Semi-structured Data), 비정형 데이터(Unstructured Data)를 수집할 수 있다. 정형 데이터에는 관계형 데이터베이스(Relational Database), 스프레드시트(Spreadsheet), 재무 시스템, 고객 관계 관리 시스템(Customer Relationship Management System), 운영 애플리케이션의 표 형식 데이터가 포함된다. 이러한 데이터 원천(Source)은 일관된 열과 정의된 레코드 유형을 갖는 경우가 많다. 일반적으로 검증과 조회는 쉽지만, 텍스트, 이미지, 대화, 외부 데이터 원천에 있는 중요한 맥락을 누락할 수 있다.

반정형 데이터에는 JSON, XML, 애플리케이션 이벤트(Application Event), 웹 로그(Web Log), API 응답(API Response)과 같은 형식이 포함된다. 이러한 원천은 식별 가능한 필드를 가지지만 레코드, 버전 또는 서비스에 따라 달라질 수 있다. 복잡하고 변화하는 정보를 표현할 수 있기 때문에 현대 디지털 시스템에서 흔히 사용된다. 반정형 데이터 수집 파이프라인(Data Pipeline)은 예상하지 못한 필드나 결측값(Missing Value)이 이후 분석을 조용히 훼손하지 않도록 스키마 변경을 신중하게 처리해야 한다.

비정형 데이터에는 문서, 이메일, 채팅 메시지, 웹 페이지, 오디오 파일, 비디오, 이미지, 스캔된 양식, 센서 스트림(Sensor Stream)이 포함된다. 이 유형의 데이터는 기존 표에 저장하기 어려운 풍부한 정보를 담을 수 있다. 그러나 모델링(Modeling)에 적합해지기 전 추가 처리가 필요한 경우가 많다. 텍스트는 언어 감지와 정규화(Normalization)가 필요할 수 있고, 이미지는 형식 검사가 필요할 수 있으며, 오디오는 전사(Transcription) 또는 분할(Segmentation)이 필요할 수 있다.

내부 조직 원천(Internal Organizational Source)은 의도한 업무 과정을 직접 반영할 수 있으므로 데이터 수집의 첫 출발점이 되는 경우가 많다. 거래 시스템, 서비스 로그, 제품 데이터베이스, 지원 티켓, 기업 문서, 애플리케이션 텔레메트리(Application Telemetry)는 사용자, 서비스, 운영 방식이 실제로 어떻게 작동하는지 보여 주는 현실적인 사례를 제공할 수 있다. 그러나 내부에서 이용 가능하다는 사실만으로 데이터가 모델 학습에 적합해지는 것은 아니다. 접근 권한, 개인정보 보호, 소유권, 품질은 여전히 신중한 검토가 필요하다.

내부 기록이 제한적이거나 충분한 변이를 제공하지 못할 때는 외부 데이터(External Data)가 내부 원천을 보완할 수 있다. 공개 데이터셋(Public Dataset), 파트너 데이터, 라이선스 데이터베이스(Licensed Database), 정부 통계, 연구 아카이브(Research Archive), API, 허용된 웹 원천은 유용한 맥락을 제공할 수 있다. 외부 원천은 신뢰성, 라이선스 조건, 수집 방법론, 갱신 주기, 목표 과제와의 호환성을 기준으로 평가해야 한다. 규모가 커 보이는 원천도 그 모집단이 실제 운영 환경과 다르면 부적합할 수 있다.

API는 온라인 서비스와 소프트웨어 플랫폼에서 데이터를 수집하는 일반적인 방법이다. API는 수동 다운로드의 필요성을 줄이면서 현재 또는 과거 정보에 대한 정형화된 접근을 제공할 수 있다. API 기반 수집(API-based Collection)은 인증(Authentication), 권한 부여(Authorization), 요청 제한(Rate Limit), 페이지 나누기(Pagination), 재시도 동작(Retry Behavior), 요청 실패, 버전 변경, 응답 검증(Response Validation)을 고려해야 한다. 데이터는 나중에 추적할 수 있도록 각 응답을 언제, 어떤 방식으로 획득했는지 기록해야 한다.

웹 데이터 수집(Web Data Collection)은 공개 정보, 제품 카탈로그(Product Catalog), 뉴스, 연구 콘텐츠 또는 법적으로 접근 가능한 기타 자원에 유용할 수 있다. 그러나 웹 콘텐츠는 자주 변하고, 중복, 오해를 부르는 자료, 광고, 추출 오류, 불명확한 소유권 조건을 포함할 수 있다. 책임 있는 작업 흐름(Workflow)은 허용된 원천을 정의하고, 적용 가능한 접근 규칙을 존중하며, 콘텐츠 품질을 확인하고, 원천 메타데이터(Source Metadata)를 저장한다. 공개적으로 보인다는 사실이 제한 없는 학습 권한을 자동으로 부여한다고 가정해서는 안 된다.

센서, 사물인터넷(Internet of Things, IoT) 장치, 모바일 애플리케이션, 산업 장비, 모니터링 시스템은 데이터를 지속적으로 생성한다. 이러한 원천은 온도, 움직임, 위치, 네트워크 상태, 기계 상태, 에너지 소비, 카메라 출력 또는 생체 신호(Biometric Signal)를 수집할 수 있다. 스트리밍 데이터(Streaming Data)는 실시간 애플리케이션에 가치가 높지만, 시간 동기화(Time Synchronization), 장치 보정(Device Calibration), 누락 이벤트, 전송 중단, 저장 용량, 비정상 측정값의 신속한 탐지와 관련된 과제를 만든다.

기저 환경이 시간에 따라 변할 경우 데이터 최신성(Data Freshness)은 중요한 요구사항이다. 사기 탐지(Fraud Detection), 재고 예측(Inventory Forecasting), 교통량 추정(Traffic Estimation), 사용자 선호도, 시스템 모니터링을 위한 모델은 유용성을 유지하기 위해 최신 데이터를 필요로 할 수 있다. 오래된 기록도 과거의 패턴을 제공할 수 있지만 현재 행동을 더 이상 반영하지 못할 수 있다. 수집 전략은 데이터를 얼마나 자주 갱신할지, 늦게 도착하는 데이터를 어떻게 처리할지, 원천 시스템의 변화를 어떻게 감지할지를 정의해야 한다.

데이터 품질(Data Quality)은 모델 학습까지 미루지 말고 수집 시점에 평가해야 한다. 기본 검사는 예상된 파일, 테이블, 필드, 이벤트, 데이터 규모가 도착했는지 확인할 수 있다. 추가 검사는 결측값, 잘못된 형식, 중복 레코드, 불가능한 값, 손상된 파일, 일관되지 않은 타임스탬프(Timestamp), 예상 밖의 범주를 식별할 수 있다. 이러한 통제가 모든 품질 문제를 해결하지는 않지만, 파이프라인 전체로 확산될 수 있는 문제에 대한 조기 경보 체계를 제공한다.

완전성(Completeness)은 필요한 레코드와 필드가 존재하는지를 의미한다. 데이터셋은 수백만 행을 포함하더라도 핵심 범주, 위치, 기간 또는 사용자 집단이 빠져 있다면 불완전할 수 있다. 정확성(Accuracy)은 기록된 값이 실제 사건을 올바르게 설명하는지를 다룬다. 일관성(Consistency)은 동등한 개념이 여러 시스템에서 동일한 방식으로 표현되는지를 다룬다. 적시성(Timeliness)은 정보가 의도된 용도에 충분히 최신인지를 다룬다. 이러한 차원은 실제 과제와 관련하여 정의되어야 한다.

중복 데이터(Duplicate Data)는 특히 여러 시스템이나 반복된 추출 작업에서 레코드가 유입될 때 자주 발생하는 문제다. 동일한 고객, 문서, 이벤트 또는 이미지가 서로 다른 식별자나 약간 다른 형식으로 나타날 수 있다. 중복을 인식하지 못하면 분포가 왜곡되고, 성능 추정이 부풀려지며, 학습 데이터의 정보가 검증 또는 테스트 데이터로 유출될 수 있다. 수집 작업 흐름은 가능한 경우 안정적인 식별자를 유지하고 중복 처리 규칙을 문서화해야 한다.

모든 가능한 레코드를 수집하는 일이 비현실적이거나, 비용이 많이 들거나, 불필요하거나, 개인정보 보호에 해로울 때는 표본추출(Sampling)이 필요하다. 표본추출 전략은 과제에 중요한 변이를 보존해야 한다. 무작위 표본(Random Sample)은 선택 편향(Selection Bias)을 줄일 수 있고, 층화 표본(Stratified Sample)은 희귀 클래스(Rare Class) 또는 중요한 집단의 충분한 대표성을 보장할 수 있다. 시간 기반 표본추출(Time-based Sampling)은 패턴이 시간에 따라 변할 때 필요할 수 있다. 올바른 접근 방식은 배포 시나리오와 과소대표 사례에 따른 위험에 따라 달라진다.

클래스 불균형(Class Imbalance)은 일부 목표 결과가 다른 결과보다 훨씬 자주 나타날 때 발생한다. 많은 실제 응용에서 정상 이벤트는 장애, 사기 거래, 심각한 사고 또는 희귀 질병보다 월등히 많다. 단순히 데이터를 더 수집하면 신뢰할 수 있는 학습에 필요한 소수 클래스(Minority Class)의 대표성을 개선하지 못한 채 다수 클래스(Majority Class)만 늘릴 수 있다. 팀은 수집 중 결과 분포를 점검하고, 과소대표되었지만 중요한 사례에 추가적인 표적 수집(Targeted Collection)이나 레이블링이 필요한지 고려해야 한다.

레이블(Label)은 각 사례와 연결된 바람직한 출력을 정의하므로 많은 지도학습(Supervised Learning) 과제에 필수적이다. 레이블은 제품 범주, 완료된 거래, 알려진 결함, 고객 해결 결과처럼 이미 업무 시스템에 존재할 수 있다. 또한 전문가 검토, 크라우드소싱(Crowdsourcing), 사람 주석(Human Annotation), 자동 규칙 또는 이들의 조합으로 새롭게 만들어져야 할 수도 있다. 업무상 레이블에는 지연, 오류, 일관되지 않은 해석이 포함될 수 있으므로 레이블 원천을 검토해야 한다.

레이블링 전략(Labeling Strategy)은 주석 작업이 시작되기 전에 모든 클래스나 목표 값의 의미를 정의해야 한다. 주석자(Annotator)는 명확한 지침, 사례, 경계 사례(Boundary Case), 불확실성 처리 절차를 필요로 한다. 두 검토자가 의견이 다를 때, 작업 흐름은 해당 항목을 전문가에게 상향 검토(Escalation)할지, 세 번째 주석자가 검토할지, 또는 모호한 사례로 표시할지를 명시해야 한다. 주석자 간 일치도(Inter-annotator Agreement)를 측정하면 과제 정의가 충분히 명확한지 또는 레이블 범주를 수정해야 하는지 확인할 수 있다.

사람이 개입하는 수집(Human-in-the-loop Collection)은 도메인 전문성(Domain Expertise)이 필요할 때 특히 유용하다. 의료 전문가, 엔지니어, 법률 전문가, 교육자, 안전 검토자, 숙련된 운영자는 자동화된 시스템이 신뢰성 있게 만들기 어려운 레이블을 제공할 수 있다. 이들의 시간은 귀중하므로 프로젝트는 가장 정보량이 많거나 불확실한 사례의 우선순위를 정해야 한다. 주석 도구, 검토 대기열(Review Queue), 품질 감사(Quality Audit), 피드백 체계는 불필요한 수작업을 줄이면서 일관성을 높일 수 있다.

메타데이터(Metadata)는 수집된 데이터를 이해하고 관리하는 데 필요한 맥락을 제공한다. 유용한 메타데이터에는 원천 시스템, 획득 방식, 수집 시각, 위치, 장치 유형, 언어, 파일 형식, 스키마 버전, 동의 상태, 라이선스 조건, 소유자, 처리 이력이 포함될 수 있다. 메타데이터가 없으면 인력이나 시스템이 바뀐 뒤 데이터를 해석하기 어려워질 수 있다. 우수한 메타데이터는 감사(Audit), 디버깅(Debugging), 데이터 버전 관리(Data Versioning), 재현 가능한 모델 개발(Reproducible Model Development)도 지원한다.

문서화(Documentation)는 데이터셋이 왜 존재하는지, 어떤 모집단을 대표하는지, 어떻게 수집되었는지, 어떤 변환(Transformation)이 적용되었는지, 사용자가 어떤 한계를 고려해야 하는지를 설명해야 한다. 알려진 공백, 잠재적 편향, 품질 제약, 민감한 속성, 공유나 재사용의 제한 사항을 식별해야 한다. 문서화는 단지 행정적 요구사항이 아니다. 엔지니어, 분석가, 검토자, 의사결정권자가 데이터를 책임 있게 사용하고 근거 없는 가정을 피할 수 있도록 하는 실용적인 도구다.

개인정보 보호(Privacy)와 보안(Security) 요구사항은 수집이 시작되기 전에 반영되어야 한다. 개인정보, 기밀 사업 정보, 금융 기록, 건강 정보, 위치 추적 정보, 민감한 의사소통 기록은 특별한 보호가 필요하다. 수집은 명시된 목적에 필요한 정보만 모으는 데이터 최소화(Data Minimization) 원칙을 따라야 한다. 접근은 권한이 있는 사람과 시스템으로 제한되어야 하며, 저장, 전송, 보존, 삭제 방식은 정보의 민감도(Sensitivity)를 반영해야 한다.

익명화(Anonymization)와 가명처리(Pseudonymization)는 개인정보 위험을 줄일 수 있지만, 자동적으로 안전을 보장하는 수단으로 여겨서는 안 된다. 명백한 식별자를 제거하더라도 속성의 조합은 개인의 정체나 민감한 특성을 드러낼 수 있다. 팀은 재식별 위험(Re-identification Risk)을 평가하고, 불필요한 데이터 공유를 제한하며, 필요에 따라 직접 식별자를 분석 데이터셋과 분리해야 한다. 개인정보 보호는 수집 후에 추가하는 방식보다 전체 데이터 생명주기(Data Lifecycle)에 통합할 때 가장 강력하다.

윤리적 데이터 수집(Ethical Data Collection)은 공정성(Fairness), 동의(Consent), 투명성(Transparency), 잠재적 피해에 주의를 기울여야 한다. 데이터셋은 과거의 불평등, 편향된 의사결정, 기술 접근성의 불균형, 가시성이 높은 집단의 과잉 대표를 반영할 수 있다. 이러한 패턴을 검토 없이 수집하면 인공지능 시스템이 이를 재현하거나 증폭할 수 있다. 팀은 누가 대표되는지, 누가 배제되는지, 데이터가 어떻게 생성되었는지, 의도된 목적에 활용할 때 불공정하거나 해로운 결과가 생길 수 있는지를 질문해야 한다.

법적 및 계약상 의무(Legal and Contractual Obligations)는 수집의 모든 단계에 영향을 줄 수 있다. 데이터는 서비스 약관(Terms of Service), 라이선스(License), 비밀유지계약(Confidentiality Agreement), 지식재산권(Intellectual Property Right), 산업별 규정(Sector-specific Rule), 국경 간 이전 제한(Cross-border Transfer Restriction)의 적용을 받을 수 있다. 팀은 데이터 준비나 모델 학습에 많은 자원을 투입하기 전에 이러한 제약을 파악해야 한다. 가치 있는 데이터셋을 보존, 재배포, 배포 시스템에 활용할 수 없다는 사실을 나중에 발견하는 것보다 일찍 허용된 사용 범위를 확인하는 편이 훨씬 효율적이다.

데이터 수집은 일회성 활동이 아니다. 초기 데이터셋은 원래의 문제 정의가 불완전했거나, 레이블이 신뢰하기 어렵거나, 중요한 사용자 집단이 누락되었거나, 실제 환경이 예상과 다르다는 사실을 드러내는 경우가 많다. 반복적 과정(Iterative Process)은 팀이 수집 계획을 개선하고, 계측(Instrumentation)을 향상하며, 스키마를 수정하고, 추가 사례를 획득하며, 품질 검사를 갱신하도록 한다. 초기 데이터에서 배우는 것은 책임 있는 인공지능 개발의 필수 요소다.

성숙한 수집 작업 흐름은 소유권(Ownership)과 책임성(Accountability)을 확립한다. 각 원천에는 책임 소유자, 문서화된 목적, 정의된 접근 절차, 갱신과 품질에 대한 명확한 기대 기준이 있어야 한다. 데이터 규모가 갑자기 줄어들거나, 원천 스키마가 변경되거나, API가 실패하거나, 개인정보 보호 문제가 식별되었을 때 누가 대응하는지 팀은 알고 있어야 한다. 명확한 책임은 수집 과정이 불투명하고 유지하기 어려운 상태로 변하는 것을 막는다.

수집된 데이터는 이후 단계에 적합하도록 구성되어야 한다. 정제(Cleaning)는 명백한 오류를 제거하거나 수정하고, 레이블링(Labeling)은 지도학습 목표를 추가하며, 증강(Augmentation)은 유용한 변이를 확장할 수 있고, 데이터셋 설계(Dataset Design)는 적절한 학습-검증-테스트 분할(Train-Validation-Test Split)을 구성하며, 버전 관리(Versioning)는 재현성을 보존한다. 신뢰할 수 있는 수집 과정은 일관된 스키마, 원천 기록, 검증 로그(Validation Log), 통제된 저장소를 통해 이러한 활동에 안정적인 입력을 제공한다. 이러한 연속성은 신뢰할 수 있는 실험과 배포에 필요하다.

궁극적으로 데이터 수집은 현실 세계의 정보를 인공지능 준비 데이터(AI-ready Data) 자원으로 전환하는 체계적인 과정이다. 그 목적은 단순히 데이터의 양을 극대화하는 것이 아니라, 관련성 있고, 대표성이 있으며, 신뢰할 수 있고, 합법적이며, 안전하고, 충분히 문서화된 데이터를 확보하는 것이다. 기술적, 운영적, 윤리적, 거버넌스(Governance) 고려사항을 바탕으로 수집을 설계하면, 정직하게 평가하고 시간이 지나도 책임 있게 개선할 수 있는 인공지능 시스템의 견고한 기반을 만들 수 있다.

## 01.01 Data Source Types

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

데이터 원천 유형(Data Source Types)은 분석(Analytics), 머신러닝(Machine Learning), 인공지능(Artificial Intelligence, AI) 시스템을 위해 정보를 수집할 수 있는 서로 다른 출처를 설명한다. 적합한 원천을 선택하는 일은 단순한 기술적 결정이 아니다. 이는 데이터 관련성(Relevance), 품질(Quality), 비용(Cost), 갱신 주기(Update Frequency), 법적 사용 가능성(Legal Usability), 그리고 모델이 실제 환경에서 신뢰성 있게 작동할 수 있는 능력에 영향을 준다. 강력한 수집 전략(Collection Strategy)은 일반적으로 하나의 데이터셋(Dataset)에만 의존하지 않고 여러 원천 유형을 결합한다.

정형 데이터 원천(Structured Data Source)은 미리 정의된 행, 열, 필드에 정보를 저장한다. 관계형 데이터베이스(Relational Database), 스프레드시트(Spreadsheet), 전사적 자원 관리 시스템(Enterprise Resource Planning System, ERP), 고객 관계 관리 플랫폼(Customer Relationship Management Platform, CRM), 재무 시스템(Financial System), 재고 애플리케이션(Inventory Application)이 일반적인 사례다. 스키마(Schema)가 명시적이므로 정형 원천은 비교적 쉽게 조회(Query), 검증(Validation), 결합(Join), 모니터링(Monitoring)할 수 있다. 특히 예측(Prediction), 분류(Classification), 보고(Reporting), 운영 의사결정(Operational Decision-making) 과제에 유용하다.

정형 데이터의 주요 장점은 일관성(Consistency)이다. 예를 들어 거래 테이블(Transaction Table)은 날짜, 고객 식별자(Customer Identifier), 제품 코드(Product Code), 수량, 가격, 결제 상태의 필드를 정의할 수 있어 각 레코드(Record)를 해석하기 쉽다. 그러나 정형 레코드는 이벤트 이면의 전체 맥락을 포착하지 못할 수 있다. 예를 들어 고객이 지원 서비스에 문의했다는 사실은 보여 주지만, 텍스트나 대화 데이터(Text or Conversation Data)와 연결되지 않는다면 상호작용의 어조, 의도, 세부 내용을 보존하지 못할 수 있다.

반정형 데이터(Semi-structured Data)는 인식 가능한 필드와 구조를 포함하지만, 항상 엄격한 표 형식 스키마를 따르지는 않는다. JSON, XML, YAML, 애플리케이션 이벤트(Application Event), 웹 서버 로그(Web Server Log), API 응답(API Response), 메시지 큐(Message Queue)가 일반적인 사례다. 이 원천 유형은 중첩 객체(Nested Object), 선택적 필드(Optional Field), 변화하는 데이터 구조를 표현할 수 있기 때문에 클라우드 서비스(Cloud Service)와 분산 애플리케이션(Distributed Application)에서 널리 사용된다. 유연성을 제공하지만, 그 유연성은 추가적인 검증 문제를 유발한다.

반정형 원천은 형식이 예고 없이 변경될 수 있으므로 신중한 스키마 관리(Schema Management)가 필요하다. 새로운 소프트웨어 릴리스(Software Release)는 필드 이름을 변경하거나, 객체를 추가하거나, 속성(Attribute)을 제거하거나, 기존 값의 의미를 수정할 수 있다. 수집 시스템(Collection System)은 이러한 변경을 감지하고 버전 정보(Version Information)를 보존해야 한다. 스키마 모니터링(Schema Monitoring)이 없으면 이후 모델이나 대시보드(Dashboard)는 불완전하고 일관되지 않거나 잘못 해석된 데이터를 사용하면서도 계속 작동할 수 있다.

비정형 데이터(Unstructured Data)에는 미리 정의된 열에 자연스럽게 들어맞지 않는 정보가 포함된다. 문서(Document), 이메일(Email), 채팅 메시지(Chat Message), 웹 페이지(Web Page), 소셜 미디어 게시물(Social Media Post), PDF, 이미지(Image), 오디오 녹음(Audio Recording), 비디오(Video), 스캔된 양식(Scanned Form), 손글씨 메모(Handwritten Note)가 대표적인 사례다. 비정형 원천은 정형 시스템이 표현할 수 없는 풍부한 세부 정보와 인간적 맥락을 포함하는 경우가 많다. 그러나 일반적으로 모델 학습(Model Training)이나 자동 분석(Automated Analysis)을 지원하기 전에 추출(Extraction), 정제(Cleaning), 변환(Transformation), 레이블링(Labeling)이 필요하다.

텍스트 데이터(Text Data)는 가장 중요한 비정형 원천 유형 중 하나다. 고객 지원 티켓(Support Ticket), 제품 리뷰(Product Review), 뉴스 기사(News Article), 정책 문서(Policy Document), 연구 논문(Research Paper), 내부 지식 베이스(Internal Knowledge Base), 설문 응답(Survey Response), 온라인 토론(Online Discussion)에서 수집될 수 있다. 텍스트는 의견, 주제, 의도, 개체(Entity), 관계(Relationship)를 드러낼 수 있다. 사용 전에 언어 감지(Language Detection), 인코딩 검사(Encoding Check), 중복 제거(Duplicate Removal), 텍스트 정규화(Text Normalization), 분할(Segmentation), 관련성이 낮거나 민감한 콘텐츠의 필터링(Filtering)이 필요할 수 있다.

이미지와 비디오 원천(Image and Video Source)은 컴퓨터 비전(Computer Vision) 응용에 필수적이다. 이들은 모바일 장치(Mobile Device), 보안 카메라(Security Camera), 산업 검사 시스템(Industrial Inspection System), 의료 장비(Medical Equipment), 위성 플랫폼(Satellite Platform), 제품 카탈로그(Product Catalog), 사용자 업로드(User Upload)에서 발생할 수 있다. 이러한 원천은 객체 탐지(Object Detection), 이미지 분류(Image Classification), 분할(Segmentation), 시각 품질 관리(Visual Quality Control), 활동 인식(Activity Recognition)을 지원할 수 있다. 유용성은 해상도(Resolution), 조명(Lighting), 카메라 각도(Camera Angle), 압축(Compression), 주석 품질(Annotation Quality), 실제 배포 조건과의 유사성에 따라 달라진다.

오디오 데이터(Audio Data)는 콜센터(Call Center), 음성 비서(Voice Assistant), 인터뷰(Interview), 회의(Meeting), 기계(Machinery), 환경 센서(Environmental Sensor), 미디어 아카이브(Media Archive)에서 수집된다. 음성 인식(Speech Recognition), 화자 식별(Speaker Identification), 감성 분석(Sentiment Analysis), 음향 이벤트 탐지(Acoustic Event Detection), 언어 학습(Language Learning), 장비 모니터링(Equipment Monitoring)에 활용될 수 있다. 오디오 수집은 녹음 품질(Recording Quality), 샘플링 레이트(Sampling Rate), 마이크 유형(Microphone Type), 언어, 배경 소음(Background Noise), 동의(Consent)에 관한 관련 정보를 보존해야 한다. 이러한 요소는 모델이 원래 녹음 환경을 넘어 일반화(Generalization)할 수 있는지에 큰 영향을 준다.

내부 데이터 원천(Internal Data Source)은 조직 내의 사업 운영(Business Operation), 디지털 서비스(Digital Service), 직원 업무 과정(Employee Process), 고객 상호작용(Customer Interaction)을 통해 생성된다. 거래 기록(Transaction Record), 생산 로그(Production Log), 애플리케이션 이벤트, 고객 티켓(Customer Ticket), 운영 보고서(Operational Report), 제품 데이터베이스(Product Database), 웹사이트 분석(Web Analytics), 기업 문서(Enterprise Document)가 여기에 포함된다. 내부 데이터는 조직 자체의 환경을 반영하므로 관련성이 높은 경우가 많다. 그러나 과거 업무 과정의 오류, 일관되지 않은 식별자, 제한된 정보, 불완전한 시스템 도입으로 인한 공백도 포함할 수 있다.

외부 데이터 원천(External Data Source)은 조직 외부에서 획득된다. 공개 데이터셋(Public Dataset), 정부 발행 자료(Government Publication), 학술 저장소(Academic Repository), 상업 데이터 제공자(Commercial Data Provider), 파트너 조직(Partner Organization), 라이선스 데이터베이스(Licensed Database), 공개 API(Public API), 승인된 웹 콘텐츠(Authorized Web Content)가 포함될 수 있다. 외부 원천은 내부 시스템에 없는 지리적, 경제적, 인구통계학적, 과학적, 시장 또는 환경적 맥락을 추가할 수 있다. 사용 전에는 신뢰성(Reliability), 수집 방식(Collection Method), 라이선스 조건(License Condition), 데이터 연식(Data Age), 모집단 범위(Population Coverage), 의도된 과제와의 호환성(Compatibility)을 평가해야 한다.

공개 데이터 원천(Public Data Source)은 투명하고, 문서화가 잘 되어 있으며, 문제와 관련성이 있다면 가치가 높을 수 있다. 정부 기관(Government Agency)은 통계, 지도, 기상 정보, 교통 기록, 인구 조사 데이터(Census Data), 규제 보고서(Regulatory Report)를 공개할 수 있다. 학술 기관(Academic Institution)과 연구 공동체(Research Community)는 벤치마크 데이터셋(Benchmark Dataset)과 실험 결과(Experimental Result)를 배포할 수 있다. 공개적으로 이용 가능하다고 해서 검토가 필요 없어진다는 뜻은 아니다. 사용자는 갱신 일정(Update Schedule), 방법론적 한계(Methodological Limitation), 허용된 사용 범위(Permitted Use), 개인정보 보호 조건, 해당 원천이 요구되는 모집단을 대표하는지를 여전히 확인해야 한다.

상업 데이터 제공자(Commercial Data Provider)는 표준화된 형식(Standardized Format), 정의된 라이선스 조건, 지속적인 갱신을 갖춘 선별 데이터셋(Curated Dataset)을 제공할 수 있다. 이러한 데이터는 수집 노력을 줄이고 독립적으로 획득하기 어려운 정보에 접근하도록 지원할 수 있다. 그러나 상업 원천은 비용이 높을 수 있으며, 재배포(Redistribution), 파생 제품(Derivative Product), 모델 학습(Model Training), 보존(Retention)에 제한을 둘 수 있다. 팀은 데이터셋 자체뿐 아니라 모델이 배포된 뒤에도 계속 적용될 계약상 의무(Contractual Obligation)를 평가해야 한다.

API 기반 원천(API-based Source)은 소프트웨어 시스템이 통제되고 재현 가능한 방식으로 서비스에서 데이터를 검색하도록 한다. API는 금융 데이터(Financial Data), 지도(Map), 언어 자원(Language Resource), 제품 정보(Product Information), 기상 관측(Weather Observation), 소셜 콘텐츠(Social Content), 사업 기록(Business Record), 센서 측정값(Sensor Reading)을 제공할 수 있다. 신뢰할 수 있는 API 수집 작업 흐름(API Collection Workflow)은 인증(Authentication), 접근 권한(Access Permission), 요청 제한(Rate Limit), 페이지 나누기(Pagination), 응답 오류(Response Error), 재시도(Retry), 버전 변경(Version Change)을 처리한다. 또한 추적성(Traceability)을 위해 요청 시각, 원천 버전, 검색 매개변수(Retrieval Parameter)를 기록해야 한다.

웹 원천(Web Source)은 폭넓고 시의성 있는 정보를 제공할 수 있지만, 특히 신중한 거버넌스(Governance)가 필요하다. 웹 페이지는 변경되거나 사라질 수 있고, 오해를 부르는 콘텐츠를 포함하거나, 소유권 및 사용 권한이 불분명한 자료를 포함할 수 있다. 자동화된 수집은 중복, 탐색용 텍스트(Navigation Text), 광고, 깨진 추출 결과, 관련성 없는 조각을 만들어 낼 수도 있다. 책임 있는 웹 수집(Responsible Web Collection)은 승인된 도메인(Approved Domain)을 정의하고, 품질 필터(Quality Filter)를 적용하며, 적용 가능한 접근 조건(Access Condition)을 존중하고, 나중에 검증하는 데 필요한 원천 세부 정보를 보존한다.

센서와 사물인터넷 원천(Sensor and Internet of Things Source)은 물리적 환경에서 측정값을 직접 생성한다. 이들은 온도, 습도, 진동, 압력, 위치, 에너지 사용량, 움직임, 기계 상태, 교통 흐름, 대기 질 및 그 밖의 다양한 신호를 포착할 수 있다. 이러한 원천은 제조(Manufacturing), 헬스케어(Healthcare), 물류(Logistics), 스마트 시티(Smart City), 농업(Agriculture), 환경 모니터링(Environmental Monitoring)에 중요하다. 신뢰성은 장치 보정(Device Calibration), 설치 위치(Placement), 유지보수(Maintenance), 연결성(Connectivity), 시계 동기화(Clock Synchronization), 누락 또는 비정상 측정값의 탐지에 달려 있다.

이벤트 로그(Event Log)는 디지털 시스템에서 발생하는 행동의 기록이다. 로그는 사용자 로그인(User Login), 버튼 클릭(Button Click), 페이지 조회(Page View), 소프트웨어 오류(Software Error), 구매(Purchase), 장치 경고(Device Alert), 서비스 요청(Service Request), 데이터베이스 갱신(Database Update)을 포착할 수 있다. 이벤트 데이터(Event Data)는 시간에 따른 행동을 이해하고, 시스템 상태(System Health)를 모니터링하며, 이상을 탐지하고, 추천(Recommendation) 또는 예측(Forecasting) 모델을 만드는 데 유용하다. 효과적인 이벤트 수집(Event Collection)에는 안정적인 이벤트 정의(Event Definition), 타임스탬프, 세션 식별자(Session Identifier), 맥락 속성(Context Attribute), 우발적 중복을 방지하기 위한 보호 장치가 필요하다.

사람이 생성한 원천(Human-generated Source)에는 설문조사(Survey), 인터뷰(Interview), 수기 양식(Manual Form), 전문가 검토(Expert Review), 주석(Annotation), 피드백 제출(Feedback Submission), 관찰 연구(Observational Study)가 포함된다. 이러한 원천은 자동화 시스템이 과제에 필요한 정보를 직접 관찰할 수 없을 때 특히 중요하다. 사람의 입력은 의도(Intent), 판단(Judgment), 선호(Preference), 설명(Explanation), 전문 도메인 지식(Specialized Domain Knowledge)을 제공할 수 있다. 동시에 수집 설계는 모호성(Ambiguity), 응답자 부담(Respondent Burden), 일관되지 않은 해석, 질문 문구나 주석 지침에서 비롯되는 편향을 줄여야 한다.

합성 데이터(Synthetic Data)는 자연적으로 발생한 기록에서 직접 수집되는 대신 인위적으로 생성된다. 이는 시뮬레이션(Simulation), 규칙 기반 생성(Rule-based Generation), 통계적 방법(Statistical Method), 생성 모델(Generative Model)을 통해 만들어질 수 있다. 합성 원천은 개인정보 제약(Privacy Constraint), 희귀 이벤트 부족(Rare-event Shortage), 안전 문제(Safety Concern), 높은 현실 수집 비용을 해결하는 데 도움을 줄 수 있다. 그러나 합성 데이터는 가정을 물려받거나, 예상하지 못한 현실 세계의 변이를 누락하거나, 실제 조건을 정확히 대표하지 못하는 패턴을 만들 수 있으므로 신중하게 평가해야 한다.

과거 데이터(Historical Data)는 과거의 사건을 설명하며, 실시간 또는 스트리밍 데이터(Real-time or Streaming Data)는 지속적으로 또는 최소한의 지연으로 생성된다. 과거 원천은 장기 패턴(Long-term Pattern)을 발견하고, 초기 모델을 학습하며, 과거 결과를 연구하는 데 유용하다. 실시간 원천은 모니터링, 경보(Alerting), 개인화(Personalization), 동적 가격 책정(Dynamic Pricing), 사기 탐지, 운영 대응(Operational Response)에 유용하다. 많은 인공지능 시스템은 학습을 위한 과거 데이터와 시의적절한 의사결정 또는 성능 모니터링을 위한 현재 데이터를 모두 필요로 한다.

1차 데이터(Primary Data)는 특정 프로젝트나 목적을 위해 직접 수집되며, 2차 데이터(Secondary Data)는 원래 다른 목적으로 수집된 후 나중에 재사용된다. 1차 수집(Primary Collection)은 팀이 표본추출(Sampling), 정의(Definition), 동의, 품질 절차를 더 많이 통제할 수 있게 한다. 2차 데이터는 더 빠르고 저렴하게 확보할 수 있지만, 알려지지 않은 한계나 불충분한 문서화를 포함할 수 있다. 이 차이는 데이터셋의 원래 목적이 무엇을 대표하고 무엇을 포착하지 못하는지에 영향을 미칠 수 있으므로 중요하다.

데이터 원천을 선택하려면 관련성, 품질, 규모(Volume), 다양성(Diversity), 접근성(Accessibility), 비용, 최신성(Freshness), 보안, 개인정보 보호, 법적 조건, 유지보수 노력(Maintenance Effort)을 균형 있게 평가해야 한다. 가장 큰 원천이 항상 최선의 원천은 아니며, 가장 쉽게 얻을 수 있는 원천이 항상 대표성을 갖는 것도 아니다. 팀은 각 원천을 선택한 이유, 해당 원천의 한계, 갱신 방법, 발생 가능한 위험을 문서화해야 한다. 이러한 원칙은 신뢰할 수 있는 데이터 파이프라인과 책임 있는 인공지능 개발을 지원한다.

## 01.02 Structured Data Collection [w/Code]

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

정형 데이터 수집(Structured Data Collection)은 미리 정의된 필드(Field), 레코드(Record), 테이블(Table), 관계(Relationship)로 구성된 정보를 획득하는 과정이다. 일반적인 예로는 고객 기록(Customer Record), 판매 거래(Sales Transaction), 재고 수준(Inventory Level), 재무제표(Financial Statement), 직원 데이터(Employee Data), 센서 측정값(Sensor Measurement), 데이터베이스에 저장된 애플리케이션 이벤트(Application Event)가 있다. 구조가 사전에 알려져 있으므로 이러한 데이터는 많은 비정형 원천(Unstructured Source)보다 더 일관되게 조회(Query), 검증(Validation), 결합(Join), 분석(Analysis)할 수 있다.

정형 데이터의 핵심 특성은 스키마(Schema)이다. 스키마는 각 테이블이 무엇을 나타내는지, 허용되는 열(Column)은 무엇인지, 각 필드가 어떤 데이터 유형(Data Type)을 허용하는지, 어떤 값이 필수인지, 테이블들이 어떻게 연결되는지를 규정한다. 예를 들어 주문 테이블(Order Table)은 주문 식별자(Order Identifier), 고객 식별자(Customer Identifier), 제품 코드(Product Code), 수량, 주문 날짜(Order Date), 가격, 결제 상태(Payment Status)를 포함할 수 있다. 명확한 스키마는 수집된 정보를 해석하는 공통된 기준을 만든다.

관계형 데이터베이스(Relational Database)는 가장 일반적인 정형 데이터 원천(Structured Data Source) 중 하나다. 관계형 데이터베이스는 정보를 서로 연관된 테이블로 구성하고, 키(Key)를 사용하여 여러 시스템의 레코드를 연결한다. 예를 들어 고객 테이블(Customer Table)은 안정적인 고객 식별자를 통해 주문, 지원, 구독, 결제 테이블과 연결될 수 있다. 이러한 구조는 효율적인 추출(Extraction)을 지원하고 분석가가 개체(Entity), 프로세스(Process), 사업 결과(Business Outcome)를 더 완전하게 파악하도록 돕는다.

스프레드시트(Spreadsheet)는 특히 소규모 팀, 행정 업무, 임시 보고, 수작업 데이터 입력에 널리 사용되는 또 다른 정형 데이터 원천이다. 스프레드시트는 접근성이 높고 유연하지만, 많은 사람이 파일을 독립적으로 편집하면 단순함 자체가 품질 위험(Quality Risk)을 만들 수 있다. 일관되지 않은 열 이름, 병합 셀(Merged Cell), 숨겨진 행, 수동 수식, 통제되지 않은 파일 복사본은 스프레드시트 기반 수집을 대규모로 재현하기 어렵게 만들 수 있다.

기업 시스템(Enterprise System)은 일상적인 운영 과정에서 가치 있는 정형 레코드를 생성하는 경우가 많다. 전사적 자원 관리 시스템(Enterprise Resource Planning System, ERP), 고객 관계 관리 플랫폼(Customer Relationship Management Platform, CRM), 판매 시점 관리 시스템(Point-of-Sale System), 회계 애플리케이션(Accounting Application), 인사 시스템(Human Resource System), 재고 관리 플랫폼(Inventory Platform)은 사업 활동에 대한 표준화된 데이터를 기록한다. 이러한 기록은 조직 내부의 실제 프로세스, 의사결정, 거래, 결과를 반영하기 때문에 운영형 인공지능 활용 사례(Operational AI Use Case)에 매우 관련성이 높을 수 있다.

수집을 시작하기 전에 팀은 데이터가 지원해야 하는 분석 또는 머신러닝(Machine Learning) 목표를 정의해야 한다. 예를 들어 예측 모델(Prediction Model)은 결과가 발생하기 전에 이용 가능했던 과거 특성(Historical Feature)을 필요로 할 수 있다. 분류 모델(Classification Model)은 신뢰할 수 있는 목표 레이블(Target Label)과 각 클래스(Class)를 대표하는 사례를 필요로 할 수 있다. 명확한 목표가 없으면 팀은 이용 가능한 데이터를 대량으로 추출한 후, 그것이 의도된 의사결정에 관련성이 없거나 불완전하거나 부적합하다는 사실을 나중에 발견할 수 있다.

원천 탐색(Source Discovery)은 중요한 초기 활동이다. 팀은 필요한 각 필드가 어디에 저장되는지, 시스템의 소유자가 누구인지, 레코드가 얼마나 자주 갱신되는지, 제안된 목적을 위해 데이터를 법적으로 접근할 수 있는지를 파악해야 한다. 유사한 사업 개념(Business Concept)은 서로 다른 정의를 가진 여러 시스템에 존재할 수 있다. 한 플랫폼의 고객 상태 필드(Customer Status Field)는 이름이 동일해 보여도 다른 플랫폼의 고객 상태 필드와 같은 의미를 지니지 않을 수 있다.

데이터 추출(Data Extraction)은 일반적으로 SQL 쿼리(Query), 예약된 내보내기(Scheduled Export), 데이터베이스 커넥터(Database Connector), 변경 데이터 캡처(Change Data Capture) 프로세스, 또는 응용 프로그래밍 인터페이스(Application Programming Interface, API)를 사용한다. 선택한 방식은 원천 시스템과 예상 갱신 주기에 적합해야 한다. 탐색적 프로젝트(Exploratory Project)에는 일회성 과거 데이터 추출만으로 충분할 수 있지만, 운영 모델(Production Model)은 정기적인 증분 수집(Incremental Collection)을 요구할 수 있다. 이후 데이터셋을 일관되게 재구축하거나 감사(Audit)할 수 있도록 추출 로직(Extraction Logic)을 보존해야 한다.

수집 쿼리(Collection Query)는 정의된 목적에 필요한 필드와 레코드만 가져와야 한다. 이 원칙은 불필요한 저장을 줄이고, 개인정보 노출(Privacy Exposure)을 낮추며, 처리 효율성(Processing Efficiency)을 높이고, 데이터셋을 더 쉽게 이해하도록 한다. 사용 가능한 모든 열을 추출하는 방식은 편리해 보일 수 있지만, 민감한 정보, 중복 속성(Duplicate Attribute), 문서화가 미흡한 필드, 실제 운영 환경에서 모델을 사용할 때 이용할 수 없는 변수를 포함시킬 수 있다.

정형 데이터 수집에서는 시간(Time)이 특히 중요하다. 모든 레코드는 생성된 시점, 갱신된 시점, 효력이 발생한 시점, 또는 관측된 시점을 기준으로 해석해야 한다. 이벤트를 예측하기 위한 특성은 해당 이벤트 이후에 기록된 정보가 아니라, 이벤트 이전에 알 수 있었던 정보를 반영해야 한다. 시간을 올바르게 관리하지 못하면 모델이 정답에 관한 정보를 간접적으로 받은 상태에서 테스트되므로 높은 정확도를 보이는 데이터 누출(Data Leakage)이 발생할 수 있다.

식별자(Identifier)는 레코드 매칭(Record Matching), 중복 탐지(Duplicate Detection), 관계 분석(Relationship Analysis)을 지원하므로 신중하게 수집해야 한다. 기본 키(Primary Key)는 테이블 내의 레코드를 고유하게 식별하고, 외래 키(Foreign Key)는 관련 테이블을 연결한다. 그러나 식별자는 시간이 지나며 바뀌거나 재사용될 수 있고, 시스템마다 다를 수 있다. 팀은 식별자 규칙을 문서화하고, 필요에 따라 원천 키(Source Key)를 보존하며, 단순한 이름, 이메일 주소, 계정 번호가 항상 안정적인 개체를 나타낸다고 가정하지 않아야 한다.

데이터 유형 검증(Data Type Validation)은 기본적이지만 필수적인 수집 통제(Collection Control)다. 날짜는 텍스트 문자열이 아니라 날짜로 인식되어야 하고, 숫자 값은 일관된 단위(Unit)와 소수점 표기 규칙(Decimal Convention)을 사용해야 하며, 범주형 필드(Categorical Field)는 허용된 값을 기준으로 확인해야 한다. 예를 들어 "1,000", "1000", "one thousand"으로 저장된 수량은 같은 개념을 의미할 수 있지만, 표준화(Standardization) 없이는 신뢰성 있게 분석할 수 없다. 조기 검증(Early Validation)은 피할 수 있는 오류가 이후 단계로 확산되는 것을 방지한다.

완전성 검사(Completeness Check)는 예상된 레코드와 필드가 수집되었는지를 판단하는 데 도움을 준다. 레코드 수가 비정상적으로 적은 일일 거래 데이터 피드(Daily Transaction Feed)는 추출 실패, 원천 시스템 중단, 사업 운영 중단을 나타낼 수 있다. 특정 필드가 갑자기 대부분 비어 있다면 시스템 변경 또는 데이터 입력 과정의 문제를 반영할 수 있다. 레코드 수, 널 비율(Null Rate), 날짜 범위(Date Range), 범주 분포(Category Distribution)를 모니터링하면 수집 문제를 조기에 발견할 수 있다.

일관성 검사(Consistency Check)는 테이블, 시스템, 기간에 걸친 정보를 비교한다. 예를 들어 주문 총액(Order Total)은 주문 품목(Line Item)의 합계와 일치해야 하고, 결제 상태는 기록된 결제 활동과 부합해야 하며, 제품 코드는 제품 참조 테이블(Product Reference Table)에 존재해야 한다. 불일치가 항상 데이터를 사용할 수 없다는 뜻은 아니지만, 모델링이나 자동화된 의사결정에 데이터를 활용하기 전에 이를 식별하고, 측정하고, 문서화해야 한다.

중복 레코드(Duplicate Record)는 정형 원천에서 흔히 발생하는 문제다. 중복은 반복 업로드(Repeated Upload), 시스템 이전(System Migration), 재시도 작업(Retry Operation), 지연된 동기화(Delayed Synchronization), 불완전한 매칭 규칙(Incomplete Matching Rule)으로 인해 발생할 수 있다. 중복 거래는 매출 분석을 왜곡할 수 있으며, 중복 고객 레코드는 사용자 수를 과대평가하거나 상충하는 모델 특성(Model Feature)을 유발할 수 있다. 수집 작업 흐름(Collection Workflow)은 중복 식별 방법, 레코드 제거 또는 보존 여부, 원래 원천 이력(Source History)의 보존 방법을 정의해야 한다.

결측값(Missing Value)은 자동 삭제가 아니라 해석이 필요하다. 비어 있는 필드는 정보가 알려지지 않았음을 의미할 수도 있고, 해당 사항이 없음을 뜻할 수도 있으며, 수집되지 않았거나, 의도적으로 제공되지 않았거나, 전송 과정에서 손실되었음을 뜻할 수도 있다. 이러한 의미는 분석과 모델링에 서로 다른 영향을 미친다. 수집 문서화(Collection Documentation)는 가능한 경우 이러한 상태를 구분해야 한다. 모든 결측값을 같은 것으로 취급하면 프로세스상의 약점을 가리고 결과 데이터셋에 오해를 부르는 패턴을 만들 수 있다.

참조 데이터(Reference Data)는 반복적으로 사용되는 사업 개념에 대한 통제된 정의를 제공한다. 예로는 제품 카탈로그(Product Catalog), 위치 코드(Location Code), 통화 테이블(Currency Table), 부서 목록(Department List), 고객 세그먼트(Customer Segment), 상태 사전(Status Dictionary)이 있다. 코드화된 값을 이해하고 일관되게 해석하려면 거래 기록과 함께 참조 데이터를 수집하는 것이 중요하다. 관련 조회 테이블(Lookup Table)이 없다면 "A17", "R2", "XQ"와 같은 값을 포함한 필드는 분석적 가치가 거의 없을 수 있다.

정형 레코드가 시간에 따라 변할 경우에는 과거 스냅샷(Historical Snapshot)이 필요한 경우가 많다. 현재의 고객 테이블은 최신 주소, 세그먼트, 계정 상태만 보여 줄 수 있지만, 과거 모델(Historical Model)은 특정 과거 시점에 해당 값들이 무엇이었는지를 알아야 할 수 있다. 스냅샷 수집(Snapshot Collection)은 선택된 시점의 데이터 상태를 보존한다. 이는 예측(Forecasting), 고객 행동 분석(Customer Behavior Analysis), 규정 준수 보고(Compliance Reporting), 과거 의사결정과 관련된 조사(Investigation)에 특히 중요하다.

증분 수집(Incremental Collection)은 전체 원천 데이터베이스를 반복적으로 추출하는 것보다 대체로 효율적이다. 증분 수집은 타임스탬프, 순번(Sequence Number), 이벤트 로그(Event Log), 변경 데이터 캡처 메커니즘을 기반으로 새로 생성되거나 변경된 레코드를 가져온다. 그러나 증분 로직(Incremental Logic)은 지연된 갱신, 수정된 과거 레코드, 삭제된 항목, 시스템 간 시계 차이를 고려해야 한다. 견고한 프로세스는 증분 적재(Incremental Load)가 원천과 계속 일치하는지 확인하기 위한 대사(Reconciliation) 단계를 포함한다.

데이터 품질 검사(Data Quality Check)는 가능한 한 자동화해야 한다. 수집 파이프라인(Collection Pipeline)은 스키마 적합성(Schema Conformance), 행 수(Row Count), 기본 키 고유성(Primary-key Uniqueness), 필수 필드 충족 여부(Required-field Completion), 허용 가능한 값 범위(Acceptable Value Range), 참조 무결성(Referential Integrity), 최신성 임계값(Freshness Threshold)을 검증할 수 있다. 자동화된 통제는 재현성(Repeatability)을 높이고 수동 점검에 대한 의존도를 줄인다. 또한 원천이 변경되었거나 수집된 데이터가 더 이상 기대 기준을 충족하지 않을 때 이를 파악할 수 있는 로그(Log)와 경보(Alert)를 생성해야 한다.

메타데이터(Metadata)는 책임 있는 정형 데이터 수집에 필요하다. 유용한 메타데이터에는 원천 시스템, 테이블 이름, 열 정의, 소유자, 추출 방식, 수집 시각, 갱신 일정, 접근 제한, 변환 이력(Transformation History)이 포함된다. 메타데이터는 사용자가 각 필드의 출처와 한계를 이해하도록 돕는다. 또한 서로 다른 팀이 데이터셋을 재사용하거나 시간이 지나며 수정할 때 계보(Lineage), 문제 해결(Troubleshooting), 감사 가능성(Auditability), 재현성(Reproducibility)을 지원한다.

정형 데이터에 개인정보, 기밀 정보, 규제 대상 정보가 포함되어 있다면 보안(Security)과 개인정보 보호(Privacy)를 고려해야 한다. 고객 식별자, 연락처 정보, 재무 금액, 고용 기록, 건강 정보, 위치 데이터는 제한된 접근과 특별한 처리가 필요할 수 있다. 데이터 수집은 최소 필요 접근(Minimum Necessary Access) 원칙을 따라야 한다. 이는 사용자와 시스템이 정당한 역할 또는 정의된 분석 목적에 필요한 데이터만 제공받아야 함을 의미한다.

정형 데이터에는 즉시 드러나지 않는 편향(Bias)도 포함될 수 있다. 과거 기록은 과거의 정책, 사람의 판단, 접근성 불평등, 일관되지 않은 운영 관행을 반영하는 경우가 많다. 예를 들어 승인된 신청 기록은 과거 선별 과정이 불균등했다면 자격을 갖춘 모든 신청자를 대표하지 못할 수 있다. 팀은 각 필드가 어떻게 생성되었는지, 해당 필드가 의도한 개념을 측정하는지, 또는 불완전한 과거 프로세스의 결과만 기록하는지를 이해해야 한다.

잘 관리되는 수집 프로세스(Collection Process)는 원시 원천 데이터(Raw Source Data)와 변환된 분석 데이터(Transformed Analytical Data)를 분리한다. 원시 추출 데이터(Raw Extract)는 원천에서 받은 원래의 증거를 보존하고, 변환된 데이터셋은 정제, 표준화, 결합, 파생 변수(Derived Variable), 사업 규칙(Business Rule)을 적용한다. 이러한 분리는 오류를 조사하고, 결과를 재현하며, 원래 원천의 맥락을 잃지 않고 변환 로직을 수정하기 쉽게 만든다. 또한 문서화되지 않은 변경의 위험을 낮춘다.

정형 데이터 수집은 정제, 레이블링, 특성 공학(Feature Engineering), 데이터셋 분할(Dataset Splitting), 모델 학습(Model Training), 모니터링(Monitoring), 거버넌스(Governance)와 같은 후속 활동을 지원한다. 그 가치는 수집된 행의 수뿐 아니라 데이터가 관련성 있고, 완전하며, 일관되고, 안전하며, 시의적절하고, 이해 가능한지에 달려 있다. 체계적인 접근은 운영 기록을 분석과 인공지능 개발을 위한 신뢰할 수 있는 자원으로 전환하면서, 이를 책임 있게 활용하는 데 필요한 맥락을 보존한다.

## 01.03 Text Data Collection [w/Code]

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

텍스트 데이터 수집(Text Data Collection)은 분석(Analysis), 정보 검색(Information Retrieval), 자연어 처리(Natural Language Processing, NLP), 인공지능 모델 개발(AI Model Development)을 위해 작성된 언어를 획득하는 과정이다. 텍스트에는 문서, 이메일, 고객 메시지, 지원 티켓, 보고서, 기사, 제품 리뷰, 소셜 미디어 게시물, 설문 응답, 전사문, 지식 베이스 항목이 포함될 수 있다. 텍스트의 가치는 정형 레코드(Structured Record)에 존재하지 않을 수 있는 인간의 의도, 맥락, 의견, 설명, 도메인 지식을 포착할 수 있다는 데 있다.

성공적인 텍스트 수집(Text Collection)은 의도된 과제(Task)를 명확히 정의하는 것에서 시작한다. 감성 분석(Sentiment Analysis) 시스템에는 의견과 감정 표현이 필요하고, 질의응답(Question Answering) 시스템에는 신뢰할 수 있는 질문과 답변이 필요하다. 문서 분류(Document Classification) 모델에는 각 범주(Category)를 대표하는 사례가 필요하며, 정보 추출(Information Extraction) 시스템에는 식별해야 하는 개체(Entity)와 관계(Relationship)가 포함된 텍스트가 필요하다. 목적은 어떤 원천, 언어, 형식, 메타데이터가 필요한지를 결정한다.

내부 조직 원천(Internal Organizational Source)은 실제 운영상의 요구를 반영하므로 관련성이 높은 텍스트를 제공하는 경우가 많다. 고객 지원 대화(Customer Support Conversation), 이메일 아카이브(Email Archive), 정책 문서(Policy Document), 기술 매뉴얼(Technical Manual), 사고 보고서(Incident Report), 회의록(Meeting Note), 제품 설명(Product Description), 직원 피드백(Employee Feedback)은 고객과 직원이 사용하는 언어를 보여 줄 수 있다. 그러나 내부 텍스트에는 기밀 정보, 개인정보, 일관되지 않은 용어, 불완전한 기록, 현재 운영을 더 이상 대표하지 않는 과거 프로세스가 포함될 수 있다.

외부 텍스트 원천(External Text Source)은 내부 자료가 제한적이거나 지나치게 협소할 때 범위를 확장할 수 있다. 공개 웹사이트(Public Website), 연구 출판물(Research Publication), 정부 보고서(Government Report), 뉴스 기사(News Article), 공개 저장소(Open Repository), 온라인 포럼(Online Forum), 제품 리뷰, 라이선스 콘텐츠(Licensed Content)는 추가적인 언어 패턴과 도메인 맥락을 제공할 수 있다. 각 외부 원천은 신뢰성, 주제 관련성, 소유권, 허용된 사용 범위, 갱신 주기, 모집단 범위를 기준으로 평가해야 한다. 공개적으로 보이는 텍스트라도 수집이나 모델 학습에 제한 없이 사용할 수 있다고 자동으로 가정해서는 안 된다.

텍스트는 직접 데이터베이스 추출(Direct Database Extraction), 파일 전송(File Transfer), 문서 저장소(Document Repository), API, 웹 수집 시스템(Web Collection System), 메시지 플랫폼(Message Platform), 수동 업로드(Manual Upload)를 통해 수집할 수 있다. 수집 방식은 가능한 한 원본 콘텐츠(Original Content)를 보존하고 텍스트를 어떻게 획득했는지를 기록해야 한다. 수집 시스템은 원천 식별자(Source Identifier), 검색 날짜(Retrieval Date), 문서 위치(Document Location), 파일 형식(File Format), 언어 정보(Language Information), 원천 버전(Source Version)을 포착해야 한다. 이러한 세부 정보는 콘텐츠가 변경되거나 사라지거나, 나중에 품질 및 규정 준수 관점에서 검토되어야 할 때 중요하다.

문서는 일반 텍스트(Plain Text), CSV 파일, HTML 페이지, PDF 파일, 워드 프로세서 문서(Word-processing Document), 프레젠테이션 파일(Presentation File), 스캔 기록(Scanned Record), 이메일 메시지 등 여러 형식으로 저장되는 경우가 많다. 각 형식은 서로 다른 추출 문제를 만든다. 일반 텍스트는 처리하기 간단하지만, PDF 문서는 복잡한 레이아웃, 표, 머리글, 바닥글, 인코딩 문제를 포함할 수 있다. 스캔 문서는 광학 문자 인식(Optical Character Recognition, OCR)을 요구할 수 있으며, 이 과정은 탐지하고 문서화해야 하는 인식 오류를 초래할 수 있다.

텍스트 추출(Text Extraction)은 모든 문서를 하나의 문자 블록으로 처리하는 대신 의미 있는 구조를 보존해야 한다. 제목, 표제, 문단, 표, 섹션, 작성자, 날짜, 링크, 문서 범주는 가치 있는 맥락을 제공할 수 있다. 일부 과제에서는 문장 경계(Sentence Boundary)와 대화 차례(Conversational Turn)도 중요하다. 수집 과정에서 구조가 손실되면 시스템은 주 콘텐츠와 탐색 메뉴, 서명, 면책 조항, 중복 머리글, 관련 없는 상용구 텍스트(Boilerplate Text)를 구분하기 어려울 수 있다.

텍스트에 여러 언어, 방언, 문자 체계, 혼합 언어 표현이 포함될 수 있다면 언어 식별(Language Identification)은 중요한 단계다. 수집 파이프라인(Collection Pipeline)은 문서가 목표 언어로 작성되었는지, 그리고 언어 변형(Language Variation)이 의도된 응용에 중요한지를 판단해야 한다. 하나의 언어나 격식 있는 문체에 주로 학습된 모델은 비격식 메시지, 지역 표현, 약어, 철자 변형, 같은 대화 안에서 언어를 전환하는 코드 스위칭(Code-switching) 환경에서 성능이 저하될 수 있다.

텍스트 품질(Text Quality)은 올바른 철자와 문법 이상에 달려 있다. 문서는 기술적으로 잘 구성되어 있어도 관련성이 낮거나, 오래되었거나, 중복되었거나, 불완전하거나, 오해를 유발하거나, 목표 과제와 무관한 목적으로 생성되었을 수 있다. 수집 절차(Collection Procedure)는 관련성 기준(Relevance Criterion), 허용되는 원천 유형, 최소 콘텐츠 요건, 제외 규칙(Exclusion Rule)을 정의해야 한다. 특히 전문 용어, 법률 해석, 의료 콘텐츠, 안전 문제, 민감한 사용자 의사소통이 포함되는 영역에서는 자동 검사와 사람의 검토를 결합할 수 있다.

중복 및 유사 중복 텍스트(Duplicate and Near-duplicate Text)는 웹 페이지, 이메일 스레드(Email Thread), 템플릿(Template), 배포 기사(Syndicated Article), 정책 문서, 자동 생성 보고서에서 흔히 나타난다. 반복 콘텐츠는 주제 분포(Topic Distribution)를 왜곡하고 특정 관점을 과도하게 대표하며, 유사한 사례가 학습 데이터와 테스트 데이터에 모두 나타날 경우 지나치게 낙관적인 모델 평가를 초래할 수 있다. 수집 프로세스는 완전 중복을 식별하고, 매우 유사한 문서를 그룹화할지, 제거할지, 또는 관계를 명확히 기록한 상태로 보존할지를 판단해야 한다.

메타데이터(Metadata)는 수집된 텍스트에 운영 및 이력상의 맥락을 부여한다. 유용한 메타데이터에는 원천 이름, 문서 식별자, 작성자 역할, 발행일, 수집일, 언어, 범주, 파일 유형, 라이선스, 접근 수준, 처리 상태가 포함될 수 있다. 대화 데이터(Conversation Data)의 경우 메타데이터에는 채널, 대화 차례, 응답 시간, 익명화된 참여자 식별자도 포함될 수 있다. 메타데이터는 원천을 잃지 않고 텍스트 컬렉션을 필터링하고, 비교하고, 감사하고, 갱신하고, 조사할 수 있게 한다.

텍스트에는 이름, 주소, 전화번호, 계정 정보, 건강 정보, 법적 주장, 개인적 의견, 기타 민감한 자료가 포함될 수 있으므로 개인정보 보호(Privacy Protection)가 특히 중요하다. 시스템이 명시적으로 요청하지 않더라도 자유 형식 텍스트(Free-form Text)에는 민감한 정보가 예기치 않게 나타날 수 있다. 수집 작업 흐름(Collection Workflow)은 불필요한 접근을 제한하고 적절한 보안 통제(Security Control)를 적용하며, 분석이나 학습에 텍스트를 사용하기 전에 개인정보를 제거, 마스킹(Masking), 가명처리(Pseudonymization), 제외해야 하는지를 판단해야 한다.

법적 및 윤리적 검토(Legal and Ethical Review)는 처음부터 텍스트 수집과 함께 이루어져야 한다. 저작권(Copyright), 라이선스, 계약상 제한, 비밀유지 의무, 플랫폼 규칙, 동의 요건, 데이터 보호 의무는 원천을 저장, 공유, 레이블링, 인공지능 개발에 활용할 수 있는지를 결정할 수 있다. 윤리적 검토는 수집이 사적인 발화를 노출시키는지, 공동체를 잘못 표현하는지, 해로운 고정관념을 강화하는지, 또는 콘텐츠 작성자의 합리적인 기대를 벗어나 사용되는지도 고려해야 한다.

목표가 지도학습(Supervised Learning)이라면 텍스트 레이블링(Text Labeling)이 필요할 수 있다. 레이블은 감성, 의도, 주제, 긴급도, 개체명, 문서 유형, 유해 콘텐츠, 사실 주장, 답변 품질을 식별할 수 있다. 주석 지침(Annotation Guideline)은 레이블 정의, 모호한 사례, 예시, 검토 절차를 설명해야 한다. 언어는 흔히 맥락 의존적이므로, 의사결정을 위한 합의된 기준이 없으면 서로 다른 검토자가 같은 문장을 다르게 해석할 수 있기 때문에 명확한 지침이 필수적이다.

도메인 전문성이나 미묘한 해석이 필요한 텍스트를 평가할 때는 사람 검토자(Human Reviewer)가 중요하다. 사람 검토자는 자동 필터가 놓칠 수 있는 오해를 유발하는 원천, 불명확한 언어, 주석 오류, 민감한 콘텐츠, 문화적 맥락을 식별할 수 있다. 그러나 사람 검토는 검토자가 유해한 자료에 불필요하게 노출되지 않도록 하고 판단의 일관성을 보장하도록 신중히 설계되어야 한다. 검토 프로세스(Review Process)는 의견 불일치를 문서화하고, 이를 수집 및 주석 규칙을 개선하는 데 활용해야 한다.

텍스트 컬렉션(Text Collection)은 최종 시스템이 작동할 조건을 대표해야 한다. 고객 질문을 처리하려는 모델에는 다듬어진 내부 문서만이 아니라 현실적인 고객 언어가 포함되어야 한다. 법률 연구 도구(Legal Research Tool)에는 관련 문서 유형, 관할권, 기간이 포함되어야 한다. 다국어 응용(Multilingual Application)은 목표 언어별로 충분한 사례를 수집해야 한다. 대표성(Representation)은 주제, 원천, 사용자 집단, 문체, 기간 전반에서 모니터링되어야 한다.

언어는 변화하므로 시간(Time)은 특히 중요하다. 새로운 제품, 사건, 규정, 속어, 정책, 기술 용어는 오래된 텍스트의 현재 응용 가치를 낮출 수 있다. 텍스트 수집 전략(Text Collection Strategy)은 과거 아카이브(Historical Archive)와 최근 생성 콘텐츠를 구분하고, 갱신 일정(Refresh Schedule)을 정의하며, 타임스탬프(Timestamp)를 보존해야 한다. 시간 기반 변화(Time-based Change)를 모니터링하면 모델이 오래된 언어 패턴에 의존하거나 새롭게 중요해진 개념을 놓치고 있는지를 탐지하는 데 도움이 된다.

신뢰할 수 있는 텍스트 데이터 수집 프로세스(Text Data Collection Process)는 원시 콘텐츠(Raw Content)를 정제되거나 변환된 버전과 별도로 보존한다. 원시 텍스트(Raw Text)는 최초 수집된 내용의 증거를 제공하고, 처리된 텍스트(Processed Text)는 마크업 제거, 인코딩 정규화, 문서 분할, 민감 정보 마스킹, 레이블 및 메타데이터 추가를 수행할 수 있다. 이러한 버전을 구분하면 재현성(Reproducibility), 디버깅(Debugging), 품질 검토(Quality Review), 이후 개선을 지원한다. 또한 원천 자료를 영구적으로 잃지 않고 변환 결정을 수정할 수 있게 한다.

궁극적으로 텍스트 데이터 수집은 단순히 문서나 메시지를 축적하는 일이 아니다. 이는 정의된 인공지능 목표에 적합하고, 관련성이 있으며, 이해 가능하고, 합법적이며, 안전하고, 다양성을 갖춘 언어를 모으는 통제된 과정이다. 강력한 수집 관행(Collection Practice)은 원천 평가(Source Evaluation), 추출 품질(Extraction Quality), 메타데이터 관리, 개인정보 보호, 윤리적 검토, 지속적 모니터링을 결합한다. 이러한 관행은 텍스트 정제(Text Cleaning), 레이블링, 데이터셋 설계(Dataset Design), 모델 학습(Model Training), 책임 있는 배포(Responsible Deployment)를 위한 신뢰할 수 있는 기반을 만든다.

## 01.04 Image and Video Data Collection [w/Code]

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

이미지 및 비디오 데이터 수집(Image and Video Data Collection)은 컴퓨터 비전(Computer Vision), 멀티미디어 분석(Multimedia Analysis), 로보틱스(Robotics), 검사(Inspection), 모니터링(Monitoring), 인공지능 모델 개발(AI Model Development)을 위해 시각 정보를 획득하는 과정이다. 이미지와 비디오는 정형 레코드(Structured Record)나 텍스트(Text)만으로 표현하기 어려운 객체, 장면, 움직임, 상태, 시각적 관계를 포착할 수 있다. 그 가치는 수집된 자료가 최종 시스템이 운영될 실제 환경을 얼마나 잘 반영하는지에 달려 있다.

수집 작업(Collection Effort)은 명확히 정의된 과제(Task)에서 시작되어야 한다. 이미지 분류(Image Classification)는 의미 있는 범주(Category)에 할당된 사례를 필요로 하고, 객체 탐지(Object Detection)는 식별 가능한 객체 위치(Object Location)가 표시된 이미지를 필요로 하며, 분할(Segmentation)은 세부적인 픽셀 수준 영역(Pixel-level Region)을 요구한다. 비디오 분석(Video Analysis)은 행동, 이벤트, 움직임 패턴, 추적, 시간적 변화를 다룰 수 있다. 의도된 과제는 필요한 시각 콘텐츠, 주석(Annotation), 메타데이터(Metadata), 해상도(Resolution), 길이(Duration), 다양성(Diversity)을 결정한다.

이미지 데이터(Image Data)는 모바일 장치(Mobile Device), 고정 카메라(Fixed Camera), 산업 검사 장비(Industrial Inspection Equipment), 의료 영상 시스템(Medical Imaging System), 위성(Satellite), 드론(Drone), 제품 카탈로그(Product Catalog), 사용자 업로드(User Upload), 과학 장비(Scientific Instrument), 공개 저장소(Public Repository)에서 수집될 수 있다. 비디오 데이터(Video Data)는 감시 시스템(Surveillance System), 교통 카메라(Traffic Camera), 제조 라인(Manufacturing Line), 스포츠 녹화물(Sports Recording), 교육 콘텐츠(Educational Content), 자율주행차(Autonomous Vehicle), 녹화된 고객 상호작용(Recorded Customer Interaction)에서 생성될 수 있다. 각 원천(Source)은 서로 다른 기술적, 운영적, 법적, 윤리적 제약을 가진다.

내부 조직 원천(Internal Organizational Source)은 실제 제품, 시설, 작업 흐름(Workflow), 고객, 장비를 반영하므로 관련성이 매우 높은 경우가 많다. 제조 조직(Manufacturing Organization)은 결함이 있는 제품과 결함이 없는 제품의 이미지를 수집할 수 있으며, 소매 조직(Retail Organization)은 제품 카탈로그에서 제품 이미지를 수집할 수 있다. 그러나 내부 데이터(Internal Data) 역시 불완전하거나, 지나치게 반복적이거나, 과거의 편향(Historical Bias)을 포함하거나, 개인정보 보호 및 기밀유지 의무에 따라 제한될 수 있다.

내부 데이터가 충분하지 않을 때 외부 원천(External Source)은 시각 데이터의 범위를 확장할 수 있다. 공개 데이터셋(Public Dataset), 연구 컬렉션(Research Collection), 라이선스 이미지 라이브러리(Licensed Image Library), 파트너 조직(Partner Organization), 공개 저장소(Open Repository), 승인된 웹 원천(Authorized Web Source)은 추가적인 클래스(Class), 환경(Environment), 시각 조건(Visual Condition)을 제공할 수 있다. 사용 전에 각 원천은 관련성, 이미지 품질(Image Quality), 라이선스 조건(License Term), 수집 방법론(Collection Methodology), 지리적 범위(Geographic Coverage), 인구통계학적 대표성(Demographic Representation), 의도된 배포 맥락(Deployment Context)과의 호환성을 기준으로 평가해야 한다.

촬영 조건(Capture Condition)은 이미지와 비디오 품질에 강한 영향을 미친다. 조명(Lighting), 날씨(Weather), 카메라 각도(Camera Angle), 거리(Distance), 초점(Focus), 움직임 흐림(Motion Blur), 가림(Occlusion), 압축(Compression), 프레임 레이트(Frame Rate), 해상도는 객체나 이벤트가 보이는 방식을 바꿀 수 있다. 밝은 환경에서 고정된 각도로 촬영한 고해상도 이미지에만 학습된 모델은 저조도 영상, 휴대용 카메라, 일부가 가려진 객체, 서로 다른 시각적 특성을 가진 장치에서 사용될 경우 제대로 작동하지 않을 수 있다.

시각 데이터(Visual Data)는 이상적인 사례만이 아니라 의미 있는 변이를 대표해야 한다. 도로 표지판 인식 시스템(Road-sign Recognition System)의 경우, 이미지는 서로 다른 날씨 조건, 계절, 위치, 표지판 손상 수준, 카메라 위치, 시간대를 포함해야 할 수 있다. 의료 영상 과제(Medical Imaging Task)의 경우, 데이터는 장비, 획득 설정(Acquisition Setting), 환자 특성(Patient Characteristic), 임상 상태(Clinical Condition)의 변이를 포함해야 할 수 있다. 대표성 있는 수집(Representative Collection)은 모델이 초기 데이터셋을 넘어 일반화(Generalization)할 가능성을 높인다.

비디오 수집(Video Collection)은 정보가 시간에 걸쳐 분포되어 있으므로 추가적인 주의가 필요하다. 단일 프레임(Single Frame)만으로는 사람이 걷고 있는지, 넘어지고 있는지, 손을 뻗고 있는지, 또는 다른 행동을 수행하고 있는지를 드러내지 못할 수 있다. 비디오 시스템(Video System)은 프레임 순서(Frame Order), 프레임 레이트, 길이, 타임스탬프(Timestamp), 카메라 연속성(Camera Continuity)에 관한 정보를 보존해야 한다. 프레임이 잘못 추출되거나 시간적 관계(Temporal Relationship)가 손실되면 생성된 데이터셋은 행동 인식(Action Recognition), 이벤트 탐지(Event Detection), 추적(Tracking), 움직임 분석(Motion Analysis)에 부적합할 수 있다.

메타데이터는 이미지 및 비디오 파일에 필수적인 맥락을 부여한다. 유용한 메타데이터에는 원천 시스템(Source System), 장치 유형(Device Type), 촬영 날짜와 시각, 위치, 카메라 설정(Camera Setting), 해상도, 프레임 레이트, 파일 형식(File Format), 조명 조건, 날씨 조건, 수집 방식(Collection Method), 접근 제한(Access Restriction)이 포함될 수 있다. 메타데이터는 팀이 원천을 비교하고, 체계적인 품질 문제(Systematic Quality Problem)를 식별하며, 관련 사례를 필터링하고, 수집 조건을 재구성하며, 배포 후 예기치 않은 모델 행동을 조사하도록 돕는다.

수집 과정에서는 파일 무결성(File Integrity)과 형식 일관성(Format Consistency)을 점검해야 한다. 이미지와 비디오 파일은 손상되거나, 불완전하거나, 중복되거나, 부적절하게 인코딩되거나, 잘못 회전되거나, 부정확한 타임스탬프와 연결될 수 있다. 서로 다른 장치는 서로 다른 색 공간(Color Space), 압축 수준, 파일 명명 규칙(Naming Convention), 메타데이터 필드를 생성할 수 있다. 자동화된 검증(Automated Validation)은 읽을 수 없는 파일, 예상하지 못한 크기, 손상된 프레임, 비어 있는 녹화물, 기타 기본적인 문제를 레이블링이나 학습에 영향을 주기 전에 탐지할 수 있다.

중복 및 유사 중복 시각 데이터(Duplicate and Near-duplicate Visual Data)는 데이터셋을 왜곡할 수 있다. 카메라는 매초 거의 동일한 프레임을 촬영할 수 있고, 동일한 제품 이미지가 서로 다른 파일명으로 여러 시스템에 나타날 수 있다. 과도한 반복은 추가적인 학습 가치를 거의 제공하지 않으면서 특정 장면을 과도하게 대표할 수 있다. 또한 매우 유사한 이미지나 비디오 구간이 학습 데이터와 테스트 데이터 모두에 포함되면 오해를 유발하는 평가 결과를 만들 수 있다.

시각 자료를 지도학습 데이터(Supervised Learning Data)로 전환하려면 주석이 필요한 경우가 많다. 과제에 따라 주석은 이미지 클래스(Image Class), 객체 경계 상자(Object Bounding Box), 분할 마스크(Segmentation Mask), 키포인트(Key Point), 행동, 이벤트 구간(Event Interval), 객체 식별자(Object Identity), 품질 등급(Quality Rating)을 표시할 수 있다. 주석 지침(Annotation Guideline)은 각 레이블(Label)을 정확히 정의하고, 어려운 사례의 예시를 제공하며, 주석자가 부분적으로 가려졌거나 모호하거나 품질이 낮은 시각 콘텐츠를 어떻게 처리해야 하는지 설명해야 한다.

주석 품질(Annotation Quality)은 원본 이미지가 선명하더라도 부정확한 레이블이 모델을 잘못된 방향으로 학습시킬 수 있으므로 특히 중요하다. 검토 절차(Review Procedure)에는 이중 주석(Double Annotation), 전문가 감사(Expert Audit), 불일치 분석(Disagreement Analysis), 자동 레이블 검사(Automated Label Check), 어려운 사례에 대한 표적 검토(Targeted Review)가 포함될 수 있다. 의료, 안전, 공학, 과학 영상과 같은 전문 영역(Specialized Domain)에서는 도메인 전문가(Domain Expert)가 레이블을 정의하고 가장 중요한 주석을 검증해야 할 수 있다.

개인정보 보호(Privacy)와 윤리적 우려(Ethical Concern)는 이미지 및 비디오 수집의 핵심 사안이다. 시각 콘텐츠는 얼굴, 신원, 차량 번호판, 주거 위치, 건강 상태, 작업장 활동, 개인 행동, 촬영될 것이라고 예상하지 못한 주변인을 드러낼 수 있다. 수집 계획(Collection Plan)은 수집 목적을 정의하고, 불필요한 촬영을 제한하며, 적절한 접근 통제(Access Control)를 적용하고, 얼굴, 식별자, 기타 민감한 세부 정보를 제거, 흐리게 처리(Blurring), 마스킹(Masking), 제외해야 하는지를 판단해야 한다.

법적 요구사항(Legal Requirement)은 시각 데이터를 녹화, 보존, 공유, 주석화, 인공지능 개발에 사용할 수 있는지에 영향을 줄 수 있다. 저작권(Copyright), 동의(Consent), 계약(Contract), 재산권(Property Right), 고용(Employment), 감시(Surveillance), 데이터 보호(Data Protection)와 관련된 권리는 원천과 위치에 따라 달라질 수 있다. 공개되어 있다는 사실이 모델 학습에 대한 제한 없는 허가를 반드시 제공하는 것은 아니다. 팀은 광범위한 레이블링, 처리, 배포에 투자하기 전에 각 원천의 허용된 사용 범위(Permitted Use)를 확인해야 한다.

신뢰할 수 있는 수집 프로세스(Collection Process)는 원본 파일(Original File)을 처리된 버전(Processed Version)과 분리하여 보존한다. 원시 이미지와 비디오(Raw Image and Video)는 실제로 무엇이 촬영되었는지에 대한 증거를 제공하는 반면, 처리된 데이터는 크기 조정(Resizing), 형식 변환(Conversion), 샘플링(Sampling), 익명화(Anonymization), 화질 향상(Enhancement), 주석 연결을 수행할 수 있다. 이러한 버전의 분리는 재현성(Reproducibility)을 높이고, 팀이 원천 자료를 잃지 않은 채 처리 규칙을 수정할 수 있도록 한다. 또한 이미지 품질이나 모델 결과를 조사해야 할 때 감사를 지원한다.

시각 데이터는 영구적으로 대표성이 있다고 간주하지 말고 시간에 걸쳐 수집해야 한다. 물리적 환경(Physical Environment), 제품, 카메라 하드웨어(Camera Hardware), 사용자 행동(User Behavior), 계절 조건(Seasonal Condition), 시각적 기준(Visual Standard)은 변할 수 있다. 품질 검사 모델(Quality Inspection Model)은 새로운 제품 설계를 마주할 수 있고, 교통 모델(Traffic Model)은 공사 변화나 서로 다른 기상 패턴을 경험할 수 있다. 정기적인 모니터링(Monitoring)과 갱신 수집(Refresh Collection)은 데이터셋이 시스템이 사용되는 환경을 계속 반영하도록 돕는다.

궁극적으로 이미지 및 비디오 데이터 수집은 단순히 시각 파일을 저장하는 작업이 아니다. 이는 정의된 인공지능 목표를 위해 관련성 있고, 다양하며, 고품질이고, 합법적이며, 안전하고, 충분히 문서화된 시각적 증거(Visual Evidence)를 수집하는 통제된 과정이다. 강력한 관행(Practice)은 과제 정의(Task Definition), 원천 평가(Source Evaluation), 촬영 품질 관리(Capture-quality Management), 메타데이터 보존(Metadata Preservation), 주석 통제(Annotation Control), 개인정보 보호, 지속적인 검토(Continuous Review)를 결합하여 컴퓨터 비전 개발과 책임 있는 배포(Responsible Deployment)를 위한 신뢰할 수 있는 기반을 구축한다.

## 01.05 API Based Data Collection [w/Code]

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

API 기반 데이터 수집(API-based Data Collection)은 정의된 응용 프로그래밍 인터페이스(Application Programming Interface, API)를 통해 소프트웨어 서비스에서 데이터를 검색하는 과정이다. API는 한 시스템이 다른 시스템의 내부 데이터베이스에 직접 접근하지 않고도 정보를 요청하거나 갱신 사항을 제출할 수 있도록 하는 통제된 방법을 제공한다. 이 방식은 클라우드 플랫폼(Cloud Platform), 비즈니스 애플리케이션(Business Application), 공공 서비스(Public Service), 외부 제공자(External Provider), 내부 마이크로서비스(Internal Microservice)에서 데이터를 수집하는 데 널리 활용된다.

API 수집 프로젝트(API Collection Project)는 비즈니스, 분석 또는 머신러닝(Machine Learning) 목표를 정의하는 것에서 시작해야 한다. 예측 시스템(Forecasting System)은 과거 판매량과 기상 관측값을 요청할 수 있으며, 추천 시스템(Recommendation System)은 제품 세부 정보와 상호작용 이벤트를 검색할 수 있다. 목표는 어떤 엔드포인트(Endpoint), 필드(Field), 시간 범위(Time Range), 갱신 주기(Update Frequency), 품질 요구사항(Quality Requirement)이 관련되는지를 결정한다. API에서 사용 가능한 모든 데이터를 수집하는 일은 거의 필요하지도 바람직하지도 않다.

API 문서(API Documentation)는 수집 설계를 위한 핵심 정보 원천이다. 이는 사용 가능한 엔드포인트, 요청 방식(Request Method), 필수 매개변수(Required Parameter), 응답 형식(Response Format), 인증 요구사항(Authentication Requirement), 사용 제한(Usage Limit), 오류 코드(Error Code), 버전 관리 정책(Versioning Policy)을 설명한다. 팀은 파이프라인(Pipeline)을 구축하기 전에 문서를 신중하게 검토해야 한다. 필드 이름만으로는 해당 값의 의미, 갱신 방식, 단위(Unit), 완전성(Completeness), 재사용 제한을 충분히 설명하지 못할 수 있기 때문이다.

대부분의 API는 JSON 또는 XML과 같은 정형화된 형식(Structured Format)으로 데이터를 교환한다. JSON은 중첩 객체(Nested Object), 목록(List), 선택적 필드(Optional Field), 다양한 값을 소프트웨어가 쉽게 처리할 수 있는 형식으로 표현할 수 있어 널리 사용된다. 그러나 API 응답(API Response)은 엔드포인트나 버전에 따라 달라질 수 있다. 수집 작업 흐름(Collection Workflow)은 중첩 데이터를 어떻게 해석할지, 어떤 필드가 필수인지, 결측값(Missing Value), 널 값(Null Value), 예상하지 못한 값은 어떻게 처리할지를 정의해야 한다.

인증(Authentication)은 API 접근을 요청하는 사람, 애플리케이션, 서비스의 신원을 확인한다. 일반적인 방식에는 API 키(API Key), 접근 토큰(Access Token), 서명된 요청(Signed Request), 서비스 계정(Service Account), OAuth 기반 권한 부여 흐름(OAuth-based Authorization Flow)이 포함된다. 인증 자격 증명(Authentication Credential)은 무단 사용이 민감한 데이터 노출, 금전적 비용 발생, 악의적인 변경을 초래할 수 있으므로 신중하게 보호해야 한다. 자격 증명은 소스 코드(Source Code)에 직접 포함하거나 공개적으로 접근 가능한 파일에 저장해서는 안 된다.

권한 부여(Authorization)는 인증된 호출자(Authenticated Caller)가 어떤 정보에 접근하거나 무엇을 수정할 수 있는지를 결정한다. API는 하나의 애플리케이션에 기본 제품 정보는 읽도록 허용하면서 고객 기록, 재무 세부 정보, 관리 설정의 검색은 제한할 수 있다. 수집 시스템(Collection System)은 정의된 목적에 필요한 권한만 요청해야 한다. 최소 권한 원칙(Principle of Least Privilege)을 적용하면 설정 오류(Misconfiguration), 자격 증명 노출(Credential Exposure), 무단 접근(Unauthorized Access)으로 발생할 수 있는 피해를 줄일 수 있다.

API 요청 제한(API Rate Limit)은 클라이언트(Client)가 일정 기간에 보낼 수 있는 요청 빈도를 제한한다. 이러한 제한은 서비스가 과부하되는 것을 막고 많은 사용자 간의 공정한 이용을 유도한다. 수집 프로세스(Collection Process)는 요청이 중단 없이 계속 전송될 수 있다고 가정해서는 안 된다. 요청 제한 헤더(Rate-limit Header)나 오류 응답(Error Response)을 모니터링하고, 필요할 때 요청 속도를 늦추며, 제공자가 문서화한 임계값(Threshold) 안에서 검색 작업(Retrieval Work)을 계획해야 한다.

페이지 나누기(Pagination)는 하나의 응답에 반환할 수 있는 양보다 더 많은 레코드가 엔드포인트에 존재할 때 필요하다. API는 결과를 번호가 매겨진 페이지(Numbered Page), 커서 기반 순서(Cursor-based Sequence), 날짜 범위(Date Range), 연속 토큰(Continuation Token)으로 나눌 수 있다. 수집 로직(Collection Logic)은 필요한 모든 페이지를 검색하되 실수로 건너뛰거나, 반복하거나, 너무 일찍 중단하지 않도록 해야 한다. 또한 중단된 수집 작업이 안전하게 재개되고 나중에 감사(Audit)될 수 있도록 페이지 나누기 상태(Pagination State)를 보존해야 한다.

요청 실패(Request Failure)는 분산 시스템(Distributed System)에서 일반적으로 발생한다. 네트워크 중단(Network Interruption), 일시적인 서버 오류(Temporary Server Error), 만료된 자격 증명(Expired Credential), 잘못된 매개변수(Invalid Parameter), 서비스 유지보수(Service Maintenance), 사용 제한 위반(Usage-limit Violation)은 모두 성공적인 데이터 검색을 방해할 수 있다. 신뢰할 수 있는 API 수집기(API Collector)는 통제된 재시도 동작(Controlled Retry Behavior), 의미 있는 오류 로그(Error Log), 시간 초과 설정(Timeout Setting), 실패 경보(Failure Alert)를 사용한다. 일시적 문제가 이미 사용할 수 없는 서비스에 과도한 트래픽을 만드는 일이 없도록 재시도는 적절히 지연하고 제한해야 한다.

증분 수집(Incremental Collection)은 전체 데이터셋을 반복적으로 내려받는 것보다 더 효율적인 경우가 많다. 많은 API는 생성 시각(Creation Time), 수정 시각(Modification Time), 레코드 식별자(Record Identifier), 변경 이벤트(Change Event)를 기준으로 한 필터(Filter)를 지원한다. 이러한 기능을 사용하면 파이프라인은 마지막 성공 실행 이후 새로 생성되거나 갱신된 레코드만 검색할 수 있다. 그러나 증분 로직은 늦게 도착하는 데이터, 수정된 레코드, 삭제된 항목, 시스템이나 시간대(Time Zone)에 따라 달라질 수 있는 타임스탬프(Timestamp)를 고려해야 한다.

데이터 최신성(Data Freshness)은 API 기반 수집 설계의 핵심 고려사항이다. 일부 애플리케이션은 일별, 시간별 또는 준실시간(Near-real-time) 갱신을 필요로 하지만, 다른 애플리케이션은 월별 또는 과거 데이터 추출(Historical Extract)만으로도 충분할 수 있다. 수집 주기(Collection Frequency)는 원천 데이터가 변화하는 속도와 오래된 정보를 사용했을 때의 영향을 반영해야 한다. 사기 모니터링 시스템(Fraud-monitoring System)은 빠른 갱신이 필요할 수 있지만, 장기 연구 데이터셋(Long-term Research Dataset)은 즉시성보다 안정성과 재현성(Reproducibility)을 우선할 수 있다.

응답 검증(Response Validation)은 데이터를 받는 즉시 수행되어야 한다. 수집 파이프라인은 응답이 예상된 스키마를 따르는지, 필수 필드를 포함하는지, 유효한 데이터 유형을 사용하는지, 합리적인 값을 포함하는지를 확인할 수 있다. 또한 레코드 수(Record Count), 날짜 범위, 범주 분포(Category Distribution), 널 비율(Null Rate)을 기대 임계값과 비교할 수 있다. 조기 검증(Early Validation)은 잘못된 데이터가 후속 시스템(Downstream System)에 도달하기 전에 API 변경, 부분 응답(Partial Response), 원천 중단(Source Outage), 추출 오류(Extraction Error)를 식별하도록 돕는다.

스키마 진화(Schema Evolution)는 API 제공자가 필드를 추가하거나, 속성 이름을 변경하거나, 기본 동작(Default Behavior)을 수정하거나, 데이터 유형을 바꾸거나, 이전 API 버전을 종료할 수 있으므로 일반적인 위험 요인이다. 사소해 보이는 변경도 추출 로직을 중단시키거나 수집된 값의 의미를 바꿀 수 있다. 팀은 API 버전 정보를 보존하고, 제공자의 공지사항을 모니터링하며, 수집 코드를 정기적으로 시험하고, 변경이 운영 데이터셋이나 모델에 영향을 주기 전에 평가하는 절차를 유지해야 한다.

메타데이터(Metadata)는 API로 수집된 데이터를 해석하는 데 필수적이다. 유용한 메타데이터에는 엔드포인트 이름, 요청 매개변수(Request Parameter), 검색 시각(Retrieval Time), API 버전, 응답 상태(Response Status), 원천 제공자(Source Provider), 데이터 라이선스(Data License), 수집 작업 식별자(Collection Job Identifier), 변환 이력(Transformation History)이 포함된다. 이 정보는 데이터셋을 생성한 정확한 요청까지 추적할 수 있게 한다. 또한 디버깅(Debugging), 재현성, 감사, 서로 다른 시점에 수집된 데이터 간 비교를 지원한다.

API 데이터에는 개인정보, 기밀 정보, 상업 정보, 규제 대상 정보가 포함될 수 있다. 고객 프로필(Customer Profile), 거래 세부 정보(Transaction Detail), 위치 기록(Location Record), 건강 측정값(Health Measurement), 사용자 활동(User Activity), 계정 정보(Account Information)는 적절한 보안(Security)과 개인정보 보호(Privacy) 조치를 필요로 한다. 팀은 필요한 필드로 수집을 최소화하고, 권한 있는 사용자로 접근을 제한하며, 필요에 따라 데이터를 암호화(Encryption)하고, 원천의 민감도를 반영하는 보존(Retention) 및 삭제(Deletion) 정책을 정의해야 한다.

API 데이터를 수집하거나 인공지능 개발에 활용하기 전에 법적 및 계약상 조건(Legal and Contractual Condition)을 검토해야 한다. API 약관(API Terms)은 요청 수, 저장 기간(Storage Duration), 재배포(Redistribution), 상업적 사용(Commercial Use), 파생 제품(Derivative Product), 반환된 콘텐츠를 모델 학습에 사용하는 행위를 제한할 수 있다. 기술적으로 접근 가능한 엔드포인트가 데이터를 무제한으로 보존하거나 재사용할 권리를 자동으로 부여하지는 않는다. 수집 관행(Collection Practice)은 적용되는 계약, 개인정보 보호 의무, 허용된 사용 범위(Permitted Scope of Use)와 일치해야 한다.

잘 설계된 API 수집 프로세스는 원시 응답(Raw Response)과 처리된 분석 데이터셋(Processed Analytical Dataset)을 분리한다. 원시 응답은 특정 시점에 원천에서 받은 정보를 보존하고, 처리된 데이터는 정규화(Normalization), 필터링(Filtering), 결합(Joining), 중복 제거(Deduplication), 테이블 및 특성(Feature) 변환을 수행할 수 있다. 이러한 분리는 팀이 오류를 조사하고, 변환 규칙을 수정하며, 원천 증거(Source Evidence)를 잃지 않고 결과를 재현하도록 한다.

API 파이프라인(API Pipeline)은 조용히 실패하거나 불완전한 정보를 계속 전달할 수 있으므로 모니터링(Monitoring)이 필요하다. 팀은 요청 성공률(Request Success Rate), 지연 시간(Latency), 레코드 규모(Record Volume), 오류 유형(Error Type), 최신성, 스키마 변경, 값 분포(Value Distribution)의 비정상적인 변화를 관찰해야 한다. 반복되는 인증 실패, 예상치 못하게 비어 있는 응답, 누락된 필드, 수집 레코드의 급격한 감소처럼 조치가 필요한 문제를 식별할 수 있도록 경보(Alert)를 설정해야 한다.

API 기반 데이터 수집은 일회성 스크립트(One-time Script)가 아니라 유지 관리 가능한 운영 프로세스(Maintainable Operational Process)로 다룰 때 가장 효과적이다. 이를 위해서는 명확한 목표, 안전한 접근, 문서화된 추출 로직, 검증 통제(Validation Control), 오류 처리(Error Handling), 버전 인식(Version Awareness), 메타데이터, 지속적인 모니터링이 필요하다. 이러한 요소를 신중하게 관리하면 API는 인공지능 시스템을 신뢰할 수 있는 내부 및 외부 데이터 원천과 연결하는 확장 가능하고 반복 가능한 방법을 제공한다.

## 01.06 Web Data Collection [w/Code]

![](images/image7.png){width="7.268055555555556in" height="7.268055555555556in"}

웹 데이터 수집(Web Data Collection)은 공개적으로 접근할 수 있거나 적절한 권한을 통해 이용할 수 있는 웹사이트로부터 정보를 수집하고, 이를 데이터 분석(Data Analysis), 머신러닝(Machine Learning), 인공지능(Artificial Intelligence) 애플리케이션에서 활용할 수 있는 구조화된 데이터셋(Structured Dataset)으로 변환하는 과정이다. 웹사이트에는 기사, 제품 설명, 고객 리뷰, 가격, 이미지, 표, 메타데이터(Metadata), 사용자 생성 콘텐츠(User-Generated Content) 등 다양한 형태의 정보가 포함되어 있다. 사전에 정의된 스키마(Schema)에 따라 정보가 저장되는 기존 데이터베이스 시스템과 달리, 웹 콘텐츠는 서로 다른 페이지 구조와 표현 형식에 분산되어 있는 경우가 많다. 웹 데이터 수집은 이러한 정보를 체계적으로 접근하고 추출하며 정리하여 컴퓨터 기반 처리에 적합한 형태로 만드는 방법을 제공한다.

웹 데이터 수집의 중요성은 인터넷에서 지속적으로 생성되고 공개되는 방대한 정보에서 비롯된다. 많은 AI 애플리케이션은 패턴을 식별하고, 언어를 이해하며, 관계를 인식하고, 예측을 수행하기 위해 규모가 크고 다양한 데이터셋을 필요로 한다. 예를 들어, 자연어 처리(Natural Language Processing) 시스템은 언어적 패턴을 학습하기 위해 웹사이트의 기사와 문서를 활용할 수 있으며, 추천 시스템(Recommendation System)은 제품 설명과 고객 리뷰를 분석하여 사용자 선호도를 이해할 수 있다. 마찬가지로 금융 분석 애플리케이션은 공개적으로 이용할 수 있는 시장 정보를 수집할 수 있고, 연구 시스템은 과학 논문을 수집할 수 있다. 따라서 웹 데이터는 풍부한 지식 기반 AI 데이터셋을 구축하는 데 중요한 보완적 데이터 소스 역할을 한다.

웹 데이터 수집은 일반적으로 수동 수집(Manual Collection)과 자동화 수집(Automated Collection)이라는 두 가지 상호 보완적인 접근 방식을 포함한다. 수동 수집은 사람이 웹사이트를 방문하여 콘텐츠를 확인하고 관련 정보를 파일이나 데이터베이스에 복사하는 방식이다. 이 접근 방식은 소수의 페이지만 조사하면 되는 경우나 관련 정보를 식별하기 위해 인간의 판단이 필요한 경우에 유용하다. 그러나 데이터셋이 수천 개 또는 수백만 개의 레코드로 구성되면 수동 수집은 비효율적이 된다. 자동화 수집은 소프트웨어 프로그램을 사용하여 웹사이트에 접근하고, 페이지 콘텐츠를 가져오며, 관련 정보를 식별하고, 추출한 결과를 저장하는 방식이다. 이 접근 방식은 확장성(Scalability), 일관성(Consistency), 반복 가능성(Repeatability)을 향상시킨다.

웹 스크래핑(Web Scraping)은 자동화된 웹 데이터 수집에 가장 널리 사용되는 기술 중 하나이다. 웹 스크래핑은 웹페이지의 기본 HTML 구조를 분석하여 해당 페이지에서 직접 정보를 추출하는 것을 의미한다. 브라우저가 웹페이지를 표시할 때 일반적으로 제목, 문단, 링크, 표, 이미지 및 기타 구성 요소를 설명하는 HTML 요소를 해석한다. 웹 스크래핑 프로그램은 HTML 문서를 가져온 다음, 문서의 요소를 분석하여 특정 데이터셋에 필요한 정보를 식별한다. 관련 요소를 선택하고 해당 요소의 텍스트 또는 속성값을 추출함으로써 스크래핑 프로그램은 비구조화된 웹페이지를 정리된 레코드 집합으로 변환할 수 있다.

HTML은 다양한 웹 스크래핑 작업의 구조적 기반을 제공한다. 각 HTML 문서는 제목, 문단, 링크, 표 등의 요소를 나타내는 태그(Tag)로 구성된다. 요소에는 식별자, CSS 클래스, 하이퍼링크, 이미지 위치 등을 포함하는 추가 정보를 제공하는 속성(Attribute)이 포함될 수도 있다. 이러한 구조를 이해하면 개발자는 특정 정보를 정확하게 찾을 수 있다. 예를 들어, 제품명은 제목 요소 내부에 표시될 수 있으며, 제품 가격은 특정 CSS 클래스를 가진 span 요소에 저장될 수 있다. 스크래퍼(Scraper)는 이러한 요소를 식별하고 각 요소의 값을 추출함으로써 웹페이지의 모든 내용을 수동으로 확인하지 않고도 필요한 정보를 수집할 수 있다.

Python은 HTTP 통신, HTML 파싱(Parsing), 자동화된 브라우저 상호작용을 위한 라이브러리를 제공하기 때문에 웹 스크래핑에 특히 적합하다. Requests 라이브러리는 프로그램이 HTTP 요청(HTTP Request)을 전송하고 웹페이지 응답을 가져올 수 있도록 한다. Beautiful Soup은 HTML 문서를 파싱하고 해당 요소 구조를 탐색하는 편리한 메서드를 제공한다. 이러한 라이브러리는 비교적 간단한 스크래핑 워크플로를 구축하기 위해 함께 사용할 수 있다. 프로그램은 웹페이지를 요청하고, HTML 콘텐츠를 수신하며, 문서를 파싱하고, 필요한 요소를 찾은 다음, 추출한 값을 구조화된 레코드로 변환할 수 있다. 이러한 접근 방식은 페이지 구조가 비교적 안정적인 웹사이트에서 정보를 수집할 때 특히 유용하다.

CSS 선택자(CSS Selector)는 정보 추출 과정에서 특정 HTML 요소를 식별하는 효과적인 메커니즘을 제공한다. CSS 선택자는 태그 이름, 클래스, 식별자 또는 이러한 속성의 조합을 사용하여 요소를 지정할 수 있다. 예를 들어, 스크래퍼는 쇼핑 페이지에 표시된 모든 제품 카드를 식별하기 위해 클래스 선택자를 사용하거나, 특정 콘텐츠 영역을 찾기 위해 식별자 선택자를 사용할 수 있다. Beautiful Soup은 select 및 select_one 메서드를 통해 CSS 선택자 기반 검색을 지원한다. 이러한 메서드를 사용하면 여러 개의 일치하는 요소 또는 하나의 특정 요소를 가져올 수 있다. 선택자를 정확하게 설계하는 것은 매우 중요하다. 잘못된 선택자는 누락된 값, 관련 없는 콘텐츠 또는 일관성이 없는 레코드를 생성할 수 있기 때문이다.

웹페이지에는 서로 관련된 문서와 리소스를 연결하는 하이퍼링크(Hyperlink)가 자주 포함되어 있다. 링크 추출(Link Extraction)은 스크래핑 시스템이 추가 페이지를 발견하고 웹사이트 전체에서 정보를 수집할 수 있도록 한다. HTML의 anchor 요소에는 일반적으로 목적지 주소를 지정하는 href 속성이 포함되어 있다. 스크래퍼는 이러한 주소를 추출하고, 상대 URL(Relative URL)을 절대 URL(Absolute URL)로 변환한 다음, 추가 페이지를 가져오는 데 사용할 수 있다. 이러한 과정은 다중 페이지 수집과 자동화된 크롤링(Crawling)을 지원한다. 그러나 제한 없이 링크를 따라가면 불필요한 요청, 중복 페이지 또는 무한 탐색 루프가 발생할 수 있다. 따라서 신뢰할 수 있는 크롤러는 어떤 링크를 따라갈 것인지 결정하고, 이미 방문한 페이지를 추적하기 위한 명확한 규칙을 갖추어야 한다.

웹 크롤링(Web Crawling)과 웹 스크래핑(Web Scraping)은 밀접하게 관련되어 있지만 서로 다른 활동을 의미한다. 웹 크롤링은 웹페이지를 발견하고 탐색하는 데 중점을 두는 반면, 웹 스크래핑은 해당 페이지에서 특정 정보를 추출하는 데 중점을 둔다. 크롤러(Crawler)는 하나 이상의 시작 URL에서 출발하여 콘텐츠를 가져오고, 관련 링크를 식별한 다음, 수집 대상에 해당하는 페이지를 계속 방문할 수 있다. 이후 스크래퍼는 가져온 각 문서를 분석하고 필요한 데이터를 추출한다. 실제 시스템에서는 이 두 가지 작업을 하나의 파이프라인으로 통합하는 경우가 많다. 크롤링은 정보를 어디에서 찾을 수 있는지를 결정하고, 스크래핑은 어떤 정보를 수집하며 이를 어떻게 표현할 것인지를 결정한다.

모든 웹사이트 콘텐츠가 최초 HTML 응답에서 즉시 제공되는 것은 아니다. 현대적인 웹사이트는 JavaScript를 사용하여 페이지 요청이 완료된 이후에 정보를 동적으로 불러오는 경우가 많다. 이러한 상황에서는 일반적인 HTTP 요청만으로 브라우저에 최종적으로 표시되는 콘텐츠를 가져오지 못하고 초기 문서만 수신할 수 있다. Selenium과 Playwright 같은 브라우저 자동화 도구(Browser Automation Tool)는 이러한 한계를 해결할 수 있다. 이러한 도구는 실제 또는 자동화된 브라우저 환경을 제어하여 페이지를 열고, JavaScript를 실행하며, 동적 요소가 나타날 때까지 기다리고, 탐색 구성 요소와 상호작용하며, 렌더링된 콘텐츠를 가져올 수 있다. 이러한 도구는 클라이언트 측 렌더링(Client-Side Rendering)에 크게 의존하거나 대화형 인터페이스를 사용하는 웹사이트에서 특히 유용하다.

직접 HTTP 요청과 브라우저 자동화 중 어떤 방법을 선택할지는 대상 웹사이트의 기술적 특성에 따라 달라진다. 직접 요청(Direct Request)은 일반적으로 더 빠르고 컴퓨팅 자원을 적게 사용하며 대규모로 실행하기 쉽다. 필요한 정보가 반환된 HTML 문서에 이미 포함되어 있는 경우 적합하다. 브라우저 자동화는 콘텐츠가 JavaScript 실행, 사용자 상호작용 또는 동적 페이지 동작에 의존하는 경우 더 높은 유연성을 제공한다. 그러나 브라우저 기반 수집은 추가적인 처리 시간과 인프라를 요구한다. 따라서 실용적인 데이터 엔지니어링 워크플로에서는 먼저 웹사이트의 구조를 조사한 다음, 데이터 요구사항을 충족하는 가장 단순하고 신뢰할 수 있는 수집 방법을 선택해야 한다.

페이지네이션(Pagination)은 대량의 레코드가 포함된 웹사이트에서 정보를 수집할 때 고려해야 하는 또 다른 중요한 요소이다. 모든 정보를 한 페이지에 표시하는 대신 많은 웹사이트는 콘텐츠를 여러 페이지로 나누어 제공한다. 스크래핑 프로그램은 페이지네이션 제어 요소를 인식하고, 관련 페이지 주소를 식별하며, 각 페이지에서 레코드를 체계적으로 가져와야 한다. 일부 웹사이트는 번호가 지정된 페이지 링크를 사용하고, 다른 웹사이트는 다음 페이지 버튼, 쿼리 매개변수(Query Parameter) 또는 동적으로 로드되는 콘텐츠를 사용한다. 페이지네이션을 올바르게 처리하면 불완전한 데이터셋이 생성되는 것을 방지하고 동일한 레코드가 반복적으로 수집될 가능성을 줄일 수 있다. 또한 수집 과정에서는 방문한 페이지와 성공적으로 가져온 레코드에 대한 정보를 유지해야 한다.

웹 데이터는 서로 다른 데이터 유형과 일관성이 없는 형식을 포함할 수 있다는 점에서 이질적(Heterogeneous)인 경우가 많다. 예를 들어, 제품 데이터셋에는 제품명, 가격, 카테고리, 평점, 설명, URL이 포함될 수 있다. 일부 레코드에는 가격이 누락되어 있을 수 있으며, 다른 레코드에서는 통화 형식이나 명칭이 서로 다를 수 있다. 추출한 값을 정규화하지 않고 직접 저장하면 이후 분석과 모델 학습 과정에서 문제가 발생할 수 있다. 따라서 데이터 추출 이후에는 기본적인 검증과 변환 작업이 수행되어야 한다. 숫자 값은 적절한 숫자형 데이터 유형으로 변환해야 하며, 텍스트 필드는 필요한 경우 정규화하고, 누락되거나 유효하지 않은 값은 명시적으로 식별해야 한다.

구조화된 저장(Structured Storage)은 수집된 웹 정보를 재사용 가능한 데이터셋으로 변환하는 데 필수적이다. 추출한 레코드는 프로젝트의 요구사항에 따라 CSV 파일, JSON 문서, 관계형 데이터베이스(Relational Database) 또는 데이터 레이크(Data Lake) 저장소에 저장할 수 있다. CSV는 표 형식의 정보에 편리하며 Pandas와 같은 Python 라이브러리를 사용하여 쉽게 처리할 수 있다. JSON은 계층적 레코드와 중첩 구조를 가진 정보를 저장하는 데 적합하다. 관계형 데이터베이스는 대규모 관련 데이터 컬렉션을 조회하고 색인화하며 관리하는 데 더욱 강력한 기능을 제공한다. 저장 형식은 필드 간의 중요한 관계를 보존하고 이후 처리 과정의 요구사항을 지원할 수 있어야 한다.

신뢰할 수 있는 웹 스크래핑 시스템은 운영 과정에서 발생하는 오류에도 대응해야 한다. 웹사이트가 일시적으로 사용할 수 없게 되거나, 네트워크 연결이 실패하거나, 서버 응답에 오류가 포함될 수 있으며, 페이지 구조가 사전 예고 없이 변경될 수도 있다. 모든 요청이 성공한다고 가정하는 스크래퍼는 불완전한 데이터셋을 생성하거나 예기치 않게 종료될 수 있다. 견고한 구현에서는 HTTP 응답 상태 코드(HTTP Response Status Code)를 확인하고, 연결 예외를 처리하며, 적절한 타임아웃(Timeout)을 적용하고, 실패한 요청을 기록해야 한다. 재시도 메커니즘(Retry Mechanism)은 일시적인 오류로부터 복구하는 데 도움이 되지만, 원격 서버에 불필요한 부담을 주지 않도록 반복 요청을 제어해야 한다. 로깅(Logging) 역시 중요하다. 로깅을 통해 개발자는 수집 실패를 식별하고 예상하지 못한 결과를 조사할 수 있다.

웹사이트 구조 변경은 장기간 실행되는 데이터 수집 시스템에서 특히 중요한 과제이다. 특정 HTML 클래스나 요소의 위치를 기준으로 설계된 스크래퍼는 웹사이트가 인터페이스를 개편하면 작동을 중단할 수 있다. CSS 클래스, 중첩 요소 또는 페이지 레이아웃의 사소한 변경만으로도 데이터 추출 오류가 발생할 수 있다. 따라서 웹 스크래핑에는 추출 품질을 모니터링하는 메커니즘이 포함되어야 한다. 검증 규칙은 예상된 필드가 존재하는지, 추출한 값의 형식이 합리적인지, 수집된 레코드 수가 예상 범위에 있는지를 확인할 수 있다. 이러한 검사에서 예상하지 못한 동작이 감지되면 파이프라인은 경고를 생성하고 신뢰할 수 없는 데이터가 데이터셋에 조용히 유입되는 것을 방지할 수 있다.

데이터 수집 빈도 역시 웹 데이터 파이프라인을 구축할 때 고려해야 한다. 일부 정보는 거의 변경되지 않지만, 제품 가격, 뉴스 기사, 금융 지표와 같은 다른 정보는 빠르게 변경될 수 있다. 데이터를 지나치게 자주 수집하면 자원이 낭비되고 원격 서버에 불필요한 트래픽이 발생할 수 있다. 반대로 데이터를 너무 드물게 수집하면 현재 상황을 제대로 반영하지 못하는 오래된 데이터셋이 생성될 수 있다. 따라서 수집 일정 정책(Scheduling Policy)은 예상되는 정보 업데이트 빈도와 데이터셋의 분석 목적을 반영해야 한다. 증분 수집(Incremental Collection)을 적용하면 매번 모든 페이지를 다운로드하는 대신 새롭게 추가되거나 수정된 레코드만 가져와 효율성을 더욱 향상시킬 수 있다.

웹 데이터 수집은 더 광범위한 데이터 엔지니어링 생명주기(Data Engineering Lifecycle)에 통합될 때 더욱 유용해진다. AI 중심 데이터 파이프라인에서 웹 스크래핑은 원시 정보를 이후의 데이터 정제, 라벨링, 데이터 증강, 데이터셋 설계 과정에 공급하는 데이터 획득 단계(Data Acquisition Stage)에 해당한다. 수집된 레코드에는 원본 URL, 수집 타임스탬프(Collection Timestamp), 추출 상태, 수집 방법에 관한 정보 등 관련 메타데이터가 보존되어야 한다. 이러한 메타데이터는 데이터 계보(Data Lineage)를 지원하며 특정 레코드가 어디에서 비롯되었는지 조사할 수 있도록 한다. 또한 연구자가 수집 실험을 재현하고 원본 웹사이트에서 발생한 변경과 후속 데이터 처리 과정에서 발생한 변경을 구분하는 데 도움을 준다.

웹 기반 데이터셋의 품질은 추출한 정보의 양뿐만 아니라 관련성(Relevance), 대표성(Representativeness), 정확성(Accuracy), 일관성(Consistency)에 따라 달라진다. 특정 웹사이트 집단에서만 수집한 대규모 데이터셋에는 상당한 선택 편향(Selection Bias)이 포함될 수 있다. 마찬가지로 인기 있는 페이지만을 대상으로 정보를 수집하면 상대적으로 잘 드러나지 않는 주제, 소수 관점 또는 전문적인 정보가 제외될 수 있다. 이러한 데이터셋으로 학습한 AI 모델은 더 넓은 모집단이나 서로 다른 환경에 잘 일반화되지 않는 패턴을 학습할 수 있다. 따라서 데이터 수집 전략은 데이터 소스의 다양성, 정보 범위, 시간적 변화, 수집 정보와 의도한 머신러닝 작업 간의 관계를 고려해야 한다.

윤리적 및 법적 고려사항(Ethical and Legal Considerations)은 책임 있는 웹 데이터 수집의 기본적인 구성 요소이다. 정보가 공개적으로 접근 가능하다는 사실만으로 해당 정보를 모든 목적에 따라 수집하고 저장하며 재배포하거나 활용할 수 있다는 의미는 아니다. 정보를 수집하기 전에 웹사이트 이용약관, 저작권 제한, 개인정보 보호 규정 및 적용 가능한 데이터 보호 요건을 고려해야 한다. 개발자는 웹사이트의 robots.txt 파일을 크롤링 관련 선호사항을 나타내는 지표로 검토해야 하지만, 이 파일이 법적 검토나 적절한 권한 확인을 대체하지는 않는다. 개인정보(Personal Information)는 특히 주의해야 하며, 식별 가능한 사용자 데이터의 불필요한 수집은 피해야 한다. 책임 있는 데이터 수집을 위해서는 접근 제한을 존중하고 인증 또는 기술적 보호 조치를 우회하려는 시도를 피해야 한다.

요청 관리(Request Management)는 책임 있는 스크래핑의 또 다른 중요한 요소이다. 자동화된 프로그램은 짧은 시간 안에 많은 요청을 생성할 수 있으며, 이로 인해 원격 서버의 작업 부담이 증가할 수 있다. 과도한 트래픽은 웹사이트 운영을 방해하거나 자동화된 보안 제어를 작동시킬 수 있다. 요청 속도 제한(Rate Limiting), 요청 간 지연(Request Delay), 캐싱(Caching), 제어된 동시성(Controlled Concurrency)은 이러한 위험을 줄이는 데 도움이 된다. HTTP 응답 헤더(HTTP Response Header)는 캐싱 정책과 요청 제한에 관한 유용한 정보도 제공할 수 있다. 잘 설계된 스크래퍼는 예측 가능한 방식으로 동작하고 필요한 경우 적절하게 자신을 식별하며, 접근 제한이나 서버 측 오류가 지속적인 요청이 부적절하다는 것을 나타내면 수집을 중단하거나 요청 빈도를 줄여야 한다.

실제 구현은 일반적으로 대상 웹사이트를 식별하고 해당 페이지의 구조를 조사하는 것부터 시작한다. 개발자는 먼저 어떤 정보가 필요한지 결정하고, 공식 API를 통해 해당 정보에 접근할 수 있는지 확인하며, 직접 HTML을 가져오는 방법으로 충분한지 평가한다. 이후 Python 프로그램은 Requests를 사용하여 웹페이지를 가져오고, Beautiful Soup으로 반환된 문서를 파싱하며, HTML 태그와 CSS 선택자를 사용하여 필요한 필드를 추출할 수 있다. 추출된 값은 딕셔너리(Dictionary) 또는 리스트(List)로 정리하고 Pandas DataFrame으로 변환할 수 있다. 마지막으로 데이터셋을 검증하고 이후 처리를 위해 CSV 또는 JSON 파일로 내보낼 수 있다.

테스트와 평가는 개발 전반에 걸쳐 통합되어야 한다. 전체 웹사이트에 스크래퍼를 적용하기 전에 소수의 페이지만 대상으로 먼저 테스트해야 한다. 개발자는 추출한 값을 원본 웹페이지와 비교하여 올바른 정보가 수집되었는지 확인해야 한다. 또한 누락 필드 비율, 중복 레코드, 추출 정확도, 실행 시간을 평가해야 한다. 자동화 테스트(Automated Test)는 중요한 선택자가 예상한 요소를 계속 반환하는지 검증할 수 있다. 이러한 실천 방법은 웹사이트 구조 변경을 식별하고 잘못된 추출 로직이 오해를 유발하는 데이터셋을 생성하는 것을 방지하는 데 도움이 된다. 특히 스크래핑 작업을 반복적으로 실행할 계획이라면 소규모 테스트가 매우 중요하다.

웹 데이터 수집은 지속적으로 업데이트되는 AI 데이터셋을 구축할 수 있는 기회도 제공한다. 데이터 획득을 일회성 작업으로 취급하는 대신, 조직은 새로운 정보를 수집하고 레코드를 검증하며 승인된 데이터를 중앙 저장소로 전달하는 정기적인 수집 파이프라인을 구축할 수 있다. 워크플로 오케스트레이션(Workflow Orchestration)은 이러한 작업을 조정하고 데이터 수집 단계와 전처리 단계 간의 의존성을 관리할 수 있다. 모니터링 시스템(Monitoring System)은 실행 상태, 레코드 수, 오류율, 데이터 품질의 변화를 추적할 수 있다. 이러한 기능을 데이터 버전 관리(Data Versioning) 및 데이터 계보 관리와 결합하면 웹 기반 데이터셋을 더욱 재현 가능하게 만들고 실제 운영 환경의 AI 애플리케이션에 적합하도록 개선할 수 있다.

웹 데이터 수집과 인공지능의 관계는 기존의 스크래핑을 넘어선다. 수집된 웹사이트 정보는 문서 분류(Document Classification), 감성 분석(Sentiment Analysis), 정보 추출(Information Extraction), 시맨틱 검색(Semantic Search), 지식 그래프(Knowledge Graph) 구축, 대규모 언어 모델(Large Language Model) 애플리케이션을 지원할 수 있다. 예를 들어, 뉴스 기사는 조직과 사건을 식별하도록 처리할 수 있으며, 기술 문서는 검색 가능한 지식 컬렉션으로 변환할 수 있다. 제품 설명과 고객 리뷰는 추천 시스템 및 감성 분석 시스템을 지원할 수 있다. 그러나 각각의 애플리케이션에는 적절한 전처리와 품질 관리가 필요하다. 원시 웹 콘텐츠에는 탐색 요소, 광고, 중복 텍스트 및 관련 없는 정보가 포함되는 경우가 많기 때문이다.

궁극적으로 효과적인 웹 데이터 수집은 기술적 효율성, 데이터 품질, 확장성, 책임 있는 접근 사이의 균형을 요구한다. 웹 스크래핑은 HTML 문서에서 정보를 추출하는 실용적인 방법을 제공하고, 웹 크롤링은 체계적인 페이지 탐색을 지원하며, 브라우저 자동화는 동적으로 렌더링되는 콘텐츠를 처리한다. HTTP 통신, HTML 파싱, CSS 선택자, 페이지네이션, 데이터 정규화, 구조화된 저장은 실제 구현에서 중요한 구성 요소를 형성한다. 이러한 기능을 검증, 모니터링, 메타데이터 관리 및 윤리적 보호 조치와 통합하면 웹 데이터 수집은 더욱 신뢰할 수 있는 데이터 엔지니어링 워크플로와 안정적인 AI 시스템 개발을 위한 기반이 된다.

## 01.07 Sensor Log and IoT Data [w/Code]

![](images/image8.png){width="7.268055555555556in" height="7.268055555555556in"}

센서(Sensor), 로그(Log), 사물인터넷(Internet of Things, IoT) 데이터 수집(Data Collection)은 인공지능(Artificial Intelligence)을 위한 데이터 엔지니어링(Data Engineering)의 중요한 영역이다. 이러한 기술은 물리적 환경, 장비의 상태, 운영 활동을 지속적으로 관찰할 수 있도록 해준다. 수동으로 생성되거나 일정한 주기로 수집되는 데이터와 달리, 센서 기반 정보는 일반적으로 정해진 간격 또는 특정 이벤트(Event)에 대한 반응으로 자동 생성된다. 이를 통해 실제 환경에서 변화하는 조건을 포착하고 현실 세계의 프로세스를 데이터 기반으로 표현할 수 있다.

사물인터넷(Internet of Things)은 센서(Sensor), 내장 소프트웨어(Embedded Software), 통신 기능(Communication Capability)을 갖춘 물리적 장치들이 네트워크로 연결된 환경을 의미한다. 이러한 장치들은 주변 환경에서 정보를 수집하고, 이를 저장, 분석, 자동 응답을 수행하는 다른 시스템으로 전송한다. 산업용 기계, 환경 모니터링 스테이션(Environmental Monitoring Station), 스마트 미터(Smart Meter), 웨어러블 장치(Wearable Device), 커넥티드 차량(Connected Vehicle), 농업 장비 등이 대표적인 사례이다. 이러한 장치에서 수집된 정보는 물리적 운영 환경과 디지털 데이터 플랫폼(Digital Data Platform)을 지속적으로 연결하는 역할을 한다.

센서(Sensor)는 물리적 상태를 관찰하는 핵심 구성 요소이다. 센서의 목적에 따라 온도(Temperature), 습도(Humidity), 압력(Pressure), 진동(Vibration), 가속도(Acceleration), 전류(Electrical Current), 전압(Voltage), 소리(Sound), 빛의 세기(Light Intensity), 위치(Location) 등 다양한 물리적 특성을 측정할 수 있다. 각 센서는 물리적 현상을 측정 가능한 신호로 변환하며, 이러한 신호는 수치형 데이터(Numerical Data) 또는 범주형 데이터(Categorical Data)로 표현될 수 있다. 센서의 정확도(Accuracy), 분해능(Resolution), 측정 범위(Measurement Range), 응답 특성(Response Characteristics)은 수집된 데이터셋(Dataset)의 신뢰성에 직접적인 영향을 미친다.

센서 데이터(Sensor Data)는 측정값이 특정 시점 또는 시간 간격과 연결되기 때문에 시계열 데이터(Time-Series Data) 형태로 생성되는 경우가 많다. 예를 들어 온도 센서는 매초 새로운 측정값을 생성할 수 있으며, 환경 모니터링 장치는 몇 분 간격으로 정보를 기록할 수 있다. 따라서 각 관측값(Observation)에는 측정이 이루어진 시점을 식별하는 타임스탬프(Timestamp)가 포함되어야 한다. 정확한 타임스탬프를 사용하면 과거의 환경 상태를 재구성하고, 시간에 따른 관계를 분석하며, 추세(Trend)를 식별하고, 여러 장치에서 수집된 측정값을 비교할 수 있다.

샘플링 속도(Sampling Rate)는 센서가 얼마나 자주 관측값을 기록하는지를 결정한다. 높은 샘플링 속도는 빠르게 변화하거나 짧은 시간 동안만 발생하는 이벤트를 포착할 수 있으므로 진동 분석(Vibration Analysis), 음향 모니터링(Acoustic Monitoring), 전기 신호 처리(Electrical Signal Processing), 산업용 고장 탐지(Industrial Fault Detection)에서 중요하다. 그러나 측정값을 지나치게 자주 수집하면 저장 공간 요구량, 네트워크 트래픽(Network Traffic), 처리 비용이 증가한다. 반대로 낮은 샘플링 속도는 인프라 요구량을 줄일 수 있지만 중요한 이벤트를 놓칠 가능성이 있다. 따라서 샘플링 주파수(Sampling Frequency)는 측정 대상의 물리적 특성과 분석 목적에 따라 결정해야 한다.

센서 측정값은 장치 정보(Device Information) 및 측정 단위(Measurement Unit)와 함께 해석되어야 한다. 예를 들어 25.4라는 수치만으로는 어떤 변수를 측정한 것인지, 어떤 단위를 사용했는지, 어떤 장치에서 측정되었는지 알 수 없다. 온도는 섭씨(Celsius) 또는 화씨(Fahrenheit)로 표현될 수 있으며, 압력은 파스칼(Pascal) 또는 바(Bar)를 사용할 수 있고, 거리는 미터(Meter) 또는 킬로미터(Kilometer)로 나타낼 수 있다. 신뢰할 수 있는 데이터 수집 프로세스(Data Collection Process)는 이러한 세부 정보를 메타데이터(Metadata)로 보존하여 서로 다른 장치에서 수집된 측정값을 일관되게 해석할 수 있도록 해야 한다.

장치 식별(Device Identification)은 센서 및 IoT 데이터 수집의 또 다른 필수 요소이다. 각 연결 장치에는 측정값을 올바른 물리적 데이터 소스와 연결할 수 있도록 고유 식별자(Unique Identifier)가 부여되어야 한다. 추가 메타데이터에는 장치 모델(Device Model), 센서 유형(Sensor Type), 설치 위치(Installation Location), 펌웨어 버전(Firmware Version), 보정 상태(Calibration Status), 운영 설정(Operational Configuration) 등이 포함될 수 있다. 수백 또는 수천 개의 장치에서 수집된 정보가 결합되는 환경에서는 일관된 식별자와 메타데이터를 통해 관측값의 출처를 추적하고 측정 데이터 소스 간의 차이를 조사할 수 있다.

로그 데이터(Log Data)는 장치와 소프트웨어 시스템의 작동 상태에 관한 보완적인 정보를 제공한다. 물리적 상태를 주로 설명하는 센서 측정값과 달리, 로그는 시스템 실행 과정에서 발생하는 이벤트를 기록한다. 이러한 이벤트에는 장치 시작(Device Startup), 연결 설정(Connection Establishment), 인증 시도(Authentication Attempt), 구성 변경(Configuration Change), 소프트웨어 오류(Software Error), 통신 장애(Communication Failure), 경고(Warning), 작업 완료(Completed Operation) 등이 포함될 수 있다. 로그 레코드(Log Record)는 일반적으로 타임스탬프, 심각도 수준(Severity Level), 구성 요소 식별자(Component Identifier), 이벤트 설명(Event Description), 추가적인 상황 정보(Contextual Information)를 포함한다.

센서 측정값과 운영 로그(Operational Log)를 결합하면 시스템 동작을 더욱 종합적으로 이해할 수 있다. 예를 들어 산업용 기계는 진동과 온도 측정값을 생성하는 동시에 제어 소프트웨어(Control Software)를 통해 모터 활성화(Motor Activation), 작동 모드 변경(Operating Mode Change), 유지보수 이벤트(Maintenance Event)를 기록할 수 있다. 이러한 데이터셋이 동기화된 타임스탬프와 장치 식별자를 공유하면 분석가는 비정상적인 물리적 측정값이 특정 운영 이벤트와 관련되어 있는지 조사할 수 있다. 이러한 관계 분석은 장비 진단(Equipment Diagnostics), 신뢰성 분석(Reliability Analysis), 예측 유지보수(Predictive Maintenance)에 특히 유용하다.

IoT 장치는 다양한 통신 기술(Communication Technology)과 네트워크 아키텍처(Network Architecture)를 통해 수집된 정보를 전송한다. 적용 분야에 따라 Wi-Fi, Ethernet, Bluetooth Low Energy, 셀룰러 네트워크(Cellular Network), LoRaWAN, Zigbee 또는 기타 프로토콜(Protocol)을 사용할 수 있다. 각 기술은 전송 거리(Transmission Range), 대역폭(Bandwidth), 에너지 소비(Energy Consumption), 신뢰성(Reliability), 구축 비용(Deployment Cost) 측면에서 서로 다른 특성을 제공한다. 배터리로 작동하는 환경 센서는 저전력 통신(Low-Power Communication)을 우선시할 수 있으며, 산업용 모니터링 시스템은 안정적인 연결과 예측 가능한 데이터 전송 특성을 요구할 수 있다.

메시지 큐잉 텔레메트리 전송(Message Queuing Telemetry Transport, MQTT)은 경량의 발행-구독(Publish-Subscribe) 통신 모델을 지원하기 때문에 IoT 환경에서 널리 사용된다. 이 모델은 처리 능력과 네트워크 자원이 제한된 장치에 적합하다. 장치는 지정된 토픽(Topic)에 측정값을 발행(Publish)하고, 데이터 수집 서비스(Data Collection Service)는 해당 토픽을 구독(Subscribe)하여 관련 메시지를 수신한다. 브로커(Broker)는 수신된 메시지를 적절한 구독자에게 전달하므로 각 장치가 모든 수신 애플리케이션과 개별 연결을 유지해야 하는 부담을 줄여준다. HTTP 기반 API(Application Programming Interface)와 제약된 애플리케이션 프로토콜(Constrained Application Protocol) 등의 다른 통신 방식도 시스템 요구사항에 따라 활용될 수 있다.

IoT 데이터 수집 플랫폼의 아키텍처(Architecture)는 일반적으로 장치(Device), 통신 네트워크(Communication Network), 게이트웨이(Gateway), 메시지 브로커(Message Broker), 처리 서비스(Processing Service), 저장 시스템(Storage System)으로 구성된다. 먼저 센서가 관측값을 생성하고, 이 정보는 직접 또는 중간 게이트웨이를 통해 전송된다. 게이트웨이는 여러 장치의 정보를 집계하고, 통신 프로토콜을 변환하며, 초기 필터링(Filtering)을 수행하고, 네트워크가 중단된 동안 측정값을 임시 저장할 수 있다. 수집된 메시지는 이후 처리 시스템으로 전달되어 검증, 정리, 분류 과정을 거친 다음 적절한 저장 위치로 전송된다.

엣지 컴퓨팅(Edge Computing)은 데이터를 생성하는 장치에 가까운 위치에서 데이터를 처리하는 접근 방식이다. 모든 원시 측정값(Raw Measurement)을 원격 클라우드 플랫폼(Remote Cloud Platform)으로 전송하는 대신, 엣지 장치(Edge Device)가 로컬에서 기본적인 필터링, 집계(Aggregation), 압축(Compression), 이벤트 탐지(Event Detection)를 수행할 수 있다. 이러한 방식은 통신 요구량을 줄이고 즉각적인 의사결정이 필요한 상황에서 더 빠른 응답을 지원할 수 있다. 예를 들어 산업용 모니터링 게이트웨이는 비정상적인 진동 패턴을 감지하고 전체 데이터셋이 중앙 시스템으로 전송되기를 기다리지 않고 경고를 생성할 수 있다.

클라우드 플랫폼(Cloud Platform)은 대량의 IoT 정보를 저장하고 처리하기 위한 추가적인 기능을 제공한다. 중앙 집중형 인프라(Centralized Infrastructure)는 지리적으로 분산된 장치에서 측정값을 수집하고, 이를 분석 애플리케이션(Analytics Application), 머신러닝 파이프라인(Machine Learning Pipeline), 운영 대시보드(Operational Dashboard)에서 활용할 수 있도록 한다. 객체 스토리지(Object Storage), 관계형 데이터베이스(Relational Database), 시계열 데이터베이스(Time-Series Database), 분산 데이터 플랫폼(Distributed Data Platform)은 데이터의 양, 질의 패턴(Query Pattern), 보존 요구사항(Retention Requirement), 처리 작업량(Processing Workload)에 따라 선택할 수 있다. 잘 설계된 아키텍처는 데이터 수집과 후속 분석을 분리하여 개별 분석 애플리케이션이 일시적으로 사용할 수 없는 상황에서도 데이터 수집이 지속되도록 한다.

시계열 데이터베이스(Time-Series Database)는 타임스탬프와 관련 측정 속성을 기준으로 관측값을 구성하도록 설계되었기 때문에 센서 데이터에 특히 적합하다. 이러한 시스템은 시간 기반 질의(Time-Based Query), 집계, 보존 정책(Retention Policy), 압축을 효율적으로 지원할 수 있다. 분석가는 특정 장치의 측정값을 검색하거나 선택한 기간 동안의 변화를 조사하고, 정해진 시간 구간에서 평균, 최솟값, 최댓값을 계산할 수 있다. 대규모 시스템에서는 파티셔닝(Partitioning)과 보존 전략을 통해 저장 공간의 증가를 관리하면서 과거 분석에 필요한 정보를 유지할 수 있다.

실제 환경의 센서 데이터 수집은 완벽하게 연속적으로 이루어지지 않는 경우가 많다. 네트워크 중단(Network Interruption), 장치 고장(Device Failure), 전력 제한(Power Limitation), 간섭(Interference), 통신 혼잡(Communication Congestion)은 측정값의 누락이나 메시지 전달 지연을 발생시킬 수 있다. 일부 장치는 연결이 복구된 이후 전송하기 위해 측정값을 로컬에 임시 저장할 수 있다. 그 결과 처리 플랫폼에 메시지가 도착하는 순서는 원래 생성된 순서와 달라질 수 있다. 수집 시스템은 이벤트 타임스탬프(Event Timestamp)를 보존해야 하며, 필요한 경우 이벤트 시간(Event Time)과 수집 시간(Ingestion Time)을 구분하여 정확한 시간 분석을 지원해야 한다.

중복 메시지(Duplicate Message)도 발생할 수 있다. 통신 결과가 불확실한 상황에서 장치가 전송을 재시도하거나 중간 시스템이 이미 수신한 메시지를 다시 전송하기 때문이다. 적절하게 처리하지 않으면 반복된 관측값이 통계적 요약과 머신러닝 데이터셋을 왜곡할 수 있다. 메시지 식별자(Message Identifier), 시퀀스 번호(Sequence Number), 장치 식별자, 타임스탬프를 활용하면 잠재적인 중복을 식별하는 데 도움이 된다. 다만 센서의 분해능이 제한적인 경우 서로 다른 두 측정값이 동일한 수치를 가질 수 있으므로, 중복 탐지 과정에서는 실제로 별개의 측정값인지 여부도 고려해야 한다.

센서 노이즈(Sensor Noise)와 측정 오류(Measurement Error) 역시 중요한 문제이다. 전자기적 간섭(Electronic Interference), 기계적 진동(Mechanical Vibration), 환경 조건(Environmental Condition), 센서 노후화(Sensor Aging), 부적절한 설치는 실제 물리적 상태를 정확하게 반영하지 않는 변동을 발생시킬 수 있다. 보정(Calibration) 절차는 센서 출력을 확립된 기준 표준(Reference Standard)과 비교하여 측정 정확도를 유지하는 데 도움을 준다. 또한 수집 시스템은 센서 상태와 보정 메타데이터를 기록하여 이후 데이터 품질 평가(Data Quality Assessment) 과정에서 신뢰하기 어려운 측정값을 식별할 수 있도록 해야 한다.

이상치(Outlier)는 측정 오류일 수도 있고 중요한 운영 이벤트일 수도 있으므로 신중하게 해석해야 한다. 예를 들어 온도가 갑자기 상승하는 현상은 센서 결함을 나타낼 수 있지만 장비 과열을 의미할 수도 있다. 마찬가지로 예상하지 못한 진동 측정값은 일시적인 간섭으로 발생할 수도 있고, 기계적 손상이 진행되고 있다는 신호일 수도 있다. 따라서 자동 필터링(Automated Filtering)은 운영 상황을 고려하지 않은 채 비정상적인 관측값을 무조건 제거해서는 안 된다. 잠재적으로 의미 있는 이벤트를 보존하는 것은 이상 탐지(Anomaly Detection)나 예측 유지보수에 사용할 데이터를 구축할 때 특히 중요하다.

여러 센서가 동일한 물리적 프로세스를 관찰하는 경우 데이터 동기화(Data Synchronization)는 더욱 중요해진다. 온도, 압력, 진동, 전기 센서의 측정값은 서로 독립적으로 생성되며 샘플링 주파수도 다를 수 있다. 장치의 내부 시계가 서로 다르게 진행되는 시계 드리프트(Clock Drift)는 타임스탬프의 불일치를 발생시킬 수 있으며, 네트워크 지연(Network Delay)은 측정값의 시간적 정렬을 더욱 복잡하게 만든다. 시간 동기화(Time Synchronization) 메커니즘과 신중하게 정의된 시간 구간(Temporal Window)은 관련 측정값을 일관된 레코드로 결합하는 데 도움을 준다. 정확한 동기화는 다변량 분석(Multivariate Analysis), 이벤트 재구성(Event Reconstruction), 여러 신호 간의 관계에 의존하는 머신러닝 모델을 지원한다.

데이터 수집 파이프라인(Data Collection Pipeline)은 측정값을 저장하거나 후속 시스템으로 전달하기 전에 일관된 검증 규칙(Validation Rule)을 적용해야 한다. 검증 과정에서는 필수 필드의 존재 여부, 타임스탬프의 유효성, 수치형 값이 예상 측정 범위에 포함되는지 여부, 장치 식별자가 등록된 데이터 소스와 일치하는지 여부 등을 확인할 수 있다. 검증에 실패한 레코드는 운영 정책에 따라 거부하거나, 격리(Quarantine)하거나, 품질 표시자(Quality Indicator)와 함께 보존할 수 있다. 검증 결과에 대한 정보를 유지하면 신뢰할 수 있는 관측값과 추가 조사가 필요한 레코드를 구분할 수 있다.

집계(Aggregation)는 유용한 통계적 특성을 보존하면서 고주파 센서 정보의 양을 줄일 수 있는 방법이다. 예를 들어 수천 개의 진동 측정값을 평균(Mean), 표준편차(Standard Deviation), 최솟값(Minimum), 최댓값(Maximum), 실효값(Root Mean Square) 등의 구간별 특성으로 요약할 수 있다. 이러한 요약 정보는 모든 원시 관측값을 반복적으로 처리하지 않고도 운영 대시보드와 머신러닝 애플리케이션을 지원할 수 있다. 그러나 원시 데이터는 상세한 신호 분석(Signal Analysis), 사후 조사(Forensic Investigation), 고급 모델 개발에 여전히 필요할 수 있다. 실용적인 시스템은 어떤 정보를 원래의 해상도로 보존해야 하는지, 어떤 정보는 안전하게 요약할 수 있는지를 결정해야 한다.

센서 및 IoT 데이터는 예측 유지보수(Predictive Maintenance)에 특히 높은 가치를 제공한다. 산업 장비는 고장이 실제 운영에서 명확하게 드러나기 전에 측정 가능한 변화를 보이는 경우가 많다. 진동 증가, 온도 상승, 비정상적인 압력 변동, 전력 소비 변화는 기계적 또는 전기적 문제가 발생하고 있음을 나타낼 수 있다. 과거 측정값을 유지보수 기록(Maintenance Record) 및 장비 작동 조건과 결합하면 장비 상태를 추정하거나 잠재적인 고장과 관련된 패턴을 식별하는 머신러닝 모델을 학습시킬 수 있다. 의미 있는 학습 데이터셋(Training Dataset)을 구축하려면 신뢰할 수 있는 타임스탬프와 정확한 이벤트 기록이 필수적이다.

이상 탐지(Anomaly Detection)는 센서 데이터의 또 다른 중요한 응용 분야이다. 머신러닝 시스템은 일반적인 작동 패턴을 학습하고 예상 동작과 크게 다른 관측값을 식별할 수 있다. 측정값의 특성에 따라 통계적 임계값(Statistical Threshold), 군집화 알고리즘(Clustering Algorithm), 격리 기반 방법(Isolation-Based Method), 신경망 모델(Neural Network Model)을 적용할 수 있다. 비정상적인 관측값이 반드시 고장을 의미하는 것은 아니다. 정상적인 작동 조건 자체가 변화할 수 있기 때문이다. 따라서 효과적인 이상 탐지는 통계적 근거와 함께 장비의 상황, 작동 일정, 환경 조건, 전문가 지식을 결합해야 한다.

시계열 예측(Time-Series Forecasting)은 과거의 센서 측정값을 사용하여 미래의 값을 추정하는 기술이다. 온도, 에너지 소비(Energy Consumption), 생산량(Production Volume), 수위(Water Level), 환경 측정값은 추세, 주기적 패턴(Periodic Pattern), 시간적 의존성을 나타낼 수 있다. 예측 모델(Forecasting Model)은 용량 계획(Capacity Planning), 에너지 최적화(Energy Optimization), 자원 배분(Resource Allocation), 조기 경보 시스템(Early Warning System)을 지원할 수 있다. 이러한 모델의 품질은 일관된 샘플링, 누락된 시간 구간의 적절한 처리, 관련 작동 조건을 충분히 포함하는 과거 관측값의 확보에 따라 달라진다.

센서 데이터는 스마트 시티(Smart City) 및 환경 모니터링(Environmental Monitoring) 분야에서도 중요한 역할을 한다. 연결된 장치는 대기질(Air Quality), 교통 상황(Traffic Condition), 소음 수준(Noise Level), 기상 변수(Weather Variable), 수질(Water Quality), 에너지 소비를 지리적으로 분산된 위치에서 측정할 수 있다. 이러한 관측값은 변화하는 도시 환경에 대한 정보를 제공하며 기반 시설 관리(Infrastructure Management)와 공공 서비스 최적화(Public Service Optimization)를 지원할 수 있다. 이러한 응용 분야에서는 측정값을 해당 지리적 위치, 센서의 관측 범위, 지역 환경 특성과 연결해야 하므로 공간 메타데이터(Spatial Metadata)가 중요하다.

농업(Agriculture)은 IoT 데이터 수집의 또 다른 중요한 분야이다. 토양 수분 센서(Soil Moisture Sensor), 온도 센서, 기상 관측 장치(Weather Station), 관개 모니터링 장치(Irrigation Monitoring Device)는 재배 환경에 대한 지속적인 정보를 제공할 수 있다. 수집된 측정값은 관개 요구량을 추정하고, 환경적 스트레스(Environmental Stress)를 모니터링하며, 자원 사용 효율성을 높이는 데 도움을 준다. 센서 정보에 작물 특성(Crop Characteristics), 지리 정보(Geographic Data), 과거 기상 관측값을 결합하면 농업 분석과 지능형 의사결정 지원 시스템(Intelligent Decision-Support System)을 위한 더욱 풍부한 데이터셋을 구축할 수 있다.

센서 및 IoT 데이터 수집의 실제 구현은 Python과 일반적으로 사용되는 데이터 엔지니어링 라이브러리(Data Engineering Library)를 통해 개발할 수 있다. Python은 적절한 클라이언트 라이브러리(Client Library)를 사용하여 MQTT 브로커, HTTP 엔드포인트(Endpoint), 직렬 장치(Serial Device), 기타 데이터 소스와 통신할 수 있다. 수신된 메시지는 JSON과 같은 형식에서 디코딩하고, 검증하며, 구조화된 레코드(Structured Record)로 변환한 다음 데이터베이스나 파일에 기록할 수 있다. Pandas는 테이블형 데이터(Tabular Data)의 검사와 변환을 지원하며, 전문 시계열 기술과 메시징 기술은 더 큰 규모의 지속적인 데이터 수집 작업을 지원할 수 있다.

기본적인 데이터 수집 프로그램은 통신(Communication), 파싱(Parsing), 검증(Validation), 저장(Storage)의 책임을 분리해야 한다. 통신 구성 요소는 장치나 브로커로부터 메시지를 수신하고, 파싱 구성 요소는 수신된 페이로드(Payload)를 사용할 수 있는 데이터 구조로 변환한다. 검증 단계에서는 필수 속성과 값이 적절한지 확인하고, 저장 구성 요소는 결과 레코드를 적절한 저장 위치에 기록한다. 이러한 분리 구조는 개별 구성 요소를 쉽게 테스트하고 유지보수하며, 통신 프로토콜이나 저장 기술이 변경될 때 해당 구성 요소를 교체할 수 있도록 한다.

데이터 수집 파이프라인은 개별 센서가 계속 작동하고 있더라도 실패할 수 있으므로 운영 모니터링(Operational Monitoring)이 필요하다. 모니터링 대상에는 메시지 도착률(Message Arrival Rate), 장치 연결 상태(Device Connectivity), 처리 지연 시간(Processing Latency), 저장소 가용성(Storage Availability), 검증 실패 건수, 누락되거나 지연된 관측값의 수 등이 포함되어야 한다. 장치가 보고를 중단하거나 메시지 양이 예상치 못하게 변하거나 처리 서비스가 사용할 수 없게 되면 경고를 생성할 수 있다. 이러한 지표는 운영자가 물리적 장치의 문제와 네트워크, 게이트웨이, 브로커, 중앙 데이터 인프라의 문제를 구분하는 데 도움을 준다.

연결 장치의 수가 증가하면 확장성(Scalability)을 고려해야 한다. 소수의 센서를 위해 설계된 시스템은 대규모 산업 또는 도시 네트워크에서 생성되는 수백만 개의 메시지를 처리하지 못할 수 있다. 분산 메시지 브로커(Distributed Message Broker), 분할된 데이터 스트림(Partitioned Data Stream), 병렬 처리(Parallel Processing), 수평 확장 가능한 저장 시스템(Horizontally Scalable Storage System)은 증가하는 작업량을 관리하는 데 도움을 준다. 용량 계획(Capacity Planning)에서는 장치의 수뿐만 아니라 샘플링 속도, 메시지 크기, 전송 패턴, 보존 기간, 최대 통신량(Peak Communication Volume)도 고려해야 한다.

IoT 데이터 수집에서는 연결된 장치와 통신 채널이 시스템을 무단 접근에 노출할 수 있으므로 보안(Security)이 필수적이다. 인증(Authentication)은 장치의 신원을 확인하며, 권한 부여(Authorization)는 어떤 장치와 서비스가 정보를 발행, 구독 또는 조회할 수 있는지를 결정한다. 암호화(Encryption)는 전송 중인 데이터를 보호하며, 안전한 자격 증명 관리(Secure Credential Management)는 접근 권한이 침해될 위험을 줄인다. 펌웨어 업데이트(Firmware Update), 네트워크 분할(Network Segmentation), 접근 로그(Access Log), 장치 수명주기 관리(Device Lifecycle Management)도 분산된 IoT 환경의 보안 강화에 기여한다.

연결 장치가 개인, 가정, 작업장과 관련된 정보를 수집하는 경우 개인정보 보호(Privacy)도 중요하다. 위치 기록(Location Record), 웨어러블 센서 측정값, 스마트 빌딩 정보는 처음에는 운영 목적으로 수집되더라도 민감한 행동 패턴을 드러낼 수 있다. 따라서 데이터 수집은 명확하게 정의된 목적, 적절한 보존 정책, 접근 제한, 관련 개인정보 보호 요구사항을 따라야 한다. 정당한 분석 목적에 필요한 정보만 수집하면 불필요한 정보 노출을 줄이고 책임 있는 데이터 거버넌스(Data Governance)를 지원할 수 있다.

인공지능(Artificial Intelligence) 응용을 위해서는 수집된 데이터셋이 재현 가능한 모델 개발(Reproducible Model Development)을 지원할 수 있도록 충분한 맥락을 보존해야 한다. 장치 식별자, 타임스탬프, 측정 단위, 샘플링 간격, 센서 구성, 관련 작동 조건은 모두 모델의 해석에 영향을 줄 수 있다. 데이터 계보(Data Lineage)는 관측값이 어디에서 생성되었는지, 어떤 방식으로 전송되었는지, 어떤 전처리 작업(Preprocessing Operation)이 적용되었는지를 기록해야 한다. 버전이 관리되는 데이터셋(Versioned Dataset)과 문서화된 수집 설정은 모델 학습과 평가를 일관되게 반복할 수 있도록 한다.

원시 센서 관측값을 머신러닝 데이터셋으로 전환하려면 추가적인 데이터 준비(Data Preparation)가 필요하다. 서로 다른 장치에서 수집된 측정값은 단위, 샘플링 주파수, 명명 규칙(Naming Convention)이 서로 다를 수 있다. 결측값 처리(Missing-Value Handling), 중복 제거(Duplicate Removal), 노이즈 평가(Noise Assessment), 정규화(Normalization), 특성 엔지니어링(Feature Engineering)은 후속 모델에 사용할 일관된 입력 데이터를 구축하는 데 도움을 준다. 이러한 작업은 센서 및 IoT 데이터 수집을 보다 광범위한 데이터 엔지니어링 워크플로(Data Engineering Workflow)의 다음 단계인 데이터 정제(Data Cleaning) 및 레이블링(Labeling)과 연결한다. 원래의 측정값은 데이터 변환 과정을 검토하거나 수정할 수 있도록 추적 가능한 상태로 보존해야 한다.

센서 데이터의 레이블링(Labeling)은 측정 신호에 직접 표현되지 않은 이벤트에 따라 측정값의 의미가 달라질 수 있으므로 추가적인 운영 지식이 필요하다. 유지보수 보고서(Maintenance Report), 운영자 주석(Operator Annotation), 생산 기록(Production Record), 확인된 장비 고장 기록은 지도학습(Supervised Learning)을 위한 센서 데이터의 레이블을 제공할 수 있다. 이러한 기록을 센서 관측값과 연결할 때는 정확한 이벤트 타임스탬프가 특히 중요하다. 기록의 시간적 정렬이 잘못되면 잘못된 레이블이 생성되고, 해당 데이터로 학습한 모델의 신뢰성이 저하될 수 있다.

궁극적으로 센서, 로그, IoT 데이터 수집은 물리적 환경과 지능형 디지털 시스템(Intelligent Digital System)을 연결하는 기반을 구축한다. 센서는 측정 가능한 물리적 상태를 포착하고, 로그는 시스템 이벤트를 설명하며, 통신 인프라(Communication Infrastructure)는 이러한 관측값을 처리 및 저장 플랫폼으로 전달한다. 신뢰할 수 있는 데이터 수집을 위해서는 샘플링, 타임스탬프, 장치 메타데이터, 네트워크 동작, 데이터 품질, 동기화, 보안, 확장성을 세심하게 관리해야 한다. 이러한 요소를 체계적으로 관리하면 지속적으로 생성되는 운영 정보를 모니터링, 이상 탐지, 예측 유지보수, 시계열 예측 및 다양한 인공지능 응용 분야에 활용할 수 있다.

## 01.08 Data Collection Ethics

![](images/image9.png){width="7.268055555555556in" height="7.268055555555556in"}

사용 가능한 교육과정 구조에서는 01_08_Data_Collection_Ethics가 01장 데이터 수집(Data Collection)의 마지막 주제로 구성되어 있음을 확인할 수 있다. 다만 이 폴더에 포함된 세부 하위 주제 목록은 별도로 제공되지 않았다. 따라서 다음 설명은 데이터 수집의 핵심 윤리 원칙과 구조화 데이터(Structured Data), 텍스트(Text), 이미지(Image), 비디오(Video), API, 웹 데이터(Web Data), 센서 기반 사물인터넷(IoT) 데이터 등 앞선 주제와의 연관성을 중심으로 구성한다.

데이터 수집(Data Collection)은 단순히 다양한 출처에서 정보를 확보하는 기술적 과정만을 의미하지 않는다. 데이터 수집은 개인, 조직, 공동체, 사회에 영향을 미치는 활동이기도 하다. 모든 데이터셋(Dataset)에는 출처, 수집 목적, 잠재적인 영향이 존재한다. 윤리적인 데이터 수집을 위해서는 정보를 수집하기 전에 이러한 요소를 이해해야 한다. 기술적으로 성공한 수집 과정이라도 개인정보 보호를 침해하거나, 동의를 무시하거나, 부당한 위험을 발생시키거나, 사람들이 합리적으로 예상하지 못한 방식으로 정보를 사용한다면 적절하지 않을 수 있다.

가장 중요한 원칙 중 하나는 개인정보 보호(Privacy)에 대한 존중이다. 개인정보(Personal Information)에는 이름, 주소, 전화번호, 이메일 주소, 식별번호, 금융 기록, 위치 이력, 사진, 온라인 활동 등이 포함될 수 있다. 개인을 직접 식별하지 못하는 정보라도 다른 데이터셋과 결합하면 개인을 식별할 수 있다. 데이터 수집자는 정보가 개인을 직접 또는 간접적으로 식별할 수 있는지 검토하고, 의도한 작업에 불필요한 개인정보는 수집하지 않아야 한다.

데이터 최소화(Data Minimization) 원칙은 명확하게 정의된 목적을 달성하는 데 필요한 정보만 수집하는 것을 의미한다. 단지 정보에 접근할 수 있다는 이유만으로 모든 항목을 수집해서는 안 된다. 과도한 데이터 수집은 저장 비용, 보안 위험, 예상하지 못한 오용 가능성을 증가시킨다. 예를 들어 웹사이트 성능을 분석하는 프로젝트에서는 페이지 접근 횟수와 응답 시간이 필요할 수 있지만, 방문자의 전체 이름, 정확한 위치, 비공개 검색 기록까지 필요하지는 않을 수 있다. 수집 범위를 제한하면 불필요한 정보 노출을 줄일 수 있다.

동의(Consent)는 개인에 관한 정보를 수집할 때 고려해야 하는 또 다른 기본 요건이다. 사람들은 어떤 정보가 수집되는지, 왜 필요한지, 어떻게 사용되는지, 다른 조직과 공유되는지를 이해할 수 있어야 한다. 동의는 충분한 정보를 바탕으로 구체적이고 자발적으로 이루어져야 하며, 이해하기 어려운 고지문에 숨겨지거나 불필요한 조건을 통해 강요되어서는 안 된다. 동의가 필요한 경우 데이터 수집자는 실질적인 철회 방법을 제공해야 하며, 동의 철회에 따른 결과도 존중해야 한다.

투명성(Transparency)은 일반 사용자도 이해할 수 있는 언어로 데이터 수집 방식을 설명하는 것을 의미한다. 조직은 수집하는 정보의 유형, 정보가 수집되는 출처, 처리 목적, 정보를 전달받을 수 있는 주체를 명확하게 설명해야 한다. 개인정보 처리방침(Privacy Notice)을 사용자가 읽기 어려운 법률 문서로만 취급해서는 안 된다. 명확한 설명은 사람들이 충분한 정보를 바탕으로 의사결정을 내릴 수 있도록 돕고, 데이터를 제공하는 사람과 처리하는 조직 사이에 책임 있는 관계를 형성한다.

공개 웹사이트에서 데이터를 수집할 때도 특별한 주의가 필요하다. 정보가 공개적으로 표시되어 있다고 해서 이를 제한 없이 수집하고, 저장하고, 결합하고, 재배포할 수 있다는 의미는 아니다. 웹 스크래핑(Web Scraping) 프로젝트에서는 웹사이트 이용약관(Terms of Service), 관련 법률, 저작권(Copyright), 데이터베이스 권리(Database Rights), robots.txt 지침, 웹사이트 운영자와 사용자의 합리적인 기대를 고려해야 한다. 수집자는 접근이 제한된 영역에 접근하거나, 인증 절차를 우회하거나, 웹사이트의 정상적인 운영을 방해하는 기술적 방법을 사용하지 않아야 한다.

동일한 고려 사항은 API 기반 데이터 수집(API-Based Data Collection)에도 적용된다. API는 정보를 구조화된 방식으로 가져오는 방법을 제공하지만, 접근 권한이 있다고 해서 반환된 데이터를 무제한으로 사용할 수 있다는 의미는 아니다. API 키(API Key), 인증 토큰(Authentication Token), 사용량 제한(Usage Limit), 라이선스 조건(Licensing Condition), 데이터 공유 계약(Data-Sharing Agreement)은 중요한 사용 범위를 규정한다. 개발자는 제공자의 문서와 허용된 사용 목적을 따라야 한다. 또한 인증 정보를 안전하게 보호하고, 비공개 응답 데이터가 외부에 노출되지 않도록 하며, 적절한 승인 없이 수집한 데이터를 관련 없는 서비스로 이전하지 않아야 한다.

텍스트(Text), 이미지(Image), 비디오(Video) 수집은 개인 식별 정보, 저작권 보호 자료, 민감한 정보가 포함될 수 있기 때문에 추가적인 윤리적 문제를 발생시킨다. 사진에는 얼굴, 차량 번호판, 사적인 장소, 기타 식별 정보가 포함될 수 있다. 비디오에는 촬영이나 분석 대상이 될 것이라고 예상하지 못한 사람들의 모습이나 활동이 기록될 수 있다. 텍스트 문서에는 개인적인 대화, 기밀 비즈니스 정보, 저작권이 있는 문장이 포함될 수 있다. 이러한 자료를 수집하기 전에 프로젝트는 사용 허가, 소유권, 수집 목적, 처리로 인해 발생할 수 있는 결과를 평가해야 한다.

센서(Sensor)와 사물인터넷(Internet of Things, IoT) 데이터 역시 신중하게 다루어야 한다. 스마트 기기는 위치, 움직임, 온도, 활동, 환경 상태, 장비 사용량 등을 지속적으로 기록할 수 있다. 일부 측정값은 익명으로 보일 수 있지만, 장기간에 걸쳐 분석하면 개인의 생활 패턴을 드러낼 수 있다. 예를 들어 전력 소비 패턴은 특정 가구의 재실 여부를 나타낼 수 있다. 위치 기록은 민감한 장소에 대한 방문 정보를 드러낼 수 있다. 따라서 윤리적인 데이터 수집에서는 원래의 센서 측정값뿐 아니라 다른 정보와 결합했을 때 추론할 수 있는 내용도 고려해야 한다.

익명화(Anonymization)와 가명화(Pseudonymization)는 개인정보 위험을 줄이는 데 유용하지만 서로 동일한 개념은 아니다. 익명화는 결과 데이터에서 개인을 합리적으로 식별할 수 없도록 식별 정보를 제거하는 것을 목표로 한다. 가명화는 직접적인 식별자를 코드나 대체 값으로 변경하지만, 별도로 보관된 키(Key)를 통해 다시 식별할 수 있는 가능성이 남아 있다. 따라서 가명 처리된 데이터도 적절한 보호를 계속 받아야 한다. 익명화된 데이터셋도 서로 무해해 보이는 속성들이 결합되면 개인의 신원이 드러날 수 있으므로 신중하게 평가해야 한다.

데이터 보안(Data Security)은 정보가 승인 없이 접근, 수정, 공개 또는 파기될 때 피해가 발생할 수 있기 때문에 윤리적인 데이터 수집의 필수 요소이다. 조직은 수집, 전송, 저장, 처리, 공유, 삭제를 포함한 전체 데이터 생명주기(Data Lifecycle)에 적절한 보호 조치를 적용해야 한다. 일반적인 보안 조치에는 암호화(Encryption), 접근 제어(Access Control), 안전한 인증(Secure Authentication), 네트워크 보호(Network Protection), 감사 로그(Audit Log), 정기적인 보안 검토(Security Review)가 포함된다. 민감한 정보는 실제로 해당 정보가 필요한 승인된 사람과 시스템만 접근할 수 있어야 한다.

보존 정책(Retention Policy)은 수집된 정보를 얼마나 오랫동안 보관할 것인지 결정한다. 저장 공간이 충분하다는 이유만으로 데이터를 무기한 보관해서는 안 된다. 각 프로젝트는 수집 목적, 법적 의무, 운영상의 요구 사항, 사용자 기대를 고려하여 합리적인 보존 기간을 정의해야 한다. 정보가 더 이상 필요하지 않으면 안전하게 삭제하거나 적절한 경우 되돌릴 수 없는 방식으로 익명화해야 한다. 삭제 절차를 구현할 때는 백업(Backup), 임시 파일(Temporary File), 내보낸 데이터셋(Exported Dataset), 외부 제공업체가 보유한 복사본도 고려해야 한다.

윤리적인 데이터 수집은 공정성(Fairness)과 차별(Discrimination) 문제도 다루어야 한다. 데이터셋은 과거의 불평등, 기술 접근성의 차이, 특정 집단의 체계적인 과소 대표를 반영할 수 있다. 쉽게 접근할 수 있는 출처에만 의존하는 수집 과정은 경험이나 의견이 상대적으로 드러나지 않는 사람들을 제외할 수 있다. 예를 들어 온라인 플랫폼에서 수집한 데이터셋은 해당 서비스를 거의 이용하지 않는 사람들을 충분히 대표하지 못할 수 있다. 이러한 한계는 이후의 통계 분석과 머신러닝 모델에 영향을 미쳐 일부 집단에서는 잘 작동하지만 다른 집단에서는 성능이 떨어지는 결과를 초래할 수 있다.

편향(Bias)은 데이터 출처의 선택, 샘플링 방법(Sampling Method), 측정 방식, 라벨링 결정(Labeling Decision), 누락된 정보 등을 통해 데이터셋에 유입될 수 있다. 따라서 윤리적인 데이터 수집에서는 누가 데이터에 포함되어 있고, 누가 제외되어 있으며, 그 이유가 무엇인지 검토해야 한다. 데이터 수집자는 데이터셋이 모든 집단을 보편적으로 대표하는 것처럼 제시하기보다는 샘플링 기준과 알려진 한계를 문서화해야 한다. 적절한 경우 관련 인구 집단별 데이터 포함 범위를 평가하고, 명확한 정당성과 적절한 보호 조치 없이 민감한 속성을 사용하지 않아야 한다.

데이터 소유권(Data Ownership)과 지식재산권(Intellectual Property)도 중요한 고려 사항이다. 정보는 개인, 기업, 연구자, 공공기관, 온라인 공동체 등에 의해 생성될 수 있으며, 데이터의 유형에 따라 서로 다른 권리가 적용될 수 있다. 저작권(Copyright)은 독창적인 텍스트, 이미지, 비디오 및 기타 창작물을 보호할 수 있다. 라이선스(License)는 특정 방식의 재사용을 허용하면서 상업적 배포나 수정은 제한할 수 있다. 외부 자료를 데이터셋에 포함하기 전에 수집자는 해당 자료의 출처, 적용되는 라이선스, 출처 표시 요건, 허용된 사용 범위를 확인해야 한다.

목적 제한(Purpose Limitation) 원칙은 수집된 정보를 명확하게 정의되고 적절하게 고지된 목적에 한해서 사용해야 한다는 의미이다. 한 가지 활동을 위해 확보한 데이터를 자동으로 관련 없는 다른 목적으로 재사용해서는 안 된다. 예를 들어 교통 서비스 개선을 위해 수집한 정보를 광고 시스템으로 이전하려면 해당 추가 사용이 합법적인지, 원래 목적과 양립할 수 있는지, 사용자 기대에 부합하는지 검토해야 한다. 새로운 사용 목적에 따라 추가적인 고지, 동의 또는 다른 적법한 처리 근거가 필요할 수 있다.

책임 있는 데이터 공유(Responsible Data Sharing)에도 동일한 주의가 필요하다. 연구 파트너, 공급업체, 고객, 공개 저장소와 데이터셋을 공유하면 가치를 창출할 수 있지만, 동시에 정보에 접근할 수 있는 사람과 시스템의 범위가 확대된다. 데이터를 공유하기 전에 조직은 수신자, 사용 목적, 보안 체계, 라이선스 조건, 재식별 위험(Re-identification Risk)을 평가해야 한다. 데이터 공유 계약(Data-Sharing Agreement)은 책임, 허용된 사용 범위, 보존 기간, 보안 사고 또는 무단 공개 발생 시의 대응 절차를 명확하게 정의해야 한다.

법률 준수(Legal Compliance)는 필수적인 기반이지만, 윤리적 책임은 단순히 규정을 따르는 것보다 더 넓은 개념이다. 데이터 보호 법률(Data Protection Law)은 국가와 지역에 따라 다르며, 개인의 위치, 조직의 소재지, 데이터 처리 활동에 따라 적용 요건이 달라질 수 있다. 유럽연합(European Union)의 일반개인정보보호법(General Data Protection Regulation, GDPR)과 같은 규정은 적법한 처리, 투명성, 개인의 권리, 책임성에 관한 중요한 원칙을 제시한다. 조직은 자신의 활동에 적용되는 법률을 파악하고, 필요한 경우 자격을 갖춘 법률 전문가의 지침을 받아야 한다.

윤리적 책임에는 정보가 원래 생성된 맥락을 존중하는 것도 포함된다. 소셜 미디어(Social Media), 온라인 포럼(Online Forum), 교육 플랫폼(Educational Platform), 커뮤니티 웹사이트(Community Website)에서 수집한 데이터에는 제한된 대상에게만 공유할 목적으로 작성된 개인적인 경험이 포함될 수 있다. 이러한 정보를 대규모 프로파일링(Profiling)이나 자동화된 의사결정(Automated Decision-Making)에 재사용하면 해당 자료에 기술적으로 접근할 수 있더라도 사람들의 합리적인 기대를 위반할 수 있다. 연구자와 개발자는 수집 방법이 취약한 개인을 노출하거나, 참여를 위축시키거나, 원래 기여자들이 예상하지 못한 결과를 초래할 수 있는지 고려해야 한다.

머신러닝(Machine Learning) 프로젝트에서는 윤리적인 데이터 수집이 모델 개발의 모든 단계에 영향을 미친다. 학습 데이터(Training Data)에는 개인정보, 저작권이 있는 자료, 부정확한 라벨, 유해한 고정관념, 의도한 대상 집단을 충분히 대표하지 못하는 사례가 포함될 수 있다. 이러한 문제는 데이터가 결합되고 변환되어 배포된 이후에는 수정하기 어려워질 수 있다. 책임 있는 프로젝트는 학습이 시작되기 전에 데이터 수집 요건을 수립하고, 데이터의 출처, 사용 권한, 전처리 과정, 알려진 한계를 기록하고 보존해야 한다.

데이터 계보(Data Provenance)는 정보의 출처와 변환 과정을 기록하는 것이다. 유용한 데이터 계보 기록에는 원본 시스템, 수집 날짜, 수집 방법, 책임 조직, 라이선스, 동의 상태, 처리 이력, 데이터셋 버전 등이 포함될 수 있다. 이러한 정보는 팀이 오류를 조사하고, 사용 권한을 확인하고, 결과를 재현하고, 특정 레코드와 관련된 요청에 대응하는 데 도움을 준다. 또한 데이터셋이 새로운 프로젝트에 계속 적합한지, 아니면 추가적인 검토가 필요한지 판단하기도 쉬워진다.

윤리적인 데이터 수집 정책(Data Collection Policy)은 일반적인 원칙을 실제 업무 절차로 전환한다. 이 정책은 허용되는 데이터 출처, 수집 목적, 필요한 사용 권한, 민감한 데이터에 대한 제한, 보안 통제, 보존 기간, 공유 조건, 책임 범위를 정의해야 한다. 또한 예외 사항을 어떻게 검토하고 승인하는지도 설명해야 한다. 명확한 절차는 프로젝트 진행 압박 속에서 개발자 개인이 일관성 없는 결정을 내릴 가능성을 줄인다. 이를 통해 조직은 윤리적 고려 사항이 일반적인 엔지니어링 업무의 일부임을 입증할 수 있다.

조직은 민감하거나 대규모로 데이터를 수집하는 프로젝트를 시작하기 전에 위험 평가(Risk Assessment)를 수행해야 한다. 위험 평가는 수집하는 정보, 영향을 받을 수 있는 사람, 오용으로 발생할 수 있는 결과, 피해를 줄이기 위해 필요한 보호 조치를 검토한다. 아동, 직원, 환자, 취약한 공동체 또는 차별이나 기타 불리한 결과에 노출될 수 있는 사람들의 정보를 수집하는 경우에는 특히 주의해야 한다. 수집 목적, 출처 또는 규모가 변경되면 위험 평가도 갱신해야 한다.

윤리적 검토(Ethical Review)는 데이터 수집이 시작된 이후에도 계속되어야 한다. 데이터 출처는 정책을 변경할 수 있고, API는 새로운 필드를 추가할 수 있으며, 웹사이트는 접근 조건을 변경할 수 있다. 또한 데이터셋에는 원래 계획에 포함되지 않았던 정보가 점진적으로 축적될 수 있다. 정기적인 감사(Audit)를 수행하면 예상하지 못한 개인정보, 과도한 데이터 보존, 승인되지 않은 접근, 데이터 품질이나 대표성의 변화 등을 발견할 수 있다. 팀은 우려 사항을 보고하고 개인이나 데이터 제공자의 불만에 대응할 수 있는 절차도 마련해야 한다.

실제 구현은 각 데이터 수집 작업을 시작하기 전에 간단한 검토를 수행하는 것부터 시작할 수 있다. 개발자는 프로젝트의 목적을 확인하고, 실제로 필요한 필드를 결정하며, 데이터 출처가 의도한 접근을 허용하는지 검증하고, 수집된 데이터를 어떻게 보호할 것인지 정해야 한다. 관련된 사용 권한과 제한 사항을 기록하고, 가능하면 불필요한 식별자를 제거하며, 수집 스크립트가 기밀 정보를 실수로 확보하지 않는지 테스트해야 한다. 이러한 단계는 윤리적 요구 사항을 최종적인 행정 검토가 아니라 기술적 업무 흐름의 일부로 만든다.

Python 기반 데이터 엔지니어링에서는 윤리적 통제(Ethical Control)를 데이터 수집 파이프라인(Data Collection Pipeline)에 직접 통합할 수 있다. 프로그램은 수집할 필드를 제한하고, 승인된 기준에 따라 레코드를 필터링하고, 식별자를 마스킹(Masking)하며, 예상하지 못한 민감한 값이 포함된 데이터를 거부할 수 있다. 설정 파일(Configuration File)은 허용된 엔드포인트(Endpoint)와 수집 일정을 정의할 수 있으며, 로깅 시스템(Logging System)은 비공개 내용을 불필요하게 복제하지 않으면서 접근 이벤트를 기록할 수 있다. 자동화된 검증(Automated Validation)을 통해 데이터셋에 원래의 수집 명세(Collection Specification)에 포함되지 않은 필드가 존재하는지도 탐지할 수 있다.

데이터 수집 윤리(Data Collection Ethics)의 궁극적인 목표는 사람을 존중하고, 신뢰를 유지하며, 피할 수 있는 피해를 줄이는 방식으로 정보를 수집하고 사용하는 것이다. 훌륭한 데이터 엔지니어링은 수집 속도, 데이터셋 크기, 기술적 정확성만으로 평가되지 않는다. 데이터가 적절한 방법으로 확보되었는지, 사용 목적이 정당한지, 위험이 통제되고 있는지, 영향을 받는 사람들이 공정하게 대우받는지도 중요하다. 따라서 윤리적 원칙은 데이터 출처의 선택부터 장기 보관, 공유, 분석, 삭제에 이르기까지 전체 데이터 생명주기를 이끄는 기준이 되어야 한다.
