# Purple Teaming

# Table of Contents

- [Overview](#PurpleTeaming-Overview)
- [Important Things To Know](#PurpleTeaming-ImportantThingsToKnow)
- [Directory](#PurpleTeaming-Directory)
- [Quick Links](#PurpleTeaming-QuickLinks)

# Overview

Adversary emulation is an activity that involves emulating how an adversary operates. The ultimate goal, of course, is to improve the resiliency of our customers against these adversarial techniques. Both red and purple teaming can be considered as adversarial emulation, this section of the STA confluence contains how purple teaming is conducted at CyberCX. The adversary techniques are described using the **[Mitre Attack Framework](/display/PV/Mitre+Attack+Framework)**, which defines Tactics, Techniques, & Procedures (TTPs) as a common language between the red team and the blue team. This shared common language is important to have, because a purple team is a joint exercise where the CyberCX's STA experts work alongside the customer's blue team to perform testcase that aim to assess and identify gaps in the organisation's preventive and reactive measures.

| Red Team | Purple Team |
| --- | --- |
| A red team involves emulation of a realistic threat actor using TTPS | A purple team involves emulation of a realistic threat actor using TTPs |
| interaction wth the blue team is limited (red vs blue) | interaction with the bleu team is maximised (collaboration) |
| assesses how well the blue team prevens, detects and responds | improves how well the blue team prevents, detects and responds |

![](bd905e6cd1271c94d873b462552bd63f1d883819c8e4cd5e82bd5ffaff09faeb)

# Important Things To Know

- We are **NOT** an [atomic red house](https://github.com/redcanaryco/atomic-red-team)
- [Purple Team Assessment Service Catalogue Page](https://confluence.cybercx.com.au/display/STA/Purple+Team)
- <https://github.com/CyberCX-STA/PurpleOps>
- [Setting up Purple OPS](/display/STA/Setting+up+Purple+OPS)
- <https://bitbucket.cybercx.com.au/projects/PTPRIV/repos/purple_campaign/browse>

# Directory

- [Purple Team: Evasion Learnings](/display/STA/Purple+Team%3A+Evasion+Learnings)
- [Purple Team: Methodology](/display/STA/Purple+Team%3A+Methodology)
  - [Setting up Purple OPS](/display/STA/Setting+up+Purple+OPS)
    - [Purple OPs: Internal Bugs & Features Tracker](/pages/viewpage.action?pageId=201883783)
  - [Purple Team: How to write a PurpleOps Test Case style guide [WIP]](/pages/viewpage.action?pageId=625444818)
  - [Purple Team: Iterating TTP](/display/STA/Purple+Team%3A+Iterating+TTP)
  - [Purple Team: Philosophy](/display/STA/Purple+Team%3A+Philosophy)
  - [Purple Team: Public Methodologies / Reporting Analysis](/pages/viewpage.action?pageId=225411486)
  - [Purple Team: Scoring / "Risk Ratings"](/pages/viewpage.action?pageId=174097064)
  - [Purple Team Detection Rating: Summit Scoring [WIP]](/pages/viewpage.action?pageId=700945968)
  - [Purple Team Lite](/display/STA/Purple+Team+Lite)
  - [Using Purple Ops](/display/STA/Using+Purple+Ops)
    - [Giving Access](/display/STA/Giving+Access)
    - [Troubleshooting](/display/STA/Troubleshooting)
  - [How to push code changes to Purple OPS build pipeline](/display/STA/How+to+push+code+changes+to+Purple+OPS+build+pipeline)
- [Purple Team: QA Checklist](/display/STA/Purple+Team%3A+QA+Checklist)
  - [Purple Team: QA Process](/display/STA/Purple+Team%3A+QA+Process)
- [Purple Team: Scoping](/display/STA/Purple+Team%3A+Scoping)
- [Purple Team: Service Plan](/display/STA/Purple+Team%3A+Service+Plan)
  - [Purple Team: Going Public](/display/STA/Purple+Team%3A+Going+Public)
  - [Purple Team: Industry Training](/display/STA/Purple+Team%3A+Industry+Training)
  - [Purple Team: Internal Training](/display/STA/Purple+Team%3A+Internal+Training)
- [Purple Team Compendium](/display/STA/Purple+Team+Compendium)
  - [State of the Hack](/display/STA/State+of+the+Hack)
  - [Purple Team Tooling and Guides](/display/STA/Purple+Team+Tooling+and+Guides)
    - [ApolloGate](/display/STA/ApolloGate)
    - [Purple Team: command and control litmus test guide](/display/STA/Purple+Team%3A+command+and+control+litmus+test+guide)
    - [Purple Team: Setting up Twilight](/display/STA/Purple+Team%3A+Setting+up+Twilight)
    - [Setting up detection lab](/display/STA/Setting+up+detection+lab)
  - [First Time Setup: Attacking Platform](/display/STA/First+Time+Setup%3A+Attacking+Platform)
  - [Microsoft Sentinel Guides](/display/STA/Microsoft+Sentinel+Guides)
  - [Purple Team: Pre-engagement Checklist](/display/STA/Purple+Team%3A+Pre-engagement+Checklist)
  - [Purple Team: Pre-engagement Customer Meeting Agenda](/display/STA/Purple+Team%3A+Pre-engagement+Customer+Meeting+Agenda)
- [Purple Team Steering Minutes](/display/STA/Purple+Team+Steering+Minutes)

# Quick Links

- Mitre ATT&CK TTP: <https://attack.mitre.org/techniques/enterprise/>
- Mitre ATT&CK Navigator: <https://mitre-attack.github.io/attack-navigator/>
- Mitre Defend: <https://d3fend.mitre.org/>
- Pyramid of Pain: <https://detect-respond.blogspot.com/2013/03/the-pyramid-of-pain.html>
- Summiting the Pyramid: <https://center-for-threat-informed-defense.github.io/summiting-the-pyramid/overview/>

Resources

### SANS "Purple Concepts - Bridging the Gap"

![](e11a066fecbd655dc4a42e3449ff15d091bb823dfc6082c8798b389d26579870)