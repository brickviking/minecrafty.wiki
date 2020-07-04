# Requirements

Of course, a bash script running on Linux can't do everything itself, especially for some of the functions such as fetching Minecraft versions and launchers. I make copious use of wget and some other common tools in a normal Linux distribution. If you get "command not found" when running this, find out which program's complaining, then apt-get it (or yum, or whatever your package manager is called). Below, you can find a full list of commands required to run this script successfully. This includes java, funnily enough.

Regularly used commands:
* xrandr (every Xorg should have this. Probably Xwayland too.)
* xdpyinfo (xorg-x11-utils for Fedora and other rpm-like distros,
            x11-utils for Ubuntu and possibly other deb-like distros)
* awk (normally installed as gawk)
* sed (preferably GNU sed)
* wget
* java (this can be either openjdk or Oracle Java's JRE)

Occasionally used commands:
* tar (Again, GNU's tar, only used to extract MultiMC and the new launcher)
* pulseaudio (pulseaudio-utils package, we need padsp and pasuspend )

Commands for obsolete launchers:
* zip (used for extracting TerraFirmaCraft launcher)

