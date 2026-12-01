# Replicating Vul-RAG with Newer LLMs

IS 479 Independent Study, UMBC, Fall 2026
Student: Gold Wems · Advisor: Dr. Sreedevi Sampath

## About

This project replicates the experiments in **Vul-RAG** (Du et al., "Vul-RAG: Enhancing LLM-based Vulnerability Detection via Knowledge-level RAG", ACM TOSEM) with newer large language models. The question is whether LLMs can tell **vulnerable** code apart from the **patched** version of the same code, and whether better prompting or knowledge retrieval helps.

Research questions (numbered as in the Vul-RAG paper):

- **RQ1:** How well do LLMs distinguish vulnerable code from its patched version with a basic prompt?
- **RQ2:** Do advanced prompts (two chain-of-thought prompts and a CWE-enhanced prompt) improve this?
- **RQ3:** Does Vul-RAG's knowledge-level retrieval improve detection, using newer models?

## What's here

- `IS479_Vul-RAG_Experiments.ipynb`: one Google Colab notebook that runs every model and every prompt. Only Step 1 (settings) changes between runs.
- `requirements.txt`: the one Python package the notebook needs.

## Data, prompts and metrics

- **Data:** PairVul test set, 586 vulnerable/patched pairs of Linux kernel functions across 10 CWE types, downloaded from the Vul-RAG authors' repository (https://github.com/KnowledgeRAG4LLMVulD/KnowledgeRAG4LLMVulD) at a fixed commit so the data never changes.
- **Prompts:** word for word from the Vul-RAG paper, Appendix B. CWE descriptions come from the authors' code (`src_baseline/baseline_detect.py`).
- **Metrics:** pair accuracy, balanced recall and balanced precision, as defined in the Vul-RAG paper, Section 3.1.3.

## How to run

1. Open the notebook in Google Colab.
2. In **Step 1**, set `PROVIDER`, `MODEL` and `PROMPT` (`"Basic"` for RQ1; `"CoT-1"`, `"CoT-2"` or `"CWE"` for RQ2).
3. For a free open-source model (`PROVIDER = "ollama"`), use a T4 GPU runtime. For a paid model, add the API key in Colab's **Secrets** panel (key icon), for example `DEEPSEEK_API_KEY`.
4. Runtime, Run all. Every answer is saved to Google Drive as it arrives, so a disconnected run resumes where it stopped.

API keys are read from Colab Secrets and are never stored in this repository.

## Results so far (RQ1, all 586 pairs)

- Qwen2.5-Coder 14B: pair accuracy 0.03, balanced recall 0.50, balanced precision 0.50
- DeepSeek V4.1 Flash (thinking off): pair accuracy 0.13, balanced recall 0.52, balanced precision 0.53
- Vul-RAG paper, Table 1, for comparison: Qwen 0.07 / 0.52 / 0.52, DeepSeek 0.14 / 0.51 / 0.52

## Where the code comes from

- **Written for this project:** the notebook was written with help from Claude (Anthropic) and reviewed by the student. It is not copied from another project. Every prompt sent and every reply received is saved with the results.
- **Prompts:** Vul-RAG paper, Appendix B.
- **CWE descriptions:** the Vul-RAG authors' code, `VUL-RAG/src_baseline/baseline_detect.py`.
- **Data:** the Vul-RAG authors' repository, `benchmark/test/`, pinned to commit `38aa707`.
- **Metrics:** Vul-RAG paper, Section 3.1.3.
- **Running free models:** Ollama (https://ollama.com), using its standard install command.
- **Paid models:** the OpenAI Python library, pointed at each provider's OpenAI-compatible address (DeepSeek, Anthropic and Google publish these in their own documentation).

## Relation to the authors' replication package

The Vul-RAG authors publish their own baseline script, `VUL-RAG/src_baseline/baseline_detect.py`. This notebook uses the same data and the paper's prompts, with two known differences from that script:

- The script's prompts ask the model to answer inside `<result> YES </result>` tags and read the last tagged answer; this notebook uses the prompt wording printed in the paper and reads the first (RQ1) or last (RQ2) YES or NO in the reply.
- The script's example command uses temperature 0.01; this notebook uses temperature 0.
