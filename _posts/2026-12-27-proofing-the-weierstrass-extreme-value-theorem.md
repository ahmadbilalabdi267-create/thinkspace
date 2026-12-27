---
layout: post
title: "Proofing the Weierstrass Extreme Value Theorem"
date: 2026-12-27
---

Before we proof the Extreme Value Theorem, let us proof the following Lemma first

> **Lemma:** Suppose $f : I \to \mathbb{R}$ is a continuous function on a closed and bounded interval.
> Then, $f$ is bounded on $I$.

**Proof.** Suppose for the sake of contradiction, $f$ is not bounded on $I$.

Since $I$ is a closed and bounded interval in $\mathbb{R}$, there exist real numbers $a \leq b$ such that $I = [a,b]$.

Because $f$ is unbounded on $[a,b]$, for every $M > 0$, there exists at least one $x \in [a,b]$ such that

$$
|f(x)| > M.
$$

In particular, for each $n \in \mathbb{N}$, setting $M=n$ yields a point $x_n \in [a,b]$ satisfying

$$
|f(x_n)| > n. \tag{1}
$$

Since $a \leq x_n \leq b$ for all $n$, the sequence $(x_n)$ is bounded in $\mathbb{R}$. By the Bolzano-Weierstrass theorem, there exist a strictly increasing subsequence $x_{n_k}$ and $x_0 \in \mathbb {R}$ such that $x_{n_k} \to x_0$ as $k \to infty$. 
