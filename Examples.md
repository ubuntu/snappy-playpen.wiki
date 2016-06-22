# Examples for snap best practices

## Snap techniques

### Plugins
These examples make use of customised plugins or plugins which were written completely from scratch.

 * `atom` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/atom)) makes use of a customised `nodejs` plugin ([upstream version](https://github.com/ubuntu-core/snapcraft/blob/master/snapcraft/plugins/nodejs.py), [custom version](https://github.com/ubuntu/snappy-playpen/blob/master/atom/parts/plugins/x-nodejs.py)) which allows passing a `--gruntfile`.




## Software languages 

### Go

 * `consul` ([tree](https://github.com/ubuntu/snappy-playpen/tree/master/consul)) uses the `go` plugin and sets a `go-importpath`:

   ```yaml
   parts:
     consul:
       source: https://github.com/hashicorp/consul.git
       plugin: go
       go-importpath: github.com/hashicorp/consul
   ```