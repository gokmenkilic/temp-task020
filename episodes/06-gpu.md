---
title: "GPU level benchmarking"
teaching: 40 # teaching time in minutes
exercises: 20 # exercise time in minutes
---

:::::::::::::::::::::::::::::::::::::: questions 

- How close does a code get to the theoretical peak performance of the GPU?
- What should be checked before trusting a GPU benchmaark?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Preparing a GPU benchmark and using a problem larger than the GPU cache.
- Calculating the observed work rate of a kernel from profiler measurments.

::::::::::::::::::::::::::::::::::::::::::::::::

We've used performance rubric in the previous episodes,and we will use it again here to see how well the code makes use of the hardware. Using the n-body simulation, we will investigate how well the implementation benefits from the parallelism of the GPU. To do that, we first look at the peak performance of our system, and then use the same method as before: achieved performance divided bytheretical peak. In this episode we assess a single GPU; using multiple GPUs is out of scope. 

:::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::: instructor

We're targeting to use Nvidia RTX 6000 on Azimuth cloud system as you do not have install any software for this lesson.

::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::

## Preparation

To prepare a GPU benchmark, we need to pay attention several things, such as our data, architecture we will use and complier version. We can check our benchmark with following steps:

1. Every GPU generation has a compute capability, and code is built to run on specific compute capabilities. We tell the compiler which GPU we will be using through its compute capability.
2. Build the code with the most effective compiler. The most recent compiler does not always give the best performance, but it is always worth checking with the latest one.
3. Finally, choose data that represents a production run well on the GPU. As with core measurement, a problem that fits in the cache gives unrealistically fast results. Check how much GPU memory the benchmark uses, to confirm that it is big enough. 

::::::::::::::::::::::::::::::::::::: challenge 

Your built your code for an older GPU, and now you
want to build and run it on an H200. What do you need to check and change
first?

:::::::::::::::::::::::: solution 

You need to check the compute capability of H200. ([NVIDIA compute capability](https://developer.nvidia.com/cuda/gpus)).
The H200 has compute capability 9.0, so we add `-code=sm_90` to our makefile.

:::::::::::::::::::::::::::::::::
:::::::::::::::::::::::::::::::::::::::::::::::

## Data Collection

To get the observed rate in FLOP/s we need the number of floating point operations the kernel executed, and its runtime.

On Nvidia GPUs, Nsight Compute (`ncu`) can count the operations:

```bash
ncu --metrics "regex:^sm_.*d_op_(d|f[^p]|h).*\\.sum$" --csv \
    --log-file out.csv ./code
```

<!-- By help of above command we collected `sm__sass_thread_inst_executed_op_{METRIC}_pred_on.sum`, where `{METRIC}` is one of `dfma`, `dadd`, `dmul`, `ffma`, `fadd`,`fmul`, `hfma`, `hadd` or `hmul`. -->

::::::::::::::::::::::::::::::::::::: callout

GPU vendors provides its own profiling tools, with similar but
different counters. Decide which metric you want from profiling your code, and check that it is available on your system. 

::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::: callout

Altough we will use `ncu` on or cloud system, Nvidia drivers may restrict access to GPU performance counters which means `ncu` might fail with
`ERR_NVGPUCTRPERM`. This is a system setting needs to be configured by system admins.

::::::::::::::::::::::::::::::::::::::::::::

## Evaluation

The GPU peak performance ratio is:

$C_{GPU} = \dfrac{R_{observed}}{R_{theoretical}}$

Theoretical peak performance can be calculated based from the number of operations per second the hardware can execute, following the same idea as the rubric classification in earlier episodes. 

| $C_{GPU}$ | Classification | Meaning |
|---|---|---|
| $C_{GPU} \ge 0.8$ |  Green | GPU compute performance is good |
| $0.6 \le C_{GPU} < 0.8$ | Yellow | Not particularly good |
| $C_{GPU} < 0.6$ | Red | GPU compute performance is poor |

::::::::::::::::::::::::::::::::::::: challenge

<!-- fixme kernel measurements -->

| Instruction | Count |
|---|---|
| `dfma` | $? \times 10^{11}$ |
| `dadd` | $? \times 10^{11}$ |
| `dmul` | $? \times 10^{11}$ |

1. Calculate the total number of operations.
2. Calculate $R_{observed}$, $C_{GPU}$ and the classification.

:::::::::::::::::::::::: solution

### Solution

1. xx operations.
2. $R_{observed} = 1.1\times10^{12}/? = ?$ TFLOP/s ...

:::::::::::::::::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::: instructor

- `ncu` may not work in the portal pods, because counter access is a
host setting. Can prepare a pre-collected `out.csv` for the exercise.

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints 

- A GPU benchmark needs a build for the right architecture, a compatiable compiler, and a problem size larger than the GPU cache.

::::::::::::::::::::::::::::::::::::::::::::::::

[r-markdown]: https://rmarkdown.rstudio.com/
