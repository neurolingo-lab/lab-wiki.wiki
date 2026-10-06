# Sharing the workstation: htop, nice, and talking to each other

The lab workstation (24 cores, 128 GB RAM, see [[Connecting to the lab workstation|Connecting-to-the-shared-compute-workstation]]) is shared by the whole lab. It works well as long as everybody follows three habits:

1. **Look** at what is running before you start something heavy (`htop`).
2. **Be nice**: use only the resources you need, and lower your priority (`nice`) for long jobs.
3. **Talk**: if you need most of the machine, say so in the lab Teams channel before you start.

If you need the whole machine for days, that is what the [[clusters|Cluster-usage-jobs-and-billing]] are for.

## 1. Look: htop

```bash
htop
```

What you see:

- **Top bars**: one bar per CPU core (24 here), plus memory (`Mem`) and swap (`Swp`). If `Mem` is nearly full or `Swp` is in use, everyone's jobs slow down dramatically and the next big allocation may get killed.
- **Load average** (top right): roughly "number of cores busy". Below 24 the machine has spare capacity; well above 24, processes are queuing.
- **Process list**: `USER`, `NI` (niceness), `CPU%` (100% = one full core, so 800% = 8 cores), `MEM%`, `RES` (actual RAM used), `TIME+`.

Useful keys:

| Key | Action |
|---|---|
| `u` | show only one user's processes (e.g. yours) |
| `F6` or click a column header | sort by CPU, MEM, ... |
| `t` | tree view: see which processes your script spawned |
| `H` | hide user threads (makes the list readable) |
| `F8` | make the selected process nicer (lower priority). `F7` does the reverse and needs `sudo` |
| `F9` | kill the selected process (yours only) |
| `q` | quit |

Other quick checks:

```bash
w                    # who is logged in and since when
free -h              # memory overview
nvidia-smi           # GPU usage (memory, utilisation, which processes)
df -h /mnt/local_storage    # disk space on the shared drive
du -sh ~/*           # what in your home takes space
```

## 2. Use only what you need

The most common way to accidentally take over the machine is **not a big job but hidden multithreading**. numpy, scipy, scikit-learn, MNE and PyTorch all use every available core by default. Run 8 of those scripts at once (8 terminals, a bash loop with `&`, `multiprocessing`) and you ask for 8 × 24 = 192 threads on 24 cores: everything (including other people's work) slows down, often to slower than running serially. joblib's default `loky` backend avoids *over*-subscription by giving each worker `cpu_count() // n_jobs` threads ([joblib doc](https://joblib.readthedocs.io/en/stable/parallel.html#avoiding-over-subscription-of-cpu-resources)), but that still adds up to all 24 cores.

Decide how many cores you'll use, then set explicit limits:

```bash
# in the terminal before launching, or in your ~/.bashrc as a default
export OMP_NUM_THREADS=4 MKL_NUM_THREADS=4 OPENBLAS_NUM_THREADS=4
```

```python
# joblib: n_jobs workers × inner threads = cores used. Here 4 × 2 = 8 cores.
from joblib import Parallel, delayed, parallel_config
with parallel_config(backend="loky", inner_max_num_threads=2):
    Parallel(n_jobs=4)(delayed(process_subject)(s) for s in subjects)

# limit BLAS/OpenMP threads for one block of code
from threadpoolctl import threadpool_limits
with threadpool_limits(limits=4):
    W = X.T @ X

# PyTorch, MNE
import torch; torch.set_num_threads(4)
mne.decoding.cross_val_multiscore(..., n_jobs=4)
```

Memory: check the `RES` of one job in `htop` before launching ten of them. If one subject needs 12 GB, ten in parallel need 120 GB, which is the whole machine.

To put a hard memory cap on a run (it gets killed instead of the machine swapping):

```bash
systemd-run --user --scope -p MemoryMax=32G python big_script.py
```

(This should work on the workstation's Ubuntu; test it on a small job first.)

See [[One-machine parallelism in Python|One‐machine-parallelism-in-Python]] for a fuller treatment.

## 3. Be nice: lower your priority

`nice` runs a program with lower CPU priority. When the machine is idle, your job still gets all the CPU it asks for. When someone else needs CPU, the scheduler serves them first. **There is no cost to you on a quiet machine, so make it the default for anything long.**

```bash
nice -n 19 python run_decoding.py      # 19 = nicest (lowest priority), 0 = default
nice -n 10 uv run python preprocess.py

renice -n 19 -p 12345                  # lower the priority of an already-running process (PID from htop)
renice -n 19 -u $USER                  # ... or of all your processes

ionice -c 3 rsync -a /big/data/ /mnt/local_storage/data/   # same idea for disk-heavy copies
```

Notes:

- You can always make your own processes *nicer*; making them less nice again requires `sudo`. Don't do that.
- `nice` affects CPU only, not memory. A nice job that eats 120 GB still blocks everyone.
- `ionice` only has an effect with the BFQ (or old CFQ) disk scheduler; check with `cat /sys/block/*/queue/scheduler`. On NVMe drives (scheduler `none`) it is ignored, so plan big copies for quiet times instead.

## 4. Talk to each other

A suggested convention (adjust as a lab):

- Using **more than about half the cores or RAM** for more than a couple of hours, or **the GPU** for a long training run: post in the lab Teams channel first: what, roughly how much, until when.
- Before killing or renicing someone else's process (with `sudo`): contact them first. Only do it without asking if the machine is unusable and they cannot be reached, then tell them afterwards.
- Something stuck under your name that you don't recognise? Check `htop` tree view, then ask.
- Disk almost full? Clean your own folders first, then post in the channel. Data should not live on the workstation long-term: see [[Data storage and backups|Data-storage-and-backups]].

These complement the workstation rules (storage, `sudo`, resources, fixing problems) in [[Accessing the lab workstation remotely|Accessing-lab-workstation(s)-remotely]]. For workstation access, see [[Who to ask for|Who-to-ask-for]].

## See also

- [[SSH and mosh|SSH-and-mosh]]: run long jobs inside `tmux` so they survive disconnection
- [[Your .bashrc|Customizing-your-bashrc]]: set thread-limit defaults once
- [[One-machine parallelism in Python|One‐machine-parallelism-in-Python]]: joblib, multiprocessing and when parallelism pays off
- [[Cluster usage: jobs and billing|Cluster-usage-jobs-and-billing]]: when the workstation isn't enough

## References

- htop: <https://htop.dev/> and `man htop`; `man nice`, `man renice`, `man ionice`
- joblib, avoiding over-subscription of CPU resources: <https://joblib.readthedocs.io/en/stable/parallel.html#avoiding-over-subscription-of-cpu-resources>
- threadpoolctl (limit BLAS/OpenMP threads from inside Python): <https://github.com/joblib/threadpoolctl>
