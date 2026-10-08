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

- **Top bars**: one bar per CPU core (24 here), plus memory (`Mem`) and swap (`Swp`). In the default colours, CPU time of normal-priority processes is **green**, of niced (low-priority) processes **blue**, and kernel time **red** (see section 3). If `Mem` is nearly full or `Swp` is in use, everyone's jobs slow down dramatically and the next big allocation may get killed.
- **Load average** (top right): roughly "number of cores busy". Below 24 the machine has spare capacity; well above 24, processes are queuing.
- **Process list**: `USER`, `NI` (niceness, see section 3), `CPU%` (100% = one full core, so 800% = 8 cores), `MEM%`, `RES` (actual RAM used), `TIME+`.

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

### More cores is not always faster

Even a single script using all 24 cores is often a bad deal, for you and for everyone else. Parallel speed-up is **sublinear**:

- The serial part of the code doesn't speed up at all. Under Amdahl's law, code that is 90% parallel runs at most 3.1× faster on 4 cores, 4.7× on 8 and 7.3× on 24 ([Amdahl 1967](https://doi.org/10.1145/1465482.1465560); [Hill & Marty 2008](https://doi.org/10.1109/MC.2008.209)). Going from 8 to 24 cores triples what you block for a 1.5× gain at best.
- Every extra thread adds overhead: splitting the work, starting and synchronising threads, and competing for the same caches and memory bandwidth. Many array operations on medium-sized data are limited by memory bandwidth rather than arithmetic, so past a few threads they stop getting faster.
- With too many threads (or threads competing with other users' jobs), the overhead can dominate: the run takes **longer** than with fewer cores, sometimes longer than on a single core.

In practice:

- **Measure before choosing.** Time one representative step with 1, 2, 4, 8 threads and keep the point where the gain flattens:

  ```bash
  for n in 1 2 4 8 16; do
      echo "== $n threads"
      time OMP_NUM_THREADS=$n MKL_NUM_THREADS=$n OPENBLAS_NUM_THREADS=$n python my_step.py --subject sub-01
  done
  ```

- **For many independent subjects, folds or permutations, parallelise across them rather than inside them**: several jobs with 1–4 threads each scale much closer to linearly than one job with 24 threads.

### Set explicit limits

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

Every process has a **niceness** ([nice(1)](https://man7.org/linux/man-pages/man1/nice.1.html), [renice(1)](https://man7.org/linux/man-pages/man1/renice.1.html)), from −20 (highest priority) to 19 (lowest); normal processes start at 0. `nice` starts a program with a higher niceness, `renice` changes it for a running process.

How it works: when several processes want the same core, the Linux scheduler splits CPU time in proportion to a weight that depends on niceness. Each step costs about 10% of CPU relative to the others (a factor 1.25 per level, [kernel source](https://github.com/torvalds/linux/blob/master/kernel/sched/core.c)). Competing with a normal process, a nice-19 job gets about 1.5% of the core and a nice-10 job about 10% ([kernel docs](https://docs.kernel.org/scheduler/sched-nice-design.html)). When nobody else wants the core, the niced job still gets 100% of it.

So niceness costs you nothing on a quiet machine, and your job steps aside automatically as soon as someone else starts working. **Make it the default for anything long.** Child processes (joblib workers, `multiprocessing`) inherit the niceness of the script that starts them.

In `htop`, CPU time used by niced processes shows up in **blue** in the per-core bars (normal-priority time is green), and the `NI` column gives each process's niceness. A machine full of blue is busy but will make room for new work; a machine full of green means a new job has to share cores on equal terms.

### Caveat: on Linux, `nice` alone only counts inside your own session

Modern Linux kernels group processes for scheduling. With **autogrouping** (on by default in many distributions), each session (an SSH login, each `screen` window) is its own group, and CPU time is first shared *equally between groups*; niceness only ranks processes *within* a group. So `nice -n 19 python ...` makes your job yield to your other processes in the same session, but has **no effect** against a colleague's job running in their own session ([sched(7), "The autogroup feature"](https://man7.org/linux/man-pages/man7/sched.7.html)).

The fix is to lower the priority of the whole session, then launch as usual:

```bash
cat /proc/sys/kernel/sched_autogroup_enabled   # 1 = autogrouping is on
echo 19 > /proc/self/autogroup                 # this shell and everything it starts: lowest priority
cat /proc/self/autogroup                       # check, e.g. "/autogroup-1234 nice 19"
```

Do this at the start of the `screen` window where you run long jobs. In `htop`, `Shift+F8` does the same for the selected process's group. (If the workstation instead gives each user their own CPU cgroup, `cat /sys/fs/cgroup/user.slice/cgroup.subtree_control` lists `cpu`: CPU is then split fairly between users and niceness only ranks your own processes.) Using both `nice` and the autogroup setting is harmless, so do both.

### Commands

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
- `ionice` only has an effect with the `bfq` or `mq-deadline` disk schedulers ([kernel docs](https://docs.kernel.org/block/ioprio.html)); check with `cat /sys/block/*/queue/scheduler` (the active one is in brackets). With `none`, common on NVMe drives, it is ignored, so plan big copies for quiet times instead.

## 4. Talk to each other

A suggested convention (adjust as a lab):

- Using **more than about half the cores or RAM** for more than a couple of hours, or **the GPU** for a long training run: post in the lab Teams channel first: what, roughly how much, until when.
- Before killing or renicing someone else's process (with `sudo`): contact them first. Only do it without asking if the machine is unusable and they cannot be reached, then tell them afterwards.
- Something stuck under your name that you don't recognise? Check `htop` tree view, then ask.
- Disk almost full? Clean your own folders first, then post in the channel. Data should not live on the workstation long-term: see [[Data storage and backups|Data-storage-and-backups]].

These complement the workstation rules (storage, `sudo`, resources, fixing problems) in [[Accessing the lab workstation remotely|Accessing-lab-workstation(s)-remotely]]. For workstation access, see [[Who to ask for|Who-to-ask-for]].

## See also

- [[SSH and mosh|SSH-and-mosh]]: run long jobs inside `screen` so they survive disconnection
- [[Your .bashrc|Customizing-your-bashrc]]: set thread-limit defaults once
- [[One-machine parallelism in Python|One‐machine-parallelism-in-Python]]: joblib, multiprocessing and when parallelism pays off
- [[Cluster usage: jobs and billing|Cluster-usage-jobs-and-billing]]: when the workstation isn't enough

## Full documentation

| Tool | Documentation |
|---|---|
| `htop` | [htop(1)](https://manpages.ubuntu.com/manpages/noble/man1/htop.1.html) (all keys and columns), [htop.dev](https://htop.dev/) |
| `nice`, `renice` | [nice(1)](https://man7.org/linux/man-pages/man1/nice.1.html), [renice(1)](https://man7.org/linux/man-pages/man1/renice.1.html) |
| `ionice` | [ionice(1)](https://man7.org/linux/man-pages/man1/ionice.1.html), [kernel: I/O priorities](https://docs.kernel.org/block/ioprio.html) |
| Scheduler, autogroups | [sched(7)](https://man7.org/linux/man-pages/man7/sched.7.html), [kernel: nice levels](https://docs.kernel.org/scheduler/sched-nice-design.html) |
| `w`, `free`, `ps` | [w(1)](https://man7.org/linux/man-pages/man1/w.1.html), [free(1)](https://man7.org/linux/man-pages/man1/free.1.html), [ps(1)](https://man7.org/linux/man-pages/man1/ps.1.html) |
| `df`, `du` | [df(1)](https://man7.org/linux/man-pages/man1/df.1.html), [du(1)](https://man7.org/linux/man-pages/man1/du.1.html) |
| `nvidia-smi` | [nvidia-smi documentation](https://docs.nvidia.com/deploy/nvidia-smi/index.html) |
| `systemd-run` | [systemd-run(1)](https://man7.org/linux/man-pages/man1/systemd-run.1.html) |
| joblib, threadpoolctl | [joblib parallel](https://joblib.readthedocs.io/en/stable/parallel.html), [threadpoolctl](https://github.com/joblib/threadpoolctl) |
| PyTorch threads | [torch.set_num_threads](https://docs.pytorch.org/docs/stable/generated/torch.set_num_threads.html) |

## References

- htop: <https://htop.dev/> and `man htop`; `man nice`, `man renice`, `man ionice`
- Linux scheduler, nice levels: <https://docs.kernel.org/scheduler/sched-nice-design.html>; autogroups and task groups: `man 7 sched` (<https://man7.org/linux/man-pages/man7/sched.7.html>); weight table `sched_prio_to_weight` in <https://github.com/torvalds/linux/blob/master/kernel/sched/core.c>
- Amdahl, G. M. (1967). Validity of the single processor approach to achieving large scale computing capabilities. *AFIPS Spring Joint Computer Conference*. <https://doi.org/10.1145/1465482.1465560>
- Hill, M. D., & Marty, M. R. (2008). Amdahl's law in the multicore era. *Computer*, 41(7), 33–38. <https://doi.org/10.1109/MC.2008.209>
- joblib, avoiding over-subscription of CPU resources: <https://joblib.readthedocs.io/en/stable/parallel.html#avoiding-over-subscription-of-cpu-resources>
- threadpoolctl (limit BLAS/OpenMP threads from inside Python): <https://github.com/joblib/threadpoolctl>
