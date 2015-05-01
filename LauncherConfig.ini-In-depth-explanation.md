In this article, we'll go over each key in the Launcher's config.

##### The default configuration
    [Local]
    LauncherVersion = 0.1.0
    GameName = LaunchpadExample
    SystemTarget = Linux
    GUID = 514385b1-5624-4b89-a158-6f2d4509fef7

    [Remote]
    FTPUsername = anonymous
    FTPPassword = anonymous
    FTPUrl = ftp://directorate.asuscomm.com

    [Launchpad]
    bOfficialUpdates = true


In the launcher config, we have three primary sections. Each one of these contains one or more options which are used by the launcher to talk to the file server, query for updates and report back home.

#### Local
##### LauncherVersion (System.Version)
The launcher's version. This value is read-only, and is reset to the version set in the source code each startup. This is the version that the launcher compares against when checking for updates to itself.  
  
##### GameName (String)
The name of the installed game. This value is used to find the executable (which is assumed to be named the same as the game), and is also displayed in the window title of the launcher.  
  
##### SystemTarget (ESystemTarget)
The platform the launcher will download the game for. This value is an enum, and determines what operating system the launcher is downloading for.  

This value can be one of the following:
* Linux
* Mac
* Win32
* Win64  
  
If it is not, problems will occur and the launcher will be sad. Don't let the launcher be sad :(  
  
##### GUID (String)
This value is generated the first time the launcher starts. It's used to uniquely identify the launcher when it sends anonymous useage stats. Please don't tamper with this value, as that would affect the what little data I collect.  
  
#### Remote
##### FTPUsername (String)
The username which is used to authenticate with the FTP server. You can usually leave this as anonymous, as having a login is largely redundant. Still, it can be used to employ actual logins to the FTP server, should that be of interest.

##### FTPPassword (String)
The password for the username specified above. You can usually leave this as anonymous for the same reasons as above.

##### FTPURL (URL)
The URL to the server providing the files for your game. This value must be prefixed with ftp://, or you may not be able to download any files whatsoever.

#### Launchpad
##### bOfficialUpdates (Boolean)
Determines if the launcher should check its version against the official Launchpad server and download updates from there. If it's set to false, it instead checks against the provided FTP server - that means that you have to provide both installation packages and versioning!