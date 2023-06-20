The equivalent command to `lsof -i :443,80` using `netstat` would be:

```
netstat -tulnp | grep -E '(:443|:80)'
```
### Example commands:
```
# netstat -tulnp | grep -E '(:443|:80)'
tcp        0      0 0.0.0.0:443             0.0.0.0:*               LISTEN      45036/openvpn-opens
tcp        0      0 0.0.0.0:80              0.0.0.0:*               LISTEN      46010/nginx: master
tcp6       0      0 :::80                   :::*                    LISTEN      46010/nginx: master
```
```
# lsof -i :443,80
COMMAND     PID       USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
openvpn-o 45036 openvpn_as    5u  IPv4 424978      0t0  TCP *:https (LISTEN)
nginx     46010       root    6u  IPv4 434561      0t0  TCP *:http (LISTEN)
nginx     46010       root    7u  IPv6 434562      0t0  TCP *:http (LISTEN)
nginx     46013   www-data    6u  IPv4 434561      0t0  TCP *:http (LISTEN)
nginx     46013   www-data    7u  IPv6 434562      0t0  TCP *:http (LISTEN)
```

_**In the context of the lsof command output, "FD" stands for "File Descriptor."**_

* A file descriptor is a unique identifier assigned to an open file by the operating system. It represents a communication endpoint or resource associated with a file or input/output (I/O) device. File descriptors are used by programs to interact with files, sockets, pipes, and other I/O resources.

* In the lsof output, the file descriptor is represented by the combination of a number and a letter, such as "5u" or "6u." The number represents the file descriptor value, and the letter indicates the mode of access or type of file (e.g., "u" for read-write mode, "r" for read-only mode, "w" for write-only mode, etc.).

* In the case of network sockets, the file descriptor represents the endpoint through which network communication occurs, allowing processes to send or receive data over the network.


## Netstat Explanation:
- `netstat` is a command-line tool used to display network connections, routing tables, and various network interface statistics.
- The options used are:
  - `-t` or `--tcp`: Show only TCP connections.
  - `-u` or `--udp`: Show only UDP connections.
  - `-l` or `--listening`: Display listening sockets.
  - `-n` or `--numeric`: Show numerical addresses instead of resolving them.
  - `-p` or `--program`: Display the process ID (PID) and name of the program associated with each connection or listening port.
- The output of `netstat -tuln` lists all TCP and UDP sockets that are listening on the system.
- `grep -E '(:443|:80)'` filters the output only to display lines that contain either `:443` or `:80`, matching the ports you specified.

This command will provide you with similar information to `lsof -i :443,80`, showing the open network connections on ports 443 and 80 using `netstat`.

***

## TOP Command

```
top - 17:50:32 up 4 days, 20:31,  1 user,  load average: 0.00, 0.00, 0.00
Tasks: 106 total,   1 running, 105 sleeping,   0 stopped,   0 zombie
%Cpu(s):  6.7 us,  0.0 sy,  0.0 ni, 93.3 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
MiB Mem :    966.2 total,     84.0 free,    401.8 used,    480.4 buff/cache
MiB Swap:      0.0 total,      0.0 free,      0.0 used.    378.1 avail Mem

PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
1 root      20   0  166340  11508   8048 S   0.0   1.2   0:29.72 systemd
2 root      20   0       0      0      0 S   0.0   0.0   0:00.00 kthreadd
3 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 rcu_gp
4 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 rcu_par_gp
5 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 slub_flushwq
6 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 netns
8 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker/0:0H-events_highpri
10 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 mm_percpu_wq
11 root      20   0       0      0      0 S   0.0   0.0   0:00.00 rcu_tasks_rude_
12 root      20   0       0      0      0 S   0.0   0.0   0:00.00 rcu_tasks_trace
13 root      20   0       0      0      0 S   0.0   0.0   0:02.22 ksoftirqd/0
14 root      20   0       0      0      0 I   0.0   0.0   0:04.67 rcu_sched
15 root      rt   0       0      0      0 S   0.0   0.0   0:02.69 migration/0
```
**Please find below some important information about Top commands:**

```
top - 17:50:32 up 4 days, 20:31,  1 user,  load average: 0.00, 0.00, 0.00
```

- The `top` command is being executed, providing real-time information about the system's performance.
- The timestamp indicates that the current time is 17:50:32.
- The system has been up and running for 4 days, 20 hours, and 31 minutes.
- There is only one user currently logged into the system.
- The load average values represent the average system load over the last 1, 5, and 15 minutes respectively. In this case, the load average is very low, indicating that the system is not heavily loaded.

```
Tasks: 106 total,   1 running, 105 sleeping,   0 stopped,   0 zombie
```

- This line provides information about the current state of tasks or processes on the system.
- There are a total of 106 tasks/processes running on the system.
- Out of the total, 1 task/process is currently running.
- 105 tasks/processes are sleeping or idle.
- There are no tasks/processes stopped or in a stopped state.
- There are no zombie processes, which are processes that have completed but have not been properly cleaned up yet.

```
%Cpu(s):  6.7 us,  0.0 sy,  0.0 ni, 93.3 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
```

- This line displays the CPU usage breakdown.
- The percentages represent the proportion of CPU time spent on different types of activities.
- `us` (user): 6.7% of CPU time is being used by user-level processes, indicating the workload generated by regular user programs.
- `sy` (system): 0.0% of CPU time is being used by the kernel for system-level operations.
- `ni` (nice): 0.0% of CPU time is being used by processes with a manually set nice value, which allows them to have a lower or higher priority.
- `id` (idle): 93.3% of CPU time is idle, indicating that the CPU is mostly idle and available for processing tasks.
- `wa` (waiting): 0.0% of CPU time is spent waiting for I/O operations to complete.
- `hi` (hardware interrupts): 0.0% of CPU time is spent servicing hardware interrupts.
- `si` (software interrupts): 0.0% of CPU time is spent servicing software interrupts.
- `st` (stolen): 0.0% of CPU time is stolen by a hypervisor if the system is running as a virtual machine.

```
MiB Mem :    966.2 total,     84.0 free,    401.8 used,    480.4 buff/cache
```

- This line provides information about memory (RAM) usage breakdown.
- `MiB Mem` indicates memory statistics.
- The system has a total of 966.2 MiB of memory.
- 84.0 MiB of memory is currently free and available for use.
- 401.8 MiB of memory is being used by processes.
- 480.4 MiB of memory is used for buffering and caching data, which helps improve system performance by storing frequently accessed data in memory.

```
MiB Swap:      0.0 total,      0.0 free,      0.0 used.    378.1 avail Mem
```

- This line provides information about swap space usage breakdown.
- `MiB Swap` indicates swap space statistics.
- In this case, the system does not have any configured swap space, as the total, free, and used values are all 0.0.
- The `avail Mem` value (378.1 MiB) represents the estimated amount of memory available for new processes to run, taking into account both free memory and cached memory.

The remaining lines display information about individual processes running on the system, including the process ID (PID), user, priority (PR), CPU usage (%CPU), memory usage (%MEM), and the command being executed by the process. These details allow you to monitor and analyze the resource usage of specific processes on the system.


