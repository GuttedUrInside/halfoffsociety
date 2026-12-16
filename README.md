# HALF OFF SOCIETY Discord Bot

This update is based on the supplied bot source and preserves the existing order flow, restaurant list, chef claim controls, discount calculations, fee tracking, and customer-confirmed order history.

## Changes in this update

- `/setup` reuses existing roles and channels, applies channel emojis, syncs channel permissions, and updates saved panel messages.
- **Order channel:** Order Now starts the private order flow; Menu, FAQ, and Notifications remain interactive.
- **Menu channel:** displays the full restaurant list directly in the channel and has an Order Now link button that opens the order channel.
- **Customer Rewards channel:** displays the 10-order and 25-order rewards. My Order History privately shows the clicking member's confirmed order count and progress. Claim Rewards opens a private claim ticket and pings the Chef role.
- **Checkout logging:** when a chef completes an order, the bot posts a completed-checkout entry in the checkouts channel. The ticket itself is moved to the Completed category. The checkout log initially says it is awaiting customer confirmation.
- **Verification:** the rules channel displays “Just don’t be annoying” plus a brief respectful-community reminder. The verify channel has a Verify button. New members receive the Unverified role; clicking Verify adds Verified Customer and removes Unverified. The main information, community, and ordering categories are restricted to verified members.
- Updated restaurant list includes Pizza Hut, Carl's Jr., Hardee's, Whataburger, Wingstop (Pickup), and Starbucks (Pickup).
- No previous server snowflakes or wallet addresses are embedded. Payment methods remain empty until configured.

## Deploying to your existing GitHub + Railway project

1. Download and extract this ZIP.
2. Replace `index.js`, `package.json`, `.gitignore`, and `README.md` in the root of your existing GitHub repository. `.env.example` is optional documentation; do not upload a real `.env` file.
3. Do not upload `node_modules/` or `data/`.
4. Commit the changes. Railway should redeploy from GitHub.
5. Keep Railway variables `TOKEN` and `DATA_DIR=/data`.
6. Keep the Railway Volume mounted at `/data`; it stores server configuration and order/reward history.
7. Wait for Railway logs to show the bot logged in successfully.
8. Run `/setup` once in your Discord server as the owner or an administrator.

## Discord permissions and role order

The bot needs Manage Channels, Manage Roles, View Channels, Send Messages, Embed Links, Read Message History, Attach Files, and Manage Messages. Move the bot's role above **Verified Customer**, **Unverified**, and **Chef** so it can assign/remove verification roles and manage its channels. Enable Server Members Intent and Message Content Intent in the Developer Portal if required by the configured bot intents.

## Notes

- Only customer-confirmed completed orders count toward customer rewards.
- The checkout channel receives a log when a chef presses Complete; the order ticket itself moves to the Completed category.
- The reward-claim ticket is private to the customer, Chef role, Manager role, and bot.
- Payment methods remain unconfigured; do not use `/feepanel` until valid payment details are configured separately.
- This package is syntax-checked but has not been live-tested inside your Discord server. Discord permissions, role hierarchy, and Railway deployment still need to be verified after upload.
- The setup is designed for one guild per deployment, as in the original package.
- Never share the bot token. If it appears in a screenshot or chat, reset it in the Developer Portal and update Railway Variables.
