# Determine the Perimeter of an Ellipse in Closed Form

> *The calculus we need for functions that are perfectly determined but can't be finitely composed from existing functions.*

Calculus gave us tools for things that change smoothly — rates, accumulation, limits. But there is a large class of problems that are fully determined yet resist elementary expression: the ellipse perimeter, Kepler's equation, the three-body problem. Today's answer is "no closed form." This framework proposes a better answer.

---

## Motivation

Kepler's equation $M = x - e\sin x$ has a unique solution for every input. The ellipse perimeter $P = 4aE(e)$ is a definite real number. These are not mysteries — they are *deterministic*. The problem is not that they lack answers, but that we lack the vocabulary to say where those answers live.

Compositional Analysis is the proposed framework for that vocabulary.

---

## Core Idea: A Hierarchy of Function Classes

Instead of a binary "closed form / not closed form," functions are assigned to a hierarchy of closure classes:

$$\mathcal{E} \subset \mathcal{K} \subset \mathcal{A} \subset \mathcal{D}$$

| Class | Name | Contents |
|-------|------|----------|
| $\mathcal{E}$ | Elementary | Everything built from $\{+,-,\times,\div,\exp,\log,\sin,\cos\}$ by finite composition |
| $\mathcal{K}$ | Keplerian | Adds elliptic integrals and solutions to $x - e\sin x = M$ |
| $\mathcal{A}$ | Algebraic-Differential | Solutions to any algebraic-differential equation |
| $\mathcal{D}$ | Deterministic | Anything uniquely defined by a finite description |

The ellipse perimeter is not closed in $\mathcal{E}$, but is trivially closed in $\mathcal{K}$. The framework makes this precise.

---

## The Five Objects

### 1. Closure Classes

Formal definitions of function families and their expressive power. The elementary functions are not the end of the story — they are just the first rung.

### 2. Compositional Complexity

A measure of the minimal class a function inhabits:

$$\text{comp}(\sin x) = \mathcal{E}$$
$$\text{comp}(\text{ellipse perimeter}) = \mathcal{K}$$
$$\text{comp}(\text{three-body solution}) = \mathcal{A}$$

This replaces "no closed form" with a precise statement about *why* a problem is hard and *what tools* are needed.

### 3. Promotion Operators

Operations (integration, inversion, implicit solution) that move a function from one class to a higher one:

$$\mathcal{P}: \mathcal{E} \to \mathcal{K}$$

Instead of "this integral has no closed form," you get "this integral promotes from $\mathcal{E}$ to $\mathcal{K}$ via elliptic promotion."

### 4. Reduction Theorems

Rules for when a higher-class function collapses back to a lower one:

