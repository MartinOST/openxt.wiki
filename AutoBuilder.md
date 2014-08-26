# OpenXT AutoBuilder

One of the most useful tools when developing large software systems across a large team is a continuous integration (aka continuous build) system. Many have argued that continuous integration is a misnomer in many contexts and I intend to agree. From here out we'll simply refer to the 'autobuilder' when we mean continuous integration / build or whatever.

This page is a first cut at documenting the justification for setting up a public autobuilder as well as the properties we think the autobuilder should have. When this document is ready I'll kick off a thread on the OpenXT Google group. Till then feel free to send me ideas directly if you see me going too far astray.

## Justification

Building OpenXT takes time and hardware. A full build, including the in-guest tools, requires both a Linux and a Windows system. While most of the software required to build OpenXT is OSS, Visual Studio ain't cheap and neither is powerful hardware required to make build times bearable. An autobuilder that exposes builds publicly also has the positive effect of both increasing transparency and accessibility to our work product. Most developers won't be willing to sit through a 6+ hour build just to give OpenXT a try.

## Tools

There are a lot of different autobuilders out there. There's no way to know them all but searching for "continuous integration" on Google produces over 85 million results and the most well known CI systems (to me at least) are on the first page:
* (Jenkins)[http://jenkins-ci.org]
* (Buildbot)[http://buildbot.net]
* (bamboo)[http://www.atlassian.com/software/bamboo]
* (TeamCity)[http://www.jetbrains.com/teamcity/]
* (CruiseControl)[http://cruisecontrol.sourceforge.net/]