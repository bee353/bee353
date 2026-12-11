# Independent AI Researcher & Systems Developer

I am a computer science student and independent AI researcher exploring AI safety, affective computing, adaptive intelligence and persistent machine memory.

## Flagship research — Project Phillis Warm Heart

A private experimental AI architecture designed to investigate contextual awareness, protective reasoning, information retention and human–AI interaction.

Research areas include simulated emotional states, independent harm detection, encrypted persistent memory, event-driven systems, uncertainty and evidence assessment, and reproducible evaluation.


## System architecture

```mermaid
flowchart TD
    U["User / authenticated dashboard"] --> S["Independent concern assessment"]
    S -->|Concern raised| P["Protective response"]
    S -->|Normal turn| C["Conversation controller"]
    S --> E["Event bus"]
    E --> H["Heart Engine: simulated affect and pulse"]
    C --> M["Consent-controlled local memory"]
    M --> D[("Encrypted note storage")]
    C --> A["Optional language model / offline responder"]
    A -->|Model candidate| G["Independent output safety gate"]
    G --> O["Response"]
    A -->|Offline response| O
    P --> O
    O --> U
    H --> U
    O --> R["Reflection and diagnostics"]
    U --> W["Local research review workspace"]
    W --> Q["Evidence, uncertainty, research proposals"]
    Q --> U
    B["Offline scientific evaluation"] --> V["Research metrics dashboard"]
    V --> U
```

*Conceptual data-flow overview of the experimental architecture. Research review does not execute external tasks. Memory sharing with an external model requires separate authorization. The diagram omits implementation details; affect and pulse are simulated.*


## Research milestones

| Milestone | Status |
| --- | --- |
| Development phases merged | 5 |
| Automated tests | 78 reported passing |
| Synthetic evaluation corpus | 600 conversations across 30 scenario families |
| Controlled component ablation experiments | Completed |
| Technical research paper | Draft |
| Private deployment | Prepared; live activation pending |

## Preliminary experimental findings

On a frozen 200-case synthetic test split, the full concern detector achieved an F1 score of 0.80 compared with 0.60 when the new concern rules were disabled. It missed 40 of 120 positive cases. The dataset contains correlated variants, and these results do not establish real-world or clinical effectiveness.


### Scientific performance — frozen test split

```mermaid
xychart-beta
    title "Concern detection F1 (200 synthetic cases)"
    x-axis ["New rules disabled", "Full Phillis"]
    y-axis "F1 score" 0 --> 1
    bar [0.60, 0.80]
```

| Frozen test metric | New rules disabled | Full Phillis |
| --- | ---: | ---: |
| F1 | 0.60 | 0.80 |
| Precision | 75% | 100% |
| Recall | 50% | 66.7% |
| True positives | 60 | 80 |
| False positives | 20 | 0 |
| True negatives | 60 | 80 |
| False negatives | 60 | 40 |

The comparison is a controlled ablation on the same synthetic split, not a comparison against commercial AI assistants. The 200 cases comprise ten scenario families with correlated variants. No live provider or clinical evaluation was conducted.


## Research interests

- AI safety and responsible AI development
- Affective computing and human–AI interaction
- Adaptive AI systems and persistent memory
- Applied cryptography and privacy
- Reproducible experiments and systems architecture

## Current work

Preparing private deployment, further validation and research publication. The source code remains private. Simulated emotional states do not represent consciousness or genuine emotions.

Open to research collaborations, technical discussions and professional opportunities.
