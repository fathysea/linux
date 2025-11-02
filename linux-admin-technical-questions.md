# Linux System Administrator - Technical Interview Questions & Scenarios

## Table of Contents
1. [Linux Basics & Fundamentals](#linux-basics--fundamentals)
2. [Linux Systems Administration](#linux-systems-administration)
3. [Process & Service Management](#process--service-management)
4. [File Systems & Storage](#file-systems--storage)
5. [User & Permission Management](#user--permission-management)
6. [Network Administration](#network-administration)
7. [Security & Hardening](#security--hardening)
8. [Shell Scripting & Automation](#shell-scripting--automation)
9. [Virtualization](#virtualization)
10. [DevOps Tools](#devops-tools)
11. [Monitoring & Alerting](#monitoring--alerting)
12. [Cloud Services](#cloud-services)
13. [Storage & Backup](#storage--backup)
14. [Troubleshooting & Performance](#troubleshooting--performance)
15. [Scenario-Based Questions](#scenario-based-questions)

---

## Linux Basics & Fundamentals

### Q1: What is Linux and why is it popular for servers?

**Simple Answer:**
Linux is like the "brain" of a computer (called an operating system). Think of it like Windows or macOS, but:

**Why Linux is Great for Servers:**
- **Free**: No license costs (saves money)
- **Stable**: Runs for months without crashing
- **Secure**: Less vulnerable to viruses and attacks
- **Flexible**: Can be customized for any purpose
- **Remote-friendly**: Easy to manage from anywhere

**Real Example:**
"Imagine your server is like a restaurant kitchen. Linux is like having the most experienced chef who:
- Never gets sick (stable)
- Works for free (cost-effective)
- Can cook any cuisine (flexible)
- Keeps the kitchen secure from food poisoning (secure)"

### Q2: Explain the Linux directory structure in simple terms.

**Think of Linux like a filing cabinet:**

```
/ (Root) - The main filing cabinet
├── /home - Everyone's personal folders
├── /etc - Configuration files (like recipe cards)
├── /var - Files that change often (logs, emails)
├── /usr - Programs and applications
├── /tmp - Temporary files (like scratch paper)
├── /boot - Files needed to start the computer
└── /opt - Optional software you install later
```

**Easy Memory Tricks:**
- `/home` = where users live
- `/etc` = "everything to configure"
- `/var` = "variable" (changes a lot)
- `/usr` = "user programs"
- `/tmp` = "temporary" (gets cleaned up)

**Common Commands:**
```bash
# See where you are
pwd

# List files in current directory
ls

# Go to your home directory
cd ~

# Go to root directory
cd /

# See the whole directory tree
tree / -L 2
```

### Q3: What's the difference between absolute and relative paths?

**Simple Explanation:**

**Absolute Path** = Full address from the very beginning
- Like saying: "123 Main Street, New York, NY, USA"
- Always starts with `/`
- Example: `/home/user/documents/file.txt`

**Relative Path** = Directions from where you are now
- Like saying: "Go to the kitchen, then the fridge"
- No `/` at the beginning
- Example: `documents/file.txt` (if you're already in `/home/user/`)

**Examples:**
```bash
# Absolute paths (work from anywhere)
cd /home/user/documents
cat /etc/passwd
ls /var/log

# Relative paths (depend on current location)
cd documents           # Go to documents folder from current location
cat ../../../etc/passwd # Go up 3 levels, then to etc/passwd
ls ./logs              # Look in logs folder inside current directory
```

**Special Symbols:**
- `.` = current directory ("here")
- `..` = parent directory ("one level up")
- `~` = home directory ("my personal folder")

### Q4: How do you check system information in Linux?

**Basic System Info Commands:**

```bash
# What Linux version am I running?
cat /etc/os-release
# or
lsb_release -a

# How much memory do I have?
free -h
# Shows: Total, Used, Free memory in human-readable format

# What CPU do I have?
lscpu
# or simple version
cat /proc/cpuinfo | grep "model name" | head -1

# How much disk space?
df -h
# Shows disk usage in human-readable format

# System uptime (how long has it been running?)
uptime

# Current running processes
ps aux | head -10

# Network interfaces
ip addr show
# or older command
ifconfig
```

**Memory Trick:**
- `free` = check free memory
- `df` = "disk free" 
- `uptime` = how long system is up
- `lscpu` = "list CPU"

---

## Linux Systems Administration

### Q5: What are the different Linux distributions you've worked with, and how do they differ?

**Think of Linux distributions like different car brands - they all have engines (Linux kernel) but different features:**

**Popular Distributions:**

**Red Hat Enterprise Linux (RHEL)** 🚗 *Like a Mercedes*
- **Who uses it**: Big companies, banks, government
- **Package manager**: `yum` or `dnf`
- **Cost**: Paid support and updates
- **Stability**: Very stable, tested extensively
- **Update cycle**: Every 3-4 years

**CentOS** 🚗 *Like a Honda*
- **Who uses it**: Small companies, personal servers
- **Based on**: RHEL (but free)
- **Package manager**: `yum` or `dnf`
- **Cost**: Free
- **Note**: Being replaced by CentOS Stream

**Ubuntu** 🚗 *Like a Toyota*
- **Who uses it**: Beginners, developers, cloud servers
- **Based on**: Debian
- **Package manager**: `apt`
- **Cost**: Free (paid support available)
- **Update cycle**: Every 6 months (LTS every 2 years)

**Debian** 🚗 *Like a reliable old car*
- **Who uses it**: Servers, stability-focused users
- **Package manager**: `apt`
- **Cost**: Free
- **Stability**: Rock solid, slower updates

**Key Differences:**

| Feature | RHEL/CentOS | Ubuntu | Debian |
|---------|-------------|---------|---------|
| **Package Install** | `yum install` | `apt install` | `apt install` |
| **Package Update** | `yum update` | `apt update && apt upgrade` | `apt update && apt upgrade` |
| **Config Files** | `/etc/sysconfig/` | `/etc/default/` | `/etc/default/` |
| **Service Manager** | `systemctl` | `systemctl` | `systemctl` |
| **Firewall** | `firewalld` | `ufw` | `iptables` |

**Easy Commands:**
```bash
# Check which distribution you're using
cat /etc/os-release

# Check version
lsb_release -a

# Package management examples:
# RHEL/CentOS:
sudo yum install nginx
sudo yum update

# Ubuntu/Debian:
sudo apt update
sudo apt install nginx
sudo apt upgrade
```

### Q6: Explain the Linux boot process in simple terms.

**Think of booting Linux like starting a car:**

**Step 1: BIOS/UEFI** 🔑 *Turn the key*
- Computer checks if hardware is working
- Like checking if engine, lights, brakes work
- Finds the bootloader

**Step 2: GRUB (Bootloader)** 🚗 *Choose your destination*
- Shows menu of operating systems
- Like choosing which route to take
- Loads the Linux kernel

**Step 3: Kernel** 🧠 *Brain starts working*
- Linux kernel takes control
- Detects hardware (hard drives, network cards, etc.)
- Like the car's computer system starting up

**Step 4: initramfs** 📦 *Emergency toolkit*
- Temporary mini-filesystem
- Has basic drivers and tools
- Like having jumper cables and basic tools

**Step 5: systemd/init** 👷 *The manager*
- First program that starts (PID 1)
- Starts all other services
- Like the factory manager who tells everyone what to do

**Step 6: Services Start** 🏭 *Everything comes online*
- Network, web server, database, etc.
- Like all the workers arriving and starting their jobs

**Useful Commands:**
```bash
# See boot messages
dmesg | less

# See what services started during boot
systemctl list-units --type=service

# Check boot time
systemd-analyze

# See boot process journal
journalctl -b
```

**Common Boot Problems:**
- **GRUB issues**: Can't find bootloader → Use rescue disk
- **Kernel panic**: Hardware problem or bad kernel → Boot older kernel
- **Service failures**: A service won't start → Check logs

### Q7: How do you troubleshoot a Linux system that won't boot?

**Step-by-Step Troubleshooting (Like a Doctor's Diagnosis):**

**Step 1: Is the Patient Breathing? (Power & Hardware)**
```bash
# Check if server responds to ping
ping server-ip

# If you have physical access, check:
# - Power lights on?
# - Hard drive lights blinking?
# - Any error beeps?
```

**Step 2: Can We Talk to the Patient? (Network Access)**
```bash
# Try different ways to connect:
ssh user@server-ip
# Try console access if available
# Try IPMI/iDRAC if available
```

**Step 3: What's the Last Thing They Remember? (Boot Menu)**
- **If GRUB menu appears**: Try different kernel versions
- **If stuck at GRUB**: Boot from rescue disk
- **If no display**: Check hardware connections

**Step 4: Emergency Room (Single User Mode)**
```bash
# At GRUB menu, press 'e' to edit
# Add to kernel line:
single
# or
rescue
# or
init=/bin/bash

# This boots to emergency mode
```

**Step 5: Medical Tests (Check Logs)**
```bash
# Once in emergency mode:
# Check filesystem
fsck /dev/sda1

# Check system logs
journalctl -xb
dmesg | tail -50

# Check disk space
df -h

# Check important files
ls -la /etc/fstab
ls -la /boot/
```

**Common Fixes:**

**Problem: Disk Full**
```bash
# Clean up space
rm -f /tmp/*
find /var/log -name "*.log" -mtime +7 -delete
```

**Problem: Bad /etc/fstab**
```bash
# Check syntax
cat /etc/fstab
# Comment out problematic lines with #
# Remount filesystem as read-write
mount -o remount,rw /
```

**Problem: Corrupted Filesystem**
```bash
# Check and repair filesystem
fsck -y /dev/sda1
```

**Prevention Tips:**
- Keep rescue USB handy
- Regular backups of `/etc/`
- Monitor disk space
- Document server configurations

---

## Process & Service Management

### Q8: How do you manage processes and services in Linux?

**Think of processes like workers in a factory:**

**What is a Process?**
- A running program (like a worker doing a job)
- Each process has a unique ID number (PID)
- Processes can start other processes (parent-child relationship)

**Viewing Processes:**
```bash
# See all running processes (like looking at all workers)
ps aux

# Real-time view (like a security camera)
top
# or better version
htop

# See process tree (family relationships)
pstree

# Find specific process
ps aux | grep nginx
pgrep nginx
```

**Managing Processes:**
```bash
# Kill a process (fire a worker)
kill PID
kill 1234

# Force kill (security escort out)
kill -9 PID
killall process_name

# Stop process temporarily (coffee break)
kill -STOP PID

# Resume stopped process (back to work)
kill -CONT PID
```

**Background & Foreground Jobs:**
```bash
# Run command in background (worker continues while you do other things)
command &

# See background jobs
jobs

# Bring background job to foreground
fg %1

# Send current job to background
Ctrl+Z (stop)
bg %1 (resume in background)
```

**Service Management with systemd:**

**Think of systemd like a factory manager:**

```bash
# Start a service (tell worker to start)
sudo systemctl start nginx

# Stop a service (tell worker to stop)
sudo systemctl stop nginx

# Restart a service (worker takes a break and comes back)
sudo systemctl restart nginx

# Reload configuration (worker learns new rules)
sudo systemctl reload nginx

# Enable service to start at boot (permanent worker)
sudo systemctl enable nginx

# Disable service from starting at boot (temporary worker)
sudo systemctl disable nginx

# Check service status (how is the worker doing?)
systemctl status nginx

# See all services
systemctl list-units --type=service
```

**Service States:**
- **active (running)**: Service is working normally ✅
- **inactive (dead)**: Service is stopped 🛑
- **failed**: Service tried to start but failed ❌
- **enabled**: Service will start automatically at boot 🔄
- **disabled**: Service won't start automatically ⏸️

**Example: Managing Web Server**
```bash
# Install web server
sudo yum install httpd

# Start the web server
sudo systemctl start httpd

# Make it start automatically when server boots
sudo systemctl enable httpd

# Check if it's working
systemctl status httpd
curl http://localhost

# If there's a problem, check logs
journalctl -u httpd
```

### Q9: How do you monitor system performance and resource usage?

**Think of monitoring like checking your car's dashboard:**

**CPU Monitoring (Engine RPM):**
```bash
# Real-time CPU usage
top
htop

# CPU usage over time
vmstat 1 5    # Check every 1 second, 5 times
sar -u 1 10   # CPU utilization every 1 second, 10 times

# Load average (how busy is the system?)
uptime
# Load average: 0.5 = 50% busy, 1.0 = 100% busy, 2.0 = overloaded
```

**Memory Monitoring (Fuel Gauge):**
```bash
# Current memory usage
free -h
# Shows:
# - Total: How much RAM you have
# - Used: How much is being used
# - Free: How much is available
# - Available: How much can be used for new programs

# Memory usage by process
ps aux --sort=-%mem | head -10

# Detailed memory info
cat /proc/meminfo
```

**Disk Usage (Odometer/Fuel Tank):**
```bash
# Disk space usage
df -h
# Shows how full each disk is

# Directory sizes
du -sh /var/*
# Shows size of each folder in /var

# Find large files
find / -type f -size +100M 2>/dev/null
# Find files bigger than 100MB
```

**Disk I/O Performance (How fast can you read/write):**
```bash
# I/O statistics
iostat -x 1
# Shows how busy your disks are

# Which processes are using disk
iotop
# Like top, but for disk usage
```

**Network Monitoring (Traffic):**
```bash
# Network connections
netstat -tulpn
ss -tulpn      # Modern version

# Network traffic
iftop          # Network traffic by connection
nload          # Simple network load

# Network statistics
ip -s link     # Interface statistics
```

**Quick Health Check Script:**
```bash
#!/bin/bash
echo "=== System Health Check ==="
echo "Load Average: $(uptime | awk -F'load average:' '{print $2}')"
echo "Memory Usage: $(free | grep Mem | awk '{printf "%.1f%%", $3/$2 * 100.0}')"
echo "Disk Usage: $(df -h / | tail -1 | awk '{print $5}')"
echo "Top CPU Process: $(ps aux --sort=-%cpu | head -2 | tail -1 | awk '{print $11, $3"%"}')"
```

**Setting Up Alerts:**
```bash
# Simple disk space alert
df -h | awk '$5 > 80 {print "WARNING: " $1 " is " $5 " full"}'

# Memory usage alert
free | grep Mem | awk '{if ($3/$2 > 0.9) print "WARNING: Memory usage is " ($3/$2)*100 "%"}'
```

---

## File Systems & Storage

### Q10: Explain different file systems and when to use them.

**Think of file systems like different ways to organize a library:**

**ext4** 📚 *Traditional Library*
- **Best for**: Linux desktop and servers
- **Pros**: Stable, fast, good for most uses
- **Cons**: No compression, limited features
- **Use when**: General purpose Linux systems

**XFS** 🏢 *Corporate Library*
- **Best for**: Large files, databases, high performance
- **Pros**: Excellent for big files, fast
- **Cons**: Cannot shrink, complex recovery
- **Use when**: File servers, databases, video editing

**Btrfs** 🔬 *Modern Digital Library*
- **Best for**: Advanced features, snapshots
- **Pros**: Snapshots, compression, self-healing
- **Cons**: Still developing, can be complex
- **Use when**: You need snapshots and advanced features

**ZFS** 🏛️ *Premium Enterprise Library*
- **Best for**: Enterprise storage, data integrity
- **Pros**: Amazing data protection, snapshots, compression
- **Cons**: High RAM usage, complex
- **Use when**: Critical data, enterprise environments

**FAT32/NTFS** 🏪 *International Library*
- **Best for**: USB drives, Windows compatibility
- **Use when**: Need to share files with Windows

**File System Commands:**
```bash
# See what file systems are mounted
df -T

# Check file system type
blkid /dev/sda1

# Create file systems
mkfs.ext4 /dev/sdb1
mkfs.xfs /dev/sdc1

# Check file system for errors
fsck /dev/sdb1
xfs_repair /dev/sdc1

# Mount file system
mkdir /mnt/data
mount /dev/sdb1 /mnt/data

# Permanent mounting (survives reboot)
echo "/dev/sdb1 /mnt/data ext4 defaults 0 2" >> /etc/fstab
```

### Q11: How do you manage disk partitions and LVM?

**Disk Partitioning (Like dividing a parking lot):**

**Basic Partitioning:**
```bash
# See all disks and partitions
lsblk
fdisk -l

# Create partitions (interactive)
fdisk /dev/sdb
# Commands inside fdisk:
# n = new partition
# p = primary partition
# w = write changes
# q = quit without saving

# Alternative: parted (more modern)
parted /dev/sdb
# (parted) mklabel gpt
# (parted) mkpart primary ext4 0% 100%
# (parted) quit
```

**LVM (Logical Volume Manager) - Like Smart Storage:**

**Think of LVM like building blocks:**
- **Physical Volume (PV)**: The actual hard drives
- **Volume Group (VG)**: A box that holds multiple drives
- **Logical Volume (LV)**: Virtual drives you create from the box

**LVM Setup:**
```bash
# Step 1: Create physical volume
pvcreate /dev/sdb1 /dev/sdc1

# Step 2: Create volume group
vgcreate mydata_vg /dev/sdb1 /dev/sdc1

# Step 3: Create logical volume
lvcreate -L 10G -n database_lv mydata_vg
lvcreate -L 20G -n webfiles_lv mydata_vg

# Step 4: Create file system
mkfs.ext4 /dev/mydata_vg/database_lv

# Step 5: Mount it
mkdir /var/database
mount /dev/mydata_vg/database_lv /var/database
```

**LVM Benefits:**
- **Resize volumes**: Make them bigger or smaller
- **Snapshots**: Take backups while system is running
- **Multiple disks**: Combine several disks into one big space

**LVM Management:**
```bash
# View LVM information
pvs    # Physical volumes
vgs    # Volume groups
lvs    # Logical volumes

# Extend logical volume (make it bigger)
lvextend -L +5G /dev/mydata_vg/database_lv
resize2fs /dev/mydata_vg/database_lv

# Create snapshot (backup while running)
lvcreate -L 1G -s -n database_snapshot /dev/mydata_vg/database_lv
```

**Real-World Example:**
```bash
# Scenario: Database is running out of space
# Check current usage
df -h /var/database

# Check available space in volume group
vgs

# Extend the logical volume
lvextend -L +10G /dev/mydata_vg/database_lv

# Resize the file system to use new space
resize2fs /dev/mydata_vg/database_lv

# Verify the change
df -h /var/database
```

---

## User & Permission Management

**Answer:**
- **Red Hat Enterprise Linux (RHEL)**: Enterprise-focused, subscription-based, stable releases
- **CentOS**: Community version of RHEL, free alternative
- **Ubuntu**: Debian-based, user-friendly, strong community support
- **SUSE**: Enterprise Linux with YaST management tool
- **Debian**: Stable, security-focused, basis for many distributions

**Key Differences:**
- Package managers (yum/dnf vs apt vs zypper)
- Release cycles (rolling vs fixed releases)
- Default configurations and services
- Commercial support availability

### Q2: Explain the Linux boot process in detail.

**Answer:**
1. **BIOS/UEFI**: Hardware initialization and POST
2. **Bootloader (GRUB)**: Loads kernel and initramfs
3. **Kernel**: Hardware detection, driver loading
4. **initramfs**: Temporary root filesystem
5. **systemd/init**: First process (PID 1), starts services
6. **Runlevels/Targets**: Different system states

**Command to check boot process:**
```bash
dmesg | less
journalctl -b
systemctl list-units --type=target
```

### Q3: How do you troubleshoot a Linux system that won't boot?

**Answer:**
1. **Check GRUB menu**: Access during boot, try different kernels
2. **Single-user mode**: Boot with `single` or `rescue` parameter
3. **Live CD/USB**: Boot from external media to diagnose
4. **Check logs**: `/var/log/messages`, `journalctl`
5. **File system check**: `fsck /dev/sdaX`
6. **Hardware issues**: RAM, disk, cables

### Q4: Explain file permissions in Linux and how to manage them.

**Answer:**
**Permission Types:**
- **r (4)**: Read permission
- **w (2)**: Write permission  
- **x (1)**: Execute permission

**Permission Groups:**
- Owner, Group, Others

**Examples:**
```bash
# View permissions
ls -la

# Change permissions
chmod 755 file.txt          # rwxr-xr-x
chmod u+x,g-w,o-r file.txt  # Symbolic notation

# Change ownership
chown user:group file.txt
chgrp group file.txt
```

**Special Permissions:**
- **SUID (4000)**: Run as file owner
- **SGID (2000)**: Run as group owner
- **Sticky bit (1000)**: Only owner can delete

### Q5: How do you monitor system performance in Linux?

**Answer:**
**CPU Monitoring:**
```bash
top                    # Real-time process viewer
htop                   # Enhanced top
vmstat 1               # Virtual memory statistics
sar -u 1 10           # CPU utilization
```

**Memory Monitoring:**
```bash
free -h               # Memory usage
cat /proc/meminfo     # Detailed memory info
vmstat -s             # Memory statistics
```

**Disk I/O:**
```bash
iostat -x 1           # I/O statistics
iotop                 # I/O by process
df -h                 # Disk space usage
du -sh /path          # Directory usage
```

**Network:**
```bash
netstat -tulpn        # Network connections
ss -tulpn             # Modern netstat alternative
iftop                 # Network traffic by interface
```

### Q12: How do you manage users, groups, and permissions?

**Think of Linux permissions like a building with security:**

**Users and Groups:**
- **User**: A person who can log in (like having a key card)
- **Group**: A team of users (like department access)
- **Root**: The building owner (can do anything)

**Creating Users:**
```bash
# Add new user
useradd john
useradd -m -s /bin/bash john    # -m creates home dir, -s sets shell

# Set password
passwd john

# Add user with specific details
useradd -m -c "John Smith" -s /bin/bash -G wheel john

# Delete user
userdel john
userdel -r john    # -r removes home directory too
```

**Managing Groups:**
```bash
# Create group
groupadd developers

# Add user to group
usermod -aG developers john    # -a = append, -G = groups

# Remove user from group
gpasswd -d john developers

# See user's groups
groups john
id john
```

**File Permissions (Like Room Access):**

**Permission Types:**
- **r (read)**: Can look at the file (like reading a book)
- **w (write)**: Can change the file (like editing a document)
- **x (execute)**: Can run the file (like using a program)

**Permission Groups:**
- **Owner**: The person who owns the file
- **Group**: People in the same team
- **Others**: Everyone else

**Reading Permissions:**
```bash
ls -la file.txt
# -rw-r--r-- 1 john developers 1024 Nov 2 10:30 file.txt
#  |||   |||
#  |||   ||+-- Others can read
#  |||   |+--- Group can read  
#  |||   +---- Group cannot write
#  ||+-------- Owner can write
#  |+--------- Owner can read
#  +---------- Not a directory (- means file, d means directory)
```

**Changing Permissions:**
```bash
# Numeric method (easier for beginners)
chmod 755 file.txt    # Owner: rwx (7), Group: rx (5), Others: rx (5)
chmod 644 file.txt    # Owner: rw (6), Group: r (4), Others: r (4)

# Symbolic method
chmod u+x file.txt    # Give owner execute permission
chmod g-w file.txt    # Remove write permission from group
chmod o=r file.txt    # Set others to read-only

# Common permissions:
chmod 755 script.sh   # Executable script
chmod 644 config.txt  # Configuration file
chmod 600 secret.txt  # Private file (only owner can read/write)
chmod 777 public.txt  # Everyone can do everything (dangerous!)
```

**Permission Numbers Quick Reference:**
- **7 = rwx** (read + write + execute)
- **6 = rw-** (read + write)
- **5 = r-x** (read + execute)
- **4 = r--** (read only)
- **3 = -wx** (write + execute, rare)
- **2 = -w-** (write only, rare)
- **1 = --x** (execute only)
- **0 = ---** (no permissions)

**Changing Ownership:**
```bash
# Change owner
chown john file.txt

# Change owner and group
chown john:developers file.txt

# Change group only
chgrp developers file.txt

# Recursive (for directories)
chown -R john:developers /var/www/
```

**Special Permissions:**

**SUID (Set User ID)** - File runs as the owner
```bash
chmod u+s program    # or chmod 4755 program
# Example: passwd command runs as root even when used by regular users
```

**SGID (Set Group ID)** - File runs as the group
```bash
chmod g+s program    # or chmod 2755 program
# On directories: new files inherit the directory's group
```

**Sticky Bit** - Only owner can delete files
```bash
chmod +t directory   # or chmod 1755 directory
# Example: /tmp directory - everyone can create files, but only owner can delete them
```

**Real-World Examples:**

**Web Server Files:**
```bash
# Web files should be readable by web server
chown -R apache:apache /var/www/html/
chmod -R 644 /var/www/html/*.html
chmod -R 755 /var/www/html/scripts/
```

**Database Files:**
```bash
# Database files should be private
chown -R mysql:mysql /var/lib/mysql/
chmod -R 600 /var/lib/mysql/*
```

**Shared Directory:**
```bash
# Shared project directory
mkdir /shared/project
chown root:developers /shared/project
chmod 2775 /shared/project    # SGID + group write access
```

### Q13: How do you manage sudo access and security?

**Sudo = "Super User Do" (Like giving someone a temporary master key)**

**Basic sudo Usage:**
```bash
# Run single command as root
sudo systemctl restart nginx

# Switch to root user
sudo su -

# Run command as different user
sudo -u apache touch /var/www/file.txt

# Edit files safely
sudo visudo    # Edit sudo configuration
sudoedit /etc/config.txt    # Edit file with your editor but save as root
```

**Configuring sudo (/etc/sudoers):**

**Basic Format:**
```
user    host=(users)    commands
```

**Examples:**
```bash
# Allow john to run any command as root
john ALL=(ALL) ALL

# Allow john to restart web services without password
john ALL=(ALL) NOPASSWD: /bin/systemctl restart httpd, /bin/systemctl restart nginx

# Allow developers group to manage web services
%developers ALL=(ALL) /bin/systemctl restart httpd, /bin/systemctl reload httpd

# Allow backup user to run backup scripts
backup ALL=(ALL) NOPASSWD: /usr/local/bin/backup.sh
```

**Best Practices:**
```bash
# Use separate files for different purposes
echo "john ALL=(ALL) NOPASSWD: /bin/systemctl restart httpd" > /etc/sudoers.d/webadmin

# Always use visudo to edit (checks syntax)
visudo /etc/sudoers.d/webadmin

# Give minimal permissions needed
# Instead of: john ALL=(ALL) ALL
# Better: john ALL=(ALL) /bin/systemctl restart httpd
```

**Security Features:**
```bash
# Log all sudo commands
# In /etc/sudoers:
Defaults logfile="/var/log/sudo.log"

# Require password every time
Defaults timestamp_timeout=0

# Send email alerts for failed sudo attempts
Defaults mail_badpass
Defaults mailto="admin@company.com"
```

**Common sudo Scenarios:**

**Developer Access:**
```bash
# Developers need to restart their applications
%developers ALL=(ALL) NOPASSWD: /bin/systemctl restart myapp, /bin/systemctl status myapp
```

**Database Admin:**
```bash
# DBA needs database management access
dba ALL=(ALL) /bin/systemctl * mysql, /usr/bin/mysql, /usr/bin/mysqldump
```

**Monitoring User:**
```bash
# Monitoring user needs read-only access to logs
monitor ALL=(ALL) NOPASSWD: /bin/cat /var/log/*, /bin/tail /var/log/*, /usr/bin/find /var/log/ -name "*.log"
```

---

## Network Administration

### Q14: How do you configure and manage network settings?

**Think of networking like setting up phone and internet in your house:**

**Basic Network Information:**
```bash
# See network interfaces (like checking all your phone jacks)
ip addr show
# or older command
ifconfig

# See network routes (like GPS directions)
ip route show
# or
route -n

# Test network connectivity (like calling someone)
ping google.com
ping 8.8.8.8

# Test specific ports (like checking if a service answers)
telnet google.com 80
nc -zv google.com 80
```

**Network Configuration Files:**

**RHEL/CentOS Style:**
```bash
# Interface configuration
/etc/sysconfig/network-scripts/ifcfg-eth0

# Example static IP configuration:
DEVICE=eth0
BOOTPROTO=static
IPADDR=192.168.1.100
NETMASK=255.255.255.0
GATEWAY=192.168.1.1
DNS1=8.8.8.8
DNS2=8.8.4.4
ONBOOT=yes
```

**Ubuntu/Debian Style (Netplan):**
```yaml
# /etc/netplan/01-netcfg.yaml
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: false
      addresses:
        - 192.168.1.100/24
      gateway4: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
```

**Network Commands:**

**Temporary Changes (lost after reboot):**
```bash
# Set IP address
ip addr add 192.168.1.100/24 dev eth0

# Set default gateway
ip route add default via 192.168.1.1

# Bring interface up/down
ip link set eth0 up
ip link set eth0 down
```

**Permanent Changes:**
```bash
# RHEL/CentOS: Edit config file then restart
systemctl restart network

# Ubuntu: Apply netplan
netplan apply

# Modern systems: Use NetworkManager
nmcli con show
nmcli con modify eth0 ipv4.addresses 192.168.1.100/24
nmcli con modify eth0 ipv4.gateway 192.168.1.1
nmcli con up eth0
```

**DNS Configuration:**
```bash
# DNS servers
/etc/resolv.conf
# Example:
nameserver 8.8.8.8
nameserver 8.8.4.4
search company.com

# Hostname
hostnamectl set-hostname myserver.company.com

# Host file (local DNS)
/etc/hosts
# Example:
192.168.1.100  myserver.company.com myserver
192.168.1.200  database.company.com database
```

**Network Troubleshooting:**

**Step 1: Check Physical Connection**
```bash
# Check if interface is up
ip link show eth0

# Check cable/link status
ethtool eth0
```

**Step 2: Check IP Configuration**
```bash
# Check IP address
ip addr show eth0

# Check routing
ip route show
```

**Step 3: Test Connectivity**
```bash
# Test local network
ping 192.168.1.1    # Gateway

# Test internet
ping 8.8.8.8        # Google DNS

# Test DNS resolution
nslookup google.com
dig google.com
```

**Step 4: Check Services**
```bash
# Check if services are listening
netstat -tulpn
ss -tulpn

# Check firewall
firewall-cmd --list-all
iptables -L
```

### Q15: How do you configure firewalls and network security?

**Think of firewalls like security guards at building entrances:**

**iptables (Traditional Firewall):**

**Basic Concepts:**
- **Tables**: Different types of rules (filter, nat, mangle)
- **Chains**: Different points where rules apply (INPUT, OUTPUT, FORWARD)
- **Rules**: Specific allow/deny decisions

**Basic iptables Commands:**
```bash
# See current rules
iptables -L -n -v

# Allow SSH (port 22)
iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# Allow HTTP and HTTPS
iptables -A INPUT -p tcp --dport 80 -j ACCEPT
iptables -A INPUT -p tcp --dport 443 -j ACCEPT

# Allow established connections (like letting invited guests in)
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# Block specific IP
iptables -A INPUT -s 192.168.1.100 -j DROP

# Block everything else (default deny)
iptables -P INPUT DROP

# Save rules (varies by distribution)
# RHEL/CentOS:
service iptables save
# Ubuntu:
iptables-save > /etc/iptables/rules.v4
```

**firewalld (Modern RHEL/CentOS):**

**Concepts:**
- **Zones**: Different security levels (public, internal, dmz)
- **Services**: Predefined port combinations
- **Rich Rules**: Complex rules

**firewalld Commands:**
```bash
# Check status
firewall-cmd --state

# See current zone
firewall-cmd --get-default-zone

# List all zones
firewall-cmd --get-zones

# See what's allowed in current zone
firewall-cmd --list-all

# Add service permanently
firewall-cmd --permanent --add-service=http
firewall-cmd --permanent --add-service=https
firewall-cmd --reload

# Add custom port
firewall-cmd --permanent --add-port=8080/tcp
firewall-cmd --reload

# Block IP address
firewall-cmd --permanent --add-rich-rule="rule family='ipv4' source address='192.168.1.100' reject"
firewall-cmd --reload
```

**ufw (Ubuntu Firewall):**
```bash
# Enable firewall
ufw enable

# Allow services
ufw allow ssh
ufw allow http
ufw allow https

# Allow specific port
ufw allow 8080/tcp

# Allow from specific IP
ufw allow from 192.168.1.100

# Block IP
ufw deny from 192.168.1.200

# See status
ufw status verbose
```

**Common Firewall Scenarios:**

**Web Server Setup:**
```bash
# Allow web traffic
firewall-cmd --permanent --add-service=http
firewall-cmd --permanent --add-service=https

# Allow SSH for management
firewall-cmd --permanent --add-service=ssh

# Apply changes
firewall-cmd --reload
```

**Database Server (only allow specific IPs):**
```bash
# Remove default zone from interface
firewall-cmd --permanent --zone=public --remove-interface=eth0

# Create custom zone
firewall-cmd --permanent --new-zone=database

# Add interface to new zone
firewall-cmd --permanent --zone=database --add-interface=eth0

# Allow database port only from web servers
firewall-cmd --permanent --zone=database --add-rich-rule="rule family='ipv4' source address='192.168.1.10' port port=3306 protocol=tcp accept"
firewall-cmd --permanent --zone=database --add-rich-rule="rule family='ipv4' source address='192.168.1.11' port port=3306 protocol=tcp accept"

# Allow SSH for management
firewall-cmd --permanent --zone=database --add-service=ssh

firewall-cmd --reload
```

**Port Scanning and Security Testing:**
```bash
# Scan for open ports
nmap -sS target_ip
nmap -p 1-1000 target_ip

# Check what's listening locally
netstat -tulpn | grep LISTEN
ss -tulpn | grep LISTEN

# Test specific port
nc -zv target_ip 22
telnet target_ip 80
```

---

## Security & Hardening

### Q6: Compare VMware ESXi, Hyper-V, and KVM.

**Answer:**

| Feature | VMware ESXi | Hyper-V | KVM |
|---------|-------------|---------|-----|
| **Type** | Type 1 Hypervisor | Type 1 Hypervisor | Type 2 Hypervisor |
| **Cost** | Commercial | Windows license | Open Source |
| **Performance** | Excellent | Very Good | Excellent |
| **Management** | vCenter | SCVMM/Hyper-V Manager | Various tools |
| **OS Support** | Wide range | Windows-focused | Linux-focused |

**KVM Commands:**
```bash
# List VMs
virsh list --all

# Start/Stop VM
virsh start vm-name
virsh shutdown vm-name

# Create VM
virt-install --name=test-vm --ram=2048 --vcpus=2 --disk path=/var/lib/libvirt/images/test.qcow2,size=20
```

### Q7: How do you optimize VM performance?

**Answer:**
1. **Resource Allocation:**
   - Right-size CPU and RAM
   - Avoid over-allocation
   - Use CPU affinity for critical VMs

2. **Storage Optimization:**
   - Use SSD for high I/O workloads
   - Implement thin provisioning
   - Use appropriate file systems

3. **Network Optimization:**
   - Use SR-IOV when available
   - Implement network load balancing
   - Optimize MTU sizes

4. **Hypervisor Tuning:**
   - Enable hardware virtualization features
   - Configure memory ballooning
   - Use paravirtualized drivers

---

## DevOps Tools

### Q21: Explain Git workflow and common commands in detail.

**Think of Git like a time machine for your code:**

**Basic Git Concepts:**
- **Repository**: A project folder with version history
- **Commit**: A snapshot of your code at a specific time
- **Branch**: A parallel version of your code
- **Merge**: Combining different branches together

**Basic Workflow:**
```bash
# Clone a repository (get a copy)
git clone https://github.com/company/project.git
cd project

# Check current status
git status

# See what changed
git diff

# Add files to staging area (prepare for commit)
git add file.txt
git add .              # Add all changed files
git add *.py           # Add all Python files

# Commit changes (take a snapshot)
git commit -m "Fix login bug"

# Push to remote repository
git push origin main

# Get latest changes from remote
git pull origin main
```

**Branch Management:**
```bash
# See all branches
git branch -a

# Create new branch
git checkout -b feature-login
# or newer syntax:
git switch -c feature-login

# Switch between branches
git checkout main
git switch main

# Merge branch
git checkout main
git merge feature-login

# Delete branch
git branch -d feature-login
```

**Advanced Git Operations:**
```bash
# View commit history
git log --oneline --graph
git log --author="John" --since="2023-01-01"

# Undo changes
git checkout -- file.txt    # Undo unstaged changes
git reset HEAD file.txt      # Unstage file
git reset --hard HEAD~1      # Undo last commit (dangerous!)

# Stash changes (temporary save)
git stash                    # Save current changes
git stash pop               # Restore saved changes
git stash list              # See all stashes

# Rebase (cleaner history)
git rebase main             # Move current branch on top of main

# Cherry-pick (copy specific commit)
git cherry-pick abc123      # Copy commit abc123 to current branch
```

**Git for System Administration:**
```bash
# Version control for configuration files
cd /etc
git init
git add .
git commit -m "Initial server configuration"

# Track changes
echo "new setting" >> /etc/app.conf
git add /etc/app.conf
git commit -m "Update app configuration"

# See what changed
git log --oneline
git diff HEAD~1 HEAD        # Compare with previous version
```

### Q22: How do you use Ansible for system administration?

**Think of Ansible like a remote control for multiple computers:**

**Why Ansible is Great:**
- **Agentless**: No software to install on managed servers
- **SSH-based**: Uses existing SSH connections
- **Idempotent**: Safe to run multiple times
- **YAML-based**: Easy to read and write

**Basic Ansible Setup:**
```bash
# Install Ansible
yum install ansible
apt install ansible

# Create inventory file
cat > /etc/ansible/hosts << EOF
[webservers]
web1.company.com
web2.company.com

[databases]
db1.company.com
db2.company.com

[all:vars]
ansible_user=admin
ansible_ssh_private_key_file=/root/.ssh/id_rsa
EOF

# Test connectivity
ansible all -m ping
```

**Ad-hoc Commands (Quick tasks):**
```bash
# Run commands on all servers
ansible all -m shell -a "uptime"
ansible all -m shell -a "df -h"

# Install package on web servers
ansible webservers -m yum -a "name=httpd state=present"

# Start service
ansible webservers -m service -a "name=httpd state=started enabled=yes"

# Copy file to servers
ansible all -m copy -a "src=/local/file.txt dest=/remote/file.txt"

# Check if file exists
ansible all -m stat -a "path=/etc/httpd/conf/httpd.conf"
```

**Ansible Playbooks (Complex automation):**

**Basic Playbook Structure:**
```yaml
---
- name: Configure Web Servers
  hosts: webservers
  become: yes
  vars:
    http_port: 80
    max_clients: 200
  
  tasks:
    - name: Install Apache
      yum:
        name: httpd
        state: present
    
    - name: Start Apache
      service:
        name: httpd
        state: started
        enabled: yes
    
    - name: Open firewall
      firewalld:
        service: http
        permanent: yes
        state: enabled
      notify: reload firewall
  
  handlers:
    - name: reload firewall
      service:
        name: firewalld
        state: reloaded
```

**Real-World Playbook Examples:**

**System Update Playbook:**
```yaml
---
- name: Update All Servers
  hosts: all
  become: yes
  
  tasks:
    - name: Update packages (RHEL/CentOS)
      yum:
        name: "*"
        state: latest
      when: ansible_os_family == "RedHat"
    
    - name: Update packages (Ubuntu/Debian)
      apt:
        upgrade: dist
        update_cache: yes
      when: ansible_os_family == "Debian"
    
    - name: Check if reboot required
      stat:
        path: /var/run/reboot-required
      register: reboot_required
      when: ansible_os_family == "Debian"
    
    - name: Reboot if required
      reboot:
        reboot_timeout: 300
      when: reboot_required.stat.exists | default(false)
```

**Security Hardening Playbook:**
```yaml
---
- name: Security Hardening
  hosts: all
  become: yes
  
  tasks:
    - name: Disable root SSH login
      lineinfile:
        path: /etc/ssh/sshd_config
        regexp: '^PermitRootLogin'
        line: 'PermitRootLogin no'
      notify: restart ssh
    
    - name: Install fail2ban
      package:
        name: fail2ban
        state: present
    
    - name: Configure automatic updates
      package:
        name: unattended-upgrades
        state: present
      when: ansible_os_family == "Debian"
  
  handlers:
    - name: restart ssh
      service:
        name: sshd
        state: restarted
```

**Running Playbooks:**
```bash
# Run playbook
ansible-playbook site.yml

# Run on specific hosts
ansible-playbook -l webservers site.yml

# Check what would change (dry run)
ansible-playbook --check site.yml

# Run with extra variables
ansible-playbook site.yml -e "http_port=8080"

# Verbose output
ansible-playbook -v site.yml
```

### Q23: Explain Docker and Kubernetes basics for system administrators.

**Docker - Think of containers like shipping containers for applications:**

**What is Docker?**
- **Container**: A lightweight package that includes everything needed to run an application
- **Image**: A blueprint for creating containers
- **Dockerfile**: Recipe for building images

**Basic Docker Commands:**
```bash
# Install Docker
yum install docker
systemctl start docker
systemctl enable docker

# Download and run a container
docker run hello-world
docker run -d -p 80:80 nginx    # -d = background, -p = port mapping

# List containers
docker ps              # Running containers
docker ps -a           # All containers

# List images
docker images

# Stop container
docker stop container_id
docker stop nginx

# Remove container
docker rm container_id

# Remove image
docker rmi image_name
```

**Building Custom Images:**
```dockerfile
# Dockerfile example
FROM centos:7

# Install web server
RUN yum update -y && yum install -y httpd

# Copy website files
COPY website/ /var/www/html/

# Expose port
EXPOSE 80

# Start service
CMD ["httpd", "-D", "FOREGROUND"]
```

```bash
# Build image
docker build -t mywebsite .

# Run custom container
docker run -d -p 8080:80 mywebsite
```

**Docker for System Administration:**
```bash
# Run temporary container for troubleshooting
docker run -it --rm centos:7 bash

# Mount host directory in container
docker run -v /host/logs:/container/logs centos:7

# Run container with host network
docker run --network host nginx

# Inspect container details
docker inspect container_id

# View container logs
docker logs container_id
docker logs -f container_id    # Follow logs
```

**Kubernetes - Think of it like an orchestra conductor for containers:**

**What is Kubernetes?**
- **Pod**: Smallest unit (usually one container)
- **Service**: Network access to pods
- **Deployment**: Manages multiple copies of pods
- **Namespace**: Logical separation of resources

**Basic kubectl Commands:**
```bash
# Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
mv kubectl /usr/local/bin/

# Check cluster status
kubectl cluster-info
kubectl get nodes

# View resources
kubectl get pods
kubectl get services
kubectl get deployments

# Describe resource
kubectl describe pod pod-name
kubectl describe service service-name

# Create deployment
kubectl create deployment nginx --image=nginx
kubectl scale deployment nginx --replicas=3

# Expose service
kubectl expose deployment nginx --port=80 --type=LoadBalancer

# Delete resources
kubectl delete deployment nginx
kubectl delete service nginx
```

**YAML Configuration Examples:**

**Simple Pod:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-pod
spec:
  containers:
  - name: web
    image: nginx
    ports:
    - containerPort: 80
```

**Deployment with Service:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: web
        image: nginx
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 80
  type: LoadBalancer
```

**Apply configuration:**
```bash
kubectl apply -f deployment.yaml
kubectl get deployments
kubectl get services
```

**Kubernetes for System Administrators:**
```bash
# Check resource usage
kubectl top nodes
kubectl top pods

# Get logs
kubectl logs pod-name
kubectl logs -f deployment/nginx    # Follow logs

# Execute commands in pod
kubectl exec -it pod-name -- bash

# Port forwarding for testing
kubectl port-forward pod/nginx-pod 8080:80

# Update deployment
kubectl set image deployment/nginx nginx=nginx:1.21

# Roll back deployment
kubectl rollout undo deployment/nginx
```

**Benefits for System Administrators:**
1. **Consistency**: Same environment everywhere
2. **Scalability**: Easy to scale applications up/down
3. **Resource efficiency**: Better server utilization
4. **Easy rollbacks**: Quick recovery from problems
5. **Self-healing**: Automatic restart of failed containers

---

## Monitoring & Alerting

**Answer:**
**Basic Workflow:**
```bash
# Clone repository
git clone https://github.com/user/repo.git

# Check status
git status

# Add changes
git add .
git add file.txt

# Commit changes
git commit -m "Commit message"

# Push to remote
git push origin main

# Pull updates
git pull origin main

# Create branch
git checkout -b feature-branch

# Merge branch
git checkout main
git merge feature-branch
```

**Advanced Operations:**
```bash
# Rebase
git rebase main

# Stash changes
git stash
git stash pop

# View history
git log --oneline --graph
```

### Q9: How do you use Ansible for system administration?

**Answer:**
**Ansible Basics:**
- Agentless automation tool
- Uses SSH for communication
- YAML-based playbooks
- Idempotent operations

**Example Playbook:**
```yaml
---
- name: Configure web servers
  hosts: webservers
  become: yes
  tasks:
    - name: Install Apache
      yum:
        name: httpd
        state: present
    
    - name: Start Apache service
      service:
        name: httpd
        state: started
        enabled: yes
    
    - name: Copy configuration file
      template:
        src: httpd.conf.j2
        dest: /etc/httpd/conf/httpd.conf
      notify: restart apache
  
  handlers:
    - name: restart apache
      service:
        name: httpd
        state: restarted
```

**Common Commands:**
```bash
# Run playbook
ansible-playbook site.yml

# Run ad-hoc command
ansible all -m ping
ansible webservers -m shell -a "uptime"
```

### Q10: Explain Docker and Kubernetes basics.

**Answer:**
**Docker Concepts:**
- **Container**: Lightweight, portable application environment
- **Image**: Template for creating containers
- **Dockerfile**: Instructions to build images

**Basic Docker Commands:**
```bash
# Run container
docker run -d -p 80:80 nginx

# List containers
docker ps
docker ps -a

# Build image
docker build -t myapp .

# Execute command in container
docker exec -it container_id bash
```

**Kubernetes Concepts:**
- **Pod**: Smallest deployable unit
- **Service**: Network access to pods
- **Deployment**: Manages pod replicas
- **Namespace**: Resource isolation

**Basic kubectl Commands:**
```bash
# Get resources
kubectl get pods
kubectl get services
kubectl get deployments

# Describe resource
kubectl describe pod pod-name

# Apply configuration
kubectl apply -f deployment.yaml

# Scale deployment
kubectl scale deployment app --replicas=3
```

---

## Monitoring & Alerting

### Q24: How do you set up comprehensive monitoring with Prometheus and Grafana?

**Think of monitoring like having security cameras and alarms for your servers:**

**What is Prometheus?**
- **Time-series database**: Stores metrics over time
- **Pull-based**: Asks servers for their status regularly
- **Powerful queries**: PromQL language for analyzing data
- **Alerting**: Can trigger alerts based on conditions

**What is Grafana?**
- **Visualization tool**: Creates beautiful dashboards
- **Multiple data sources**: Works with Prometheus, MySQL, etc.
- **Alerting**: Visual alerts and notifications
- **Sharing**: Easy to share dashboards with team

**Setting up Prometheus:**

**Installation:**
```bash
# Create prometheus user
useradd --no-create-home --shell /bin/false prometheus

# Download Prometheus
cd /tmp
wget https://github.com/prometheus/prometheus/releases/download/v2.40.0/prometheus-2.40.0.linux-amd64.tar.gz
tar xvf prometheus-2.40.0.linux-amd64.tar.gz

# Install binaries
cp prometheus-2.40.0.linux-amd64/prometheus /usr/local/bin/
cp prometheus-2.40.0.linux-amd64/promtool /usr/local/bin/
chown prometheus:prometheus /usr/local/bin/prometheus
chown prometheus:prometheus /usr/local/bin/promtool

# Create directories
mkdir /etc/prometheus
mkdir /var/lib/prometheus
chown prometheus:prometheus /etc/prometheus
chown prometheus:prometheus /var/lib/prometheus
```

**Prometheus Configuration:**
```yaml
# /etc/prometheus/prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - "alert_rules.yml"

alerting:
  alertmanagers:
    - static_configs:
        - targets:
          - alertmanager:9093

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']
  
  - job_name: 'node-exporter'
    static_configs:
      - targets: 
        - 'web1:9100'
        - 'web2:9100'
        - 'db1:9100'
  
  - job_name: 'apache'
    static_configs:
      - targets: ['web1:9117', 'web2:9117']
```

**Node Exporter Setup (for system metrics):**
```bash
# Download Node Exporter
wget https://github.com/prometheus/node_exporter/releases/download/v1.5.0/node_exporter-1.5.0.linux-amd64.tar.gz
tar xvf node_exporter-1.5.0.linux-amd64.tar.gz
cp node_exporter-1.5.0.linux-amd64/node_exporter /usr/local/bin/
chown prometheus:prometheus /usr/local/bin/node_exporter

# Create systemd service
cat > /etc/systemd/system/node_exporter.service << EOF
[Unit]
Description=Node Exporter
After=network.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/node_exporter
Restart=always

[Install]
WantedBy=multi-user.target
EOF

# Start services
systemctl daemon-reload
systemctl start node_exporter
systemctl enable node_exporter
systemctl start prometheus
systemctl enable prometheus
```

**Setting up Grafana:**
```bash
# Install Grafana
wget https://dl.grafana.com/enterprise/release/grafana-enterprise-9.3.2-1.x86_64.rpm
yum install grafana-enterprise-9.3.2-1.x86_64.rpm

# Start Grafana
systemctl start grafana-server
systemctl enable grafana-server

# Access Grafana at http://server:3000
# Default login: admin/admin
```

**Creating Dashboards:**
1. **Add Prometheus as data source**: http://localhost:9090
2. **Import dashboard**: Use ID 1860 for Node Exporter Full
3. **Create custom panels** for specific metrics

**Useful Prometheus Queries (PromQL):**
```promql
# CPU usage percentage
100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Memory usage percentage  
(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100

# Disk usage percentage
100 - ((node_filesystem_avail_bytes * 100) / node_filesystem_size_bytes)

# Load average
node_load1

# Network traffic
rate(node_network_receive_bytes_total[5m])
rate(node_network_transmit_bytes_total[5m])

# HTTP request rate
rate(http_requests_total[5m])

# Error rate
rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m])
```

**Alert Rules:**
```yaml
# /etc/prometheus/alert_rules.yml
groups:
  - name: system_alerts
    rules:
      - alert: HighCPUUsage
        expr: 100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High CPU usage on {{ $labels.instance }}"
          description: "CPU usage is above 80% for more than 5 minutes"
      
      - alert: HighMemoryUsage
        expr: (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100 > 90
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High memory usage on {{ $labels.instance }}"
          description: "Memory usage is above 90%"
      
      - alert: DiskSpaceLow
        expr: 100 - ((node_filesystem_avail_bytes * 100) / node_filesystem_size_bytes) > 85
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Low disk space on {{ $labels.instance }}"
          description: "Disk usage is above 85%"
      
      - alert: ServiceDown
        expr: up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Service {{ $labels.job }} is down"
          description: "{{ $labels.instance }} has been down for more than 1 minute"
```

### Q25: Compare different monitoring solutions and their use cases.

**Think of monitoring tools like different types of doctors:**

**Prometheus** 🔬 *Research Scientist*
- **Best for**: Cloud-native applications, microservices
- **Strengths**: Time-series data, powerful queries, scalable
- **Weaknesses**: Steep learning curve, complex setup
- **Use when**: Modern applications, need custom metrics

**Nagios** 👨‍⚕️ *Family Doctor*
- **Best for**: Traditional infrastructure, network devices
- **Strengths**: Mature, extensive plugins, good alerting
- **Weaknesses**: Old interface, complex configuration
- **Use when**: Legacy systems, network monitoring

**Zabbix** 🏥 *Hospital System*
- **Best for**: Enterprise environments, all-in-one solution
- **Strengths**: Web interface, auto-discovery, templating
- **Weaknesses**: Heavy resource usage, complex for simple setups
- **Use when**: Large enterprise, need everything in one tool

**Grafana** 📊 *Data Analyst*
- **Best for**: Data visualization, dashboards
- **Strengths**: Beautiful charts, multiple data sources
- **Weaknesses**: Not a monitoring system itself
- **Use when**: Need pretty dashboards for any data source

**New Relic** ☁️ *Specialist Doctor*
- **Best for**: Application performance monitoring
- **Strengths**: Easy setup, cloud-based, APM features
- **Weaknesses**: Expensive, vendor lock-in
- **Use when**: Need quick setup, budget allows SaaS

**Comparison Table:**

| Tool | Setup Difficulty | Cost | Best For | Alerting | Dashboards |
|------|-----------------|------|----------|----------|------------|
| **Prometheus** | Hard | Free | Modern apps | Good | Basic |
| **Nagios** | Medium | Free/Paid | Traditional | Excellent | Basic |
| **Zabbix** | Medium | Free | Enterprise | Good | Good |
| **Grafana** | Easy | Free/Paid | Visualization | Basic | Excellent |
| **New Relic** | Easy | Expensive | APM | Good | Good |

**Setting up Nagios (Traditional Monitoring):**
```bash
# Install Nagios
yum install nagios nagios-plugins-all

# Basic host configuration
cat > /etc/nagios/conf.d/servers.cfg << EOF
define host {
    use                     linux-server
    host_name               web1
    alias                   Web Server 1
    address                 192.168.1.10
    max_check_attempts      5
    check_period            24x7
    notification_interval   120
    notification_period     24x7
}

define service {
    use                     generic-service
    host_name               web1
    service_description     HTTP
    check_command           check_http
}

define service {
    use                     generic-service
    host_name               web1
    service_description     SSH
    check_command           check_ssh
}
EOF

# Start Nagios
systemctl start nagios
systemctl enable nagios
```

**Setting up Zabbix (Enterprise Monitoring):**
```bash
# Install Zabbix server
rpm -Uvh https://repo.zabbix.com/zabbix/6.0/rhel/8/x86_64/zabbix-release-6.0-1.el8.noarch.rpm
yum install zabbix-server-mysql zabbix-web-mysql zabbix-apache-conf zabbix-sql-scripts zabbix-selinux-policy

# Set up database
mysql -uroot -p
> create database zabbix character set utf8mb4 collate utf8mb4_bin;
> create user zabbix@localhost identified by 'password';
> grant all privileges on zabbix.* to zabbix@localhost;

# Import schema
zcat /usr/share/doc/zabbix-sql-scripts/mysql/server.sql.gz | mysql -uzabbix -p zabbix

# Configure Zabbix
echo "DBPassword=password" >> /etc/zabbix/zabbix_server.conf

# Start services
systemctl start zabbix-server zabbix-agent httpd php-fpm
systemctl enable zabbix-server zabbix-agent httpd php-fpm
```

**Choosing the Right Tool:**

**For Small Business (1-10 servers):**
- **Simple**: Nagios with basic checks
- **Modern**: Prometheus + Grafana
- **Easy**: Cloud service like New Relic

**For Medium Business (10-100 servers):**
- **Traditional**: Zabbix for everything
- **Modern**: Prometheus + Grafana + AlertManager
- **Hybrid**: Nagios for infrastructure + New Relic for applications

**For Enterprise (100+ servers):**
- **Comprehensive**: Zabbix or commercial solution
- **Cloud-native**: Prometheus ecosystem
- **Multiple tools**: Specialized tools for different purposes

**Best Practices:**
1. **Start simple**: Don't over-engineer initially
2. **Monitor what matters**: Focus on business impact
3. **Set meaningful alerts**: Avoid alert fatigue
4. **Document everything**: Runbooks for common issues
5. **Regular review**: Adjust thresholds based on experience

---

## Cloud Services

**Answer:**
**Prometheus Setup:**
```yaml
# prometheus.yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']
  
  - job_name: 'node'
    static_configs:
      - targets: ['localhost:9100']
```

**Node Exporter Installation:**
```bash
# Download and install node_exporter
wget https://github.com/prometheus/node_exporter/releases/download/v1.6.1/node_exporter-1.6.1.linux-amd64.tar.gz
tar xvfz node_exporter-1.6.1.linux-amd64.tar.gz
sudo cp node_exporter-1.6.1.linux-amd64/node_exporter /usr/local/bin/

# Create systemd service
sudo tee /etc/systemd/system/node_exporter.service > /dev/null <<EOF
[Unit]
Description=Node Exporter
After=network.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl enable node_exporter
sudo systemctl start node_exporter
```

### Q12: Compare different monitoring solutions.

**Answer:**

| Tool | Strengths | Use Cases |
|------|-----------|-----------|
| **Prometheus** | Time-series DB, pull-based, powerful queries | Cloud-native, microservices |
| **Nagios** | Mature, extensive plugins, alerting | Traditional infrastructure |
| **Zabbix** | All-in-one solution, web interface | Enterprise monitoring |
| **Grafana** | Excellent visualization, multiple data sources | Dashboards and reporting |
| **New Relic** | APM, easy setup, cloud-based | Application performance |

---

## Cloud Services

### Q26: Compare AWS, Azure, and Google Cloud platforms.

**Think of cloud providers like different shopping malls - each has similar stores but different layouts:**

**Amazon Web Services (AWS)** 🏬 *The biggest mall*
- **Market leader**: First and largest cloud provider
- **Service breadth**: Most services available
- **Complexity**: Can be overwhelming for beginners
- **Pricing**: Pay-as-you-go, can get expensive

**Microsoft Azure** 🏢 *The business mall*
- **Enterprise focus**: Great integration with Microsoft products
- **Hybrid cloud**: Strong on-premises integration
- **Windows-friendly**: Best for Windows-heavy environments
- **Pricing**: Competitive, good for existing Microsoft customers

**Google Cloud Platform (GCP)** 🔬 *The innovative mall*
- **Data and AI**: Strong in analytics and machine learning
- **Performance**: Fast global network
- **Simplicity**: Often easier to use than AWS
- **Pricing**: Generally cheaper, sustained use discounts

**Service Comparison:**

| Service Category | AWS | Azure | Google Cloud |
|-----------------|-----|-------|--------------|
| **Compute** | EC2 | Virtual Machines | Compute Engine |
| **Storage** | S3, EBS | Blob Storage, Disks | Cloud Storage |
| **Database** | RDS, DynamoDB | SQL Database, Cosmos DB | Cloud SQL, Firestore |
| **Networking** | VPC | Virtual Network | VPC |
| **Containers** | EKS, ECS | AKS | GKE |
| **Serverless** | Lambda | Functions | Cloud Functions |
| **AI/ML** | SageMaker | Machine Learning | AI Platform |

**AWS Basics for System Administrators:**

**EC2 (Virtual Servers):**
```bash
# Install AWS CLI
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

# Configure AWS CLI
aws configure
# Enter: Access Key, Secret Key, Region, Output format

# List instances
aws ec2 describe-instances

# Start/Stop instances
aws ec2 start-instances --instance-ids i-1234567890abcdef0
aws ec2 stop-instances --instance-ids i-1234567890abcdef0

# Create new instance
aws ec2 run-instances \
    --image-id ami-0abcdef1234567890 \
    --count 1 \
    --instance-type t3.micro \
    --key-name my-key-pair \
    --security-group-ids sg-903004f8 \
    --subnet-id subnet-6e7f829e
```

**S3 (Object Storage):**
```bash
# List buckets
aws s3 ls

# Copy file to S3
aws s3 cp localfile.txt s3://mybucket/

# Sync directory
aws s3 sync /local/directory s3://mybucket/folder/

# Download file
aws s3 cp s3://mybucket/file.txt localfile.txt
```

**VPC (Networking):**
```bash
# List VPCs
aws ec2 describe-vpcs

# Create security group
aws ec2 create-security-group \
    --group-name MySecurityGroup \
    --description "My security group"

# Add rule to security group
aws ec2 authorize-security-group-ingress \
    --group-id sg-903004f8 \
    --protocol tcp \
    --port 22 \
    --cidr 0.0.0.0/0
```

**Azure Basics:**
```bash
# Install Azure CLI
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash

# Login
az login

# List VMs
az vm list

# Start/Stop VM
az vm start --name MyVM --resource-group MyResourceGroup
az vm stop --name MyVM --resource-group MyResourceGroup

# Create VM
az vm create \
    --resource-group MyResourceGroup \
    --name MyVM \
    --image UbuntuLTS \
    --admin-username azureuser \
    --generate-ssh-keys
```

**Google Cloud Basics:**
```bash
# Install gcloud CLI
curl https://sdk.cloud.google.com | bash
exec -l $SHELL

# Initialize
gcloud init

# List instances
gcloud compute instances list

# Start/Stop instance
gcloud compute instances start instance-name
gcloud compute instances stop instance-name

# Create instance
gcloud compute instances create my-instance \
    --zone=us-central1-a \
    --machine-type=n1-standard-1 \
    --image-family=ubuntu-2004-lts \
    --image-project=ubuntu-os-cloud
```

### Q27: How do you ensure high availability and disaster recovery in the cloud?

**Think of HA/DR like building a house that can survive earthquakes:**

**High Availability (HA) - The house stays standing:**

**1. Multi-Zone Deployment:**
```bash
# AWS: Deploy across multiple Availability Zones
# Create load balancer across zones
aws elbv2 create-load-balancer \
    --name my-load-balancer \
    --subnets subnet-12345678 subnet-87654321 \
    --security-groups sg-12345678

# Launch instances in different zones
aws ec2 run-instances \
    --image-id ami-12345678 \
    --count 2 \
    --instance-type t3.micro \
    --subnet-id subnet-12345678    # Zone A

aws ec2 run-instances \
    --image-id ami-12345678 \
    --count 2 \
    --instance-type t3.micro \
    --subnet-id subnet-87654321    # Zone B
```

**2. Auto Scaling:**
```bash
# Create launch template
aws ec2 create-launch-template \
    --launch-template-name my-template \
    --launch-template-data '{"ImageId":"ami-12345678","InstanceType":"t3.micro"}'

# Create auto scaling group
aws autoscaling create-auto-scaling-group \
    --auto-scaling-group-name my-asg \
    --launch-template LaunchTemplateName=my-template \
    --min-size 2 \
    --max-size 10 \
    --desired-capacity 4 \
    --availability-zones us-east-1a us-east-1b
```

**3. Database High Availability:**
```bash
# AWS RDS Multi-AZ
aws rds create-db-instance \
    --db-instance-identifier mydb \
    --db-instance-class db.t3.micro \
    --engine mysql \
    --multi-az \
    --backup-retention-period 7
```

**Disaster Recovery (DR) - Rebuild after earthquake:**

**DR Strategies:**

**1. Backup and Restore (Cheapest, Slowest):**
- **RTO**: 4-24 hours
- **RPO**: 1-24 hours
- **Cost**: Low
```bash
# Automated backups
aws rds create-db-snapshot \
    --db-instance-identifier mydb \
    --db-snapshot-identifier mydb-snapshot-$(date +%Y%m%d)

# Cross-region backup
aws s3 sync s3://my-backup-bucket s3://my-dr-bucket --region us-west-2
```

**2. Pilot Light (Medium cost, Medium speed):**
- **RTO**: 1-4 hours
- **RPO**: 15 minutes to 1 hour
- **Cost**: Medium
```bash
# Keep minimal infrastructure running in DR region
# Database replication + basic compute capacity
```

**3. Warm Standby (Higher cost, Faster):**
- **RTO**: 15 minutes to 1 hour
- **RPO**: 5-15 minutes
- **Cost**: High
```bash
# Run scaled-down version in DR region
# Can scale up quickly when needed
```

**4. Hot Standby/Multi-Site (Highest cost, Fastest):**
- **RTO**: 0-15 minutes
- **RPO**: 0-5 minutes
- **Cost**: Highest
```bash
# Full duplicate environment
# Active-active or active-passive
```

**Implementing DR with Infrastructure as Code:**

**Terraform Example:**
```hcl
# main.tf
provider "aws" {
  region = var.primary_region
}

provider "aws" {
  alias  = "dr"
  region = var.dr_region
}

# Primary region resources
resource "aws_instance" "web" {
  count           = 2
  ami             = "ami-12345678"
  instance_type   = "t3.micro"
  availability_zone = data.aws_availability_zones.available.names[count.index]
  
  tags = {
    Name = "web-${count.index}"
    Environment = "production"
  }
}

# DR region resources
resource "aws_instance" "web_dr" {
  provider        = aws.dr
  count           = 1
  ami             = "ami-12345678"
  instance_type   = "t3.micro"
  
  tags = {
    Name = "web-dr-${count.index}"
    Environment = "dr"
  }
}

# Database with cross-region read replica
resource "aws_db_instance" "main" {
  identifier = "main-db"
  engine     = "mysql"
  multi_az   = true
  backup_retention_period = 7
}

resource "aws_db_instance" "read_replica" {
  provider = aws.dr
  identifier = "main-db-replica"
  replicate_source_db = aws_db_instance.main.id
}
```

**DR Testing:**
```bash
# Regular DR drills
#!/bin/bash
echo "Starting DR drill..."

# 1. Simulate primary region failure
echo "Simulating primary region failure"

# 2. Promote read replica to master
aws rds promote-read-replica --db-instance-identifier main-db-replica

# 3. Update DNS to point to DR region
aws route53 change-resource-record-sets --hosted-zone-id Z123456789 \
  --change-batch file://dr-dns-change.json

# 4. Scale up DR infrastructure
aws autoscaling update-auto-scaling-group \
  --auto-scaling-group-name dr-asg \
  --desired-capacity 4

# 5. Test application functionality
curl -f http://dr-app.company.com/health || exit 1

echo "DR drill completed successfully"
```

**Best Practices:**
1. **Automate everything**: Manual processes fail during stress
2. **Test regularly**: DR plans that aren't tested don't work
3. **Monitor RTO/RPO**: Measure actual vs target recovery times
4. **Document procedures**: Clear runbooks for DR scenarios
5. **Train staff**: Everyone should know their role in DR
6. **Regular backups**: Automated, tested, and verified
7. **Cross-region replication**: Don't keep all eggs in one basket

---

## Storage & Backup

**Answer:**

| Service Category | AWS | Azure | Google Cloud |
|------------------|-----|-------|--------------|
| **Compute** | EC2 | Virtual Machines | Compute Engine |
| **Storage** | S3, EBS | Blob Storage, Disks | Cloud Storage |
| **Database** | RDS, DynamoDB | SQL Database | Cloud SQL |
| **Networking** | VPC | Virtual Network | VPC |
| **Container** | EKS, ECS | AKS | GKE |

**AWS EC2 Management:**
```bash
# List instances
aws ec2 describe-instances

# Start/Stop instance
aws ec2 start-instances --instance-ids i-1234567890abcdef0
aws ec2 stop-instances --instance-ids i-1234567890abcdef0

# Create security group
aws ec2 create-security-group --group-name my-sg --description "My security group"
```

### Q14: How do you ensure high availability in the cloud?

**Answer:**
1. **Multi-AZ Deployment**: Distribute resources across availability zones
2. **Load Balancing**: Use Application/Network Load Balancers
3. **Auto Scaling**: Automatically adjust capacity based on demand
4. **Database Replication**: Master-slave or multi-master setup
5. **Backup and Recovery**: Regular snapshots and cross-region backups
6. **Health Checks**: Monitor application and infrastructure health
7. **Infrastructure as Code**: Use Terraform/CloudFormation for consistency

---

## Storage & Backup

### Q28: Design a comprehensive backup and disaster recovery strategy.

**Think of backup strategy like insurance for your data:**

**The 3-2-1 Rule (Golden Standard):**
- **3** copies of important data
- **2** different storage media types
- **1** copy stored offsite

**Backup Types:**

**Full Backup** 📦 *Complete copy*
- **What**: Everything backed up
- **Pros**: Complete restore, easy to manage
- **Cons**: Takes long time, uses lots of space
- **When**: Weekly or monthly

**Incremental Backup** 📄 *Only changes since last backup*
- **What**: Only files changed since last backup
- **Pros**: Fast, uses less space
- **Cons**: Complex restore (need all incrementals)
- **When**: Daily

**Differential Backup** 📋 *Changes since last full*
- **What**: All changes since last full backup
- **Pros**: Faster restore than incremental
- **Cons**: Gets larger over time
- **When**: Daily or weekly

**Implementation Examples:**

**Simple File Backup with rsync:**
```bash
#!/bin/bash
# daily-backup.sh

# Configuration
SOURCE_DIRS="/home /etc /var/www"
BACKUP_ROOT="/backup"
REMOTE_SERVER="backup-server.company.com"
DATE=$(date +%Y%m%d)
RETENTION_DAYS=30

# Local backup
echo "Starting backup for $DATE"
for dir in $SOURCE_DIRS; do
    echo "Backing up $dir"
    rsync -av --delete "$dir/" "$BACKUP_ROOT/$(basename $dir)/"
done

# Remote sync
echo "Syncing to remote server"
rsync -av --delete "$BACKUP_ROOT/" "$REMOTE_SERVER:/backup/$(hostname)/"

# Cleanup old backups
find "$BACKUP_ROOT" -type f -mtime +$RETENTION_DAYS -delete

echo "Backup completed successfully"
```

**Database Backup Script:**
```bash
#!/bin/bash
# database-backup.sh

# Configuration
DB_USER="backup_user"
DB_PASS="secure_password"
BACKUP_DIR="/backup/databases"
DATE=$(date +%Y%m%d_%H%M%S)
RETENTION_DAYS=7

# Create backup directory
mkdir -p "$BACKUP_DIR"

# MySQL backup
echo "Starting MySQL backup"
for db in $(mysql -u$DB_USER -p$DB_PASS -e "SHOW DATABASES;" | grep -Ev "(Database|information_schema|performance_schema|mysql|sys)"); do
    echo "Backing up database: $db"
    mysqldump -u$DB_USER -p$DB_PASS \
        --single-transaction \
        --routines \
        --triggers \
        --events \
        "$db" | gzip > "$BACKUP_DIR/${db}_${DATE}.sql.gz"
done

# PostgreSQL backup
echo "Starting PostgreSQL backup"
sudo -u postgres pg_dumpall | gzip > "$BACKUP_DIR/postgres_all_${DATE}.sql.gz"

# Test backup integrity
echo "Testing backup integrity"
for backup in "$BACKUP_DIR"/*_${DATE}.sql.gz; do
    if ! gunzip -t "$backup"; then
        echo "ERROR: Backup $backup is corrupted!"
        exit 1
    fi
done

# Cleanup old backups
find "$BACKUP_DIR" -name "*.sql.gz" -mtime +$RETENTION_DAYS -delete

echo "Database backup completed successfully"
```

**Advanced Backup with LVM Snapshots:**
```bash
#!/bin/bash
# lvm-snapshot-backup.sh

# Configuration
VG_NAME="data_vg"
LV_NAME="app_data"
SNAPSHOT_SIZE="2G"
MOUNT_POINT="/mnt/snapshot"
BACKUP_DIR="/backup/snapshots"
DATE=$(date +%Y%m%d_%H%M%S)

# Create snapshot
echo "Creating LVM snapshot"
lvcreate -L $SNAPSHOT_SIZE -s -n ${LV_NAME}_snapshot /dev/$VG_NAME/$LV_NAME

# Mount snapshot
mkdir -p $MOUNT_POINT
mount /dev/$VG_NAME/${LV_NAME}_snapshot $MOUNT_POINT

# Backup from snapshot (consistent point-in-time)
echo "Creating backup from snapshot"
tar -czf "$BACKUP_DIR/snapshot_${DATE}.tar.gz" -C $MOUNT_POINT .

# Cleanup
umount $MOUNT_POINT
lvremove -f /dev/$VG_NAME/${LV_NAME}_snapshot

echo "Snapshot backup completed"
```

**Cloud Backup Integration:**
```bash
#!/bin/bash
# cloud-backup.sh

# Configuration
LOCAL_BACKUP="/backup"
S3_BUCKET="company-backups"
ENCRYPTION_KEY="/etc/backup/encryption.key"

# Encrypt and upload to S3
echo "Encrypting and uploading to cloud"
tar -czf - "$LOCAL_BACKUP" | \
    openssl enc -aes-256-cbc -salt -pass file:$ENCRYPTION_KEY | \
    aws s3 cp - "s3://$S3_BUCKET/$(hostname)/backup_$(date +%Y%m%d).tar.gz.enc"

# Verify upload
if aws s3 ls "s3://$S3_BUCKET/$(hostname)/backup_$(date +%Y%m%d).tar.gz.enc"; then
    echo "Cloud backup successful"
else
    echo "ERROR: Cloud backup failed"
    exit 1
fi
```

**Disaster Recovery Planning:**

**Recovery Time Objective (RTO)** ⏱️ *How long to recover*
- **Critical systems**: < 1 hour
- **Important systems**: < 4 hours
- **Normal systems**: < 24 hours

**Recovery Point Objective (RPO)** 💾 *How much data loss acceptable*
- **Financial data**: < 15 minutes
- **Customer data**: < 1 hour
- **General data**: < 24 hours

**DR Implementation:**
```bash
#!/bin/bash
# disaster-recovery.sh

# Phase 1: Assessment
echo "=== DISASTER RECOVERY PROCEDURE ==="
echo "1. Assessing damage..."

# Check what's available
ping -c 1 primary-db.company.com && echo "Primary DB: OK" || echo "Primary DB: DOWN"
ping -c 1 web1.company.com && echo "Web1: OK" || echo "Web1: DOWN"
ping -c 1 web2.company.com && echo "Web2: OK" || echo "Web2: DOWN"

# Phase 2: Activate DR site
echo "2. Activating disaster recovery site..."

# Promote backup database to primary
mysql -h dr-db.company.com -e "STOP SLAVE; RESET SLAVE ALL;"

# Update DNS to point to DR site
aws route53 change-resource-record-sets \
    --hosted-zone-id Z1234567890 \
    --change-batch file://dr-dns-change.json

# Scale up DR infrastructure
aws autoscaling update-auto-scaling-group \
    --auto-scaling-group-name dr-web-asg \
    --desired-capacity 4

# Phase 3: Verification
echo "3. Verifying recovery..."
sleep 60  # Wait for DNS propagation

curl -f https://www.company.com/health || {
    echo "ERROR: DR site is not responding"
    exit 1
}

echo "Disaster recovery completed successfully"
echo "Remember to:"
echo "- Notify stakeholders"
echo "- Update monitoring"
echo "- Plan primary site recovery"
```

**Backup Monitoring:**
```bash
#!/bin/bash
# backup-monitor.sh

# Check if backups are running
BACKUP_LOG="/var/log/backup.log"
ALERT_EMAIL="admin@company.com"

# Check last backup time
LAST_BACKUP=$(stat -c %Y $BACKUP_LOG)
CURRENT_TIME=$(date +%s)
HOURS_SINCE_BACKUP=$(( ($CURRENT_TIME - $LAST_BACKUP) / 3600 ))

if [ $HOURS_SINCE_BACKUP -gt 25 ]; then
    echo "WARNING: No backup in $HOURS_SINCE_BACKUP hours" | \
        mail -s "Backup Alert" $ALERT_EMAIL
fi

# Check backup sizes
EXPECTED_SIZE=1073741824  # 1GB in bytes
LATEST_BACKUP=$(ls -t /backup/*.tar.gz | head -1)
BACKUP_SIZE=$(stat -c %s "$LATEST_BACKUP")

if [ $BACKUP_SIZE -lt $((EXPECTED_SIZE / 2)) ]; then
    echo "WARNING: Backup size unusually small: $BACKUP_SIZE bytes" | \
        mail -s "Backup Size Alert" $ALERT_EMAIL
fi

# Test restore capability monthly
DAY_OF_MONTH=$(date +%d)
if [ "$DAY_OF_MONTH" = "01" ]; then
    echo "Running monthly restore test"
    # Restore to test environment and verify
    ./test-restore.sh
fi
```

**Best Practices Summary:**
1. **Automate everything**: Manual backups will be forgotten
2. **Test restores regularly**: Backups are useless if you can't restore
3. **Monitor backup health**: Size, timing, integrity
4. **Document procedures**: Clear steps for different scenarios
5. **Secure backups**: Encrypt sensitive data
6. **Geographic distribution**: Don't keep backups in same location
7. **Version control**: Keep multiple backup versions
8. **Compliance**: Meet regulatory requirements

---

## Troubleshooting & Performance

**Answer:**
**Storage Types:**

1. **Direct Attached Storage (DAS)**
   - Directly connected to server
   - High performance, low cost
   - Limited scalability

2. **Network Attached Storage (NAS)**
   - File-level storage over network
   - Easy to manage and share
   - Good for file sharing

3. **Storage Area Network (SAN)**
   - Block-level storage over network
   - High performance, scalable
   - Expensive, complex setup

**Linux File Systems:**
```bash
# Create file system
mkfs.ext4 /dev/sdb1
mkfs.xfs /dev/sdc1

# Mount file system
mount /dev/sdb1 /mnt/data
echo "/dev/sdb1 /mnt/data ext4 defaults 0 2" >> /etc/fstab

# Check file system
fsck /dev/sdb1
xfs_repair /dev/sdc1
```

### Q29: How do you troubleshoot complex system performance issues?

**Think of troubleshooting like being a detective - gather evidence systematically:**

**The SCAT Method:**
- **S**ymptoms: What's happening?
- **C**auses: What could cause this?
- **A**ctions: What tests can we run?
- **T**reatment: How do we fix it?

**Performance Troubleshooting Methodology:**

**Step 1: Define the Problem**
```bash
# Gather initial information
echo "=== PROBLEM DEFINITION ==="
echo "Time issue started: $(date)"
echo "Affected systems: "
echo "Symptoms observed: "
echo "Recent changes: "

# Quick system overview
uptime
free -h
df -h
```

**Step 2: Identify the Bottleneck**

**CPU Bottleneck Detection:**
```bash
# Check load average
uptime
# Load > number of CPUs = CPU bound

# Real-time CPU usage
top
htop

# Per-process CPU usage
ps aux --sort=-%cpu | head -10

# CPU usage over time
vmstat 1 10
sar -u 1 10

# Check for high system CPU (kernel work)
# If %sys is high, might be I/O bound
```

**Memory Bottleneck Detection:**
```bash
# Memory usage overview
free -h

# Check for swapping (very bad for performance)
vmstat 1 10
# If 'si' and 'so' columns > 0, system is swapping

# Memory usage by process
ps aux --sort=-%mem | head -10

# Check for memory leaks
while true; do
    date
    free -h
    sleep 300  # Check every 5 minutes
done
```

**Disk I/O Bottleneck Detection:**
```bash
# I/O statistics
iostat -x 1 10
# %util > 80% = disk bottleneck
# avgqu-sz > 1 = queue building up

# Which processes are using I/O
iotop

# Check disk space
df -h
# > 90% full can cause performance issues

# Check for disk errors
dmesg | grep -i error
```

**Network Bottleneck Detection:**
```bash
# Network interface statistics
ip -s link

# Real-time network usage
iftop
nload

# Check for packet loss/errors
netstat -i
# Look for errors, dropped packets

# Network connections
netstat -tulpn | wc -l  # Count active connections
ss -s  # Socket statistics
```

**Step 3: Detailed Investigation**

**CPU Investigation:**
```bash
# Which processes are using CPU
top -p $(pgrep -d',' process_name)

# CPU usage by individual threads
top -H

# System calls causing high CPU
strace -p PID -c

# Profile application
perf top
perf record -p PID
perf report
```

**Memory Investigation:**
```bash
# Detailed memory breakdown
cat /proc/meminfo

# Memory usage by process (including shared)
smem -t

# Check for memory fragmentation
cat /proc/buddyinfo

# Application memory usage
pmap -x PID
```

**Disk Investigation:**
```bash
# Find which files are being accessed
lsof +D /var/log

# Check disk health
smartctl -a /dev/sda

# Find large files
find / -type f -size +100M 2>/dev/null | head -20

# Check filesystem performance
hdparm -tT /dev/sda
dd if=/dev/zero of=/tmp/test bs=1M count=1000
```

**Real-World Troubleshooting Scenarios:**

**Scenario 1: Web Server Slow Response**
```bash
#!/bin/bash
# web-performance-debug.sh

echo "=== WEB SERVER PERFORMANCE DEBUG ==="

# Check web server status
systemctl status httpd nginx

# Check error logs
tail -50 /var/log/httpd/error_log
tail -50 /var/log/nginx/error.log

# Check access logs for errors
grep " 5[0-9][0-9] " /var/log/httpd/access_log | tail -10

# Check current connections
netstat -an | grep :80 | wc -l
ss -tn state established '( dport = :80 or sport = :80 )' | wc -l

# Check database connections (if applicable)
mysql -e "SHOW PROCESSLIST;" | wc -l

# Check system resources
echo "Load: $(uptime | awk -F'load average:' '{print $2}')"
echo "Memory: $(free | grep Mem | awk '{printf "%.1f%%", $3/$2 * 100.0}')"
echo "Disk: $(df -h / | tail -1 | awk '{print $5}')"

# Test response time
curl -w "@curl-format.txt" -o /dev/null -s http://localhost/
```

**Scenario 2: Database Performance Issues**
```bash
#!/bin/bash
# database-performance-debug.sh

echo "=== DATABASE PERFORMANCE DEBUG ==="

# MySQL performance check
mysql -e "SHOW PROCESSLIST;" | grep -v Sleep | wc -l
mysql -e "SHOW ENGINE INNODB STATUS\G" | grep -A 20 "LATEST DETECTED DEADLOCK"

# Check slow queries
mysql -e "SELECT * FROM mysql.slow_log ORDER BY start_time DESC LIMIT 10;"

# Check database size
mysql -e "SELECT table_schema AS 'Database', 
           ROUND(SUM(data_length + index_length) / 1024 / 1024, 2) AS 'DB Size in MB' 
           FROM information_schema.tables 
           GROUP BY table_schema;"

# Check connections
mysql -e "SHOW STATUS LIKE 'Threads_connected';"
mysql -e "SHOW STATUS LIKE 'Max_used_connections';"

# I/O statistics for database disk
iostat -x 1 5 | grep $(df /var/lib/mysql | tail -1 | awk '{print $1}' | sed 's|/dev/||')
```

**Scenario 3: High Load but Low CPU Usage**
```bash
#!/bin/bash
# investigate-high-load.sh

echo "=== HIGH LOAD INVESTIGATION ==="

# This usually indicates I/O wait
vmstat 1 5

# Check which processes are in D state (uninterruptible sleep)
ps aux | awk '$8 ~ /D/ {print $0}'

# Check I/O wait
sar -u 1 5

# Find processes waiting on I/O
for pid in $(ps -eo pid --no-headers); do
    if [ -d /proc/$pid ]; then
        state=$(awk '/^State:/ {print $2}' /proc/$pid/stat 2>/dev/null)
        if [ "$state" = "D" ]; then
            ps -p $pid -o pid,ppid,user,comm,state
        fi
    fi
done
```

**Performance Tuning Examples:**

**Apache Tuning:**
```apache
# /etc/httpd/conf/httpd.conf

# For high-traffic sites
<IfModule prefork.c>
    StartServers 10
    MinSpareServers 10
    MaxSpareServers 20
    MaxRequestWorkers 256
    MaxConnectionsPerChild 1000
</IfModule>

# Enable compression
LoadModule deflate_module modules/mod_deflate.so
<Location />
    SetOutputFilter DEFLATE
    SetEnvIfNoCase Request_URI \
        \.(?:gif|jpe?g|png)$ no-gzip dont-vary
</Location>

# Enable caching
LoadModule expires_module modules/mod_expires.so
<IfModule mod_expires.c>
    ExpiresActive On
    ExpiresByType text/css "access plus 1 month"
    ExpiresByType application/javascript "access plus 1 month"
    ExpiresByType image/png "access plus 1 year"
</IfModule>
```

**MySQL Tuning:**
```ini
# /etc/my.cnf

[mysqld]
# Memory settings
innodb_buffer_pool_size = 1G    # 70-80% of available RAM
query_cache_size = 128M
query_cache_type = 1

# Connection settings
max_connections = 200
thread_cache_size = 50

# InnoDB settings
innodb_file_per_table = 1
innodb_log_file_size = 256M
innodb_flush_log_at_trx_commit = 2  # Better performance, slight risk

# Query cache
query_cache_limit = 2M
query_cache_min_res_unit = 2K
```

**Linux Kernel Tuning:**
```bash
# /etc/sysctl.conf

# Network performance
net.core.rmem_max = 16777216
net.core.wmem_max = 16777216
net.ipv4.tcp_rmem = 4096 87380 16777216
net.ipv4.tcp_wmem = 4096 65536 16777216
net.core.netdev_max_backlog = 5000

# Virtual memory
vm.swappiness = 10              # Reduce swapping
vm.dirty_ratio = 15             # Write dirty pages to disk
vm.dirty_background_ratio = 5   # Background writing

# File system
fs.file-max = 65536             # Maximum open files

# Apply changes
sysctl -p
```

**Automated Performance Monitoring:**
```bash
#!/bin/bash
# performance-monitor.sh

LOG_FILE="/var/log/performance-$(date +%Y%m%d).log"

while true; do
    {
        echo "=== $(date) ==="
        echo "Load: $(uptime | awk -F'load average:' '{print $2}')"
        echo "Memory: $(free | grep Mem | awk '{printf "%.1f%%", $3/$2 * 100.0}')"
        echo "Disk: $(df -h / | tail -1 | awk '{print $5}')"
        echo "Top CPU: $(ps aux --sort=-%cpu | head -2 | tail -1 | awk '{print $11, $3"%"}')"
        echo "Top MEM: $(ps aux --sort=-%mem | head -2 | tail -1 | awk '{print $11, $4"%"}')"
        echo "Network: $(cat /proc/net/dev | grep eth0 | awk '{print "RX:", $2, "TX:", $10}')"
        echo
    } >> $LOG_FILE
    
    sleep 60
done
```

**Quick Performance Health Check:**
```bash
#!/bin/bash
# quick-health-check.sh

echo "=== SYSTEM HEALTH CHECK ==="

# Load average
load=$(uptime | awk -F'load average:' '{print $2}' | awk -F',' '{print $1}' | tr -d ' ')
cores=$(nproc)
if (( $(echo "$load > $cores" | bc -l) )); then
    echo "⚠️  HIGH LOAD: $load (cores: $cores)"
else
    echo "✅ Load OK: $load"
fi

# Memory usage
mem_percent=$(free | grep Mem | awk '{printf "%.0f", $3/$2 * 100.0}')
if [ $mem_percent -gt 90 ]; then
    echo "⚠️  HIGH MEMORY: ${mem_percent}%"
else
    echo "✅ Memory OK: ${mem_percent}%"
fi

# Disk usage
disk_percent=$(df -h / | tail -1 | awk '{print $5}' | sed 's/%//')
if [ $disk_percent -gt 85 ]; then
    echo "⚠️  HIGH DISK USAGE: ${disk_percent}%"
else
    echo "✅ Disk OK: ${disk_percent}%"
fi

# Check for swapping
swap_in=$(vmstat 1 2 | tail -1 | awk '{print $7}')
if [ $swap_in -gt 0 ]; then
    echo "⚠️  SWAPPING DETECTED"
else
    echo "✅ No swapping"
fi

echo "=== END HEALTH CHECK ==="
```

---

## Scenario-Based Questions

### Q30: Critical System Failures and Recovery

**Scenario: Complete Server Outage During Peak Hours**

**Situation**: Main web server cluster goes down during Black Friday sales, affecting 10,000+ concurrent users.

**Step-by-Step Response:**

**Immediate Response (0-5 minutes):**
```bash
# 1. Acknowledge the incident
echo "INCIDENT: Web cluster down at $(date)" | tee -a /var/log/incidents.log

# 2. Check load balancer status
curl -I http://loadbalancer.company.com
systemctl status haproxy

# 3. Quick health check of individual servers
for server in web1 web2 web3; do
    echo "Checking $server:"
    ping -c 1 $server && echo "Network: OK" || echo "Network: FAIL"
    ssh $server "systemctl status httpd" 2>/dev/null && echo "Service: OK" || echo "Service: FAIL"
done
```

**Investigation (5-15 minutes):**
```bash
# 4. Check system logs
journalctl -u httpd --since "5 minutes ago"
tail -50 /var/log/httpd/error_log

# 5. Check resource usage
ssh web1 "top -bn1 | head -20"
ssh web1 "df -h"
ssh web1 "free -h"

# 6. Check database connectivity
mysql -h db.company.com -e "SELECT 1" || echo "Database connection failed"
```

**Resolution Actions:**
```bash
# 7. Restart failed services
for server in web1 web2 web3; do
    ssh $server "systemctl restart httpd"
    sleep 10
    ssh $server "systemctl status httpd" && echo "$server: Service restored"
done

# 8. Verify application functionality
curl -f http://web1.company.com/health
curl -f http://web2.company.com/health
curl -f http://web3.company.com/health

# 9. Monitor recovery
watch -n 5 'curl -w "Response time: %{time_total}s\n" -o /dev/null -s http://www.company.com'
```

### Q31: Advanced Troubleshooting Scenarios

**Scenario: Mysterious Performance Degradation**

**Problem**: Application response times gradually increased from 200ms to 5 seconds over 2 weeks.

**Investigation Process:**
```bash
#!/bin/bash
# performance-investigation.sh

echo "=== PERFORMANCE DEGRADATION INVESTIGATION ==="

# 1. Establish baseline metrics
echo "Current performance metrics:"
curl -w "DNS: %{time_namelookup}, Connect: %{time_connect}, Total: %{time_total}\n" \
     -o /dev/null -s http://www.company.com

# 2. Check application layer
echo "Application server metrics:"
systemctl status httpd
ps aux | grep httpd | wc -l  # Count of Apache processes

# 3. Check database performance
echo "Database metrics:"
mysql -e "SHOW PROCESSLIST;" | grep -v Sleep | wc -l
mysql -e "SHOW STATUS LIKE 'Slow_queries';"

# 4. Check system resources
echo "System resources:"
uptime
free -h
iostat -x 1 3

# 5. Check for resource leaks
echo "Potential memory leaks:"
ps aux --sort=-%mem | head -10

# 6. Check disk performance
echo "Disk performance test:"
dd if=/dev/zero of=/tmp/speedtest bs=1M count=100 2>&1 | grep copied
rm /tmp/speedtest

# 7. Check network latency
echo "Network latency to database:"
ping -c 5 db.company.com | grep avg
```

**Root Cause Analysis:**
```bash
# Found: Slow database queries due to missing indexes
# Solution steps:

# 1. Identify slow queries
mysql -e "SELECT query_time, sql_text FROM mysql.slow_log ORDER BY query_time DESC LIMIT 10;"

# 2. Analyze query execution plans
mysql -e "EXPLAIN SELECT * FROM orders WHERE customer_id = 12345;"

# 3. Add missing indexes
mysql -e "CREATE INDEX idx_customer_id ON orders(customer_id);"

# 4. Verify improvement
mysql -e "EXPLAIN SELECT * FROM orders WHERE customer_id = 12345;"
```

### Q32: Security Incident Response

**Scenario: Suspected Security Breach**

**Incident**: Unusual network traffic detected, possible unauthorized access.

**Immediate Response:**
```bash
#!/bin/bash
# security-incident-response.sh

echo "=== SECURITY INCIDENT RESPONSE ==="

# 1. Preserve evidence
mkdir -p /forensics/$(date +%Y%m%d_%H%M%S)
cd /forensics/$(date +%Y%m%d_%H%M%S)

# 2. Collect system state
ps aux > running_processes.txt
netstat -tulpn > network_connections.txt
last > login_history.txt
cp /var/log/secure auth_log.txt
cp /var/log/audit/audit.log audit_log.txt

# 3. Check for unauthorized access
echo "Recent login attempts:"
grep "Failed password" /var/log/secure | tail -20

echo "Successful logins today:"
grep "Accepted password" /var/log/secure | grep "$(date +%b\ %d)"

# 4. Check for suspicious processes
echo "Processes not owned by system users:"
ps aux | awk '$1 !~ /^(root|bin|daemon|apache|mysql|nobody)$/ {print}'

# 5. Check network connections
echo "External connections:"
netstat -tulpn | grep ESTABLISHED | awk '{print $5}' | cut -d: -f1 | sort | uniq

# 6. Look for modified system files
find /etc /bin /sbin -type f -mtime -1 > recently_modified_system_files.txt

# 7. Check for new users
awk -F: '$3 >= 1000 {print $1, $3, $7}' /etc/passwd
```

**Containment Actions:**
```bash
# 8. Block suspicious IPs
SUSPICIOUS_IPS="192.168.100.50 203.0.113.100"
for ip in $SUSPICIOUS_IPS; do
    iptables -A INPUT -s $ip -j DROP
    echo "Blocked $ip"
done

# 9. Disable compromised accounts
usermod -L suspicious_user
passwd -l suspicious_user

# 10. Change critical passwords
echo "Change these passwords immediately:"
echo "- Database admin password"
echo "- Application service accounts"
echo "- SSH keys for service accounts"
```

---

## Final Tips for Technical Interviews

### Key Points to Remember:

1. **Think out loud**: Explain your reasoning process
2. **Start simple**: Begin with basic checks before complex solutions
3. **Be systematic**: Follow logical troubleshooting steps
4. **Admit limitations**: It's okay to say "I would research this" or "I would ask for help"
5. **Ask clarifying questions**: Make sure you understand the problem
6. **Consider business impact**: Think about how technical decisions affect the business
7. **Security first**: Always consider security implications
8. **Document everything**: Mention the importance of documentation

### Common Interview Mistakes to Avoid:

1. **Jumping to conclusions**: Don't assume the cause without investigation
2. **Over-engineering**: Simple solutions are often the best
3. **Ignoring monitoring**: Always mention the importance of monitoring
4. **Forgetting backups**: Include backup/recovery in your solutions
5. **Not considering scale**: Think about how solutions work at scale
6. **Ignoring security**: Security should be built-in, not added later

---

*This comprehensive guide covers the essential technical knowledge needed for the Linux System Administrator role at Axis. The content is designed to be easy to understand while covering all the advanced topics you might encounter. Practice these commands and scenarios in a lab environment, and remember that understanding the concepts is more important than memorizing every command. Good luck with your interview!*

**Answer:**
**Backup Strategy (3-2-1 Rule):**
- **3** copies of important data
- **2** different storage media
- **1** offsite backup

**Implementation:**
```bash
# Full backup with tar
tar -czf /backup/full-backup-$(date +%Y%m%d).tar.gz /home /etc /var

# Incremental backup with rsync
rsync -av --delete /home/ /backup/home/

# Database backup
mysqldump --all-databases > /backup/mysql-backup-$(date +%Y%m%d).sql
pg_dumpall > /backup/postgres-backup-$(date +%Y%m%d).sql
```

**Automation with cron:**
```bash
# Daily incremental backup
0 2 * * * /scripts/incremental-backup.sh

# Weekly full backup
0 3 * * 0 /scripts/full-backup.sh

# Monthly offsite sync
0 4 1 * * /scripts/offsite-sync.sh
```

---

## Networking & Security

### Q17: How do you configure and manage firewalls in Linux?

**Answer:**
**iptables:**
```bash
# List rules
iptables -L -n -v

# Allow SSH
iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# Allow HTTP/HTTPS
iptables -A INPUT -p tcp --dport 80 -j ACCEPT
iptables -A INPUT -p tcp --dport 443 -j ACCEPT

# Block specific IP
iptables -A INPUT -s 192.168.1.100 -j DROP

# Save rules
service iptables save
```

**firewalld (CentOS/RHEL 7+):**
```bash
# Check status
firewall-cmd --state

# List zones
firewall-cmd --get-zones

# Add service
firewall-cmd --permanent --add-service=http
firewall-cmd --reload

# Add port
firewall-cmd --permanent --add-port=8080/tcp
firewall-cmd --reload
```

### Q18: Explain SSL/TLS and certificate management.

**Answer:**
**SSL/TLS Basics:**
- **SSL/TLS**: Encryption protocols for secure communication
- **Certificate**: Digital document that proves identity
- **CA**: Certificate Authority that issues certificates

**Generate SSL Certificate:**
```bash
# Generate private key
openssl genrsa -out server.key 2048

# Generate certificate signing request
openssl req -new -key server.key -out server.csr

# Generate self-signed certificate
openssl x509 -req -days 365 -in server.csr -signkey server.key -out server.crt

# View certificate details
openssl x509 -in server.crt -text -noout
```

**Apache SSL Configuration:**
```apache
<VirtualHost *:443>
    ServerName example.com
    DocumentRoot /var/www/html
    
    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/server.crt
    SSLCertificateKeyFile /etc/ssl/private/server.key
</VirtualHost>
```

---

## Scenario-Based Questions

### Scenario 1: Server Performance Issues

**Problem:** A web server is responding slowly, and users are complaining about timeouts.

**Investigation Steps:**
```bash
# Check system load
uptime
top

# Check memory usage
free -h
ps aux --sort=-%mem | head

# Check disk I/O
iostat -x 1
iotop

# Check network
netstat -tulpn | grep :80
ss -tulpn | grep :80

# Check web server logs
tail -f /var/log/httpd/error_log
tail -f /var/log/httpd/access_log

# Check running processes
ps aux | grep httpd
```

**Possible Solutions:**
1. Increase server resources (CPU, RAM)
2. Optimize web server configuration
3. Implement caching (Redis, Memcached)
4. Database query optimization
5. Load balancing

### Scenario 2: Disk Space Emergency

**Problem:** Root filesystem is 98% full, system is at risk.

**Investigation:**
```bash
# Check disk usage
df -h

# Find large files
find / -type f -size +100M 2>/dev/null | head -20

# Check directory sizes
du -sh /* | sort -rh

# Find large directories
du -sh /var/* | sort -rh
du -sh /home/* | sort -rh
```

**Immediate Actions:**
```bash
# Clean temporary files
rm -rf /tmp/*
rm -rf /var/tmp/*

# Clean old logs
find /var/log -name "*.log" -mtime +30 -delete
journalctl --vacuum-time=7d

# Clean package cache
yum clean all  # RHEL/CentOS
apt-get clean  # Ubuntu/Debian

# Clean old kernels
package-cleanup --oldkernels --count=2  # RHEL/CentOS
```

### Scenario 3: Security Incident Response

**Problem:** Suspicious network activity detected, possible security breach.

**Investigation Steps:**
```bash
# Check active connections
netstat -tulpn
ss -tulpn

# Check recent logins
last
lastb  # Failed login attempts

# Check system logs
grep "Failed password" /var/log/secure
grep "authentication failure" /var/log/auth.log

# Check running processes
ps aux | grep -v grep
pstree

# Check file integrity
find /etc -type f -mtime -1  # Files modified in last day
```

**Immediate Response:**
```bash
# Block suspicious IPs
iptables -A INPUT -s SUSPICIOUS_IP -j DROP

# Change passwords
passwd username

# Disable compromised accounts
usermod -L username

# Update system
yum update -y  # RHEL/CentOS
apt update && apt upgrade -y  # Ubuntu/Debian
```

---

## RHCSA/RHCE Specific Topics

### Q19: RHCSA Essential Tasks

**User and Group Management:**
```bash
# Create user
useradd -m -s /bin/bash john

# Set password
passwd john

# Create group
groupadd developers

# Add user to group
usermod -aG developers john

# Set sudo access
echo "john ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers.d/john
```

**System Services:**
```bash
# Enable service
systemctl enable httpd

# Start service
systemctl start httpd

# Check status
systemctl status httpd

# Create custom service
cat > /etc/systemd/system/myapp.service << EOF
[Unit]
Description=My Application
After=network.target

[Service]
Type=simple
User=myapp
ExecStart=/opt/myapp/start.sh
Restart=always

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable myapp
```

### Q20: RHCE Advanced Configuration

**Web Server Configuration:**
```bash
# Install Apache
yum install httpd

# Configure virtual host
cat > /etc/httpd/conf.d/example.conf << EOF
<VirtualHost *:80>
    ServerName example.com
    DocumentRoot /var/www/example
    ErrorLog logs/example_error.log
    CustomLog logs/example_access.log combined
</VirtualHost>
EOF

# Create document root
mkdir -p /var/www/example
echo "Welcome to example.com" > /var/www/example/index.html
chown -R apache:apache /var/www/example
```

**Database Configuration:**
```bash
# Install MariaDB
yum install mariadb-server

# Secure installation
mysql_secure_installation

# Create database and user
mysql -u root -p << EOF
CREATE DATABASE webapp;
CREATE USER 'webuser'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON webapp.* TO 'webuser'@'localhost';
FLUSH PRIVILEGES;
EOF
```

**Script Best Practices:**
1. **Always include shebang**: `#!/bin/bash`
2. **Use set -e**: Exit on errors
3. **Add comments**: Explain what the script does
4. **Use meaningful variable names**: `BACKUP_DIR` not `BD`
5. **Quote variables**: `"$variable"` to handle spaces
6. **Check for required tools**: `command -v mysql >/dev/null || exit 1`
7. **Log activities**: Use `tee` to log and display output
8. **Make scripts executable**: `chmod +x script.sh`

---

## Virtualization

### Q19: Compare VMware ESXi, Hyper-V, and KVM.

**Think of hypervisors like apartment building managers:**

**VMware ESXi** 🏢 *Luxury apartment manager*
- **Type**: Type 1 (Bare metal) - Installed directly on hardware
- **Best for**: Enterprise environments, production servers
- **Management**: vCenter Server (web interface)
- **Cost**: Commercial license required
- **Features**: vMotion (live migration), DRS (load balancing), HA (high availability)

**Microsoft Hyper-V** 🏬 *Corporate apartment manager*
- **Type**: Type 1 (Bare metal) 
- **Best for**: Windows-heavy environments
- **Management**: Hyper-V Manager, System Center
- **Cost**: Included with Windows Server
- **Features**: Live Migration, Failover Clustering, Replica

**KVM (Linux)** 🏠 *Open-source apartment manager*
- **Type**: Type 2 (Hosted) - Runs on Linux kernel
- **Best for**: Linux environments, cost-conscious deployments
- **Management**: Various tools (virt-manager, oVirt, OpenStack)
- **Cost**: Free and open-source
- **Features**: Live migration, hot-plug, snapshots

**Comparison Table:**

| Feature | VMware ESXi | Hyper-V | KVM |
|---------|-------------|---------|-----|
| **Cost** | $$$ | $$ | Free |
| **Performance** | Excellent | Very Good | Excellent |
| **Linux Support** | Good | Limited | Excellent |
| **Windows Support** | Excellent | Excellent | Good |
| **Learning Curve** | Medium | Easy (if Windows admin) | Steep |
| **Enterprise Features** | Comprehensive | Good | Varies by management tool |

**KVM Basic Commands:**
```bash
# Install KVM on RHEL/CentOS
yum install qemu-kvm libvirt virt-manager virt-install

# Start libvirt service
systemctl start libvirtd
systemctl enable libvirtd

# List VMs
virsh list --all

# Start VM
virsh start vm-name

# Stop VM
virsh shutdown vm-name
virsh destroy vm-name    # Force stop

# Create VM
virt-install \
  --name testvm \
  --ram 2048 \
  --vcpus 2 \
  --disk path=/var/lib/libvirt/images/testvm.qcow2,size=20 \
  --cdrom /path/to/installer.iso \
  --graphics vnc \
  --network bridge=virbr0

# Connect to VM console
virsh console vm-name

# Take snapshot
virsh snapshot-create-as vm-name snapshot-name

# Restore snapshot
virsh snapshot-revert vm-name snapshot-name
```

### Q20: How do you optimize VM performance?

**Think of VM optimization like tuning a race car:**

**1. CPU Optimization (Engine tuning):**
```bash
# Right-size CPU allocation
# Don't over-allocate: 4 VMs with 4 vCPUs each on 4-core host = bad
# Better: 4 VMs with 2 vCPUs each on 4-core host

# Pin VMs to specific CPU cores (for critical VMs)
virsh vcpupin vm-name 0 0    # Pin vCPU 0 to physical CPU 0
virsh vcpupin vm-name 1 1    # Pin vCPU 1 to physical CPU 1

# Enable CPU features
virsh edit vm-name
# Add: <cpu mode='host-passthrough'/>
```

**2. Memory Optimization (Fuel system):**
```bash
# Right-size memory
# Monitor actual usage: don't give 8GB if VM only uses 2GB

# Enable memory ballooning (dynamic memory allocation)
# In VM config:
<memballoon model='virtio'/>

# Use huge pages for better performance
echo 1024 > /proc/sys/vm/nr_hugepages
# Add to VM config:
<memoryBacking><hugepages/></memoryBacking>
```

**3. Storage Optimization (Transmission):**
```bash
# Use virtio drivers (paravirtualized drivers)
# In VM config:
<disk type='file' device='disk'>
  <driver name='qemu' type='qcow2' cache='writeback'/>
  <source file='/var/lib/libvirt/images/vm.qcow2'/>
  <target dev='vda' bus='virtio'/>
</disk>

# Use SSD for high I/O VMs
# Set proper cache mode:
# - writeback: Best performance, but data loss risk
# - writethrough: Safer, moderate performance
# - none: Safest, lowest performance

# Preallocate disk space for better performance
qemu-img create -f qcow2 -o preallocation=full vm.qcow2 20G
```

**4. Network Optimization (Steering/handling):**
```bash
# Use virtio network drivers
<interface type='bridge'>
  <source bridge='br0'/>
  <model type='virtio'/>
</interface>

# Enable SR-IOV for high-performance networking
# Requires special network cards
<interface type='hostdev'>
  <source>
    <address domain='0x0000' bus='0x02' slot='0x10' function='0x1'/>
  </source>
</interface>

# Increase network ring buffer
ethtool -G eth0 rx 4096 tx 4096
```

**5. Host-Level Optimization:**
```bash
# Disable unnecessary services on hypervisor
systemctl disable bluetooth
systemctl disable cups

# Tune kernel parameters
echo 'vm.swappiness = 1' >> /etc/sysctl.conf
echo 'kernel.numa_balancing = 0' >> /etc/sysctl.conf

# Use CPU governor for performance
echo performance > /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
```

**Performance Monitoring:**
```bash
# Monitor VM performance from host
virt-top

# Check VM resource usage
virsh domstats vm-name

# Monitor disk I/O
virsh domblkstat vm-name

# Monitor network
virsh domifstat vm-name

# Check CPU usage
virsh vcpuinfo vm-name
```

**Best Practices:**
1. **Don't over-commit resources** beyond 80% of host capacity
2. **Use paravirtualized drivers** (virtio) when possible
3. **Monitor and right-size** VMs regularly
4. **Place I/O intensive VMs** on separate storage
5. **Keep hypervisor updated** for performance improvements
6. **Plan for growth** but don't over-provision initially

---

## DevOps Tools

### System Optimization
```bash
# Kernel parameters
echo "net.core.rmem_max = 16777216" >> /etc/sysctl.conf
echo "net.core.wmem_max = 16777216" >> /etc/sysctl.conf
sysctl -p

# I/O scheduler optimization
echo noop > /sys/block/sda/queue/scheduler

# Process priorities
nice -n -10 important_process
renice -10 -p PID
```

### Memory Management
```bash
# Check memory usage
cat /proc/meminfo
vmstat 1

# Clear cache (if needed)
echo 3 > /proc/sys/vm/drop_caches

# Configure swap
swapon -s
echo "vm.swappiness = 10" >> /etc/sysctl.conf
```

---

*This guide covers the essential technical knowledge needed for the Linux System Administrator role at Axis. Practice these commands and scenarios in a lab environment to build confidence for your interview.*