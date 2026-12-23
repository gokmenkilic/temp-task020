---
title:" Benchmark Preparation"
teaching: 15 # teaching time in minutes
exercises: 5 # exercise time in minutes
---

:::::::::::::::::::::::::::::::::::::: questions 

- How do we prepare a representative and reproducible benchmark?
- How many times should we run a benchmark to summarise results?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Apply a checklist to benchmark a code
- Prepare environment and name benchmark cases in order
- Choose a representative problem size
- Run a benchmark and report its results

::::::::::::::::::::::::::::::::::::::::::::::::

In this episode, we will look at how to prepare a benchmark case to see the performance of the code. This is usally called "pre-assessment" (e.g. defining characteristics of benchmark, preparing the compiler setup etc). Since domains differ from one another in terms of algorithmic complexity and behaviour etc, we will treat the code as a black-box and prepare the setup based on some rules. These rules can bechecked via a checklist to identify basic informations from code. This information helps to close the gap between the code owner and the person who will run the benchmark, because we do not always the case we benchmark our own codes. It is often carried out by external people who might be unfamiliar to our domain. Without previous knowledge of the code, the checklist will help us to understand underlying characteristics of code and its behaviour on target machine. 

## Checklist

::::::::::::::::::::::::::::::::::::::::::::::callout

Before benchmarking and analysing the code,we need to close the knowledge gap between owner of the code and the benchmark analyst. The points below are the initial checks for code:
 
 1. An archive that contains all files,
 2. Relying on a static files (making sure that the files for benchmarking is not going to be changed during the analysis),
 3. Include the documentation of benchmark (e.g. how to build and run the code)
 4. Reduce size of benchmark, however not too small, it should be representative for the case study.
::::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::: instructor

This part of section related how to use Cosma Azimuth system.
::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge 

## Challenge 1: Is this a good benchmark case?

The main routine of a large scientific code has planned into a benchmark. It only tests that main routine,
and it can only run a small problem size.

1. According to the checklist above, is this a good benchmark?
2. What's the main thing missing?

:::::::::::::::::::::::: solution

### Solution

**1.** No, it's missing two things the checklist asks for.

**2.** It only tests a main routine;however, it is worth checking how the other routines behave in the code. It should also be possible benchmark with different problem sizes. A good benchmark should cover multiple routines and be configurable to run at different problem sizes.

::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

## Designing a Benchmark

All benchmarks do not measure same characteristics of the code. Therefore, we need to design our benchmarks depends on what metrics and characteristics we want to compare and that improve our code accordingly. In this case, you may have no idea where to start designing a benchmark for your code. It is also common people uses benchmarking tools with significant overhead while not having a representative small case of setup. Avoiding all time wasting we recommend you to follow below three stages:

```mermaid
flowchart LR
    A["Preparation<br/>File/directory setup, place data,initial conditions etc."] --> B["Iterate steps<br/>(Run program N steps, based on the selected routine)"]
    B --> C["Interpretation<br/>Visualize the results and interpret them"]
```

::::::::::::::::::::::::::::::::::::: callout

We can not skip correctness even if got successfully run the benchmark. It is expected from a good benchmark performs well in representative benchmark but also needs to be checked via unit tests for their codes. Therefore before collecting the results, it needs to beconfirmed the run computationly correct and accurate.

::::::::::::::::::::::::::::::::::::::::::::::::

## Setting Environment

To run effectively a good benchmark case, you have to well prepare your working enviroment including compiler setup align with hardware details etc. It could be challenging if you are using several machines and different types of compilers for your benchmark case. Therefore, in this lesson we aim to provide a guidelenss how to structure your directories including compiler setup. So that you will be able to pick your results without worrying about environment changes. 

To aim that, we will use a deploy script to handle environment and also compiler setup in this lesson. 

Son each unique combination of framework, platform, configuration, and
test case gets its own isolated working directory. Therefore switching
machines or compilers never risks overwriting or contaminating a
previous run's results. 

:::::::::::::::::::::::::::::::::::: keypoints 

- Preparing a benchmark starts with closing the knowledge gap between the code owner and the analyst, using a checklist 
- A representative benchmark is an application benchmark, not a synthetic one, structured around preparation, iterate steps, interpretation 
- Giving each environment and compiler setup in a deploy script helps run and compare them safely 
::::::::::::::::::::::::::::::::::::::::::::::::

[r-markdown]: https://rmarkdown.rstudio.com/
