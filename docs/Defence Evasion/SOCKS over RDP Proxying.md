# SOCKS over RDP Proxying

# Table of Contents

- [Overview](#SOCKSoverRDPProxying-Overview)
- [Alternative Protocol Tunneling](#SOCKSoverRDPProxying-AlternativeProtocolTunneling)
- [Guides](#SOCKSoverRDPProxying-Guides)
  - [SocksOverRDP](#SOCKSoverRDPProxying-SocksOverRDP)
- [Related Content](#SOCKSoverRDPProxying-RelatedContent)

# Overview

Dynamic Virtual Channels (DVC) exist within the RDP protocol, allowing for a range of different functionality (i.e. clipboard sharing).

![](d8d920f4c33f13f3c042aed6732408fa96621cb234185af3b41dea6424065492)

There are range of pre-existing tooling that exists (i.e. <https://github.com/nccgroup/SocksOverRDP/>) that leverage DVC to perform SOCKS over RDP tunnelling. This tooling typically uses a client-server model:

- A .dll is registered on the client computer (the computer connecting to the server via remote desktop protocol), .dll is loaded every time the microsoft remote desktop client (mstsc.exe) is launched,
- A server executable (.exe) which is executed on the RDP server side.

# Alternative Protocol Tunneling

And sometimes we just can't use SSH at all, in those cases we can turn to other capabilities.

- [StinkyShoes](https://bitbucket.cybercx.com.au/projects/STATOOLS/repos/stinkyshoes/browse) (SOCKS over HTTPS)
- [SOCKS over SSH Proxying](/display/STA/SOCKS+over+SSH+Proxying)
- Microsoft Dev Tunnel (HTTPS)
- ngrok
- ligolo
- chisel
- cloudflared
- *insert a SD-WAN capability here (i.e. wireguard/tailscale)*
- *insert a C2 capability here*

# Guides

OPSEC Note

These are not stealthy techniques, the compiled executables are well-signatured.

## SocksOverRDP

Check out this TechTalk about how to perform SOCKS over RDP within an internal environment, then using TLS tunnel to establish a 2nd hop back to the attacker endpoint.

[NSW TechTalks - Presentation Session - December 2024 - Socks over RDP & DevTunnels.mp4](https://mxwservices-my.sharepoint.com/:v:/r/personal/mstiles_cybercx_com/Documents/Recordings/STA%20TechTalks%20-%20NSW/NSW%20TechTalks%20-%20Presentation%20Session%20-%20%20December%202024%20-%20Socks%20over%20RDP%20%26%20DevTunnels.mp4?csf=1&web=1&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=Sc0hzG)

![](e6adeb90873c98f8e00463b84227d5182c4d781913748db9f95a8f8be1a00cda)

1. Download the release from the GitHub repository, [https://github.com/nccgroup/SocksOverRDP/releases](https://github.com/nccgroup/SocksOverRDP/releases](https://github.com/nccgroup/SocksOverRDP/releases))
2. Register the DLL:  

   ```
   regsvr32.exe SocksOverRDP-Plugin.dll
   ```

   ![](c95f0d983469e287a31560e1d709f77497e5f2b3e54a3a88a17558bba3c7beac)
3. Connect to the RDP server, using `mstsc.exe`
4. Transfer server component to the RDP server, then invoke.   

   The SOCKS Proxy service will not start listening on the client-side until the server component is invoked.

     

   ![](6b3e33b34e16cf4de122c66db44a8711173f8494358cd366bb8ef6a009b62298)
5. Setup Proxifier, it comes with a 31 day trial: <https://www.proxifier.com/>
6. Configure proxifer to use the SSH tunnel  

   ```
   Proxifier > Profile > Proxy Servers > Add... > Address (127.0.0.1) > Port (1080) > Protocol (SOCKS Version 5) > Ok
   ```
7. Configure the proxy rules  

   `88;123;135;137;138;139;389;445;636;3268;3269;3389;5985;5986;9389;53`

   ```
   Proxifier > Profile > Proxification Rules > Add... > Name (AD Ports) > Target ports (88;123;135;137;138;139;389;445;636;3268;3269;3389;5985;5986;9389) > Action (Proxy) > Ok (Ports updated from screenshot)
   ```
8. asdasd

#### DNS Tunneling Setup

All of the below pertains to your DNS server.

dnschef is used to setup DNS server on the local system and redirect all communication through the explicit remote SSH tunnel configured at the top of this page.

Do **NOT** tunnel DNS through proxifier, let dnschef do it's thing. I.e. in Proxifier untick "Automatically discover DNS settings" and untick "Resolve hostnames through the proxy"

1. Download and install python3 on windows
2. Download and unpack dnschef, <https://github.com/iphelix/dnschef>
3. Launch an administrative PowerShell terminal, then use the below command to launch dnschef

   ```
   python dnschef.py --nameservers 127.0.0.1#8888#tcp
   ```

   ![](30859d165b25a2117192b6c8b4122e75c9425317291a02f6a5ba12d59303f9f6)
4. Add these DNS settings

   ![](a49eda8805cde1f53b1c89cf451b13ba1a06cf2169a6d4891ca619e9805304b1)

   ```
   Win + R > ncpa.cpl > Right Click Adapter > Properties > Internet Protocol Version 4 > Properties > Advanced... > DNS > Append these DNS suffixes > Add... > FQDN.local > Add > Ok > Ok > Ok 
   ```

Perform a dryrun to validate that the steps have been completed successfully. As shown in the below dry run, we were success in doing forward (FQDN and NETBIOS) and reverse DNS resolution into the target environment.

![](8e77e35fa70f81be0dfd0b18881efbb3cb106d87f2430a742f77494b36c43af0)

You will need to include DNS tunneling for various activities, such as:

- Running snaffler over a SSH tunnel
- Session enumeration with sharphound

# Related Content

**Content by label**

There is no content with the specified labels