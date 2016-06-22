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

### Cleaning up

 * `ffmpeg` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/ffmpeg)) uses the `organize` keyword to move files to a new and more convenient place:

   ```yaml
    organize:
      usr/local/bin/: bin/
   ```
   Files from `usr/local/bin/` get moved to `bin/`.


### Interfaces

 * `dosbox` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/dosbox)) uses multiple [interfaces](http://developer.ubuntu.com/snappy/guides/interfaces) for its `dosbox` command:

    ```yaml
    apps:
      dosbox:
        command: dosbox
        plugs: [network, network-bind, unity7, opengl, home]
    ```

### Plugins
These examples make use of customised plugins or plugins which were written completely from scratch.

 * `atom` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/atom)) makes use of a customised `nodejs` plugin ([upstream version](https://github.com/ubuntu-core/snapcraft/blob/master/snapcraft/plugins/nodejs.py), [custom version](https://github.com/ubuntu/snappy-playpen/blob/master/atom/parts/plugins/x-nodejs.py)) which allows passing a `--gruntfile`.


### Desktop integration

 * `dcos-cli` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/dcos-cli)) adds a `.desktop` file and an icon in its `setup/gui` [directory](https://github.com/ubuntu/snappy-playpen/tree/master/dosbox/setup/gui) - they are picked up by the Unity7 environment.








## Software languages 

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

### Go

 * `consul` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/consul)) uses the `go` plugin and sets a `go-importpath`:

   ```yaml
   parts:
     consul:
       source: https://github.com/hashicorp/consul.git
       plugin: go
       go-importpath: github.com/hashicorp/consul
   ```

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