### Bash Script to search for range of ip

```bash
for i in {2..50}; do ping -c1 -W1 10.0.5.$i &>/dev/null && echo "10.0.5.$i is up"; done
```
