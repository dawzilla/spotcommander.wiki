Install from AUR

Install and configure required packages and try SpotCommander.
Install and configure required packages

    Install Spotify and SpotCommander - skip if already done

    Enable PHP as described in the Apache HTTP Server article on the Arch wiki
    https://wiki.archlinux.org/index.php/Apache_HTTP_Server#PHP

    Enable required PHP modules. As root, open the file /etc/php/php.ini and make sure these are uncommented:

extension=curl
extension=pdo_sqlite
extension=sqlite3

    As root, create the file /etc/httpd/conf/extra/spotcommander.conf and add:

Alias /spotcommander /usr/share/webapps/spotcommander
<Directory "/usr/share/webapps/spotcommander">
AllowOverride AuthConfig
Require all granted
</Directory>

    As root, open the file /etc/httpd/conf/httpd.conf and add to bottom:

Include conf/extra/spotcommander.conf

    Make Apache start when system boots:

sudo systemctl enable httpd.service

    Restart Apache:

sudo systemctl restart httpd.service

    Create symlink:

sudo ln -fs /usr/share/webapps/spotcommander/bin/spotcommander /usr/bin/spotcommander

    You must now start the daemon. You must have run Spotify once and logged in before starting the daemon. Open up a desktop terminal (not SSH) as the desktop user running Spotify (not root), and run this command:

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
    https://play.google.com/store/apps/details?id=net.olejon.spotcommander

Configuration

It is not necessary to configure anything, but in the config.php file there are some options you can change.