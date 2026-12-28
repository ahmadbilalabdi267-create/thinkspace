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


Since $a \leq x_n \leq b$ for all $n$, the sequence $(x_n)$ is bounded in $\mathbb{R}$. By the Bolzano-Weierstrass theorem, there exists a convergent subsequence $(x_{n_k})$ and $x_0 \in \mathbb{R}$ such that

$$
x_{n_k} \to x_0 \quad \text{as } k \to \infty.
$$

Because $a \leq x_{n_k} \leq b$ for all $k$, passing to the limit gives $a \leq x_0 \leq b$, so $x_0 \in I$. By continuity of $f$ at $x_0$, we have

$$
f(x_{n_k}) \to f(x_0).
$$

Since every convergent sequence in $\mathbb{R}$ is bounded, there exists $K > 0$ such that

$$
|f(x_{n_k})| \leq K
\quad \text{for all } k \in \mathbb{N}. \tag{2}
$$

On the other hand, an easy induction gives $n_k \geq k$ for all $k \in \mathbb{N}$. Therefore, by (1),

$$
|f(x_{n_k})| > n_k \geq k
\quad \text{for all } k \in \mathbb{N}. \tag{3}
$$

Taking $k > K$ yields a contradiction with (2). Hence, $f$ must be bounded on $I$. $\blacksquare$

Now that the lemma has been proven, we now can proof the Weierstrass Extreme Value Theorem.




> **Theorem (Extreme Value Theorem).** Let \(I=[a,b]\subseteq\mathbb{R}\) be a closed and bounded interval, and suppose \(f:I\to\mathbb{R}\) is continuous on \(I\). Then there exist <i>x</i><sup>*</sup> and <i>x</i><sub>*</sub> in \(I\) such that
>
> $$
> f(x_{*})=\inf_{x\in I}f(x)
> \qquad \text{and} \qquad
> f(x^{*})=\sup_{x\in I}f(x).
> $$

**Proof.** By the Boundedness Lemma, $f$ is bounded on $I=[a,b]$. Hence, the image set

$$
E=\{f(x):x\in[a,b]\}
$$

is a nonempty, bounded subset of $\mathbb{R}$. By the completeness axiom of $\mathbb{R}$, both

$$
M=\sup E
\qquad \text{and} \qquad
m=\inf E
$$

exist in $\mathbb{R}$.

**Attaining the maximum:** For each $n\in\mathbb{N}$, the number $M-\frac{1}{n}$ is strictly less than $\sup E$, so it is not an upper bound for $E$. Thus, there exists $x_n\in[a,b]$ such that

$$
M-\frac{1}{n}<f(x_n)\leq M.
\tag{1}
$$

Since $M-\frac{1}{n}\to M$ and the constant sequence $(M)$ converges to $M$, the squeeze theorem yields

$$
f(x_n)\to M \quad \text{as } n\to\infty.
$$

Because $(x_n)$ lies in $[a,b]$, it is bounded. By the Bolzano-Weierstrass theorem, there exists a convergent subsequence $(x_{n_k})$ and some $x^{*}\in\mathbb{R}$ such that

$$
x_{n_k}\to x^{*}
\quad \text{as } k\to\infty.
$$

Since $a\leq x_{n_k}\leq b$ for all $k$, passing to the limit gives

$$
a\leq x^{*}\leq b,
$$

so $x^{*}\in I$.

By continuity of $f$ at $x^{*}$, we have

$$
f(x_{n_k})\to f(x^{*})
\quad \text{as } k\to\infty.
$$

Because $(f(x_{n_k}))$ is a subsequence of $(f(x_n))$, it also converges to $M$. By uniqueness of limits,

$$
f(x^{*})=M.
\tag{2}
$$

**Attaining the minimum:** For each $n\in\mathbb{N}$, the number $m+\frac{1}{n}$ is strictly greater than $\inf E$, so it is not a lower bound for $E$. Thus, there exists $y_n\in[a,b]$ such that

$$
m\leq f(y_n)<m+\frac{1}{n}.
\tag{3}
$$

By the squeeze theorem,

$$
f(y_n)\to m.
$$

Applying Bolzano-Weierstrass to $(y_n)$ yields a convergent subsequence $(y_{n_k})$ and some $x_{*}\in[a,b]$ such that

$$
y_{n_k}\to x_{*}.
$$

By continuity of $f$ at $x_{*}$, we obtain

$$
f(x_{*})
=
\lim_{k\to\infty}f(y_{n_k})
=
m.
\tag{4}
$$

Therefore, $f$ attains both its infimum and supremum on $I$. $\square$
