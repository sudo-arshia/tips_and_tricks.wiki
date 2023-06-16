### AWK

**Subtotal:**
```bash
cat update.csv | tr ',' '    ' | awk 'NR>1 {A[$10]+=$15}END{for(i in A) print i,A[i]}' | sort -k1
```

```bash
cat update.csv | tr ',' '    ' | awk '{print $10,$15,$16,$57,$58}' | tee /update1.tsv
```

```bash
cat update.csv | awk 'BEGIN{FS=OFS=","} {print substr($10,0,10),$13,$14,$55,$56}' | tee ./update1.tsv
```

```bash
cat update1.csv | awk 'BEGIN{OFS=FS=","}{a[$1]+=$2}{b[$1]+=$3}{c[$1]+=$4}{d[$1]+=$5}END{for(i in a)print i,a[i],b[i],c[i],d[i]}' | sort -k1
```

```bash
cat result2.txt | awk 'BEGIN{OFS=FS=","}{a[$3]+=$2}END{for(i in a)print i,a[i]}' | sort -k2
```

### Sed

```bash
sed -i 's#<browser_proxy_action>0</browser_proxy_action>#<browser_proxy_action>2</browser_proxy_action>#g' hcs_proxy.conf
```

### Mail config

**/etc/postfix/main.cf:**
```bash
$ sudo /etc/init.d/postfix start
$ sudo /etc/init.d/postfix stop
$ sudo /etc/init.d/postfix restart
```

### Search text in files

```bash
grep -rnw . -e 'license'
```

**Check history log:**
```
/home/icache/hcs/hcs/log/history
```

```bash
zcat accesslog-10.*-20181115* | grep -a 'dl.ali-khademi.ir' | awk '$11>10 {print}' | wc -l
```

```bash
zcat accesslog-10.139.*-20181201* | grep -a '.novininsurance' | egrep -a '5/./*/./*/.119'
```

```bash
zcat accesslog-*-20190305* | grep -a 'MISS 504' | awk '{print $9}' | awk -F 'http://' '{print $2}' | awk -F '/' '{print $1}' | sort | uniq -c | sort -n | tee /tmp/log504.txt
```

```bash
zcat accesslog-*-2019080202* | grep -a 'TCP_HIT' | awk '{print $9}' | awk -F 'http://' '{print $2}' | awk -F '/' '{print $1}' | sort | uniq -c | sort -n | tee /tmp/topwebsite20190802_$HOSTNAME.txt
```

```bash
cat accesslog | grep -a 'TCP_HIT' | grep -a '\.rar' | awk '$12<50000000{print $9,$12}'
```

### User management

```bash
useradd -g 0 -d /home/arshia -m -p ****** -s /bin/bash arshia
```

```bash
passwd arshia
```

```bash
cd /etc/ssh
sed -i '/AllowUsers/s/$/ nima/' sshd_config
rcsshd restart
```

### Search only files

```bash


find . -maxdepth 1 -not -type d
```

```bash
ls -p | egrep -v /
```

```bash
ls -lAh | grep -v '^d'
```

### Kernel ring buffer

```bash
dmesg
```
