---
title: Multi-ASIC Switches
author: NVIDIA
weight: 300
toc: 3
---

On a multi-ASIC switch, Cumulus Linux runs each <span class="a-tooltip">[ASIC](## "Application-Specific Integrated Circuit")</span> in its own switch container. This page describes how Cumulus Linux names the switch containers and the part of the system outside them, how NVUE addresses each of them as a *target*, and how Cumulus Linux names the front-panel interfaces.

Container mode is a property of the platform. You do not enable or disable it.

## Switch Names

Cumulus Linux names the switch containers `switch1` to `switch<N>`, where N is the number of ASICs (up to 32). The part of the system outside the switch containers is the *admin* side. The admin side owns the management interface, the startup configuration, and the platform services.

<!-- REVIEW: The spec contradicts itself about the container hostname. Requirement FR-1 and Table 3 say the hostname of a switch container is switch<N>. Requirement FR-17 says the container hostname should be the same as the system hostname, so that LLDP shows one hostname for all switches. I omitted the hostname from this table. Resolve before publishing and add the hostname back. Delete this comment before publishing. -->

| Entity | Single-ASIC system | Multi-ASIC system |
| ------ | ------------------ | ----------------- |
| Switch container, network namespace, and machine | Not applicable | `switch1` to `switch<N>` |
| The part of the system outside the switch containers | Not applicable | `admin` |
| NVUE commands | `nv show interface` | `nv show target switch1 interface`<br>`nv show target admin system` |
| Front-panel port 1 of the second ASIC | `swp1` | `sw2p1` |
| Breakout ports of that port | `swp1s0` to `swp1s3` | `sw2p1s0` to `sw2p1s3` |
| All front-panel ports in an ACL rule | `swp+` | `sw2p+` (in `switch2`) |

To work inside a switch container, run one of the following commands:
- `machinectl shell switch1` opens a shell in the switch1 container.
- `ip netns exec switch1 ip link` runs a command in the switch1 network namespace.

To reach the admin side from inside a switch container, run the `ssh admin` command.

To show which system you are on, run the `platform-detect -M` command. The command prints `admin` on the admin side and `switch<N>` inside a switch container.

## NVUE Targets

NVUE addresses each switch container and the admin side as a *target*. The `target` object is at the front of every NVUE command that applies to a switch or the admin side. Target IDs are `admin` and `switch1` to `switch<N>`; NVUE checks them against the number of ASICs in the system.

{{%notice note%}}
- A single-ASIC system has no `target` object. The NVUE commands on a single-ASIC system are unchanged, and the `nv show target` command returns an error.
- NVUE does not accept the `switch` keyword, and it does not accept the previous names for the switch containers.
- NVUE rejects an unknown target, or an interface name that does not belong to the target, with an error when you set or apply the configuration. NVUE does not translate names.
{{%/notice%}}

<!-- TODO: capture `nv show target` output on a multi-ASIC switch and paste here -->

To list the targets of the system, run the `nv show target` command. The CLI help for `<target-id>` also lists the targets of the system.

To configure a target, run the `nv set target <target-id>` commands. The following example sets the speed of the first port on the second ASIC to 100G, then breaks out the first port on the first ASIC:

```
cumulus@switch:~$ nv set target switch2 interface sw2p1 link speed 100G
cumulus@switch:~$ nv set target switch1 interface sw1p1 link breakout 4x lanes-per-port 1
cumulus@switch:~$ nv config apply
```

The configuration for switch N uses the sw<N>p prefix for every interface. For example, `nv set target switch2 interface sw1p1 link speed 100G` fails when you apply the configuration, because `sw1p1` is not a port of switch2.

<!-- REVIEW: The spec says a range such as switch1-4 expands, but it shows no example, and requirement FR-12 says each switch validates interface names with its own prefix. I wrote only the range itself and did not show a command with interface names. Delete this comment before publishing. -->

You can specify a range of switch containers, such as `switch1-2`.

<!-- TODO: capture `nv show target switch2 interface` output on a multi-ASIC switch and paste here -->

To show the interfaces of a switch container, run the `nv show target <target-id> interface` command, for example `nv show target switch2 interface`. To show one breakout port, run the `nv show target switch1 interface sw1p1s0` command. To show the admin side, run the `nv show target admin system` command. To show the transceiver of a port, run the `nv show target <target-id> platform transceiver <interface-id>` command, for example `nv show target switch2 platform transceiver sw2p1`.

<!-- REVIEW: The spec says tech-support and gNMI targets use admin and switch<N>, but it shows no command or path for either. I wrote one sentence and no syntax. Add the tech-support command and a gNMI example. Delete this comment before publishing. -->

The `target` object applies to every NVUE surface. REST API paths use `/nvue_v1/target/{target-id}/`, and the startup configuration stores `target` entries. gNMI targets and tech-support targets are also `admin` and `switch1` to `switch<N>`.

## Interface Names

A front-panel interface in switch N is named `sw<N>p<X>`, where N is the switch number, starting at 1, and X is the port label. The port label restarts at 1 in every switch. The name tells you which ASIC owns the port. Breakout ports add `s<Y>`, where Y starts at 0, and VLAN subinterfaces add `.<vid>`.

| Interface | Name |
| --------- | ---- |
| Port 1 of switch1 | `sw1p1` |
| Breakout port 2 of port 1 of switch2 | `sw2p1s2` |
| VLAN 100 subinterface of that breakout port | `sw2p1s2.100` |
| A range of ports in switch1 | `sw1p1-4` |
| A range of breakout ports in switch1 | `sw1p1s0-3` |

{{%notice note%}}
- In switch N, only names with the `sw<N>p` prefix are ports. The prefix of a port never changes the port label: the `ports.conf` file in each switch uses the same labels as a single-ASIC switch.
- A system that does not run in container mode keeps the `swp<X>[s<Y>]` names. A platform that runs in container mode uses the `sw<N>p` names even with one ASIC; the port names are `sw1p<X>`.
- A modular chassis that does not run in container mode keeps its `sw<slot>p<X>` slot names.
- Service ports keep their labels, which are unique across the system, so the service port of switch N is `sw<N>p<label>`; for example, `sw2p514`.
- Linux tools inside a switch container accept and show the `sw<N>p` names; for example `ethtool -m sw1p5` and `ip link show sw1p5`.
{{%/notice%}}

LLDP, SNMP, sFlow, gNMI, and the telemetry exporters report the `sw<N>p` names to neighbors and monitoring systems.

<!-- REVIEW: Requirement FR-18 in the spec (rev 1.0, 2026-11-04) says to add a marker with "switchN" to syslog messages so that each switch is unique, but it gives no format and its verification column is empty. I documented only the intent, with no example message. Add the message format. Delete this comment before publishing. -->

Syslog messages from a switch container include a `switch<N>` marker that identifies the switch.

### Access Control Lists

To match all front-panel ports in a switch in a custom ACL rule, use the wildcard `sw<N>p+` in place of `swp+`. Cumulus Linux installs the shipped control plane ACL rules in every switch with this wildcard.

<!-- REVIEW: The spec says custom rules use the same wildcard (INGRESS_INTF = sw2p+ in switch2) but does not say where a user puts the rule file in a switch container or how the system installs it there. I took the file layout and the rule from the ACL page and used documentation addresses. Confirm the location and the install steps inside a switch container. Delete this comment before publishing. -->

The following example rule file, in the `/etc/cumulus/acl/policy.d/` directory of switch2, accepts ICMP traffic from 192.0.2.5 on all front-panel ports in switch2:

```
cumulus@switch:~$ cat /etc/cumulus/acl/policy.d/00sample_datapath.rules
INGRESS_INTF = sw2p+
INGRESS_CHAIN = INPUT, FORWARD

[iptables]
-A $INGRESS_CHAIN -i $INGRESS_INTF -s 192.0.2.5 -p icmp -j ACCEPT
```

For more information about ACL rules, see {{<link url="Access-Control-List-Configuration" text="Access Control List Configuration">}}.

## Cumulus VX Port Placement

On Cumulus VX, Cumulus Linux moves each simulated interface into a switch container under its final name. To control the placement, create the `/media/node/port_map.json` file. The file lists, for each switch, which VX interface becomes which port in that switch.

<!-- REVIEW: The file name, location, and format come from the spec's software requirements. The values in this example are mine. Confirm that a user creates the file and that Cumulus Linux reads it when VX boots. Delete this comment before publishing. -->

```
cumulus@switch:~$ sudo nano /media/node/port_map.json
{
  "switch1": {"port_mapping": {"swp1": "sw1p1", "swp2": "sw1p2"}},
  "switch2": {"port_mapping": {"swp3": "sw2p1"}}
}
```

- Cumulus Linux moves each listed interface to the switch under which you list it, with the name you give, and brings the interface up.
- Cumulus Linux leaves an entry on the admin side, and writes a warning to the journal, if the key is not `switch<N>` or if the name is not a port of that switch.
- Without the file, Cumulus Linux moves interfaces that are already named `sw<N>p…` to switch N. All other interfaces stay on the admin side.
