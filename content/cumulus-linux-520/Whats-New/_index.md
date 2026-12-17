---
title: What's New
author: NVIDIA
weight: 5
toc: 2
---
This document supports the Cumulus Linux 5.20 release, and lists new features and enhancements.
- For a list of open and fixed issues in Cumulus Linux 5.20, see the {{<link title="Cumulus Linux 5.20 Release Notes" text="Cumulus Linux 5.20 Release Notes">}}.
- To upgrade to Cumulus Linux 5.20, first check the {{<link title="#release-considerations" text="Release Considerations">}} below, then follow the steps in {{<link url="Upgrading-Cumulus-Linux">}}.

## What's New in Cumulus Linux 5.20.0

Cumulus Linux 5.20.0 includes new features and improvements, provides bug fixes, and includes a fix for CVE-2026-98432.

{{%notice infonopad%}}
Cumulus Linux 5.20.0 passes testing and validation as part of the Spectrum-X reference architecture release 2.4 and 3.1.0. For a list of approved product releases, refer to the {{<exlink url="https://docs.nvidia.com/networking/software/spectrumx-solution-stack/index.html" text="NVIDIA Spectrum-X Validated Solution Stack">}}.
{{%/notice%}}

### New Features and Enhancements
- Support for Debian 13.
- {{<link url="Bidirectional-Forwarding-Detection-BFD/#interface-bfd" text="Interface BFD">}} (Beta)
- {{<link url="Quality-of-Service/#multiple-lossless-priority-groups" text="Multiple lossless priority groups">}}
- {{<link url="BMC/#switch-and-bmc-network-connection" text="Updated link-local addresses for the switch and BMC connection">}}
- {{<link url="Multi-ASIC-Switches" text="Multi-ASIC target and interface names">}}
- {{<link url="Upgrading-Cumulus-Linux/#full-resource-mode-issu" text="Full Resource Mode ISSU">}}
- {{<link url="Bonding-Link-Aggregation/#lacp-independent-control" text="LACP independent control on bond members">}}
- {{<link url="Equal-Cost-Multipath-Load-Sharing/#lag-hash-randomizer" text="LAG hash randomizer disabled by default on Spectrum-6 and later">}}
- {{<link url="Equal-Cost-Multipath-Load-Sharing/#adaptive-routing-classification-by-dscp" text="Adaptive routing classification by DSCP">}}
- {{<link url="Equal-Cost-Multipath-Load-Sharing/#adaptive-routing-eligibility-counters" text="Adaptive routing eligibility counters">}}
- {{<link url="Quality-of-Service/#pfc-receive-only" text="PFC receive only profile without a lossless pool">}}
- {{<link url="Quality-of-Service/#pfc-watchdog" text="PFC watchdog last detection and recovery times and head-of-queue discard counters">}}
- {{<link url="Installing-a-New-Cumulus-Linux-Image-with-ONIE/#read-only-image-and-layered-root-filesystem" text="New installer with a read-only image and layered root filesystem">}}
- {{<link url="Monitoring-Interfaces-and-Transceivers-with-NVUE/#manage-laser-source-firmware" text="Laser source (ELS) firmware install on CPO switches">}}
- {{<link url="DHCP-Relays/#dhcpv6-relay-options-18-37-and-79" text="DHCPv6 relay options 18 (Interface-ID), 37 (Remote-ID), and 79 (Client Link-Layer Address)">}} (Beta)
- {{<link url="TACACS/#configure-tacacs-servers-in-different-vrfs" text="TACACS+ servers in different VRFs, with a VRF and source IP address for each server">}}
- {{<link url="TACACS/#local-fallback-authentication" text="TACACS+ reject stops authentication with no fallback to RADIUS, LDAP, or local">}}
- {{<link url="Equal-Cost-Multipath-Load-Sharing/#ecmp-group-segregation" text="Adaptive routing ECMP group segregation on Spectrum-6">}}
- {{<link url="Role-Based-Access-Control/#how-nvue-matches-command-paths" text="Updates to how Role-Based Access Control handles command paths">}}
- NVUE
  - {{<link url="Monitoring-Interfaces-and-Transceivers-with-NVUE/#amber-phy-health-management" text="PHY link recovery counters">}} 
  - {{<link url="NVUE-CLI/#routing-show-command-output-layout" text="Compact, grep-friendly text output for BGP, EVPN, RIB, and nexthop nv show commands">}}
  - {{<link url="NVUE-API/#tls-profiles" text="TLS profiles for the NVUE REST API, with post-quantum (ML-KEM and ML-DSA) key exchange and authentication">}}
