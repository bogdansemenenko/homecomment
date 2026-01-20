*This project has been created as part of the 42 curriculum by bsemenen.*

# Born2beRoot

## Description

Born2beRoot is a system administration project from the 42 curriculum focused on discovering the fundamentals of virtualization and Linux server configuration.

The goal of this project is to install and configure a secure Linux server inside a virtual machine using VirtualBox (or UTM). The server must follow strict rules regarding user management, security policies, services, and system monitoring, without using any graphical interface.

Through this project, I learned how to install and secure a Linux operating system, manage users and permissions, configure SSH and firewall rules, apply password and sudo policies, and automate system monitoring using a bash script.

## Instructions

This project does not produce an executable program.

To run and evaluate the project:
- Launch the virtual machine using VirtualBox (or UTM)
- Log in using a configured user account
- Verify system configuration, security rules, and services
- The monitoring script runs automatically at startup and every 10 minutes

Only the mandatory part of the project has been implemented.

## Operating System Choice

### Chosen Operating System: Debian

I chose the latest stable version of Debian, as recommended for beginners in system administration.

**Pros:**
- Very stable and reliable
- Strong security support
- Extensive documentation and community resources
- Well-suited for server environments

**Cons:**
- Packages may not be the most recent
- Less enterprise-oriented than Rocky Linux

### Debian vs Rocky Linux

| Debian | Rocky Linux |
|------|-------------|
| Community-driven distribution | Enterprise-oriented (RHEL-compatible) |
| Uses APT package manager | Uses DNF/YUM |
| Very stable | Very stable |
| Easier for beginners | More complex setup |

Debian was chosen to focus on learning core system administration concepts without unnecessary complexity.

## Security and System Design Choices

### AppArmor vs SELinux

**Chosen: AppArmor**

| AppArmor | SELinux |
|--------|---------|
| Easier to configure and understand | More complex and strict |
| Path-based security | Label-based security |
| Enabled by default on Debian | Default on Rocky Linux |

AppArmor provides sufficient security while remaining manageable for a first server configuration project.

### UFW vs firewalld

**Chosen: UFW**

| UFW | firewalld |
|----|-----------|
| Simple and clear syntax | More complex configuration |
| Easy to manage | Zone-based rules |
| Ideal for small servers | Better for enterprise setups |

UFW was selected for its simplicity and clarity.

### VirtualBox vs UTM

**Chosen: VirtualBox**

| VirtualBox | UTM |
|-----------|-----|
| Cross-platform | macOS-focused |
| Widely used at 42 | Limited Linux-oriented documentation |
| Stable and well-documented | Uses Apple virtualization |

VirtualBox was chosen due to its compatibility with the project requirements.

## Mandatory Configuration Overview

- **Virtualization:** VirtualBox
- **Operating System:** Debian (stable)
- **Graphical Interface:** None (CLI only)
- **Partitioning:** Encrypted partitions using LVM
- **Hostname:** `<login>42`
- **SSH:**
  - Enabled on port 4242
  - Root login disabled
- **Firewall:**
  - UFW enabled at startup
  - Only port 4242 open
- **User Management:**
  - Root user
  - One user with login name
  - User belongs to `user42` and `sudo` groups
- **Password Policy:**
  - Password expires every 30 days
  - Minimum 2 days between password changes
  - Warning 7 days before expiration
  - Minimum 10 characters
  - Uppercase, lowercase, and numeric characters required
  - No username in password
  - No more than 3 consecutive identical characters
- **Sudo Configuration:**
  - Limited to 3 authentication attempts
  - Custom error message
  - Full input/output logging in `/var/log/sudo/`
  - TTY mode enabled
  - Restricted command paths

## Monitoring Script

A bash script called `monitoring.sh` is configured to run at system startup and every 10 minutes using `cron`.

It displays the following information on all terminals:
- OS architecture and kernel version
- Number of physical and virtual CPUs
- RAM usage and percentage
- Disk usage and percentage
- CPU load percentage
- Date and time of last reboot
- LVM status
- Number of active TCP connections
- Number of logged-in users
- Server IPv4 and MAC address
- Number of sudo commands executed

The script runs without visible errors and can be stopped during evaluation without modifying it.

## Resources

The following resources were used:
- Official Debian documentation
- Linux man pages (`man sudo`, `man ssh`, `man ufw`, `man cron`)
- 42 Born2beRoot subject PDF and intra resources
- Community tutorials related to Linux system administration

### Use of AI

I used ChatGPT as a learning and support tool to:
- Clarify Linux system administration concepts
- Better understand security mechanisms such as AppArmor, UFW, and sudo policies
- Compare Debian and Rocky Linux, as well as virtualization and firewall tools
- Assist in structuring and writing this README file

All system configurations, commands, scripts, and setup steps were performed manually, in accordance with the 42 AI usage guidelines and project requirements.

## Evaluation Guide (Compact)

Quick commands to demonstrate Born2beRoot requirements during evaluation.


### OS & Kernel
```
hostname
cat /etc/os-release
uname -a             #check OS
apt --version
```
### Users & Groups
```
#user
id bsemenen
sudo adduser username #create user
sudo chage -l username # check other password rules

sudo adduser /username/ /groups/
#groups

sudo addgroup /yourgroup/ 
getent group sudo/user
```
### Password Policy

password aging controls
```
/etc/login.defs
```

password quality verfication
```
/etc/security/pwquality.conf
```
### Hostname

```
hostname

hostnamectl set-hostname /username/ #change hostname
```

### Sudo
```
sudo -l
sudo -v

getent group sudo
sudo visudo

sudo vim /var/log/sudo/sudo.log #checks the logs

```
### SSH
```
sudo servise ssh status # check ssh status
ssh user@localhost -p 4242 
```
### Firewall
```
sudo ufw status verbose            # Debian
sudo ufw allow 4242
sudo ufw delete 4242    #delete
```
### Disk & LVM
```
lsblk   #checks for partitions
df -h   #
```
### AppArmor / SELinux
```
sudo aa-status                     # Debian
```
### System Info / Monitoring
```
uptime
free -h
who
cd /root && ./monitoring.sh
```
### Check script
```
/root/monitoring.sh
```


### Crontab
```
sudo cron tab -u root -e #checks cron tabs
```