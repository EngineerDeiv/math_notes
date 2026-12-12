---
title: Mathematics for AI Engineering, ML & Deep Learning – Personal Track
version: v1.0-personal
updated: 2026-11-23
fits_into: roadmap_ai_engineering_personal.md
tags: [roadmap, math, ai-engineering, machine-learning, deep-learning, mlops, automation]
---

# Mathematics for AI Engineering, ML & Deep Learning – Personal Track

- **Owner:** Brandon Gonzalez Lopez
- **Version:** v1.0, November 2026
- **Goal:** all the math that AI engineering, machine learning, deep learning, MLOps and automation need, in one ordered path: from "I remember high-school algebra" to "I can read a transformer paper and check its numbers".
- **Connects to:** [[roadmap_ai_engineering_personal]] (every phase there has a *Math for this phase* block; those blocks are the Tier 1 slice of this file) and [[roadmap_incident_management_personal]] (SLO and reliability math).
- **Rule:** every concept is tied to an official source (publisher, university, authors or project docs). Third-party sources are labeled. Links were checked on 23 November 2026.

> [!WARNING] No employer data in this file
> This note is meant for a personal Git/Obsidian repo. Examples use toy numbers, public datasets and a home lab only.

## 0. How to use this file

**Three tiers.** Every topic below is tagged with the tier in which it becomes mandatory:

| Tier | Who needs it | Depth | Time |
|---|---|---|---|
| **T1 Core** | Every AI path: Automation Engineer, AI Engineer, MLOps/LLMOps Engineer | Use / Explain | 61 h, already scheduled inside the AI plan (the *Math for Phase N* blocks) |
| **T2 Foundation** | Mandatory for ML Engineer and Deep Learning Engineer roles; it is also what makes a senior AI Engineer | Explain, some Derive | 171 h on top of the AI plan |
| **T3 Research** | Optional: research roles, reading papers in depth, RL and generative models | Derive | about 65 h, optional |

**Depth levels** (the same as in the AI roadmap):

| Depth | Meaning |
|---|---|
| **Use** | Apply it with a library and read the result correctly |
| **Explain** | Explain it in your own words and work a small example by hand (interview level) |
| **Derive** | Work the formula out yourself, step by step |

**Rules that make math stick**
1. **Code every formula.** If you can't write it in NumPy, you don't own it yet. Every module has drills with their expected output, so you can check yourself.
2. **One math card per formula** (format in section 6). Your own words beat copied definitions.
3. **Always ask "where does this show up in AI?"** Every topic table has that column.
4. **Don't get stuck on proofs.** If a step blocks you for more than 30 minutes, tag the card `#revisit` and keep going. Most of it clicks on the second pass.
5. **Obsidian renders LaTeX.** Write `$...$` inline and `$$...$$` for blocks, so the formulas in your cards look like the ones in this file.

## 1. The math map

```text
Layer 1  M0  Foundations             algebra, functions, exponents and logs, notation
               |
Layer 2  M1  Discrete math           logic, sets, graphs, Big-O          -> automation
         M2  Linear algebra          vectors, matrices, eigen, SVD       -> data, embeddings
         M3  Calculus                derivatives, gradients, chain rule  -> how models learn
         M4  Probability             uncertainty, Bayes, distributions   -> predictions, reliability
               |
Layer 3  M5  Statistics              intervals, tests, experiments       (needs M4)
         M6  Optimization            gradient descent, Adam              (needs M2 + M3)
         M7  Information theory      entropy, cross-entropy, KL          (needs M4)
         M8  Numerics                floats, precision, memory           (needs M0 + M1)
               |
Layer 4  M9  ML math                 models and metrics                  (needs M2-M7)
               |
Layer 5  M10 Deep learning math      backprop, attention, transformers   (needs M9 + M8)
               |
Layer 6  M11 LLM, RAG & agents       tokens, sampling, retrieval, evals  (needs M2, M4, M5, M7, M10)
         M12 MLOps & reliability     SLOs, queues, drift, capacity       (needs M1, M4, M5)
```

You don't have to finish a layer before touching the next one. T1 topics from every layer are spread across the AI plan on purpose; T2 follows the layers.

## 2. What is mandatory for each role

| Module | Automation Eng. | AI Engineer | MLOps / LLMOps | ML Engineer | Deep Learning Eng. |
|---|---|---|---|---|---|
| M0 Foundations | Explain | Explain | Explain | Explain | Explain |
| M1 Discrete math | Explain | Use | Explain | Use | Use |
| M2 Linear algebra | – | Use | Use | Explain | Derive |
| M3 Calculus | – | Use | Use | Explain | Derive |
| M4 Probability | Use | Explain | Explain | Explain | Explain |
| M5 Statistics | Use | Explain | Explain | Explain | Explain |
| M6 Optimization | – | Use | Use | Explain | Derive |
| M7 Information theory | – | Use | Use | Explain | Explain |
| M8 Numerics | Use | Use | Explain | Use | Explain |
| M9 ML math | – | Use | Explain | Derive | Explain |
| M10 Deep learning math | – | Use | Use | Explain | Derive |
| M11 LLM, RAG & agents | Use | Explain | Explain | Use | Use |
| M12 MLOps & reliability | Explain | Use | Explain | Use | Use |

"–" means the job doesn't need it day to day; learn it on demand.

**Your route:** T1 inside the AI plan gets you to Automation Engineer, AI Engineer and MLOps/LLMOps level. T2 opens ML Engineer and Deep Learning Engineer roles, and it is what lets you explain *why* in senior interviews. T3 only if you head toward research.

## 3. Placement test (week 1, about 1 hour)

Answer on paper first, then check. Each question maps to a module.

1. (M0) What is $\log_2 1024$?
2. (M0) Simplify $e^{\ln 7}$.
3. (M1) In how many ways can you choose 3 test cases out of 10?
4. (M2) What is the dot product of $[1, 2, 3]$ and $[4, 5, 6]$?
5. (M2) A $(3 \times 4)$ matrix times a $(4 \times 2)$ matrix gives what shape?
6. (M3) What is the derivative of $x^3 + 2x$?
7. (M4) Two independent steps each succeed 90 % of the time. How likely is it that both succeed?
8. (M5) What are the mean and the median of 1, 2, 3, 4, 100?
9. (M6) One step of gradient descent on $f(w) = w^2$ from $w = 1$ with learning rate 0.1. What is the new $w$?
10. (M7) What is the entropy of a fair coin, in bits?
11. (M8) Why does good code subtract the maximum before computing a softmax?
12. (M9) 90 true positives, 10 false positives, 30 false negatives. Precision and recall?

> [!success]- Answers
> 1. 10
> 2. 7
> 3. 120
> 4. 32
> 5. $3 \times 2$ (the inner sizes, 4 and 4, match and disappear)
> 6. $3x^2 + 2$
> 7. 0.81
> 8. Mean 22, median 3
> 9. 0.8 (the gradient is $2w = 2$, so $w = 1 - 0.1 \times 2$)
> 10. 1 bit
> 11. $e^x$ overflows for large $x$. Subtracting the maximum doesn't change the result but keeps every exponent at 0 or below.
> 12. Precision 0.9, recall 0.75

**How to use your score:** every wrong answer means "start that module at T1". With 10 or more right, skim M0–M1 and start T2 at M2.

## M0. Foundations: algebra, functions, exponents and logarithms

**Time:** T1 2 h, inside the AI plan (Phase 0) · T2 6 h · total 8 h

**Why it matters**
- Every ML formula is algebra plus notation. Once $\Sigma$, subscripts and logs feel natural, papers and docs stop looking scary.
- Logarithms turn products into sums. Log-likelihood, log-probabilities, cross-entropy, perplexity and log-scale charts all rest on that one rule.
- Exponentials describe growth and decay: backoff between retries, learning-rate decay, softmax, compounding.

| Topic | Tier | Depth | Where it shows up in AI |
|---|---|---|---|
| Fractions, percentages, ratios, orders of magnitude | T1 | Use | Error rates, cost per 1,000 tokens, "10× faster" claims |
| Powers and roots; powers of 2 | T1 | Use | Bytes and memory, binary, backoff, vector sizes (512, 768, 1,024) |
| Exponentials and logarithms ($\ln$, $\log_2$, $\log_{10}$) and the log rules | T1 | Explain | Log-likelihood, cross-entropy, perplexity, log-scale charts |
| Functions: input → output, composition, inverse, graph | T2 | Explain | A network is a composition $f_3(f_2(f_1(x)))$ |
| Linear, quadratic, exponential and logistic (sigmoid) curves | T2 | Explain | Linear models, loss curves, probabilities from scores |
| Summation $\Sigma$ and product $\Pi$ notation | T2 | Explain | Every loss function and likelihood |
| Sequences and series (arithmetic, geometric) | T2 | Use | Total backoff time, moving averages, discounted rewards |
| Basic trigonometry: sine, cosine, radians | T2 | Use | The angle behind cosine similarity; sinusoidal and rotary position encodings |
| Reading notation: $\in$, $\forall$, $\exists$, $\arg\max$, $\approx$, $\propto$, $\hat{y}$ | T2 | Use | Reading papers and library docs |

**Key formulas**

$$\log(ab) = \log a + \log b \qquad \log\frac{a}{b} = \log a - \log b \qquad \log a^k = k \log a$$

$$\log_b x = \frac{\ln x}{\ln b} \qquad e^{\ln x} = x \qquad \log \prod_{i=1}^{n} p_i = \sum_{i=1}^{n} \log p_i$$

$$\sigma(x) = \frac{1}{1 + e^{-x}} \qquad \sum_{k=0}^{n-1} a\,r^k = a\,\frac{1 - r^n}{1 - r}$$

**Notation cheat sheet**

| Symbol | Read it as | In Python |
|---|---|---|
| $\sum_{i=1}^{n} x_i$ | add up $x_1$ to $x_n$ | `sum(x)` or `x.sum()` |
| $\prod_{i=1}^{n} p_i$ | multiply them | `math.prod(p)` |
| $x \in S$ | x is in the set S | `x in S` |
| $\arg\max_x f(x)$ | the x that gives the largest f(x), not the largest value itself | `np.argmax(scores)` |
| $\hat{y}$ | a prediction or estimate of y | `y_hat` |
| $\nabla f$ | the gradient of f (all its partial derivatives) | autograd in PyTorch |
| $x^\top$ | transpose | `x.T` |
| $\mathbb{E}[X]$ | expected (average) value of X | `x.mean()` from samples |
| $P(A \mid B)$ | probability of A given B | count(A and B) / count(B) |
| $X \sim \mathcal{N}(\mu, \sigma^2)$ | X follows a normal distribution | `rng.normal(mu, sigma)` |

**Learn it from**
- Khan Academy (third-party nonprofit, free): Algebra 1 https://www.khanacademy.org/math/algebra ; logarithms https://www.khanacademy.org/math/algebra2/x2ec2f6f830c9fb89:logs ; precalculus https://www.khanacademy.org/math/precalculus
- OpenStax (Rice University, free textbooks with exercises): Precalculus 2e https://openstax.org/details/books/precalculus-2e ; in Spanish, Precálculo 2ed https://openstax.org/details/books/prec%C3%A1lculo-2ed
- Dive into Deep Learning, Notation page (how ML books and papers write things): https://www.d2l.ai/chapter_notation/index.html

**Drills**

```python
# Drill M0-1: why models work with log-probabilities
import math
p = [0.01] * 1000                         # 1,000 tokens, each with probability 0.01
prod = 1.0
for x in p:
    prod *= x                             # multiply the probabilities...
log_sum = sum(math.log(x) for x in p)     # ...or add their logs
print(prod)                               # underflows to 0.0
print(round(log_sum, 2))                  # still a usable number
print(round(log_sum / math.log(10)))      # the true product is 10 to this power
```

**Output:**

```text
0.0
-4605.17
-2000
```

```python
# Drill M0-2: a geometric series is the total wait of exponential backoff
waits = [2 ** k for k in range(6)]        # 1, 2, 4, 8, 16, 32 seconds
print(waits, sum(waits))
print(2 ** 6 - 1)                         # closed form a(1 - r^n)/(1 - r) with a = 1, r = 2
```

**Output:**

```text
[1, 2, 4, 8, 16, 32] 63
63
```

**Self-check**
1. What are $\log_{10} 1{,}000{,}000$ and $\log_2 4096$?
2. Write $\ln(0.2 \times 0.5 \times 0.1)$ as a sum of logs. What is its value?
3. Validation loss drops from 2.0 to 0.5. By what percentage did it fall?
4. What are $\sigma(0)$ and $\sigma(2)$?
5. Does $\arg\max_x f(x)$ return the largest value of $f$?

> [!success]- Answers
> 1. 6 and 12.
> 2. $\ln 0.2 + \ln 0.5 + \ln 0.1 = \ln 0.01 \approx$ −4.605.
> 3. 75 %.
> 4. 0.5 and about 0.881.
> 5. No. It returns the input $x$ that produces the largest value. In a classifier, the argmax over the class scores is the predicted class.

**Done when:** you can read a formula with $\Sigma$ and logs out loud, write it as a Python loop and as one NumPy line, and explain why models add log-probabilities instead of multiplying probabilities.

## M1. Discrete math and logic

**Time:** T1 5 h, inside the AI plan (Phases 0–1) · T2 5 h · total 10 h

**Why it matters**
- Automation is logic: conditions, filters, retries and state machines.
- Pipelines, CI/CD and agent workflows are graphs, usually DAGs (directed acyclic graphs). Their run order is a topological sort.
- Big-O tells you whether a script that works on 1,000 rows will survive 10 million. Hashing powers dedup, caches and sharding.

