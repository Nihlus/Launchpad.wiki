So, you're a game developer who wants to dive right into using Launchpad to deploy your game. You've come to the right place!

## Prelaunch Checklist
Let's begin with a quick inventory of thing's you'll need before we begin.
* Launchpad binaries (Download or compile from source)
* A copy of your game, ready to be deployed to your customers
* An internet-connected server (preferrably Debian-based. Any will do, but it's easier that way)
* A dynamic DNS URL or a static public IP address

Once you have all of these things, we can begin setting you up with a live copy of Launchpad.

## 1. Setting up your server
First of all, we're going to set up the file structure for your server. This will be more or less complicated depending on whether or not you have a Debian-based server. It shouldn't take more than a few minutes either way, but Debian is simpler. Debian systems include Debian, Ubuntu, Linux Mint and KNOPPIX to name a few.

#### 1.1 Debian
Start off by downloading the setup script from GitHub. You can do this manually, but it's easiest to do it via wget.

    ~$ wget https://raw.githubusercontent.com/Nihlus/Launchpad/master/Scripts/launchpad-server-setup.sh

After you've done this, simply make the script executable and run it as root. Follow any on-screen instructions.

    ~$ chmod +x launchpad-server-setup.sh
    ~$ sudo ./launchpad-server-setup.sh

Once the script has finished, you're ready to start uploading your game! Everything the script did happened in /srv/ftp, so that's where you want to go.

#### 1.2 Non-Debian (Linux)
Not using Debian? That's fine, although you will need to do some work manually.

##### 1.2.1 FTP Server
Start off by installing an FTP server of your choice. I'm going to use vsftpd, as it's simple and secure (well, as secure as FTP can be, but security isn't very important in our case).

If you're running a distro with yum as its primary package manager, you can install it like this:

    ~# yum install vsftpd

Once this is done, you'll need to edit some of its settings. Head into /etc/, where vsftpd stores its configuration file and open it with your editor of choice. Inside it, change these settings:

    anonymous_enable=YES
    write_enable=YES
    local_umask=1022
    anon_upload_enable=NO

If any of the options are prefixed with a hash (#), remove it. The hash comments out the line, making it ineffective.

After this, restart vsftpd. The command should be similar to this:

   ~# /sbin/service vsftpd restart

You should now have an FTP server installed.

##### 1.2.2 Folder Structure
Head over to /srv/ftp - we need to create a couple of folders here which Launchpad will be expecting.

Run these commands in /srv/ftp:

    mkdir game
    mkdir game/Win64
    mkdir game/Win32
    mkdir game/Linux
    mkdir game/Mac
    mkdir game/Win64/bin
    mkdir game/Win32/bin
    mkdir game/Linux/bin
    mkdir game/Mac/bin
    mkdir launcher
    mkdir launcher/bin

    chown -R root:ftp game
    chown -R root:ftp launcher
    
    #vsftpd will fail voluntarily if the FTP root is writable, if we're jailing users.
    chmod ugo-w /srv/ftp

    chmod -R g+rwX game
    chmod -R o+r game
    chmod -R g+rwX launcher
    chmod -R o+r launcher

This should create a folder structure which looks like this, excluding the couple of files:
![Serverside Folder Structure](http://i.imgur.com/2rdvMrC.png)

The files you see above are part of Launchpad's system, but we're getting ahead of ourselves. Read on!

#### 1.3 Non-Debian (Windows)
##### 1.3.1 FTP Server
Hoo boy. There are tons and tons of servers out there for Windows, and I can't rightly say I have any experience with any of them. Find one that you like and install it.

Once you've found some server software, create at least one user account with write permission on the server, and allow anonymous users to download files.

#### 1.3.2 Folder Structure
Now you need to create a couple of folders which Launchpad will be expecting. Don't skip any of them!
The folder structure you need to create looks like this (folders are blue). Don't create the "ftp" folder - that's the root folder of your FTP server:
![Serverside Folder Structure](http://i.imgur.com/2rdvMrC.png)

When you're done, your root should have the folders "game" and "launcher" in it, with a couple of subfolders inside them.


### 1.4 Uploading your game
At this point, you should have a full folder structure in your server. Wonderful!
Now, identify the platform target you want to publish your game to - there should be four folders in /game, each serving a platform.

    /game/Linux
    /game/Mac
    /game/Win32
    /game/Win64

Let's say we want to upload a 64-bit version of your game. Keep your files at the ready!
What we need to do first is configure your local copy with some additional files.

#### 1.4 Extra Files
Open the folder where you keep your copy that you want to distribute to your users. There, create a file named GameVersion.txt. Open it - here, we'll add a useful version to your game which Launchpad will be aware of. Every time you want to update the version your customers have, you'll need to change this file and increase the version inside it.

The contents of the file should be a single line, matching this pattern:

   [major].[minor].(build(.revision))

For example, the contents of a GameVersion could look like this:
![Game Version](http://i.imgur.com/yOswicr.png)

There's a major version of 1, a minor version of 1, and an optional build number of 0. The revision number has been skipped. If I wanted to update this game, I could upload a new version of binaries and change the version to something higher, like 1.2.0, 1.1.0.1, or 1.1.2.

Next, we need to generate a manifest for your game. 


##### 1.4.1 Windows
Download this little app: STUB:WindowsManifestUtil

##### 1.4.2 Linux or Mac
Download this little app: STUB:UnixManifestUtil




### Final touches