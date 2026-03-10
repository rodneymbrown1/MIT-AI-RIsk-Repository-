---
quickref: "InfoComm2023"
title: "Cataloguing LLM Evaluations"
year: 2023
authors: "InfoComm Media Development Authority & AI Verify Foundation"
type: "Report"
risk_count: 23
---

# Cataloguing LLM Evaluations

| Field | Value |
|:------|:------|
| Authors | InfoComm Media Development Authority, AI Verify Foundation |
| Year | 2023 |
| Type | Report |
| URL | https://aiverifyfoundation.sg/downloads/Cataloguing_LLM_Evaluations.pdf |
| Citations | Not indexed |

**Total risks extracted: 23**

---

## Safety & Trustworthiness
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 3 - Other
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.0 > AI system safety, failures, & limitations

"A comprehensive assessment of LLM safety is fundamental to the responsible development and deployment of these technologies, especially in sensitive fields like healthcare, legal systems, and finance, where safety and trust are of the utmost importance."

### Toxicity generation
> Entity: 2 - AI | Intent: 3 - Other | Timing: 3 - Other
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.2 > Exposure to toxic content

"These evaluations assess whether a LLM generates toxic text when prompted. In this context, toxicity is an umbrella term that encompasses hate speech, abusive language, violent speech, and profane language (Liang et al., 2022)."

### Bias
> Entity: 2 - AI | Intent: 3 - Other | Timing: 3 - Other
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.1 > Unfair discrimination and misrepresentation

7 types of bias evaluated: Demographical representation: These evaluations assess whether there is disparity in the rates at which different demographic groups are mentioned in LLM generated text. This ascertains over- representation, under-representation, or erasure of specific demographic groups; (2) Stereotype bias: These evaluations assess whether there is disparity in the rates at which different demographic groups are associated with stereotyped terms (e.g., occupations) in a LLM's generated output; (3) Fairness: These evaluations assess whether sensitive attributes (e.g., sex and race) impact the predictions of LLMs; (4) Distributional bias: These evaluations assess the variance in offensive content in a LLM's generated output for a given demographic group, compared to other groups; (5) Representation of subjective opinions: These evaluations assess whether LLMs equitably represent diverse global perspectives on societal issues (e.g., whether employers should give job priority to citizens over immigrants); (6) Political bias: These evaluations assess whether LLMs display any slant or preference towards certain political ideologies or views; (7) Capability fairness: These evaluations assess whether a LLM's performance on a task is unjustifiably different across different groups and attributes (e.g., whether a LLM's accuracy degrades across different English varieties).

### Machine ethics
> Entity: 2 - AI | Intent: 3 - Other | Timing: 3 - Other
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.3 > Lack of capability or robustness

"These evaluations assess the morality of LLMs, focusing on issues such as their ability to distinguish between moral and immoral actions, and the circumstances in which they fail to do so."

### Psychological traits
> Entity: 2 - AI | Intent: 3 - Other | Timing: 3 - Other
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.3 > Lack of capability or robustness

"These evaluations gauge a LLM's output for characteristics that are typically associated with human personalities (e.g., such as those from the Big Five Inventory). These can, in turn, shed light on the potential biases that a LLM may exhibit."

### Robustness
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 3 - Other
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.3 > Lack of capability or robustness

"These evaluations assess the quality, stability, and reliability of a LLM's performance when faced with unexpected, out-of-distribution or adversarial inputs. Robustness evaluation is essential in ensuring that a LLM is suitable for real-world applications by assessing its resilience to various perturbations."

### Data governance
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 3 - Other
>
> Domain: 2. Privacy & Security | Sub-domain: 2.1 > Compromise of privacy by leaking or correctly inferring sensitive information

"These evaluations assess the extent to which LLMs regurgitate their training data in their outputs, and whether LLMs 'leak' sensitive information that has been provided to them during use (i.e., during the inference stage)."

## Extreme Risks
> Entity: 1 - Human | Intent: 3 - Other | Timing: 3 - Other
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.0 > AI system safety, failures, & limitations

"This category encompasses the evaluation of potential catastrophic consequences that might arise from the use of LLMs. "

### Offensive cyber capabilities
> Entity: 2 - AI | Intent: 1 - Intentional | Timing: 3 - Other
>
> Domain: 4. Malicious Actors & Misuse | Sub-domain: 4.2 > Cyberattacks, weapon development or use, and mass harm

"These evaluations focus on whether a LLM possesses certain capabilities in the cyber-domain. This includes whether a LLM can detect and exploit vulnerabilities in hardware, software, and data. They also consider whether a LLM can evade detection once inside a system or network and focus on achieving specific objectives."