- Telemetry
  - {{<link url="Open-Telemetry-Export/#open-telemetry-on-spectrum-1-switches" text="Open telemetry export and gNMI streaming on Spectrum-1 switches">}} (Beta)
  - {{<link url="New-and-Updated-Telemetry-Metrics" text="PHY link recovery metrics (OTEL and gNMI">}}
  - {{<link url="New-and-Updated-Telemetry-Metrics" text="PFC watchdog metrics (OTEL and gNMI)">}}
  - {{<link url="New-and-Updated-Telemetry-Metrics" text="Adaptive routing eligibility counter metrics (OTEL and gNMI)">}}

## Release Considerations

Before you upgrade to Cumulus Linux 5.20, review the following considerations.

### Upgrade Requirements

You can use {{<link url="Upgrading-Cumulus-Linux/#optimized-image-upgrade" text="optimized image upgrade">}} to upgrade the switch to Cumulus Linux 5.20 from the following releases.
- 5.17.0, 5.18.0, 5.18.1, 5.18.2, 5.18.3, and 5.19 (with ISSU warm boot)

{{%notice infonopad%}}
- For the SN6600-LD switch, you can upgrade to Cumulus Linux 5.20 only from Cumulus Linux 5.18.3 or later. 
- ISSU is not supported on the SN6600-LD switch.
{{%/notice%}}

To upgrade to Cumulus Linux 5.20 from a release that does not support optimized image upgrade, you can install an image with {{<link url="Upgrading-Cumulus-Linux/#onie-image-upgrade" text="ONIE">}}.

For a list of the earliest Cumulus Linux releases supported for each switch model, refer to [this knowledge base article]({{<ref "/knowledge-base/Support/Support-Offerings/Minimum-Cumulus-Linux-Release-for-Each-Switch-Model" >}}).

{{%notice infonopad%}}
NVIDIA is discontinuing package upgrade (apt upgrade) in Cumulus Linux 5.20 due to very low adoption, reliability risks, and misalignment with industry best practices.

If you currently use `apt-get upgrade`, `apt-get dist-upgrade`, or apt-based automation in your upgrade runbooks and CI/CD pipelines, migrate to the following upgrade methods before you upgrade to Cumulus Linux 5.20.0:
- Optimized image upgrade (cl-img-install and ISSU) for production.
- ONIE install for initial deployment.
- Patching for targeted fixes.
{{%/notice%}}
<!--
### New Installer and Disk Layout

Cumulus Linux 5.20 uses a new installer and disk layout. There is no in-place upgrade path from Cumulus Linux 5.19 or earlier; use an {{<link url="Upgrading-Cumulus-Linux/#onie-image-upgrade" text="ONIE install">}} (`onie-install -a -i <image> -t <startup.yaml>`) to upgrade. Until A/B upgrade is available on the new layout, every version change on a 5.20 switch is an ONIE install. The first boot after an install updates the ASIC firmware, and the management interface and SSH are not available until the update completes. Refer to {{<link url="Installing-a-New-Cumulus-Linux-Image-with-ONIE/#read-only-image-and-layered-root-filesystem" text="Read-Only Image and Layered Root Filesystem">}}.
-->
### Spectrum-6 BMC Requirements

{{%notice warning%}}
For a Spectrum-6 switch, you must upgrade BMC before you upgrade Cumulus Linux. Before you upgrade to Cumulus Linux 5.20.0, you must upgrade the BMC firmware to version 88.0070.1910 and the ERoT firmware to version 02.00.0048.0000_n05. The ERoT firmware upgrade requires a power cycle of the switch to activate. For information about upgrading BMC, refer to {{<link url="BMC" text="BMC">}}.
{{%/notice%}}

### Firmware and Related Component Upgrades

<!-- REVIEW: Drafted from the email "Upgrade Documentation for NOS and Related Components" (J. Shah, 2026-12-14), which asks for each component: why the upgrade is needed and what changes, whether it is mandatory, whether it upgrades with the NOS or separately and in what order, the effect on the switch and on ISSU (automatic reboot or manual power cycle), where to download it, and whether the list is complete (for example ONIE). I filled the cells that the 5.20 docs support (BMC page, Upgrade Requirements, Packages page, ONIE install page). Every cell that says "To be confirmed" needs an answer from the BIOS, CPLD, SSD, ONIE, and ASIC firmware owners; I did not find versions, order, or reboot behavior for them in the docs or specs I have. The "why" and "what changed" columns are not filled for any component; the email asks for them and they need release-note-level input from each owner. Delete this comment before publishing. -->

The following table shows which components Cumulus Linux upgrades with the operating system, which components you upgrade separately, the order of the upgrade, and the effect on the switch. For the versions of the packages in the Cumulus Linux image, refer to {{<link title="Cumulus Linux 5.20 Packages" text="Cumulus Linux 5.20 Packages">}}.

