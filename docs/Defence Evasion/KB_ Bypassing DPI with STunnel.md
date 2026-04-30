# KB: Bypassing DPI with STunnel

# Preface

This is not a silver bullet to bypass DPI (Deep Packet Inspection). Instead, this article covers the tool STunnel which can be used to bypass DPI with varying levels of effectiveness.

# TLDR;

Stunnel is a free, open source proxy that adds TLS encryption to existing clients and servers without the need to modify those programs code. This means we can run any application / protocol traffic over STunnel and encrypt it. This can be used in conjunction with certificates signed by a public cert to obfuscate traffic and bypass DPI. Running in STunnel in client mode shouldn't need any local admin privileges on Windows, however it will need to install so if app control is inplace, good luck.

# STunnel - What is it?

STunneI is an open source proxy application that has been designed for security and portability and leverages the OpenSSL library for cryptography, supporting any cryptographic algorithms it supports. STunnel is cross platform and supports install as a client or server on Windows, GNU/Linux, MacOS, Android, \*BSD, Blackberry QNX, and more.

Stunnel acts as a proxy that wraps traffic from other applications in TLS or SSL. Primarily designed to proxy plaintext application traffic over a network wrapped in TLS to encrypt the traffic. For example, STunnel allows users to encrypt FTP or Telnet traffic.

The architecutre for STunnel is that of a client and server model. The server runs on the host which is hosting the application server such as an SSH server, FTP server, or an HTTP server.

# DPI - What is it?

DPI or Deep Packet Inspection is a "next generation firewall" feature that filters and manages network traffic. Standard packet inspection typically only looks at packet headers such as who the sender of the packet is, what port it is connecting to, and who the reciever of the packet is. DPI goes one step further and opens up the packet to understand what is actually being sent to the receiver.

DPI can do a few fancy things such as:

- **Signature Matching:** Comparing the packet content against a database of known threats (like malware or specific exploit strings).
- **Protocol Anomaly Detection:** Identifying traffic that claims to be one thing (e.g., HTTP) but behaves like another (e.g., a peer-to-peer file sharing protocol).
- **Application Recognition:** Identifying exactly which application generated the traffic (e.g., distinguishing between a Facebook message and a YouTube video stream).

Deep Packet Inspection goes beyond standard port and protocol checking. It actively parses packet payloads, matching known malware signatures, protocol non-compliance, and statistical anomalies to block unauthorized network traffic effectively. In really fancy environments, it is possible to install a certificate on endpoints that allows the firewall to read encrypted traffic, much like using the Burp cert allows us to view cleartext HTTPS traffic. This setup creates some real headaches to bypass and likely will not work with STunnel.

# Why Encapsulate Traffic?

Encapsulating our traffic in TLS helps in three main ways:

- **Evade Signatures:** Hide the true payload structure of C2 frameworks (e.g., Cobalt Strike, Metasploit) from intrusion detection sensors.
- **Bypass Restrictions:** Traverse outbound corporate firewalls that strictly restrict all traffic to HTTP and HTTPS protocols. Prevent “Next-Gen” Firewalls from successfully enforcing application-layer protocol controls.
- **Blend In:** Conceal activities within the massive, daily volume of normal corporate TLS traffic.

![](404329c76c9c3d5dd06118c0ffa0860cea0aa7762211d526d64ad548840b46e4)

(Image is AI generated)

# Setup

So now we understand what STunnel is and what DPI is, how do we setup a tunnel that can bypass DPI? The first step is setting up certificates.

## Getting Certified.

DPI aint no fool, and if it sees you trying to send out encrypted traffic over the internet with a self signed certificate, its not going to allow it. So, if we cannot create our own cert to encrypt our traffic, we offshore the issue to Let's Encrypt and Certbot.

By using a public and trusted CA, we are a lot less likely to get flagged as malicious and blend in as regular TLS traffic. To do this, we can use the free CA Let's Encrypt and the Certbot tool to automagically create and install our certificates for us.

There are a few ways to do this, this guide covers the installation of Certbot using PIP and NGINX.

### Generating and installing certificates (Run on Server)

```
# Install dependencies
$ sudo apt update
$ sudo apt install python3 python3-dev python3-venv libaugeas-dev gcc
# Create and setup a python VENV
$ sudo python3 -m venv /opt/certbot/
$ sudo /opt/certbot/bin/pip install --upgrade pip
# Install Certbot
$ sudo /opt/certbot/bin/pip install certbot certbot-nginx
# Prepare the Certbot command
$ sudo ln -s /opt/certbot/bin/certbot /usr/local/bin/certbot
# Run Certbot
$ sudo certbot --nginx
```

## Setup the STunnel Server

Now that we have generated the certificate needed to encrypt traffic over our tunnel, we can actually create the exit point for our tunnel, the server.

The main things for configuration here are the port that the server will be listening on, this is what the STunnel server will be connecting over the internet to. A good place to start is port 443. The next item is the port the application we are tunneling to is listening on. For SSH this would be 22, for HTTP this would be 80, etc, etc.

The last component for the configuration is the certificate files. In this case we need the fullchain.pem file and the privkey.pem file. The directory for these will be wherever Certbot installed them.

### Installation and Configuration of STunnel Server

```
# Install STunnel
$ sudo apt update 
$ sudo apt install stunnel4 -y
# Create the STunnel configuration
$ sudo nano /etc/stunnel/stunnel.conf
# Insert the following
pid = /var/run/stunnel4/stunnel.pid 
cert = /etc/letsencrypt/live/yourdomain.com/fullchain.pem 
key = /etc/letsencrypt/live/yourdomain.com/privkey.pem 
client = no 
[my_secure_tunnel] 
accept = 443 
connect = 127.0.0.1:22
# Restart STunnel
$ sudo systemctl restart stunnel4
```

If you for some reason receive an error around the pid. Just remove that line and run STunnel as an application instead of as a service and kill the process when you need to terminate it. I have no idea why this happens, it was something I observed during the setup of someone else's tunnel.

## Setup the STunnel Client

Now that we have the server setup, we need something to connect to it with, the client.

The following installation steps cover how to install on a Debian based system, if you are installing on Windows, download the client here: <https://www.stunnel.org/downloads.html>. The configuration file can be found by right clicking on the STunnel application in the "hidden icons" bar in the taskbar. The configuration format is exactly the same.

### Installation and configuration of the STunnel Client

```
# Install STunnel
$ sudo apt update 
$ sudo apt install stunnel4 -y
# Create the STunnel configuration
$ sudo nano /etc/stunnel/stunnel.conf
# Insert the following
client = yes 
[my_secure_tunnel_client] 
accept = 127.0.0.1:2222
connect = SERVER_IP:443
# Restart STunnel
$ sudo systemctl restart stunnel4
```

The "accept" variable should be set to the port that the application is running on locally. This will need to be higher that 1024 if not running as Local Admin. For example, if you want to ssh you could set it to port 2222 and then ssh to localhost on that port on the local host. This would then forward that traffic to the STunnel client, which would then forward that over port 443 to the STunnel server, which would then forward that data to port 22 on the server.

For example, to connect to an SSH server running on the remote host from the client host: `ssh -p 8080 adversary@127.0.0.1`

# Closing notes,

Hopefully this was understandable, if not, please feel free to reach out to me (Jacob Eichner). I warmly welcome constructive criticism so please let me know what I can do to uplift this.

This was page was built off the back of a presentation I gave to STA SA/NT. The slides can be viewed here:

![](92ebbe3a7b8cc9a841abaaff6e98fa12db9215ee6b5e8d46934a861fa3d14e49)