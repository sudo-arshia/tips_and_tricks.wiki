## lastb command 

The `lastb` command in Linux displays the list of failed login attempts. This information is read from the `/var/log/btmp` file. The report includes the username (if any) and IP address that was used for the attempt, as well as the time of the attempt.

Using this command can be a part of your system's security measures. By examining failed login attempts, you can identify possible malicious activity. For instance, if you notice a large number of failed attempts from a particular IP address or a specific user, it could indicate someone is trying to gain unauthorized access to your system.

To use `lastb`, simply type `lastb` in your terminal. You may need superuser privileges to access the btmp file, so you might need to use `sudo lastb`.

However, `lastb` doesn't natively support aggregation of IP addresses. But you can use other Linux commands like `awk`, `sort`, and `uniq` to achieve this.

Here is an example of how you could aggregate IPs:

```bash
sudo lastb | awk '{print $3}' | sort | uniq -c | sort -nr
```

This command sequence does the following:

- `sudo lastb` reads the btmp file and outputs the data.
- `awk '{print $3}'` selects the third column of the output, which is the IP address.
- `sort` sorts the IP addresses.
- `uniq -c` removes duplicates and precedes each line with the count of occurrences.
- `sort -nr` sorts the lines numerically and in reverse order (highest first), based on the counts from `uniq -c`.

Keep in mind that failed login attempts can be due to various reasons, such as simple user error or scripts trying to guess passwords. Regular review of these records, along with other security measures, can help keep your system secure.

Note: The exact format of the `lastb` output can vary based on your system configuration, so you may need to adjust the column number in the `awk` command (e.g., it might be `$1` or `$3`) depending on your system.
***
## lsof -i vs netstat 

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

## If you have opened a file in Vim and want to list the contents of a directory without leaving Vim, you can use the following steps:

1. While in Vim, switch to command-line mode by pressing the `:` key.

2. Enter the shell command `!` followed by the desired directory listing command. For example, to list the contents of the current directory, you can use:

   ```
   :!ls
   ```

   If you want to display a detailed listing, you can use `ls -l`:

   ```
   :!ls -l
   ```

3. Press the Enter key to execute the command.

Vim will temporarily exit and display the output of the directory listing command. After reviewing the directory contents, you can press any key to return to the Vim editor.


The text has been formatted using Markdown syntax to present the steps and code snippets clearly.
***
## `watch` command 
To continuously update the output of the `lsof -i :8000` command every 1 second, you can use the `watch` command in the terminal. The `watch` command repeatedly executes a given command at a specified interval. Here's how you can use it:

1. Open a terminal window.

2. Run the following command:
   ```
   watch -n 1 lsof -i :8000
   ```

   This command tells the `watch` command to execute the `lsof -i :8000` command every 1 second (`-n 1`) and display the updated output.

   The `lsof -i :8000` command lists the open files and processes using the port 8000, which allows you to monitor any processes using that port.

   If you encounter any issues running the command, ensure that `lsof` is installed on your system. You can typically install it using the package manager for your Linux distribution.

The `watch` command will continuously update and display the output of `lsof -i :8000` every 1 second in the terminal. This allows you to monitor any changes or activity related to the specified port.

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

- **PID**: Process ID of the task.
- **USER**: Username of the owner of the task.
- **PR**: Priority of the task.
- **NI**: Nice value of the task, which determines its priority in relation to other tasks.
- **VIRT**: This column represents the virtual memory size of the task, which includes all memory that the process can potentially access, including memory that is mapped to files or devices, shared libraries, and code segments. It includes both resident memory and swapped-out memory. The value is displayed in kilobytes (KB) or megabytes (MB).
- **RES**: The RES column shows the resident memory size of the task. It indicates the portion of memory that is held in physical RAM and is not swapped out to disk. It includes the actual memory being used by the process, such as data, stack, and heap. The value is displayed in kilobytes (KB) or megabytes (MB).
- **SHR**: The SHR column displays the shared memory size of the task. It represents the memory that is shared with other processes. Shared memory is commonly used by libraries and executable files to reduce memory duplication and improve efficiency. The value is displayed in kilobytes (KB) or megabytes (MB).
- **S**: Current status of the task, where "S" indicates a sleeping state.
- **%CPU**: Percentage of CPU usage by the task.
- **%MEM**: Percentage of memory usage by the task.
- **TIME+**: Total CPU time used by the task in minutes and seconds.
- **COMMAND**: The command or name of the process associated with the task.

