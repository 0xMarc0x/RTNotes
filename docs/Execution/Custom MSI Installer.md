# Custom MSI Installer

Adversaries may abuse msiexec.exe to proxy execution of malicious payloads. Msiexec.exe is the command-line utility for the Windows Installer and is thus commonly associated with executing installation packages (.msi). Msiexec.exe is digitally signed by Microsoft. Adversaries may abuse msiexec.exe to launch local or network accessible MSI files. Msiexec.exe can also execute DLLs. Since it is signed and native on Windows systems, msiexec.exe can be used to bypass application control solutions that do not account for its potential abuse.

# FireEye methodology

<https://docs.microsoft.com/en-us/windows/win32/msi/orca-exe>  
<https://developer.microsoft.com/en-us/windows/downloads/windows-10-sdk/>  
<https://chromeenterprise.google/browser/download/#windows-tab>

Copyright material from FireEye training:

![](f22ff46ae64374ae778c0c1d62b3c19ad475fbd8fd6fe00fb461051838964036)

![](bb093f97dd75800ba7116a899714051207466714b00db73fbd84f6cd965136de)

![](c1d7da369a4bf98a2d6f560e82f4830dff2d8210778d9bec907befccd762baa0)

![](b03f60e96f1a977e4b8ae00f446cb14f5946917839298df296d587b38a02012d)

![](00915888b3ce129fd134adf6e15c1f7ba3ba1e6157dadf15d425d481f317924c)