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

# Requirements
"Requirements" sounds very formal. This however is an informal description of what we think the autobuilder should do. This section is intended to be a "first stop" for people wanting to understand how our autobuilder works, how to duplicate our configuration and how to setup a slave if they wish to contribute resources to the project. We also provide justification for our design decisions here as well. People wishing to understand why we're doing things a specific way should be able to find that data here as well.

## Build Triggers
The autobuilder needs to know what software to build and when to build it.
Most of the autobuilders out there spend a lot of time and effort detecting changes to the relevant sources, collecting data about a change set, and then using this data when triggering builds.
Buildbot has a bundle of infrastructure that collaborate to manage which changes end up in each build.
There's no magic here though.
The available mechanisms always boil down to either polling, or push-based approaches.

### Polling
Polling is exactly what you'd think:

1. some code checks out the source repository from the VCS
2. the VCS is polled intermittently and the local copy of the source repo is updated
3. when changes are detected they're packaged up somehow and propagated through the autobuilder usually triggering a build

### Push
Push mechanisms work from the other angle but they depend on support from the VCS:

1. a script is added to the VCS and invoked on a specific event, usually a commit being made
2. this script has some mechanism that talks to the autobuilder and sends it data about changes
3. the autobuilder ingests this data and acts accordingly (again, usually triggering a build).

### Polling vs Push
Both mechanisms have their pros / cons and 

## Efficient
Start with full builds each time.
Migrate to shared sstate-cache. Debate the pros / cons of partial builds (infrastructure smart enough to only rebuild packages affected by a change).
## Reproducible
Builds must be reproducible by anyone (documented).
Tagging git repos not an option any longer.
Consider generating build manifests (basically persist git ID of latest commit from each repo).
## Accessible
Build output must be available to the public.
Available bandwidth is currently low so bittorrent is attractive.
Likely time constraints & complexity will push us to do direct HTTP downloads initially.
## Available
Build output must be available for X years.
This could be a simple guarantee that some part of the OpenXT infrastructure will serve / seed a build for no less than a month or something.
Bittorrent has some attractive properties here in that torrent files are small so a tracker should have no reason to drop any torrents.
It may be reasonable to assume that an OpenXT torrent tracker would track all builds "forever".
This will allow anyone else to seed build torrents for as long as they like.
## Platforms
We need build slaves for:
* OpenXT platform bits (built with OE)
* In-guest tools for Windows
* SyncXT RPMs (CentOS)

Would like to migrate Linux in-guest tools out of OE build.
Need strategy to either generate the tools iso from multiple build sources or consider a new approach to distribution (Debian repos and downloads for Windows tools).

# Buildbot bits
Much of this duplicates what's on the [buildbot page](https://github.com/OpenXT/openxt/wiki/buildbot). **This will be deconflicted.**

Buildbot is great but it has its limitations.
This section describes a specific limitation of buildbot that's been giving me a hard time as well as a few work arounds.
When the work on the autobuilder starts getting into implementation this is the right place to document our specific configuration too.

Before reading on you should be familiar with buildbot concepts and some of its internals.
Start [here](http://docs.buildbot.net/) and read several times.
You're highly encouraged to stand up a master and slave to build one of your own pet projects to get a feeling from writing buildbot config (aka python source code).

Also be sure you're reading the docs for the right version of buildbot.
We haven't decided on a version for use with OpenXT but the version currently in Debian Weezy (buildbot 0.8.6) is where I started.

## multi-repo project limitation
Specifically, buildbot seem to be designed around the assumption that there's only one source repo for each build as of buildbot 0.8.6 in Debian Wheezy (spoiler alert: this seems to have been fixed in a more recent release!).
In my experimentation with some of my own (more simple) OE images I've butted up against this limitation.
The limitation is not in the ChangeSource objects but instead because of the version control specific build steps.
This is easiest to describe with an example: Let's assume we have two git repos.

## Example
The first is a set of scripts that simplify building the second repo.
The first repo just has a few scripts in it while the second is a full autotools project.
This isn't too different from the OpenXT build though it's a significant simplification.

To build this using buildbot we'd create two ChangeSource objects to detect changes in the git repos.
Let's use the [GitPoller](http://docs.buildbot.net/0.8.6/manual/cfg-changesources.html#chsrc-GitPoller) for simplicity.
We'd also need to create a [scheduler](http://docs.buildbot.net/0.8.6/manual/cfg-schedulers.html) to associate changes in these sources with a [builder](http://docs.buildbot.net/0.8.6/manual/cfg-builders.html).
The builder is handed a factory of steps that are executed to build the project.

Since our first project repo is hosted with Git, our first buildstep needs to be the [Git step](https://buildbot.readthedocs.org/en/v0.8.6/manual/cfg-buildsteps.html#git).
This step has a pile of options but by default it causes the slave to clone or update the specified git repo as the first step of a build.
Subsequent steps may run the standard autotools build process or simply execute shell commands to run a simple _build.sh__ build script.
For a project in a single repo this works quite well but in the scenario we've constructed we've got two repos.

When a ChangeSource detects a change it collects data about the changes into an object that propagates through buildbot eventually ending up with the build steps.
In it's default configuration, the Git step described above will receive this change object and it expects to be able to set the repo it's managing on the slave to the last object in the change set.
Since we've got a ChangeSource for both of the repos that are in our project we could well get a change describing the state of the repo that the Git step isn't managing.
This causes confusion on the slave with Git step attempting to `git reset --hard` to an object that doesn't exist in that repo.

## Solutions
After fighting through all of this I've found that there's more than one way around this limitation:
* Firstly there's a flag in the BuildStep common parameters called [alwaysUseLatest](https://buildbot.readthedocs.org/en/v0.8.6/manual/cfg-buildsteps.html#id3). This flag causes the Git build step to ignore the repository change passed to it and just use the latest commit. This has limitations but it's enough to keep me moving forward currently.
* A better approach is to use a feature introduced in Buildbot v0.8.7: [Multiple Codebase Builds](http://docs.buildbot.net/0.8.7p1/manual/concepts.html#multiple-codebase-builds). This seems to be buildbot's answer to a long running issue that I've outlined above. I've not yet figured out how to use this feature effectively but my next TODO is to see about installing this newer version on Wheezy for testing.