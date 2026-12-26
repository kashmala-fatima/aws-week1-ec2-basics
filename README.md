# AWS Week 1 Lab: EC2 Instance, Security Groups & Linux Basics

## Objective
Set up an AWS Free Tier environment, launch a Linux EC2 instance, configure basic network access using Security Groups, connect via SSH using a Key Pair, and practice essential Linux CLI commands.

## What I Configured & Covered
- **AWS Foundations:** Global Infrastructure, Free Tier setup, and the Shared Responsibility Model.
- **EC2 Basics:** Instance types, pricing models, lifecycle, launching, and Amazon Machine Images (AMIs).
- **Network & Access:** Created a Security Group with minimal inbound rules and used a Key Pair for SSH access.
- **Linux CLI Practice:** Connected to the EC2 instance and practiced basic file system and permission commands.

## Linux Commands Practiced
| Command | Purpose |
| :--- | :--- |
| `pwd` | Print the current working directory |
| `ls -la` | List all files and folders (including hidden ones) with details |
| `cd <dir>` | Navigate into a directory |
| `mkdir <name>` | Create a new directory |
| `touch <file>` | Create an empty file |
| `cat <file>` | View the contents of a file |
| `chmod` | Change file or directory permissions |

## Security & Cost-Safety Checklist
- Kept Security Group inbound rules minimal (no unnecessary open ports).
- Never uploaded `.pem` key files, AWS Access Keys, Account IDs, or Public IPs to GitHub.
- Stopped/terminated the EC2 instance after completing the lab to avoid unexpected billing.
