---
quickref: "Hagendorff2024"
title: "Mapping the Ethics of Generative AI: A Comprehensive Scoping Review"
year: 2024
authors: "Hagendorff"
type: "Preprint"
doi: "10.48550/arXiv.2402.08323"
risk_count: 19
---

# Mapping the Ethics of Generative AI: A Comprehensive Scoping Review

| Field | Value |
|:------|:------|
| Authors | Hagendorff T |
| Year | 2024 |
| Type | Preprint |
| DOI | 10.48550/arXiv.2402.08323 |
| URL | https://arxiv.org/abs/2402.08323 |
| Citations | 0.0 |

**Total risks extracted: 19**

---

## Fairness - Bias
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.1 > Unfair discrimination and misrepresentation

Fairness is, by far, the most discussed issue in the literature, remaining a paramount concern especially in case of LLMs and text-to-image models. This is sparked by training data biases propagating into model outputs, causing negative effects like stereotyping, racism, sexism, ideological leanings, or the marginalization of minorities. Next to attesting generative AI a conservative inclination by perpetuating existing societal patterns, there is a concern about reinforcing existing biases when training new generative models with synthetic data from previous models. Beyond technical fairness issues, critiques in the literature extend to the monopolization or centralization of power in large AI labs, driven by the substantial costs of developing foundational models. The literature also highlights the problem of unequal access to generative AI, particularly in developing countries or among financially constrained groups. Sources also analyze challenges of the AI research community to ensure workforce diversity. Moreover, there are concerns regarding the imposition of values embedded in AI systems on cultures distinct from those where the systems were developed.

## Safety
> Entity: 2 - AI | Intent: 3 - Other | Timing: 3 - Other
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.1 > AI pursuing its own goals in conflict with human goals or values

A primary concern is the emergence of human-level or superhuman generative models, commonly referred to as AGI, and their potential existential or catastrophic risks to humanity. Connected to that, AI safety aims at avoiding deceptive or power-seeking machine behavior, model self-replication, or shutdown evasion. Ensuring controllability, human oversight, and the implementation of red teaming measures are deemed to be essential in mitigating these risks, as is the need for increased AI safety research and promoting safety cultures within AI organizations instead of fueling the AI race. Furthermore, papers thematize risks from unforeseen emerging capabilities in generative models, restricting access to dangerous research works, or pausing AI research for the sake of improving safety or governance measures first. Another central issue is the fear of weaponizing AI or leveraging it for mass destruction, especially by using LLMs for the ideation and planning of how to attain, modify, and disseminate biological agents. In general, the threat of AI misuse by malicious individuals or groups, especially in the context of open-source models, is highlighted in the literature as a significant factor emphasizing the critical importance of implementing robust safety measures.

## Harmful Content - Toxicity
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 2 - Post-deployment
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.2 > Exposure to toxic content

Generating unethical, fraudulent, toxic, violent, pornographic, or other harmful content is a further predominant concern, again focusing notably on LLMs and text-to-image models. Numerous studies highlight the risks associated with the intentional creation of disinformation, fake news, propaganda, or deepfakes, underscoring their significant threat to the integrity of public discourse and the trust in credible media. Additionally, papers explore the potential for generative models to aid in criminal activities, incidents of self-harm, identity theft, or impersonation. Furthermore, the literature investigates risks posed by LLMs when generating advice in high-stakes domains such as health, safety-related issues, as well as legal or financial matters.

## Hallucinations
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 3. Misinformation | Sub-domain: 3.1 > False or misleading information

Significant concerns are raised about LLMs inadvertently generating false or misleading information, as well as erroneous code. Papers not only critically analyze various types of reasoning errors in LLMs but also examine risks associated with specific types of misinformation, such as medical hallucinations. Given the propensity of LLMs to produce flawed outputs accompanied by overconfident rationales and fabricated references, many sources stress the necessity of manually validating and fact-checking the outputs of these models.

## Privacy
> Entity: 3 - Other | Intent: 3 - Other | Timing: 3 - Other
>
> Domain: 2. Privacy & Security | Sub-domain: 2.1 > Compromise of privacy by leaking or correctly inferring sensitive information

Generative AI systems, similar to traditional machine learning methods, are considered a threat to privacy and data protection norms. A major concern is the intended extraction or inadvertent leakage of sensitive or private information from LLMs. To mitigate this risk, strategies such as sanitizing training data to remove sensitive information or employing synthetic data for training are proposed.

