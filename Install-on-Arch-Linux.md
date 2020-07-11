Install on Arch Linux

NOTE: Users who are NOT Spotify Premium users will get the best experience with Spotify 0.9.

If you ARE a Spotify Premium user it is recommended to install the latest version Spotify from AUR.
Install from AUR

Note: If you already have any kind of web server software installed, you should probably extract and examine the spotcommander package in AUR and set it up your preferred way.
Install SpotCommander:

    Install Yaourt
    As the desktop user running Spotify (not root), run: yaourt spotcommander
    When asked, type 1 and press Enter/Return
    When asked to "Edit PKGBUILD", press n
    When asked to "Edit spotcommander.install", press n
    When asked to "Continue building spotcommander", press Enter/Return
    When asked to "Proceed with installation", press Enter/Return
    When asked to "Continue installing spotcommander", press Enter/Return
    When asked to "Proceed with installation", press Enter/Return
    Follow these steps to configure the packages

Install Spotify with the best experience for users who are NOT Spotify Premium users

Note: If you have already installed Spotify 1.0, you must uninstall it first and run this command:

    As the desktop user running Spotify (not root), run:

rm -r ~/.config/spotify && rm -r ~/.cache/spotify

Install Spotify:

    Install Yaourt
    As the desktop user running Spotify (not root), run: yaourt spotify-legacy
    When asked, type the exact number of spotify-legacy and press Enter/Return
    When asked to "Edit PKGBUILD", press n
    When asked to "Continue building spotify-legacy", press Enter/Return
    When asked to "Proceed with the installation", press Enter/Return
    When asked to "Edit PKGBUILD" for ffmpeg0.10, Enter/Return
    Remove the line with --enable-libx264 \ and save the PKGBUILD
    When asked again to "Edit PKGBUILD" for ffmpeg0.10, press n
    When asked to "Continue building ffmpeg0.10", press Enter/Return
    When asked "Proceed with installation", press Enter/Return
    When asked to "Continue installing ffmpeg0.10", press Enter/Return
    When asked "Proceed with installation", press Enter/Return
    When asked to "Continue installing spotify-legacy", press Enter/Return
    When asked "Proceed with installation", press Enter/Return

Note 1: You may have to log out and log back in to your desktop to see Spotify in the applications menu.

Note 2: The Main Page, Browse, and some others may show up blank the first time logging in, but will normally start working after completely closing Spotify (File > Exit) and opening it again. If not it will work eventually. Try logging out of the desktop and back in to the desktop. A reboot should not be needed but can be tried if not.