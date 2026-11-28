# Scalar for Machine Learning 

## 1. What is a Scalar?

A **scalar** is a single numerical value (no direction, no rows/columns — just one number).

Examples: `5`, `10`, `-3`, `0.01`, `1000`

### Intuition
```
One value
One quantity
One measurement
```

| Real-world quantity | Value | Type |
|---|---|---|
| Age | 43 | Scalar |
| Temperature | 20°C | Scalar |
| Salary | 40000 | Scalar |

---

## 2. Scalar vs Vector vs Matrix vs Tensor

This is the foundational hierarchy of objects in Linear Algebra — each one is a generalization of the previous.

| Type | Example | Description |
|---|---|---|
| **Scalar** | `5` | A single number (0 dimensions) |
| **Vector** | `[5, 10, 15]` | A list/array of numbers (1 dimension) |
| **Matrix** | `[[1,2],[3,4]]` | A table of numbers in rows & columns (2 dimensions) |
| **Tensor** | a 3D/4D array of numbers | A generalized container for numbers with *any* number of dimensions |

> **Tensor — one-liner:** A tensor is a multi-dimensional array; a scalar is technically a **rank-0 tensor**, a vector is a **rank-1 tensor**, and a matrix is a **rank-2 tensor**. This is why deep learning frameworks (PyTorch, TensorFlow) call *everything* — including a single number — a "tensor."

```
Scalar  = Single Number          (0-D)
Vector  = List of Numbers        (1-D)
Matrix  = Table of Numbers       (2-D)
Tensor  = Array of Numbers       (N-D)
```

---

## 3. Scalar Operations

| Operation | Example | Result |
|---|---|---|
| Addition | `5 + 3` | `8` |
| Subtraction | `10 - 4` | `6` |
| Multiplication | `5 × 2` | `10` |
| Division | `10 ÷ 2` | `5` |

---

## 4. Scalar Multiplication

### Scalar × Vector
```
v = [1, 2, 3]
3v = [3, 6, 9]
```
The scalar **scales every element** of the vector.

### Scalar × Matrix
```
A = [[1, 2],
     [3, 4]]

2A = [[2, 4],
      [6, 8]]
```
Every element of the matrix gets multiplied by the scalar.

---

## 5. Operations That *Produce* a Scalar (often missed)

It's just as important to know which operations **take in vectors/matrices but output a scalar**:

| Operation | Input | Output | One-liner |
|---|---|---|---|
| **Dot Product** | two vectors | scalar | Multiplies corresponding elements of two vectors and sums them up — `[1,2]·[3,4] = 1×3+2×4 = 11` |
| **Norm (magnitude)** | one vector | scalar | Measures the "length" of a vector, e.g., `‖[3,4]‖ = √(3²+4²) = 5` |
| **Determinant** | a square matrix | scalar | A single number that tells you whether a matrix is invertible (`det = 0` means it's not) |
| **Trace** | a square matrix | scalar | The sum of the diagonal elements of a matrix |

> **Why this matters:** A huge part of ML math is about *collapsing* vectors/matrices down into a single scalar — that scalar is what you actually optimize (loss), compare (similarity via dot product), or check (determinant for invertibility).

---

## 6. Why Scalars Matter in ML

Even though datasets are stored as matrices and vectors, models constantly produce and consume scalars:

```
Learning Rate, Accuracy, Loss, Probability,
Bias, Thresholds, Hyperparameters
```

Most of the numbers you actually *look at* while training a model are scalars.

---
