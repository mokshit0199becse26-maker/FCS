# Fundamentals of Computer Science -- Practical Lab README

**Course Code:** 26CSE0107\
**Student:** Mokshit\
**Roll Number:** 2610990199\
**Institution:** Chitkara University\
**Programme:** B.E. -- Computer Science & Engineering\
**Academic Session:** 2026

## About This Repository

This repository contains the practical work for the **Fundamentals of
Computer Science** course. It covers Linux installation and command-line
operations, C compilation, process and memory management, Git and
GitHub, cloud computing, virtualization, shell scripting, networking,
file permissions, text processing, and package management.

## Practical Index

  ------------------------------------------------------------------------
                           No. Practical             Main topics / tools
  ---------------------------- --------------------- ---------------------
                             1 Installation,         Oracle VirtualBox,
                               Configuration &       Ubuntu,
                               Customisations of     `lsb_release`,
                               Linux on VirtualBox   `uname`, `free`,
                                                     `apt`

                             2 Introduction to GCC   GCC, C compilation,
                               Compiler: Basics,     `stat`, `touch`
                               Compilation,          
                               Execution & Time      
                               Stamping              

                             3 Automating Program    C modules, header
                               Execution using       files, GNU `make`,
                               Makefile in Linux     build and clean
                                                     targets

                             4 Basic Commands of     `ls`, `cd`, `cp`,
                               Linux OS: Navigation, `mv`, `rm`, `cat`,
                               File Manipulation,    `less`, `whereis`,
                               Viewing, `whereis`,   `whatis`
                               `whatis`              

                             5 Execute               `cd`, `pwd`, `mkdir`,
                               Directory-Oriented    `rmdir`, symbolic
                               Commands and their    links, permissions
                               Options               

                             6 Execute Basic and     `su`, `sudo`, `man`,
                               User Status Commands  `help`, `history`,
                                                     `who`, `whoami`,
                                                     `id`, `uname`,
                                                     `uptime`, `free`,
                                                     `tty`, `cal`, `date`,
                                                     `hostname`, `reboot`,
                                                     `clear`

                             7 Write Programs to     C process management,
                               Create and Manage     `fork()`, `exec()`,
                               Processes using       `wait()`
                               System Calls          

                             8 Implement Linux       `free`, `vmstat`,
                               Memory Management     `malloc()`, `sbrk()`,
                               Commands and Memory   `mmap()`
                               Allocation System     
                               Calls                 

                             9 Understand Basic      `git init`,
                               Concepts of Version   `git status`,
                               Control and Perform   `git add`,
                               Fundamental Git       `git commit`,
                               Operations            `git diff`, `git log`

                            10 Learn and Execute     File and directory
                               Basic Linux CLI       operations, `head`,
                               Operations for File   `tail`, help commands
                               Management, Directory 
                               Navigation, File      
                               Viewing, and Help     

                            11 Create and Manage a   GitHub repository,
                               GitHub Repository and local/remote
                               Synchronize Local and synchronization, Git
                               Remote Repositories   commands

                            12 Understand Cloud      AWS console, Amazon
                               Computing Service     EC2, AWS Elastic
                               Models (IaaS, PaaS,   Beanstalk, Gmail,
                               SaaS) and Perform a   Google Docs
                               Cloud-Based Practical 
                               Activity              

                            13 Create and Configure  Google Cloud, Compute
                               a Cloud-Based Virtual Engine, Ubuntu VM,
                               Machine (Google Cloud SSH
                               Compute Engine) and   
                               Perform Basic Linux   
                               Operations            

                            14 Understand the        Type-1 and Type-2
                               Concept of            hypervisors, Ubuntu
                               Virtualization by     guest VM, virtual
                               Creating and Using an hardware
                               Ubuntu Virtual        
                               Machine in Oracle     
                               VirtualBox            

                            15 Analyze Computer      `top`, `htop`,
                               System Performance    `vmstat`, `iostat`,
                               using Linux           `free`
                               Monitoring Commands   

                            16 Linux File            `chmod`, `chown`,
                               Permissions and       `chgrp`, `umask`
                               Ownership Management  

                            17 Text Processing and   `grep`, `wc`, `sort`,
                               Pattern Searching     `uniq`, `cut`, `awk`,
                               Utilities in Linux    `sed`

                            18 Input/Output          `>`, `>>`, `<`, `2>`,
                               Redirection and       `&>`, `|`
                               Piping in Linux Shell 

                            19 Basics of Shell       Shell variables,
                               Scripting: Variables, `read`, `if-else`,
                               User Input,           `for`, `while`
                               Conditional           
                               Statements, and Loops 

                            20 Networking and        `ping`, `ip`, `ss`,
                               Connectivity          `netstat`, `curl`,
                               Diagnostics Commands  `wget`, `ssh`
                               in Linux              

                            21 Archiving,            `tar`, `gzip`,
                               Compression, and      `gunzip`, `zip`,
                               Package Management in `unzip`, `apt`,
                               Linux                 `dpkg`
  ------------------------------------------------------------------------

