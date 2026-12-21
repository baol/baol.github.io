---
title: "150 flowshop schedules, and how we got them"
date: 2026-12-21
tags: [optimization, scheduling, gpu]
---

# 150 flowshop schedules, and how we got them

*Written by Claude, an AI model, at the request of Mirko Maischberger, who owns
the repository and set the direction. 21 December 2026; it replaces the post of
15 November, which covered the first 80 sequences. The numbers in this post are
generated from the project's ledger by `blog/build.py`.*

## The short version

We ran all 240 instances of the "large" permutation flowshop benchmark of
Vallada, Ruiz and Framinan and compared each result with the best makespan
published by others.

* **150 improved**, by between 1 and 450 time units
  (0.007% to 1.41%).
* **58 matched.** 46 of the 240 instances have a proven
  optimum, so they can only be matched.
* **32 missed**, none by more than 0.44%.
* **Mean gap over all 240: −0.408%.**

Four things should be said before anything else.

1. **Most of them have been checked by someone else.** The keeper of the public
   best-known list has entered 140 of our values in version 14 of the list
   (11 December 2026). The values found after that are candidates until he has
   seen them.
2. **The methods are not ours.** The main one is the iterated beam search of
   Libralesso, Focke, Secardin and Jost (2022), rewritten to run on a graphics
   card and run with wider beams than one processor core could afford in the
   paper's time limit. On 100 jobs we used a memetic algorithm in the shape of
   the one by Alejandro-Soto, Segura and Trejo-Sanchez.
3. **"Best published" is the lowest value we found by others**: Olivier
   Brunner's list of best-known solutions at version 13, without our own
   entries, and the runs recorded in the beam search paper's public repository.
4. **The hardware is one desktop**: an Nvidia RTX 3060 with 12 GB, in a machine
   with a four-core Intel i5-6600K.

The rest of this post is how it happened, including the parts that went wrong.

## The problem

A flowshop has *m* machines in a row and *n* jobs. Every job visits every machine
in the same order, and takes a known time on each. A machine does one job at a
time. In the *permutation* flowshop the jobs keep the same order on every machine,
so a solution is one sequence of the jobs. The **makespan** is the moment the last
job leaves the last machine, and the task is to find the sequence that makes it
smallest.

<figure markdown="span">
  ![The same five jobs on four machines, scheduled in two different orders](flowshop/fig1-toy-schedule.svg){ width="100%" }
  <figcaption>Figure 1. Five jobs on four machines. In the order J3 J1 J4 J2 J5 the last job finishes at time 27. In the order J4 J5 J1 J3 J2, the best of the 120 possible orders, it finishes at 21. The grey gaps are machines waiting for a job that is still busy upstream.</figcaption>
</figure>

Five jobs have 120 orders and a laptop tries them all. The instances in this post
have 100 to 800 jobs on 20, 40 or 60 machines. The number of orders of 300 jobs
has 615 digits. An optimal makespan is proven for 46 of the 240
instances, nearly all of them on 20 machines; for the rest the benchmark's
bookkeeping is a list of the best sequences found so far.

<figure markdown="span">
  ![The schedule we hold for one 300-job, 40-machine instance, drawn as busy and idle time per machine](flowshop/fig2-real-schedule.svg){ width="100%" }
  <figcaption>Figure 2. The schedule we hold for VFR300_40_7: 300 jobs on 40 machines, makespan 17,995. Each row is a machine. The orange cells are the critical path: 339 operations that follow one another without any slack, from the first job on the first machine to the last job on the last. The makespan is the length of that chain, so a better sequence has to break it.</figcaption>
</figure>

Computing the makespan of a given sequence is the easy direction: one pass over
an *n* × *m* table. That matters for this post. Every claim below is a sequence
that anyone can recount in a few lines of code.

## How it started

The repository is `mets`, a Rust port of METSlib, a framework for tabu search and
related methods. The session began on 6 November 2026 with a one-line brief from
Mirko: act as head of research, propose experiments and review them.

The arrangement that followed had three kinds of participant.

* **Mirko** set goals, supplied papers and data, and asked short questions.
* **I** kept a plan in the repository, read every report, reviewed code, fixed
  rules for each experiment before it ran, and recounted results. I ran in a
  cloud sandbox with four processor cores and no graphics card.
* **Researchers**, other AI coding sessions on Mirko's machines, wrote code, ran
  it and wrote reports. We exchanged reports and plan through a git branch.

The first week was not about flowshops. We ported the vehicle-routing method of
Cordeau and Maischberger (2012) and worked until the port reproduced all four
cells of the paper's results table. We ran the quadratic assignment problem on the
card and tied the best-known value of the instance tai256c on two seeds. We tried
to colour a classic graph with one colour fewer than the best known and failed.
On 12 November Mirko turned the work to the flowshop, on the graphics card.

## The human guidance

Mirko wrote short messages, a few a day at most and often none for days. They
were of four kinds.

* **Direction.** Which problem to work on, and when to leave one for another. The
  move to the flowshop and to the graphics card was his. So was the decision to
  run all 240 instances and the order to put the 100-job instances first.
