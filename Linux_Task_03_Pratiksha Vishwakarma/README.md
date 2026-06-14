# Linux Task 03 – Process Management, System Monitoring & Basic Shell Scripting

## Project Overview

This project demonstrates practical Linux administration and cybersecurity monitoring techniques using Kali Linux. The task focuses on process monitoring, process management, system monitoring, service management, basic shell scripting, and security-oriented system analysis.

Through hands-on command-line exercises, this project explores how Linux processes are monitored and controlled, how system resources are analyzed, how services are managed, and how automation can be implemented using shell scripts.

---

## Objectives

* Monitor running processes and system resource usage
* Understand Process IDs (PID) and process lifecycle management
* Identify resource-intensive processes
* Terminate processes using Linux signals
* Monitor system memory, disk utilization, uptime, and kernel information
* Examine system services using systemd
* Create and execute basic Bash shell scripts
* Explore Linux security monitoring commands
* Apply a Security Operations Center (SOC) mindset to system analysis

---

## Environment

| Component               | Details                              |
| ----------------------- | ------------------------------------ |
| Operating System        | Kali Linux                           |
| Virtualization Platform | VirtualBox                           |
| Task                    | Linux Task 03                        |
| Domain                  | Linux Administration & Cybersecurity |

---

## Task Structure

### Part A – Process Monitoring

The following commands were used to observe active processes and system activity:

```bash
ps
ps aux
top
htop
```

#### Topics Covered

* Process identification
* CPU utilization monitoring
* Memory utilization monitoring
* Real-time process analysis
* Understanding PID (Process ID)
* Resource consumption tracking

#### Key Findings

* `Xorg` was identified as the highest CPU-consuming process.
* `Xorg` was also the highest memory-consuming process during monitoring.
* `top` and `htop` provided real-time visibility into system performance.

---

### Part B – Process Management

A long-running process was created and terminated using Linux process control commands.

#### Process Creation

```bash
sleep 300
```

#### Process Identification

```bash
ps aux | grep sleep
```

#### Graceful Termination

```bash
kill <PID>
```

#### Forceful Termination

```bash
kill -9 <PID>
```

#### Concepts Learned

* SIGTERM (graceful termination)
* SIGKILL (forceful termination)
* Process identification using PID
* Safe process management practices

---

### Part C – System Monitoring

The following commands were executed to analyze system resources:

```bash
free -h
df -h
uptime
uname -a
```

#### Information Collected

* Memory utilization
* Swap usage
* Disk usage
* System uptime
* Load averages
* Kernel version information

#### Key Observations

* System memory and storage utilization were within normal operating ranges.
* Swap memory was unused.
* System uptime and load averages indicated stable performance.

---

### Part D – Service Monitoring

System services were examined using:

```bash
systemctl status ssh
systemctl status NetworkManager
```

#### Services Analyzed

| Service        | Status   |
| -------------- | -------- |
| SSH            | Inactive |
| NetworkManager | Active   |

#### Learning Outcomes

* Understanding Linux services (daemons)
* Service lifecycle management
* Importance of critical system services
* Impact of service failures on system functionality

---

### Part E – Shell Scripting

A Bash script was created to automatically generate a system information report.

#### Script Creation

```bash
nano system_report.sh
```

#### Execution

```bash
chmod +x system_report.sh
./system_report.sh
```

#### Information Displayed

* Current user
* Hostname
* Date and time
* Working directory
* Memory usage
* Disk usage

#### Skills Developed

* Bash scripting fundamentals
* Command substitution
* Script execution permissions
* Automation of administrative tasks

---

### Part F – Security Monitoring Commands

Several Linux security monitoring utilities were researched and documented.

| Command | Purpose                                  |
| ------- | ---------------------------------------- |
| netstat | Network connection monitoring            |
| ss      | Socket statistics and active connections |
| who     | Logged-in users                          |
| w       | User activity monitoring                 |
| last    | Login history analysis                   |

#### Security Applications

* Detecting unauthorized sessions
* Monitoring active network connections
* Investigating suspicious activity
* Incident response support
* System auditing and user tracking

---

### Part G – Mini SOC Activity

A security analyst workflow was developed for investigating system performance issues.

#### Investigation Process

1. Identify high CPU and memory consumers.
2. Examine process details and ownership.
3. Review active user sessions.
4. Analyze network activity.
5. Collect forensic evidence.
6. Determine whether the process is suspicious.
7. Safely terminate malicious or problematic processes if required.

#### Security Concepts Applied

* Incident triage
* Evidence collection
* Process analysis
* Threat detection
* System monitoring
* Forensic awareness

---

## Commands Used

```bash
ps
ps aux
top
htop

sleep
kill
kill -9

free -h
df -h
uptime
uname -a

systemctl status

nano
chmod +x

netstat
ss
who
w
last
```

---

## Skills Demonstrated

* Linux Process Monitoring
* Process Lifecycle Management
* System Performance Analysis
* Service Monitoring
* Bash Shell Scripting
* Linux Security Monitoring
* Incident Response Fundamentals
* Security Operations Center (SOC) Concepts
* Troubleshooting and Diagnostics
* Command-Line Administration

---

## Key Cybersecurity Concepts

### Process Monitoring

Monitoring running processes helps identify resource-intensive applications, abnormal behavior, and potentially malicious activity.

### System Monitoring

Regular monitoring of memory, disk space, uptime, and kernel information provides visibility into overall system health.

### Service Management

Understanding critical services helps administrators maintain availability and quickly diagnose service-related issues.

### Principle of Evidence Collection

Before terminating a suspicious process, important forensic information should be collected to support investigation and incident response activities.

---

## Learning Outcomes

By completing this task, practical experience was gained in:

* Monitoring Linux processes and services
* Managing running processes safely
* Investigating system performance issues
* Collecting system information
* Automating administrative tasks with Bash scripts
* Applying security monitoring techniques
* Thinking like a Security Operations Center (SOC) analyst

---

## Conclusion

This project provided hands-on exposure to Linux process management, system monitoring, service administration, and shell scripting. The exercises reinforced essential Linux administration concepts while introducing practical cybersecurity monitoring techniques used in real-world environments. The task also highlighted the importance of process analysis, evidence collection, and proactive system monitoring from a security perspective.

---

### Author

**Pratiksha Vishwakarma**
Cybersecurity Internship – Linux Task 03
Kali Linux | VirtualBox | Linux Administration & Cybersecurity
