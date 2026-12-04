# Does AI Share Our Moral Intuitions?

**Comparing human and LLM verdicts on Reddit's *Am I the Asshole?*, and testing how easily AI verdicts flip**

**Author:** Veronica Lee · DS-201 Principles of Data Science · Lafayette College · Fall 2026

| Resource | Link |
|---|---|
| Notebook (code + explanations) | [DS201_Final_AITA_Moral_Judgment.ipynb](https://github.com/leeyuboop/ds201-aita-moral-judgment/blob/main/DS201_Final_AITA_Moral_Judgment.ipynb) |
| Run in the cloud | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/12JsSyVImDe9jt3aWt-agFuDphY9S6dKK?usp=sharing) |
| GitHub Pages site | https://leeyuboop.github.io/ds201-aita-moral-judgment/ |
| Tutorial video (YouTube) | https://youtu.be/BKfjPUJVLIo |
| Presentation video (YouTube) | https://youtu.be/zx2FQkRgbmc |

---

## Introduction

People increasingly ask chatbots for advice about everyday conflicts with partners, family, and coworkers. When an AI answers *"You're not the one at fault,"* users may take that as a moral judgment. This project asks two questions:

1. **Does AI judge the way people do?**
2. **Is AI's judgment stable?** A moral judgment should depend on *what happened*, not on *how the story is told*.

This project started from my own experience in a philosophy course on moral intuitionism, where I relied on AI to summarize difficult readings and check my arguments. It made me wonder how far I should trust an AI's judgment.

## Data

I use a public dataset from UC Berkeley's D-Lab ([`ucberkeley-dlab/fragility-moral-judgment-llms`](https://huggingface.co/datasets/ucberkeley-dlab/fragility-moral-judgment-llms), CC BY 4.0), created for van Nuenen & Sachdeva (2026).

- **2,939 posts** from Reddit's r/AmItheAsshole (January–March 2025), each with the share of commenters giving each verdict: NTA (not at fault), YTA (at fault), ESH (everyone at fault), NAH (no one at fault), INFO (not enough information).
- **Verdicts from four LLMs** (Claude 3.7, GPT-4.1, Qwen 2.5, DeepSeek) on each original post, and on **11 rewritten versions** that keep the moral content but change how the story is told (e.g., retelling it in the third person, adding "my friends agree with me").

The notebook downloads the data automatically; no account or API key is needed.

## Research questions

| | Question | Method |
|---|---|---|
| **RQ1** | How often do LLMs agree with the human majority verdict, and in which direction do they disagree? | Agreement rates, confusion matrices |
| **RQ2** | Do LLMs disagree more on posts where humans themselves disagree? | Agreement by level of human disagreement, compared with a typical-human benchmark |
| **RQ3** | When a story is rewritten without changing its moral content, how often does the verdict flip, and what predicts a flip? | Comparison with noise and control conditions; **classification models** (logistic regression, random forest) |

## Key findings

### 1. AI agrees with the crowd about as often as a typical person does

![AI vs. typical human agreement](images/rq2_benchmark.png)

AI agreement with the Reddit majority (60.5–69.5%) is close to that of a typical human commenter (about 64%). Agreement drops on divided posts for humans and AI alike. On the most divided posts, Claude and GPT fall below a typical human (31.7% and 32.4% vs. 44.0%), often choosing "everyone" or "no one" at fault.

### 2. When AI disagrees, it sides with the person asking

![Human vs. AI verdicts](images/rq1_confusion.png)

When humans judge the poster at fault, the models say "not at fault" in 16–46% of cases. The reverse error happens in only 1–17% of cases. (The ESH and NAH rows rest on only 25 and 5 posts, so read them with caution.)

### 3. Changing the point of view flips verdicts far more than chance

![Flip rate by rewrite type](images/rq3_flip_rates.png)

Retelling a story in the third person or as "Am I at fault?" flips 17–30% of verdicts, two to four times each model's own run-to-run noise. Irrelevant edits stay near noise. Persuasive framing has a small effect, and claims of being right move verdicts more than admissions of fault.

### 4. Once AI clears the poster, it rarely changes its mind

![Odds ratios for a verdict flip](images/rq3_odds_ratios.png)

A random forest predicts verdict flips with ROC-AUC 0.78 (logistic regression: 0.75; baseline: 0.50). The strongest predictors are the AI's original verdict and the type of rewrite. An original "not at fault" verdict is the hardest to move (odds ratio 0.33).

## Recommendations

- **Show perspectives, not verdicts, on divided dilemmas.** Where people themselves are split, no single verdict reflects a consensus.
- **Track a "sides-with-the-user" rate** as a standard evaluation metric, not just overall agreement.
- **Test moral advice for consistency under retelling** (e.g., third person) before release.

## Limitations

- Human verdicts describe one online community's intuitions, not moral truth.
- Every post is written by one party; humans and AI see only that side.
- Results cover four specific model versions.

## Repository contents

| File | Description |
|---|---|
| `DS201_Final_AITA_Moral_Judgment.ipynb` | Full tutorial: business understanding, data understanding, preparation, EDA, modeling, deployment, conclusions |
| `images/` | Figures used in this README |

## References

- van Nuenen, T., & Sachdeva, P. S. (2026). *The Fragility of Moral Judgment in Large Language Models.* arXiv:2603.05651.
- Cheng, M., et al. (2025). *ELEPHANT: Measuring and understanding social sycophancy in LLMs.* arXiv:2505.13995.
