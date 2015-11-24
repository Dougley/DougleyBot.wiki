# Please note
**For the sake of decentralization, consider making your own instance of DougleyBot.**

If you plan on just using DougleyBot as a chatbot, and don't plan on using the files, you can make DougleyBot join your server via DougleyBot's Test server (https://discord.gg/0cFoiR5QVh57Spqg). Use `!join-server <instant-invite>` to make DougleyBot join your server.
**Note** that `!pullanddeploy`, `!online` and `!idle` don't work on this instance.

# File installation
First, check if there are releases ready in the repo. 
If there are none, or you want a different version (Like `experimental`.), download or clone the desired branch and continue reading.

## Setup
1. Install Node. (Version 0.12 works the best, but newer ones are fine.)
2. Pull this repo.
3. Edit/Create auth.json, use the example provided.
  - Enter the login details for the bot's Discord account. (Line 2 to 3)
  - Create a Google API key <a href="https://console.developers.google.com">here,</a> don't forget to enable the YouTube Data API in the "API & auth" -> "APIs" menu. (Line 4)
  - Create a Imgflip acount for the bot, and enter the login details. (Line 5 to 6)
  - (Optional) Create a WolframAlpha API key <a href="http://products.wolframalpha.com/api/">here,</a> and enter the API key. (Line 7)

## Deployment
<strong>Once installed, setup completed and ready to be deployed, run the following in a command prompt in the folder you've copied DougleyBot's files into.</strong>

`npm install`

`node discord_bot.js`
