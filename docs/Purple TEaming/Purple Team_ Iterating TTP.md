# Purple Team: Iterating TTP

Dropping `mimikatz` on disk and having it detected and removed does not mean the client is impervious to LSASS dumping.

When scoring and iterating at what level client's detection and prevention strategies fail, consider the "pyramid of pain" (the principal of it, don't get caught up in the minutia):

![](https://alln-extcloud-storage.cisco.com/Cisco_Blogs:gblogs/sites/50/Picture1.png)

Rather than document each variation of each test case, keep the following general principals in mind, but get creative and use that consultant brain of yours!:

Binary / CLI Evasion

- Rename bins to non-defaults e.g `mimidogz.exe`
- Alter file extensions `mimikatz.txt`
- Attempt CLI vs GUI execution
- Use less-signaturable flags e.g `procdump -ma lsass`  vs `procdump -ma 956`
- Re-order flags e.g `procdump 956 -ma`
- Introduce strange, but ignored chars e.g `mimi"d"ogz.exe`
- Alter binary metadata with e.g [RCEdit](https://github.com/electron/rcedit) (icons, copyright, etc.)
- Run from an AV-excluded folder
- Run from `powershell -v 2`
- Run as admin (occasionally AV/EDR excluded)
- Execute on fringe hosts e.g dev envs / Win 7 hosts
- PS1: Rename constants / methods
- EXE: Obfuscate using e.g ConfuserEx
- EXE: <SM list the stuff you do in VS when building stuff from source>

Network Evasion:

- SOCKS Proxy traffic through an EDR'd box
- Throttle scans / Use opsec flags e.g `-DCOnly`
- Roll source accounts / hosts
- Use non-standard ports
- Use differing but otherwise standard ports e.g SSH over TCP 443
- Use what's benign in an environment e.g if admins use PSExec, use PSExec