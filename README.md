# FPAUS — Approximate Counting of Independent Sets

An interactive web-based visualization tool that demonstrates three algorithms for counting independent sets in a graph, from exact brute-force methods to fully polynomial approximate counting. Because apparently counting vertex subsets needed a dramatic career arc.

---

## What is this?

This tool visually demonstrates the connection between **approximate sampling** and **approximate counting**, based on the foundational result of **Jerrum, Valiant, and Vazirani (1986)**.

Given a graph \( G \), counting the number of independent sets \( |\Omega(G)| \) is a **#P-hard** problem.

This visualizer shows three different approaches:

- Exact brute-force enumeration  
- Recursive backtracking  
- Fully polynomial randomized approximation via sampling

---

## Three Modes

## 🔢 Brute Force (Bitmask Enumeration)

Enumerates all \(2^n\) subsets using bitmasks from `0` to `2^n - 1`.

Each subset is checked for independence.

- Exact count
- Time Complexity: **O(2ⁿ · n)**
- Practical for small graphs (`n ≤ 20`)

---

## 🔍 Backtracking

Uses recursive include/exclude branching to enumerate all valid independent sets.

Each independent set is found exactly.

- Exact count
- Time Complexity: **O(2ⁿ)**
- Practical for small graphs (`n ≤ 20`)

---

## ⚡ FPAUS (Approximate)

Builds a graph chain:

$$
G_0 \rightarrow G_1 \rightarrow \cdots \rightarrow G_m = G
$$

where one edge is added at each step.

At each stage, estimate:

$$
r_i = \frac{|\Omega(G_i)|}{|\Omega(G_{i-1})|}
$$

using random sampling trials.

Final estimate:

$$
|\Omega(G)| \approx 2^n \cdot \tilde r_1 \cdot \tilde r_2 \cdot \cdots \cdot \tilde r_m
$$

- Polynomial-time randomized approximation
- Works for larger graphs
- Demonstrates sampling ⇒ counting reduction

Civilization occasionally achieves something beautiful.

---

## Features

- Step-by-step animation or instant execution
- Adjustable **ε** (accuracy) and **δ** (failure probability)
- Live computation of trial count **M**
- Safety cap to prevent browser meltdown
- Graph types:
  - Path
  - Cycle
  - Complete
  - Random
  - Custom
- Light / Dark theme
- Large graph support using Glauber dynamics sampling

---

## Key Concepts

### FPRAS

**Fully Polynomial Randomized Approximation Scheme**

Returns a $$\((1 \pm \epsilon)\)$$-approximation in polynomial time with high probability.

### FPAUS

**Fully Polynomial Almost Uniform Sampler**

Samples nearly uniformly from a combinatorial set in polynomial time.

### ε-Uniform Sampling

A sampler where:

$$
\left| \Pr(\omega \in S) - \frac{|S|}{|\Omega|} \right| \leq \epsilon
$$

for every subset $$\(S \subseteq \Omega\)$$.

### Sampling Implies Counting

A classic result by **Jerrum, Valiant, and Vazirani (1986)**:

> If you can sample almost uniformly, you can approximately count.

Humanity does occasionally earn its electricity bill.

---

## Tech Stack

- Pure HTML
- CSS
- JavaScript
- Canvas API for graph drawing

No frameworks. No dependencies. No 900 MB node_modules shrine.

---

## How to Run

Just open:

```bash
index.html
