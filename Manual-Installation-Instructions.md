# This has **only** been tested to work on Ubuntu 14.04 and 12.04 LTS x64.
## Absolutely no support is given for using this repository, and you use it at your own risk
There is an autoinstaller for AutoMod. Only use the manual installation instructions if you are unable to do it automatically; or you really don't give a shit about shaving 5-10 minutes off by having a script do it for you, but your choice.


### Installation:

First we need to get the dependencies for the bot. So lets install those:

    sudo add-apt-repository ppa:fkrull/deadsnakes -y
    sudo add-apt-repository ppa:mc3man/trusty-media -y
    apt-get update
    sudo apt-get upgrade -y
Lets get everything ready to go for the modules:

    sudo apt-get install git python3.5 python3.5-dev unzip zlib1g-dev libjpeg8-dev -y
    wget https://bootstrap.pypa.io/get-pip.py
    sudo python3.5 get-pip.py    
Now that we have the required dependencies to continue, we need to install the python modules AutoMod needs to run:

    pip install aiohttp
    pip install fuzzywuzzy
    pip install aiofiles
    pip install python-Levenshtein
    pip install Pillow
    python3.5 -m pip install -U discord.py
Python-slugify is a bit of a pain to install, so here we go:

    easy_install python-slugify
    pip install python-slugify
    git clone http://github.com/un33k/python-slugify
    cd python-slugify
    python3.5 setup.py install
    wget https://github.com/un33k/python-slugify/zipball/master
    cd python-slugify
    unzip master
Make sure that you replace * with the correct name. You can press tab to autocomplete in most SSH clients

    cd un33k-python-slugify-*
    python3.5 setup.py install
    

Next we need to clone the repository into the working directory and move into it to work

    git clone https://github.com/MattBSG/ModTools.git ~/ModTools -b master
    cd ~/ModTools

### Setting up the bot config
So now that we are this far, we need a bot account for ModTools to log into.

Go to https://discordapp.com/developers/applications/me and select "New Application"

![](http://i.imgur.com/VhMkZbm.png)

Next we need to make a bot user account and get the bot token

![](http://i.imgur.com/vvQp5OK.png)

Now we need to get the token, click reveal token, then copy the entire string. While we are here, if you want users to be able to add your bot check "Public Bot". However, **do not** check "Require OAuth2 Code Grant", it will break the bot
![](http://i.imgur.com/3fEPoCI.png)



Navigate to your bot's directory and find `/config/options.txt`. **It should be empty**. Copy the following into it and replace `YOURBOTTOKEN` with the token you just got, and put your discord userid in replace of `YOURUSERID`. You can find your userid by mentioning yourself in any chat, and adding a backslash (\) in front of the @. For example: `\@BillyBob#1234` will output something like `\@<12345678901234567>` in which case `12345678901234567` would be what you put in OwnerID. Change `!!` to the prefix you want for commands:

    [Credentials]
    Token = YOURBOTTOKEN

    [Permissions]
    OwnerID = YOURUSERID

    [Chat]
    CommandPrefix = !!
Go to the bot's main directory again, and goto `automod/constants.py` and open it with a code editor. add the following line to a new line the top of the file, replacing `YOURBOTUSER` to the bot's user id. You can find your bot's id at [the application page](https://discordapp.com/developers/applications/me) by clicking on the bot app there, then copying the "Client ID".

    BOT_USER_ACCOUNT = YOURBOTUSER

### Starting the bot
AutoMod being a moderation bot means that it should run constantly without the need for keeping the session open in your SSH client. So I will be using screen since it is easy, and comes installed with ubuntu already.


First things first, we need to make a screen for the bot to run in otherwise it will turn off when you exit SSH

    screen -S "modtools"

Now in the screen you need to turn the bot on. To do so, run this while in the bots main directory (it has run.py in it)

    python3.5 run.py
You should see the bot start and load if you setup the [config](https://github.com/MattBSG/ModTools/wiki/Installation-Instructions/_edit#setting-up-the-bot-config) correctly

Now to detach and attach to screens. Press `ctrl + a then d` to exit a screen. The programs within will continue to run even if you now logout, however if the machine is restarted you will have to start the bot again. To reattach to a screen, run `screen -rx` or `screen -rx "modtools"` if you have more than one screen so it knows which one to reattach to.