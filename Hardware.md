This page documents the hardware features used and required by OpenXT. Where certain features are optional this will be made explicit. We track tested platforms on a separate HCL wiki page. This page is intended to give a narrative describing the features used, why, the software components that depend on specific hardware features and whether or not they're optional or required.

## Hardware Assisted Virtualization (HVM)
Intel VT-x is required.

## Input/Output Memory Management Unit (IOMMU)
Intel VT-d is required.

## Measured Launch
Intel TXT is required for configuring measured launch. This is an optional component but if you want to encrypt guest VM disks it is highly recommended as the secrecy of the encryption keys for the guest disks are protected by measured launch. We need a wiki page dedicated to this with a real explanation.

## TPM
A TPM is required for the use of Measured Launch.

## AES crypto acceleration
Hardware assistance for AES cryptographic operations is optional. However guest disk encryption is very slow and battery life will be degraded without it. Currently we use OpenSSL with the Intel AES-NI instructions.