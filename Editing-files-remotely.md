# Editing files on remote machines

Your code runs on the workstation or the cluster, but you want to write it comfortably. Three approaches, from quickest to most robust. Most of us end up using all three.

| Approach | Best for | Setup |
|---|---|---|
| `nano` / `vim` in the terminal | Quick fix to a config file or job script | None |
| git: edit locally, push, pull remotely | Your analysis code (always) | A repo on GitHub |
| `rsub`: open a remote file in your local Sublime Text | Editing in a real editor without syncing | 5 minutes, once |

All three assume you can already `ssh neurolingo` / `ssh baobab` (see [[SSH and mosh|SSH-and-mosh]]).

## 1. Terminal editors: nano and vim

**nano** is the easiest: the shortcuts are written at the bottom of the screen (`^` means Ctrl).

```bash
nano job.sh
# Ctrl+O, Enter  -> save
# Ctrl+X         -> quit
# Ctrl+W         -> search
```

**vim** is more powerful but has a learning curve. Survival kit:

```
i        start typing (insert mode)
Esc      stop typing (back to normal mode)
:w       save
:q       quit            :wq  save and quit     :q!  quit without saving
/word    search          u    undo
```

Run `vimtutor` once for a 30-minute interactive tutorial. If you landed in vim by accident (e.g. during `git commit`), `Esc` then `:q!` gets you out. Set `export EDITOR=nano` in your [[.bashrc|Customizing-your-bashrc]] to avoid that.

## 2. git: write locally, run remotely

For analysis code this is the recommended workflow: the code lives in a git repository (in the [neurolingo-lab organisation](https://github.com/neurolingo-lab) or your own account), you edit it on your laptop with your usual editor, and the remote machine only ever *pulls*.

```bash
# once, on the remote machine
ssh neurolingo
git clone git@github.com:neurolingo-lab/my-project.git
cd my-project && uv sync          # create the environment from pyproject.toml / uv.lock

# every iteration, on your laptop
git commit -am "fix epoch rejection threshold"
git push

# on the remote machine
git pull
uv run python scripts/preprocess.py
```

Why this is worth the extra step:

- Every result you produce corresponds to a commit: you can always tell which version of the code generated a figure (`git log`, `git rev-parse HEAD` in your logs).
- No "which copy is the latest?" between laptop, workstation and cluster.
- Your code is backed up and shareable.

Tips:

- To `git pull` from GitHub on the remote machine, either add an SSH key on that machine to your GitHub account (`ssh-keygen` there, then paste `~/.ssh/id_ed25519.pub` in GitHub > Settings > SSH keys), or forward your laptop's key with `ForwardAgent yes` in the `Host` entry of your `~/.ssh/config`. On the shared workstation prefer a dedicated key: a forwarded agent can be used by anyone with root while you are connected, and everyone has `sudo` there.
- Never commit data or large outputs. Add them to `.gitignore`.
- Small change you want to test before committing? That's what rsub is for.

## 3. rsub: open remote files in your local Sublime Text

`rsub` lets you type `rsub file.py` **in the remote terminal** and have the file open in **Sublime Text on your laptop**. Saving in Sublime writes the file back to the remote machine. It works by tunnelling a small editing protocol (the `rmate` protocol) through your SSH connection.

### Setup (once)

**On your laptop**

1. In Sublime Text: `Ctrl/Cmd+Shift+P` > *Package Control: Install Package* > **RemoteSubl**.
2. In `~/.ssh/config`, add a `RemoteForward` line to the hosts you'll edit on. **Pick your own port number** (e.g. 52700 + something personal), see the warning below:

```
Host neurolingo
    HostName WORKSTATION_IP
    User YOUR_WORKSTATION_USERNAME
    RemoteForward 52731 localhost:52698   # remote port 52731 -> Sublime on your laptop (52698)
```

**On the remote machine**

```bash
uv tool install rmate                     # installs the `rmate` command in ~/.local/bin
echo 'export RMATE_PORT=52731' >> ~/.bashrc      # same number as in your ssh config
echo "alias rsub='rmate'" >> ~/.bashrc
source ~/.bashrc
```

### Use

```bash
ssh neurolingo        # must be a new connection, so the RemoteForward is active
rsub analysis.py      # opens in Sublime on your laptop; Ctrl/Cmd+S saves to the workstation
```

> **Why your own port on the workstation?** The default rsub port (52698) is the same for everyone. If two lab members are connected with the default port, the second forward fails (with only a one-line warning at login) and **`rsub` opens that person's files in the other person's Sublime**. A personal port avoids this. On the clusters the same applies, with many more users.

Troubleshooting:

- `Warning: remote port forwarding failed for listen port ...` at login: someone (or one of your older sessions) is already using that port. Close your other sessions or pick another number.
- Nothing happens on `rsub`: is Sublime open? Is this SSH session new since you edited the config?
- Doesn't work with `mosh` (mosh cannot forward ports): use plain `ssh` for the session where you rsub.

## Alternatives

- **VS Code Remote-SSH** opens a whole remote folder in VS Code (file tree, terminal, debugger, Jupyter). Very comfortable on the workstation. On the cluster, run it only against a compute node allocation, not the login node, since its server process uses noticeable CPU and RAM. See the Unige HPC doc for OpenOnDemand's browser VS Code: <https://doc.eresearch.unige.ch/hpc/how_to_use_openondemand>.
- **sshfs** mounts a remote folder on your laptop. Convenient, but slow and fragile on unstable connections.

## Further reading

- RemoteSubl: <https://github.com/randy3k/RemoteSubl>
- rmate (Python version, installed above): <https://pypi.org/project/rmate/>
- Pro Git book (free): <https://git-scm.com/book>
