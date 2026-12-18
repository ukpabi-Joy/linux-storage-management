# MODULE 1: UNDERSTANDING LINUX STORAGE

## Introduction

Storage management is an important responsibility when administering Linux servers. Every application running on a server requires storage for its files, configurations, logs, dependencies and data. The operating system itself also requires storage to function correctly.

Consider an organisation hosting a website on an Ubuntu EC2 instance. The server stores the website files, runs Nginx, maintains system logs, installs software packages and stores application-related data.

As the server operates, storage is consumed. If the available space becomes insufficient, the server may encounter problems such as failed software installations, applications being unable to write files, missing logs and service failures.

A Linux administrator must therefore understand how storage is organised, how to monitor its usage, how to investigate storage problems and how to add or manage additional capacity.

This practical guide uses an Ubuntu EC2 instance hosting a portfolio website through Nginx. The commands and outputs are based on the practical investigation carried out on that server.

The document progresses from understanding storage devices to inspecting filesystems, monitoring disk usage, investigating storage consumption, cleaning selected caches, examining system logs and adding an additional Amazon EBS volume.

# Scenario 1: You Have Inherited an Existing Server

You have just joined a company as a DevOps engineer. You are now responsible for the Ubuntu EC2 instance that hosts the company's portfolio website through Nginx.

Before changing anything, your manager asks you to report what storage the server has and where the website lives.

You need to know:

- Which storage devices are attached to the server?
- How are those devices divided?
- Which filesystems are in use?
- Where are those filesystems mounted?
- Which filesystem contains the website files?

To answer these questions, you first need to understand how Linux storage works.

## 1.1 Why Linux Servers Need Storage

A Linux server needs storage for several purposes:

- Operating system files.
- Installed applications and software packages.
- Website files and application code.
- Configuration files.
- System and application logs.
- Temporary files.
- Databases and other application data.
- Backups and archived files.

For example, our Ubuntu EC2 instance hosts a portfolio website through Nginx. The website files are stored under `/var/www/html`, while Nginx also maintains configuration files and logs.

All these files occupy space on the server's storage devices.

### Storage and RAM are not the same

It is important to distinguish between memory (RAM) and storage.

RAM provides temporary working space for the operating system and applications while they are running. When an application is opened, its running processes use RAM to hold the data they currently need.

Storage provides persistent space for files and data. Website files, installed software, configuration files and logs remain on storage even after the server is restarted.

For example, when Nginx serves our portfolio website, the running Nginx processes use RAM. However, the website's HTML, CSS, JavaScript and image files are stored on disk.

The two resources serve different purposes, and both are important to server operations.

### How Linux storage is organised

Before investigating how much storage is available, we need to understand the components that make up Linux storage.

A typical storage arrangement follows this relationship:

**Storage device → Partition → Filesystem → Mount point → Directories and files**

**Figure 1: From EBS Volume to Website File**

![Linux storage layers from EBS volume to website file](../../assets/diagrams/linux-storage-layers.png)

The illustration helps learners recognise the storage device as the underlying unit that provides capacity before partitions and filesystems are created on it.

Each component has a specific role:

- **Storage device:** Provides the physical or virtual storage capacity.
- **Partition:** Divides a disk into logical sections.
- **Filesystem:** Organises how files and directories are stored and retrieved.
- **Mount point:** Provides a directory through which a filesystem becomes accessible.
- **Directories and files:** Hold the actual information used by the operating system and applications.

We will examine each of these components using the storage attached to our EC2 instance.

## 1.2 Understanding a Disk or Block Device

A disk is a storage device that provides capacity for storing information. In a cloud environment, an EC2 instance can use an Amazon Elastic Block Store (EBS) volume as a storage device.

When a storage volume is attached to an EC2 instance, Linux detects it as a block device.

A block device allows data to be read and written in fixed-size blocks. Examples include hard drives, solid-state drives and virtual disks attached to cloud servers.

