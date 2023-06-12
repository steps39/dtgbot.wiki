# DTGBOT setup instructions

## Setup an Telegram bot

instruction to setup a Telegram BOT: https://www.domoticz.com/wiki/Telegram_Bot

## Setup instructions DTGBOT

### Debian & Ubuntu

   1. LUA:  sudo apt install lua5.2
   1. JSON: sudo apt install lua-json
   1. HTTP: sudo apt install lua-socket
   1. HTTPS: sudo apt install lua-sec

### Windows

   1. JSON: download **dkjson.lua** from http://dkolf.de/src/dkjson-lua.fsl/home and rename it to **json.lua**
   1. HTTPS: ??

### Service setup for DTGBOT

   1. Edit systemd-dtgbot.sh:
      * Fill the proper info in the different fields
   1. copy dtgbot.service to /etc/systemd/system/dtgbot.service
   1. enable the service:sudo systemctl enable dtgbot
   1. start the service: sudo systemctl start dtgbot
