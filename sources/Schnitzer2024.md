---
quickref: "Schnitzer2024"
title: "AI Hazard Management: A Framework for the Systematic Management of Root Causes for AI Risks"
year: 2024
authors: "Schnitzer et al."
type: "Journal Article"
doi: "https://doi.org/10.48550/arXiv.2310.16727"
risk_count: 37
---

# AI Hazard Management: A Framework for the Systematic Management of Root Causes for AI Risks

| Field | Value |
|:------|:------|
| Authors | Schnitzer, R., Hapfelmeier, A., Gaube, S., & Zillner, S. |
| Year | 2024 |
| Type | Journal Article |
| DOI | https://doi.org/10.48550/arXiv.2310.16727 |
| URL | https://link.springer.com/chapter/10.1007/978-981-99-9836-4_27#Tab1 |
| Citations | 4.0 |

**Total risks extracted: 37**

---

## Inadequate specification of ODD
> Entity: 1 - Human | Intent: 2 - Unintentional | Timing: 1 - Pre-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.3 > Lack of capability or robustness

"The operational design domain (ODD) is a technical description of the application’s operational environment, initially conceptualized for autonomous driving systems. An inadequate specification of the ODD limits essential functions such as testing the learned functionality and out-of-distribution detection."

## Inappropriate degree of automation
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.2 > AI possessing dangerous capabilities

"The AI application’s degree of automation ranges from no automation to fully autonomous. AI applications with a high degree of automation may exhibit unexpected behaviour and pose risks in terms of their reliability and safety."

## Inadequate planning of performance requirements
> Entity: 1 - Human | Intent: 2 - Unintentional | Timing: 1 - Pre-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.3 > Lack of capability or robustness

"The expected performance of the AI system should be planned adequately. Hereby, an important aspect is that chosen performance metrics are meaningful for presenting the intended functionality. Otherwise, expectations and safety requirements can be unfulfillable at later life cycle stages."

## Insufficient AI development documentation
> Entity: 1 - Human | Intent: 3 - Other | Timing: 1 - Pre-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.4 > Lack of transparency or interpretability

"Throughout the development of an AI system, it is vital to document every decision and action taken. This is not only essential to optimize the development process itself but also required for the auditability of the AI system."

## Inappropriate degree of transparency to end users
> Entity: 1 - Human | Intent: 3 - Other | Timing: 1 - Pre-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.4 > Lack of transparency or interpretability

"The transparency to end users of the AI system increases the user’s trust in the AI application. If not adequately integrated into the design, this might prevent the proper operation and cause potential misuse of the AI application."

## Missing requirements for the implemented hardware
> Entity: 4 - Not coded | Intent: 4 - Not coded | Timing: 4 - Not coded

"The development and operation of an AI system can require significant amounts of (computational) power. If not considered in the hardware selection, this can become an issue in development and operation."

## Choice of untrustworthy data source
> Entity: 1 - Human | Intent: 2 - Unintentional | Timing: 1 - Pre-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.0 > AI system safety, failures, & limitations

"The choice of a trustworthy data source is a first prerequisite in order to fulfill data quality requirements. This is especially the case if third-party data sources are used to develop the AI system."

## Lack of data understanding
> Entity: 1 - Human | Intent: 2 - Unintentional | Timing: 1 - Pre-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.0 > AI system safety, failures, & limitations

"The correct understanding of the used data for developing an AI system is a prerequisite to avoid data shortcomings and hinders the development of an AI system which is best suiting for the intended functionality."

## Discriminative data bias
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.1 > Unfair discrimination and misrepresentation

"Discriminative data bias describes the systematic discrimination of groups of persons in the form of data shortcomings, such as distributional representation or incorrectness. Data bias can manifest in the model and lead to unfair decisions if not appropriately treated. Note, that the term bias is often used in other contexts, such as data representation. However, these issues are treated by other AI hazards in this list."

## Harming users’ data privacy
> Entity: 3 - Other | Intent: 3 - Other | Timing: 3 - Other
>
> Domain: 2. Privacy & Security | Sub-domain: 2.1 > Compromise of privacy by leaking or correctly inferring sensitive information

"Modern AI systems rely on large amounts of data. If this includes personal data about individuals, the risk of harming the privacy of persons arises."

## Incorrect data labels
> Entity: 1 - Human | Intent: 2 - Unintentional | Timing: 1 - Pre-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.3 > Lack of capability or robustness

