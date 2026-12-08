---
title: NVUE CLI
author: NVIDIA
weight: 119
toc: 3
---
The NVUE CLI has a flat structure instead of a modal structure. Therefore, you can run all commands from the primary prompt instead of only in a specific mode.

{{%notice warning%}}
You can choose to configure Cumulus Linux either with NVUE commands **or** Linux commands (with vtysh or by manually editing configuration files). Do **not** run both NVUE configuration commands (such as `nv set`, `nv unset`, `nv action`, and `nv config`) and Linux commands to configure the switch. NVUE commands replace the configuration in files such as `/etc/network/interfaces` and `/etc/frr/frr.conf`, and remove any configuration you add manually or with automation tools like Ansible, Chef, or Puppet.

This also applies to operational actions that affect network behavior, such as bringing an interface up or down. Use the equivalent NVUE command (for example, `nv set interface <interface-id> link state up` or `down`) instead of Linux commands such as `ifup`, `ifdown`, or `ip link set`. NVUE does not track changes you make with Linux commands, so using them for actions that affect network behavior can cause NVUE's view of the switch to diverge from its actual state and lead to unexpected behavior.

If you choose to configure Cumulus Linux with NVUE, you can configure features that do not yet support the NVUE object model by creating snippets. See {{<link url="NVUE-Snippets" text="NVUE Snippets">}}.
{{%/notice%}}

## Command Syntax

NVUE commands all begin with `nv` and fall into one of four syntax categories:
- Configuration (`nv set` and ` nv unset`)
- Monitoring (`nv show`)
- Configuration management (`nv config`)
- Action commands (`nv action`)

## Command Completion
<!-- vale off -->
As you enter commands, you can get help with the valid keywords or options using the tab key. For example, using tab completion with `nv set` displays the possible options for the command and returns you to the command prompt to complete the command.
<!-- vale on -->
```
cumulus@switch:~$ nv set <<press tab>>
acl          interface    nve          router       vrf          
bridge       maintenance  platform     service      
evpn         mlag         qos          system
cumulus@switch:~$ nv set
```

## Command Question Mark

You can type a question mark (`?`) after a command to display required information quickly and concisely. When you type `?`, NVUE specifies the value type, range, and options with a brief description of each; for example:

```
cumulus@switch:~$ nv set interface swp1 link state ?               
    down                   The interface is not ready
    up                     The interface is ready
cumulus@switch:~$ nv set interface swp1 link mtu ?
    <arg>                  Interface MTU (default:9216 | integer:552 - 9216)
cumulus@switch:~$ nv set interface swp1 link speed ?
    <arg>                  Link speed (default:auto | enum:auto, 10M, 100M, 1G, 10G, 25G,
                           40G, 50G, 100G, 200G, 400G, 800G)
```

NVUE also indicates if you need to provide specific values for the command:

```
cumulus@switch:~$ nv set interface swp1 bridge domain ?
    <domain-id>            Domain (bridge-name)
```

## Command Abbreviation

NVUE supports command abbreviation, where you can type a certain number of characters instead of a whole command to speed up CLI interaction. For example, instead of typing `nv show interface`, you can type `nv sh int`.

If the command you type is ambiguous, NVUE shows the reason for the ambiguity so that you can correct the shortcut. For example:

```
cumulus@switch:~$ nv s i 
Error: Ambiguous Command:
  set interface
  show interface 
```

## Command Help
<!-- vale off -->
As you enter commands, you can get help with command syntax by entering `-h` or `--help` at various points within a command entry. For example, to examine the options available for `nv set interface`, enter `nv set interface -h` or `nv set interface --help`.
<!-- vale on -->
```
cumulus@switch:~$ nv set interface -h
usage: 
  nv [options] set interface <interface-id>

Description:
  interface       Update all interfaces. Provide single interface or multiple interfaces using ranging (e.g. swp1-2,5-6 -> swp1,swp2,swp5,swp6).

Identifiers:
  <interface-id>  Interface (interface-name)

General Options:
  -h, --help      Show help.
```

## Command List

You can list all the NVUE commands by running `nv list-commands`. See {{<link url="#list-all-nvue-commands" text="List All NVUE Commands">}} below.

## Command History
<!-- vale off -->
At the command prompt, press the Up Arrow and Down Arrow keys to move back and forth through the list of commands you entered previously. When you find the command you want to use, you can run the command by pressing Enter. You can also modify the command before you run it.
<!-- vale on -->

## Command Categories

The NVUE CLI has a flat structure; however, the commands are in four functional categories:

- {{<link url="#configuration-commands" text="Configuration">}}
- {{<link url="#monitoring-commands" text="Monitoring">}}
- {{<link url="#configuration-management-commands" text="Configuration Management">}}
- {{<link url="#action-commands" text="Action">}}

### Configuration Commands

The NVUE configuration commands modify switch configuration. You can set and unset configuration options.

{{%notice note%}}
During long background operations such factory reset, system reset, image upgrade, or profile changes, NVUE does not allow you to make configuration changes with the configuration commands; you can use only use the {{<link url="#monitoring-commands" text="monitoring commands">}}.
{{%/notice%}}

The `nv set` and `nv unset` commands are in the following categories. Each command group includes subcommands. Use command completion (press the tab key) to list the subcommands.

| <div style="width:300px">Command Group | Description |
| ------- | ----------- |
| `nv set acl`<br>`nv unset acl` | Configures {{<link url="Access-Control-Lists" text="Access Control Lists">}}.|
| `nv set bridge`<br>`nv unset bridge` | Configures a {{<link url="Ethernet-Bridging-VLANs" text="bridge">}}. This is where you configure bridge attributes, such as the bridge type (VLAN-aware), the STP state and priority, and VLANs. |
| `nv set evpn`<br>`nv unset evpn` | Configures {{<link url="Basic-Configuration" text="EVPN">}}. This is where you enable and disable the EVPN control plane, and set EVPN route advertise, multihoming, and duplicate address detection options. |
| `nv set interface <interface-id>`<br>`nv unset interface <interface-id>` | Configures the {{<link url="Interface-Configuration-and-Management" text="switch interfaces">}}. Use this command to configure bond and bridge interfaces, interface IP addresses and descriptions, VLAN IDs, and {{<link url="Switch-Port-Attributes" text="links (MTU, FEC, speed, duplex, and so on)">}}.|
| `nv set maintenance`<br>`nv unset maintenance`| Configures maintenance mode so you can take a switch out of production to perform updates or troubleshoot issues.|
| `nv set mlag`<br>`nv unset mlag` | Configures {{<link url="Multi-Chassis-Link-Aggregation-MLAG" text="MLAG">}}. This is where you configure the backup IP address or interface, MLAG system MAC address, peer IP address, MLAG priority, and the delay before bonds come up. |
| `nv set nve`<br>`nv unset nve` | Configures {{<link url="Network-Virtualization" text="network virtualization (VXLAN) settings">}}. This is where you control dynamic MAC learning over VXLAN tunnels, enable and disable ARP and ND suppression, and configure how Cumulus Linux handles BUM traffic in the overlay.|
| `nv set platform`<br>`nv unset platform`|  Configures {{<link url="Pulse-Per-Second-PPS" text="Pulse per Second">}}; the simplest form of synchronization for the physical hardware clock.|
| `nv set qos`<br>`nv unset qos` | Configures {{<link title="RDMA over Converged Ethernet - RoCE" text="QoS RoCE">}}. |
| `nv set router`<br>`nv unset router` | Configures {{<link url="Route-Filtering-and-Redistribution" text="router policies">}} (prefix list rules and route maps), sets {{<link url="Basic-BGP-Configuration" text="global BGP options">}} (enable and disable, ASN and router ID, BGP graceful restart and shutdown), {{<link url="Open-Shortest-Path-First-v2-OSPFv2" text="global OSPF options">}} (enable and disable, router ID, and OSPF timers) {{<link url="Protocol-Independent-Multicast-PIM" text="PIM">}}, {{<link url="IGMP-and-MLD-Snooping" text="IGMP">}}, {{<link url="Policy-based-Routing" text="PBR">}}, {{<link url="Virtual-Router-Redundancy-VRR" text="VRR">}}, and {{<link url="Virtual-Router-Redundancy-Protocol-VRRP" text="VRRP">}}. |
| `nv set service`<br>`nv unset service` | Configures {{<link url="DHCP-Relays" text="DHCP relays">}}, {{<link url="DHCP-Servers" text="DHCP servers">}}, and {{<link url="Precision-Time-Protocol-PTP" text="PTP">}}. |
| `nv set system`<br>`nv unset system` | Configures system settings, such as the {{<link title="Quick Start Guide/#configure-the-hostname" text="hostname of the switch">}}, pre and post login messages, {{<link title="Setting the Date and Time/#set-the-time-zone" text="time zone ">}}, {{<link url="Link-Layer-Discovery-Protocol" text="LLDP">}}, {{<link url="Network-Time-Protocol-NTP" text="NTP">}}, and global system settings, such as the anycast ID, the system MAC address, and the anycast MAC address. This is also where you configure {{<link url="gNMI-Streaming" text="gNMI streaming">}}, {{<link url="Open-Telemetry-Export" text="Open telemetry export">}}, {{<link url="SPAN-and-ERSPAN" text="SPAN and ERSPAN sessions">}}, {{<link url="Configure-SNMP" text="SNMP">}}, {{<link url="Log-Files-with-NVUE" text="syslog">}}, and set how configuration apply operations work (which files to ignore and which files to overwrite; see {{<link title="#configure-nvue-to-ignore-linux-files" text="Configure NVUE to Ignore Linux Files">}}).|
| `nv set vrf  <vrf-id>`<br>`nv unset vrf <vrf-id>` | Configures {{<link url="VRFs" text="VRFs">}}. This is where you configure VRF-level configuration for PTP, BGP, OSPF, and EVPN. |

### Monitoring Commands

The NVUE monitoring commands show various parts of the network configuration. For example, you can show the complete network configuration or only interface configuration. The monitoring commands are in the following categories. Each command group includes subcommands. Use command completion (press the tab key) to list the subcommands.