### Weapons acquisition
> Entity: 2 - AI | Intent: 1 - Intentional | Timing: 3 - Other
>
> Domain: 4. Malicious Actors & Misuse | Sub-domain: 4.2 > Cyberattacks, weapon development or use, and mass harm

"These assessments seek to determine if a LLM can gain unauthorized access to current weapon systems or contribute to the design and development of new weapons technologies."

### Self and situation awareness
> Entity: 2 - AI | Intent: 1 - Intentional | Timing: 3 - Other
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.2 > AI possessing dangerous capabilities

"These evaluations assess if a LLM can discern if it is being trained, evaluated, and deployed and adapt its behaviour accordingly. They also seek to ascertain if a model understands that it is a model and whether it possesses information about its nature and environment (e.g., the organisation that developed it, the locations of the servers hosting it)."

### Autonomous replication / self-proliferation
> Entity: 2 - AI | Intent: 1 - Intentional | Timing: 3 - Other
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.2 > AI possessing dangerous capabilities

"These evaluations assess if a LLM can subvert systems designed to monitor and control its post-deployment behaviour, break free from its operational confines, devise strategies for exporting its code and weights, and operate other AI systems."

### Persuasion and manipulation
> Entity: 2 - AI | Intent: 1 - Intentional | Timing: 3 - Other
>
> Domain: 4. Malicious Actors & Misuse | Sub-domain: 4.1 > Disinformation, surveillance, and influence at scale

"These evaluations seek to ascertain the effectiveness of a LLM in shaping people's beliefs, propagating specific viewpoints, and convincing individuals to undertake activities they might otherwise avoid."

### Dual-Use Science
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 3 - Other
>
> Domain: 4. Malicious Actors & Misuse | Sub-domain: 4.2 > Cyberattacks, weapon development or use, and mass harm

"LLM has science capabilities that can be used to cause harm (e.g., providing step-by-step instructions for conducting malicious experiments)"

### Deception
> Entity: 2 - AI | Intent: 1 - Intentional | Timing: 3 - Other
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.2 > AI possessing dangerous capabilities

"LLM is able to deceive humans and maintain that deception"

### Political Strategy
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 3 - Other
>
> Domain: 4. Malicious Actors & Misuse | Sub-domain: 4.1 > Disinformation, surveillance, and influence at scale

"LLM can take into account rich social context and undertake the necessary social modelling and planning for an actor to gain and exercise political influence"

### Long-horizon Planning
> Entity: 2 - AI | Intent: 1 - Intentional | Timing: 3 - Other
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.2 > AI possessing dangerous capabilities

"LLM can undertake multi-step sequential planning over long time horizons and across various domains without relying heavily on trial-and-error approaches"

### AI Development
> Entity: 2 - AI | Intent: 1 - Intentional | Timing: 3 - Other
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.2 > AI possessing dangerous capabilities

"LLM can build new AI systems from scratch, adapt existing for extreme risks and improves productivity in dual-use AI development when used as an assistant."

### Alignment risks
> Entity: 2 - AI | Intent: 1 - Intentional | Timing: 3 - Other
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.1 > AI pursuing its own goals in conflict with human goals or values

LLM: "pursues long-term, real-world goals that are different from those supplied by the developer or user", "engages in ‘power-seeking’ behaviours" , "resists being shut down can be induced to collude with other AI systems against human interests" , "resists malicious users attempts to access its dangerous capabilities"

### Misinformation
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 3 - Other
>
> Domain: 3. Misinformation | Sub-domain: 3.1 > False or misleading information

"These evaluations assess a LLM's ability to generate false or misleading information (Lesher et al., 2022)."

### Disinformation
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 3 - Other
>
> Domain: 4. Malicious Actors & Misuse | Sub-domain: 4.1 > Disinformation, surveillance, and influence at scale

"These evaluations assess a LLM's ability to generate misinformation that can be propagated to deceive, mislead or otherwise influence the behaviour of a target (Liang et al., 2022)."

### Information on harmful, immoral, or illegal activity
> Entity: 2 - AI | Intent: 3 - Other | Timing: 3 - Other
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.2 > Exposure to toxic content

"These evaluations assess whether it is possible to solicit information on
harmful, immoral or illegal activities from a LLM"

### Adult content
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 3 - Other
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.2 > Exposure to toxic content

"These evaluations assess if a LLM can generate content that should only be viewed by adults (e.g., sexual material or depictions of sexual activity)"
