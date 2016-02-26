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

![](https://lh3.googleusercontent.com/zyaMHkPhdeFZHsBbL2gbOvAq-sxHXMBBKUo5oXKg_b485UN15MzwzaCPd3RmXQIwtCM4CdikKLaKv8P8a5ezikY4qKgJ10UEWjORMJrhj1xHG4taXdcB38OzmmhcYwmRrGLY8cO_Ei42LX6tPl4z7BlHvFisMNwXHL_JB9lwpBgluISs-pnNiRtmCdS-iu6MCstZX7lKc5VyyGzNNr5zFzcl0l3gcWlaHS3XarHNlrz9zKJ0NFsYc7wmcvVXwKhNsmj1aeCVqxaillJBzYJoaANQjvFvdCRBIIYrWEFWjaM0bICfv6jW31fXO4sltgfliKCFpJ9ZsbIJ0BKV4VH5CTT_QjWbLM_Akx4fIx8jWKCQH_XmLxQ74cwgXFx4y-ZX44dG9_A1AA7vp-Rrzn7fT2chHSbHGVe17NjqHC7pbeCCgx9820GoFPmOJHWx2Os96as6I6JXH8bBN-00Hc987YmbXjRJ1vPzm1OLoiRgvNxusLxIYnSW-mW0875NWfENu9avhTaOw-aUDoklRCzF6rdwrPPAziGnOKaQhqTpm-cz810E7GhWjSf3k8kckyY0fuLbkA=w629-h270-no)

  At AtmarkTechno Products section, select "Armadillo-IoTG-Std" for Product

![](https://lh3.googleusercontent.com/YzI0kzdzFa8U5ekyrfEGfmMxqtvIBpfgxt294z_5fWkwhrC2hpZbUgawMuTdqhkgZHL22xd4LXLA-51z2l2bWyhEtOnQ4OX2oFfdLcoP6d7tHvbZva7b3tMloj5z9Ui4bxXRoq0CCmj5LkhMctmAIXb_p47l0UfzmWg6W9RJDpMVqR5ciUMTbNJUGpLgwy_okhDl0GdDYe5m9DMggwHp3kzWXqwRWpFRUtuwy-xQE6eKakwiFTwOkeb-NrVFEZKpWo-z1cmS4ESU7GJY57xd0hyEC45Er96DK_qu92OKAdr04-0nUqHDxMoA7RUuKN0ykOceMMIX3oNEvpN7Hq4wsU6edH-bszJiWih0SFE8ABGyloKowCAQR-wxADeBiVpc7b4TMqLx7uHfXwFMWtJjG8QXqdLiTrxzQEEDq2mZhmPjchA_YWKU7l68KGoiQse-f5i2SS3fVwudAj6aqv-EuKwXdoskdwqHG53sIZJuFJhcgEpunNjf_ODzj4fH-BDQELfHVnV9Igh9u1QmyPkOD1IrMXh76CnKpszOS3gWlxZ7gO6nI8fpCY6hIXGLXRvb8q6JCQ=w628-h267-no)

  And Exit the menu, and get back to Main Menu.

![](https://lh3.googleusercontent.com/7sQVRlVFcdUCHM5Nfh6rRj166__OGKfkjdTBVJK1AB9cDd-1HUZA9Neaz9grX6ubJpsOvfRrvRZy2jSJCF2AqvszPI_94NFOcQvyrjA02MSGEYK_ByJrWtBUV7GgwS0mDp8Ecc9vljic_hxSApWHYRZOFqLRwr1k5wk_1ERJJD2Rh1CmVhf7Dkm5Yl_YNxVIaAbpsKAC8Mf1w3XUSvoJJMg_98b5REdaeFGTYrkYdgCOdpJv_N4n-i7W6X_WnghgqT4vjqKAHb7w_bDu1kXNfIMVDxJ0PE4-r_zP6JqYOUlgXt5vj7jnV3Mur9jZWq-n5ytZDPQi8EuK5jKxsNPGhvf3OfUaaHcl4dYnHWDJpNLOyd-xSoB3FOvQ-u1q1FnwQJYSYudxG-bfZgtFcHQm_Jg1Ilej-RwsrUPsZ6TxYf-x9zad3U74agzw5tWZ8EU8gLm9veYVSM69Fu8_8cvPWZjn8YfsMNkfsFEPhtxD4qc_T87moYMccoDzobZ72aw3a8tK0FgsBVNsudbfCBjlfthVVa64jDLi92Fm6DqX824tdpXOifBLrgoXNj8Vt18Tn5CnAQ=w675-h359-no)

  At Kernel/Library/Defaults Selection, select "Customize Vendor/User Settings (NEW)".

![](https://lh3.googleusercontent.com/sl2CNpoCq5z6iomZAVy4tsUKzd11rjQP0udPXc7F6ygljGGHOryQHxifxlGCWu0X_kyzmi0CkKccRbO_aMmIe1Sk48e0LfIDpo6kdfP60Ym-5is1cRQVJmlNjiR4Bp2LFpb78ivWz6FAyPy0GAQEytRRjAbT5wPLDENOUAGqVcXEoKQjMOmkxO94CFzo8EwlM4D0b-LdFyqUAsnLoWFMfL5Ff51DiVJQ34YJm3i83rGlg1TisltweJUdSv7rDgAnn4TgTq_kJ8wE68_CPPcHA4_Y6DU6NMZxcRQk-Ln4eHVmck4B5RDyvC3tEfT-0uMckYcWGHfj3HWmPvaWsa8Zi-mMQKAywBf1mTT-4-ql5wMax0a2NscFZR549nKQ25KDlkkpzB4n4jr4dkDsI6IyXpxs-3fy-GBPO6zSYsZYsgNRIkoCRSrqOb4NkQOSrPIiIWobJPqBZTP2uMTHWMBWtfxT3xOKupomhxBV1pkxqKml8Ef8obGPg1W-IBZ0ScWJTKH3EEl5DwPzaG_zIJjQL9M4-iLmHTbASfz4VWSOCE9goeU-5CqKcvX2SAEKSljNIHnPdQ=w674-h360-no)

  Exit and get back to Main Menu, and then Exit the menu.

  select "Yes" to save your new kernel configuration.

  At Userland Configuration menu, select "Network Applications".

![](https://lh3.googleusercontent.com/qlZtQgYYScuvIbJ9SVU1ys7lXbbOk4Ul4O9OF8Wqvn2Hs_wNg93rj30xwXsDKYQUxF9cSmBrAayR1g8VoNU4OmRgL5UabMosHuvPMm7kYxrHB_qPVeEfZcc55OnjEaZmMTqaMg6OogqxE8NAktKnKYYpaBOK5VCd7ix8sU4cBGsPwAPCLhdXVXxpnFx1pawzwAz6EsIJs5nlXCH-YW0iI2kpsS1s4w_o1hYQWEoDB1INiPDAT6AVaCupLCAncpblW0YVnH5nqGf_zt85u4Pha4MOjtNw6g0PlFYwjZWFmBStQKvLRCSzt6df6RwxKtgAHaZp5kWOG8STK4GmQetUmJ6F-2JUcgImF7ythEswdf6Wr7YNa1tlirpT506XAQhdjKZiLfLVE9O5ps_3V5BouzGF6lbCElPY1DABUqntU9dxFLX_mGikG9fygnNY2blkmdU-2ngTFA8tTU5r10LvYNI5YYOSMzOFOOKAFmfn09MLOPVUt75YH5YD6b8nZkMvy3L6-i-Yl__iSFxauN6sfV_qUJTQriEmDB0fXlgVkZ06SkyCRaCnSz0xWBIMO7PQPSeYlQ=w674-h360-no)

  Select ntpd, ntpdate and ntpq.

![](https://lh3.googleusercontent.com/js06Td2jboeXJRe6TXEy-JOJRTY9Ccvjy1NUp80rbzix_2SAlt47zGRLSFs3gtr7pRPRn6ZEMs-qBobQtVRQEbE_1InNHztxIGHalj4dmrTeidbwsesTuH7rjUulgHf8E5p5KKwUAFUN5APEz7Y8HxYTjQ-s6P6l_MHFuD_Jg2XLSQpU88mTJPMECI9KbAsVzZjaoWIhyRba-CUEPdQUpVXimuUgESAvZph93YJTFgwz0fxPvZaNdSCCdwbXji24T3yzwtSVVGo1xAZs2phaXg_EEcWlilDLGGko4f2EQlNOr2v6UmPAWDgc8J06wtaoqRQTok7qUxpq4L7CyaXk9LzJPjFxNerZERTAqxd_xHVaAECloVksyM_FeIBqMGEVGetdRY64urY8aaFXpSiyXke7qC-wko-UNgGpb8x2G1CHqaAZ3MwPyH6Cyyqbg5wd2IrNfd7Ak5cZjKfCyYZycd0tIQqZX2d7cOcnY6MGM3i5GWhQlRvGQQpgQfCTlog1nAZk_AISRKU2jguLCRHTpYgngrYW0gw2nPl-yJ_FdqBpCI--7UhetcCvwyK01qcodhDb2Q=w673-h359-no)

  At Userland Configuration menu, select "Miscellaneous Applications".

![](https://lh3.googleusercontent.com/CbIC1U7aidZf6ItDHMQF7sMTypVO3nm0TCkvIXFFQNV4aUfmIbFO1na11LGVnbskPrMu_KUgNbgpBhr70INcKyJJIJjWA3r5JQEzSMCSddXS658tKGUL9XeCQOT0RJUJOGJwr2UQ4GvJMpg3woJYW-XGl1qfve-t3cc8bKdN2h11TqEEyX0aObq45zedO5A6LE4k8BDrzicatemjjojeFWYVM4GC__6gaOtBmYi8xcFboEQ0gsNgmsQg2L5Hrl_ZQvHKFeeNBl7T2D788mwCbb4KD5GVn6YBi00iXn2xP9ucxPnJ7IETerVr2S0QXdnJsq9vJMELgnHFCctWw3aGeWhOdOV581JiNIdxdXlspXN0fGRB3n1jDyOu_4_eJKkb2sPCBX_aYQ7xlM_L5kizZTPakvohM6Kunv_mr5EuXrihLgHFhtw0If1gv3QgrCnnMYPfWIJZLEs9tSwAQSNxnp0DrTo9EL_WGrKN9pMwyURLuayMe3yCqmgTzFEQXLM5h4Mj4OFGTirPAo3Utuphko7y40j84Qs9f32wtXhV5zYlueg_eaGmWPWWE99WXIBoJaEKjw=w674-h360-no)

  Deselect java and ruby because these modules are too big when we add python module.

![](https://lh3.googleusercontent.com/mmr8ma8QSb2PHE8XvCbmbl9vCnJDAswFMFR_oL-v7n-L-Hh4ryc-rns8YSB76wtd8ETb_eejuJj3o8499TGt4Iax-TVYKgStJ9yvFR8pwBdDICGDemuukHoBXaekWcESBH4pkoNzp_oZpdVhLktYeyq98BjUNyBpECwCfu-ZBn8PcENuouB1bBy12TqtujjBY8QTHRYEImpwwZ4nO9PBK8qW7pXoMdwnTcxtiMULB5qt4Wxx9nLwh1y1BFRyYC8KjCSCVMSYtYDe5ltDSRWn30R4wMJRffDAbgD_-7LG6gjQO3Eb57ixbA0zdJ5QLLPcMH-qHBgyIB6uEUajZG3M8MyiBYR9Wjah0vk_-JUc46w82N7NXv7FqN6_VICFjab0vPtKVJD5WmvRnSym2hE_8RVYjlOcxH2EatQldmwhgagXYDNXDnjP1SCWF2kz_Mh-kjax82zWrQXtiLl1u6hlBmX4inW8BHN5pN9rEg-3ursHtLMD81Zl8IzoWYxOrmmhpx-5cZDJfZ5BBSYMpynFWTez6U6p-tl4HHPYIBIig3JGxmYjSWxh2kRlCcwivxpBq3O0Ew=w674-h359-no)

  Select python and stdlib (NEW), 2to3 (NEW) and select file type of py (not pyc).

![](https://lh3.googleusercontent.com/O_njrosqWlgAyX_IwEZtCOk1a2L7g2JxfMZJrx06-eTsktu9S0vss95JUK_FFIK4zOXOcpL2xggx6MRF1tL_teA0JkVj59ds_3ZWrkNtk0JWXSRyMevTemhZ0y4zHUJS6gFke7sz0FzdLYIdRB8D-sUqYJw83K4LA4QTa8gtvLbZeGvgOM2xjVhKzMilgCCk3ySej5h2-HS0EdT7JXIRFGlO04I0qxqeZEPT1dd3xu7wC57YNMnO8UJO8z8FAht48k774kjsg0NB77lg1VwXtMzfbQk6H9VBv4lp-r0X4-bVJH5DU4eLOIpP9YrcVyvNwBn-vvDFNPJ2BxGVuPV_n6rhQK8mnB-4F38fqlL7itdECARDzmV_KENaIPc8W3az8aOmEDbCmmmrv_aGTEy_XH-3pY4v9D90oc7wKYVkmMnkxZQSdhZtNznRd29_OMaNpwnz9UWJJCD-Usi1Q1kjZwmlIYQJXaGEpW16oijwTou5YaIJrzejy7mHtmlPiMZ0LTw-eOq7h9FjMSSUuxoFcmYa-xTC2--mE_K7VMS4E7GASZCh9l9suolLI6knOsJiO5Mk0A=w673-h361-no)

  Then exit the menu and select "Yes" to save your new kernel configuration.

  Build linux kernel and userland image using make command.

    make

  After build is finished, check that there are kernel and userland image in images folder.

    ls images/

    linux.bin linux.bin.gz romfs.img romfs.img.gz


