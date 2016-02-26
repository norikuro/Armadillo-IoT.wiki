### How to configure DNS client

**1. log in Armadillo IoT (default user/pass:root/root)**

**2. configre /etc/config/resolv.conf**

    vi /etc/config/resolv.conf

  e.g. configure like following...

    search local.com                                                               
    nameserver 192.168.1.100                                                        

**3. flash resolv.conf to ROM.**

    flatfsd -s