---
title: VXLAN Devices
author: NVIDIA
weight: 600
toc: 3
---
Cumulus Linux supports both single and traditional <span class="a-tooltip">[VXLAN](## "Virtual Extensible LAN")</span> devices.

{{%notice note%}}
- You can configure single VXLAN devices in VLAN-aware bridge mode only.
- You cannot use a combination of single and traditional VXLAN devices.
- A traditional VXLAN device configuration supports up to 2000 VNIs and a single VXLAN device configuration supports up to 4000 VNIs.
- NVIDIA recommends you use single VXLAN devices instead of traditional VXLAN devices.
{{%/notice%}}

## Single VXLAN Device

With a single VXLAN device, a set of VNIs represent a single device model. The single VXLAN device has a set of attributes that belong to the VXLAN construct. Individual VNIs include a VLAN to VNI mapping and you can specify which VLANs map to the associated VNIs. Single VXLAN device simplifies the configuration and reduces the overhead by replacing multiple traditional VXLAN devices with a single VXLAN device.

{{%notice note%}}
Cumulus Linux supports multiple single VXLAN devices when configured with multiple VLAN-aware bridges. You configure multiple single VXLAN devices in the same way you configure a single VXLAN device. Make sure *not* to duplicate VNIs across single VXLAN device configurations.

The limitations listed for {{<link url="VLAN-aware-Bridge-Mode" text="multiple VLAN-aware bridges">}} also apply to multiple single VXLAN devices.
{{%/notice%}}

You can configure a single VXLAN device with NVUE or by manually editing the `/etc/network/interfaces` file.
When you configure a single VXLAN device with NVUE, Cumulus Linux creates a unique name for the device in the format `vxlan<id>`. Cumulus Linux generates the ID using the bridge name as the hash key.

The following static VXLAN example configuration:
- Creates a single VXLAN device (vxlan48)
- Maps VLAN 10 to VNI 10 and VLAN 20 to VNI 20
- Adds the VXLAN device to the default bridge `br_default`
- Sets the flooding multicast group for VNI 10 to 239.1.1.110 and the multicast group for VNI 20 to 239.1.1.120

{{< tabs "TabID106 ">}}
{{< tab "NVUE Commands ">}}

```
cumulus@leaf01:~$ nv set bridge domain br_default vlan 10 vni 10
cumulus@leaf01:~$ nv set bridge domain br_default vlan 20 vni 20
cumulus@leaf01:~$ nv set nve vxlan source address 10.10.10.1
cumulus@leaf01:~$ nv set bridge domain br_default vlan 10 vni 10 flooding multicast-group 239.1.1.110
cumulus@leaf01:~$ nv set bridge domain br_default vlan 20 vni 20 flooding multicast-group 239.1.1.120
cumulus@leaf01:~$ nv set interface swp1 bridge domain br_default access 10
cumulus@leaf01:~$ nv set interface swp2 bridge domain br_default access 20
cumulus@leaf01:~$ nv config apply
```

NVUE creates the following configuration snippet in the `/etc/nvue.d/startup.yaml` file:

```
cumulus@leaf01:~$ sudo cat /etc/nvue.d/startup.yaml
- set:
    bridge:
      domain:
        br_default:
          vlan:
            '10':
              vni:
                '10':
                  flooding:
                    multicast-group: 239.1.1.110
                    enable: on
            '20':
              vni:
                '20':
                  flooding:
                    multicast-group: 239.1.1.120
                    enable: on
    nve:
      vxlan:
        enable: on
        source:
          address: 10.10.10.1
    interface:
      swp1:
        bridge:
          domain:
            br_default:
              access: 10
        type: swp
      swp2:
        bridge:
          domain:
            br_default:
              access: 20
        type: swp
```

{{< /tab >}}
{{< tab "Linux Commands ">}}

Edit the `/etc/network/interfaces` file then run the `ifreload -a` command.

```
cumulus@leaf01:~$ sudo nano /etc/network/interfaces
...
auto swp1
iface swp1
    bridge-access 10

auto swp2
iface swp2
    bridge-access 20

auto vxlan48
iface vxlan48
    vxlan-mcastgrp-map 10=239.1.1.110 20=239.1.1.120
    bridge-vlan-vni-map 10=10 20=20
    bridge-vids 10 20
    bridge-learning off

auto br_default
iface br_default
    bridge-ports swp1 swp2 vxlan48
    hwaddress 44:38:39:22:01:ab
    bridge-vlan-aware yes
    bridge-vids 10 20
    bridge-pvid 1
```

```
cumulus@leaf01:~$ ifreload -a
```

{{< /tab >}}
{{< /tabs >}}

## Traditional VXLAN Device

With a traditional VXLAN device, each VNI is a separate device (for example, vni10, vni20, vni30).
You can configure traditional VXLAN devices by manually editing the `/etc/network/interfaces` file.

The following example configuration:
- Creates two unique VXLAN devices (vni10 and vni20)
- Adds each VXLAN device (vni10 and vni20) to the bridge `bridge`
- Configures the local tunnel IP address to be the loopback address of the switch

{{< tabs "TabID25 ">}}
{{< tab "NVUE Commands ">}}

You cannot use NVUE commands to configure traditional VXLAN devices.

{{< /tab >}}
{{< tab "Linux Commands ">}}

Edit the `/etc/network/interfaces` file, then run the `ifreload -a` command.

```
cumulus@leaf01:~$ sudo nano /etc/network/interfaces
...
auto lo
iface lo inet loopback
    address 10.10.10.1/32
    vxlan-local-tunnelip 10.10.10.1

auto mgmt
iface mgmt
    address 127.0.0.1/8
    vrf-table auto

auto swp1
iface swp1
    bridge-access 10

auto swp2
iface swp2
    bridge-access 20

auto vni10
iface vni10
    bridge-access 10
    mstpctl-bpduguard yes
    mstpctl-portbpdufilter yes
    vxlan-id 10

auto vni20
iface vni20
    bridge-access 20
    mstpctl-bpduguard yes
    mstpctl-portbpdufilter yes
    vxlan-id 20

auto bridge
iface bridge
    bridge-ports swp1 swp2 vni10 vni20
    bridge-vlan-aware yes
    bridge-vids 10 20
    bridge-pvid 1
```

```
cumulus@leaf01:~$ ifreload -a
```

{{< /tab >}}
{{< /tabs >}}

## VXLAN Devices with an IPv6 VTEP Address

<!-- REVIEW: No source spec exists for these examples. They come from an email request (VXLAN-IPv6 examples missing in UG) that asks Chirag Shah and Rukesh D to supply the content. I built them from the IPv4 examples on this page and the IPv6 VTEP limitations on the EVPN page. The IPv6 commands, the Linux stanzas, and the example addresses are unverified. Ask the two engineers to validate them on a switch. Delete this comment before publishing. -->

You can configure single and traditional VXLAN devices with an IPv6 <span class="a-tooltip">[VTEP](## "VXLAN tunnel endpoint")</span> address on switches with Spectrum-2 and later. For more information about EVPN VXLAN IPv6 VTEP support, refer to {{<link title="Ethernet Virtual Private Network - EVPN">}}.

{{%notice note%}}
- The VXLAN fabric supports either an IPv4 or an IPv6 VTEP address, but not both at the same time.
- The IPv6 VTEP address must be a global unicast address (GUA) that is routable in the underlay.
- You must set the VXLAN source address manually. The NVUE `nv set nve vxlan source address auto` setting applies only to IPv4 VXLAN tunnels.
- IPv6 VTEP does not support PIM multicast-based BUM handling, so do not configure a flooding multicast group. VXLAN uses head end replication.
- IPv6 VTEP does not support MLAG, MAC mobility, static VXLAN tunnels, or Q-in-Q tunneling.
{{%/notice%}}

### Single VXLAN Device with an IPv6 VTEP Address

The following example configuration:
- Creates a single VXLAN device (vxlan48)
- Maps VLAN 10 to VNI 10 and VLAN 20 to VNI 20
- Adds the VXLAN device to the default bridge `br_default`
- Sets the VXLAN source address and the loopback address to the IPv6 VTEP address 2001:db8:10:10::1

{{< tabs "TabID620 ">}}
{{< tab "NVUE Commands ">}}

```
cumulus@leaf01:~$ nv set interface lo ip address 2001:db8:10:10::1/128
cumulus@leaf01:~$ nv set nve vxlan source address 2001:db8:10:10::1
cumulus@leaf01:~$ nv set bridge domain br_default vlan 10 vni 10
cumulus@leaf01:~$ nv set bridge domain br_default vlan 20 vni 20
cumulus@leaf01:~$ nv set interface swp1 bridge domain br_default access 10
cumulus@leaf01:~$ nv set interface swp2 bridge domain br_default access 20
cumulus@leaf01:~$ nv config apply
```

{{< /tab >}}
{{< tab "Linux Commands ">}}

Edit the `/etc/network/interfaces` file, then run the `ifreload -a` command.

```
cumulus@leaf01:~$ sudo nano /etc/network/interfaces
...
auto lo
iface lo inet loopback
    address 2001:db8:10:10::1/128
    vxlan-local-tunnelip 2001:db8:10:10::1

auto swp1
iface swp1
    bridge-access 10

auto swp2
iface swp2
    bridge-access 20

auto vxlan48
iface vxlan48
    bridge-vlan-vni-map 10=10 20=20
    bridge-vids 10 20
    bridge-learning off

auto br_default
iface br_default
    bridge-ports swp1 swp2 vxlan48
    hwaddress 44:38:39:22:01:ab
    bridge-vlan-aware yes
    bridge-vids 10 20
    bridge-pvid 1
```

```
cumulus@leaf01:~$ ifreload -a
```

{{< /tab >}}
{{< /tabs >}}

### Traditional VXLAN Device with an IPv6 VTEP Address

<!-- REVIEW: The EVPN page lists the IPv6 VTEP limitations but does not say whether traditional VXLAN devices support an IPv6 VTEP. I drafted this example by analogy with the IPv4 traditional example. Confirm support, or delete this subsection. Delete this comment before publishing. -->

The following example configuration:
- Creates two unique VXLAN devices (vni10 and vni20)
- Adds each VXLAN device (vni10 and vni20) to the bridge `bridge`
- Configures the local tunnel IP address to be the IPv6 loopback address of the switch

{{< tabs "TabID621 ">}}
{{< tab "NVUE Commands ">}}

You cannot use NVUE commands to configure traditional VXLAN devices.

{{< /tab >}}
{{< tab "Linux Commands ">}}

Edit the `/etc/network/interfaces` file, then run the `ifreload -a` command.

```
cumulus@leaf01:~$ sudo nano /etc/network/interfaces
...
auto lo
iface lo inet loopback
    address 2001:db8:10:10::1/128
    vxlan-local-tunnelip 2001:db8:10:10::1

auto swp1
iface swp1
    bridge-access 10

auto swp2
iface swp2
    bridge-access 20

auto vni10
iface vni10
    bridge-access 10
    mstpctl-bpduguard yes
    mstpctl-portbpdufilter yes
    vxlan-id 10

auto vni20
iface vni20
    bridge-access 20
    mstpctl-bpduguard yes
    mstpctl-portbpdufilter yes
    vxlan-id 20

auto bridge
iface bridge
    bridge-ports swp1 swp2 vni10 vni20
    bridge-vlan-aware yes
    bridge-vids 10 20
    bridge-pvid 1
```

```
cumulus@leaf01:~$ ifreload -a
```

{{< /tab >}}
{{< /tabs >}}

## Automatic VLAN to VNI Mapping

In an EVPN VXLAN environment, you need to map individual VLANs to VNIs. For a single VXLAN device, you can do this with a separate NVUE command for each VLAN; however, this can be cumbersome if you have to configure many VLANS or need to isolate tenants and reuse VLANs. To simplify the configuration, you can use these two commands instead:
- `nv set bridge domain <bridge-id> vlan <vlans> vni auto` configures the specified VLANs to use automatic mapping.
- `nv set bridge domain <bridge-id> vlan-vni-offset` configures the offset you want to use for the VNIs. For example, if you specify an offset of 10000, the VNI is the VLAN plus 10000.

The following commands automatically set the VNIs for VLAN 10, 20, 30, 40, and 50 on the default bridge (`br_default`) to 1000010, 1000020, 1000030, 1000040, and 1000050, and set the VNIs for VLAN 10, 20, 30, 40, and 50 on bridge `br_01` to 2000010, 2000020, 2000030, 2000040, and 2000050:

```
cumulus@switch:mgmt:~$ nv set bridge domain br_default vlan 10,20,30,40,50 vni auto
cumulus@switch:mgmt:~$ nv set bridge domain br_default vlan-vni-offset 10000
cumulus@switch:mgmt:~$ nv set bridge domain br_01 vlan 10,20,30,40,50 vni auto
cumulus@switch:mgmt:~$ nv set bridge domain br_01 vlan-vni-offset 20000
cumulus@switch:mgmt:~$ nv config apply
```

{{%notice note%}}
You cannot use automatic NVUE VLAN to VNI mapping commands to configure static VXLAN tunnels.
{{%/notice%}}

The following configuration example configures VLANS 10, 20, and 30. The VLANs map automatically to VNIs with an offset of 10000.

{{< tabs "TabID217 ">}}
{{< tab "NVUE Commands">}}

```
cumulus@switch:mgmt:~$ nv set interface lo ip address 10.10.10.1/32
cumulus@switch:mgmt:~$ nv set interface swp1-2 bridge domain br_default
cumulus@switch:mgmt:~$ nv set bridge domain br_default vlan 10,20,30
cumulus@switch:mgmt:~$ nv set interface vlan10
cumulus@switch:mgmt:~$ nv set interface vlan20
cumulus@switch:mgmt:~$ nv set interface vlan30
cumulus@switch:mgmt:~$ nv set bridge domain br_default vlan 10,20,30 vni auto
cumulus@switch:mgmt:~$ nv set bridge domain br_default vlan-vni-offset 10000
cumulus@switch:mgmt:~$ nv config apply
```

To unset the above configuration, run the `nv unset` commands in the reverse order. You must omit the bridge name from the `nv unset interface swp1-2 bridge domain br_default` command and `auto` from the `nv unset bridge domain br_default vlan 10,20,30 vni auto` commands.

```
cumulus@switch:mgmt:~$ nv unset bridge domain br_default vlan-vni-offset
cumulus@switch:mgmt:~$ nv unset bridge domain br_default vlan 10,20,30 vni
cumulus@switch:mgmt:~$ nv unset interface vlan30
cumulus@switch:mgmt:~$ nv unset interface vlan20
cumulus@switch:mgmt:~$ nv unset interface vlan10
cumulus@switch:mgmt:~$ nv unset bridge domain br_default vlan 10,20,30
cumulus@switch:mgmt:~$ nv unset interface swp1-2 bridge domain
cumulus@switch:mgmt:~$ nv unset interface lo ip address 10.10.10.1/32
cumulus@switch:mgmt:~$ nv config apply
```

{{< /tab >}}
{{< tab "/etc/nvue.d/startup.yaml ">}}

```
cumulus@switch:mgmt:~$ sudo cat /etc/nvue.d/startup.yaml
- set:
    bridge:
      domain:
        br_default:
          vlan:
            '10':
              vni:
                auto: {}
            '20':
              vni:
                auto: {}
            '30':
              vni:
                auto: {}
          vlan-vni-offset: 10000
    interface:
      lo:
        ip:
          address:
            10.10.10.1/32: {}
        type: loopback
      swp1:
        bridge:
          domain:
            br_default: {}
        type: swp
      swp2:
        bridge:
          domain:
            br_default: {}
        type: swp
      vlan10:
        type: svi
        vlan: 10
      vlan20:
        type: svi
        vlan: 20
      vlan30:
        type: svi
        vlan: 30
    nve:
      vxlan:
        enable: on
```

{{< /tab >}}
{{< tab "/etc/network/interfaces ">}}

```
cumulus@switch:mgmt:~$ sudo cat /etc/network/interfaces
auto lo
iface lo inet loopback
    address 10.10.10.1/32
    vxlan-local-tunnelip 10.10.10.1

auto mgmt
iface mgmt
    address 127.0.0.1/8
    address ::1/128
    vrf-table auto

auto eth0
iface eth0 inet dhcp
    ip-forward off
    ip6-forward off
    vrf mgmt

auto swp1
iface swp1

auto swp2
iface swp2

auto vlan10
iface vlan10
    hwaddress 44:38:39:22:01:ab
    vlan-raw-device br_default
    vlan-id 10

auto vlan20
iface vlan20
    hwaddress 44:38:39:22:01:ab
    vlan-raw-device br_default
    vlan-id 20

auto vlan30
iface vlan30
    hwaddress 44:38:39:22:01:ab
    vlan-raw-device br_default
    vlan-id 30

auto vxlan48
iface vxlan48
    bridge-vlan-vni-map 10=10010 20=10020 30=10030
    bridge-learning off

auto br_default
iface br_default
    bridge-ports swp1 swp2 vxlan48
    hwaddress 44:38:39:22:01:ab
    bridge-vlan-aware yes
    bridge-vids 10 20 30
    bridge-pvid 1
```

{{< /tab >}}
{{< /tabs >}}

<!-- REVIEW: Unverified example, built from the IPv4 example above and the IPv6 VTEP limitations on the EVPN page. Ask Chirag Shah and Rukesh D to validate the commands on a switch. Delete this comment before publishing. -->

To use automatic VLAN to VNI mapping with an IPv6 VTEP address, set the loopback and the VXLAN source address to an IPv6 GUA. You cannot use the `auto` source address setting with an IPv6 VTEP. The following example configures VLANs 10, 20, and 30 with an offset of 10000 and the IPv6 VTEP address 2001:db8:10:10::1:

```
cumulus@switch:mgmt:~$ nv set interface lo ip address 2001:db8:10:10::1/128
cumulus@switch:mgmt:~$ nv set nve vxlan source address 2001:db8:10:10::1
cumulus@switch:mgmt:~$ nv set interface swp1-2 bridge domain br_default
cumulus@switch:mgmt:~$ nv set bridge domain br_default vlan 10,20,30
cumulus@switch:mgmt:~$ nv set bridge domain br_default vlan 10,20,30 vni auto
cumulus@switch:mgmt:~$ nv set bridge domain br_default vlan-vni-offset 10000
cumulus@switch:mgmt:~$ nv config apply
```

<!-- NEVER SUPPORTED APPARENTLY
## VXLAN UDP Port

You can change the UDP port that Cumulus Linux uses for VXLAN encapsulation. The default port is 4789.

The following example changes the UDP port for VXLAN encapsulation to 1024:

```
cumulus@switch:mgmt:~$ nv set nve vxlan port 1024
```
-->
## Reserved Field in VXLAN Header

By default, Cumulus Linux drops VXLAN packets at ingress that have reserved bits set in the header. You can change the forwarding behavior to ignore the reserved bits on ingress instead of dropping the packet.

{{%notice note%}}
NVUE does not provide commands to configure the switch to ignore the reserved bits in a VXLAN packet.
{{%/notice%}}

To configure the switch to ignore the reserved bits on ingress:

1. Create the `/etc/cumulus/switchd.d/vxlan.conf` file and add the `vxlan_reserved_fields_ignore=True` parameter. This parameter configures the switch ASIC to ignore reserved fields at ingress.

   ```
   cumulus@switch:mgmt:~$ sudo nano /etc/cumulus/switchd.d/vxlan.conf
   vxlan_reserved_fields_ignore=True
   ```

2. Reload `switchd` with the `sudo systemctl reload switchd.service` command.

3. Create the `/etc/modprobe.d/vxlan.conf` file and add the `options vxlan reserved_fields_ignore=1` parameter. This parameter configures the switch kernel to ignore reserved fields at ingress.

   ```
   cumulus@switch:mgmt:~$ sudo nano /etc/modprobe.d/vxlan.conf
   options vxlan reserved_fields_ignore=1
   ```

4. Reboot the switch for the kernel change to take effect or run the `echo 1 > /sys/module/vxlan/parameters/reserved_fields_ignore` command to enable the setting in real time.

To configure the switch back to the default behavior (drop VXLAN packets at ingress that have reserved bits set in the header):

1. Edit the `/etc/cumulus/switchd.d/vxlan.conf` file to change the `vxlan_reserved_fields_ignore` parameter to `False`.

   ```
   cumulus@switch:mgmt:~$ sudo nano /etc/cumulus/switchd.d/vxlan.conf
   vxlan_reserved_fields_ignore=False
   ```

2. Reload `switchd` with the `sudo systemctl reload switchd.service` command.

3. Edit the `/etc/modprobe.d/vxlan.conf` file to change the `options vxlan reserved_fields_ignore` parameter to 0.

   ```
   cumulus@switch:mgmt:~$ sudo nano /etc/modprobe.d/vxlan.conf
   options vxlan reserved_fields_ignore=0
   ```

4. Reboot the switch for the kernel change to take effect or run the `echo 0 > /sys/module/vxlan/parameters/reserved_fields_ignore` command to disable the setting in real time.

## Related Information

- For information about VXLAN devices and static VXLAN tunnels, see {{<link url="Static-VXLAN-Tunnels" text="Static VXLAN Tunnels">}}.
- For information about VXLAN devices and EVPN, see {{<link url="Ethernet-Virtual-Private-Network-EVPN" text="EVPN">}}.
