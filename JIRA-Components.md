TO BE DELETED AFTER NEW JIRA SETUP

Some questions:

1. Does our JIRA instance support subcomponents so that we can arrange things hierarchically? A flat list will likely need to be vague to prevent the component list from getting too long.

(RP) Hierarchical components would be good, but are unfortunately a ten-year old enhancement request, https://jira.atlassian.com/browse/JRA-846

# Merged Component List

Tracker | Orig XT | OpenXT Proposed 
--------|---------|-----------------
 Audio | Audio | Audio
 | Build | Build System 
 | BVT | Automated Test 
 | Dev Infrastructure | :exclamation: (RP) delete? OpenXT infrastructure is hosted by GitHub or Atlassian. 
 | Device-model (qemu-dm) | Qemu 
 Documentation | Documentation | Docs - Dev Guide
 Documentation | Documentation | Docs - Admin Guide
 | Release Notes | Docs - Release Notes
 | HCL | Docs - HCL
 Hardware Support | Hardware Support and BIOS | OEM Hardware & BIOS
 | Host Installer | Installer 
 | hvmloader | hvmloader
 Input Devices | Input (keys, mouse, touchpad) | HID (Human Interface Device)  
 Linux FS | Domain 0 FS | Linux - Dom0 FS
 Linux Kernel | Domain 0 Kernel | Linux - Dom0 Kernel
 Linux Kernel |  Linux Guest Support | Linux - Guest Kernel
 Linux FS | Linux In-Guest Software | Linux - Guest Tools
 Network | NDVM | NDVM
 | Networking | Networking |
 | Non-VM | :exclamation: (RP) delete?
 | OEM | :question: (RP) merge with "OEM Hardware & BIOS"?
 | Open-Source Activities | :exclamation: (RP) delete
 | OVF Import | :exclamation: (RP) delete
 | Power Management | Power Management 
Security Policy | Security | :exclamation: (RP) too broad, delete?
Management Policy | | :exclamation: (RP) delete, covered by Toolstack, sync-client, Synchronizer XT
 | SE Linux Policy | SE Linux & XSM Policy 
 | Service VM | :question: (RP) was this for NILFVM?
 | Status Report | :question: (RP) merge with Supportability?
 | Storage | :question: (RP) would this cover encryption and DAR? 
Stubdom | Stub domain | Stub Domain
 | Supportibility | Supportability |
sync-client |  | sync-client 
 | Synchronizer XT | :question: (RP) rename to sync-server
 | Test cases | Test Case - Manual
 | Test cases | Test Case - Automated
 | Toolstack | Toolstack 
 | Touch | :question: (RP) Merge with HID?
 | TPM / TXT | +1 Measured Launch (RP) per email comments from Phil
 | UIVM | UIVM
 | USB | USB |
 | User Interface (Client) | :exclamation: (RP) was this the old sync UI? delete?
 | V4V | V4V 
Video | VM Graphics - drmplugin and surfman (no PVM) | :question: Graphics - Switched
Video | Graphics Passthrough (PVM) | Graphics - Passthrough (no PVM, discrete GPU only)
 | Windows 3rd Party drivers | :question: (RP) merge with "Windows - 3rd-party software"?
 | Windows 3rd party software (not drivers) | Windows - 3rd-party Software :question: (RP) does OpenXT include _any_ 3rd-party proprietary Windows software or drivers?
 | Windows Guest Support | Windows - Guest Support
 | Windows In-Guest Software | Windows - Guest Tools
Windows PV Drivers | Windows PV Drivers | Windows - PV Drivers
 | Xen Hypervisor | Xen Hypervisor
 | Windows Tools Installer | :question: (RP) merge with "Windows - Guest Tools"?

# JIRA Components
* Audio
* Build System
  * (KP) Added, as this is just as important as the code itself and should be tracked appropriately
* Hardware Support
* Input Devices
* Installer
  * [KP] Added, as there are known problems to be tagged against this
* Linux FS
  * [KP] This is ambiguous. Should this be Dom0 File System?
* Linux Kernel
  * [KP] This is ambiguous. Should this be Dom0 Kernel?
* *Management Policy*
  * [KP] Not sure what this ever really meant.
* Network
  * [KP] Should this be renamed to be specific to NDVM? Otherwise is ambiguous
* Passthrough Devices
  * [KP] Added to address direct passthrough, such as GFX/NIC/USB controller
* Security Policy
  * [KP] Should this be renamed to be Dom0 Security Policy, should it be broken down?
* Stubdom
* Sync-client
* Synchronizer
* TPM/TXT
* USB
* User Interface
* Video
  * [KP] Should this be renamed to something like "Switched Graphics"?
* Windows PV Drivers

# Original JIRA Components
Do not edit unless something was missed
* Audio
* Documentation
* Hardware Support
* Input Devices
* Linux FS
* Linux Kernel
* Management Policy
* Network
* Security Policy
* Stubdom
* Sync-client
* Synchronizer
* TPM/TXT
* USB
* User Interface
* Video
* Windows PV Drivers

# Old non-tracker component list provided by Ross

## Original XT Component List:

<pre>
ACPI / WMI

AMT - (RP) Drop
Audio
Build
BVT
Dev Infrastructure
Device model (qemu-dm)
Documentation
Domain 0 FS
Domain 0 Kernel
Graphics Passthrough (PVM)
Hardware Support and BIOS
HCL
Host Installer
hvmloader

Input (keys, mouse, touchpad)
Linux Guest Support
Linux In-Guest Software
NDVM
Networking
Non-VM
OEM
Open Source Activities
OVF import

Power Management
Release Note
Security
SELinux Policy
Service VM
Status Report
Storage
Stub domain
Supportibility
Synchronizer XT
Test cases
Toolstack
Touch
TPM / TXT
UIVM
USB
User Interface (Client)
V4V
VM Graphics - drmplugin and surfman (no PVM)
Windows 3rd party drivers
Windows 3rd party software (not drivers)
Windows Guest Support
Windows In-Guest Software
Windows PV Drivers
Xen Hypervisor
XenClient Tools Installer
</pre>

