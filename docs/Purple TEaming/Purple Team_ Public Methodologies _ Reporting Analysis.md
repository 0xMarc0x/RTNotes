# Purple Team: Public Methodologies / Reporting Analysis

# Table of Contents

- [Introduction](#PurpleTeam:PublicMethodologies/ReportingAnalysis-Introduction)
- [Research](#PurpleTeam:PublicMethodologies/ReportingAnalysis-Research)
  - [scythe.io](#PurpleTeam:PublicMethodologies/ReportingAnalysis-scythe.io)
  - [SANS](#PurpleTeam:PublicMethodologies/ReportingAnalysis-SANS)
  - [TIBER-EU](#PurpleTeam:PublicMethodologies/ReportingAnalysis-TIBER-EU)

# Introduction

**If you are on an INPT/red team and see a competitors purple team report please please get in touch xx**

TL;DR

- **(ACTIONED)** Every engagement is scenario based. CCX to investigate pros and cons of current approach (TTP shotgun) vs. scenario based
- Suggested engagements are 6 months long - our longest to date is 2 months - can the market swallow larger engagements?
- Provides three interesting approaches to scenario-based purple teams that might suit the needs of clients that want "true-to-red-team" catch and releasing vs. collaborative PoC'ing an attack chain that should be better investigated

We're always looking to improve our purple team capability, identifying ways to distinguish ourselves in market to ensure CyberCX is a Market Leader. This page captures our analysis of publicly available competitor material.

---

# Research

## [scythe.io](http://scythe.io)

**Last Evaluated:** Unknown

**Market:** US

**Size:** ~100 employees

**Sources:**

- <https://github.com/scythe-io/purple-team-exercise-framework>
- <https://raw.githubusercontent.com/scythe-io/purple-team-exercise-framework/master/PTEFv2.pdf>

**Purple Team Definition**

A Purple Team Exercise is a full knowledge information security assessment where attendees collaborate to attack, detect, and respond. Attack activity is exposed, explained, and shown to the attendees as it occurs while defenders also show how they detect and respond. Purple Team Exercises are "hands-on keyboard" exercises where attendees work together with an open discussion about each attack technique and defense expectation to test, measure, and improve people, process, and technology in real-time. Purple Team Exercises are Cyber Threat Intelligence led, emulations of Tactics, Techniques, and Procedures (TTPs) to identify and remediate gaps in the organization’s security posture.

**Goals**

Purple Team Exercises are triggered by the need to test, measure, and improve people, process and technology. Information security professionals from various teams (Blue Team, CTI, and Red Team) will learn and practice their dedicated functions while improving process, and technology. The end goal is increasing resilience to current threats by detecting and responding to attacks before impact. Purple Team Exercises will have specific goals which drive the planning process depending on the maturity level of the organization and current objectives. Purple Team Exercises may have one or more of these goals:

- Foster a collaborative culture within the security organization
- Test attack chains against a target organization
- Train the organization’s defenders (Blue Team)
- Test TTPs that have not been tested before in the organization
- Test the processes between security teams
- Preparation for a zero-knowledge Red Team Engagement
- Red Team reveal or replay after a zero-knowledge Red Team Engagement

**Roles**

- Project Manager
- Head of Security
- Cyber Threat Intelligence
- Red Team Manager
- Blue Team Manager
- DFIR Manager
- Red Team
- SOC (Blue Team)
- Hunt Team (Blue Team)
- Digital Forensics & Incident Response (DFIR)

**Planning**

A table with: "Procedure | Tactic | Technique | ATT&CK Mapping | Expected Observables | Expected Visibility"

**Approach**

![](a13b5bb13c526422a9d1d59d397bb657cf9f8ba2131e531816d6f6a4c1500bc1)

**Metrics**

- Data Sources
  - Logging events locally
  - Logging events centrally
- Detection
  - Alerts
  - Telemetry
  - Indicator of Compromise
  - General Behavior
  - Specific Behavior
- Response
  - Time to Detect
  - Time to Investigate
  - Time to Remediate

**Reporting**

![](372ea5933602fc15983547b8c503b4bb99a293dd34bfb196a5525ef1633c6390)

**Takeaways**

- Expectation of several parties from both sides
  - CCX do well to run the red side with a single consultant, needing additional roles is overblown for little benefit and greater cost
- Excruciatingly detailed planning stage with infrastructure setup, testcase plan, TI, testing of TTP on separate but similar systems etc.
  - Whilst all of that is valuable, there is enough downtime between TTP as blue team chase up evidence to work on this on-the-fly rather than bill days and days to preparation which is untenable for the length of engagements we run. Not to mention it is also a large commitment from the client's side.
- Live screensharing of red team at all times, and encourages in-person collaboration with the blue team
  - CCX could do a better job collaborating. Onsite is ideal but usually not desired nor possible from both CCX and the client. Screensharing full time is extreme. CCX could do a better job of bolstering the daily standups to better explain what was executed, how threat actors might use it, where events might arise from etc. Additionally, comms should be encouraged to be more adhoc. If on a remote purple team, make yourself available for calls from the blue team at any time for clarifications
- Follow a review chain of "is an alert raised > if not, how detected was it > if detected, how is the response > once responded, how is the recovery"
  - CCX already follow this chain, but ignore the latter half once the incidence response process is understood and proven. No need to e.g. prove auto-host isolation on every single testcase.
- More verbose response metrics
  - Time to detect could be better folded into CCX reports. Many clients have had hour late and in some cases, day late logs. Does this need to be a metric on every testcase or can it be a high level observation seeing as it's usually tied to the one tool e.g MDI or DarkTrace?
- Suggests DeTTECT (<https://github.com/rabobank-cdc/DeTTECT>) for scoring visibility
  - DeTTECT provides scoring matrices for prevention and detection but CCX seem to have a more robust, objective matrix
- Lessons learnt to be had with stakeholders while all is still fresh
  - CCX could do a better job of documenting high level observations without bogging down reporting. E.g. "it was noted tenable hasn't been scanning the X subnet", "MDI takes hours to feed through alerts". Even just a dot pointed single page in an appendix? Or do we go verbose as Harrison Mitchell has done in a client with a longer purple team job?
- Silo red and purple consultants so red tools aren't burnt, also work with the blue team to get them to focus on TTP, not tools
  - CCX balance this well already where we take the stance "yes you picked up the tool, but prove you can detect higher up in the pyramid of pain, tools can always be recompiled"
- "Start with an adhoc purple team, then as the value becomes apparent, more excersizes are planned and scheduled"
  - CCX take the same approach "go crazy on the first one" and clients then go "next we should try X, Y and Z". We're yet to have a client not mention they're keen for another engagement in the future.
- Pathetically curt reporting
  - We take the cake here, our reporting is 4x more verbose and useful.

**Conclusion**

- They suggest having a team of consultants, we use just the one, additional roles have no benefit but greater overhead
- They do more detailed planning, but this takes away from testing time and requires a large commitment from the client
- We could better collaborate than simply "blindly run TTPs"
- Our reporting and scoring matricies are leaps and bounds ahead
- We could better document high level observations e.g. "QRadar's ingestion pipeline drops events during busy periods of the day"

## SANS

**Last Evaluated:** Unknown

**Market:** US

**Size:** Unknown

**Sources:**

- <https://www.sans.org/posters/purple-concepts-bridging-the-gap/>

**Purple Team Definition**

A Purple Team is a collaboration of various information security skill sets. A Purple Team is a process where teams work together to test, measure and  improve defensive security posture (people, process, and technology) by emulating tactics, techniques, and procedures (TTPs) and adversary behaviors. Purple Teaming is the collaboration between Cyber Threat Intelligence (research and provide adversary behaviors, tactics, techniques, and procedures); Red Team, the team emulating adversary TTPs; and the Blue  Team, the defenders that include Security Operations Center (SOC), Threat  Hunting, Digital Forensics and Incident Response (DFIR), and/or Managed Security Service Providers (MSSP) or Managed Detection and Response.

**Takeaways**

- Purple teams are threat actors based
  - You're then silo'd to those tactics when threat actors are always changing their TTP, so it's not representative
- ~6 TTP per engagement
  - Tiny engagements that deliver no results other than "we can potentially detect this threat actor for their playbook from 2 years ago"
- Focus on tools
  - Provides no further insight up the "pyramid of pain"

**Conclusion**

- They suggest running engagements per threat actor, but TAs are always changing so this provides no assurance
- There is a heavy focus on tools rather than TTP and so the "pyramid of pain" is not traversed / analysed

## TIBER-EU

**Last Evaluated:** Unknown

**Market:** US

**Size:** Unknown

**Sources:**

- <https://www.ecb.europa.eu/pub/pdf/other/ecb.tiber_eu_purple_best_practices.20220809~0b677a75c7.en.pdf>

**Purple Team Definition**

Purple teaming (PT) is a form of collaborative activity that involves both the Red Team (RT) and the Blue Team (BT) in a TIBER-EU test and their corresponding offensive and defensive actions. Among other things, this can include insights into particular attack phases, detections, defensive actions and test reports. This increased collaboration helps to expand knowledge on the threat actors’ tactics, techniques and procedures (TTPs), prevent certain risks and to identify areas and actions that can be improved at people, process and technology level. It also helps to actively pinpoint weaknesses in protection and detection capabilities so that they can be addressed and incorporated in the remediation plan. Such collaborative PT may be undertaken in various ways, ranging from desktop discussions to full-scale testing exercises. PT is not intended to replace the red-teaming nature of a TIBER test, during which, to achieve realistic testing conditions, the test is kept confidential and the BT is unaware of the activities of the RT. Rather, it is intended as a collaborative activity in particular circumstances, to increase the learning experience of the test. In PT, the BT of the entity undergoing the test may be partially or fully aware of the ongoing test and possibly even cooperate with the RT during execution

**Roles**

- The TIBER Cyber Team
- The White Team
- The Threat Intelligence Provider
- The Red Team
- The Blue Team

**Approach**

![](b30138b2c00e290b1c64d2a97f776c5170c449061365de65089f4dc834279bea)

- **Catch-and-release**

“Catch-and-release” is a useful way of testing an entity’s defensive capabilities when there have been repeated detections by the BT during the final stage of a test. Because of such detection and consequent blocking of the accounts and tools involved, further progress in testing activities might not be possible without a significant change in TTPs. While different TTPs, such as choosing alternative routes into or through a network or different attack techniques, could be employed in the early stages of a test, this might not be feasible during the final stage. For example, if production systems have been successfully breached but exfiltration or modification of data is still outstanding, or when a route to the critical functions cannot be identified by the RT, a sudden change in TTPs might be counterproductive. In such situations, a catch-and-release approach might be carried out, enabling lessons to be learnt about very specific aspects of an attack that could not otherwise be achieved.

- **Collaborative proof-of-concept**

“Proof-of-concept” can be a very helpful activity to provide evidence of a weakness discovered during TIBER tests in situations where practical testing on the production systems by the RT alone is not feasible (e.g. because of being out of scope, unjustified high risk of impacting critical systems, etc.). In some settings, a proof-of- concept might require the explicit involvement of the BT to provide a particular part of infrastructure expertise or risk control, for example. A collaborative proof-of-concept offers a very detailed learning experience related to a particular attack step or vulnerability.

- **War game**

A war game is an activity in which RT and BT are fully aware of each other’s respective goal to capture the respective flags (RT) or to protect the entity’s critical assets and terminate the attackers’ access to the network (BT). As such, war games differ from the spirit of a normal TIBER test in the sense that the BT knows what the RT flags are. If a war game is performed, flags are usually placed in systems underpinning critical functions included in the test scope.

**Takeaways**

- Scenario-based - non-negotiable
  - There's pros and cons to our current main approach of "shotgun a bunch of Mitre TTP over the attack chain" vs. deeply analysing chains in practice. Something to further explore.
- Interesting approaches to scenario based Purple Teams: Catch and release, collaborative PoC and war game
  - Clients all have their own ways of how they want to run purple teams, perhaps we could fit these to a framework of these three ideas?
- 6 month long program
  - Provides a nice framework for large clients e.g. banks, but our longest purple team to date has only been two months

**Conclusion**