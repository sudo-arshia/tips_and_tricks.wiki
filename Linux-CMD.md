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



