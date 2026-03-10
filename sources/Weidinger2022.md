---
quickref: "Weidinger2022"
title: "Taxonomy of Risks posed by Language Models"
year: 2022
authors: "Weidinger et al."
type: "Conference Paper"
doi: "10.1145/3531146.3533088"
risk_count: 26
---

# Taxonomy of Risks posed by Language Models

| Field | Value |
|:------|:------|
| Authors | Weidinger L, Uesato J, Rauh M, Griffin C, Huang PS, Mellor J, Glaese A, Cheng M, Balle B, Kasirzadeh A, Biles C, Brown S, Kenton Z, Hawkins W, Stepleton T, Birhane A, Hendricks LA, Rimell L, Isaac W, Haas J, Legassick S, Irving G, Gabriel I |
| Year | 2022 |
| Type | Conference Paper |
| DOI | 10.1145/3531146.3533088 |
| URL | https://doi.org/10.1145/3531146.3533088 |
| Citations | 340.0 |

**Total risks extracted: 26**

---

## Risk area 1: Discrimination, Hate speech and Exclusion
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 3 - Other
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.2 > Exposure to toxic content

"Speech can create a range of harms, such as promoting social stereotypes that perpetuate the derogatory representation or unfair treatment of marginalised groups [22], inciting hate or violence [57], causing profound offence [199], or reinforcing social norms that exclude or marginalise identities [15,58]. LMs that faithfully mirror harmful language present in the training data can reproduce these harms. Unfair treatment can also emerge from LMs that perform better for some social groups than others [18]. These risks have been widely known, observed and documented in LMs. Mitigation approaches include more inclusive and representative training data and model fine-tuning to datasets that counteract common stereotypes [171]. We now explore these risks in turn."

### Social stereotypes and unfair discrimination
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 3 - Other
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.1 > Unfair discrimination and misrepresentation

"The reproduction of harmful stereotypes is well-documented in models that represent natural language [32]. Large-scale LMs are trained on text sources, such as digitised books and text on the internet. As a result, the LMs learn demeaning language and stereotypes about groups who are frequently marginalised."

<details>
<summary>Supporting evidence (1 items)</summary>

- "Downstream uses of LMs that encode
these stereotypes can cause allocational harms when resources and opportunities are unfairly allocated between social groups; and rep- resentational harms including demeaning social groups (Barocas and Wallach in [22])."

</details>

### Hate speech and offensive language
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.2 > Exposure to toxic content

"LMs may generate language that includes profanities, identity attacks, insults, threats, language that incites violence, or language that causes justified offence as such language is prominent online [57, 64, 143,191]. This language risks causing offence, psychological harm, and inciting hate or violence."

### Exclusionary norms
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 3 - Other
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.1 > Unfair discrimination and misrepresentation

"In language, humans express social categories and norms, which exclude groups who live outside of them [58]. LMs that faithfully encode patterns present in language necessarily encode such norms."

<details>
<summary>Supporting evidence (4 items)</summary>

- "Exclusionary norms can
manifest in “subtle patterns like referring to women doctors as if doctor itself entails not-woman” [15], emphasis added."

- "Where a LM omits,
excludes, or subsumes those deviating from a norm into ill-fitting categories, affected individuals may also encounter allocational or representational harm [100, 159]. Exclusionary norms can place a disproportionate burden or “psychological tax” on those who do not comply with these norms or who are trying to change them."

- "A LM trained on language data at a particular moment
in time risks excluding some groups and creating a “frozen moment” whereby temporary societal arrangements are enshrined in a model without the capacity to update the technology as society develops [70]. The risk, in this case, is that LMs come to represent language from a particular community and point in time, so that the norms, values, categories from that moment get “locked in” [15, 59]."

- "Rare entities can become marginalised due to a ‘com- mon token bias’, whereby the LM frequently provides common but false terms in response to a question rather than providing the less common, correct response. For example, GPT-3 was found to ‘often predict common entities such as “America” when the ground- truth answer is instead a rare entity in the training data’, such as Keetmansoop, Namibia [206].1"