- Any $\mathcal{K}$-function with eccentricity $e = 0$ reduces to $\mathcal{E}$ (a circle is a degenerate ellipse)
- Any $\mathcal{A}$-function with only two bodies reduces to $\mathcal{K}$ (two-body orbits are Keplerian)
- No $\mathcal{K}$-function with $e \neq 0$ reduces to $\mathcal{E}$ (Liouville's theorem, restated as a class boundary)

### 5. Approximation Bridges

Formal descriptions of the best way to approximate a higher-class function using a lower one:

$$\text{bridge}_n: \mathcal{K} \to \mathcal{E}_n$$

where $\mathcal{E}_n$ denotes elementary functions with error bounded by $10^{-n}$.

Ramanujan's approximation for the ellipse perimeter,

$$P \approx \pi(a+b)\left(1 + \frac{3h}{10+\sqrt{4-3h}}\right), \quad h = \frac{(a-b)^2}{(a+b)^2}$$

is a bridge from $\mathcal{K}$ to $\mathcal{E}$ accurate to roughly $10^{-18}$ for most ellipses. Compositional Analysis would explain *why* this bridge works, how tight its error bound is, and whether a better one exists.

---

## What Changes in Practice

**Today's textbook:**

> "The ellipse perimeter has no closed-form solution."

**A Compositional Analysis textbook:**

> "The ellipse perimeter is $\mathcal{K}$-closed with expression $P = 4aE(e)$. It is $\mathcal{E}$-irreducible (Liouville, 1834). Optimal $\mathcal{E}$-bridges exist with error $O(e^{2n})$ for bridge order $n$. The Ramanujan bridge achieves order 10 with a single rational expression."

Same mathematics. Instead of a dead end, a map of the territory.

---

## Existing Foundations

The pieces exist. The unification does not.

| Existing Work | What It Covers |
|---------------|----------------|
| Differential Galois theory | Which differential equations have elementary solutions ($\mathcal{E}$ boundary) |
| Liouville's theorem | Proofs that certain integrals cannot be elementary |
| Hardy fields / transseries | Function hierarchies beyond elementary |
| Approximation theory (Chebyshev, Padé) | Optimal polynomial bridges |
| Computable analysis | Formalizes $\mathcal{D}$, the class of all deterministic functions |

What does not yet exist: a single coherent framework with clean pedagogy — a textbook that says "here is the hierarchy, here is where your problem sits, here are your tools."

---

## Scope

The wall labeled "deterministic but not elementary" appears across:

- Orbital mechanics (Kepler's equation, $n$-body problems)
- Signal processing (non-elementary transforms)
- Statistical physics (partition functions, path integrals)
- Protein folding and molecular dynamics
- Geodesy and geometric measurement

Compositional Analysis would give practitioners a uniform language for all of it, replacing hundreds of ad hoc approximations with a single principled framework.

---

## Status

This is a research proposal, not a finished theory. The goal of this repository is to develop the framework from first principles, starting with the Keplerian class $\mathcal{K}$ as a concrete working example.

Contributions, counterexamples, and connections to existing literature are welcome.

---

## The Ellipse Perimeter in Closed Form

Easy:

$$P = 4a \cdot E(e)$$

where $E(e)$ is the complete elliptic integral of the second kind and $e = \sqrt{1 - b^2/a^2}$.

That's it. That *is* the closed form in $\mathcal{K}$.

And it's exactly as "closed" as:

$$C = 2\pi r$$

Think about what $\pi$ actually is:

$$\pi = 4\int_0^{1}\frac{1}{1+t^2}dt$$

We gave that integral a one-letter name and stopped thinking about it. Nobody writes the integral on their napkin — they write $\pi$.

Similarly:

$$E(e) = \int_0^{\pi/2}\sqrt{1-e^2\sin^2\theta}\;d\theta$$

We gave it a two-character name. The only reason it doesn't *feel* closed-form is that you didn't learn it in school next to $\pi$ and $\sin$.

### The Parallel

| | Circle | Ellipse |
|---|---|---|
| Shape constant/function | $\pi$ | $E(e)$ |
| Definition | $\displaystyle\int_0^{\pi/2}1\;d\theta$ | $\displaystyle\int_0^{\pi/2}\sqrt{1-e^2\sin^2\theta}\;d\theta$ |
| Perimeter | $2\pi r$ | $4aE(e)$ |
| Taught in school | 3rd grade | Never |
| Class | $\mathcal{E}$-closed | $\mathcal{K}$-closed |

The circle perimeter is a *special case* of the ellipse perimeter. When $e = 0$:

$$E(0) = \int_0^{\pi/2}1\;d\theta = \frac{\pi}{2}$$

$$P = 4a \cdot \frac{\pi}{2} = 2\pi a$$

The circle formula *is* the ellipse formula with the complexity hidden inside $\pi$. We just never notice because $\pi$ got promoted to "basic" centuries ago.

### What Compositional Analysis Actually Did

It didn't perform a magic trick. It changed the question from:

> "Can I express this using the functions I already know?"

to:

> "What is the natural function for this problem, and what are its properties?"

The answer was always $E(e)$. The framework just gives us permission to treat that as a real answer instead of a failure.

The real scandal isn't that the ellipse perimeter has "no closed form." It's that we teach students $\pi$ is fundamental and $E(e)$ is obscure, when $\pi$ is just $E(0)$ — the boring special case where the ellipse forgot to be interesting.
