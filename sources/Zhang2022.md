---
quickref: "Zhang2022"
title: "Towards risk-aware artificial intelligence and machine learning systems: An overview"
year: 2022
authors: "Zhang et al."
type: "Journal Article"
doi: "10.1016/j.dss.2022.113800"
risk_count: 9
---

# Towards risk-aware artificial intelligence and machine learning systems: An overview

| Field | Value |
|:------|:------|
| Authors | Zhang X, Chan FT, Yan C, Bose I |
| Year | 2022 |
| Type | Journal Article |
| DOI | 10.1016/j.dss.2022.113800 |
| URL | https://doi.org/10.1016/j.dss.2022.113800 |
| Citations | 43.0 |

**Total risks extracted: 9**

---

## Data-level risk
> Entity: 4 - Not coded | Intent: 4 - Not coded | Timing: 4 - Not coded

N/A

### Data bias
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 1 - Pre-deployment
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.1 > Unfair discrimination and misrepresentation

"Specifically, data bias refers to certain groups or certain types of elements that are over-weighted or over-represented than others in AI/ ML models, or variables that are crucial to characterize a phenomenon of interest, but are not properly captured by the learned models."

### Dataset shift
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 3 - Other
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.3 > Lack of capability or robustness

"The term "dataset shift" was first used by Quiñonero-Candela et al. [35] to characterize the situation where the training data and the testing data (or data in runtime) of an AI/ML model demonstrate different distributions [36]."

<details>
<summary>Supporting evidence (3 items)</summary>

- "Covariate shift: when training AI/ML models, people typically assume that the training data and the testing data follow the same probability distribution [40,41]. However, this common assumption is usually violated in many real-world applications [42], especially in dynamic environments."

- "Prior probability shift centers on the change associated with the probability distribution of Y [43,44]. Mathematically, prior probability shift can be characterized as ptrain(Y) ≠ ptest(Y). Basically, prior probability shift refers to the situation where the training data and testing data differ in the distribution of Y."

- "Concept shift, which is often referred to as "concept drift", characterizes the situation in which the underlying relationship between X and Y changes in non-stationary environments [47,48]. Mathematically, concept shift is represented as ptrain(Y

</details>

### Out-of-domain data
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 3 - Other
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.3 > Lack of capability or robustness

"Without proper validation and management on the input data, it is highly probable that the trained AI/ML model will make erroneous predictions with high confidence for many instances of model inputs. The unconstrained inputs together with the lack of definition of the problem domain might cause unintended outcomes and consequences, especially in risk-sensitive contexts....For example, with respect to the example shown in Fig. 5, if an image with the English letter A" is fed to an AI/ML model that is trained to classify digits (e.g., 0, 1, …, 9), no matter how accurate the AI/ML model is, it will fail as the input data is beyond the domain that the AI/ML model is trained with. U"

### Adversarial attack
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 3 - Other
>
> Domain: 2. Privacy & Security | Sub-domain: 2.2 > AI system security vulnerabilities and attacks

"Recent advances have shown that a deep learning model with high predictive accuracy frequently misbehaves on adversarial examples [57,58]. In particular, a small perturbation to an input image, which is imperceptible to humans, could fool a well-trained deep learning model into making completely different predictions [23]."

<details>
<summary>Supporting evidence (1 items)</summary>

- "In general, adversarial attacks can be grouped into two classes: 1. Targeted adversarial attack: The goal of targeted adversarial attack is to make an AI/ML model classify an adversarial image with a true label of K as a target class T (T ∕= K ) through intentional design (i.e., data manipulation). 2. Untargeted adversarial attack: The objective of untargeted adversarial attack is to make an AI/ML model generate a prediction that is different from the true label without intended target"

</details>

## Model-level risk
> Entity: 4 - Not coded | Intent: 4 - Not coded | Timing: 4 - Not coded

N/A

### Model bias
> Entity: 3 - Other | Intent: 2 - Unintentional | Timing: 1 - Pre-deployment
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.1 > Unfair discrimination and misrepresentation

"While data bias is a major contributor of model bias, model bias actually manifests itself in different forms and shapes, such as presentation bias, model evaluation bias, and popularity bias. In addition, model bias arises from various sources [62], such as AI/ML model selection (e.g., support vector machine, decision trees), regularization methods, algorithm configurations, and optimization techniques."

<details>
<summary>Supporting evidence (3 items)</summary>

- Model form error:"When all explanatory variables are available, but the model fails to characterize the relationship between the explanatory variables X and the quantity of interest Y. The specified functional form is inadequate to characterize the true relationship, leading to underfitting of the training data."

- Model overfitting: "When a very complex model is fit, it may show excellent performance on the training data but poor performance on data beyond the training set. The model's performance is unstable when making predictions, and it might not generalize well on the testing data."

- Variable inclusion error "There are two types of variable inclusion error: (1) Significant variables that should be included in the model are omitted, resulting in the model's inability to characterize the underlying data-generation process and leading to omitted-variable bias. (2) Irrelevant variables are included in the model, which may lead to model overfitting."

</details>

### Model misspecification
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 3 - Other
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.3 > Lack of capability or robustness

"Models that are misspecified are known to give rise to inaccurate parameter estimations, inconsistent error terms, and erroneous predictions. All these factors put together will lead to poor prediction performance on unseen data and biased consequences when making decisions [68]."

### Model prediction uncertainty
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 3 - Other
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.3 > Lack of capability or robustness

"Uncertainty in model prediction plays an important role in affecting decision-making activities, and the quantified uncertainty is closely associated with risk assessment. In particular, uncertainty in model prediction underpins many crucial decisions related to life or safety- critical applications [73]."