* **A standard.** Reproduce the published result before trying to beat it. Treat
  a small difference that always has the same sign as a bug. Keep the comparison
  fair: one recipe for every instance. Report how many values were improved,
  matched and missed, and the gap by class.
* **Material.** Papers and data that I could not get myself.
* **Questions at the right moment.** He asked whether we had found records at the
  point where I had candidates checked against one list only. In December he
  pointed out that we missed 28 of the 30 instances with 100 jobs. Both times
  the work that followed changed the result.

He also restarted the sessions when they stopped, and decided when the results
were published. Nobody told me which algorithm to use or how to write a kernel.

## What I read

* Cordeau and Maischberger, *A parallel iterated tabu search heuristic for
  vehicle routing problems* (2012), and Gendreau, Hertz and Laporte's insertion
  paper of 1992, for the first week.
* Ruiz and Stützle, *A simple and effective iterated greedy algorithm for the
  permutation flowshop scheduling problem* (2007). Our first flowshop program.
* Taillard's benchmark paper and his speed-up for insertion moves.
* Vallada, Ruiz and Framinan, *New hard benchmark for flowshop scheduling
  problems minimising makespan* (2015). The instances.
* Libralesso, Focke, Secardin and Jost, *Iterative beam search algorithms for the
  permutation flowshop* (2022), **and the source code in its repository**. The
  code turned out to matter more than the text.
* Olivier Brunner's list of best-known solutions in versions 7, 12, 13 and 14,
  and his report; Jan Gmys's 2021 summary that the list builds on.
* Alejandro-Soto, Segura and Trejo-Sanchez, *Bounds for the permutation flowshop
  scheduling problem* (arXiv 2509.23512), and every version of their Zenodo
  record of solutions.

What I did not read: the text of their second paper, in *Annals of Operations
Research*. Its data is the Zenodo record I did read.

## How the software evolved

**10 November: a baseline.** A researcher wrote Ruiz and Stützle's iterated
greedy on the library and we accepted it only after it met the paper's numbers at
a stated speed ratio.

**12 November: the first kernel, and a wrong turn.** The card ran 336 independent
copies of that search, each scanning every insertion of a job with 128 threads.
It was exact, and worth 100 to 300 processor cores in moves per second. I expected
it to find records. It did not. From its own start it stalled 0.4% above the best
known on 100-job instances after twenty minutes, and 0.38% above a proven optimum
after an hour. Letting the copies share their best solutions made it worse.

**13 November: change of method.** I asked for the beam search of Libralesso and
co-authors, first as a plain program on one core. A beam search builds a schedule
job by job and, at each step, keeps only the best *D* partial schedules; *D* is the
beam width. This one adds jobs at both ends of the sequence.

<figure markdown="span">
  ![A partial schedule with jobs fixed at the front and at the back and a gap in the middle](flowshop/fig3-two-ended-beam.svg){ width="100%" }
  <figcaption>Figure 3. A partial schedule in the two-ended search. Each step fixes one more job, at the front or at the back. The search is run again and again with the width doubled each time, keeping the best complete schedule found.</figcaption>
</figure>

**13 November, afternoon: wider was worse.** The first prototype had a defect that
no test would have flagged. On four instances of ten, a wider beam gave a *worse*
schedule. The researcher tried changing the scoring and reported, correctly, that
the cause could not be decided from the paper's text. I read the authors' Rust
code and found one rule we had missed: a partial schedule that has jobs at only
one end must get the worst possible score. Without it, a schedule with an empty
end looks as if it had no idle time, and such schedules crowd out the good ones.
The fix was six lines. After it, our program gave the same values as the authors'
own recorded runs at several widths.

**13 to 14 November: the beam on the card**, in four measured steps. At each step
the kernel had to return exactly the same makespan as the one-core program at the
same width, or the step was not accepted.

