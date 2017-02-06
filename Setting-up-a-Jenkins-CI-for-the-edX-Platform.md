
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

**Check:** Stop/Disconnect on Idle Timeout on the EC2 cloud
