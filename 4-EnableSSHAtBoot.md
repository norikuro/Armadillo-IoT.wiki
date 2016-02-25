### 4. How to enable ssh and root login at any boot

4-1. enable sshd at any boot.

    cd atmark-dist-20160126/vendors/AtmarkTechno/Armadillo-IoTG-Std
    vi Makefile

  add `$(ROMFSINST) -s /etc/init.d/sshd /etc/rc.d/S101sshd` section after mountsd.sh line.

        $(ROMFSINST) -s /etc/init.d/misc /etc/rc.d/S99misc
        [ "$(CONFIG_USER_FLATFSD_FLATFSD)" != "y" ] || \
        $(ROMFSINST) -s /etc/init.d/rc.local /etc/rc.d/S99rc.local
        $(ROMFSINST) -s /etc/init.d/mountsd.sh /etc/rc.d/S100mountsd.sh
        $(ROMFSINST) -s /etc/init.d/sshd /etc/rc.d/S101sshd