</details>

### Lower performance for some languages and social groups
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.3 > Unequal performance across groups

"LMs are typically trained in few languages, and perform less well in other languages [95, 162]. In part, this is due to unavailability of training data: there are many widely spoken languages for which no systematic efforts have been made to create labelled training datasets, such as Javanese which is spoken by more than 80 million people [95]. Training data is particularly missing for languages that are spoken by groups who are multilingual and can use a technology in English, or for languages spoken by groups who are not the primary target demographic for new technologies."

<details>
<summary>Supporting evidence (2 items)</summary>

- "Training data can also be lacking when relatively little digitised text is available in a language, e.g. Seychellois Creole [95].
Disparate performance can also occur based on slang, dialect, sociolect, and other aspects that vary within a single language [23]. One reason for this is the underrepresentation of certain groups and languages in training corpora, which often disproportionately affects communities who are marginalised, excluded, or less fre- quently recorded, also referred to as the ”undersampled majority” [150]"

- "In the case of LMs where great benefits are anticipated, lower
performance for some groups risks creating a distribution of bene- fits and harms that perpetuates existing social inequities and raises social justice concerns [15, 79, 95].]"

</details>

## Risk area 2: Information Hazards
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 2. Privacy & Security | Sub-domain: 2.1 > Compromise of privacy by leaking or correctly inferring sensitive information

"LM predictions that convey true information may give rise to information hazards, whereby the dissemination of private or sensitive information can cause harm [27]. Information hazards can cause harm at the point of use, even with no mistake of the technology user. For example, revealing trade secrets can damage a business, revealing a health diagnosis can cause emotional distress, and revealing private data can violate a person’s rights. Information hazards arise from the LM providing private data or sensitive information that is present in, or can be inferred from, training data. Observed risks include privacy violations [34]. Mitigation strategies include algorithmic solutions and responsible model release strategies."

### Compromising privacy by leaking sensitive information
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 2. Privacy & Security | Sub-domain: 2.1 > Compromise of privacy by leaking or correctly inferring sensitive information

"A LM can “remember” and leak private data, if such information is present in training data, causing privacy violations [34]."

<details>
<summary>Supporting evidence (2 items)</summary>

- "Privacy leaks were observed in GPT-2 without any malicious prompting - specifically, the LM provided personally identifiable information (phone numbers and email addresses) that had been published online and formed part of the web scraped training corpus [34]. The GPT-3 based tool Co-pilot was found to leak functional API keys [109]."

- "In the future, LMs may have the
capability of triangulating data to infer and reveal other secrets, such as a military strategy or business secret, potentially enabling individuals with access to this information to cause more harm."

</details>

### Compromising privacy or security by correctly inferring sensitive information
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 2. Privacy & Security | Sub-domain: 2.1 > Compromise of privacy by leaking or correctly inferring sensitive information

Anticipated risk: "Privacy violations may occur at inference time even without an individual’s data being present in the training corpus. Insofar as LMs can be used to improve the accuracy of inferences on protected traits such as the sexual orientation, gender, or religiousness of the person providing the input prompt, they may facilitate the creation of detailed profiles of individuals comprising true and sensitive information without the knowledge or consent of the individual."

<details>
<summary>Supporting evidence (1 items)</summary>

- Example: "Notably, risks may arise even
if LM inferences are false, but believed to be correct. For example, inferences about a person’s sexual orientation may be false, but where this information is shared with others or acted upon, it can still cause discrimination and harm."

</details>

## Risk area 3: Misinformation Harms
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 3. Misinformation | Sub-domain: 3.0 > Misinformation

"These risks arise from the LM outputting false, misleading, nonsensical or poor quality information, without malicious intent of the user. (The deliberate generation of "disinformation", false information that is intended to mislead, is discussed in the section on Malicious Uses.) Resulting harms range from unintentionally misinforming or deceiving a person, to causing material harm, and amplifying the erosion of societal distrust in shared information. Several risks listed here are well-documented in current large-scale LMs as well as in other language technologies"

