# Corporate Proxies

- [Overview](#CorporateProxies-Overview)
- [Evading Content Inspection](#CorporateProxies-EvadingContentInspection)
  - [HTML Smuggling - Simulated Client Side Download](#CorporateProxies-HTMLSmuggling-SimulatedClientSideDownload)
    - [Public Tools](#CorporateProxies-PublicTools)
    - [Internal Tools](#CorporateProxies-InternalTools)
  - [Site classification](#CorporateProxies-Siteclassification)
    - [Public Tools](#CorporateProxies-PublicTools.1)
- [Product Specific Guidance](#CorporateProxies-ProductSpecificGuidance)
  - [Web Marshal](#CorporateProxies-WebMarshal)
    - [Detected/Blocked File Types](#CorporateProxies-Detected/BlockedFileTypes)
    - [Implant Staging](#CorporateProxies-ImplantStaging)

# Overview

Corporate proxies often try to do fancy web inspection stuff to block malware that can be an annoyance for Red Teams when performing phishing or trying to get an implant to talk to a C2 server. This page is intended to document known issues and workarounds for dealing with corporate proxies

# Evading Content Inspection

Corporate proxies often block known bad file types based on indicators such as file extension, MIME type returned by the web server or the file header.

## HTML Smuggling - Simulated Client Side Download

One approach to bypass content inspection is to embed a payload inside an HTML. JavaScript is then used to simulate a client side download of the embedded file.

### Public Tools

- [EmbedInHTML](https://github.com/Arno0x/EmbedInHTML)
- [Demiguise](https://github.com/nccgroup/demiguise)
- [downloadjs](https://github.com/rndme/download/)

### Internal Tools

- GUERRILLA RADIO has a html.javascript\_download module

## Site classification

Some Corporate networks disable content inspection for certain site categories due to privacy concerns. These typically include:

- Personal Banking
- Healthcare

Red Teams can bypass content inspection by either:

1. Getting their C2 site classified as banking or healthcare (see Chameleon)
2. Domain Fronting an already classified site

### Public Tools

- <https://github.com/mdsecactivebreach/Chameleon>

# Product Specific Guidance

## Web Marshal

### Detected/Blocked File Types

- [Version 7](https://www3.trustwave.com/support/kb/article.aspx?id=20913)
- [Version 6](https://www3.trustwave.com/support/kb/KnowledgebaseArticle12033.aspx)

### Implant Staging

Staging of Empire, Koadic and Cobalt Strike thorugh a Web Marshal proxy all failed during an engagement. There were some indications of the first stage of some implants like Empire being received and then the second stage failing to be retrieved for some reason.

**Workarounds:**

- Use of a custom implant relying on simple HTTP GET and POST requests worked successfully. Note that some issues were observed with attempting to send POST requests larger than several MB.
- A stageless Cobalt Strike payload was also successful. This required hardcoding proxy credentials to work on some systems and some stability issues were observed when using a malleable C2 profile that uses POST requests. Usage of a GET only malleable C2 profile was 100% stable.
- Use alternative C2 channels such as DNS or implant hosts with outbound Internet access (such as the proxy server itself)