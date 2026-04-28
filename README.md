# Academic Research Multi-Agent Pipeline

**A 12-agent collaborative system for automated academic paper writing, supporting 10 research modes from literature review to full paper generation.**

Built on the Hermes Agent skill system, this pipeline orchestrates specialized AI agents to handle the complete academic research lifecycle — from topic ideation to publication-ready manuscripts.

## Core Features

- **12 Specialized Agents** — Role-specific agents for deep research, literature review, methodology design, experiment planning, data analysis, writing, peer review, citation management, figure generation, and revision — each with domain-optimized prompts
- **10 Research Modes** — Full paper, literature review only, abstract generation, methodology section, experiment design, peer review simulation, revision response, grant proposal, thesis chapter, and rapid ideation — run only what you need
- **Multi-Database Literature Search** — Parallel search across Google Scholar, arXiv, Semantic Scholar, PubMed, OpenAlex, and CNKI with automatic deduplication and relevance ranking
- **Structured Output** — Generates publication-ready content following journal-specific templates (IEEE, ACM, Springer, Elsevier) with proper citation formatting (APA, Chicago, GB/T 7714)
- **Iterative Refinement Loop** — Built-in self-review cycle where the Peer Review Agent critiques output and the Revision Agent improves it, converging on quality targets

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Agent Orchestration | Hermes Agent Skill System |
| LLM Backends | DeepSeek, MiniMax M2.7, OpenAI API |
| Literature Search | arXiv API, OpenAlex API, Semantic Scholar, PubMed |
| PDF Processing | PyMuPDF, Grobid, marker-pdf |
| Citation Management | Zotero API, BibTeX |
| Visualization | matplotlib, Mermaid, Excalidraw |
| Document Output | python-docx, LaTeX (Jinja2 templates) |
| Language | Python 3.10+ |

## Architecture

```mermaid
graph LR
    subgraph Input
        T[Research Topic / Draft]
    end

    subgraph Planning Phase
        T --> A1[Topic Analyst Agent]
        A1 --> A2[Research Strategist Agent]
        A2 --> A3[Methodology Designer Agent]
    end

    subgraph Research Phase
        A3 --> B1[Literature Search Agent]
        B1 --> B2[Paper Reader Agent]
        B2 --> B3[Data Analyst Agent]
    end

    subgraph Writing Phase
        B3 --> C1[Section Writer Agent × N]
        C1 --> C2[Figure Generator Agent]
        C1 --> C3[Citation Manager Agent]
    end

    subgraph Review Phase
        C2 --> D1[Peer Review Agent]
        C3 --> D1
        D1 --> D2[Revision Agent]
        D2 -->|iterate| C1
        D2 --> E[Final Manuscript]
    end

    subgraph LLM Pool
        L1[DeepSeek R1]
        L2[MiniMax M2.7]
        L3[OpenAI GPT-4o]
    end

    C1 -.-> L1
    B2 -.-> L2
    D1 -.-> L3
```

## Quick Start

```bash
# Install Hermes Agent
pip install hermes-agent

# Load the academic pipeline skills
hermes skill load deep-research
hermes skill load academic-paper
hermes skill load literature-review
hermes skill load academic-paper-reviewer

# Mode 1: Full paper generation
hermes run --mode full-paper \
  --topic "LLM-enhanced financial text analysis for A-share market prediction" \
  --field "Finance + NLP" \
  --output ./paper_output/

# Mode 2: Literature review only
hermes run --mode literature-review \
  --topic "Multi-agent systems for quantitative trading" \
  --databases "scholar,arxiv,semantic_scholar" \
  --max-papers 50

# Mode 3: Peer review simulation
hermes run --mode peer-review \
  --input draft.pdf \
  --reviewers 3 \
  --criteria "methodology,novelty,clarity"

# Mode 4: Grant proposal
hermes run --mode grant-proposal \
  --topic "AI-driven materials discovery" \
  --agency NSFC \
  --duration 3years

# Mode 5: Rapid ideation
hermes run --mode ideation \
  --field "Computer Vision" \
  --constraints "mobile deployment, real-time" \
  --count 10
```

## Example Output

```
═══════════════════════════════════════════════════════
  Academic Pipeline — Mode: full-paper
  Topic: LLM-enhanced Financial Text Analysis
  Elapsed: 12 min 34 sec
═══════════════════════════════════════════════════════

📚 Literature: 47 papers indexed, 32 cited
   Top sources: arXiv (18), Google Scholar (15), CNKI (9)

📊 Sections Generated:
   [✓] Abstract              (285 words)
   [✓] Introduction          (1,420 words)
   [✓] Related Work          (2,180 words)
   [✓] Methodology           (3,050 words)
   [✓] Experiments           (2,750 words)
   [✓] Results & Discussion  (1,890 words)
   [✓] Conclusion            (380 words)
   [✓] References            (32 entries, GB/T 7714)

📈 Figures: 4 generated (architecture diagram, results table, comparison chart, ablation plot)

🔄 Self-Review Cycle:
   Round 1: 8 issues found → revised
   Round 2: 3 issues found → revised
   Round 3: 0 critical issues → done

📄 Output: ./paper_output/manuscript.docx
```

## Supported Research Modes

| # | Mode | Description | Output |
|---|------|-------------|--------|
| 1 | `full-paper` | Complete paper generation | DOCX + LaTeX |
| 2 | `literature-review` | Systematic literature review | Structured markdown |
| 3 | `abstract` | Abstract + keywords | Plain text |
| 4 | `methodology` | Research methodology section | DOCX |
| 5 | `experiment-design` | Experiment plan with code templates | Markdown + Python |
| 6 | `peer-review` | Simulated peer review | Review report |
| 7 | `revision` | Response to review comments | Response letter |
| 8 | `grant-proposal` | Research grant application | DOCX (NSFC/NSF) |
| 9 | `thesis-chapter` | Single thesis chapter | DOCX |
| 10 | `ideation` | Research idea generation | Structured list |

## Project Structure

```
academic-pipeline/
├── skills/
│   ├── deep-research/        # Multi-source deep research agent
│   ├── academic-paper/       # 10-mode paper writing pipeline
│   ├── literature-review/    # Systematic review workflow
│   └── academic-paper-reviewer/  # Multi-perspective review
├── templates/
│   ├── ieee/                 # IEEE format templates
│   ├── springer/             # Springer format templates
│   └── nsfc/                 # NSFC proposal templates
├── scripts/
│   ├── search_parallel.py    # Parallel literature search
│   └── export_docx.py        # DOCX export engine
└── configs/
    └── agents.yaml           # Agent configuration
```

## License

MIT License