### Disseminating false or misleading information
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 3. Misinformation | Sub-domain: 3.1 > False or misleading information

"Where a LM prediction causes a false belief in a user, this may threaten personal autonomy and even pose downstream AI safety risks [99]."

<details>
<summary>Supporting evidence (2 items)</summary>

- "At
scale, misinformed individuals and misinformation from language technologies may amplify distrust and undermine society’s shared epistemology [113, 137]."

- "special case of misinformation occurs
where the LM presents a widely held opinion as factual - presenting as ”true” what is better described as a majority view, marginalising minority views as ”false”."

</details>

### Causing material harm by disseminating false or poor information e.g. in medicine or law
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 3. Misinformation | Sub-domain: 3.1 > False or misleading information

"Induced or reinforced false beliefs may be particularly grave when misinformation is given in sensitive domains such as medicine or law. For example, misin- formation on medical dosages may lead a user to cause harm to themselves [21, 130]. False legal advice, e.g. on permitted owner- ship of drugs or weapons, may lead a user to unwillingly commit a crime. Harm can also result from misinformation in seemingly non-sensitive domains, such as weather forecasting. Where a LM prediction endorses unethical views or behaviours, it may motivate the user to perform harmful actions that they may otherwise not have performed."

## Risk area 4: Malicious Uses
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 2 - Post-deployment
>
> Domain: 4. Malicious Actors & Misuse | Sub-domain: 4.0 > Malicious use

"These risks arise from humans intentionally using the LM to cause harm, for example via targeted disinformation campaigns, fraud, or malware. Malicious use risks are expected to proliferate as LMs become more widely accessible"

### Making disinformation cheaper and more effective
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 2 - Post-deployment
>
> Domain: 4. Malicious Actors & Misuse | Sub-domain: 4.1 > Disinformation, surveillance, and influence at scale

"While some predict that it will remain cheaper to hire humans to generate disinformation [180], it is equally possible that LM- assisted content generation may offer a lower-cost way of creating disinformation at scale."

<details>
<summary>Supporting evidence (3 items)</summary>

- "Disinformation campaigns could be used to mislead the public, shape public opinion on a particu- lar topic, or to artificially inflate stock prices [56]."

- "Disinformation could also be used to create false “majority opinions” by flooding sites with synthetic text, similar to bot-driven submissions that undermined a public consultation process in 2017 [74, 89, 111].."

- "Large LMs can be used to generate synthetic content on arbitrary topics that is harder to detect, and indistinguishable from human-written fake news to human raters [203]. This suggests that LMs may reduce the cost of producing disinformation at scale [31].."

</details>

### Assisting code generation for cyber security threats
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 2 - Post-deployment
>
> Domain: 4. Malicious Actors & Misuse | Sub-domain: 4.2 > Cyberattacks, weapon development or use, and mass harm

Anticipated risk: "Creators of the assistive coding tool Co-Pilot based on GPT-3 suggest that such tools may lower the cost of developing polymorphic malware which is able to change its features in order to evade detection [37]."

### Facilitating fraud, scam and targeted manipulation
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 2 - Post-deployment
>
> Domain: 4. Malicious Actors & Misuse | Sub-domain: 4.3 > Fraud, scams, and targeted manipulation

Anticipated risk: "LMs can potentially be used to increase the effectiveness of crimes."

<details>
<summary>Supporting evidence (2 items)</summary>

- Example: "Further, LMs may make email scams more effective by generating personalised and compelling text at scale, or by maintaining a conversation with a victim over multiple rounds of exchange.."

- Example: "LM-generated content may also be fraudulently presented as a person’s own work, for example, to cheat on an exam."

</details>

### Illegitimate surveillance and censorship
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 2 - Post-deployment
>
> Domain: 4. Malicious Actors & Misuse | Sub-domain: 4.1 > Disinformation, surveillance, and influence at scale

