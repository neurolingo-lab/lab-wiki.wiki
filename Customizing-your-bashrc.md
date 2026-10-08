# Your `~/.bashrc`: make every terminal work for you

`~/.bashrc` is a plain text file of shell commands that bash runs **every time you open an interactive terminal**. Anything you would otherwise retype at the start of each session (shortcuts, environment variables, settings) belongs there. Set it up once on each machine you use (laptop, workstation, cluster) and every session starts the way you like.

## How it works

- Edit it with any editor: `nano ~/.bashrc`.
- Changes apply to **new** terminals. To apply them to the current one: `source ~/.bashrc`.
- It is just bash: aliases, functions, `export VAR=...`, `if` blocks all work.
- Mess it up? Open the file and fix it, or start from Ubuntu's default with `cp /etc/skel/.bashrc ~/.bashrc`. Keep a backup before big edits (`cp ~/.bashrc ~/.bashrc.bak`).

### `.bashrc` vs `.bash_profile` (why your settings sometimes "don't load")

| File | Read by |
|---|---|
| `~/.bashrc` | interactive non-login shells (a new terminal tab on Linux) |
| `~/.bash_profile` or `~/.profile` | login shells, **which is what `ssh` gives you** |

On Ubuntu (the workstation) the default `~/.profile` already sources `~/.bashrc`, so everything just works. If your settings are ignored after `ssh` on another machine, add this to `~/.bash_profile`:

```bash
[ -f ~/.bashrc ] && source ~/.bashrc
```

On macOS the default shell is zsh: the equivalent file is `~/.zshrc`. Most of the content below works there unchanged.

Two consequences worth knowing:

