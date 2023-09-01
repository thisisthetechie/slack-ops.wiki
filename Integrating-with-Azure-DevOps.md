Assuming you've been following along, you should now have a working SlackOps Bot that you can use to bring up slash commands and modal dialogues with some validating text inputs (that may or may not work properly).

Now you need to integrate this with Azure DevOps to get the payloads working. 

# Create your Azure Project
The first thing you will need to do is create a new Azure DevOps Project, and give the following information to your SlackOps Bot via the relevant Environment Variables:

* Organization Name (typically the bit after `dev.azure.com/`)
* Project Name (you will have chosen this when you created the Project)
* Azure DevOps Bearer Token (you will have to sort this out yourself, either a PAT token auth string or similar)

### Service Connection
You will need to create a Pipeline Service Connection in order for the scripts to be able to perform the required tasks.

### Variable Groups

By default I create a number of variable groups to hold specific items, usually when deploying to multiple environments, subscriptions, locations etc. That's probably overkill for this project, but there are some variables that are required *just make sure that the list of Variable Groups you prefer to use is correct within your pipeline yml files*.

### Required Variables
* **service_connection_name**

This contains the name of the service connection you have created in the previous step

* **slack-bot-token**

This contains the Slack Bot Token, obviously it's best kept secret (and you probably have it in a Key Vault, right?)

* **channel**

This is the ID of the **private** channel where Ops Request Approvals will go to 

* **icon_approved**

The icon to use for approved requests (e.g. :thumbsup: `thumbsup`)

* **icon_rejected**

The icon to use for rejected requests (e.g. :thumbsdown: `thumbsdown`)

* **icon_failed**

The icon to use for failed requests (e.g. :x: `x`)

* **icon_processing**

The icon to use for approved requests (e.g. :repeat: `repeat`)

* **icon_complete**

The icon to use for completed requests (e.g. :white_check_mark: `white_check_mark`)

![](https://github.com/thisisthetechie/slack-ops/blob/main/screenshots/variables.png)

# Import the Code
This whole project was developed within Azure DevOps, so your first step should be to import SlackOps into your default repo in your new Azure DevOps Project. 

# Create your first Pipeline
There is a bit of a setup for the Pipelines as they need to have a couple of specific Variables adding that can be overwritten when running the pipeline. Sadly, this is not something that can be handled within the YML for... Reasons... But with that in mind, there is a basic "Create Pipeline" task that can be used to simplify that and ensure bits aren't forgotten.

First, edit the permissions on your pipeline's root to allow your Build Agent the ability to **Edit Build Pipeline**

![](https://github.com/thisisthetechie/slack-ops/blob/main/screenshots/edit_build_pipeline.png?raw=true)

Create a new Build Pipeline, selecting the yml file at `/user-requests/create-new-request.yml`.

Next, use this Pipeline to create the Hello World pipeline (`/user-requests/templates/hello_world.yml`) using the "User Requests" type.

![](https://github.com/thisisthetechie/slack-ops/blob/main/screenshots/create_pipeline.png?raw=true)

That's pretty much it, the **Hello World** pipeline is ready to rock. Make sure to capture the Pipeline ID and update your **Hello World** request type in `/application/src/request_types.py`.

# Customising Pipelines
There is a basic system to the Pipelines and this is designed to make things as simple as possible to add new requests.

Without going into much detail, as a quick glance should be enough to understand the makeup of a request pipeline, a new pipeline will consist of 2 files:
* The Script (currently Powershell) to perform the tasks 
* The Pipeline YML to pass the script into the Request Pathway

### The Script
The Script has some key elements, such as carrying an "Output" variable that can be sent to the end user on completion of the request (if successful), but is mostly about actually performing the required tasks. 

Scripts can be run in succession if it is needed to perform other tasks, this allows code to be reused

### The Pipeline
The YML will simply contain the configuration of how the script will be run, with or without any arguments and in what order multiple scripts will be run. This will then trigger the Request Pathway

### Request Pathway
The Request Pathway consists of a core template which is triggered by the Pipeline YML, passing in an object of the Scripts and their configuration if required. 

The Pathway will perform the following steps:
* Inform the User of receipt
* Automatically Approve the request if no Ops Approval is required
* Send and Await Ops Approval if required
* Inform the User of approval
* Perform Request Tasks
* Notify User of completion
* If failed, notify the User and Ops 
* If rejected by Ops, notify the User of this and the comments provided on Rejection