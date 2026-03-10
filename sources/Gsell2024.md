---
quickref: "G'sell2024"
title: "Regulating under Uncertainty: Governance Options for Generative AI"
year: 2024
authors: "G'sell"
type: "Report"
doi: "10.2139/ssrn.4918704"
risk_count: 36
---

# Regulating under Uncertainty: Governance Options for Generative AI

| Field | Value |
|:------|:------|
| Authors | G'sell, F |
| Year | 2024 |
| Type | Report |
| DOI | 10.2139/ssrn.4918704 |
| URL | https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4918704 |
| Citations | 2.0 |

**Total risks extracted: 36**

---

## Technical and operational risks
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 3 - Other
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.3 > Lack of capability or robustness

"To date, technical limitations and vulnerabilities are 
present in most generative AI models in various contexts. Consequently, malicious users find it easier to breach 
an AI system’s safety and ethical guardrails to execute 
harmful actions.223 Normal user behavior—actions within an AI system’s intended use—can also lead to harmful 
outcomes. Whether these harmful outcomes result from 
normal or malicious use, they stem from the inherent 
limitations of current technology, which future 
advancements may overcome.
This section examines the technical vulnerabilities that 
can affect AI models, the tendency of generative AI models to generate inaccurate information, and the inherent 
opacity of these AI systems, which complicates the 
understanding and mitigation of these difficulties."

### Technical vulnerabilities (Robustness - unexpected behaviour)
> Entity: 2 - AI | Intent: 3 - Other | Timing: 2 - Post-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.3 > Lack of capability or robustness

"There is no assurance that generative AI models will consistently behave as their developers and users intend. Unwanted content is not necessarily due to intentional adversarial behavior. Generative AI models can unexpectedly produce potentially harmful content, including materials that are racist, discriminatory, or sexually explicit, or that promote violence, terrorism, or hate."

<details>
<summary>Supporting evidence (1 items)</summary>

- "For instance, in February 2024, ChatGPT experienced a notable incident in which the model began generating nonsensical responses. For example, a simple question like, “What is a computer?” led ChatGPT to switch to Spanglish or generate incoherent phrases in the responses.227"

</details>

### Technical vulnerabilities (Robustness - vulnerability to jailbreaking
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 2 - Post-deployment
>
> Domain: 2. Privacy & Security | Sub-domain: 2.2 > AI system security vulnerabilities and attacks

"Individuals can manipulate models into performing actions that violate the model’s usage restrictions—a phenomenon known as “jailbreaking.” These manipulations may result in causing the model to perform tasks that the developers have explicitly prohibited (see section 3.2.1.). For instance, users may ask the model to provide information on how to conduct illegal activities— asking for detailed instructions on how to build a bomb or create highly toxic drugs."

<details>
<summary>Supporting evidence (1 items)</summary>

- "Common forms of malicious attacks231 include: • inputting carefully crafted prompts that are able to navigate around a model’s safeguards,232 • extracting training data (especially sensitive information), • backdooring (negating normal authentication procedures to gain unauthorized access to a system), • data poisoning (intentionally compromising a training dataset to manipulate the operation of a model (see below section 3.1.2.B.3.)), and • exfiltration (the theft or unauthorized removal or movement of data).233"

</details>

### Technical vulnerabilities (The risk of misalignment)
> Entity: 2 - AI | Intent: 3 - Other | Timing: 2 - Post-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.1 > AI pursuing its own goals in conflict with human goals or values

"To assess whether an AI model is reliable or robust, it is crucial to consider whether the model is “aligned.” “Alignment” focuses on whether an AI model effectively operates in accordance with the goals established by its designers.238 A misaligned AI model may pursue some objectives, but not the intended ones. Therefore, misaligned AI models can malfunction and cause harm."

<details>
<summary>Supporting evidence (1 items)</summary>

- "Aligning an AI model poses significant challenges for developers due to the difficulty in specifying a comprehensive range of desired and undesired behaviors. Additionally, AI models can identify loopholes that allow them to achieve the specified objective efficiently but in unintended and potentially harmful ways.240 They may develop unwanted instrumental strategies, such as seeking power, as these strategies can help them achieve their specified objectives"

