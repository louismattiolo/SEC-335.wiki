### Basic TCP Port Scan (Ports 1–6000)

Identify which ports are open on the target Windows machine.

```bash
nmap -p 1-6000 <TARGET_IP>
```
Optional enhanced scan (faster, verbose, saves results):
```bash
sudo nmap -sS -p 1-6000 -T4 -v -oA scan-results <TARGET_IP>
```
``-sS`` → TCP SYN scan

``-T4`` → faster timing

``-v`` → verbose output

``-oA`` scan-results → save output in .nmap, .xml, .gnmap


***
### Version Scan on Open Ports

Detect services and their versions on ports that were found open.
```bash
sudo nmap -sV -p 80,443,anotherport,exampleagain <TARGET_IP>
```

``-sV`` → probes open ports to detect service/version

``-p`` → only scan specified ports


***

### Detailed Scan (OS Detection, Version, Scripts, Traceroute)

Gather maximum information about exposed ports without scanning unnecessary ports.

```bash
sudo nmap -p 80,443,exampleport -A -T4 -v -oA detailed-scan <TARGET_IP>
```
``-A`` → enables:

* OS detection

* Version detection

* NSE script scanning

* Traceroute

``-T4`` → faster scan

``-v`` → verbose

``-oA`` detailed-scan → saves results in multiple formats
