# Evolution of Connected Components in Random Graphs

This project studies the structural evolution of Erdős–Rényi random graphs and the emergence of large connected components as edges are added randomly.

The primary focus is on the phase transition occurring near:

$$
m = \frac{n}{2}
$$

where the size of the largest connected component changes dramatically from logarithmic growth to linear growth.

We also analyze the connectivity threshold for random graphs with:

$$
m = c n \log n
$$

and experimentally verify the sharp threshold behavior around:

$$
c = \frac{1}{2}
$$

This project was completed as part of **CS648: Randomized Algorithms** at **IIT Kanpur**.

---

## Group Members

| Name | Roll Number |
|---|---|
| **Challa Umesh Varun** | 230318 |
| **Srijani Gadupudi** | 231033 |
| **Vidit Agarwal** | 231148 |
| **Satyam Gupta** | 218170942 |

---

# Problem

Consider a random graph on \(n\) vertices where edges are added uniformly at random.

We study the following questions:

1. How does the size of the largest connected component evolve as the number of edges increases?

2. Why does a sudden “giant component” emerge near:

$$
m = \frac{n}{2}
$$

3. What is the asymptotic behavior of the largest component:
   - below the threshold,
   - at the threshold,
   - and above the threshold?

4. At what point does the graph become fully connected with high probability?

We analyze these phenomena both theoretically and experimentally using the Erdős–Rényi random graph models:
- \(G(n,m)\)
- \(G(n,p)\)

---

# Theoretical Guarantees

Let G ~ G(n,p).

## Subcritical Regime

For:

$$
p = \frac{1-\epsilon}{n}
$$

with high probability, **all connected components have size**:

$$
O(\log n)
$$

Thus before the critical threshold, all components remain small.

---

## Emergence of a Giant Component

For:

$$
p = \frac{1+\epsilon}{n}
$$

with high probability:
- the graph contains a path of linear length,
- and a connected component of size:

$$
\Omega(n)
$$

This corresponds to the emergence of the **giant connected component**.

---

## Sharp Phase Transition

Near:

$$
m = \frac{n}{2}
$$

the graph undergoes a sharp structural transition:
- below the threshold: largest component is logarithmic,
- above the threshold: largest component becomes linear.

As \(n\) increases, this transition becomes increasingly abrupt.

---

## Connectivity Threshold

For:

$$
m = c n \log n
$$

we prove:

- if

$$
c < \frac{1}{2}
$$

then the graph is disconnected with high probability,

- and if

$$
c > \frac{1}{2}
$$

then the graph is connected with high probability.

Thus:

$$
m \approx \frac{1}{2} n \log n
$$

acts as the connectivity threshold.

---

# Experimental Results

The simulations experimentally validate the theoretical threshold phenomena in random graphs.

---

# 1. Connectivity Threshold — m = c n log n 

We repeatedly added random edges until the graph became connected and recorded the value of:

$$
\frac{m}{n \log n}
$$

The distribution sharply concentrates around:

$$
\frac{1}{2}
$$

confirming the theoretical connectivity threshold.

<p align="center">
  <img 
    src="results/connectivity_threshold/cnlogn_200000.png"
    alt="Connectivity Threshold"
    width="700"
  >
</p>

---

# 2. Largest Connected Component Distribution

We analyzed the distribution of the largest connected component for:
- \(m = n/4\)
- \(m = n/2\)
- \(m = n\)

The experiments clearly show:
- tiny logarithmic components below the threshold,
- critical growth near \(m=n/2\),
- and a giant linear-sized component above the threshold.

![Largest Component Distribution](results/giant_component_distribution/hist_fixed_m_n_by_1.png)

---

# 3. Main Phase Transition

The following experiment tracks the expected size of the largest connected component (normalized by \(n\)) as the ratio \(m/n\) increases.

As \(n\) grows larger, the transition near:

$$
m = \frac{n}{2}
$$

becomes significantly sharper.

![Phase Transition](results/phase_transition/phase_transition_full.png)

---

# 4. Logarithmic vs Linear Growth

We experimentally verify the asymptotic growth behavior of the largest component:
- logarithmic growth below the threshold,
- linear growth above the threshold.

The comparison plots below illustrate the drastic change in scaling behavior across the phase transition.

## Subcritical Regime (\(m < n/2\))

![Subcritical Comparison](results/logarithmic_vs_linear_growth/subcritical_comparison.png)

## Supercritical Regime (\(m > n/2\))

![Supercritical Comparison](results/logarithmic_vs_linear_growth/supercritical_comparison.png)
