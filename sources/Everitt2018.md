---
quickref: "Everitt2018"
title: "AGI Safety Literature Review"
year: 2018
authors: "Everitt. Lea & Hutter"
type: "Preprint"
doi: "10.48550/arXiv.1805.01109"
risk_count: 12
---

# AGI Safety Literature Review

| Field | Value |
|:------|:------|
| Authors | Everitt, T, Lea, G, Hutter, M |
| Year | 2018 |
| Type | Preprint |
| DOI | 10.48550/arXiv.1805.01109 |
| URL | https://arxiv.org/pdf/1805.01109 |
| Citations | 158.0 |

**Total risks extracted: 12**

---

## Value specification
> Entity: 1 - Human | Intent: 3 - Other | Timing: 2 - Post-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.1 > AI pursuing its own goals in conflict with human goals or values

"How do we get an AGI to work towards the right goals? MIRI
calls this value specification. Bostrom (2014) discusses this problem at length, ar- guing that it is much harder than one might naively think. Davis (2015) criticizes Bostrom’s argument, and Bensinger (2015) defends Bostrom against Davis’ criticism. Reward corruption, reward gaming, and negative side effects are subproblems of value specification highlighted in the DeepMind and OpenAI agendas."

## Reliability
> Entity: 1 - Human | Intent: 3 - Other | Timing: 2 - Post-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.1 > AI pursuing its own goals in conflict with human goals or values

"How can we make an agent that keeps pursuing the goals we have designed
it with? This is called highly reliable agent design by MIRI, involving decision theory and logical omniscience. DeepMind considers this the self-modification subproblem."

## Corrigibility
> Entity: 3 - Other | Intent: 2 - Unintentional | Timing: 3 - Other
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.1 > AI pursuing its own goals in conflict with human goals or values

"If we get something wrong in the design or construction of an agent, will the agent cooperate in us trying to fix it? This is called error-tolerant design by MIRI-AF and corrigibility by Soares, Fallenstein, et al. (2015). The problem is connected to safe interruptibility as considered by DeepMind."

## Security
> Entity: 1 - Human | Intent: 2 - Unintentional | Timing: 1 - Pre-deployment
>
> Domain: 2. Privacy & Security | Sub-domain: 2.2 > AI system security vulnerabilities and attacks

"How to design AGIs that are robust to adversaries and adversarial environ-
ments? This involves building sandboxed AGI protected from adversaries (Berkeley), and agents that are robust to adversarial inputs (Berkeley, DeepMind)."

## Safe learning
> Entity: 2 - AI | Intent: 2 - Unintentional | Timing: 1 - Pre-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.3 > Lack of capability or robustness

"AGIs should avoid making fatal mistakes during the learning phase.
Subproblems include safe exploration and distributional shift (DeepMind, OpenAI), and continual learning (Berkeley)."

## Intelligibility
> Entity: 1 - Human | Intent: 2 - Unintentional | Timing: 1 - Pre-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.4 > Lack of transparency or interpretability

"How can we build agent’s whose decisions we can understand? Con-
nects explainable decisions (Berkeley) and informed oversight (MIRI)."

## Societal consequences
> Entity: 2 - AI | Intent: 3 - Other | Timing: 3 - Other

"Societal consequences: AGI will have substantial legal, economic, political, and military consequences. Only the FLI agenda is broad enough to cover these issues, though many of the mentioned organizations evidently care about the issue (Brundage et al., 2018; DeepMind, 2017)."

## Subagents
> Entity: 2 - AI | Intent: 1 - Intentional | Timing: 2 - Post-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.2 > AI possessing dangerous capabilities

"An AGI may decide to create subagents to help it with its task (Orseau, 2014a,b; Soares, Fallenstein, et al., 2015). These agents may for example be copies of the original agent’s source code running on additional machines. Subagents constitute a safety concern, because even if the original agent is successfully shut down, these subagents may not get the message. If the subagents in turn create subsubagents, they may spread like a viral disease."

## Malign belief distributions
> Entity: 3 - Other | Intent: 3 - Other | Timing: 1 - Pre-deployment
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.3 > Lack of capability or robustness

"Christiano (2016) argues that the universal distribution M (Hutter, 2005; Solomonoff, 1964a,b, 1978) is malign. The argument is somewhat intricate, and is based on the idea that a hypothesis about the world often includes simulations of other agents, and that these agents may have an incentive to influence anyone making decisions based on the distribution. While it is unclear to what extent this type of problem would affect any practical agent, it bears some semblance to aggressive memes, which do cause problems for human reasoning (Dennett, 1990)."

## Physicalistic decision-making
> Entity: 4 - Not coded | Intent: 4 - Not coded | Timing: 4 - Not coded

"The rational agent framework is pervasive in the study of artificial intelligence. It typically assumes that a well-delineated entity interacts with an environment through action and observation channels. This is not a realistic assumption for physicalistic agents such as robots that are part of the world they interact with (Soares and Fallenstein, 2014, 2017)."

## Multi-agent systems
> Entity: 4 - Not coded | Intent: 4 - Not coded | Timing: 4 - Not coded

"An artificial intelligence may be copied and distributed, allowing instances of it to interact with the world in parallel. This can significantly boost learning, but undermines the concept of a single agent interacting with the world."

## Meta-cognition
> Entity: 3 - Other | Intent: 2 - Unintentional | Timing: 3 - Other
>
> Domain: 7. AI System Safety, Failures, & Limitations | Sub-domain: 7.3 > Lack of capability or robustness

"Agents that reason about their own computational resources and logically uncertain events can encounter strange paradoxes due to Godelian limitations (Fallenstein and Soares, 2015; Soares and Fallenstein, 2014, 2017) and shortcomings of probability theory (Soares and Fallenstein, 2014, 2015, 2017). They may also be reflectively unstable, preferring to change the principles by which they select actions (Arbital, 2018)."
