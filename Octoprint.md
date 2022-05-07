## Boards to use
TODO
## display options
1. Octoscreen
TODO
2. Octodash
TODO
3. Chromium in kiosk mode
Yes, it is possible to run chromium without a desktop. The process takes a bit longer but not by much.
There are some advantages to doing this, mainly.
    * you're able to use all of your plugins
    * you can do this regardless of what board you're using

While it may be different depending on your distro, for Debian/Ubuntu, it goes like this.

1. Setup an X server on the board you're using with the following

    sudo apt-get install xserver-xorg-video-all xserver-xorg-input-all xserver-xorg-core xinit x11-xserver-utils`
    
2. add the following to your ~/.bash-profile file

    if  ( -z $DISPLAY ) &&  ( $(tty) = /dev/tty1 ); then
        startx
    fi

