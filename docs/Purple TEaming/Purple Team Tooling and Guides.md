# Purple Team Tooling and Guides

# Table of Contents

- [Compiled Tools](#PurpleTeamToolingandGuides-CompiledTools)
- [Command and Control Frameworks](#PurpleTeamToolingandGuides-CommandandControlFrameworks)
  - [What does that mean?](#PurpleTeamToolingandGuides-Whatdoesthatmean?)
  - [How to borrow the Cobalt Strike license from Objective Based Penetration Test?](#PurpleTeamToolingandGuides-Howtoborrowthelicensefrom?)
- [Domains](#PurpleTeamToolingandGuides-Domains)
- [Reference](#PurpleTeamToolingandGuides-Reference)

# Compiled Tools

- Internally Compiled Tools: [Sarhaus](/display/STA/Sarhaus)
- Third-party Tools: <https://github.com/Flangvik/SharpCollection>

# Command and Control Frameworks

Here at CyberCX we are a **[Mythic](https://github.com/its-a-feature/Mythic)** shop 1st, and a **[Cobalt Strike](/display/STA/Cobalt+Strike)** 2nd. We freely available command and control frameworks in Purple Teams, we're not breaking out the top-shelf stuff for Purple Teams exercises. Also as always ***DO NOT*** use cracked versions of licensed software (i.e. **[Cobalt Strike](/display/STA/Cobalt+Strike)**).

| Capability | Easiest | Moderate | Hardest |
| --- | --- | --- | --- |
| Limited | **[Havoc](https://github.com/HavocFramework/Havoc)/[Loki](https://github.com/boku7/Loki)** |  |  |
| MVP | **[Sliver](https://github.com/BishopFox/sliver)** |  |  |
| Full featured | **[Cobalt Strike](/display/STA/Cobalt+Strike)** |  | **[Mythic](https://github.com/its-a-feature/Mythic)** |

Click here to expand...

Author Insight

- **[Havoc](https://github.com/HavocFramework/Havoc):** The framework is dirt easy to install but it is hobbist C2, the author uses the project as a pet project for their own learnings.
- **[Mythic](https://github.com/its-a-feature/Mythic):** Pretty dirt easy to setup, pretty decently featured out of the box. Modular is nice but can be a PITA as well.
  - imo: requires a minimum of HTTP C2 profile, apollo agent and scarecrow\_wrapper to be effective
- **[Sliver](https://github.com/BishopFox/sliver):** Unrated (need to assess this new GUI)
- **[Loki](https://github.com/boku7/Loki):** Easy to setup. Currently, (*as of 16/04/2025*) it pretty much is undetected against Defender for Endpoint)
- **[Empire](https://github.com/BC-SECURITY/Empire):** Unrated (<https://github.com/BC-SECURITY/Empire> NOT <https://github.com/EmpireProject/Empire>)
- **[PoshC2](https://github.com/nettitude/PoshC2):** Unrated
- ~~**[Covenant](https://github.com/cobbr/Covenant):** Dead in the sense that it hasn't been maintained/updated for years~~

If you have C2 that you would to promote in the service offering, reach out to [Matt Stiles](/display/~mstiles@cybercx.com).

The ask will be for you to put the C2 through it's paces in a basic environment (i.e. RastaLabs etc) and then perform a short presentation about your experience.

See [Purple Team: command and control litmus test guide](/display/STA/Purple+Team%3A+command+and+control+litmus+test+guide) for how to assess [Command and Control (C2)](/pages/viewpage.action?pageId=42435136) software,

Of course consultants have the freedom to utilise the [Command and Control (C2)](/pages/viewpage.action?pageId=42435136) framework of their preference.

However the expectation is that they then follow the written **[Mythic](https://github.com/its-a-feature/Mythic)** playbooks as closely as possible using the selected framework. After all the intent is to assess the customer's capability to prevent and detect TTPs.

## What does that mean?

Our test case playbooks are going to be written around **[Mythic](https://github.com/its-a-feature/Mythic)** (i.e. a playbook about how to generate and deploy a beacon).

However, if we are tasked by a customer to emulate a specific adversary and they favour **[Cobalt Strike](/display/STA/Cobalt+Strike)** as their infrastructure (see <https://attack.mitre.org/software/S0154/>), then we will borrow the licence from the [Objective Based Penetration Test](/display/STA/Objective+Based+Penetration+Test) service offering.

## How to borrow the **[Cobalt Strike](/display/STA/Cobalt+Strike)** license from [Objective Based Penetration Test](/display/STA/Objective+Based+Penetration+Test)?

Reach out to the service lead of [Objective Based Penetration Test](/display/STA/Objective+Based+Penetration+Test) (at the moment that is [Jorel Paddick](/display/~jpaddick@cybercx.com)).

# Domains

This is not a hard requirement:

- using IP addresses is an option, or
- using PowerShell to build the LNK file does not have length limitations.

*Typically*, we need **one (1)** short-length domain. A short-length domain is needed when performing the LNK file delivery of a beacon procedure.

# Reference

- [Adversary Simulation Existing Capability](/display/STA/Adversary+Simulation+Existing+Capability)