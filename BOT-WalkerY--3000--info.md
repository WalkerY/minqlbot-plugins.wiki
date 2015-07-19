# IRC Channel
In case you need more specific information or want to see if bot is working you can join **#walkerybot** channel on QuakeNet using your irc client or this link: [http://webchat.quakenet.org/?channels=walkerybot&uio=d4](http://webchat.quakenet.org/?channels=walkerybot&uio=d4). You can check players on server and game status with commands **.players** and **.map**.

# Clan Arena Server Rules
1. There is **no minimum skill rating** to connect to server.
1. Players with accounts newer than 60 days or with less than 180 games completed are muted and kicked automatically. Those players see the message with info why they are going to be kicked.
1. Players whose quits number on their QL profile from all gametypes and servers is higher than 25% of their total games completed are muted and kicked automatically.
1. Players who have more quits on this server than 10% of their total number of games on this server after 50 games are permamently banned. If they have played fewer games they are permamently banned if they have more than 5 quits.
1. Bot during warmup and on game start **chooses players and balances teams automatically**, it creates teams of maximum size 4 and minimum size 1 depending on how many players are available. Teams are reset on each 'ready' status change by any player.
1. **If there are no free slots on server bot will kick weakest player**, it chooses from all players during warmup and from spectators during match. There are 16 slots and one must be always free so that new players can connect. It kicks weakest player after 10 seconds and if its the recently connected player after 55 seconds. **So for about one minute server may be full.**
1. Votes to kick players during game are auto-vetoed by bot.
1. Votes to change map during game are auto-vetoed by bot.
1. For Flooding/spamming player is auto-banned for 1 hour, if its mid-game it may result in auto-quitban. More than 5 consecutive smileys in seperate lines may be too much if typed fast. Bot is more restrictive in case of spamming bot commands or votes.
1. Players that leave or spec during game are auto-banned for up to 6666 hours, usually 48 - 900 hours depending on following factors: number of games played on server by a player, was the quit from losing team, scores. It doesn't matter if it was because player lost internet connection.
1. If sb disconnects or moves to spec during game, its automatically aborted.
1. When 6 players or 66 percent of players are ready during warmup auto-allready timer starts counting and after 45 seconds bot will do auto-allready. Those that won't be ready at that time will be auto-afked.
1. Players that haven't been playing for more than 20 minutes are marked afk automatically.
1. Players that join teams are marked as playing automatically.
1. Players that connect to server are marked as playing by default.
1. When a player that is banned for other reason than having a new account connects to server, he is allowed to talk, sees a message with the reason of ban, but cannot join and is kicked after a few seconds.
1. Encouraging players to switch server using in-game chat on server is forbidden.
1. Harassing weaker players because of their skills is forbidden.

## Commands
* _!afk_ - mark yourself as not playing
* _!afk nick_ - mark player _nick_ as not playing (if in teams he will be specced automatically), requires permission level 2
* _!here_ - mark yourself as playing
* _!perms_ - lists players with permissions on server
* _!queue_ or _!q_ - shows queue with afk/playing status and waiting time of each player
* _!selo_ - show ratings of all players on server
* _!elo nick_ - show rating of player _nick_
* _!abort_ - starts abort vote or aborts the game if called by perm 2 player
* _!myperm_ - shows your permission level

Those are not all the commands available.

## Undesired situations
* When QLranks is not working well setting teams will not work properly and top players won't be put into teams.
* When bot doesn't have op permission it wont do anything.
* When QL crashes bot may be absent.

## Useful damage and tactics
* *useful damage* - damage that player dealt during rounds his team won
* *tactics* - how much of players damage was useful as a percentage of his total damage during match with tactical penalty for lost rounds.
* *total damage with tactical penalty* - total damage player dealt during match. With the exception that for each round player lost and didn't deal at least his average dmg, the average dmg is considered instead of actual dmg dealt for this round as a penalty for the player not to do the dmg he was able to do for sure during that lost round.

### So what does it mean?
* *useful damage* - useful dmg shows how much you helped your team in practice and reflects your overall skill and performance during the particular match.
* *tactics* - tactics is overall skill minus weapons skill and it shows if you could do better in the particular match by changing tactics with your current weapons skills. Tactics is doing damage at the right time during rounds (as early as possible as much as possible by taking reasonable risks), choosing targets and positioning yourself well in order to maximize chances of winning the round. Tactics is hugely influenced by ability to work with all members of your team and adjust to opponent.

_It could be improved by taking into consideration that dmg dealt to the stronger target is to some extent more valuable than dmg dealt to weaker opponent, but its impossible with current QL client implementation. Anyway, it's a non-issue if all players represent similar skill._

### Donations
If you like the server, bot or plugins I created and would like to support me you can donate with this link: [PayPal](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=4PXEXXUF3K6ZL&lc=PL&item_name=WalkerX&item_number=QL&currency_code=EUR&bn=PP%2dDonationsBF%3abtn_donate_LG%2egif%3aNonHosted) or with Bitcoins to this address: [1EE2PykGgjfGzyHBwEbDPYUESRn9LjpkzW](bitcoin:1EE2PykGgjfGzyHBwEbDPYUESRn9LjpkzW?label=Donations%20Bot%20WalkerY)