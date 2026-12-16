# HALF OFF SOCIETY Discord Bot

## Important status
This package is a migration foundation using the existing Refuel ordering/chef code. It removes the old server snowflakes and old embedded wallet addresses. `/setup` creates fresh roles and channels, stores the generated IDs in `data/server-config.json`, and reuses existing resources on repeat runs. The configuration currently targets **one Discord server per bot deployment**.

The legacy bot commands and order flows are retained. Payment wallet methods are intentionally empty; do not enable fee collection until you configure new payment methods. The manager role is mapped as the fee-payment confirmation reviewer role. This package does not yet include the full interactive `/setup manager` payment-method wizard or the complete verification-button workflow, so do not advertise those as finished.

## Local run
1. Install Node.js 20 or newer.
2. Extract this ZIP.
3. Open a terminal in the extracted `half-off-society` folder.
4. Run `npm install`.
5. Create a `.env` file using `.env.example` as a template and set `TOKEN` to the token for your **new** Discord application. Never post the token in chat or commit it to GitHub.
6. Run `npm start`.
7. In your Discord server, run `/setup` as the server owner or an administrator.

## Discord Developer Portal
1. Create/open the new bot application at https://discord.com/developers/applications.
2. Under Bot, reset/copy its token and put it in Railway Variables as `TOKEN`.
3. Enable the **Server Members Intent** and **Message Content Intent** if shown in the Privileged Gateway Intents section.
4. Invite the bot to your server with `bot` and `applications.commands` scopes. Grant Administrator during initial setup for the simplest permission path, or at minimum Manage Roles, Manage Channels, View Channels, Send Messages, Embed Links, Attach Files, Read Message History, and Manage Messages.
5. In Server Settings → Roles, move the bot's role above the roles it must manage (Chef, Customer, Fee Due, etc.).

## GitHub
1. Create a new empty GitHub repository.
2. Extract this ZIP and upload the files/folders inside `half-off-society` (not the outer ZIP itself) to the repository root.
3. Do not upload `.env`, `node_modules`, or the `data` folder. `.gitignore` excludes them.
4. Commit the files.

## Railway 24/7 hosting
1. Sign in at https://railway.com and choose **New Project → Deploy from GitHub Repo**.
2. Select the repository.
3. Open the service's **Variables** tab and add `TOKEN` with your new bot token. Add `DATA_DIR` with value `/data`.
4. Add a Railway **Volume** to the service and mount it at `/data`. This is required so generated role/channel IDs and bot state survive redeploys/restarts.
5. In **Settings**, set the start command to `npm start` if Railway does not detect it automatically.
6. Deploy and wait for the logs to show the bot has logged in successfully.
7. In your server, run `/setup`. The bot creates its roles/channels and saves their fresh IDs to the mounted volume.

## Safety / operations
- Never share the bot token. If it leaks, reset it immediately in the Developer Portal and update Railway Variables.
- Do not deploy multiple replicas of this bot against the same data volume.
- Run `/setup` from the server owner or an administrator account.
- This setup is designed for one guild per deployment; use a separate deployment and data volume for a second server.
- Payment methods are blank by design. Old wallet addresses have been removed.
