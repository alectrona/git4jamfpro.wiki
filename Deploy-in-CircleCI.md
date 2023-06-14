# Deploying in your CI/CD

## Deploy in CircleCI

1. Click the "Projects" menu in the left sidebar of CircleCI, find the "git4jamfpro" repo, and click "Set Up Project."
2. In the "Select your config.yml file" dialog choose the "Fastest" option (which uses our sample config.yml config file) and click "Set Up Project". 
3. The project should be created, now click "Project Settings" in the upper right.
4. Click "Environment Variables" in the left sidebar to set up all the environmental variables necessary for Jamf Pro URLs, API Users, and API Passwords. These will be the variables passed after the `--url`, `--username`, and `--password` options in the git4jamfpro.sh command(s) in your config.yml file.
5. The sample config.yml file is configured to show you how to push changes to two Jamf Pro servers. You will modify this for your number of Jamf Pro servers.