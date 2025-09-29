### Quick commands 

Here are some quick commands that I found useful. 


## Nmap

SYN stealth scan on the target's top 100 TCP ports to quickly identify if any are open
```
nmap -sS -p T:1-100 <target ip>
```

Version Detection Scan
```
nmap -sV -p 22,80,443 <target ip>
```
> ``-sV`` runs a version detection scan against open ports 22,80,443 replace these with the ports you are looking for