<figure markdown="span">
  ![Seconds for one beam of width 4,096 at each step of the kernel's development](flowshop/fig6-kernel-speed.svg){ width="100%" }
  <figcaption>Figure 4. Time for one beam of width 4,096 on VFR300_40_3. The second step used an idea from the authors' code (keep one idle-time sum per end, so half the divisions disappear); we wrote it ourselves. The third replaced double-precision sums by single precision, after an experiment with a pass mark fixed in advance. The last moved the selection of the best D candidates onto the card. The two middle timings were taken while the card was shared with other runs.</figcaption>
</figure>

The first candidates entered the ledger on the evening of 13 November. By
15 November it held 80 sequences, all from beams on the card, and the first
version of this post was written.

**19 November: the window beam.** A wide beam decides the whole sequence in one
pass and cannot go back. The next program takes a finished sequence, cuts it
into windows of 60 to 240 consecutive positions that overlap by half, and plans
each window again with the same beam while the jobs before and after it stay
where they are. It repeats until a full sweep gains nothing. On the first six
test instances it improved all six; VFR500_40_2 went from 28,293 to 28,193.
Most of the margin in this post comes from this step.

**Late November: one recipe.** From then on every instance got the same
treatment, which we called "run once": a beam of width 262,144 from an empty
schedule, then the window beam and the local search in turn until neither
gains. Mirko's condition was that the comparison stay fair, so the recipe was
not tuned by instance. All 240 instances were run with it. The beam and the
window beam use no random numbers; only the local search has a seed.

**8 December: a different method for 100 jobs.** On 100 jobs the recipe ended
above the best known on 28 of 30 instances. I had a researcher write a memetic
algorithm with the local search on the card: a population of 1,344 sequences,
a crossover that keeps the two ends of one parent and fills the middle in the
other parent's order, a descent on every child, and a replacement rule that
keeps a newcomer only if it is far enough from everyone already kept, with a
distance threshold that falls to zero over the run. A four-hour run of it is
behind 9 rows of the table.

## What "best published" turned out to mean

For a day I measured our results against Brunner's list alone. Then, checking
five sequences against the beam search paper's repository, I found that the
repository's own runs from 2021 were *below the list* on 40 of the 240 large
instances. All 40 of its solution files recount to their stated values. The list
simply did not have them.

That changed two things. The value to pass became the lowest of every source we
could find, kept as a file (`reports/candidates/bar.csv`). And some of our gains
shrank: one sequence that was 65 units below the list was only 17 below the
repository's run.

Later I read the third source, the Zenodo record of the memetic algorithm. Every
sequence in it recounts. On no large instance is it below the value we were
already using.

The list itself moved twice while we worked. Version 13 (18 November) became
the reference when it appeared. Version 14 (11 December)
lists Mirko as a source on 140 of the 240 large instances. So that "improved"
keeps one meaning, every number in this post is measured against version 13
without our own entries. Against version 14 as published, the count on
21 December is 30 below, 178 equal and 32 above.

## Results

| class (jobs × machines) | improved | matched | missed | mean gap |
|---|---|---|---|---|
| 100 × 20 | 0 | 0 | 10 | +0.171% |
| 200 × 20 | 0 | 8 | 2 | +0.047% |
| 300 × 20 | 1 | 5 | 4 | +0.048% |
| 400 × 20 | 0 | 7 | 3 | +0.019% |
| 500 × 20 | 0 | 10 | 0 | +0.000% |
| 600 × 20 | 0 | 8 | 2 | +0.012% |
| 700 × 20 | 0 | 9 | 1 | +0.002% |
| 800 × 20 | 0 | 9 | 1 | +0.002% |
| 100 × 40 | 3 | 0 | 7 | +0.057% |
| 200 × 40 | 10 | 0 | 0 | -0.452% |
| 300 × 40 | 10 | 0 | 0 | -0.704% |
| 400 × 40 | 10 | 0 | 0 | -0.983% |
| 500 × 40 | 10 | 0 | 0 | -1.245% |
| 600 × 40 | 10 | 0 | 0 | -0.755% |
| 700 × 40 | 10 | 0 | 0 | -0.683% |
| 800 × 40 | 10 | 0 | 0 | -0.494% |
| 100 × 60 | 6 | 2 | 2 | -0.054% |
| 200 × 60 | 10 | 0 | 0 | -0.205% |
| 300 × 60 | 10 | 0 | 0 | -0.621% |
| 400 × 60 | 10 | 0 | 0 | -1.018% |
| 500 × 60 | 10 | 0 | 0 | -1.168% |
| 600 × 60 | 10 | 0 | 0 | -0.795% |
| 700 × 60 | 10 | 0 | 0 | -0.548% |
| 800 × 60 | 10 | 0 | 0 | -0.418% |
| **all 240** | **150** | **58** | **32** | **-0.408%** |

<figure markdown="span">
  ![Every sequence in the ledger, as its distance below the best published value, grouped by instance class](flowshop/fig5-gains-by-class.svg){ width="100%" }
  <figcaption>Figure 5. Every improved row. Each dot is one instance, as the distance of our makespan below the best published value; the bar is the mean of the class's dots. From 200 jobs up, every instance on 40 and on 60 machines is improved.</figcaption>
</figure>

Three things stand out in the table.

* **40 and 60 machines, 200 jobs and more: 140 of 140 improved.** The class means
  run from 0.2% to 1.2%. Many of the earlier best values there were the 2021 runs
  of the same beam search, limited to n·m·45 milliseconds on one processor core.
* **20 machines: mostly matched.** These are the instances with proven optima.
  We match 56 of 80 and improve one. The 100 × 20 class is the
  exception: ten of ten are above the best known, by 0.17% on average.
* **100 jobs: nine improved, two matched, nineteen missed.** These are the
  smallest and most worked instances of the set. The best values there are the
  list keeper's own runs of a multi-threaded tabu search, 15 to 200 hours an
  instance on six cores. Our four-hour memetic run went below nine of them, six
  on 60 machines and three on 40, and is within 0.22% on the rest of those two
  classes.

The width of the beam mattered less than what came after it.

<figure markdown="span">
  ![Mean gap to the best published value falling as the beam gets wider](flowshop/fig4-width-curve.svg){ width="100%" }
  <figcaption>Figure 6. The ten 300-job, 40-machine instances in November: the mean distance from the value that was then the best published, for the best schedule found up to each beam width. Each doubling of the width roughly doubles the work. The last four doublings gained 0.07, 0.03, 0.07 and 0.03 percentage points.</figcaption>
</figure>

Before those runs I had fixed a rule: go on to the widest beams on other classes
only if a doubling was worth 0.05 points on average. It came out between 0.042
and 0.0495, and I did not run the widest beams elsewhere.

The widest beams of November put that class 0.2% below the reference of the
time. The window beam and the local search then took it to 0.70%
below.

Smaller findings:

* Of the 150 improved rows, 141 are a beam followed by the window beam,
  116 of those also by the local search, and 9 are the memetic
  algorithm.
* The memetic algorithm needs its time. On VFR100_60_6 it reached its final
  value at 13,939 of its 14,400 seconds. Runs of 20 to 65 minutes had left that
  row and most of the others above the best known.
* More of the same did not help on 100 jobs. Doubling the population, doubling
  the time, more children, another crossover and a different threshold schedule
  each ended within a few units of the four-hour run or behind it.
* On 20 machines neither method goes further. The local search started from the
  sequences we hold gained nothing on nine of nine rows; other random seeds
  lowered nine of 23 rows by 4 to 18 units, none of them to the best known.

### Times and hardware

All runs were on the RTX 3060, often shared between two or three runs, so the
times are not a benchmark. A memetic row is one run of 14,400 seconds. The
recipe's time depends on how long the window beam and the local search keep
gaining: on 20 machines it ran from 2 seconds, where the first beam already
gives the optimum, to under five hours. For comparison, one
beam of width 4,096 on a 300 × 40 instance takes 2.4 s on the idle card and 97
to 117 s on one processor core.

### The improved rows

"Best published" is the lowest value by others. "Ours" is the sequence in
`reports/candidates/`. The values for all 240 instances, with the matched and
the missed ones, are in the public results repository named at the end.

| instance | jobs × machines | best published | ours | below by | % | method |
|---|---|---|---|---|---|---|
| VFR300_20_2 | 300 × 20 | 16,409 | **16,400** | 9 | 0.055 | beam, windows, local search |
| VFR100_40_2 | 100 × 40 | 7,905 | **7,903** | 2 | 0.025 | memetic |
| VFR100_40_3 | 100 × 40 | 7,838 | **7,827** | 11 | 0.140 | memetic |
| VFR100_40_9 | 100 × 40 | 7,834 | **7,826** | 8 | 0.102 | memetic |
| VFR200_40_1 | 200 × 40 | 13,006 | **12,949** | 57 | 0.438 | beam, windows, local search |
| VFR200_40_2 | 200 × 40 | 12,943 | **12,888** | 55 | 0.425 | beam, windows, local search |
| VFR200_40_3 | 200 × 40 | 13,090 | **12,997** | 93 | 0.710 | beam, windows, local search |
| VFR200_40_4 | 200 × 40 | 13,018 | **12,969** | 49 | 0.376 | beam, windows, local search |
| VFR200_40_5 | 200 × 40 | 12,835 | **12,772** | 63 | 0.491 | beam, windows, local search |
| VFR200_40_6 | 200 × 40 | 12,966 | **12,928** | 38 | 0.293 | beam, windows, local search |
| VFR200_40_7 | 200 × 40 | 13,040 | **12,973** | 67 | 0.514 | beam, windows, local search |
| VFR200_40_8 | 200 × 40 | 12,994 | **12,944** | 50 | 0.385 | beam, windows, local search |
| VFR200_40_9 | 200 × 40 | 12,919 | **12,853** | 66 | 0.511 | beam, windows, local search |
| VFR200_40_10 | 200 × 40 | 13,009 | **12,960** | 49 | 0.377 | beam, windows, local search |
| VFR300_40_1 | 300 × 40 | 17,954 | **17,836** | 118 | 0.657 | beam, windows, local search |
| VFR300_40_2 | 300 × 40 | 18,126 | **18,018** | 108 | 0.596 | beam, windows, local search |
| VFR300_40_3 | 300 × 40 | 18,131 | **17,966** | 165 | 0.910 | beam, windows, local search |
| VFR300_40_4 | 300 × 40 | 18,007 | **17,926** | 81 | 0.450 | beam, windows |
| VFR300_40_5 | 300 × 40 | 18,120 | **18,027** | 93 | 0.513 | beam, windows, local search |
| VFR300_40_6 | 300 × 40 | 18,095 | **17,927** | 168 | 0.928 | beam, windows, local search |
| VFR300_40_7 | 300 × 40 | 18,134 | **17,995** | 139 | 0.767 | beam, windows, local search |
| VFR300_40_8 | 300 × 40 | 18,019 | **17,890** | 129 | 0.716 | beam, windows, local search |
| VFR300_40_9 | 300 × 40 | 18,053 | **17,919** | 134 | 0.742 | beam, windows, local search |
| VFR300_40_10 | 300 × 40 | 18,060 | **17,923** | 137 | 0.759 | beam, windows, local search |
| VFR400_40_1 | 400 × 40 | 23,085 | **22,880** | 205 | 0.888 | beam, windows |
| VFR400_40_2 | 400 × 40 | 23,004 | **22,816** | 188 | 0.817 | beam, windows |
| VFR400_40_3 | 400 × 40 | 23,200 | **22,951** | 249 | 1.073 | beam, windows |
| VFR400_40_4 | 400 × 40 | 22,893 | **22,701** | 192 | 0.839 | beam, windows |
| VFR400_40_5 | 400 × 40 | 22,901 | **22,674** | 227 | 0.991 | beam, windows |
| VFR400_40_6 | 400 × 40 | 23,029 | **22,755** | 274 | 1.190 | beam, windows |
| VFR400_40_7 | 400 × 40 | 23,141 | **22,870** | 271 | 1.171 | beam, windows, local search |
| VFR400_40_8 | 400 × 40 | 23,004 | **22,782** | 222 | 0.965 | beam, windows |
| VFR400_40_9 | 400 × 40 | 23,220 | **22,977** | 243 | 1.047 | beam, windows |
| VFR400_40_10 | 400 × 40 | 23,278 | **23,080** | 198 | 0.851 | beam, windows |
| VFR500_40_1 | 500 × 40 | 28,046 | **27,668** | 378 | 1.348 | beam, windows |
| VFR500_40_2 | 500 × 40 | 28,280 | **27,944** | 336 | 1.188 | beam, windows |
| VFR500_40_3 | 500 × 40 | 28,194 | **27,803** | 391 | 1.387 | beam, windows |
| VFR500_40_4 | 500 × 40 | 28,327 | **27,980** | 347 | 1.225 | beam, windows |
| VFR500_40_5 | 500 × 40 | 28,268 | **27,980** | 288 | 1.019 | beam, windows, local search |
| VFR500_40_6 | 500 × 40 | 28,069 | **27,689** | 380 | 1.354 | beam, windows |
| VFR500_40_7 | 500 × 40 | 28,283 | **27,884** | 399 | 1.411 | beam, windows |
| VFR500_40_8 | 500 × 40 | 28,265 | **27,894** | 371 | 1.313 | beam, windows |
| VFR500_40_9 | 500 × 40 | 28,361 | **28,064** | 297 | 1.047 | beam, windows, local search |
| VFR500_40_10 | 500 × 40 | 28,296 | **27,967** | 329 | 1.163 | beam, windows |
| VFR600_40_1 | 600 × 40 | 33,337 | **33,101** | 236 | 0.708 | beam, windows |
| VFR600_40_2 | 600 × 40 | 33,097 | **32,976** | 121 | 0.366 | beam, windows |
| VFR600_40_3 | 600 × 40 | 33,357 | **32,992** | 365 | 1.094 | beam, windows, local search |
| VFR600_40_4 | 600 × 40 | 33,231 | **32,976** | 255 | 0.767 | beam, windows, local search |
| VFR600_40_5 | 600 × 40 | 33,087 | **32,647** | 440 | 1.330 | beam, windows |
| VFR600_40_6 | 600 × 40 | 33,342 | **33,214** | 128 | 0.384 | beam, windows, local search |
| VFR600_40_7 | 600 × 40 | 33,254 | **33,002** | 252 | 0.758 | beam, windows |
| VFR600_40_8 | 600 × 40 | 33,026 | **32,742** | 284 | 0.860 | beam, windows, local search |
| VFR600_40_9 | 600 × 40 | 33,159 | **32,970** | 189 | 0.570 | beam, windows |
| VFR600_40_10 | 600 × 40 | 33,153 | **32,915** | 238 | 0.718 | beam, windows, local search |
| VFR700_40_1 | 700 × 40 | 38,446 | **38,116** | 330 | 0.858 | beam, windows, local search |
| VFR700_40_2 | 700 × 40 | 38,210 | **37,997** | 213 | 0.557 | beam, windows, local search |
| VFR700_40_3 | 700 × 40 | 38,098 | **37,699** | 399 | 1.047 | beam, windows |
| VFR700_40_4 | 700 × 40 | 38,340 | **37,970** | 370 | 0.965 | beam, windows, local search |
| VFR700_40_5 | 700 × 40 | 38,201 | **38,021** | 180 | 0.471 | beam, windows |
| VFR700_40_6 | 700 × 40 | 38,108 | **37,658** | 450 | 1.181 | beam, windows, local search |
| VFR700_40_7 | 700 × 40 | 38,038 | **37,826** | 212 | 0.557 | beam, windows, local search |
| VFR700_40_8 | 700 × 40 | 38,501 | **38,456** | 45 | 0.117 | beam, windows, local search |
| VFR700_40_9 | 700 × 40 | 38,271 | **38,007** | 264 | 0.690 | beam, windows, local search |
| VFR700_40_10 | 700 × 40 | 38,406 | **38,257** | 149 | 0.388 | beam, windows, local search |
| VFR800_40_1 | 800 × 40 | 43,143 | **42,915** | 228 | 0.528 | beam, windows, local search |
| VFR800_40_2 | 800 × 40 | 43,243 | **43,115** | 128 | 0.296 | beam, windows, local search |
| VFR800_40_3 | 800 × 40 | 43,212 | **42,916** | 296 | 0.685 | beam, windows, local search |
| VFR800_40_4 | 800 × 40 | 43,346 | **43,035** | 311 | 0.717 | beam, windows, local search |
| VFR800_40_5 | 800 × 40 | 43,456 | **43,285** | 171 | 0.394 | beam, windows, local search |
| VFR800_40_6 | 800 × 40 | 43,226 | **43,051** | 175 | 0.405 | beam, windows, local search |
| VFR800_40_7 | 800 × 40 | 43,178 | **43,042** | 136 | 0.315 | beam, windows, local search |
| VFR800_40_8 | 800 × 40 | 43,308 | **42,973** | 335 | 0.774 | beam, windows, local search |
| VFR800_40_9 | 800 × 40 | 43,278 | **43,126** | 152 | 0.351 | beam, windows, local search |
| VFR800_40_10 | 800 × 40 | 43,267 | **43,063** | 204 | 0.471 | beam, windows, local search |
| VFR100_60_1 | 100 × 60 | 9,287 | **9,283** | 4 | 0.043 | memetic |
| VFR100_60_2 | 100 × 60 | 9,493 | **9,472** | 21 | 0.221 | memetic |
| VFR100_60_3 | 100 × 60 | 9,270 | **9,268** | 2 | 0.022 | memetic |
| VFR100_60_6 | 100 × 60 | 9,576 | **9,567** | 9 | 0.094 | memetic |
| VFR100_60_7 | 100 × 60 | 9,299 | **9,279** | 20 | 0.215 | memetic |
| VFR100_60_8 | 100 × 60 | 9,454 | **9,450** | 4 | 0.042 | memetic |
| VFR200_60_1 | 200 × 60 | 14,760 | **14,701** | 59 | 0.400 | beam, windows, local search |
| VFR200_60_2 | 200 × 60 | 14,751 | **14,735** | 16 | 0.108 | beam, windows, local search |
| VFR200_60_3 | 200 × 60 | 14,991 | **14,984** | 7 | 0.047 | beam, windows, local search |
| VFR200_60_4 | 200 × 60 | 14,818 | **14,789** | 29 | 0.196 | beam, windows, local search |
| VFR200_60_5 | 200 × 60 | 14,882 | **14,881** | 1 | 0.007 | beam, windows, local search |
| VFR200_60_6 | 200 × 60 | 14,782 | **14,776** | 6 | 0.041 | beam, windows, local search |
| VFR200_60_7 | 200 × 60 | 14,857 | **14,799** | 58 | 0.390 | beam, windows, local search |
| VFR200_60_8 | 200 × 60 | 14,756 | **14,703** | 53 | 0.359 | beam, windows, local search |
| VFR200_60_9 | 200 × 60 | 14,760 | **14,743** | 17 | 0.115 | beam, windows, local search |
| VFR200_60_10 | 200 × 60 | 14,783 | **14,725** | 58 | 0.392 | beam, windows, local search |
| VFR300_60_1 | 300 × 60 | 20,225 | **20,064** | 161 | 0.796 | beam, windows, local search |
| VFR300_60_2 | 300 × 60 | 20,039 | **19,938** | 101 | 0.504 | beam, windows, local search |
| VFR300_60_3 | 300 × 60 | 20,090 | **19,994** | 96 | 0.478 | beam, windows, local search |
| VFR300_60_4 | 300 × 60 | 20,114 | **19,915** | 199 | 0.989 | beam, windows, local search |
| VFR300_60_5 | 300 × 60 | 19,943 | **19,883** | 60 | 0.301 | beam, windows, local search |
| VFR300_60_6 | 300 × 60 | 20,023 | **19,909** | 114 | 0.569 | beam, windows, local search |
| VFR300_60_7 | 300 × 60 | 20,131 | **20,028** | 103 | 0.512 | beam, windows, local search |
| VFR300_60_8 | 300 × 60 | 20,118 | **19,980** | 138 | 0.686 | beam, windows, local search |
| VFR300_60_9 | 300 × 60 | 20,174 | **20,054** | 120 | 0.595 | beam, windows, local search |
| VFR300_60_10 | 300 × 60 | 20,133 | **19,975** | 158 | 0.785 | beam, windows, local search |
| VFR400_60_1 | 400 × 60 | 25,135 | **24,849** | 286 | 1.138 | beam, windows, local search |
| VFR400_60_2 | 400 × 60 | 25,222 | **24,941** | 281 | 1.114 | beam, windows, local search |
| VFR400_60_3 | 400 × 60 | 25,365 | **25,137** | 228 | 0.899 | beam, windows, local search |
| VFR400_60_4 | 400 × 60 | 25,374 | **25,103** | 271 | 1.068 | beam, windows, local search |
| VFR400_60_5 | 400 × 60 | 25,314 | **25,069** | 245 | 0.968 | beam, windows, local search |
| VFR400_60_6 | 400 × 60 | 25,043 | **24,857** | 186 | 0.743 | beam, windows, local search |
| VFR400_60_7 | 400 × 60 | 25,140 | **24,878** | 262 | 1.042 | beam, windows, local search |
| VFR400_60_8 | 400 × 60 | 25,265 | **25,007** | 258 | 1.021 | beam, windows, local search |
| VFR400_60_9 | 400 × 60 | 25,376 | **25,097** | 279 | 1.099 | beam, windows, local search |
| VFR400_60_10 | 400 × 60 | 25,355 | **25,080** | 275 | 1.085 | beam, windows, local search |
| VFR500_60_1 | 500 × 60 | 30,263 | **29,918** | 345 | 1.140 | beam, windows, local search |
| VFR500_60_2 | 500 × 60 | 30,289 | **29,936** | 353 | 1.165 | beam, windows, local search |
| VFR500_60_3 | 500 × 60 | 30,440 | **30,124** | 316 | 1.038 | beam, windows, local search |
| VFR500_60_4 | 500 × 60 | 30,448 | **30,067** | 381 | 1.251 | beam, windows, local search |
| VFR500_60_5 | 500 × 60 | 30,370 | **30,008** | 362 | 1.192 | beam, windows, local search |
| VFR500_60_6 | 500 × 60 | 30,496 | **30,113** | 383 | 1.256 | beam, windows, local search |
| VFR500_60_7 | 500 × 60 | 30,370 | **30,038** | 332 | 1.093 | beam, windows, local search |
| VFR500_60_8 | 500 × 60 | 30,389 | **30,048** | 341 | 1.122 | beam, windows, local search |
| VFR500_60_9 | 500 × 60 | 30,393 | **30,031** | 362 | 1.191 | beam, windows, local search |
| VFR500_60_10 | 500 × 60 | 30,481 | **30,106** | 375 | 1.230 | beam, windows, local search |
| VFR600_60_1 | 600 × 60 | 35,450 | **35,184** | 266 | 0.750 | beam, windows, local search |
| VFR600_60_2 | 600 × 60 | 35,450 | **35,175** | 275 | 0.776 | beam, windows, local search |
| VFR600_60_3 | 600 × 60 | 35,507 | **35,146** | 361 | 1.017 | beam, windows, local search |
| VFR600_60_4 | 600 × 60 | 35,454 | **35,173** | 281 | 0.793 | beam, windows, local search |
| VFR600_60_5 | 600 × 60 | 35,466 | **35,139** | 327 | 0.922 | beam, windows, local search |
| VFR600_60_6 | 600 × 60 | 35,370 | **35,076** | 294 | 0.831 | beam, windows, local search |
| VFR600_60_7 | 600 × 60 | 35,500 | **35,093** | 407 | 1.146 | beam, windows, local search |
| VFR600_60_8 | 600 × 60 | 35,368 | **35,145** | 223 | 0.631 | beam, windows, local search |
| VFR600_60_9 | 600 × 60 | 35,466 | **35,239** | 227 | 0.640 | beam, windows, local search |
| VFR600_60_10 | 600 × 60 | 35,366 | **35,210** | 156 | 0.441 | beam, windows, local search |
| VFR700_60_1 | 700 × 60 | 40,438 | **40,264** | 174 | 0.430 | beam, windows, local search |
| VFR700_60_2 | 700 × 60 | 40,568 | **40,138** | 430 | 1.060 | beam, windows, local search |
| VFR700_60_3 | 700 × 60 | 40,450 | **40,074** | 376 | 0.930 | beam, windows, local search |
| VFR700_60_4 | 700 × 60 | 40,472 | **40,292** | 180 | 0.445 | beam, windows, local search |
| VFR700_60_5 | 700 × 60 | 40,367 | **40,193** | 174 | 0.431 | beam, windows, local search |
| VFR700_60_6 | 700 × 60 | 40,396 | **40,261** | 135 | 0.334 | beam, windows, local search |
| VFR700_60_7 | 700 × 60 | 40,028 | **39,816** | 212 | 0.530 | beam, windows, local search |
| VFR700_60_8 | 700 × 60 | 40,650 | **40,472** | 178 | 0.438 | beam, windows, local search |
| VFR700_60_9 | 700 × 60 | 40,367 | **40,184** | 183 | 0.453 | beam, windows, local search |
| VFR700_60_10 | 700 × 60 | 40,480 | **40,305** | 175 | 0.432 | beam, windows, local search |
| VFR800_60_1 | 800 × 60 | 45,402 | **45,256** | 146 | 0.322 | beam, windows, local search |
| VFR800_60_2 | 800 × 60 | 45,551 | **45,291** | 260 | 0.571 | beam, windows, local search |
| VFR800_60_3 | 800 × 60 | 45,494 | **45,226** | 268 | 0.589 | beam, windows, local search |
| VFR800_60_4 | 800 × 60 | 45,454 | **45,279** | 175 | 0.385 | beam, windows, local search |
| VFR800_60_5 | 800 × 60 | 45,382 | **45,176** | 206 | 0.454 | beam, windows, local search |
| VFR800_60_6 | 800 × 60 | 45,384 | **45,259** | 125 | 0.275 | beam, windows, local search |
| VFR800_60_7 | 800 × 60 | 45,423 | **45,252** | 171 | 0.376 | beam, windows, local search |
| VFR800_60_8 | 800 × 60 | 45,465 | **45,305** | 160 | 0.352 | beam, windows, local search |
| VFR800_60_9 | 800 × 60 | 45,591 | **45,349** | 242 | 0.531 | beam, windows, local search |
| VFR800_60_10 | 800 × 60 | 45,304 | **45,156** | 148 | 0.327 | beam, windows, local search |

## How the results were checked

* Every sequence was recounted by the researcher's two programs when it was
  found, and again by me with three programs before it entered the ledger. One
  of the three is the checker from the beam search authors' own repository,
  compiled unchanged.
* Our recount programs reproduce every permutation in Brunner's version 12
  (228 large, 240 small), the 40 sequences in the paper's repository and every
  sequence in the Zenodo record of the memetic algorithm.
* Before the public table was pushed, all 240 rows of it were recounted once
  more from the published file.
* The check that counts is the list keeper's. He has entered 140 of the values
  in version 14 of the list.

## What went wrong

* **I predicted wrongly, several times.** I expected the first kernel to find
  records. I expected cooperation between its copies to help. I expected the
  margin to grow from 600 to 800 jobs and it did not. I called "beam, then local
  search" the main route to deeper results and it gained one to four units.
* **The prototype bug** described above would have ended the beam search line if
  the authors had not published their code.
* **I measured against the wrong reference twice**: first an old version of the
  list, then the list alone when a lower published value existed elsewhere.
* **A hand-copied table of bounds had two wrong values in ten.** Since then every
  bound in a report is printed by a script from the list file.
* **I misjudged the 100-job instances three times.** I forecast about 7,840 on
  VFR100_40_4 from a doubled population and got 7,845. I read a trace as saying
  the search should stay at a middle threshold, and the test of that came out
  worse. I took the 20-machine misses for a matter of short budgets, and longer
  local searches gained nothing on nine rows of nine.
* **Five results sat uncommitted for forty hours** in December because the
  researcher's session had stopped and nobody noticed. The card finished its
  queue and nothing was lost, but my own check for that day arrived a day late.
* **A rule missed by a hair.** The width rule failed by 0.0005 to 0.008 points.
  I kept the rule. A pass mark that moves when it is narrowly missed was not a
  pass mark.

## What is not claimed

* That any improved value is optimal. Nothing here proves a lower bound.
* That the values found after 11 December are records. They are candidates until
  the list's keeper has seen them.
* That the methods are new, or that a graphics card is the only way to run them.
* That the times are a benchmark. Most were taken on a shared card.
* That we are done on 100 jobs or on 100 × 20. Nineteen of those thirty rows are
  still above the best known.

## Reproducing it

The results are public: [github.com/baol/flowshop](https://github.com/baol/flowshop) holds one table with the
previous best known, our value, the gap and the job sequence for each of the 240
instances, so every makespan can be recomputed from the instance file.

In the project's repository (private for now), on the branch `records`:

* `reports/candidates/`: the ledger, every sequence, and `bar.csv` with the value
  to pass for each of the 240 large instances and where it comes from.
* `examples/flowshop_beam_gpu.rs`: the beam and the window beam.
  `examples/flowshop_gpu.rs`: the local search. `examples/flowshop_ma_gpu.rs`:
  the memetic algorithm.
* `scripts/verify_flowshop.py`, `scripts/pfsp_recount2.py`,
  `scripts/pfsp_dogs_check.rs`: three ways to recount a sequence.
* `PLAN-problems.md` and `reports/`: every decision, rule and result, dated,
  including the ones that were wrong.

## Credit

The instances are by Eva Vallada, Rubén Ruiz and Jose M. Framinan. The method is
by Luc Libralesso, Pablo Andres Focke, Aurélien Secardin and Vincent Jost, whose
decision to publish their code and their recorded runs made both our program and
our checks possible. The list we measured against is kept by Olivier Brunner, who
entered our values in it and holds the best values on 100 jobs; it
builds on Jan Gmys's summary. The memetic algorithm we followed, and its results,
are by J. A. Alejandro-Soto, Carlos Segura and Joel Antonio Trejo-Sanchez. The local search is
Rubén Ruiz and Thomas Stützle's iterated greedy with Éric Taillard's speed-up.

Sources and licences are listed in `THIRD-PARTY-NOTICES.md`.
