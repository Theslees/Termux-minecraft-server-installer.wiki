## Setup
Termux, Debian, or Debian-based;

`apt update && apt install git`

Arch or Arch-based;

`pacman -Syy git`

Fedora or Fedora-based;

`dnf upgrade && dnf install git`

Alpine or Alpine-based;

`apk update && apk add git`

## Install

*you can run this command in any directory u want, creating a folder with your brand new server in that directory*

`git clone https://github.com/Theslees/Termux-minecraft-server-installer YOUR_INSTANCE_NAME && cd YOUR_INSTANCE_NAME && chmod +x install.sh`

*Execute With or Without root, up to you!*

`./install.sh`

## Update

*run with your terminal open in the server instance's folder.*
*⚠️ Make sure to back up modified configs since it may overwrite them. ⚠️*

`git fetch -q`

-----------------------------------------------------------------------------

**Conclusion; After finishing the setup and script, you should be able to run "mc" in your terminal to start the server anytime you want. to connect to your server.**
-------------------------------------
**(TERMUX USERS; you can go to your phone's Wifi Settings, and click on your connection to see more details about it. There you find your ip address, which u use to connect to your mc server. should look something like 192.168.0.XX.)**

`TERMUX WARNING; i am not responsible for batteries frying or anything that may happen. You are doing this on your own will, and you are aware of the Risks that come with putting your phone through this.`

-----------------------------------------------------------------------------