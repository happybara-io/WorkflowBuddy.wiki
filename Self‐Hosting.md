You have several options to run a Buddy server: 
- run it yourself  _(**you are here :D**)_
  - locally on your computer _(for a quick-ish test of it's capabilities)_
  - self-hosted on a cloud service
- or [hosted by Happybara](https://workflow-buddy.fly.dev/)

## Self-Hosting Workflow Buddy

To self-host and run a Buddy server yourself, you will:

1. Clone this repo at a specific release version.
2. Create a Slack app through the [Slack website](https://api.slack.com/apps) (this creates the access tokens so you can talk to Slack).
3. Run a Buddy server either **A)** on your laptop, or **B)** in the cloud.
4. Update Slack connection info.
5. Use the bot through your regular Slack desktop! 💃

---

### 1. Clone This Repo

Clone this repo, then check out a specific release version. `main` is actively developed on this project, so it's **HIGHLY** recommended to pin to a specific version.

```
git fetch --all --tags # so you're local knows about all versions that have been tagged
git checkout tags/v0.0.x -b v0.0.x-branch # creates a new branch from the specific tagged version
```

Now you're ready to rock with the repo from that point in time!

### Slack App Setup

- **Copy `slack_app_manifest.template.yml` to `slack_app_manifest.yml`**.
  - This lets you make any changes to the app you want, while making it easy to pull updates to the repo without conflicts.
  - _(Optional) Change the app name, but only if you don't like `Workflow Buddy`🙁._
- **[Create your Slack app](https://api.slack.com/reference/manifests#creating_apps) from the `slack_app_manifest.yml` file.**
  - _⚠ MAKE SURE TO CLICK `from an app manifest` WHEN THE MODAL POPS UP!_.
  - After a couple simple confirmation modals to go through.
  - Go to the `OAuth & Permissions` section and click `Install App` to grant permissions for your new app on the workspace. This will generate the access tokens you will need for the next step.
- **Now create a `.env` file in your repo. We will be populating it with values from the Slack App you created.**
  - Get the  `SLACK_CLIENT_ID`, `SLACK_CLIENT_SECRET`, & `SLACK_SIGNING_SECRET` from the `Basic Information` tab of your Slack app. This lets Workflow Buddy run the install flow to receive `bot_tokens` and `user_tokens`.
  - The final result should look like:

    ```
    SLACK_SIGNING_SECRET=********
    SLACK_CLIENT_ID=********
    SLACK_CLIENT_SECRET=********
    # if you want to have encryption for the data in your server's DB
    SECRET_ENCRYPTION_KEY=< you-choose-this-value-keep-it-safe>
    ```

> ⚠ There may be a warning about `request_url` verification in the Slack App Admin website - you can ignore that until we have spun up our local server and proxy (or our cloud server). Once that's done we will update in the Slack App website with your new URLs and be able to verify successfully.


### Run Server

Next, you'll spin up either the two local servers or a cloud server.

- [Option 🅰️: Local](https://github.com/happybara-io/WorkflowBuddy/wiki/Self%E2%80%90Hosting:-A.-Local-Buddy)
- [Option 🅱️: Cloud](https://github.com/happybara-io/WorkflowBuddy/wiki/Self%E2%80%90Hosting:-B.-Cloud-Buddy) 


Come back here once you've finished with your chosen path.

### Update Slack connection info

Now we have a Slack app & a Workflow Buddy server running, we just need to make sure they can talk to each other!

- Update the Slack API site with your new ngrok or web server URL in 2 spots - [**Event Subscriptions**](https://api.slack.com/apps/A040W1RHGBX/event-subscriptions?), & **Interactivity**.
  - this is easiest done by updating the `slack_app_manifest.yml` file and then copying it onto the Manifest page in Slack API site. Replace the base URL _(`https://example.com` but keep the path `/slack/events`)._

  ```
  # Example
  ...
  request_url: https://4342423423.ngrok.io/slack/events
  ....OR
  request_url: https://super-app-name.fly.dev/slack/events
  ....
  ```

- After updating the URLs on the Slack API website, there will be a warning  `Click here to verify` - click it, and if your servers are running correctly, you'll get a success ✅ from Slack.
- (_Optional: Testing Webhooks_) [Handy tools to debug requests](https://webhook.site) as well as testing different HTTP responses [mock.codes](https://mock.codes/).

### 🎉 Use the app

🥂 You did it! Your `Workflow Buddy` is running and ready to interact with. Let's open App Home to see it working, open Workflow Builder, then try out a **Quickstart** to get your feet wet.

- 🏠 Open the Worflow Buddy App Home by searching `@Workflow Buddy` in Slack and selecting the bot. You should see something like the following:

  ![Image of Workflow Buddy App Home](/assets/workflow-buddy-app-home-orange-bg-sm.png)

- 🛠Take a look around, and now you'll want to open Slack Workflow Builder.  Up by the ✍ `New message` icon you can click your Workspace name and a drop down menu will appear. `<Workspace Name>`-> `Tools` -> `Workflow Builder`. It will open in a new window.
- 👩‍🏫 Now that you have everything open, let's learn how to **[create a simple Workflow (Beginner Quickstart)](https://github.com/happybara-io/WorkflowBuddy#beginner-quickstart-create-a-simple-workflow)!**