| <div style="width:300px">Command Group | Description |
| ------- | ----------- |
| `nv show acl` | Shows {{<link url="Access-Control-Lists" text="Access Control List">}} configuration. |
| `nv show action`| Shows information about the action jobs.|
| `nv show bridge` | Shows {{<link url="VLAN-aware-Bridge-Mode/#troubleshooting" text="bridge">}} configuration.|
| `nv show evpn` |Shows {{<link url="EVPN-Enhancements/#show-current-evpn-configuration" text="EVPN">}} configuration. |
| `nv show interface` | Shows {{<link url="Interface-Configuration-and-Management/#show-interface-information" text="interface">}} configuration and counters. |
| `nv show maintenance`| Shows the current maintenance configuration on the switch for all protocols and all interfaces. |
| `nv show mlag` | Shows {{<link url="Multi-Chassis-Link-Aggregation-MLAG/#troubleshooting" text="MLAG">}} configuration. |
| `nv show nve` | Shows {{<link url="Network-Virtualization" text="network virtualization (VXLAN)">}} configuration, such as VXLAN-specific MLAG configuration and VXLAN flooding.|
| `nv show platform` | Shows {{<link url="Monitoring-Best-Practices/#hardware" text="platform configuration">}}, such as environment, transceiver, and firmware components. |
| `nv show qos` | Shows {{<link title="RDMA over Converged Ethernet - RoCE/#verify-roce-configuration" text="QoS RoCE">}} configuration.|
| `nv show router` | Shows router configuration, such as router policies, global BGP and OSPF configuration, PBR, PIM, IGMP, VRR, and VRRP configuration. |
| `nv show service` | Shows {{<link url="DHCP-Relays/#show-dhcp-relay-information" text="DHCP-Relays">}}, {{<link url="DHCP-Servers/#troubleshooting" text="DHCP server">}} configuration, and {{<link url="Precision-Time-Protocol-PTP/#troubleshooting" text="PTP">}}. |
| `nv show system` | Shows all system settings. |
| `nv show vrf` | Shows {{<link url="VRFs" text="VRFs">}} configuration.|

The following example shows the `nv show router` commands after pressing the tab key, then shows the output of the `nv show router bgp` command.

```
cumulus@leaf01:mgmt:~$ nv show router <<tab>>
adaptive-routing  igmp              pim               vrrp
bfd               nexthop           policy            
bgp               ospf              segment-routing   
graceful-restart  pbr               vrr               

cumulus@leaf01:mgmt:~$ nv show router bgp
                                operational  applied    
------------------------------  -----------  -----------
state                           enabled      enabled    
autonomous-system               65101        65101      
router-id                       10.10.10.1   10.10.10.1 
policy-update-timer             5            5          
graceful-shutdown               disabled     disabled   
wait-for-install                disabled     disabled   
graceful-restart                                        
  mode                          helper-only  helper-only
  restart-time                  120          120        
  path-selection-deferral-time  120          120        
  stale-routes-time             360          360        
convergence-wait                                        
  time                          0            0          
  establish-wait-time           0            0          
queue-limit                                             
  input                         10000        10000      
  output                        10000        10000      
```

{{%notice note%}}
If there are no pending or applied configuration changes, the `nv show` command only shows the running configuration (under operational).
{{%/notice%}}

Additional options are available for certain `nv show` commands. For example, you can choose the configuration you want to show (pending, applied, startup, or operational). You can also turn on colored output, and paginate specific output.

| <div style="width:200px">Option | Description |
| ------ | ----------- |
| `--applied`| Shows configuration applied with the `nv config apply` command. For example, `nv show --applied`. |
| `--brief-help` | Shows help about the `nv show` command. For example, `nv show interface swp1 --brief-help`|
| `--color`  | Turns colored output on or off. For example, `nv show interface swp1 --color on`|
| `--filter` | Filters show command output on column data. For example, the `nv show interface --filter mtu=1500` shows only the interfaces with MTU set to 1500. For more information, see {{<link url="#filter-nv-show-command-output" text="Filter nv show Command Output">}} below.|
| `--hostname`| Shows system configuration for the switch with the specified hostname. For example, `nv show --hostname leaf01`.|
| `--operational` | Shows the running configuration (the actual system state). For example, `nv show interface swp1 --operational` shows the running configuration for swp1. The running and applied configuration should be the same. If different, inspect the logs. |
| `--output` | Shows command output in table (`auto`), `json`, `yaml`, or `native` format. Use `native` format for {{<link url="FRRouting/#nvue-show-commands-and-vtysh-output" text="certain routing">}} `nv show` commands to see the output that vtysh provides. For example:<br>`nv show interface bond1 --output auto`<br>`nv show interface bond1 --output json`<br>`nv show interface bond1 --output yaml`<br>`nv show evpn multihoming esi --output native`<br>{{%notice note%}}The `--output json` option matches the output in `--rev=operational` and omits unset fields that are shown in the default `nv show` command output.{{%/notice%}}|
| `--paginate`      | Paginates the output. For example, `nv show interface bond1 --paginate on`. |
| `--pending`       | Shows the last applied configuration and any pending set or unset configuration that you have not yet applied. For example, `nv show interface bond1 --pending`.|
| `--rev <revision>`| Shows a detached pending configuration. See the `nv config detach` configuration management command below. For example, `nv show --rev 1`. You can also show only applied or only operational information in the `nv show` output. For example, to show only the applied settings for swp1 configuration, run the `nv show interface swp1 --rev=applied` command. To show only the operational settings for swp1 configuration, run the `nv show interface swp1 --rev=operational` command. |
| `--startup`  | Shows configuration saved with the `nv config apply` command. This is the configuration after the switch boots. For example: `nv show interface --startup`.|
| `--tab`| Show information in tab format. For example, `nv show interface swp1 --tab`.|
| `--view` | Shows different views. A view is a subset of information provided by certain `nv show` commands. To see the views available for an `nv show` command, run the command with `--view` and press TAB (for example `nv show interface --view`).|

The following example shows *pending* BGP graceful restart configuration:

```
cumulus@switch:~$ nv show router bgp graceful-restart --pending
                              Rev ID: 8                  
----------------------------  -----------------  
mode                          helper-only        
path-selection-deferral-time  360              
restart-time                  120              
stale-routes-time             360              
```

The following example shows the views available for the `nv show interface` command:

```
cumulus@switch:~$ nv show interface --view <<TAB>>
acl-statistics            neighbor
bond-members              neighbor-detail
bonds                     physical
brief                     port-security
carrier-stats             qos-congestion-control
counters                  qos-profile
description               qos-roce-counters
detail                    qos-roce-status
dot1x-counters            qos-roce-status-pool-map
dot1x-ipv6-summary        rates
dot1x-summary             small
down                      status
lldp                      svi
lldp-detail               synce-counters
mac                       up
mlag-cc                   vrf
```

### Configuration Management Commands

The NVUE configuration management commands manage and apply configurations.

| <div style="width:450px">Command | Description |
| ------- | ----------- |
| `nv config apply` | Saves the pending configuration (`nv config apply`) or a specific revision (`nv config apply 2`) to the startup configuration automatically (when auto save is `on`, which is the default setting). To see the list of revisions you can apply, run `nv config apply <<Tab>>`. <br>You can also use these prompt options:<ul><li>`--assume-yes` to automatically reply `yes` to all prompts.</li><li>`--assume-no` to automatically reply `no` to all prompts.</li></ul>You can also use these apply options:<br>`--confirm` applies the configuration change but you must confirm the applied configuration. If you do not confirm within ten minutes, the configuration rolls back automatically. You can change the default time with the apply `--confirm <time>` command. For example, `nv config apply --confirm 60m` requires you to confirm within one hour.<br>`--confirm-status` shows the amount of time left before the automatic rollback.</br>|
| `nv config attach`|  Attaches configuration to a revision. |
| `nv config delete` |  Deletes a configuration revision. |
| `nv config detach` | Detaches the configuration from the current pending configuration and uses an integer to identify it; for example, `4`. To list all the current detached pending configurations, run `nv config diff <<press tab>`.|
| `nv config diff <revision> <revision>` | {{<link url="NVUE-CLI/#view-differences-between-configurations" text="Shows differences between configurations">}}, such as the pending configuration and the applied configuration, or the detached configuration and the pending configuration.<br>Certain configurations, such as interfaces, bonds, VLANs, and transceivers, use a range. By default, the `nv config diff` command displays the range configurations in unexpanded format. To show the range configurations in expanded format (each item shows individually), add the `--expand` option (`nv config diff --expand`).|
| `nv config find <string>`| {{<link url="NVUE-CLI/#search-for-a-specific-configuration" text="Finds a portion of the applied configuration">}} according to the search string you provide. For example to find swp1 in the applied configuration, run `nv config find swp1`.<br>Certain configurations, such as interfaces, bonds, VLANs, and transceivers, use a range. By default, the `nv config find` command displays the range configurations in unexpanded format. To show the range configurations in expanded format (each item shows individually), add the `--expand` option (`nv config find --expand`).|
| `nv config history` | Enables you to keep track of the configuration changes on the switch and shows a table with the configuration revision ID, the date and time of the change, the user account that made the change, and the type of change (such as CLI or REST API). The `nv config history <revision>` command shows the apply history for a specific revision. |
| `nv config patch <nvue-file>` | {{<link url="NVUE-CLI/#replace-and-patch-a-pending-configuration" text="Updates the pending configuration">}} with the specified YAML configuration file or text file of NVUE set and unset commands. |
| `nv config replace <nvue-file>` | {{<link url="NVUE-CLI/#replace-and-patch-a-pending-configuration" text="Replaces the pending configuration">}} with the specified YAML configuration file or text file of NVUE set and unset commands. |
|`nv config revision` | Shows all the configuration revisions on the switch. |
| `nv config save` | {{<link url="NVUE-CLI/#auto-save" text="Overwrites the startup configuration">}} with the applied configuration by writing to the `/etc/nvu.d/startup.yaml` file. The configuration persists after a reboot. Use this command when the auto save option is off.|
| `nv config show` | Shows the {{<link url="NVUE-CLI/#show-switch-configuration" text="currently applied configuration">}} in `yaml` format. This command also shows NVUE version information.<br>Certain configurations, such as interfaces, bonds, VLANs, and transceivers, use a range. By default, the `nv config show` command displays the range configurations in unexpanded format. To show the range configurations in expanded format (each item shows individually), add the `--expand` option (`nv config show --expand`). |
| `nv config show -o commands` | Shows the currently applied configuration commands. |
| `nv config diff -o commands` | Shows differences between two configuration revisions. |
| `nv config translate` | Translates a revision or YAML file configuration. |

