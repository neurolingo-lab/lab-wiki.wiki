# SSH and mosh: logging into remote machines

Everything we run on the lab workstation or the Unige clusters starts with a terminal on a remote machine. This page covers the 20% of SSH that you will use 95% of the time, plus `mosh` for connections that survive Wi-Fi drops, and `tmux` for jobs that survive you closing your laptop.

For workstation-specific details (IP, VPN, remote desktop) see [[Accessing the lab workstation remotely|Accessing-lab-workstation(s)-remotely]]. For the clusters, see [[The Unige clusters|Unige-Clusters]].

## SSH in one minute

`ssh` opens an encrypted terminal on another machine:

```bash
ssh myuser@login1.baobab.hpc.unige.ch
```

You type commands as if you were sitting at that machine. `exit` (or Ctrl+D) closes the session.

Copying files uses the same connection:

```bash
scp results.npy neurolingo:~/project/              # local -> remote
rsync -avP neurolingo:~/project/figures/ ./figures/ # remote -> local, resumable, only copies what changed
```

Prefer `rsync` over `scp` for anything bigger than a few files: it skips files that are already up to date and can resume interrupted transfers. Mind the trailing `/` on the source: `figures/` copies the *contents*, `figures` copies the folder itself.

## Step 1: use keys instead of passwords

Generate a key pair once per laptop (just press Enter to accept the defaults; a passphrase is recommended):

```bash
ssh-keygen -t ed25519
```

Then copy the *public* half to each machine you use:

```bash
ssh-copy-id myuser@login1.baobab.hpc.unige.ch
ssh-copy-id neurolingo      # works with the aliases defined below
```

From now on you won't be asked for a password. Never share or copy the private key (`~/.ssh/id_ed25519`, without `.pub`).

On Windows (PowerShell), `ssh-copy-id` doesn't exist; append the content of `~/.ssh/id_ed25519.pub` to `~/.ssh/authorized_keys` on the remote machine instead.

## Step 2: give your machines short names

Put this in `~/.ssh/config` on your laptop (create the file if needed):

```
Host baobab
    HostName login1.baobab.hpc.unige.ch
    User YOUR_CLUSTER_USERNAME

Host yggdrasil
    HostName login1.yggdrasil.hpc.unige.ch
    User YOUR_CLUSTER_USERNAME

Host bamboo
    HostName login1.bamboo.hpc.unige.ch
    User YOUR_CLUSTER_USERNAME

Host neurolingo
    HostName WORKSTATION_IP          # ask the workstation maintainer (see "Who to ask for")
    User YOUR_WORKSTATION_USERNAME
    # Uncomment if you are off-campus without VPN: hop through a cluster login node
    # ProxyJump baobab

# Applies to every host above
Host *
    ServerAliveInterval 60           # keep idle connections from being dropped
    ServerAliveCountMax 5
    AddKeysToAgent yes               # type your key passphrase once per session
```

Now `ssh baobab`, `ssh neurolingo`, `rsync ... neurolingo:...`, `scp`, `git` and VS Code all understand the short names.

## mosh: SSH that survives sleep and bad Wi-Fi

A normal SSH session dies when your laptop sleeps, you change networks, or the train goes into a tunnel. [mosh](https://mosh.org/) ("mobile shell") reconnects automatically and also echoes your typing instantly on slow connections.

```bash
mosh neurolingo          # uses your ~/.ssh/config for login, then switches to mosh
```

Requirements and caveats:

- `mosh` must be installed on **both** ends (`brew install mosh`, `sudo apt install mosh`; on Windows use it through WSL).
- mosh uses UDP ports 60000–61000 after the initial SSH login. This works on the Unige network/VPN, but **mosh does not support `ProxyJump`**: off-campus without VPN, use plain SSH.
- On the cluster login nodes, check `which mosh-server` before relying on it; mosh is mostly useful for the workstation.
- mosh keeps your *connection* alive, not your *programs* when you close the session. For that, use `tmux`.

## tmux: keep things running after you disconnect

If you start a 6-hour analysis in a plain SSH session and your connection drops, the analysis is killed. Run it inside `tmux` instead:

```bash
tmux new -s preproc      # start a named session
python run_preproc.py    # start your work
# press Ctrl+b, then d   -> detach; the session keeps running on the remote machine
exit                     # you can now log out safely

# later, from anywhere:
ssh neurolingo
tmux ls                  # list your sessions
tmux attach -t preproc   # get back to it
```

mosh + tmux is the comfortable combination for the workstation. On the clusters, long computations should go through `sbatch` rather than tmux, see [[Cluster usage: running many jobs and billing|Cluster-usage-jobs-and-billing]].

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| `Connection timed out` to the workstation | You are off the Unige network: turn on the VPN or use `ProxyJump` |
| `Permission denied (publickey)` | Key not copied with `ssh-copy-id`, or wrong `User` in the config |
| `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED` | The workstation IP was reassigned or the machine reinstalled. Confirm with the maintainer, then `ssh-keygen -R WORKSTATION_IP` |
| mosh hangs on `Connecting...` | UDP is blocked on that network (some guest Wi-Fi): fall back to `ssh` |
| `ssh -v neurolingo` | Verbose mode: shows which step fails |

## Further reading

- Unige HPC doc on access and SSH keys: <https://doc.eresearch.unige.ch/hpc/access_the_hpc_clusters>
- mosh: <https://mosh.org/>
- tmux cheat sheet: <https://tmuxcheatsheet.com/>
