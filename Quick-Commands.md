### Quick commands 

Here are some quick commands that I found useful. 


## Nmap

Aggressive scan
```
nmap -A <target ip>
```
> Best option for gathering information. Combines OS detection, version detection, script scanning, and a traceroute in a single command

SYN stealth scan target's top 100 TCP ports 
```
nmap -sS -p T:1-100 <target ip>
```
> great to figure out basic ports that might be open 

Version Detection Scan
```
nmap -sV -p 22,80,443 <target ip>
```
> ``-sV`` runs a version detection scan against open ports 22,80,443 replace these with the ports you are looking for