# Storage and backup of code, experimental data, and results

There are many places which can be used to store data and code used for projects, but it is important to know which of these locations are backed up, which ones are subject to quotas, and where you can securely store data from experiments.

In brief, there are three options for where to store data in the Unige system. Each location has advantages and disadvantages, and you should use at least two for data integrity.

### Network-Attached Storage (NAS)

Unige operates a service for storage of data [called NAS Academique](https://catalogue-si.unige.ch/stockage-recherche). NAS is a system whereby a storage volume (e.g. one or several hard drives) can be made accessible on a network for many computers to access at once remotely. NASAC, the Unige service, provides a pay-per-year volume available to research groups which also is backed up on a regular basis.

Network-attached storage has many advantages and is a good option for **storing experimental data and analyses in a secure way**:
 - The storage is accessible from any machine on the Unige internal network, provided your ISIS account has access 
 - Regular snapshots (backups) of the storage are stored for data recovery (see above link)
    - Every 4 hours a snapshot is taken. These hourly snapshots are stored for 1 week
    - Every week a snapshot is taken. These weekly snapshots are stored for 6 weeks
    - Snapshots should be able to be restored if you contact the IT department
 - Because the storage is secured and access-restricted to within the Unige network it meets requirements for research data ethics
 - Access is possible from outside the network using the VPN

However it is worth noting several disadvantages to using NAS:
 - Compared to a physically-attached storage device like a hard drive the **storage access speed is much slower**. Local drives have speed ranging from 160 MB/s (Hard disk) to 5-10 GB/s (High-performance solid-state drives). NAS is limited by your internet connection, with a pratical maximum of ~120 MB/s when connected via ethernet cable and between 20 and 80 MB/s on WiFi. 
 - **Mounting of network volumes is not persistent between boots**, normally, and you must mount the network drive at each start-up or whenever you lose internet connection.

How to get access or ask the creation of a private folder on the group's NAS: go to [UNIGE Digital Workplace](https://unige-dwp.onbmc.com) → "Catalogue" tab → "General IT" → "IT Access - Active Directory: Submit a request" → fill the form according to your needs.

How to mount the lab NAS on MacOS: (on UNIGE network) in Finder, click on "Go" in the menu, and select "Connect to Server." Enter the NAS address: smb://nasac-m2/m-NeuroLingo

How to mount the lab NAS on Windows: (on UNIGE network) in File explorer, click in the address bar, type `\\nasac-m2` and enter, find the Neurolingo folder, click on it and copy the full path, then go in "This PC", click on the `...`, select "map network drive" and paste the path. 

 ### Local storage

 **Local storage is any storage which is attached physically to your current computer**. Local storage is fast to access, and can take the form of either your built-in laptop/desktop hard drive or an external drive attached through USB. 

 While local storage is fast, **you are responsible for regular back-ups and ensuring data integrity**. As such, a catastrophic failure such as dunking your laptop in the water, losing your USB drive, or accidentally deleting data can be irreversible.

 Local storage is **best for short-term storage of data, usually when processing the data or analyzing it**. You should always transfer data to other backed-up or secure systems regularly.

 ### Cluster storage

 The Unige clusters have two storage systems: The home directory (`$HOME` in the bash terminal) and the scratch directory (mounted at `/srv/beegfs/scratch/users/[FIRST_LETTER_OF_YOUR_USERNAME]/$USER`). Both are network file systems but have high-speed data links to each cluster node, allowing for fast access compared to normal NAS.

 The home directory is regularly backed up, and is also where you start whenever connecting via SSH. The home directory has a storage limit of 1 TB per user ([Unige storage doc](https://doc.eresearch.unige.ch/hpc/storage_on_hpc)) which you should not exceed.
 
 The scratch directory **is not backed up**, but has no hard upper limit on storage. It is intended for temporary storage of intermediate files in computation. You must manually transfer data out of scratch to back it up. **Files not accessed for 3 months are deleted automatically** ([Unige storage doc](https://doc.eresearch.unige.ch/hpc/storage_on_hpc)).

 You can mount the NASAC on clusters, as [described in the cluster documentation](https://doc.eresearch.unige.ch/hpc/storage_on_hpc#access_external_storage), however the same caveats as when using it on other machines apply. It is a slow file system and usually it is best to transfer files to home or scratch before running jobs.

 Finally, the `/tmp` directory is true local storage on nodes where jobs are running. This directory is stored on a hard drive specific to the node. **The `/tmp` directory is wiped when a job ends! Never store data there, only intermediate files!**

 ## Transferring data between storage systems

 Transferring data between local storage and the NASAC is platform-specific and manual. In Window/Mac/Linux it is always possible, once the NASAC is mounted, to copy files between them using the file browser. However many useful *NIX specific tools exist for file transfer as well. 

 I recommend using `rsync`, a robust file transfer utility with support for both network transfers (similar to `scp`) and local transfers. `rsync` allows for more advanced operations as compared to other terminal utilites such as `cp`, such as only transferring files to the destination if they do not exist there, or the source has a newer version. Additionally the `--include` and `--exclude` flags allow for transferring only files with specific extensions while preserving directory structure. Look at the man page for the command if interested, or the short `rsync` intro in [[SSH, mosh and screen|SSH-mosh-and-screen]].

 When using the cluster, backing up to the NASAC can take quite a long time. I strongly recommend writing a batch script which uses `rsync` and launching a job to perform that copy operation.

 Likewise for local machines it is a good idea to set up a regular back-up system that schedules back-ups. There are many tools to do this automatically, including the `cron` system of Linux which will run commands on a regular schedule.




