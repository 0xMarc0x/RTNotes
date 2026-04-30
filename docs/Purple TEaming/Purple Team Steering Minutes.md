# Purple Team Steering Minutes

# Table of Contents

- [Overview](#PurpleTeamSteeringMinutes-Overview)
  - [03 Mar 2026 & 05 Mar 2026](#PurpleTeamSteeringMinutes-&)

# Overview

Meetings minutes from the service steering meeting between [Anton Bach](/display/~abach@cybercx.com) , [Willem Mouton](/display/~wmouton@cybercx.com) , [Matt Stiles](/display/~mstiles@cybercx.com) .

## 03 Mar 2026 & 05 Mar 2026

| Item | Description | Owner/Assigned To |  |
| --- | --- | --- | --- |
| 1 | Operational issues   - Too "pentest-y" - consultants are defaulting to what they already know and not learning how adversaries are operating.   - ie consultants are running sharphound over a SSH proxy to get the AD information rather than using adfind etc, or   - consultants are opening a PowerShell terminal to create the SSH tunnel, simulating an adversary on the device, rather than setting up the SSH tunnel as a network service, or a .lnk file in a start-up directory for some form of automation - Too much focus on compromising the organisation rather then testing robust of preventive and detections encountered along the way   - snaffler over ssh is pinged, consultants are not doing another testcase with snaffer that seperates the LDAP requests from the SMB spidering - Planning is likely not happening in advance and are just shooting TTPs from the hip. |  |  |
| 2 | Revise the list of candidates to deliver the purple team exercise for delivery |  |  |
| 3 | Begin the **[State of the Hack](/display/STA/State+of+the+Hack)** monthly meeting   - rotating host - detection advice (we draft the presentation, teach out to MSS to provide detection insights) |  |  |
| 4 | Create Pre-engagement Runbook   - List of items that need to be discussed in customer calls (not using CCX names for named accounts, what the security stack looks like etc) - Rules of engagements - Demonstrating   Turn into agenda for kick off call to provide to wes | [Matt Stiles](/display/~mstiles@cybercx.com)  [Anton Bach](/display/~abach@cybercx.com) | 13 Mar 2026 - [Matt Stiles](/display/~mstiles@cybercx.com)  Checked with wes about what format he would like the agenda in.  Wes confirmed an template is best. |
| 5 | Updating the Purple Team proposal | [Willem Mouton](/display/~wmouton@cybercx.com) |  |
| 6 | Updating the Purple Team report   - Ensuring the styles align to the current CCX style guides - Review the structure of the report (identify optimisation, tweaks) - Expand the exercise summary to catch the details that will be included in the after action report - Integrated the **"SLAs and Metrics Customer Facing Writeup"** advice into the report (see [Matt Stiles](/display/~mstiles@cybercx.com) for details) | [Matt Stiles](/display/~mstiles@cybercx.com) | 23 Mar 2026 - [Matt Stiles](/display/~mstiles@cybercx.com)   - Drafted a new sample report which moved existing and introduced new elements - 01 Apr 2026 - [Anton Bach](/display/~abach@cybercx.com)  completed a new of the sample report structure |
| 7 | Education on how to write advice on how to beef up controls   - AI integration parse the TTPs to pull out strategic advice dot points for section 2.4 |  |  |
| 8 | Define criteria to be considered for purple team candidate entry   - SC-200 (**[Purple Team: Industry Training](/display/STA/Purple+Team%3A+Industry+Training)**) |  |  |
| 9 | After action report process that drops into an excel spreadsheet   - what the tech stack - was the SOC in-house or third-party vendor, and if so who | Hayden Davies |  |
| 10 | A test environment (Cheeky NZ) for a full-instrustmented XDR environment |  |  |
| 11 | Get access to RAW it reports - not just for point in time assessments but also for continuous learning for purple teamers. | [Willem Mouton](/display/~wmouton@cybercx.com) |  |
| 12 | Move report generation from twilight to ReportX. Ian Pieters to be consulted. | [Willem Mouton](/display/~wmouton@cybercx.com) | 20 Mar 2026 - [Matt Stiles](/display/~mstiles@cybercx.com)   - updated the purple team report template to be supported by the ReportX tool for QA submission. Purple Team reports can now be tracked through the QA pipeline. - TODO: implement a long term solution for red and purple team reports to distinguish these reports from blogposts. |
| 13 | C2 Deployment Plans into the CCX1 tenant   - Mythic - Loki | [Matt Stiles](/display/~mstiles@cybercx.com) |  |
| 14 | C2 Capability Project: Mythic |  |  |
| 15 | C2 Capability Project: Loki |  |  |
| 16 | Remon-like Platform for exercise breakglass   - PurpleOPS breakglass account |  |  |
| 17 | Maintenance and triage of PurpleOPS GitHub (Out of Band) |  |  |
| 18 | **Access to Detailed Threat Intelligence (TI) Reports**  Willem highlighted a significant operational gap where staff lack reliable access to deep-dive TI reports (such as detailed breakdowns from providers like Mandiant or CrowdStrike) required for effective emulation and learning. | [Willem Mouton](/display/~wmouton@cybercx.com) |  |
| 19 | **Purple Teaming Consulting Opportunities**  Willem identified a commercial service opportunity to assist large organisations (citing NBN and Westpac as examples) that have invested heavily in purple teaming tools but lack the in-house skills to optimise them. The proposal involves offering services to configure and tweak Attack IQ platforms for continuous monitoring and detection tuning. |  |  |
| 20 | **Attack Path Generation AI Assitant**  With the introduction of attack paths purple team reports, there is a need to be able to feed in the TTP testcases and have the AI generate diagrams using the CCX icons. |  |  |