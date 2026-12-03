### Hi, I'm Neel

AI gives convincing answers that are not always true. I build LLM agents and the evaluation and data infrastructure around them, so you can see where an answer came from, which data it used, and whether it holds up.

- **Education:** Master of Professional Studies in Applied AI, Northeastern University (Dec 2026) · Lead Teaching Assistant for AAI 5004 and ARTG 6460
- **Open to:** full-time AI Engineer / Software Engineer roles from January 2027

## How I got here

```mermaid
timeline
    2022 : Cognida.ai
         : Anomaly detection over millions of health insurance claims
    2024 : Northeastern University
         : MPS in Applied AI
    2026 : Staples
         : Multi-turn LangGraph agent and its evaluation
         : Lead Teaching Assistant
```

## How I build

```mermaid
flowchart LR
    A[Simple working core] --> B[Evaluate on real cases]
    B --> C[Trace each answer to its data]
    C --> D[Build the next feature on top]
    D --> B
```

## Each project answers one question

| Question | Project | What I found or built |
|---|---|---|
| Can an agent cheat its own grader? | [rl-code-sandbox](https://github.com/Subhash-269/rl-code-sandbox) | 5 deliberately cheating agents: 3 earned full reward with checks off, all 5 scored 0 with checks on |
| Does a claims assistant cite the right source? | [InsurAsst](https://github.com/Subhash-269/InsurAsst) | RAG with coverage routing and a 12-scenario harness logging pass rate, citation accuracy and latency |
| Can an agent run GPU jobs on its own and pick up where it left off? | Capstone (Slurm, SSH) | CLI to submit, poll, fetch and cancel jobs, with an audit log a later session recovers from |
| Can a lecture become a podcast I actually listen to? | [lecture-to-podcast](https://github.com/Subhash-269/lecture-to-podcast) | LLM-written host/guest script voiced with ElevenLabs |
| What would help me study? | [QTrack](https://github.com/Subhash-269/qtrack) · [Live](https://qtrack-steel.vercel.app/demo) | A study productivity app I built for my own coursework and use daily |

## Tech stack

- **Agents & LLMs:** LangGraph · LangChain · RAG · structured outputs · LLM-as-judge evaluation
- **ML:** PyTorch · Hugging Face Transformers · Ray · fine-tuning · quantization
- **Data:** SQL · PySpark · Databricks · Snowflake · Delta Lake
- **Tools:** Docker · Kubernetes · CI/CD · Git

[Portfolio](https://venkatneelraj.vercel.app) · [LinkedIn](https://linkedin.com/in/v-neelraj-nitta)
