# This is Slack Ops
ChatOps (and, indeed, SlackOps) isn't anything new - but the barrier to entry can be just the time it might take to sit down and get a working bot ready that you can trust.

This is the basis of this project, a basic Slack Bot can perform basic Operations Tasks on demand from within Slack.

## Features
This project includes a basic Slack Bot, written in Python (located in the `/application` folder) that can, when hosted, be installed into Slack and provide request resolution for basic tasks such as creating new resource groups, adding permissions and other simple requests that users may not have permission to do, or by the action of funneling request are fully standardised.

The backend to the Bot is currently Azure DevOps Pipelines. Setting up the relevant pipelines allows the Slack Bot to trigger a Pipeline Run with the information provided, and the user (and Ops) then receive updates based on the request progress via Slack. 

There are also Scheduled Tasks that can be configured to run on a schedule. For instance, to provide a list of On-Call Engineers over the next week, or to remove temporary permissions created via the service. 