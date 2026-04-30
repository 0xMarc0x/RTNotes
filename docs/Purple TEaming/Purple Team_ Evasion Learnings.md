# Purple Team: Evasion Learnings

- [General Opsec](#PurpleTeam:EvasionLearnings-GeneralOpsec)
  - [Sysmon](#PurpleTeam:EvasionLearnings-Sysmon)
- [EDRs](#PurpleTeam:EvasionLearnings-EDRs)
  - [Defender for Endpoint](#PurpleTeam:EvasionLearnings-DefenderforEndpoint)
  - [CylancePROTECT](#PurpleTeam:EvasionLearnings-CylancePROTECT)
- [UEBA](#PurpleTeam:EvasionLearnings-UEBA)
  - [Dark Trace](#PurpleTeam:EvasionLearnings-DarkTrace)
  - [Defender for Identity](#PurpleTeam:EvasionLearnings-DefenderforIdentity)

# General Opsec

- SOCKS Proxy'd hosts can leak their hostnames via DHCP / Impacket tools. i.e rename your `kali`
- If SOCKS proxying from a non-domain joined Windows machine then the local user account will attempt to authenticate to file shares first. This means that there will be several logs on domain machines with your 1337 hostname and username and will likely flag as anomalous.
- Don't test credentials against O365 for accounts that do not commonly log into the cloud from an unknown IP. If you have to then make the request from within the target on-prem environment (probably don't do it at all). If creds need to be confirmed one way that is quiet is to SOCKS proxy CME through to one server in the domain with one account at a time.
- It's commonly not detected when you run bloodhound/sharphound with the DCOnly flag (to those nay-sayers that claim "BloodHound is NOISY" I encourage you to setup a lab and try to detect it)
- Hardcoded LDAP queries are signatured by varying products, alter your BloodHounds and Rubeus's etc. to use even just a single character different queries

## Sysmon

Sysmon will commonly be configured to flag properties of executables. This includes things like File description and Original filename etc. (see below screenshot) so if you just change the name of these properties with something like  [RCEdit](https://github.com/electron/rcedit) you can successfully hide binaries as something else (e.g. Windows SSH as explorer.exe). Keep in mind if ATP/ Defender for Identity is in the environment and these binaries start making network connections that are abnormal then it'll probably get snapped. Think about what binaries make different kinds of network connections and use as appropriate:

![](f4d1567fcf80dfef2636520d9eb6fade6896f75fd29319cbee9ad76b7f9fd42e) ![](64b25a6f040cf5027e61743edaba314ea25fffb251c79ed1b9431aa6bb3a7445)

# EDRs

## Defender for Endpoint

Comments

- Granular rules e.g "renamed a binary and ran it within 5 min"

Common Misconfigurations

- ASR rules not configured
- Overly permissive whitelist paths

  ```
  reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Exclusions" /s
  reg query "HKLM\SOFTWARE\Microsoft\Windows Defender\Exclusions" /s
  ```

Bypasses

- LSASS dumping with Process Explorer is often not detected

## CylancePROTECT

LSASS

- Can be dumped with a modified version of Dumpert found at the following locations (as of 2022/06/06):

<https://bitbucket.cybercx.com.au/projects/STATOOLS/repos/dumpert-dj-ccx-remix/browse>

Killing the Process (as of 2022/06/06)

- Cylance can be killed by closing all process handles using process explorer or process hacker.
- Unloading the filter driver will finish the ability for Cylance to be able to detect anything on the endpoint. Note that both of these steps will modify/cripple runnning security processes and the machine will need to be rebooted to restore Cylance.

# UEBA

## Dark Trace

Comments

- Scary good lateral movement detections e.g anomalous DC login with a DA account from a new location
- Will catch BloodHound/ADRecon/Snaffler etc. instantly

## Defender for Identity

Comments

- Has a signature database for LDAP queries e.g it will alert on hardcoded SharpHound / ADRecon / Rubeus signatures
- You can successfully use RCEdit trick with Defender for Endpoint and Defender for Identity. However, if you do something silly with it like kerberoasting all accounts at once in the domain, they will communicate to each other and snap your binary.

Bypassess

- Kerberoasting single users are often not detected. Careful not to roast disabled users, bloodhound kerberoastable users will include both enabled and disabled accounts. The best way to do this is to harvest a few AD accounts and roast once from each one so not every ticket is requested for the same account. The following Cypher query can be used to extract active kerberoastable accounts from Bloodhound:

```
MATCH (n:User)WHERE n.hasspn=true AND n.enabled=TRUE RETURN n.name
```

- You can DCSync using a domain controller machine account hash (shadow credentials ♥) but traffic needs to be tunnelled from the same domain controller.  e.g. using RCEdit to modify Windows SSH to look like explorer.exe and running a SOCKS proxy for secretsdump will work just fine for this as of 2022/06/06.