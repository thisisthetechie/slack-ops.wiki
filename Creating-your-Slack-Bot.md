Before you can deploy your bot, you will need to create a Slack App to "host" it. This is a straightforward process, but you need to have the right permission within your Slack Workspace before continuing.

For initial testing purposes, it is strongly recommend you either deploy to a personal workspace, or create a new workspace specifically for testing. 

## Creating your SlackOps Bot
To create your SlackOps Bot, head on over to [https://api.slack.com/](https://api.slack.com/) and click on **Your Apps**. 

Now, go ahead and click **New App** to create your new Bot and select **From Manifest**. Choose the Workspace you wish to install into (or sign into a different workspace if you're not in the right one) and click **Next**.

You can now enter the contents of `/application/src/manifest.yml` into the window and click **Next**.

Confirm your scopes, features and redirect URL (it will read "example.com" - don't worry, we'll change that later but we can't actually spin up the Bot until we have a bot token). Now click **Create**.

**Congratulations!** You now have a new Slack App. You can customise this to your hearts content, but for now let's just grab the **Signing Secret** value. This will be used later as the SLACK_SIGNING_SECRET environment variable.

## Installing in your Workspace
Next up, you will need to install the App into your Slack Workspace. This is as simple as clicking the **Install to Workspace** button and following the instructions. I recommend installing the app into a public channel where Ops Notifications are consumed by your users.

Once it's installed in your workspace, you can head on over to **OAuth & Perissions** on the left menu and collect your **Bot User OAuth Token** which will be used later as the SLACK_BOT_TOKEN environment variable.

You should now have all the basics that you need to spin up your SlackOps Bot and have it connect with your Slack Workspace. 



