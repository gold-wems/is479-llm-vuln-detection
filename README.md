# Replicating Vul-RAG with Newer LLMs

**Can AI models tell vulnerable code from its fixed version?** A replication of *Vul-RAG: Enhancing LLM-based Vulnerability Detection via Knowledge-level RAG* (Du et al., ACM TOSEM) with newer large language models.

Gold Wems and Sreedevi Sampath · Information Systems, University of Maryland, Baltimore County (UMBC) · IS 479 Independent Study, Fall 2026

**Paper:** [paper/Gold_Wems_VulRAG_Replication.pdf](paper/Gold_Wems_VulRAG_Replication.pdf) (IEEE format, 9 pages)

---

## In plain words

Software bugs that let attackers in are called vulnerabilities. When developers fix one, the fixed code often looks almost the same as the broken code, sometimes differing by a single line. A useful AI checker has to tell the two apart: it should flag the broken version and clear the fixed one.

The Vul-RAG paper found that AI models are bad at this on their own, close to guessing. It proposed **Vul-RAG**, which first looks up notes about similar past vulnerabilities (what the code does, why it was vulnerable, how it was fixed) and then asks the model to check the new code against those notes.

We reran three of the paper's experiments using the authors' own code and data, and swapped in newer AI models. We wanted to know whether the paper's findings still hold now that models have improved.

**What we found:**

- **On their own, the newer models still could not tell broken code from fixed code.** Their scores were close to a coin flip, just as in the original paper.
- **Better prompts helped a little, but not reliably.** Asking the model to reason step by step improved results slightly. Telling it which type of vulnerability to look for made results worse, the opposite of the original paper.
- **With Vul-RAG, every newer model did better than any model in the original paper.** The best newer models got about 38% of code pairs fully right, compared with 32% at best in the original paper and 19% at best for our models without Vul-RAG.

Because the models, some settings and one retrieval detail differ from the original paper, these gains show what newer models can do with Vul-RAG. They do not prove the method itself improved.

---

## Key results

Each test case is a **pair**: a vulnerable function and its patched version (586 pairs, 1,172 functions, from Linux kernel CVEs). A pair counts as right only if the model labels **both** functions correctly.

![Pair accuracy for every run beside the original paper](figures/pair_accuracy_vs_paper.png)

*Pair accuracy for every run (solid) beside the original paper's closest model (hatched). Higher is better.*

| Research question | Method | Our model | Pair accuracy | Balanced recall | Balanced precision | Original paper (model: pair acc. / recall / precision) |
|---|---|---|---|---|---|---|
| RQ1 | Basic prompt | DeepSeek V4.1 Flash | 0.10 | 0.53 | 0.53 | DeepSeek-V2: 0.14 / 0.51 / 0.52 |
| RQ1 | Basic prompt | Qwen2.5-Coder 14B | 0.01 | 0.50 | 0.51 | Qwen2.5-Coder 32B: 0.07 / 0.52 / 0.52 |
| RQ2 | CoT-1 | DeepSeek V4.1 Flash | 0.19 | 0.54 | 0.54 | DeepSeek-V2: 0.17 / 0.53 / 0.53 |
| RQ2 | CoT-2 | DeepSeek V4.1 Flash | 0.16 | 0.53 | 0.54 | DeepSeek-V2: 0.15 / 0.53 / 0.54 |
| RQ2 | CWE-enhanced | DeepSeek V4.1 Flash | 0.05 | 0.52 | 0.55 | DeepSeek-V2: 0.18 / 0.55 / 0.55 |
| RQ3 | Vul-RAG | Claude Sonnet 5.5 | 0.33 | 0.65 | 0.71 | Claude Sonnet 3.5: 0.27 / 0.61 / 0.62 |
| RQ3 | Vul-RAG | GPT-6 Sol | 0.38 | 0.66 | 0.67 | GPT-4o: 0.32 / 0.58 / 0.63 |
| RQ3 | Vul-RAG | Gemini 3.8 Flash* | 0.39 | 0.66 | 0.67 | not tested in the paper |

