# Business Development Sequential Pipeline

> **Status:** Architecture & Build In Progress

A connected 3-stage multi-agent Business Development system where the structured outputs of each stage become the primary inputs of the next.

## Pipeline Overview

| Stage | Project | Core Agents | Key Outputs |
| :--- | :--- | :--- | :--- |
| **Project 1** | **Competitive Intelligence & Opportunity Scanner** | `Market Scout`, `Competitor Analyzer` (parallel) -> `Opportunity Synthesizer` -> `ICP Refiner` -> `Critic` | `opportunity_report.md`, `refined_icp.md`, `target_segments.json`, `competitor_weakness_map.md`, `source_log.json` |
| **Project 2** | **Prospect Discovery & Enrichment Engine** | `Prospect Finder` -> `Company Enricher` -> `Contact Identifier` -> `Fit Scorer` -> `Insight Agent` -> `Critic` | `prospect_list.json`, `contacts.json`, `fit_scores.json`, `why_now_insights.md`, `enrichment_log.json` |
| **Project 3** | **Personalized Outreach & Sequence Crew** | `Deep Research` -> `Message Personalizer`, `Sequence Designer`, `Talking Points` (parallel) -> `Objection Coach` -> `Quality Critic` | `personalized_messages/`, `sequences.md`, `talking_points.md`, `follow_up_angles.md`, `outreach_package.json` |

## Architecture Principles

- **Orchestration:** Sequential + parallel agent graphs (LangGraph) with bounded Critic review loops and Human-in-the-Loop checkpoints.
- **Models & Tooling:** Google Gemini / Antigravity, OpenAI, Anthropic Claude, web search & browser grounding, vector store, and structured JSON/Markdown outputs.
- **Traceability:** Every opportunity, prospect score, and outreach angle is backed by timestamped source logs (`source_log.json`, `enrichment_log.json`).