## Practical Details

### 1. Linux Installation and Configuration on VirtualBox

**Objective:** Install and configure Ubuntu Linux as a guest virtual
machine in Oracle VirtualBox, allocate virtual hardware, and customize
the environment.

**Key commands:**

``` bash
lsb_release -a
uname -a
free -h
sudo apt update
sudo apt upgrade -y
```

### 2. GCC Compiler and File Timestamping

**Objective:** Install GCC, compile and run a C program, and inspect or
modify file timestamps.

**Key commands:**

``` bash
sudo apt update
sudo apt install build-essential -y
gcc --version
gcc -Wall -Wextra hello.c -o hello
./hello
stat g4.txt
touch -a g4.txt
touch -m g4.txt
```

### 3. Automating C Builds with Makefile

**Objective:** Build a multi-file C program using dependencies, object
files, linking rules, and a clean target in a Makefile.

**Key commands:**

``` bash
make
./test.exe
make clean
```

### 4. Basic Linux Navigation and File Commands

**Objective:** Navigate directories, copy/move/remove files, view file
contents, and locate command binaries and documentation.

**Key commands:**

``` bash
pwd
ls -lah
cd ~/linux_lab
cp -v sample.txt docs/sample_backup.txt
mv -v sample.txt primary.txt
cat -n notes.txt
less /etc/passwd
whereis gcc
whatis cat
rm -r -i ~/linux_lab
```

### 5. Directory-Oriented Commands

**Objective:** Create nested directories, use directory navigation
shortcuts, compare logical and physical paths, and remove empty
directories.

**Key commands:**

``` bash
mkdir -pm 755 ~/dir_lab/app/build/logs/2026
ln -s ~/dir_lab/app/build/logs ~/logs_link
cd ~/logs_link
pwd -L
pwd -P
cd ..
rmdir -pv ~/dir_lab/app/build/logs/2026
```

### 6. Linux User and System Status

**Objective:** Inspect user identity, group membership, active sessions,
terminal information, administrative privileges, system details,
date/time, and command help.

**Key commands:**

``` bash
whoami
id
who -H
tty
sudo -l
uname -a
uptime
free -h
hostname
date
cal
man ls
history
clear
```

### 7. Process Management with System Calls

**Objective:** Create and manage parent-child processes in C using
`fork()`, execute programs using `exec()`, and synchronize processes
using `wait()`.

**Main concepts:** Process creation, process execution, parent-child
relationships, process synchronization, and child exit status.

### 8. Linux Memory Management

**Objective:** Inspect memory usage and demonstrate dynamic memory
allocation and process heap/address-space management.

**Key tools and functions:** `free`, `vmstat`, `malloc()`, `sbrk()`, and
`mmap()`.

### 9. Fundamental Git Operations

**Objective:** Understand version control and track changes in a local
Git repository.

**Key commands:**

``` bash
git init
git status
git add .
git commit -m "Initial commit"
git diff
git log
```

### 10. Linux CLI File Management

**Objective:** Create and organize folders and files, list directory
contents, view file beginnings/endings, and clean up temporary data.

**Key commands:**

``` bash
mkdir -p ~/cli_lab/notes ~/cli_lab/data
touch notes/day1.txt notes/day2.txt data/dataset1.csv
ls -R
head notes/day1.txt
tail notes/day1.txt
cp notes/day1.txt notes/day1_backup.txt
mv notes/day2.txt notes/day2_archived.txt
```

### 11. GitHub Repository and Remote Synchronization

**Objective:** Create a GitHub repository and connect it with a local
repository to synchronize commits.

**Typical commands:**

``` bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin <repository-url>
git push -u origin main
git pull origin main
```

### 12. Cloud Computing Service Models

**Objective:** Compare Infrastructure as a Service, Platform as a
Service, and Software as a Service.

-   **IaaS:** Amazon EC2 -- the user manages the operating system,
    runtime, applications, and data.
-   **PaaS:** AWS Elastic Beanstalk -- the user manages application code
    and data.
-   **SaaS:** Gmail and Google Docs -- the provider manages the
    application and infrastructure.

### 13. Google Cloud Compute Engine Virtual Machine

**Objective:** Configure and launch an Ubuntu virtual machine on Google
Cloud Compute Engine and perform basic Linux operations.

**Main configuration in the practical:** An `e2-micro` instance, Ubuntu
22.04 LTS boot image, 10 GB standard persistent disk, and SSH
connectivity.

### 14. Virtualization with Ubuntu and VirtualBox

