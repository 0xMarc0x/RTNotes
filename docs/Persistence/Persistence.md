# Persistence

- [Overview](#Persistence-Overview)
- [Host Persistence](#Persistence-HostPersistence)
  - [Windows](#Persistence-Windows)
- [Active Directory Persistence](#Persistence-ActiveDirectoryPersistence)

# Overview

During an Adversary Simulation exercise it is useful to establish persistence mechanisms in the environment. Persistence mechanisms allow the Red Team to either maintain a presence on a system or regain a presence on a system following events such as a reboot or incident response by the Blue Team. Persistence is often established soon after initial access to the environment is achieved.

# Host Persistence

Persistence on an individual host can be established through a wide number of methods. These methods are usually divided into user level (only affects a single user) and system level (affects all users of the system). Often when code execution has been obtained via [phishing](https://wiki.roach.nz/Phishing) it is only possible to establish user level persistence until privilege escalation has been performed.

## Windows

- [DLL Hijacking](/display/STA/DLL+Hijacking)
- [Silver Tickets](/pages/viewpage.action?pageId=42435179)
- [LNK FIles](/display/STA/LNK+Files)
- [Outlook Homepages](/display/STA/Outlook+Homepages)
- [Registry](/display/STA/Registry+Persistence)
- [Scheduled Tasks](/display/STA/Windows+Scheduled+Tasks)
- [Security Support Provider (SSP) Packages](/display/STA/Security+Support+Provider+%28SSP%29+Packages)
- [Windows Password Filters](/display/STA/Windows+Password+Filters)

# Active Directory Persistence

- [Golden Tickets](/pages/viewpage.action?pageId=42435179)
- [Domain Trust Passwords](/pages/viewpage.action?pageId=42435179)
- [ADFS Impersonation via Forged SAML](/display/STA/ADFS+Impersonation+via+Forged+SAML)