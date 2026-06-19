<div align="center">

# 🐘 Hadoop Commands

### A clean, practical reference for everyday HDFS operations

![Hadoop](https://img.shields.io/badge/Hadoop-HDFS-66CCFF?style=for-the-badge&logo=apachehadoop&logoColor=black)
![Shell](https://img.shields.io/badge/Shell-Commands-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

</div>

---

## 📖 About

This repository is a hands-on cheat sheet for the **Hadoop Distributed File System (HDFS)** — covering cluster startup, file & directory management, permissions, replication, and health diagnostics. Each command includes a short explanation of *what it does* and *why you'd use it*.

Useful for students, beginners setting up their first Hadoop cluster, or anyone who needs a quick lookup instead of digging through the official docs.

---

## 📑 Table of Contents

- [Cluster Setup](#-cluster-setup)
- [Navigation & Inspection](#-navigation--inspection)
- [Directory Management](#-directory-management)
- [File Creation & Transfer](#-file-creation--transfer)
- [Permissions](#-permissions)
- [Viewing & Storage Info](#-viewing--storage-info)
- [Deleting Files & Directories](#-deleting-files--directories)
- [Replication](#-replication)
- [Cluster Diagnostics](#-cluster-diagnostics)
- [Quick Reference Table](#-quick-reference-table)

---

## 🚀 Cluster Setup

### 1. Start HDFS services
```bash
start-dfs.sh
```
Starts all HDFS services, including **NameNode**, **DataNode**, and **Secondary NameNode**.

### 2. Check running processes
```bash
jps
```
Displays all Java processes currently running in the background — useful for verifying that Hadoop services started successfully.

> 💡 **Secondary NameNode** assists the NameNode by periodically creating metadata checkpoints.

---

## 🔍 Navigation & Inspection

### 3. List root directory contents
```bash
hdfs dfs -ls /
```
Displays the list of files and directories available in the root (`/`) directory of HDFS.

---

## 📁 Directory Management

### 4. Create multiple directories
```bash
hdfs dfs -mkdir /{Dir1,Dir2}
```
Creates two new directories, `Dir1` and `Dir2`, in HDFS.

### 5. Create subdirectories
```bash
hdfs dfs -mkdir /Dir1/{F1,F2}
```
Creates two new subdirectories, `F1` and `F2`, inside the existing `Dir1` directory — helpful for organizing files into separate folders.

---

## 📝 File Creation & Transfer

> Hadoop doesn't provide a direct command to create files *with content* inside HDFS. The usual workflow is: create the file locally → upload it with `put` → download it back with `get` when needed.

### Create a local file
```bash
cat > filename.txt
```
Creates a new text file and lets you type content into it directly. Press **Ctrl + D** to save and exit.

### 6. Upload a file to HDFS
```bash
hdfs dfs -put filename.txt /Dir1/F1
```
Uploads the file from the local system to the specified HDFS directory.

### 7. Download a file from HDFS
```bash
hdfs dfs -get /Dir1/F1/filename.txt Desktop/
```
Downloads the file from HDFS to the local system.

---

## 🔐 Permissions

### 8. Change directory permissions
```bash
hdfs dfs -chmod 777 /Dir
```
Changes the permission mode of the specified directory. `777` grants **read, write, and execute** access to all users — commonly used for testing and educational purposes.

---

## 👀 Viewing & Storage Info

### 9. View file contents
```bash
hdfs dfs -cat /Dir1/F1/filename.txt
```
Displays the contents of the specified text file directly in the terminal — useful for quickly checking file data stored in HDFS.

### 10. Check disk usage
```bash
hdfs dfs -du -h /Dir1/F1/filename.txt
```
Displays the disk space occupied by the specified file. The `-h` flag shows the size in a human-readable format (KB, MB, GB) — helpful for monitoring HDFS storage usage.

---

## 🗑️ Deleting Files & Directories

### 11. Remove an empty directory
```bash
hdfs dfs -rmdir /Dir1/F2
```
Removes an empty directory from HDFS. The directory must not contain any files or subdirectories.

### 12. Remove a specific file
```bash
hdfs dfs -rm /Dir1/F1/filename.txt
```
Deletes the specified file from HDFS.

### 13. Remove a directory recursively
```bash
hdfs dfs -rm -r /Dir1/F1/filename.txt
```
Deletes the specified file or directory. The `-r` flag allows **recursive deletion** of directories and all their contents.

---

## 🧬 Replication

### 14. Check replication factor
```bash
hdfs dfs -stat %r /Dir1/F1/filename.txt
```
Displays the replication factor of the specified file. Replication applies only to files, not directories — it tells you how many copies of the file are maintained across the cluster.

### 15. Change replication factor
```bash
hdfs dfs -setrep 2 /Dir1/F1/filename.txt
```
Changes the replication factor of the specified file (e.g., from the default of 3 down to 2). Helps balance **storage utilization** against **fault tolerance**.

---

## 🩺 Cluster Diagnostics

### 16. Count files, directories & size
```bash
hdfs dfs -count /
```
Displays the total number of directories, files, and storage size within a path — useful for a quick summary of HDFS storage information.

```bash
# For a specific directory
hdfs dfs -count /Dir1
```

### 17. Check filesystem health
```bash
hdfs fsck /
```
Checks the health and status of the HDFS filesystem, reporting on files, blocks, missing blocks, and overall cluster health.

```bash
# File-level details
hdfs fsck /dir1/f1/filename.txt -files

# Block locations
hdfs fsck /dir1/f1/filename.txt -locations

# Block details
hdfs fsck /dir1/f1/filename.txt -blocks
```

---

## ⚡ Quick Reference Table

| # | Command | Purpose |
|---|---------|---------|
| 1 | `start-dfs.sh` | Start HDFS services |
| 2 | `jps` | List running Java processes |
| 3 | `hdfs dfs -ls /` | List root directory contents |
| 4 | `hdfs dfs -mkdir /{Dir1,Dir2}` | Create multiple directories |
| 5 | `hdfs dfs -mkdir /Dir1/{F1,F2}` | Create subdirectories |
| 6 | `hdfs dfs -put` | Upload file to HDFS |
| 7 | `hdfs dfs -get` | Download file from HDFS |
| 8 | `hdfs dfs -chmod 777 /Dir` | Change permissions |
| 9 | `hdfs dfs -cat` | View file contents |
| 10 | `hdfs dfs -du -h` | Check disk usage |
| 11 | `hdfs dfs -rmdir` | Remove empty directory |
| 12 | `hdfs dfs -rm` | Remove a file |
| 13 | `hdfs dfs -rm -r` | Remove recursively |
| 14 | `hdfs dfs -stat %r` | Check replication factor |
| 15 | `hdfs dfs -setrep` | Set replication factor |
| 16 | `hdfs dfs -count` | Count files/dirs/size |
| 17 | `hdfs fsck` | Check filesystem health |

---

<div align="center">

### 🤝 Contributing

Found an issue or want to add more commands? Pull requests are welcome!

**⭐ If this helped you, consider starring the repo!**

</div>
