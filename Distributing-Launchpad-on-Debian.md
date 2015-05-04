Distributing Launchpad on Debian is most easily done through a .deb package. When creating such a package, there are a few important points you should be aware of.

This article will be written from the perspective of a user who has never created a debian package before. If you are an experienced user, you can skip to the summary.  
  
## Creating a .deb package
#### Files
First of all, you're going to need a complete and configured build of Launchpad. You should, at this point, have downloaded or built it from source and filled out the launcher's config.  
  
Additionally, you should have an icon which represents your game handy - we'll need it later. It's not mandatory, but it will make your game distinguishable from any others that may be using Launchpad to distribute them.  
  
A short intro to Debian package files - Debian packages are, essentially, archives that contain a copy of the file system. Inside the archive, you'll find an exact copy of the folder structure which your package will apply over the existing one. Let's take an example:  
  
Your package contains this folder structure:

    /usr/lib/GreatGame/
    /usr/bin/greatgame
    /usr/share/applications/greatgame.desktop
    /usr/share/pixmaps/GreatGame_Icon.ico

If you were to install this package, those exact files and folders would be copied over to the root filesystem. There, they will merge with already existing files and folders, placing your game exactly where you want it. It's very simple, and very clever.  
  
Now, in order to create a package for your game, create a new folder where you'd like to work. I'm going to do this on my desktop. Name the folder according to the following specification:

    <gamename>-<launchpadversion>-all

Since I'm going to be creating a package for the example game that comes along with Launchpad, mine will look like this:

![Package Folder](http://i.imgur.com/FbDIOEg.png)

Inside the folder, create two new directories:

![Package Folder Inside](http://i.imgur.com/hATQMEH.png)

Naming is very important here, so make sure you match the case exactly. Linux is case-sensitive, which is something often overlooked.




#### The control file

#### Building your .deb file


#### Summary
Your package should be constructed as a normal C# mono package, with an execution script in /usr/bin and the actual binaries in /usr/lib/<YOURGAME>/. You must, unconditionally, include the *.dll.config files generated when building in Debug mode - without them, Launchpad can't find the proper local .so files.

Launchpad depends on the following packages:
* mono-complete
* libwebkitgtk-dev
* libnotify-cil-dev

Add any dependencies that you may have added if you're distributing a custom build of Launchpad.

A sample package can be downloaded here: [launchpad-0.1.0-all.deb](https://dl.dropboxusercontent.com/u/35498755/Launchpad/Packaging%20Examples/launchpad-0.1.0-all.deb
)
