# Useful stuff #

## What got me started

When I first started this script, I wanted to solve a different problem. I was finding that in the bright sunshine we have in New Zealand, that I was having trouble seeing a daytime screen in Minecraft. I most certainly couldn't see anything in a Minecraft night. I found that I could increase the screen brightness before I started the game, run the game, and then reset the brightness after finishing. Of course, I needed to support different video cards, using different video drivers, so the script got updated. Minecraft insisted on resetting the refresh rate on my second monitor every time it shut down, so that needed a fix too. One thing led to another, I discovered Digiex's launcher, and then branched out from there to what I have today.

## Other neat stuff

### Version downloads

Of course, you already know this script supports the download and execution of various [Minecraft launchers](Minecraft-launchers). Minecrafty will also download most recent (as in anything after beta-1.9) vanilla versions of the Minecraft client and server jarfiles.

Back in the days when Minecraft first started, the default launcher didn't provide for downloads of other versions, it simply kept your Minecraft client up to date with the latest version available at the time. This understandably caused issues when servers failed to keep up to date, and other launchers such as DigiEx and skmclauncher allowed for running alternative client versions of Minecraft, and keeping them up to date so you could keep connecting to those servers until they updated to the latest version.

Now of course, the default Minecraft launcher will download practically every version they support, aside from a few really early pre-beta versions; this has made most of the older launchers irrelevant. I've previously used both the Digiex launcher and the skmclauncher, neither were being kept up to date when I last checked. There was also a change in the way clients were meant to log the user in before running the client, which some launchers didn't keep up with.

### Environment adjustments

Minecrafty can execute your launcher with three different memory settings, good for when you just need to give your launcher a bit of headroom. As well, it can change screen brightness (or gamma, or both), resetting it back when you've finished playing. I also provide a refresh-rate correction if your Minecraft is prone to resetting your second screen's refresh rate back to 60 Hz. It's no big deal on a modern LCD/LED display, but those older CRT displays can look bad at 60Hz.

On Linux, Pulseaudio sometimes isn't the best at playing happy families. If you often find that you can't hear anything else when Minecraft is running, then Pulseaudio could be an issue. I added a function to temporarily disable pulseaudio for the duration of your game, but I'm not sure the code is "rock solid". It may work for you, it may not.

### Run a server

And finally, something I sneaked in here, because I don't use it much. Remember that minecrafty can download vanilla servers? Well, here's the way to get them running - feed the name to minecrafty using -s servername.jar. An example of how I run this:

`$ minecrafty -s minecraft_server.jar`

This will launch the server in .minecraft/server/minecraft_server.jar, which will open its own console up, ready for you to interact with. Any of the memory switches apply to this server just like they do to clients. Of course, you don't have to use exactly this name, I use craftbukkit, so I name the server appropriately.

