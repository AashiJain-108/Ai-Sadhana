**Hyperparameters** configure the learning process before training starts, while **parameters** are the internal values the model adjusts during training to make predictions.

---

### Side-by-Side Comparison

| Aspect | Hyperparameters | Model Parameters |
| :--- | :--- | :--- |
| **Who sets them?** | Set by the practitioner before training (or tuned via validation/search) | Learned automatically by the algorithm from training data |
| **What they control** | How the algorithm learns and how complex the model can be | The internal decision boundaries, weights, or splits of the trained model |
| **Changed during training?** | No (fixed for a given training run) | Yes (updated iteratively as the model fits the data) |
| **Common examples** | Learning rate, number of trees in a random forest, `k` in k-NN, regularization strength | Linear regression weights and bias, neural network weights, decision tree split thresholds |

---

### A Few Helpful Nuances

* **Model complexity & overfitting:** Hyperparameters heavily govern bias vs. variance. For example, setting tree depth too high or regularization too low lets a model memorize noise instead of generalizing.
* **How hyperparameters are chosen:** Even though the training loop does not learn them directly, practitioners often use systematic search methods (grid search, random search, or Bayesian optimization) evaluated on a validation set.
* **Saved artifacts:** When you deploy a trained model, you primarily care about its learned **parameters**, though you also track the **hyperparameters** so the experiment and training setup stay reproducible.
