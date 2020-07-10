Authentication

You can enable authentication so that you must enter a username and password to access the app.

Note: iOS does not offer the possibility to remember the username and password, so it is probably not something you want to do if you use iOS.
Enable authentication

Assuming that you installed SpotCommander using the deb package, which means that the installation directory is /usr/share/spotcommander.

    Close SpotCommander on all devices
    Open a terminal on the computer running Spotify
    Run this command:

sudo /usr/share/spotcommander/bin/spotcommander-toggle-authentication enable USERNAME PASSWORD

    If you use the Android app, you should remove the computer and add it again with the username and password above

Note: Do NOT use a password that you use to access important services, as it is sent unencrypted (HTTP) by default.
Disable authentication

Assuming that you installed SpotCommander using the deb package, which means that the installation directory is /usr/share/spotcommander.

    Close SpotCommander on all devices
    Open a terminal on the computer running Spotify
    Run this command:

sudo /usr/share/spotcommander/bin/spotcommander-toggle-authentication disable