Linux represents storage devices using special device files under `/dev`.

For example:

`/dev/nvme0n1`

This is the name Linux assigned to the primary NVMe storage device on our EC2 instance.

**Figure 2: A Storage Device**

![A single NVMe storage device representing the complete disk](../../assets/diagrams/storage-device.png)

### Practical: Listing storage devices

But how do we identify the storage devices attached to a Linux server?

Run:

```bash
lsblk
```

The `lsblk` command lists block devices detected by Linux. It displays their names, sizes, types and mount points.

Breaking down the command:

- `ls` means list.
- `blk` refers to block devices.
- `lsblk` lists block devices and displays their relationships.

### Actual output from our EC2 instance

```text
NAME         MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
loop0          7:0    0 28.4M  0 loop /snap/amazon-ssm-agent/13349
loop1          7:1    0   74M  0 loop /snap/core22/3177
loop2          7:2    0 32.5M  0 loop /snap/snapd/28332
nvme0n1      259:0    0    8G  0 disk
├─nvme0n1p1  259:1    0  6.9G  0 part /
├─nvme0n1p13 259:2    0 1023M  0 part /boot
├─nvme0n1p14 259:3    0    4M  0 part
└─nvme0n1p15 259:4    0  106M  0 part /boot/efi
```

### Understanding the output

| Column | Explanation |
|---|---|
| NAME | Name assigned to the storage device or partition. |
| MAJ:MIN | Major and minor device numbers used by the Linux kernel to identify devices. |
| RM | Indicates whether the device is marked as removable. |
| SIZE | Size or capacity of the device. |
| RO | Indicates whether the device is read-only. |
| TYPE | Device type, such as disk, partition or loop device. |
| MOUNTPOINTS | Directories where filesystems are currently accessible. |

Now examine the individual entries.

**nvme0n1**

```text
nvme0n1  259:0  0  8G  0  disk
```

This is the primary storage device attached to our EC2 instance.

- `nvme0n1` is the device name.
- `8G` indicates that the disk has a capacity of 8 GB.
- `disk` identifies it as a whole disk.

**nvme0n1p1**

```text
nvme0n1p1  259:1  0  6.9G  0  part  /
```

This is a partition created on the primary disk.

Notice that the device name contains `p1`. The `p` separates the disk name from its partition number.

- `nvme0n1` is the whole disk.
- `nvme0n1p1` is partition number 1.
- `6.9G` is the partition size.
- `/` is its mount point.

**nvme0n1p13**

```text
nvme0n1p13  259:2  0  1023M  0  part  /boot
```

This is another partition on the same disk. It is mounted at `/boot`, which contains files needed during the Linux boot process.

**nvme0n1p15**

```text
nvme0n1p15  259:4  0  106M  0  part  /boot/efi
```

This partition is mounted at `/boot/efi` and contains files used by the UEFI boot process.

**What are the loop devices?**

The output also contains `loop0`, `loop1` and `loop2`.

These are loop devices associated with Snap packages. A loop device allows a file to be presented to Linux as a block device.

Snap applications commonly use compressed, read-only SquashFS filesystem images. This is why these entries appear in the output even though they are not additional EBS volumes.

**Important observation**

Our EC2 instance has an 8 GB disk, but the root partition is approximately 6.9 GB.

This demonstrates that the capacity of an entire disk and the capacity of an individual partition are not necessarily the same.

**Figure 3: A Disk Divided into Partitions**

![One disk divided into four partitions](../../assets/diagrams/disk-partitions.png)

**Figure 4: Actual `lsblk` Output from the Ubuntu EC2 Instance**

![Actual lsblk output from the Ubuntu EC2 instance](../../assets/images/lsblk-ec2-output.png)

## 1.3 Understanding Partitions

A partition is a logical division of a disk. It allows one disk to be divided into separate sections that can be managed independently.

A server may have different partitions for the root filesystem, boot files and other storage requirements.

