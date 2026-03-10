---
quickref: "Shelby2023"
title: "Sociotechnical Harms of Algorithmic Systems: Scoping a Taxonomy for Harm Reduction"
year: 2023
authors: "Shelby et al."
type: "Conference Paper"
doi: "10.1145/3600211.3604673"
risk_count: 25
---

# Sociotechnical Harms of Algorithmic Systems: Scoping a Taxonomy for Harm Reduction

| Field | Value |
|:------|:------|
| Authors | Shelby R, Rismani S, Henne K, Moon A, Rostamzadeh N, Nicholas P, Yilla-Akbari N, Gallegos J, Smart A, Garcia E, Virk G |
| Year | 2023 |
| Type | Conference Paper |
| DOI | 10.1145/3600211.3604673 |
| URL | https://doi.org/10.1145/3600211.3604673 |
| Citations | 79.0 |

**Total risks extracted: 25**

---

## Representational Harms
> Entity: 3 - Other | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.1 > Unfair discrimination and misrepresentation

"beliefs about different social groups that reproduce unjust societal hierarchies"

### Stereotyping social groups
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.1 > Unfair discrimination and misrepresentation

Stereotyping in an algorithmic system refers to how the system’s outputs reflect “beliefs about the characteristics, attributes, and behaviors of members of certain groups....and about how and why certain attributes go together"

### Demeaning social groups
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.1 > Unfair discrimination and misrepresentation

Demeaning of social groups to occur when they are when they are “cast as being lower status and less deserving of respect"... discourses, images, and language used to marginalize or oppress a social group... Controlling images include forms of human-animal confusion in image tagging systems

### Erasing social groups
> Entity: 1 - Human | Intent: 2 - Unintentional | Timing: 3 - Other
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.3 > Unequal performance across groups

people, attributes, or artifacts associated with specific social groups are systematically absent or under-represented... Design choices [143] and training data [212] influence which people
and experiences are legible to an algorithmic system

### Alienating social groups
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.1 > Unfair discrimination and misrepresentation

when an image tagging system does not acknowledge the relevance of someone’s membership in a specific social group to what is depicted in one or more images

### Denying people the opportunity to self-identify
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.1 > Unfair discrimination and misrepresentation

complex and non-traditional ways in which humans are represented and classified automatically, and often at the cost of autonomy loss... such as categorizing someone who identifies as non-binary into a gendered category they do not belong ... undermines people’s ability to disclose aspects of their identity on their own terms

### Reifying essentialist categories
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.1 > Unfair discrimination and misrepresentation

algorithmic systems that reify essentialist social categories can be understood as when systems that classify a person’s membership in a social group based on narrow, socially constructed criteria that reinforce perceptions of human difference as inherent, static and seemingly natural... especially likely when ML models or human raters classify a person’s attributes – for instance, their gender, race, or sexual orientation – by making assumptions based on their physical appearance

## Allocative Harms
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.1 > Unfair discrimination and misrepresentation

"These harms occur when a system withholds information, opportunities, or resources [22] from historically marginalized groups in domains that affect material well-being [146], such as housing [47], employment [201], social services [15, 201], finance [117], education [119], and healthcare [158]."

### Opportunity loss
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.1 > Unfair discrimination and misrepresentation

Opportunity loss occurs when algorithmic systems enable disparate access to information and resources needed to equitably participate in society, including the withholding of housing through targeting ads based on race [10] and social services along lines of class [84]

### Economic loss
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.1 > Unfair discrimination and misrepresentation

Financial harms [52, 160] co-produced through algorithmic systems, especially as they relate to lived experiences of poverty and economic inequality... demonetization algorithms that parse content titles, metadata, and text, and it may penalize words with multiple meanings [51, 81], disproportionately impacting queer, trans, and creators of color [81]. Differential pricing algorithms, where people are systematically shown different prices for the same products, also leads to economic loss [55]. These algorithms may be especially sensitive to feedback loops from existing inequities related to education level, income, and race, as these inequalities are likely reflected in the criteria algorithms use to make decisions [22, 163].

## Quality-of-Service Harms
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.3 > Unequal performance across groups

"These harms occur when algorithmic systems disproportionately underperform for certain groups of people along social categories of difference such as disability, ethnicity, gender identity, and race."

### Alienation
> Entity: 3 - Other | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.3 > Unequal performance across groups

Alienation is the specific self-estrangement experienced at the time of technology use, typically surfaced through interaction with systems that under-perform for marginalized individuals

### Increased labor
> Entity: 3 - Other | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.3 > Unequal performance across groups

increased burden (e.g., time spent) or effort required by members of certain social groups to make systems or products work as well for them as others

### Service/benefit loss
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 1. Discrimination & Toxicity | Sub-domain: 1.3 > Unequal performance across groups

degraded or total loss of benefits of using algorithmic systems with inequitable system performance based on identity

