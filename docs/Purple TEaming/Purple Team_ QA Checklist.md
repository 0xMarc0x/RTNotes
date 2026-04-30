# Purple Team: QA Checklist

# Table of Contents

- [Overview](#PurpleTeam:QAChecklist-Overview)
- [Process](#PurpleTeam:QAChecklist-Process)
  - [Pre-QA Submission](#PurpleTeam:QAChecklist-Pre-QASubmission)
- [Peer Review](#PurpleTeam:QAChecklist-PeerReview)
- [Final Review](#PurpleTeam:QAChecklist-FinalReview)
- [Report Delivery](#PurpleTeam:QAChecklist-ReportDelivery)

# Overview

At each stage work interactively with the reviewer to clarify items rather than engage in report back-and-forth-rigmarole.

Leave Word comments for medium+ issues, but for minor things edit the report directly with tracked changes.

Use SharePoint versioning rather than offline reports over teams.

Purple team reports, much like STA reports are a 2-step process:

- a PR round, followed by
- a FR round.

# Process

## Pre-QA Submission

|  |
| --- |
| No cross-client name copy pastes |
| No green highlight |
| No ??? |
| Report is in [SharePoint](https://mxwservices.sharepoint.com/sites/AdversarySimulationGroup/purpleteam/Shared%20Documents/Forms/AllItems.aspx) under: CLIENTNAME > YEAR > ENGAGEMENT NAME (usually Purple Team Assessment) |
| "Entire report" dump ZIP is in SharePoint under Documents\\_DATA > PurpleOps > YYYY-MM CLIENT |
| Check that the distribution list tables (above executive summary) are completed |

# Peer Review

**Executive Summary**

- Describes a purple team and the goal of the assessment
- Details top security tools (network, endpoint etc.)
- Top 2-3 call outs described in non-highly-technical language
- Positive note (if applicable)

**Engagement Summary**

- Details the context, scope
- Overview table is populated, and scores align with TTP detail
- Similar or repeat TTPs are grouped together within the overview table
- Matches the order of Section 3 TTP
- Matches the risk ratings of Section 3 TTP
- Have sane priorities assigned

**Next Steps**

- Recommendations are targeted and match the failings in the exec sum
- Recommendations are ordered in urgency level

**Section 3**

- No `???`  exist
- No MITRE template text exists (only custom or T file data)
- Ratings are sane
- TTP ratings align with section 2.5 table
- Commands are populated
- Red and Blue observations are succinctly described
- Images are large enough to read, contain no credentials, are centered, with borders and captions
- Image captions have had numbering updated
- Cross references are valid and used if another TTP is referred to

**Other**

- Fieldwork has been uploaded to SharePoint
- PurpleOps zip archive has been placed in **`Documents\_DATA > PurpleOps > YYYY-MM CLIENT`**
- Spelling and Grammar check

**Additional Observations**

- Appendix B is populated with short-form descriptions of CRITICAL configuration issues found incidentally (e.g DA `Password1` or AD CS DA...)

# Final Review

< All of the above and... >

**Admin**

- Filename matches format: `[CLIENT LONG NAME] - Purple Team Assessment V1.0 [DDMMMYY].pdf`
- Ensure that PDF is encrypted when saving as PDF
- Is ultimately delivered via authenticated Liquid Files file send, with password sent via SMS to the client.

**Executive Summary**

- Flows well, and reads well to a non-technical reader
- Addresses the proposal

**Engagement Summary**

- Matches the proposal

**Other**

- Spelling and Grammar check
- Ensure the client contact info is correctly added

# Report Delivery

We send purple team reports using the standard [ReportX: Sending a Report Out of Band](/display/STA/ReportX%3A+Sending+a+Report+Out+of+Band) process.