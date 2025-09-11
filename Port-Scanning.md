### Quick TCP port check
```bash
bash -c "echo >/dev/tcp/10.0.5.21/80"
```
What this command is doing is using a special bash feature that can treat ``/dev/tcp/HOST/PORT`` as a TCP connection if bash was compiled with network support. so in this case the special file in bash is representing a TCP connection to the host ``10.0.5.21`` on port ``80``. This will try to open a TCP connection to 10.0.5.21 on port 80 and if it suceeds the echo will write an empty string to that TCP socket. 