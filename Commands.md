# General
This page lists the commands available in CBMFC and their functions.

***

## Commands

### maintenance
* `/maintenance` - enable/disable the maintenance mode
* `/maintenance add|remove <player name>` - add|remove a player from the maintenance whitelist
  * Allowing the player to join the server even while maintenance mode is active

### gblreload
* `/gblreload` - reload the full configuration
  * Can be executed both by Player & Console

### msg | reply
* `/msg <player> <message>` - send private messages over the complete Network
  * The message parts can be seperated by spaces after the player name
  * Alias: `/message <player> <message>`, `/w <player> <message>`
* `/reply <message>` - reply to the last received private message
  * Alias: `/r <message>`

### party
* `/party create` - create a party
* `/party invite <player name>` - invite a player to your party
* `/party have` - check if you're in a party
* `/party join` - join the invited party
* `/party decline` - decline the party invite
* `/party leave` - leave your current party
* `/party dissolve` - remove/delete your party
* `/party kick <player name>` - remove a player from your party
* `/party chat <message>` - send a message to all party members
  * Alias: `/pc <message>`

### friend
* `/friend list` - show a list of all your friends with online/offline indicator
  * Alias: `/friends`
* `/friend add <player>` - send a friend invite to a player _(invited player needs to be online)_
* `/friend remove <player>` - remove a friend from your list
* `/friend accept <player>` - accept the friend invite from a player (both sender & receiver need to be online)
* `/friend deny <player>` - deny the friend invite from a player (both sender & receiver need to be online)
* `/friend join <player>` - joins a friend's server (if joinable)