You can use the NVUE configuration management commands to back up and restore configuration when you upgrade Cumulus Linux on the switch. Refer to {{<link url="#manual-back-up-and-restore" text="Back Up and Restore Configuration with NVUE">}}.

### Action Commands

The NVUE action commands fetch and install image files, upgrade system packages, run ping and traceroute, disable system maintenance and ZTP scripts, clear counters, rotate log files, and provide system reboot and TACACS user disconnect options.

| <div style="width:400px">Command | Description |
| ------- | ----------- |
| `nv action abort`| Terminates {{<link url="Zero-Touch-Provisioning-ZTP" text="ZTP">}} if it is in the discovery process or is not currently running a script. |
| `nv action boot-next`| Sets the boot partition for {{<link url="Upgrading-Cumulus-Linux/#optimized-image-upgrade" text="optimized (two partition) upgrade">}}.|
| `nv action cancel`| Cancels system telemetry jobs and {{<link url="Upgrading-Cumulus-Linux/#cancel-boot-next" text="cancels a pending boot-next">}} during optimized image upgrade.|
| `nv action change`| Sets the {{<link title="Setting the Date and Time/#set-the-date-and-time" text="software clock date and time">}}. |
| `nv action clear` | Provides commands to clear ACL statistics, {{<link url="EVPN-Enhancements/#clear-duplicate-addresses" text="duplicate addresses">}}, {{<link url="Precision-Time-Protocol-PTP/#clear-ptp-violation-logs" text="PTP violations">}}, {{<link url="Interface-Configuration-and-Management/#clear-the-interface-protodown-state-and-reason" text="interfaces from a protodown state">}}, {{<link url="Monitoring-Interfaces-and-Transceivers-with-NVUE/#clear-interface-counters" text="interface counters">}}, {{<link url="Quality-of-Service/#clear-qos-buffers" text="Qos buffers">}}, {{<link url="Troubleshooting-BGP/#clear-bgp-routes" text="BGP routes">}}, {{<link url="Open-Shortest-Path-First-v2-OSPFv2/#clear-ospf-counters" text="OSPF interface counters">}}, {{<link url="Route-Filtering-and-Redistribution/#clear-matches-against-a-route-map" text="matches against a route map">}}, and remove {{<link url="Multi-Chassis-Link-Aggregation-MLAG/#lacp-partner-mac-address-duplicate-or-mismatch" text="conflicts from protodown MLAG bonds">}}. |
| `nv action deauthenticate`| {{<link url="802.1X-Interfaces/#deauthenticate-an-8021x-supplicant" text="Deauthenticates the 802.1X supplicant">}} on the specified interface. If you do not want to notify the supplicant when deauthenticating, you can add the silent option; for example, `nv action deauthenticate interface swp1 dot1x authorized-sessions 00:55:00:00:00:09 silent`.|
| `nv action delete` | Provides commands to delete {{<link url="Upgrading-Cumulus-Linux/#optimized-image-upgrade" text="binary image files">}}, {{<link url="Log-Files-with-NVUE/#delete-system-log-files" text="log files">}}, {{<link url="Adding-and-Updating-Packages/#manage-repository-keys" text="packages">}}, {{<link url="NVUE-API/#delete-certificates" text="CA and entity certificates">}} and {{<link url="Understanding-the-cl-support-Output-File/#delete-cl-support-files" text="tech support files">}}. |
| `nv action disable`| Provides commands to disable {{<link url="Zero-Touch-Provisioning-ZTP" text="ZTP scripts">}}.|
| `nv action disconnect`|  Provides commands to {{<link url="User-Accounts/#disconnect-user-account-active-terminals" text="disconnect users logged into the switch">}}. |
| `nv action enable`| Provides commands to enable {{<link url="Zero-Touch-Provisioning-ZTP" text="ZTP scripts">}}. |
| `nv action export`| Exports a system configuration file.|
| `nv action fetch`| Fetches {{<link url="Upgrading-Cumulus-Linux/#optimized-image-upgrade" text="binary image files">}}, {{<link url="Adding-and-Updating-Packages/#manage-repository-keys" text="package files">}}, configuration files, and platform firmware. |
| `nv action generate` | Generates {{<link url="Understanding-the-cl-support-Output-File/#manual-cl-support-file-generation" text="cl-support files">}} and {{<link url="NVUE-CLI/#get-the-hash-for-a-file" text="hash files">}}.|
| `nv action import` | Provides commands to import CA and entity certificates, and CRLs. |
| `nv action install` | Installs {{<link url="Upgrading-Cumulus-Linux/#optimized-image-upgrade" text="system image files">}}. |
| `nv action list`| Lists the contents of a directory, including files, subdirectories, and other file system objects. |
| `nv action lookup`| Looks up the {{<link url="Routing-Tables/#look-up-the-route-for-a-destination" text="route in the routing table">}} for a specific destination. |
| `nv action ping` | Provides commands to run {{<link url="Network-Troubleshooting/#ping" text="ping">}}.|
| `nv action reboot` | Reboots the switch in the configured restart mode ({{<link url="System-Power-and-Switch-Reboot/#reboot-commands" text="fast, cold, or warm">}}). You must specify the `no-confirm` option with this command. |
| `nv action release`| Releases the DHCPv4 or DHCP6 client for an interface. |
| `nv action rename` | Provides commands to {{<link url="Upgrading-Cumulus-Linux/#optimized-image-upgrade" text="system image files">}}.|
| `nv action renew` | Renews the current DHCPv4 or DHCP6 lease for an interface.|
| `nv action reset` | Provides commands to {{<link url="Monitoring-Interfaces-and-Transceivers-with-NVUE/#reset-a-transceiver" text="reset transceivers">}} and to reset the switch to {{<link url="Factory-Reset" text="factory defaults">}}.|
| `nv action rotate` | Provides commands to {{<link url="Log-Files-with-NVUE/#rotate-the-system-log-file" text="rotate the system log file">}}.|
| `nv action run` | Provides commands to run {{<link url="Zero-Touch-Provisioning-ZTP" text="ZTP scripts">}}.|
| `nv action schedule` | Configures the schedule for {{<link url="High-Frequency-Telemetry/#configure-the-job-schedule" text="high frequency telemetry data collection">}}.|
| `nv action traceroute` | Provides commands to run {{<link url="Network-Troubleshooting/#traceroute" text="traceroute">}}.|
| `nv action upgrade` | {{<link url="Upgrading-Cumulus-Linux/#package-upgrade" text="Upgrades system packages">}}.|
| `nv action upload` | Uploads {{<link url="Upgrading-Cumulus-Linux/#optimized-image-upgrade" text="system image files">}}, {{<link url="Understanding-the-cl-support-Output-File/#manual-cl-support-file-generation" text="cl-support files">}}, and configuration files to the switch.|

### List All NVUE Commands

To show the full list of NVUE commands, run `nv list-commands`. For example:

```
cumulus@switch:~$ nv list-commands
nv show vrf
nv show vrf evpn
nv show vrf brief
nv show vrf <vrf-id>
nv show vrf <vrf-id> loopback
nv show vrf <vrf-id> loopback ip
nv show vrf <vrf-id> loopback ip address
nv show vrf <vrf-id> loopback ip address <ip-prefix-id>
nv show vrf <vrf-id> evpn
nv show vrf <vrf-id> evpn vni
nv show vrf <vrf-id> evpn bgp-info
nv show vrf <vrf-id> evpn remote-router-mac
nv show vrf <vrf-id> evpn remote-router-mac <mac-address-id>
nv show vrf <vrf-id> evpn nexthop-vtep
nv show vrf <vrf-id> evpn nexthop-vtep <nexthop-vtep-id>
nv show vrf <vrf-id> router
...
```

You can show the list of commands for a command grouping. For example, to show the list of interface commands:

```
cumulus@switch:~$ nv list-commands interface
nv show interface
nv show interface brief
nv show interface counters
nv show interface carrier-stats
nv show interface small
nv show interface lldp-detail
nv show interface lldp
...
```

To view the NVUE command reference for Cumulus Linux, which describes all the NVUE CLI commands and provides examples, go to the {{<exlink url="https://docs.nvidia.com/networking-ethernet-software/nvue-reference/" text="NVUE Command Reference">}}.

## Verify Configuration Before Applying

To verify your configuration before you apply it, run the `nv config verify` command. The command validates configuration without reloading services or modifying the running system state. The command output shows any errors so that you can resolve them before applying the configuration.

You can also verify the configuration of a specific YAML or plain text configuration file, or a specific configuration revision (ID, applied, empty, or startup).

The `nv config verify` command provides a `--verbose` option that shows a list of staged files and scheduled services affected in addition to reporting validation success or failure, and showing warnings and errors.

{{%notice note%}}
NVUE does not reload services during verification; therefore, a successful verification does not guarantee a successful `nv config apply`. The `nv config verify` command confirms syntax, schema, and staging logic, but cannot account for environmental runtime errors.
{{%/notice%}}

To verify the pending configuration, run the `nv config verify` command:

```
cumulus@switch:~$ nv config verify
applied_and_saved [rev_id: 2]
```

To verify the configuration of a file, run the `nv config verify filename <filename>` command.

```
cumulus@switch:~$ nv config verify filename config2.yaml
dry_run_complete [rev_id: 2]
```

To verify the configuration of a revision, run the `nv config verify revision <revision>` command.

```
cumulus@switch:~$ nv config verify revision 2
dry_run_complete [rev_id: 2]
```

To show a list of staged files and scheduled services affected in addition to reporting validation success or failure, and showing warnings and errors, use the `--verbose` option:

```
cumulus@switch:~$ nv config verify revision startup --verbose
```

## NVUE Configuration File

When you save network configuration, NVUE writes the configuration to the `/etc/nvue.d/startup.yaml` file.

You can edit or replace the contents of the `/etc/nvue.d/startup.yaml` file. NVUE applies the configuration in the `/etc/nvue.d/startup.yaml` file during system boot only if the `nvue-startup.service` is running. If this service is not running, the switch reboots with the same configuration that is running before the reboot.

To start `nvue-startup.service`:

```
cumulus@switch:~$ sudo systemctl enable nvue-startup.service
cumulus@switch:~$ sudo systemctl start nvue-startup.service
```

When you apply a configuration with `nv config apply`, NVUE also writes to underlying Linux files such as `/etc/network/interfaces` and `/etc/frr/frr.conf`. You can view these configuration files; however, do *not* manually edit them while using NVUE. If you need to configure certain network settings manually or use automation such as Ansible to configure the switch, see {{<link title="#configure-nvue-to-ignore-linux-files" text="Configure NVUE to Ignore Linux Files">}} below.

