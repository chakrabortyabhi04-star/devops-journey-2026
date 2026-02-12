# Day 04 – Linux Practice: Processes and Services

## Objective
Practice Linux fundamentals by inspecting processes, services, and logs using real system commands.

---

## Process Checks

### 1. ps aux
**Purpose:**  
Displays a snapshot of all running processes.

**Observation:**  
`ps aux` displayed all running processes along with their PID, CPU usage, memory usage, and the user who started them.  
This is useful when the system is slow and we need to identify which process is consuming high CPU or memory.

---

### 2. top
**Purpose:**  
Provides a real-time, continuously updating view of system processes.

**Observation:**  
`top` showed live CPU usage, memory usage, system load, and running vs sleeping processes.  
The `%Cpu(s)` section helped interpret system performance (us = user space, sy = system/kernel, id = idle).

---

## Service Checks

### 1. systemctl list-units --type=service
**Purpose:**  
Lists all loaded service units managed by systemd.

**Observation:**  
Displayed all loaded services along with their active state (running, failed, inactive) and sub-state information.

---

### 2. systemctl status cron
**Purpose:**  
Checks the detailed status of a specific service.

**Observation:**  
Confirmed whether the service was running or failed, displayed the main PID, uptime, and recent log messages.  
A warning about an unset environment variable was observed, but the service was active (running).

---

## Log Checks

### 1. journalctl -u cron
**Purpose:**  
Displays logs specifically for the cron service.

**Observation:**  
Showed service start events, informational messages, and systemd-related entries for cron.  
Useful for diagnosing service failures or unexpected behavior.

---

### 2. journalctl -u cron --no-pager | tail -n 20
**Purpose:**  
Displays only the most recent 20 log entries.

**Observation:**  
`tail -n 20` helped quickly review recent activity without scrolling through large log outputs.

---

## Mini Troubleshooting Flow – Example: Nginx Not Responding

1. **Check service state**
Confirm whether the service is running, failed, or inactive.

2. **Inspect logs**
Identify errors or failure reasons.

3. **Start service if inactive**

4. **Verify status**
Ensure the service is running successfully.

---

## Key Learnings

- A process is a running instance of a program.
- A service is a managed background program controlled by systemd.
- `systemctl` is the command-line tool used to interact with systemd.
- Logs should be checked before taking corrective action.
- Always verify service status after making changes.