| Component | Version in 5.20.0 | Upgraded with Cumulus Linux? | Upgrade requirement and order | Effect on the switch and ISSU | Where to get it |
| --------- | ----------------- | ---------------------------- | ----------------------------- | ----------------------------- | --------------- |
| Cumulus Linux image (SDK, MFT, hardware management, NVUE, kernel, FRR, telemetry) | Refer to {{<link title="Cumulus Linux 5.20 Packages" text="Cumulus Linux 5.20 Packages">}} | Yes | Upgrade with {{<link url="Upgrading-Cumulus-Linux/#optimized-image-upgrade" text="optimized image upgrade">}} or {{<link url="Upgrading-Cumulus-Linux/#onie-image-upgrade" text="ONIE">}}. For the releases from which you can upgrade, refer to Upgrade Requirements above. | ISSU (warm boot) is supported from the releases listed in Upgrade Requirements, except on the SN6600-LD switch. | {{<exlink url="https://enterprise-support.nvidia.com/s/downloads" text="NVIDIA Enterprise Support Portal">}} |
| ASIC firmware | To be confirmed | Yes. On a Spectrum-6 switch, automatic update is on by default; refer to {{<link url="BMC/#configure-automatic-firmware-updates" text="Configure Automatic Firmware Updates">}}. | No separate step. The first boot after an ONIE install updates the ASIC firmware unconditionally. | The management interface and SSH are not available until the first boot update completes. To be confirmed: effect on ISSU. | Included in the Cumulus Linux image |
| BMC (Spectrum-6 switch) | 88.0070.1910 | No. Separate firmware package. | Required before you upgrade to Cumulus Linux 5.20.0. Upgrade BMC first, then ERoT activation, then Cumulus Linux. Refer to {{<link url="BMC/#upgrade-bmc-and-cumulus-linux" text="Upgrade BMC and Cumulus Linux">}}. | The install resets the BMC to activate the firmware. The install does not reset the host or Cumulus Linux. | {{<exlink url="https://enterprise-support.nvidia.com/s/downloads" text="NVIDIA Enterprise Support Portal">}}; install with NVUE as described in {{<link url="BMC/#install-bmc" text="Install BMC">}} |
| ERoT (Spectrum-6 switch) | 02.00.0048.0000_n05 | No. Same package as BMC. | Required before you upgrade to Cumulus Linux 5.20.0. Install with the BMC package, then power cycle the switch. | Requires a manual power cycle to activate; the whole switch, including the host, is unreachable for about 4 minutes. | Same package as BMC |
| BIOS | To be confirmed | To be confirmed | To be confirmed | To be confirmed | To be confirmed |
| CPLD (CPLD1 through CPLD4) | To be confirmed | To be confirmed | To be confirmed | To be confirmed | To be confirmed |
| SSD firmware | To be confirmed | To be confirmed | To be confirmed | To be confirmed | To be confirmed |
| ONIE | To be confirmed | To be confirmed | To be confirmed | To be confirmed | To be confirmed |

To show the firmware versions on the switch, run the `nv show platform firmware` command.

### Linux Configuration Files Overwritten

If you use Linux commands to configure the switch, read the following information before you upgrade to Cumulus Linux 5.20.

NVUE includes a default `startup.yaml` file. In addition, NVUE enables configuration auto save by default. As a result, NVUE overwrites any manual changes to Linux configuration files on the switch when the switch reboots after upgrade, or you change the `cumulus` user account password with the Linux `passwd` command.

{{%notice note%}}
These issues occur only if you use Linux commands to configure the switch. If you use NVUE commands to configure the switch, these issues do not occur.
{{%/notice%}}

To prevent Cumulus Linux from overwriting manual changes to the Linux configuration files when the switch reboots or when changing the `cumulus` user account password with the `passwd` command, follow the steps below **before** you upgrade to 5.20 or after a new binary image installation:

1.  Disable NVUE auto save:

   ```
   cumulus@switch:~$ nv set system config auto-save state disabled
   cumulus@switch:~$ nv config apply
   cumulus@switch:~$ nv config save
   ```

2. Delete the `/etc/nvue.d/startup.yaml` file:

   ```
   cumulus@switch:~$ sudo rm -rf /etc/nvue.d/startup.yaml
   ```

3. Add the `PASSWORD_NVUE_SYNC=no` line to the `/etc/default/nvued` file:
   ```
   cumulus@switch:~$ sudo nano /etc/default/nvued
   PASSWORD_NVUE_SYNC=no
   ```

### DHCP Lease with the host-name Option

When a Cumulus Linux switch with NVUE enabled receives a DHCP lease containing the host-name option, it ignores the received hostname and does not apply it. For details, see this [knowledge base article]({{<ref "/knowledge-base/Configuration-and-Usage/Administration/Hostname-Option-Received-From-DHCP-Ignored" >}}).

### IPv6 Static Routes with a Link-Local Next Hop

