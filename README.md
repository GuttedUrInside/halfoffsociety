# HALF OFF SOCIETY Discord Bot

This project uses your uploaded `index.js` as the base. It preserves the existing ordering, restaurant selection, chef claim workflow, fee/reward history, and ticket controls, while updating the server setup and main panels.

## What this update changes
- `/setup` reuses existing roles and channels, renames the configured text channels with emojis, and creates missing channels.
- `/setup` updates existing panel messages where it can identify them, rather than intentionally posting a fresh copy every time.
- Order panel buttons: **Order Now** opens a private Delivery/Pick Up selector; **Menu** displays the restaurant list privately; **FAQ** displays answers privately; **Notifications** toggles store-status alerts.
- Updated restaurant list includes Pizza Hut, Carl's Jr., Hardee's, Whataburger, Wingstop (Pickup), and Starbucks (Pickup).
- Replaces the remaining Refuel brand label with HALF OFF SOCIETY and uses a dark monochrome embed color.
- No previous server snowflakes or wallet addresses are embedded. Payment methods remain empty until configured.

## Deploying to your existing GitHub + Railway project
1. Download and extract this ZIP.
2. Replace `index.js`, `package.json`, `.gitignore`, and `README.md` in the root of your existing GitHub repository with the files from this folder.
3. Do not upload `.env`, `node_modules`, or `data/`.
4. Commit and push. Railway should redeploy from GitHub.
5. Keep Railway variables `TOKEN` and `DATA_DIR=/data`.
6. Ensure a Railway Volume is mounted at `/data`; otherwise the saved server configuration and bot state may be lost on redeploy.
7. Wait for Railway logs to show the bot logged in successfully.
8. In your Discord server, run `/setup` once as the server owner or an administrator. It will sync the channel names and panels. It will reuse existing IDs where channels/roles can be matched.

## Discord permissions
The bot needs Manage Channels, Manage Roles, View Channels, Send Messages, Embed Links, Read Message History, Attach Files, and Manage Messages. Put the bot role above the roles it must assign/manage. Enable Server Members Intent and Message Content Intent in the Developer Portal if the bot's configured intents require them.

## Important limitations
- This update does not implement a `/setup manager` payment-method wizard or verification-button workflow. Fee wallet methods remain intentionally blank; do not use `/feepanel` until you have separately configured safe, correct payment details in code.
- The support and rewards panels are informational. The existing order ticket flow is functional; a dedicated general-support ticket creation flow is not added in this update.
- The setup is designed for one guild per deployment, as in the original package.
- Do not share the bot token. If it has appeared in a screenshot or chat, reset it in the Developer Portal and update Railway Variables.
