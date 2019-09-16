This page lists mirror servers where you can download Linux Kamarada packages and ISO images.

## openSUSE Build Service

Linux Kamarada building and packaging occurs at [OBS](https://build.opensuse.org/). So, new packages and images should arrive there first.

- https://download.opensuse.org/repositories/home:/kamarada:/15.1/

To add that repository to the system:

```
# zypper addrepo -f -K -n "Linux Kamarada" http://download.opensuse.org/repositories/home:/kamarada:/15.1/openSUSE_Leap_15.1/ kamarada
```

Please note that the master download server, [download.opensuse.org](http://download.opensuse.org/), automatically redirects to [the nearest mirror to you](https://mirrors.opensuse.org/list/repositories.html).

For instance, if I myself ask a file for [download.opensuse.org](http://download.opensuse.org/), I note it is actually downloaded from:

- http://opensuse.mirror.liquidtelecom.com/repositories/home:/kamarada:/15.1/