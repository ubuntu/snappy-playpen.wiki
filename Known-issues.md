# Known issues when snapping / running snaps

**Note:** Please add bug numbers where applicable, or links to workarounds you know of. In any case make sure you link to an example. This will make understanding the issue much easier.

## General

Links to the upstream bug lists:

- snapcraft: https://bugs.launchpad.net/snapcraft
- snapd: https://bugs.launchpad.net/snappy
- snap-confine: https://bugs.launchpad.net/snap-confine



## Building
- gcalculator and many other (desktop) apps: has to hardcode (when possible) /snap/<appname>/current for datadir and other asset paths. Multiple discussions on the mailing list but no clear solution. No workaround when the build system doesn't allow this.
- `pkg-config` does not find libraries from other parts ([bug 1595243](https://bugs.launchpad.net/snapcraft/+bug/1595243), [example 1](https://raw.githubusercontent.com/wandrewkeech/snappy-playpen/gimp-git/gimp-git/snapcraft.yaml), [example 2](http://bazaar.launchpad.net/~popey/+junk/kodibroken/view/head:/snapcraft.yaml), [example 3](https://github.com/ubuntu/snappy-playpen/blob/f58d396bff2503cf942d2afad65adbc4b6575192/pantheon-mail/snapcraft.yaml)) 
- go: cannot find package ([error](http://paste.ubuntu.com/18025899/), [example code](https://github.com/elopio/snappy-playpen/tree/cloudfoundry-cli/cloudfoundry-cli))
- symlinks broken from stage-packages (https://github.com/ubuntu/snappy-playpen/pull/61)
- Permissions not retained on unpacked zip files with copy plugin. ([bug 1597008](https://bugs.launchpad.net/ubuntu/+source/snapcraft/+bug/1597008), [example](http://paste.ubuntu.com/18036392/))
- make plugin poorly handles make-parameters, ([bug 1599521](https://bugs.launchpad.net/ubuntu/+source/snapcraft/+bug/1599521))

## Wrappers
- python shebang broken: 
 - [bug 1594058](https://bugs.launchpad.net/ubuntu/+source/snapcraft/+bug/1594058)
 - [attempt at a better wrapper](https://github.com/ubuntu/snappy-playpen/blob/hello-unity/hello-unity/hello-unity.wrapper)

## Desktop

### GTK apps
- gettext/translations are not working ([bug 1576282](https://launchpad.net/bugs/1576282))
- ibus/fcitx integration is not working ([bug 1580463](https://launchpad.net/bugs/1580463))
- can't open the documentation browser ([bug 1576296](https://launchpad.net/bugs/1576296))
- ~~gsettings settings can't be stored ([bug 1576308](https://launchpad.net/bugs/1576308))~~
- no support for icons and theme snaps ([bug 1582784](https://bugs.launchpad.net/snappy/+bug/1582784))
- some files read by the GTK desktop environment (gschemas.compiled and giomodule.cache) need to be created by hand: [docs](https://github.com/ubuntu/snappy-playpen/wiki/Examples#desktop-apps) ([example](https://github.com/ubuntu/snappy-playpen/tree/master/keepassx))
- can't connect to session bug (https://github.com/ubuntu/snappy-playpen/pull/74)


### Qt apps
- qt5-conf launched apps cannot specify relative path parameters due to scripts changing directory ([bug 1](https://github.com/sergiusens/qt5conf/issues/3), [bug 2](https://github.com/dplanella/qt5conf/issues/5))

## Fonts

## General

 - extending plugin is hard due to baseplugin not being idemnpotent: https://bugs.launchpad.net/snapcraft/+bug/1595964
 - General list of desktop issue(https://launchpad.net/bugs/+bugs?field.tag=snap-desktop-issue)
 - .service files (like thumbler in ristretto):
   1. aren't accessible `** (ristretto:11165): WARNING **: DBUS-call failed:The name org.freedesktop.thumbnails.Thumbnailer1 was not provided by any .service files`
   2. can't be shared between snaps

## Usability:

 - Sideloading a project having confinment: devmode in snap.yaml without --devmode should [raise a warning](https://bugs.launchpad.net/ubuntu/+source/snappy/+bug/1599050)