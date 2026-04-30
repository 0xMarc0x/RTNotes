# Purple Team: Going Public

With the data we collect, and insights we see, there's lots of valuable data to derive stuff from.

There are currently plans for a whitepaper and a conference presentation, this page will develop as those are... developed.

## Whitepaper

Raw data collated at: `Purple Team - Documents\_ Data\PurpleOps`

## Conference Presentation

**Learnings from running 50 Purple Teams**

- Most Australia organisations would not detect a sophisticated APT  
  - Only half would detect a somewhat immature APT
- Where detection is good, action and containment is poor
  - Overworked SOCs with untuned, noisy alerts
  - Containment playbooks are only run table-topped
    - Host containment only does so much, and in fact, can be bypassed
    - Most organisations wouldn't know how to e.g. contain a network segment in their environment
- Over-reliance on EDR
  - It goes without saying, but your EDR alert feed is not a SIEM as some organisations seem to think so
    - It's not going to detect e.g. network stuff
  - EDRs can be disabled / bypassed / have their telemetry disabled
- Broken feeds and detections everywhere
  - Use cases aren't tested / maintained / monitored
- Lateral movement detection is either great or poor
  - Depends on whether a network monitoring UEBA tool is in use - go figure
- On that note, organisations with a UEBA do far better
- It takes two rounds of Purple Teaming for changes to be visible as organisations uplift
- Every organisation needs to block attacks at the source with bolstering preventions
  - Perform AD / SOE hardening reviews before Purple Teaming
  - No point putting a SOC bandaid over an ever-bleeding wound
- Naive regex detections are everywhere
  - Even formidable EDRs can be bypassed with a `"`
- Traditional external network perimeters are become tighter
  - With the notable exception of tertiary education organisations with dated research services everywhere
  - Cloud controls are incredibly immature
- Organisations with larger budgets don't necessarily perform better
  - We've seen organiations with insane budgets and a whole truck of tools perform poorly
  - We've seen tiny-budget organisations string open source tooling together to perform exceptionally well
- SOC analysts don't have the red context
  - They understand the impact and severity of e.g. password attacks
  - They don't understand the impact and severity of e.g. certificate delegation relay attacks
    - Have a red teamer on standby to provide more context
- Assumptions are everywhere
  - "The attacker will come from our Win 10 SOE with X EDR" won't always be true
  - What if the adversary has moved to your forgotten Windows XP host?
  - What if the adversary pivot into the network from the cloud