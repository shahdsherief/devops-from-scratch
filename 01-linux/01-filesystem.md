# Linux Filesystem: Hierarchy, Paths, File Types, Inodes and Links

## 1. Filesystem Fundamentals

### What is a file?

A file is a named collection of data stored on a storage device. It can hold text, programs, images, configuration settings, or other information.

In Linux, everything is treated as a file or exposed through a file-like interface. This is a core Unix/Linux philosophy. However, not everything is a regular file: Linux also has directories, symbolic links, device files, sockets and other file types.

### What is a filesystem?

A filesystem is the method an operating system uses to organize, store, retrieve and manage data on storage devices. It lets the OS locate files, manage storage space and keep information about each file.

### How the layers fit together

1. **Storage device:** the physical device (SSD or HDD).
2. **Partition:** a logical division of a storage device.
3. **Filesystem:** the structure created on a partition to organize data (for example `ext4`).
4. **Files and directories:** the actual data stored inside the filesystem.

Example: `SSD → Partition → ext4 filesystem → files and directories`

---

## 2. Linux Filesystem Hierarchy

Linux uses a **single directory tree** that starts at the root directory `/`. Every file and directory lives somewhere under it, and all filesystems are accessed through this tree.

`/` is **not** the same as `/root`. The root directory `/` is the top of the tree, while `/root` is the home directory of the root (administrator) user.

```text
/
├── bin       → Essential user commands (ls, cp, mv, cat)
├── boot      → Files needed to boot the system
├── dev       → Device files (disks, terminals, USB devices)
├── etc       → System-wide configuration files
├── home      → Home directories of regular users
│   └── vboxuser → Personal files and settings of vboxuser
├── lib       → Essential shared libraries
├── media     → Mount points for removable devices
├── mnt       → Temporary mount point for filesystems
├── opt       → Optional and third-party software
├── proc      → Virtual filesystem: process and kernel information
├── root      → Home directory of the root user
├── run       → Runtime data (process IDs, sockets, service info)
├── sbin      → System administration commands
├── sys       → Virtual filesystem: device and kernel information
├── tmp       → Temporary files
├── usr       → User-space applications, libraries and documentation
└── var       → Variable data (logs, caches, application data)
```

### Important directories in more detail

| Directory | Purpose | Example |
|---|---|---|
| `/etc` | System configuration files | `/etc/hostname` |
| `/var/log` | System and application logs | `/var/log/syslog` |
| `/var/cache` | Cached application data | Package manager cache |
| `/home` | Regular users' home directories | `/home/vboxuser` |
| `/root` | Root user's home directory | `/root` |
| `/tmp` | Temporary files | Temporary application files |
| `/usr/bin` | Most user commands and applications | `/usr/bin/python3` |
| `/usr/sbin` | System administration commands | Administration utilities |
| `/dev` | Device files | `/dev/sda` |
| `/proc` | Process and kernel information | `/proc/cpuinfo` |
| `/sys` | Device and kernel information | `/sys/class` |

**Notes:**

- `/proc` and `/sys` are **virtual filesystems**. They expose information about the running system instead of storing ordinary files on disk.
- On modern Ubuntu, `/bin`, `/sbin` and `/lib` may be symbolic links to their counterparts under `/usr`.

---

## 3. Linux Paths

A path is the location of a file or directory in the filesystem.

### Absolute path

Starts from the root `/` and does not depend on where I am.

```text
/home/vboxuser/Documents/notes.txt
```

### Relative path

Starts from the current working directory and does not begin with `/`. If I am in `/home/vboxuser`, then `Documents/notes.txt` means `/home/vboxuser/Documents/notes.txt`.

### Special path symbols

| Symbol | Meaning |
|---|---|
| `/` | Root directory |
| `~` | Current user's home directory |
| `.` | Current directory |
| `..` | Parent directory |
| `-` | Previous working directory (with `cd -`) |

### Navigation commands

| Command | Purpose |
|---|---|
| `pwd` | Show the current working directory |
| `cd /` | Go to the root directory |
| `cd ~` | Go to my home directory |
| `cd ..` | Go one level up |
| `cd -` | Return to the previous directory |
| `ls -la` | List all entries, including hidden ones, with details |

### Path rules

- Paths are **case-sensitive**: `Documents` and `documents` are different.
- A path that starts with `/` is absolute. Otherwise it is relative.
- Hidden files start with a dot, such as `.bashrc`.
- Names with spaces need quotes or escaping:

```bash
cd "/home/vboxuser/My Documents"
cd /home/vboxuser/My\ Documents
```

### PATH (short note)

`PATH` is an environment variable holding the directories where the shell looks for commands. I'll cover it in detail in the environment variables topic.

