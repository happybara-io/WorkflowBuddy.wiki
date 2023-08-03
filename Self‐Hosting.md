You have several options to run a Buddy server: 
- locally on your computer _(for a quick-ish test of it's capabilities)_
- self-hosted on a cloud service _(**you are here :D**)_
- or [hosted by Happybara](https://workflow-buddy.fly.dev/).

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

- **Next, you'll spin up the two local servers or a cloud server.**

> ⚠ There may be a warning about `request_url` verification - you can ignore that until we have spun up our local server and proxy (or our cloud server). Once that's done we will update in the Slack App website with your URLs.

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

- **Next, you'll spin up the two local servers or a cloud server.**

> ⚠ There may be a warning about `request_url` verification - you can ignore that until we have spun up our local server and proxy (or our cloud server). Once that's done we will update in the Slack App website with your URLs.

### Next Steps

- ? Placeholder for link to the Local Doc
- ? Placeholder for link to the Cloud Doc

