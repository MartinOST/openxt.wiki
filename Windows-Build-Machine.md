This page describes how to create a build machine to build the windows components of OpenXT.

# The Making of a Build Machine

## Install Windows

Simple, either set up a native install or VM. In addition, currently all build machines run windows 7 32 bit so deviate from this at your own risk. The setup and build scripts should work on 32 and 64 bit Windows7 and on Windows 2008 R2 according to the previous author, but personally writing this right now I only guarantee Win 7 32 bit.

## Before You Start
All of the scripts to create a build machine (bare metal or VM) are stored in https://github.com/OpenXT/openxt/tree/master/windows/mkbuildmachine. Consider the following before starting the process of making a build machine:<br>

### Any Machine

* The installation process should be done logged in as the Administrator or with an account that has administrative access ('''and UAC turned off'''). To turn off UAC, hit start, type UAC, select "Change User Account Control Settings" and set slider to "never notify".
* To be on the safe side, '''disable''' Power Management features like Sleep after a certain period. (A '''must''' for build-slaves)
* The C: drive should be at least '''60G''' just to handle all the tools that need to be installed.
* '''Turn off''' Automatic Windows Updates as they can cause automatic reboots of the system. Suggest selecting the option "Download but let me choose when to install".
* The system should be Activated with a valid windows licence to allow the various software packages to install and update correctly. This should have been done when you installed Windows but if you haven't this is just a reminder...
* As the setup script will cause multiple reboots it is a good idea to setup autologon for the account used to run the setup scripts. From an administrator command prompt type "control userpasswords2" select the account and uncheck "Users must enter name and password" or use SysInternals' Autologon.exe.
* A number of the installations with happen over the network via a CIFS/SMB. Ensure that the particular server is accessible ahead of time by attempting to open or map a UNC to one of the following: <br>
* Run powershell as an Administrator and enter the command "Set-ExecutionPolicy Unrestricted"

<pre>
Cambridge: \\stove.cam.xci-test.com\xc_dist
Bedford: \\fridge.bos.xci-test.com\xc_dist
</pre>

### VM

* If a build machine is being installed on a OpenXT VM, it is recommended that only the PV drivers package be installed as the installation of the .NET frameworks from the other tools can cause problems for the silent install of the build machine. '''THIS NEEDS FIXING AS THE BOOTSTRAPPER ALWAYS INSTALLS .NET NOW'''

## Ready To Start
To start the process, you need to get the winbuild-setup.ps1 and config.xml files. Open Internet Explorer and visit the following URL:

<pre>
https://raw.githubusercontent.com/OpenXT/openxt/master/windows/mkbuildmachine/winbuild-setup.ps1
</pre>

Copy the content of the URL to a file called say C:\winbuild-setup.ps1 or some such. 

Than visit the URL:
<pre>
https://raw.githubusercontent.com/OpenXT/openxt/master/windows/mkbuildmachine/config.xml
</pre>

Copy the content of the URL to a file called say C:\config.xml or some such.

To kick off the installation of all the software needed on the build machine run winbuild-setup.ps1 from an Administrator cmd prompt as shown here:<br>

<pre>
powershell ./winbuild-setup.ps1 config.xml
</pre>

This should cause the Machine to reboot several times.
Wait until all is finished.

## Further Setup

Now all the software required by the build system is installed, there is however still yet more to do. For example:

* Windows update should be run to pick up all the security updates for the newly installed build tools and Windows itself. Either do this manually or set updates to self-install again.
* Consider disabling the auto-logon.
* Manually install Wix 3.7 - Currently the setup scripts are broken... They're meant to & try to install Wix 3.6, however it doesn't work - to be fixed