## Interaction risks
> Entity: 3 - Other | Intent: 3 - Other | Timing: 2 - Post-deployment
>
> Domain: 5. Human-Computer Interaction | Sub-domain: 5.1 > Overreliance and unsafe use

Many novel risks posed by generative AI stem from the ways in which humans interact with these systems. For instance, sources discuss epistemic challenges in distinguishing AI-generated from human content. They also address the issue of anthropomorphization, which can lead to an excessive trust in generative AI systems. On a similar note, many papers argue that the use of conversational agents could impact mental well-being or gradually supplant interpersonal communication, potentially leading to a dehumanization of interactions. Additionally, a frequently discussed interaction risk in the literature is the potential of LLMs to manipulate human behavior or to instigate users to engage in unethical or illegal activities.

## Security - Robustness
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 3 - Other
>
> Domain: 2. Privacy & Security | Sub-domain: 2.2 > AI system security vulnerabilities and attacks

While AI safety focuses on threats emanating from generative AI systems, security centers on threats posed to these systems. The most extensively discussed issue in this context are jailbreaking risks, which involve techniques like prompt injection or visual adversarial examples designed to circumvent safety guardrails governing model behavior. Sources delve into various jailbreaking methods, such as role play or reverse exposure. Similarly, implementing backdoors or using model poisoning techniques bypass safety guardrails as well. Other security concerns pertain to model or prompt thefts.

## Education - Learning
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 2 - Post-deployment
>
> Domain: 4. Malicious Actors & Misuse | Sub-domain: 4.3 > Fraud, scams, and targeted manipulation

In contrast to traditional machine learning, the impact of generative AI in the educational sector receives considerable attention in the academic literature. Next to issues stemming from difficulties to distinguish student-generated from AI-generated content, which eventuates in various opportunities to cheat in online or written exams, sources emphasize the potential benefits of generative AI in enhancing learning and teaching methods, particularly in relation to personalized learning approaches. However, some papers suggest that generative AI might lead to reduced effort or laziness among learners. Additionally, a significant focus in the literature is on the promotion of literacy and education about generative AI systems themselves, such as by teaching prompt engineering techniques.

## Alignment
> Entity: 3 - Other | Intent: 3 - Other | Timing: 1 - Pre-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.1 > AI pursuing its own goals in conflict with human goals or values

The general tenet of AI alignment involves training generative AI systems to be harmless, helpful, and honest, ensuring their behavior aligns with and respects human values. However, a central debate in this area concerns the methodological challenges in selecting appropriate values. While AI systems can acquire human values through feedback, observation, or debate, there remains ambiguity over which individuals are qualified or legitimized to provide these guiding signals. Another prominent issue pertains to deceptive alignment, which might cause generative AI systems to tamper evaluations. Additionally, many papers explore risks associated with reward hacking, proxy gaming, or goal misgeneralization in generative AI systems.

## Cybercrime
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 2 - Post-deployment
>
> Domain: 4. Malicious Actors & Misuse | Sub-domain: 4.2 > Cyberattacks, weapon development or use, and mass harm

Closely related to discussions surrounding security and harmful content, the field of cybersecurity investigates how generative AI is misused for fraudulent online activities. A particular focus lies on social engineering attacks, for instance by utilizing generative AI to impersonate humans, creating fake identities, cloning voices, or crafting phishing messages. Another prevalent concern is the use of LLMs for generating malicious code or hacking.

## Governance - Regulation
> Entity: 4 - Not coded | Intent: 4 - Not coded | Timing: 4 - Not coded
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.5 > Governance failure

In response to the multitude of new risks associated with generative AI, papers advocate for legal regulation and governmental oversight. The focus of these discussions centers on the need for international coordination in AI governance, the establishment of binding safety standards for frontier models, and the development of mechanisms to sanction non-compliance. Furthermore, the literature emphasizes the necessity for regulators to gain detailed insights into the research and development processes within AI labs. Moreover, risk management strategies of these labs shall be evaluated. However, the literature also acknowledges potential risks of overregulation, which could hinder innovation.

## Labor displacement - Economic impact
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.2 > Increased inequality and decline in employment quality

