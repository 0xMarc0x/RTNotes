# Mimecast

- [Overview](#Mimecast-Overview)
- [Identifiers](#Mimecast-Identifiers)
- [Known Detection Capabilities](#Mimecast-KnownDetectionCapabilities)
- [Evasion](#Mimecast-Evasion)
- [References](#Mimecast-References)

# Overview

Mimecast is a cloud-based email gateway service that integrates with Microsoft Exchange and Office 365 and provides several security capabilities such as scanning content and URL links contained within incoming emails, in an attempt to detect phishing emails.

Refer to their official web site for more information: <https://www.mimecast.com/>

# Identifiers

1. MX record pointing to \*.mimecast.com

```
XXXXXXXXX.              300     IN      MX      10 au-smtp-inbound-1.mimecast.com.
XXXXXXXXX.              300     IN      MX      10 au-smtp-inbound-2.mimecast.com.
```

# Known Detection Capabilities

When a victim opens URL links contained within a phishing email, the Mimecast email security scanner appears to invoke some heuristic-based detection against the URL links, in an attempt to prevent victims from downloading phishing payloads hosted on popular file sharing sites such as Microsoft OneDrive.

The following screenshot demonstrates an example of the Mimecast security scanner output when the detection scheme is invoked:

![](5f2714d69cf337c57bb4f0514ef61d812f1e5a81f8a7ec6c1962e672dbad5647)

# Evasion

Avoid including URL links that directly point to popular file sharing sites. For example, stand up a web server and host decoy web pages that require user interaction before redirecting to the actual payloads.

# References

- <https://www.mimecast.com/blog/2019/07/black-hat-preview/>