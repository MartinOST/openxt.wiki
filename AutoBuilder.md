# OpenXT AutoBuilder

One of the most useful tools when developing large software systems across a large team is a continuous integration (aka continuous build) system. Many have argued that continuous integration is a misnomer in many contexts and I intend to agree. From here out we'll simply refer to the 'autobuilder' when we mean continuous integration / build or whatever.

This page is a first cut at documenting the justification for setting up a public autobuilder as well as the properties we think the autobuilder should have. When this document is ready I'll kick off a thread on the OpenXT Google group. Till then feel free to send me ideas directly if you see me going too far astray.

## Justification

Building OpenXT takes time and hardware. A full build, including the in-guest tools, requires both a Linux and a Windows system. While most of the software required to build OpenXT is OSS, Visual Studio ain't cheap and neither is powerful hardware required to make build times bearable. An autobuilder that exposes builds publicly also has the positive effect of both increasing transparency and accessibility to our work product. Most developers won't be willing to sit through a 6+ hour build just to give OpenXT a try.

## Tools

There are a lot of different autobuilders out there. There's no way to know them all but searching for "continuous integration" on Google produces over 85 million results and the most well known CI systems (to me at least) are on the first page:
* [Jenkins](http://jenkins-ci.org)
* [Buildbot](http://buildbot.net)
* [bamboo](http://www.atlassian.com/software/bamboo)
* [TeamCity](http://www.jetbrains.com/teamcity/)
* [CruiseControl](http://cruisecontrol.sourceforge.net/)

Needless to say the software community understands the utility of autobuilders (thanks to Martin Fowler's [seminal paper](http://www.martinfowler.com/articles/continuousIntegration.html)) and has produced a number of systems to achieve the goals of continuous build. I've included this list of tools for completeness so that anyone interested can use this as a starting point to dig into the tools available.

OpenXT has a long history that stretches back years before it was released as OSS. Thoughout this time we had a very robust autobuilder created on top of the framework provided by buildbot. I can't come up with a reason to use anything other than buildbot for our first attempt at setting up a public autobuilder. It's an immensely robust and flexible tool. It's actively developed and in use by other large projects that use OpenEmbedded (see the [Yocto Autobuilder](https://autobuilder.yoctoproject.org/)). And Jed has already made a [buildbot](https://github.com/OpenXT/openxt/wiki/buildbot) page documenting a simple configuration to build OpenXT.

Anyone interested in experimenting with other autobuilders should feel free to do so. Once you have a functional example please share it on the Google group. If it's something that the community feels will improve our process it may end up replacing whatever implementation we have in place.

## Requirements
"Requirements" sounds very formal. This however is an informal description of what we think the autobuilder should do. This section is intended to be a "first stop" for people wanting to understand how our autobuilder works, how to duplicate our configuration and how to setup a slave if they wish to contribute resources to the project. We also provide justification for our design decisions here as well. People wishing to understand why we're doing things a specific way should be able to find that data here as well.

### Build Triggers
Commit and Time triggered builds.
### Efficient
Start with full builds each time.
Migrate to shared sstate-cache. Debate the pros / cons of partial builds (infrastructure smart enough to only rebuild packages affected by a change).
### Reproducible
Builds must be reproducible by anyone (documented).
Tagging git repos not an option any longer.
Consider generating build manifests (basically persist git ID of latest commit from each repo).
### Accessible
Build output must be available to the public.
Available bandwidth is currently low so bittorrent is attractive.
### Available
Build output must be available for X years.
This could be a simple guarantee that some part of the OpenXT infrastructure will seed a build torrent for no less than a month or something.
I doubt there's a reason for the tracker to drop any torrents so it's reasonable to assume it will track all builds "forever".
This will allow anyone else to seed build torrents for as long as they like.
### Platforms
We need build slaves for:
* OpenXT platform bits (built with OE)
* In-guest tools for Windows
* SyncXT RPMs (CentOS)

Would like to migrate Linux in-guest tools out of OE build.
Need strategy to either generate the tools iso from multiple build sources or consider a new approach to distribution (Debian repos and downloads for Windows tools).