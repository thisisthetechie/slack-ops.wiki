# Running the Slack Bot
The Slack Bot can either run as a stand-alone Python Endpoint, or can be built using the Dockerfile included. It's not fancy, it just needs to run somewhere. 

By default, it will run on port 3000 (but if you set an environment variable for `PORT` you can use whatever port you want).

## Environment Variables

SlackOps requries the following Environment Variables:

### SLACK_SIGNING_SECRET
This is the Signing Secret you get when you [create your SlackOps Bot](https://github.com/thisisthetechie/slack-ops/wiki/Creating-your-Slack-Bot#creating-your-slackops-bot).

### SLACK_BOT_TOKEN
This is the Slack Bot Token you get when you [install your SlackOps Bot](https://github.com/thisisthetechie/slack-ops/wiki/Creating-your-Slack-Bot#installing-in-your-workspace) into your workspace.

### DEVOPS_TOKEN
In order to authenticate with Azure DevOps Pipelines, you need to include the Bearer Token for an Azure DevOps PAT (or similar).

### ORGANIZATION
The name of the Azure DevOps Organization (this is used to generate the URL to talk to).

### ORGANIZATION_ID
The ID of the Azure DevOps Organization.

### Project
The Azure DevOps Project (this, again, is used to generate the URL to talk to).

### OPS_CHANNEL
A channel ID (not name) that the Slack Bot can use for general notifications (if needed).

### OPS_PRIVATE_CHANNEL
A channel ID (not name) where Ops Requests will go to (must be private, and the bot must be added to it).

### APP_VERSION
Erm, well, it's a version identifier on the home page (so you can see easily what version you are running). It's probably best to have this come from a Build ID or similar, but haven't yet got around to doing that part. 

# First run of your SlackOps Bot
For the first run, simply spin up your Container (you built the container, right?) or run `slackops.py` in debug mode with at least a nominal value available as Environment Variables (except for the core SLACK variables you got from creating and installing the App). This should then wait for traffic from Slack (on port 3000 by default, natch).

You will need to have a public route to the SlackOps Bot (by default, it does not use Socket Mode - but if you wish to develop with that enabled I'll add some notes on how to do that). Once you have the route established, you can then go back into Slack App Configuration page at [https://api.slack.com/](https://api.slack.com/) and update the manifest to use the right route information (i.e. URL, Port, IP, however you get to the app publically) and save, reinstall and then verify the redirect URL (important).

You should now have your bot sitting pretty in Slack, and you should be able to do some of the basics - such as slash commands and see the Home Page for the App. Now you can make it look pretty, but the actual payloads won't yet work.