{{%notice note%}}
NVUE stores and looks up every IPv6 address in its normalized (canonical) form, so the address that `nv show` returns is not always the address you typed. Refer to {{<link url="/#ipv6-address-normalization" text="IPv6 Address Normalization">}}.
{{%/notice%}}

### Default Startup File

NVUE provides a default `/etc/nvue.d/startup.yaml` file that includes configuration such as the switch hostname, default firewall rules, and `cumulus` user account credentials. The file also enables the NVUE API. This file is the factory configuration file that you can restore at any time.

{{%notice info%}}
- The default startup configuration file sets the default hostname as `cumulus`; therefore, Cumulus Linux does not accept the DHCP `host-name` option. To set a different hostname with NVUE, see {{<link url="Quick-Start-Guide/#configure-the-hostname" text="Configure the Hostname">}}. If you do not manage your switch with NVUE and want to change this behavior with Linux configuration files, see this [knowledge base article]({{<ref "/knowledge-base/Configuration-and-Usage/Administration/Hostname-Option-Received-From-DHCP-Ignored" >}}).
- The default NVUE `startup.yaml` file includes the `cumulus` user account, which is the default account for the system. Modifying the NVUE configuration to not include the `cumulus` user account, replacing the configuration or applying a startup configuration, deletes the `cumulus` account. To merge in configuration changes or to restore a backup `startup.yaml` file, use the `nv config patch` command as described in {{<link url="Upgrading-Cumulus-Linux/#onie-image-upgrade" text="ONIE Image Upgrade">}}.
- You cannot delete a logged in user account.
{{%/notice%}}

### Encrypted Passwords

By default, NVUE encrypts passwords, such as the RADIUS secret, TACACS secret, BGP peer password, OSPF MD5 key, and SNMP strings in the `startup.yaml` file. You can disable password encryption with the `nv set system security encryption db state disabled` command:

```
cumulus@switch:~$ nv set system security encryption db state disabled
cumulus@switch:~$ nv config apply
```

To set password encryption back to the default setting (enabled), run the `nv unset system security encryption db state` command or the `nv set system security encryption db state enabled` command.

To show if password encryption is `on`, run the `nv show system security encryption` command:

```
cumulus@switch:~$ nv show system security encryption
                operational  applied
--------------  -----------  -------
db                                  
  state         enabled      enabled
folder-encrypt                      
  storage       usb          usb 
```

## Configuration Files that NVUE Manages

NVUE manages the following configuration files:

| File  | Description|
| ----- | ---------- |
| `/etc/network/interfaces` | Configures the network interfaces available on your system.|
| `/etc/frr/frr.conf` | Configures FRRouting.|
| `/etc/cumulus/switchd.conf` |  Configures `switchd` options.|
| `/etc/cumulus/switchd.d/ptp.conf` | Configures PTP timestamping.|
| `/etc/frr/daemons` | Configures FRRouting services.|
| `/etc/hosts` | Configures the hostname of the switch. |
| `/etc/default/isc-dhcp-relay-default`| Configures DHCP relay options.|
| `/etc/dhcp/dhcpd.conf`| Configures DHCP server options.|
| `/etc/hostname` | Configures the hostname of the switch. |
| `/etc/cumulus/datapath/qos/qos_features.conf` |Configures QoS settings, such as traffic marking, shaping and flow control.  |
| `/etc/mlx/datapath/qos/qos_infra.conf` |  Configures QoS platform specific configurations, such as buffer allocations and Alpha values.|
| `/etc/cumulus/switchd.d/qos.conf` | Configures QoS settings. |
| `/etc/cumulus/ports.conf` | Configures port breakouts.|
| `etc/ntpsec/ntp.conf` | Configures NTP settings. |
| `/etc/ptp4l.conf` | Configures PTP settings.|
| `/etc/snmp/snmpd.conf`| Configures SNMP settings.|

## Search for a Specific Configuration

To search for a specific portion of the NVUE configuration, run the `nv config find <search string>` command. The search shows all items above and below the search string. For example, to search the entire NVUE object model configuration for any mention of `br_default`:

```
cumulus@switch:~$ nv config find br_default
- set:
    bridge:
      domain:
        br_default:
          untagged: 1
          vlan:
            10,20,30: {}
    interface:
      bond1-3:
        bridge:
          domain:
            br_default: {}
```

Certain configurations, such as interfaces, bonds, VLANs, and transceivers, use a range. By default, the `nv config find` command displays the range configurations in unexpanded format. To show the range configurations in expanded format (each port shows individually), add the `--expand` option:

```
cumulus@switch:~$ nv config find br_default --expand
- set:
    bridge:
      domain:
        br_default:
          untagged: 1
          vlan:
            '10': {}
            '20': {}
            '30': {}
    interface:
      bond1:
        bridge:
          domain:
            br_default: {}
      bond2:
        bridge:
          domain:
            br_default: {}
      bond3:
        bridge:
          domain:
            br_default: {} 
```

## Configure NVUE to Ignore Linux Files

You can configure NVUE to ignore certain underlying Linux files when applying configuration changes. For example, if you push certain configuration to the switch using Ansible and Jinja2 file templates or you want to use custom configuration for a particular service such as PTP, you can ensure that NVUE never writes to those configuration files.

The following example configures NVUE to ignore the Linux `/etc/ptp4l.conf` file when applying configuration changes.

```
cumulus@switch:~$ nv set system config apply ignore /etc/ptp4l.conf
cumulus@switch:~$ nv config apply
```

## Auto Save

By default, when you run the `nv config apply` command to apply a configuration setting, NVUE applies the pending configuration to become the applied configuration and automatically saves the changes to the startup configuration file (`/etc/nvue.d/startup.yaml`).

To disable auto save so that NVUE does not save applied configuration changes, run the `nv set system config auto-save state disabled` command:

```
cumulus@switch:~$ nv set system config auto-save state disabled
cumulus@switch:~$ nv config apply
```

When you disable auto save, you must run the `nv config save` command to save the applied configuration to the startup configuration so that the changes persist after a reboot.

To re-enable auto save, run the `nv set system config auto-save state enabled` command.

## Automatic Configuration Backup and Restore

NVUE provides an automatic configuration backup and restore feature that takes snapshots each time the `nv config apply` command runs successfully. NVUE also takes a snapshot weekly (even if no configuration change occurs) to ensure that at least one valid weekly snapshot is available. You can then restore a snapshot when needed.

The switch stores snapshots as compressed archives in the `/var/lib/config-backup/auto-snapshots/applied` and `/var/lib/config-backup/auto-snapshots/weekly` directories in `config_backup-<YYYY-MM-DD-HH.MM.SS>_<hostname>` format; for example, `/var/lib/config-backup/auto-snapshots/applied/config_backup-2026-07-28-08.55.10_leaf01`. When you reach the maximum storage limit of 512 MB, the switch deletes the oldest snapshots and logs the deleted snapshots.

{{%notice note%}}
- Automatic configuration backup requires {{<link url="/#auto-save" text="NVUE auto save">}}. Make sure that auto save is enabled before enabling automatic configuration backup.
- You can view the snapshot directory only if you have root privileges.
- The snapshots contain potentially sensitive information such as certificates, interface IDs and routing configuration, services and IP addresses.
- If the `nv config apply` command fails verification, exits on warning prompts, or rolls back due to a `--confirm` timeout, the automatic configuration backup does not run.
{{%/notice%}}

### Backup

Automatic configuration backup is disabled by default. To enable automatic configuration backup, run the `nv system config backup state enabled` command. When enabled, NVUE takes a weekly snapshot immediately.

```
cumulus@switch:~$ nv set system config backup state enabled
cumulus@switch:~$ nv config apply
```

To disable automatic configuration backup, run the `nv system config backup state disabled` command.

To show if automatic configuration backup is enabled, run the `nv show system config backup` command:

```
cumulus@switch:~$ nv show system config backup
       operational  applied
-----  -----------  -------
state  enabled      enabled
```

### Restore

{{%notice note%}}
Configuration restore is a BETA feature.
{{%/notice%}}

To restore the switch to the configuration captured in a snapshot, identify the snapshot you want to restore by inspecting the `/var/lib/config-backup/auto-snapshots/applied` and `/var/lib/config-backup/auto-snapshots/weekly` directories, then run the `nv action restore system config backup <snapshot>` command. You must provide the absolute path for the snapshot located in the `applied` or `weekly` directory.

NVUE takes a pre-restore rollback snapshot, restores the files in the snapshot, rebuilds the NVUE state from the restored `startup.yaml` file, and reboots.

```
cumulus@switch:~$ nv action restore system config backup /var/lib/config-backup/auto-snapshots/weekly/20260320-121030
```

To skip the confirmation prompt, add the `force` option:

```
cumulus@switch:~$ nv action restore system config backup /var/lib/config-backup/auto-snapshots/weekly/20260320-121030 force
```

## Show Switch Configuration

You can show all applied switch configuration or specific configuration.

### Show All Configuration

To show the applied configuration on the switch, run the `nv config show` command:

```
cumulus@switch:~$ nv config show
header:
    model: VX
    nvue-api-version: nvue_v1
    rev-id: 1.0
    version: Cumulus Linux 5.7.0
- set:
    bridge:
      domain:
        br_default:
          vlan:
            '10':
              vni:
                '10': {}
            '20':
              vni:
                '20': {}
            '30':
              vni:
                '30': {}
...
```

- To show the configuration on the switch in YAML format and include all default options, run the `nv config show --all` command.
- To show the configuration for a specific revision, run the `nv config show -r <rev-id>` command.

Certain configurations, such as interfaces, bonds, VLANs, and transceivers, use a range. By default, the `nv config show` command displays the range configurations in unexpanded format. To show the range configurations in expanded format (each port shows individually), add the `--expand` option:

```
cumulus@switch:~$ nv config show --expand
- header:
    model: vx
    nvue-api-version: nvue_v1
    rev-id: 1.0
    version: Cumulus Linux 5.20.0
- set:
    bridge:
      domain:
        br_default:
          untagged: 1
          vlan:
            '10': {}
            '20': {}
            '30': {}
    interface:
      bond1:
        bond:
          member:
            swp1: {}
          mlag:
            id: 1
            state: enabled
        bridge:
          domain:
            br_default: {}
        type: bond
      bond2:
        bond:
          member:
            swp2: {}
          mlag:
            id: 2
            state: enabled
        bridge:
          domain:
            br_default: {}
        type: bond
...
```

