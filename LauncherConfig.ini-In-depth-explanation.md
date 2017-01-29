In this article, we'll go over each key in the Launcher's config.

##### The default configuration
	[Local]
	LauncherVersion = 0.3.0.24157
	GameName = LaunchpadExample
	SystemTarget = Linux
	GUID = 8637b68e-95c3-1941-b34b-7663ea148028
	MainExecutableName = LaunchpadExample

	[Remote]
	ChangelogURL = http://192.168.1.101/launchpad/changelog/changelog.html
	Protocol = HTTP
	FileRetries = 2
	Username = anonymous
	Password = anonymous
	BufferSize = 8192

	[FTP]
	URL = ftp://192.168.1.101

	[HTTP]
	URL = http://192.168.1.101/launchpad

	[BitTorrent]
	Magnet = 

	[Launchpad]
	bOfficialUpdates = true
	bAllowAnonymousStats = true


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
##### ChangelogURL (URL)
A URL pointing to a HTML changelog to display in the launcher. This changelog can be styled as a normal webpage (and is, in fact, navigated to using an embedded WebKit browser on Linux and Mac, and an embedded IE control on Windows).

##### Protocol (String)
The patching protocol to use. Currently, HTTP and FTP are supported. BitTorrent support is in the works.

##### FileRetries (UInt32)
The number of times to retry downloading a failed file. Failure to download a file can be caused by intermittent internet connection, and this setting allows for a little bit of extra safety. You should probably not go over 2 or 3 here.

##### Username (String)
The username which is used to authenticate with the patching server. You can usually leave this as anonymous, as having a login is largely redundant. Still, it can be used to employ actual logins to the server, should that be of interest.

##### Password (String)
The password for the username specified above. You can usually leave this as anonymous for the same reasons as above.

##### BufferSize (UInt32)
The size of the download buffer. Tweaking this value can improve download speeds depending on the bandwidth of your server.

#### FTP
##### URL (URL)
The URL pointing to the base directory of the launcher on your patching server. For the FTP protocol, this should be prefixed with `ftp://`.

#### HTTP
##### URL (URL)
The URL pointing to the base directory of the launcher on your patching server. For the FTP protocol, this should be prefixed with `http://`.

#### Launchpad
##### bOfficialUpdates (Boolean)
Determines if the launcher should check its version against the official Launchpad server and download updates from there. If it's set to false, it instead checks against the provided FTP server - that means that you have to provide both installation packages and versioning!

##### bAllowAnonymousStats (Boolean)
Determines whether or not the launcher is allowed to send anonymous stats to me, the developer. This option collects the system type the launcher is running on, the launcher version, the user GUID and the game GUID.