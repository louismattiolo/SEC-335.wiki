# Tools in Kali
Here is some tools built into kali that we used in this lab

## theHarvester
This tool is commonly used in penetration testing and reconnaissance to collect emails, subdomains, hosts, employee names, and open ports from publicly available sources.

### Basic Syntax  
```bash
theHarvester -d <domain> -l <limit> -b <source>
```

### Example
```bash
theHarvester -d example.com -l 100 -b google
```

***


## Metagoofil: 
This tool lets you search Google for specific file types (e.g., .pdf, .docx, .xls) hosted on a target domain and optionally download them for further local analysis.


### Basic Syntax 
```bash
python metagoofil.py -d example.com -f -t pdf -n 20 -r 5 -w
```

### Breakdown:

`d example.com` → target domain

`-f` → fetch/download files

`-t pdf` → search for PDFs

`-n 20` → max number of files to download

`-r 5` → number of Google results pages

`-w` → write results to disk

***





### How to set up ProxyChains for Metagoofil

Sometimes google will try to block you when using Metagoofil this is the advised method to get around it from the tools [author](https://github.com/opsdisk/metagoofil). 


1. Install proxychains4
```bash
sudo apt install proxychains4 tor -y
```

2. Configure ``/etc/proxychains.conf``

> Paste this into the conf file
```bash
round_robin
chain_len = 1
proxy_dns
remote_dns_subnet 224
tcp_read_time_out 15000
tcp_connect_time_out 8000

[ProxyList]
socks4 127.0.0.1 9050
socks4 127.0.0.1 9051
```
> This configuration ensures each request goes through a different proxy, helping evade IP-based blocking

3. Star tor 
```bash
sudo serivce start tor
```

4. Run Metagoofil with proxy chains
```bash
proxychains4 python metagoofil.py -d example.com -t pdf,doc -l 100 -n 10 -o output -f html
```