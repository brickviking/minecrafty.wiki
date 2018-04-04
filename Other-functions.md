# Useful stuff #

## What got me started

When I first started this script, I wanted to solve a different problem. I was finding that in the bright sunshine we have in New Zealand, that I was having trouble seeing a daytime screen in Minecraft. I most certainly couldn't see anything in a Minecraft night. I found that I could increase the screen brightness before I started the game, run the game, and then reset the brightness after finishing. Of course, I needed to support different video cards, using different video drivers, so the script got updated. Minecraft insisted on resetting the refresh rate on my second monitor every time it shut down, so that needed a fix too. One thing led to another, I discovered Digiex's launcher, and then branched out from there to what I have today.

## Other neat stuff

### Version downloads

Of course, you already know this script supports the download and execution of various [Minecraft launchers](Minecraft-launchers). But did you know that minecrafty will even download most recent vanilla versions of Minecraft clients and servers? I can't do anything much about downloading versions previous to beta-1.9, but every version from then on (including snapshot versions) can be downloaded with this script. Of course, you'll need a custom launcher to run any of these versions, as the default launcher will only run minecraft.jar, and nothing else. At least, not without a lot of help. If you want to download earlier versions, I would suggest the Minecraft Version Changer from TunkDesign, as it is kept up to date, and will even allow you to download older server jarfiles. I've previously used the Digiex launcher which also supported the download of older Minecraft clients, but doesn't support server downloads. In addition, it wasn't being kept up to date when I last checked.

### Environment adjustments

Minecrafty can execute your launcher with three different memory settings, good for when you just need to give your launcher a bit of headroom. As well, it can change screen brightness (or gamma, or both), resetting it back when you've finished playing. I also provide a refresh-rate correction if your minecraft is prone to resetting your second screen's refresh rate back to 60 Hz. It's no big deal on a modern LCD/LED display, but those older CRT displays can look bad at 60Hz.

On Linux, Pulseaudio sometimes isn't the best at playing happy families. If you often find that you can't hear anything else when Minecraft is running, then Pulseaudio could be an issue. I added a function to temporarily disable pulseaudio for the duration of your game, but I'm not sure the code is "rock solid". It may work for you, it may not.

### Run a server

And finally, something I sneaked in here, because I don't use it much. Remember that minecrafty can download vanilla servers? Well, here's the way to get them running - feed the name to minecrafty using -s servername.jar. An example of how I run this:

`$ minecrafty -s minecraft_server.jar`

This will launch the server in .minecraft/server/minecraft_server.jar, which will open its own console up, ready for you to interact with. Any of the memory switches apply to this server just like they do to clients. Of course, you don't have to use exactly this name, I use craftbukkit, so I name the server appropriately.