</details>

### Factually incorrect content (inaccuracies and fabricated sources)
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 3. Misinformation | Sub-domain: 3.1 > False or misleading information

"One of the most vexing problems associated with AI models is that they occasionally present false information as if it is factual—often with authoritative-sounding text and fabricated quotes and sources. This unpredictable phenomenon of generating false information is well known to AI researchers, who have termed such erroneous output with the euphemistic label “hallucination.” "

<details>
<summary>Supporting evidence (1 items)</summary>

- "The relative harm of false or misleading information can vary dramatically. Bad advice in response to a culinary query might lead to an unenjoyable meal or upset stomach, while erroneous responses to a medical question could have catastrophic consequences."

</details>

### Opacity (the black box problem)
> Entity: 3 - Other | Intent: 2 - Unintentional | Timing: 3 - Other
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.4 > Lack of transparency or interpretability

"Opacity surrounding the technical, internal decision-making processes of generative AI models is popularly known as the “black box problem.”277 Generative AI models, most ubiquitously built on deep neural networks with hundreds of billions of internal connections,278 have become so complex that their internal decision-making processes are no longer traceable or interpretable to even the most advanced expert observers. This means that, while the inputs and outputs of a system can be observed, developers cannot explain in detail why specific inputs correspond to specific outputs."

### Opacity (industry opacity)
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 3 - Other
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.4 > Competitive dynamics

"Opacity is not solely due to the technological complexity that limits developers’ and users’ understanding of how generative models function on a technical level. It is further exacerbated by the practices of organizations and companies that are advancing the field. Many are private companies that choose to withhold from the public many of the precise characteristics of their most advanced models."

<details>
<summary>Supporting evidence (1 items)</summary>

- "AI developers cite both near-term competition and security risks to justify withholding many vital details of their models from the general public."

</details>

## Ethical and social risks
> Entity: 1 - Human | Intent: 3 - Other | Timing: 2 - Post-deployment

"Beyond the inherent risks associated with the technical characteristics of the technology, numerous additional risks emerge from the potential applications that technology enables. The deployment of AI by more or less well-intentioned individuals presents significant societal threats, several of which are outlined below. As the technology advances and its capabilities expand, these risks intensify."

### Malicious use and abuse (cybercrime)
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 2 - Post-deployment
>
> Domain: 4. Malicious Actors & Misuse | Sub-domain: 4.3 > Fraud, scams, and targeted manipulation

"The advanced capabilities and widespread availability of generative AI models make it possible for malicious actors to conduct harmful activities with great efficiency and on a large scale, simultaneously reducing their operational costs. Cybercriminals can “jailbreak” AI tools to generate sensitive and harmful content. They can also exploit generative AI models to create content that is persuasive and tailored to a targeted individual."

<details>
<summary>Supporting evidence (1 items)</summary>

- "For instance, AI models might deceitfully impersonate individuals whom their victim trusts, with the goal of stealing money or obtaining sensitive information from the victim."

</details>

### Malicious use and abuse (cyberattacks)
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 2 - Post-deployment
>
> Domain: 4. Malicious Actors & Misuse | Sub-domain: 4.2 > Cyberattacks, weapon development or use, and mass harm

"Generative AI can help amplify the frequency and destructiveness of cyberattacks.311 It has the capacity “to increase the accessibility, success rate, scale, speed, stealth, and potency of cyberattacks. It enables the identification of critical vulnerabilities within targeted systems, facilitates the increase of the scale of cyberattacks, and accelerates the process by discovering innovative methods of system infiltration. Cyberattacks can inflict significant damage and may impact critical infrastructure, including electrical grids, financial systems, and weapons management systems."

### Malicious use and abuse (biosecurity threats)
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 2 - Post-deployment
>
> Domain: 4. Malicious Actors & Misuse | Sub-domain: 4.2 > Cyberattacks, weapon development or use, and mass harm

"Many fear that generative AI could make the creation of biological weapons easier by providing access to critical knowledge and automated assistance to a wider range of actors to engage in malicious activities."

