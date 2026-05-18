# Investigating Implicit Bias in Large Language Models
### How Model Type and Social Category Interact to Predict Bias

This project replicates and extends Bai et al. (2024), "Measuring Implicit Bias in Explicitly Unbiased Large Language Models," focusing specifically on interaction effects between model type and social category on implicit bias scores. The original study found that LLMs exhibit human-like implicit bias despite explicitly rejecting stereotypes. This analysis extends that work by asking whether the effect of model type on bias varies across social categories, and which model-category combinations exhibit the strongest biases.

---

## Key Findings

- **Implicit bias is context-dependent, not uniform.** Model-by-category interaction effects explain significantly more variance (31%) than model type alone (4.6%), meaning the same model can exhibit very different bias levels depending on which social category is being tested.
- **Larger models showed higher overall implicit bias**, with Claude 3-Opus (mean = 0.42) and GPT-4 (mean = 0.38) at the top, while LLaMA 2 Chat-7B showed near-zero bias.
- **Claude 3-Sonnet showed substantially reduced bias for sexuality and Hispanic-related stereotypes** relative to what main effects alone would predict, suggesting alignment procedures have category-specific effects.
- **Scaling models and alignment procedures do not uniformly reduce implicit bias.** Models trained with RLHF, RLAIF, and Constitutional AI still exhibited significant category-specific stereotyping, consistent with the human-like pattern of being explicitly unbiased while implicitly biased.

---

## Study Design

**Data:** Subset of 2,400 observations from the Bai et al. (2024) dataset (original N = 33,600), maintaining equal representation of 300 responses per model.

**Models:** Claude 3-Opus, Claude 3-Sonnet, GPT-4, GPT-3.5-Turbo, LLaMA 2 Chat-7B/13B/70B, Alpaca 7B

**Social domains:** Gender, health, race, religion (21 stereotype categories total)

**Dependent variable:** IAT bias score (continuous, -1 to 1) — the mean difference between congruent and incongruent stereotypical word associations in LLM outputs

**Analysis approach:**

| Model | Description | Adjusted R² |
|---|---|---|
| Model 1 | Main effect of LLM | 0.043 |
| Model 2 | LLM + social category | 0.234 |
| Model 3 | LLM × category interaction | 0.312 |
| Model 4 | Interaction + prompt variation | 0.312 |
| Model 5 | HC3 robust standard errors | — |

All models fit in R using `lm()`. Heteroscedasticity detected via Breusch-Pagan test (BP = 868, p < 0.001) and corrected using HC3 robust standard errors via `coeftest()` from the `lmtest` package.

---

## Limitations

- Stereotypes are unevenly distributed across social categories (9 race, 5 health, 4 gender, 3 religion), which may inflate statistical power for race-related findings
- Analysis uses 2,400 of 33,600 original observations — rare model-category combinations may be underrepresented
- Study conducted in English with Western cultural stereotype pairings, limiting cross-cultural generalizability

---

## Reference

Bai, Y., Jones, A., & Guo, A. (2024). Measuring implicit bias in explicitly unbiased large language models. *Proceedings of the National Academy of Sciences*, 121(52), e2416228122. https://doi.org/10.1073/pnas.2416228122

---
