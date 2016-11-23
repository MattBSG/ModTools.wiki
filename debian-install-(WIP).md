    sudo apt-get install build-essential libncursesw5-dev libgdbm-dev libc6-dev zlib1g-dev libsqlite3-dev tk-dev libssl-dev openssl unzip -y
    wget https://www.python.org/ftp/python/3.5.2/Python-3.5.2.tgz
    tar -xvf Python-3.5.2.tgz
    cd Python-3.5.2
    sudo ./configure
    sudo make
    sudo make altinstall
    git clone https://github.com/MattBSG/ModTools.git ~/ModTools -b master
    pip3.5 install --upgrade pip
    pip3.5 install aiohttp
    pip3.5 install fuzzywuzzy
    pip3.5 install aiofiles
    pip3.5 install Pillow
    python3.5 -m pip install -U discord.py

If your using this guide before I finish it, see the following:
[Configuring the bot](https://github.com/MattBSG/ModTools/wiki/Configuration)
[Starting the bot](https://github.com/MattBSG/ModTools/wiki/Manual-Installation-Instructions#starting-the-bot)

Otherwise, the command should work. _I've only tested on_ Debian 8.6 x64