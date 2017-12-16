Install Pre-Requisites:


`sudo apt-get update`

`sudo apt-get -y install build-essential libtool libcurl4-openssl-dev libncurses5-dev libudev-dev autoconf automake tmux git`

***

Install curl package:

`cd`

`wget http://curl.haxx.se/download/curl-7.34.0.tar.bz2`

`tar -xvf curl-7.34.0.tar.bz2`

`cd curl-7.34.0/`

`./configure`

`make `

`sudo make install `

`cd`

***

Install jansso package:

`cd`

`wget http://www.digip.org/jansson/releases/jansson-2.5.tar.bz2`

`tar -xvf jansson-2.5.tar.bz2`

`cd jansson-2.5/`

`./configure`

`make`

`sudo make install`

`cd`

***

Build cpuminer from git:

`cd`

`git clone https://github.com/arekhere/usb-miner.git`

`cd ~/usb-miner/software/cpuminer`

`./autogen.sh`

`CFLAGS="-O2 -Wall -march=native" ./configure`

`make`

`cd`

Link the build directory for convenience:

`ln -s ~/usb-miner/software/cpuminer ~/cpuminer`


***

*** For Ubuntu 13.10 + ***

If you get: 

`./minerd: error while loading shared libraries: libjansson.so.4: cannot open shared object file: No such file or directory`

Install the correct automake version so cgminer builds

`wget http://ftp.osuosl.org/pub/ubuntu/pool/main/a/automake1.11/automake1.11_1.11.6-2_all.deb`

`sudo dpkg -i automake1.11_1.11.6-2_all.deb`

`sudo ln -s /usr/local/lib/libjansson.* /usr/lib/`

***


Build cgminer:

`cd ~/usb-miner/software/cgminer`

`./autogen.sh`

`CFLAGS="-O2 -Wall -march=native" ./configure --enable-gridseed`

`make`

`cd`

Link the build directory for convenience:

`ln -s ~/usb-miner/software/cgminer ~/cgminer`


***

https://gridseedguide.wordpress.com/2014/03/12/how-to-setup-asic-gridseed-miners-using-linux/