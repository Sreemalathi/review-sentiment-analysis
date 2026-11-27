# Review Sentiment Analysis: Comparing 4 Models for Restaurant Review Scoring

## What this project does

This project scores restaurant reviews with AI models and checks which model is the best. Each review is scored from -1 (very negative) to +1 (very positive) for five aspects: **overall, food, service, price and ambiance**. An aspect is left blank when the review does not mention it.

I compared four models on 50 reviews that I labelled by hand:

| Type | Model |
|---|---|
| Local (Ollama, runs on my laptop) | Llama 3.2 |
| Local (Ollama, runs on my laptop) | Gemma 3 12B |
| Cloud | GPT-OSS 120B (Groq) |
| Cloud | Claude Haiku 5.5 (Anthropic) |

## Results

| Model | MAE | Recall | False alarms | Sec/review | Backlog for 50,000 reviews | Scores out of range | Cost for 50,000 reviews |
|---|---|---|---|---|---|---|---|
| Llama 3.2 | 0.27 | 75% | 5 | 2.67 | 37 hours | 2 | $0 |
| Gemma 3 12B | 0.20 | 97% | 11 | 13.83 | 192 hours | 0 | $0 |
| GPT-OSS 120B | 0.19 | 95% | 8 | 1.16 | 16 hours | 0 | $18.92 |
| Claude Haiku 5.5 | 0.19 | 99% | 10 | 2.22 | 31 hours | 0 | $15.10 |

**How to read the metrics**

- **MAE** (mean absolute error): the average gap between the model score and my score. Lower is better. It is only counted where both of us gave a score.
- **Recall**: of the aspects I scored, how many did the model also score. Higher is better.
- **False alarms**: the model gave a score where I left the aspect blank.
- **Scores out of range**: scores outside -1 to +1. I treat them as invalid.
- **Backlog**: average seconds per review x 50,000 reviews, shown in hours.
- **Cost**: average tokens per review x the price per 1 million tokens.

## Verdict

1. Llama 3.2 is the weakest model: MAE 0.27, it found only 75% of the aspects, and it gave 2 scores outside the range (error rate 4%).
2. Gemma 3 12B is much better than Llama: MAE 0.20, recall 97%, and no out-of-range scores.
3. Gemma is also the slowest model: about 14 seconds per review, so 50,000 reviews would take about 8 days.
4. GPT-OSS 120B and Claude Haiku 5.5 both have the best MAE (0.19). Haiku found the most aspects (99%).
5. GPT-OSS is the fastest (16 hours for 50,000 reviews, $18.92). Haiku is cheaper (31 hours, $15.10).
6. My choice is **Claude Haiku 5.5**: best accuracy, highest recall and the lowest cost. If speed matters most, GPT-OSS is the better choice.

## Project structure

```
review-sentiment-analysis/
├── data/
│   ├── restaurant_reviews_sample_50.csv   # the 50 reviews
│   ├── human_aspects.csv                  # my hand-labelled scores
│   ├── ollama_aspects.csv / ollama_metadata.csv                  # Llama 3.2
│   ├── ollama_gemma312b_aspects.csv / ollama_gemma312b_metadata.csv  # Gemma 3 12B
│   ├── groq_aspects.csv / groq_metadata.csv                      # GPT-OSS 120B
│   └── anthropic_aspects.csv / anthropic_metadata.csv            # Claude Haiku 5.5
├── notebooks/
│   ├── 2_food_review.ipynb                # local models with Ollama
│   ├── 3_groq_food_reviews.ipynb          # GPT-OSS 120B with Groq
│   ├── 3_anthropic_food_reviews.ipynb     # Claude Haiku 5.5 with Anthropic
│   ├── accuracy_metrics_4_models.ipynb    # MAE, recall, false alarms
│   └── operational_metrics_4_models.ipynb # speed, errors, backlog, cost
└── environment.yml                        # conda environment
```

Each model run creates two files: an **aspects** file (the scores) and a **metadata** file (time taken, token counts, model name).

## How to run it

1. Create the environment: `conda env create -f environment.yml`, then `conda activate pandas_project`.
2. Create a `.env` file in `notebooks/` with your own keys (`GROQ_API_KEY` and `ANTHROPIC_API_KEY`). Never upload this file to GitHub.
3. For the local models, install [Ollama](https://ollama.com) and run `ollama pull llama3.2` and `ollama pull gemma3:12b`.
4. Run the model notebooks to create the CSV files, then run the two metrics notebooks.

## Tools

Python, pandas, seaborn, Pydantic, Ollama, Groq API, Anthropic API, JupyterLab.

## Limits of this comparison

- Only 50 reviews, labelled by one person (me), so small differences such as 0.19 against 0.20 are not reliable.
- Prices are from November 2026 and can change.
- Local speed depends on my laptop (MacBook Air, 16 GB RAM).

## About

Built by Sree as part of the WBS Coding School Data Analytics with AI bootcamp.
