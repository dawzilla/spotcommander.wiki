Local Files support

Note: These instructions are for Ubuntu/Debian-based systems, which includes Linux Mint.

Here is how to enable support for Local Files on Ubuntu 16.04 and newer.
64-bit

    Open a terminal and run these commands:

sudo apt install ubuntu-restricted-extras
sudo bash -c "wget https://github.com/ramedeiros/spotify_libraries/raw/master/libavcodec.so.54.71.100 -O /usr/lib/x86_64-linux-gnu/libavcodec.so.54 && wget https://github.com/ramedeiros/spotify_libraries/raw/master/libavformat.so.54.36.100 -O /usr/lib/x86_64-linux-gnu/libavformat.so.54 && wget https://github.com/ramedeiros/spotify_libraries/raw/master/libavutil.so.52.6.100 -O /usr/lib/x86_64-linux-gnu/libavutil.so.52 && ldconfig"

Thanks for Local Files support

    ramedeiros
