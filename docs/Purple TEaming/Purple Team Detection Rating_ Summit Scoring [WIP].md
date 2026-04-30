# Purple Team Detection Rating: Summit Scoring [WIP]

# Table of Contents

- [Introduction](#PurpleTeamDetectionRating:SummitScoring[WIP]-Introduction)
- [How does scoring work?](#PurpleTeamDetectionRating:SummitScoring[WIP]-Howdoesscoringwork?)
  - [Finding hidden exceptions](#PurpleTeamDetectionRating:SummitScoring[WIP]-Findinghiddenexceptions)
- [Implementation](#PurpleTeamDetectionRating:SummitScoring[WIP]-Implementation)
- [References](#PurpleTeamDetectionRating:SummitScoring[WIP]-References)

# Introduction

CyberCX Purple Team exercises currently not using the Pyramid of Pain scoping; instead we use a vibe-check style of a 0-5 difficulty band rating based on how hard it was for us to bypass the preventative and/or the detection capability.

The **[pyramid of pain](https://detect-respond.blogspot.com/2013/03/the-pyramid-of-pain.html)** scoring system (aka summit scoring) used by CyberCX is defined in the **[summitting the pyramid](https://center-for-threat-informed-defense.github.io/summiting-the-pyramid/overview/)** framework. The pyramid itself is a 6-tier model that attempts to quantify how much pain a blue team can cause an adversary based on the indicator(s) used in detection. Summit scoring is used to evaluate the detection of a given testcase, which includes the preventative measures that were implemented (i.e. an organisation had deployed CrowdStrike Falcon (CS), CS autonomously blocks our action).

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgx1UShcW3qOx2XR-CHbbtfyG_VWpwCgEcuziAsiiueSMDfKkTMsL_8MOn92vofA1v64Gj3CGSy6FFbRoZYIPAmWNEHKSkBp6DDA-AmFLRuAWPC9b6i1AZjQOujblyTiXyXmdm6r6tk4guX/s1600/Pyramid+of+Pain+v2.png)

**Example:**

Having a control that calculates the file hash of malicious files when they touch the disk can be evaded in a myriad of ways, such as loading the file into memory to execute directly or making code changes and recompiling so it's hash no longer matches known malware. Whereas when organisations are operating at the apex, they are detecting and responding to adversary behaviour, **NOT** against their tools; it should not matter if an adversary uses any one of the following tools, organisations should simply be able to detect handles being created to interact with the LSASS process:

- mimikatz.exe
- procdump.exe
- processexplorer.exe
- taskmgr.exe
- cmsvcs.dll
- createdump.exe

The 6-tiers of the pyramid are grouped into 3 categories (ephemeral, tools, behaviour) in the **[summitting the pyramid](https://center-for-threat-informed-defense.github.io/summiting-the-pyramid/overview/)** framework which are then mapped to a 5-tier model for evaluating the robustness of the indicator detection.

- The tools category makes a distinction between adversary-brought tools and living-off-the-land (LoTL).
- The behaviour category makes a distinction between a subset or superset of techniques (i.e. some of the LSASS dumping techniques or all of the LSASS dumping techniques)

| Tier Name | Description |
| --- | --- |
| **[Level 1: Ephemeral Values](https://center-for-threat-informed-defense.github.io/summiting-the-pyramid/levels/ephemeral/)** | This is can be thought of as the metadata; pivoting to a new host, using a different variant of a tool etc all changes the metadata. |
| **[Level 2: Core to Adversary-Brought Tool or Outside Boundary](https://center-for-threat-informed-defense.github.io/summiting-the-pyramid/levels/adversary_tool/)** | Tools that are brought by an adversary for an attack provide the adversary the flexibility to configure the tool and change the tool’s implementations to meet their specific needs. Malware and tools that might fall under these observables include ADFind, CobaltStrike, and others that the adversary can modify or configure to accomplish their goal. |
| **[Level 3: Core to Pre-Existing Tools or Inside Boundary](https://center-for-threat-informed-defense.github.io/summiting-the-pyramid/levels/preexisting_tool/)** | Pre-existing tools provide less flexibility to adversaries than tools that are brought by an adversary, as an adversary must behave and act with what is available to them through the tool. It is likely that analytics utilizing native tool observables will need to be combined with other observables at other levels or require further research into low-variance behaviors of abusing these tools through MITRE ATT&CK techniques. |
| **[Level 4: Core to Some Implementations of (Sub-)Technique](https://center-for-threat-informed-defense.github.io/summiting-the-pyramid/levels/implementations/)** | Analytics that are core to some implementations of a technique or sub-technique look at the behaviors an adversary will demonstrate during an attack. These behaviors are defined as low variance behaviors—those which cannot be avoided by the implementation. |
| **[Level 5: Core to Sub-Technique or Technique](https://center-for-threat-informed-defense.github.io/summiting-the-pyramid/levels/technique/)** | Some ATT&CK techniques produce artifacts that are the same across all implementations of that behavior. These artifacts are considered invariant behaviors, i.e., an essential part of any implementation of the behavior. |

![](981ddffa5b004192272d81b15dff310257a5002da415a04c5a28590a1d1dfc1b)

  

---

Without getting too far into the weeds; adversary-brought tools and living-off-the-land (LoTL) definitions change per organisation environment.

**Example:**

In organisationA we might that platform teams have copies of sysinternals tools in an internally accessible location, whereas in organisationB we do not find copies of the sysinternals tools, and therefore need to infiltrate our own copies.

In the former scenario, sysinternals is considered a LoTL and in the later it is consider an adversary-brought tool.

Expanding further on the behaviour distinction to help explain it better, below is a visual aid of capability abstraction created by SpectreOps for the **[T1543 - Create or Modify System Process: Windows Service](https://attack.mitre.org/techniques/T1543/003/)** technique; it shows how different tools go about creating a new service. The result of which shows that there are 2 variations in how new services are created, if organisations key their alerts off the `ROpenSCManager/RCreateService` variant indicator detection, and not the `BaseRegCreateKey` variant, then the organisation has only achieved a tier-4 detection capability for that testcase. Even if organisations are detecting both variants explicitly, they still have **ONLY** achieved a tier-4 detection capability, albeit a 100% tier-4 coverage, as if a new variant is defined, then they are at risk that their alert will not trigger because of how it was keyed until their detection engineering catchs up. Whereas, if the alert is keyed off on modifications to the `HKLM\SYSTEM\CurrentControlSet\Services` registry key, then they have achieved tier-5 detection *(ish)*. See the "How does scoring work?" section for why only ish.

![New Service Capability Abstraction - Created by SpecterOps](https://center-for-threat-informed-defense.github.io/summiting-the-pyramid/_images/new_service_capability_abstraction.png)

![Summiting Host-Based Model](https://center-for-threat-informed-defense.github.io/summiting-the-pyramid/_images/summitingmodel_hostbased_blank.png)

![Summiting Network Traffic Model](https://center-for-threat-informed-defense.github.io/summiting-the-pyramid/_images/summitingmodel_network_blank.png)

The robustness of the indicator detection is then graded in a 5-by-5 grid

- each row represents a tier of the observables,
- each column represents 2 things, Host-Based Event & Network Traffic Robustness (where the event data originates and how deep of the network traffic inspection is)

In a perfect world, organisations would want to achieve Kernel-mode (K) status for all host-based event testcases and Header visibility (H) status for all network-based event testcases; why well in the former, usually they are hardest to evade and represent the most robust events and fields in the framework, and in the later it means an organisation can detect threat actors regardless of encrypted communication.

# How does scoring work?

The score is determined by the lowest level that an analytic contains that could be evaded by an adversary and lead to a successful attack. Thus, the highest level (5) requires the adversary to make a costly change to their TTPs, whereas the lowest level (1) requires only quick and inexpensive changes. Organisations should be keying alerts based on multiple indicator detections, this chaining of observables is used to establish what is essentially a confidence rating in that the observed events collerate to an adversary, and not a series of benign activities.  

Below is an example of how the sumitting scoring system works. Everything begins with a Detection Decomposition Diagram (D3), we don't need to create these but we need to know that they exist - they are used to map all the possible observersations of a specific TTP to the events. Each observable is placed into the mapping table; which in this scenario gives us 3 possible scores (4A, 5U, 5K - 5K is the dream). The alert was triggered based off Windows EID 4698, meaning that the organisation has scored 4A, all the adversary need to do is use the at.exe executable and the detection is likely to be bypassed. 

| Detection Decomposition Diagram | D3 to Observables | Observables to Detection Robustness | Final score |
| --- | --- | --- | --- |
|  |  |  | Scheduled Tasks Robustness Score of 4A |

## Finding hidden exceptions

However, there are likely to be various benign software in an environment that also create services from time to time (i.e. chrome, Adobe etc); so next imagine that we've given a score of 4A for run 1 of a testcase; well we should perform a run 2 of the testcase, where we change the name of Schtasks.exe to chrome.exe to see if they have added an exception to their detection rule, and can be evaded by a simple filename - this could result in a summit scope of maybe 3A or 1A (depending on how fiesty we are that day).

# Implementation

**Fieldwork**

In [Setting up Purple OPS](/display/STA/Setting+up+Purple+OPS) the metadata section for each testcase will, when the alerted, have a dropdown list to select the indicator detection tier (i.e. it was a LoTL) and where the source of the observables (i.e. a user-mode event in the Windows Events log). Likewise, each testcase will have a stretch goal to define what "good enough" looks like for that specific testcase (i.e. maybe user-mode events of a LoTL is a perfect balance of time vs effort).

**Reporting**

Obviously the testcases will include their metadata in the report; but way in which the overall spread is communicated is yet to be determined.

TODO

Open task with the HOA to work this out.

# References

- <https://center-for-threat-informed-defense.github.io/summiting-the-pyramid/overview/>
- <https://detect-respond.blogspot.com/2013/03/the-pyramid-of-pain.html>