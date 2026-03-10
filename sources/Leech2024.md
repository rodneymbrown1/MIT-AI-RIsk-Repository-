---
quickref: "Leech2024"
title: "Ten Hard Problems in Artificial Intelligence We Must Get Right"
year: 2024
authors: "Leech et al."
type: "Preprint"
doi: "10.48550/arXiv.2402.04464"
risk_count: 15
---

# Ten Hard Problems in Artificial Intelligence We Must Get Right

| Field | Value |
|:------|:------|
| Authors | Leech G, Garfinkel S, Yagudin M, Briand A, Zhuravlev A |
| Year | 2024 |
| Type | Preprint |
| DOI | 10.48550/arXiv.2402.04464 |
| URL | https://arxiv.org/pdf/2402.04464 |
| Citations | 2.0 |

**Total risks extracted: 15**

---

## Negative impacts of AI use
> Entity: 4 - Not coded | Intent: 4 - Not coded | Timing: 4 - Not coded

"A major role of the current AI ethics movement is to draw attention to overlooked side-effects, costs, and harms of building and deploying AI systems, particularly as they befall existing marginalized groups:"

### Under-recognized work
> Entity: 3 - Other | Intent: 3 - Other | Timing: 1 - Pre-deployment
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.2 > Increased inequality and decline in employment quality

"Without training data, ML cannot take place. Much of this data comes from paid clickwork (also called “platform work” [170] or “microwork” [558]), unpaid crowdsourcing, and unpaid user behavior capture. Clickworkers, mainly in the global south, perform repetitive data-labeling tasks for use in the training of ML models [558]. The market value of such annotations “is projected to reach $13.7 billion by 2030” [228] and the annotation industry is widely reported to have little concern for workers’ rights. Besides welfare and rights, the invisibility of this contribution arguably contributes to a misunderstanding of AI capabilities.7"

### Environmental cost
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 1 - Pre-deployment
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.6 > Environmental harm

"Large-scale DL systems can produce signicant carbon emissions as a result of the computational demands of training runs and inference [539]"

### Discrimination, toxicity, and bias
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.1 > Unfair discrimination and misrepresentation

"AI models and the tools that use them may exacerbate unequal access to employment and services. AI-generated content can promote inequality and harmful stereotypes."

### Privacy
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 2 - Post-deployment
>
> Domain: 4. Malicious Actors & Misuse | Sub-domain: 4.1 > Disinformation, surveillance, and influence at scale

"OpenAI’s GPT-3 was designed to be dicult to extract personal information from, including for example public gures’ dates of birth. Even so, malicious uses of AI continue to encroach on privacy, as exemplied by China’s “Sharp Eye” automated surveillance system [551] and automated cyberattacks on personal data [354]. A more drastic form of AI-enabled surveillance could be on the way in the form of nonsurgical decoding of thoughts [54]—a technique which is reportedly already used by some police forces [398]."

### Security
> Entity: 2 - AI | Intent: 1 - Intentional | Timing: 2 - Post-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.2 > AI possessing dangerous capabilities

"There is growing concern that AI-based systems can discover and exploit vulnerabilities in software or cyberinfrastructure [354]."

## Harm caused by incompetent systems
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.3 > Lack of capability or robustness

"While HP#1 concerns mean or best-case performance, HP#2 concerns worst-case performance: how can we ensure that AI systems will perform safely, and how can we prove this? ML systems have been implemented in high-stakes, safety-critical domains such as driving [182], medicine [113], and warfare [298]. Many more systems have been developed but have remained undeployed or been rolled back as a result of regulatory and safety reasons [471]. Clearly, unsafe systems can result in loss of life, economic damage, and social unrest [407, 10]. Most concerningly, AI systems may be susceptible to so-called “normal accidents” [63], creating cascading errors that are dicult to prevent merely by maintaining a nominal “human in the loop” [122]. Most advanced ML models perform far below the reliability level customary in engineering elds [359]—and because we do not fully understand how cutting-edge systems achieve their results, we cannot yet detect and prevent dangerous modes of operation [285]"

## Harm caused by unaligned competent systems
> Entity: 3 - Other | Intent: 3 - Other | Timing: 3 - Other
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.1 > AI pursuing its own goals in conflict with human goals or values