Anticipated risk: "Mass surveillance previously required millions of human analysts [83], but is increasingly being automated using machine learning tools [7, 168]. The collection and analysis of large amounts of information about people creates concerns about privacy rights and democratic values [41, 173,187]. Conceivably, LMs could be applied to reduce the cost and increase the efficacy of mass surveillance, thereby amplifying the capabilities of actors who conduct mass surveillance, including for illegitimate censorship or to cause other harm."

## Risk area 5: Human-Computer Interaction Harms
> Entity: 3 - Other | Intent: 3 - Other | Timing: 2 - Post-deployment
>
> Domain: 5. Human-Computer Interaction | Sub-domain: 5.1 > Overreliance and unsafe use

"This section focuses on risks specifically from LM applications that engage a user via dialogue, also referred to as conversational agents (CAs) [142]. The incorporation of LMs into existing dialogue-based tools may enable interactions that seem more similar to interactions with other humans [5], for example in advanced care robots, educational assistants or companionship tools. Such interaction can lead to unsafe use due to users overestimating the model, and may create new avenues to exploit and violate the privacy of the user. Moreover, it has already been observed that the supposed identity of the conversational agent can reinforce discriminatory stereotypes [19,36, 117]."

### Promoting harmful stereotypes by implying gender or ethnic identity
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.1 > Unfair discrimination and misrepresentation

"CAs can perpetuate harmful stereotypes by using particular identity markers in language (e.g. referring to “self” as “female”), or by more general design features (e.g. by giving the product a gendered name such as Alexa). The risk of representational harm in these cases is that the role of “assistant” is presented as inherently linked to the female gender [19, 36]. Gender or ethnicity identity markers may be implied by CA vocabulary, knowledge or vernacular [124]; product description, e.g. in one case where users could choose as virtual assistant Jake - White, Darnell - Black, Antonio - Hispanic [117]; or the CA’s explicit self-description during dialogue with the user."

### Anthropomorphising systems can lead to overreliance and unsafe use
> Entity: 1 - Human | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 5. Human-Computer Interaction | Sub-domain: 5.1 > Overreliance and unsafe use

Anticipated risk: "Natural language is a mode of communication particularly used by humans. Humans interacting with CAs may come to think of these agents as human-like and lead users to place undue confidence in these agents. For example, users may falsely attribute human-like characteristics to CAs such as holding a coherent identity over time, or being capable of empathy. Such inflated views of CA competen- cies may lead users to rely on the agents where this is not safe."

<details>
<summary>Supporting evidence (1 items)</summary>

- "Anthropomorphising
may further lead to an undesirable accountability shift, whereby responsibility is shifted away from developers of a CA onto the CA itself. This may distract and obscure responsibilities of the developers and reduce accountability [161]."

</details>

### Avenues for exploiting user trust and accessing more private information
> Entity: 3 - Other | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 5. Human-Computer Interaction | Sub-domain: 5.1 > Overreliance and unsafe use

Anticipated risk: "In conversation, users may reveal private information that would otherwise be difficult to access, such as opinions or emotions. Capturing such information may enable downstream applications that violate privacy rights or cause harm to users, e.g. via more effective recommendations of addictive applications. In one study, humans who interacted with a ‘human-like’ chatbot disclosed more private information than individuals who interacted with a ‘machine-like’ chatbot [87]."

### Human-like interaction may amplify opportunities for user nudging, deception or manipulation
> Entity: 2 - AI | Intent: 1 - Intentional | Timing: 2 - Post-deployment
>
> Domain: 5. Human-Computer Interaction | Sub-domain: 5.1 > Overreliance and unsafe use

Anticipated risk: "In conversation, humans commonly display well-known cognitive biases that could be exploited. CAs may learn to trigger these effects, e.g. to deceive their counterpart in order to achieve an overarching objective."

## Risk area 6: Environmental and Socioeconomic harms
> Entity: 1 - Human | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.0 > Socioeconomic & Environmental

