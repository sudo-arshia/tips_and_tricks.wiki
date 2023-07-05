# Capture
1. **Open Terminal.** In Ubuntu, you can open Terminal by searching for it in the Dash or by using the keyboard shortcut `Ctrl + Alt + T`.

2. **Start tcpdump.** Run tcpdump with the following command. This will start capturing all packets flowing through any interface (`-i any`), capturing the entire packet (`-s 0`) and writing the captured packets to a file called `handshake.pcap` (`-w handshake.pcap`).

   ```bash
   sudo tcpdump -i any -s 0 -w handshake.pcap
   ```

3. **Leave this Terminal open and running.** It's now listening to all the network traffic and saving it to `handshake.pcap`.

4. **Open a New Terminal Window.** You can open a new Terminal window by right-clicking anywhere inside the existing Terminal and selecting `Open Terminal`.

5. **Perform an HTTPS request using curl.** For this example, let's use `https://www.google.com`. Run the following command:

   ```bash
   curl https://www.google.com
   ```

   This will initiate an HTTPS handshake and send a GET request to `https://www.google.com`.

6. **Stop tcpdump.** Switch back to the original Terminal window (with tcpdump) and stop the process by pressing `Ctrl + C`.

Now, you have captured your network traffic during the execution of the curl command in a file called `handshake.pcap`. 

To analyze this file, you can use a tool like Wireshark:

1. **Install Wireshark.** If it's not installed, you can install it with `sudo apt install wireshark`.

2. **Open the .pcap file with Wireshark.** You can do this by navigating to `File > Open` and selecting the `handshake.pcap` file.

In Wireshark, you can filter the packets to show only SSL/TLS traffic by typing `ssl` or `tls` in the filter box and hitting `Enter`. You should see packets labeled `Client Hello`, `Server Hello`, etc. These packets represent the HTTPS handshake.

Remember, HTTPS is encrypted, so you won't be able to view the actual data transferred during the session, but you can see details about the session establishment process.

## More Capture commands

Here are some of the most useful `tcpdump` commands to capture packets:

1. **Capture packets on a specific interface**
   
   ```bash
   tcpdump -i eth0
   ```

2. **Capture packets and write them to a file**
   
   ```bash
   tcpdump -w file.pcap
   ```

3. **Capture packets from a specific IP address**

   ```bash
   tcpdump src host 192.168.1.1
   ```

4. **Capture packets destined to a specific IP address**

   ```bash
   tcpdump dst host 192.168.1.1
   ```

5. **Capture packets on a specific port**

   ```bash
   tcpdump port 80
   ```

6. **Capture packets with a specific source port**

   ```bash
   tcpdump src port 80
   ```

7. **Capture packets with a specific destination port**

   ```bash
   tcpdump dst port 80
   ```

8. **Capture packets from a specific network**

   ```bash
   tcpdump net 192.168.1.0/24
   ```

9. **Capture packets of a specific protocol (e.g., icmp, tcp, udp)**

   ```bash
   tcpdump icmp
   ```

10. **Capture packets and show the data in ASCII**

   ```bash
   tcpdump -A
   ```

11. **Capture packets and show the data in HEX and ASCII**

   ```bash
   tcpdump -X
   ```

12. **Capture packets and show the link-level header**

   ```bash
   tcpdump -e
   ```

13. **Capture a specific number of packets**

   ```bash
   tcpdump -c 10
   ```

14. **Capture packets and show only IP addresses and port numbers (not the domain names and service names)**

   ```bash
   tcpdump -n
   ```

15. **Capture packets and display more details about each packet**

   ```bash
   tcpdump -vv
   ```

16. **Capture packets and filter them by the TCP flag (e.g., SYN, FIN, ACK, RST)**

   ```bash
   tcpdump 'tcp[tcpflags] == tcp-syn'
   ```

17. **Capture packets excluding a specific port**

   ```bash
   tcpdump port not 22
   ```

18. **Capture packets from or to a specific IP address**

   ```bash
   tcpdump host 192.168.1.1
   ```

19. **Capture packets and decode a specific protocol (e.g., HTTP, FTP, POP3, SMTP)**

   ```bash
   tcpdump -nnXSs 0 'port 80'
   ```

20. **Capture packets of a specific size**

   ```bash
   tcpdump 'len >= 500'
   ```

Please note that these commands need to be run as root or with the `sudo` command in front of them for capturing packets on an interface. Replace `192.168.1.1`, `eth0`, and `80` with your IP address, network interface, and port, respectively.

# Analyze

## 1.Read the pcap file

