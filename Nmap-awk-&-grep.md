## Using ``Nmap`` and ``awk``

The following command uses ``nmap`` to perform a DNS-resolved list scan and then uses ``awk`` to precisely filter the output, showing only the resolved hostnames and their corresponding IP addresses.

```bash
sudo nmap -sL --dns-server 10.0.5.22 10.0.5.0/24 | awk '/\([0-9]+\.[0-9]+\.[0-9]+\.[0-9]+\)/ {print $5, $6}'
```

Part | Description
-- | --
sudo nmap | Executes the Nmap network scanner with elevated privileges, necessary for some scan types (though -sL is generally safe).
-sL | List Scan. Nmap only compiles and prints the target list without sending any packets to the hosts. This is what generates the output we're filtering.
--dns-server 10.0.5.22 | Forces Nmap to use the specific DNS server at 10.0.5.22 for all reverse and forward lookups.
10.0.5.0/24 | The target range for the scan (all 256 addresses from 10.0.5.0 to 10.0.5.255).

## Awk Filtering and Extraction ``awk '/pattern/ {action}'``

### Filtering 

```bash
/\([0-9]+\.[0-9]+\.[0-9]+\.[0-9]+\)/
```

This is the regular expression (regex) filter. It tells awk to only process lines that contain a valid IPv4 address enclosed in parentheses. This effectively excludes all the simple IP-only lines (like 10.0.5.0, 10.0.5.1, etc.) and keeps only the lines where a hostname was successfully resolved.

``\(`` and ``\)``: Matches the literal parentheses. They are escaped with ``\`` because they are special regex characters.

``[0-9]+``: Matches one or more digits (the octets of the IP address).

``\.``: Matches the literal period that separates the octets.


## Extraction (``{print $5, $6}``)

Action executes only on the lines that passed the filter. 


**The action prints the 5th and 6th fields:**

    $5: Prints the 5th field, which is the hostname (e.g., mail.shire.org).

    $6: Prints the 6th field, which is the IP address in parentheses (e.g., (10.0.5.19)).


***
## Grep Filtering 

This command works by using a regular expression to reliably filter the data for lines containing an IPv4 address, and then using awk to extract the hostname and the assumed IP address field. I'm only going to go over the grep part since we explained awk before but its basically the same thing grep to clean up and then pipe that to awk for formatting final result should be a hostname in first column and ip address in 2nd but with this command we were using the output of the zone transferring so the formatting is a bit wonky 

```
grep -E '[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}' zt.txt | awk '{ print $1"\t\t"$5 }'
```

Filtering stage:

**``grep -E``**: 
> Invokes the grep utility with the Extended Regular Expression (-E) flag, which allows for more complex patterns (like the use of curly braces {}).

**``'[0-9]{1,3}'``**: 
> Similar to before this matches an octet—one to three digits (0-9). This covers any number from 0 to 255.

**``[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}``**:
> pattern structure of a standard four-part IPv4 address (e.g., 192.168.1.1).


 