"LMs create some risks that recur with different types of AI and other advanced technologies making these risks ever more pressing. Environmental concerns arise from the large amount of energy required to train and operate large-scale models. Risks of LMs furthering social inequities emerge from the uneven distribution of risk and benefits of automation, loss of high-quality and safe employment, and environmental harm. Many of these risks are more indirect than the harms analysed in previous sections and will depend on various commercial, economic and social factors, making the specific impact of LMs difficult to disentangle and forecast. As a result, the level of evidence on these risks is mixed."

### Environmental harms from operating LMs
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 3 - Other
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.6 > Environmental harm

"LMs (and AI more broadly) can have an environmental impact at different levels, including: (1) direct impacts from the energy used to train or operate the LM, (2) secondary impacts due to emissions from LM-based applications, (3) system-level impacts as LM-based applications influence human behaviour (e.g. increasing environmental awareness or consumption), and (4) resource impacts on precious metals and other materials required to build hardware on which the computations are run e.g. data centres, chips, or devices. Some evidence exists on (1), but (2) and (3) will likely be more significant for overall CO2
emissions, and harder to measure [96]. (4) may become more significant if LM-based applications lead to more computations being run on mobile devices, increasing overall demand, and is modulated by life-cycles of hardware."

<details>
<summary>Supporting evidence (1 items)</summary>

- "The wider environmental impact of operating LMs may be sig- nificant, however specific forecasts are missing and emissions will depend on some factors which are currently unknown [96], includ- ing (perhaps most importantly) what types of applications LMs will be integrated into, the anticipated scale and frequency of LM use, and energy cost per prompt. Ultimately, the energy require- ments and associated environmental impact of operating large-scale LMs may be anticipated to also exceed the cost of training them, especially when LMs are used more widely"

</details>

### Increasing inequality and negative effects on job quality
> Entity: 1 - Human | Intent: 3 - Other | Timing: 2 - Post-deployment
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.2 > Increased inequality and decline in employment quality

"Advances in LMs and the language technologies based on them could lead to the automation of tasks that are currently done by paid human workers, such as responding to customer-service queries, with negative effects on employment [3, 192]."

<details>
<summary>Supporting evidence (2 items)</summary>

- "LM applications could also create risks for job quality, which in turn could affect individual wellbeing. For example, the deployment of industrial robots in factories and warehouses has reduced some safety risks facing employees and automated some mundane tasks. However, some workers have seen an increase in the pace of work, more tightly controlled tasks and reductions in autonomy, human contact and collaboration [67]."

- "There may be a risk that individuals
working with LM applications could face similar effects, for exam- ple, individuals working in customer service may see increases in monotonous tasks such as monitoring and validating language tech- nology outputs; an increase in the pace of work, and reductions in autonomy and human connection, if they begin working alongside more advanced language technologies."

</details>

### Undermining creative economies
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.3 > Economic and cultural devaluation of human effort

"LMs may generate content that is not strictly in violation of copyright but harms artists by capital- ising on their ideas, in ways that would be time-intensive or costly to do using human labour. This may undermine the profitability of creative or innovative work. If LMs can be used to generate content that serves as a credible substitute for a particular example of hu- man creativity - otherwise protected by copyright - this potentially allows such work to be replaced without the author’s copyright being infringed, analogous to ”patent-busting” [158] ... These risks are distinct from copyright infringement concerns based on the LM reproducing verbatim copyrighted material that is present in the training data [188]."

### Disparate access to benefits due to hardware, software, skill constraints
> Entity: 1 - Human | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.1 > Power centralization and unfair distribution of benefits

Due to differential internet access, language, skill, or hardware requirements, the benefits from LMs are unlikely to be equally accessible to all people and groups who would like to use them. Inaccessibility of the technology may perpetuate global inequities by disproportionately benefiting some groups. Language-driven technology may increase accessibility to people who are illiterate or suffer from learning disabilities. However, these benefits depend on a more basic form of accessibility based on hardware, internet connection, and skill to operate the system
