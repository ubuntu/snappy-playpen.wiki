# Examples for snap best practices

## Snap techniques

### Pulling the source

 * `dcos-cli` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/dcos-cli)) uses `git` to pull the source and specifies a specific git tag for the source:

   ```yaml
   parts:
     dcos-cli:
       source: https://github.com/dcos/dcos-cli.git
       source-tag: 0.4.5
   ```
 * `dosbox` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/dosbox)) builds from a release tarball:

    ```yaml
    parts:
      dosbox:
        source: http://source.dosbox.com/dosboxsvn.tgz
        plugin: autotools
   ```
 * `tinyproxy` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/tinyproxy)) just uses the contents of the package in the Ubuntu archive for the snap. Here, this is done by combining `stage-packages` with the `nil` plugin, but any plugin support the `stage-packages` keyword.

    ```yaml
    parts:
      server:
        plugin: nil
        stage-packages: [tinyproxy]
      [...]
    ```
   The `tinyproxy` package and all its dependencies are pulled from the Ubuntu archive and its contents extracted and put into the snap. The `nil` plugin instructs `snapcraft` to do nothing else.
 * `gitter.im` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/gitter-im)) just like `galculator` uses the gtk launcher too, but implements a custom downloader to download the source. It defines this in a part called `download`:
    ```yaml
    download:
      source: .
      plugin: make
      stage-packages: [wget, dpkg]
    ```
    This calls the `all` (default) target in the [Makefile](https://github.com/ubuntu/snappy-playpen/blob/master/gitter-im/Makefile), which calls `clean` and `download`, which does this in turn:

    ```makefile
    download:
        wget $(URL)/gitter_$(VERSION)_amd64.deb
        dpkg -x gitter_$(VERSION)_amd64.deb $(TMPDIR)
    ```
    So it downloads a `.deb` file and extracts it using `dpkg -x`.
 * `ìmagemagick-stable` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/imagemagick-stable)) uses `source-type: tar` to download a tarball from the internet:

    ```yaml
    parts:
      imagemagick:
        source: http://git.imagemagick.org/repos/ImageMagick/repository/archive.tar.bz2?ref=ImageMagick-6
        source-type: tar
        plugin: autotools
        [...]
    ``` 
 This is useful when source type autodetection (as you could see above) didn't work for some kind of url.
 * For Bazaar projects hosted in Launchpad, you can use the `lp:` shortcut to specify the source repo:

    ```yaml
    parts:
      qreator:
        source: lp:qreator
        plugin: python2
        [...]
    ``` 
 
### Organising contents and cleaning up

 * `ffmpeg` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/ffmpeg)) uses the `organize` keyword to move files to a new and more convenient place:

   ```yaml
    organize:
      usr/local/bin/: bin/
   ```
   Files from `usr/local/bin/` get moved to `bin/`.
 * `leafpad` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/leafpad)) excludes the files in `usr/share/doc` to reduce filesize.
 
   ```yaml
    parts:
      leafpad:
        source: https://github.com/oluc/leafpad.git
        plugin: autotools
        snap:
          - -usr/share/doc
   ```
   Note the `-` in front of `usr/share/doc` in the `snap` declaration.
 * `minetest` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/minetest)) uses globbing in the `copy` plugin to ship all files and directories in `games/minetest_game/`.
   
   ```yaml
    parts:
      [...]
      minetestgame:
        source: https://github.com/minetest/minetest_game.git
        plugin: copy
        files:
          '*': 'games/minetest_game/'
   ```
Copying all files to the root snap directory would be:
   ```
        files:
          '*': '.'
   ```


### Interfaces

 * `dosbox` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/dosbox)) uses multiple [interfaces](http://developer.ubuntu.com/snappy/guides/interfaces) for its `dosbox` command:

    ```yaml
    apps:
      dosbox:
        command: dosbox
        plugs: [network, network-bind, unity7, opengl, home]
    ```

### Plugins

To create a custom plugin:

1. Create a file named `x-pluginname.py` (replacing pluginname by the actual name of your plugin)
2. Drop that file under the `parts/plugins` folder relative to the location of `snapcraft.yaml` (create it if it doesn't exist)
3. Reference your plugin as `plugin: pluginname` in your `snapcraft.yaml`. The `x-` in front of the prefix name allows you to override and avoid conflicts with system-wide plugins with the same name.

These examples make use of customised plugins or plugins which were written completely from scratch.

 * `atom` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/atom)) inherits from the `nodejs` plugin ([upstream version](https://github.com/ubuntu-core/snapcraft/blob/master/snapcraft/plugins/nodejs.py), [derived version](https://github.com/ubuntu/snappy-playpen/blob/master/atom/parts/plugins/x-grunt.py)) which allows passing a `--gruntfile`.
 * `tyrant-unleashed-optimiser` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/tyrant-unleashed-optimizer)) overrides a broken build system and fixes the install target in its [custom plugin](https://github.com/ubuntu/snappy-playpen/blob/master/tyrant-unleashed-optimizer/parts/plugins/x_toumakefixup.py).
 * `ubuntukylin-icon-theme` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/ubuntukylin-icon-theme)) uses a custom plugin to extend the `copy` plugin ([original copy plugin](https://github.com/ubuntu-core/snapcraft/blob/master/snapcraft/plugins/copy.py), [customised copy plugin](https://github.com/ubuntu/snappy-playpen/blob/master/ubuntukylin-icon-theme/parts/plugins/copy_and_edit.py)) to allow editing files programmatically.
 * `vlc` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/vlc)) derives from the `autotools` plugin to run an additional command (`./bootstrap`) during the build ([original plugin](https://github.com/ubuntu-core/snapcraft/blob/master/snapcraft/plugins/autotools.py), [derived plugin](https://github.com/ubuntu/snappy-playpen/blob/master/vlc/parts/plugins/x_vlcautotools.py)).


### Desktop integration

 * `dosbox` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/dosbox)) adds a `.desktop` file and an icon in its `setup/gui` [directory](https://github.com/ubuntu/snappy-playpen/tree/master/dosbox/setup/gui) - they are picked up by the Unity7 environment.
Note that is refers to an icon named, shipped in `setup/gui` to be picked up by the snap package as well, via:

   ```
   Icon=${SNAP}/meta/gui/dosbox.png
   ```

## Software languages and frameworks

### Autotools

 * `ffmpeg` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/ffmpeg)) uses the `autotools` plugin and sets some `configflags` to be used during the `./configure` part of the build:

   ```yaml
   parts:
     ffmpeg:
       source: git://source.ffmpeg.org/ffmpeg.git
       plugin: autotools
       configflags: 
         - --disable-ffplay
         - --disable-ffprobe
         - --disable-ffserver
         - --enable-gpl
         - --enable-libass
         - --enable-libfreetype
         - --enable-libmp3lame
         - --enable-libopus
         - --enable-libtheora
         - --enable-libvorbis
         - --enable-libvpx
         - --enable-libx264
         - --enable-libx265
         - --enable-nonfree
   ```

