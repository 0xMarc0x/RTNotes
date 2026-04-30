# Phishing for Initial Access

- [Overview](#PhishingforInitialAccess-Overview)
- [Operational Security Considerations](#PhishingforInitialAccess-OperationalSecurityConsiderations)
- [Phishing Infrastructure](#PhishingforInitialAccess-PhishingInfrastructure)
  - [Commercial Webmail Providers](#PhishingforInitialAccess-CommercialWebmailProviders)
  - [Commercial Email Marketing Providers](#PhishingforInitialAccess-CommercialEmailMarketingProviders)
  - [Free Webmail Providers](#PhishingforInitialAccess-FreeWebmailProviders)
  - [Dedicated Email Infrastructure](#PhishingforInitialAccess-DedicatedEmailInfrastructure)
  - [Phishing Frameworks](#PhishingforInitialAccess-PhishingFrameworks)
- [Reconnaissance Phishing](#PhishingforInitialAccess-ReconnaissancePhishing)
- [Phishing For Single Factor Credentials](#PhishingforInitialAccess-PhishingForSingleFactorCredentials)
- [Phishing for Multi-Factor Credentials](#PhishingforInitialAccess-PhishingforMulti-FactorCredentials)
  - [Session Riding](#PhishingforInitialAccess-SessionRiding)
  - [Token Capture](#PhishingforInitialAccess-TokenCapture)
- [Phishing For OAuth Access](#PhishingforInitialAccess-PhishingForOAuthAccess)
  - [Tools](#PhishingforInitialAccess-Tools)
- [Phishing for Code Execution](#PhishingforInitialAccess-PhishingforCodeExecution)
  - [Payload Guidance](#PhishingforInitialAccess-PayloadGuidance)
- [Defence Evasion](#PhishingforInitialAccess-DefenceEvasion)

# 

# Overview

Phishing is one option on adversary simulation engagements for gaining initial access to the target organisation. This typically takes the form of phishing for credentials to access some sort of remotely accessible system or phishing for code execution on a target user's workstation.

The goals and techniques used for phishing vary greatly between a phishing awareness engagement and an adversary simulation engagement. This page (and sub-pages) are written from an adversary simulation perspective and you are in the wrong place if you are looking for help with a phishing awareness exercise or other non-adversarial engagement.

# Operational Security Considerations

When performing phishing during an adversary simulation engagement you should look to adhere to the following principles:

- Avoid attribution to both CyberCX and yourself wherever possible
- Attempt to avoid unwanted attention from both the target's Blue Team and anyone else who might be interested in your phishing campaigns such as anti-virus vendors
- Quality of phishing attempts is preferred over quantity - things like delivery and click rate metrics mean nothing in adversary simulation engagements
- Be wary of automated phishing frameworks that may have easily identifiable fingerprints (e.g. [Gophish](/display/STA/Gophish+Usage+For+Adversary+Simulation))

# Phishing Infrastructure

## Commercial Webmail Providers

CyberCX and legacy organisations make use of legitimate accounts with Microsoft and Google for corporate infrastructure. You **must** avoid any attribution to CyberCX when using these providers for adversary simulation. This means no crossover in IP addresses, credit cards, email accounts, etc between adversary simulation accounts from these providers and your CyberCX corporate system and accounts.

The most commonly used infrastructure on adversary simulation engagements is to use commercial webmail solutions with a custom domain. These solutions are both easy to set up and match the email infrastructure used by most of our clients.

- [Google Workspace (formerly G Suite)](https://workspace.google.com/)
- [Microsoft Office365](http://office365.com/)

## Commercial Email Marketing Providers

There are a range of commercial solutions intended for sending email based marketing campaigns. These solutions are attractive for phishing due to the high reputation they have as email senders. However, the downsides to these solutions is they can be tricky to setup and don't usually let you handle replies to your phishing emails easily

- [Amazon Simple Email Service (SES)](https://aws.amazon.com/ses/)
- [Twilio Sendgrid](https://sendgrid.com/)

There are edge cases where other providers might be more useful (e.g. <https://www.mailgun.com/>, <https://mailchimp.com/>, <https://anonymousemail.me/premium.php>)

## Free Webmail Providers

Free webmail providers can be useful for some pretexts where you are impersonating an individual (e.g. sending a CV to a careers@ email address). Generally, you will be using either Gmail or Outlook. But there are edge cases where other providers might be more useful (e.g. protonmail, mailinator, guerrilamail, tutanota, ghostmail, anonbox)

- [Google Gmail](https://www.google.com/gmail/about/)
- [Microsoft Outlook](https://outlook.live.com/)

## Dedicated Email Infrastructure

Typically, setting up your own phishing infrastructure for adversary simulation engagements is overkill as you won't be sending a large volume of emails. If you **really** want to spend a day setting up Postfix then go for it.

## Phishing Frameworks

Phishing frameworks can make large scale phishing campaigns easier and also provide analytical and tracking features. However, they also come with downsides such as increased fingerprintability and a lack of flexibility.

- [Gophish](/display/STA/Gophish+Usage+For+Adversary+Simulation)

# Reconnaissance Phishing

On an Adversary Simulation engagement it is not unusual to perform "reconnaissance" phishing where you send emails that have no malicious payload or links in them (other than a tracking image). These reconnaissance phishes are generally intended to solicit interaction or replies to discover information such as:

- Email signatures used by the target organisation
- Interesting information in email headers from replies such as anti-virus or email scanning systems
- Determining if there are any interactions from third party services with tracking images or links in emails (e.g. automatic link scanning by email security products)

# Phishing For Single Factor Credentials

This is your classic phish for passwords and then go log in to all the things. Sadly it is not very often that you get to do this type of phishing on an Adversary Simulation engagement anymore.

# Phishing for Multi-Factor Credentials

Phishing of systems protected by MFA is doable but requires some additional planning and setup. Tools are available to perform MFA phishing that use one of two approaches:

## Session Riding

These tools act as an SSL intercepting man in the middle proxy between the user and the target system and proxy traffic through. When a user logs into a phishing page the phishing tool will proxy the traffic through to the legitimate site and log the user in. This allows for the capture of all of user's traffic including username, password, MFA token and session cookies. Generally an attacker will capture a user's session cookies and then add these cookies to their own browser to hijack a user's session.

- [Evilginx2](https://github.com/kgretzky/evilginx2)
- [noVNC - Phishing for MFA sessions](/display/STA/noVNC+-+Phishing+for+MFA+sessions)
- [Modlishka](https://github.com/drk1wi/Modlishka)
- [Muraena](https://github.com/muraenateam/muraena)

## Token Capture

These tools work like traditional phishing tools and capture a user's MFA token in additional their username and password. The advantage here is that there is more flexibility in how the user's MFA token is used (e.g. you may want to use the token on a separate system that isn't Internet accessible). The disadvantage is that MFA tokens usually have a lower lifetime than session cookies which means an attacker needs to act quicker or implement automated systems to immediately use the the MFA token.

- [CredSniper](/display/STA/CredSniper+Usage+For+Adversary+Simulation)

# Phishing For OAuth Access

OAuth phishing typically involves setting up an "application" or some other type of integration with a platform such as Office365. You can then phish users with a request to grant your application rights to their account.

## Tools

- [Fireeye - PwnAuth](https://github.com/fireeye/PwnAuth)
- [MDSec - o365-attack-toolkit](https://github.com/mdsecactivebreach/o365-attack-toolkit)

# Phishing for Code Execution

Phishing for code execution involves sending a payload that executes some sort of arbitrary code (i.e. script, shellcode etc) on a user's system.

## Payload Guidance

- [ClickOnce Applications](/display/STA/ClickOnce+Applications)
- [Compiled HTML File (CHM)](/pages/viewpage.action?pageId=44597315)
- [Containers (e.g. ZIP)](/display/STA/Phishing+With+Containers)
- [Excel XLL Add-ins](/display/STA/Excel+XLL+Add-ins)
- [HTML Applications (HTAs)](/pages/viewpage.action?pageId=43614868)
- [LNK Files / Windows Shortcuts](/display/STA/LNK+Files)
- [Office Macros](/display/STA/Office+Macros)
- [Office OLE](/display/STA/Office+OLE)
- [Windows Script Host: VBScript & JScript](/pages/viewpage.action?pageId=43614872)

# Defence Evasion

- [AMSI](/display/STA/AMSI)
- [Corporate Proxies](/display/STA/Corporate+Proxies)
- [Endpoint Detection & Response (EDR)](/pages/viewpage.action?pageId=43614308)
- [Mark Of The Web / Zone Identifiers](/pages/viewpage.action?pageId=43614861)
- [Mimecast](/display/STA/Mimecast)
- [Google Safe Browsing](/display/STA/Google+Safe+Browsing)