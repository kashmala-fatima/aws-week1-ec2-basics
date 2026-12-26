# AWS Week 1 Lab: EC2 Instance, Security Groups & Linux Basics

## 1. Project Overview

This project documents my first hands-on AWS Cloud Computing lab. I configured an AWS EC2 Ubuntu instance, established a secure SSH connection using a Key Pair, and practiced essential Linux command-line and file system operations.

**Objective:** Set up an AWS environment, understand EC2 fundamentals, configure basic network access, establish SSH connectivity, and perform Linux file management tasks.

## 2. Technologies & Tools

- Amazon Web Services (AWS)
- Amazon EC2
- Ubuntu Linux 26.04.1 LTS
- Windows Subsystem for Linux (WSL)
- SSH
- Linux Command Line Interface (CLI)

## 3. AWS Foundations

Topics covered:

- AWS Global Infrastructure
- AWS Free Tier
- AWS Shared Responsibility Model
- EC2 Instance Types
- EC2 Pricing Models
- EC2 Instance Lifecycle
- Amazon Machine Images (AMIs)

## 4. EC2 Instance Configuration

Launched an Ubuntu-based EC2 instance through the AWS Management Console.

**Configuration:**
- Service: Amazon EC2
- Operating System: Ubuntu 26.04.1 LTS
- Region: Asia Pacific (Sydney)
- Authentication: SSH Key Pair
- Connection Method: SSH Client

## 5. Security Groups & Key Pair

Covered basic network security and SSH authentication.

**Key Pair Configuration:**
- Created and downloaded an SSH Key Pair.
- Located the `.pem` private key in the local D: drive.
- Copied the key into the Ubuntu home directory.
- Applied secure file permissions.

```bash
cp /mnt/d/download/week1-key.pem ~/

chmod 400 ~/week1-key.pem
```

**Security Group:** Basic inbound access configuration was covered. Actual inbound rules should be documented with screenshots of the configured settings.

## 6. SSH Connection to EC2

Successfully connected to the remote AWS EC2 Ubuntu server from the local WSL terminal.

```bash
ssh -i ~/week1-key.pem ubuntu@YOUR_PUBLIC_IP
```

**Connection Verification:**

```bash
whoami
hostname
cat /etc/os-release
curl ifconfig.me
```

**Verified Results:**
- Username: ubuntu
- Hostname: ip-172-31-35-149
- Operating System: Ubuntu 26.04.1 LTS
- SSH Connection: Successful

*Note: Actual IP addresses and private key information are excluded from this repository.*

## 7. Linux File System Practical

After establishing the SSH connection, I performed hands-on Linux file system operations on the remote EC2 instance.

### A. Directory Navigation

| Command | Purpose |
|---|---|
| `pwd` | Display current working directory |
| `ls` | List visible files and directories |
| `ls -l` | Display detailed file information |
| `ls -a` | Display hidden files and directories |
| `ls -la` | List all files with details |
| `cd foldername` | Navigate into a directory |
| `cd ..` | Move to the parent directory |

### B. File & Directory Creation

| Command | Purpose |
|---|---|
| `mkdir Linux-Practice` | Create a new directory |
| `mkdir backup` | Create a backup directory |
| `touch file1.txt` | Create an empty file |
| `echo "Text" > file1.txt` | Write content into a file |
| `cat file1.txt` | Display file contents |

### C. File Management

| Command | Purpose |
|---|---|
| `cp file1.txt backup/` | Copy a file |
| `mv file1.txt backup/` | Move a file |
| `mv old.txt new.txt` | Rename a file |
| `ls -R` | Display directory contents recursively |
| `rm file.txt` | Delete a file |
| `rmdir foldername` | Delete an empty directory |
| `rm -r foldername` | Delete a directory and its contents |

## 8. Practical Directory Structure

Created a Linux practice directory and a backup folder.

```text
linux-practice/
│
└── backup/
    └── file1.txt
```

**Operations performed:**

1. Checked the current directory using `pwd`.
2. Explored hidden files using `ls -a`.
3. Created a Linux practice directory.
4. Created and wrote content into a text file.
5. Read file contents using `cat`.
6. Created a backup directory.
7. Copied a file using `cp`.
8. Moved the original file using `mv`.
9. Verified the directory structure using `ls -R`.

## 9. Linux File Permissions

Practiced securing the SSH private key using:

```bash
chmod 400 ~/week1-key.pem
```

This command gives the file owner read-only permission.

## 10. Security & Cost-Safety Checklist

- Used SSH Key Pair authentication.
- Applied restricted permissions to the private key.
- Avoided uploading `.pem` files or AWS credentials to GitHub.
- Avoided exposing AWS account details and public IP addresses.
- Practiced basic awareness of Security Group inbound rules.
- Planned to stop the EC2 instance after completing the lab to reduce compute costs.

*Note: Stopping an EC2 instance does not necessarily eliminate all AWS charges. Associated storage and other billable resources may continue to incur costs.*

## 11. Learning Outcomes

Through this lab, I gained practical experience in:

- Understanding AWS Global Infrastructure and EC2 fundamentals.
- Launching and accessing an Ubuntu EC2 instance.
- Understanding Key Pair authentication and SSH connectivity.
- Navigating the Linux file system.
- Creating, reading, copying, and moving files.
- Managing directories and file structures.
- Applying basic Linux file permissions.
- Understanding basic cloud security practices.

## 12. Practical Screenshots

Screenshots documenting the actual lab activities:

- EC2 instance configuration.
- SSH connection to the Ubuntu server.
- Linux directory navigation.
- File creation and content management.
- File copying and moving.
- Final directory structure.

## 13. Conclusion

This first AWS lab provided hands-on experience with cloud infrastructure, EC2 instance access, SSH authentication, and Linux file system management.

It helped strengthen my understanding of how Linux servers are accessed and managed in a cloud environment.

**Next Learning Goals:**
- Linux User Management
- Advanced File Permissions
- Process Management
- Linux Networking
- AWS Security & Monitoring

---

**Learning Journey:** AWS Cloud Computing | Week 1

*Learning step by step, building practical skills.*
