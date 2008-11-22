# Introduction

A version by version list of changes made to the script

## Revision 84 (on Google Code) changes
  1. (minor) Removed border for avatar in profile (issue 16 (on Google Code)).

## Revision 82 (on Google Code) changes
  1. (minor) Removed option to message yourself in the guild list.

## Revision 79 (on Google Code) changes
  1. (minor) Fixed a link for the "Join all" button in profile page

## Revision 77 (on Google Code) changes
  1. (Major) Added warning message to marketplace if you try and buy FSP for less than 100k or more than 110k
  1. (minor) Added debug messages for recall item functionality as people with FF3 were having trouble with it
  1. (minor) Added commas to the overbid value shown in AH (just to make it easier to read)

## Revision 75 (on Google Code) changes
  1. (Major) Preliminary work for custom potion list
  1. (minor) Fixed issue 2 (on Google Code). Now control, alt and meta (Mac's Command) keys are not handled. Extra feature: now you can even copy stuff from the page
  1. (minor) Fixed issue 20 (on Google Code). Guilds are only searched in profile page, not recruits.

## Revision 73 (on Google Code) changes
  1. (minor) Centralize server discovery into a function.

## Revision 70 (on Google Code) changes
  1. (minor) Presentation clean-up. Several colors changes to be more consistent with the web site itself (and be more eye-friendly)

## Revision 68 (on Google Code) changes
  1. (minor) Version check and update are now done completely from code.google.com. Userscripts.org will only be kept as discovery point, new versions should only appear here

## Revision 66 (on Google Code) changes
  1. (minor) Re-added website information to credits
  1. (minor) Changed default location for auto update (I have also changed userscripts.org to reflect this)

## Revision 64 (on Google Code) changes
  1. (minor) Added a button to fetch group stats rather than calculating them every time.
  1. (minor) Colored the group leader green if they were online.

## Revision 60 (on Google Code) changes
  1. (minor) Fixed some minor typos
  1. (minor) Added text to world summary when auto kill is running to notify you if a shield imp got killed by that particular monster issue 7 (on Google Code).
  1. (minor) Added a row to the log coloring to make it look a little nicer (well I think it does)

## Revision 48 (on Google Code) changes
  1. (Major) Script updated to work for any server at fallensword.com. If you installed the script prior to this version you will need to add **`http://*.fallensword.com/*`** to your list of included sites.
  1. (Major) Quick Potion Search function added to auction screen that puts one click links for searching for popular higher level potions.
  1. (Major) Auction one click bid and buyout functionality added. You can now bid on or buyout an item with one click. Also, if there is already a bid, there is a link to outbid by 5% (also one click).
  1. (minor) Minor change to the check for update script to try and fix the issue. Please consider the update functionality to not be working and check for updates manually until you hear differently.
  1. (minor) Removed the log widgets from the sent items screen (adding trade link to player names).
  1. (minor) Enabled auction functionality for search results (this wasn't working previously).
  1. (minor) Removed a space from the stamina mouseover to make it look prettier.

## Revision 47 (on Google Code) changes
  1. (minor) Fix to item coloring where sometimes the item was not colored correctly.

## Revision 46 (on Google Code) changes
  1. (Major) Kill all monsters functionality updated to include kill single and kill type of monster.
  1. (minor) Change to how often the auto update code checks for update.
  1. (minor) Change to how missing buffs list is displayed.
  1. (minor) Minor change for how pages are retrieved
  1. (minor) Fix to the hide completed quest function (was missing one uncompleted quest)
  1. (minor) Small fix to Chat from world function.
  1. (minor) Error fix for FF2 for the group stats calculation function

## Revision 45 (on Google Code) changes
  1. (Major) Added widgets to guild log chat to diminish recall messages not associated with self.
  1. (Major) Change hide guild logic to use X similar to how they work on the profile screen.
  1. (Major) Added fast recall function to guild>report page to recall items without a page refresh.
  1. (minor) Fix to errors on relic stats page.
  1. (minor) Update to buff warning to put it in a better location and make it more user friendly.
  1. (minor) Fix to kill all monsters toggle from world.
  1. (minor) Minor color fixes on guild list.

## Revision 44 (on Google Code)
  1. (Major) Chat box is now fully functional, you can send text to the guild chat.
  1. (minor) Key handling routine is disabled on the page and replicated inside the script.
  1. (minor) "0" key works on any screen, effectively either going back to the "world" page or refreshing it.

## Revision 43 (on Google Code)
  1. (minor) Bugfix for credits

## Revision 42 (on Google Code)
  1. (minor) Change chat box color each time new messages appear

## Revision 41 (on Google Code)
  1. (Major) Chat box displays last 10 (configurable) messages from guild chat (readonly).
  1. (Major) Stamina calculator displays estimated time for when stamina will be full.
  1. (minor) Tightened up guild list (to make room for chat box)
  1. (minor) Added developer credits and website

## Revision 40 (on Google Code)
  1. (minor) Bugfix for using only own guild settings for all other cases (friendly, past, enemy)

## Revision 39 (on Google Code) and older changes
(To be tidied up if someone has time and energy).
  1. Holds a list with the current guild, friendly guilds, old guilds and enemy guilds, so that when you see a profile for member of either guild, a message appears under their name (color and message are customizable).
  1. When you try to dispose of an item (optionally), it retrieves data from the server to find out about the item color, and paints the text of the item with that color. This makes it easy to get rid of e.g. all white (common) items. There's even an option to disable this.
  1. Displays a list of all members of the guild that are currently online, when at the world or chat pages. You can directly buff a player from that list. Any player that has logged in in the last 15 seconds or so, is displayed in yellow (in order to reduce the calls to the server, I don't update the guild list if it has been updated less than 15 seconds ago).
  1. I also incorporated the code and functionality from Fallensword Buffing, with a bit of extra functionality for guild administrators.
  1. Optionally (go to Character > Preferences to enable this) kills all monsters on the spot.
  1. Improved kill functionality - you can optionally kill monsters as usual but with no new page opening, kill all monsters of a single type, or kill every monster on the square you just moved to.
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
  1. The preferences page have some mouseover help.
  1. Finally, it is able to auto update itself (it checks once a day or you can check manually).