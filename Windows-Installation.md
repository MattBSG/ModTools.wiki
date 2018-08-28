# This has **only** been tested to work on Windows 7 sp1, 8.1, and 10 x64.
## Absolutely no support is given for using this repository, and you use it at your own risk
This guide will be a combination of items that will need to be manually downloaded/installed and items that will be installed with a batch script.

## Installing Dependencies:
### First, we need to ensure you have the proper copy of python, so based on your system architecture please select the correct copy of Python 3.5

64 bit:
https://www.python.org/ftp/python/3.5.3/python-3.5.3-amd64.exe

32 bit:
https://www.python.org/ftp/python/3.5.3/python-3.5.3.exe

*When you install, you need to install it for all users, and add to path. Use 'Custom Installation' to set these proper. If it's grayed out, right click the installer and select "Run as Administrator" [Instructional Gif](https://cdn.mattbsg.xyz/8g535S6E7u1.gif)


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