# Zero-shot vs Few-shot vs Chain-of-Thought Prompting

Mini project for Generative AI (CSDS4001P), UPES Dehradun.

We wanted to check if the way a prompt is written changes how many reasoning questions a small LLM answers correctly. We compared three prompting techniques:

- **Zero-shot**: just the instruction and the question
- **Few-shot**: the instruction, 3 solved examples, then the question
- **Chain-of-thought**: the instruction plus "think step by step"

## What we did

- Model: Qwen2.5-1.5B-Instruct (small enough to run on free Colab)
- 15 questions that we wrote ourselves: 5 arithmetic, 5 logic, 5 pattern (`questions.csv`)
- Every question was asked with all 3 prompts, so 45 responses in total
- Each prompt asks the model to end with `Final answer: <answer>`, so we can check the answers with code
- Greedy decoding, so the results are the same every time it is run

The notebook prints an accuracy table, makes two graphs (overall accuracy and accuracy by question type) and saves all the responses in `results.csv`.

## How to run

Open the notebook in Colab:
https://colab.research.google.com/github/naman-shukla-ai/prompting-techniques-zero-few-cot/blob/main/Prompting_Techniques_Mini_Project.ipynb

Then go to Runtime > Change runtime type > T4 GPU, and click Run all. It takes about 5 minutes.

## Files

- `Prompting_Techniques_Mini_Project.ipynb` - the full code
- `questions.csv` - questions and answers
- `requirements.txt` - libraries used

## References

- Wei et al. (2022), Chain-of-Thought Prompting Elicits Reasoning in Large Language Models
- Brown et al. (2020), Language Models are Few-Shot Learners
- Kojima et al. (2022), Large Language Models are Zero-Shot Reasoners

## Team

Adarsh Nautiyal and team, UPES Dehradun
