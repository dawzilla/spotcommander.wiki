Proxy

If you must use an explicit proxy to connect to the Internet, you must configure the server part of SpotCommander to use it, or it will not be able to fetch playlists, albums, search results, etc.
Configuration

Assuming that you installed SpotCommander using the deb package, which means that the installation directory is /usr/share/spotcommander.

    As root, open the file /usr/share/spotcommander/config.php
    Set config_proxy to true, and configure config_proxy_address and config_proxy_port

The changes should take effect immediately.

Note: Some resources are fetched from the Internet directly from the client using JavaScript, so the client must of course also use the proxy (if not it is useless anyway).