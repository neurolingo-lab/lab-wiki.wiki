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

Prefer `rsync` over `scp` for anything bigger than a few files: it skips files that are already up to date and can resume interrupted transfers. Mind the trailing `/` on the source: `figures/` copies the *contents*, `figures` copies the folder itself. Where data should live (workstation, NASAC, cluster home/scratch) is covered in [[Data storage and backups|Data-storage-and-backups]].

## Step 1: use keys instead of passwords

Generate a key pair once per laptop (just press Enter to accept the defaults; a passphrase is recommended):

```bash
ssh-keygen -t ed25519
```

Then give the *public* half (`~/.ssh/id_ed25519.pub`) to each machine. How depends on the machine:

- **Unige clusters**: keys are **not** read from `~/.ssh/authorized_keys` on the cluster. Upload the content of `id_ed25519.pub` in your profile on [my-account.unige.ch](https://my-account.unige.ch) (outsider accounts: applicant.unige.ch). It is synchronised to the clusters every ~5 minutes. The web interface accepts only **one** key: if you use several computers of your own, copy the key pair (both files) between them, or replace the uploaded key when you switch. Details: [Unige HPC doc: access the clusters](https://doc.eresearch.unige.ch/hpc/access_the_hpc_clusters).
- **Lab workstation** (and any ordinary Linux machine):

  ```bash
  ssh-copy-id neurolingo      # works with the aliases defined below
  ```

  On Windows (PowerShell), `ssh-copy-id` doesn't exist; append the content of `id_ed25519.pub` to `~/.ssh/authorized_keys` on the workstation instead.

From now on you won't be asked for a password. Never share the private key (`~/.ssh/id_ed25519`, without `.pub`) with anyone, and never put it on a shared machine such as the workstation.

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

Now `ssh baobab`, `ssh neurolingo`, `rsync ... neurolingo:...`, `scp`, `git` and VS Code all understand the short names. The workstation IP changes from time to time: see [[Connecting to the lab workstation|Connecting-to-the-shared-compute-workstation]] for how to find the current one, and [[Who to ask for|Who-to-ask-for]] for who maintains it.

## mosh: SSH that survives sleep and bad Wi-Fi

A normal SSH session dies when your laptop sleeps, you change networks, or the train goes into a tunnel. [mosh](https://mosh.org/) ("mobile shell") reconnects automatically and also echoes your typing instantly on slow connections.

```bash
mosh neurolingo          # uses your ~/.ssh/config for login, then switches to mosh
```

Requirements and caveats:

- `mosh` must be installed on **both** ends (`brew install mosh`, `sudo apt install mosh`; on Windows use it through WSL).
- After the initial SSH login, mosh talks over UDP (first free port in 60001–60999, [mosh.org](https://mosh.org/)). This works on the Unige network/VPN, but **mosh cannot go through `ProxyJump`**: off-campus without VPN, use plain SSH.
- **Workstation only**: the cluster login nodes' firewall blocks incoming connections other than SSH ([Unige HPC doc](https://doc.eresearch.unige.ch/hpc/access_the_hpc_clusters)), so mosh won't connect there.
- mosh does not forward ports, so it can't be used for [[rsub|Editing-files-remotely]].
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
| `Permission denied (publickey)` | Key not installed (clusters: uploaded on my-account.unige.ch less than ~5 min ago; workstation: `ssh-copy-id` not run), or wrong `User` in the config |
| `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED` | The workstation IP was reassigned or the machine reinstalled. Confirm with the maintainer, then `ssh-keygen -R WORKSTATION_IP` |
| mosh hangs on `Connecting...` | UDP is blocked on that network (some guest Wi-Fi): fall back to `ssh` |
| `ssh -v neurolingo` | Verbose mode: shows which step fails |

## See also

- [[Your .bashrc|Customizing-your-bashrc]]: make every terminal on these machines start the way you like
- [[Editing files remotely|Editing-files-remotely]]: nano/vim, git, rsub for Sublime Text
- [[Sharing the workstation: htop, nice|Sharing-a-machine-htop-and-nice]]: check the machine before launching heavy work
- [[Cluster usage: jobs and billing|Cluster-usage-jobs-and-billing]]: long computations on the clusters

## References

- Unige HPC doc, access and SSH keys: <https://doc.eresearch.unige.ch/hpc/access_the_hpc_clusters>
- Unige HPC tutorial, SSH tunnelling and SOCKS proxy: <https://hpc-community.unige.ch/t/tutorial-ssh-tunneling-and-socks-proxy/1795>
- mosh: <https://mosh.org/>
- tmux cheat sheet: <https://tmuxcheatsheet.com/>
