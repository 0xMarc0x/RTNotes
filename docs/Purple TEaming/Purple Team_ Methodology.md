# Purple Team: Methodology

Table of Contents

- [First Timers](#PurpleTeam:Methodology-FirstTimers)
- [Kickoff](#PurpleTeam:Methodology-Kickoff)
- [Requirements](#PurpleTeam:Methodology-Requirements)
- [Fieldwork](#PurpleTeam:Methodology-Fieldwork)
- [Reporting](#PurpleTeam:Methodology-Reporting)
- [Closeout](#PurpleTeam:Methodology-Closeout)
- [In the Event that they use CyberCX's SOC](#PurpleTeam:Methodology-IntheEventthattheyuseCyberCX'sSOC)

# First Timers

- Ensure you have access to [Twilight](https://bitbucket.cybercx.com.au/projects/PTSKUNK/repos/twlight/browse) (highly access restricted - not for greater STA)
- Ensure you have access to [The Purple Team document repository](https://mxwservices.sharepoint.com/sites/AdversarySimulationGroup/purpleteam/Shared%20Documents/Forms/AllItems.aspx) (highly access restricted - note that this document repo is for **customer** docs only, so only request access if you specifically need it. If you need templates or other generic docs, they aint there)
- Aquaint yourself with VECTR/PurpleOps
- Review a full Purple Team report to see what you're getting into
- L33t hacks are great, but APTs are shockingly dumb. Doing crazy nation state stuff to stroke your ego brings no value to a client when they can't even detect whether a new local admin is created. For each TTP, we work our way up until the point they can't detect us. See: [Purple Team: Iterating TTP](/display/STA/Purple+Team%3A+Iterating+TTP)

[![](ca88d66babd27b2ac564f3c93043c987b92a8984d50e89eb3a92059d803e256b)](https://mxwservices.sharepoint.com/:p:/r/sites/CCXRDProjects/Shared%20Documents/How%20is%20Purple%20Team%20Formed.pptx?d=wba0cb83db58f4f3b80e10cf684269ccd&csf=1&web=1&e=xAzbqI)

[How is Purple Team Formed.pptx](https://mxwservices.sharepoint.com/:p:/r/sites/CCXRDProjects/Shared%20Documents/How%20is%20Purple%20Team%20Formed.pptx?d=wba0cb83db58f4f3b80e10cf684269ccd&csf=1&web=1&e=fvC2HE)

# Kickoff

Pre-read the proposal and ensure by the end of it and the kickoff you're across:

- What threat they are attempting to emulate (a specific APT? a threat type e.g ransomware? etc.)
- Whether they've requested a separate threat intel piece and if so, that you have a copy
- Whether this is a sneaky blue team to see how sharp the red team are, or whether it's more of a collaborative piece (some PTs are "SecOps audits", but most are "collaborative SecOps uplifting" gigs)
- Whether there are any specific TTP/tactics they're interested in (e.g perhaps a past incident involved MSHTA)
- Whether they're looking for a more async comms model or sync:
  - Some clients prefer a teams channel with yourself and the blue team where each TTP is a thread, and evidence / discussions take place inline under the TTP; with a weekly meeting to catchup overall
  - Others prefer a daily catchup meeting to identify outcomes together in the call (usually for the less mature blue teams). Daily calls are recommended to stay on top of documentation and maintain communications with the client throughout the engagement.

And that the client is across:

- This is NOT a penetration test
- We will not report non-critical INPT issues
- This requires buy-in from their blue team and SOC
- How to use PurpleOps (do a quick screenshare demo), and what the blue side needs to populate per TTP:
  - Whether it was Alerted (if so, what severity) / Blocked / Logged / Missed
  - Blue tools e.g MDE, DarkTrace
  - Blue notes e.g "Found after a manual threat hunt"
  - SIEM event IDs / links etc. for them to triage / review after the engagement
  - Screenshots of detections

You might like to ask (not mandatory, pick what you like :smile:):

- What SIEM they use
- What EDR they use
- What UEBA they use
- What DLP they use
- What network monitoring they use
- What proxy they use
- What email filter they use
- What log forwarding do they use
- Is sysmon in use
- Is the network flat / tiered
- What SOEs do they have
- How do remote staff connect (i.e. VPN)
- How are events triaged
- Is detection / response 24/7
- Do they auto-isolate hosts

# Requirements

- Remote access to two VMs within then network. One representative user SOE and one representative of server infrastructure. Although not all TTPs should be run from these hosts, any TTP that has a chance of impacting production should be run on the virtual machines.
- Two representative staff accounts (One low priv domain account, one with local admin to the VMs. If they want DA testcases run, have a DA account provisionally created in the event you don't get DA yourself)
- Teams channel for async comms / confirming events / alerting of sensitive activities etc. (get the client to create this - cross-tenancy teams are NOT PERMITTED within CyberCX)
- A list of user emails and public IP addresses to register and allow-list to the PurpleOps engagement tracking platform
- **INTERNAL**: Access to a PurpleOps instance (speak to Willem Mouton, or if you have access, the auto spin up pipeline)
- **INTERNAL**: That you've created a high level test case plan with a number of testcases in PurpleOps ready to go that they've approved

# Fieldwork

- For the love of all that is good, ensure you correctly enter data into PurpleOps, Failing to do so will bring you reporting hell. The last thing you want to do is manually be tweaking stuff all over a 180 page report. Heed this warning or else...
- If you get auto-contained once or twice and they've proved their point, ask to be contain-immune going forward. Use caution when running TTPs within a network that is configured like this as there's a real chance of impacting production if you run a TTP on some critical piece of infrastructure and it's auto-contained. Anything that has a chance of taking a production machine offline should be discussed with the client beforehand.
- Gather credentials from SMB share drives, GPP, deployment scripts etc on the first day or two of the engagement (this can be done at the same time as completing relevant TTPs). Run bloodhound/ADRecon/PingCastle and use that information to enumerate the domain/access you have obtained and get a feel for the condition of their environment. Let the client know what you've found and where you discovered the credentials and discuss if they are happy for you to use those accounts for running TTPs within the engagement. If they are not ok with this then propose they create another domain account with equivalent access that you can run TTPs from. Every Purple Team is different and the approach needs to be determined by the consultant for each engagement but keep in mind it's always a collaborative process with the client.
- Don't run all TTPs sequentially from a host within a short amount of time. This can make detections difficult for the blue team (and for your reporting) and is not providing a real representation of their detection capabilities. For example, run a bunch of discovery TTPs from one host and then some lateral movement TTPs to other parts of the infrastructure. From there run other TTPs that make sense across the targeted lateral movement hosts (e.g. schtasks). Remember the goal is not to mindlessly run TTPs from a host within a client network but to actually simulate realistic adversary activity and test their detections.

For each TTP:

- Check that the client's entered the correct blue team information (immature blue teams may incorrectly attribute detections to incorrect TTP)
- Ask or infer how they caught you (if applicable), searching logs for hosts/users created for you and manually reviewing logs is NOT a detection (i.e no camping)
- If there's a low-hanging fruit / critical INPT-esque issue, note and raise it with the client (kerberoastable DAs, ADCS misconfigs etc.)
- Enter into PurpleOps: (**look at PurpleOps' pending data tags for gaps**)  
  - Timings
  - Source(s)
  - Target(s)
  - Red tool(s)
  - Name / Technique / Phase
  - Description (e.g "Execute a C2 beacon on a remote host using a scheduled task")
  - Operator Guidance (commands)

Common blunders:

- Over-rating prevention / detection. Review the scoring matrix. A 4-5 needs to truly be incredible
- Not including red notes. Most of the time it will be "X executed successfully" but clients shouldn't have to hunt in screenshots to see if what you did worked
- Using Atomic Red Team text. It's copyrighted. Please write custom text in the "objective" box for ART testcases
- Copying and pasting Mitre Attack verbiage directly into the Purple Report. Do use the text from Mitre (<https://attack.mitre.org/techniques/>) as a starting point.
- Not including blue screenshots / evidence. We can't simply rely on them saying they detected it

# Reporting

- First timers, leave 2 days, else 1 (unless you didn't heed the warning above).
- Create the DOCX
  - PurpleOps:

    - `PurpleOps > Assessment > Export > Entire Assessment`
    - `python3 twilight-gen-purpleops-public.py -i purpleopsdump.zip -cs CLIENTSHORTNAME -cl CLIENTLONGNAME`
  - VECTR (Current as of Jul 2024, subject to changes by vendor) :
    - Dump Raw VECTR Output

      |  |  |
      | --- | --- |
      | Authn to VECTR. You should land on the "Assessments" page of the last active environment. If this is not the environment you want to dump, use the "Environment" drop down on the top menu bar. |  |
      | While in the active environment, dump the environment's .csv file by clicking the "Environment" drop down in the top menu bar and selecting "Export Active Environment".  Name the file whatevs and save to filesystem. |  |
      | *For each assessment* you are including in the report, you'll need to dump the evidence files also.  From the assessment page, open the burger menu of the target assessment and select "Download Report" |  |
      | Give it a name, set "Report Type" to Evidence Files Zip and include all statuses. Save to filesystem.  **Note**: If the blue team have given two files the same name, exporting will fail. If you're having trouble with this step, check the "Evidence Files" section of each TTP in the assessment for files with duplicate names.  When it fails, it may or may not throw an error. Checking dev tools console usually gives some insights into what the issue is. |  |
      | **Additional Evidence File Troubleshooting**  If you're having unresolvable issues getting the evidence files, you can try creating the evidence zip manually.  Twilight needs a zip file with the following structure:  ``` evidence.zip     ├ Campaign_Name_1     │   ├ TTP_Name_1     │   │	├ evidence_file_1.xxx     │   │	├  etc..     │   ├ TTP_Name_2     │   │	├  evidence_file_1.xxx     │   │	├ etc..      │   ├ etc..     ├ Campaign_Name_2     │   ├ TTP_Name_1     │   │	├ evidence_file_1.xxx     │   │	├  etc..      │   ├ TTP_Name_2     │   │	├ evidence_file_1.xxx     │   │	├ etc..      │   ├ etc..     ├ etc.. ```  Try downloading the evidence zip for each campaign of an assessment by opening the Assessment, and from the "Campaign Dashboard" page clicking the burger menu for each campaign that makes up your assessment.  Give the file a name and make sure "Evidence Files Zip" is selected. Once you have all the individual campaign evidence zips, exfil to your testing host and extract them all into the folder structure above, then rezip and feed this into twilight. | Example of Evidence Zip Structure & Naming: |
      | Once you have the environment .csv dump and the evidence zip file, exfil to your testing host.  The .csv should have the following columns: *AssessmentGroup*, *Campaign*, *Phase*, *Variant*, *MitreID*, *Capecld* etc..  The .csv file may contain other assessments that you do not want to include in the report. If so, you'll need to remove them using grep/text editor/excel - The *AssessmentGroup* column should only have the assessments to include in the report |  |
      | Grab a copy of Twilight from the Bitbucket and follow the instructions in README-vectr.md to generate your report from the .csv and .zip files 👌 |  |
- In the report output .docx, follow highlighting hints and comments to populate the non-TTP related information (exec sum, overview etc.)
- Drop the report **and the `engagement_dump.zip`** (we need this for future research / whitepapers :smile:) in the [Purple Team document repository](https://mxwservices.sharepoint.com/sites/AdversarySimulationGroup/purpleteam/Shared%20Documents/Forms/AllItems.aspx)
- Seek a PR from another semi-experienced Purple'r (ping the "Pumkin Patch Skidz" Teams channel)
- Seek a FR from [Matt Stiles](/display/~mstiles@cybercx.com), [David Best](/display/~dbest@cybercx.com) or [Anton Bach](/display/~abach@cybercx.com)
- Issue!

# Closeout

- Give the client some time to consume their whopping report. (Being an expensive engagement, a large report, and you stirring up some internal politics - expect feedback).
- Setup a closeout to speak high level as to how they performed, and what quick win improvements would improve their stance. ([Unknown User (hmitchell@cybercx.com)](/display/~hmitchell@cybercx.com) has a closeout Purple Team PowerPoint template if necessary upon request).
- Drop any PurpleOps / Twilight bugs in [Purple OPs: Internal Bugs & Features Tracker](/pages/viewpage.action?pageId=201883783)

# In the Event that they use CyberCX's SOC

- Meet with the SOC ahead of time - build rapport from the get go because it can get sour fairly quickly
  - Make sure the SOC manager's across it and gives them dedicated time
    - If it gets stacked on top of their already packed BAU - it's not a good look to the client
  - Ensure to include the relevant SOC analysts on your engagements PurpleOPS instance
  - It is recommended to run a second teams chat with the SOC, not to hide anything from the client, but just to discuss potential logistics etc that does not necessarily need to be discussed in full view of the client
- Assure the client we'll be objective
  - Perform the engagement objectively, we need to report and test as if it were any other SOC
  - If the evidence is there, don't be afraid to be firm in reporting e.g. "The SOC missed most lateral movement cases"
- That said, we're #OneTeam. During the review process, give them a copy to ensure we got things accurate, are representing them fairly and so they can prep the response for when the client comes back to them
- In the exec sum, make it abundantly clear that we're independent
  - "*To help defend and prevent cyberattacks, XXX utilise the CyberCX SOC (separate to the CyberCX Adversary Simulation practice which undertook this engagement).*"
- If tensions rise, throw [Willem Mouton](/display/~wmouton@cybercx.com) at it