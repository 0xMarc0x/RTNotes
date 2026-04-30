# State of the Hack

# Table of Contents

- [Overview](#StateoftheHack-Overview)
- [Reading](#StateoftheHack-Reading)
  - [Initial Access](#StateoftheHack-InitialAccess)
    - [AsyncRAT Ransomware Analysis](#StateoftheHack-AsyncRATRansomwareAnalysis)

# Overview

**What is this?**

This page is a catalogue of threat actor analysis, which are mandatory reading for our purple team exercise operators.

**Why mandatory reading?**

Ultimately, we want you to be staying up-to-date with what threat actors are doing, and how they are doing it. The why is because we don't want you to be focusing on procedures that you do in penetration tests if threat actors are not also doing said procedure.

More importantly, we want to focus on what threat actors to ensure we uplift our customers to detect threat actors not just penetration testers.

Example

Imagine you are conducting a penetration testing exercise and you want to perform some form of privilege escalation within the domain context, you might decide to use the following techniques:

- the Kerberoasting, and
- use MS-EFSR (PetitPotam)

In a purple team exercise, Kerberoasting would mimic current threat actors techniques (as there is evidence from the last 6 months), where as MS-EFSR abuse is not seen in the wild.

![](50580f96db98ca470775324aaca325ab4a3f2d254d8353f2d1d6cd7028fd21f0)

![](819e53d2dec5ef0e0402247f0bc8c5d49a70e0856b63ede1e83e2dadf776d6c8)

Does this mean we don't do MS-EFSR abuse in a purple team exercise? Absolutely we do it, MS-EFSR abuse as a technique falls into the baseline detection category - as in, we want to make sure the customer can ***at least*** detect this but we're going to be pushing past it.

# Reading

## Initial Access

### AsyncRAT Ransomware Analysis

Link: <https://cyble.com/blog/null-amsi-evading-security-to-deploy-asyncrat/>

**Synopsis**

The Threat Actor (a ransomware gang) use a LNK file to deliver malware, the LNK file contains a PowerShell cradle which downloads the decoy file (ensuring that the target's expectations are still met), and then to download and execute their beacon (in this instance it is ASyncRAT).