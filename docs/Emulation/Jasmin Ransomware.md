# Jasmin Ransomware

Jasmin is a ransomware emulation tool that is open source. It was originally written by @codesiddhant. Jasmin is designed to be operated in a Threat Emulation exercise. As such, it is more or less a clone of WannaCrypt, but without the self spreading capability.

**Prerequisites**

Win 10 virtual machine with VS community 2019 installed.

checkout the repo <https://bitbucket.cybercx.com.au/projects/STASCRATCH/repos/jasmin-ransomware>

**Preparing to build**

Because ransomware is "born evil", Microsoft Defender will not allow you to compile the encryptor payload - it gets removed from disk midway through the build process; so we need to neuter Defender.

1. type tamper into the search box of the start menu; click the top result or just hit enter.
2. disable anti-tamper protection
3. Disable everything else on the page:
4. Realtime protection: set to off
5. Cloud delivered Protection: set to off
6. Automatic sample submission: set to off  
     
   Places in the code you need to touch:

**Jasmin encrypter/Program.cs**

1. Line 34 - enter the address of your c2. hostname or ip
2. Line 279 - string array[] of filetypes to encrypt
3. Line 284 - edit this depending on whether you want to encrypt or skip the c: drive. note as SYSTEM the encryptor can get trapped in an infinite loop under c:\windows. I'm going to try and put in a blacklist feature for paths to avoid this.
4. Line 445 -edit arraybytes[] and set a random saltBytes

**Jasmin Decryptor/mainform.cs**  
Line 548 -edit arraybytes[] set to the same values as the encryptor

Follow the setup guide here: <https://bitbucket.cybercx.com.au/projects/STASCRATCH/repos/jasmin-ransomware/browse>

**Configuring the webserver**

you'll want to edit the web\ panel/database/jasmin\_db.sql and set your own username and password.

**On a ubuntu 20.04 box, issue the following commands:**

**#apt update**

**#apt install apache2**

**#apt install mariadb-server**

**#apt install php7**

**#mv web\ panel/\* /var/www/html**

**#chown -R www-data /var/www/html**

**this will stand up the webserver on port 80, however serious uses merit the use of https.**

If you haven't patched out the exclusion of c: drive and would like the encryptor to encrypt a specific folder on it, you can use subst.exe like this: subst c:\users\insomniac d:

now dir d: lists the contents of the folder. for all users. there is probably a privesc to be had through subst abuse...

**USING THE DECRYPTOR**

ON THE WEB DASHBOARD YOU WILL FIND A LIST OF MACHINES INFECTED. EACH ONE SHOULD HAVE a decryption key download link. this file is very small (only 24 bytes) and is just the aes key used to encrypt the files on that machine.

![](66ca3587cec24e74c23eb7c9f39243c8ee1ccf0df1f2f251d654556b2ee86b8c)

Copy the decryptor to the target host and open the .flora file with it. if everything checks out you should get a nice big "Decrypt" button in the center of the screen. click it.