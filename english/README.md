# cpp-lab (English edition)

**A set of exercises for learning concurrency in C++ (threads), using nothing but a web browser.**
The C++ code is compiled and run on Google Colab. No setup is required.

> 🇯🇵 The Japanese edition is in the [top-level README](../README.md).

---

## Exercises (main part)

Click a badge to open the notebook in Colab. All you do is **press ▶ on each cell, from the top down**.

| | Exercise | What you learn |
|---|---|---|
| **1** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takgto/cpp-lab/blob/main/english/ex01_threads_en.ipynb) **Threads and Pipelines** | `thread` / `join`, waiting jobs and compute jobs, latency and throughput, bottlenecks |
| **2** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takgto/cpp-lab/blob/main/english/ex02_queue_en.ipynb) **Using a Thread-Safe Queue** | unprotected shared data gets corrupted, `push` / `pop` / `size`, capacity and backpressure |
| **3** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takgto/cpp-lab/blob/main/english/ex03_pipeline_en.ipynb) **Building a Pipeline and Making It Faster** | how to choose the capacity, backpressure, the two limits (the slowest stage and the machine's computing power) |
| **4** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takgto/cpp-lab/blob/main/english/ex04_measure_en.ipynb) **Measuring Without Breaking Things** | the cost of measuring, unaccounted time, the five rules, measure sequentially first and then confirm with the pipeline |

> 💡 To open a notebook in a new tab, hold `Ctrl` (`⌘` on a Mac) while clicking the badge.

### How to proceed

1. Click a badge to open Colab
2. **Press ▶ on each cell, from the top down**
3. When you reach a "**Prediction Quiz**", **always make your own prediction before running the cell** — there is value in having your prediction turn out wrong

> ⏱ Some cells **deliberately demonstrate a deadlock or a program that never finishes**.
> They are run as `timeout 5 ./xxx`, so Colab will not freeze.
> **Exit code 124 means "it hung."**

---

## Advanced exercises (supplementary)

**Do these after finishing the main part, and pick only the ones that interest you. You do not need to do them all.**
Each problem is laid out as "problem → experiment → answer." **After reading a problem, make your own prediction first.**

### Advanced Exercise 1 — Threads and Pipelines

