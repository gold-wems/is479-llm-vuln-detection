# Replication notes

Details behind the results: what was kept, what changed, and every known difference between the Vul-RAG paper's description and the code that was run. Page and section numbers refer to Du et al., "Vul-RAG" (arXiv:2406.11147v3).

## What was kept

- **Code:** the authors' replication package, [KnowledgeRAG4LLMVulD](https://github.com/KnowledgeRAG4LLMVulD/KnowledgeRAG4LLMVulD), commit `38aa707`.
- **Data:** the PairVul test set, 586 vulnerable/patched pairs (1,172 functions) across 10 CWE types (Section 3.1.2, Appendix A).
- **RQ1/RQ2 script:** `src_baseline/baseline_detect.py`, prompt types 0 (basic), 2 (CoT-1), 3 (CoT-2) and 4 (CWE-enhanced).
- **RQ3 script:** `src/vulnerability_detect.py` with the released knowledge base, using the README detection command: `retrieval_top_k 20`, `max_knowledge 3`, `--early_return`, the same model for summaries and detection.
- **Scoring:** `src/evaluate_result.py`. Its "precision" and "recall" fields are the balanced versions defined in the paper.

## What changed

Only the models. The notebooks call the authors' scripts unchanged; to reach the newer models, they adjust connection settings in the authors' model-connection file, `utils/llm_client.py`.

| Run | Change | Why |
|---|---|---|
| RQ1/RQ2 DeepSeek V4.1 Flash | One added setting turns thinking off | The paper's DeepSeek-V2 is not a reasoning model (Section 3.1.1) |
| RQ1 Qwen2.5-Coder 14B | Qwen connection points to Ollama on a Colab T4 GPU (`localhost:11434`), 8,192-token context, one request at a time | The paper's 32B model does not fit on Colab's free GPU |
| RQ3 Claude and GPT | Connections point to Anthropic and OpenAI directly instead of a third-party relay (`openkey.cloud`) | The relay was the authors' own setup |
| RQ3 Gemini 3.8 Flash | A Gemini connection added in the authors' style, through Google's OpenAI-compatible address | Gemini was added to the study |

### Model settings

| Model | Temperature | Reasoning |
|---|---|---|
| DeepSeek V4.1 Flash | 0.01 | Off |
| Qwen2.5-Coder 14B | 0.01 | None (not a reasoning model) |
| Claude Sonnet 5.5 | 1 (refused 0.01; its default) | Lowest option: up-front thinking off (`between_tools`); cannot be turned off fully |
| GPT-6 Sol | 1 (refused 0.01 with reasoning on; its default) | Low. The model supports turning reasoning off, but the run used low |
| Gemini 3.8 Flash | 0.01 | Low (cannot be turned off) |

The authors' example commands use temperature 0.01; the paper does not state one.

## Where the authors' code differs from their paper

These are differences inside the authors' own package, between what their paper describes and what their released scripts do. We ran the scripts as released.

1. **Retrieval engine.** The paper names Elasticsearch (p. 8); the code computes the same BM25 ranking with the `rank-bm25` Python library (`utils/bm25_retriever.py`).
2. **Retrieval and re-ranking.** The paper retrieves the top 10 items for each of three queries (code, purpose, behavior), re-ranks with Reciprocal Rank Fusion and keeps the top 10 (Section 4.2). The code retrieves the top 20 per query, reduces results to CVE IDs, ranks CVEs by the sum of their rank positions, keeps the top 3 CVEs and checks at most 3 items (`vulnerability_detect.py`, lines 178 to 265).
3. **Decision rule.** The paper stops only when the code is judged vulnerable (Section 4.3). With `--early_return`, the code also stops and labels the code not vulnerable as soon as an item's fix is found (`vulnerability_detect.py`, lines 377 to 391). An undecided result (-1) is scored as not vulnerable, as in the paper.
4. **Prompt wording.** The basic prompt in the code differs from the paper's Appendix B. All four RQ1/RQ2 prompts ask for the answer inside `<result>` tags. The CWE-enhanced prompt uses one-line CWE descriptions that the script's own comment calls a "simplified version" (`baseline_detect.py`, line 132).
5. **Model switch in the paper.** The paper used DeepSeek-V2 for RQ1 and RQ2 (Section 3.1.1) and DeepSeek-R1 for RQ3 (Section 5), calling them "the same four LLMs".

## Environment

- Google Colab. The authors list Python 3.12 and pin spaCy 3.8.5; Colab's newer Python cannot install it, so the preinstalled spaCy 3.8.18 was used with `en_core_web_sm`. spaCy only splits text into words for BM25 search.
- `rank-bm25` 0.2.2 and `openai` 1.78.0 match the authors' pins.

## Runs and cost

- Every configuration was run once, except Gemini 3.8 Flash, which was run twice in full.
- Approximate run times (not logged at the time): Claude Sonnet 5.5 about 2.5 hours, GPT-6 Sol about 1.5 hours, Gemini 3.8 Flash about 3 hours per run.
- GPT: GPT-6 Astra was run first and used up the API credits before finishing. After adding credits, the cheaper GPT-6 Sol was used. Only the GPT-6 Sol run is scored.
- Gemini: a 26-pair test cost about $0.57, putting a full run at about $13; $35 of Gemini API credits were bought in Google AI Studio.

## Gemini 3.8 Flash: the 12 missing pairs

- **First run** (10 requests at a time, the authors' default): 550 of 586 pairs saved; 36 failed with "Call LLM Failed", most likely Google's Tier 1 rate limits.
- **Second run** (2 requests at a time): the `--resume` option was set but the run started over; it saved 574 of 586 pairs, and this run is the one scored.
- **The last 12 pairs** failed on every attempt, even at 2 requests at a time. They span seven CWEs (CWE-476 3, CWE-362 2, CWE-119 2, CWE-787 2, CWE-20 1, CWE-200 1, CWE-125 1).
- **Most likely cause:** Gemini's content safety filters, which can block responses about vulnerable code ([Google, "Safety and content filters"](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/multimodal/configure-safety-filters); [Google, "Safety settings"](https://ai.google.dev/docs/safety_setting_gemini)). Developers report that safety settings sent through Gemini's OpenAI-compatible interface are rejected ([Google AI Developers Forum](https://discuss.ai.google.dev/t/how-to-specify-safetysettings-via-openai-python-sdk/95667)), and changing the authors' connection code would break the replication rule.
- **Effect:** scores are computed on the 574 completed pairs. Counting the missing 12 as wrong gives a pair accuracy of 0.38 (221 of 586) instead of 0.39.

## Checking the numbers

Every metric in `results/summary_metrics.csv` can be recomputed from its counts:

- pair accuracy = pair_right / pair_total
- balanced recall = (TP/(TP+FN) + TN/(TN+FP)) / 2
- balanced precision = (TP/(TP+FP) + TN/(TN+FN)) / 2
- share labeled vulnerable = (TP+FP) / (2 × pair_total)

Values are rounded to three decimals here and to two in the paper. At two decimals they match the paper and the authors' `evaluate_result.py` output.
