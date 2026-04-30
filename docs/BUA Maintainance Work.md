# BUA Maintainance Work

![](82239c05d68b1a73d8e55cafcd0a7c1840c9c9f71d7c73ef7df379df9b4159ab)sudo gitlab-ctl reconfigure

All pets come with responsibilities, including pet servers. The ASG gitlab server is currently no exception (until we are allowed to move to a SaaS instance). So the following needs to be done on a regular basis.

## TLS Cert renewals

Every 3 months (or when Ross complains). Its pretty straight forward`, sudo gitlab-ctl reconfigure`

1. Add a ANY/80,443 rule to the Azure security group, LE does not have a static list of IP's they use so we need to do this when we renew the certs.
2. Ssh into the gitlab server using an acceptable key `ssh -i <asg loaded key> asguser@<gitlab server>` .
3. Run `sudo gitlab-ctl reconfigure` this will kick of the renewal process using the gitlab-cli, if it fails please check step 1.![](3bef163ee361a498ec8a8953660f68d32e1fb183a9d994a39e19b93d72fa09a5)
4. Check the certs to see if it all worked as expected.
5. **Delete**  the ANY/80,443 Azure security group rule.
6. Wait 3 months, it will expire again.

## Gitlab updates

The ASG gitlab is based on the Bitnami Azure store image so in theory updates are easy.

1. Ssh into the gitlab server using an acceptable key `ssh -i <asg loaded key> asguser@<gitlab server>` .
2. Run `sudo gitlab-ctl reconfigure` this will prepare/ensure that we are in a good state for the update (if the TLS certs renewal fail thats ok, just ignore it)
3. Run `sudo apt update` and `sudo apt install gitlab-ee` if all when well you should be greeted by  
   ![](7559285cdbe0f78046753fd69fa31f566da21dc0cfedfb6e3f5771f0b99b9aa8)
4. Lastly bounce the gitlab services by running `sudo gitlab-ctl restart` (at this point I found praying to be useful)
5. Done

If you've skipped i few updates you might have to apt to incrementally install major versions until you get to the latest.