| No. | Problem | Answer |
|:--:|---|:--:|
| 1‑1 | The stages take **Read = 13 ms / Infer = 67 ms / Show = 33 ms**. How many ms does it take to process three frames sequentially, and with a pipeline? Which stage is the bottleneck, and what FPS does it top out at? If **only Infer is cut to 2 ms**, where does the bottleneck move, and by what factor does the FPS ceiling rise? | [Answer](https://colab.research.google.com/github/takgto/cpp-lab/blob/main/english/adv01_threads_en.ipynb#scrollTo=adv01_threads_02) |
| 1‑2 | What happens if you delete `t1.join(); t2.join();` from `ex01a.cpp`? Why? | [Answer](https://colab.research.google.com/github/takgto/cpp-lab/blob/main/english/adv01_threads_en.ipynb#scrollTo=adv01_threads_06) |
| 1‑3 | On a machine where `hardware_concurrency()` is **2**, you start **three** threads that each do a **pure compute job** (300 ms of work). Does the third thread sit waiting without running? How many ms in total? Do the three finish together or one after another? Does the answer change for a **wait-only job**? | [Answer](https://colab.research.google.com/github/takgto/cpp-lab/blob/main/english/adv01_threads_en.ipynb#scrollTo=adv01_threads_10) |

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takgto/cpp-lab/blob/main/english/adv01_threads_en.ipynb) `adv01_threads_en.ipynb`

### Advanced Exercise 2 — A Thread-Safe Queue

| No. | Problem | Answer |
|:--:|---|:--:|
| 2‑1 | To keep at most three items in the queue, you wrote `if (q.size() < 3) q.push(x);`. Both `size()` and `push()` are protected by a lock. **Does it work as expected?** | [Answer](https://colab.research.google.com/github/takgto/cpp-lab/blob/main/english/adv02_queue_en.ipynb#scrollTo=adv02_queue_04) |
| 2‑2 | What happens if the two condition variables in `ConcurrentQueue` (`can_pop_` / `can_push_`) are **merged into one**? Does the answer differ between `notify_one()` and `notify_all()`? | [Answer](https://colab.research.google.com/github/takgto/cpp-lab/blob/main/english/adv02_queue_en.ipynb#scrollTo=adv02_queue_08) |
| 2‑3 | `pop()` waits when the queue is empty. In what situations do you need a **non-waiting `try_pop()`**? And in what situations do you need the **waiting form**? | [Answer](https://colab.research.google.com/github/takgto/cpp-lab/blob/main/english/adv02_queue_en.ipynb#scrollTo=adv02_queue_10) |

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takgto/cpp-lab/blob/main/english/adv02_queue_en.ipynb) `adv02_queue_en.ipynb`

### Advanced Exercise 3 — Building a Pipeline

| No. | Problem | Answer |
|:--:|---|:--:|
| 3‑1 | A workload of Read 10 ms / Infer 60 ms / Show 30 ms is turned into a **3-stage pipeline** (Configuration ②). How many times faster is it than sequential execution (Configuration ①)? Three times? If not, what determines the speed? | [Answer](https://colab.research.google.com/github/takgto/cpp-lab/blob/main/english/adv03_pipeline_en.ipynb#scrollTo=adv03_pipeline_05) |
| 3‑2 | Put **two workers** on the slowest stage, Infer (Configuration ③). Limit A doubles from 16.7 to 33.3 — does the measured FPS double too? If not, work out **whether it is stuck at Limit A or at Limit B** | [Answer](https://colab.research.google.com/github/takgto/cpp-lab/blob/main/english/adv03_pipeline_en.ipynb#scrollTo=adv03_pipeline_09) |
| 3‑3 | Can you tell which stage is the bottleneck **just by watching the lengths** of the two queues of a 3-stage pipeline? What happens to the two queues when Infer is slow, when Show is slow, and when Read is slow? | [Answer](https://colab.research.google.com/github/takgto/cpp-lab/blob/main/english/adv03_pipeline_en.ipynb#scrollTo=adv03_pipeline_13) |
| App. | **How to measure the speedup factor** — run the same computation with 1 / 2 / 3 / 4 threads and compare the times. This gives you your own machine's factor directly (it is the speedup factor used for Limit B in Exercise 3-2) | [Appendix](https://colab.research.google.com/github/takgto/cpp-lab/blob/main/english/adv03_pipeline_en.ipynb#scrollTo=adv03_pipeline_14) |

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takgto/cpp-lab/blob/main/english/adv03_pipeline_en.ipynb) `adv03_pipeline_en.ipynb`

### Advanced Exercise 4 — Measuring Without Breaking Things

| No. | Problem | Answer |
|:--:|---|:--:|
| 4‑1 | In the 3-stage pipeline of Exercise 4-3 (30 FPS; the culprit is Show), **Show is sped up from 30 ms to 10 ms**. What does the FPS become — does it triple to 90 FPS? Which stage becomes the new culprit, and how do the three columns `pop wait` / `work` / `push wait` change? | [Answer](https://colab.research.google.com/github/takgto/cpp-lab/blob/main/english/adv04_measure_en.ipynb#scrollTo=adv04_measure_05) |
| 4‑2 | On a serial console (**115200 baud**), you print **four lines per frame** of 36-byte debug output. How many ms does that add per frame? What percentage is that for an 82 ms frame and for a 13 ms frame? If the printing is placed **outside the measured intervals**, do the per-stage measurements stay correct? If so, how do you notice? | [Answer](https://colab.research.google.com/github/takgto/cpp-lab/blob/main/english/adv04_measure_en.ipynb#scrollTo=adv04_measure_07) |

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takgto/cpp-lab/blob/main/english/adv04_measure_en.ipynb) `adv04_measure_en.ipynb`

---

## Prerequisites

These exercises assume you have finished the **C/C++ pre-study problem set** (Q1–Q10) distributed earlier.

| | Problem set | These exercises |
|---|---|---|
| Subject | C++ **syntax** | **Concepts and behavior** of concurrency |
| What you do | Read and answer | **Run it and observe** |
| Answers | Uniquely determined | **May change every time you run it** |

The difficulty of concurrency is that knowing the syntax does not let you predict the behavior.
That is why the exercises follow the pattern "run it, get your prediction wrong, and think about why."

### About results that change from run to run

**Running the same program can give different results.** This is not a malfunction; it is the nature of concurrency.

- The OS decides the order in which threads run, so it changes from run to run
- It also depends on the number of cores of the machine (`std::thread::hardware_concurrency()`)

The aim is for you to experience first-hand that **"it ran, so it must be correct" does not hold**.

---

## Files in this folder

**Exercises (main part)**

- [`ex01_threads_en.ipynb`](ex01_threads_en.ipynb) — Exercise 1: Threads and Pipelines
- [`ex02_queue_en.ipynb`](ex02_queue_en.ipynb) — Exercise 2: Using a Thread-Safe Queue
- [`ex03_pipeline_en.ipynb`](ex03_pipeline_en.ipynb) — Exercise 3: Building a Pipeline and Making It Faster
- [`ex04_measure_en.ipynb`](ex04_measure_en.ipynb) — Exercise 4: Measuring Without Breaking Things

**Advanced exercises (problems and answers)**

- [`adv01_threads_en.ipynb`](adv01_threads_en.ipynb) — Advanced Exercise 1: Threads and Pipelines
- [`adv02_queue_en.ipynb`](adv02_queue_en.ipynb) — Advanced Exercise 2: A Thread-Safe Queue
- [`adv03_pipeline_en.ipynb`](adv03_pipeline_en.ipynb) — Advanced Exercise 3: Building a Pipeline (plus an appendix: how to measure the speedup factor)
- [`adv04_measure_en.ipynb`](adv04_measure_en.ipynb) — Advanced Exercise 4: Measuring Without Breaking Things

**Other**

- [`img/`](img) — figures embedded in the notebooks (for viewing at full size)
- [`../src/`](../src) — reference C++ sources (the same programs the notebooks write out; comments and messages are in Japanese)

The cell that writes out `cq.h` (`ConcurrentQueue`) appears **once, near the top of each notebook that needs it**.
**Run that cell first**, and the programs that follow can use it with `#include "cq.h"`.

If you find an error or have a suggestion, please contact the course staff.
