# Cobalt Strike

- [Overview](#CobaltStrike-Overview)
- [Operational Security Warnings](#CobaltStrike-OperationalSecurityWarnings)
  - [Unsafe Functionality](#CobaltStrike-UnsafeFunctionality)
    - [Always Unsafe](#CobaltStrike-AlwaysUnsafe)
    - [Mostly Unsafe](#CobaltStrike-MostlyUnsafe)
    - [EDR Unsafe](#CobaltStrike-EDRUnsafe)
  - [Restricting Access To Unsafe Functionality via OpSec Profiles](#CobaltStrike-RestrictingAccessToUnsafeFunctionalityviaOpSecProfiles)
    - [Public Profiles](#CobaltStrike-PublicProfiles)
    - [Internal Profiles](#CobaltStrike-InternalProfiles)
- [Safely Staging Cobalt Strike 101](#CobaltStrike-SafelyStagingCobaltStrike101)
- [Team Server Deployment](#CobaltStrike-TeamServerDeployment)
  - [Automated Deployment](#CobaltStrike-AutomatedDeployment)
  - [Standalone Deployment](#CobaltStrike-StandaloneDeployment)
- [Malleable C2 Profiles](#CobaltStrike-MalleableC2Profiles)
  - [Internal C2 Profiles](#CobaltStrike-InternalC2Profiles​)
  - [Public C2 Profiles](#CobaltStrike-PublicC2Profiles)
  - [References](#CobaltStrike-References)
- [DNS Beacon](#CobaltStrike-DNSBeacon)
  - [Setup](#CobaltStrike-Setup)
  - [Initial Staging & First Check In](#CobaltStrike-InitialStaging&FirstCheckIn)
  - [General Usage](#CobaltStrike-GeneralUsage)
  - [References](#CobaltStrike-References.1)

# Overview

[Cobalt Strike](https://www.cobaltstrike.com/) is a commercially available implant that CyberCX has access to.

Within STA, Cobalt Strike is used ~~by both our ASG team, and (where appropriate)~~ for Objective-Based pentests and some INPT engagements that are non-standard and have a tinge of Red to them.

Once you have a license key you can download Cobalt Strike [here](https://www.cobaltstrike.com/download).

**License Key Contacts:**

- ~~ASG Engagements: contact~~ ASG No longer uses Cobalt Strike, an alternative is used
- INPT/OBPT Engagements: contact the [Objective Based Penetration Test](/display/STA/Objective+Based+Penetration+Test) Service Lead

# Operational Security Warnings

Cobalt Strike is a relatively old product and has a very large amount of functionality built-in. However, the majority functionality in Cobalt Strike is **operationally unsafe** and **should not be used in real environments** unless you are really sure you know what you are doing. Cobalt Strike is still an effective tool, but it requires a certain level of knowledge and finesse to use safely and effectively. Before using Cobalt Strike in a real environment you should at a minimum read and become familiar with the [Beacon Command Behaviour Survey](https://www.cobaltstrike.com/help-opsec) to become familiar with the operational security impacts and behaviour of commands you want to run.

## Unsafe Functionality

### Always Unsafe

The following functionality should never be used in Cobalt Strike:

- All default artefact generators (EXE, DLL, HTA, Macro, etc) other than generating shellcode
- All built-in lateral movement functionality via WMI and PsExec
- All privilege escalation and UAC bypass functionality

### Mostly Unsafe

The following functionality should be avoided unless you are completely confident of safety in your particular scenario:

- Staged Beacon payloads should be avoided as both HTTP and DNS staging processes have publicly known flaws that compromise operational security
- Any commands that rely on PowerShell

### EDR Unsafe

Using Cobalt Strike in an environment with EDR safely requires a solid understanding of both how the specific EDR product works and how Cobalt Strike works under the hood. Typically, the presence of EDR will limit you to commands that use only use basic Win32 APIs and that execute inline as a Beacon Object File (BOF). At a minimum, you should look to avoid the following functionality:

- Any commands that rely on process injection or the fork&run/spawn&run approaches
- Any commands that spawn external processes

If you want to use EDR unsafe functionality with Cobalt Strike you will need to first either disable or bypass the EDR product.

## Restricting Access To Unsafe Functionality via OpSec Profiles

Cobalt Strike Aggressor scripts can be used create "OpSec Profiles" that restrict access to unsafe functionality. This is particularly useful when you encounter EDR and know that specific functionality is unsafe.

### Public Profiles

- [bluescreenofjeff - Opsec Aggressor Profiles](https://github.com/bluscreenofjeff/AggressorScripts/tree/master/OPSEC%20Profiles)

### Internal Profiles

- Legacy Insomnia profile for BitDefender ~~- talk to Alain Homewood~~

# Safely Staging Cobalt Strike 101

The first problem new users of Cobalt Strike typically encounter is "How do I safely stage Cobalt Strike on a system?". Often, this is the first time a consultant has needed to use an implant in an operational setting and it can be confusing and frustrating as all of the built-in payload generators are unsafe and generate stagers that are trivially detected by anti-virus. The answer to this problem is that you need to use a custom shellcode stager in combination with Cobalt Strike whenver you want to stage a Beacon. This process might look something like:

1. Export **stageless** shellcode from Cobalt Strike
2. Wrap this shellcode inside a custom shellcode stager (e.g. an MSBuild project)
3. Execute the custom shellcode stager on the target host
4. Get a Beacon back

The next question is "Where do I get a custom shellcode stager and which one should I use?". This is a more complex question and depends based on your personal preferences and specific environment you are in. You should talk to experienced consultants and ask them for their opinions as well as look through the [Adversary Simulation Existing Capability](/display/STA/Adversary+Simulation+Existing+Capability) page for a suitable tool.

# Team Server Deployment

Cobalt Strike requires the deployment of a "Team Server" before it can be used. This is the centralised server that implants call back to. Typically the Team Server is not deployed in a a directly Internet facing position and has one or more redirectors in front of it.

### **Automated Deployment**

A Team Server deployment will be included with the standard Adversary Simulation Group infrastructure when this is eventually ready for widespread usage.

### **Standalone Deployment**

For testing or special cases such as use on a drop box it is more appropriate to deploy a standalone instance of Team Server.

# Malleable C2 Profiles

Cobalt Strike supports modifying C2 and post-exploitation behaviour via malleable C2 profiles. In general, you should **always** operate Cobalt Strike with a basic malleable C2 profile as the default settings and configuration is unsafe.

## Internal C2 Profiles​

- TBA

## Public C2 Profiles

- [Raphael Mudge - Malleable-C2-Profiles](https://github.com/rsmudge/Malleable-C2-Profiles)
- [Joe Vest - Cobalt Strike Malleable C2 Design and Reference Guide](https://github.com/threatexpress/malleable-c2)
- [Forty North Security - C2concealer](https://github.com/FortyNorthSecurity/C2concealer)

## References

- [Cobalt Strike Support - Malleable C2](https://www.cobaltstrike.com/help-malleable-c2)
- [Joe Vest - A Deep Dive into Cobalt Strike Malleable C2](https://posts.specterops.io/a-deep-dive-into-cobalt-strike-malleable-c2-6660e33b0e0b)
- [Bluescreenofjeff - How to Write Malleable C2 Profiles for Cobalt Strike](https://bluescreenofjeff.com/2017-01-24-how-to-write-malleable-c2-profiles-for-cobalt-strike/)

# DNS Beacon

Cobalt Strike supports the use of DNS as C2 channel via TXT, A, and AAAA records. Both staged and stageless options exist for DNS Beacon but the staged option should never be used as it is easily fingerprintable.

## Setup

Setup of DNS listeners for Beacon is relatively simple:

1. Register a domain name
2. Point the NS records of the domain to the Team Server
3. Create a DNS listener with the above domain
4. Request a random sub-domain of the domain and verify the response is 0.0.0.0 (or whatever idle value is specified in your malleable C2 profile)

Other setup considerations:

- Consider changing the value of *dns\_stager\_subhost* in your malleable C2 profile as the default value of *.stage.123456.* is a known bad value that the Blue Team may be hunting for
- Systemd runs it's own DNS server that can stop you from starting a DNS listener. Kill it with *sudo service systemd-resolved stop*.

## Initial Staging & First Check In

When a DNS Beacon first connects it might look like the Beacon isn't working at all compared to a normal HTTP beacon. You first need to specify the tasking method for the DNS Beacon to use:

- mode dns - Receive tasking via A records
- mode dns-txt - Receive tasking via TXT records
- mode dns6 - Receive tasking via AAAA records

Then you need to instruct the Beacon to `checkin` and it should come alive. Remember that DNS Beacons never automatically check in for new tasks and you will need to manually initiate this action after each command.

Still having issues?

- Check the Team Server console logs
- Tcpdump port 53 on your Team Server and check what traffic is being received

## General Usage

DNS is very slow and patience is required to interest with DNS beacons. Also note that the DNS Beacons are typically much faster at downloading data than uploading data as uploads are limited by maximum size of the request able sub-domain. This means you should be careful when running any commands that require a large amount of data to be downloaded or that you expect to return a large result. Tasks like `powerpick` and `pth` require large cradles to be downloaded to the Beacon and can also have large outputs.

Before you run any command you expect to have large result you should run sleep 0 to change the Beacon to interactive mode. This will generate a large amount of DNS traffic but will allow tasks to complete much quicker. Once the command has been run the sleep interval should be changed back to a normal value.

Other tips:

- Always consider the likely output size of a command before you run it. If you make a mistake you could end up waiting hours or days for your Beacon to start responding again.
- Consider using DNS Beacons as a fallback option or last resort C2. DNS Beacons shouldn't be your main operational C2.
- Only implant a small number of hosts with DNS Beacons and use SMB Beacons to laterally move from there. DNS Beacons are noisy and you want to use them sparingly to avoid detection.

## References

- [Cobalt Strike Support - DNS Beacon](https://www.cobaltstrike.com/help-dns-beacon)
- [Cobalt Strike Blog - An unnecessary addiction to DNS communication](https://blog.cobaltstrike.com/2015/05/14/an-unnecessary-addiction-to-dns-communication/)
- [Cobalt Strike Blog - Hacking through a Straw (Pivoting over DNS)](https://blog.cobaltstrike.com/2013/07/09/hacking-through-a-straw-pivoting-over-dns/)
- [EDR Evasion using Cobalt Strike](https://whiteknightlabs.com/2023/05/23/unleashing-the-unseen-harnessing-the-power-of-cobalt-strike-profiles-for-edr-evasion/)