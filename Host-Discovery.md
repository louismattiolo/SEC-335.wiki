### Bash Script to search for range of ip

```bash
for i in {2..50}; do ping -c1 -W1 10.0.5.$i &>/dev/null && echo "10.0.5.$i is up"; done
```
> When initially creating the bash script it had problems using the seq command so i used an i iteration command instead 

### Fping VS Ping Command

Both `Fping` (fast ping) and the `ping` command use ICMP to test for network connectivity. The key difference is in how they send ICMP packets. 
> Note :Ping is built into almost every device where fping needs to be installed seperately.

The `ping` command is used more for one-on-one network testing. It uses **Sequential Operation** which sends an ICMP echo request to a single target host, waits for a reply, then sends the next packet until you interrupt it with `Ctrl+C`. 

The `fping` (fast ping) is a utility designed for efficiency and bulk operations. `fping` can ping multiple targets at the same time. `fping` uses a round-robin process by creating a list of all hosts and sending a single ping to each one. It then cycles back through the list, sending another ping to any host that hasn't responded, until all hosts are accounted for or a timeout is reached.




### NMAP [Host Discovey](https://nmap.org/book/man-host-discovery.html)
Nmap sometimes behaves differently when running as a non privileged user. Be very careful. In the case of scans you should preface them with sudo because many operations and options run by nmap will need elevated privileges.  If you use output files, they will be written and owned by root so you may need to tweak permissions in order to edit.

### NMAP bash script to scan ips

```bash
nmap -sn 10.0.5.2-50 -oG - | awk '/Up$/{print $2}' >> sweep3.txt
```

`-oG -`: Outputs in grepable format

`awk '/Up$/{print $2}'` Filters lines where the host is up and prints the IP address. The print $2 prints the second field in the line which is the ip address 

