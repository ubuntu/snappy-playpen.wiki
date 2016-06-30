# Upstreaming

The Snappy Playpen is a fun and research project, but we want the world to benefit from our work. What we want to achieve with each of the projects in [the repo](https://github.com/ubuntu/snappy-playpen) is that we get the snap to production quality and offer it to the projects in question to be included in their source tree. This will make the upstreams' lives a lot easier. Getting their app out to millions of users is just a matter of running `snapcraft upload`.

## Tracking our work

| Status              | App              | Who        | Requirements | Link                   | Notes |
| ------------------- | ---------------- | ---------- | ------------ | ---------------------- | ----- |
| PROPOSED            | moon-buggy       | sergiusens |              | [moon-buggy PR][mb-pr] |       |

[mb-pr]: https://github.com/seehuhn/moon-buggy/pull/2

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

The best way is usually to propose this as a pull request, merge proposal or whichever other way the project in question uses to accept patches. Along with the request, you should make sure to refer to http://snapcraft.io/ and talk about the advantages snaps have. Here are a few suggestions:

 - Snaps can be installed by millions of users: Ubuntu 16.04 LTS (by default), other distros have `snapd` in their repositories already.
 - Necessary libraries and dependencies can be bundled to give maximum amount of control over the stack.
 - The `.snap` can be built by just running `snapcraft`, publishing it to the store is just a matter of `snapcraft upload <.snap file>`.
 - The store offers multiple release channels (`stable`, which is the default and `beta` and `edge` too).
