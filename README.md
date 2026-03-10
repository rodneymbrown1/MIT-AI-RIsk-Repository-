# The AI Risk Repository

> A comprehensive database of risks from artificial intelligence, based on the MIT AI Risk Repository V4 (December 2025).

**1835 risks** extracted from **74 source papers**, with **665 supporting evidence items**.

Cite as: Slattery, P., Saeri, A. K., Grundy, E. A. C., Graham, J., Noetel, M., Uuk, R., Dao, J., Pour, S., Casper, S., & Thompson, N. (2025). The AI Risk Repository: A comprehensive meta-review, database, and taxonomy of risks from artificial intelligence. arXiv preprint arXiv:2408.12622.

License: CC BY 4.0

Website: https://airisk.mit.edu/

---

## Repository Structure

```
.
|-- README.md                    # This file
|-- taxonomies/                  # Classification systems
|   |-- causal-taxonomy.md       # Entity, Intent, Timing
|   |-- domain-taxonomy.md       # 7 domains, 23 sub-domains
|   +-- statistics/              # Distribution statistics
|-- domains/                     # Risks organized by domain taxonomy
|   |-- 1-discrimination-and-toxicity/
|   |-- 2-privacy-and-security/
|   |-- 3-misinformation/
|   |-- 4-malicious-actors-and-misuse/
|   |-- 5-human-computer-interaction/
|   |-- 6-socioeconomic-and-environmental/
|   |-- 7-ai-system-safety/
|   +-- x-other-and-excluded/
|-- sources/                     # Risks organized by source paper
|   |-- _index.md                # All 74 papers listed
|   +-- [QuickRef].md            # One file per paper
+-- metadata/                    # Changelog, criteria, explainer
```

## Quick Navigation

### By Domain (recommended for topic-based lookup)

| # | Domain | Risks |
|:--|:-------|:------|
| 1 | [Discrimination and Toxicity](domains/1-discrimination-and-toxicity/_index.md) | 224 |
| 2 | [Privacy and Security](domains/2-privacy-and-security/_index.md) | 199 |
| 3 | [Misinformation](domains/3-misinformation/_index.md) | 80 |
| 4 | [Malicious Actors and Misuse](domains/4-malicious-actors-and-misuse/_index.md) | 268 |
| 5 | [Human-Computer Interaction](domains/5-human-computer-interaction/_index.md) | 106 |
| 6 | [Socioeconomic and Environmental](domains/6-socioeconomic-and-environmental/_index.md) | 299 |
| 7 | [AI System Safety, Failures, and Limitations](domains/7-ai-system-safety/_index.md) | 421 |
| X | [Other and Excluded](domains/x-other-and-excluded/_index.md) | 0 |

### By Source Paper

See [sources/_index.md](sources/_index.md) for all 74 papers.

### By Causal Factor

See [taxonomies/causal-taxonomy.md](taxonomies/causal-taxonomy.md) for the Entity/Intent/Timing classification system.
