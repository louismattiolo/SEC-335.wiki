A known issue on Kali Rolling 2024/2025 is that Weevely is outdated and incompatible with new Python Versions. Here is a fix to that.


## Problem 
The reason that Weevely fails is that it uses an outdated module from Python 3.13 `telnetlib` newer versions of Kali run Python 3.13. 


## The Solution

To fix this without breaking the system-wide Python installation, we must migrate Weevely to a dedicated directory (/opt), run it in a Virtual Environment (venv), and patch the missing library. 

**Why do we need this?** Kali Linux uses a system-wide Python installation to run critical OS tools (like apt, nmap, metasploit). If we force-install old or conflicting libraries into the global Python environment using pip, we risk breaking the operating system.


### Step 1: Environment Setup <br>

1. Create Directory
```bash
sudo mkdir -p /opt/weevely
```
> In Linux, /opt is a directory in the root filesystem hierarchy used for installing optional application software packages. The name "opt" is short for "optional."

2. Change ownership to the current user
```bash
sudo chown $USER:$USER /opt/weevely
```

3. Copy the Weevely source code from the system folder
```bash
cp -r /usr/share/weevely /opt/weevely/weevely-src

```

### Step 2: Virtual Environment Setup <br>
`venv` A Virtual Environment (venv) creates a self-contained directory tree. It has its own bin and lib folders. When active, it modifies the `$PATH` variable so that executing python runs the isolated version, not the system version.


```cd /opt/weevely```
<br>
1. Create the environment named '.venv' (The dot makes it a hidden directory)
```bash
python3 -m venv .venv
```

2. Activate the environment <br>
```bash
source .venv/bin/activate
```
> This shell session will now look inside .venv/lib/ for packages instead of /usr/lib/


### Step 3. Install dependency's <br>
With the environment active (look for (.venv) in your prompt), we can safely install the missing libraries.

1. Install
```bash
pip install mako pyyaml PySocks python-dateutil telnetlib3 setuptools prettytable
```

### Step 4. Patching Weevely <br>

Weevely's source code specifically requests import telnetlib.To get around this we can create a file named telnetlib.py inside our environment. 
When Weevely asks for telnetlib, Python finds our file, which secretly hands it telnetlib3.

1. This creates a file that acts as a bridge between the old code and the new library
```bash
echo "import telnetlib3 as telnetlib" > .venv/lib/python3.13/site-packages/telnetlib.py
```

### Step 5. Launcher Script <br>

**To make the tool usable without manually activating the environment every time, we create a Bash script in the system path.**

2. Create script  
```
sudo nano /usr/local/bin/weevely-fixed
```
```
#!/bin/bash
source /opt/weevely/.venv/bin/activate
python -W ignore /opt/weevely/weevely-src/weevely.py "$@"
```
> The '-W ignore' flag suppresses the "invalid escape sequence" warnings

3. Make executable
```bash 
sudo chmod +x /usr/local/bin/weevely-fixed
```

_**You should now be able to launch weevely anywhere with the new `weevely-fixed` executable**_

<img width="636" height="182" alt="image" src="https://github.com/user-attachments/assets/76599ca5-2ea1-49f4-9b28-38e60a0cd718" />

 








