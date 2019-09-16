This page lists mirror servers where you can download Linux Kamarada packages and ISO images.

## openSUSE Build Service

Linux Kamarada building and packaging occurs at [OBS](https://build.opensuse.org/). So, new packages and images should arrive there first.

- https://download.opensuse.org/repositories/home:/kamarada:/15.1/

To add that repository to the system:

```
# zypper addrepo -f -K -n "Linux Kamarada" http://download.opensuse.org/repositories/home:/kamarada:/15.1/openSUSE_Leap_15.1/ kamarada
```

Please note that the master download server, [download.opensuse.org](http://download.opensuse.org/), automatically redirects to [the nearest mirror to you](https://mirrors.opensuse.org/list/repositories.html).

For instance, if I myself (in Florianópolis, Brazil, South America) ask a file for [download.opensuse.org](http://download.opensuse.org/), I note it is actually downloaded from:

- http://opensuse.mirror.liquidtelecom.com/repositories/home:/kamarada:/15.1/ (Liquid Telecom, Kenya, Africa)

## OSDN

Once built, Linux Kamarada packages and images are downloaded from OBS and uploaded to [OSDN](https://osdn.net/):

- https://osdn.net/projects/kamarada/storage/15.1/

To add that repository to the system:

```
# zypper addrepo -f -K -n "Linux Kamarada" https://osdn.net/projects/kamarada/storage/15.1/openSUSE_Leap_15.1/ kamarada
```

Please note that, similarly, OSDN automatically redirects to [their nearest mirror to you](https://osdn.net/docs/Mirrors).

For instance, if I myself ask a file for [osdn.net](https://osdn.net/), I note it is actually downloaded from:

- http://c3sl.dl.osdn.jp/storage/g/k/ka/kamarada/15.1/openSUSE_Leap_15.1/ (C3SL, Parana, Brazil, South America)