# Domain Fronting

- [Overview](#DomainFronting-Overview)
  - [Example](#DomainFronting-Example)
- [Domain Fronting Guides](#DomainFronting-DomainFrontingGuides)
- [Verifying HTTPS Connectivity](#DomainFronting-VerifyingHTTPSConnectivity)
- [Isn't Domain Fronting Dead? (Spoiler: No)](#DomainFronting-Isn'tDomainFrontingDead?(Spoiler:No))
  - [TLS 1.3 - The Revival Of Domain Fronting?](#DomainFronting-TLS1.3-TheRevivalOfDomainFronting?)
  - [Domain Borrowing - An Alternative To Domain Fronting?](#DomainFronting-DomainBorrowing-AnAlternativeToDomainFronting?)
- [References & Further Reading](#DomainFronting-References&FurtherReading)

# Overview

Domain fronting is a technique to abuse traffic routing functionality in content delivery networks (CDNs) that host multiple domains such as AWS CloudFront. Typically domain fronting is done over HTTPS and involves using a benign domain name in the SNI field of a TLS header and using the real C2 domain name in the HTTP Host header. This can be used to make HTTPS traffic appear to be sent to one domain name when it actually gets delivered to a different domain name. Domain fronting over HTTP is also possible but is less useful for a Red Team as it doesn't obscure the C2 domain name.

## Example

A benign domain (www.whitepages.co.nz) and an evil domain (www.maifm.co.nz) are both hosted by a CDN (AWS CloudFront).

```
www.whitepages.co.nz.   52      IN      CNAME   d3hwlc4lkm5yhx.cloudfront.net.
www.maifm.co.nz.        3588    IN      CNAME   d3hwlc4lkm5yhx.cloudfront.net.
Domain fronting should be possible via the following process:

Sending an HTTPS request to www.whitepages.co.nz (TLS SNI) with an HTTP host header of www.maifm.co.nz.
CloudFront receives the HTTPS request for www.whitepages.co.nz and decrypts it.

CloudFront reads the HTTP host header in the decrypted packet and forwards it to www.maifm.co.nz.

www.maifm.co.nz receives the HTTP(S) request and replies as normal.
We can test domain fronting by using wget to request www.whitepages.co.nz and specifying www.maifm.co.nz as the HTTP Host header:

wget -O - https://www.whitepages.co.nz/home.html --header "Host: www.maifm.co.nz" | grep "<title>"

--2018-07-18 10:20:51--  https://www.whitepages.co.nz/home.html
Resolving www.whitepages.co.nz (www.whitepages.co.nz)... 54.230.135.173, 54.230.135.21, 54.230.135.38, ...
Connecting to www.whitepages.co.nz (www.whitepages.co.nz)|54.230.135.173|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 135449 (132K) [text/html]
Saving to: ‘STDOUT’

-                                                      0%[                                                                                                                      ]       0  --.-KB/s                   <title>Mai - The Hottest Hip Hop & RnB</title>
-                                                    100%[=====================================================================================================================>] 132.27K  --.-KB/s    in 0.07s   

2018-07-18 10:20:51 (1.72 MB/s) - written to stdout [135449/135449]
```

Notice how we sent a request to www.whitepages.co.nz but we received the contents of www.maifm.co.nz instead. This can be exploited to shamelessly listen to music from www.maifm.co.nz while anyone watching network traffic will only see requests for www.whitepages.co.nz (unless they are doing TLS interception).Guides

# Domain Fronting Guides

- [AWS - CloudFront](/display/STA/Domain+Fronting+via+CloudFront) (doesn't work anymore)
- [Microsoft - Azure Edge](/display/STA/Domain+Fronting+via+Azure+Edge) (will get your account banned)
- [Fastly](/display/STA/Domain+Fronting+via+Fastly)

# Verifying HTTPS Connectivity

Not all domains hosted by a CDN will be configured to allow HTTPS connections or may have have configuration issues that prevent an HTTPS connection being established (e.g. invalid certificates). It is important that you test any domains you want to front through to verify that HTTPS domain fronting is working correctly. If you are experiencing issues with HTTPS domain fronting then check if you can establish an HTTPS connection to the domain directly.

# Isn't Domain Fronting Dead? (Spoiler: No)

Some major CDN providers like Google and [Amazon](https://aws.amazon.com/blogs/security/enhanced-domain-protections-for-amazon-cloudfront-requests/) made announcements in 2018 indicating they will implement technical controls to prevent domain fronting. This was followed up by technical changes such as those by [Amazon](https://aws.amazon.com/blogs/networking-and-content-delivery/continually-enhancing-domain-security-on-amazon-cloudfront/) that effectively killed domain fronting via CloudFront. Some providers like Microsoft have not prevented domain fronting, but have implemented controls to detect and ban accounts that do it.

However, there are many alternative CDN providers that still allow domain fronting via their networks.

## TLS 1.3 - The Revival Of Domain Fronting?

[DEF CON Safe Mode - Erik Hunstad - Domain Fronting is Dead, Long Live Domain Fronting Using TLS 1.3](https://www.youtube.com/watch?v=TDg092qe50g&list=PL9fPq3eQfaaA_z4a8GOEy1u-OadPWCxp1&index=2&t=0s)

Also note TLS v1.3 will likely include encryption of the SNI field which may make domain fronting less useful. With an encrypted SNI it will be possible to simply use a known bad domain name directly and it won't be detected unless TLS interception is in place.

The only problem with TLS v1.3 is that it is not yet widely adopted, especially in the corporate world where it breaks everyone's security controls.

## Domain Borrowing - An Alternative To Domain Fronting?

[Black Hat Asia - Tianze Ding & Junyu Zhou - Domain Borrowing: Catch My C2 Traffic If You Can](https://i.blackhat.com/asia-21/Thursday-Handouts/as-21-Ding-Domain-Borrowing-Catch-My-C2-Traffic-If-You-Can.pdf)

The domain borrowing technique provides a potential alternative to achieve the same goals as domain fronting. Further research is needed to see how feasible this is for use on adversary simulation engagements.

# References & Further Reading

- <https://blog.cobaltstrike.com/2017/02/06/high-reputation-redirectors-and-domain-fronting/>
- <https://www.youtube.com/watch?v=IKO1ovl7Ky4>
- <https://github.com/bluscreenofjeff/Red-Team-Infrastructure-Wiki/blob/master/README.md#domain-fronting>
- <https://medium.com/@vysec.private/domain-fronting-via-cloudfront-alternate-domains-f28b0675e500>
- <https://www.mdsec.co.uk/2017/02/domain-fronting-via-cloudfront-alternate-domains/>
- <https://beyondbinary.io/articles/domain-fronting-with-metasploit-and-meterpreter/>
- <https://bitrot.sh/post/30-11-2017-domain-fronting-with-meterpreter/>
- <https://www.xorrior.com/Empire-Domain-Fronting/>
- <https://www.swordshield.com/2016/10/multi-tool-multi-user-http-proxy/>
- <https://destructiveresearch.blogspot.co.nz/2016/05/reverse-proxying-with-metasploit-empire.html>
- <https://medium.com/@themiddleblue/cloudflare-domain-fronting-an-easy-way-to-reach-and-hide-a-malware-c-c-786255f0f437>
- <https://paper.tuisec.win/detail/1fc7477bed6065e>