```bash
echo $PATH     # show the directories
which ls       # where a command is located
```

---

## 4. Linux File Types

The first character of `ls -l` output shows the file type.

| Type | Symbol | Description |
|---|---|---|
| Regular file | `-` | Text, scripts, images, programs |
| Directory | `d` | Contains references to files and other directories |
| Symbolic link | `l` | Points to another file or directory by path |
| Character device | `c` | Devices that handle data as a stream of characters |
| Block device | `b` | Devices that handle data in blocks, such as disks |
| Named pipe (FIFO) | `p` | Lets processes communicate through a pipe |
| Socket | `s` | Lets processes communicate with each other |

```text
-rw-r--r--  file.txt
drwxr-xr-x  Documents
lrwxrwxrwx  shortcut -> file.txt
```

### Hidden files

A hidden file starts with a dot (`.bashrc`, `.profile`, `.gitconfig`).

```bash
ls -a     # show hidden files
ls -la    # hidden files with details
```

---

## 5. Inodes

An **inode** (index node) is a data structure that stores information about a file. Each file and directory has an inode inside its filesystem.

An inode stores metadata:

- File type
- Permissions
- Owner ID and group ID
- File size
- Timestamps
- Number of hard links
- Pointers to the file's data blocks

**Important:** the inode does **not** store the filename. The filename is stored in a directory entry that maps a name to an inode number.

**Metadata** is information that describes a file rather than its content (size, permissions, ownership, timestamps, inode number).

An inode number identifies an inode within one filesystem. Two different names can point to the same inode through hard links.

```bash
ls -i filename     # show the inode number
stat filename      # detailed information
file filename      # show the file type
df -i              # inode usage per filesystem
```

> Inodes can run out, even when disk space is free. I'll see this again in disk troubleshooting.

---

## 6. Links

A link lets a file be reached through another name or path.

### Hard link

Another directory entry that points to the **same inode** as the original.

- Both names refer to the same data, so a change through one name shows up through the other.
- Deleting one name does not delete the data while another hard link still exists.
- It cannot cross filesystem boundaries.
- Hard links to directories are generally not allowed.

```bash
ln original.txt hardlink.txt
ls -i original.txt hardlink.txt     # same inode number
```

The number in the second column of `ls -l` is the **hard link count** of the inode.

### Symbolic (soft) link

A special file that stores the **path** of its target.

- It has its own inode.
- It can point to files or directories.
- It can cross filesystem boundaries.
- It breaks (becomes a dangling link) if the target is moved or deleted.

```bash
ln -s original.txt symlink.txt
ls -l symlink.txt              # shows symlink.txt -> original.txt
readlink symlink.txt           # print the target path
ln -sf new-target.txt symlink.txt   # recreate the link with a new target
```

### Hard link vs symbolic link

| Feature | Hard link | Symbolic link |
|---|---|---|
| Inode | Same as the original | Has its own inode |
| Points to | The same inode | A pathname |
| Crosses filesystems | No | Yes |
| Can point to directories | Generally no | Yes |
| If the original name is deleted | Data stays accessible through the other name | Link becomes broken (dangling) |
| If the target is moved | Still reaches the same inode | Link may break |

---

## 7. Practical Commands and Lab

### Inspect the filesystem

```bash
pwd
ls
ls -la
ls -i
df -h
```

### Navigate

```bash
cd /
pwd
cd /home/vboxuser
pwd
cd ..
pwd
cd ~
pwd
```

### Create and compare links

```bash
touch original.txt
ln original.txt hardlink.txt
ln -s original.txt symlink.txt
ls -li
```

### Break a symlink on purpose

```bash
rm original.txt
ls -l                  # symlink.txt now points to a missing file
cat hardlink.txt       # the data is still there through the hard link
touch original.txt     # recreate the target and the symlink works again
```

---

## Practice Checklist

- [ x] Explain what a filesystem is
- [ x] Explain the difference between a storage device, a partition and a filesystem
- [ x] Identify the purpose of the main Linux directories
- [ x] Explain the difference between `/` and `/root`
- [ x] Navigate using absolute and relative paths
- [ x] Use `~`, `.`, `..` and `-` correctly
- [ x] Identify file types using `ls -l`
- [ x] Explain hidden files
- [ x] Explain what an inode stores
- [ x] Display inode numbers using `ls -i`
- [ x] Explain the difference between hard links and symbolic links
- [ x] Create and inspect both types of links
- [ x] Break a symlink on purpose and fix it

**Goal:** navigate the Linux filesystem, identify file types, understand inode-based file identification, and create and troubleshoot links from the terminal.
