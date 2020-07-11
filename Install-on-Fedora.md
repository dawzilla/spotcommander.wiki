Install on Fedora

NOTE: Users who are NOT Spotify Premium users will get the best experience with Spotify version 0.9.

If you ARE a Spotify Premium user it is recommended to install the latest version of the Spotify desktop client.
Install SpotCommander

Note: If you have previously installed SpotCommander, read how to upgrade.
Install and configure required packages

    Install required packages:

sudo dnf install firewall-config httpd inotify-tools php php-pdo php-posix policycoreutils-python-utils qt4 wget xautomation

    As root, create the file /etc/httpd/conf.d/spotcommander.conf and add:

<Directory "/var/www/html/spotcommander">
AllowOverride AuthConfig
</Directory>

    Make Apache start when system boots:

sudo systemctl enable httpd.service

    Start Apache:

sudo systemctl start httpd.service

Firewall

    Open the Firewall GUI application
    In the "Configuration" drop-down, select "Permanent"
    Make sure you have selected "FedoraWorkstation" in the list
    Check "http" in the list to the right

Install SpotCommander

    Go into web server root directory:

cd /var/www/html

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

SELinux

SpotCommander will not work out of the box on Fedora because of SELinux.
Option 1: Disable SELinux - requires reboot

If you do not need SELinux protection. Ubuntu, for instance, does not use SELinux.

    As root, open /etc/selinux/config and set:

SELINUX=disabled

Option 2: Configure SELinux - does not require reboot

    Run these commands:

sudo semanage fcontext -a -t httpd_sys_rw_content_t "/var/www/html/spotcommander/db(/.*)?"
sudo semanage fcontext -a -t httpd_sys_rw_content_t "/var/www/html/spotcommander/run(/.*)?"
sudo restorecon -R /var/www/html/spotcommander/run
sudo restorecon -R /var/www/html/spotcommander/db
sudo dnf -y install selinux-policy-devel
cd /tmp
wget -N https://www.olejon.net/code/spotcommander/files/selinux/spotcommander.te
make -f /usr/share/selinux/devel/Makefile
sudo semodule -i spotcommander.pp

Try it

    You should now be able to control Spotify by going to: http://your.computers.ip.address.or.hostname/spotcommander/
    To find your current IP address, run this command: ip addr. Your computer should have a fixed IP address. The best way to do this is to configure it in your router's configuration, or if you are an expert you know what to do
    Android users should download the Android app, which can find your computer automatically and offers many extra features

Configuration

It is not necessary to configure anything, but in the config.php file there are some options you can change.
Install Spotify with the best experience for users who are NOT Spotify Premium users

Note: If you have already installed Spotify 1.0, you must uninstall it first.

    As the desktop user running Spotify (not root), run:

rm -r ~/.config/spotify && rm -r ~/.cache/spotify

    Then follow this guide to install Spotify - now with Local Files support!
