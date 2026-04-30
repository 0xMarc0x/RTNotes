# SSF Tunneling

This tool seems to be abandoned from a development point of view. Still works for what it does for now, but maybe don't get too hooked on it.

[SSF (Secure Socket Funneling)](https://securesocketfunneling.github.io/ssf/) is an SSH-like tool that uses TLS for encryption and certificates for authentication. But most critically, unlike SSH, it **supports port forwarding for both TCP and UDP services.**

Among other things, this provides a widely compatible option to use a DNS resolver through a tunnel, by making your local machine a "DNS server" which can accept and forward both UDP and TCP queries. Tools that insist on using the system resolver and UDP can now resolve names.

In theory, given the ability to make an outbound connection, it's possible to use SSF as the only tunneling tool. Doing this securely requires you to generate and trust your own certificates for authentication.

The first time I used this I was in a hurry and used an existing SSH tunnel to provide the authentication/security, then just used SSF's default certs within the SSH tunnel. Someone else might want to document the SSF-only approach.

Very quick setup using SSF-over-SSH and the binary packages from <https://securesocketfunneling.github.io/ssf/#download>:

**Host in customer network**

```
# SSH to external system and allow remote end to connect back to a local port (38380 in this case, can be anything)
ssh -4 -N -R 38380:localhost:38380 tunnel@EXTERNALSYSTEM

# SSF listener for remote system to connect into over SSH tunnel
ssfd -l 127.0.0.1 -p 38380
```

**Attack host on internet**

```
# Connect to SSF listener and set up port forwards:
#  -D 1080               SOCKS proxy for proxychains
#  -L 53:192.0.2.10:53   TCP 53 to internal domain controller for DNS
#  -U 53:192.0.2.10:53   UDP 53 to internal domain controller for DNS
ssf -D 1080 -L 53:192.0.2.10:53 -U 53:192.0.2.10:53 -p 38380 127.0.0.1
```

If using an SSF-only approach:

- Use proper certificates, because now you need the authentication in SSF.
- You probably need to run the listener on the internet, and the client config on the internal host.
- All the forwarding switches change to indicate the reverse direction:
  - SOCKS from `-D` to `-F`
  - TCP from `-L` to `-R`
  - UDP from `-U` to `-V`

Detailed config info is at <https://securesocketfunneling.github.io/ssf/#how-to-configure>, and there are feature-specific pages in the Tutorial section.