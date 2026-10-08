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

3. **Know what resources you are using, and be courteous to other users**. Before you run a job that could take several days, think about whether others will need to use the workstation and whether your job will completely use all of the resources. This is a good time to learn exactly how much memory, CPU, and GPU you are currently using with your jobs as well, so that down the line you can optimize your jobs on the cluster to use only what you need. (**You can check a running job's usage with `htop` to see how much CPU/Memory it's using (click on the column in the command output to sort by that value), and you can check GPU usage with `nvidia-smi` under the Usage/Cap column). See [[Sharing the workstation: htop, nice, and talking to each other|Sharing-a-machine-htop-and-nice]] for how to read `htop`, limit threads, and use `nice`.

4. **Try to fix problems yourself before asking a maintainer**. If you run into issues of software not working, you should give your best effort to solve the problem by googling the error, problem, or crash thoroughly before asking for help. Often copy/pasting the error output along with a few keywords such as the software in question is enough to find a good solution. On the other hand **if you find a solution that requires you to install/remove packages, ask a maintainer first.**

Respecting these rules will reduce 90%+ of the problems we will have with the machine. Please read them carefully!

## Connecting via SSH (terminal access, data transfer)

> New to SSH? [[SSH and mosh|SSH-and-mosh]] covers keys, the `~/.ssh/config` file, `rsync`, `screen` and `mosh`. To edit code on the workstation from your laptop, see [[Editing files remotely|Editing-files-remotely]].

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




  

