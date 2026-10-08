# Lab compute workstation

We have one machine, with the hostname `neurolingo-workstation`, which is available for long-running compute jobs or data analysis. This machine is a shared resource with **128GB of RAM**, **24 CPU cores**, and **6 TB storage**. The storage is spread over two drives, the main root drive which has 2TB of storage and a shared storage drive (mounted at `/mnt/local_storage/`) with 4TB.

The workstation is accessible via SSH for terminal-based sessions and via RDP (Remote Desktop Protocol) for GUI desktop sessions. It is not visible from outside the Unige network, and as such you will need to have the Uni VPN turned on to be able to access it.

See also: [[SSH, mosh and screen|SSH-mosh-and-screen]] (SSH keys, config, `screen`), [Sharing the workstation: htop, nice, and talking to each other](https://github.com/neurolingo-lab/lab-wiki/wiki/Accessing-lab-workstation(s)-remotely#sharing-the-workstation-htop-nice-and-talking-to-each-other) (be a good neighbour on a shared machine), and [[Accessing the lab workstation remotely|Accessing-lab-workstation(s)-remotely]] (jump host via the clusters, remote desktop from outside campus, mounting the NAS).

## Connecting via SSH

Connecting via SSH is relatively direct. You need to have an account on the workstation first (contact the current lab tech person to get an account set up), and once you do you can reach the workstation via

```bash
ssh YOUR_USERNAME@WORKSTATION_NETWORK_IP
```

**The IP address of the workstation is not fixed, and may change once every few months.** See the section at the bottom for how to check this IP via GUI or terminal commands. 

The above command can be abbreviated using an SSH config file (which is stored in your home directory as `$HOME/.ssh/config`). This config file can contain a hostname to assign to this connection, such as below:

```
Host neurolingo
    HostName WORKSTATION_NETWORK_IP
    User YOUR_USERNAME
```

this would allow the command to be abbreviated to `ssh neurolingo`. 

## Connecting via RDP for remote desktop

Connecting via the remote desktop protocol is also relatively straightforward (provided you remember to turn on your VPN first).

#### Windows 11/12

Windows comes with a built-in remote desktop client. This can be accessed by searching for "remote desktop" in the search bar. In this program you will need to enter the IP address of the workstation and your credentials, at which point you should have a remote desktop active on Ubuntu on the workstation.

#### MacOS
MacOS does not come with a native RDP client. Instead you will need to use the app store to download [an app called "Windows App"](https://apps.apple.com/us/app/windows-app/id1295203466?mt=12), which while terribly named is actually the Microsoft remote desktop client for Mac platforms.

The plus icon in the upper right of the window will allow you to add a new saved device to connect to. In this field enter the IP address as the PC name, and your credentials. After this you can click on the new icon for the workstation (it will be called the IP address or the friendly name you chose in that window) to connect to a remote desktop session.

## Notes and caveats

#### IP Address for the workstation

Because the Unige network uses a dynamic IP system for machines, the IP address of the workstation will change from time to time. It is necessary to periodically update the IP address and let everyone know what the new one is. 

Updating the IP is fairly simple: In a remote desktop the Ubuntu network settings for the "Ethernet" adapter will show the IP for the machine. In a terminal session running `ifconfig` will show the IP of each network interface. The interface beginning with `enp0s` is the ethernet adapter, and the `inet` field indicates the current IP address.

#### Remote desktop points to remember

The remote desktop uses xRDP, a linux-based server for RDP connections, to allow multiple users to be logged in with a virtual desktop simultaneously. This generally works quite well, but is prone to some hiccups:
 - If a user is logged in to the physical machine on a desktop session xRDP **will not be able to start a remote desktop**. A user can only have one desktop session at a time, and so they will need to log out of the machine physically via the monitor or log themselves out via SSH remotely by killing that session.
 - Sometimes the remote desktop will just fail to connect. Only one lab member has had this issue consistently, and I cannot for the life of me figure out why it happens. Try rebooting the machine and see if that fixes it.

#### General workstation notes

**The workstation will not boot properly without a display cable connected to a monitor**. I don't know why this is the case, but I suspect the Dell BIOS to be the culprit. If a monitor is not connected at boot the machine will hang and not get to Ubuntu. If the monitor is disconnected after boot the machine will continue to function properly, but the next boot will fail (if a restart happens).

**Software needs to be regularly updated for security**. Managing the workstation is relatively easy, but ensuring frequent system updates via `sudo apt update && sudo apt upgrade` is important to make sure there are no vulnerabilities.