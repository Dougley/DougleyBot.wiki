# Functions
As mentioned on the main page, DougleyBot has several main features, most can be removed or replaced according to your needs.

Each of these commands correspond to a piece of code present in `discord_bot.js`, in the "commands" variable.

##### `!gif <query>`
  - Returns a gif from Giphy. 
  - **Example:** 
    - User: !gif cute cats
    - Response: http://media.giphy.com/media/kvrvnB158J4fm/giphy.gif [Tags: cute,cats]`

##### `!game <nameofgame>`
  - Asks the room if anyone wants to play the specified game. Some abbreviations work. 
  - **Example:** 
    - User: !game gtao
    - Response: @everyone Anyone up for Grand Theft Auto: Online?

##### `!image <query>` 
  - Returns an image from Google. (*Note that there's* <strong>no</strong> *NSFW filter active*) 
  - **Example:** 
    - User: !image cute cats
    - Response: http://www.fndvisions.org/img/cutecat.jpg

##### `!youtube <query>`
  - Returns a YouTube link. 
  - **Example:** 
    - User: !youtube Windows 10 review
    - Response: http://www.youtube.com/watch?v=xyvQaVUeu90

##### `!wiki <query>` 
  - Returns the summary of the first search result on Wikipedia. 
  - **Example:** 
    - User: !wiki nvidia
    - Response: Nvidia Corporation (/ɪnˈvɪdiə/ in-VID-eeə) (commonly referred to as Nvidia, stylized as NVIDIA, nVIDIA or nVidia) is an American worldwide technology company based in Santa Clara, California. Nvidia manufactures graphics processing units (GPUs), as well as system on a chip units (SOCs) for the mobile computing market. Nvidia's primary GPU product line, labeled "GeForce", is in direct competition with Advanced Micro Devices' (AMD) "Radeon" products. Nvidia also joined the gaming industry with its handheld Shield Portable and Shield Tablet, as well as the tablet market with the Tegra Note 7.
    - In addition to GPU manufacturing, Nvidia provides parallel processing capabilities to researchers and scientists that allow them to efficiently run high-performance applications. They are deployed in supercomputing sites around the world. More recently, Nvidia has moved into the mobile computing market, where it produces Tegra mobile processors for smartphones and tablets, as well as vehicle navigation and entertainment systems. In addition to AMD, its competitors include Intel and Qualcomm.

*Notice that `!wiki` outputs more than 1 response in this example, that's because there is more than 1 paragraph on the summary of this wiki.*

##### `!say <text>`
  - Copies text, and repeats it as the bot. 
  - **Example:** 
    - User: !say I'm a bot.
    - Response: I'm a bot.

##### `!pullanddeploy` 
  - Pulls changes from your (or this) repo and restarts node.  
  - Does <strong>not</strong> work for Windows!

##### `!meme memetype "text1" "text2"`
  - Returns a meme image. Notice the quotes around text, they are vitally important. 
  - **Example:**
    - User: !meme doge "DougleyBot knows lots of memes" "Much wow"
    - Response: http://i.imgflip.com/tm7fw.jpg

##### `!help`
  - Prints all commands with usage and description.

##### `!stock <ticker symbol>`
  - Fetches a stock price from Yahoo! Finance.
  - **Example:**
    - User: !stock GOOGL
    - Response: Alphabet Inc.
      price: $756.29

##### `!servers`
  - Returns servers this bot is in.

##### `!channels`
  - Returns channels this bot is in.

##### `!idle`
  - Sets bot status to idle.

##### `!online`
  - Sets bot status to online.

##### `!ping` 
  - Responds to user with "Pong!", usefull for cheking if the bot is still active.
  - **Example:**
    - User: !ping
    - Response: @User Pong!

##### `!join-server <instant-invite>`
  - Bot will join the requested server. 
  - **Example:** 
    - User: !join-server https://discord.gg/0cFoiR5QVh57Spqg`
    - Response: Successfully joined DougleyBot test server