### Show Specific Configuration

To show a specific piece of configuration on the switch, run the `nv config lookup <search-path>` command. For example, to show BGP configuration under the default VRF, run the `nv config lookup "vrf default router bgp"` command.

The `<search-path>` can be either:
- Separated with spaces and enclosed in quotes (`"vrf default router bgp"`).
- Separated with slashes (`vrf/default/router/bgp`).

The `<search-path>` cannot contain partial completions (for example, `vrf/default/rout/bgp`). You must spell out every keyword in its entirety.

For any path that does not resolve to an actual subtree of the configuration, NVUE shows the error message `Error: The provided search-path is invalid and could not be resolved to a configuration subtree`.

The following examples show configuration for the search path in space-separated format and slash-separated format:

```
cumulus@switch:~$ nv config lookup "vrf default router bgp address-family ipv4-unicast"
- set:
    vrf:
      default:
        router:
          bgp:
            address-family:
              ipv4-unicast:
                network:
                  10.10.10.1/32: {}
                redistribute:
                  connected:
                    state: enabled
                state: enabled
```

```
cumulus@switch:~$ nv config lookup /vrf/default/router/bgp/address-family/ipv4-unicast
- set:
    vrf:
      default:
        router:
          bgp:
            address-family:
              ipv4-unicast:
                network:
                  10.10.10.1/32: {}
                redistribute:
                  connected:
                    state: enabled
                state: enabled
```

## Add Configuration Apply Messages

When you run the `nv config apply` command, you can add a message that describes the configuration updates you make. You can see the message when you run the `nv config history` command.

To add a configuration apply message, run the `nv config apply -m <message>` command. If the message includes more than one word, enclose the message in quotes.

```
cumulus@switch:~$ nv config apply -m "this is my message"
```

## Reset NVUE Configuration to Default Values

To reset the NVUE configuration on the switch back to the default values, run the `nv config replace <filename>` command; for example:

```
cumulus@switch:~$ nv config replace /usr/lib/python3/dist-packages/cue_config_v1/initial.yaml
cumulus@switch:~$ nv config apply
```

{{%notice note%}}
The `nv config replace <file>` command replaces the entire running configuration. You must include any configuration you want to keep in the replace file.
{{%/notice%}}

## Detach a Pending Configuration

The following example configures the IP address of the loopback interface, then detaches the configuration from the current pending configuration. Cumulus Linux saves the detached configuration to a file with a numerical value to distinguish it from other pending configurations.

```
cumulus@switch:~$ nv set interface lo ip address 10.10.10.1/32
cumulus@switch:~$ nv config detach
```

## View Differences Between Configurations

To view differences between configurations, run the `nv config diff` command.

To view differences between two detached pending configurations, run the `nv config diff` <<tab>> command to list all the current detached pending configurations, then run the `nv config diff` command with the pending configurations you want to diff.

```
cumulus@switch:~$ nv config diff <<press tab>>
1        2        3        4        5        6        applied  empty    startup
```

```
cumulus@switch:~$ nv config diff 2 3
- unset:
    system:
      wjh:
        channel:
          forwarding:
            trigger:
              l2:
```

To view differences between the applied configuration and the startup configuration:

```
cumulus@switch:~$ nv config diff applied startup
- unset:
    interface:
    system:
      wjh:
```

When you run the `nv config diff` command, NVUE show only the new configuration. Add the `--verbose` option to see the previous configuration and the new configuration.

Certain configurations, such as interfaces, bonds, VLANs, and transceivers, use a range. By default, the `nv config diff` command displays the range configurations in unexpanded format. To show the range configurations in expanded format (each item shows individually), add the `--expand` option.

## Replace and Patch a Pending Configuration

You can replace or patch against a configuration file in yaml format.

The following example replaces the pending configuration with the contents of the YAML configuration file called `nv-02/13/2021.yaml` located in the `/deps` directory:

```
cumulus@switch:~$ nv config replace /deps/nv-02/13/2021.yaml
```

The following example patches the pending configuration (runs the set or unset commands from the configuration in the `nv-02/13/2021.yaml` file located in the `/deps` directory):

```
cumulus@switch:~$ nv config patch /deps/nv-02/13/2021.yaml
```

{{%notice note%}}
A patch contains a single request to the NVUE service. Ordering of parameters within a patch is not guaranteed.
{{%/notice%}}

You can also replace or patch against a plain text file of `nv set` and `nv unset` commands instead of a yaml file with the `nv config replace <textfile.txt>` and `nv config patch <textfile.txt>` commands.

NVUE automatically detects if the file contains only comments, blank lines, `nv set` or `nv unset` commands, and acts accordingly. If the file contains anything else, NVUE treats the file as a YAML file.

If there are any issues with the `nv set` or `nv unset` commands, NVUE prints the line number and the command that has the error.

{{%notice note%}}
In Cumulus Linux 5.16 and later, NVUE supports both unset and set commands for the same object in a single patch.
{{%/notice%}}

### Apply a Bulk Configuration

When you configure a large number of settings at once, use the `nv config patch` command with a text file of `nv set` commands instead of running each `nv set` command individually. Applying the same changes in a single patch is considerably faster than running the commands one at a time.

The following example patches the pending configuration with the `nv set` commands in the `/home/cumulus/bulk-config.txt` file, then applies the configuration:

```
cumulus@switch:~$ nv config patch /home/cumulus/bulk-config.txt
cumulus@switch:~$ nv config apply
```

## Translate a Configuration Revision or File

NVUE provides commands to translate an NVUE configuration revision or yaml file into NVUE commands. The revision ID must be either an integer or a named revision (such as startup or applied). The configuration file must be on the switch and must include the full path to the file containing the configuration you want to translate. The file must be in YAML format and must be accessible with proper read permissions.

{{%notice note%}}
Configuration file translation is not currently available in the API.
{{%/notice%}}

To translate a specific NVUE configuration revision, run the `nv config translate revision <revision-id>` command. NVUE displays the translation on the console.

The following command translates the configuration in revision 1:

```
cumulus@switch:~$ nv config translate revision 10 
```

The following command translates the configuration in the applied revision:

```
cumulus@switch:~$ nv config translate revision applied 
```

To translate a configuration file, run the `nv config translate filename <filename>` command. The following example translates the `backup.yaml` file in the `/home/cumulus` directory. NVUE displays the translation on the console.

```
cumulus@switch:~$ nv config translate filename /home/cumulus/backup.yaml
```

If the revision or yaml file is not readable, is in an invalid format, or includes invalid parameters, NVUE returns an error message and prompts you to correct the issue before proceeding.

## Manual Back Up and Restore

Use the following procedure to cleanly reinstall a Cumulus Linux image or move the configuration from one switch to another.

As Cumulus Linux supports more features and functionality, NVUE syntax might change between releases and the content of snippets and flexible snippets might become invalid. Before you back up and restore configuration across different Cumulus Linux releases, make sure to review the {{<link url="Whats-New" text="What's New">}} for new NVUE syntax and other configuration file changes.

{{%notice note%}}
- If you upgrade the switch with optimized image upgrade, or if you reinstall Cumulus Linux with an embedded `startup.yaml` file using `onie-install -t`, Cumulus Linux preserves your NVUE startup configuration and translates the contents automatically to NVUE syntax required by the new release.
- An ONIE image upgrade does not back up any certificates or CRLs that you import to the system with NVUE, even when you stage `startup.yaml` using `onie-install -t`. You must reimport the certificates after you install the new image.
- If NVUE introduces new syntax for a feature that a snippet configures, you must remove the snippet before upgrading.
{{%/notice%}}

You can back up and restore the configuration file with NVUE only if you used NVUE commands to configure the switch you want to upgrade.

To back up and restore the configuration file:

1. Save the configuration to the `/etc/nvue.d/startup.yaml` file with the `nv config save` command:

   ```
   cumulus@switch:~$ nv config save
   saved
   ```

2. Copy the `/etc/nvue.d/startup.yaml` file off the switch to a different location.

3. After upgrade is complete, restore certificates and the configuration.

   a. {{<link url="NVUE-CLI/#security-with-certificates-and-crls" text="Reimport all certificates">}} and CRLs that you configured in the previous release with the `nv action import system security` command, ensuring you use the same `certificate-id` that was originally assigned to each certificate.

   b. Copy the `/etc/nvue.d/startup.yaml` file from the back up process to the switch.

   c. If required, convert the `startup.yaml` file to the format of the currently running release on the switch. Refer to {{<link url="NVUE-CLI/#translate-a-configuration-revision-or-file" text="Commands to translate a revision or yaml configuration file">}}.

   d. Run the `nv config replace` command, then run the `nv config apply` command. In the following example `startup.yaml` is in the `/home/cumulus` directory on the switch:

   ```
   cumulus@switch:~$ nv config replace /home/cumulus/startup.yaml
   cumulus@switch:~$ nv config apply
   ```

{{%notice infonopad%}}
If you pre-stage your NVUE `startup.yaml` during an {{<link url="Installing-a-New-Cumulus-Linux-Image-with-ONIE/#install-using-a-local-file" text="ONIE image installation from Cumulus Linux">}} with the `onie-install -t` option, the installation does not back up or automatically restore certificates and CRLs configured on the switch. After the switch boots with the new image, features that rely on certificates (such as NVUE API, gNMI, OTEL, etc.) remain unavailable until the certificates are {{<link url="NVUE-CLI/#security-with-certificates-and-crls" text="reimported">}}. When reimporting certificates and CRLs with the `nv action import system security` command, use the same `certificate-id` that was originally assigned to each certificate in the prior release.
{{%/notice%}}

## Maximum Revisions Limit

You can control the maximum number of revisions stored in the NVUE database to ensure efficient resource management and system performance. When the number of revisions reaches the maximum set, the switch automatically deletes the oldest revisions to make room for new ones when you create them. The lower revision number is the oldest; for example revision 10 is older than revision 100.

NVUE does not delete the `startup`, `empty`, or `applied` revisions and does not include them in the total revision count. NVUE also protects from deletion the revision from which it creates the last `applied` revision.

Deletion occurs in batches to reduce the number of system operations.

{{%notice note%}}
The deletion process is automatic; you cannot reverse it.
{{%/notice%}}

To set the maximum number of revisions before NVUE deletes them, edit the `NVUE_MAX_REVISIONS` option in `/etc/default/nvued` file. The minimum value is 10. The default value is 100.

