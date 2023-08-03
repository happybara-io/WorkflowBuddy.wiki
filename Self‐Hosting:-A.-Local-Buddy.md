To run the Slack app locally you will:

1. ✅ Create a Slack app through the [Slack website](https://api.slack.com/apps) (this creates the access tokens so you can talk to Slack).
2. 📌 Run a local server on your laptop either using `Python` or `Docker` with the credentials you got in step `1`.
    - _If you use GitHub CodeSpaces for development, you can skip running a proxy tool, because they will port-forward for you - when it wants to work._
3. Run a proxy tool that lets Slack talk to your `localhost` (local server).
4. Update Slack connection info.
5. Use the bot through your regular Slack desktop! 💃

## Run Local: App Server

The easiest way to run the server is with Docker, though you can also run it with Python directly.

### Run with the server with `Docker`

- `make up`

### Run the server with `Python`

Another choice! Can either use [Poetry](https://python-poetry.org), or any build tool that understands `requirements.txt` that you're comfortable with.

- `Poetry`
  - `poetry install`
  - `poetry shell` (activates virtual environment)
- **OR** _< insert your favorite python build tool like `pip`, `Pipenv`, etc.>_
  - Install dependencies from `requirements.txt`
  - Activate a virtual environment
- With dependencies in place, run the local dev server with `./run-dev.sh`, or a "prod" server with `./run-prod.sh`.

🔁 You're almost there! Either way you chose, you should see a server waiting for requests. One last step and you can use your Slack app.

## Run local: Proxy server

- Use [`ngrok`](https://ngrok.com) to tunnel your local port to the public internet. You can either download through a package manager and have it show up in your `$PATH`, or unzip the file and execute it directly `./ngrok`.
 _(⚠ in a separate terminal from your server)_

  ```
  # if you installed with Brew or similar
  make ngrok
  # OR if you just unzipped the file somewhere on your machine
  ./ngrok http 4747
  ```

- You should see a black screen with a bunch of info printed on it. That's good!
- Copy the `ngrok` forwarding URL that shows up, e.g. `https://4342423423.ngrok.io`
