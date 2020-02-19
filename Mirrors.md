This page lists mirror servers where you can download Linux Kamarada packages and ISO images.

## openSUSE Build Service

Linux Kamarada building and packaging occurs at [OBS](https://build.opensuse.org/). So, new packages and images should arrive there first.

**Please note that the OBS repo is a staging area between development and production, actually not recommended for everyday usage. Check the [OSDN mirrors](#osdn) below.**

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

Please note that, similarly, OSDN automatically redirects to [their nearest mirror to you](https://osdn.net/docs/Mirrors).

For instance, if I myself ask a file for [osdn.net](https://osdn.net/), I note it is actually downloaded from:

- http://c3sl.dl.osdn.jp/storage/g/k/ka/kamarada/15.1/ (C3SL, Parana, Brazil, South America)

[OSDN mirrors](https://osdn.net/docs/Mirrors) must be added manually.

The following non exhaustive list shows mirrors available for some of the countries that have visited the Linux Kamarada website the most according to [Google Analytics](https://analytics.google.com/) since the website conception in [Nov/2015](https://kamarada.github.io/en/2015/11/04/opensuse-leap-42-1-becomes-first-hybrid-distribution/).

For a comprehensive list of mirrors, please visit [OSDN Docs](https://osdn.net/docs/Mirrors).

### :brazil: Brazil

- [UFPR C3SL](http://www.c3sl.ufpr.br/) - Parana

http://c3sl.dl.osdn.jp/storage/g/k/ka/kamarada/15.1/

```
# zypper addrepo -f -K -n "Linux Kamarada" http://c3sl.dl.osdn.jp/storage/g/k/ka/kamarada/15.1/openSUSE_Leap_15.1/ kamarada
```

### :us: United States

- [Princeton University Mathematics Department](https://www.math.princeton.edu/) - Princeton, New Jersey

http://pumath.dl.osdn.jp/storage/g/k/ka/kamarada/15.1/

```
# zypper addrepo -f -K -n "Linux Kamarada" http://pumath.dl.osdn.jp/storage/g/k/ka/kamarada/15.1/openSUSE_Leap_15.1/ kamarada
```

- [Constant Hosting](https://www.constant.com/) - Piscataway, New Jersey

https://osdn.mirror.constant.com/storage/g/k/ka/kamarada/15.1/

```
# zypper addrepo -f -K -n "Linux Kamarada" https://osdn.mirror.constant.com/storage/g/k/ka/kamarada/15.1/openSUSE_Leap_15.1/ kamarada
```

- [Purdue Linux Users Group](http://purduelug.org/) - West Lafayette, Indiana

https://plug-mirror.rcac.purdue.edu/osdn/storage/g/k/ka/kamarada/15.1/

```
# zypper addrepo -f -K -n "Linux Kamarada" https://plug-mirror.rcac.purdue.edu/osdn/storage/g/k/ka/kamarada/15.1/openSUSE_Leap_15.1/ kamarada
```

- [GigeNET](http://gigenet.com/) - Chicago, Illinois

https://mirrors.gigenet.com/OSDN/storage/g/k/ka/kamarada/15.1/

```
# zypper addrepo -f -K -n "Linux Kamarada" https://mirrors.gigenet.com/OSDN/storage/g/k/ka/kamarada/15.1/openSUSE_Leap_15.1/ kamarada
```

- [xTom.com Inc.](https://xtom.com/) - Los Angels, California

https://mirrors.xtom.com/osdn/storage/g/k/ka/kamarada/15.1/

```
# zypper addrepo -f -K -n "Linux Kamarada" https://mirrors.xtom.com/osdn/storage/g/k/ka/kamarada/15.1/openSUSE_Leap_15.1/ kamarada
```

### :de: Germany

- [RWTH Aachen University](http://www.rwth-aachen.de/) - Aachen, NRW

http://rwthaachen.dl.osdn.jp/storage/g/k/ka/kamarada/15.1/

```
# zypper addrepo -f -K -n "Linux Kamarada" http://rwthaachen.dl.osdn.jp/storage/g/k/ka/kamarada/15.1/openSUSE_Leap_15.1/ kamarada
```