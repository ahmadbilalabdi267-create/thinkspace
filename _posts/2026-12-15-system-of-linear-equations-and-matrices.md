---
layout: post
title: "System of Linear Equations and Matrices"
date: 2026-12-15 00:00:00 +0700
---

A straight line in the $xy$ plane can be defined algebraically by the equation

$$
a_1x + a_2y = b
$$

<br>

Generally, a linear equation with $n$ variables
$x_1, x_2,\ldots, x_n$ can be stated as

$$
a_1x_1 + a_2x_2 + \cdots + a_nx_n = b
$$

where $a_1, a_2,\cdots, a_n$ and $b$ are real constants.

<br>

A solution to the linear equation $a_1x_1 + a_2x_2 + \ldots + a_nx_n = b$ is a sequence of $n$ numbers $s_1, s_2,\cdots, s_n$ such that the equation is satisfied when these values are substituted for the variables—that is, when $x_1 = s_1, x_2 = s_2,\cdots, x_n = s_n.$ The set of all solutions to the equation is called the solution set.

<br>

A finite set of linear equations in the variables $x_1, x_2,\cdots, x_n$ is called a system of linear equations or a linear system.

<br>

Note that not all systems of linear equations have a solutions. For instance,

$$
\begin{aligned}
x + y &= 4 && (1) \\
2x + 2y &= 6 && (2)
\end{aligned}
$$

If we multiply (2) by $\frac{1}{2}$, then it is clear that there is no real solution since 

$$
\begin{aligned}
x + y &= 4 && \\
x + y &= 3 &&
\end{aligned}
$$

contradicts each other.

<br>

Usually, when a system of equations has at least one solution, we call it consistent. If it has no solution, then we call it inconsistent.

<br>


Consider the general system of 2 linear equations in the unknowns x and y:

$$
\begin{aligned}
a_1x + b_1y &= c_1 && (a_1, b_1 \neq 0) \\
a_2x + b_2y &= x_2 && (a_2, b_2 \neq 0)
\end{aligned}
$$

The graphs of those 2 linear equations are straight lines. Name those two lines $l_1$ and $l_2$. Since a point $(x,y)$ lies on a line if and only if the numbers $x$ and $y$ satisfy the equation of that line, the solution to the system of equations corresponds to the point of intersection of lines $l_1$ and $l_2$. There are 3 possibilities:

1. $l_1$ and $l_2$ intersect at exactly one point, so the system has exactly one solution.
2. $l_1$ and $l_2$ are parallel and distinct, so the system has no solution.
3. $l_1$ and $l_2$ coincide, so the system has infinitely many solutions.
