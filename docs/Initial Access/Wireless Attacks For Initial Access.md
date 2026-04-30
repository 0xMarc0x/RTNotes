# Wireless Attacks For Initial Access

- [Overview](#WirelessAttacksForInitialAccess-Overview)
- [Operational Security Considerations](#WirelessAttacksForInitialAccess-OperationalSecurityConsiderations)
- [Corporate Wireless Network Types](#WirelessAttacksForInitialAccess-CorporateWirelessNetworkTypes)
- [Common Attacks](#WirelessAttacksForInitialAccess-CommonAttacks)
  - [Rogue Access Point To Collect Credentials](#WirelessAttacksForInitialAccess-RogueAccessPointToCollectCredentials)
  - [Accessing Corporate Wireless With Stolen Credentials](#WirelessAttacksForInitialAccess-AccessingCorporateWirelessWithStolenCredentials)
  - [Lateral Movement From Low Privilege Wireless Networks](#WirelessAttacksForInitialAccess-LateralMovementFromLowPrivilegeWirelessNetworks)

# Overview

Wireless attacks during a Adversary Simulation engagement differ from normal wireless reviews (see [Wi-Fi Testing Framework](/display/STA/Wi-Fi+Testing+Framework)) in that the focus is on attacks with useful outputs for gaining initial access such as:

- Collection of credentials that can be reused to login to other systems (e.g. Active Directory credentials)
- Access to wireless networks with connectivity to internal environments (i.e. access to the guest wireless is not so useful)
- Access to wireless networks used by devices that can be attacked (e.g. performing WSUS attacks against laptops connected to a wireless network)

# Operational Security Considerations

- **Planning:** Figure out as much as possible before you arrive. Maybe walk past on a weekend when no-one is around and do a passive network capture to see what wireless networks exist, or check a database like Wigle. You should ideally be able to show up and broadcast the right SSID straight away rather than scanning and trying to figure it out.
- **Rogue AP Detection:** Be cautious when on or near the target's premises - During a Red Team Exercise in 2018 the Blue Team was able to successfully detect a rogue AP attack and trace the wireless signal to a consultants parked car. Some organisations do have the capability to detect and investigate wireless attacks.
- **Lower power:** If you're outside the target building like parked on a road outside, lower the transmit power on your interfaces. This will be tricky to get right, but there should be a middle ground where people walking nearby can connect but the APs can't see it.
- **Go elsewhere:** Simply go outside of the range of the APs - are there nearby cafes or bars that employees would be likely to use? Go and have a coffee and run your rogue ap there. Remember you don't need to be in range of the target network to spoof it.
- **MAC trickery:** Some Wireless IDSs appear to operate based on seeing MACs that aren't whitelisted broadcasting. So steal a valid AP MAC address, ideally from another AP far away from where you're setting up the rogue.
- **More MAC trickery:** MAC spoofing is useful to avoid tracking, but when you randomise MACs you can get some weird vendor OUIs. Pick a standard wifi vendor OUI (Cisco/Ruckus/Aerohive) etc, and randomise your MAC within that range.
- **Timing exposure:** This is tricky to get right: if you think the target might be capable of responding to a rogue attack you don't want to stick around to get caught. On the other hand, the longer you're there, the more credentials you can gather, reducing the need to return another day when they might be more prepared. Additionally, if there are multiple networks you want to target, rogue them all at once. This essentially parallelises your attack, reducing the time spent onsite.

# Corporate Wireless Network Types

A typical organisation will operate one or more wireless networks that broadly fall into the following categories:

- Internal - A wireless network that provides access the internal corporate network that is equivalent to wired access. Authentication is often performed using device authentication by itself or in combination with a username and password.
- Bring Your Own Device (BYOD) - Typically provides Internet access and sometimes limited access to internal systems such as Exchange. Authentication is often performed using only a username and password to more easily allow staff to connect their own devices.
- Guest Wireless - Provides Internet access for guests but usually has no connection to internal systems. Often no authentication is present or authentication uses a pre-shared key (PSK) which can be retrieved from reception or easily bruteforced.

# Common Attacks

## Rogue Access Point To Collect Credentials

The most commonly performed wireless attack during Red Teams is to setup rogue access point (AP) impersonating the targets wireless network to attempt to collect credentials. These attacks are most successful against wireless networks that authenticate with a username and password but do not or cannot implement other authentication checks properly. For example, mobile devices are typically not configured to correctly validate the certificate on RADIUS servers when connecting to BYOD networks which can allow a rogue AP attack to succeed.

Performing a rogue AP attack can be done using Daniel Jensen's [hostapd0zer](https://bitbucket.cybercx.com.au/projects/STASCRATCH/repos/hostapd0zer/browse) tool.

## Accessing Corporate Wireless With Stolen Credentials

If you have stolen credentials through wireless attacks or other [initial access](/display/STA/Initial+Access) you should test if these credentials are valid for directly access corporate wireless networks as this may provide an entry point to the internal network. Well configured corporate wireless networks will typically require additional identification (e.g. a device certificate) beyond just a username and password. However not all organisations adequately secure their wireless networks and it's worth the 5 minutes to test this.

## Lateral Movement From Low Privilege Wireless Networks

If you gain access to a low privilege wireless network such as the BYOD or guess wireless network it may be possible to laterally move to the internal network. This can sometimes be achieved through identifying network misconfigurations (e.g. missing firewall rules and generous routing tables) or exploitable systems.