Install Pre-Requisites:


`sudo apt-get update`

`sudo apt-get -y install build-essential libtool libcurl4-openssl-dev libncurses5-dev libudev-dev autoconf automake tmux git`

***

Install curl package:

`cd`

`git clone https://github.com/arekhere/curl.git`

`cd curl`

`./buildconf`

`./configure`

`make `

`sudo make install `

`cd`

***

Install jansso package:

`cd`

`git clone https://github.com/arekhere/jansson.git`

`cd jansson`

`autoreconf -i`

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

`sudo make install`

***

If you get: 

`./minerd: error while loading shared libraries: libjansson.so.4: cannot open shared object file: No such file or directory`

`sudo ln -s /usr/local/lib/libjansson.* /usr/lib/`

***

https://gridseedguide.wordpress.com/2014/03/12/how-to-setup-asic-gridseed-miners-using-linux/