## Interpersonal Harms
> Entity: 3 - Other | Intent: 3 - Other | Timing: 2 - Post-deployment
>
> Domain: 5. Human-Computer Interaction | Sub-domain: 5.2 > Loss of human agency and autonomy

Interpersonal harms capture instances when algorithmic systems adversely shape relations between people or communities.

### Loss of agency/control
> Entity: 3 - Other | Intent: 3 - Other | Timing: 2 - Post-deployment
>
> Domain: 5. Human-Computer Interaction | Sub-domain: 5.2 > Loss of human agency and autonomy

Loss of agency occurs when the use [123, 137] or abuse [142] of algorithmic systems reduces autonomy. One dimension of agency loss is algorithmic profiling [138], through which people are subject to social sorting and discriminatory outcomes to access basic services... presentation of content may lead to “algorithmically informed identity change. . . including [promotion of] harmful person identities (e.g., interests in white supremacy, disordered eating, etc.).” Similarly, for content creators, desire to maintain visibility or prevent shadow banning, may lead to increased conforming of content

### Technology-facilitated violence
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 2 - Post-deployment
>
> Domain: 4. Malicious Actors & Misuse | Sub-domain: 4.3 > Fraud, scams, and targeted manipulation

Technology-facilitated violence occurs when algorithmic features enable use of a system for harassment and violence [2, 16, 44, 80, 108], including creation of non-consensual sexual imagery in generative AI... other facets of technology-facilitated violence, include doxxing [79], trolling [14], cyberstalking [14], cyberbullying [14, 98, 204], monitoring and control [44], and online harassment and intimidation [98, 192, 199, 226], under the broader banner of online toxicity

### Diminished health & well-being
> Entity: 2 - AI | Intent: 3 - Other | Timing: 2 - Post-deployment
>
> Domain: 5. Human-Computer Interaction | Sub-domain: 5.1 > Overreliance and unsafe use

algorithmic behavioral exploitation [18, 209], emotional manipulation [202] whereby algorithmic designs exploit user behavior, safety failures involving algorithms (e.g., collisions) [67], and when systems make incorrect health inferences

### Privacy violations
> Entity: 2 - AI | Intent: 3 - Other | Timing: 2 - Post-deployment
>
> Domain: 2. Privacy & Security | Sub-domain: 2.1 > Compromise of privacy by leaking or correctly inferring sensitive information

Privacy violation occurs when algorithmic systems diminish privacy, such as enabling the undesirable flow of private information [180], instilling the feeling of being watched or surveilled [181], and the collection of data without explicit and informed consent... privacy violations may arise from algorithmic systems making predictive inference beyond what users openly disclose [222] or when data collected and algorithmic inferences made about people in one context is applied to another without the person’s knowledge or consent through big data flows

## Societal System Harms
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.0 > Socioeconomic & Environmental

"Social system or societal harms reflect the adverse
macro-level effects of new and reconfigurable algorithmic systems,
such as systematizing bias and inequality [84] and accelerating the scale of harm [137]"

### Information harms
> Entity: 3 - Other | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 3. Misinformation | Sub-domain: 3.1 > False or misleading information

information-based harms capture concerns of misinformation, disinformation, and malinformation. Algorithmic systems, especially generative models and recommender, systems can lead to these information harms

### Cultural harms
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 5. Human-Computer Interaction | Sub-domain: 5.2 > Loss of human agency and autonomy

Cultural harm has been described as the development or use of algorithmic systems that affects cultural stability and safety, such as “loss of communication means, loss of cultural property, and harm to social values”

### Civic and political harms
> Entity: 3 - Other | Intent: 1 - Intentional | Timing: 2 - Post-deployment
>
> Domain: 4. Malicious Actors & Misuse | Sub-domain: 4.1 > Disinformation, surveillance, and influence at scale

Political harms emerge when “people are disenfranchised and deprived of appropriate political power and influence” [186, p. 162]. These harms focus on the domain of government, and focus on how algorithmic systems govern through individualized nudges or micro-directives [187], that may destabilize governance systems, erode human rights, be used as weapons of war [188], and enact surveillant regimes that disproportionately target and harm people of color

### Labor & material/Macro-socio economic harms
> Entity: 3 - Other | Intent: 3 - Other | Timing: 2 - Post-deployment
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.1 > Power centralization and unfair distribution of benefits

Algorithmic systems can increase “power imbalances in socio-economic relations” at the societal level [4, 137, p. 182], including through exacerbating digital divides and entrenching systemic inequalities [114, 230]. The development of algorithmic systems may tap into and foster forms of labor exploitation [77, 148], such as unethical data collection, worsening worker conditions [26], or lead to technological unemployment [52], such as deskilling or devaluing human labor [170]... when algorithmic financial systems fail at scale, these can lead to “flash crashes” and other adverse incidents with widespread impacts

### Environmental harms
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.6 > Environmental harm

depletion or contamination of natural resources, and damage to built environments... that may occur throughout the lifecycle of digital technologies [170, 237] from “crale (mining) to usage (consumption) to grave (waste)”
