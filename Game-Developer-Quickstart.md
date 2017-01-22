So, you're a game developer who wants to dive right into using Launchpad to deploy your game. You've come to the right place!

## Prelaunch Checklist
Let's begin with a quick inventory of things you'll need before we begin.
* Launchpad binaries ([Download](http://directorate.asuscomm.com/files/public/Launchpad/download.php?format=zip) or compile from source. It is **highly** recommended that you build from source if you want full control)
* A copy of your game, ready to be deployed to your customers
* An internet-connected server (preferrably Debian-based. Any will do, but it's easier that way)
* A dynamic DNS URL or a static public IP address
* If you're on Windows: [GTK# for Windows](http://www.mono-project.com/download/#download-win) installed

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
    local_umask=022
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

##### 1.3.2 Folder Structure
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

The purpose of the manifest is to provide a way for the launcher to know what should and shouldn't be in a complete installation of your game by way of relative paths, MD5 hashes and size data. It will download everything in the manifest as a local installation for your customer.

To generate a manifest, download this little app: [Launcher Utilities](http://directorate.asuscomm.com/files/public/Launchpad/Utilities/LaunchpadUtilities.zip)

Open it up. You should see a simple interface where you can choose a folder. Select the folder containing your game binaries and GameVersion.txt. Keep in mind that once you've generated the manifest, you can't add files to this folder.

![Launchpad-Utilities (GTK# on Linux)](https://i.imgur.com/ImmGT8a.png "Launchpad-Utilites (GTK# on Linux)")

Hit "Generate Game Manifest", and the manifest should start generating. It will end up as two files on the same level as your game folder.

    .
    <YourGameFolder>
    GameManifest.txt
    GameManifest.checksum


You now have everything you need to upload your game! 

Open the server with an FTP client of your choice, and navigate to /game/Win64/ (or whichever platform is applicable to you. There should be a single folder named "bin" here. Upload all of the files inside your game folder to this folder - make sure you get the files and not the folder itself.

Then, upload the two manifest files to the same level as the bin folder. The final result should be three items in Win64 (or which platform is applicable) - one "bin" folder with your game in it, and two manifest files.

Finally, create a file named ".provides" in the platform directory. Without it, Launchpad will not download anything from the platform in question - think of it as an on/off switch for that distribution. It's excellent for when you want to upload a new version (when you'd just rename or remove the file), or if you're not ready to release yet but still want to have the files on the server. 

### Final touches
You're almost done - props for sticking with me this far!
Head into /launcher - it should be right next to /game. Inside it, you'll find a single folder - "bin".
If you plan on distributing your own version of Launchpad to your users (perhaps with some additional code, a stylized UI, a login system etc), this is where you'll be placing files. You can read more about that in [[Distributing a Custom Build of Launchpad|Distributing-a-custom-build-of-Launchpad].

What we're doing here is creating a changelog for your game! The changelog is a .html file which resides next to this bin folder. You can put anything in it, and it'll automatically be shown to your users in the launcher. Neat!

You can download a very simple sample changelog here: ftp://directorate.asuscomm.com/launcher/changelog.html

This changelog will only display the raw HTML in the launcher, so you may also optionally set a changelog url in the configuration file, which will load it with full CSS theming.


##2. Setting up Launchpad
Our final step is to get a working copy of Launchpad hooked up to the server. If you download a prepackaged binary version of Launchpad, you can start editing the config files right away. If you compiled it from source, start it and say no to the startup dialog - it'll generate the config files for you.

If you've followed this guide to the letter so far, there are only a few changes you need to make. Open up the folder with binaries.

Open the folder named "Config" in Launchpad's folder. Inside it, you will find a single file named "LauncherConfig.ini".

Opening the file, you should find something matching or at least very close to this:

    [Local]
    LauncherVersion = 0.2.3.37876
    GameName = LaunchpadExample
    SystemTarget = Linux
    GUID = 8637b68e-95c3-1941-b34b-7663ea148028

    [Remote]
    ChangelogURL = http://directorate.asuscomm.com/launchpad/changelog/changelog.html
    Protocol = FTP
    FileRetries = 2
    Username = anonymous
    Password = anonymous

    [FTP]
    URL = ftp://directorate.asuscomm.com
    
    [HTTP]
    URL = http://directorate.asuscomm.com/launchpad
    
    [BitTorrent]
    Magnet = 
    
    [Launchpad]
    bOfficialUpdates = true
    bAllowAnonymousStats = true

In Local, change GameName to the name of your game and SystemTarget to whichever platform you are targeting (Win64, if you're following this guide). Leave the other settings as they are.

In Remote, you should only need to change username and password to whatever your remote patching service requires. If it's open, just leave it as is. 

In the future, more protocols other than FTP and HTTP will be supported. Select whichever one suits you best - the feature set is exactly the same. HTTP does support HTTPS, which may be interesting if you want better security. You can change FileRetries if you'd like - that's the number of times the launcher will try to redownload a broken file.

In FTP, set the URL to your FTP server. Make sure it begins with ftp://, otherwise the launcher will cry tears of sorrow because it can't talk with its new friend.

In HTTP, if you've set the Protocol in Remote to be HTTP, set the URL where your launchpad serverside folder structure resides. This would be the root path where the two folders "game" and "launcher" are.

BitTorrent doesn't do anything at the moment.

In Launchpad, you can optionally turn off official updates of the launcher. This means you'll need to host your own copy of any new versions of the launcher, which may be beneficial if you're editing the source code to better fit your game. You can also turn off anonymous usage stats here, but I'd really appreciate it if you let it be on. It lets me know how many people use the launcher, and what games people are playing :) If you want to know more about what stats I collect, have a look at [[Usage Stats|Usage-Stats]].

Save and close the file.

You should now have a fully functioning copy of Launchpad, ready to distribute to your users! Hooray!


##### Further Reading:
[[Distributing Launchpad on Debian|Distributing-Launchpad-on-Debian]]
[[Distributing Launchpad on Windows|Distributing-Launchpad-on-Windows]]