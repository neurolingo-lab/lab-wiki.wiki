# Cluster usage: running many jobs, and what it costs

Practical companion to [[The Unige clusters|Unige-Clusters]] (what a cluster is, partitions, storage, software) and [[Cluster parallelism in Python|Cluster-parallelism-in-Python]] (splitting a Python computation into chunks). This page covers: where the official docs are, everyday commands, bash patterns to launch many jobs, and **billing**, since cluster time is no longer free.

## Official documentation (bookmark these)

| What | Link |
|---|---|
| Unige HPC documentation (start page) | <https://doc.eresearch.unige.ch/hpc/start> |
| Slurm: submitting and managing jobs | <https://doc.eresearch.unige.ch/hpc/slurm> |
| Accounting: checking usage | <https://doc.eresearch.unige.ch/hpc/accounting> |
| Cost model | <https://doc.eresearch.unige.ch/hpc/hpc_clusters#cost_model> |
| FAQ: cost | <https://doc.eresearch.unige.ch/hpc/faq#cost> |
| HPC community forum (announcements, maintenance, help) | <https://hpc-community.unige.ch> |
| OpenOnDemand (Jupyter / VS Code / desktop in the browser) | <https://doc.eresearch.unige.ch/hpc/how_to_use_openondemand> |

Maintenance announcements are posted on the forum; if `ssh baobab` fails, check there before debugging your setup, and try `yggdrasil` or `bamboo` meanwhile.

## Everyday commands

```bash
sbatch job.sh                 # submit a batch job
squeue -u $USER               # my queued and running jobs
scancel 123456                # cancel a job (scancel -u $USER: all my jobs)
sinfo -s                      # partitions and how busy they are
salloc -p debug-cpu -c 2 --mem=4G -t 00:15:00   # short interactive session to test things

# After a job: how long it ran, how much memory it actually used vs requested
sacct -j 123456 --format=JobID,JobName,State,Elapsed,AllocCPUS,TotalCPU,ReqMem,MaxRSS
seff 123456                   # same as a one-screen efficiency summary, if available
```

**Always test on `debug-cpu` (or `debug-gpu`) with one subject first.** It starts almost immediately and catches path and environment errors before you queue 100 jobs.

## Python environments in jobs (uv)