| Topic | Tier | Depth | Where it shows up in AI |
|---|---|---|---|
| Boolean logic, truth tables, De Morgan's laws | T1 | Explain | `if` conditions, SQL `WHERE`, alert rules, guardrails |
| Sets: union, intersection, difference, Jaccard similarity | T1 | Explain | SQL `UNION` / `INTERSECT` / `EXCEPT`, dedup, overlap between retrieved documents |
| Binary and hex; bits and bytes | T1 | Use | Memory sizes, hashes, int8 and int4 quantization |
| Graphs: nodes, edges, directed graphs, DAGs, topological order | T1 | Explain | Pipeline orchestrators, CI/CD, agent graphs |
| State machines | T1 | Explain | Lifecycles, agent loops, retry logic |
| Big-O: $O(1)$, $O(\log n)$, $O(n)$, $O(n \log n)$, $O(n^2)$ | T1 | Explain | Script scaling; brute-force vs indexed vector search |
| Counting: permutations, combinations | T2 | Explain | Hyperparameter grids, test combinations, probability |
| Trees and graph search (BFS, DFS, shortest path) | T2 | Use | Dependency resolution, knowledge graphs, agent planning |
| Hashing and modular arithmetic | T2 | Use | Dedup, consistent hashing, sharding, caching |
| Recursion and recurrences | T2 | Use | Divide and conquer, tree algorithms |
| Proof basics: induction, contradiction | T2 | Use | Reading why an algorithm is correct |

**Key formulas**

$$\neg(A \land B) = \neg A \lor \neg B \qquad \neg(A \lor B) = \neg A \land \neg B$$

$$J(A, B) = \frac{|A \cap B|}{|A \cup B|} \qquad \binom{n}{k} = \frac{n!}{k!\,(n-k)!}$$

**In SQL terms**  

```sql
-- De Morgan: these two filters return the same rows
SELECT * FROM runs WHERE NOT (status = 'ok' AND retries < 3);
SELECT * FROM runs WHERE status <> 'ok' OR retries >= 3;

-- Sets: A ∩ B, A ∪ B, A \ B
SELECT id FROM a INTERSECT SELECT id FROM b;
SELECT id FROM a UNION     SELECT id FROM b;
SELECT id FROM a EXCEPT    SELECT id FROM b;
```

**Learn it from**
- MIT 6.1200J Mathematics for Computer Science (free textbook, CC BY-SA): logic, sets, graphs, counting, state machines https://ocw.mit.edu/courses/6-1200j-mathematics-for-computer-science-spring-2024/pages/readings/
- MIT 6.006 Introduction to Algorithms: Big-O, hashing, graph search https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/
- Python `graphlib` (topological sort in the standard library): https://docs.python.org/3/library/graphlib.html
- Optional: Book of Proof (Hammack; free, Creative Commons license): https://richardhammack.github.io/BookOfProof/

**Drills**

```python
# Drill M1-1: the run order of a pipeline (a DAG), with the standard library
from graphlib import TopologicalSorter
deps = {                                  # step: {steps it needs first}
    "train":    {"clean", "features"},
    "features": {"clean"},
    "clean":    {"extract"},
    "evaluate": {"train"},
    "deploy":   {"evaluate"},
}
print(list(TopologicalSorter(deps).static_order()))
```

**Output:**

```text
['extract', 'clean', 'features', 'train', 'evaluate', 'deploy']
```

```python
# Drill M1-2: growth rates you can feel
import math
n = 1_000_000
print("linear search, worst case:", n, "steps")
print("binary search, worst case:", math.ceil(math.log2(n + 1)), "steps")
print("all pairs, n(n-1)/2:", n * (n - 1) // 2)
print("grid search runs:", 4 * 3 * 5)     # 4 learning rates x 3 model sizes x 5 seeds
print("ways to pick 3 tests out of 10:", math.comb(10, 3))
```

**Output:**

```text
linear search, worst case: 1000000 steps
binary search, worst case: 20 steps
all pairs, n(n-1)/2: 499999500000
grid search runs: 60
ways to pick 3 tests out of 10: 120
```

**Self-check**
1. Rewrite `NOT (status = 'ok' AND retries < 3)` without the outer `NOT`.
2. $A = \{1, 2, 3, 4\}$ and $B = \{3, 4, 5\}$. What is their Jaccard similarity?
3. Why can't a pipeline definition contain a cycle?
4. A script compares every item of a 10,000-item list with every item of another 10,000-item list. How many comparisons is that, and what is the fix?
5. How many distinct values fit in int8 (8 bits)?

> [!success]- Answers
> 1. `status <> 'ok' OR retries >= 3` (De Morgan's law).
> 2. 2 shared / 5 in total = 0.4.
> 3. There is no valid first step, so no run order exists. A topological sort fails (Python raises `CycleError`).
> 4. 100,000,000 ($n^2$). Put one list in a set or dict (hash lookup) and loop once over the other: about 20,000 operations, $O(n)$.
> 5. 256 ($2^8$), from −128 to 127.

**Done when:** you can draw any pipeline as a DAG and give its run order, simplify conditions with De Morgan, and estimate the Big-O of a script before you run it.

## M2. Linear algebra

**Time:** T1 5 h, inside the AI plan (Phases 2–3) · T2 28 h · total 33 h

**Why it matters**
- Data is a matrix: rows are examples, columns are features. An embedding is a vector. A neural-network layer is a matrix multiplication followed by a simple nonlinear function.
- Vector search is dot products. PCA and SVD compress data. LoRA fine-tuning is a low-rank matrix. Most PyTorch bugs are shape bugs.

| Topic | Tier | Depth | Where it shows up in AI |
|---|---|---|---|
| Vectors: add, scale, length (norm), unit vectors | T1 | Explain | Embeddings, feature vectors |
| Dot product and cosine similarity | T1 | Explain | Vector search, RAG retrieval, recommendations |
| Matrices: shape, matrix × vector, transpose | T1 | Explain | A table of examples; a layer's weights |
| Matrix × matrix, identity; $AB \neq BA$ | T2 | Explain | Stacked layers; processing many examples at once |
| Norms ($L_1$, $L_2$, $L_\infty$) and distances (Euclidean, Manhattan) | T2 | Explain | Regularization, k-NN, gradient clipping |
| Linear combinations, span, basis, independence, rank | T2 | Explain | Redundant features; low-rank adapters (LoRA) |
| Linear systems $Ax = b$, inverse, determinant (as volume scaling) | T2 | Explain | Solving regressions; spotting singular matrices |
| Orthogonality, projections, least squares | T2 | Explain | The closed form of linear regression |
| Eigenvalues and eigenvectors; symmetric matrices | T2 | Explain | PCA, covariance matrices, PageRank |
| SVD and low-rank approximation | T2 | Explain | PCA, compression, LoRA, latent semantic analysis |
| PCA | T2 | Explain | Dimensionality reduction; plotting embeddings in 2-D |
| Tensors, shapes and broadcasting | T2 | Explain | Every NumPy or PyTorch shape error you will debug |
| Positive (semi-)definite matrices; matrix calculus identities | T3 | Derive | Covariance, convexity, second-order methods |

**Key formulas**

$$a \cdot b = \sum_i a_i b_i = \lVert a \rVert\,\lVert b \rVert \cos\theta \qquad \cos\theta = \frac{a \cdot b}{\lVert a \rVert\,\lVert b \rVert}$$

$$\lVert x \rVert_2 = \sqrt{\textstyle\sum_i x_i^2} \qquad \lVert x \rVert_1 = \textstyle\sum_i |x_i| \qquad (AB)_{ij} = \sum_k A_{ik} B_{kj} \qquad (m \times n)(n \times p) \rightarrow (m \times p)$$

$$A v = \lambda v \qquad A = U \Sigma V^\top \qquad \hat{w} = (X^\top X)^{-1} X^\top y$$

**In SQL terms**

```sql
-- embeddings stored as rows (doc_id, dim, value): the 5 documents with the largest dot product
SELECT d.doc_id, SUM(d.value * q.value) AS dot
FROM doc_vectors AS d
JOIN query_vector AS q ON q.dim = d.dim
GROUP BY d.doc_id
ORDER BY dot DESC
LIMIT 5;
```

**Learn it from**
- 3Blue1Brown, Essence of Linear Algebra (third-party, free; the best intuition): vectors https://www.3blue1brown.com/lessons/vectors/ ; linear transformations https://www.3blue1brown.com/lessons/linear-transformations/ ; eigenvectors https://www.3blue1brown.com/lessons/eigenvalues/
- Khan Academy, Linear algebra (third-party nonprofit): https://www.khanacademy.org/math/linear-algebra ; in Spanish https://es.khanacademy.org/math/linear-algebra
- Introduction to Applied Linear Algebra – Vectors, Matrices, and Least Squares (Boyd & Vandenberghe; applied and engineer-friendly): https://web.stanford.edu/~boyd/vmls/
- Mathematics for Machine Learning (Deisenroth, Faisal, Ong; free PDF), chapters *Linear Algebra*, *Analytic Geometry*, *Matrix Decompositions* and *Dimensionality Reduction with PCA*: https://mml-book.github.io/
- MIT 18.06 Linear Algebra (Strang): https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/ ; then MIT 18.065 Matrix Methods in Data Analysis, Signal Processing, and Machine Learning: https://ocw.mit.edu/courses/18-065-matrix-methods-in-data-analysis-signal-processing-and-machine-learning-spring-2018/
- Stanford CS229 linear algebra review (PDF): https://cs229.stanford.edu/section/cs229-linalg.pdf
- NumPy linear algebra reference: https://numpy.org/doc/stable/reference/routines.linalg.html

**Drills**

```python
# Drill M2-1: cosine similarity, the core of vector search
import numpy as np
q  = np.array([1.0, 2.0, 0.0])            # query embedding (toy, 3 dimensions)
d1 = np.array([2.0, 4.0, 0.0])            # same direction, twice as long
d2 = np.array([0.0, 1.0, 3.0])            # a different direction
def cos(a, b):
    return a @ b / (np.linalg.norm(a) * np.linalg.norm(b))
print(round(cos(q, d1), 3), round(cos(q, d2), 3))   # direction only
print(q @ d1, q @ d2)                                # raw dot products also grow with length
```

**Output:**

```text
1.0 0.283
10.0 2.0
```

```python
# Drill M2-2: fit a line with linear algebra (least squares)
import numpy as np
x = np.array([1, 2, 3, 4, 5], dtype=float)
y = np.array([2.1, 3.9, 6.2, 7.8, 10.1])
X = np.column_stack([np.ones_like(x), x])            # a column of 1s gives the intercept
w_normal = np.linalg.solve(X.T @ X, X.T @ y)         # normal equations
w_lstsq, *_ = np.linalg.lstsq(X, y, rcond=None)      # what libraries do (more stable)
print(np.round(w_normal, 3), np.round(w_lstsq, 3))   # [intercept, slope], same answer
```

**Output:**

```text
[0.05 1.99] [0.05 1.99]
```

```python
# Drill M2-3: PCA in a few lines (SVD of centered data)
import numpy as np
X = np.array([[2.5, 2.4], [0.5, 0.7], [2.2, 2.9], [1.9, 2.2], [3.1, 3.0],
              [2.3, 2.7], [2.0, 1.6], [1.0, 1.1], [1.5, 1.6], [1.1, 0.9]])
Xc = X - X.mean(axis=0)                              # center every column
U, S, Vt = np.linalg.svd(Xc, full_matrices=False)
print(np.round(S**2 / np.sum(S**2), 3))              # share of the variance per component
print(np.round(Vt[0] * np.sign(Vt[0][0]), 3))        # first principal direction (sign fixed)
```

**Output:**

```text
[0.963 0.037]
[0.678 0.735]
```

**Self-check**
1. What is the shape of a $(64 \times 128)$ matrix times a $(128 \times 10)$ matrix? Can you multiply $(64 \times 128)$ by $(64 \times 10)$?
2. Two unit-length embeddings have a dot product of 0.8. What is their cosine similarity? Why do many vector databases normalize embeddings when they store them?
3. A $1000 \times 1000$ matrix has rank 1. How many numbers do you need to store it exactly? How does that relate to LoRA?
4. What does the eigenvector of a covariance matrix with the largest eigenvalue represent?
5. Why is computing $(X^\top X)^{-1}$ risky when two features are almost identical, and what do libraries do instead?

> [!success]- Answers
> 1. $64 \times 10$. No: the inner sizes (128 and 64) must match.
> 2. 0.8, because for unit vectors the dot product *is* the cosine. Normalizing once at write time lets the database use the cheaper dot product and still rank by cosine.
> 3. 2,000 numbers (one column vector and one row vector) instead of 1,000,000. LoRA stores a weight update as $BA$ with a small rank $r$, so it trains $r(d + k)$ numbers instead of $d \times k$ (worked numbers in M10).
> 4. The direction in which the data varies most: the first principal component.
> 5. $X^\top X$ becomes nearly singular, so its inverse blows up and the weights become unstable. Use a least-squares solver based on QR or SVD (`np.linalg.lstsq`) or add L2 regularization (ridge regression).

**Done when:** you can predict the shape at every step of a model, compute a 3-D cosine similarity by hand, solve least squares in NumPy and explain PCA through the SVD in two sentences.

## M3. Calculus

**Time:** T1 2 h, inside the AI plan (Phase 2) · T2 24 h · total 26 h

**Why it matters**
- Training means walking downhill on the loss. The derivative tells you, for every weight, which way is downhill and how steep it is.
- Backpropagation is the chain rule applied layer by layer. Autograd engines (PyTorch, JAX) automate exactly that.
- Integrals turn probability densities into probabilities and give expected values. ROC-AUC is literally an area.

| Topic | Tier | Depth | Where it shows up in AI |
|---|---|---|---|
| Derivative = slope = rate of change | T1 | Explain | The learning signal; rates of change in monitoring |
| Partial derivatives and the gradient | T1 | Explain | Gradient descent over millions of weights |
| Functions, limits (intuition), continuity | T2 | Use | Why ReLU's corner is fine; smooth vs non-smooth losses |
| Rules: power, product, quotient, chain | T2 | Derive | Backprop by hand on small networks |
| Derivatives of $e^x$, $\ln x$, sigmoid, tanh, ReLU | T2 | Derive | Activation functions and losses |
| Multivariable chain rule; computational graphs | T2 | Derive | Backpropagation, autograd |
| Directional derivative; the gradient points uphill | T2 | Explain | Why we step in the $-\nabla L$ direction |
| Jacobian and Hessian (intuition) | T2 | Use | Vector-valued layers; curvature and step size |
| Taylor approximation (first and second order) | T2 | Explain | Why small steps work; Newton's method |
| Integrals as area and accumulation | T2 | Use | Probability densities, expected values, ROC-AUC |
| Numerical derivatives (finite differences) | T2 | Use | Gradient checking |

**Key formulas**

$$f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h} \qquad \frac{d}{dx} f(g(x)) = f'(g(x))\, g'(x)$$

