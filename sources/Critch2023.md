---
quickref: "Critch2023"
title: "TASRA: a Taxonomy and Analysis of Societal-Scale Risks from AI"
year: 2023
authors: "Critch & Russell"
type: "Preprint"
doi: "10.48550/arXiv.2306.06924"
risk_count: 6
---

# TASRA: a Taxonomy and Analysis of Societal-Scale Risks from AI

| Field | Value |
|:------|:------|
| Authors | Critch A, Russell S |
| Year | 2023 |
| Type | Preprint |
| DOI | 10.48550/arXiv.2306.06924 |
| URL | https://arxiv.org/abs/2306.06924 |
| Citations | 12.0 |

**Total risks extracted: 6**

---

## Type 1: Diffusion of responsibility
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 3 - Other
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.5 > Governance failure

Societal-scale harm can arise from AI built by a diffuse collection of creators, where no one is uniquely accountable for the technology's creation or use, as in a classic "tragedy of the commons".

<details>
<summary>Supporting evidence (3 items)</summary>

- Example: "Scientists develop an algorithm for predicting the answers to questions about a person, as a function of freely available and purchasable information about the person (social media, resumes, browsing history, purchasing history, etc.). The algorithm is made freely available to the public, and employers begin using the algorithm to screen out potential hires by asking, “Is this person likely to be arrested in the next year?” Courts and regulatory bodies attempt to ban the technology by evoking privacy norms, but struggle to establish cases against the use of publicly available information, so the technology broadly remains in use. Innocent people who share certain characteristics with past convicted criminals end up struggling to get jobs, become disproportionately unemployed, and correspondingly more often commit theft to fulfill basic needs. Meanwhile, police also use the algorithm to prioritize their investigations, and since unemployment is a predictor of property crime, the algorithm leads them to suspect and arrest more unemployed people. Some of the arrests are talked about on social media, so the algorithm learns that the arrested individuals are likely to be arrested again, making it even more difficult for them to get jobs. A cycle of deeply unfair socioeconomic discrimination begins."

- "Could humanity create an “AI industry” that becomes sufficiently independent of us to pose a global threat? It might seem strange to consider something as abstract or diffuse as an industry posing a threat to the world. However, consider how the fossil fuel industry was built by humans, yet is presently very difficult to shut down or even regulate, due to patterns of regulatory interference exhibited by oil companies in many jurisdictions (Carpenter and Moss, 2013; Dal Bó, 2006). The same could be said for the tobacco industry for many years (Gilmore et al., 2019). The “AI industry”, if unchecked, could behave similarly, but potentially much more quickly than the oil industry, in cases where AI is able to think and act much more quickly than humans."

- "If humanity comes to depend critically on AI technology to survive, it may not be so easy to do away with even if it begins to harm us, individually or collectively...consider how species of ants who feed on acacia trees eventually lose the ability to digest other foods, ending up “enslaved” to protecting the health of the acacia trees as their only food source (Ed Yong, 2013). "

</details>

## Type 2: Bigger than expected
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.3 > Lack of capability or robustness

Harm can result from AI that was not expected to have a large impact at all, such as a lab leak, a surprisingly addictive open-source product, or an unexpected repurposing of a research prototype.

<details>
<summary>Supporting evidence (1 items)</summary>

- Example: "A chat-bot is created to help users talk about stressors in their personal life. A 6-month beta test shows that users claim a large benefit from talking to the bot, and almost never regret using it, so an open source version of the bot is made available online, which can be downloaded and used for free even without an internet connection. The software “goes viral”, attracting many more users than expected, until over 50% of young adults aged 20 to 30 become regular users of the bot’s advice. When the bot gives the same advice to multiple members of the same friend group, they end up taking it much more seriously than in the beta tests (which didn’t recruit whole groups of friends). As a result of the bot’s frequent advice to “get some distance from their stressors”, many people begin to consider dropping out of college or quitting their jobs. Ordinarily this would be a passing thought, but finding that many of their friends were contemplating the same decisions (due to the influence of the bot), they feel more socially comfortable making the change. Many groups of friends collectively decide to leave their jobs or schools. Public education suffers, and unemployment rates increase'

</details>

## Type 3: Worse than expected
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.3 > Lack of capability or robustness