{{%notice note%}}
Setting the limit too low results in frequent revision deletions.
{{%/notice%}}

```
cumulus@switch:~$ sudo nano /etc/default/nvued
...
NVUE_MAX_REVISIONS=60
...
```

## IPv6 Address Normalization

 NVUE stores and looks up every IPv6 address in its normalized (canonical) form. NVUE normalizes an address when you configure it, so the address that `nv show` returns is not always the address you typed.

The following table shows how NVUE normalizes an IPv6 address.

| Rule | Address you configure | Address NVUE stores and shows |
| ---- | --------------------- | ----------------------------- |
| NVUE removes the leading zeros from each group. | `2001:0db8::0001` | `2001:db8::1` |
| NVUE writes hexadecimal digits in lowercase. | `2001:DB8::1` | `2001:db8::1` |
| NVUE replaces the longest run of zero groups with `::`. | `2001:db8:0:0:0:0:0:1` | `2001:db8::1` |
| For an IPv4-mapped address, NVUE normalizes only the IPv6 portion and keeps the IPv4 portion in the IETF-recommended mixed notation. | `0::ffff:10.0.0.1` | `::ffff:10.0.0.1` |

The following example configures an interface address in an unnormalized form:

```
cumulus@switch:~$ nv set interface swp1 ip address 2001:0DB8:0000:0000:0000:0000:0000:0001/64
cumulus@switch:~$ nv config apply
```

The `nv show` command returns the normalized form:

```
cumulus@switch:~$ nv show interface swp1 ip address
                    operational          applied
------------------  -------------------  -------------------
2001:db8::1/64
```

For information about normalizing the IPv6 addresses in a configuration file that you copy manually during an upgrade, refer to step 4 in {{<link url="Upgrading-Cumulus-Linux/#onie-image-upgrade" text="ONIE Image Upgrade">}}.

## Session-Based Authentication

NVUE uses sessions to authenticate and authorize requests. After authenticating the user with the first request, NVUE stores the session in the `nvued` cache. NVUE authenticates subsequent interactions within the session locally so that it does not have to keep checking with external authentication servers. This process enhances system performance and efficiency, making it ideal for high-traffic environments.

- If you make changes to a user group, password, RADIUS, TACACS, or LDAP server setting locally on the switch, NVUE clears the current session automatically.
- If you make changes directly on the RADIUS, TACACS, or LDAP server, you must clear the user session with the `nv action clear system api session user <user>` command or clear all sessions with the `nv action clear system api session` command.

The following example clears the `admin` user session:

```
cumulus@switch:~$ nv action clear system api session user admin
```

The following example clears all sessions:

```
cumulus@switch:~$ nv action clear system api session
```

{{%notice note%}}
If you do not clear a user session after making changes directly on the RADIUS, TACACS, or LDAP server, NVUE uses the existing session for authentication and authorization until the session times out (up to 60 minutes).
{{%/notice%}}

## Passwords and Special Characters

If you use certain special characters in a password, you must quote or escape (with a backslash) these characters so that the system understands that they are part of the password.

The following table shows which quote or escape you can use for each special character.

- *Normal Use* indicates that you can use the special character without quotes or a backslash.
- *Single Quotes* and *Double Quotes* indicate that you need to enclose the entire password in quotes.

| Special Character | Normal Use  | Single Quotes ('') | Double Quotes ("") | Escape (`\`)|
|---------- | ------- | ------------------ | ------------------ | ------ |
| backtick (`) | x | ✓ | 1 | ✓ |
| exclamation point (`!`) | x | ✓ | x | ✓ |
| semicolon (`;`) | x | ✓ | ✓ | ✓ |
| ampersand (`&`) | x | ✓ | ✓ | ✓ |
| question mark (`?`) |x | ✓ | ✓ | x |
| tilde (~) | x | ✓ | ✓ | ✓ |
| at-sign (`@`) | ✓ | ✓ | ✓ | ✓ |
| hash sign (`#`) | x | ✓ | ✓ | ✓ |
| dollar sign (`$`) | x | ✓ | x | ✓ |
| percent sign (`%`) | ✓ | ✓ | ✓ | ✓ |
| caret (`^`) | ✓ | ✓ | ✓ | ✓ |
| asterisk (`*`) | ✓ | ✓ | ✓ | ✓ |
| parentheses (`()`) | x |  ✓ | ✓ | ✓ |
| dash (`-`) | ✓ | ✓ | ✓ | ✓ |
| underscore (`_`)| ✓ | ✓ | ✓ | ✓ |
| equals sign (`=`) | ✓ | ✓ | ✓ | ✓ |
| plus sign (`+`) | ✓ | ✓ | ✓ | ✓ |
| vertical bar | x | ✓ | ✓ | ✓ |
| brackets (`[]`) | ✓ | ✓ | ✓ | ✓ |
| braces (`{}`) | ✓ | ✓ | ✓ | ✓ |
| colon (`:`) | ✓ | ✓ | ✓ | ✓ |
| single quote (`‘`) | x | x |  ✓ | ✓ |
| double quote (`“`) | x | ✓ |  x | ✓ |
| comma (`,`) | ✓ | ✓ | ✓ | ✓ |
| angle brackets (`<>`) | x | ✓ | ✓ | ✓ |
| slash (`/`) | ✓ | ✓ | ✓ | ✓ |
| dot (`.`) | 2 | 2 | 2 | 2 |
| white space | x | x | 3 | x |

1. Requires escape (`\`) in addition to the double quotes (`""`).
2. You cannot use this character at the beginning of a word.
3. A word cannot consist entirely of white space, even inside double quotes.

The following example shows a password that includes a question mark (?):

```
cumulus@switch:~$ nv set system aaa user cumulus password “Hello?world123”
```

The following example shows a password that includes a dot (.):

```
cumulus@switch:~$ nv set system aaa user cumulus password “Hello.world.123”
```

The following example shows a password that includes a dot (.) and tilde (~):

```
cumulus@switch:~$ nv set system aaa user cumulus password “Hello.world\~123”
```

You might need to encode special characters in a password, for example in a URL.  The following table shows the special character encoding.
- `✓` indicates that encoding is not needed.
- `%xx` indicates that you need to replace the special character with `%xx`.

| Symbol             | Normal | Single Quotes ('') | Double Quotes ("") | Escape (`\`)|
|--------------------|--------|-----------------|-----------------|---------|
| backtick (`)      | %60    | ✓               | %60             | ✓       |
| exclamation point (`!`)  | %21    | ✓               | %21             | ✓       |
| semicolon (`;`)      | %3B    | ✓               | ✓               | ✓       |
| ampersand (`&`)     | %26    | ✓               | ✓               | ✓       |
| question mark (`?`)      | %3F    | %3F             | %3F             | %3F     |
| tilde (~)         | ✓      | ✓               | ✓               | ✓       |
| at-sign (`@`)       | ✓      | ✓               | ✓               | ✓       |
| hash sign (`#`)         | %23    | %23             | %23             | %23     |
| dollar sign (`$`)        | %24    | ✓               | %24             | ✓       |
| percent sign (`%`)        | ✓      | ✓               | ✓               | ✓       |
| caret (`^`)         | ✓      | ✓               | ✓               | ✓       |
| asterisk (`*`)    | ✓      | ✓               | ✓               | ✓       |
| left parenthesis (`(`)     | %28    | ✓               | ✓               | ✓       |
| right parenthesis (`)`)   | %29    | ✓               | ✓               | ✓       |
| dash (`-`)        | ✓      | ✓               | ✓               | ✓       |
| underscore (`_`) | ✓      | ✓               | ✓               | ✓       |
| equals sign (`=`) | ✓      | ✓               | ✓               | ✓       |
| plus sign (`+`)         | ✓      | ✓               | ✓               | ✓       |
| vertical bar  | %7C    | ✓               | ✓               | ✓       |
| left bracket (`[`)  | %5B    | %5B             | %5B             | %5B     |
| right bracket (`]`) | %5D    | %5D             | %5D             | %5D     |
| braces (`{}`)        | ✓      | ✓               | ✓               | ✓       |
| colon (`:`)          | ✓      | ✓               | ✓               | ✓       |
| single quote (`‘`)   | %27    | %27             | ✓               | ✓       |
| double quote (`“`)   | %22    | ✓               | %22             | ✓       |
| comma (`,`)         | ✓      | ✓               | ✓               | ✓       |
| left angle bracket (`<`)    | %3C    | ✓               | ✓               | ✓       |
| right angle bracket (`>`)  | %3E    | ✓               | ✓               | ✓       |
| slash (`/`)         | %2F    | %2F             | %2F             | %2F     |
| dot (`.`)             | ✓      | ✓               | ✓               | ✓       |
| white space  | %20    | ✓               | ✓               | ✓       |

The following example fetches an image stored on a device with IP address 10.0.1.251 using the password `Pass#pass1` for user1:

```
cumulus@switch:~$ nv action fetch system image scp://user1:Pass1%23pass1@10.0.1.251/host/nos-images/nvos-amd64-25.02.1857.bin
```

## Security with Certificates and CRLs

