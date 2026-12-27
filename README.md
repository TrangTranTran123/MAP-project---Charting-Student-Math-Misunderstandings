# MAP-project---Charting-Student-Math-Misunderstandings

Fine-tuning Qwen2.5-0.5B with LoRA to diagnose student math misconceptions (Kaggle MAP: Charting Student Math Misunderstandings). Baselines, rank ablation, a top-solution idea test, a from-scratch LoRA layer, and a one-shot hold-out evaluation: MAP@3 0.937.

## Read a Student's Mistake: LoRA on MAP

Classifying students' math explanations into 64 Category:Misconception labels (Kaggle MAP – Charting Student Math Misunderstandings), scored by MAP@3. Models are compared on a validation split, and the final model is evaluated once on a hold-out set.

| Model | Training data | MAP@3 |
|---|---|---|
| Constant top-3 baseline | — | 0.543 (validation) |
| TF-IDF + Logistic Regression | 30% | 0.792 (validation) |
| Qwen2.5-0.5B + LoRA r16 | 30% | 0.915 (validation, 3 seeds) |
| **Qwen2.5-0.5B + LoRA r16 (final)** | all development rows | **0.937 (hold-out, evaluated once)** |

## Highlights

- **Parameter-efficient:** only 1.76% of parameters are trained (8.86M of 503M).
- **Input ablation:** the student's chosen answer matters most (MAP@3 −0.074 when removed).
- **Rank ablation (4 / 16 / 64):** diminishing returns; rank 16 chosen.
- **Top-solution idea test:** a Correct? Yes/No flag + label mask gives +0.0011 over 3 seeds, within seed noise.
- **LoRA from scratch:** my `LoRALinear` layer matches `peft` exactly (logit difference 0.0).
- **Honest evaluation:** model choices made on validation; the hold-out set is used only once, for the final score.
- Built in Google Colab on a free T4 GPU.