$$\frac{d}{dx} e^x = e^x \qquad \frac{d}{dx} \ln x = \frac{1}{x} \qquad \sigma'(x) = \sigma(x)\,\bigl(1 - \sigma(x)\bigr) \qquad \text{ReLU}'(x) = \begin{cases} 1 & x > 0 \\ 0 & x < 0 \end{cases}$$

$$\nabla f(w) = \left( \frac{\partial f}{\partial w_1}, \dots, \frac{\partial f}{\partial w_n} \right) \qquad f(x + h) \approx f(x) + f'(x)\,h + \tfrac{1}{2} f''(x)\,h^2$$

**Learn it from**
- 3Blue1Brown (third-party, free): Essence of Calculus https://www.3blue1brown.com/lessons/essence-of-calculus/ ; backpropagation calculus https://www.3blue1brown.com/lessons/backpropagation-calculus/
- Khan Academy (third-party nonprofit): Calculus 1 https://www.khanacademy.org/math/calculus-1 ; Multivariable calculus https://www.khanacademy.org/math/multivariable-calculus (in Spanish: https://es.khanacademy.org/math/multivariable-calculus)
- OpenStax Calculus Volume 1 (free): https://openstax.org/details/books/calculus-volume-1 ; in Spanish, Cálculo volumen 1 https://openstax.org/details/books/c%C3%A1lculo-volumen-1
- MIT OpenCourseWare: 18.01SC Single Variable Calculus https://ocw.mit.edu/courses/18-01sc-single-variable-calculus-fall-2010/ ; 18.02SC Multivariable Calculus https://ocw.mit.edu/courses/18-02sc-multivariable-calculus-fall-2010/ ; Strang's Calculus open textbook https://ocw.mit.edu/courses/res-18-001-calculus-fall-2023/
- The Matrix Calculus You Need for Deep Learning (Parr & Howard; free): https://explained.ai/matrix-calculus/
- Mathematics for Machine Learning, chapter *Vector Calculus*: https://mml-book.github.io/
- Stanford CS231n notes, backpropagation: https://cs231n.github.io/optimization-2/

**Drills**

```python
# Drill M3-1: check a derivative numerically (this is "gradient checking")
import math
def sigmoid(x):
    return 1 / (1 + math.exp(-x))
x, h = 0.5, 1e-5
numeric = (sigmoid(x + h) - sigmoid(x - h)) / (2 * h)    # central difference
analytic = sigmoid(x) * (1 - sigmoid(x))                 # the formula
print(round(numeric, 6), round(analytic, 6))             # they match
```

**Output:**

```text
0.235004 0.235004
```

```python
# Drill M3-2: the chain rule is backpropagation (one neuron)
import math
x, t = 2.0, 1.0                    # input and target
w, b = 0.3, -0.1                   # weight and bias
z = w * x + b                      # forward: linear part
y = 1 / (1 + math.exp(-z))         # forward: sigmoid
L = (y - t) ** 2                   # forward: squared error
dL_dy = 2 * (y - t)                # backward: one local derivative per step...
dy_dz = y * (1 - y)
dz_dw = x
dL_dw = dL_dy * dy_dz * dz_dw      # ...multiplied together (chain rule)
def loss(w_):
    y_ = 1 / (1 + math.exp(-(w_ * x + b)))
    return (y_ - t) ** 2
h = 1e-6
print(round(L, 4), round(dL_dw, 4), round((loss(w + h) - loss(w - h)) / (2 * h), 4))
```

**Output:**

```text
0.1425 -0.3549 -0.3549
```

**Self-check**
1. What is the derivative of $f(x) = 3x^2 + 2x - 5$, and its value at $x = 1$?
2. What is the derivative of softplus, $\ln(1 + e^x)$?
3. $f(w_1, w_2) = w_1^2 + 3 w_1 w_2$. What is the gradient at $(1, 2)$?
4. The sigmoid's derivative is at most 0.25. Multiply 10 such factors: how much gradient can survive 10 sigmoid layers at best? What is this problem called?
5. What does a large second derivative (strong curvature) tell an optimizer?

> [!success]- Answers
> 1. $6x + 2$; at $x = 1$ it is 8.
> 2. $\frac{e^x}{1 + e^x} = \sigma(x)$, the sigmoid.
> 3. $(2w_1 + 3w_2,\ 3w_1)$ = (8, 3).
> 4. At most $0.25^{10} \approx$ 9.5 × 10⁻⁷: the vanishing-gradient problem. ReLU-family activations, residual connections and normalization fix most of it (M10).
> 5. The slope changes quickly there, so big steps overshoot. Optimizers like Adam adapt the step size for each weight (M6).

**Done when:** you can differentiate the common activations and losses, compute the gradient of a two-variable function, and backpropagate by hand through one neuron and confirm it with a numerical check.

## M4. Probability

**Time:** T1 10 h, inside the AI plan (Phases 1, 2, 4 and 5) · T2 16 h · total 26 h

**Why it matters**
- Models output probabilities: the next token, a class, a risk score. Generating text is sampling from a distribution.
- Reliability is probability: independent failures, retries, redundancy, multi-step agents.
- Bayes' theorem explains why rare events produce many false alarms, and it powers Naive Bayes and Bayesian reasoning about evidence.

| Topic | Tier | Depth | Where it shows up in AI |
|---|---|---|---|
| Events, complements, independence | T1 | Explain | Retries, redundancy, multi-step success |
| Conditional probability and Bayes' theorem | T1 | Explain | Alert precision, base rates, spam filters |
| Expected value and expected cost | T1 | Explain | Cost per agent run, expected number of tries |
| Bernoulli, binomial, geometric | T1 | Explain | Pass/fail evals, pass@k, tries until success |
| Poisson and exponential | T1 | Explain | Request arrivals, incident counts, time between events |
| Random variables; PMF, PDF, CDF | T2 | Explain | Latency distributions, model outputs |
| Categorical, uniform and normal (Gaussian) distributions | T2 | Explain | The next-token distribution, initialization, noise |
| Variance, standard deviation, covariance, correlation | T2 | Explain | Feature relationships, normalization, risk |
| Joint, marginal and conditional distributions | T2 | Explain | A language model is $P(\text{next token} \mid \text{context})$ |
| Multivariate Gaussian | T2 | Use | Anomaly detection, VAEs, Gaussian processes |
| Law of large numbers, central limit theorem | T2 | Explain | Why averages, evals and A/B tests work |
| Markov chains (intro) | T2 | Use | Text generation as a chain; state-machine reliability |
| Monte Carlo simulation | T2 | Use | Estimating anything you can simulate |

**Key formulas**

$$P(A \cap B) = P(A)\,P(B) \ \ \text{(independent)} \qquad P(\text{at least one success in } n \text{ tries}) = 1 - (1 - p)^n$$

$$P(A \mid B) = \frac{P(B \mid A)\,P(A)}{P(B)} \qquad \mathbb{E}[X] = \sum_x x\,P(X = x) \qquad \mathrm{Var}(X) = \mathbb{E}[X^2] - \mathbb{E}[X]^2$$

$$P(K = k) = \binom{n}{k} p^k (1-p)^{n-k} \qquad P(N = k) = \frac{\lambda^k e^{-\lambda}}{k!} \qquad \mathbb{E}[\text{tries until success}] = \frac{1}{p}$$

**In SQL terms**

```sql
-- P(failed | retried): a conditional probability is an average over a filtered set
SELECT AVG(CASE WHEN failed THEN 1.0 ELSE 0.0 END) AS p_failed_given_retried
FROM runs
WHERE retried;
```

**Learn it from**
- Seeing Theory (Brown University; interactive): https://seeing-theory.brown.edu/
- Khan Academy, Statistics and probability (third-party nonprofit): https://www.khanacademy.org/math/statistics-probability ; in Spanish https://es.khanacademy.org/math/statistics-probability
- 3Blue1Brown (third-party): Bayes' theorem https://www.3blue1brown.com/lessons/bayes-theorem/ ; central limit theorem https://www.3blue1brown.com/lessons/clt/
- MIT 18.05 Introduction to Probability and Statistics: https://ocw.mit.edu/courses/18-05-introduction-to-probability-and-statistics-spring-2022/
- Grinstead and Snell's Introduction to Probability (Dartmouth; free PDF): https://math.dartmouth.edu/~prob/prob/prob.pdf
- Mathematics for Machine Learning, chapter *Probability and Distributions*: https://mml-book.github.io/
- Stanford CS229 probability review (PDF): https://cs229.stanford.edu/section/cs229-prob.pdf
- NIST/SEMATECH e-Handbook, Poisson distribution: https://www.itl.nist.gov/div898/handbook/eda/section3/eda366j.htm
- Deeper, optional: Harvard Stat 110 https://stat110.hsites.harvard.edu/ ; Think Bayes (Downey; free) https://allendowney.github.io/ThinkBayes2/

**Drills**

```python
# Drill M4-1: compounding success of a multi-step agent (formula vs simulation)
import numpy as np
p_step, steps = 0.95, 8
print(round(p_step ** steps, 3))                  # all 8 steps succeed
p_retry = 1 - (1 - p_step) ** 2                   # each step gets one retry
print(round(p_retry ** steps, 3))
rng = np.random.default_rng(0)
runs = rng.random((100_000, steps)) < p_step      # simulate 100,000 runs
print(round(runs.all(axis=1).mean(), 2))          # close to the formula
```

**Output:**

```text
0.663
0.98
0.66
```

```python
# Drill M4-2: Poisson arrivals and the expected number of tries
import math
lam = 3                                           # 3 requests per second on average
p = [math.exp(-lam) * lam ** k / math.factorial(k) for k in range(7)]
print(round(p[0], 4))                             # a completely quiet second
print(round(1 - sum(p), 4))                       # more than 6 requests in one second
p_ok = 0.7                                        # a tool call succeeds 70 % of the time
print(round(1 / p_ok, 2))                         # expected tries until success (geometric)
```

**Output:**

```text
0.0498
0.0335
1.43
```

**Self-check**
1. A service runs 3 independent replicas, each down 2 % of the time. How likely is it that all 3 are down at once, and what availability does that give?
2. A check catches a real bug 90 % of the time and false-alarms on 10 % of clean builds. 5 % of builds have the bug. The check fires: how likely is a real bug?
3. A model answers a question correctly 60 % of the time. You sample 3 answers and a perfect checker picks a correct one if there is one. What is the chance of success? Why is the real number usually lower?
4. What is the variance of a Bernoulli($p$) variable, and where is it largest?
5. Why does the central limit theorem matter for evals and A/B tests?

> [!success]- Answers
> 1. $0.02^3$ = 0.000008, so availability is about 99.9992 %, *if* the failures are truly independent. Shared power, network or a bad deployment break that assumption.
> 2. $\frac{0.9 \times 0.05}{0.9 \times 0.05 + 0.1 \times 0.95} \approx$ 0.321. About two out of three alarms are false, because the bug is rare.
> 3. $1 - 0.4^3$ = 0.936. Samples from the same model share blind spots, so their errors are correlated, not independent.
> 4. $p(1 - p)$, largest at $p = 0.5$, where it is 0.25. That is why pass rates near 50 % need the most test cases.
> 5. Averages of many independent results are approximately normal, so you can build intervals and tests for pass rates and means even when single results are not normal.

**Done when:** you can compute multi-step success, a Bayes posterior, an expected cost and Poisson probabilities by hand, and confirm each one with a five-line simulation.

## M5. Statistics and experiments

**Time:** T1 14 h, inside the AI plan (Phases 0, 4 and 5) · T2 12 h · total 26 h

**Why it matters**
- Every evaluation, dashboard and A/B test is statistics. "Is the new prompt better, or was it luck?" is a statistics question.
- Monitoring is statistics on a schedule: percentiles, z-scores, drift tests.
- The standard loss functions are negative log-likelihoods. Maximum likelihood is the bridge between statistics and training.

