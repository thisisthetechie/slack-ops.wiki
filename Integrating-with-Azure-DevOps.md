Assuming you've been following along, you should now have a working SlackOps Bot that you can use to bring up slash commands and modal dialogues with some validating text inputs (that may or may not work properly).

Now you need to integrate this with Azure DevOps to get the payloads working.

# Creating your Azure Project
The first thing you will need to do is create a new Azure DevOps Project, and give the following information to your SlackOps Bot via the relevant Environment Variables:

* Organization Name (typically the bit after `dev.azure.com/`)
* Project Name (you will have chosen this when you created the Project)

# Creating your first Pipeline
There is a bit of a setup for the Pipelines as they need to have a couple of specific Variables adding that can be overwritten when running the pipeline. Sadly, this is not something that can be handled within the YML for... Reasons... But with that in mind, there is a basic "Create Pipeline" task that can be used to simplify that and ensure bits aren't forgotten.

Create a new Build Pipeline, selecting the yml file at `/user-requests/create-new-request.yml`.

Next, use this Pipeline to create the Hello World pipeline (`/user-requests/templates/hello_world.yml`) using the "User Requests" type.

That's pretty much it, the *Hello World* pipeline is ready to rock. Make sure to capture the Pipeline ID and update your *Hello World* request type in `/application/src/request_types.py`.

*_Note: In order to run your pipeline, you will need your `DEVOPS_TOKEN` variable, I'm hoping you know how to get that working yourself_*