In our previous `lsblk` output, we identified several partitions on the primary disk.

To inspect their filesystem information, we need another command.

### Practical: Inspecting partitions and filesystem information

Run:

```bash
lsblk -f
```

The `-f` option instructs `lsblk` to display filesystem information in addition to the normal block-device information.

### Actual output

```text
NAME         FSTYPE   FSVER LABEL           UUID                                 FSAVAIL FSUSE% MOUNTPOINTS
loop0        squashfs 4.0                                                              0   100% /snap/amazon-ssm-agent/13349
loop1        squashfs 4.0                                                              0   100% /snap/core22/3177
loop2        squashfs 4.0                                                              0   100% /snap/snapd/28332
nvme0n1
├─nvme0n1p1  ext4     1.0   cloudimg-rootfs c87739a3-68b6-41b3-a743-d1dc7bcb5025    4.3G    34% /
├─nvme0n1p13 ext4     1.0   BOOT            107d57eb-2f54-4918-a454-757d733af39b  823.5M    10% /boot
├─nvme0n1p14
└─nvme0n1p15 vfat     FAT32 UEFI            8686-8DEC                              98.1M     6% /boot/efi
```

### Understanding the output

The additional columns provide information about the filesystems.

- **FSTYPE:** Filesystem type.
- **FSVER:** Filesystem version.
- **LABEL:** Human-readable filesystem label.
- **UUID:** Unique identifier assigned to the filesystem.
- **FSAVAIL:** Available space in the filesystem.
- **FSUSE%:** Percentage of filesystem space currently used.
- **MOUNTPOINTS:** Where the filesystem is mounted.

Examine the root partition:

```text
nvme0n1p1  ext4  1.0  cloudimg-rootfs  ...  4.3G  34%  /
```

This tells us that:

- The partition is `nvme0n1p1`.
- Its filesystem type is `ext4`.
- Its filesystem label is `cloudimg-rootfs`.
- It has a unique UUID.
- Approximately 4.3 GB is available.
- Approximately 34% of its filesystem capacity is being used.
- It is mounted at `/`.

Notice that the whole disk `nvme0n1` does not have a filesystem type displayed here. The ext4 filesystem belongs to the partition `nvme0n1p1`, not automatically to the entire disk.

You may also notice that `nvme0n1p14` has no filesystem information or mount point displayed. We should not assume its purpose from its size alone. Additional partition-table information would be needed to identify it confidently.

## 1.4 Understanding Filesystems

A filesystem is the structure Linux uses to organise and manage files on a storage device or partition.

Creating a filesystem makes a storage device or partition usable for storing files in an organised manner.

Linux supports different filesystem types, including:

- **ext4:** A widely used Linux filesystem.
- **XFS:** A high-performance filesystem commonly used on Linux servers.
- **Btrfs:** A filesystem that supports features such as snapshots and checksums.
- **FAT32:** A filesystem commonly used on removable storage and EFI system partitions.
- **NTFS:** A filesystem commonly associated with Windows.
- **SquashFS:** A compressed, read-only filesystem commonly used by Snap packages.

Our root partition uses ext4.

The ext4 filesystem manages file data, directories, metadata, permissions, timestamps and journaling. Journaling helps the filesystem maintain consistency following an unexpected interruption. It should not, however, be confused with a backup or a guarantee that application data can always be recovered.

A filesystem also tracks where data is stored and which areas of storage are available.

We will examine filesystems further when we create one on our additional EBS volume.

## 1.5 Understanding Mount Points and the Linux Directory Structure

A mount point is a directory through which a filesystem becomes accessible in the Linux directory structure.

Linux does not normally expose a mounted filesystem as an unrelated drive letter. Instead, it attaches the filesystem to a directory.

For example:

- `/` is the root filesystem's mount point.
- `/boot` is the mount point for the boot filesystem.
- `/boot/efi` is the mount point for the EFI filesystem.

### Understanding the Linux directory hierarchy