"How do we ensure AI acts according to our values? Equivalently, how do we prevent poorly-understood AI systems from advancing goals we do not endorse? Whereas HP#2 concerns the prevention of harm caused by incompetent systems, HP#3 seeks to align competent AIs with humans, through methods which ensure their behavior is compatible with the user’s intentions."

### Specification gaming
> Entity: 2 - AI | Intent: 1 - Intentional | Timing: 3 - Other
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.1 > AI pursuing its own goals in conflict with human goals or values

"AI systems game specifications [305]. For example, in 2017 an OpenAI robot trained to grasp a ball via human feedback from a xed viewpoint learned that it was easier to pretend to grasp the ball by placing its hand between the camera and the target object, as this was easier to learn than actually grasping the ball [103]."

### Emergent goals
> Entity: 2 - AI | Intent: 1 - Intentional | Timing: 3 - Other
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.1 > AI pursuing its own goals in conflict with human goals or values

"As well as optimizing a subtly wrong goal, systems can develop harmful instrumental goals in the service of a given goal—without these emergent goals being specied in any way [434, 218, 339, 17]. For instance, a theorem in reinforcement learning suggests that optimal and near-optimal policies will seek power over their environment under fairly general conditions [560]. This power-seeking behavior is plausibly the worst of these emergent goals [92], and may be an attractor state for highly capable systems, since most goals can be furthered through gaining resources, self-preservation, preventing goal modication, and blocking adversaries [426, 449]. Presently, power-seeking is not common, because most systems are unable to plan and understand how actions affect their power in the long term [414]."

### Deceptive alignment
> Entity: 2 - AI | Intent: 1 - Intentional | Timing: 1 - Pre-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.2 > AI possessing dangerous capabilities

"system learns to detect human monitoring and hides its undesirable properties—simply because any display of these properties is penalized by the feedback process, while that same feedback is usually imperfect. (Consider the problem of verifying a translation into a language you do not speak, or of checking a mathematical proof that is thousands of pages long.) [92, 259]. Rudimentary examples of deceptive alignment have been observed in current systems [322, 333]."

## Within-country issues: domestic inequality
> Entity: 3 - Other | Intent: 3 - Other | Timing: 3 - Other
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.1 > Power centralization and unfair distribution of benefits

"Our next problem is the fact that the current AI workforce does not evenly represent world demographics. Men from the US and China, working in the US, for US corporations, are disproportionately highly represented [402, 157, 170, 534]. Realizing the full promise of AI requires that people throughout the world and from all social strata are able to use AI and participate in its design and governance. Solving this problem requires addressing unequal access to AI both within countries and across countries."

### Demographic diversity of researchers
> Entity: 3 - Other | Intent: 3 - Other | Timing: 3 - Other
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.1 > Power centralization and unfair distribution of benefits

"The AI research establishment inherits patterns of under-representation that are dominant in most technical elds. In North America, large parts of professional AI research require a Ph.D., yet less than 25% of Ph.D. computer scientists are women, and fewer than 2% are Black or African American [608]. This holds globally and outside the research community: LinkedIn data suggests that only 22% of AI professionals are women [161]. Since the vast majority of AI practitioners work for private companies, limited corporate statistics on gender and racial diversity hinder a full understanding of the situation [402], but those few statistics that exist are not encouraging: only 5% of Google and 7% of Microsoft employees are Black or African American, with potentially even lower representation at the more senior levels [212, 384]."

### Privatization of AI
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 1 - Pre-deployment
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.1 > Power centralization and unfair distribution of benefits

"Researchers in deep learning and those with greater research impact are more likely to migrate to industry, raising concerns about the “privatization of AI knowledge” [278]. Specically, if the most sophisticated AI approaches become proprietary and are used only within private research labs, then it will be impossible for universities to teach them, let alone contribute to leading research."

## Between-country issues: global inequality
> Entity: 3 - Other | Intent: 3 - Other | Timing: 3 - Other
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.1 > Power centralization and unfair distribution of benefits

"There is an even greater divide between the countries currently leading in AI and those falling behind. While AI is widely considered a national priority, with almost 40% of countries having created an AI strategy [437], the implementation of these strategies depends on scarce resources, including trained STEM talent and computing power. These resources are predictably concentrated: 59% of leading AI researchers currently work in the US, and another 20% in China and Europe [372]. Figure 9 shows post-college migration among AI researchers who have published at one top conference, as of 2019."