\*Gemini 3.8 Flash completed 574 of 586 pairs (see [Limitations](#limitations)). Counting its 12 missing pairs as wrong gives a pair accuracy of 0.38.

Paper values come from Du et al., Tables 1, 2 and 4. Full counts (TP, FN, TN, FP and pair outcomes) for every run are in [`results/summary_metrics.csv`](results/summary_metrics.csv).

### Answers to the research questions

| | Question (from the Vul-RAG paper) | Original finding | Our result |
|---|---|---|---|
| **RQ1** | How well do LLMs tell vulnerable code from its patched version with a basic prompt? | Near random | **Reproduced.** Balanced scores 0.50 to 0.53; pair accuracy even lower than the paper's. |
| **RQ2** | Do advanced prompts help? | Small gains; CWE-enhanced was DeepSeek's best prompt | **Partly reproduced.** Chain-of-thought helped (0.19); CWE-enhanced was our worst (0.05). |
| **RQ3** | Does Vul-RAG improve detection? | Best pair accuracy of all methods (0.26 to 0.32) | **Higher than the original.** All three newer models scored 0.33 to 0.39. |

### More figures

| Share of functions labeled vulnerable (RQ1, RQ2) | Balanced recall and precision |
|---|---|
| ![Share labeled vulnerable](figures/share_labeled_vulnerable.png) | ![Balanced recall and precision](figures/balanced_recall_precision.png) |
| A fair checker would say "vulnerable" about 50% of the time. Our models leaned strongly toward "not vulnerable"; the paper's leaned the other way. | 0.50 is the level of random guessing. Only Vul-RAG (RQ3) moves clearly above it. |

| What happened to each pair | Pair accuracy by vulnerability type (CWE) |
|---|---|
| ![Pair outcomes](figures/pair_outcomes.png) | ![Pair accuracy by CWE](figures/pair_accuracy_by_cwe.png) |
| Without Vul-RAG, the most common outcome was labeling both functions "not vulnerable". With Vul-RAG, "both right" grew to 195 to 224 pairs. | All three Vul-RAG runs did best on CWE-264 and CWE-401 and worst on CWE-20 and CWE-787. |

---

## Key terms

| Term | Meaning |
|---|---|
| **Vulnerable / patched pair** | The same function before and after a security fix. |
| **PairVul** | The Vul-RAG paper's benchmark: 586 such pairs from Linux kernel CVEs across 10 vulnerability types. |
| **CWE** | Common Weakness Enumeration, a standard list of vulnerability types (for example CWE-416, use after free). |
| **Pair accuracy** | Share of pairs where the model labels *both* functions correctly. The strictest and most telling score. |
| **Balanced recall** | Average of the share of vulnerable functions caught and the share of patched functions cleared: (TP/(TP+FN) + TN/(TN+FP)) / 2. |
| **Balanced precision** | Average of how often "vulnerable" answers and "not vulnerable" answers were right: (TP/(TP+FP) + TN/(TN+FN)) / 2. |
| **TP, FN, TN, FP** | Counted over functions: vulnerable caught, vulnerable missed, patched cleared, patched wrongly flagged. |
| **Chain-of-thought (CoT)** | A prompt that asks the model to reason step by step before answering. |
| **RAG** | Retrieval-augmented generation: looking up relevant information and giving it to the model with the question. |

A model that answers "not vulnerable" to almost everything can still get balanced scores near 0.50. Pair accuracy exposes this, which is why the paper and this replication lead with it.

---

## How the experiments were run

We used the **authors' own replication package**, [KnowledgeRAG4LLMVulD](https://github.com/KnowledgeRAG4LLMVulD/KnowledgeRAG4LLMVulD) at commit `38aa707`: their scripts, prompts, knowledge base, PairVul test data and scoring. **Only the models changed.**

![Vul-RAG pipeline as run](figures/vulrag_pipeline.png)

| | Original paper | This replication |
|---|---|---|
| RQ1 models | GPT-4o, Claude Sonnet 3.5, Qwen2.5-Coder 32B, DeepSeek-V2 | DeepSeek V4.1 Flash (thinking off), Qwen2.5-Coder 14B (free Colab GPU) |
| RQ2 models | Same four | DeepSeek V4.1 Flash |
| RQ2 prompts | CoT-1, CoT-2, CWE-enhanced | Same, from the authors' `baseline_detect.py` |
| RQ3 models | GPT-4o, Claude Sonnet 3.5, Qwen2.5-Coder 32B, DeepSeek-R1 | Claude Sonnet 5.5, GPT-6 Sol, Gemini 3.8 Flash |
| Temperature | Not stated (authors' commands use 0.01) | 0.01; Claude Sonnet 5.5 and GPT-6 Sol refused 0.01 and ran at their default of 1 |
| Scoring | Authors' `evaluate_result.py` | Same |

The only code edits are in the authors' model-connection file, `utils/llm_client.py`: pointing each model to its provider, turning DeepSeek's thinking off, and adding a Gemini connection in the authors' style. Prompts, retrieval, the decision rule and scoring are untouched. Every difference between the paper's description and the released code is listed in [`docs/replication_notes.md`](docs/replication_notes.md).

---

## Repository layout

```
paper/
  Gold_Wems_VulRAG_Replication.pdf      The full paper (IEEE format)
notebooks/
  IS479_RQ1_and_RQ2_Authors_Code.ipynb  RQ1 and RQ2 (DeepSeek, Qwen)
  IS479_RQ3_New_Models_v2.ipynb         RQ3 Vul-RAG (Claude, GPT, Gemini)
results/
  summary_metrics.csv                   Every run: counts, metrics, paper values
  per_cwe_pair_accuracy.csv             Pair accuracy for each run and CWE type
  VulRAG_Results_vs_Paper.xlsx          Same results with formulas you can check
figures/                                Charts used in the paper and this page
docs/
  replication_notes.md                  Settings, code-vs-paper differences, cost, Gemini notes
requirements.txt                        Libraries the authors' scripts need
CITATION.cff                            How to cite this work
```

---

## Reproduce it

Both notebooks run in **Google Colab** and download the authors' package themselves. They contain no experiment logic of their own.

1. Open a notebook in Colab.
2. Add API keys in Colab's Secrets panel (key icon), with notebook access on:
   - RQ1 and RQ2: `DEEPSEEK_API_KEY` (Qwen needs no key; set the runtime to a **T4 GPU**)
   - RQ3: `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GEMINI_API_KEY`
3. Run the steps in order. The only cell you edit between runs:
   - **RQ1/RQ2 notebook, Step 7:** `MODEL` (`"deepseek-flash"` or `"qwen2.5-coder:14b"`), `PROMPT_TYPE` (0 basic, 2 CoT-1, 3 CoT-2, 4 CWE-enhanced) and `STUDY` (a name for the result files)
   - **RQ3 notebook, Step 8:** `MODEL` (`"claude-sonnet-5-5"`, `"gpt-6-sol"` or `"gemini-3.8-flash"`)
4. Each notebook first runs a small test on the CWE-401 file (26 pairs), then the full 586 pairs, then scores the results with the authors' `evaluate_result.py`.

A full RQ3 run took about 1.5 hours (GPT-6 Sol) to 2.5 hours (Claude Sonnet 5.5); Gemini 3.8 Flash took about 3 hours per run. API keys are read from Colab Secrets and are never stored in this repository.

---

## Limitations

- **Different models.** Every model differs from the paper's, so gains cannot be credited to Vul-RAG alone. The paper itself switched from DeepSeek-V2 (RQ1, RQ2) to DeepSeek-R1 (RQ3).
- **Different settings.** Claude Sonnet 5.5 and GPT-6 Sol ran at temperature 1 because they refused 0.01. GPT-6 Sol ran with reasoning effort "low" although it supports turning reasoning off. Claude Sonnet 5.5 and Gemini 3.8 Flash cannot turn reasoning off fully.
- **Code differs from the paper's description.** The released code retrieves differently (top 20 per query, CVE-level re-ranking, 3 items checked) and stops early when a fix is found. We followed the code.
- **One run each.** Each configuration was scored once, so small differences (such as 0.33 vs 0.32) may not hold.
- **Gemini 3.8 Flash completed 574 of 586 pairs.** The 12 missing pairs failed on every retry, most likely blocked by Gemini's content safety filters, which cannot be adjusted through the OpenAI-compatible connection the authors' code uses.
- **Smaller Qwen.** We ran Qwen2.5-Coder 14B because the paper's 32B model does not fit on Colab's free GPU.
- **Scope.** Only RQ1 to RQ3 were replicated. The paper's RQ4 and RQ5 are left for future work. PairVul contains only Linux kernel functions.

---

## Cite

If you use this work, please cite the paper (see [`CITATION.cff`](CITATION.cff)) and the original:

> X. Du, G. Zheng, K. Wang, Y. Zou, Y. Wang, W. Deng, J. Feng, M. Liu, B. Chen, X. Peng, T. Ma and Y. Lou, "Vul-RAG: Enhancing LLM-based vulnerability detection via knowledge-level RAG," *ACM Trans. Softw. Eng. Methodol.*, 2026, doi: 10.1145/3797277.

## Acknowledgments

Model API access was funded by a LastMile Education grant. The first author used Claude (Anthropic) as an AI assistant to help write the notebooks that call the authors' code and the scripts that draw the figures, and to check the reported numbers against the result files. All experiment code (prompts, model calls, retrieval, answer parsing and scoring) is the Vul-RAG authors'.