"Data labels are essential for any supervised learning algorithm since they preset the result of the learning process. If the correctness of the data labels is not given, the AI system is prevented from learning the ground truth and therefore the intended functionality."

## Data poisoning
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 1 - Pre-deployment
>
> Domain: 2. Privacy & Security | Sub-domain: 2.2 > AI system security vulnerabilities and attacks

"Data poisoning describes an attack in the form of an injection of malicious data into the training set. If not prevented, this attack leads the AI system to learn unintended behavior."

## Insufficient data representation
> Entity: 3 - Other | Intent: 3 - Other | Timing: 1 - Pre-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.3 > Lack of capability or robustness

"The distribution of the data used for training a model should match the operational data ́s distribution while consisting of sufficiently many samples. An important aspect of matching distributions between training and operational data is that also data which is rarely confronting the AI system in operation is represented in the training data."

## Problems of synthetic data
> Entity: 3 - Other | Intent: 3 - Other | Timing: 1 - Pre-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.3 > Lack of capability or robustness

"In the case of sparse data quantity, the simulation or generation of data is a valid alternative. However, it is essential to make sure that the simulated data is sufficiently similar to real data, especially in the way the AI system perceives them. Otherwise, generalization to operational data and reliable operational behavior can not be guaranteed."

## Inappropriate data splitting
> Entity: 1 - Human | Intent: 3 - Other | Timing: 1 - Pre-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.0 > AI system safety, failures, & limitations

"In data-driven AI development, the annotated data set is commonly split into training, validation, and test sets, whereby it is essential that the latter is not used for development but only for evaluation. Using the test set for training manipulates the testing strategy, which is the basis of the system’s quality assurance."

## Poor model design choices
> Entity: 1 - Human | Intent: 2 - Unintentional | Timing: 1 - Pre-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.3 > Lack of capability or robustness

"The model specifications have significant impact on the functionality of an AI system. The developer mak- ing wrong decisions might cause the AI system to behave biased and unreliable."

## Over- and underfitting
> Entity: 3 - Other | Intent: 3 - Other | Timing: 3 - Other
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.3 > Lack of capability or robustness

"Over- and underfitting describe the over or insufficient adaption of a model to training data. Both phenomena can cause an AI system to behave unreliably if confronted with operational data."

## Lack of explainability
> Entity: 3 - Other | Intent: 3 - Other | Timing: 3 - Other
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.4 > Lack of transparency or interpretability

"The explainability of AI systems based on so-called black-box models is often limited. This opaqueness of AI systems can prevent developers from detecting shortcomings in the data or the model itself and decrease the performance and safety levels of the AI system."

## Unreliability in corner cases
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 3 - Other
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.3 > Lack of capability or robustness

"AI systems tend to show unreliable behavior when confronted with rare or ambiguous input data, also called corner cases. Therefore, the controlled behavior is required whenever the AI system is faces a corner case."

## Lack of robustness
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 3 - Other
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.3 > Lack of capability or robustness

"Robustness characterizes the resilience of an AI system’s output against minor changes in the input domain. A great variation in an AI system’s response to small input changes indicates unreliable outputs."

## Uncertainty concerns
> Entity: 1 - Human | Intent: 2 - Unintentional | Timing: 1 - Pre-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.0 > AI system safety, failures, & limitations

"AI systems should be able not only to return output for a given instance but also to provide a corresponding level of confidence. If such a method is not implemented or not working correctly, this can have a negative impact on performance and safety."

## Operational data issues
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.3 > Lack of capability or robustness

"Until the deployment of the AI application into its operational environment, the AI system has been tested with a test set that aims to approximate the distribution of operational data. However, an unexpected deviation in this approximation can cause an AI application to behave unreliably. Therefore, its behavior under confrontation with operational data needs to be evaluated."

## Data drift
> Entity: 3 - Other | Intent: 3 - Other | Timing: 2 - Post-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.3 > Lack of capability or robustness

"Data drift is a phenomenon in that distribution of operational input data departs from those used during training. This can cause a degradation in performance."

## Concept drift
> Entity: 3 - Other | Intent: 3 - Other | Timing: 3 - Other
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.4 > Lack of transparency or interpretability

"Concept drift refers to a change in the rela- tionship between input variables and model output. If not treated appropriately, concept drift can reduce the reliability of AI systems."

