# Setting up Jenkins

## Setting up the jenkins worker
1. Checkout the eucalyptus configuration repo ([eucalyptus.2](https://github.com/edx/configuration/tree/open-release/eucalyptus.2) or use [Edraak's PR #22](https://github.com/Edraak/configuration/pull/22)).
2. For non-Edraak users, you have to comment the step `Verify that postfix (mail server) is listening`
   in the file `playbooks/roles/jenkins_worker/tasks/test_platform_worker.yml`. to solve a bug in the `jenkins_worker` role.
3. Add the worker to your inventory (or SSH config), so Ansible can connect.
4. Make sure your configuration repo has all the requirements installed on your dev machine, typically this is done using a python virtual env (some prior-knowledge here is assumed).
3. Provision the worker using the following command: 
   `$ ansible-playbook playbooks/edx-east/jenkins_worker.yml -i inventory.ini`
4. Take an amazon machine image (AMI) for the worker.
5. Now you're done, the Jenkins-master will be configured to use this AMI to spin up worker machines on demand.

## Initial Jenkins master setup

1. Install SSL, EC2, Load Balancer
1. Install Jenkins on ubuntu machine from terminal
1. Complete installation on ui
1. Install Jenkins suggested plugins
1. Create credentials (Admin)
1. Install the following Jenkins plugins:
   1. Github authentication plugins
   1. Blue Ocean Data
1. Configure Github authentication from (Configure Global Security):
   1. go to Github organisation, and create o-Auth application
   2. fill in client id and client secret
   3. section 
   4. project based matrix authorisation 
      1. Add organisation in 
      2. check everything for the organisation only, not anonymous
      3. Save

## Setting up the cloud
1. Install Amazon EC2 plugin
1. Restart server jenkinsurl/
1. There is an error/ discard 
1. Manage jenkins/ Configure System:
  1. Add new cloud
  1. Fill in details:
    1. Create IAM user on AWS, and add policy read only, then
    1. Secret key from AWS EC2 IAM user
    1. Add to EC2 cloud
    1. Test connection until success
    1. Select region
    1. Edit policy in IAM
  1. Add AMI (on which you have configured the worker for jenkins) to cloud
    1. Select option according to needs
    1. remote user: jenkins
    1. instance cap: 22
1. configure the security group
1. give a name for the AMI
1. **Check:** Stop/Disconnect on Idle Timeout on the EC2 cloud

### Setting up the Lettuce Workers
TBD

## Setting up a github organization for project sources
1. Go to Manage Jenkins/ Configure System
2. Add Github organization to project sources
3. Owner: Edraak
      * Credentials: edraak-bot
      * Repository name pattern: .* (all)
      * Build origin branches
      * Build origin branches also filed as PRs	
4. Configure the "Orphaned Item Strategy" to your preference (we chose not to discard anything)

## AWS IAM Setup:
1. Create a policy for IAM AWS user to limit access to only one resource
1. Policy should allow access to load balancer, EC2, SSL

## Configure the organisation
* Create a new organisation
* Owner set to `Edraak`
* Scan credentials to `edraak-bot`
* Repository name pattern `.*jenkins.*`  # TOOD: Consider using something
   like: `edx-platform` instead
* Advanced: Include branches to `*`  # TODO: Consider setting it to master
* Advanced: Check all build checkboxes  # TODO: Consider choosing a more reasonable option
* Under **Orphaned Item Strategy** uncheck **Discard old items**
* Click save
* Wait for the scan

## Configure GitHub webhooks
* Go to the settings of each repository you'd like to test, and add the following webhook:     
    `https://build.edraakbeta.org/github-webhook/`
    Choose `application/json` content-type (just in case)
* Click on **Send me everything**
* Save the hook

## Integrating with Codecov.io (bumper! it doesn't work yet)
1. Go to the organisation.
2. Add a credentials domain.
3. Add a *Secret text* credential. 
  - ID: `CODECOV_TOKEN`
  - Secrete: Get it from <https://codecov.io/>
  - Description: `Codecov.io token to upload the coverage reports`
4. Save and enjoy!


## Profit!
Code and make some profit!