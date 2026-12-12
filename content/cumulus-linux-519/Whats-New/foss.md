---
title: Cumulus Linux 5.19 Packages
author: Cumulus Networks
weight: -30
type: foss
product: Cumulus Linux
version: "5.19"
toc: 1
pdfhidden: True
---
## 5.19.1 Packages

Cumulus Linux 5.19.1 contains the following core switch package versions:

| Package | Version | Description |
| --- | ----| ----------- |
| SDK (`sx-sdk-eth`) | 4.10.2304 | Switch SDK package. Legal Notices and 3rd Party Licenses: {{<exlink url="https://content.mellanox.com/Legal/3rdPartyUnifyNotice_SDK_sx_sdk_4_10_2000_4.10.2066.pdf" text="SDK 3rd Party Unify Notice">}}; {{<exlink url="https://content.mellanox.com/Legal/3rdPartyNotice_SDK_sx_sdk_4_10_2000_4.10.2066.pdf" text="SDK 3rd Party Notice">}}; {{<exlink url="https://content.mellanox.com/Legal/license_SDK_sx_sdk_4_10_2000_4.10.2066.pdf" text="SDK License">}} |
| MFT (`kernel-mft-dkms`) | 4.37.0.1016 | Switch MFT package. Legal Notices and 3rd Party Licenses: {{<exlink url="https://content.mellanox.com/Legal/3rdPartyNotice_MFT_LINUX_mft-4.37.0.pdf" text="MFT 3rd Party Notice">}}; {{<exlink url="https://content.mellanox.com/Legal/license_MFT_LINUX_mft-4.37.0.pdf" text="MFT License">}} |
| Hardware management (`hw-management`) | 7.0070.2006 | Hardware management package|
| NVUE (`python3-nvue`) | 1.15.0.82 | NVUE core package |
| kernel (`linux-image`) | 6.1.174 | Linux kernel package |
| FRR | 10.6.0 | FRRouting package|
| Telemetry | 91.1.15.15 | Telemetry package |
| BMC (Baseboard Management Controller)| 88.0070.1910 | BMC hardware management package for the Spectrum-6 switch |
| BMC ERoT (External Root of Trust)| 02.00.0048.0000_n05 | ERoT hardware management security package for the Spectrum-6 switch |

## 5.19.0 Packages

Cumulus Linux 5.19.0 contains the following core switch package versions:

| Package | Version | Description |
| --- | ----| ----------- |
| SDK (`sx-sdk-eth`) | 4.10.2100 | Switch SDK package. Legal Notices and 3rd Party Licenses: {{<exlink url="https://content.mellanox.com/Legal/3rdPartyUnifyNotice_SDK_sx_sdk_4_10_2000_4.10.2066.pdf" text="SDK 3rd Party Unify Notice">}}; {{<exlink url="https://content.mellanox.com/Legal/3rdPartyNotice_SDK_sx_sdk_4_10_2000_4.10.2066.pdf" text="SDK 3rd Party Notice">}}; {{<exlink url="https://content.mellanox.com/Legal/license_SDK_sx_sdk_4_10_2000_4.10.2066.pdf" text="SDK License">}} |
| MFT (`kernel-mft-dkms`) | 4.37.0.1016 | Switch MFT package. Legal Notices and 3rd Party Licenses: {{<exlink url="https://content.mellanox.com/Legal/3rdPartyNotice_MFT_LINUX_mft-4.37.0.pdf" text="MFT 3rd Party Notice">}}; {{<exlink url="https://content.mellanox.com/Legal/license_MFT_LINUX_mft-4.37.0.pdf" text="MFT License">}} |
| Hardware management (`hw-management`) | 7.0070.2006 | Hardware management package|
| NVUE (`python3-nvue`) | 1.15.0.82 | NVUE core package |
| kernel (`linux-image`) | 6.1.174 | Linux kernel package |
| FRR | 10.6.0 | FRRouting package|
| Telemetry | 91.1.15.15 | Telemetry package |
| BMC (Baseboard Management Controller)| 88.0070.1910 | BMC hardware management package for the Spectrum-6 switch |
| BMC ERoT (External Root of Trust)| 02.00.0048.0000_n05 | ERoT hardware management security package for the Spectrum-6 switch |

To obtain a complete list of open source packages included in Cumulus Linux 5.19, see the downloads section on the {{<exlink url="https://enterprise-support.nvidia.com/s/" text="NVIDIA Enterprise support portal">}}.

## BIOS and CPLD Versions

The following table lists the minimum BIOS and CPLD version for each switch model in the Cumulus Linux 5.19.0 and 5.19.1 release.

| Model Number | CPU | ASIC | BIOS | CPLD |
| ------------ | --- | ---- | ---- | ---- |
| SN6600-LD | AMD V3000 Ryzen | Spectrum-6 | 0ACUZ_01.00.007 | FUI000627 |
| SN5640 | AMD | Spectrum-5 | 0ACTV_00.01.012 | FUI000550 |
| SN5610 | AMD | Spectrum-4 | 0ACTV_00.01.012 | FUI000550 |
| SN5600D | x86 Coffeelake | Spectrum-4 | 0ACQF_06.01.009 | FUI000401 |
| SN5600 | x86 Coffeelake | Spectrum-4 | 0ACQF_06.01.009 | FUI000240 |
| SN5400 | x86 Coffeelake | Spectrum-4 | 0ACQF_06.01.009 | FUI000313 |
| SN4410 | x86 Broadwell | Spectrum-3 | 0ACLH004_02.02.010 | FUI000156 |
| SN4600C | x86 Broadwell | Spectrum-3 | 0ACLH004_02.02.010 | FUI000186 |
| SN4600V | x86 Broadwell | Spectrum-3 | 0ACLH004_02.02.010 | FUI000157 |
| SN4700 | x86 Broadwell | Spectrum-3 | 0ACLH004_02.02.010 | FUI000155 |
| SN3420 | x86 Broadwell | Spectrum-2 | 0ACLH004_02.02.010 | FUI000168 |
| SN3700 | x86 Broadwell | Spectrum-2 | 0ACLH004_02.02.010 | FUI000214 |
| SN3700C | x86 Broadwell | Spectrum-2 | 0ACLH004_02.02.010 | FUI000214 |
| SN2010 | x86 Atom | Spectrum | 0ACIF007_02.02.002 | FUI000014 |
| SN2100 | x86 Atom | Spectrum | 0ACIF007_02.02.002 | FUI000027 |
| SN2201 | x86 Atom | Spectrum | 0ACIF007_02.02.002 | FUI000300 |
| SN2201_M | x86 Atom | Spectrum | 0ACIF007_02.02.002 | FUI000300 |
| SN2410 | x86 Celeron | Spectrum | 0ABZS017_02.02.004 | FUI000192 |
| SN2700 | x86 Celeron | Spectrum | 0ABZS017_02.02.004 | FUI000183 |
