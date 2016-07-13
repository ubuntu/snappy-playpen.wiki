# Upstreaming

The Snappy Playpen is a fun and research project, but we want the world to benefit from our work. What we want to achieve with each of the projects in [the repo](https://github.com/ubuntu/snappy-playpen) is that we get the snap to production quality and offer it to the projects in question to be included in their source tree. This will make the upstreams' lives a lot easier. Getting their app out to millions of users is just a matter of running `snapcraft upload`.

## Tracking our work

| Status              | App              | Who        | Requirements | Link                   | Notes |
| ------------------- | ---------------- | ---------- | ------------ | ---------------------- | ----- |
| NEEDSWORK           | 2048             |            |              |                        |       |
| NEEDSWORK           | atom             |            |              |                        |       |
| NEEDSWORK           | click-parser     |            |              |                        |       |
| NEEDSWORK           | cloudfoundry-cli |            |              |                        |       |
| NEEDSWORK           | consul           |            |              |                        |       |
| NEEDSWORK           | dcos-cli         |            |              |                        |       |
| NEEDSWORK           | deis-workflow-cli|            |              |                        |       |
| NEEDSWORK           | docker-compose   |            |              |                        |       |
| NEEDSWORK           | dosbox           |            |              |                        |       |
| NEEDSWORK           | ffmpeg           |            |              |                        |       |
| NEEDSWORK           | galculator       |            |              |                        |       |
| NEEDSWORK           | gazebo           |            |              |                        |       |
| NEEDSWORK           | gitter-im        |            |              |                        |       |
| NEEDSWORK           | heroku           |            |              |                        |       |
| NEEDSWORK           | idea             |            |              |                        |       |
| NEEDSWORK           | imagemagick-edge |            |              |                        |       |
| NEEDSWORK           | imagemagick-stable|           |              |                        |       |
| NEEDSWORK           | keepassx         |            |              |                        |       |
| NEEDSWORK           | kpcli            |            |              |                        |       |
| NEEDSWORK           | leafpad          |            |              |                        |       |
| NEEDSWORK           | minetest         |            |              |                        |       |
| NEEDSWORK           | mirageos         |            |              |                        |       |
| PROPOSED            | moon-buggy       | sergiusens |              | [moon-buggy PR][mb-pr] |       |
| NEEDSWORK           | mpv              |            |              |                        |       |
| NEEDSWORK           | octoprint        |            |              |                        |       |
| NEEDSWORK           | openjdk-demo     |            |              |                        |       |
| NEEDSWORK           | openttd          |            |              |                        |       |
| NEEDSWORK           | plank            |            |              |                        |       |
| NEEDSWORK           | pluma            |            |              |                        |       |
| NEEDSWORK           | podpublish       |            |              |                        |       |
| NEEDSWORK           | qcomicbook       |            |              |                        |       |
| NEEDSWORK           | qdriverstation   |            |              |                        |       |
| DONE                | qownnotes        | pbek       |              | [qownnotes tree][qot]  |       |
| NEEDSWORK           | ristretto        |            |              |                        |       |
| NEEDSWORK           | scummvm          |            |              |                        |       |
| NEEDSWORK           | shotwell         |            |              |                        |       |
| NEEDSWORK           | smplayer         |            |              |                        |       |
| NEEDSWORK           | snap-template    |            |              |                        |       |
| NEEDSWORK           | subsurface       |            |              |                        |       |
| NEEDSWORK           | sylpheed         |            |              |                        |       |
| NEEDSWORK           | tinyproxy        |            |              |                        |       |
| NEEDSWORK           | tyrant-unleashed-optimizer|   |              |                        |       |
| PROPOSED            | ubuntu-clock-app | dholbach   | can't use new launcher yet, blocked because of [bug 1600238](https://bugs.launchpad.net/snapcraft/+bug/1600238)  | [Clock MP][clock-mp]   |       |
| NEEDSWORK           | ubuntukylin-icon-theme |      |              |                        |       |
| NEEDSWORK           | vault            |            |              |                        |       |
| NEEDSWORK           | vlc              |            |              |                        |       |
| NEEDSWORK           | wallpaperdownloader |         |              |                        |       |
| NEEDSWORK           | youtube-dl       |            |              |                        |       |

[mb-pr]: https://github.com/seehuhn/moon-buggy/pull/2
[qot]: https://github.com/pbek/QOwnNotes/tree/develop/build-systems/snap/snapcraft
[clock-mp]: https://code.launchpad.net/~dholbach/ubuntu-clock-app/snap-the-clock/

For status use one of the following: ACCEPTED (`snapcraft.yaml` accepted in upstream tree), PROPOSED (`snapcraft.yaml` proposed in the upstream tree), NEEDSWORK (if a new interface is needed, or anything is broken along the way).

Whichever status you pick, make sure you add a link to document what's required. If there's multiple bugs in question, make sure you list all of them. We want to use this list to make sure we get common issues fixed together with the `snapcraft`, `snapd` and `snap-confine` developers. Have a look at our list of [known issues](https://github.com/ubuntu/snappy-playpen/wiki/Known-issues) to see if your issue has maybe been filed already.


## Forwarding your work upstream

### Quality

We as a team should make sure that if we submit our work upstream that it is production quality, that stuff just works and we can be proud of what we achieved.

This includes things such as 

 - all features work,
 - the upstream `.desktop` file is used,
 - the icon is present. 


### How to submit

If you search for the project name online, you are often going to find it quickly. Some projects live in code hosting sites such as [github.com](https://github.com) or [Launchpad](https://launchpad.net) or [SourceForge](https://sf.net) or on the [gnu project](http://savannah.gnu.org/) site.

Others choose to have their own web sites or are part of bigger projects, such as GNOME, KDE, XFCE, LXDE or others.

The best way is usually to propose this as a pull request, merge proposal or whichever other way the project in question uses to accept patches. If it's not immediately clear from looking at their developer docs, ask some of the project's members first.



### Getting in touch

Maintain the contact with the upstream. It's great if you can be responsive in the conversation, even if the upstream is not. Be friendly, help fix issues, get help if necessary. If an upstream doesn't react for a longer period of time, you could try asking in their IRC channel (or whichever other real-time chat they use) or on their mailing list (or forum). Again: be friendly, if the upstream is not interested, that's their choice. They all have been maintaining their software for years and might have more pressing things on their agenda.

When you write the inclusion request, you should make sure to refer to http://snapcraft.io/ and talk about the advantages snaps have. Here are a few suggestions:

 - Snaps can be installed by millions of users: Ubuntu 16.04 LTS (by default), other distros have `snapd` in their repositories already.
 - Necessary libraries and dependencies can be bundled to give maximum amount of control over the stack.
 - The `.snap` can be built by just running `snapcraft`, publishing it to the store is just a matter of `snapcraft upload <.snap file>`.
 - The store offers multiple release channels (`stable`, which is the default and `beta` and `edge` too).

One thing you might also want to mention is [the publishing procedure](https://developer.ubuntu.com/en/snappy/build-apps/) and [app name registration procedure](https://developer.ubuntu.com/en/blog/2016/06/29/snapcraft-212/). Particularly the latter is important for upstreams to have control over publishing their app.