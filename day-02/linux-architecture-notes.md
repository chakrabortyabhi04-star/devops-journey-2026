# Linux Architecture & Processes

## 1. Core Components
* **Kernel:** The core interface between [Hardware] and [Software]. It manages CPU and Memory.
* **User Space:** Where my applications and the shell run. They cannot touch hardware directly; they must ask the Kernel.
* **systemd (PID 1):** The first process that starts when Linux boots. It is responsible for starting all other services (like Web Servers, Database).

## 2. Process States
* **Running (R):** Currently using the CPU.
* **Sleeping (S):** Waiting for something (like user input or disk data). Most processes are here.
* **Zombie (Z):** A process that has died but hasn't been cleaned up by its parent.
* **Stopped (T):** Paused by a user (Ctrl+Z).

## 3. Essential Commands (My Toolbox)
1.  `ps aux`: [Shows a snapshot of all running processes].
2.  `top / htop`: [Shows real-time usage (like Task Manager)].
3.  `kill [PID]`: [Forces a process to stop (End Task)].
4.  `systemctl status [service]`: [Checks if a service is active or failed].
5.  `df -h`: [Shows disk space usage].

## 4. Why systemd Matters for DevOps
If a web server crashes at 3 AM, **systemd** can be configured to restart it automatically. It manages the boot sequence, ensuring the Network is up *before* the Database starts.