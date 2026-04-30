# Purple Team: How to write a PurpleOps Test Case style guide [WIP]

TL;DR - OATR

Generally speaking Purple Team test cases are fairly flexible, but section(s) listed below are where we need to be quite intentional with:

- The ***OBJECTIVE***, state the *WHAT* of the test case (e.g. the goal), and the *WHY*.
- The ***ACTION***, the objective section is hand-wavey, the action is step-by-step on how to achieve the test case objective,
- The ***TOOLS***, time is short - remove the guess work for everyone involved,
- The ***PRIORITY***, whether the customer should focus on implementing a ***preventive*** control or ***detection*** capability first. And in the case of detection capability, what level of detection engineering should be achieved.

# Table of Contents

- [Overview](#PurpleTeam:HowtowriteaPurpleOpsTestCasestyleguide[WIP]-Overview)
- [Examples](#PurpleTeam:HowtowriteaPurpleOpsTestCasestyleguide[WIP]-Examples)
  - [Great](#PurpleTeam:HowtowriteaPurpleOpsTestCasestyleguide[WIP]-Great)
  - [Not Great](#PurpleTeam:HowtowriteaPurpleOpsTestCasestyleguide[WIP]-NotGreat)
- [Precanned Campaign](#PurpleTeam:HowtowriteaPurpleOpsTestCasestyleguide[WIP]-PrecannedCampaign)

# Overview

The ***primary*** intent of each test case is for it to be written for the Blue Team, as the objective section is inserted directly into the final report (by Twilight). By explaining the WHY in the objective, we can facilitate the **red→blue** knowledge transfer - we can not assume that the Blue Team is aware of every motivation by each test case. A ***secondary*** intent is for the objective bring those new the Red Team operator role up running as quickly as possible on why they *might* possibly perform a given test case.

---

# Examples

## Great

A great test case explains the what and the why of an objective, and how it is achieved. 

```
{
"assessmentid": "663d9ff23c2eff5084ef473f",
"name": "Enumerate Domain Controllers via nltest.exe",
"objective": "This test case assess a living-off-the-land (LoTL) approach for enumeration using a native and sometimes overlooked windows utility.\r\nSpecifically this assess preventive and detection controls which could identify when an adversary's use of `nltest.exe` (a legitimate in-built Windows command-line utility) to locate the Domain Controllers (DC).\r\n\r\nIt is uncommon for a legitimate users to use the `nltest.exe` utility, as most users more commonly rely on the Windows internal APIs to handle the network resolution. A common requirement for many adversary-brought tools is for either the hostname or IP address of a DC to be specified so that the tool is aware of a system that can handle and process any authentication and authorisation steps needed. nltest.exe is one of the methods an adversary may use to achieve this when they are operating from a non-domain joined system, and therefore are unable to rely on the system Windows internal APIs as a legitimate user for their reconnaissance.\r\n",
"actions": "nltest /dclist:[FQDN]",
"rednotes": "",
"bluenotes": "",
"uuid": "",
"mitreid": "T1018",
"tactic": "Discovery",
"state": "Pending",
"prevented": "",
"preventedrating": "",
"alerted": false,
"alertseverity": "",
"logged": false,
"detectionrating": "",
"priority": "",
"priorityurgency": "",
"visible": false,
"outcome": "",
"id": "663da1b43c2eff5084ef47ea",
"detecttime": "None",
"modifytime": "2024-05-10 04:25:58",
"starttime": "None",
"endtime": "None",
"tags": [],
"sources": [],
"targets": [],
"tools": [
"Native Windows Tooling|"
],
"controls": [],
"redfiles": [],
"bluefiles": []
},
```

## Not Great

Saying "run tool X" does not transfer the knowledge to the Blue Team on why an adversary would use `nltest.exe` to begin with. The lack of a preset priority values means that each consultant would need to set a value each ***and*** every project.

```
    {
        "assessmentid": "663d9ff23c2eff5084ef473f",
        "name": "Enumerate Domain Controllers via nltest.exe",
        "objective": "Identify existing domain controllers using the in-built tool `nltest.exe`.",
        "actions": "nltest /dclist:",
        "rednotes": "",
        "bluenotes": "",
        "uuid": "",
        "mitreid": "T1018",
        "tactic": "Discovery",
        "state": "Pending",
        "prevented": "",
        "preventedrating": "",
        "alerted": false,
        "alertseverity": "",
        "logged": false,
        "detectionrating": "",
        "priority": "log",
        "priorityurgency": "",
        "visible": false,
        "outcome": "",
        "id": "663da1b43c2eff5084ef47ea",
        "detecttime": "None",
        "modifytime": "2024-05-10 04:25:58",
        "starttime": "None",
        "endtime": "None",
        "tags": [],
        "sources": [],
        "targets": [],
        "tools": [
            "Native Windows Tooling|"
        ],
        "controls": [],
        "redfiles": [],
        "bluefiles": []
    },
```

---

# Precanned Campaign

Read the README.md

The precanned campaign containing a collection of already developed test cases can be found here: <https://bitbucket.cybercx.com.au/projects/PTPRIV/repos/purple_campaign/browse>