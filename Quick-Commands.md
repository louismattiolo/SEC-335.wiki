### Quick commands 

Here are some quick commands that I found useful. 


## Nmap

**View Help**
```
nmap --script-help <script-name>
```
> Get help for a specific script
>>Example: nmap --script-help http-shellshcok

**Aggressive scan**
```
nmap -A <target ip>
```
> Best option for gathering information. Combines OS detection, version detection, script scanning, and a traceroute in a single command

<br>

**SYN stealth top 100 TCP ports**
```
nmap -sS -p T:1-100 <target ip>
```
> great to figure out basic ports that might be open 
<br>

**Service Enumeration Script Scan**
```
nmap -sC -sV <target ip>
```
> −sC runs Nmap's default script set (equivalent to −−script=default).
>> This command is also combined with -sV (version detection), it gives a lot of information and can reveal vulnerabilities versions or misconfigs 

<br>

**Version Detection**
```
nmap -sV -p 22,80,443 <target ip>
```
> ``-sV`` runs a version detection scan against open ports 22,80,443 replace these with the ports you are looking for or to scan all ports do ``-p-``

<br>

**UDP Port Scan top 50**
```
nmap -sU --top-ports 50 <target ip>
```
> −sU is a UDP scan. Usually slower and can be inconclusive, combining it with −−top−ports 50 focuses the scan on the 50 most common UDP ports.


***

## Passwords

### Creating a password list:

```
zgrep -i "search_term" /usr/share/wordlist/rockyou.txt.gz >> output.txt
```
Use this to create a password list



