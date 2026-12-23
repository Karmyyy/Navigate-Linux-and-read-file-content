# Navigate-Linux-and-read-file-content
In this reading, you’ll review how to navigate the file system using Linux commands in Bash. You’ll further explore the organization of the Linux Filesystem Hierarchy Standard, review several common Linux commands for navigation and reading file content, and learn a couple of new commands.

# Linux Filesystem Hierarchy Standard (FHS)

## 1. Overview

The Filesystem Hierarchy Standard (FHS) defines how files, directories, and system resources are organized within Linux.

Understanding the Linux filesystem is essential for cybersecurity professionals when conducting system investigations, analyzing logs, inspecting configurations, and identifying suspicious activity.

## 2. Filesystem Structure

The root directory (/) is the highest level of the Linux filesystem. All other directories branch from it.

```text
/
├── home/
│   ├── analyst/
│   │   ├── projects/
│   │   ├── logs/
│   │   └── reports/
│   └── analyst2/
├── bin/
├── etc/
├── tmp/
├── mnt/
├── var/
│   └── log/
├── root/
├── dev/
├── proc/
├── usr/
└── boot/
```

### Standard Linux Directories

| Directory | Description |
|---|---|
| `/` | Root of the filesystem |
| `/home` | Personal user directories |
| `/bin` | Essential executable programs |
| `/etc` | System configuration files |
| `/tmp` | Temporary files |
| `/mnt` | Temporary filesystem mount points |
| `/var/log` | System and application logs |
| `/root` | Root user's home directory |
| `/dev` | Device files |
| `/proc` | Process and kernel information |
| `/usr` | Programs, libraries, and shared resources |
| `/boot` | Files required to boot Linux |

Additional filesystem documentation can be accessed using:

```bash
man hier
```

## 3. File Paths

A file path describes the location of a file or directory within the filesystem.

### Absolute Path

An absolute path specifies the complete location starting from the root directory.

```bash
/home/analyst/projects
```

### Relative Path

A relative path specifies a location relative to the current working directory.

```bash
projects/
```

### Special Path Symbols

| Symbol | Description |
|---|---|
| `/` | Root directory |
| `~` | Current user's home directory |
| `.` | Current working directory |
| `..` | Parent directory |

For example:

```bash
/home/analyst/logs
```

Can also be represented as:

```bash
~/logs
```

When operating as the analyst user.

## 4. Filesystem Navigation

Linux provides several commands for navigating and inspecting the filesystem.

| Command | Function |
|---|---|
| `pwd` | Print current working directory |
| `whoami` | Identify the current user |
| `ls` | List directory contents |
| `ls -l` | Display detailed file information |
| `ls -a` | Include hidden files |
| `ls -la` | Display detailed information including hidden files |
| `cd` | Change directory |
| `cd ..` | Navigate to the parent directory |
| `cd ~` | Navigate to the home directory |
| `cd /` | Navigate to the root directory |

### Example: Identifying the Current Environment

```bash
whoami
pwd
ls -la
```

These commands identify the current user, working directory, and available files.

### Example: Navigating Between Directories

```bash
cd /home/analyst/projects
cd ..
cd logs
pwd
```

Expected output:

```text
/home/analyst/logs
```

## 5. Reading File Contents

Linux provides multiple utilities for inspecting file contents without modifying them.

| Command | Function |
|---|---|
| `cat file.txt` | Display the entire file |
| `head file.txt` | Display the first 10 lines |
| `tail file.txt` | Display the last 10 lines |
| `head -n 5 file.txt` | Display the first 5 lines |
| `tail -n 5 file.txt` | Display the last 5 lines |
| `less file.txt` | Read file contents interactively |
| `tail -f file.txt` | Monitor new file entries in real time |

### Less Navigation Controls

| Key | Function |
|---|---|
| Space | Move forward one page |
| b | Move backward one page |
| Down Arrow | Move forward one line |
| Up Arrow | Move backward one line |
| q | Exit the file viewer |

## 6. Cybersecurity Applications

Understanding the Linux filesystem supports several cybersecurity operations:

- Security log analysis
- Incident response
- Digital forensics
- Configuration auditing
- File permission inspection
- Suspicious file identification
- System monitoring
- Authentication monitoring

### Example: Security Log Investigation

Navigate to the system log directory:

```bash
cd /var/log
ls -la
```

Inspect recent authentication events:

```bash
sudo tail -n 20 /var/log/auth.log
```

Monitor authentication events in real time:

```bash
sudo tail -f /var/log/auth.log
```

Authentication log locations vary between Linux distributions.

Systems using the systemd journal may also support:

```bash
sudo journalctl -n 20
```

Real-time journal monitoring:

```bash
sudo journalctl -f
```

## 7. Security Considerations

### /etc

Contains important system configuration files. Unauthorized modifications may indicate system compromise or misconfiguration.

### /tmp

A commonly writable directory used for temporary storage. Suspicious files in this directory may warrant investigation.

The sticky bit typically prevents ordinary users from deleting or renaming temporary files owned by other users.

### /var/log

Contains valuable information for security monitoring, incident investigation, and system troubleshooting.

### /proc

Provides access to information about running processes and kernel activity through a virtual filesystem.

### /home

Contains user-specific files, configurations, and application data that may be relevant during authorized security investigations.

## 8. Learning Objectives

- Understand the Linux filesystem hierarchy.
- Differentiate absolute and relative file paths.
- Navigate directories using the command-line interface.
- Inspect files without modifying their contents.
- Understand the security relevance of standard Linux directories.
- Identify commands used for security log analysis.

## 9. Conclusion

The Linux filesystem is a foundational component of cybersecurity. Understanding how information is organized, accessed, and inspected enables security professionals to investigate systems more efficiently.

Rather than memorizing individual commands, it is important to understand their purpose, functionality, and practical applications.

## References

- Google Cybersecurity Professional Certificate
- Filesystem Hierarchy Standard (FHS)
- Linux manual pages (`man hier`)

---

**Category:** Cybersecurity Fundamentals

**Topic:** Linux and Operating Systems

**Author:** Karmy

**Status:** Learning and Documentation
