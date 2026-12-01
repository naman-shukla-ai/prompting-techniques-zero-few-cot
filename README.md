# Prompting Techniques: Zero-shot vs Few-shot vs Chain-of-Thought

**Does the way you word a prompt change how often a small LLM gets reasoning questions right?**

Generative AI mini project (CSDS4001P, UPES Dehradun). It compares three prompting techniques on the same small open-source model, using a fixed question set and automatic scoring.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/naman-shukla-ai/prompting-techniques-zero-few-cotprompting-techniques-zero-few-cot/blob/main/Prompting_Techniques_Mini_Project.ipynb)

## Method

| | |
|---|---|
| **Model** | [`Qwen/Qwen2.5-1.5B-Instruct`](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct), with optional `Qwen2.5-0.5B-Instruct` for a size comparison |
| **Data** | 15 questions we wrote ourselves, with a fixed answer key: 5 arithmetic, 5 logic, 5 pattern ([`questions.csv`](questions.csv)) |
| **Techniques** | Zero-shot · Few-shot (3 solved examples) · Chain-of-thought ("think step by step") |
| **Decoding** | Greedy (`do_sample=False`) for reproducible results, with the same token limit for every method |
| **Scoring** | Take the text after the last `Final answer:` line, normalise it (₹, commas, markdown), then compare with the answer key |

All three prompts share the same instruction and output rule, so only the technique changes:

```text
Zero-shot:         Answer the following question. End your response with a single line in the form 'Final answer: <answer>'.
Few-shot:          (same) + 3 solved examples (one arithmetic, one logic, one pattern)
Chain-of-thought:  (same) + "Think step by step and show your reasoning first."
```

## Outputs

Running the notebook produces:
- a results table: correct answers out of 15, accuracy %, average response length, and how many answers followed the format
- a figure with overall accuracy and accuracy by question type (`accuracy_<model>.png`)
- a question-by-question ✔/✘ scoreboard
- a side-by-side comparison of the three responses to one question
- the questions where the methods disagree, for discussion
- `results.csv` with all 45 raw responses and their scores

## How to run

1. Click **Open in Colab** above, or upload the notebook to [Google Colab](https://colab.research.google.com).
2. `Runtime → Change runtime type → T4 GPU`
3. `Runtime → Run all`. This takes about 3–6 minutes on the free tier.

To run locally: `pip install -r requirements.txt`, then open the notebook in Jupyter. A GPU is recommended.

## Repository structure

```
├── Prompting_Techniques_Mini_Project.ipynb   # end-to-end experiment
├── questions.csv                             # 15 questions + answer key
├── requirements.txt
└── README.md
```

## References

- Wei et al. (2022). *Chain-of-Thought Prompting Elicits Reasoning in Large Language Models.* [arXiv:2201.11903](https://arxiv.org/abs/2201.11903)
- Schulhoff et al. (2024). *The Prompt Report: A Systematic Survey of Prompting Techniques.* [arXiv:2406.06608](https://arxiv.org/abs/2406.06608)
- OpenAI. [Prompt engineering guide](https://developers.openai.com/api/docs/guides/prompt-engineering)

## Team

Adarsh Nautiyal and team, UPES Dehradun