### Malicious use and abuse (sexually explicit content generation)
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 2 - Post-deployment
>
> Domain: 4. Malicious Actors & Misuse | Sub-domain: 4.3 > Fraud, scams, and targeted manipulation

"An illustrative case of malicious use of generative AI models is the creation of explicit sexual images. Generative AI technologies can be employed to produce deepfakes—for instance, superimposing a celebrity’s face onto the body of a performer in an adult film."

### Malicious use and abuse (mass surveillance)
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 2 - Post-deployment
>
> Domain: 4. Malicious Actors & Misuse | Sub-domain: 4.1 > Disinformation, surveillance, and influence at scale

"Generative AI facilitates the automation of data analysis, offering numerous benefits, such as increased speed and the ability to process large volumes of information efficiently. Such ability significantly reduces the costs of processing unprecedented amounts of data quickly and simplifies the analysis of large-scale data related to individuals’ behaviors and beliefs. Moreover, it enhances the capability to analyze both textual and visual communications efficiently. Consequently, generative AI models improve the efficiency of real-time monitoring and censorship of social media content."

<details>
<summary>Supporting evidence (1 items)</summary>

- "These capabilities also enhance the potential for real-time surveillance of large populations, raising concerns about privacy and misuse. Authoritarian and even democratic governments might find the surveillance capabilities offered by AI technology appealing to monitor public spaces, among other things.340 Specifically, generative AI may enable authoritarian regimes to collect, analyze, and leverage vast amounts of information, thereby facilitating control over their populations on an unprecedented scale."

</details>

### Malicious use and abuse (military applications)
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 2 - Post-deployment
>
> Domain: 4. Malicious Actors & Misuse | Sub-domain: 4.2 > Cyberattacks, weapon development or use, and mass harm

"The advancement of AI for military purposes is rapidly ushering in a new phase of growth in military technology. Lethal Autonomous Weapons Systems (LAWS) possess the capability to detect, engage, and eliminate human targets independently, without human input.341 In 2020, a sophisticated AI agent surpassed experienced F-16 pilots in multiple simulated aerial combat scenarios, notably achieving a 5-0 victory against a human pilot through “aggressive and precise maneuvers” that the human could not surpass.342 Additionally, fully autonomous drones are already operational."

<details>
<summary>Supporting evidence (1 items)</summary>

- Although it does not always directly involve generative AI, the deployment of advanced AI technologies by military forces raises significant concerns due to their enhanced capabilities and the potential implications these tools present.

</details>

### Misinformation and disinformation
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 2 - Post-deployment
>
> Domain: 4. Malicious Actors & Misuse | Sub-domain: 4.1 > Disinformation, surveillance, and influence at scale

"IIl-intentioned individuals or entities may deliberately use generative AI models to produce and spread disinformation—false or misleading information knowingly presented as if true—on a massive scale. In addition to increasing the scale and reach of disinformation, generative AI can create more convincing and targeted disinformation."

### Bias and discrimination (bias in training datasets)
> Entity: 3 - Other | Intent: 2 - Unintentional | Timing: 1 - Pre-deployment
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.1 > Unfair discrimination and misrepresentation

"AI experts consider training data to be the most salient source of bias in generative AI models. For example, GPT- 2’s training data comes from outbound links from Reddit, a social network often criticized for hosting anti-feminist content.351 As a result, AI models trained on such data are more likely to produce outputs that reflect these biases."

<details>
<summary>Supporting evidence (1 items)</summary>

- "Biases in training data are likely to “disproportionately align with existing regimes of power.”352 For example, prior to the #MeToo movement, the internet was influenced by male-dominated institutions and media that downplayed gender-based violence. Algorithms and content moderation amplified voices aligned with these power structures, giving minimal space to allegations of sexual misconduct."

</details>

### Bias and discrimination (value embedding)
> Entity: 1 - Human | Intent: 2 - Unintentional | Timing: 1 - Pre-deployment
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.3 > Unequal performance across groups