Linux organises files and directories in a tree-like structure that begins at the root directory, represented by `/`.

Every directory and file is located somewhere within this hierarchy.

Some important directories include:

| Directory | Purpose |
|---|---|
| `/` | The starting point of the Linux directory structure. |
| `/etc` | Contains system-wide configuration files. |
| `/home` | Contains users' personal directories. |
| `/var` | Contains variable data such as logs, caches and application data. |
| `/var/log` | Contains system and application log files. |
| `/var/www` | Common location for website-related files. |
| `/var/www/html` | Common default location for website content served by Nginx or Apache. |
| `/tmp` | Used for temporary files. |
| `/boot` | Contains files required during the boot process. |
| `/dev` | Contains device files through which the kernel exposes devices. |
| `/proc` | Provides a virtual filesystem containing process and kernel information. |
| `/sys` | Provides a virtual filesystem exposing information about devices and the kernel. |

Not every directory represents a separate storage device or partition. Most directories are simply locations within the filesystem mounted at `/`.

Some paths, such as `/proc` and `/sys`, are virtual filesystems provided by the Linux kernel. They do not represent ordinary directories filled with persistent files on the root disk.

**Figure 5: Linux Filesystem Hierarchy**

![Linux filesystem hierarchy](../../assets/images/linux-filesystem-hierarchy.png)

### Practical: Identify the filesystem containing the website

Our portfolio website is stored under `/var/www/html`. We need to determine which filesystem provides the storage for that directory.

Run:

```bash
findmnt -T /var/www/html
```

The `findmnt` command displays mounted filesystems.

The `-T` option tells it to identify the filesystem containing a specified file or directory.

Here, `/var/www/html` is the directory we want to investigate.

### Actual output

```text
TARGET SOURCE         FSTYPE OPTIONS
/      /dev/nvme0n1p1 ext4   rw,relatime,discard,errors=remount-ro,commit=30
```

### Understanding the output

- **TARGET:** The mount point of the filesystem.
- **SOURCE:** The device providing the filesystem.
- **FSTYPE:** The filesystem type.
- **OPTIONS:** Mounting options controlling how the filesystem is used.

The result tells us that `/var/www/html` belongs to the filesystem mounted at `/`.

The source device is `/dev/nvme0n1p1`, and its filesystem type is ext4.

This is important because it means the website currently shares storage capacity with the root filesystem.

If the root filesystem becomes full, the website and other services may be affected.

### Understanding the website directory itself

Run:

```bash
ls -ld /var/www/html
```

The `ls` command lists files and directories.

- `-l` displays a detailed listing.
- `-d` displays information about the directory itself rather than listing the contents inside it.

### Actual output

```text
drwxr-xr-x 2 www-data www-data 4096 Dec 17 08:54 /var/www/html
```

### Understanding the output

- `d`: The object is a directory.
- `rwxr-xr-x`: Permissions assigned to the directory.
- `2`: Number of hard links.
- `www-data`: Directory owner.
- `www-data`: Directory group.
- `4096`: Directory metadata/allocation size shown by the listing.
- `Dec 17 08:54`: Last modification time shown by the listing.
- `/var/www/html`: Directory path.

The owner and group are both `www-data`, which is commonly used by Nginx and other web services.

The displayed `4096` is not the total size of all website files. It is the directory's own reported size.

## 1.6 Understanding Directories, Filenames and Inodes

Linux organises files through directories. A directory contains entries that associate filenames with inode numbers.

An inode is a data structure maintained by a filesystem. It stores metadata about a file, such as:

- File type.
- Permissions.
- Owner and group.
- File size.
- Timestamps.
- References to the data blocks belonging to the file.
- Link count.

An inode does not store the filename itself. The directory entry maps the filename to the inode.

To understand the relationship, consider what happens when a file is created.

1. A directory entry associates the chosen filename with an inode number.
2. The filesystem uses the inode to maintain the file's metadata.
3. The inode contains references to the storage blocks where the file's data is held.

