# Editing files on remote machines

Your code runs on the workstation or the cluster, but you want to write it comfortably. Three approaches, from quickest to most robust. Most of us end up using all three.

| Approach | Best for | Setup |
|---|---|---|
| `nano` / `vim` in the terminal | Quick fix to a config file or job script | None |
| git: edit locally, push, pull remotely | Your analysis code (always) | A repo on GitHub |
| `rsub`: open a remote file in your local Sublime Text | Editing in a real editor without syncing | 5 minutes, once |

All three assume you can already `ssh neurolingo` / `ssh baobab` (see [[SSH, mosh and screen|SSH-mosh-and-screen]]).

## 1. Terminal editors: nano and vim

**nano** ([full manual](https://www.nano-editor.org/dist/latest/nano.html)) is the easiest: the shortcuts are written at the bottom of the screen (`^` means Ctrl).

```bash
nano job.sh
# Ctrl+O, Enter  -> save
# Ctrl+X         -> quit
# Ctrl+W         -> search
```

**vim** ([full documentation](https://vimhelp.org/), [user manual](https://vimhelp.org/usr_toc.txt.html)) is more powerful but has a learning curve. Survival kit:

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

- To `git pull` from GitHub on the remote machine, either add an SSH key on that machine to your GitHub account (`ssh-keygen` there, then paste `~/.ssh/id_ed25519.pub` in GitHub > Settings > SSH keys, see [GitHub: connecting with SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)), or forward your laptop's key with `ForwardAgent yes` in the `Host` entry of your `~/.ssh/config`. On the shared workstation prefer a dedicated key: a forwarded agent can be used by anyone with root while you are connected, and everyone has `sudo` there.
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

> **Why your own port on the workstation?** The default rsub port (52698) is the same for everyone. If two lab members are connected with the default port, the second person's forward fails (with only a one-line warning at login) and **their `rsub` sends the file to the first person's Sublime**. A personal port avoids this (the RemoteSubl README makes the same recommendation for shared servers). On the clusters the same applies, with many more users. The Python `rmate` reads the port from `RMATE_PORT` (or `rmate -p PORT`).

Troubleshooting:

- `Warning: remote port forwarding failed for listen port ...` at login: someone (or one of your older sessions) is already using that port. Close your other sessions or pick another number.
- Nothing happens on `rsub`: is Sublime open? Is this SSH session new since you edited the config?
- Doesn't work with `mosh` (mosh cannot forward ports): use plain `ssh` for the session where you rsub.

## Alternatives

- **VS Code Remote-SSH** ([documentation](https://code.visualstudio.com/docs/remote/ssh)) opens a whole remote folder in VS Code (file tree, terminal, debugger, Jupyter). Very comfortable on the workstation (VS Code setup: [[Getting started with Python|Getting-started-with-Python]]). Avoid leaving it attached to a cluster login node: its server process uses noticeable CPU and RAM on a machine shared by everyone.
- **OpenOnDemand** (all three clusters) gives JupyterLab and a remote desktop in your browser, running on a compute node: <https://doc.eresearch.unige.ch/hpc/how_to_use_openondemand>. See also [[The Unige clusters|Unige-Clusters]].
- **sshfs** ([project page](https://github.com/libfuse/sshfs)) mounts a remote folder on your laptop. Convenient, but slow and fragile on unstable connections.

## See also

- [[SSH, mosh and screen|SSH-mosh-and-screen]]: the `~/.ssh/config` aliases (`neurolingo`, `baobab`) used above
- [[Your .bashrc|Customizing-your-bashrc]]: where `EDITOR`, `RMATE_PORT` and aliases live
- [[Tips and tricks for coding in Python|Tips-and-Tricks-for-coding-in-Python]]: uv projects (`pyproject.toml`, `uv add`)
- [Sharing the workstation](https://github.com/neurolingo-lab/lab-wiki/wiki/Accessing-lab-workstation(s)-remotely#sharing-the-workstation-htop-nice-and-talking-to-each-other): run what you pulled with `nice` and sensible thread limits
- [[Cluster usage: jobs and billing|Cluster-usage-jobs-and-billing]]: the same git + uv workflow inside SLURM job scripts

## Full documentation

| Tool | Documentation |
|---|---|
| `nano` | [GNU nano manual](https://www.nano-editor.org/dist/latest/nano.html) |
| `vim` | [Vim help online](https://vimhelp.org/), [user manual](https://vimhelp.org/usr_toc.txt.html); built-in tutorial: run `vimtutor` |
| `git` | [git reference](https://git-scm.com/docs): [git clone](https://git-scm.com/docs/git-clone), [git commit](https://git-scm.com/docs/git-commit), [git push](https://git-scm.com/docs/git-push), [git pull](https://git-scm.com/docs/git-pull); [Pro Git book](https://git-scm.com/book) |
| GitHub SSH keys | [Connecting to GitHub with SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh) |
| `uv sync`, `uv run` | [uv CLI reference](https://docs.astral.sh/uv/reference/cli/), [uv projects](https://docs.astral.sh/uv/concepts/projects/) |
| `rsub` / RemoteSubl | [RemoteSubl](https://github.com/randy3k/RemoteSubl), [rmate (Python)](https://pypi.org/project/rmate/) |
| VS Code Remote-SSH | [Remote development using SSH](https://code.visualstudio.com/docs/remote/ssh) |
| `sshfs` | [sshfs](https://github.com/libfuse/sshfs) |

## References

- RemoteSubl (Sublime package, port and multi-user notes): <https://github.com/randy3k/RemoteSubl>
- rmate, Python version installed above: <https://pypi.org/project/rmate/>
- uv projects and `uv sync`: <https://docs.astral.sh/uv/concepts/projects/>
- Pro Git book (free): <https://git-scm.com/book>
