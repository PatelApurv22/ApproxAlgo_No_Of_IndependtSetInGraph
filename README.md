FPAUS — Approximate Counting of Independent Sets
An interactive web-based visualization tool that demonstrates three algorithms for counting independent sets in a graph — from exact brute force methods to fully polynomial approximate counting.

What is this?
This tool visually demonstrates the connection between approximate sampling and approximate counting — the foundational result by Jerrum, Valiant, and Vazirani (1986).

Given a graph G, counting the number of independent sets (|Ω(G)|) is a #P-Hard problem. This tool shows three approaches:

Three Modes
🔢 Brute Force (Bitmask Enumeration)
Enumerates all 2ⁿ subsets using bitmask from 0 → 2ⁿ⁻¹. Checks each subset for independence. Exact count. Time complexity O(2ⁿ · n). Practical only for small graphs (n ≤ 20).

🔍 Backtracking
Enumerates all 2ⁿ subsets using recursive include/exclude backtracking. Every independent set is found exactly. Time complexity O(2ⁿ). Practical only for small graphs (n ≤ 20).

⚡ FPAUS (Approximate)
Uses a graph chain G₀ → G₁ → … → Gₘ = G, adding one edge per step. Each step estimates the ratio rᵢ = |Ω(Gᵢ)| / |Ω(Gᵢ₋₁)| using M random trials. Final estimate: |Ω(G)| ≈ 2ⁿ × r̃₁ × r̃₂ × … × r̃ₘ. Runs in polynomial time. Works for any graph size.

Features
Animate step by step or run all steps instantly

Adjustable ε (accuracy) and δ (failure probability) parameters

Live M computation with cap to prevent browser freeze

Support for Path, Cycle, Complete, Random, and Custom graphs

Light and Dark theme

Works for large n using Glauber dynamics sampler

Key Concepts
FPRAS — Fully Polynomial Randomized Approximation Scheme

FPAUS — Fully Polynomial Almost Uniform Sampler

ε-uniform sampling — sampling where every element's probability is within ε of perfectly uniform

Sampling implies Counting — Jerrum, Valiant, Vazirani (1986)

Tech Stack
Pure HTML, CSS, JavaScript

No frameworks, no dependencies

Canvas API for graph drawing

How to Run
Just open index.html in any browser. No installation needed
