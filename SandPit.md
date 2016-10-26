# Snappy Playpen Sandpit

The Snappy Playpen is among other things a collection of well-working examples, best-practices and showcase of what `snapcraft` and friends can do. In this sandpit section of the playpen we want to take a less structured approach and expect less polish. Here we want to get everyone to experiment on their favourite pieces of software and collaborate.

 - If you want a snap of software you like, add it here.
 - If you have been working on a snap of something and it doesn't quite work yet, add it to the table and see if somebody else is going to pick it up and help you fix it.
 - If you're blocked by something on your snapping adventure, add information and maybe even a link a bug report, so we know and can track this together.

There are no hard and fast rules, here are just some thoughts:

1. To get started, fork the upstream project - that'll make your work easy to find and easy to fork by others.
1. A pastebin works too.
1. Using `snapcraft cleanbuild` helps you figure out the list of `build-packages`.
1. Talk to people on [Gitter](https://gitter.im/ubuntu/snappy-playpen) or [IRC](http://webchat.freenode.net/?channels=snappy) if you need help.
1. If you start working on improving somebody else's snap, feel free to point to your PR, repo, branch or pastebin once yours in a better shape. Send them a quick message!


## What's happening in the SandPit

| App              | Who              | Status     | Link | Notes        |
| ---------------- | ---------------- | ---------- | ---- | ------------ |
| [Agave](http://home.gna.org/colorscheme/) | la_juyis | doesn't build | [github](https://github.com/jpalandri/snappy-playpen/tree/master/agave) | make fails with no obvious error (for me) | 
| [Ardour](https://ardour.org) | elopio | Fails to launch | [github](https://github.com/elopio/snappy-playpen/blob/ardour/ardour/snapcraft.yaml) | /usr/local/lib/ardour5/ardour-5.4.229: not found |
| [Artistic QR code](https://github.com/sylnsfar/qrcode) | dholbach | needs polish | [pastebin](http://paste.ubuntu.com/23154514/) | needs slimming down |
| [augur](https://www.augur.net/) | elopio | Blocked by [bug #1633298](https://bugs.launchpad.net/snapcraft/+bug/1633298) | [github](https://github.com/elopio/augur/tree/snapcraft) | |
| [Bussard](https://gitlab.com/technomancy/bussard) | popey | No kb input | [github](https://github.com/popey/bussard-snap) | See [README](https://github.com/popey/bussard-snap/blob/master/README.md) |
| [Cargo](https://crates.io) | elopio | Needs to access rustc | [github](https://github.com/elopio/cargo/tree/snapcraft) | See [testing and status](https://gist.github.com/elopio/67e03ed41d950aeec04003253f09fee7) |
| [Corebird](https://github.com/baedert/corebird) | diddledan | works in devmode; cannot load gstreamer plugins | [github](https://github.com/diddledan/corebird-snap) | attempts to listen on it's dbus name are refused by strict confinement |
| [Digikam](https://www.digikam.org/) | sgclark | does not run | [github](https://github.com/snappy-packages/applications-digikam) |              |
| [Dracnmap](https://github.com/Screetsec/Dracnmap) | elopio | Unblocked, needs more work | [github](https://github.com/elopio/Dracnmap/tree/snapcraft) | Needs root to run |
| [ejabberd](https://www.ejabberd.im/) | jamestait | Works with a patch in the README | [github](https://github.com/jamestait/snappy-playpen/tree/ejabberd/ejabberd) | Just needs some patches to paths in the scripts. |
| [Erlang](http://www.erlang.org/) | elopio | Works with a patch in the installation script | [github](https://github.com/elopio/otp/tree/snapcraft) | This is useful as a part, but it requires a custom plugin to build. That is not allowed by design. |
| [Errbot](http://errbot.io) | elopio | The snap builds and runs | [github](https://github.com/elopio/errbot/tree/snapcraft) | Needs testing |
| [fastText](https://research.facebook.com/blog/fasttext/) | elopio | The snap builds and runs | [github](https://github.com/elopio/fastText/tree/snapcraft) | Needs testing |
| [Ghost](https://ghost.org) | dholbach | daemon does not start | [github](https://github.com/dholbach/Ghost/tree/initial-snap) | [confinement issues](http://paste.ubuntu.com/23255219/) |
| [Gimp](https://www.gimp.org) | wandrewkeech | Build Fails | [github](https://github.com/wandrewkeech/snappy-playpen/tree/gimp-git/gimp-git) | `GEGL` build problem (progress!). See [README](https://github.com/wandrewkeech/snappy-playpen/blob/gimp-git/gimp-git/README.md)|
| [gistup](https://github.com/mbostock/gistup) | elopio | Blocked by [bug #1630690](https://bugs.launchpad.net/snappy/+bug/1630690) | [github](https://github.com/elopio/gistup/tree/snapcraft) | See [testing and status](https://gist.github.com/elopio/1476223a5542606d28aab0187d35e2ea) |
| [htop](http://hisham.hm/htop/) | elopio | Works in devmode | [github](https://github.com/elopio/htop/tree/snapcraft) | Needs many many interfaces to be strict |
| [iio-sensorframework] (https://git.merproject.org/lpotter/sensorfw.git) | lpotter | works in devmode, needs polish | [launchpad](https://git.launchpad.net/~lorn-potter/+git/iio-sensorfw) | see [README](https://git.launchpad.net/~lorn-potter/+git/iio-sensorfw/tree/README.md) |
| [InfluxDB](https://github.com/influxdata/influxdb) | dholbach | Works in devmode | [github](https://github.com/dholbach/influxdb-snap) | Needs to use custom config file with new db location |
| [Instant.io](https://github.com/feross/instant.io) | popey | Build fails | [github](https://github.com/popey/instantio-snap) | See [README](https://github.com/popey/instantio-snap/blob/master/README.md) |
| [IPFS](https://ipfs.io/) | elopio | [PR sent upstream](https://github.com/ipfs/go-ipfs/pull/3272)  | [github](https://github.com/elopio/go-ipfs/tree/snapcraft) | See [testing and status](https://gist.github.com/elopio/7492a28bd1aef6c4a86b5dcf5d5cb65b) |
| [Keybase](https://keybase.io/) | elopio | Works in devmode | [github](https://github.com/elopio/client/tree/snapcraft) | See [testing and status](https://gist.github.com/elopio/9a7869ca4f2d642b503e074478db4e37) |
| [Mapbox Studio Classic](https://github.com/mapbox/mapbox-studio-classic) | elopio | Can't start as a daemon, and can't create maps | [github](https://github.com/elopio/mapbox-studio-classic/tree/snapcraft) | See [testing and status](https://gist.github.com/elopio/d4e84e0d921151a68445a15d8dbc6ced) |
| [matrix-creator/rpi] (https://creator.matrix.one/#/index) | lpotter | works in devmode, needs polish | [launchpad](https://code.launchpad.net/~lorn-potter/+git/matrix-creator) | see [README](https://git.launchpad.net/~lorn-potter/+git/matrix-creator/tree/README.md) |
| [Mozilla Servo](https://github.com/servo/servo) | popey | Build fails  | [github](https://github.com/popey/servo-snap) | See [README](https://github.com/popey/servo-snap/blob/master/README.md) |
| Musique | dholbach | No music playback | [github](https://github.com/dholbach/musique/tree/add-snapcraft.yaml) | Check command line output |
| [OpenBazaar](https://openbazaar.org/) | elopio | The server starts in strict confinement, the desktop does not start | [daemon](https://github.com/elopio/openbazaar-go), [desktop](https://github.com/elopio/openbazaar-desktop/blob/snapcraft/snapcraft.yaml) | Needs testing |
| [openHAB](http://www.openhab.org) | caldav | Doesn't run | [github](https://github.com/caldav/openhab-snap) | Java paths issue in karaf |
| [OpenShot](https://launchpad.net/openshot) | popey | Does not run | [github](https://github.com/popey/openshot-snap) | See [README](https://github.com/popey/openshot-snap/blob/master/README.md) |
| [QGIS](http://qgis.org/) | elopio | [PR sent upstream](https://github.com/qgis/QGIS/pull/3545) | [github](https://github.com/elopio/QGIS/tree/snapcraft) | Needs testing. There are errors when launching because of sip and sqlite |
| [quassel-webserver](https://github.com/magne4000/quassel-webserver) | elopio | Does not connect to the network | [github](https://github.com/elopio/quassel-webserver/tree/snapcraft) | See [testing and status](https://gist.github.com/elopio/e8a5214aa89a320ebd505b5dc184e2df) |
| [Rainbowstream](http://www.rainbowstream.org/) | elopio | Does not build | [github](https://github.com/elopio/rainbowstream/tree/snapcraft) | Blocked by [bug #1628257](https://bugs.launchpad.net/snapcraft/+bug/1628257) |
| [runc](https://runc.io/) | elopio | Doesn't run containers | [github](https://github.com/elopio/runc/tree/snapcraft) | See [testing and status](https://gist.github.com/elopio/30356b6df2969c64a41d6ad71c0f8cce) |
| [rust](https://www.rust-lang.org/) | elopio | Build fails because of https://github.com/rust-lang/rust/issues/36451 | [github](https://github.com/elopio/rust/tree/snapcraft) | Blocked |
| [s](https://github.com/zquestz/s) | elopio | Blocked by [bug #1580740](https://bugs.launchpad.net/ubuntu/+source/snapd-xdg-open/+bug/1580740) | [github](https://github.com/elopio/s/tree/snapcraft) | See [testing and status](https://gist.github.com/elopio/a7ccb078d12afff7a448ab0acec8d2b0) |
| [Sayonara](https://sayonara-player.com/) | popey | No audio | [github](https://github.com/popey/sayonara-snap) | See [README](https://github.com/popey/sayonara-snap/blob/master/README.md) |
| [sensehat/rpi] (https://www.raspberrypi.org/products/sense-hat/) | lpotter | works in devmode, needs polish | [launchpad](https://code.launchpad.net/~lorn-potter/snappy-hwe-snaps/+git/sensehat-snap) | see [README](https://git.launchpad.net/~lorn-potter/snappy-hwe-snaps/+git/sensehat-snap/tree/README) |
| [synapse](https://github.com/matrix-org/synapse) | elopio | Needs testing with a client and federation  | [github](https://github.com/elopio/synapse/tree/snapcraft) | See [testing and status](https://gist.github.com/elopio/dffcda326f5b51feedeb09f012ac9a44) |
| [Syncthing](https://github.com/syncthing/syncthing) | popey/elopio | [PR sent upstream](https://github.com/syncthing/syncthing/pull/3636) | [github](https://github.com/elopio/syncthing/tree/snapcraft) | See [Testing and status](https://gist.github.com/elopio/bd8647ae25407804bf3936157302dc6b) |
| [Telegram CLI](https://github.com/vysheng/tg) | elopio | [PR sent upstream](https://github.com/vysheng/tg/pull/1197) | [github](https://github.com/elopio/tg/tree/snapcraft) | | 
| [thingspeak-sensortag] (http://www.ti.com/ww/en/wireless_connectivity/sensortag2015/?INTC=SensorTag&HQS=sensortag) | lpotter | works in devmode, needs polish | [launchpad](https://code.launchpad.net/~lorn-potter/+git/thingspeak-sensortag-snap) | see [README](https://git.launchpad.net/~lorn-potter/+git/thingspeak-sensortag-snap/tree/README.md) |
| [Transmissionbt](http://transmissionbt.com/) | oparoz| Works in devmode | [github](https://github.com/oparoz/transmissionbt-snap) | The snap is blocked in strict mode because of [bug #1626359](https://bugs.launchpad.net/snappy/+bug/1626359) |
| [Trojitá](http://trojita.flaska.net/) | elopio | Works in devmode | [github](https://github.com/elopio/trojita/tree/snapcraft) | See [testing and status](https://gist.github.com/elopio/c2e93a4ea03d76af64a5a11ca11479b4) |
| [Voxelands](http://www.voxelands.com/) | elopio | The server starts in devmode, the client crashes | [gitlab](https://gitlab.com/elopio/voxelands/tree/snapcraft) | The client crashes with a libgl error |