# Running the Slack Bot
The Slack Bot can either run as a stand-alone Python Endpoint, or can be built using the Dockerfile included. It's not fancy, it just needs to run somewhere. 

By default, it will run on port 3000 (but if you set an environment variable for `PORT` you can use whatever port you want).

## Environment Variables

SlackOps requries the following Environment Variables:

### SLACK_BOT_TOKEN
This is the Slack Bot Token you get when you create your slack app

### SLACK_SIGNING_SECRET
This, again, is generated when you create your slack app

### DEVOPS_TOKEN
In order to authenticate with Azure DevOps Pipelines, you need to include the Bearer Token for an Azure DevOps PAT (or similar)

### ORGANIZATION
The name of the Azure DevOps Organization (this is used to generate the URL to talk to)

### ORGANIZATION_ID
The ID of the Azure DevOps Organization

### Project
The Azure DevOps Project (this, again, is used to generate the URL to talk to)

### OPS_CHANNEL
A channel ID (not name) that the Slack Bot can use for general notifications (if needed)

### OPS_PRIVATE_CHANNEL
A channel ID (not name) where Ops Requests will go to (must be private, and the bot must be added to it)

### APP_VERSION
Erm, well, it's a version identifier on the home page (so you can see easily what version you are running). It's probably best to have this come from a Build ID or similar, but haven't yet got around to doing that part. 