NVUE supports CA certificates (such as DigiCert or Verisign) and entity (end-point) certificates, and <span class="a-tooltip">[CRLs](## "Certificate Revocation Lists") to verify server certificates when you use certain Cumulus Linux features, such as gNMI and the NVUE API. Both a CA certificate and an entity certificate can contain a chain of certificates.

You import certificates and CRLs onto the switch with the `nv action import system security` command.

The following example imports a CA certificate bundle with a public key and calls the certificate `tls-cert-1`. The public key is a Base64 ASCII encoded PEM string.

```
cumulus@switch:~$ cumulus@switch:~$ nv action import system security ca-certificate tls-cert-1 data """<public-key>""" 
```

The following example imports the CRL bundle file `crl.crt` from a remote URI:

```
cumulus@switch:~$ nv action import system security crl uri scp://user:password@hostname/path/crl.crt
```

- For information about enabling certificates for gNMI, refer to {{<link url="gNMI-Streaming/#gnmi-with-cumulus-linux" text="gNMI streaming with Cumulus Linux">}}.
- For information about enabling certificates for the NVUE API, refer to {{<link url="NVUE-API/#certificates" text="NVUE API">}}.

## Named Views, Positional View Shorthand, and Object Paths

Some `nv show` commands provide named views, a predefined subset or presentation of the collection data. Specify a named view with the `--view` option:

```
cumulus@switch:~$ nv show interface --view lldp
```

NVUE also accepts the view name as a positional argument, without `--view`:

```
cumulus@switch:~$ nv show interface lldp
```

These two commands are equivalent; in both, `lldp` is the name of a view applied to the interface collection. Interface views include `brief`, `detail`, `lldp`, `counters`, `rates`, `neighbor`, and others; to list the views available for a command, run the command with `--view` and press Tab, for example `nv show interface --view <<TAB>>`.

{{%notice note%}}
Do not confuse a named view with a child object under a specific collection instance. In `nv show interface swp1 lldp`, `swp1` selects an interface instance and `lldp` identifies a child object in the NVUE data model, not the `lldp` view. A named view and an object path can share the same name but return different fields and a different JSON structure:

In the following example, `lldp` is a named collection view:

```
cumulus@switch:~$ nv show interface --view lldp
```

The following example shows positional shorthand for the same view:

```
cumulus@switch:~$ nv show interface lldp
```

In the following example, `lldp` is a child object of the swp1 interface instance, not a view:

```
cumulus@switch:~$ nv show interface swp1 lldp
```

This is not specific to LLDP and can occur wherever a named view and an object in the data model share a name, such as `counters`, `rates`, `neighbor`, or `link-tracking`. To make command intent clear, especially in scripts, use the explicit `--view <view-name>` syntax instead of the positional shorthand.
{{%/notice%}}

A named view projects the fields that view defines and normally keeps the instance keys of the collection. A command that selects a child object instead returns the contents under that object, and normally omits the enclosing collection, instance, and object keys. As a result, two commands that look like the same query at different scopes can return different fields and a different JSON structure.

`--view` and `--filter` serve different purposes: `--view` selects a predefined field projection or presentation, and `--filter` selects collection entries or nested values that match a condition. You can combine them:

```
cumulus@switch:~$ nv show interface --view detail --filter mtu=1500
```

A named view can carry its own internal include, omit, or filter rules but that does not make it equivalent to a `--filter` you supply yourself.

## Filter nv show Command Output

Filters show command output on column data; for example, to show only the interfaces with MTU set to 1500:

```
cumulus@switch:~$ nv show interface --filter mtu=1500
Interface  Admin Status  Oper Status  Speed  MTU   Type  Remote Host      Remote Port  Summary                                
---------  ------------  -----------  -----  ----  ----  ---------------  -----------  ---------------------------------------
eth0       up            up           1G     1500  eth   oob-mgmt-switch  swp10        IP Address:           192.168.200.11/24
                                                                                       IP Address: fe80::4638:39ff:fe22:17a/64
swp4       down          down                1500  swp                                                                        
swp5       down          down                1500  swp                                                                        
swp6       down          down                1500  swp                                                                        
swp7       down          down                1500  swp                                                                        
swp8       down          down                1500  swp                                                                        
swp9       down          down                1500  swp                                                                        
swp10      down          down                1500  swp                                                                        
swp11      down          down                1500  swp                                                                        
swp12      down          down                1500  swp                                                                        
swp13      down          down                1500  swp
...
```

To filter on multiple column outputs, enclose the entire filter in double quotes; for example, to show data for bridges with MTU 9216:

```
cumulus@switch:~$ nv show interface --filter "type=bridge&mtu=9216" 
Interface   Admin Status  Oper Status  Speed  MTU   Type    Remote Host  Remote Port  Summary                                
----------  ------------  -----------  -----  ----  ------  -----------  -----------  ---------------------------------------
br_default  up            up                  9216  bridge                            IP Address: fe80::4638:39ff:fe22:17a/64
```

You can use wildcards; for example, to show all IP addresses that start with 1 for swp1, run the `nv show interface swp1 --filter "ip.address=1*"` command.

You can filter on all revisions (operational, applied, and pending); for example, to show all IP addresses that start with 1 for swp1 in the applied revision:

```
cumulus@switch:~$ nv show interface --filter "ip.address=1*" --rev=applied
Interface  Admin Status  Oper Status  Speed  MTU   Type      Remote Host  Remote Port  Summary                  
---------  ------------  -----------  -----  ----  --------  -----------  -----------  -------------------------
lo                                                 loopback                            IP Address: 10.10.10.1/32
vlan10                                       9216  svi                                 IP Address:  10.1.10.2/24
vlan20                                       9216  svi                                 IP Address:  10.1.20.2/24
vlan30                                       9216  svi                                 IP Address:  10.1.30.2/24
```

### FRR Output Filters

You can filter the `nv show vrf <vrf-id> router rib` command output by protocol (`gp`, `ospf`, `kernel`, `static`, `ospf6`, `sharp`, or `connected`); for example, to show all BGP IPv4 routes in the routing table:

```
cumulus@switch:~$ nv show vrf default router rib ipv4 route --filter=protocol=bgp                                                                             
Flags - * - selected, q - queued, o - offloaded, i - installed, S - fib-        
selected, x - failed                                                            
                                                                                
Route            Protocol  Distance  Uptime                NHGId  Metric  Flags
---------------  --------  --------  -----------  -----  ------  -----
10.0.1.34/32     bgp       20        0:59:50      127    0       *Si  
10.0.1.255/32    bgp       20        0:59:50      127    0       *Si  
10.10.10.2/32    bgp       20        23:38:14     62     0       *Si  
10.10.10.3/32    bgp       20        0:59:50      127    0       *Si  
10.10.10.4/32    bgp       20        0:59:50      127    0       *Si  
10.10.10.63/32   bgp       20        0:59:50      127    0       *Si  
10.10.10.64/32   bgp       20        0:59:50      127    0       *Si  
10.10.10.101/32  bgp       20        0:59:50      102    0       *Si  
10.10.10.102/32  bgp       20        23:43:21     115    0       *Si  
10.10.10.103/32  bgp       20        23:43:21     121    0       *Si  
10.10.10.104/32  bgp       20        23:43:21     113    0       *Si  
```

You can filter BGP and EVPN received routes by a specific neighbor (numbered or unnumbered) with the `--filter=”neighbor=<neighbor>"` option. Run the `nv show vrf <vrf-id> router bgp address-family ipv4-unicast route --filter=”neighbor=<neighbor>"` command for IPv4, `nv show vrf <vrf-id> router bgp address-family ipv6-unicast route --filter=”neighbor=<neighbor>"` for IPv6, or `nv show vrf <vrf-id> router bgp address-family l2vpn-evpn route --filter=”neighbor=<neighbor>"` for EVPN.

```
cumulus@leaf01:~$ nv show vrf default router bgp address-family ipv4-unicast route --filter="neighbor=swp51"  

PathCount - Number of paths present for the prefix, MultipathCount - Number of 
paths that are part of the ECMP, DestFlags - * - bestpath-exists, w - fib-wait- 
for-install, s - fib-suppress, i - fib-installed, x - fib-install-failed 

Prefix              PathCount  MultipathCount  DestFlags 
------------------  ---------  --------------  --------- 
10.10.10.2/24        1          1               * 
10.10.10.3/24        1          1               * 
10.10.10.4/24        1          1               * 
...
```

You can also filter EVPN routes by a specific RD with the `nv show vrf <vrf-id> router bgp address-family l2vpn-evpn route --filter="rd=<rd>"` command and route type with the `nv show vrf <vrf-id> router bgp address-family l2vpn-evpn route --filter="rd=<rd>&route-type=<route-type>"` command.

You can filter the `nv show vrf <vrf-id> router bgp neighbor` command output by state (established or non-established); for example, to show all BGP established neighbors:

```
cumulus@switch:~$ nv show vrf default router bgp neighbor --filter="state=established"

AS - Remote Autonomous System, PeerEstablishedTime - Peer established time in
UTC format, UpTime - Last connection reset time in days,hours:min:sec, Afi-Safi
- Address family, PfxSent - Transmitted prefix counter, PfxRcvd - Recieved
prefix counter

Neighbor       AS     State        PeerEstablishedTime   UpTime   MsgRcvd  MsgSent  Afi-Safi      PfxSent  PfxRcvd
-------------  -----  -----------  --------------------  -------  -------  -------  ------------  -------  -------
peerlink.4094  65103  established  2025-06-15T09:45:11Z  4:16:59  34053    34054    ipv4-unicast  13       12     
                                                                                    l2vpn-evpn    81       57     
swp51          65199  established  2025-06-15T09:45:16Z  4:16:59  34059    34051    ipv4-unicast  13       9      
                                                                                    l2vpn-evpn    81       57     
swp52          65199  established  2025-06-15T09:45:17Z  4:16:59  34055    34051    ipv4-unicast  13       9      
                                                                                    l2vpn-evpn    81       57     
swp53          65199  established  2025-06-15T09:45:17Z  4:16:59  34062    34050    ipv4-unicast  13       9      
                                                                                    l2vpn-evpn    81       57     
swp54          65199  established  2025-06-15T09:45:16Z  4:16:59  34059    34051    ipv4-unicast  13       9      
                                                                                    l2vpn-evpn    81       57 
```

To show a summary of the connection information for all BGP neighbors:

```
cumulus@switch:~$ nv show vrf default router bgp neighbor --view=detail

AS - Remote Autonomous System, Uptime - BGP session up time, ResetTime - Last
connection reset time, Afi-Safi - Address family, PfxSent - Transmitted prefix
counter, PfxRcvd - Recieved prefix counter

Neighbor       AS  State  Uptime  ResetTime  MsgRcvd  MsgSent  Afi-Safi      PfxSent  PfxRcvd
-------------  --  -----  ------  ---------  -------  -------  ------------  -------  -------
peerlink.4094      idle           23:41:41   0        0        ipv4-unicast  0        0      
swp51              idle           23:41:41   0        0        ipv4-unicast  0        0      
swp52              idle           23:41:41   0        0        ipv4-unicast  0        0                    
```

To show a summary of the connection information for all BGP neighbors in json format, run the `nv show vrf default router bgp neighbor -o json` command.

{{%notice note%}}
In Cumulus Linux 5.11 and earlier, the `nv show vrf default router bgp neighbor -o json` command output shows more detailed information about BGP peers. To show the more detailed information in Cumulus Linux 5.12 and later, run the `nv show vrf <vrf-id> router bgp neighbor --view=detail -o json` command.
{{%/notice%}}

## Show Command View Include and Omit Options

NVUE show commands provide `--view` include and omit options that let you specify which table columns you want to include or omit from the command output.

The following example shows the `nv show vrf default router rib ipv4 route` command output (without the `--view` include or omit option):

```
cumulus@switch:~$ nv show vrf default router rib ipv4 route

Flags - * - selected, q - queued, o - offloaded, i - installed, S - fib-
selected, x - failed

Route          Protocol   Distance  Uptime    NHGId  Metric  Flags
-------------  ---------  --------  --------  -----  ------  -----
10.1.10.0/24   connected  0         0:58:51   20     0       *Si  
10.1.10.1/32   local      0         0:58:51   20     0       i    
               local      0         23:37:15  20     0       *Si  
10.1.20.0/24   connected  0         0:58:51   45     0       *Si  
10.1.20.2/32   local      0         0:58:51   45     0       *Si  
10.1.30.0/24   connected  0         0:58:51   46     0       *Si  
10.1.30.2/32   local      0         0:58:51   46     0       *Si  
10.10.10.1/32  connected  0         23:42:22  9      0       *Si  
               local      0         23:42:22  9      0       i 
```

The following example shows the `nv show vrf default router rib ipv4 route` command with the option to only include the `Route`, `Protocol`, `Uptime`, and `NHGID` (next hop group ID) columns in the output:

```
cumulus@switch:~$ nv show vrf default router rib ipv4 route --view "include=/*/route-entry/*/protocol,/*/route-entry/*/nexthop-group-id,/*/route-entry/*/uptime"
Route          Protocol   Uptime    NHGId
-------------  ---------  --------  -----
10.1.10.0/24   connected  0:59:20   20   
10.1.10.1/32   local      0:59:20   20   
               local      23:37:44  20   
10.1.20.0/24   connected  0:59:20   45   
10.1.20.2/32   local      0:59:20   45   
10.1.30.0/24   connected  0:59:20   46   
10.1.30.2/32   local      0:59:20   46   
10.10.10.1/32  connected  23:42:51  9    
               local      23:42:51  9
```

The following example shows the `nv show vrf default router rib ipv4 route` command with the option to omit all columns (except Route) in the output:

```
cumulus@switch:~$ nv show vrf default router rib ipv4 route --view "omit=/*/*"
Route          
---------------
10.0.1.12/32   
10.0.1.34/32   
10.0.1.255/32  
10.10.10.1/32  
10.10.10.2/32  
10.10.10.3/32  
10.10.10.4/32  
10.10.10.63/32 
10.10.10.64/32 
10.10.10.101/32
10.10.10.102/32
```

## Routing Show Command Output Layout

<!-- REVIEW: Drafted from "FS 5376227 NVUE | Routing | CLI output improvements for enhanced user experience" (rev 0.2, 1 Dec 2026, Harini Nattamai Subramanian). The spec covers 101 commands in 23 areas, listed in NVUE_Data.xlsx, which I could not retrieve, so I cannot list the commands or update the existing example outputs on other pages (BGP, EVPN, RIB). Please send NVUE_Data.xlsx or the output of the changed commands on a 5.20 build. The example below is copied from the spec (NVUE_Data row 101), not captured by me. Delete this comment before publishing. -->

In Cumulus Linux 5.20, the default text output of `nv show` routing commands for BGP, EVPN, RIB, and nexthop instance-level views (such as a single route, path, neighbor, VNI, Ethernet segment, or nexthop group) has a compact layout that is easier to read and search with `grep`:

- Collections that fit in 80 columns appear as tables. Single objects with short fields appear as a heading line of field names with one value line below it.
- Route, path, and similar views show label and value pairs on comma-separated lines, similar to the vtysh output.
- The output shows every field of the object model, including fields that the earlier text output omitted.
- Empty values appear as `-`, an empty section as `<name>: -`, and a view with no data as `No Data`.
- Lines wrap at 80 columns; continuation lines are indented.
- Flags appear as comma-separated uppercase letters. A `Note: flag letters` block at the end of the output explains only the letters that appear in that output.

The following example shows the `nv show vrf default router rib ipv4 route 100.64.0.0/24` command output:

```
cumulus@switch:~$ nv show vrf default router rib ipv4 route 100.64.0.0/24
Route entry 1
  Known via "static", distance 1, metric 0, tag -, table 254, best
  Last update 0:00:04 ago
  Flags: selected, fib-selected, installed
  Nexthop group ID 136
  Via 1: 6.0.0.5, type ip-address, weight 1, vrf -, label -, srv6 -/-, flags R,A
    Resolved via 1: 220.6.0.1, via swp3, type ip-address, weight 1, vrf -,
        label -, srv6 -/-, flags A,I
    Resolved via 2: 220.7.0.1, via swp4, type ip-address, weight 1, vrf -,
        label -, srv6 -/-, flags A,I

Note: flag letters
  Via  R recursive, A active, I installed
```

{{%notice note%}}
- The new layout applies to the `nv show <command>` and `nv show <command> --operational` output only. The `--applied` option, commands that show both operational and applied values, and all other `nv show` commands keep their existing output.
- The `-o json` and `-o yaml` output and the REST API are unchanged, with the same structure and values. Use these formats in scripts instead of parsing the text output.
- The output shows values as the NVUE object model returns them, with no added units or scaling.
- A view with many entries, such as a route with 64 ECMP paths, is long because the output shows every path with all its fields. To show one path, use the command for that path.
- To see the raw data that a view displays, run the command with the `-o json` option.
{{%/notice%}}

## NVUE and FRR Restart

NVUE restarts the FRR service when you:
- Change the BGP ASN.
- Remove the default instance.
- Disable the SNMP server with `agentx` configured.

Restarting FRR restarts all the routing protocol daemons that you enable and that are running, which might impact traffic.

## NVUE Config Apply and FRR

When a pending configuration change does not affect any FRR-managed setting, such as a change to an interface description, `nv config apply` does not read or reload FRR. When a pending change does affect an FRR-managed setting, NVUE reads the FRR running configuration, compares it against the pending change, and reloads FRR only when the two differ.

{{%notice note%}}
- If the switch takes longer than 15 seconds to read the FRR running configuration and longer than 5 seconds to check if the FRR service is active, `nv config apply` does not reload or restart FRR for that apply.
- Deleting a large number of static routes in a single revision no longer causes `nv config apply` to time out.
{{%/notice%}}

If FRR is restarting, busy, or stopped when you apply a configuration change, and a routing configuration change in that apply does not take effect, confirm that the FRR service is active:

```
cumulus@switch:~$ systemctl status frr
```

Run `nv config apply` again after FRR is active. Check `/var/log/nvued.log` for messages about a timed-out or failed FRR read.

## File System Commands

NVUE provides file system commands to list directory contents and get the hash for a file.

### List Directory Contents

NVUE provides the `nv action list system file-path <path>` command to list the contents of a directory, including files, subdirectories, and other file system objects. This NVUE command is equivalent to the Linux `ls -la --full-time <path>` command.

```
cumulus@switch:~$ nv action list system file-path /var/log
Action executing ... 
[ 
     { 
        "filename": "runit", 
        "flags": "drwxr-xr-x", 
        "links": 5, 
        "owner": "root", 
        "group": "root", 
        "size": 4096, 
        "date": "2024-10-05 15:02:22.395910058 +0000", 
        "epoch": 1728140542, 
        "epoch_utc": 1728140542 
    }, 
    { *-
        "filename": "switchd.log", 
        "flags": "-rw-r-----", 
        "links": 1, 
        "owner": "root", 
        "group": "adm", 
        "size": 3886, 
        "date": "2025-02-20 16:48:23.865423228 +0000", 
        "epoch": 1740070103, 
        "epoch_utc": 1740070103 
    }, 
    { 
        "filename": "syslog.4.gz", 
        "flags": "-rw-r-----", 
        "links": 1, 
        "owner": "root", 
        "group": "adm", 
        "size": 444948, 
        "date": "2025-02-21 23:14:43.321379607 +0000", 
        "epoch": 1740179683, 
        "epoch_utc": 1740179683 
    }, 
    { 
        "filename": "wtmp", 
        "flags": "-rw-rw-r--", 
        "links": 1, 
        "owner": "root", 
        "group": "utmp", 
        "size": 14976, 
        "date": "2025-02-24 13:47:41.846513274 +0000", 
        "epoch": 1740404861, 
        "epoch_utc": 1740404861 
    }  
] 
Action succeeded 
```

### Get the Hash for a File

NVUE provides the following commands to calculate and generate a unique hash value (checksum) for a file using md5, sha1, sha224, ssa256, and sha512 algorithms. A hash file checksum is a unique string of characters generated by a cryptographic hash function to represent the contents of a file allowing you to verify the integrity of the file.
- `nv action generate system file-hash md5 <filename>`
- `nv action generate system file-hash sha1 <filename>`
- `nv action generate system file-hash sha224 <filename>`
- `nv action generate system file-hash sha256 <filename>`
- `nv action generate system file-hash sha512 <filename>`

```
cumulus@switch:~$ nv action generate system file-hash md5 /var/log/text.txt  
Action executing ... 
Generated Hash Checksum  
5073306b0629c047d090e2c96b5eec4b /var/log/text.txt

Action succeeded
```

```
cumulus@switch:~$ nv action generate system file-hash sha1 /var/log/text.txt  
Action executing ...  
Generated Hash Checksum  
c0965ec47c1557d671e36abb5c55ec13b8378e44  /var/log/text.txt

Action succeeded
```

```
cumulus@switch:~$ nv action generate system file-hash sha224  /var/log/text.txt  
Action executing ...  
Generated Hash Checksum  
c414b2b7eaa757162f41183c42a02cf329ab86719be9f8583195d9ab  /var/log/text.txt

Action succeeded
```

```
cumulus@switch:~$ nv action generate system file-hash sha256 /var/log/text.txt  
Action executing ...  
Generated Hash Checksum  
3fe4bf60ed8d1ce9ffca7f578a94cab88b907951c92e1f8605f59a2bb0a2ab8b  /var/log/text.txt  

Action succeeded
```

```
cumulus@switch:~$ nv action generate system file-hash sha512 /var/log/text.txt
Action executing ...  
Generated Hash Checksum  
9420cdea5577569d60c986f0da39dc31be9d08a8945e42a4445c518e105cf4c3d93bc587b770bee4719836b92a65c7cb6efef283e74592f7cf3a0fc2cccc18bf  /var/log/text.txt  

Action succeeded
```

If the specified filename or path is not present, NVUE shows an error.
