# Purple Team: Scoping

# Table of Contents

- [Overview](#PurpleTeam:Scoping-Overview)
- [Scoping Questionnaires](#PurpleTeam:Scoping-ScopingQuestionnaires)
- [Proposal Creation](#PurpleTeam:Scoping-ProposalCreation)
  - [Edge Case 1: Grapesoda](#PurpleTeam:Scoping-EdgeCase1:Grapesoda)
  - [Edge Case 2: ProposalX](#PurpleTeam:Scoping-EdgeCase2:ProposalX)
- [Day Rate](#PurpleTeam:Scoping-DayRate)

# Overview

This page outlines the Purple Team exercise scoping process here at CyberCX, the expectation is that Purple Team opportunities requests will be handled by Purple Team HOA (PtH) group members, or by a regular Purple Team operator assisted by a PtH member.

From a blue team perspective we tend to see one of the following approaches being the key thing that a customer wishes to test with their purple team. Sometimes customers wish to test multiple of these components, however if they are doing so that generally means you will want to add additional effort for each extra thing they are looking to test.

There are three (3) main flavours of Purple Team exercises:

- **Purple Team Lite:** This is often suited for smaller customers, or those with tighter budgets. Typically we will look to focus conducting the Top N TTPs for their industry sector *(see [Purple Team Lite](https://confluence.cybercx.com.au/display/STA/Purple+Team+Lite) page)*.
- **Objective-based Purple Team:** Suited for customers wanting to assess preventive controls, and detection capabilities in place to identify and respond to an adversary attempting to gain a key business asset.
- **Intel-led Purple Team:** A similar vein to CORIE assessments, this is suited for customers wanting to make sure they are mature enough to detect a specific threat actor group active targeting their industry.

Scenarios and specific tactics do not need to be agreed upon in the scoping call, we can also include time in the pre-engagement for a planning session workshop.

Purple Team exercises should ***always*** be scoped through a scoping workshop, the goal of which is to suss out the following, as it should inform the scale and complexity of the engagement:

1. **Testing Technology** - Where the customer wants to test their technical estate and see where it could be improved or uplifted (generally the most common thing that customers want to test). From the CyberCX SOC perspective this is also our preferred approach, because it lets us improve our outcomes for a customer without testing things which are inappropriate to a contract (like testing people). This is split below into two major categories:

- - **Configuration** - The customer is looking to test the configuration of their tooling. This generally involves looking at things like their defensive tools (EDR, SIEM, etc) for detection and response, but also the second order kinda security tooling (like network and identity tools) to see what they provide, what they block, etc.
  - **Coverage** - The customer is looking to understand what they are seeing and what they aren't. This comes up often if they customer has picked up a configuration from a previous team, or where they have semi-autonomous business units who do their own thing and the customer doesn't have visibility of what (for example) the cloud team are building these days.

1. **Testing People** - The customer is looking to test their people, and figure out how good they are. This can come in one of two forms depending on the intention of the customer (outlined below). Note that as a managed service provider this approach doesn't necessarily work very well for CyberCX as the SOC provider. This is because we use a group of people to deliver an outcome to a customer, so its not appropriate or practical to test our service this way.

- - **Option 1 (productive):** We would like to give our SOC team some 'live fire' experience. This tends to be a much better way of approaching things, as it becomes more of a learning exercise for their people against an antagonistic opponent but one who is sharing their work as they go so that the SOC can learn.
  - **Option 2 (unproductive):** We want to fire our SOC, so we would like some evidence they aren't doing a good job so we can use it against them. In this instance (aside from this being problematic), it is probably better to do this as a red team rather than a purple team.

1. **Testing Process** - the customer is looking to see how their processes and business responds to a live intrusion. This will often include an extra focus on what happens when the incident processes kick off, and what happens after that. Kinda like a tabletop exercise, except involving the purple team to make it a lot more realistic. Tends to be a concern for customers who are complex and messy, or those who have recently had a bad experience where things didn't work well during an incident or near miss.

# Scoping Questionnaires

Do NOT email the questionnaire directly to the customer, instead use it as a prompt and guide.

The scoping questionnaire has been uploaded to Customer Solutions Hub (CSH), and to be used to help guide the conversation with the customer:

[CyberCX Scoping - Purple Team Assessment.docx](https://mxwservices.sharepoint.com/:w:/r/sites/CustomerSolutionsHub/Shared%20Documents/3%20Practice%20Related%20Content/STA%20Practice/Scoping%20Questions%20and%20Guides/CyberCX%20Scoping%20-%20Purple%20Team%20Assessment.docx?d=wb4da802aab9c4538831b9eacc0c39b9e&csf=1&web=1&e=u8T89K)

Scoping questions:

- Purple Specific:
  - Top three concerns? (usually ransomware / exfiltration / privileged account misuse)
  - In-house SOC or managed? (client may need to arrange resourcing deal with managed SOC - depending on their existing support contract)
  - What coverage are they after? (13 days = limited, 18 days = solid baseline, 999999 days = test every variant of every TTP under the sun)
  - (You should get a vibe for this without asking direct) Is it a open-cards collaborative uplift or is it "we want to sack our SOC, sneak around and see what they catch"
  - Current maturity / tools? (if they don't have a SIEM, they're probably not ready for a Purple Team and might like an [Enterprise Resiliency Assessment](https://confluence.cybercx.com.au/display/STA/Endpoint+Resilience+Assessment) instead)
- Usual Qs
  - Timelines / deadlines?
  - What's their reason for the assessment? (compliance? base-lining? uplifting?)

# Proposal Creation

The proposal template can be found [here](https://mxwservices.sharepoint.com/sites/AdversarySimulationGroup/Shared%20Documents/Forms/AllItems.aspx).

## Edge Case 1: Grapesoda

Grapesoda exists for a specific edge case, if you do not know what that edge case then it's not suited for your needs

TL;DR

GrapeSoda: <https://apps.ccxsta.com/grapesoda/>

## Edge Case 2: ProposalX

Purple Team content exists within ProposalX *BUT* ProposalX is only meant to be used when a STA+ASG body of work is being proposed.

# Day Rate

Purple Teams are coverage-based rather than survey-based and as such are very flexible. Generally a base minimum purple team would be 10 days, with 15 being a solid baseline assessment.

$2500