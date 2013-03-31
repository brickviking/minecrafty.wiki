## Minecrafty - make minecraft a little bit easier to start

Welcome to my little bash4 project, designed to make life for Minecrafters just a little easier. Currently everything that it's capable of is listed in the README.md that comes along for the ride with this project, but I'll re-summarize here. In effect, this program is a front end for most of the common [Minecraft Launchers](Minecraft launchers). If you don't have them, this script can download them for you. Once you have them, you can start them up from this script. In addition, this script can download various vanilla versions of Minecraft clients and servers. 

Currently, I'm not supporting mod downloads or texturepacks. In short, go to [Minecraft Forums](http://minecraftforums.net/) and look up the mods.

## Usage

Normally, this is best used from a bash4 commandline, found in most versions of Linux. This comes in various guises, such as Gnome Terminal, Konsole, or xterm. Running the script with a parameter of -h gives a quick explanation of what switches you can feed this. In addition, the -l and -f switches also have their own separate help, accessed as  -l help  or -f help. 

`$ minecrafty -h`

`$ minecrafty -f help`

`$ minecrafty -l help`

I put most of the vanilla launchers into the .minecraft/bin directory so it can be backed up to a pendrive to retain all your settings intact. The only things left out of .minecraft are the Craftland, FeedTheBeast and Technic launchers, as they each use their own directory structure. Variables in the script near the top describe where I chose to put each of those. 

### Important

One more thing, and it's rather important. Minecraft provides a minecraft.jar from their website. It's the launcher, it's not the actual game jar file. To download the default launcher, I simply run:

`$ minecrafty -f launcher`

This downloads the minecraft.jar launcher, __renames it__, and puts it into _.minecraft/bin/minecraft_launcher.jar_. I needed to rename this so it didn't get clobbered by the default minecraft.jar that contains the game. Once it is downloaded, simply re-run the script to launch it:

`$ minecrafty -l launcher`

And you now have a copy of the vanilla Minecraft launcher running. 

As the launchers take care of keeping their revisions of Minecraft up to date, I will only directly support downloading the launchers. I cannot provide any further help for these various launchers, as they already have perfectly good websites and support structures in place.

Aside from that, there are no other real differences you need to know, but be aware this project is still in progress. I will seriously consider useful contributions.