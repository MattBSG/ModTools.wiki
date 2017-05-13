# This has **only** been tested to work on Ubuntu 12.04, 14.04, 16.04, 16.10 LTS x64 as well as Debian 7.11 and 8.6 x64.
## Absolutely no support is given for using this repository, and you use it at your own risk



### Installation:

First off, we need to get the repository from github:

    apt-get install git -y
    git clone https://github.com/MattBSG/ModTools.git ~/ModTools -b master
Awesome, so now that that is done, we need to run the installer:

    cd ModTools
    chmod +x linux-installer.sh
    ./linux-installer.sh
A prompt will come up asking if you want to install ModTools. Enter `y` then press enter. The program will now start to install itself. After this process completes the bot is installed with all its dependencies.

ModTools is now installed and ready to be booted. See [Setting up the bot config](https://github.com/MattBSG/ModTools/wiki/Manual-Installation-Instructions#setting-up-the-bot-config) and [Starting the bot](https://github.com/MattBSG/ModTools/wiki/Manual-Installation-Instructions#starting-the-bot) for more information.