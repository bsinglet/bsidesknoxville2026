# Game Hacking Bootcamp: Zero to Cheater in 45 minutes
> [!IMPORTANT]
> This repo is still being updated, check back in a few days for more resources, but I wanted to make sure attenedees from the conference today had some resources right away

Thank you to everyone who attended my "Game Hacking Bootcamp: Zero to Cheater in 45 minutes" talk at BSides Knoxville 2026! I'm working on getting all the resources mentioned up here.

If you'd like to contact me, I'm in the 10sec Slack, I'll also setup an email soon related to this.

I have a rough version of the slides uploaded already and I will get the demo videos up soon.

### Game featured in the talk
-[Black Skylands](https://store.steampowered.com/app/1143810/Black_Skylands/) - I chose this game as the target because it is a 64-bit Windows game, written in Unity Mono, so it's very easy to decompile and modify with the tools shown. It's also a very fun game.
### Tool for checking your Steam library
I mentioned briefly in the talk that I have a [vibecoded app](github.com/bsinglet/steam-depot-scanner) that will index the files of every game you own in Steam, specifically calling out files related to Unity Mono games and anything with general PDB debugging symbols left behind, but you can also use it to look for any file type. This is very useful for picking hacking targets without having to download games first and search through their files.
### Games designed to be hacked
There are three I know of that are meant to be hacked, analogous to deliberately vulnerable VMs on Hack the Box or TryHackMe. These are great starting points before you experiment with regular, commercial games.
- [Squally](https://store.steampowered.com/app/770200/Squally/) - A game that has to be hacked for you to win it. This one has a number of in-game tutorials for beginners.
- [GameHacking 101](https://www.gamehacking.gg/?p=20f50369c35980f486a4e49d03d42037&pm=c) - Another game that you can only beat by hacking it. This is a Unity Mono game like the one I demoed in my talk, so the same tools will work on this one.
- [Pwn Adventure 3: Pwnie Island](https://www.pwnadventure.com/) - The biggest and most advanced of these three, there are dozens if not hundreds of write-ups on this because of how good it is. What we covered in the talk will help you get started in this game, but the more advanced sections will require skills like reverse engineering a custom network protocol, constraint solving to solve massive puzzles, and you'll need a formal decompiler like Ghidra to make sense of its code as it is an Unreal game with debugging symbols, not a Unity one.
### Websites
- [Guided Hacking](https://guidedhacking.com/) - Home of the Game Hacking Bible. This is the biggest and best source on the topic. Their tutorials are behind a paywall that is a pretty large investment into the hobby, but more than worth it if you can afford it. They also have tons of free videos on their YouTube channel [Guided Hacking](https://www.youtube.com/@GuidedHacking)
- [Gamehacking.academy](https://gamehacking.academy/) - Free book/website on the subject, uses a lot of open source games. Great explanations of a wide range of cheats. 
- [Gamehacking.gg](https://www.gamehacking.gg/) - DefCon Game Hacking Village's site; hosts tutorials, original games designed to be hacked, and links to their discord.
- [SteamDB](https://steamdb.info/) - Information on game engines and anticheat technology, ability to see lists of files included with games very promising for identifying PDBs and other diagnostic info.
### YouTube/Twitch
- [Guided Hacking](https://www.youtube.com/@GuidedHacking) - Official YouTube channel of the Game Hacking Bible site, still a very active part of their freemium offering of tutorials.
- [Nathan Baggs](https://www.youtube.com/@nathanbaggs) - Streamer and YouTuber who has done many videos showing how he patched classic games from Win 95/98 error to run on modern Windows, videos on cheating in various game engines, etc. Highly watchable and deeply technical.
- [swedz](https://www.youtube.com/@SwedishTwat) - Short, easy to follow tutorials on common hacks, often using Python and modern frameworks
- [cazz](https://www.youtube.com/@cazz) - Similar to swedz, good, up to date tutorials.
- [Live Overflow](https://www.youtube.com/@LiveOverflow) - More general hacking, but his playlist on PwnAdventure 3 is one of the best.
- [A Fascinating Chap](https://www.youtube.com/@AFascinatingChap) - Professor at University of Wisconsin who has made playlists of his class on game hacking, focusing on PwnAdventure 3, also a lot of Let's Hack videos of other games.
- [DougDoug](https://www.youtube.com/@DougDoug) - Streamer who makes lots of entertaining mods and hacks, releases most of them open source.
- [Blurbs](https://www.youtube.com/@Blurbs) - Similar to DougDoug, writes all kinds of weird mods for AAA games like Skyrim, GTA V, RDR2, etc.
- [BoundaryBreak](https://www.youtube.com/@BoundaryBreak) - This isn't a game hacking channel, but it is a game internals channel. Watching these videos taught me a lot about the set design/cinematography aspect of game design.