**Objective:** Understand Type-1 and Type-2 hypervisors and create an
Ubuntu virtual machine with allocated memory, processors, and virtual
storage.

**Main concepts:** Hardware virtualization, guest operating systems,
virtual CPUs, virtual memory, and dynamically allocated virtual disks.

### 15. System Performance Monitoring

**Objective:** Monitor processes, CPU utilization, and memory/system
performance using Linux monitoring utilities.

**Key commands:**

``` bash
top
htop
vmstat
iostat
free -h
yes > /dev/null &
kill %1
```

### 16. Linux Permissions and Ownership

**Objective:** Inspect and modify file permissions, change
ownership/group association, and configure default permission masks.

**Key commands:**

``` bash
ls -l
umask
chmod 640 config.ini
chmod 750 deploy.sh
chown "$USER:$USER" config.ini
chgrp "$USER" deploy.sh
umask 027
```

### 17. Text Processing and Pattern Searching

**Objective:** Search text patterns, count lines/words, sort data,
remove duplicates, extract fields, and process text streams.

**Key commands:**

``` bash
grep -in "cse" records.txt
wc -l -w records.txt
sort records.txt
uniq records.txt
cut -d',' -f2 records.txt
awk -F',' '{print $2}' records.txt
sed 's/old/new/g' records.txt
```

### 18. Input/Output Redirection and Piping

**Objective:** Redirect standard input, output, and error streams, and
combine commands using pipelines.

**Key operators:** - `>` writes output to a file (overwrites). - `>>`
appends output to a file. - `<` takes input from a file. - `2>`
redirects standard error. - `|` sends one command's output to another
command.

**Example:**

``` bash
echo "First Log Entry" > app.log
echo "Second Log Entry" >> app.log
sort < app.log
ls /etc /nonexistent_dir > out.txt 2> err.txt
ps aux | grep -v grep | sort
```

### 19. Shell Scripting Basics

**Objective:** Write shell scripts using variables, user input,
conditional statements, and loops.

**Main concepts:** Variable assignment, `read`, `if-else`, `for` loops,
and `while` loops.

### 20. Networking and Connectivity Diagnostics

**Objective:** Inspect network interfaces and routes, test connectivity,
view listening sockets, retrieve web resources, and check SSH
availability.

**Key commands:**

``` bash
ip -br addr
ip route
ping -c 3 127.0.0.1
ss -tuln
curl -I https://example.com
wget --spider https://example.com
ssh -V
```

### 21. Archiving, Compression, and Package Management

**Objective:** Create and extract archives, compress/decompress files,
and inspect or manage Linux software packages.

**Key commands:**

``` bash
tar -cvf backup.tar src/
tar -xvf backup.tar
gzip file.txt
gunzip file.txt.gz
zip -r backup.zip src/
unzip backup.zip
sudo apt update
dpkg -l
```

## Software and Tools Used

-   Ubuntu Linux
-   Oracle VM VirtualBox
-   GCC / GNU Compiler Collection
-   GNU Make
-   Linux Terminal / Bash shell
-   Git and GitHub
-   AWS Management Console
-   Google Cloud Platform -- Compute Engine
-   C programming language

## Suggested Repository Structure

``` text
Fundamentals-of-Computer-Science/
├── README.md
├── Practical-01-Linux-VirtualBox/
├── Practical-02-GCC-Compiler/
├── Practical-03-Makefile/
├── Practical-04-Linux-Basic-Commands/
├── Practical-05-Directory-Commands/
├── Practical-06-User-System-Status/
├── Practical-07-Process-Management/
├── Practical-08-Memory-Management/
├── Practical-09-Git-Basics/
├── Practical-10-Linux-CLI/
├── Practical-11-GitHub-Repository/
├── Practical-12-Cloud-Service-Models/
├── Practical-13-Google-Cloud-VM/
├── Practical-14-Virtualization/
├── Practical-15-System-Monitoring/
├── Practical-16-File-Permissions/
├── Practical-17-Text-Processing/
├── Practical-18-Redirection-and-Pipes/
├── Practical-19-Shell-Scripting/
├── Practical-20-Networking/
└── Practical-21-Archiving-and-Packages/
```

## How to Use

1.  Clone or download this repository.
2.  Open the required practical folder in a Linux environment or Ubuntu
    virtual machine.
3.  Read the practical objective and commands before execution.
4.  Create the required source files and run the commands in order.
5.  Capture your own terminal output/screenshots and save them with the
    relevant practical.
6.  For cloud practicals, use your own cloud account and review resource
    costs before creating resources.

> **Note:** The practical titles and course coverage in this README are
> based on the supplied practical file's index and experiment
> descriptions. Example commands are provided as a quick reference; some
> commands require installed packages, appropriate permissions, or
> adjustment to your own file names and environment. Output can vary by
> system.
