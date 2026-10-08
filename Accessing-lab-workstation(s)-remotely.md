# The NeuroLingo workstation

The lab has a common workstation now that we can use for heavier computational loads! Here we will discuss what the workstation is for, how to use access it, and some common rules for running tasks on the machine.

**Contact Berk if you would like access so he can make you can account on the machine, and tell you the IP address for the machine. The IP is omitted in this documentation for security.**

In the future if additional machines are purchased they will likely be accessible the same way.

## Use cases

The workstations are meant for workloads which are too heavy to run on a laptop, but are either too small-scale to merit the cluster, still being actively developed, or which require a graphical interface to run. In detail:

- If your workload only needs to be run on a one or two subjects, it is better to use a workstation to remove the overhead of requesting a cluster partition (`salloc` or `sbatch`), remotely accessing the allocation (`ssh` or [via your browser](https://hpc-community.unige.ch/t/tutorial-ssh-tunneling-and-socks-proxy/1795)), and ensuring the same environment is available there as on your local machine (`conda` or `venv`)

- If you are still actively developing the analysis pipeline and need to re-run the same data multiple time. This might happen if you're deciding which pre-processing steps you would like to apply, you are trying different analytical methods, or you are learning a new tool like MNE or FreeSurfer.

- You need to run a GUI to interact with the data. The Unige clusters do technically support GUI applications via X2Go remote desktops but I have never been able to get it running stably without seriously weird graphical error. Some examples are the FreeSurfer GUI for examining cortical reconstruction results, MNE data browsing, and the MNE co-registration GUI.

## Common rules for using a workstation

1. **Storage is precious, only use what you immediately need**. Please don't use the workstation to store all of your data in raw format, every intermediate processing step, and every output. You should only keep what you need for your current work on the machine, at least for the moment. 

    1a.In the future we will have a network data share which can be permanently mounted on the workstation. This is where your data should live. Until then, keep the data on your local machine and transfer what you need to/from the workstation.

2. **Admin rights on the machine are a privilege, not a right**. You will be able to install whatever software you like on the machine as all users have `sudo` rights, and can therefore use package managers (`apt`, `snap`, etc.) freely. You should ask yourself before running any `sudo` command _"Do I know how this will affect other users, and do I know how to undo it?"_, since sometimes breaking the machine's OS can require hours or days of fixing. If you are unsure of the answer to this question ask the workstation maintainer (currently Berk).

3. **Know what resources you are using, and be courteous to other users**. Before you run a job that could take several days, think about whether others will need the workstation and whether your job will take all of its resources. This is also a good time to learn how much memory, CPU and GPU your jobs actually use, so that you can later request only what you need on the cluster. How to check (`htop`, `nvidia-smi`), limit threads, lower your priority with `nice`, and when to warn the others: see [Sharing the workstation](#sharing-the-workstation-htop-nice-and-talking-to-each-other) below.

4. **Try to fix problems yourself before asking a maintainer**. If you run into issues of software not working, you should give your best effort to solve the problem by googling the error, problem, or crash thoroughly before asking for help. Often copy/pasting the error output along with a few keywords such as the software in question is enough to find a good solution. On the other hand **if you find a solution that requires you to install/remove packages, ask a maintainer first.**

Respecting these rules will reduce 90%+ of the problems we will have with the machine. Please read them carefully!

## Sharing the workstation: htop, nice, and talking to each other

The lab workstation (24 cores, 128 GB RAM, see [[Connecting to the lab workstation|Connecting-to-the-shared-compute-workstation]]) is shared by the whole lab. It works well as long as everybody follows three habits:

1. **Look** at what is running before you start something heavy (`htop`).
2. **Be nice**: use only the resources you need, and lower your priority (`nice`) for long jobs.
3. **Talk**: if you need most of the machine, say so in the lab Teams channel before you start.

If you need the whole machine for days, that is what the [[clusters|Cluster-usage-jobs-and-billing]] are for.

### 1. Look: htop

```bash
htop
```

What you see:

- **Top bars**: one bar per CPU core (24 here), plus memory (`Mem`) and swap (`Swp`). In the default colours, CPU time of normal-priority processes is **green**, of niced (low-priority) processes **blue**, and kernel time **red** (see *Be nice* below). If `Mem` is nearly full or `Swp` is in use, everyone's jobs slow down dramatically and the next big allocation may get killed.
- **Load average** (top right): roughly "number of cores busy". Below 24 the machine has spare capacity; well above 24, processes are queuing.
- **Process list**: `USER`, `NI` (niceness, see *Be nice* below), `CPU%` (100% = one full core, so 800% = 8 cores), `MEM%`, `RES` (actual RAM used), `TIME+`.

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

### 2. Use only what you need

The most common way to accidentally take over the machine is **not a big job but hidden multithreading**. numpy, scipy, scikit-learn, MNE and PyTorch all use every available core by default. Run 8 of those scripts at once (8 terminals, a bash loop with `&`, `multiprocessing`) and you ask for 8 × 24 = 192 threads on 24 cores: everything (including other people's work) slows down, often to slower than running serially. joblib's default `loky` backend avoids *over*-subscription by giving each worker `cpu_count() // n_jobs` threads ([joblib doc](https://joblib.readthedocs.io/en/stable/parallel.html#avoiding-over-subscription-of-cpu-resources)), but that still adds up to all 24 cores.

#### More cores is not always faster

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

#### Set explicit limits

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

### 3. Be nice: lower your priority

Every process has a **niceness** ([nice(1)](https://man7.org/linux/man-pages/man1/nice.1.html), [renice(1)](https://man7.org/linux/man-pages/man1/renice.1.html)), from −20 (highest priority) to 19 (lowest); normal processes start at 0. `nice` starts a program with a higher niceness, `renice` changes it for a running process.

How it works: when several processes want the same core, the Linux scheduler splits CPU time in proportion to a weight that depends on niceness. Each step costs about 10% of CPU relative to the others (a factor 1.25 per level, [kernel source](https://github.com/torvalds/linux/blob/master/kernel/sched/core.c)). Competing with a normal process, a nice-19 job gets about 1.5% of the core and a nice-10 job about 10% ([kernel docs](https://docs.kernel.org/scheduler/sched-nice-design.html)). When nobody else wants the core, the niced job still gets 100% of it.

So niceness costs you nothing on a quiet machine, and your job steps aside automatically as soon as someone else starts working. **Make it the default for anything long.** Child processes (joblib workers, `multiprocessing`) inherit the niceness of the script that starts them.

In `htop`, CPU time used by niced processes shows up in **blue** in the per-core bars (normal-priority time is green), and the `NI` column gives each process's niceness. A machine full of blue is busy but will make room for new work; a machine full of green means a new job has to share cores on equal terms.

#### Caveat: on Linux, `nice` alone only counts inside your own session

Modern Linux kernels group processes for scheduling. With **autogrouping** (on by default in many distributions), each session (an SSH login, each `screen` window) is its own group, and CPU time is first shared *equally between groups*; niceness only ranks processes *within* a group. So `nice -n 19 python ...` makes your job yield to your other processes in the same session, but has **no effect** against a colleague's job running in their own session ([sched(7), "The autogroup feature"](https://man7.org/linux/man-pages/man7/sched.7.html)).

The fix is to lower the priority of the whole session, then launch as usual:

```bash
cat /proc/sys/kernel/sched_autogroup_enabled   # 1 = autogrouping is on
echo 19 > /proc/self/autogroup                 # this shell and everything it starts: lowest priority
cat /proc/self/autogroup                       # check, e.g. "/autogroup-1234 nice 19"
```

Do this at the start of the `screen` window where you run long jobs. In `htop`, `Shift+F8` does the same for the selected process's group. (If the workstation instead gives each user their own CPU cgroup, `cat /sys/fs/cgroup/user.slice/cgroup.subtree_control` lists `cpu`: CPU is then split fairly between users and niceness only ranks your own processes.) Using both `nice` and the autogroup setting is harmless, so do both.

#### Commands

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

### 4. Talk to each other

A suggested convention (adjust as a lab):

- Using **more than about half the cores or RAM** for more than a couple of hours, or **the GPU** for a long training run: post in the lab Teams channel first: what, roughly how much, until when.
- Before killing or renicing someone else's process (with `sudo`): contact them first. Only do it without asking if the machine is unusable and they cannot be reached, then tell them afterwards.
- Something stuck under your name that you don't recognise? Check `htop` tree view, then ask.
- Disk almost full? Clean your own folders first, then post in the channel. Data should not live on the workstation long-term: see [[Data storage and backups|Data-storage-and-backups]].

### Full documentation (htop, nice, and friends)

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

### References (sharing the workstation)

- htop: <https://htop.dev/> and `man htop`; `man nice`, `man renice`, `man ionice`
- Linux scheduler, nice levels: <https://docs.kernel.org/scheduler/sched-nice-design.html>; autogroups and task groups: `man 7 sched` (<https://man7.org/linux/man-pages/man7/sched.7.html>); weight table `sched_prio_to_weight` in <https://github.com/torvalds/linux/blob/master/kernel/sched/core.c>
- Amdahl, G. M. (1967). Validity of the single processor approach to achieving large scale computing capabilities. *AFIPS Spring Joint Computer Conference*. <https://doi.org/10.1145/1465482.1465560>
- Hill, M. D., & Marty, M. R. (2008). Amdahl's law in the multicore era. *Computer*, 41(7), 33–38. <https://doi.org/10.1109/MC.2008.209>
- joblib, avoiding over-subscription of CPU resources: <https://joblib.readthedocs.io/en/stable/parallel.html#avoiding-over-subscription-of-cpu-resources>
- threadpoolctl (limit BLAS/OpenMP threads from inside Python): <https://github.com/joblib/threadpoolctl>


## Connecting via SSH (terminal access, data transfer)

> New to SSH? [[SSH, mosh and screen|SSH-mosh-and-screen]] covers keys, the `~/.ssh/config` file, `rsync`, `screen` and `mosh`. To edit code on the workstation from your laptop, see [[Editing files remotely|Editing-files-remotely]].

### Requirements

You will need to install an SSH client. You may also need to install the FortiClient VPN if you do not have an account on the Unige clusters.

- **MacOS and Linux**: You can use the inbuilt terminal SSH client on these systems without installing any additional software.
- **Windows**: Modern versions of Windows ship with a native SSH client for Powershell. This is the preferred option. If you open a Powershell prompt (not a command prompt!) running `ssh` should return a help dialog if it is available. If not, you should install [PuTTY, a well-established and stable client](https://en.wikipedia.org/wiki/PuTTY).

IP addresses on the Unige network are not available on the public internet. This means that **if you are not on the Unige network, you will need to be able to access the internal network remotely**. There are two ways to do this: using the FortiClient VPN to connect your compute to the internal network, or via the Unige clusters which are visible on the public net and also have internal network access.

If you do not have a cluster account (**do not create an account just for this**) you should install the [Unige client to connect to the internal network following this guide](https://plone.unige.ch/distic/pub/reseau/doc-vpn)

### Steps to access

If you are already on the Unige network, you can skip the first section.

#### Connecting to the internal network

Via FortiClient, all you need to do is activate your VPN connection through the client. You will then have access to the internal network.

Via the clusters, you will need to configure your SSH to use a feature called `ProxyJump`. This is a good opportunity to also configure automatic connections to the cluster. To do this, you will need to either create a config file or edit the existing one. On POSIX (MacOS, Linux) system this is found at `$HOME/.ssh/config`, while on windows it's found at `C:/Users/YOUR_USERNAME_HERE/.ssh/config`. In this file you will need to add the following lines:

```
Host yggdrasil
    HostName login1.yggdrasil.hpc.unige.ch
    User {YOUR CLUSTER USERNAME HERE}

Host baobab
    HostName login1.baobab.hpc.unige.ch
    User {YOUR CLUSTER USERNAME HERE}

Host bamboo
    HostName login1.bamboo.hpc.unige.ch
    User {YOUR CLUSTER USERNAME HERE}

Host neurolingo
    HostName {ASK NEUROLINGO MAINTAINER FOR IP}
    ProxyJump baobab  # This may sometimes need to be changed to bamboo or yggdrasil if baobab is undergoing maintenance
    User {YOUR USER NAME ON THE WORKSTATION}
```

The `ProxyJump` option when we define the `neurolingo` host tells SSH to first connect to the cluster, and then to make another connection from the cluster to the workstation. Your terminal will be tunneled through these connections securely.

This config file can be skipped, alternatively, and the ssh command can be directly told to jump through the cluster via `ssh -J {CLUSTER USER}@{CLUSTER ADDRESS} {WORKSTATION USER}@{WORKSTATION IP}`.

When you now connect via a jump host **you will be asked for a password twice. The first one is your cluster password, and the other your workstation password**.

#### Connecting to the workstation

At this point, you can connect to the workstation by simply running the command

```
$ ssh {WORKSTATION USERNAME}@{WORKSTATION IP}
```

or, if you have set up the config file as above

```
$ ssh neurolingo
```

## Connecting via Remote Desktop (GUI, full desktop)

Connecting via the remote desktop protocol (RDP) is slightly more involved than SSH but allows for running a full desktop environment on Ubuntu as you normally would if you were on the machine itself. The same issues of being inside/outside the Unige network apply here, and so we will need to install some additional tools to connect to the machine if we are outside the network.

### Requirements

1. RDP client
    - Windows: There is a built-in remote desktop client on Windows, so you will not need to install anything (search "remote desktop" in your search bar). The built-in client is no longer being updated but still works. Alternatively there is a [replacement offered by microsoft which you can download](https://learn.microsoft.com/en-us/azure/virtual-desktop/users/connect-remote-desktop-client?tabs=windows)
    - MacOS: You will need to install the [Windows App](https://apps.apple.com/us/app/windows-app/id1295203466?mt=12) from the Apple Store, which allows an RDP connection
    - Linux: [Remmina](https://remmina.org/) is a remote desktop client for all *nix OS flavors which allows for remote desktop connections

2. [`cloudflared`](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/) for connections outside the Unige network. You will use this command to create a tunnel to the workstation before connecting. You must install this if you want to connect while not on the Unige wifi.

### Setting up `cloudflared`

MacOS and Linux users, if following the installation steps for `cloudflared`, will have the command available from any terminal after installation.

Windows users will need to know where they placed the `.exe` for `cloudflared` as it will need to be called in the terminal from that path. For example, if it is in your documents folder you will need to call it as `C:\Users\USERNAME\Documents\cloudflared.exe [options and commands]`. 

Once the tool is installed, you will then connect to the tunnel with the command

```
cloudflared access rdp --hostname neurolingo.gercek.io --url rdp://localhost:5095
```

When you first set up the tunnel the command will open a browser window to log in to your GitHub account. After granting permission to the "NeuroLingo Workstations" app you will then be authenticated. **You must be a member of the neurolingo GitHub organization for the tunnel to work**. If you are not, you will not be able to access the workstation outside of the Unige network.

**This command must be run in a terminal every time you connect to the lab machine outside the Unige network.** Close the tunnel with CTRL + C when you are done with your remote desktop session.

### Setting up the remote desktop

You can now connect to the workstation either through the tunnel, if you set it up, or via the Unige network if you are on campus.

If you want to **connect on campus**, you can connect to `{MACHINE_IP_ADDRESS}:5095` as the host name. You will then be prompted for your login details on the workstation.

If you want to **connect outside campus** and have the tunnel set up, you will connect to `localhost:5095` instead. You will then also be prompted for your username and password.


## Mounting the NASAC on your session

First create a documents to store your UNIGE credentials:

```
nano .credentials_nasac # create and edit file

# the content should be organized like this:
username=yourUNIGEshortname
domain=isis.unige.ch
password=xxx

```
(Optional) create a directory for the mount

```
mkdir ~/data
```

Mount the NAS using this command

```
sudo mount -t cifs -o rw,vers=3.0,credentials=/home/PATH/TO/.credentials_nasac //nasac-m2.unige.ch/m-NeuroLingo /home/PATH/TO/DATA
```

## See also

- [[SSH, mosh and screen|SSH-mosh-and-screen]]: SSH keys and config, keeping long jobs alive with `screen`
- [[Your .bashrc|Customizing-your-bashrc]]: set thread-limit defaults once
- [[Editing files remotely|Editing-files-remotely]]: edit code locally, run it on the workstation
- [[One-machine parallelism in Python|One‐machine-parallelism-in-Python]]: joblib, multiprocessing and when parallelism pays off
- [[Cluster usage: jobs and billing|Cluster-usage-jobs-and-billing]]: when the workstation isn't enough
