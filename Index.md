# Introduction

Fallen Sword Helper is a Greasemonkey script meant to enhance the experience of playing Fallen Sword, by removing repetitive tasks, presenting more information at a glance, enhancing the social aspect of the game and creating shortcuts to common tasks.

# Disclaimer

This is a personal project, which I created just for fun. Of course I was happily surprised that quite a lot of people seem to like it, even contribute to it. I'm in no way affiliated with Hunted Cow Studios (creators of Fallen Sword) nor do I have any claims on the trademark - after all Fallen Sword Helper only exists under the wings of Fallen Sword :). This project is funded out of my personal time and done solely as a hobby, so (a) don't make irrational demands (b) don't offer me money, FSP or Gold (it would make me feel very awkward). If you come across me at the game, I would of course appreciate if you didn't attack me, or an occasional buff, but don't feel I'm entitled to any special treatment because of the script. That being said, I really (I mean _really_ - it makes my day) appreciate any other form of admiration, such as PMs or comments on this site :). Also, as you can see changes are (at least for now) very frequent.

# Features

Actually, since features are added very frequently, there may be a lot more than those described below. Perhaps you're better off reading the ChangeLog.

  1. Holds a list with the current guild, friendly guilds, old guilds and enemy guilds, so that when you see a profile for member of either guild, a message appears under their name (color and message are customizable).
  1. A chat box is displayed, with the latest 10 (configurable - set to 0 to disable) chat messages. This only updates when needed.
  1. When you try to dispose of an item (optionally), it retrieves data from the server to find out about the item color, and paints the text of the item with that color. This makes it easy to get rid of e.g. all white (common) items. There's even an option to disable this.
  1. Displays a list of all members of the guild that are currently online, when at the world or chat pages. You can directly buff a player from that list. Any player that has logged in in the last 15 seconds or so, is displayed in yellow (in order to reduce the calls to the server, I don't update the guild list if it has been updated less than 15 seconds ago).
  1. I also incorporated the code and functionality from Fallensword Buffing, with a bit of extra functionality for guild administrators.
  1. Optionally (go to Character > Preferences to enable this) kills all monsters on the spot.
  1. In guild management report page, the list of guild members is used to show which members are online.
  1. In auction house pages, text about the offered item is automatically retrieved.
  1. In guild groups page, statistics about each group are automatically retrieved. Also the level of the group creator.
  1. You can hide the top banner and some guild info (to get to the "good part").
  1. You can see shield imps and if you're missing hunting buffs at the world page.
  1. You can see relic notification when you're about to capture a relic.
  1. There is a relic defender calculator, that does everything except check for inactive players.
  1. The logs are colored based on the age of the message. New messages since your last visit are yellow background, messages older than 20 minutes will have a brown background. This works for guild chat, guild log and player chat.
  1. On the player log screen, it adds a link to trade with the player between Reply and Buff. It also colors guildmate names green.
  1. When on the drop item page, you can immediately search the item in the auction house, or even sell it.
  1. On the questbook page all completed quests are hidden and all incomplete quests from other pages are also loaded and displayed (optional).
  1. Mouseover for stamina also shows when stamina will be full.
  1. Improved kill functionality - you can optionally kill monsters as usual but with no new page opening, kill all monsters of a single type, or kill every monster on the square you just moved to.
  1. Since I had to disable and replicate the default keypress functionality, now you can press "0" to refresh the world at any point. Also arrow keys (when nothing is selected) work as they should
  1. The preferences page have some mouseover help.
  1. Finally, it is able to auto update itself (it checks once a day or you can check manually).

My ingame name is Coccinella - feel free to contact me for any questions or remarks

[Installation](Installation.md)
[FAQ](FAQ.md)