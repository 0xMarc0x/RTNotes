# ClickOnce Applications

- [Overview](#ClickOnceApplications-Overview)
- [Considerations](#ClickOnceApplications-Considerations)
- [Target User Experience](#ClickOnceApplications-TargetUserExperience)
- [References](#ClickOnceApplications-References)

# Overview

ClickOnce is a deployment technology used to wrap an application into a package that can be remotely deployed. Commonly this is used to create a deployment package for .NET applications that is delivered to endpoints from an Intranet system. ClickOnce Applications can be used to deliver and run binary payloads in a phishing campaign. This typically involves creating a a malicious ClickOnce Application with Visual Studio, hosting the ClickOnce Application on a web server and then sending a link to hosed ClickOnce Application the target.

# Considerations

ClickOnce Applications only make sense as a payload if:

- The target is known to use Internet Explorer as their default browser (Edge or Chrome won't work, Firefox needs an addon installed to work).
- You know what version of Windows the target is using and can target an appropriate version of the .NET Framework.

# Target User Experience

A warning message is displayed when a target opens a ClickOnce payload where the target must click "Run":

![](00e386ab9f715c34b206d57e4e707db50f40e1ffe4997010e72dfa64996dc55f)

If the target is running Windows Defender they will also be prompted with a SmartScreen warning message and have to click "More info" and "Run anyway":

![](df6fa811e5a9719c79142da6f9ea958508a203dcaf779207c8434222f9ba1841)

![](e29b594b25bc4b7b0162fd6dae0ca1b647ce07b319a2077af425e4597d0a7d0d)

# References

- [NetSPI - All You Need Is One – A ClickOnce Love Story](https://blog.netspi.com/all-you-need-is-one-a-clickonce-love-story/)
- [sixdub - PowerPick – A ClickOnce Adjunct](https://www.sixdub.net/?p=555)
- [subTee - Mimikatz Delivery via ClickOnce with URL Parameters](https://web.archive.org/web/20170102131049/https://subt0x10.blogspot.com/2016/12/mimikatz-delivery-via-clickonce-with.html)
- [Microsoft - Walkthrough: Manually Deploying a ClickOnce Application](https://docs.microsoft.com/en-gb/visualstudio/deployment/walkthrough-manually-deploying-a-clickonce-application?view=vs-2015)
- [Microsoft - How to: Retrieve Query String Information in an Online ClickOnce Application](https://docs.microsoft.com/en-gb/visualstudio/deployment/how-to-retrieve-query-string-information-in-an-online-clickonce-application?view=vs-2015)
- [Microsoft - ClickOnce security and deployment](https://docs.microsoft.com/en-us/visualstudio/deployment/clickonce-security-and-deployment?view=vs-2019)
- [Redxorblue - One Click to Compromise -- Fun With ClickOnce Deployment Manifests](http://blog.redxorblue.com/2020/07/one-click-to-compromise-fun-with.html) (NTLM hash disclosure via ClickOnce \*before\* security warnings)