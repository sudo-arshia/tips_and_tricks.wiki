The equivalent command to `lsof -i :443,80` using `netstat` would be:

```
netstat -tulnp | grep -E '(:443|:80)'
```

Explanation:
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