| Topic | Tier | Depth | Where it shows up in AI |
|---|---|---|---|
| Mean, median, mode, percentiles, IQR, standard deviation | T1 | Explain | Latency p95/p99, data profiling |
| Histograms, skew, outliers | T1 | Explain | Latency and token-count distributions, data quality |
| z-scores, MAD, EWMA | T1 | Explain | Anomaly detection, smoothing noisy metrics |
| Sampling, bias, representative eval sets | T1 | Explain | Building a golden dataset for LLM evals |
| Confidence intervals (for means; Wilson for proportions) | T1 | Explain | "84 % pass rate on 50 cases, plus or minus how much?" |
| Hypothesis tests: null hypothesis, p-value, α, type I and II errors | T1 | Explain | Is model B really better than model A? |
| Two-proportion z-test, chi-square test, KS test | T1 | Use | A/B tests, drift detection |
| Inter-rater agreement (Cohen's kappa) | T1 | Use | LLM-as-judge vs human labels |
| Estimators: bias and variance of an estimate | T2 | Explain | Why small eval sets mislead |
| Maximum likelihood estimation (MLE) | T2 | Derive | Cross-entropy and MSE are negative log-likelihoods |
| MAP estimation and priors | T2 | Explain | L2 regularization = a Gaussian prior on the weights |
| Bootstrap and permutation tests | T2 | Use | Intervals for F1, nDCG or any metric without a formula |
| Power and sample size | T2 | Explain | How many eval cases or users you need |
| Multiple comparisons (Bonferroni) | T2 | Use | Testing 20 prompts finds a "winner" by chance |
| Correlation vs causation; Simpson's paradox | T2 | Explain | Misleading dashboards |
| Linear regression for inference | T2 | Use | What drives cost or latency |

**Key formulas**

$$\bar{x} = \frac{1}{n}\sum_i x_i \qquad s = \sqrt{\frac{1}{n-1}\sum_i (x_i - \bar{x})^2} \qquad z = \frac{x - \mu}{\sigma} \qquad S_t = \alpha\,x_t + (1 - \alpha)\,S_{t-1}$$

$$\bar{x} \pm 1.96\,\frac{s}{\sqrt{n}} \qquad \text{Wilson: } \frac{\hat{p} + \frac{z^2}{2n} \pm z\sqrt{\frac{\hat{p}(1-\hat{p})}{n} + \frac{z^2}{4n^2}}}{1 + \frac{z^2}{n}}$$

$$\kappa = \frac{p_o - p_e}{1 - p_e} \qquad \hat{\theta}_{\text{MLE}} = \arg\max_\theta \sum_i \log p(x_i \mid \theta) \qquad n \approx \frac{z^2\,p(1-p)}{E^2}$$

**In SQL terms (PostgreSQL)**

```sql
SELECT percentile_cont(0.50) WITHIN GROUP (ORDER BY latency_ms) AS p50,
       percentile_cont(0.95) WITHIN GROUP (ORDER BY latency_ms) AS p95,
       AVG(latency_ms)         AS mean_ms,
       STDDEV_SAMP(latency_ms) AS sd_ms
FROM requests;
```

**Learn it from**
- OpenIntro Statistics (free): intervals, tests, two proportions, regression, multiple comparisons https://www.openintro.org/book/os/
- OpenStax Introductory Statistics 2e (free): https://openstax.org/details/books/introductory-statistics-2e ; in Spanish, Introducción a la estadística https://openstax.org/details/books/introducci%C3%B3n-estad%C3%ADstica
- Think Stats, 3rd edition (Downey; statistics in Python, free online): https://greenteapress.com/wp/think-stats-3e/
- MIT 18.05 (MLE, Bayesian updating, tests, bootstrap): https://ocw.mit.edu/courses/18-05-introduction-to-probability-and-statistics-spring-2022/
- NIST/SEMATECH e-Handbook of Statistical Methods: intervals for proportions, including Wilson https://www.itl.nist.gov/div898/handbook/prc/section2/prc241.htm ; KS test https://www.itl.nist.gov/div898/handbook/eda/section3/eda35g.htm ; EWMA charts https://www.itl.nist.gov/div898/handbook/pmc/section3/pmc324.htm
- Code: SciPy stats https://docs.scipy.org/doc/scipy/reference/stats.html ; Python `statistics` https://docs.python.org/3/library/statistics.html ; PostgreSQL aggregates https://www.postgresql.org/docs/current/functions-aggregate.html ; scikit-learn metrics, including Cohen's kappa https://scikit-learn.org/stable/modules/model_evaluation.html

**Drills**

```python
# Drill M5-1: how sure is "84 % pass rate" on 50 test cases?
import math
import numpy as np
passed, n, z = 42, 50, 1.96
p = passed / n
center = (p + z**2 / (2 * n)) / (1 + z**2 / n)
half = z * math.sqrt(p * (1 - p) / n + z**2 / (4 * n**2)) / (1 + z**2 / n)
print(round(p, 2), (round(center - half, 3), round(center + half, 3)))   # Wilson 95 % interval
rng = np.random.default_rng(0)
results = np.array([1] * passed + [0] * (n - passed))
boot = [rng.choice(results, n).mean() for _ in range(10_000)]           # resample with replacement
print(np.round(np.percentile(boot, [2.5, 97.5]), 2))                    # bootstrap interval
```

**Output:**

```text
0.84 (0.715, 0.917)
[0.74 0.94]
```

Both intervals are about 20 points wide: 50 cases cannot tell 84 % apart from 75 % or 90 %. For pass/fail results Wilson is the standard choice (see the NIST link above); the bootstrap is for metrics that have no simple formula, such as F1 or nDCG.

```python
# Drill M5-2: is prompt B really better than prompt A? (two-proportion z-test)
import math
a_pass, a_n = 160, 200
b_pass, b_n = 176, 200
pa, pb = a_pass / a_n, b_pass / b_n
pooled = (a_pass + b_pass) / (a_n + b_n)
se = math.sqrt(pooled * (1 - pooled) * (1 / a_n + 1 / b_n))
z = (pb - pa) / se
p_value = 2 * (1 - 0.5 * (1 + math.erf(abs(z) / math.sqrt(2))))         # two-sided
print(round(z, 2), round(p_value, 4))
```

**Output:**

```text
2.18 0.0291
```

With 200 cases per prompt, the 8-point gain gives p ≈ 0.03, below 0.05. With only 50 cases per prompt, the same gain gives p ≈ 0.28, which is not significant. The size of the eval set matters as much as the size of the gain.

```python
# Drill M5-3: maximum likelihood = minimum log loss
import numpy as np
data = np.array([1, 0, 1, 1, 0, 1, 1, 1, 0, 1])                         # 7 successes out of 10
grid = np.linspace(0.01, 0.99, 99)
loglik = [np.sum(data * np.log(p) + (1 - data) * np.log(1 - p)) for p in grid]
print(round(grid[int(np.argmax(loglik))], 2))                            # best p is the sample mean
```

**Output:**

```text
0.7
```

**Self-check**
1. Latencies in ms: 120, 130, 125, 900, 128. What are the mean and the median? Which numbers belong on a latency dashboard?
2. 45 of 50 eval cases pass. What is the 95 % Wilson interval?
3. You test 20 prompt variants against a baseline at α = 0.05, and none is really better. How many "significant winners" do you expect? What does Bonferroni change?
4. Why is minimizing log loss the same as maximizing likelihood?
5. How many eval cases do you need to estimate a pass rate near 50 % within ±5 points at 95 % confidence?

> [!success]- Answers
> 1. Mean 280.6, median 128. One slow request drags the mean, so dashboards show p50 plus p95/p99, not the mean alone.
> 2. About (0.786, 0.957).
> 3. About 1 (20 × 0.05). Bonferroni tests each variant at 0.05 / 20 = 0.0025.
> 4. Log loss is the average negative log-likelihood, so the parameters that minimize one maximize the other (Drill M5-3).
> 5. $1.96^2 \times 0.25 / 0.05^2$ = 384.16, so 385 cases.

**Done when:** you report every metric with an interval, can run and explain a two-proportion test, avoid the classic p-value mistakes, and can bootstrap an interval for any metric.

## M6. Optimization

**Time:** T1 1 h, inside the AI plan (Phase 2) · T2 12 h · total 13 h

**Why it matters**
- Training a model is an optimization problem: find the weights that make the loss as small as possible.
- Learning rate, mini-batch size, Adam, warmup, weight decay and gradient clipping are knobs you will tune, and you must be able to explain them.

| Topic | Tier | Depth | Where it shows up in AI |
|---|---|---|---|
| Gradient descent and the learning rate | T1 | Explain | Every training loop |
| Loss functions: MSE, MAE, cross-entropy, hinge | T2 | Explain | Picking the right loss for the task |
| Stochastic and mini-batch gradient descent; epochs | T2 | Explain | Mini-batch size vs noise vs speed |
| Convex vs non-convex; local minima and saddle points | T2 | Explain | Why deep networks still train well |
| Momentum, RMSProp, Adam and AdamW | T2 | Explain | The default optimizers in PyTorch |
| Learning-rate schedules: warmup, step decay, cosine | T2 | Use | Fine-tuning recipes |
| Regularization: L2 / weight decay, L1, early stopping, dropout | T2 | Explain | Controlling overfitting |
| Gradient clipping | T2 | Use | Exploding gradients in deep and recurrent models |
| Constrained optimization and Lagrange multipliers (intuition) | T3 | Explain | SVMs; KL-penalized fine-tuning |
| Second-order methods (Newton) | T3 | Use | Why they are too expensive for big networks |

**Key formulas**

$$w_{t+1} = w_t - \eta\,\nabla L(w_t) \qquad \text{momentum: } v_{t+1} = \beta\,v_t + \nabla L(w_t),\quad w_{t+1} = w_t - \eta\,v_{t+1}$$

$$\text{Adam: } m_t = \beta_1 m_{t-1} + (1-\beta_1)\,g_t,\quad v_t = \beta_2 v_{t-1} + (1-\beta_2)\,g_t^2,\quad w_t = w_{t-1} - \eta\,\frac{m_t / (1-\beta_1^t)}{\sqrt{v_t / (1-\beta_2^t)} + \epsilon}$$

$$L_{\text{reg}}(w) = L(w) + \lambda \lVert w \rVert_2^2 \qquad \eta_t = \eta_{\min} + \tfrac{1}{2}(\eta_{\max} - \eta_{\min})\left(1 + \cos\frac{\pi t}{T}\right)$$

**Learn it from**
- Google Machine Learning Crash Course, gradient descent: https://developers.google.com/machine-learning/crash-course/linear-regression/gradient-descent
- 3Blue1Brown, Gradient descent (third-party): https://www.3blue1brown.com/lessons/gradient-descent/
- Dive into Deep Learning, *Optimization Algorithms* chapter (SGD, momentum, Adam, schedules): https://d2l.ai/chapter_optimization/index.html
- Stanford CS231n notes, optimization: https://cs231n.github.io/optimization-1/
- Mathematics for Machine Learning, chapter *Continuous Optimization*: https://mml-book.github.io/
- Papers: Adam https://arxiv.org/abs/1412.6980 ; AdamW (decoupled weight decay) https://arxiv.org/abs/1711.05101
- PyTorch `torch.optim` (optimizers and schedulers) https://docs.pytorch.org/docs/stable/optim.html ; `CosineAnnealingLR` https://docs.pytorch.org/docs/stable/generated/torch.optim.lr_scheduler.CosineAnnealingLR.html

**Drills**

```python
# Drill M6-1: the learning rate decides everything
def run(lr, steps=10, w=0.0):
    for _ in range(steps):
        w -= lr * 2 * (w - 3)              # gradient of (w - 3)**2, minimum at w = 3
    return round(w, 3)
for lr in (0.1, 0.5, 0.9, 1.0, 1.1):
    print(lr, run(lr))
```

**Output:**

```text
0.1 2.678
0.5 3.0
0.9 2.678
1.0 0.0
1.1 -15.575
```

0.1 creeps toward 3, 0.5 lands on it in one step, 0.9 overshoots back and forth but still converges, 1.0 bounces between 0 and 6 forever, and 1.1 diverges.

```python
# Drill M6-2: plain gradient descent vs Adam in a badly scaled valley
import numpy as np
def grad(w):                               # f(x, y) = x**2 + 100 * y**2, minimum at (0, 0)
    return np.array([2 * w[0], 200 * w[1]])
w = np.array([5.0, 1.0])
for _ in range(100):
    w = w - 0.009 * grad(w)                # lr must stay below 0.01 or y explodes
print(np.round(w, 4))                      # y is solved, x is still far away
w, m, v = np.array([5.0, 1.0]), np.zeros(2), np.zeros(2)
b1, b2, lr, eps = 0.9, 0.999, 0.1, 1e-8
for t in range(1, 101):
    g = grad(w)
    m = b1 * m + (1 - b1) * g
    v = b2 * v + (1 - b2) * g ** 2
    w = w - lr * (m / (1 - b1 ** t)) / (np.sqrt(v / (1 - b2 ** t)) + eps)
print(np.round(w, 4))                      # Adam: both coordinates near 0
```

**Output:**

```text
[0.8131 0.    ]
[-0.039   0.0029]
```

**Self-check**
1. Training loss keeps falling while validation loss starts rising. What is happening? Name two fixes.
2. Why does Adam divide by $\sqrt{\hat{v}_t}$?
3. With a cosine schedule from $10^{-3}$ down to 0 over 1,000 steps, what is the learning rate at step 500?
4. For $f(w) = w^2$, which learning rates make plain gradient descent converge?
5. What does weight decay push the weights toward, and why does that help?

> [!success]- Answers
> 1. Overfitting. Fixes: early stopping, more or cleaner data, stronger regularization (weight decay, dropout), a smaller model.
> 2. It scales each weight's step by the size of its recent gradients, so steep directions take small steps and flat directions take larger ones (Drill M6-2).
> 3. 0.0005, half of the starting rate.
> 4. $0 < \eta < 1$. Each step multiplies $w$ by $(1 - 2\eta)$, and that factor must stay between −1 and 1. At $\eta = 1$ it bounces forever, as in Drill M6-1.
> 5. Toward zero. Smaller weights give a smoother, simpler function that usually generalizes better.

**Done when:** you can implement gradient descent and Adam in NumPy, read a loss curve (learning rate too high, overfitting, plateau) and justify an optimizer and schedule.

## M7. Information theory

**Time:** T2 7 h. There is no T1 part: the AI plan only previews this module.

**Why it matters**
- Cross-entropy is the training loss of every classifier and every language model.
- Perplexity, the classic language-model metric, is the exponential of the cross-entropy.
- KL divergence shows up in distillation, in the penalty that keeps a fine-tuned model close to its base model, in VAEs and in drift detection.

| Topic | Tier | Depth | Where it shows up in AI |
|---|---|---|---|
| Information (surprisal): $-\log p$ | T2 | Explain | Rare tokens carry more information |
| Entropy; bits vs nats | T2 | Explain | Uncertainty of a prediction; decision-tree splits |
| Cross-entropy | T2 | Derive | Training loss of classifiers and language models |
| KL divergence (not symmetric) | T2 | Explain | Distillation, KL penalties in fine-tuning, VAEs |
| Perplexity | T2 | Explain | Language-model evaluation |
| Jensen–Shannon divergence | T2 | Use | Drift between two distributions |
| Mutual information | T2 | Use | Feature selection; information gain in trees |
| Compression and tokenization (BPE) intuition | T2 | Use | Why tokens are not words; cost per character |

**Key formulas**

$$H(p) = -\sum_x p(x) \log p(x) \qquad H(p, q) = -\sum_x p(x) \log q(x) = H(p) + D_{\mathrm{KL}}(p \,\|\, q)$$

$$D_{\mathrm{KL}}(p \,\|\, q) = \sum_x p(x) \log \frac{p(x)}{q(x)} \ge 0 \qquad \text{PPL} = \exp\!\left( -\frac{1}{N} \sum_{i=1}^{N} \log p(t_i \mid t_{<i}) \right)$$

**Learn it from**
- Dive into Deep Learning, *Information Theory* appendix: https://d2l.ai/chapter_appendix-mathematics-for-deep-learning/information-theory.html
- Information Theory, Inference, and Learning Algorithms (MacKay; free PDF): https://inference.org.uk/itila/book.html
- Hugging Face, Perplexity of fixed-length models: https://huggingface.co/docs/transformers/perplexity
- Hugging Face LLM course, Byte-Pair Encoding tokenization: https://huggingface.co/learn/llm-course/chapter6/5
- SciPy `jensenshannon`: https://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.distance.jensenshannon.html
- Deep Learning (Goodfellow, Bengio, Courville; free online), Part I on applied math: https://www.deeplearningbook.org/

**Drill**

```python
# Drill M7-1: entropy, cross-entropy, KL and perplexity
import numpy as np
p = np.array([0.7, 0.2, 0.1])                 # true distribution
q = np.array([0.5, 0.3, 0.2])                 # the model's distribution
H = -np.sum(p * np.log2(p))                   # entropy (bits)
CE = -np.sum(p * np.log2(q))                  # cross-entropy (bits)
KL = np.sum(p * np.log2(p / q))               # KL divergence (bits)
print(round(H, 3), round(CE, 3), round(KL, 3), round(CE - H, 3))   # CE = H + KL
token_probs = np.array([0.5, 0.25, 0.8, 0.1]) # probability given to each actual next token
print(round(np.exp(-np.mean(np.log(token_probs))), 2))             # perplexity
```

**Output:**

```text
1.157 1.28 0.123 0.123
3.16
```

**Self-check**
1. What is the entropy of a fair 8-sided die, in bits?
2. A model gives probability 0.25 to every correct next token. What is its perplexity?
3. Is $D_{\mathrm{KL}}(p \,\|\, q)$ equal to $D_{\mathrm{KL}}(q \,\|\, p)$?
4. What is the cross-entropy (in nats) when the model gives the true class a probability of 0.9? And 0.1?
5. Why can't cross-entropy be lower than entropy?

> [!success]- Answers
> 1. 3 bits ($\log_2 8$).
> 2. 4: the model is as unsure as a fair choice among 4 tokens.
> 3. No. KL is not symmetric, so the order of the two distributions matters.
> 4. $-\ln 0.9 \approx$ 0.105; $-\ln 0.1 \approx$ 2.303. Confident wrong answers are punished hard.
> 5. $H(p, q) = H(p) + D_{\mathrm{KL}}(p \,\|\, q)$, and KL is never negative.

**Done when:** you can compute entropy, cross-entropy and KL for small distributions by hand, explain perplexity to a non-ML engineer, and say why minimizing cross-entropy trains a language model.

## M8. Numerical computing and precision

**Time:** T1 2 h, inside the AI plan (Phase 5) · T2 6 h · total 8 h

**Why it matters**
- Computers don't do exact real-number math. Overflow in softmax, underflow in probabilities and lost precision in float16 cause real training and inference bugs.
- Model memory and cost follow bytes per parameter: fp32, fp16/bf16, int8, int4.

| Topic | Tier | Depth | Where it shows up in AI |
|---|---|---|---|
| Bytes per parameter → memory | T1 | Explain | Will this model fit on my GPU? |
| fp32, fp16, bf16, int8, int4: range vs precision vs memory | T1 | Explain | Mixed-precision training, quantized inference |
| Floating point basics (sign, exponent, mantissa); machine epsilon | T2 | Explain | Why `0.1 + 0.2 == 0.3` is False |
| Overflow, underflow; log-sum-exp; stable softmax | T2 | Explain | Softmax and cross-entropy implementations |
| Catastrophic cancellation; comparing with a tolerance | T2 | Use | Variance computations, float equality bugs |
| Gradient checking with finite differences | T2 | Use | Debugging custom layers (see Drill M3-1) |
| Condition number (intuition) | T2 | Use | Unstable least squares; why features get scaled |
| Quantization: scale, zero point, rounding error | T2 | Explain | int8 and int4 inference |
| Loss scaling for fp16 training | T2 | Use | Avoiding fp16 underflow |

**Key formulas**

$$\text{softmax}(x)_i = \frac{e^{x_i - m}}{\sum_j e^{x_j - m}},\ \ m = \max_j x_j \qquad \log \sum_j e^{x_j} = m + \log \sum_j e^{x_j - m}$$

$$\text{memory}_{\text{weights}} \approx \text{parameters} \times \text{bytes per parameter} \qquad q = \text{round}\!\left(\frac{x}{s}\right),\ \ \hat{x} = s\,q \ \ \text{(symmetric int8, } s = \max|x| / 127\text{)}$$

**Learn it from**
- Python tutorial, Floating-Point Arithmetic: Issues and Limitations: https://docs.python.org/3/tutorial/floatingpoint.html
- What Every Computer Scientist Should Know About Floating-Point Arithmetic (Goldberg; Oracle docs): https://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html
- NumPy `finfo` (the limits of each float type): https://numpy.org/doc/stable/reference/generated/numpy.finfo.html
- PyTorch Automatic Mixed Precision (autocast; gradient scaling against fp16 underflow): https://docs.pytorch.org/docs/stable/amp.html
- Google Cloud TPU docs, bfloat16 (same dynamic range as float32 at half the memory): https://cloud.google.com/tpu/docs/bfloat16
- Hugging Face quantization: overview https://huggingface.co/docs/transformers/en/quantization/overview ; concept guide https://huggingface.co/docs/transformers/quantization/concept_guide
- Transformer Math 101 (EleutherAI blog; third-party): bytes per parameter and training compute https://blog.eleuther.ai/transformer-math/

**Drills**

```python
# Drill M8-1: numbers that break, and how to fix them
import numpy as np
x = np.array([1000.0, 1001.0, 1002.0])
with np.errstate(over="ignore", invalid="ignore"):
    naive = np.exp(x) / np.exp(x).sum()               # overflow: inf / inf
    print(naive, np.float16(70000.0))                 # 70,000 is beyond fp16's range
stable = np.exp(x - x.max()) / np.exp(x - x.max()).sum()
print(np.round(stable, 4))                            # subtract the max first
print(0.1 + 0.2 == 0.3, abs((0.1 + 0.2) - 0.3) < 1e-9)   # compare floats with a tolerance
print(int(np.finfo(np.float16).max), np.finfo(np.float32).max)      # largest values
print(float(np.finfo(np.float16).eps), np.finfo(np.float32).eps)    # gap between 1 and the next number
```

**Output:**

```text
[nan nan nan] inf
[0.09   0.2447 0.6652]
False True
65504 3.4028235e+38
0.0009765625 1.1920929e-07
```

```python
# Drill M8-2: quantize weights to int8, measure the error, size the memory
import numpy as np
w = np.array([-0.82, -0.31, 0.0, 0.05, 0.47, 1.20])
scale = np.abs(w).max() / 127                         # symmetric int8 quantization
q = np.round(w / scale).astype(np.int8)
w_back = q.astype(np.float32) * scale
print(q, round(float(np.abs(w - w_back).max()), 4))   # the int8 codes and the worst error
for billions in (7, 13, 70):                          # weights only, 1 GB = 10**9 bytes
    print(billions, "B params:", [billions * b for b in (4, 2, 1, 0.5)], "GB at fp32 / bf16 / int8 / int4")
```

**Output:**

```text
[-87 -33   0   5  50 127] 0.0028
7 B params: [28, 14, 7, 3.5] GB at fp32 / bf16 / int8 / int4
13 B params: [52, 26, 13, 6.5] GB at fp32 / bf16 / int8 / int4
70 B params: [280, 140, 70, 35.0] GB at fp32 / bf16 / int8 / int4
```

**Self-check**
1. Why do frameworks compute cross-entropy from logits (raw scores) instead of from softmax outputs?
2. How much memory do the weights of a 13B-parameter model need in bf16? In int8? Does the bf16 version fit on a 24 GB GPU?
3. What is the largest fp16 number? Why is bf16 popular for training?
4. Why should you never compare floats with `==`?
5. Why does mixed-precision training in fp16 scale the loss?

> [!success]- Answers
> 1. One fused log-sum-exp step is numerically stable and never takes the log of 0.
> 2. 26 GB in bf16 and 13 GB in int8 (weights only; activations and the KV cache come on top). bf16 does not fit; int8 does.
> 3. 65,504 (Drill M8-1). bf16 keeps float32's dynamic range at half the memory, so values that overflow fp16 still fit.
> 4. Rounding error: `0.1 + 0.2` is not exactly `0.3`. Compare with a tolerance (`math.isclose`, `np.allclose`).
> 5. Small gradients underflow to zero in fp16 and their updates are lost. Scaling the loss up keeps them representable.

**Done when:** you can size a model's memory at any precision, explain the fp16 vs bf16 vs int8 trade-offs, and write a stable softmax and log-sum-exp.

## M9. ML math: models and evaluation

**Time:** T1 3 h, inside the AI plan (Phase 2) · T2 18 h · total 21 h

**Why it matters**
- Classic models are where linear algebra, calculus, probability and optimization meet in small, readable formulas.
- Metrics decide what ships. You must compute them, choose them and explain their trade-offs.

| Topic | Tier | Depth | Where it shows up in AI |
|---|---|---|---|
| Confusion matrix, precision, recall, F1, thresholds | T1 | Explain | Every classifier, guardrail and alert |
| ROC-AUC and PR-AUC | T1 | Explain | Imbalanced problems; comparing models |
| Linear regression: model, MSE, closed form, gradient | T2 | Derive | Baselines, forecasting |
| Logistic regression: sigmoid, log loss, gradient | T2 | Derive | Classifiers; classification heads on top of LLM embeddings |
| Bias–variance trade-off; underfitting and overfitting | T2 | Explain | Model choice |
| Train/validation/test splits; cross-validation; leakage | T2 | Explain | Trustworthy evaluation |
| Ridge (L2) and lasso (L1) | T2 | Explain | Generalization, feature selection |
| k-NN, distance metrics, curse of dimensionality | T2 | Explain | Intuition for vector search |
| Decision trees (entropy, Gini, information gain) and ensembles | T2 | Explain | Tabular ML (random forests, gradient boosting) |
| k-means objective; clustering | T2 | Explain | Grouping logs, documents or embeddings |
| Naive Bayes | T2 | Explain | Text-classification baselines |
| Calibration and log loss | T2 | Explain | When a score must mean a real probability |
| Regression metrics: MAE, RMSE, $R^2$, MAPE | T2 | Explain | Forecasts, capacity planning |

**Key formulas**

$$\text{MSE}(w) = \frac{1}{n}\lVert Xw - y \rVert^2 \qquad \nabla_w \text{MSE} = \frac{2}{n} X^\top (Xw - y)$$

$$\hat{p} = \sigma(Xw) \qquad \text{LogLoss} = -\frac{1}{n}\sum_i \bigl[y_i \log \hat{p}_i + (1 - y_i) \log(1 - \hat{p}_i)\bigr] \qquad \nabla_w \text{LogLoss} = \frac{1}{n} X^\top (\hat{p} - y)$$

$$\text{Precision} = \frac{TP}{TP + FP} \qquad \text{Recall} = \frac{TP}{TP + FN} \qquad F_1 = \frac{2PR}{P + R}$$

$$\text{Gini} = 1 - \sum_k p_k^2 \qquad R^2 = 1 - \frac{\sum_i (y_i - \hat{y}_i)^2}{\sum_i (y_i - \bar{y})^2} \qquad \mathbb{E}\bigl[(y - \hat{f})^2\bigr] = \text{Bias}^2 + \text{Variance} + \sigma^2$$

**Learn it from**
- Google Machine Learning Crash Course: linear regression https://developers.google.com/machine-learning/crash-course/linear-regression ; logistic regression https://developers.google.com/machine-learning/crash-course/logistic-regression ; precision and recall https://developers.google.com/machine-learning/crash-course/classification/accuracy-precision-recall ; ROC and AUC https://developers.google.com/machine-learning/crash-course/classification/roc-and-auc ; overfitting https://developers.google.com/machine-learning/crash-course/overfitting
- An Introduction to Statistical Learning (James, Witten, Hastie, Tibshirani, Taylor; free): https://www.statlearning.com/
- Stanford CS229 lecture notes (Ma and Ng; derivations of linear and logistic regression): https://cs229.stanford.edu/main_notes.pdf
- Mathematics for Machine Learning, chapters *Linear Regression*, *Dimensionality Reduction with PCA*, *Density Estimation with Gaussian Mixture Models* and *Classification with Support Vector Machines*: https://mml-book.github.io/
- scikit-learn, Metrics and scoring: https://scikit-learn.org/stable/modules/model_evaluation.html
- Deeper: Probabilistic Machine Learning: An Introduction (Murphy; free) https://probml.github.io/pml-book/book1.html ; T3: The Elements of Statistical Learning (Hastie, Tibshirani, Friedman; free) https://hastie.su.domains/ElemStatLearn/

**Drills**

```python
# Drill M9-1: logistic regression from scratch (gradient = X^T (p - y) / n)
import numpy as np
X = np.array([[1, 0.5], [1, 1.5], [1, 2.0], [1, 3.0], [1, 3.5], [1, 4.5]])   # first column = intercept
y = np.array([0, 0, 1, 0, 1, 1])                       # not perfectly separable
w = np.zeros(2)
for _ in range(5000):
    p = 1 / (1 + np.exp(-X @ w))
    w -= 0.5 * X.T @ (p - y) / len(y)
p = 1 / (1 + np.exp(-X @ w))
print(np.round(w, 3), np.round(p, 2), round(((p > 0.5) == y).mean(), 3))
```

**Output:**

```text
[-3.378  1.351] [0.06 0.21 0.34 0.66 0.79 0.94] 0.667
```

Accuracy is not 1.0 because the data is not separable: the point at 2.0 is labeled 1 and the point at 3.0 is labeled 0, so no single threshold gets both right. Logistic regression finds the best probabilities, not a perfect split.

```python
# Drill M9-2: moving the threshold trades precision for recall
import numpy as np
scores = np.array([0.95, 0.9, 0.8, 0.7, 0.65, 0.6, 0.4, 0.3, 0.2, 0.1])
labels = np.array([1,    1,   0,   1,   1,    0,   1,   0,   0,   0])
for t in (0.75, 0.5, 0.25):
    pred = scores >= t
    tp = np.sum(pred & (labels == 1))
    fp = np.sum(pred & (labels == 0))
    fn = np.sum(~pred & (labels == 1))
    print(t, "precision", round(tp / (tp + fp), 2), "recall", round(tp / (tp + fn), 2))
pos, neg = scores[labels == 1], scores[labels == 0]
auc = np.mean([(a > b) + 0.5 * (a == b) for a in pos for b in neg])   # P(positive outranks negative)
print("ROC-AUC", round(auc, 3))
```

**Output:**

```text
0.75 precision 0.67 recall 0.4
0.5 precision 0.67 recall 0.8
0.25 precision 0.62 recall 1.0
ROC-AUC 0.84
```

**Self-check**
1. Why is accuracy misleading when only 1 % of cases are positive?
2. A tree node holds 8 positives and 2 negatives. What are its Gini impurity and entropy?
3. Training error is 2 % and validation error is 25 %. Bias problem or variance problem? What do you try first?
4. In the logistic-regression gradient $X^\top(\hat{p} - y)/n$, what is $(\hat{p} - y)$ in plain words?
5. What does $R^2 = 0$ mean?

> [!success]- Answers
> 1. A model that always answers "negative" scores 99 % accuracy and catches nothing. Use precision, recall, F1 or PR-AUC.
> 2. Gini $1 - (0.8^2 + 0.2^2)$ = 0.32; entropy ≈ 0.722 bits.
> 3. Variance (overfitting). Try more data, regularization, a simpler model or early stopping.
> 4. The prediction error of each example: how far the predicted probability is from the true label.
> 5. The model is no better than always predicting the mean.

**Done when:** you can derive the gradients of linear and logistic regression, implement both in NumPy, compute every classification and regression metric by hand on a small table, and explain bias–variance with an example.

## M10. Deep learning math

**Time:** T2 28 h. There is no T1 part: the AI plan only previews this module.

**Why it matters**
- A neural network is matrix multiplications and simple nonlinear functions, trained with the chain rule.
- Every LLM is a transformer, and the core of a transformer is attention: a softmax over scaled dot products. With this math you can reason about context length, memory, speed, fine-tuning and quantization instead of guessing.

| Topic | Tier | Depth | Where it shows up in AI |
|---|---|---|---|
| Neuron = dot product + bias + activation; an MLP is matrix products | T2 | Explain | Every network |
| Activations (ReLU, GELU, sigmoid, tanh, softmax) and their derivatives | T2 | Explain | Choosing activations; gradient flow |
| Forward and backward pass; backprop with vectors and matrices | T2 | Derive | Autograd; debugging gradients |
| Initialization (Xavier/Glorot, He) and keeping the variance stable | T2 | Explain | Training that starts at all |
| Vanishing and exploding gradients; residual connections | T2 | Explain | Why very deep networks train |
| Normalization: layer norm, RMSNorm, batch norm | T2 | Explain | Transformers use layer norm or RMSNorm |
| Dropout | T2 | Use | Regularization |
| Convolutions: kernel, stride, padding, output size | T2 | Explain | Vision models; 1-D signals and audio |
| Embeddings as lookup tables (one-hot × matrix) | T2 | Explain | Tokens → vectors; vector databases |
| Scaled dot-product attention, causal mask, multi-head attention | T2 | Derive | Every transformer |
| Position encodings (sinusoidal, rotary/RoPE) | T2 | Use | How models handle word order and context length |
| Counting parameters, FLOPs and KV-cache memory | T2 | Explain | GPU sizing, cost, latency |
| LoRA (low-rank adaptation) and quantization | T2 | Explain | Cheap fine-tuning and inference |
| Scaling laws (intuition) | T3 | Use | Model size vs training-data trade-offs |

**Key formulas**

$$h = \phi(Wx + b) \qquad \text{Attention}(Q, K, V) = \text{softmax}\!\left( \frac{Q K^\top}{\sqrt{d_k}} \right) V$$

$$\text{LayerNorm}(x) = \gamma\,\frac{x - \mu}{\sqrt{\sigma^2 + \epsilon}} + \beta \qquad \text{conv output size} = \left\lfloor \frac{i + 2p - k}{s} \right\rfloor + 1$$

$$\text{Xavier: } \mathrm{Var}(w) = \frac{2}{n_{\text{in}} + n_{\text{out}}} \qquad \text{He: } \mathrm{Var}(w) = \frac{2}{n_{\text{in}}} \qquad \text{LoRA: } W' = W + BA,\ \ B \in \mathbb{R}^{d \times r},\ A \in \mathbb{R}^{r \times k}$$

$$\text{training compute} \approx 6PD \ \ (P \text{ parameters}, D \text{ training tokens}) \qquad \text{KV cache} \approx 2 \times \text{layers} \times d_{\text{model}} \times \text{tokens} \times \text{bytes per value}$$

(The KV-cache estimate follows from the attention formula: every layer keeps one key and one value vector per token. It is for standard multi-head attention and one sequence.)

**Learn it from**
- 3Blue1Brown deep learning lessons (third-party): neural networks https://www.3blue1brown.com/lessons/neural-networks/ ; backpropagation https://www.3blue1brown.com/lessons/backpropagation-calculus/ ; transformers https://www.3blue1brown.com/lessons/gpt/ ; attention https://www.3blue1brown.com/lessons/attention/
- Karpathy, Neural Networks: Zero to Hero (third-party; builds backprop and a small GPT from scratch): https://karpathy.ai/zero-to-hero.html
- Dive into Deep Learning (free): numerical stability and initialization https://d2l.ai/chapter_multilayer-perceptrons/numerical-stability-and-init.html ; padding and stride https://d2l.ai/chapter_convolutional-neural-networks/padding-and-strides.html ; batch and layer normalization https://d2l.ai/chapter_convolutional-modern/batch-norm.html ; attention and transformers https://d2l.ai/chapter_attention-mechanisms-and-transformers/index.html
- Stanford CS231n notes: backpropagation https://cs231n.github.io/optimization-2/ ; convolutional networks https://cs231n.github.io/convolutional-networks/
- Deep Learning (Goodfellow, Bengio, Courville; free online): https://www.deeplearningbook.org/
- The Matrix Calculus You Need for Deep Learning: https://explained.ai/matrix-calculus/ ; PyTorch, A Gentle Introduction to torch.autograd: https://docs.pytorch.org/tutorials/beginner/blitz/autograd_tutorial.html
- Papers (read the math sections): Attention Is All You Need https://arxiv.org/abs/1706.03762 ; Glorot & Bengio, Xavier initialization https://proceedings.mlr.press/v9/glorot10a.html ; He et al., He initialization https://arxiv.org/abs/1502.01852 ; Layer Normalization https://arxiv.org/abs/1607.06450 ; ResNet https://arxiv.org/abs/1512.03385 ; RoFormer (RoPE) https://arxiv.org/abs/2104.09864 ; LoRA https://arxiv.org/abs/2106.09685 ; A guide to convolution arithmetic https://arxiv.org/abs/1603.07285
- Sizing: Transformer Math 101 (EleutherAI; third-party) https://blog.eleuther.ai/transformer-math/ ; Hugging Face GPT-2 configuration https://huggingface.co/docs/transformers/en/model_doc/gpt2 ; Hugging Face cache strategies (KV cache) https://huggingface.co/docs/transformers/en/kv_cache
- T3: Scaling Laws for Neural Language Models https://arxiv.org/abs/2001.08361 ; Training Compute-Optimal Large Language Models https://arxiv.org/abs/2203.15556 (its rule: when model size doubles, training tokens should double too)

**Drills**

```python
# Drill M10-1: scaled dot-product attention with a causal mask
import numpy as np
np.set_printoptions(precision=3, suppress=True)
Q = np.array([[1.0, 0.0], [0.0, 1.0], [1.0, 1.0]])       # 3 tokens, d_k = 2
K = np.array([[1.0, 0.0], [0.0, 1.0], [1.0, 1.0]])
V = np.array([[1.0, 0.0], [0.0, 2.0], [3.0, 3.0]])
scores = Q @ K.T / np.sqrt(K.shape[1])                   # how well each query matches each key
scores[np.triu_indices(3, k=1)] = -np.inf                # causal mask: no peeking at later tokens
weights = np.exp(scores - scores.max(axis=1, keepdims=True))
weights /= weights.sum(axis=1, keepdims=True)            # softmax per row
print(weights)                                           # every row sums to 1
print(weights @ V)                                       # each output is a weighted mix of the values
```

**Output:**

```text
[[1.    0.    0.   ]
 [0.33  0.67  0.   ]
 [0.248 0.248 0.503]]
[[1.    0.   ]
 [0.33  1.34 ]
 [1.759 2.007]]
```

```python
# Drill M10-2: count parameters like an engineer
d, layers, vocab, ctx = 768, 12, 50257, 1024             # GPT-2 defaults in Hugging Face's config
attn = 4 * d * d + 4 * d                                 # Q, K, V and output projections + biases
mlp = 2 * d * (4 * d) + 4 * d + d                        # two linear layers (d -> 4d -> d) + biases
norms = 2 * 2 * d                                        # two layer norms (scale + shift)
per_layer = attn + mlp + norms
total = layers * per_layer + vocab * d + ctx * d + 2 * d # + token and position embeddings + final norm
print(per_layer, round(total / 1e6, 1), "M parameters")
r = 8                                                    # LoRA rank on one 768 x 768 matrix
print(d * d, 2 * d * r, f"{2 * d * r / (d * d):.1%}")
i, k, p, s = 224, 7, 3, 2                                # conv: input, kernel, padding, stride
print((i + 2 * p - k) // s + 1)                          # output width
```

**Output:**

```text
7087872 124.4 M parameters
589824 12288 2.1%
112
```

```python
# Drill M10-3: why initialization matters (20 ReLU layers)
import numpy as np
rng = np.random.default_rng(0)
x0 = rng.standard_normal((1000, 512))
for name, std in (("too small (0.01)", 0.01), ("He, sqrt(2/n)", np.sqrt(2 / 512))):
    x = x0
    for _ in range(20):
        W = rng.standard_normal((512, 512)) * std
        x = np.maximum(0, x @ W)                         # linear layer + ReLU
    print(name, f"{x.std():.1e}")                        # vanishes vs stays usable
```

**Output:**

```text
too small (0.01) 8.8e-17
He, sqrt(2/n) 6.3e-01
```

(The last digits of Drill M10-3 can vary slightly between NumPy versions; the gap between the two lines will not.)

**Self-check**
1. Why divide $QK^\top$ by $\sqrt{d_k}$? What is the divisor when $d_k = 64$?
2. Input 32 × 32, kernel 3, padding 1. What is the output size with stride 1? With stride 2?
3. With $d_{\text{model}} = 4096$, how many weights are in the four attention projection matrices of one layer (no biases)?
4. LoRA with rank 16 on one $4096 \times 4096$ matrix: how many trainable numbers, and what share of the full matrix?
5. Using $C \approx 6PD$, how much compute does training a 1B-parameter model on 20B tokens take?
6. Why do residual connections help the gradients?

> [!success]- Answers
> 1. The variance of a dot product of random vectors grows with $d_k$. Dividing by $\sqrt{d_k}$ keeps the scores in a range where softmax doesn't saturate. For $d_k = 64$ the divisor is 8.
> 2. 32 with stride 1; 16 with stride 2.
> 3. $4 \times 4096^2$ = 67,108,864.
> 4. $2 \times 4096 \times 16$ = 131,072 numbers, 0.78 % of 16,777,216.
> 5. $6 \times 10^9 \times 2 \times 10^{10}$ = 1.2 × 10²⁰ FLOPs.
> 6. $y = x + f(x)$ has the derivative $1 + f'(x)$. The "+1" path lets gradients reach early layers even when $f'$ is tiny.

**Done when:** you can implement an MLP forward and backward pass in NumPy, write attention from scratch, count a transformer's parameters, memory and FLOPs, and explain LoRA and quantization with numbers.

## M11. LLM, RAG and agent math

**Time:** T1 7 h, inside the AI plan (Phases 3–4) · T2 4 h · total 11 h

**Why it matters**
- AI-engineering decisions are numeric: how many tokens, which top-k, what temperature, how much it costs, how reliable the agent is.
- Retrieval quality is measurable. Without metrics, RAG tuning is guesswork.

| Topic | Tier | Depth | Where it shows up in AI |
|---|---|---|---|
| Tokens, context windows, cost per request | T1 | Explain | Budgets, limits, prompt design |
| Softmax with temperature; top-k and top-p (nucleus) sampling | T1 | Explain | Creativity vs determinism |
| Embeddings; cosine, dot product and L2 distance | T1 | Explain | Vector search (builds on M2) |
| Reciprocal rank fusion (RRF) | T1 | Use | Hybrid keyword + vector search |
| Retrieval metrics: precision@k, recall@k, MRR, nDCG | T1 | Explain | RAG evaluation |
| Chunking arithmetic (size, overlap, count) | T1 | Use | Index size and embedding cost |
| Agent reliability: compounding steps, retries, pass@k | T1 | Explain | Agent design |
| Eval statistics: intervals, kappa, judge agreement | T1 | Explain | Trustworthy evals (builds on M5) |
| Log-probabilities and perplexity of outputs | T2 | Use | Confidence signals |
| TF-IDF and BM25 | T2 | Explain | Keyword and hybrid search |
| Exact vs approximate nearest neighbors (HNSW); recall vs latency | T2 | Explain | Tuning a vector database |

**Key formulas**

$$p_i = \frac{e^{z_i / T}}{\sum_j e^{z_j / T}} \qquad \text{RRF}(d) = \sum_{r} \frac{1}{k + \text{rank}_r(d)} \qquad \text{MRR} = \frac{1}{\lvert Q \rvert} \sum_{q} \frac{1}{\text{rank}_q}$$

$$\text{DCG@}k = \sum_{i=1}^{k} \frac{rel_i}{\log_2(i + 1)} \qquad \text{nDCG@}k = \frac{\text{DCG@}k}{\text{IDCG@}k} \qquad \text{chunks} = \left\lceil \frac{L - o}{s - o} \right\rceil \ \ (\text{length } L > \text{chunk size } s,\ \text{overlap } o)$$

$$\text{BM25}(q, d) = \sum_{t \in q} \log\frac{N}{df_t} \cdot \frac{(k_1 + 1)\, tf_{t,d}}{k_1\left((1 - b) + b\,\frac{L_d}{L_{\text{ave}}}\right) + tf_{t,d}}$$

(This DCG uses linear gains, like scikit-learn's `ndcg_score`. Some texts use the gain $2^{rel} - 1$; with 0/1 relevance both give the same result.)

**Learn it from**
- Introduction to Information Retrieval (Manning, Raghavan, Schütze; free online): https://nlp.stanford.edu/IR-book/ ; evaluation of ranked results https://nlp.stanford.edu/IR-book/html/htmledition/evaluation-of-ranked-retrieval-results-1.html ; BM25 http://www-nlp.stanford.edu/IR-book/html/htmledition/okapi-bm25-a-non-binary-model-1.html
- Azure AI Search, hybrid search ranking with RRF: https://learn.microsoft.com/en-us/azure/search/hybrid-search-ranking
- Hugging Face: How to generate text (greedy, top-k, top-p, temperature) https://huggingface.co/blog/how-to-generate ; perplexity https://huggingface.co/docs/transformers/perplexity
- Papers: The Curious Case of Neural Text Degeneration (top-p sampling) https://arxiv.org/abs/1904.09751 ; HNSW https://arxiv.org/abs/1603.09320
- Google MLCC, Embeddings: https://developers.google.com/machine-learning/crash-course/embeddings
- scikit-learn `ndcg_score`: https://scikit-learn.org/stable/modules/generated/sklearn.metrics.ndcg_score.html ; TorchMetrics, retrieval MRR: https://lightning.ai/docs/torchmetrics/stable/retrieval/mrr.html

**Drills**

```python
# Drill M11-1: score a retriever for one query (MRR, recall@3, nDCG@5)
import numpy as np
relevance = [0, 2, 0, 1, 0]                   # graded relevance of results 1..5
dcg = sum(rel / np.log2(i + 2) for i, rel in enumerate(relevance))
idcg = sum(rel / np.log2(i + 2) for i, rel in enumerate(sorted(relevance, reverse=True)))
first_hit = next(i for i, rel in enumerate(relevance) if rel > 0) + 1
print("reciprocal rank:", round(1 / first_hit, 3))
print("recall@3:", sum(r > 0 for r in relevance[:3]), "of", sum(r > 0 for r in relevance))
print("nDCG@5:", round(dcg / idcg, 3))
```

**Output:**

```text
reciprocal rank: 0.5
recall@3: 1 of 2
nDCG@5: 0.643
```

```python
# Drill M11-2: temperature and top-p decide which tokens can be sampled
import numpy as np
logits = np.array([3.0, 2.0, 1.0, 0.5, -1.0])
for T in (0.7, 1.0, 1.5):
    p = np.exp(logits / T - np.max(logits / T))
    p /= p.sum()
    order = np.argsort(-p)
    keep = order[: np.searchsorted(np.cumsum(p[order]), 0.9) + 1]   # smallest set with >= 90 % mass
    print(T, np.round(p, 3), "top-p 0.9 keeps", len(keep), "tokens")
```

**Output:**

```text
0.7 [0.753 0.18  0.043 0.021 0.002] top-p 0.9 keeps 2 tokens
1.0 [0.624 0.229 0.084 0.051 0.011] top-p 0.9 keeps 3 tokens
1.5 [0.491 0.252 0.13  0.093 0.034] top-p 0.9 keeps 4 tokens
```

**Self-check**
1. A request uses 1,800 input tokens and 400 output tokens. At illustrative prices of USD 0.50 per million input tokens and USD 1.50 per million output tokens, what do 10,000 requests a day cost?
2. A 50,000-token document is split into 800-token chunks with 100 tokens of overlap. How many chunks?
3. What happens to sampling as the temperature approaches 0?
4. With RRF and k = 60, a document ranks 2nd in keyword search and 5th in vector search. What is its fused score?
5. An agent plans (90 % reliable) and then makes 5 tool calls (98 % reliable each). What is the end-to-end success rate if errors are independent?

> [!success]- Answers
> 1. (1,800 × 0.50 + 400 × 1.50) / 10⁶ = USD 0.0015 per request, so USD 15 per day.
> 2. ⌈(50,000 − 100) / (800 − 100)⌉ = 72.
> 3. It approaches greedy decoding: the top token gets almost all the probability.
> 4. 1/62 + 1/65 ≈ 0.03151.
> 5. 0.9 × 0.98⁵ ≈ 0.814. Every extra step lowers the ceiling, which is why agents need validation and retries (M4).

**Done when:** you can estimate tokens, cost and latency for a design, choose temperature, top-p and top-k with reasons, and evaluate a retriever with recall@k, MRR and nDCG, including an interval.

## M12. MLOps, reliability and automation math

**Time:** T1 10 h, inside the AI plan (Phases 1, 5 and 6) · T2 5 h · total 15 h

**Why it matters**
- An AI system in production is a service: latency percentiles, SLOs, error budgets, capacity and cost.
- Drift monitoring and alerting are statistics on a schedule. Retries and queues decide whether a traffic spike becomes an outage.

| Topic | Tier | Depth | Where it shows up in AI |
|---|---|---|---|
| Percentiles from histograms (p50, p95, p99) | T1 | Explain | Latency SLOs, dashboards |
| SLIs, SLOs, error budgets, burn rates | T1 | Explain | Alerting on what users actually feel |
| Availability in series and in parallel | T1 | Explain | Architecture choices, redundancy |
| Exponential backoff with jitter; retry amplification | T1 | Explain | Resilient automation and agents |
| Little's Law ($L = \lambda W$) | T1 | Explain | Concurrency, queue and worker sizing |
| Drift tests: KS test, chi-square, Jensen–Shannon | T1 | Use | Data and prediction drift |
| Control charts, z-scores, EWMA | T1 | Use | Anomaly alerts |
| Queueing: utilization $\rho = \lambda / \mu$; M/M/1 time in system $1/(\mu - \lambda)$ | T2 | Explain | Why latency explodes near full load |
| Capacity planning and cost models (GPU-hours, tokens per second) | T2 | Use | Budgets and scaling decisions |
| Forecasting basics: moving averages, exponential smoothing, seasonality | T2 | Use | Capacity plans and anomaly baselines |

**Key formulas**

$$\text{error budget} = (1 - \text{SLO}) \times \text{window} \qquad \text{burn rate} = \frac{\text{observed error rate}}{1 - \text{SLO}}$$

$$A_{\text{series}} = \prod_i A_i \qquad A_{\text{parallel}} = 1 - \prod_i (1 - A_i) \qquad L = \lambda W \qquad \rho = \frac{\lambda}{\mu} \qquad W_{\text{M/M/1}} = \frac{1}{\mu - \lambda}$$

$$\text{wait before retry } n = \text{random}\bigl(0,\ \min(\text{cap},\ \text{base} \times 2^n)\bigr) \qquad \text{worst-case load} = (\text{attempts per layer})^{\text{layers}}$$

**Learn it from**
- Google SRE book: Service Level Objectives https://sre.google/sre-book/service-level-objectives/ ; Addressing Cascading Failures (retries, backoff, jitter) https://sre.google/sre-book/addressing-cascading-failures/
- Google SRE Workbook: Implementing SLOs https://sre.google/workbook/implementing-slos/ ; Alerting on SLOs (burn rates) https://sre.google/workbook/alerting-on-slos/
- Prometheus, Histograms and summaries (percentiles from buckets): https://prometheus.io/docs/practices/histograms/
- Little's Law (INFORMS, PDF): https://www.informs.org/content/download/255808/2414681/file/little.pdf
- MIT 6.262 Discrete Stochastic Processes (Poisson processes, queues, Markov chains): https://ocw.mit.edu/courses/6-262-discrete-stochastic-processes-spring-2011/
- Azure Architecture Center, Retry pattern: https://learn.microsoft.com/en-us/azure/architecture/patterns/retry
- NIST/SEMATECH e-Handbook: KS test https://www.itl.nist.gov/div898/handbook/eda/section3/eda35g.htm ; EWMA control charts https://www.itl.nist.gov/div898/handbook/pmc/section3/pmc324.htm
- SciPy: `ks_2samp` https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ks_2samp.html ; `jensenshannon` https://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.distance.jensenshannon.html
- Forecasting: Principles and Practice, 3rd edition (Hyndman & Athanasopoulos; free online): https://otexts.com/fpp3/

**Drills**

```python
# Drill M12-1: why latency explodes near full load (M/M/1 queue + Little's Law)
mu = 10.0                                      # one worker serves 10 requests/s (100 ms each)
for lam in (5, 8, 9, 9.5, 9.9):                # arriving requests per second
    W = 1 / (mu - lam)                         # average time in the system, in seconds
    L = lam * W                                # Little's Law: requests in the system
    print(f"load {lam / mu:.0%}: time in system {W * 1000:.0f} ms, requests in system {L:.1f}")
```

**Output:**

```text
load 50%: time in system 200 ms, requests in system 1.0
load 80%: time in system 500 ms, requests in system 4.0
load 90%: time in system 1000 ms, requests in system 9.0
load 95%: time in system 2000 ms, requests in system 19.0
load 99%: time in system 10000 ms, requests in system 99.0
```

```python
# Drill M12-2: error budget, burn rate and availability
slo, requests, days = 0.995, 2_000_000, 28
print(round((1 - slo) * requests), "failed requests allowed in", days, "days")
burn = 0.03 / (1 - slo)                        # the current error rate is 3 %
print(round(burn, 1), "x burn rate:", round(days / burn, 2), "days until the budget is gone")
print(round(0.999 ** 3, 4), round(1 - (1 - 0.99) ** 2, 4))   # 3 services in series; 2 replicas in parallel
```

**Output:**

```text
10000 failed requests allowed in 28 days
6.0 x burn rate: 4.67 days until the budget is gone
0.997 0.9999
```

```python
# Drill M12-3: has the input mix drifted? (Jensen-Shannon divergence, in bits)
import numpy as np
baseline = np.array([0.50, 0.30, 0.15, 0.05])  # share of requests per category last month
current = np.array([0.35, 0.30, 0.20, 0.15])   # this week
m = (baseline + current) / 2
def kl(p, q):
    return np.sum(p * np.log2(p / q))
js = 0.5 * kl(baseline, m) + 0.5 * kl(current, m)
print(round(js, 4), round(np.sqrt(js), 4))     # divergence (0 = same, 1 = no overlap) and its square root
```

**Output:**

```text
0.0311 0.1762
```

(SciPy's `jensenshannon` returns the square root, the Jensen–Shannon *distance*, with natural logs by default; pass `base=2` to compare with the second number.)

**Self-check**
1. SLO of 99.95 % over 28 days: how many minutes of error budget?
2. A GPU worker serves 4 requests/s and 3.6 requests/s arrive. What is the utilization? What is the average time in the system (M/M/1)?
3. 200 requests/s arrive and each takes 0.25 s on average. How many are in flight at any moment?
4. Each of 4 layers makes up to 3 attempts (1 try + 2 retries). What is the worst-case load multiplication at the bottom layer?
5. Why add random jitter to exponential backoff?

> [!success]- Answers
> 1. 0.0005 × 28 × 24 × 60 = 20.16 minutes.
> 2. 90 %; 1 / (4 − 3.6) = 2.5 s.
> 3. 200 × 0.25 = 50 (Little's Law).
> 4. $3^4$ = 81 times. Retry at one layer only, and use retry budgets (SRE book, cascading failures).
> 5. Without jitter, clients that failed together retry together and hit the service in synchronized waves.

**Done when:** you can define an SLO with an error budget and burn-rate alerts, size workers with Little's Law and utilization, and run a drift check with a test or a divergence.

## T3. Optional research math (about 65 h)

Only for research-heavy roles or reading papers in depth. Start a block when you meet its topic in practice, not before.

| Block | What it covers | Start it when | Hours | Learn it from |
|---|---|---|---|---|
| R1 Reinforcement learning and preference tuning | MDPs, returns and discounting, Bellman equations, policy gradients, PPO, DPO | You work on RLHF-style tuning or agent training | 15 | Sutton & Barto (free); OpenAI Spinning Up (free); PPO and DPO papers |
| R2 Probabilistic and generative models | Latent variables, EM, Gaussian mixtures, variational inference and the ELBO, VAEs, diffusion models | You go beyond LLM APIs into generative modeling | 20 | Murphy, Probabilistic ML: Advanced Topics (free); Bishop, Pattern Recognition and Machine Learning (free); VAE and DDPM papers |
| R3 Deeper linear algebra and optimization | Proofs, convex optimization and duality, matrix calculus derivations, spectral methods | You implement new layers or optimizers | 20 | Linear Algebra Done Right (free, open access); Boyd & Vandenberghe, Convex Optimization (free PDF); MIT 18.065; The Matrix Cookbook |
| R4 Learning theory | Generalization, PAC learning, VC dimension, the bias–complexity trade-off | You read theory papers | 10 | Understanding Machine Learning (Shalev-Shwartz & Ben-David; free) |

Links: Sutton & Barto http://incompleteideas.net/book/the-book-2nd.html ; Spinning Up https://spinningup.openai.com/en/latest/ ; PPO https://arxiv.org/abs/1707.06347 ; DPO https://arxiv.org/abs/2305.18290 ; Murphy, book 2 https://probml.github.io/pml-book/book2.html ; Bishop https://www.microsoft.com/en-us/research/publication/pattern-recognition-machine-learning/ ; VAE https://arxiv.org/abs/1312.6114 ; DDPM https://arxiv.org/abs/2006.11239 ; Linear Algebra Done Right https://linear.axler.net/ ; Convex Optimization https://web.stanford.edu/~boyd/cvxbook/ ; MIT 18.065 https://ocw.mit.edu/courses/18-065-matrix-methods-in-data-analysis-signal-processing-and-machine-learning-spring-2018/ ; The Matrix Cookbook https://www.math.uwaterloo.ca/~hwolkowi/matrixcookbook.pdf ; Understanding Machine Learning https://www.cs.huji.ac.il/~shais/UnderstandingMachineLearning/

## 4. Formulas to know cold

The 25 formulas that come up most in interviews and daily work. Make one math card for each.

1. Log of a product: $\log \prod_i p_i = \sum_i \log p_i$ (M0)
2. De Morgan: $\neg(A \land B) = \neg A \lor \neg B$ (M1)
3. Cosine similarity: $\cos\theta = \frac{a \cdot b}{\lVert a \rVert\,\lVert b \rVert}$ (M2)
4. Shapes: $(m \times n)(n \times p) \rightarrow (m \times p)$ (M2)
5. Least squares: $\hat{w} = (X^\top X)^{-1} X^\top y$ (M2)
6. Chain rule: $\frac{d}{dx} f(g(x)) = f'(g(x))\,g'(x)$ (M3)
7. Sigmoid derivative: $\sigma'(x) = \sigma(x)\,(1 - \sigma(x))$ (M3)
8. Bayes: $P(A \mid B) = \frac{P(B \mid A)\,P(A)}{P(B)}$ (M4)
9. At least one success in $n$ independent tries: $1 - (1 - p)^n$ (M4)
10. Expected value: $\mathbb{E}[X] = \sum_x x\,P(x)$ (M4)
11. Poisson: $P(k) = \frac{\lambda^k e^{-\lambda}}{k!}$ (M4)
12. z-score: $z = \frac{x - \mu}{\sigma}$ (M5)
13. Interval for a mean: $\bar{x} \pm 1.96\,\frac{s}{\sqrt{n}}$ (M5)
14. Sample size for a proportion: $n \approx \frac{z^2 p(1-p)}{E^2}$ (M5)
15. Gradient descent: $w \leftarrow w - \eta\,\nabla L(w)$ (M6)
16. Cross-entropy and KL: $H(p, q) = H(p) + D_{\mathrm{KL}}(p \,\|\, q)$ (M7)
17. Perplexity: $\exp(\text{average negative log-likelihood per token})$ (M7)
18. Stable softmax: subtract $\max_j x_j$ before $e^x$ (M8)
19. Precision, recall, F1: $\frac{TP}{TP + FP}$, $\frac{TP}{TP + FN}$, $\frac{2PR}{P + R}$ (M9)
20. Log loss: $-\frac{1}{n}\sum_i \bigl[y_i \log \hat{p}_i + (1 - y_i) \log(1 - \hat{p}_i)\bigr]$ (M9)
21. Attention: $\text{softmax}(QK^\top / \sqrt{d_k})\,V$ (M10)
22. Training compute: $C \approx 6PD$ (M10)
23. Softmax with temperature: $p_i = \frac{e^{z_i / T}}{\sum_j e^{z_j / T}}$ (M11)
24. Error budget $(1 - \text{SLO}) \times \text{window}$ and burn rate $\frac{\text{error rate}}{1 - \text{SLO}}$ (M12)
25. Little's Law: $L = \lambda W$ (M12)

## 5. Hours and schedule

**Hours per module**

| Module | T1, inside the AI plan | Where T1 sits in the AI plan | T2, extra | T1 + T2 |
|---|---|---|---|---|
| M0 Foundations | 2 h | Phase 0 | 6 h | 8 h |
| M1 Discrete math and logic | 5 h | Phases 0–1 | 5 h | 10 h |
| M2 Linear algebra | 5 h | Phases 2–3 | 28 h | 33 h |
| M3 Calculus | 2 h | Phase 2 | 24 h | 26 h |
| M4 Probability | 10 h | Phases 1, 2, 4 and 5 | 16 h | 26 h |
| M5 Statistics and experiments | 14 h | Phases 0, 4 and 5 | 12 h | 26 h |
| M6 Optimization | 1 h | Phase 2 | 12 h | 13 h |
| M7 Information theory | 0 h | – | 7 h | 7 h |
| M8 Numerical computing and precision | 2 h | Phase 5 | 6 h | 8 h |
| M9 ML math: models and evaluation | 3 h | Phase 2 | 18 h | 21 h |
| M10 Deep learning math | 0 h | – | 28 h | 28 h |
| M11 LLM, RAG and agent math | 7 h | Phases 3–4 | 4 h | 11 h |
| M12 MLOps, reliability and automation math | 10 h | Phases 1, 5 and 6 | 5 h | 15 h |
| **Total** | **61 h** | | **171 h** | **232 h** |
| T3 optional (R1–R4) | | | | 65 h |

T1 lives inside the AI plan and never moves. T2 is the extra work for the ML Engineer and Deep Learning Engineer level. T3 is optional.

**Pace options for T2 (171 h)**

| Option | Math per week on top of the AI plan | Weeks | Dates |
|---|---|---|---|
| **A. Alongside the AI plan (default)** | +3 h (about 9 h/week in total) | 57 | 30 Nov 2026 – 2 Jan 2028 |
| B. Alongside, lighter | +2 h (about 8 h/week in total) | 86 | 30 Nov 2026 – 23 Jul 2028 |
| C. After the AI plan | 0 h during the plan, then the plan's 6 h/week go to math | 29 | 15 Nov 2027 – 4 Jun 2028 |
| T3, optional, after T2 | 3 h | 22 | when you need it |

If 6 h for the AI plan plus 3 h of math each week is too much, pick option B or C. Option C keeps your weekly load at 6 h; the price is that the deep-learning math arrives later.

**Default calendar (option A)**

| T2 block | Hours | Weeks | Dates | AI plan at the same time | Unlocks |
|---|---|---|---|---|---|
| M0 Foundations | 6 h | 1–2 | 30 Nov – 13 Dec 2026 | Phase 0 | Fluent notation and logs |
| M1 Discrete math and logic | 5 h | 3–4 | 14 Dec – 27 Dec 2026 | Phase 0 | Graph and complexity reasoning |
| M2 Linear algebra | 28 h | 4–13 | 21 Dec 2026 – 28 Feb 2027 | Phases 0–1 | Embeddings, PCA, least squares, shapes |
| M3 Calculus | 24 h | 14–21 | 1 Mar – 25 Apr 2027 | Phases 1–3 | Backprop by hand |
| M4 Probability | 16 h | 22–27 | 26 Apr – 6 Jun 2027 | Phase 3 | Distributions, Bayes, simulation |
| M5 Statistics and experiments | 12 h | 27–31 | 31 May – 4 Jul 2027 | Phases 3–4 | Real evals and A/B tests |
| M6 Optimization | 12 h | 31–35 | 28 Jun – 1 Aug 2027 | Phase 4 | Training dynamics: Adam, schedules |
| M7 Information theory | 7 h | 35–37 | 26 Jul – 15 Aug 2027 | Phases 4–5 | Cross-entropy, KL, perplexity |
| M8 Numerical computing and precision | 6 h | 37–39 | 9 Aug – 29 Aug 2027 | Phase 5 | Memory sizing, mixed precision, quantization |
| M9 ML math: models and evaluation | 18 h | 39–45 | 23 Aug – 10 Oct 2027 | Phase 5 | ML Engineer interview math |
| M10 Deep learning math | 28 h | 45–54 | 4 Oct – 12 Dec 2027 | Phases 5–6, then finished | Transformer math: attention, parameters, FLOPs |
| M11 LLM, RAG and agent math | 4 h | 55–56 | 13 Dec – 26 Dec 2027 | Finished | Retrieval and sampling math in depth |
| M12 MLOps, reliability and automation math | 5 h | 56–57 | 20 Dec 2027 – 2 Jan 2028 | Finished | Queueing, capacity, forecasting |

Week 1 is 30 Nov 2026, the same start as the AI plan. Blocks that share a week hand over mid-week. The first 12 weeks also carry the incident-management side track (1.5 h/week); if that is too heavy, use option B or start option A once the side track ends.

**A 3-hour week:** one hour for intuition and reading (videos, book sections), one hour of exercises by hand, one hour for the code drill and your math cards. Anki reviews (5–10 minutes on most days) come out of the same 3 hours.

## 6. Study method and tools

- **Loop for each concept (about 1 hour):** intuition (3Blue1Brown, Seeing Theory, GeoGebra) → exercises by hand (Khan Academy, OpenStax) → code it in NumPy → write a math card → add 2–3 Anki cards.
- **Math card** (the same format as in the AI roadmap, with the module, tier and depth added):

```markdown
## Cross-entropy
- Formula: $H(p, q) = -\sum_x p(x) \log q(x)$
- In plain words: the average surprise when reality follows p but you predicted q
- In Python: -np.sum(p * np.log(q))
- In SQL: -SUM(p * LN(q))
- Where it shows up: training loss of classifiers and LLMs (M9, M10), perplexity (M7)
- Module: M7 · Tier: T2 · Depth: Explain
- Tags: #math/M7
```

- **Spaced repetition:** Anki (free, with a Linux desktop app) https://apps.ankiweb.net/ . Per formula, make one card for the formula, one for "when do I use this?" and one tiny calculation.
- **Feynman check:** at the end of each module, write a five-sentence explanation at the top of its note, as if for a junior colleague. If you can't, go back to the drills.
- **Check, don't trust memory:** derivatives with SymPy or a finite-difference check (Drill M3-1), statistics with SciPy, shapes with `.shape` printouts.
- **Free tools:** Python with NumPy, SciPy, SymPy and Matplotlib (`pip install numpy scipy sympy matplotlib`); Jupyter or VS Code notebooks; GeoGebra for plots https://www.geogebra.org/ ; Obsidian's math syntax (LaTeX between `$` signs) https://obsidian.md/help/syntax
- **When a topic doesn't click in English:** Khan Academy in Spanish (linear algebra, statistics and probability, multivariable calculus) and OpenStax in Spanish (Precálculo 2ed, Cálculo volumen 1, Introducción a la estadística). Links are in the modules.
- **Vault folders:** `Math/` with `00-roadmap` (this file), `math-cards`, `drills` (one notebook or `.py` file per module) and `reviews` (placement test, Feynman notes).

## 7. Sources library (bookmark these)

| Source | Best for | Modules | Language | Type | Link |
|---|---|---|---|---|---|
| 3Blue1Brown | Visual intuition | M2, M3, M4, M10 | EN | Third-party | https://www.3blue1brown.com/lessons/vectors/ |
| Khan Academy | Practice with instant feedback | M0, M2–M5 | EN + ES | Third-party (nonprofit) | https://www.khanacademy.org/math/linear-algebra |
| OpenStax | Free textbooks with exercises | M0, M3, M5 | EN + ES | Official (Rice University) | https://openstax.org/details/books/calculus-volume-1 |
| Seeing Theory | Interactive probability and statistics | M4, M5 | EN | Official (Brown University) | https://seeing-theory.brown.edu/ |
| Mathematics for Machine Learning | The bridge from math to ML | M2–M6, M9 | EN | Official (authors; Cambridge University Press) | https://mml-book.github.io/ |
| MIT OpenCourseWare | Full university courses | M1–M5, M12 | EN | Official (MIT) | https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/ |
| OpenIntro Statistics | Statistics and inference | M5 | EN | Official (OpenIntro) | https://www.openintro.org/book/os/ |
| Dive into Deep Learning | Deep-learning math with code | M6–M8, M10 | EN | Official (book site) | https://d2l.ai/chapter_appendix-mathematics-for-deep-learning/index.html |
| An Introduction to Statistical Learning | ML models and evaluation | M9 | EN | Official (authors) | https://www.statlearning.com/ |
| Deep Learning (Goodfellow, Bengio, Courville) | Deep-learning theory | M7, M10 | EN | Official (MIT Press; free online) | https://www.deeplearningbook.org/ |
| Introduction to Information Retrieval | Retrieval math | M11 | EN | Official (authors, Stanford) | https://nlp.stanford.edu/IR-book/ |
| Google SRE book and workbook | Reliability math | M12 | EN | Official (Google) | https://sre.google/sre-book/service-level-objectives/ |

Everything above is free. The only paid options are the Coursera math specializations listed in section 8 of the AI roadmap (no free audit any more; financial aid exists). The module sections list the remaining links.

## 8. Progress tracker

- [ ] Placement test done (score: ___ / 12)
- [ ] M0 Foundations: T1 (2 h, inside the AI plan)
- [ ] M0 Foundations: T2 (6 h) + drills M0-1, M0-2 + *Done when* check
- [ ] M1 Discrete math and logic: T1 (5 h, inside the AI plan)
- [ ] M1 Discrete math and logic: T2 (5 h) + drills M1-1, M1-2 + *Done when* check
- [ ] M2 Linear algebra: T1 (5 h, inside the AI plan)
- [ ] M2 Linear algebra: T2 (28 h) + drills M2-1, M2-2, M2-3 + *Done when* check
- [ ] M3 Calculus: T1 (2 h, inside the AI plan)
- [ ] M3 Calculus: T2 (24 h) + drills M3-1, M3-2 + *Done when* check
- [ ] M4 Probability: T1 (10 h, inside the AI plan)
- [ ] M4 Probability: T2 (16 h) + drills M4-1, M4-2 + *Done when* check
- [ ] M5 Statistics and experiments: T1 (14 h, inside the AI plan)
- [ ] M5 Statistics and experiments: T2 (12 h) + drills M5-1, M5-2, M5-3 + *Done when* check
- [ ] M6 Optimization: T1 (1 h, inside the AI plan)
- [ ] M6 Optimization: T2 (12 h) + drills M6-1, M6-2 + *Done when* check
- [ ] M7 Information theory: T2 (7 h) + drills M7-1 + *Done when* check
- [ ] M8 Numerical computing and precision: T1 (2 h, inside the AI plan)
- [ ] M8 Numerical computing and precision: T2 (6 h) + drills M8-1, M8-2 + *Done when* check
- [ ] M9 ML math: models and evaluation: T1 (3 h, inside the AI plan)
- [ ] M9 ML math: models and evaluation: T2 (18 h) + drills M9-1, M9-2 + *Done when* check
- [ ] M10 Deep learning math: T2 (28 h) + drills M10-1, M10-2, M10-3 + *Done when* check
- [ ] M11 LLM, RAG and agent math: T1 (7 h, inside the AI plan)
- [ ] M11 LLM, RAG and agent math: T2 (4 h) + drills M11-1, M11-2 + *Done when* check
- [ ] M12 MLOps, reliability and automation math: T1 (10 h, inside the AI plan)
- [ ] M12 MLOps, reliability and automation math: T2 (5 h) + drills M12-1, M12-2, M12-3 + *Done when* check
- [ ] Formulas to know cold: 25 math cards written
- [ ] T3 (optional): R1 · R2 · R3 · R4

## 9. Data hygiene rule (personal repo)

Keep company and customer names, internal tool names, ticket numbers, logs and internal links out of this repo (contract confidentiality and IP clauses). Practise with toy numbers, public datasets and your home lab; use generic labels such as "service A" or "pipeline X".