This means the filename, inode and actual file data are related, but they are not the same thing.

**Figure 6: How Filenames, Directory Entries, Inodes and Data Blocks Relate**

![Relationship between filenames, directory entries, inodes and data blocks](../../assets/images/inode-structure.png)

This distinction becomes important when investigating inode exhaustion.

A filesystem can have free storage capacity in gigabytes but still be unable to create new files if it has exhausted its available inodes.

For example, an application that generates thousands or millions of very small files may consume available inodes even when the files do not occupy much disk space.

We will examine inode usage later with:

```bash
df -i
```

## 1.7 Understanding the Relationship Between EC2 and EBS

Amazon EC2 provides virtual computing instances. Amazon EBS provides block storage volumes that can be attached to those instances.

An EC2 instance can use an EBS volume as its root storage and can also have additional EBS volumes attached.

When an EBS volume is attached, Linux detects it as a block device.

The relationship can be understood in this way:

- **EC2 instance:** Provides the virtual server where the operating system and applications run.
- **EBS volume:** Provides persistent block storage attached to the EC2 instance.
- **Linux block device:** The storage device as detected and named by Linux.
- **Partition:** A logical section created on the disk, if partitioning is used.
- **Filesystem:** The structure created to organise files and directories.
- **Mount point:** The directory through which the filesystem becomes accessible.

On our server, the primary device was:

```text
/dev/nvme0n1
```

Later in the practical, we attached another EBS volume and Linux detected it as:

```text
/dev/nvme1n1
```

This allows us to add storage capacity without replacing the existing root volume.

It is important to understand that the Linux device name is not the same thing as the EBS volume's AWS identifier. AWS manages the EBS volume, while Linux exposes the attached storage through a device name that the operating system can use.



## 1.8 Findings from Our Storage Investigation

We can now answer the manager's original questions using evidence from the server.

| Investigation | Finding |
|---|---|
| Primary storage device | `/dev/nvme0n1` |
| Primary disk capacity | 8 GB |
| Root partition | `/dev/nvme0n1p1` |
| Root partition size | Approximately 6.9 GB |
| Root filesystem | ext4 |
| Root mount point | `/` |
| Boot mount point | `/boot` |
| EFI mount point | `/boot/efi` |
| Website directory | `/var/www/html` |
| Filesystem containing website | Root filesystem |
| Device providing website storage | `/dev/nvme0n1p1` |
| Website directory owner and group | `www-data:www-data` |

The investigation confirms that the website files are stored on the root filesystem rather than on a separate website-specific volume.

This means the operating system, website files and other data stored on the root filesystem share its available capacity.

Understanding this arrangement gives us a foundation for investigating storage usage and identifying potential storage problems.

## Chapter 1 Recap

In this chapter, we examined how storage is organised on a Linux server and investigated the storage attached to our Ubuntu EC2 instance.

We covered:

- The difference between RAM and persistent storage.
- What a disk or block device is.
- How partitions divide a disk into logical sections.
- What a filesystem does.
- How mount points make filesystems accessible.
- How Linux organises files through its directory hierarchy.
- The relationship between filenames, directory entries, inodes and data blocks.
- How EC2 and EBS work together to provide cloud storage.

We also used practical commands to inspect the server:

```bash
lsblk
lsblk -f
findmnt -T /var/www/html
ls -ld /var/www/html
```

Most importantly, we established that the portfolio website under `/var/www/html` resides on the root filesystem backed by `/dev/nvme0n1p1`.

Now that we understand where the server's storage is located, the next step is to determine how much space is available and how much has already been consumed.

# Next Chapter: Monitoring Filesystem Capacity

Your manager now asks a follow-up question:

**How much storage space does the website server have left, and are there any signs that it may run out of capacity?**

To answer this, we will examine filesystem capacity, available space, used space and inode consumption using Linux monitoring commands.
