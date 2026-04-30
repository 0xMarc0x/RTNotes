# Purple Team: Pre-engagement Customer Meeting Agenda

# Table of Contents

- [Overview](#PurpleTeam:PreengagementCustomerMeetingAgenda-Overview)
- [Delivery Email Template](#PurpleTeam:PreengagementCustomerMeetingAgenda-DeliveryEmailTemplate)
- [Agenda](#PurpleTeam:PreengagementCustomerMeetingAgenda-Agenda)
  - [Overview of how we purple team](#PurpleTeam:PreengagementCustomerMeetingAgenda-Overviewofhowwepurpleteam)
  - [PurpleOps Platform Demo](#PurpleTeam:PreengagementCustomerMeetingAgenda-PurpleOpsPlatformDemo)
  - [Rules of Engagement](#PurpleTeam:PreengagementCustomerMeetingAgenda-RulesofEngagement)
  - [Communication](#PurpleTeam:PreengagementCustomerMeetingAgenda-Communication)
  - [Project Timeline](#PurpleTeam:PreengagementCustomerMeetingAgenda-ProjectTimeline)

# Overview

Print this page as a word document, and save it to the project's fieldwork folder. During the Pre-engagement meeting, fill in the sections as required.

# Delivery Email Template

This email is given to the delivery team (i.e. [Wes Archer](/display/~warcher@cybercx.com) ) for them to send when setting up the customer pre-engagement meeting.

|  | [File](${req.contextPath}/display/STA/Purple+Team%3A+Pre-engagement+Customer+Meeting+Agenda?sortBy=name&sortOrder=ascending) | [Modified](${req.contextPath}/display/STA/Purple+Team%3A+Pre-engagement+Customer+Meeting+Agenda?sortBy=date&sortOrder=descending) |
| --- | --- | --- |

No files shared here yet.

# Agenda

## Overview of how we purple team

Talking points:

- Breaking down each action of the attack path into testcases
- Testcases are mapped to the Mitre ATTACK Framework
- Not all testcases are expected to be prevented, and or generate an alert. 
  - First and foremost we're trying to help identify gaps in log ingestion, and then
  - Secondly, when a testcase is intended to be prevented, identify the gaps in preventive capability, or when a testcase is inteneded to be detected, identify the gaps in detection capability
- This means we will
- The testcases are loaded into the PurpleOPs platform, which is a tool we've developed to orchestrate and track the progression of exercises - we will be doing a platform demo next

## PurpleOps Platform Demo

## Rules of Engagement

| ID | Description | Notes |
| --- | --- | --- |
| 1 | Confirm exercise's direction:   - the scenarios (perform specific attack chains) - the objectives (attack specific infrastructure) - the tactics (perform any testcases within specific tactic verticals) |  |
| 2 | Assumed Breach Timelines |  |

## Communication

| ID | Description | Notes |
| --- | --- | --- |
| 1 | How do would you like CyberCX to perform the daily updates?  (i.e. Teams, Email, Slack) |  |
| 2 | Would you like an end of week or start of week stand-up meeting to discuss the exercise's progression |  |
| 3 | Would you perform a white-box or black-box experience?   - In a white-box exercise, we will mark all testcases visible prior to performing the testcase. This will allow all PurpleOps users to see what is happening in real-time. - In a black-box exercise, we will only mark a testcase visible after the blue team successfully identifies the activity. The black-box experience is only really appriorpate for when the blue team's threat hunting capabilities are also being assessed. |  |
| 4 | Who needs to be on-boarded into the PurpleOPs platform?  (i.e. dedicated blue team members, project lead as a specator) |  |

## Project Timeline

Talking point:

- We aim to have report ready for delivery for 5 business days from the last day of the exercise
- To achieve this timeline, we typically begin to finalise testcases in that last week of the exercise with the goal to have all testcases finalised by the last day of the exercise. Which includes:
  - We do not typically perform new complex testcases or begin new attack chains
  - We will finalise any outstanding attack chains in the final week, which does in includes performing final testcases associated with that attack chain
  - We can still replay previous testcases to validate new controls or detections
  - We will work with the blue team to gather any evidence for outstanding testcases