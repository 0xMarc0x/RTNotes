# DLL Hijacks - Non-Windows Microsoft Executables

- [Teams (Teams.exe)](#DLLHijacksNonWindowsMicrosoftExecutables-Teams(Teams.exe))
  - [Details](#DLLHijacksNonWindowsMicrosoftExecutables-Details)
  - [Abuse](#DLLHijacksNonWindowsMicrosoftExecutables-Abuse)
  - [Public Knowledge](#DLLHijacksNonWindowsMicrosoftExecutables-PublicKnowledge)

# Teams (Teams.exe)

## Details

```
Executable: Teams.exe
File Path: C:\Users\<user>\AppData\Local\Microsoft\Teams\current\
User: specific user
Architecture: x64
Operating Systems: Windows 10
Versions Tested: 1.3.0.15561
```

```
DLL: d3d11.dll
File Path: C:\Users\<user>\AppData\Local\Microsoft\Teams\current\d3d11.dll (doesn't exist by default)
Exports: D3D11CreateDevice
Triggers: D3D11CreateDevice (1x)
```

Teams appears to function normally even with a hijacked D3D11CreateDevice function that doesn't return a value. Potentially, Teams is falling back to use DirectX 9 rather than DirectX 11 but this doesn't seem to impact functionality.

## Abuse

1. Plant malicious d3d11.dll in C:\Users\<user>\AppData\Local\Microsoft\Teams\current\ directory.
2. Execute Teams.exe or wait for user to log in again (Teams automatically starts on user login by default).

## Public Knowledge

No - Although other similar hijacks for Teams are documented publicly