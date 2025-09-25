## What is DNS Enumeration?

DNS Enumeration is basically querying the Domain Name System (DNS) to gather as much information as possible about a network. It translates human-readable website names (like google.com) into computer-readable IP addresses (like 142.250.72.36blahblah).

***

**The main goal of DNS enumeration is to map out a target's network structure before an attack or security audit.**

Other reasons to use it:

**Identify ip ranges:** can be used to figure out specific blocks of ip addresses that an organization might use and narrow down scope <br>
**Discover hidden servers:** hidden subdomains usually = less secure than main website <br>
**Key infrastructure:** Mabey find mail server records name server records or admin hostnames (very very uncommon but it happens!)  


***

# What is Zone Transferring?
 
Zone transfering is used to synchronize DNS records between multiple DNS servers of the same domain. 

### How it works?

A domain's DNS records (known as a zone file) are initially managed by a Primary (or Master) DNS server. To ensure the domain remains accessible even if the primary server fails and to distribute the query load, organizations use one or more Secondary (or Slave) DNS servers. <br>

The Zone Transfer process is how the secondary server requests and receives a complete copy of the zone file from the primary server.

**Protocol**: TCP port 53

**Trigger**: The secondary server usually initiates the transfer by checking the Serial Number in the primary server's SOA (Start of Authority) record. If the serial number is higher than the secondary's current version, it signals that the zone data has been updated, and a transfer is initiated.

There is also 2 types of zone transfers you should know (i found it useful) 

**Full zone Transfer**: Transfers the entire zone

**Incremental Zone Transfer**: Transfers only the changes since last update (more efficient) 

***

# Hacking it

If the DNS server is misconfigured to allow transfers to any IP address and not just the secondary server it can be attacked. We can use the Dig tool to perform an unauthorized AXFR request and grab subdomains, hostnames, ip addresses and maybe some network topology.

## Dig tool

trying an unauthorized zone transfer 
```bash
dig axfr @[Name Server IP or Hostname] [Domain Name] >> zt.txt
```

**``@[Name server ip]``**
> Specifies the IP address or hostname of the Authoritative Name Server you are querying. You must know one of the target's name servers first (e.g., by running dig NS target.com).

**``[Domain Name]``**
> The domain whose zone records we are requesting

**``AXFR``**
> The actual query type. Can go in front or end of command It stands for Asynchronous Full Transfer and tells the server, "Send me the entire zone file." (You will probably wanna clean up these results with grep or awk or cut) 

**``> zt.txt``**
> Output to txt file

This is the grep command that I used to clean up the text file and grep results (its a bit messy but it works) 
```bash
grep -E '[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}' zt.txt | awk '{ print $1"\t\t"$5 }
```

More info on [Nmap-awk-&-grep](https://github.com/louismattiolo/SEC-335/wiki/Nmap-awk-&-grep)
