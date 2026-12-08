---
title: "Inter node level benchmarking"
teaching: 40 # teaching time in minutes
exercises: 10 # exercise time in minutes
---

:::::::::::::::::::::::::::::::::::::: questions 

- How to make good use of multiple nodes?
- How we interpret efficency as the problem size increases?
::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Explain why weak scaling, rather than stron scaling, is using to assess performance across multiple nodes.
- Calibrate efficiency for different problem sizes using the algorithm's complexity.
::::::::::::::::::::::::::::::::::::::::::::::::

When we scale our code up across to multiple nodes, there are some things we need to be especially careful about. Weak and strong scaling are the key measures of how well our code performs on multiple nodes. In this episode, we use the n-body simulation to understand weak and strong scaling better,together with the relevant performance metrics. Recall the rubric form the core level episode: efficiency drops that low, we increase the problem size and check whether efficiency drops that low, we increase the problem size and check efficiency comes back up to 80-100%. 

<!-- nbdoy code is serial, here can use multinode version or finding another code?-->

:::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::: instructor

Make sure that you are running example code in right kernel. If you spot anything odd to initilaze your kernel please kill and close all your running kernels before restarting it.
::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: callout

Running MPI ranks on a single node, where memory is physically shared belongs to the intra-node assessment fromthe previous episode. 
Only runs across several physically separate nodes as inter-node.

:::::::::::::::::::::::::::::::::::::::::::::

<!-- If we run mpirun in a pod it is still intra node. It owrth to look at using multicontainers how works here.-->
::::::::::::::::::::::::::::::::::::: challenge 

<!-- fixme: add running nbody on multiple nodes example -->

:::::::::::::::::::::::: solution 

<!-- fixme: probably some profiling with vtune can go here - not sure how it can squeeze plots, maybe sort of utulization or hotspot? -->

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

## Workflow

To benchmark the n-body simulation across nodes,follow these steps: 

1. Pick a problem size $n_1$ for single node.
2. Measure the time $t(1)$.
3. Increase the number of nodes, increasing the problem size with them and  measure the timings.
4. Compute $E_{inter}$ using the calibrated formula.
5. If $E_{inter} \le 60\%$, increase the problem size and continue
from there with the larger setup.

How much should we increase the problem size? As much as the nodes can handle, while keeping each node's local memory footprint close to what it was for $n_1$ on a single node.

An illustrative run with $n_1 = 100{,}000$ and $t(1) = 200$ s:

| Nodes $p$ | $n$ | $t(p)$ [s] | $E_{inter}$ |
|---|---|---|---|
| 1 | 100,000 | 200 | 1.00 |
| 2 | 141,421 | 210 | 0.95 |
| 4 | 200,000 | 235 | 0.85 |
| 8 | 282,843 | 290 | 0.69 |
| 16 | 400,000 | 360 | 0.56 |
| 16, larger problem | 600,000 | 520 | 0.87 |

At 16 nodes efficiency falls below 60%, so we enlarge the problem. 
The larger problem brings efficiency back above 80%, which is the
good behaviour described at the start of this episode.

::::::::::::::::::::::::::::::::::::::::::::::: callout

Amdahl's Law, from Episode 1, keeps the problem size fixed. Gustafson's Law
lets the problem grow with the machine. With $s$ the serial fraction
of the runtime on the parallel system, the scaled speedup is:

$S(p) = p - s\,(p - 1)$

With $s = 0.02$ on 16 nodes, $S = 15.7$, an efficiency of about 98%.
A growing problem hides a small serial part, which is why the
n-body code can scale well when its problem size grows with the number of nodes.
The method in this episode does not use Gustafson's formula
directly; instead, it measures efficiency with the workflow above and calibration below.

:::::::::::::::::::::::::::::::::::::::::::::::::::::

## Preperation

Before running a multi-node benchmark case, identify algoritmic complexity of problem, so that you know how to calibrate the problem size for the number of nodes you will use. Suppose an algorithm's cost grows as $0(n^g)$ with problem size $n$. For $g = 1$, doubling $n$ doubles the runtime. For $g = 2$, it quadruples it. The efficiency becomes:

$E_{inter}(p) = \dfrac{t(1)/n_1^{\,g}}{\left(t(p)/n_{inter}^{\,g}\right)\cdot p}$

Here $n_1$ is the problem size on a single node, $n_{inter}$ is the size on
$p$ nodes, and $t(1)$ and $t(p)$ are the measured run times, before any calibration.

## Evaluation

After increasing node counts and measuring the timings, we should collect every node count
where we had to increase the problem size. For each one,we'll take the
efficiency of the larger setup and let $C_{inter}$ be the number of such
jumps, $C^{80\%}_{inter}$ the number that reach 80% or more, and
$C^{60\%}_{inter}$ the number that land between 60% and 80%. Rest of evaluation will be as same as our benchmark rubrics idea at [core level benchmarking](episodes/03-core.md).


:::::::::::::::::::::::::::::::::::::::::::::: callout

Performance metrics describe observed behaviour. They carry no weighting
against the other rubrics (core, intra-node, GPU, I/O), so deciding
which way around to tackle first needs input from the people who know the
code and its science. 

::::::::::::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints 

- Weak scaling across nodes starts from one reasonably large problem size
- Efficiency across different problem sizes must be calibrated with the algorithm's complexity
- A code scales well across nodes if each problem-size increase brings efficiency back above 80%
- #fixme (if we can add a callout or challenge how does that work for hybrid codes if there is an avalible example for it)

::::::::::::::::::::::::::::::::::::::::::::::::

[r-markdown]: https://rmarkdown.rstudio.com/
