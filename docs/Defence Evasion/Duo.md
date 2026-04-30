# Duo

- [Overview](#Duo-Overview)
- [Duo Authentication for Windows Logon and RDP](#Duo-DuoAuthenticationforWindowsLogonandRDP)
  - [Bypass Method #1 - Non-Interactive Login](#Duo-BypassMethod#1-Non-InteractiveLogin)
  - [Bypass Method #2 - Prevent Access To Duo API & Enable Fail Open](#Duo-BypassMethod#2-PreventAccessToDuoAPI&EnableFailOpen)
  - [Bypass Method #3 - Unregister DLLs](#Duo-BypassMethod#3-UnregisterDLLs)

# Overview

Duo make a range of products that can be used to provide multi-factor authentication, facilitate single sign on and enforce security policies on endpoints. Typically "Duo" refers to the multi-factor authentication (MFA) product which can be used to add MFA support when authenticating via protocols that may not have built-in support for MFA (e.g.HTTP, ADFS, RDP, SSH etc). Duo is most well known for supporting MFA via push notifications but also supports a range of other MFA types including SMS messages, TOTP codes and U2F keys.

# Duo Authentication for Windows Logon and RDP

Duo can be used to add MFA to Windows logons using both the local console and via RDP. This is achieved by installing a Duo agent on the Windows system which communicates to the Duo API when a user logs in and displays a Duo MFA prompt. This integration is achieved by installing a Windows Credential Provider that is invoked when a logon occurs.

Further reading:

- [Duo Authentication for Windows Logon and RDP](https://duo.com/docs/rdp)
- [Duo Authentication for Windows Logon and RDP - FAQ](https://duo.com/docs/rdp-faq)
- [Duo Authentication for Windows Logon (RDP) - Active Directory Group Policy](https://duo.com/docs/winlogon-gpo)

## Bypass Method #1 - Non-Interactive Login

Duo can only be used to protect interactive graphical logons to Windows systems and does not protect non-interactive logons. It is possible to logon to a Windows system protected by Duo using non-interactive means such as SMB and WMI without triggering a MFA prompt. Non-interactive access to the system can then potentially be used to enable the fail open mode as described below.

## Bypass Method #2 - Prevent Access To Duo API & Enable Fail Open

Duo stores it's authentication settings under the following registry path that is only accessible by local administrators: HKLM\Software\Duo Security\DuoCredProv

If you have local administrator box to a system with Duo then you can freely change the configuration stored in the registry. Notably this can be used to configure Duo to talk to a non-existent API endpoint and enable the fail open mode to allow single factor logons when the API is unreachable. This can be achieved via:

1. Setting the HKLM\Software\Duo Security\DuoCredProv\HOST value to a non-resolvable host
2. Setting the HKLM\Software\Duo Security\DuoCredProv\FAILOPEN value to 1

With this reconfiguration it will now be possible to logon to the system using either the local console or RDP with single factor credentials only. Once access has been achieved these settings should be reverted to their original values to re-enable MFA for legitimate users.

Warnings:

- If Group Policy (or another control) is set to update or enforce the Duo registry settings this may regularly overwrite your settings
- Legitimate users will not be presented with MFA prompts while Duo is disabled and may become suspicious
- Duo may upload logs of fail open logons when it is next able to connect to the API

## Bypass Method #3 - Unregister DLLs

This method is untested on live engagements, if you use it then please update these section with further documentation and field results.

```
Temporarily disable Duo authentication on a Windows host. Nice for when you need a temporary RDP session: 
regsvr32 /s /u "C:\Program Files\Duo Security\WindowsLogon\DuoCredProv.dll"
regsvr32 /s /u "C:\Program Files\Duo Security\WindowsLogon\DuoCredFilter.dll"
```

Source: [Matterpreter Twitter](https://twitter.com/matterpreter/status/1118641148254273536)