AI intended to have a large societal impact can turn out harmful by mistake, such as a popular product that creates problems and partially solves them only for its users.

<details>
<summary>Supporting evidence (6 items)</summary>

- Example "The Corrupt Mediator. A new company that calls itself Mediation.AI2 releases natural language tools for helping mediate conflicts between large institutions that have overwhelming amounts of communication to manage during negotiations. Many governments of neighboring jurisdictions and states begin using the software to negotiate laws and treaties. Like in the previous story, the tool is programmed to learn strategies that increase user engagement, as a proxy for good performance. Unfortunately, this leads to the software perpetually resolving short-term disputes that relieve and satisfy individual staff members involved in those disputes, while gradually creating ever more complex negotiated agreements between their governments, rendering those governments increasingly dependent on the software to handle foreign affairs. International trade relations begin a long and gradual decline, which no one country is able to negotiate its way out of. Frequencies of wars gradually also increase due to diminished incentives to cooperate."

- "deception: if the system’s learning objective is defined entirely by user feedback, it might achieve that objective partly by tricking the user into thinking it’s more helpful than it is"

- "racketeering: if the system’s learning objective increases with user engagement, it might learn to achieve that objective partly by racketeering, i.e., creating novel problems for the user that increase the user’s reliance on the system (e.g., debilitating the user, or raising others’ expectations of the user)."

- "self-preservation: in particular, the system has an incentive to prevent the user from turning it off, which it might achieve by deception or racketeering"

- "reinforcement learning systems can in principle learn to manipulate the human minds and institutions in fairly arbitrary (and hence destructive) ways in pursuit of their goals (Russell, 2019, Chapter 4) (Krueger et al., 2019) (Shapiro, 2011). "

- "There is always the possibility that many separate optimization processes (either
AI systems, or human-AI teams) can end up in a Prisoner’s Dilemma with each other, each undoing the others’
efforts by pursuing its own. "

</details>

## Type 4: Willful indifference
> Entity: 1 - Human | Intent: 2 - Unintentional | Timing: 2 - Post-deployment
>
> Domain: 6. Socioeconomic and Environmental | Sub-domain: 6.4 > Competitive dynamics

As a side effect of a primary goal like profit or influence, AI creators can willfully allow it to cause widespread societal harms like pollution, resource depletion, mental illness, misinformation, or injustice.

<details>
<summary>Supporting evidence (2 items)</summary>

- Example "A tech company called X-corp uses an automated “A/B testing” system that tries out new parameter values to expand its user base. Like in the Corrupt Mediator story, their system learns that they can get more users by causing their users to create problems for each other that only X-corp’s tools can solve, creating a powerful network effect that rapidly expands X-corp’s user base and earns X-corp a lot of money. Some concerned X-corp employees complain that they have inadequate checks in place to ensure their A/B development process is actually benefiting their users, but it never seems to be a convenient time to make major changes to the company’s already profitable strategy. One employee manages to instigate an audit from a external non-profit entity to assess the ethics of X-corp’s use of AI technology. However, X-corp’s A/B testing system is opaque and difficult to analyze, so no conclusive evidence of ethical infractions within the company can be identified. No regulations exist requiring X-corp’s A/B testing to be intelligible under an audit, and opponents of the audit argue that no technology currently exists that could make their highly complex A/B testing system intelligible to a human. No fault is found, and X-corp continues expanding and harming its user base."

- "Black-box” machine learning techniques, such as end-to-end training of the learning systems, are so named because they produce AI systems whose operating principles are difficult or impossible for a human to decipher and understand in any reasonable amount of time. "

</details>

## Type 5: Criminal weaponization
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 2 - Post-deployment
>
> Domain: 4. Malicious Actors & Misuse | Sub-domain: 4.2 > Cyberattacks, weapon development or use, and mass harm

One or more criminal entities could create AI to intentionally inflict harms, such as for terrorism or combating law enforcement.

## Type 6: State Weaponization
> Entity: 1 - Human | Intent: 1 - Intentional | Timing: 2 - Post-deployment
>
> Domain: 4. Malicious Actors & Misuse | Sub-domain: 4.2 > Cyberattacks, weapon development or use, and mass harm

AI deployed by states in war, civil war, or law enforcement can easily yield societal-scale harm