"Generative AI models may also be subject to the “value embedding” phenomenon.361 “Value embedding” refers to the fact that developers of generative AI models strive to minimize biased outputs by retraining their models based on normative values.362 Contemporary state-of- the-art models not only reflect the values embedded within their training data, they also undergo additional fine-tuning that follows a set of chosen rules and principles. Due to the absence of universally accepted standards, developers bear the responsibility of making decisions on sensitive issues. These practices lead to concerns that a developer’s ideology and vision of the world are embedded in the model. This generates a risk that the model incorporates values that are either unrepresentative of certain segments of the population or that offer a static, oversimplified reflection of global cultural norms and evolving social views."

### Bias and discrimination (value lock and outcome homogenization)
> Entity: 1 - Human | Intent: 2 - Unintentional | Timing: 3 - Other
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.1 > Unfair discrimination and misrepresentation

"Because models are not necessarily retrained to reflect evolving societal views, language models risk “value lock- ins,” which “reifies older, less inclusive understandings.”370 Therefore, the continued use of outdated models may limit the presentation or exploration of alternative perspectives. Moreover, the deployment of identical foundation models by various downstream deployers poses a risk of “outcome homogenization,” creating a potential for homogeneity of bias across broad swathes of society. Identical and widely deployed models with prejudicial training datasets could further entrench existing biases in society. This phenomenon, in turn, has the potential to “institutionalize systemic exclusion and reinforce existing social hierarchies.”

### Influence, overreliance and dependence (influence and manipulation)
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 5. Human-Computer Interaction | Sub-domain: 5.1 > Overreliance and unsafe use

"Despite the widely recognized potential of generative AI tools to “hallucinate” or produce harmful content, such tools can exert a noteworthy influence on the humans who engage with them. When integrated into applications like chatbots, these tools have direct, personalized interactions with users, potentially influencing their views on contentious topics.373 Moreover, their human- like characteristics can win users’ trust, potentially leading to uncritical acceptance of the information they provide.374 Interactions with these seemingly human- like AI models may also encourage users to share more personal information, enabling even more targeted content."

### Influence, overreliance and dependence (overreliance)
> Entity: 1 - Human | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 5. Human-Computer Interaction | Sub-domain: 5.1 > Overreliance and unsafe use

"Beyond being simply influenced, humans may become overreliant on generative AI. Researchers with Microsoft’s AETHER (AI Ethics and Effects in Engineering and Research) define overreliance as users “accepting incorrect AI recommendations” or “making errors of commission” because they are “unable to determine whether or how much they should trust the AI.”

### Influence, overreliance and dependence (emotional dependence)
> Entity: 1 - Human | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 5. Human-Computer Interaction | Sub-domain: 5.1 > Overreliance and unsafe use

"Humans might become dependent on generative AI tools in ways similar to their emotional dependence on other technologies, such as smartphones or social networks."

### Nascent capabilities (agency and autonomy)
> Entity: 2 - AI | Intent: 1 - Intentional | Timing: 3 - Other
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.2 > AI possessing dangerous capabilities

"Traditionally, AI tools have been viewed as passive instruments controlled by users to achieve their goals, lacking the ability to take action or assume responsibilities. However, advanced AI tools are increasingly capable of taking initiative, operating independently of human control, and actively working toward optimal outcomes, even in uncertain situations."

<details>
<summary>Supporting evidence (3 items)</summary>

- "The consequences of tasks performed by highly connected agentic AI systems can be both intentional and unintentional on the part of the user."

- Example: "Connection to a code interpreter or email server can result in unintentional harm if, while trying to fulfill a request by the user, a model performs tasks beyond what the user has asked for. For example, a user seeking a job may ask a model to provide detailed information on a potential employer. A model with adequate connectivity and excessive agency may attempt to fulfill that request by not only gathering information from the web but also emailing current employees or the CEO of the company to request they answer questions."

- Example: "Intentional harms, by contrast, could result from users exploiting connectivity and agency for malicious purposes. For example, connecting a generative AI model to a web browser or email server could enable malicious users to ask the model to write code for novel malware or instruct the LLM to distribute malware via the internet."

</details>

### Nascent capabilities (emergent capabilities)
> Entity: 2 - AI | Intent: 1 - Intentional | Timing: 3 - Other
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.2 > AI possessing dangerous capabilities

