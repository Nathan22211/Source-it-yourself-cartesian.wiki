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

1: Setup an X server on the board you're using with the following

    sudo apt-get install xserver-xorg-video-all xserver-xorg-input-all xserver-xorg-core xinit x11-xserver-utils`
    
2: add the following to your `~/.bash-profile` file. Make sure the user automatically logs in at startup.

    if  ( -z $DISPLAY ) &&  ( $(tty) = /dev/tty1 ); then
        startx
    fi
3: install chromium. This is where we hit a snag if using Ubuntu. Canicol forces a snap for newer versions of chromium, which are usually picked up as drives in stuff like Gparted. It might be the same with Octoprint. That and they tend to be slower. You'll need to do the following in Ubuntu. If using any other distro, just install chromium normally through CLI.

3.1: add a repo with a recent chromium build as a PPA. v80 or so should be fine. With this only pointing to a local address once we're done, the risk of a malware attack through chromium is low. I'm using a repo from [Here](https://ubuntuhandbook.org/index.php/2021/05/install-chromium-browser-ppa-ubuntu-20-04/)

    sudo add-apt-repository ppa:xtradeb/apps
3.2: install chromium. Note, some repos will have it as `chromium` not `chromium-browser` (my source does)

    sudo apt install chromium

4: install unclutter. This removes the mouse pointer from the screen

    sudo apt-get install unclutter

5: make the `~/.xinitrc` file and add the following

    #!/bin/sh
    xset -dpms
    xset s off
    xset s noblank

    unclutter &
    chromium-browser 127.0.0.1:5000 --window-size=1920,1080 --start-fullscreen --kiosk --incognito --noerrdialogs --disable-translate --no-first-run --fast --fast-start --disable-infobars --disable-features=TranslateUI --disk-cache-dir=/dev/null  --password-store=basic

make sure to change the `--window-size` param to your screen size. without this, chromium only takes up half of the screen.

6: attach your display and reboot. This should bring up your octoprint menu when done. Mind you, you may have to attach a small keyboard to log in and/or input values

[Source](https://sylvaindurand.org/launch-chromium-in-kiosk-mode/)

