# This has **only** been tested to work on Windows 7 sp1 and 8.1 x64.
## Absolutely no support is given for using this repository, and you use it at your own risk
This guide will be a combination of items that will need to be manually downloaded/installed and items that will be installed with a batch script.

Please note that Windows 10 **does** work, but the configuration code is broken for it and I have to put out a fix. You can follow [this guide](https://github.com/MattBSG/ModTools/wiki/Configuration) to manually set all the settings as of now. Other than that it *should* install on Windows 10 without a hitch. Following these directions.

## Installation:
### First, we need to ensure you have the proper copy of python, so based on your system architecture please select the correct copy of Python 3.5

64 bit:
https://www.python.org/ftp/python/3.5.3/python-3.5.3-amd64.exe

32 bit:
https://www.python.org/ftp/python/3.5.3/python-3.5.3.exe

*When you install, you need to install it for all users, and add to path. Use 'Custom Installation' to set these proper. [Instructional Gif](http://mattbsg.xyz/i/8g535S6E7u1.gif)


### Next you need to install .net framework and Visual Studio 2015 C++ build tools from Microsoft (.net is a dependency of C++ build tools and needs to be installed first)

.net framework: https://www.microsoft.com/en-us/download/details.aspx?id=53344

2015 C++ build tools: http://landinghub.visualstudio.com/visual-cpp-build-tools


### We need to download git as well.
Make sure "Git Bash Here" is checked in the installer and you leave all settings as default

https://git-scm.com/download/win


***
### Getting the repo
Goto the folder you would like to download ModTools into and right click then goto "Git Bash Here". You want to now paste/enter `git clone https://github.com/MattBSG/ModTools.git -b master` into the window that appears

Now that everything is installed and downloaded, you can run `windows-installer.bat` to get the python modules required. When it finishes it will prompt you to enter information about your bot user account. After that you should be able to run the bot with `start.bat`! 

*Please note that the installer requires admin privileges to run properly, and it should auto elevate on its own. If you get permission errors then right click on it and select "Run as Administrator"* 