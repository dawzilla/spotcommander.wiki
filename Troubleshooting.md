
Troubleshooting
Ole Jon Bjørkum edited this page on Jan 8, 2019 · 31 revisions
Troubleshooting

If SpotCommander does not work as expected, make sure your system has the necessary requirements, and read below for possible solutions. If it still does not work, please report an issue.

    Known issues

Playing something does not start playback

In the side menu, tap Devices and tap the Device you want playback on. Then you can start playback.

This may happen even if you have only one active device. Must be a bug in the Spotify Player API, maybe connected with the Spotify Linux desktop client.
Can not connect to the daemon

My logs show that this is the most common error. If you have followed the installation instructions carefully, the daemon should be started automatically when you log into the desktop on the computer running Spotify.

    How to start the daemon

Can not connect to SpotCommander

The firewall, on Ubuntu-based systems, ufw, is disabled by default. You can check if it is enabled by running this command: sudo ufw status.

It should say Status: inactive if it is disabled, or you may get an error if it is not installed at all.

If it is enabled and you want it to be, make sure you open port 80 by running this command: sudo ufw allow 80/tcp. If you want a more advanced setup, check out the documentation.
Local Files do not play

This is a known issue on Ubuntu 16.04 and newer.

    See Local Files support.

Android app becomes unresponsive

This is a known issue on some Android devices running Android 4.3 or older.

This workaround fixes the problem:

    When the app becomes unresponsive, long-press the back button on your device to go back to the list of computers
    Open SETTINGS (top right)
    Uncheck accelerated animations
    Go back and choose your computer in the list

Now Playing always says "No Music is Playing"

This will happen if you have disabled desktop notifications for the Spotify client, either by starting Spotify with this command:

spotify --ui.track_notifications_enabled=false

...or added this to ~/.config/spotify/Users/USERNAME-user/prefs:

ui.track_notifications_enabled=false

Due to a bug in the Spotify client, this makes it impossible to retrieve the now playing metadata through D-Bus.

Note: Many desktop environments let you disable notifications for individual apps, and this should not affect SpotCommander.
Microsoft Internet Explorer and Edge

Note: These browsers are not officially supported.

    Internet Explorer on Windows 8.1 and newer may adjust the zoom level based on your monitor's size and resolution (DPI)
    Make sure the zoom level is set to 100 % when using SpotCommander (it is NOT necessarily Ctrl + 0)
