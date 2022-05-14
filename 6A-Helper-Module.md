# 6A Helper Module (Owner usage only)

* AnnounceHere / AH / ah - adds the channel the command is used in to the channel announce/changer list
* Announce / A / a - sends an embedded announcement for provided string message to all linked channels (use "" to wrap multiple words into one 'string')
* Change / CH / ch - changes the name of all the linked channels in announcelist to match provided string (use "" to wrap multiple words into one 'string')
* Off / off - changes the name of all the linked channels in announcelist to $"{bot.username} offline❌"
* On / on - changes the name of all the linked channels in announcelist to $"{bot.username} 'providedstring'✅"
* Yeet / yeet - leaves the server the command is executed in

examples:

&Announce "Bot is taking a break for a bit"

&Change "Bot Channel Name Example"

&Off (All linked channels will be renamed to = {bot.username} offline❌)

&On lgpe (All linked channels will be renamed to = {bot.username} lgpe✅)

![announceexample](https://media.discordapp.net/attachments/767623266536783892/972683157629452399/unknown.png)
