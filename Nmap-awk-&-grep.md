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

### Awk Filtering and Extraction ``awk '/pattern/ {action}'``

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