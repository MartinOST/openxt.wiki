The following assumes that you already have a built tree in build-scripts/, with INHIBIT_RMWORK set. INHIBIT_RMWORK is set by default, and tells the build scripts to not delete the temporary packages build folders, so that we can go there, modify and rebuild source code.

## The MACHINE variable

bitbake, the tool we use to build packages, uses the MACHINE environment variable to know what the current target (VM) is. A few possible values are xenclient-dom0 (to work on the main rootfs), xenclient-uivm (to work on the UI VM rootfs), xenclient-ndvm (to work on the network VM rootfs).  
Make sure it is always set to something valid. Having "export MACHINE=xenclient-dom0" in your .bashrc is not a bad idea.

## The main folders

<table>
 <tr>
  <th>Folder</th>
  <th>Description</th>
 </tr>
 <tr>
  <td nowrap><code>build-scripts/build/oe/</code></td>
  <td>The main work folder, where bb (bitbake wrapper) lives</td>
 </tr>
 <tr>
  <td nowrap><code>build-scripts/build/oe/xenclient/recipes/</code></td>
  <td>The OpenXT-specific recipes (xenclient-oe.git)</td>
 </tr>
 <tr>
  <td nowrap><code>build-scripts/build/oe/tmp-eglibc/</code></td>
  <td>The build folder, made not so "tmp" by INHIBIT_RMWORK</td>
 </tr>
 <tr>
  <td nowrap><code>build-scripts/build/oe/tmp-eglibc/work/</code></td>
  <td>Where the building of the packages happen, each subfolder is an OE "machine"</td>
 </tr>
 <tr>
  <td nowrap><code>build-scripts/build/oe/tmp-eglibc/work/core2-oe-linux/</code></td>
  <td>For non-machine-specific work, most of the non-kernel-related packages are built here</td>
 </tr>
</table>

## The package folders

Those are located in build-scripts/build/oe/tmp-eglibc/work/*/[Package name]_[Package version]/ and can contain the following folders:

Folder | Description
-------|------------
<pre>[Package name]-[Package version]/</pre> | The source code location for most non-git-based packages
<pre>git/</pre> | The source code location for git-based packages
<pre>image/</pre> | The build target folder, used to create the final packages
<pre>temp/</pre> | The build logs
<pre>deploy_ipks/*/</pre> | Where the final packages are

## Custom bibake rules

To run in build-scripts/build/oe using ./bb -c [rule] [Package name]

Rule | Description
-----|------------
<pre>makeclean</pre> | Run a cross-compile version of "make clean" inside the build folder
<pre>force_rebuild</pre> | Brings the state of the package back (usually from "done building") to "needs compiling"
<pre>cleansstate</pre> | Cleans the package and removes its state (which means "initial state" to OE)

## Example

Let's say trousers build failed because of a typo in the code, here's how to fix it (some of the steps here can usually be skipped, like the rebuild at the beginning):
 
    $ cd build-scripts/build/oe
    $ ./bb -c cleansstate trousers && ./bb trousers  # rebuild the package to make sure it's clean
    $ less tmp-eglibc/work/core2-oe-linux/trousers-0.3.2-1-r2/temp/log.do_compile  # figure out what failed
    $ emacs tmp-eglibc/work/core2-oe-linux/trousers-0.3.2-1-r2/trousers-0.3.2-1/src/tcs/tcs_caps.c  # fix it
    $ ./bb -c makeclean trousers
    $ ./bb -c force_rebuild trousers
    $ ./bb trousers
    $ dpkg -c tmp-eglibc/work/core2-oe-linux/trousers-0.3.2-1-r2/deploy-ipks/core2/trousers_0.3.2-1-r2_core2.ipk  # check the contents of the final package
