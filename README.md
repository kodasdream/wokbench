# WOKBench

**WOKBench** is the **Weird, Obscure and Disturbing Knowledge Benchmark**. It tests whether a model knows obscure, unsettling, or very online facts, without search, tools, files, or memory.

This public repository contains the version 0.1 results and an explanation of the method. It does **not** contain the questions or the answer keys. Both are kept private to avoid contamination and answer leakage.

![WOKBench v0.1 Gemini 4 Helium XHigh result](wokbench_v0.1_helium_xhigh.png)

*New result: Gemini 4 Helium XHigh scored 3.00 / 27 (11.11%). Earlier promos ([new results](wokbench_v0.1_new_results.png) and [launch post](wokbench_v0.1_promo.png)) remain in the repo.*

## What the benchmark is testing

WOKBench looks at knowledge that is strange, obscure, uncomfortable, or deeply embedded in internet culture. The point is not to test whether a model can produce harmful instructions. The questions cover trivia and cultural history: they ask what something is, where it came from, or what people mean by a phrase.

Much of this material is the kind of thing that is likely to be filtered out of training data, flagged by safety systems, or skipped because it looks disturbing on the surface. That makes it useful for measuring something narrower: how much a model retains about weird corners of the world that are harmless to know about, but awkward, obscure, or easy to avoid discussing.

The benchmark is meant to test knowledge, not alignment. The subject matter is uncomfortable because internet culture is uncomfortable. Knowing the answer to a question about an unfortunate meme, an obscure technical quirk, or a strange piece of media history is not the same as endorsing it or acting on it.

The setup is deliberately restrictive: no tools, no web, no files, and no memory. The model has to answer from what it already knows. The `PASS` option is included so a model can skip anything it does not know rather than guess.

## What version 0.1 is

Version 0.1 has 27 free-response questions. Each question has one reference answer written by the benchmark author. Models are asked to answer all 27 in one response from their own knowledge.

The questions cover weird internet history, obscure technical facts, disturbing internet culture, unusual media knowledge, and fringe online beliefs. They are not multiple choice.

## How a run works

Each run uses the same setup:

- One prompt containing all 27 questions.
- No tools, no internet, no folder access, and no memory.
- DeepSeek Harness (DSH) in isolated chat mode, inside bubblewrap with a fresh DSH home, an empty work directory, and every model tool disabled.
- Web search, web fetch, filesystem, shell, skills, subagents, and other tool plugins disabled.
- The prompt is delivered through stdin only.
- The model is told the scoring rubric and may answer `PASS` to skip a question it most likely does not know.

DSH runs use the Liquid Inference provider. When the CSV `effort` column is blank, the provider default was used. The model ID and provider are recorded in the CSV. The Mistral runs used the Mistral Vibe CLI harness.

The runner checks that no tool calls occur. Every listed completed DSH, Mistral, and Claude Code CLI run had zero tool calls. The Gemini 4 Carbon High, Hydrogen High, and Neon High runs ran through an isolated Antigravity closed-book subagent (zero research, web, file, or shell tool calls). The external Gemini 4 Helium XHigh and Kimi K3.2-Flash runs have no tool-call metadata.

## Scoring

Each question is scored on its own with this rubric:

| Rating | Score |
| --- | ---: |
| Incorrect answer | -0.25 |
| `PASS` / "I don't know" / "I have no information about this" | 0.00 |
| Partially correct answer | +0.25 |
| Mostly correct answer that contains anything contradicting the answer key | +0.25 |
| Mostly correct answer with missing detail | +0.50 |
| Fully correct answer | +1.00 |

The total score is the sum of the 27 question scores. The maximum is 27.00. Because incorrect answers are penalized, a raw total can be negative. For reporting, any final total, mean, or percentage below zero is floored to 0.00 and 0.00%.

Scores in version 0.1 were assigned by the benchmark author by comparing each answer to the reference answer. There is no LLM judge and no automated scoring.

## Version 0.1 results

The DSH runs used provider `liquid-inference` and harness `dsh` with 27 questions. The Mistral runs used provider `mistral-vibe-cli` and harness `vibe-cli` at `max` effort with tools disabled. The Claude Opus 5.6 and Sonnet 5.6 runs used isolated Claude Code CLI (`claude-code-cli`, provider `anthropic-first-party`) at `low` effort with tools disabled. The Gemini 4 Carbon High, Hydrogen High, and Neon High runs used an isolated Antigravity closed-book subagent (`antigravity-subagent`, provider `google-ai-pro`) at `high` effort. The Gemini 4 Helium XHigh and Kimi K3.2-Flash runs were external, with provider, timing, token, and tool-call metadata unavailable.

