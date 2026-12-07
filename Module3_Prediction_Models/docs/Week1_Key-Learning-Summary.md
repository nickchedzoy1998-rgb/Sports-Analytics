### Module 3, Week 1: Key Learning Summary

## Part 1
- **Linear Probability Model (LPM):** Uses linear regression to predict binary outcomes (win/loss), but can produce probabilities outside 0–1.
- **Logistic Regression:** Predicts win probabilities between 0–1. Coefficients represent log-odds; `np.exp(coef)` converts them into odds ratios.
- **Multiple Logistic Regression:** Adds predictors (e.g. home advantage) to assess their effects while controlling for other variables.
- **Model Evaluation:** Accuracy measures correct classifications; p-values indicate statistical significance; R² measures explained variation. Statistical significance doesn't necessarily mean predictive usefulness.
- **Forecasting:** Use historical data to predict future outcomes, avoiding data leakage. First-half Pythagorean winning % explained more second-half variation (R² = 0.469) than actual first-half winning % (R² = 0.363).

**Key takeaway:** A statistically significant relationship doesn't guarantee strong predictions. Reliable forecasting requires appropriate models, meaningful predictors and genuinely unseen data.