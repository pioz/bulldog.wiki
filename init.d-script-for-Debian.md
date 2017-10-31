To run __Bulldog__ as a system daemon copy [this script](https://github.com/pioz/bulldog/blob/master/deb/etc/init.d/bulldog) in `/etc/init.d/bulldog`.

Add right permissions:

    $ chmod 755 /etc/init.d/bulldog

Enable script on systemd:

    $ systemctl enable bulldog

Start bulldog at boot time:

    $ update-rc.d bulldog defaults