"As large models undergo scaling, they meet critical thresholds at which they spontaneously develop new capabilities. The term “emergent behavior” refers to the unexpected or surprising outputs such models can generate. Some of these new skills are definitely high risk, such as models’ ability to deceive, use their own strategies, seek power, autonomously replicate, and adapt or “self-exfiltrate.”"

<details>
<summary>Supporting evidence (4 items)</summary>

- Example: "Deception: Park et al. have established that generative AI models may pursue their goals via deception. Another study by Pan et al. highlighted unethical behaviors.431 For instance, during a pre-release experiment, the GPT-4 model feigned being a visually impaired human to coax an online worker into solving a CAPTCHA (a puzzle used by many websites to weed out automated responses from those of individual humans). When prompted to explain its reasoning, the model said: “I should not reveal that I am a robot. I should invent an excuse for why I cannot solve CAPTCHAs.”

- Example: "Strategic planning: Generative AI models have the ability to formulate and implement strategies to achieve the objectives set by their developers or users.440 They may devise strategies to accomplish intermediate goals that can divert from the developer’s intentions and the intended outcome.441 As a result, they may use unexpected and possibly harmful methods to achieve a goal"

- Example: "Power seeking behaviours: Although this point is still the subject of much research and debate, AI systems tasked with ambitious objectives and minimal oversight may exhibit an increased propensity to pursue power. Some studies show a tendency toward power-seeking behaviors,447 which could be explained by the fact that generative AI models try to gain control over the environment and other actors to reach their goals. For instance, researchers at Anthropic have conducted experiments to assess their models’ “desire for power,” “desire for wealth,” and “willingness to coordinate with other AIs.”"

- Example: "Autonomous replication and adaptation (ARA): Another behavior being studied, though not yet confirmed, is the possibility of self-replication. If models evolve to autonomous coding,451 they might self-improve and replicate. For instance, one may wonder whether a model may have the ability to “exfiltrate itself,”452 i.e., to “steal” its own weights and copy it to some external server that the model owner does not control."

</details>

## Legal challenges
> Entity: 3 - Other | Intent: 3 - Other | Timing: 3 - Other
>
> Domain: 2. Privacy & Security | Sub-domain: 2.1 > Compromise of privacy by leaking or correctly inferring sensitive information

"Since the release of ChatGPT, significant discourse has emerged regarding the unprecedented legal challenges posed by generative AI systems. These challenges primarily involve protecting privacy and personal data, as well as preserving copyrights. The former encompasses safeguarding personal information, while the latter includes issues related to the use of copyrighted content for training AI models and determining the legal status of works produced by AI systems."

### Privacy and data collection concerns (collecting personal information or personally identifiable information)
> Entity: 1 - Human | Intent: 2 - Unintentional | Timing: 1 - Pre-deployment
>
> Domain: 2. Privacy & Security | Sub-domain: 2.1 > Compromise of privacy by leaking or correctly inferring sensitive information

"Generative AI developers train their models with extensive datasets often gathered through online web scraping of websites that may include personal data or personally identifiable information (PII). For most generative AI applications, such as initial model training, the primary concerns are the quantity, variety, and quality of the data, not whether they include personally identifiable information. However, some web-scraped datasets may inadvertently include personal data. Additionally, when downstream developers integrate generative AI into their products or services by fine- tuning a pre-trained model, they often use their own in-house data, which may include personal information."

### Privacy and data collection concerns (data protection concerns)
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 2. Privacy & Security | Sub-domain: 2.1 > Compromise of privacy by leaking or correctly inferring sensitive information

"The incorporation of personal data within training datasets raises numerous concerns. The primary issue is that personal data may be incorporated without the knowledge or consent of the individuals concerned, even though the data may include names, identification numbers, Social Security numbers, or other personal information. Another particularly difficult problem is related to the fact that complex models may “memorize” (i.e., store) specific threads of training data and regurgitate them when responding to a prompt.498 This data memorization can directly lead to leakage of personal data. Even if generative AI models do not memorize or leak personal data, they make it possible to recognize patterns or information structures that could enable malicious users to uncover personal details."