To read the pcap file and filter for the TCP handshake with tcpdump, you can use the following command:

```bash
tcpdump -r handshake.pcap 'tcp[tcpflags] & (tcp-syn|tcp-ack) != 0'
```

This command tells tcpdump to read the pcap file (`-r handshake.pcap`) and apply a filter that selects packets where either the SYN or ACK flag is set.

The TCP handshake consists of three parts, often referred to as the "SYN, SYN-ACK, ACK" handshake. This command will show all packets that are part of that handshake:

1. The SYN packet, sent from the client to the server to initiate a connection.
2. The SYN-ACK packet, sent from the server back to the client in response to the SYN packet.
3. The ACK packet, sent from the client back to the server to acknowledge the receipt of the SYN-ACK packet.

Please note that tcpdump will show you the raw data of these packets. If you want a more human-friendly display, consider using a tool like Wireshark, which provides a graphical interface and more detailed explanations of the different parts of each packet.


***

## 2.Count the number of unique IP addresses

To count the number of unique IP addresses (source and destination) in a pcap file using tcpdump and some command-line utilities, you can use the following command:

```bash
tcpdump -nnr handshake.pcap -q | awk -F " " '{print $3,$5}' | tr -d : | sort | uniq -c | sort -k1 -r
```

```
Result:
     35 Out 172.31.36.245.22
     24 In 142.250.179.228.443
     23 Out 172.31.36.245.43444
     23 In 31.205.112.148.44055
      7 In 31.205.112.148.44040
      5 Out 172.31.36.245.443
      4 Out 172.31.36.245.80
      2 In 172.31.0.2.53
      2 In 169.254.169.123.123
      2 In 127.0.0.53.53
      2 In 127.0.0.1.35648
      1 Out 172.31.36.245.59026
      1 Out 172.31.36.245.53646
      1 Out 172.31.36.245.52467
      1 Out 172.31.36.245.50471
      1 Out 172.31.36.245.38740
      1 Out 172.31.36.245.36096
      1 Out 172.31.36.245.33615
      1 In 81.128.218.110.123
      1 In 185.125.190.58.123
      1 In 185.125.190.56.123
      1 In 128.116.75.163.5837
```

Here is a breakdown of what this command does:

1. `tcpdump -nnr handshake.pcap -q`: This command tells tcpdump to read the pcap file and output in quiet mode (-q), which limits output to only the bare minimum information.

2. `awk -F " " '{print $3,$5}'`: This awk command prints out the third and fifth fields in each line, which are the source and destination IP addresses along with their ports, respectively.

3. `tr -d :`: This removes the colons at the end of the IP addresses (which were there because of the port numbers).

4. `sort`: This sorts the output.

5. `uniq`: This removes duplicate lines, leaving only unique IP addresses.

6. `wc -l`: This counts the number of lines, giving you the number of unique IP addresses in the pcap file.

Remember that this command only works for IPv4 addresses. If you need to work with IPv6 addresses or need a more detailed analysis, you'll want to use a more advanced tool like Wireshark or tshark.


***

## 3.Tcpdump commands

1. **Display a summary of the pcap file**

   ```bash
   tcpdump -r handshake.pcap -q
   ```

2. **Display only IP packets**

   ```bash
   tcpdump -r handshake.pcap ip
   ```

3. **Display only TCP packets**

   ```bash
   tcpdump -r handshake.pcap tcp
   ```

4. **Display only UDP packets**

   ```bash
   tcpdump -r handshake.pcap udp
   ```

5. **Display packets from a specific source IP**

   ```bash
   tcpdump -r handshake.pcap src host 192.168.1.1
   ```

6. **Display packets from a specific destination IP**

   ```bash
   tcpdump -r handshake.pcap dst host 192.168.1.1
   ```

7. **Display packets from a specific IP (either source or destination)**

   ```bash
   tcpdump -r handshake.pcap host 192.168.1.1
   ```

8. **Display packets from a specific source port**

   ```bash
   tcpdump -r handshake.pcap src port 80
   ```

9. **Display packets from a specific destination port**

   ```bash
   tcpdump -r handshake.pcap dst port 80
   ```

10. **Display packets from a specific port (either source or destination)**

   ```bash
   tcpdump -r handshake.pcap port 80
   ```

These commands should give you more insights into the data inside the pcap file. However, for a more advanced analysis, it's recommended to use a tool like Wireshark or tshark. 

Remember to replace `handshake.pcap` with your pcap file name, and `192.168.1.1` and `80` with the IP address and port you want to inspect, respectively.