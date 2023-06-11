# DTGBOT Telegram Bot for Domoticz

**This is the Wiki for the new v2.0 version which will be released soon.**
Information about the current Master can be found on the main github page.

The new v2 version of DTGBOT has much more errorchecking with increased stability and logging:

   1. modules can be reloaded without service restart
   1. service restart immediately, not waiting for the long-poll anymore
   1. Hard errors in LUA modules won't cause hardcrash, but are captured to log file and the process will continue.  
      The sender of the command will get an Telegram message indicating the Hardcrash of the module.
   1. Added MenuMessagesMaxShown=[x] to dtgbot[_user].cfg, when set, will clean all older messages than the last x commands and their reply.
   1. Added internal commands:
      - "_reloadconfig"  will reload all settings from dgtbot.cfg and domoticz tables & LUA Modules without restarting service.
         So this allows you to set eg: TelegramBotLoglevel in domoticz and do this command to make it active.
      - "_reloadmodules" Will reload all LUA modules without restarting the service.
      - "_cleanall"      Remove all DTGBOT messages, only when MenuMessagesMaxShown is set greater than 0 in dtgbot[_user].cfg
   1. It combines the Telegram Menus versions at the Bottom and the Inline which can be switched between dynamically.
   1. It now uses standard ssl and LUA install packages in stead of the previous compiled usr versions. 
   1. The service now runs from systemd as well.

## Setup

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

## DTGMenu screenshots:

  ![Alt text](/steps39/dtgbot/blob/master/img/Menu1.jpg?raw=true "DTGMenu")
  ![Alt text](/steps39/dtgbot/blob/master/img/Menu2.jpg?raw=true "DTGMenu")
