# OpenXT AutoBuilder

One of the most useful tools when developing large software systems across a large team is a continuous build / integration system. This page is a first cut at documenting the justification for setting up a public CI system as well as the properties this CI system should have. When this document is ready I'll kick off a thread on the OpenXT Google group. Till then feel free to send me ideas directly if you see me going too far astray.

## Justification

Building OpenXT takes time and hardware. A full build, including the in-guest tools, requires both a Linux and a Windows system. While most of the software required to build OpenXT is OSS, Visual Studio ain't cheap and neither is powerful hardware required to make build times bearable. An autobuilder that exposes builds publicly also has the positive effect of both increasing transparency and accessibility to our work product. Most developers won't be willing to sit through a 6+ hour build just to give OpenXT a try.
