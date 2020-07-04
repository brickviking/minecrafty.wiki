## Minecrafty - make Minecraft a little bit easier to start

Welcome to my little bash4 project, designed to make life for Linux Minecrafters just a little easier. Currently everything that it's capable of is listed in the README.md that comes along for the ride with this project, but I'll re-summarise here. In effect, this program is a front end for most of the common [Minecraft Launchers](Minecraft-launchers). If you don't have them, this script can download them for you. Once you have them, you can start them up from this script. In addition, it can download most vanilla versions of Minecraft clients and servers. 

Currently, I don't support mod downloads, as this is normally handled by modpack launchers such as the FeedTheBeast launcher. I also don't support downloads of texture packs, resource packs or data packs. In short, go to [Minecraft Forums](http://minecraftforums.net/) and look up the mods or other things you need.

## Usage

Normally, this is best used from a bash4 commandline under Xorg (or perhaps Wayland, I haven't tested this), found in most versions of Linux. This comes in various guises, such as Gnome Terminal, Konsole, or xterm. Simply trying to run this from the Alt-F2 window won't give you the terminal, which can give you very useful information in case something goes wrong while running minecrafty. Running the script with a parameter of -h gives a quick explanation of what switches you can feed this script. In addition, the -l and -f switches also have their own separate help, accessed as  -l help  or -f help. 

`$ minecrafty -h`

`$ minecrafty -f help`

`$ minecrafty -l help`

### Data files

I put most of the vanilla launchers into the .minecraft/bin directory so it can be backed up to a pendrive to retain all your settings intact. The only things left out of .minecraft are the Craftland, FeedTheBeast and Technic launchers, as they each use their own directory structure. Variables in the script near the top describe where I chose to put each of those. 

### Important

One more thing, and it's rather important. At least for Linux, Mojang provides a Minecraft_Launcher.tar.gz from their website. It's the launcher, it's not the actual game jar file. To download the default launcher, I simply run:

`$ minecrafty -f newlauncher`

This downloads the modern Minecraft GUI launcher, __renames it__, and puts it into `.minecraft/bin/Minecraft_GUI_Launcher.tar.gz`. I needed to rename this so it didn't get clobbered by the default minecraft.jar that contains the game. It then extracts the launcher file into .minecraft/minecraft-launcher, backing up the previous version of the launcher installed. Once it is downloaded, simply re-run the script to start the default launcher:

`$ minecrafty -l newlauncher`

And you now have a copy of the vanilla Minecraft launcher running.

Fetching the FeedTheBeast launcher is done in a similar way:

`$ minecrafty -f ftb`

Executing this excellent launcher for Feed The Beast works like this:

`$ minecrafty -l ftb`

Your FTB experience will then begin. In each case, closing the launcher (whether default or no) will exit the minecrafty script.

As the launchers often take care of keeping their revisions of Minecraft up to date, I will only directly support downloading the launchers. I cannot provide any further help for these various launchers, as they already have perfectly good websites and support structures in place. Aside from that, there are no other real differences you need to know, but be aware this project is still in progress. I will seriously consider useful contributions.

The beauty of using a bash script instead of a java/C/whatever binary is that bash comes with every version of Linux there is. The script is easy to edit to add further launchers in the future, so if you want to add code, feel free. This script is under a Gnu Public Licence (V2) but given that it's source code and executable code together, by definition the source will always be supplied.

### Obsolescence, or when things don't get updated

I put most of my coding efforts into providing client downloads, and as most of the older launchers are no longer being updated, I haven't kept up with launchers dropping off the radar. If you find that a launcher won't download, you'll probably have to find an alternative location, or select an alternative launcher if you don't want the vanilla one that already comes with Minecraft. I believe the MultiMC project has kept their launcher up to date, as it's the recommended one for running the Aether project or FeedTheBeast.