### cmake

 * `minetest` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/minetest)) uses the `cmake` plugin to build the source and specifies `configflags` to pass `-DRUN_IN_PLACE=TRUE` during the build:

   ```yaml
   parts:
     [...]
     minetest:
       source: https://github.com/minetest/minetest.git
       plugin: cmake
       configflags: [-DRUN_IN_PLACE=TRUE]
     [...]
   ```


### Go

 * `consul` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/consul)) uses the `go` plugin and sets a `go-importpath`:

   ```yaml
   parts:
     consul:
       source: https://github.com/hashicorp/consul.git
       plugin: go
       go-importpath: github.com/hashicorp/consul
   ```

### Java

 * `openjdk-demo` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/openjdk-demo)) demonstrates the file chooser demo from the OpenJDK (using swing + awt) project and uses a [custom launcher](https://github.com/ubuntu/snappy-playpen/blob/master/openjdk-demo/FileChooserDemo.sh) to set the right environment variables.

### Perl

 * `kpcli` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/kpcli)) makes use of a [custom launcher](https://github.com/ubuntu/snappy-playpen/blob/master/kpcli/run.sh) for launching the perl script `kpcli` is started with:

   ```yaml
   parts:
     [...]
     launcher:
       plugin: copy
       files:
         run.sh: scripts/run.sh
   ```
   The file is copied to `scripts/run.sh`.

### Python

 * `dcos-cli` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/dcos-cli)) uses the `python3` plugin to build and install the snap from a specific subdirectory (`cli`):

   ```yaml
   parts:
     dcos-cli:
       source: https://github.com/dcos/dcos-cli.git
       source-tag: 0.4.5
       source-subdir: cli
       plugin: python3
   ```

### WAF

 * `mpv` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/mpv)) uses a [custom plugin](https://github.com/ubuntu/snappy-playpen/blob/master/mpv/parts/plugins/x-waf.py) to build and install the relevant files.

### Desktop apps

 * `galculator` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/galculator)) is a GTK app, which makes use of a launcher especially for things based on GTK. It makes sure that common paths expected on the desktop are respected:

  ```yaml
  parts:
    galculator:
      source: https://github.com/galculator/galculator.git
      plugin: autotools
      install-via: prefix
      build-packages:
        - flex
        - gettext
        - intltool
        - libgtk-3-dev
        - libpng12-dev
        - libxml-parser-perl
      stage-packages:
        - libpango-1.0-0
        - libpng12-0
        - libquadmath0
        - librsvg2-common
        - libwmf0.2-7-gtk
      after: [desktop/gtk3]
  ``` 
   It uses the `autotools` package to build the source, requires a certain set of `build-packages` to compile, bundles the package specified in `stage-packages` and uses the `desktop/gtk3` part from [the parts ecosystem](http://blog.sergiusens.org/posts/The-Snapcraft-Parts-Ecosystem/). Check out the output of `snapcraft define desktop/gtk3` to get an idea what it does.
 * `keepassx` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/keepassx)) used to ship its own pre-generated cache files, which were read by the GTK desktop environment (`gschemas.compiled` and `giomodule.cache`). This is not required anymore, just use the `gsettings` plug and the `desktop/qt5`part.
 * `qcomicbook` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/qcomicbook)) uses the `desktop/qt5` part from the parts ecosystem to provide a custom launcher for `qcomicbook`. (This sets up qt5.conf for projects using qml and other qt5 components that need an Ubuntu standard internal path setup by default like the Ubuntu Core Apps.)
 * `smplayer` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/smplayer)) uses the `qt5conf` part from the parts ecosystem to make use of a common `qt5-launch` launcher.