## AI lifecycle stage
> Entity: 4 - Not coded | Intent: 4 - Not coded | Timing: 3 - Other

"The first axis pertains to the life cycle of the AI system, as AI hazards may materialize during various phases of an AI system’s life cycle. For instance, issues triggered by bias in training data emerge during the data collection and preparation stages. On the other hand, data drift serves as an example of an AI hazard that arises during the AI system’s operation. Additionally, certain AI hazards may span multiple phases of the AI system, such as ”lack of data understanding”. This is because a proper understanding of the data by the AI developer is required in the data collection and preparation stage but also in the modeling stage."

### (1) Scoping
> Entity: 4 - Not coded | Intent: 4 - Not coded | Timing: 1 - Pre-deployment

"A majority of them possess an initial stage devoted to the planning and scoping of the AI system."

### (2) Data collection and preparation
> Entity: 4 - Not coded | Intent: 4 - Not coded | Timing: 1 - Pre-deployment

### (3) Modeling
> Entity: 4 - Not coded | Intent: 4 - Not coded | Timing: 1 - Pre-deployment

### (4) Evaluation and deployment
> Entity: 4 - Not coded | Intent: 4 - Not coded | Timing: 2 - Post-deployment

### (5) Monitoring and maintenance
> Entity: 4 - Not coded | Intent: 4 - Not coded | Timing: 2 - Post-deployment

"Conclusively, the AI life cycle model terminates with the maintenance and monitoring stage, which aligns with the referenced models."

## Mode
> Entity: 4 - Not coded | Intent: 4 - Not coded | Timing: 4 - Not coded

"The second axis of the taxonomy pertains to the mode of an AI hazard, which determines with what methods to assess and treat AI hazards. We distinguish among three distinct classes: technological, socio-technological, and procedural."

### Technical
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 1 - Pre-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.3 > Lack of capability or robustness

"Technical AI hazards are the root causes of technical deficiencies in the AI system. An example of such an AI hazard is overfitting, which describes a model’s excessive adaptation to the training dataset. Quantitative methods to assess (metrics) and treat (mitigation means) exist for technical AI hazards, which might be performed automatically. In case of overfitting, metrics are based on the comparison of performance between the training and validation datasets, and mitigation means may include regularization techniques, among others."

### Socio-technical
> Entity: 1 - Human | Intent: 3 - Other | Timing: 3 - Other

"In contrast to technical AI hazards, socio-technical hazards also require hu- man input related to social and cultural aspects [45]. Human judgment must be employed when deciding on quantification and treatment methods. For instance, AI hazards concerning discrimination and privacy, which are abstract concepts lacking a uniform technical definition, further complicate a clear quantification of the associated risks. Although quantitative methods exist to assess and treat these AI hazards, they require coordination with social and cultural values [27]."

### Procedural
> Entity: 1 - Human | Intent: 2 - Unintentional | Timing: 1 - Pre-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.3 > Lack of capability or robustness

"The third class encompasses procedural AI hazards. These pertain to issues arising from processes and actions made by individuals involved in the develop- ment process. Such hazards are not readily quantifiable and necessitate alter- native mitigation strategies. An example of such an AI hazard would be ”poor model design choices,” which could be expressed, for instance, through a devel- oper’s decision to select an unsuitable AI model for a given problem. Due to the challenges in quantifying and mitigating these issues, qualitative approaches must be employed. In the case of the aforementioned example, a potential strat- egy might involve requiring the AI developer to provide a documented rationale for their choice."

## Level
> Entity: 1 - Human | Intent: 3 - Other | Timing: 3 - Other

"The third axis of the taxonomy pertains to the level, which differentiates between the AI application and system levels, as they are defined in Section 3. Allocating an AI hazard to its level helps to determine the level at which an action is required. This consequently sets the basis for who is supposed to act."

### AI application
> Entity: 1 - Human | Intent: 3 - Other | Timing: 3 - Other

"For instance, the main person responsible for an AI hazard manifesting on the AI system level would be the AI developer, whereas an AI hazard affecting the whole AI application requires a more diverse group, including domain experts."

### AI system
> Entity: 1 - Human | Intent: 3 - Other | Timing: 3 - Other

"For instance, the main person responsible for an AI hazard manifesting on the AI system level would be the AI developer, whereas an AI hazard affecting the whole AI application requires a more diverse group, including domain experts."