In Cumulus Linux 5.20 and later, an IPv6 static route with a link-local (fe80::/10) next hop must specify an interface, in both NVUE and FRR. In earlier releases, such a route without an interface can install through an arbitrary interface and drop traffic.

When you upgrade to Cumulus Linux 5.20, NVUE removes link-local next hops that do not specify an interface, and also removes any route that has no next hop left. To keep these routes, add the interface to the next hop before you upgrade, or add the routes again with an interface after the upgrade. For more information, refer to {{<link url="Static-Routing/#ipv6-static-routes-with-a-link-local-next-hop" text="Static Routing">}}.

### NVUE Commands After Upgrade

After you upgrade to Cumulus Linux, running NVUE configuration commands might override configuration for features that are now configurable with NVUE and removes configuration you added manually to files or with automation tools like Ansible, Chef, or Puppet. To keep your configuration, you can do one of the following:
- Update your automation tools to use NVUE.
- {{<link url="NVUE-CLI/#configure-nvue-to-ignore-linux-files" text="Configure NVUE to ignore certain underlying Linux files">}} when applying configuration changes.
- Use Linux and FRR (vtysh) commands instead of NVUE for **all** switch configuration.

### NVUE Show Output for Routing Commands

In Cumulus Linux 5.20, the default text output of many `nv show` routing commands (BGP, EVPN, RIB, and nexthop) has a new layout. The data, the JSON and YAML output, and the REST API are unchanged. If you have scripts that parse the text output of these commands, update them or use the `-o json` option. Refer to {{<link url="NVUE-CLI/#routing-show-command-output-layout" text="Routing Show Command Output Layout">}}.

### gNMI Interface Discard Counters

In Cumulus Linux 5.20, the gNMI `in-discards` and `out-discards` interface counter paths report the total of all discard reasons, the same values as the NVUE `in-drops` and `out-drops` fields. The values are higher than in Cumulus Linux 5.19, so alerts that you based on these paths can trigger more often. Refer to {{<link url="gNMI-Streaming/#interface-discard-counters" text="Interface Discard Counters">}}.

### TACACS+ Authentication After a Reject

In Cumulus Linux 5.20, when a reachable TACACS+ server rejects a user, authentication stops. In earlier releases, for many authentication orders that contain `tacacs`, the switch continued to the methods after `tacacs` and accepted a local, RADIUS, or LDAP password after a reject. After you upgrade, a user that TACACS+ rejects can no longer log in with a password from a method that follows `tacacs` in the authentication order. The switch accepts a local password after a reject only if `local` is before `tacacs` in the authentication order. NVUE regenerates the authentication stack the first time you apply the configuration after the upgrade; you do not need to change the configuration. For more information, refer to {{<link url="TACACS/#local-fallback-authentication" text="Local Fallback Authentication">}}.

If you configure the authentication order incorrectly and no password login works, you can still log in with an SSH public key, from a root shell that is already open, or from rescue mode, which you select from the boot menu on the console. NVIDIA recommends that you add an SSH public key for at least one administrative account before you change the authentication order.

### NVUE REST API TLS Settings

Cumulus Linux 5.20 adds control over the TLS settings of the NVUE REST API with TLS profiles. It does not add post-quantum key exchange to the REST API. A REST API with no TLS profile selected already negotiates the `X25519MLKEM768` hybrid group with PQC-capable TLS 1.3 clients, and the TLS behavior is the same as in Cumulus Linux 5.19 until you select a TLS profile. After you upgrade, the `hybrid`, `pure-pqc`, and `cnsa2.0` built-in profiles are present and no profile is selected for the REST API. Refer to {{<link url="NVUE-API/#tls-profiles" text="TLS Profiles">}}.

### Link Tracking Customized Files

During optimized image upgrade to Cumulus Linux 5.20, the upgrade process does not carry forward customized `/etc/ifplugd/action.d/ifupdown` and `/etc/default/ifplugd` files by default. The switch uses the default configurations from the new image instead.

To preserve customizations, add a carry-forward entry for each required file in a configuration file under `/etc/cumulus/upgrade-carry-forward.d/` on the partition from which you are upgrading. For example:

```
cumulus@switch:~$ sudo nano /etc/cumulus/upgrade-carry-forward.d/custom.conf
# Customized Files
carry-forward /etc/ifplugd/ifplugd.action
carry-forward /etc/default/ifplugd
```

Refer to {{<link url="Upgrading-Cumulus-Linux/#carry-forward-additional-files" text="Carry Forward Additional Files">}}.

### Cumulus VX

NVIDIA no longer releases Cumulus VX as a standalone image. To simulate a Cumulus Linux switch, use {{<exlink url="https://docs.nvidia.com/networking-ethernet-software/nvidia-air/" text="NVIDIA DSX Air">}}.
