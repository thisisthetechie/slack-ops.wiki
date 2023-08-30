# Icons
The basic bot isn't much to look at at first, but you can add some icons to your Slack Workspace, and things start to look a little better.

You will notice that the default text includes icon notation (such as :rg:). If you install the icons located in `/application/src/icons` then those menus start to look a little prettier

# Adding or updating your Menu Items
The Menu items are all located in `/application/src/request_types.py` as part of the **OPS_REQUEST** block. This block consists of multiple request types that are available to end users.

## The Request Block
Each request block consists of the following elements:

### Group
The Group element is all about organising your request types into categories, such as Permissions or Key Vault etc. 

### Title Popup
The Popup Title is the title that will be displayed on the Modal Popup form that the user fills in (it cannot be too long in name or contain emojis etc).

### Title Home
The Home Title is the title that will be displayed on the App Home Page. This can be a little prettier :)

### Devops Pipeline Id
The Pipeline ID for the request that will be run when submitted. This is a unique value for the specific Azure DevOps Build Pipeline.

### Command
When accessing requests via a slash command (`/request [req_type]`), this is the command to listen for.

### Approval Needed
Some requests may require Ops approval in order to run at all, this is a boolean string to enforce approval for the request as a whole. Note that by design, any request made for a change to **Production** will automatically request approval regardless of this setting.

### Enabled
This is a basic flag to hide or show the request type in the App Home and the slash command's useage list. You can still use the slash command to access this request type.

### Blocks
A slightly manipulated list of block elements to use in the request type makeup. The Subscription Block must always be first if used, and (as it is a list itself) must then concatenate with the list of additional blocks.