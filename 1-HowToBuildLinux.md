## 1. How to build Armadillo Linux
**1-1. Download following files using wget command on the ATDE console.**

    pwd
    /home/atmark

    wget http://armadillo.atmark-techno.com/files/downloads/armadillo-iot/source/linux-3.14-at6.tar.gz
    wget http://armadillo.atmark-techno.com/files/downloads/armadillo-iot/source/atmark-dist-20160126.tar.gz
    wget http://armadillo.atmark-techno.com/files/downloads/armadillo-wlan/source/driver/AWL13/awl13-3.0.2-3.tar.gz
    wget --no-cookies --no-check-certificate --header "Cookie: gpw_e24=http%3A%2F%2Fwww.oracle.com%2F; oraclelicense=accept-securebackup-cookie" "http://download.oracle.com/otn-pub/java/ejdk/8u73-b02/ejdk-8u73-linux-arm-sflt.tar.gz"

**1-2. Decompress tar gz files.**

    tar zxf atmark-dist-20160126.tar.gz
    tar zxf awl13-3.0.2-3.tar.gz
    tar zxf ejdk-8u73-linux-arm-sflt.tar.gz
    tar zxf linux-3.14-at6.tar.gz

**1-3. Create symbolic link in atmark-dist-20160126 directory.**

    cd atmark-dist-20160126
    ln -s ../awl13-3.0.2-3 awl13
    ln -s ../linux-3.14-at6 linux-3.x
    ln -s ../ejdk1.8.0_73 ejdk

**1-4. Download python patches and apply these patch.**

  cd to user directory

    cd atmark-dist-20160126/user

  save current python directory 

    mv python python.old

  get python module and decompress it.

    wget http://download.atmark-techno.com/misc/forum/1561/atmark-dist-python279.tar.gz
    tar zxf atmark-dist-python279.tar.gz

  after this, change directory to atmark-dist-20160126 directory.

    cd ..
  
  and get patch.

    wget http://download.atmark-techno.com/misc/forum/1561/atmark-dist-v20150727-add-python279.patch

  appy patch using patch command

    patch -p1 < atmark-dist-v20150727-add-python279.patch

**1-5. make configuration for Armadillo linux**

    cd atmark-dist-20160126
    make menuconfig

  At Main Menu, select "Vendor/Product Selection".

![](https://lh3.googleusercontent.com/jUp1G0weazwwNM4O6L8W9yzyb85ryL2-zyp2Yrc2rwjzWYQZ-cKGq7rxV8n9M8WYjD7nM6kymvzxT9j1Js5ucY5jFRnzxznFSGR5QwncGVtUM3Ie6UorLwwhddN99S2mwF0qMAHT9GeiqxGXbnk6UqHR7Xz0wDaJ4q3aGTGskpl68OufZi9R5DdTQgsjfsgrROuRq6JLrSwZNO0yGl_fFfPpx2jjlfEeYZVyZWtXCK5_U9Sl9p13_uVzs9SQtTsOng4QF8v5JrJ95sWFVwCxVQkd8eGBcG4nLNrqJmCuqwiIZmMg_gXQc9vsJo1aH3_hDR97Psr7aSILhQ7C-xLCMHA0Pn6DJQAovk9plwemlQ6B4d-cPLxq4CqOAOdmbJC5gF_uNMqsbIlIS7kpq6ZiSoNtjmyVvGs0likHno6Gfmd3E1FZAI0-dZx7Ex_HnWZNiu-m6W7tt47eD734i1WkBsjgfI4EFFOxUcyOqd5MGkAYgOxLxV_55Ci3CMPa0_RdN2Xzk2KDoWmOXgpySa04yeBMnd0nJgbMDtYPEJlKLRGGOrgaf8EWMVImPCs_jGTTwPQhAw=w670-h359-no)

  At Vendor/Product Selection, select "Vendor". And select "AtmarkTechno"

![](https://lh3.googleusercontent.com/-y-KmnTzTNnPzjghBbA-W96QEzfD0eE06VG50e7cEkWjZHH1nIuIadG3u-R-DHxF3HU_9nYgFTZQcIgufFd09E8UAR3Og_vpZFqeCHerePJCakTqq4XOxEs2Y2SHJx-IXkqhPf8d4-ZhAx_9rrfug7rHxZlKoIfeMG67UXYyAPie055SlSjv4H_PhpoS70zsJravunB2aLsiFXb3emeRTAwBvDmbkq3R5DT38Cwnr2bUFWrwbMt6t8PWg2D049nOpNUHIh4scZKzKCFpcSdzDeLY94r9Yq95N_HUgmFwwBhrnNc1ByOptg9Vho9xoX_rkZMYBHT6UE4ssQn7CA6hH3dFMXvWcwi7Rj1EeMqUeb0Ve110lPepk2LFU3ePanAbknvmPNUjeozFL3YBYlGRhlUsyZIn8yMvdGp33ksC3CDSwUeN3XgSIRHlv098VQaEID_l-gkdmu1JKwwe_5nC4qgBmMK_RiDHTy34sepa0cTz_MMJAGNW4TzwvblMj5C86UovBJDCz1-WJm3alrq39FG0qP_1PHuv7dmOu4Mybo61RSF11WDwAC93CtfEHSKp6s0p7Q=w676-h358-no)

  At AtmarkTechno Products section, select "Armadillo-IoTG-Std" for Product

  And Exit the menu, and get back to Main Menu.

  At Kernel/Library/Defaults Selection, select "Customize Vendor/User Settings (NEW)".

  Exit and get back to Main Menu, and then Exit the menu.

  select "Yes" to save your new kernel configuration.

  At Userland Configuration menu, select "Network Applications".

  Select ntpd, ntpdate and ntpq.

  At Userland Configuration menu, select "Miscellaneous Applications".

  Deselect java and ruby because these modules are too big when we add python module.

  Select python and stdlib (NEW), 2to3 (NEW).

  Then exit the menu and select "Yes" to save your new kernel configuration.

  Build linux kernel and userland image using make command.

    make

  After build is finished, check that there are kernel and userland image in images folder.

    ls images/

    linux.bin linux.bin.gz romfs.img romfs.img.gz


