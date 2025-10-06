For this lab our goal is to extend upon last weeks lab of informed guessing attack against another target.  
Trying to acquire easy to guess usernames/passwords is often the first step in the exploitation stage.
This lab is different from brute-force attempts which can be very processor-intensive, take a very long time and may not yield results.  

**Scenario**
10.0.5.21 has a listing of bios that can in turn be used in information gathering.  If successful you can gain access to hidden resources and possibly a login or two.

## Part 1: NSLookup

Use nslookup to get the hostname from the shire DNS server <br>
```
nslookup 10.0.5.21 10.0.5.22
```
<img width="375" height="69" alt="image" src="https://github.com/user-attachments/assets/877ebf6f-b5e5-43dd-9325-fce59ea5b619" />

<br>

**Password Guessing** <br>
Running some quicker tests to try and uncover a few accounts that may be using easy-to-guess passwords may provide a simple initial foothold.  We will come back to other password-cracking techniques later in the exploit stage - as many of them are more beneficial once you have some access to the systems.

## Part 2: Hacking the Shire Staff <br>

Password-guessing tools use wordlists/dictionaries to test combinations of usernames and passwords. Many files are available to download but crawling websites is a useful way to gather words/usernames that may be uniquely associated with a particular organization.


### cewl <br>

CeWL (pronounced "cool") is a Ruby application in Kali Linux used for generating custom wordlists for password cracking or brute-force attacks. It works by spidering (crawling) a target website to a specified depth and extracting unique words, which are then compiled into a list.

The basic syntax is easy 
```
cewl [OPTIONS] <url>
``` 
| Option | Description | Example |
| :--- | :--- | :--- |
| `-w <file>` | Write output to a specified file. | `cewl -w list.txt` |
| `-d <x>` | Set depth of spidering. (Default: 2) | `cewl -d 3` |
| `-m <x>` | Set minimum word length. (Default: 3) | `cewl -m 5` |
| `-x <x>` | Set maximum word length. (Default: unset) | `cewl -x 10` |
| `-o` | Allow the spider to visit offsite (external) links. | `cewl -o` |
| `-e` | Include email addresses found on the site. | `cewl -e` |
| `-c` | Show the count for each word found. | `cewl -c` |
| `--meta` | Include metadata (e.g., from image/document files). | `cewl --meta` |
| `--auth_user`, `--auth_pass` | Specify credentials for basic or digest HTTP authentication. | `--auth_user user --auth_pass pass` |

<br>

The goal is to use cewl to create a custom wordlist for the shire bio pages of Frodo, Pippin, Bilbo and Samwise from [http://10.0.5.21/bios](). Make sure you crawl the full page as opposed to the shortened version!

spider all subsites:
```
cewl -d 1 http://10.0.5.21/bios -w bios_wordlist.txt
```

or to get individual results
```
cewl -http://10.0.5.21/bios/Frodo-w frodo_wordlist.txt
cewl -http://10.0.5.21/bios/Pippin -w pippin_wordlist.txt 
cewl -http://10.0.5.21/bios/Bilbo -w biblo_wordlist.txt 
cewl -http://10.0.5.21/bios/Samwise -w samwise_wordlist.txt 
```
