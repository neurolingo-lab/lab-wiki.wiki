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

- **SLURM batch scripts** starting with `#!/bin/bash` are non-interactive and do not read your `.bashrc`. Put what the job needs (`module load`, `export ...`) in the job script itself, which also makes it reproducible for others.
- The default Ubuntu `.bashrc` stops early for non-interactive shells. Add your settings **below** that block (anywhere after the first lines is fine).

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
alias usage='ug_slurm_usage_per_user --pi kazanina --all-users --aggregate'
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

See [[Sharing the workstation: htop, nice, and etiquette|Sharing-a-machine-htop-and-nice]] for why the thread limit matters.

We use [uv](https://docs.astral.sh/uv/) to manage Python environments. Its installer adds a line to your `.bashrc` automatically. On the clusters, your home quota is small and uv's package cache grows quickly, so point the cache at scratch:

```bash
case "$(hostname)" in
    *baobab*|*yggdrasil*|*bamboo*)
        export UV_CACHE_DIR="$HOME/scratch/.cache/uv"
        ;;
esac
```

### 6. Machine-specific blocks

The `case "$(hostname)"` pattern above lets you keep **one** `.bashrc` for all machines (e.g. in a personal git repo) and switch behaviour per host.

## Keep it in sync across machines

Once you are happy with it, copy it to the other machines:

```bash
rsync -av ~/.bashrc baobab:~/
rsync -av ~/.bashrc neurolingo:~/
```

or keep your dotfiles in a small private git repository and `git pull` on each machine (see [[Editing files remotely|Editing-files-remotely]]).

## Further reading

- Bash manual, startup files: <https://www.gnu.org/software/bash/manual/html_node/Bash-Startup-Files.html>
- Prompt colour codes: <https://wiki.archlinux.org/title/Bash/Prompt_customization>
