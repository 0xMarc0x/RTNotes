# Tiny Phishing Platform (TinyPP)

ASG / STA could do with a phishing platform. All too many a days are chewed up on jobs for infra setup that could largely be scripted.

For now, this is a non-committal documentation of MVP requirements and we'll go from there.

- Campaign management (Customised GoPhish (under MIT so we can go crazy))  
  - All of GoPhish and...
  - Hardcoded SMTP creds
  - Dropdown of CCX-owned domains
  - Dropdown of CCX-owned email templates
- Landing page management system
  - Web app skin for configuring Nginx
  - Templates
    - M365
    - Zoom
    - etc.
  - Custom upload
  - Auto redirect away Microsoft/Proofpoint/Symantec IPs/User Agents etc.
  - Modes
    - Cred capture mode
    - Device pin capture mode
    - Cookie capture / MFA bypass mode (Evilginx?)

Other considerations

- Which SMTP provider allows phishing in their ToS but also has good enough IP reputation to deliver
- Do we run our own SMTP box and maintain its rep?
  - Do we run our own SMTP box but cycle its IP from a large IPv6 block?
- Do we have a bank of domains or do we buy per engagement?
- What are we trying to prove? The technical controls or the human factor? Can we just have the client whitelist our sender?

## V-Alpha - Construction

"Deploy your own remote infrastructure"-esque Microsoft form that deploys an ubuntu box, pulls requirements in, de-fangs GoPhish signatures and creates a primitive Nginx server to front traffic.

## V-Bravo - Blocked

Above with in-built traffic limiting: non AU/NZ/EU traffic, traffic with nasty user agents (e.g. "Microsoft SmartScreen 1.1") and known icky CIDRs (i.e. MS, Google, etc.) to limit snapping.

## V-Charlie - Blocked

TBD

## Notes

Evilginx has no in-built signatures for the root redirect page assuming `blacklist unauth`  is on. There's a [low-fidelity JARM signature but it's noisy](https://www.shodan.io/search?query=ssl.jarm%3A%223fd21b20d3fd3fd21c43d21b21b43d1ec49a4b64df0a9e9f328abd60285841%22+http.status%3A302&page=1) The links themselves will be signaturable based on your typical MS/Gsuite etc. IOCs