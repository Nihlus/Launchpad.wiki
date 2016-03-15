Launchpad collects some anonymous usage stats by default. Developers can turn this off for their games by editing the source code of Launchpad (MainWindow.cs #65 and MainForm.cs #67, for *nix and Windows respectively). In the future, this will be configurable on a per-user basis.

The stats collected are completely anonymous, and are available as an SQL database on request.
Currently, the launcher stores the following:

* The name of the launched game
* A GUID generated for the launched game (the GUID in the configuration file)
* When the game was first seen
* If the game uses official updates from Launchpad
* A GUID generated for the launching user (stored in /home/<user>/.config/Launchpad/.installguid or C:\Documents and Settings\<user>\Application Data\Launchpad\.installguid)
* Timestamp of the launch
* What version of the launcher was started
* The system the user is on (Win32, Win64, Mac or Linux)

The information is stores purely for my own curiosity, and is not used for any real purposes. If you would like to have any data erased from the database, please send me an email (<jarl.gullberg@gmail.com>) and we'll sort it out. 