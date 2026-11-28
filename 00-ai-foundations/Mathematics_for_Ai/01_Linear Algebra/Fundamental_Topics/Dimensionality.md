# Dimensionality for Machine Learning

### What Are Dimensions?

A dimension describes the number of independent directions or coordinates required to represent a position within a mathematical space.

It provides a way to describe the structure of a space and the amount of information needed to specify an element within it.

No of axis = Rank = No of Dimensions

---

For example, consider describing the location of a person:

- On a straight road, one coordinate may be sufficient.
- On a city map, two coordinates are required.
- In physical space, three coordinates are required.

**Note:** The number of independent coordinates depends on the structure of the space being described.

---

```text
Scalar  = Single Number          (0-D)
Vector  = List of Numbers        (1-D)
Matrix  = Table of Numbers       (2-D)
Tensor  = Array of Numbers       (N-D)
```

# Dimensions in Machine Learning

Dimensions play a fundamental role in representing and processing data in Machine Learning. Most machine learning algorithms operate on numerical representations of observations, features, parameters, and learned representations.

## 6.1 Feature Dimensions

A **feature** represents an individual measurable property or characteristic of an observation.

Consider a dataset containing information about houses:

| Area | Bedrooms | Age | Price |
| :--- | :---: | :---: | :---: |
| 1200 | 2 | 5 | 50 |
| 1800 | 3 | 8 | 75 |
| 1500 | 3 | 4 | 65 |

If we use **Area**, **Bedrooms**, and **Age** as input features, each observation can be represented as a three-dimensional feature vector:

```text
    ┌      ┐
    │ 1200 │
x = │   2  │
    │   5  │
    └      ┘
```

The feature space is **ℝ³** (3-dimensional real space). Each observation occupies a position within this three-dimensional feature space.

---

## 6.2 Data Dimensions

A dataset containing multiple observations can be represented as a matrix. For example, the **3 × 3** input feature matrix for the houses above is:

```text
    ┌              ┐
    │ 1200   2   5 │
X = │ 1800   3   8 │
    │ 1500   3   4 │
    └              ┘
```

More generally, a dataset with **100** observations and **5** features can be represented as a **100 × 5** matrix (**X ∈ ℝ¹⁰⁰ˣ⁵**):

```text
    ┌                                  ┐
    │  x₁,₁    x₁,₂    ⋯      x₁,₅     │
    │  x₂,₁    x₂,₂    ⋯      x₂,₅     │
X = │   ⋮       ⋮      ⋱       ⋮         │
    │ x₁₀₀,₁  x₁₀₀,₂   ⋯     x₁₀₀,₅    │
    └                                   ┘
```

Where:
* **100** represents the number of observations (rows).
* **5** represents the number of features (columns).

This tabular matrix representation is commonly used in traditional Machine Learning algorithms.

---

## 6.3 Representation Spaces

Machine Learning models frequently transform input data into new numerical representations. For example, a model may convert text, images, or other inputs into **embedding vectors**.

An embedding with **128** components represents an observation as a 128-dimensional column vector in representation space (**z ∈ ℝ¹²⁸**):

```text
    ┌      ┐
    │  z₁  │
    │  z₂  │
z = │   ⋮  │
    │ z₁₂₈ │
    └      ┘
```

These representations allow models to learn numerical relationships between observations. For example, similarity between embedding vectors can be measured using **cosine similarity**.

---

## 6.4 High-Dimensional Data

Many real-world datasets contain a large number of features:
* **Text representations** may contain hundreds or thousands of features.
* **Images** may contain thousands of pixel values.
* **Biological datasets** may contain thousands of measured variables.

### Challenges due to *high-dimensional* present in these datasets:
* Increased computational requirements
* Redundant or correlated features
* Difficulty in visualizing data
* Increased risk of overfitting in certain settings
* The **curse of dimensionality**

**Note:** Techniques such as **Principal Component Analysis (PCA)** and other dimensionality reduction methods help transform data into lower-dimensional representations while attempting to preserve important information.



| Term | Meaning | In our example |
|---|---|---|
| **Element** | One number inside the tensor | `1`, `2`, `3`, `4`, `5`, `6` are the elements |
| **Dimension** | How many positions you need to locate an element. It is also called the number of **axes**. | This table has **2** dimensions (row and column) |
| **Axis** | One direction you can move along. Counting starts at 0. | **Axis 0** goes down the rows. **Axis 1** goes across the columns. |
| **Shape** | How many items there are along each axis, written in brackets | **(2, 3)**, meaning 2 rows and 3 columns |
| **Size** | The total number of elements (multiply the shape numbers) | 2 × 3 = **6** |
| **Index** | The position of an element. **Python starts counting from 0.** | The first row is row 0, the first column is column 0 |
| **Data type (dtype)** | The kind of numbers stored, such as whole numbers (`int`) or decimals (`float`) | Whole numbers here |
