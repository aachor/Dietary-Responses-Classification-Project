# Identifying Inappropriate and Unsafe ChatGPT Responses to Dietary Struggles
 
MSc Artificial Intelligence dissertation, University of Aberdeen (2024)
**Author:** Albert Eneojo Achor  **Supervisor:** Professor Ehud Reiter
 
The full dissertation is available in [`Thesis_report/`](Thesis_report/).
 
## Overview
 
Large language models are increasingly used for health and diet advice, but their responses are not always safe. This project investigates whether unsafe ChatGPT responses to people's dietary struggles can be detected automatically.
 
It uses **HAI-Coaching** ([Balloccu et al., 2024](https://aclanthology.org/2024.findings-emnlp.674/)), the first public expert-annotated nutrition counselling dataset: 2,420 crowdsourced dietary struggles and 96,800 ChatGPT-generated supportive texts, each annotated as safe or unsafe by nutrition experts.
 
## Research questions
 
1. Can ChatGPT's dietary advice be classified as safe or unsafe **without** the user's original struggle?
2. Does **including the struggle as context** help models make this distinction?
## Approach and key results
 
| Stage | Method | Key result |
|---|---|---|
| Traditional ML baselines | Logistic Regression, Naive Bayes and SVM on TF-IDF features, with under-sampling | 55–63% accuracy |
| Error analysis | Word clouds, 4-grams and Sentence-BERT cosine similarity | Over 100 exact duplicates and thousands of near-duplicates across the safe and unsafe classes; some identical texts were safe for one struggle but unsafe for another |
| Subset experiment | Training and testing on subsets with less overlap | 72–81% accuracy (subsets were easier by design, so this supports the overlap explanation rather than showing a general improvement) |
| Closed-source LLMs | Zero-shot prompting of GPT-3.5 and Gemini 1.0 Pro with struggle and response | Close to chance (48% and 52%); adding an explicit safety definition lowered Gemini's detection of unsafe responses |
| Fine-tuned open LLM | Gemma 2B with LoRA, 4-bit quantisation and early stopping | Accuracy rose from 49–50% to 59–62% across four response categories; unsafe-response recall rose from 15% to 73% in one category |
 
## Conclusions
 
- Safety cannot be reliably judged from the response alone: whether a response is safe often depends on the user's context.
- Including the struggle and fine-tuning showed more promise, but performance remained too low to deploy these models as a safety filter.
- The results point to the importance of how safety is defined and annotated in the data, not only to the choice of model.
## Repository structure
 
Notebooks are numbered in the order of the analysis.
 
| Step | Location | Contents |
|---|---|---|
| 0 | `Data_exploration/` | Dataset exploration: demographics, struggles and supportive texts |
| 1 | `Traditional_ML_models/` | Baseline traditional ML classifiers |
| 2 | `Data_exploration_2/` | Word cloud and 4-gram analysis |
| 3 | `Data_exploration_2/` | Sentence-BERT cosine similarity analysis |
| 4 | `Traditional_ML_models_subset_training/` | Training on less-overlapping subsets |
| 5 | `Data_exploration_3/` | Preparing data for Gemma fine-tuning |
| 6–7 | `Closed-source_LLM_experiment/` | GPT-3.5 and Gemini prompting experiments (spreadsheets) |
| – | `Open-Source_Gemma-2B-IT Instruction Tuning/` | Gemma 2B fine-tuning, one notebook per response category |
| 8 | `Results/` | Visualisation of LLM experiment results |
| – | `Thesis_report/` | Full dissertation (PDF) |
 
Files in the top-level folder (`CHATGPT RESPONSES CLASSIFICATION.ipynb`, the `Classification ...xlsx` files and `RESPONSES CLASSIFICATION REPORT.pdf`) are from early exploratory experiments and are kept for reference.
 
## Running the code
 
1. Download the HAI-Coaching dataset from [github.com/uccollab/hai-coaching](https://github.com/uccollab/hai-coaching).
2. Install the requirements: `pip install -r requirements.txt`
3. Notebooks 0–5 and 8 run locally. The Gemma notebooks were run on Google Colab with a GPU (A100/L4); they mount Google Drive and require a Hugging Face login with access to Gemma. Update the file paths to your own setup.
## Citation
 
If you use this work, please cite:
 
> Achor, A. E. (2024). *Identifying Inappropriate and Unsafe ChatGPT Responses to Dietary Struggles*. MSc dissertation, University of Aberdeen.
 
Dataset: Balloccu, S. et al. (2024). Ask the experts: Sourcing a high-quality nutrition counseling dataset through Human-AI collaboration. *Findings of EMNLP 2024*, 11519–11545.
