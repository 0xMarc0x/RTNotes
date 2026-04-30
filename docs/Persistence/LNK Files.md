# LNK Files

- [Overview](#LNKFiles-Overview)
- [Operational Security Considerations](#LNKFiles-OperationalSecurityConsiderations)
  - [Further Reading](#LNKFiles-FurtherReading)
- [LNK File Creation](#LNKFiles-LNKFileCreation)
  - [Using Windows GUI (260 characters)](#LNKFiles-UsingWindowsGUI(260characters))
  - [Using Windows API (1096 characters)](#LNKFiles-UsingWindowsAPI(1096characters))
  - [Bypassing Size Limitations By Injecting Data Into LNK Files](#LNKFiles-BypassingSizeLimitationsByInjectingDataIntoLNKFiles)
  - [LNK Creation Tools](#LNKFiles-LNKCreationTools)
    - [Public Tools](#LNKFiles-PublicTools)
    - [Internal Tools](#LNKFiles-InternalTools)
- [Persistence Techniques Using LNK Files](#LNKFiles-PersistenceTechniquesUsingLNKFiles)
  - [Dropping LNK Files To Start Up Folders](#LNKFiles-DroppingLNKFilesToStartUpFolders)
  - [Backdooring Existing LNK Files](#LNKFiles-BackdooringExistingLNKFiles)
  - [LNK Files With Keyboard Shortcuts](#LNKFiles-LNKFilesWithKeyboardShortcuts)
- [Forcing Authentication With LNK Files](#LNKFiles-ForcingAuthenticationWithLNKFiles)
  - [Further Reading](#LNKFiles-FurtherReading.1)
- [References](#LNKFiles-References)

# Overview

LNK files (or shortcuts) are a Windows file type that is a type of symbolic link to another file. LNK files can specify a target filename and command line arguments which allow them contain malicious commands when executed in combination with executables such as cmd.exe and powershell.exe. LNK files have been used by many APT groups.

Windows Link Files (i.e. shortcuts) can be created that execute arbitrary commands. This is typically achieved through creating a shortcut to cmd.exe or powershell.exe with arbitrary commands. However you could make a shortcut to any arbitrary executable as long as it is present on the target system. Also note that you can create links to Internet and network locations and these will be opened with the default handler (e.g. browser for http://, explorer for file:// etc)

Also note that while link files are traditionally a Windows technology, they are supported by WINE on Linux and in many cases file associations will be automatically created (i.e. opening a LNK file on Linux may trigger the payload in the default WINE environment).

# Operational Security Considerations

LNK files can include metadata from the system they were created on that could be attributed to you. This includes

- The target path of the file linked to that may include attributable identifiers (e.g. C:\Users\ZeroCool\Desktop\)
- The volume name and serial name of the drive where the link file was created
- The NetBIOS name and MAC address of the system where the link file was created

When creating LNK files manually ensure you are creating them in a throwaway virtual machine with no obvious indicators attributable to you. When creating LNK files with automated tools ensure you understand what metadata values are applied to the LNK file and if these are attributable to your system or to the tool.

Also use caution when using LNK files in two separate components or campaigns of an engagement. Even if the LNK metadata is not directly attributable to you, there may be metadata consistent between the two different LNK files. This may allow a Blue Team who has identified the first LNK as malicious, to then quickly identify the second LNK file as malicious (and attribute it to the same source).

## Further Reading

- [NVISO Labs - Tracking threat actors through .LNK files](https://blog.nviso.eu/2017/04/04/tracking-threat-actors-through-lnk-files/)
- [Magnet Forensic - Forensic Analyist of LNK Files](https://www.magnetforensics.com/computer-forensics/forensic-analysis-of-lnk-files/)
- [Forensics Wiki - LNK](https://www.forensicswiki.org/wiki/LNK)
- [Microsoft - [MS-SHLLINK]: Shell Link (.LNK) Binary File Format](https://msdn.microsoft.com/en-us/library/dd871305.aspx)
- [LECmd - Lnk Explorer Command Line Edition](https://github.com/EricZimmerman/LECmd/)

# LNK File Creation

## Using Windows GUI (260 characters)

The simplest way to create a LNK file is through the Windows GUI via Right Click -> New -> Shortcut

This method has a limitation in that the GUI will not let you create a command with a length longer than 260 characters.

## Using Windows API (1096 characters)

The 260 character limit on the command length can be overcome and increased to 1096 characters by pragmatically creating a LNK file with the Windows API using WScript or PowerShell.

Examples:

- [PowerShell Blogger - Create Shortcuts .lnk or .url Files With PowerShell](http://powershellblogger.com/2016/01/create-shortcuts-lnk-or-url-files-with-powershell/)
- [enigma0x3 - Create-LNK.ps1](https://gist.github.com/enigma0x3/167a213eee2e245986a5ca90bab76c6a)

## Bypassing Size Limitations By Injecting Data Into LNK Files

Some of the LNK metadata fields are allowed to have an unlimited arbitrary length which can be abused to store a payload of any size inside a LNK file. A variation of this technique has been used by COZY BEAR in the wild where additional payloads were appended to a LNK file. A smaller payload can then be placed in the normal LNK target command line that carves out and executes the larger payload.

Examples:

- [Felix Weyne - Booby Trap A Shortcut With A Backdoor](https://www.uperesia.com/booby-trapped-shortcut)
- [Bear’s election campaign – (1/4)](https://webcache.googleusercontent.com/search?q=cache:oTqDaHu16GcJ:https://penetrate.io/2016/11/11/cozy-bear-unique-drop-method/+&cd=1&hl=en&ct=clnk&gl=nz)
- [Vincent Yiu - The Stageless LNK](https://www.youtube.com/watch?v=7v21y21dleA)
- [Arno0x - Invoke-HideFileInLNK](https://github.com/Arno0x/PowerShellScripts/blob/master/Invoke-HideFileInLNK.ps1)

## LNK Creation Tools

### Public Tools

- [SharpLNKGen](https://github.com/jfmaes/SharpLNKGen-UI) (.NET)
- FireEye - [SharPersist](https://github.com/fireeye/SharPersist) (.NET)
- [LNKUp](https://github.com/Plazmaz/LNKUp) (Python)

### Internal Tools

- SWANKY KEA is an internal tool capable of generating standard LNK files and COZY BEAR style LNK files containing an injected payload. SWANKY KEA also includes capability to remove attributable metadata from LNK files.
- GUERRILLA RADIO can generate various stagers intended by be used with LNK files (e.g. mshta.exe one liners).

# Persistence Techniques Using LNK Files

## Dropping LNK Files To Start Up Folders

The easiest way to maintain persistence with LNK files is to drop them into a Windows startup folder such as:

- Single User: C:\Users\<username>\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup
- All Users: C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Startup

The LNK files will be executed automatically when the user logs into Windows.

## Backdooring Existing LNK Files

Backdooring existing LNK files on a user's desktop or on a network share allows you to piggyback off a pre-existing file. Typically this involves modifying high usage LNK files such as web browsers or email clients to launch the original program as well as a malicious payload. One downside to this approach is that it is dependent on a user opening a LNK file which may not happen on a reliable or regular schedule.

Examples:

- [Empire - Invoke BackdoorLNK.ps1](https://github.com/EmpireProject/Empire/blob/master/data/module_source/persistence/Invoke-BackdoorLNK.ps1)
- [Penetration Testing Lab -Persistence – Shortcut Modification](https://pentestlab.blog/2019/10/08/persistence-shortcut-modification/)

## LNK Files With Keyboard Shortcuts

LNK files can be configured with shortcuts (including simple shortcuts like <space>) that automatically launch the LNK file when the shortcut key is entered. This can be used to place a malicious LNK file in a location that is highly used such as the user's desktop and waiting for the user to hit the shortcut key.

LNK files with shortcuts don't appear to be able to be copied between systems (i.e. the shortcut key doesn't work once copied). This means that LNK files with shortcuts need to be created on the target system to work. Further research of this is required.

# Forcing Authentication With LNK Files

You can set the icon path on a LNK to a remote location via a UNC path which results in forced authentication from Explorer similar to the use of SCF files. This can be used to capture NetNTLM hashes or perform NTLM relay attacks. A LNK file with a remote icon can be planted on a network share and given a file name that ensures it is viewed and parsed by Explorer.

### Further Reading

- [MDSec - Farming for Red Teams: Harvesting NetNTLM](https://www.mdsec.co.uk/2021/02/farming-for-red-teams-harvesting-netntlm/)

# References

- [v3ded - Abusing LNK "Features" for Initial Access and Persistence](https://v3ded.github.io/redteam/abusing-lnk-features-for-initial-access-and-persistence)
- [Spotless - Phishing: OLE + LNK](https://confluence.cybercx.com.au/ired.team/offensive-security/initial-access/phishing-with-ms-office/phishing-ole-+-lnk)
- [MalwareBytes - New LNK attack tied to Higaisa APT discovered](https://blog.malwarebytes.com/threat-analysis/2020/06/higaisa/)
- [Red Team Tips - Click your shortcut and… you got pwned.](https://redteamer.tips/click-your-shortcut-and-you-got-pwned/)

```

```