<html><body>
<!--StartFragment--><html><head></head><body><h1>SUID and World-Writable File Hunting - Quick Reference</h1>
<h2>SUID Hunting Commands</h2>

Purpose | Command
-- | --
Find all SUID files | find / -perm -4000 -type f 2>/dev/null
SUID with specific name | find / -perm -4000 -type f -name 'name*' 2>/dev/null
Set SUID bit | sudo chmod u+s filename or sudo chmod 4755 filename
Remove SUID bit | sudo chmod u-s filename
Check file permissions | ls -l filename or stat filename

## World-Writable Hunting Commands

| Purpose | Command |
|---------|---------|
| Find in /etc | `find /etc -perm -2 -type f 2>/dev/null` |
| System-wide (clean) | `find / ! -path "/sys/*" ! -path "/proc/*" -perm -2 -type f 2>/dev/null` |
| Specific pattern | `find / -perm -2 -type f -name 'pattern*' 2>/dev/null` |
| Create world-writable | `sudo chmod 777 filename` |
| Fix permissions | `sudo chmod 644 filename` (rw-r--r--) |

## Permission Quick Reference

| Octal | Binary | Symbolic | Description |
|-------|--------|----------|-------------|
| 0 | 000 | --- | No permissions |
| 1 | 001 | --x | Execute only |
| 2 | 010 | -w- | Write only |
| 3 | 011 | -wx | Write and execute |
| 4 | 100 | r-- | Read only |
| 5 | 101 | r-x | Read and execute |
| 6 | 110 | rw- | Read and write |
| 7 | 111 | rwx | All permissions |
| 4000 | - | s in user x | SUID bit |
| 2000 | - | s in group x | SGID bit |
| 1000 | - | t in others x | Sticky bit |


</body></html><!--EndFragment-->
</body>
</html>