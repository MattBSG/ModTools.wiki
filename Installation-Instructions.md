# This has **only** been tested to work on Ubuntu 14.04 LTS x64.
## Absolutely no support is given for using this repository, and you use it at your own risk



### Installation:

First we need to get the dependencies for the bot. So lets install those:

    sudo add-apt-repository ppa:fkrull/deadsnakes -y
    sudo add-apt-repository ppa:mc3man/trusty-media -y
    apt-get update
    sudo apt-get upgrade
Lets get everything ready to go for the modules:

    sudo apt-get install git python3.5 python3.5-dev unzip zlib1g-dev libjpeg8-dev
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
    // Make sure that you replace * with the correct name. You can press tab to autocomplete in most SSH clients
    cd un33k-python-slugify-*
    python3.5 setup.py install
    

Next we need to clone the repository into the working directory and move into it to work

    cd ~
    git clone https://github.com/MattBSG/ModTools.git ModTools -b master
    cd ModTools

