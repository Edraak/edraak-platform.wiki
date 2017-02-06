# Initial setup

1 - Install SSL, EC2, Load Balancer
2 - Install Jenkins on ubuntu machine from terminal
3 - Complete installation on ui
4 - Install Jenkins suggested plugins
5 - Create credentials (Admin)
6 - Install the following jenkins plugins:
  - Github authentication plugins
  - Blue Ocean Data
7 - Configur github authentication from (Confgure Global Security):
  - go to github organization, and create oauth application
  - fill in client id and client secret
  - section authorization:
    - project based matrix authorization strategy
    - Add organization in user
    - check everything for the organization only, not anonymous
    - Save


# Setting up the cloud
 1 - Install Amazon EC2 plugin
 2 - Restart server jenkinsurl/restart
 3 - There is an error/ discard it
 4 - Manage jenkins/ Configure System:
    - Add new cloud
    - Fill in details:
      - Create IAM user on AWS, and add policy read only, then
      - Secret key from AWS EC2 IAM user
      - Add to EC2 cloud
      - Test connection until success
      - Select region
      - Edit policy in IAM
    - Add AMI (on which you have configured the worker for jenkins) to cloud
      - Select option according to needs
      - remote user: jenkins
      - instance cap: 22
   5 - configure the security group
   6 - give a name for the AMI
   7 - **Check:** Stop/Disconnect on Idle Timeout on the EC2 cloud

# Setting up a github organization for project sources
  1 - Go to Manage Jenkins/ Configure System
  2 - Add Github organization to project sources
  3 - Owner: Edraak
      Credentials: edraak-bot
      Repository name pattern: .* (all)
      Build origin branches
      Build origin branches also filed as PRs	

# AWS IAM Setup:
  1 - Create a policy for IAM AWS user to limit access to only one resource
  2- Policy should allow access to load balancer, ec2, ssl

## Configure the organization
 - Create a new organization
 - Owner set to `Edraak`
 - Scan credentials to `edraak-bot`
 - Repository name pattern `.*jenkins.*`  # TOOD: Consider using something
   like: `edx-platform` instead
 - Advanced: Include branches to `*`  # TODO: Consider setting it to master
 - Advanced: Check all build checkboxes  # TODO: Consider choosing a more reasonable option
 - Click save
 - Wait for the scan

## Configure GitHub webhooks
 - Go to the settings of each repository you'd like to test,
   and add the following webhook: `https://build.edraakbeta.org/github-webhook/`
   Choose `application/json` content-type (just in case)

 - Click on **Send me everything**
 - Save the hook

## Profit!
Code and make some profit!