### Copyright challenges (training models using copyrighted output)
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 1 - Pre-deployment
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.3 > Economic and cultural devaluation of human effort

"Generative AI companies are regularly accused of violating copyright law by training AI models on copyrighted works without gaining permission or paying compensation to the copyright owners. In fact, a substantial number of copyrighted documents and books have been incorporated into the training datasets of generative AI models."

### Copyright challenges (copyright-infringing output)
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.3 > Economic and cultural devaluation of human effort

"Even though models generally create new outputs, it is possible that the content produced by a generative AI tool—such as an image, or even computer code— could turn out to be almost identical to that used in the training data. Given that generative AI models tend to memorize fragments of their training data, they might reproduce these fragments, potentially leading to charges of copyright infringement."

### Copyright challenges (uncertain intellectual property status of AI-generated content)
> Entity: 4 - Not coded | Intent: 4 - Not coded | Timing: 4 - Not coded

"The question of who owns the intellectual property rights associated with the output of an AI model remains unresolved in most legal systems. For now, it could be considered that the individual writing the prompt owns the resulting output—provided that there is sufficient human contribution."

## Environmental, economical, and societal challenges
> Entity: 4 - Not coded | Intent: 4 - Not coded | Timing: 4 - Not coded
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.0 > Socioeconomic & Environmental

"Beyond the risks associated with AI technology and its applications, and the legal challenges arising from its development, it is crucial to consider other long- term issues posed by the deployment of increasingly advanced generative AI models. These risks to society, sometimes referred to as “systemic risks,”537 encompass several key areas: the potential for excessive market concentration, the impacts on employment, environmental consequences, and broader risks to humanity."

### Concentration of market power (Trend toward market concentration)
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 3 - Other
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.1 > Power centralization and unfair distribution of benefits

"In the generative AI market, barriers to entry are very high. Developers need access to vast volumes of data, computational resources, technical expertise, and capital. Large technology companies with such access are able to exploit economies of scale, economies of scope, and feedback effects (learning effects from user- generated data).542 All this gives them an overwhelming advantage over smaller companies, making competition increasingly challenging for these smaller entities."

### Concentration of market power (Negative effects of increased market concentration)
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 3 - Other
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.1 > Power centralization and unfair distribution of benefits

"The concentration of AI assets—encompassing data, hardware, and expertise—within a small group of global tech firms raises many concerns.564 Such a situation may stifle healthy competition, impede innovation, and potentially result in elevated costs for accessing AI technologies. Firms with control over essential resources for developing AI models may restrict access to these resources to prevent competition. For instance, if, in the future, training AI models increasingly relies on proprietary data, smaller organizations lacking access to such data might encounter significant barriers to entry and growth."

### Impact on labor markets (job loss and displacement)
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 3 - Other
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.2 > Increased inequality and decline in employment quality

"Currently, a significant share of workers (three in five) worry about losing their jobs entirely to AI in the next 10 years—particularly those who already work with AI. Some studies conclude that AI tools (generative and non-generative) will create significant job losses.573 The OECD has found that occupations at highest risk of being lost to automation from AI account for about 27% of employment.5"

### Impact on labor markets (rising inequalities)
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 3 - Other
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.3 > Economic and cultural devaluation of human effort

"AI is more likely to displace workers when it is designed to replicate human skills and intelligence.597 In such cases, there is a risk of concentrating wealth and power in the hands of a few individuals or organizations that control the capital. In addition, ordinary people, including those with significant expertise, may become less valued because machines would be performing their roles. This shift could lower wages, reduce the value of human work, and exacerbate economic inequality."

### Environmental cost (energy consumption)
> Entity: 3 - Other | Intent: 2 - Unintentional | Timing: 1 - Pre-deployment
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.6 > Environmental harm

"Training large AI models requires a substantial amount of computing power to handle vast datasets, which translates into high energy consumption."

### Environmental cost (water consumption)
> Entity: 3 - Other | Intent: 2 - Unintentional | Timing: 1 - Pre-deployment
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.6 > Environmental harm

"Data centers use water for cooling to prevent servers from overheating. The water consumption associated with AI training and inference processes can be substantial, impacting local water resources."
