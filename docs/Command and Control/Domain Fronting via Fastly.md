# Domain Fronting via Fastly

- [Identifying Frontable Domains](#DomainFrontingviaFastly-IdentifyingFrontableDomains)
- [References](#DomainFrontingviaFastly-References)

# Identifying Frontable Domains

Domains frontable via Fastly have a CNAME DNS record that points to \*.[fastly.net](http://fastly.net) (e.g. yelp-com.map.fastly.net).

- <https://github.com/vysec/DomainFrontingLists/blob/master/Fastly.txt>
- <https://censys.io/certificates?q=parsed.names:%20fastly.net>

# References

- [FortyNorth Security - Fastly and Fronting](https://fortynorthsecurity.com/blog/fastly-and-fronting/)