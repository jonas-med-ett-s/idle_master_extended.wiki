# 💫 FREQUENTLY ASKED QUESTIONS

---

## Why don't I get all the cards for a badge?

There are two possible reasons for not getting card drops for your games:
1. The game was **free** and does not give you any card drops: ["Games are now given away under 100% off discount, and no longer drop trading cards."](https://twitter.com/SteamDB/status/1106605724078084096)
1. You have received all the cards you are eligible for: [Make sure you are eligible for card drops](https://github.com/JonasNilson/idle_master_extended/wiki/Idling-complete)

All card drops are handled by the Steam servers and you are **not** supposed to get all the cards for each badge:

- [Official Steam Trading Cards FAQ](https://steamcommunity.com/tradingcards/faq/)

---

## Why are the card drops so slow? I have waited hours!

The card drop rates are handled by the Steam servers. There is nothing Idle Master Extended can do about that.

Your drop rate will depend on several factors such as:
- Steam account status (e.g. [Limited User Accounts](https://help.steampowered.com/en/faqs/view/71D3-35C2-AD96-AA3A)).
- Steam account level.
- Number of games you have refunded recently. 
- How often a game publisher has set cards to be dropped in their game.

Some threads covering this frequently asked question:
- GitHub Issues:
  - [I don't get any cards](https://github.com/JonasNilson/idle_master_extended/issues/402)
  - [I didnt get any cards after a few hours](https://github.com/JonasNilson/idle_master_extended/issues/306)
  - [I don't get cards/cromos](https://github.com/JonasNilson/idle_master_extended/issues/234)
- Steam Community 
  - [Trading card drop rate extremely low all of a sudden for me](https://steamcommunity.com/discussions/forum/0/3476233614737982867/)
- Reddit: 
  - [About Card drops time](https://www.reddit.com/r/Steam/comments/wofw6y/about_card_drops_time/)
  - [Trading cards won't drop, even after 2 hours.](https://www.reddit.com/r/Steam/comments/4eqfgs/trading_cards_wont_drop_even_after_2_hours/)

---

## How can I stop spamming my friends with games Idle Master Extended starts?

Based on that Idle Master Extended will start processes on your computer that Steam thinks are actual games there are two alternatives to hide your currently played games:

- **Alternative A**: Change privacy settings on your profile to stay online without your friends knowing which games you are playing
  - [Private game details](https://github.com/JonasNilson/idle_master_extended/issues/346)
  - ![image](https://user-images.githubusercontent.com/5990550/186978281-9bb63502-ce9a-4379-9f95-b6ba286049b1.png)
- **Alternative B**: Change your current online status to invisible

---

## Steam thinks my idled games are installed. What can I do?

For some reason Steam will cache your game status and this can result in them being marked as installed, even though they are not. The following should fix the game status cache:
1. Restarting Steam
1. Clearing the download cache and restart Steam again

GitHub Issues:
- [[BUG] Steam Library issues](https://github.com/JonasNilson/idle_master_extended/issues/408)

---

## Why is Idle Master Extended marked as malware?

A few security vendors are marking Idle Master Extended as suspicious software based on the behavior of the executable ([this is true for the original Idle Master as well](https://github.com/jshackles/idle_master/commit/54c29261403d631702aefde4f7cc99057d36d7c5#commitcomment-29700996)). In short there are parts of the program that some anti-malware vendors consider risky, e.g. creating configuration files in the user directory and dropping `steam-idle.exe` plus `steam_api.dll` on startup.

- More details: [Virustotal report for v1.8.0](https://www.virustotal.com/gui/file/2506efaa1999e2b443caeb9705f8cf095d5e3167ba8ec1a5b51cd07acc2fbfa8/detection)
  - ![image](https://user-images.githubusercontent.com/5990550/187280023-aac91fdc-afba-4e76-84d5-5b4ae982d8ec.png)

