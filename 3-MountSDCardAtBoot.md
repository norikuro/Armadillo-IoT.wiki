### 3. How to mount sd card at any boot

3-1. edit fstab.

    cd atmark-dist-20160126/vendors/AtmarkTechno/Armadillo-IoTG-Std/etc
    vi fstab

  append folloing section in fstab file.

    /dev/mmcblk0p1		/mnt/sd		vfat	defaults		0 0

  save fstab file.