The literature frequently highlights concerns that generative AI systems could adversely impact the economy, potentially even leading to mass unemployment. This pertains to various fields, ranging from customer services to software engineering or crowdwork platforms. While new occupational fields like prompt engineering are created, the prevailing worry is that generative AI may exacerbate socioeconomic inequalities and lead to labor displacement. Additionally, papers debate potential large-scale worker deskilling induced by generative AI, but also productivity gains contingent upon outsourcing mundane or repetitive tasks to generative AI systems.

## Transparency - Explainability
> Entity: 4 - Not coded | Intent: 4 - Not coded | Timing: 4 - Not coded
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.4 > Lack of transparency or interpretability

Being a multifaceted concept, the term 'transparency' is both used to refer to technical explainability as well as organizational openness. Regarding the former, papers underscore the need for mechanistic interpretability and for explaining internal mechanisms in generative models. On the organizational front, transparency relates to practices such as informing users about capabilities and shortcomings of models, as well as adhering to documentation and reporting requirements for data collection processes or risk evaluations.

## Evaluation - Auditing
> Entity: 4 - Not coded | Intent: 4 - Not coded | Timing: 4 - Not coded

Closely related to other clusters like AI safety, fairness, or harmful content, papers stress the importance of evaluating generative AI systems both in a narrow technical way as well as in a broader sociotechnical impact assessment focusing on pre-release audits as well as post-deployment monitoring. Ideally, these evaluations should be conducted by independent third parties. In terms of technical LLM or text-to-image model audits, papers furthermore criticize a lack of safety benchmarking for languages other than English.

## Sustainability
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 3 - Other
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.6 > Environmental harm

Generative models are known for their substantial energy requirements, necessitating significant amounts of electricity, cooling water, and hardware containing rare metals. The extraction and utilization of these resources frequently occur in unsustainable ways. Consequently, papers highlight the urgency of mitigating environmental costs for instance by adopting renewable energy sources and utilizing energy-efficient hardware in the operation and training of generative AI systems.

## Art - Creativity
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 2 - Post-deployment
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.3 > Economic and cultural devaluation of human effort

In this cluster, concerns about negative impacts on human creativity, particularly through text-to-image models, are prevalent. Papers criticize financial harms or economic losses for artists due to the widespread generation of synthetic art as well as the unauthorized and uncompensated use of artists' works in training datasets. Additionally, given the challenge of distinguishing synthetic images from authentic ones, there is a call for systematically disclosing the non-human origin of such content, particularly through watermarking. Moreover, while some sources argue that text-to-image models lack 'true' creativity or the ability to produce genuinely innovative aesthetics, others point out positive aspects regarding the acceleration of human creativity.

## Copyright - Authorship
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 1 - Pre-deployment
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.3 > Economic and cultural devaluation of human effort

The emergence of generative AI raises issues regarding disruptions to existing copyright norms. Frequently discussed in the literature are violations of copyright and intellectual property rights stemming from the unauthorized collection of text or image training data. Another concern relates to generative models memorizing or plagiarizing copyrighted content. Additionally, there are open questions and debates around the copyright or ownership of model outputs, the protection of creative prompts, and the general blurring of traditional concepts of authorship.

## Writing - Research
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 4. Malicious Actors & Misuse | Sub-domain: 4.3 > Fraud, scams, and targeted manipulation

Partly overlapping with the discussion on impacts of generative AI on educational institutions, this topic cluster concerns mostly negative effects of LLMs on writing skills and research manuscript composition. The former pertains to the potential homogenization of writing styles, the erosion of semantic capital, or the stifling of individual expression. The latter is focused on the idea of prohibiting generative models for being used to compose scientific papers, figures, or from being a co-author. Sources express concern about risks for academic integrity, as well as the prospect of polluting the scientific literature by a flood of LLM-generated low-quality manuscripts. As a consequence, there are frequent calls for the development of detectors capable of identifying synthetic texts.

## Miscellaneous
> Entity: 4 - Not coded | Intent: 4 - Not coded | Timing: 4 - Not coded

While the scoping review identified distinct topic clusters within the literature, it also revealed certain issues that either do not fit into these categories, are discussed infrequently, or in a nonspecific manner. For instance, some papers touch upon concepts like trustworthiness, accountability, or responsibility, but often remain vague about what they entail in detail. Similarly, a few papers vaguely attribute socio-political instability or polarization to generative AI without delving into specifics. Apart from that, another minor topic area concerns responsible approaches of talking about generative AI systems. This includes avoiding overstating the capabilities of generative AI, reducing the hype surrounding it, or evading anthropomorphized language to describe model capabilities.