We manage Python with [uv](https://docs.astral.sh/uv/). On the cluster:

```bash
# once, on a login node
curl -LsSf https://astral.sh/uv/install.sh | sh
echo 'export UV_CACHE_DIR="$HOME/scratch/.cache/uv"' >> ~/.bashrc   # home quota is small
cd ~/my-project && uv sync          # builds .venv from pyproject.toml + uv.lock
```

In job scripts, use `uv run --frozen python ...` so the job uses exactly the locked environment and never tries to modify it while 50 array tasks start at once. If imports are very slow on the shared filesystem, see the archive trick in [[The Unige clusters|Unige-Clusters]].

## Running many jobs from bash

### Pattern 1: job array over subjects (default choice)

One script, one task per line of `subjects.txt`. Slurm handles the queueing.

`subjects.txt`:
```
sub-01
sub-02
sub-03
```

`preproc.sh`:
```bash
#!/bin/bash
#SBATCH --job-name=preproc
#SBATCH --partition=shared-cpu
#SBATCH --time=02:00:00
#SBATCH --cpus-per-task=4
#SBATCH --mem=16G
#SBATCH --output=logs/%x_%A_%a.out     # %x job name, %A array id, %a task index

set -euo pipefail
subject=$(sed -n "${SLURM_ARRAY_TASK_ID}p" subjects.txt)
echo "task ${SLURM_ARRAY_TASK_ID} -> ${subject} on $(hostname), commit $(git rev-parse --short HEAD)"

export OMP_NUM_THREADS=$SLURM_CPUS_PER_TASK MKL_NUM_THREADS=$SLURM_CPUS_PER_TASK
uv run --frozen python scripts/preprocess.py --subject "$subject"
```

Submit, sizing the array from the file and running at most 10 tasks at a time (`%10`):

```bash
mkdir -p logs
sbatch --array=1-$(wc -l < subjects.txt)%10 preproc.sh
```

Re-run only the tasks that failed:

```bash
sacct -j 123456 --format=JobID,State -n | grep -E "FAILED|TIMEOUT|OUT_OF_ME"
sbatch --array=3,7,12 preproc.sh
```

### Pattern 2: loop over a parameter grid

When tasks differ by more than one parameter, pass arguments to a generic script:

`run_one.sh`:
```bash
#!/bin/bash
#SBATCH --partition=shared-cpu
#SBATCH --time=01:00:00
#SBATCH --cpus-per-task=2
#SBATCH --mem=8G
#SBATCH --output=logs/%x_%j.out
set -euo pipefail
subject=$1; model=$2
uv run --frozen python scripts/fit.py --subject "$subject" --model "$model"
```

`submit_all.sh`:
```bash
#!/bin/bash
for subject in $(cat subjects.txt); do
    for model in ridge banded; do
        sbatch --job-name="${model}_${subject}" run_one.sh "$subject" "$model"
    done
done
```

Fine for tens of jobs. For hundreds, convert the grid to a table (one line per combination) and use Pattern 1: it is much lighter on the scheduler and easier to monitor and re-run.

### Pattern 3: chain steps with dependencies

Run the group analysis only once all subjects are preprocessed:

```bash
jid=$(sbatch --parsable --array=1-$(wc -l < subjects.txt)%10 preproc.sh)
sbatch --dependency=afterok:${jid} group_stats.sh
```

`afterok` waits for every array task to succeed; if one fails, the dependent job stays pending (`DependencyNeverSatisfied`) and must be cancelled.

## Billing

Since January 2025, cluster usage is billed to the PI's account. Usage is converted into **billing units (BU)**, roughly "CPU-hour equivalents":

| Resource | Cost per hour |
|---|---|
| 1 CPU core | 1 BU |
| 1 GB RAM | 0.25 BU |
| 1 GPU | depends on model (e.g. 1 A100 = 5 BU) |

Example from the docs: 2 cores + 20 GB + 1 A100 = 2 + 5 + 5 = 12 BU/h. Exact current weights per partition: `scontrol show partition shared-cpu | grep TRESBillingWeights`.

Key points:

- **You pay for what you request, not what you use.** Slurm bills the allocated cores, memory and GPUs for the elapsed time. Asking for `--mem=64G` costs 16 BU/h even if your script uses 4 GB. Check `MaxRSS` with `sacct`/`seff` on a test job and request ~20–30% above it. Likewise for `--cpus-per-task`: if your code is single-threaded, ask for 1.
- **Price**: about 0.0157 CHF per BU (invoices may show 0.02 because of rounding).
- **Free allocation**: the 2025 announcement gave each PI the first 100,000 CPU hours and 500 GPU hours per year for free. Groups owning private nodes get extra credit. Check the current numbers with `ug_billing_synthesis`.
- **Billing year**: invoices are sent at the end of November and counters are reset, so a billing year runs **1 December → 30 November**. That's why usage queries below start on December 1st.

Order of magnitude: 100 subjects × 4 h × (4 cores + 16 GB = 8 BU/h) = 3,200 BU ≈ 50 CHF. Cheap per analysis, but a few careless `--mem=200G` requests or forgotten GPU jobs add up quickly across the lab.

### Checking usage

Lab usage per person since the start of the billing year:

```bash
ug_slurm_usage_per_user --pi kazanina --start 2025-12-01 --all-users --aggregate
```

Update the start date after each reset (next one: 2026-12-01), or let bash compute it:

```bash
# in ~/.bashrc on the cluster: usage since the last December 1st
labusage() {
    local y=$(date +%Y)
    [ "$(date +%-m)" -lt 12 ] && y=$((y - 1))
    ug_slurm_usage_per_user --pi kazanina --start "${y}-12-01" --all-users --aggregate "$@"
}
```

Other useful variants:

```bash
ug_slurm_usage_per_user                                     # my own usage this month
ug_slurm_usage_per_user --pi kazanina --report-type account # lab total
ug_slurm_usage_per_user --pi kazanina --start 2025-12-01 --all-users --aggregate --cluster baobab
ug_billing_synthesis --pi kazanina                          # yearly: free credits, consumed, balance
```

Full options: `ug_slurm_usage_per_user -h`, and the [accounting documentation](https://doc.eresearch.unige.ch/hpc/accounting). Note that [OpenXDMoD](https://openxdmod.hpc.unige.ch/) shows CPU/GPU hours but not billing units, so it underestimates GPU and memory-heavy usage.

## Before you submit a big batch: checklist

- [ ] Tested one subject on `debug-cpu` and it finished correctly
- [ ] `--mem` and `--cpus-per-task` based on the test's `sacct`/`seff` output, not guessed
- [ ] `--time` realistic (a bit above the test run; shorter jobs also start sooner)
- [ ] Outputs go to scratch or your project folder, logs to `logs/`
- [ ] Array throttled (`%10`) if tasks read big files from the same disk
- [ ] Code committed, so results can be traced to a git commit