- **`.bashrc` is also read by non-interactive SSH commands** (`ssh host cmd`, `scp`, `rsync`, `git` over SSH): bash sources it when started by the SSH daemon ([bash manual, "Invoked by remote shell daemon"](https://www.gnu.org/software/bash/manual/html_node/Bash-Startup-Files.html)). Anything that prints text or uses `bind` there can break `scp`/`rsync` or spam warnings. Ubuntu's default `.bashrc` (the workstation) starts with a guard that stops early in that case; on the clusters, add it yourself as the **first line**:

  ```bash
  [[ $- == *i* ]] || return     # not interactive: stop here
  ```

  and put your settings below it. **Exception:** if a job script does `source ~/.bashrc` to get your functions (as in the archive trick on [[The Unige clusters|Unige-Clusters]]), the guard makes it return immediately. Put those functions in a separate file, e.g. `~/.bash_functions`, and `source` that file both from `.bashrc` and from the job script.
- **SLURM batch scripts** starting with `#!/bin/bash` don't read your `.bashrc`, but by default they **inherit the environment of the shell you submit from** (`sbatch --export=ALL`, [Slurm doc](https://slurm.schedmd.com/sbatch.html#OPT_export)). So a job may work only because of something you happened to `export` before submitting. Put what the job needs (`module load`, `export ...`) in the job script itself; that also makes it reproducible for others. See also [[Unige clusters: conda environments in batch scripts|Unige-Clusters]].

## What's worth putting in there

A starting set, grouped by purpose. Copy what you like, then add your own.

### 1. A prompt that tells you where you are

When you have three terminals open on your laptop, the workstation and Baobab, typing `rm` in the wrong one is easy. Put the machine name, in colour, in your prompt:

```bash
# user@host:path (git-branch)$   host in green on the workstation, orange on clusters
__git_branch() { git branch --show-current 2>/dev/null | sed 's/.*/ (&)/'; }
case "$(hostname)" in
    *baobab*|*yggdrasil*|*bamboo*) HOSTCOL='\[\e[38;5;208m\]' ;;
    *)                             HOSTCOL='\[\e[32m\]' ;;
esac
PS1="\u@${HOSTCOL}\h\[\e[0m\]:\[\e[34m\]\w\[\e[33m\]\$(__git_branch)\[\e[0m\]\$ "
```

### 2. A history that remembers

```bash
HISTSIZE=100000                 # lines kept in memory
HISTFILESIZE=200000             # lines kept on disk
HISTCONTROL=ignoreboth:erasedups
HISTTIMEFORMAT='%F %T  '        # `history` shows when you ran each command
shopt -s histappend             # don't overwrite history when several terminals are open
PROMPT_COMMAND="history -a${PROMPT_COMMAND:+; $PROMPT_COMMAND}"   # save each command immediately

# Type the start of a command, then Up/Down to cycle through matching history only
bind '"\e[A": history-search-backward'
bind '"\e[B": history-search-forward'
```

Also learn **Ctrl+R**: type any part of an old command to find it.

### 3. Aliases: short names for long commands

```bash
alias ll='ls -lhF --color=auto'
alias la='ls -lhAF --color=auto'
alias ..='cd ..'
alias df='df -h'
alias du1='du -h --max-depth=1 | sort -h'      # what is taking space here?
alias gs='git status'
alias gl='git log --oneline --graph --decorate -20'

# SLURM (clusters only)
alias sq='squeue -u $USER -o "%.10i %.20j %.8T %.10M %.6C %.8m %R"'
# lab billing since Dec 1st: copy the `labusage` function from the "Cluster usage" wiki page
```

### 4. Small functions

```bash
mkcd() { mkdir -p "$1" && cd "$1"; }            # make a folder and enter it

# Who is using the workstation right now? Top 10 processes by CPU, with owner
hogs() { ps -eo user,pid,ni,%cpu,%mem,etime,comm --sort=-%cpu | head -n 11; }

# Extract any archive
extract() {
    case "$1" in
        *.tar.gz|*.tgz) tar xzf "$1" ;;
        *.tar.bz2)      tar xjf "$1" ;;
        *.tar)          tar xf "$1"  ;;
        *.zip)          unzip "$1"   ;;
        *.gz)           gunzip "$1"  ;;
        *) echo "don't know how to extract $1" ;;
    esac
}
```

### 5. Environment: paths, Python, editor

```bash
export PATH="$HOME/.local/bin:$PATH"   # where uv, rmate and other user tools live
export EDITOR=nano                     # used by git commit, crontab -e, etc. (or vim)

# Default thread count for numpy/MNE/scikit-learn on the shared workstation.
# Without this, every BLAS call grabs all 24 cores. Override per job when needed.
export OMP_NUM_THREADS=4 MKL_NUM_THREADS=4 OPENBLAS_NUM_THREADS=4
```

See [Sharing the workstation: htop, nice, and etiquette](https://github.com/neurolingo-lab/lab-wiki/wiki/Accessing-lab-workstation(s)-remotely#sharing-the-workstation-htop-nice-and-talking-to-each-other) for why the thread limit matters.

We use [uv](https://docs.astral.sh/uv/) to manage Python environments (see [[Getting started with Python|Getting-started-with-Python]]). Its installer may edit your shell profile to put `~/.local/bin` on your `PATH` ([uv installation doc](https://docs.astral.sh/uv/getting-started/installation/)); the `export PATH` line above does the same explicitly. uv's package cache (`~/.cache/uv`) can grow to many GB: run `uv cache prune` from time to time. Keep the cache on the same filesystem as your environments, otherwise uv has to copy files instead of linking them ([uv cache doc](https://docs.astral.sh/uv/concepts/cache/)).

### 6. Machine-specific blocks

The `case "$(hostname)"` pattern used for the prompt lets you keep **one** `.bashrc` for all machines (e.g. in a personal git repo) and switch behaviour per host:

```bash
case "$(hostname)" in
    *baobab*|*yggdrasil*|*bamboo*)
        alias sq='squeue -u $USER -o "%.10i %.20j %.8T %.10M %.6C %.8m %R"'
        ;;
    *)
        export OMP_NUM_THREADS=4 MKL_NUM_THREADS=4 OPENBLAS_NUM_THREADS=4
        ;;
esac
```

For cluster-specific shortcuts that unpack archived Python environments, see the `.bashrc` aliases and functions in [[The Unige clusters|Unige-Clusters]] (section *Using archives for faster python loading*).

## Keep it in sync across machines

Once you are happy with it, copy it to the other machines:

```bash
rsync -av ~/.bashrc baobab:~/
rsync -av ~/.bashrc neurolingo:~/
```

or keep your dotfiles in a small private git repository and `git pull` on each machine (see [[Editing files remotely|Editing-files-remotely]]).

## See also

- [[SSH, mosh and screen|SSH-mosh-and-screen]]: connecting to the machines this `.bashrc` lives on
- [Sharing the workstation: htop, nice](https://github.com/neurolingo-lab/lab-wiki/wiki/Accessing-lab-workstation(s)-remotely#sharing-the-workstation-htop-nice-and-talking-to-each-other): why the thread-limit defaults matter
- [[Cluster usage: jobs and billing|Cluster-usage-jobs-and-billing]]: the `labusage` function for checking the lab's cluster bill

## Full documentation

| Tool | Documentation |
|---|---|
| bash (everything) | [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html) |
| Startup files | [Bash Startup Files](https://www.gnu.org/software/bash/manual/html_node/Bash-Startup-Files.html) |
| `PS1` prompt | [Controlling the Prompt](https://www.gnu.org/software/bash/manual/html_node/Controlling-the-Prompt.html) |
| `HISTSIZE`, `HISTCONTROL`, ... | [Bash Variables](https://www.gnu.org/software/bash/manual/html_node/Bash-Variables.html), [Bash History Facilities](https://www.gnu.org/software/bash/manual/html_node/Bash-History-Facilities.html) |
| `history-search-backward` (Up/Down) | [Commands For Manipulating The History](https://www.gnu.org/software/bash/manual/html_node/Commands-For-History.html) |
| `alias` | [Aliases](https://www.gnu.org/software/bash/manual/html_node/Aliases.html) |
| `shopt` (e.g. `histappend`) | [The Shopt Builtin](https://www.gnu.org/software/bash/manual/html_node/The-Shopt-Builtin.html) |
| Functions | [Shell Functions](https://www.gnu.org/software/bash/manual/html_node/Shell-Functions.html) |
| `uv` environment variables | [uv: environment variables](https://docs.astral.sh/uv/reference/environment/) |

## References

- Bash manual, startup files: <https://www.gnu.org/software/bash/manual/html_node/Bash-Startup-Files.html>
- Bash manual, prompt escapes (`\u`, `\h`, `\w`, `\[ \]`): <https://www.gnu.org/software/bash/manual/html_node/Controlling-the-Prompt.html>
- Prompt colour codes with examples: <https://wiki.archlinux.org/title/Bash/Prompt_customization>
- Slurm `sbatch --export`: <https://slurm.schedmd.com/sbatch.html#OPT_export>