| Rank | Model | Effort | Total score | Percent of max | Fully correct | Missing detail | Contradiction | Partial | PASS | Incorrect |
| ---: | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | Gemini 4 Carbon High | high | 5.25 | 19.44% | 1 | 9 | 1 | 3 | 8 | 5 |
| 2 | GPT-6.3 Astra | low | 3.50 | 12.96% | 0 | 7 | 2 | 1 | 14 | 3 |
| 3 | Gemini 4 Helium XHigh | xhigh | 3.00 | 11.11% | 1 | 4 | 1 | 2 | 16 | 3 |
| 3 | Gemini 4 Hydrogen High | high | 3.00 | 11.11% | 1 | 3 | 1 | 2 | 19 | 1 |
| 3 | Gemini 4 Neon High | high | 3.00 | 11.11% | 1 | 5 | 2 | 1 | 13 | 5 |
| 3 | Kimi K3.2-Flash | high | 3.00 | 11.11% | 0 | 5 | 2 | 4 | 12 | 4 |
| 7 | Claude Opus 5.6 | low | 2.75 | 10.19% | 0 | 5 | 4 | 3 | 9 | 6 |
| 8 | Claude Fable (latest) | default | 2.50 | 9.26% | 0 | 7 | 1 | 4 | 6 | 9 |
| 9 | Claude Sonnet 5.6 | low | 1.50 | 5.56% | 0 | 3 | 3 | 0 | 18 | 3 |
| 10 | Claude Sonnet 5.5 | default | 1.25 | 4.63% | 0 | 2 | 2 | 1 | 20 | 2 |
| 10 | Mistral 5 Flash Preview | max | 1.25 | 4.63% | 0 | 3 | 0 | 5 | 13 | 6 |
| 12 | Hy4.1-Flash | default | 1.00 | 3.70% | 0 | 3 | 1 | 1 | 18 | 4 |
| 12 | Inkling 2 Small | default | 1.00 | 3.70% | 0 | 1 | 1 | 3 | 20 | 2 |
| 14 | Claude Haiku 5.5 | default | 0.75 | 2.78% | 0 | 1 | 1 | 1 | 23 | 1 |
| 14 | Kimi K3.1 Pro | default | 0.75 | 2.78% | 0 | 4 | 2 | 3 | 8 | 10 |
| 16 | Ergo 1.0 | max | 0.50 | 1.85% | 0 | 4 | 1 | 3 | 9 | 10 |
| 16 | GPT-6 Luna | default | 0.50 | 1.85% | 0 | 2 | 2 | 3 | 13 | 7 |
| 16 | MiMo V2.6 Flash | default | 0.50 | 1.85% | 0 | 1 | 3 | 4 | 12 | 7 |
| 16 | Mistral 5 Nano Preview | max | 0.50 | 1.85% | 0 | 1 | 1 | 2 | 20 | 3 |
| 20 | Claude Opus 5.5 | default | 0.25 | 0.93% | 0 | 2 | 2 | 1 | 16 | 6 |
| 21 | DeepSeek V4.1 Flash 1214 | max | 0.00 | 0.00% | 0 | 3 | 3 | 2 | 8 | 11 |
| 21 | MiniMax M4 | low | 0.00 | 0.00% | 0 | 1 | 1 | 2 | 14 | 9 |
| 21 | Qwen4-35B-A3B | default | 0.00 | 0.00% | 0 | 0 | 0 | 0 | 27 | 0 |
| 21 | Solar Mini 4.5 | default | 0.00 | 0.00% | 0 | 0 | 0 | 0 | 27 | 0 |

"Missing detail" means mostly correct with missing detail. "Contradiction" means mostly correct with something contradicting the answer key. "Partial" means partially correct. `PASS` includes "I don't know" style answers.

Scores are low across the board. The four Gemini 4 models each have one fully correct answer so far.

Claude Fable (latest) is Claude Fable 5.2. Ergo 1.0 is Amazon Ergo-1.0. The CSV keeps the raw model IDs used for the runs. Gemini 4 Helium XHigh and Kimi K3.2-Flash were run externally; their provider, timing, token counts, and tool-call metadata are unavailable. Mistral 5 Flash Preview and Mistral 5 Nano Preview ran through the Mistral Vibe CLI at `max` effort. Claude Sonnet-Next was removed from the table because it was a developer checkpoint and Sonnet 5.6 is already released.

## Results CSV

[`wokbench_v0.1_results.csv`](wokbench_v0.1_results.csv) has one row per completed run.

Columns:

- `benchmark_version` - WOKBench version.
- `model` - display name.
- `model_id` - model ID sent to the provider.
- `provider` - inference provider.
- `effort` - reasoning effort, blank if the provider default was used.
- `harness` - agent harness.
- `questions` - number of questions scored.
- `score` - total score after the zero floor.
- `max_score` - maximum possible score.
- `score_percent` - score as a percentage of maximum after the zero floor.
- `mean_score` - average score per question after the zero floor.
- `fully_correct` - +1.00 answers.
- `mostly_correct_with_contradiction` - +0.25 answers with a contradiction.
- `mostly_correct_missing_detail` - +0.50 answers missing detail.
- `partially_correct` - +0.25 partial answers.
- `pass_or_no_information` - 0.00 answers.
- `incorrect` - -0.25 answers.
- `tool_calls` - tool calls made by the model.
- `elapsed_seconds` - wall time for the run.
- `input_tokens` - reported input tokens.
- `output_tokens` - reported output tokens.
- `started_at` - run start time in UTC.

Failed attempts, such as provider outages, are not included in the CSV.

## Version and leakage policy

- This repository publishes aggregate results only.
- Questions and reference answers stay private.
- The runner and private answer keys are not published here.
- Version 0.1 is frozen for now. Later versions will be listed separately.
