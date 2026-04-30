# Passive Domain Reconnaissance

This page is a work in progress

The purpose of this page is to describe some of the techniques that can be used to perform passive domain reconnaissance during an adversary simulation exercise.  Passive reconnaissance is an important first step in the external enumeration of a target organisation. The more information gathered during this stage of the attack lifecycle helps an adversary determine where active reconnaissance activities should be focused. While it should be one of the first activities performed, consultants should perform passive recon throughout the exercises lifespan. This is to ensure that any new assets are discovered and assessed for their usefulness to the exercises defined objectives.  As the name suggests, these passive techniques should not provide any direct opportunities of detection by the target organisations blue team.

# Finding ASNs / Associated IP ranges

Finding the Autonomous System Numbers (ASNs) of a target is a useful step as it allows a consultant to find the associated netblock of a target organisation.  Netblocks that appear to be directly owned by the organisation should be noted. This is because addresses within these blocks are likely to be mapped to services/systems that are located within the targets internal network. One method to identify both the ASN and netblocks owned by the target is to run amass to enumerate the primary domain of the client e.g.

```
amass enum -d paypal.com
```

The above command will return historical and cached subdomains, firstly, followed by the identified ASNs and netblocks of the previously returned subdomains.

it is common to see the targets name in the output e.g.:

```
ASN: 16509 - AMAZON-02 - Amazon.com, Inc.
        184.72.0.0/18           1    Subdomain Name(s)
ASN: 19281 - QUAD9-AS-1 - Quad9
        9.9.9.0/24              1    Subdomain Name(s)
ASN: 17012 - PAYPAL-SITE - PayPal, Inc.
        185.177.54.0/24         4    Subdomain Name(s)
        64.4.249.0/24           14   Subdomain Name(s)
        64.4.240.0/24           1    Subdomain Name(s)
        173.0.88.0/21           176  Subdomain Name(s)
        64.4.251.0/24           10   Subdomain Name(s)
        64.4.241.0/24           2    Subdomain Name(s)
        173.0.84.0/24           3    Subdomain Name(s)
        64.4.247.0/24           1    Subdomain Name(s)
        173.0.94.0/24           1    Subdomain Name(s)
        173.0.93.0/24           2    Subdomain Name(s)
        173.0.88.0/24           6    Subdomain Name(s)
        66.211.168.0/23         63   Subdomain Name(s)
        173.0.80.0/21           142  Subdomain Name(s)
        66.211.170.0/23         24   Subdomain Name(s)
        64.4.250.0/24           6    Subdomain Name(s)
        64.4.248.0/24           24   Subdomain Name(s)
        64.4.244.0/22           1078 Subdomain Name(s)
```

When looking at the above output, we can see that the majority of paypal.com subdomains discovered by the amass tool are located in the netblocks associated with the ASN 17012.

With this information we can use online tools to further interrogate ASNs of interest, to discover additional netblocks e.g.

<https://bgp.he.net/> (search by client name for ASN)

e.g <https://bgp.he.net/AS17012> (look at Prefixes v4 and Prefixes v6)

# Finding Associated Domains

To find associated domains to the target several online resources can be utilised. However, many of these return a large number of irrelevant results. As such care should be taken to ensure that only domains relating to the target organisation are considered for active reconnaissance activities.

<https://whoisology.com/organization/paypal%20inc./1>

<https://viewdns.info/reversewhois/?q=hostmaster%40paypal.com>

<https://ipinfo.io/AS17012#block-domains>

<https://www.whoxy.com/company/16510> (search by term, email, org...)

<https://www.shodan.io/search?query=all%3A%22paypal%22>

# Finding Subdomains

Several open-source tools can be used to discover subdomains for an organisations domains. It is important to ensure that these tools are working to their full potential, provide the respective cconfig files with all available API keys.

```
amass enum -ip -d paypal.com | tee -a amass.txt
subfinder -dL collatedDomains.txt -o subdomains.txt
```

# Shodan Port / CVE Data

Shodan can be a useful resource to extract information about a targets IP range, such as open ports, exposed services, etc. Some commands are included below that use Shodan to investigate a series of netblocks. Please note, for these to work you will need an Shodan API key.

```
pip3 install shodan
shodan init <apikey>
shodan download --limit -1 shodan "ip:10.10.0.0/16,50.50.50.50/24"
shodan convert --fields ip_str,hostnames,transport,port,product,version,vulns shodan csv
```

# Azure AD Info

<https://aadinternals.com/osint/>

![](769152e2e4fea45e52a5245bc0fe253d0699e9a6f9d0248926a2bdd65cb857f8)

# Cloud Resources

<https://buckets.grayhatwarfare.com/buckets>

<https://buckets.grayhatwarfare.com/results>

```
./cloud_enum.py -k somecompany -k somecompany.io
```

# SaaS Stuff

[SaaSQuatch](https://confluence.cybercx.com.au/display/STA/SaaSQuatch):

```
python3 saasquatch.py domain.com domain domainltd domaincorp
```