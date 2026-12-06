# Replicating Vul-RAG with Newer LLMs

IS 479 Independent Study, UMBC, Fall 2026
Student: Gold Wems · Advisor: Dr. Sreedevi Sampath

## About

This project replicates the experiments in **Vul-RAG** (Du et al., "Vul-RAG: Enhancing LLM-based Vulnerability Detection via Knowledge-level RAG", ACM TOSEM) under the same conditions as the paper, changing only the model. The question is whether LLMs can tell **vulnerable** code apart from the **patched** version of the same code.

Research questions (numbered as in the Vul-RAG paper):

- **RQ1:** How well do LLMs distinguish vulnerable code from its patched version with a basic prompt?
- **RQ2:** Do advanced prompts (two chain-of-thought prompts and a CWE-enhanced prompt) improve this?
- **RQ3:** Does Vul-RAG's knowledge-level retrieval improve detection with newer models?

## How the experiments are run

The experiments use the **authors' own replication package** (reference [7] in the paper): https://github.com/KnowledgeRAG4LLMVulD/KnowledgeRAG4LLMVulD, pinned to commit `38aa707`. Same code, same input data (the 586 PairVul test pairs), same prompts, same scoring.

- `VUL-RAG/src_baseline/baseline_detect.py` runs RQ1 (prompt type 0) and RQ2 (prompt types 2, 3 and 4).
- `VUL-RAG/src/evaluate_result.py` computes pair accuracy, balanced recall and balanced precision (paper, Section 3.1.3).
- Temperature 0.01, from the authors' example command (`baseline_detect.py`, line 310).

The only changes are in the authors' model-connection file, `VUL-RAG/utils/llm_client.py`:

- **DeepSeek:** thinking mode is turned off, to match the paper's non-thinking DeepSeek-V2 (paper, p. 3).
- **Qwen:** the address points to Qwen2.5-Coder 14B running free on Colab (via Ollama) instead of Alibaba's cloud. The paper used the 32B version, which does not fit on Colab's free GPU.

## What's here

- `IS479_Authors_Code.ipynb`: a Google Colab notebook that downloads the authors' package, sets up Colab, and runs their scripts. It contains no experiment code of its own. Only Step 7 (model and prompt) changes between runs.
- `requirements.txt`: the libraries the authors' scripts need for RQ1 and RQ2.

## How to run

1. Open the notebook in Google Colab. Use a CPU runtime for DeepSeek, or a T4 GPU for Qwen.
2. Add your DeepSeek API key in Colab's Secrets panel (key icon) as `DEEPSEEK_API_KEY`.
3. Run Steps 1 to 6 in order (for Qwen, also Step 6B).
4. In Step 7, set `MODEL`, `PROMPT_TYPE` and `STUDY`, then run Steps 8 to 10.

API keys are read from Colab Secrets and are never stored in this repository.

## Results so far (authors' code, all 586 pairs)

Pair accuracy / balanced recall / balanced precision, with the paper's values in brackets.

- RQ1, DeepSeek V4.1 Flash: 0.10 / 0.53 / 0.53 (paper's DeepSeek: 0.14 / 0.51 / 0.52, Table 1)
- RQ1, Qwen2.5-Coder 14B: 0.005 / 0.50 / 0.51 (paper's Qwen 32B: 0.07 / 0.52 / 0.52, Table 1)
- RQ2 CoT-1, DeepSeek V4.1 Flash: 0.19 / 0.54 / 0.54 (paper's DeepSeek: 0.17 / 0.53 / 0.53, Table 2)
- RQ2 CoT-2, DeepSeek V4.1 Flash: 0.16 / 0.53 / 0.54 (paper's DeepSeek: 0.15 / 0.53 / 0.54, Table 2)
- RQ2 CWE-enhanced, DeepSeek V4.1 Flash: 0.05 / 0.52 / 0.55 (paper's DeepSeek: 0.18 / 0.55 / 0.55, Table 2)

Share of functions labeled vulnerable, DeepSeek (paper's Table 3 in brackets): basic 47% (81%), CoT-1 35% (72%), CoT-2 31% (80%), CWE-enhanced 11% (40%).

## Notes

The Colab notebook was set up with help from Claude (Anthropic) and reviewed by the student. All experiment code (prompts, model calls, answer parsing and scoring) is the Vul-RAG authors'.
