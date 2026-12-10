# Prompt Log

Polished paraphrases of the user's real notebook requests from the project conversation on December 10, 2026. They are not verbatim transcripts.

1. **Build the baseline:** Implement the Logistic Regression baseline only, adding any needed imports in Setup and leaving notebook sections above Baseline unchanged.
2. **Compare models and samples:** In Model Development, compare Logistic Regression, Decision Tree, Random Forest, and Gradient Boosting across the original, Tomek Links, Random Undersampling, and NearMiss training samples. Use a `Pipeline` with `StandardScaler` and the model, store metrics in a dictionary, and present a readable comparison.
3. **Tune selected combinations:** Use grid search over `max_depth` for the four selected combinations: Random Undersampling with Gradient Boosting or Random Forest, and NearMiss with Gradient Boosting or Random Forest. Save the results and display them in Model Optimization.
4. **Show test-set results clearly:** Keep the displayed model-performance results focused on test-set metrics; do not present training accuracy as model performance.
5. **Compare final models to baseline:** Add an Evaluation section comparing the baseline with NearMiss + Gradient Boosting (`max_depth=3`) and Random Undersampling + Gradient Boosting (`max_depth=5`), using the metrics already saved in dictionaries rather than rerunning the pipelines.
6. **Simplify the display:** Remove the color highlighting from the first Evaluation table.