Here's a comparison table for the VIRT, RES, and SHR columns using example values:

|     |Total Memory (MiB)|VIRT (MiB)|RES (MiB)|SHR (MiB)|Actual Memory Usage (MiB)|
|-----|------------------|----------|---------|---------|------------------------|
|Task A|       4096       |   1200   |   400   |   200   |           400           |
|Task B|       4096       |   800    |   600   |   100   |           600           |
|Task C|       4096       |   500    |   300   |   200   |           300           |
|Task D|       4096       |   1000   |   700   |   500   |           700           |

In the table:

- **Total Memory (MiB)**: This column represents the total memory size available on the system, which is 4096 MiB (4 GB).
- **VIRT (MiB)**: It shows the virtual memory size of each task in Mebibytes (MiB).
- **RES (MiB)**: This column displays the resident memory size in Mebibytes (MiB) for each task.
- **SHR (MiB)**: The shared memory size for each task is displayed in Mebibytes (MiB).
- **Actual Memory Usage (MiB)**: This column represents the actual memory being used by each task, based on the RES (resident memory) value.

_Please note that the values in the table are still examples and may vary based on the actual system and running processes._


***

## To add line numbers to the Vim or Vi text editor in Linux, you can follow these steps:

1. Open a terminal on your Linux system.
2. Launch Vim or Vi by typing either `vim` or `vi` followed by the name of the file you want to edit. For example, `vim myfile.txt`.
3. Once inside the editor, press the Esc key to ensure you are in command mode.
4. Type `:set number` or `:set nu` and press Enter. This command enables line numbering.
5. You should now see line numbers displayed on the left side of the editor window.

If you prefer relative line numbers (where the current line is represented as 0 and other lines are relative to it), you can use the following command instead:

`:set relativenumber` or `:set rnu`

To disable line numbering, you can use the command `:set nonumber` or `:set nonu`.

If you want to make line numbering permanent in Vim, you can add the appropriate command to your `~/.vimrc` file. Open the file with a text editor and add the line:

`set number` or `set nu`

Save the file and the line numbering will be enabled every time you launch Vim or Vi.


***

## To open large log files that are more than 4GB in size, you can use various command-line tools available in Linux. Here are a few options:

1. **less**: The `less` command is a powerful file viewer that can handle large files efficiently. It loads only a portion of the file into memory at a time, allowing you to navigate through the file quickly.

   ```
   less <path_to_log_file>
   ```

   Once the file is open in `less`, you can navigate using the arrow keys, Page Up/Down, and search for specific patterns using `/`.

2. **tail**: The `tail` command is commonly used to view the last few lines of a file, but it can also be used to view a larger portion of a file by specifying the number of lines to display.

   ```
   tail -n <number_of_lines> <path_to_log_file>
   ```

   For example, to view the last 1000 lines of a log file:

   ```
   tail -n 1000 <path_to_log_file>
   ```

3. **head**: Similar to `tail`, the `head` command allows you to view the first few lines of a file. You can specify the number of lines to display.

   ```
   head -n <number_of_lines> <path_to_log_file>
   ```

   For example, to view the first 1000 lines of a log file:

   ```
   head -n 1000 <path_to_log_file>
   ```

4. **split**: If you prefer to work with smaller chunks of the log file, you can use the `split` command to split the file into multiple smaller files.

   ```
   split -b <chunk_size> <path_to_log_file> <output_file_prefix>
   ```

   The `<chunk_size>` is the size of each split file, and `<output_file_prefix>` is the prefix for the generated split files.

   For example, to split a 4GB log file into 1GB chunks:

   ```
   split -b 1G <path_to_log_file> log_chunk
   ```

   This will generate multiple split files named `log_chunkaa`, `log_chunkab`, `log_chunkac`, and so on.

These tools allow you to efficiently view and analyze large log files in Linux. Choose the method that suits your needs based on the amount of data you want to work with at a time.