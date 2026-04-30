# Setting up Purple OPS

# Table of Contents

- [Overview](#SettingupPurpleOPS-Overview)
- [Deployment](#SettingupPurpleOPS-Deployment)
- [Initialising](#SettingupPurpleOPS-Initialising)
  - [Login with the admin account](#SettingupPurpleOPS-Loginwiththeadminaccount)
  - [Setup Exercise Plan](#SettingupPurpleOPS-SetupExercisePlan)
  - [Setup participant accounts](#SettingupPurpleOPS-Setupparticipantaccounts)
  - [Finalise Network Access](#SettingupPurpleOPS-FinaliseNetworkAccess)
- [Final Touches](#SettingupPurpleOPS-FinalTouches)
  - [Kick off the nightly backups](#SettingupPurpleOPS-Kickoffthenightlybackups)
  - [Add initial testcase metadata](#SettingupPurpleOPS-Addinitialtestcasemetadata)
  - [Generate an initial report](#SettingupPurpleOPS-Generateaninitialreport)
- [Troubleshooting](#SettingupPurpleOPS-Troubleshooting)
  - [No such container: purpleops](#SettingupPurpleOPS-Nosuchcontainer:purpleops)

# Overview

[PurpleOps](https://purpleops.app) is a web app for planning, documenting, tracking and reporting TTPs during Purple Team engagements.

It was also publicly open sourced at [BlackHat USA 2023](https://www.blackhat.com/us-23/arsenal/schedule/#purpleops---a-simple-tool-to-help-track-and-share-purple-team-data-31758)!

It's a beta app, we can't be certain that there aren't bugs that threaten data and intellectual property integrity, do not open 443 to the internet, configure it on an IP allow-list basis.

# Deployment

Pick a deployment plan

This method is the preferred method for running [Purple Team](/display/STA/Purple+Team) exercises:

1. Use the deploy form (linked in the "Deploy Form" tab of the pumpkin chat)
2. Go to [initialising](#SettingupPurpleOPS-initialising)

### Deploying a self-hosted instance

This method is great for bespoke projects where the customer wants testing activity to be tracked, as it allows us to capture the timeline, whether there were controls in place and whether the activity was even detected.

1. Deploy a Kali DYO box, using the [Deploy Your Own (Cloud) Remote Infrastructure](/display/STA/Deploy+Your+Own+%28Cloud%29+Remote+Infrastructure) guide
2. Install the required packages  

   ```
   sudo apt update
   sudo apt install docker.io docker-compose
   ```
3. Download the latest copy of PurpleOps from github  

   ```
   cd ~
   sudo git clone https://github.com/CyberCX-STA/PurpleOps
   ```
4. Perform first launch  

   ```
   cd ~/PurpleOps
   sudo docker-compose up
   ```
5. Create a systemd unit file  

   ```
   sudo nano /etc/systemd/system/purpleops.service
   ```
6. Paste the following content into the unit file  

   ```
   [Unit]
   Description=PurpleOps Server
   After=docker.service
   Requires=docker.service
   
   [Service]
   Type=simple
   Restart=always
   RestartSec=1
   User=root
   WorkingDirectory=~/PurpleOps
   ExecStart=/usr/bin/docker-compose up
   ExecStop=/usr/bin/docker-compose down
   
   [Install]
   WantedBy=multi-user.target
   ```
7. Restart systemd  

   ```
   sudo systemctl daemon-reload
   ```
8. Check status, start and enable the PurpleOps service  

   When running the `sudo systemctl status purpleops.service`  command for the first time, the output should similar to the following; once running start for the first time.

   **check service status prior to initial launch**

   ```
   sudo systemctl status purpleops.service
   ○ purpleops.service - PurpleOps Server
        Loaded: loaded (/etc/systemd/system/purpleops.service; disabled; preset: disabled)
        Active: inactive (dead)
   ```

     
     

   ```
   sudo systemctl status purpleops.service
   sudo systemctl start purpleops.service
   sudo systemctl enable purpleops.service
   ```

     
   A successful launch should see TCP/5000 open on the localhost.  

   ```
   ss -antp
   ```

# Initialising

This section covers the first time login, setting up the exercise and on-boarding the participates.

## Login with the admin account

1. SSH to the box and give yourself 443 access:

   ```
   chmod 600 [PATH/TO/SSH/KEY]
   ssh-add [PATH/TO/SSH/KEY]
   ssh -l [firstname] [HOSTNAME]
   sudo ufw insert 1 allow from YOUR_IP_HERE to any port 443 comment '@me'
   sudo ufw status numbered
   ```
2. Your creds are U: `admin@purpleops.com`  P: `ADMIN_PWD`  in`:`

   ```
   sudo docker logs --since=24h purpleops | grep Created
   ```
3. Log into the Purple OPs web portal using the admin credentials creations. (**Note:** You will be prompted to change the password and setup Multi-Factor Authentication on first-time login)

## Setup Exercise Plan

There are 3 main exercise plans to choose from, choose the  most appriorpate for your engagement.

guidance

If we have sold an exercise where we are to simulate a specific threat actor group, then don't import the CyberCX standard collection.

This option is appriorpate for when we've sold an objective-based, or free-form Purple Team exercises.

1. Download the CyberCX collection from [Bitbucket](/display/STA/Bitbucket)  
   <https://bitbucket.cybercx.com.au/projects/PTPRIV/repos/purple_campaign/browse>  

   Ping the service lead if you do not have access to the access controlled Bitbucket location.
2. Create a blank assessment  

   ![](22d40ad69ed2c80dfb15f2f0838993d9dc7da27c484b27b0839f2ab1819b1e04)
3. Import the collection as a campaign template  

   ![](f7b25a9acd77f140476ba6ab46f7def497f940a921891c829097fe042ce098df)

This option is appriorpate for when we've sold an exercise where we simulate a specific threat actor group that the customer is concerned about.

## Setup participant accounts

Guidance

It is recommended to use the person's business email address as their username for simplicity.

1. Setup a dedicated red team account for each red team member, give them the Red & Admin roles as required.
2. Setup a dedicated blue team account for each blue team member, give them the blue roles only, and assign to the assessment
3. Setup a specator account as and when required, and assign to the assessment
4. Distribute account credentials using an appriorpate method (ie direct teams message)

```
Hi,
 
This is your Purple OPs password for the upcoming exercise,
You will need to change your password and setup MFA on the 1st login.
 
URL:      [ENTER YOUR RED-VS-BLUE.TEAM URL]
USERNAME: (your business email address)
PASSWORD: [PASSWORD]

Please let me know if you have issues accessing the web portal.
```

## Finalise Network Access

Users will be blocked from access the web portal until their source IP address have been added to the firewall rule on the instance server.

Note from the author

I like to share the credentials before setting up the network access because I find that customer can be pretty unresponsive to the "please give us your IP addresses" in the pre-engagement conversations; they are much more eager to hand over the information when they can't access something.

1. SSH to the instance server

   ```
   chmod 600 [PATH/TO/SSH/KEY]
   ssh-add [PATH/TO/SSH/KEY]
   ssh -l [firstname] [HOSTNAME]
   ```
2. Add new rule  

   ```
   sudo ufw insert 1 allow from [IP ADDRESS] to any port 443 comment '[ADD RULE COMMENT]'
   ```

     

   Example

   ```
   sudo ufw insert 1 allow from 27.32.139.100 to any port 443 comment 'CyberCX STA NSW'
   ```
3. Valdiate changes  

   ```
   sudo ufw status numbered
   ```

# Final Touches

## Kick off the nightly backups

1. SSH to the instance server

   ```
   chmod 600 [PATH/TO/SSH/KEY]
   ssh-add [PATH/TO/SSH/KEY]
   ssh -l [firstname] [HOSTNAME]
   ```
2. Execute the backup script  

   ```
   sudo /opt/purpleops/ccx-backup.sh
   ```

     

   ![](d13120099b929e17f574018d79a07517580e7258e10434720c4d0c1686fef427)

## Add initial testcase metadata

There is a range of metadata for testcases that can be pre-seeded, this helps us have consistency from the beginning.

- Adding a N/A for `source`  ***AND*** `destination` for when a given testcase is locally contained,
- Adding a N/A for `tools` ,
- Adding a N/A for `controls` ,
- Adding known security controls based on pre-engagement discussions for `controls` ,
- ***(optional)*** Add tags for data management
  - A red TODO tag
  - A blue TODO tag
  - A green completed tag
  - A logged tag
  - A missed tag
  - A prevented tag
  - A failed tag
  - A LoTL tag
  - A adversary-brought tool (ABT) tag
  - A privileged tag
  - A non-privileged tag

To do this, create a blank testcase, add in the tags, save, then delete the blank testcase.

## Generate an initial report

Note from the author

I like to generate a report before the exercise begins which i can use to drop my notes (ie build out the attack path, or added observed findings to the appendix) during the course of the exercise rather than attempting to remember the ins and outs of a month long project.

***#reportasyougo***

# Troubleshooting

## No such container: purpleops

```
Error response from daemon: No such container: purpleops
```

The above error means that the docker container failed to start for some reason, the solution is to connect via SSH and manually start the container.

```
sudo su
cd /opt/purpleops/
docker-compose up -d
```