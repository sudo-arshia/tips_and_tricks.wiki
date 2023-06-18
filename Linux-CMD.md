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

* The `nginx -h` command is used to display the available command-line options and parameters for the NGINX web server. When executed, it provides a brief help message with a list of command-line options that can be used with the NGINX executable.

```
# nginx -h
nginx version: nginx/1.18.0 (Ubuntu)
Usage: nginx [-?hvVtTq] [-s signal] [-c filename] [-p prefix] [-g directives]

Options:
  -?,-h         : this help
  -v            : show version and exit
  -V            : show version and configure options then exit
  -t            : test configuration and exit
  -T            : test configuration, dump it and exit
  -q            : suppress non-error messages during configuration testing
  -s signal     : send signal to a master process: stop, quit, reopen, reload
  -p prefix     : set prefix path (default: /usr/share/nginx/)
  -c filename   : set configuration file (default: /etc/nginx/nginx.conf)
  -g directives : set global directives out of configuration file

```
* The `nginx -t` command is used to test the configuration file syntax of NGINX without actually starting the server. When executed, it checks the configuration file for any syntax errors or other issues and provides feedback on whether the configuration is valid or not.

Here is an example output of running `nginx -t`:

```
# nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

If the configuration file is correct and contains no errors, the output will indicate that the test was successful. However, if there are any syntax errors or other issues with the configuration file, the command will display an error message specifying the problem that needs to be addressed.

This command is useful when making changes to NGINX's configuration file, allowing you to verify the correctness of the configuration before applying the changes and restarting the server. It helps prevent potential errors or misconfigurations from causing issues with the NGINX server.


***


* It includes other configuration files for virtual hosts in the `/etc/nginx/conf.d/` directory and the `/etc/nginx/sites-enabled/` directory.

```
# vim /etc/nginx/nginx.conf
```

The `include` directive is used in Nginx configuration files to include other files or directories. In this case, the `include` directive is used twice:

1. `include /etc/nginx/conf.d/*.conf;`: This line includes all files with the `.conf` extension in the `/etc/nginx/conf.d/` directory. These files typically contain individual virtual host configurations.

2. `include /etc/nginx/sites-enabled/*;`: This line includes all files in the `/etc/nginx/sites-enabled/` directory. This directory is often used to store symbolic links to the virtual host configuration files located in `/etc/nginx/conf.d/`. By using symbolic links, you can easily enable or disable virtual hosts by adding or removing the corresponding links in the `sites-enabled` directory.

```
        ##
        # Virtual Host Configs
        ##

        include /etc/nginx/conf.d/*.conf;
        include /etc/nginx/sites-enabled/*;
```

By using these `include` directives, the Nginx configuration is modular and can be easily organized and maintained by splitting virtual host configurations into separate files.




```
/var/log/nginx# ll
total 40
drwxr-xr-x  2 root     adm     4096 Jun 18 11:59 ./
drwxr-xr-x 11 root     syslog  4096 Jun 18 11:59 ../
-rw-r-----  1 www-data adm    26123 Jun 18 18:39 access.log
-rw-r-----  1 www-data adm       78 Jun 18 11:59 error.log
```

Here are one-line examples for the log files in the `/var/log/nginx` directory:

**1. Access log (access.log):**
   - Sample line: `192.168.0.1 - - [18/Jun/2023:15:30:22 +0000] "GET /index.html HTTP/1.1" 200 1234 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/91.0.4472.124 Safari/537.36"`

**2. Error log (error.log):**
   - Sample line: `[2023-06-18 11:59:01.123456] [error] [pid 1234] Some error message`

Please note that the actual log lines may vary depending on the log format and specific log entries in your system. The samples provided above are meant to give you a general idea of what log lines in each file may look like.

```
# cat /var/www/html/index.nginx-debian.html
```

The contents of the `index.nginx-debian.html` file in the `/var/www/html` directory are as follows:

```html
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
    body {
        width: 35em;
        margin: 0 auto;
        font-family: Tahoma, Verdana, Arial, sans-serif;
    }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
```

This is the default HTML page that is served by NGINX when you access the web server. It provides a welcome message and some basic information about NGINX. You can modify this file to customize the default page displayed by NGINX.