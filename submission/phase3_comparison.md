# Phase 3 — Comparison Writeup

Copy this file to `submission/phase3_comparison.md`, fill in every answer slot, and commit it:

```bash
cp phase-3-mapreduce-spark/comparison_template.md submission/phase3_comparison.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**, they are how the
grader finds your answers. Anything you write outside the markers is ignored, so add extra
prose, tables or images freely.

Numbers in section 1 must **match `submission/phase3_report.json`** — copy them across, do not
retype from memory; they are checked against it.

---

## 1. Facts from your runs

Numbers only (e.g. `12`, `20.3`, `0.041`).

| | Value |
|---|---|
| Map tasks in the cloud job (`mapreduce.num_splits`) | <!--answer:num_map_tasks-->12<!--/answer--> |
| Reduce tasks in the cloud job (`mapreduce.num_reducers`) | <!--answer:num_reduce_tasks-->4<!--/answer--> |
| Cloud MapReduce wall time, seconds (`mapreduce.cloud_elapsed_s`) | <!--answer:cloud_elapsed_s-->26.3<!--/answer--> |
| Local single-process wall time, seconds (`mapreduce.local_elapsed_s`) | <!--answer:local_elapsed_s-->0.035<!--/answer--> |
| Spark wall time for the `collect`, seconds (`tfidf.spark_elapsed_s`) | <!--answer:spark_elapsed_s-->15.6<!--/answer--> |
| Number of **stages** in the Spark job (read off notebook 2b / 3a) | <!--answer:num_stages-->4<!--/answer--> |
| Task **retries** you counted in your `--chaos` run (0 if none happened) | <!--answer:chaos_retries-->3<!--/answer--> |

**Explain the timings.** The three wall times above cover the same 60 documents, but not the
same job: the single-process run and the cloud MapReduce are *the same word count*; Spark's
time is for *TF-IDF*, which is more work (two `reduceByKey`s and a `join`). Rank the three and
explain what each is spending its time on. Say which comparison is like-for-like, and what the
Spark number — a heavier job, on one machine — tells you about where the cloud job's time goes.
(~80 words)

<!--answer:timing_explanation-->
Local Word Count was fastest (0.035 s), followed by Spark TF-IDF (15.6 s) and Cloud MapReduce (26.3 s). Local and cloud Word Count are directly comparable because they perform the same task. Local processing avoids network overhead. Spark spends time on two `reduceByKey` operations, a `join`, and shuffles. Even this heavier job ran faster on one machine, suggesting substantial cloud overhead from function calls, Cloud Storage I/O, workflow coordination, the map-reduce barrier, and retry backoff on this small dataset.
<!--/answer-->

**What the counts tell you.** From your stage count: how many shuffles did the Spark job have,
and which operations in `spark_tfidf.py` caused them? From your retry count: roughly what
fraction of the 16 task attempts was retried, and is that what `--chaos 0.3` should produce?
(~50 words)

<!--answer:counts_interpretation-->
The Spark job had 4 stages and 3 shuffles, caused by two `reduceByKey` operations (for TF and DF) and one `join` (combining TF and DF).

The Cloud MapReduce job had 3 retries out of 16 tasks, approximately 19%. Although `--chaos 0.3` specifies a 30% failure probability per attempt, the lower observed rate is reasonable given the small sample size and randomness.
<!--/answer-->

---

## 2. Spark: transformations, actions, lineage

**Transformations vs actions.** Go through `spark_tfidf.py` and the notebook's Spark cells.
Name each RDD operation and say whether it is a transformation or an action. What happened
when you ran `build_tfidf_rdd` — and what happened when you ran `collect`? (~60 words)

<!--answer:transformations_vs_actions-->
### 1. RDD Operation Classification

- **Transformations:** `flatMap`, `map`, `reduceByKey`, `join`
- **Action:** `collect`

### 2. When `build_tfidf_rdd()` was called

**In short, this step defines what to compute.** It connects transformations to build the RDD lineage (execution plan) for TF-IDF computation. No actual computation takes place at this stage.

### 3. When `collect()` was called

**In short, this step executes the defined computation and retrieves the results.** As an action, `collect()` triggers Spark to execute the lineage through stages and tasks, then brings the final TF-IDF results back to the driver.
<!--/answer-->

**Lineage and recovery.** Using the lineage you printed in 2b and the timeline in 3a: if the
worker holding one output partition of the *first* `reduceByKey` died, what would Spark have
to recompute, and what could it reuse? Name the stage or shuffle boundary where the recovery
starts. (~50 words)

<!--answer:lineage_recovery-->
Recovery starts at the first shuffle boundary (`ShuffledRDD[3]`). Spark can rebuild the lost TF partition using surviving shuffle blocks, while reusing unaffected partitions. If required shuffle blocks were also lost, it would rerun the necessary upstream map tasks. It would not need to restart the whole job.
<!--/answer-->

---

## 3. Your cloud MapReduce, mapped onto Hadoop

Name the GCP service or file that played each role (one line each):

- **JobTracker** (schedules tasks, waits for the map phase, retries failures):
  <!--answer:role_jobtracker-->Cloud Workflows (`workflow.yaml`) — Manages Map/Reduce tasks, waits for all Map tasks to finish, and retries failed tasks.<!--/answer-->
- **Workers** (run your map and reduce code):
  <!--answer:role_workers-->Cloud Run function `mr-worker` (`main.py`) — Runs the Map and Reduce code.<!--/answer-->
- **HDFS** (holds inputs, shuffle files, outputs):
  <!--answer:role_hdfs-->Google Cloud Storage (GCS) — Stores input data, shuffle files, and final results.<!--/answer-->
- **Partitioner** (decides which reducer owns a key):
  <!--answer:role_partitioner-->The `partition()` function in `mapreduce.py` — Decides which reducer handles each word.<!--/answer-->

**The barrier.** There is no explicit "wait for all mappers" step in `workflow.yaml`. Where,
exactly, is the barrier between the map and reduce phases — which construct provides it?
(~30 words)

<!--answer:barrier_location-->
There is no explicit barrier command in `workflow.yaml`. Instead, the `parallel` construct in `map_phase` acts as the barrier. It waits for all Map tasks to finish before `reduce_phase` can begin.
<!--/answer-->

**Idempotence.** The workflow retries a task that failed. Why is that safe with the worker as
written, and what would go wrong if `run_map` *appended* its pairs to the shuffle file instead
of overwriting it? (~60 words)

<!--answer:idempotence-->
Idempotence means that running the same task multiple times produces the same result.

In our code, `run_map()` overwrites the existing shuffle files instead of adding new data. Therefore, retrying a failed task does not create duplicate data, making retries safe.

If `run_map()` appended pairs instead, retries could duplicate (word, 1) pairs in the shuffle files. Reducers would count these duplicates, producing incorrect results.
<!--/answer-->

**The chaos run.** What did you see in the execution log and in Logs Explorer when you ran
with `--chaos 0.3`? Did the job still succeed, and was the final answer still identical to the
local reference? (~50 words)

<!--answer:chaos_observations-->
With `--chaos 0.3`, the Workflows execution log showed failed tasks being retried. Cloud Logging showed three failed requests with HTTP 503 and 16 successful requests with HTTP 200, indicating three retries. The workflow still finished with `SUCCEEDED`, and `matches_local` was `true`. This showed that retries allowed the job to recover from failures without changing the final word counts.
<!--/answer-->
