# Implants

An implant is executable code running on a target system that communicates via a command and control (C2) channel with adversary simulation infrastructure (the C2 server). An implant will typically poll the C2 server at regular intervals and receive instructions to execute code. This page provides an overview of implants that are commonly used in adversary simulation engagements.

## Open Source Implants

There are a variety of open source implants that you might conceivably use on an adversary simulation engagement such as [Mythic](https://github.com/its-a-feature/Mythic) or [Covenant](https://github.com/cobbr/Covenant). You might even feasibly consider using classics such as [Metasploit](https://www.metasploit.com/download) or [Empire](https://github.com/BC-SECURITY/Empire).

Currently, you are largely on your own if you choose to use an open source implant on an engagement. In the future, we hope to have better documentation for how to use some of these implants in a safe and effective way.

## Commercial Implants

CyberCX has access to the following commercial implants:

- [Cobalt Strike](/display/STA/Cobalt+Strike)

## Internal Implants

Currently, CyberCX has no fully fledged custom implant that is equivalent to something like Mythic or Cobalt Strike. However, there are a small number of bespoke implants that may be useful in specific situations:

| Name | Language | C2 Support | Maintainer | Status | Notes |
| --- | --- | --- | --- | --- | --- |
| PIRATE RADIO | JScript | HTTP/DNS | Alain Homewood | Usable | Largely a legacy tool with GUERRILLA RADIO being preferable in most cases |
| Marchantia | Golang | HTTP/DNS | Tim Goddard | In Development | Developed outside of Adversary Simulation Group and is **not** controlled capability |