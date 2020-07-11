Install on openSUSE

NOTE: Users who are NOT Spotify Premium users will get the best experience with Spotify version 0.9.
Install SpotCommander

Note: If you have previously installed SpotCommander, read how to upgrade.
Install and configure required packages

    Install required packages:

sudo zypper in apache2 apache2-mod_php5 inotify-tools libqt4 libqt4-x11 php5-curl php5-pdo php5-posix wget xautomation

    As root, create the file /etc/apache2/conf.d/spotcommander.conf and add:

<Directory "/srv/www/htdocs/spotcommander">
AllowOverride AuthConfig
</Directory>

    Enable PHP:

sudo a2enmod php5

    Make Apache start when system boots:

sudo systemctl enable apache2.service

    Start Apache:

sudo systemctl start apache2.service

Firewall

    Open the Firewall GUI application
    Go to "Allowed Services"
    In the "Service to Allow" drop-down list, choose "HTTP Server"
    Click Add
    Click Next
    Click Finish

Install SpotCommander

    Go into web server root directory:

cd /srv/www/htdocs

    Download:

sudo wget -N https://www.olejon.net/code/spotcommander/files/spotcommander-latest.tar.bz2

    Extract:

sudo tar -jxvf spotcommander-latest.tar.bz2

    Remove:

sudo rm spotcommander-latest.tar.bz2

    Go into folder:

cd spotcommander

    Set correct permissions:

sudo bash -c "chmod 755 . && chmod 755 bin/* && chmod -R 777 db/ && chmod 777 run/ && chmod 666 run/*"

    Create symlink:

sudo ln -fs $(pwd)/bin/spotcommander /usr/local/bin/spotcommander

    You must now start the daemon. You must have run Spotify once and logged in before opening SpotCommander. Open up a desktop terminal (not SSH) as the desktop user running Spotify (not root), and run this command:

spotcommander start

    You should add the daemon to your startup applications. As root, create the file /etc/xdg/autostart/spotcommander.desktop and add:

[Desktop Entry]
Type=Application
Name=SpotCommander
Exec=spotcommander start

Try it

    You should now be able to control Spotify by going to: http://your.computers.ip.address.or.hostname/spotcommander/
    To find your current IP address, run this command: ip addr. Your computer should have a fixed IP address. The best way to do this is to configure it in your router's configuration, or if you are an expert you know what to do
    Android users should download the Android app, which can find your computer automatically and offers many extra features

Configuration

It is not necessary to configure anything, but in the config.php file there are some options you can change.
Install Spotify with the best experience for users who are NOT Spotify Premium users

Note: If you have already installed Spotify v 1.0 for Linux, you must uninstall it first.

    As the desktop user running Spotify (not root), run:

rm -r ~/.config/spotify && rm -r ~/.cache/spotify

    Then follow this guide to install Spotify - now with Local Files support!

Image
