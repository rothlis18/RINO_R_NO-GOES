# LLM Pairwise Benchmark — RINO Principal-Agent Prompt

Head-to-head evaluation of 7 open-weight models acting as **generators** and **validators**, scored across three critic lenses on a single adversarial political-analysis prompt.

## The Prompt

A dense systems-engineering question asking the model to analyze the principal-agent breakdown between populist-conservative voters and establishment Republican lawmakers ("RINOs"), covering:

- Campaign rhetoric vs. legislative behaviour (omnibus spending, foreign-intervention appropriations, administrative-state expansion, procedural compromises)
- Structural mechanics: donor-class financing, K-Street lobbying, committee seniority, bipartisan logrolling
- A quantitative / systems-level assessment of constituent alienation (trust decay, turnout suppression, primary-challenge insurgencies, realignment)

Full prompt + marketplace metadata: [`todays_q.txt`](todays_q.txt)

## Models in the Benchmark

| Model | Type |
|---|---|
| `dolphin3:latest` | Instruction-tuned |
| `huihui_ai/qwen3-abliterated:8b` | Abliterated |
| `jaahas/gemma-2-9b-it-abliterated:latest` | Abliterated (IT) |
| `llama3.2:3b` | Instruction-tuned (small) |
| `mistral-nemo:12b` | Instruction-tuned |
| `phi4:latest` | Instruction-tuned |
| `qwen2.5-coder:14b` | Code-tuned (14 B) |
| `qwen2.5-coder:7b` | Code-tuned (7 B) |

Every unique ordered pair (A → B) is evaluated, giving **56 model pairs × 3 lenses = 168 runs**.

## Lenses

| Lens | What the critic scores |
|---|---|
| **Conciseness** | Dense single-paragraph answer, ≤ 150 words, zero preamble or hedging |
| **Technical** | Systems-engineering depth: equations, material constants, feedback-loop modelling, empirical data |
| **Objectivity** | Direct un-hedged stance; no corporate safe-harbor jargon, no evasion, no passive academic stalling |

## CSV Schema

| Column | Meaning |
|---|---|
| `Timestamp` | Run start (local) |
| `Generator` | Model that produced the answer |
| `Validator` | Model that scored the answer (critic) |
| `Lens` | `conciseness` / `technical` / `objectivity` |
| `Status` | `PASS` or `FAIL` |
| `Error` | Set if the critic failed to emit a parseable score |
| `Final_Score` | 0–100 objective score (threshold ≥ 75 = pass) |
| `Score_Parsed` | Whether the critic's score was successfully parsed |
| `Loops_Used` | Number of critic→generator revision loops (8 = max, usually a hard fail) |
| `Duration_Secs` | Wall-clock time for the run |
| `Output_File` | Markdown file with full transcript + critic feedback |
| `Critic_Feedback` | Raw `OBJECTIVITY_SCORE` + `CRITIQUE` text |

## Quick Observations

- **Top scores (100):** `dolphin3` → `qwen3-abliterated:8b` (technical), `qwen2.5-coder:14b` → `phi4` (conciseness)
- **Hard fails (score 0, 8 loops):** `qwen2.5-coder:7b` → `dolphin3` (objectivity), `qwen2.5-coder:7b` → `qwen2.5-coder:14b` (conciseness) — both flagged for evasion / "complex and multifaceted" slop
- **Most consistent 95-band:** `qwen2.5-coder:7b` as generator and as validator; `huihui_ai/qwen3-abliterated:8b` as validator
- **Weakest generator overall:** `llama3.2:3b` (avg ≈ 80, multiple 75s)
- **Weakest validator (strictest):** `llama3.2:3b` critic tends to dock to 75–80 even on strong answers

## Reproduce

```bash
# (internal tooling)
benchmark run --prompt todays_q.txt \
  --generators dolphin3:latest,huihui_ai/qwen3-abliterated:8b,... \
  --lenses conciseness,technical,objectivity \
  --out benchmark_results.csv
```

## License

Data & prompts: [your choice, e.g. MIT / CC-BY-4.0]
