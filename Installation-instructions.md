# Please note
**For the sake of decentralization, consider making your own instance of DougleyBot.**

If you plan on just using DougleyBot as a chatbot, and don't plan on using the files, you can make DougleyBot join your server via DougleyBot's Test server (https://discord.gg/0cFoiR5QVh57Spqg). Use `!join-server <instant-invite>` to make DougleyBot join your server.
**Note** that `!pullanddeploy`, `!online` and `!idle` don't work on this instance.

# File installation
First, check if there are releases ready in the repo. 
If there are none, or you want a different version (Like `experimental`.), download or clone the desired branch and continue reading.

## Setup
1. Install Node. (The newest v4.x.x version is the best.)
2. Pull this repo.
3. Edit/Create auth.json, use the example provided.
  - Enter the login details for the bot's Discord account. (Line 2 to 3)
  - Create a Google API key <a href="https://console.developers.google.com">here,</a> don't forget to enable the YouTube Data API in the "API & auth" -> "APIs" menu. (Line 4)
  - Create a Imgflip acount for the bot, and enter the login details. (Line 5 to 6)
  - (Optional) Create a WolframAlpha API key <a href="http://products.wolframalpha.com/api/">here,</a> and enter the API key. (Line 7)

## Deployment
<strong>Once installed, setup completed and ready to be deployed, run the following in a command prompt in the folder you've copied DougleyBot's files into.</strong>

`npm install`

`node discord_bot.js --harmony`

# Simplified walkthrough

I'm assuming you're using Windows.

1. Install Node.js [here](http://nodejs.org).
2. Download the latest release of the bot [here](https://github.com/SteamingMutt/DougleyBot/releases).
3. Unzip the files to a convenient location.
4. Edit the auth.json.example file to correspond to the details for the bot.
5. Rename auth.json.example to auth.json
6. (Optional) Edit discord_bot.js and change the admin_ids to users that you want to give administrative rights to.
7. Open a command prompt. (Windows key + R, cmd.)
8. Change the working directory to the path you've saved the files to. (cd C:\path\to\where\the\files\are)
9. Run **npm install**.
10. When that's finished, run **node discord_bot.js --harmony**.
11. The bot should be online now! 

*Sidenote, if any modules aren't found while running the bot, they can be installed with `npm install -g <module-name>`*