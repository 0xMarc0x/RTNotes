# Setting up detection lab

# Table of Contents

- [Overview](#Settingupdetectionlab-Overview)
- [FAQ](#Settingupdetectionlab-FAQ)
- [Software](#Settingupdetectionlab-Software)
- [Guides](#Settingupdetectionlab-Guides)
  - [Host](#Settingupdetectionlab-Host)
  - [SIEM Endpoint](#Settingupdetectionlab-SIEMEndpoint)
  - [Endpoint Setup](#Settingupdetectionlab-EndpointSetup)
- [Troubleshooting](#Settingupdetectionlab-Troubleshooting)
- [Related Content](#Settingupdetectionlab-RelatedContent)

# Overview

![](c0ee1c14265e24f27b09d18954ea6f924d7b38b7a4f2188206a2e8c0a91f7704)

***Ever wanted to run a detection lab?** **Can't setup [purplelab](https://github.com/Krook9d/PurpleLab/) due to nested virtualisation?***

What is a detection lab?

A **detection lab** is a controlled environment where simulated attacks and test defenses safely in order to improve detection and defense evasion capabilities.

This page serves as a guide for STA to setup a completely free 2-server detection lab on their machines locally.

In this lab the Windows endpoint will forward its Windows Event and Sysmon logs, using winlogbeat, to the SIEM (elasticsearch), running on the Linux server.

Kibana is then used to view the forwarded logs.

The detection lab can be expanded by adding additional endpoints (the recommended add is a domain controller).

# FAQ

1. **Does this come with an EDR capability?**  
   EDR cap not included, good old-trusty Windows Defender. But nothing is stopping you from bring your own EDR cap. (ie paid/trials/foss - <https://github.com/dobin/RedEdr>)
2. **Does this come with an Application Control capability?**  
   AppCtrl not included (see <https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/design/appcontrol-wizard>)

# Software

**General**

- VMWare Workstation

**SIEM**

- Ubuntu Server
- docker-compose
- docker
  - elasticsearch
  - kibana

**Endpoint**

- Windows 11 Enterprise evaluation
- sysmon
- <https://github.com/SwiftOnSecurity/sysmon-config/blob/master/sysmonconfig-export.xml>
- winlogbeat

# Guides

## Host

1. Build the virtual machines
2. Add a 2nd NAT interface to the SIEM virtual machine
3. After all virtual machines are built, and updates have been performed, change their network interface to the same shared hostonly interface.
4. Ensure that a DHCP server is setup on the selected hostonly interface.

The final step is not required if you intend to setup a domain controller (DC) as one the endpoints. However that DC endpoint should be built first in that case.

## SIEM Endpoint

1. Install docker  

   ```
   sudo apt update
   sudo apt install docker.io docker-compose
   ```
2. Make a directory  

   ```
   sudo mkdir -p /opt/lab
   cd /opt/lab
   ```
3. Create the docker-compose YAML file  

   ```
   sudo nano docker-compose.yml
   ```

     

   ```
   version: '2.2'
   
   services:
   
     elasticsearch:
       image: docker.elastic.co/elasticsearch/elasticsearch:8.18.8
       container_name: elasticsearch
       environment:
         - node.name=elasticsearch
         - discovery.seed_hosts=elasticsearch
         - cluster.initial_master_nodes=elasticsearch
         - cluster.name=docker-cluster
         - bootstrap.memory_lock=true
         - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
       ulimits:
         memlock:
           soft: -1
           hard: -1
       volumes:
         - esdata1:/usr/share/elasticsearch/data
       ports:
         - 9200:9200
   
     kibana:
       image: docker.elastic.co/kibana/kibana:8.18.8
       container_name: kibana
       environment:
         ELASTICSEARCH_URL: "http://elasticsearch:9200"
       ports:
         - 5601:5601
       depends_on:
         - elasticsearch
   
   volumes:
     esdata1:
       driver: local
   ```

     

   The versions of elasticsearch and kibana MUST match, you can check the current available versions here: <https://hub.docker.com/r/elastic/elasticsearch> and [https://hub.docker.com/r/elastic/k](https://hub.docker.com/r/elastic/elasticsearch)ibana
4. Build the docker containers  

   ```
   sudo docker-compose up -d
   ```
5. Open the web browser: http://127.0.0.1:5100
6. Generate an enrollment token, and submit the token  

   ```
   sudo docker exec -it elasticsearch /usr/share/elasticsearch/bin/elasticsearch-create-enrollment-token --scope kibana
   ```
7. Generate a verification token, and submit the token  

   ```
   sudo docker exec -it kibana /usr/share/kibana/bin/kibana-verification-code
   ```
8. Generate encryption keys  

   ```
   sudo docker exec -it kibana /usr/share/kibana/bin/kibana-encryption-keys generate
   ```
9. Add encryption keys to the bottom of the kibana configuration file  

   ```
   sudo docker exec -it kibana bash
   ```

     

   ```
   echo "[INSERT STRING HERE]" >> /usr/share/kibana/config/kibana.yml
   ```
10. Restart the kibana container  

    ```
    sudo docker-compose restart kibana
    ```
11. Generate a new password for the elastic account  

    ```
    sudo docker exec -it elasticsearch /usr/share/elasticsearch/bin/elasticsearch-reset-password -u elastic
    ```
12. Verify access

## Endpoint Setup

1. Download sysmon configuration from <https://github.com/SwiftOnSecurity/sysmon-config/blob/master/sysmonconfig-export.xml>
2. Download sysmon from <https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon>
3. Install sysmon  

   ```
   Sysmon64.exe -accepteula -i sysmonconfig-export.xml
   ```
4. Download winlogbeat zip from <https://www.elastic.co/downloads/beats/winlogbeat>
5. Install winlogbeat service  

   ```
   cd "C:\Program Files\Winlogbeat"
   Set-ExecutionPolicy -ExecutionPolicy Unrestricted
   .\install-service-winlogbeat.ps1
   ```
6. Install winlogbeat by unpacking the achive to `c:\program files\winlogbeat`
7. Configure winlogbeat
   1. Ensure the line `ssl.verification_mode: "none"` is in the file and is uncommented
   2. Add the generated elastic password to the `password:` line,
   3. Ensure the line `setup.dashboards.enabled: true` is uncommented
   4. Modify the `host:` line to point to the SIEM server IP address, and is uncommented
8. Validate winlogbeat can connect to the elasticsearch service  

   ```
   & 'C:\Program Files\Winlogbeat\winlogbeat.exe' test output
   ```
9. Setup the data indices  

   ```
   & 'C:\Program Files\Winlogbeat\winlogbeat.exe' setup
   ```

# Troubleshooting

# Related Content

- [Deploy Your Own Litterbox](/display/STA/Deploy+Your+Own+Litterbox)