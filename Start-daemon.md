Start daemon

The daemon runs in the background on the computer running Spotify. It gets commands from the web app and does the remote controlling. During the installation of SpotCommander, the daemon should be added to your startup applications. However, there are scenarios where you may need to start the daemon manually, for example after an upgrade.

There are two ways to start the daemon.
Option 1: The easy way

If you followed the installation instructions correctly:

    Log out of the desktop
    Log back in to the desktop

Option 2: Command line

You can start the daemon from the command line. This way you do not have to log out of the desktop.

    On the computer running Spotify, open a desktop terminal (not SSH) as the desktop user (not root) running Spotify
    Run this command:

spotcommander start

If the daemon is already running it will be restarted.

You can verify that the daemon is running by running this command:

ps aux | grep spotcommander

It should list several processes. If you have followed the installation instructions carefully and it still does not work, please report an issue.