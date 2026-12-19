# Garbage In = Garbage Out

**Garbage in, garbage out (GIGO)** means that even the fastest algorithm, cleanest architecture, or strongest AI model cannot produce trustworthy results from flawed, biased, missing, or unvalidated inputs.

In computing, it is less a law of physics than a reminder about **information conservation**: processing transforms data, it does not magically invent ground truth.

### Where GIGO Actually Shows Up

| Layer | What "Garbage In" Looks Like | What "Garbage Out" Looks Like |
| :--- | :--- | :--- |
| **DSA & Algorithms** | Unchecked edge cases (`n = 0`, negative weights, integer overflow, unsorted input when a binary search assumes order) | Silent wrong answers, out-of-bounds reads, or infinite loops |
| **Databases & Systems** | Duplicate records, mismatched units (`ms` vs. `s`), unvalidated schema writes | Broken joins, corrupted billing totals, cascading cache bugs |
| **Machine Learning & AI** | Label noise, data leakage, narrow training samples, contradictory prompts | Confident hallucinations, brittle decision boundaries, baked-in bias |
| **Research & Engineering Specs** | Ambiguous requirements or unverified assumptions | Elegant code that solves the wrong problem |

---

### Signal vs. Noise (and Compute Limits)

In *Data and Goliath: The Hidden Battles to Collect Your Data and Control Your World*, ~ Bruce Schneier wrote:

> **"When looking for the needle, the last thing you want to do is pile lots more hay on it."**

aka it means adding irrelevant data can be ineffective to achieve the desired goal.

The amount of input data should be taken as compatible with the **processing resources and time** that are available.

- **Signal-to-noise ratio:** More rows or features do not help if they add noise, redundancy, or irrelevant variance—in ML, this often leads to overfitting and slower training.
- **Resource trade-offs:** Every extra input dimension consumes memory, storage, and compute cycles; high-value, well-curated data consistently beats uncurated volume.

---

### Two Important Nuances

1. **Models can *amplify* garbage, not just echo it.** In iterative pipelines—such as self-training loops, feedback-driven ranking systems, or multi-agent chains—small input errors compound across passes.
2. **GIGO is not an excuse for weak defenses.** Production systems still need input validation, bounds checks, deduplication, and anomaly detection, because real-world inputs are messy by default.

---

### Practical Habits to Fight GIGO

- **Validate at the boundary:** Check types, ranges, nulls, and invariants before data enters core logic.
- **Filter before scaling:** Remove duplicates, outliers, and irrelevant features before throwing more compute at the problem.
- **Trace lineage:** Keep provenance (source, timestamp, transformation version) so you can tell whether a failure came from code or data.
- **Test adversarial inputs:** Include empty arrays, skewed distributions, and stale records—not just happy-path fixtures.

---

### References
- *Machine Learning for Absolute Beginners* ~ By Oliver Theobald
- *Data and Goliath: The Hidden Battles to Collect Your Data and Control Your World* ~ By Bruce Schneier
