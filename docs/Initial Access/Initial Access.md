# Initial Access

- [Overview](#InitialAccess-Overview)
- [Threat Modelling & Realism](#InitialAccess-ThreatModelling&Realism)
- [Initial Access Methods](#InitialAccess-InitialAccessMethods)
  - [Remotely Over The Internet](#InitialAccess-RemotelyOverTheInternet)
  - [Requires Physical Proximity](#InitialAccess-RequiresPhysicalProximity)
  - [Non-Internet / Non-Physical](#InitialAccess-Non-Internet/Non-Physical)
  - [Methods We Can't Use](#InitialAccess-MethodsWeCan'tUse)

# Overview

Following completion of external reconnaissance the Red Team will attempt to gain initial access to the target environment. The goal during this phase is to gain a foothold on the organisations internal network and then move on to establish [C2](/pages/viewpage.action?pageId=42435136) into the environment and [persistence](/display/STA/Persistence) mechanisms. Gaining a foothold is typically achieved by either gaining code execution on a target system or stealing credentials and accessing remote access mechanisms such as VPNs.

# Threat Modelling & Realism

As someone who is simulating or emulating an adversary you must ensure the initial access methods you attempt are appropriate for your engagement. This means you should ideally use initial access methods that are representative of those used by known adversaries as well as within the client's threat model.

**Is this an initial access method that has been used by a real adversary?**

Search for public reports of adversaries using the initial access method you want to use against the industry your client operates in. If you can't find any known usage of the method then you should reassess if what you are doing is representative of a real world adversary. For example, you will be hard pressed to find any threat intelligence showing adversary use of techniques such as wireless attacks and USB drive drops against a typical corporate target. If you use something like a USB drive drop to gain initial access to a typical corporate target you might end up having an awkward conversation if the client then asks "so which adversary groups do you see doing USB drops?".

**But an adversary could theoretically use method X even if there is no threat intelligence?**

The goal of adversary simulation and emulation is to make our clients more resilient against attacks from known adversaries who have a reasonable likelihood of attacking them. This means you should be doing the same thing that real adversaries do to the extent possible - if this means sending a dozen phishing emails that all fail then that is what you should be doing. The real threats to our clients are known adversaries using known techniques, not hypothetical adversaries who have watched too much James Bond and Mr Robot. In the same way that insurance companies only worry about volcanoes if you live near one, we should only worry about specific initial access methods where they are realistic threats to our clients.

The problem with the "but it could happen" line of reasoning is that an adversary could theoretically do any number of things. For example, you might make the case that physical entry into a library is a possible initial access method so you should try it. There is no threat intelligence showing adversaries are physically intruding into libraries, but it's a feasible initial access method right? What about browser zero days though? It's also feasible an adversary could buy a zero day for Chrome and use that to trivially compromise workstations at the library. What about supply chain attacks on the book tracking software used by the library? Again there is no threat intelligence showing any adversary is doing this to libraries, but it's still possible right? There are many possibilities for what an adversary **could** do, but only a limited number of possibilities for what an adversary is **likely** to do. Your job is to help clients defend against the most likely threats they will face.

**Is this initial access method within the client's threat model?**

You should assess if the initial access method you want to use is within the client's threat model (and the likelihood of occurrence within that threat model). This is going to be different for every client and a one size fits all approach is not appropriate. Generally, you will need to have an in-depth discussion with the client about their threat model and the nature of their business. Don't make assumptions based on what you think is correct because you may be wrong. For example, if the client was a hospital you might easily gain physically access (because anyone can walk around a hospital by design) and stage an implant on an unlocked computer, get Domain Admin after half a day, write the report and job done. The hospital then invests a bunch of money installing security cameras and hiring more security guards. Six months after delivering your report the hospital gets ransomwared after a staff member opens a .exe file attached to an email. You have wasted a bunch of the client's money on defending against an unlikely attack vector and have done nothing to help them prevent the most likely attack vector.

**What if the client really wants us to try X initial access method?**

Your job is to be a trusted adviser to clients, not to blindly go along with everything they ask for. It is up to you as the trusted adviser to explain to client's the current threat landscape and the initial access methods that are most likely to be used against them. Client's are relying on you to provide them with good advice to prevent them from getting compromised, sometimes this involves explaining to client's why they are taking the wrong approach.

# Initial Access Methods

Some of the methods that could potentially be used for gaining initial access to organisations are listed below.

It is **your** responsibility to determine which initial access methods are appropriate and realistic for your specific engagement.

Just because an initial access method is listed here, that doesn't mean it's suitable for use on every engagement.

## Remotely Over The Internet

- Exploiting a vulnerable Internet facing system and performing lateral movement into the internal network
- [Phishing](/display/STA/Phishing+for+Initial+Access) 

  - to collect credentials or perform session riding
  - to gain code execution on an internal system
  - to coerce an action or behaviour
- Password spraying external systems to guess valid credentials
- Using leaked credentials from breaches to access external systems
- Limited types of supply chain attacks:
  - Hijacking application dependencies (e.g. [Dependency Confusion: How I Hacked Into Apple, Microsoft and Dozens of Other Companies](https://medium.com/@alex.birsan/dependency-confusion-4a5d60fec610))

## Requires Physical Proximity

- Physical entry to perform actions like place a drop box on the internal network or connecting a Bash Bunny to a computer
- [Wireless attacks](/display/STA/Wireless+Attacks+For+Initial+Access) to collect credentials or gain access to the internal network
- Performing a USB drive drop to gain code execution on an internal system

## Non-Internet / Non-Physical

- Social engineering via phone calls or text messages
- Mailing a backdoored USB drive or other device

## Methods We Can't Use

- Supply chain attacks involving attacks against third parties we don't have a commercial agreement with (but we can potentially simulate this to a certain extent in an assumed breach scenario)