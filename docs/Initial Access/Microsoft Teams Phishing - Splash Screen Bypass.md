# Microsoft Teams Phishing - Splash Screen Bypass

This article provides a method to bypass the splash screen obstacle and achieve successful initial access via Microsoft Teams. This method is still effective as of January 23, 2025.

When we try to send a message to a user via Microsoft Teams, a splash screen appears, indicating that the user is from an external domain, as shown below.

![](2125633b23d4a5f5358382a3d6e635b12a45af38208a42d0cb283f9426d864e4)

However, there are several ways to bypass this splash screen, and numerous articles are available online. Microsoft has been working to address these methods, and most of them are no longer effective as of today.

During an engagement last year, I discovered a way to bypass the Splash Screen that is not currently available online. I would like to share this method here.

The method is nearly identical to TeamsPhisher developed by **Octoberfest7**, which is currently available at <https://github.com/Octoberfest7/TeamsPhisher>.

While Microsoft's fixes addressed the original tool's bypass method, altering a single value can reintroduce the bypass functionality.

You can download the modified tool from our Bitbucket repository ([Browse STA - Scratchpad / TeamsPhisher - Bitbucket](https://bitbucket.cybercx.com.au/projects/STASCRATCH/repos/teamsphisher/browse)). Simply follow the tool's instructions, and you will receive a successful bypass message, as shown below.

**Please note that I cannot guarantee how long this method will remain effective due to the ever-changing nature of the security landscape.**

![](a3d6d1c724ad80babd002fffa928c85dd8bbdea47bd70d6a70856537f15683d9)

# What value was modified to make it work?

As mentioned earlier, I changed the **threadType**'s original value from chat to **PhoneChat**, which successfully bypasses the Splash Screen.  As far as I know, there are multiple value that can be used to create a Teams thread, These are "**Chat, Meeting, Space, Topic, PhoneChat**". I have tried with these and only the **PhoneChat** value works.

![](9c34aae157ce783091b20b70151161c3b527d997eac95b5514643e0fa5d95491)

## Running the tool

You can register a Microsoft Trial license from [Microsoft 365 Free One-Month Trial for Home, Business, or Enterprise](https://www.microsoft.com/en-us/microsoft-365/microsoft-365-trials#tabs-pill-bar-oc0336_tab2) and set up the account. Run the tool with the following command.

```
python3 teamsphisher.py -u <email> -p <password> -m message.txt -e <target-email> -a hello.txt
```

![](aea098a6f8ab8c5e6c074f93f3bfbbf5aa28ee7b7e494b03b0980c1bba45ac35)

# Bonus Section

For OPSEC considerations, if you plan to send messages to multiple email addresses, be sure to add a random delay between sending messages. Without this, your messages are likely to be blocked by the email gateway.

## How do you determine if an organization allows external access?

You can use TeamsEnum tool to determine if the target organization is allowed external access. You can download the tool at - [GitHub - sse-secure-systems/TeamsEnum: User Enumeration of Microsoft Teams users via API](https://github.com/sse-secure-systems/TeamsEnum).

This tool is also useful for email enumeration.