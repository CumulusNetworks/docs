---
title: Equal Cost Multipath Load Sharing
author: NVIDIA
weight: 770
toc: 3
---
Cumulus Linux enables <span class="a-tooltip">[ECMP](## "Equal Cost Multi Path")</span> by default. Load sharing occurs automatically for IPv4 and IPv6 routes with multiple installed next hops. The hardware or the routing protocol configuration determines the maximum number of routes for which load sharing occurs.

ECMP operates only on equal cost routes in the RIB. For Cumulus Linux to consider routes equal, the routes must:
- Originate from the same routing protocol. ECMP does not consider routes from different sources equal. For example, ECMP does not load share between a static route and an OSPF route.
- Have equal cost. If two routes from the same protocol are unequal, only the best route installs in the routing table.

When multiple routes are in the routing table, a hash determines through which path a packet follows. To prevent out of order packets, ECMP hashes on a per-flow basis; all packets with the same source and destination IP addresses and the same source and destination ports always hash to the same next hop. ECMP hashing does not keep a record of packets that hash to each next hop and does not guarantee that traffic to each next hop is equal.

{{%notice note%}}
Cumulus Linux enables the BGP `maximum-paths` setting by default and installs multiple routes. Refer to {{<link url="Optional-BGP-Configuration#ecmp" text="BGP and ECMP">}}.
{{%/notice%}}

## Next Hop Groups

ECMP routes resolve to next hop groups, which identify one or more next hops. To show next hop group information, run the `nv show router nexthop group` command or the vtysh `show nexthop-group global` command.

```
cumulus@leaf01:mgmt:~$ nv show router nexthop group
Via ID - Via ID, Interface - via interface, Vrf - via vrf
 
ID    Via ID     Interface  Vrf
----  ---------  ---------  ----
grp1  27.0.0.4
      27.0.0.5   swp23
grp2  28.0.0.4   swp3       red
grp3  34:22::48             blue
```

```
cumulus@switch:~$ sudo vtysh
...
switch# show nexthop-group global json
{
  "nexthopGroups":{
    "grp1":{
      "name":"grp1",
      "nexthops":[
        {
          "ip":"27.0.0.4"
        },
        {
          "ip":"27.0.0.5",
          "interfaceName":"swp23"
        }
      ]
    },
    "grp2":{
      "name":"grp2",
      "nexthops":[
        {
          "ip":"28.0.0.4",
          "interfaceName":"swp3",
          "targetVrf":"red"
        }
      ]
    },
    "grp3":{
      "name":"grp3",
      "nexthops":[
        {
          "ip":"34:22::48",
          "targetVrf":"blue"
        }
      ]
    }
  }
}
```

To show details of a specific next hop group, run the NVUE `nv show router nexthop group <group-id>` command or the vtysh `show nexthop-group global <group-id>` command.

```
cumulus@leaf01:mgmt:~$ nv show router nexthop group grp2
via
======
              interface  vrf
    --------  ---------  ---
    28.0.0.4  swp3       red
```

```
cumulus@leaf01:mgmt:~$ nv show router nexthop group grp2 via
          interface  vrf
--------  ---------  ---
28.0.0.4  swp3       red
```

```
cumulus@leaf01:mgmt:~$ nv show router nexthop group grp2 via 28.0.0.4
           operational  applied
---------  -----------  -------
interface  swp3         swp3
vrf        red          red
```

```
cumulus@leaf01:mgmt:~$ sudo vtysh
...
switch# show nexthop-group global grp2 json
{
  "nexthopGroups":{
    "grp2":{
      "name":"grp2",
      "nexthops":[
        {
          "ip":"28.0.0.4",
          "interfaceName":"swp3",
          "targetVrf":"red"
        }
      ]
    }
  }
}
```

## ECMP Hashing

You can configure custom hashing to specify what to include in the hash calculation during load balancing between:
- Multiple next hops of a layer 3 route (ECMP hashing).
- Multiple interfaces that are members of the same bond (bond or LAG hashing). For bond hashing, see {{<link url="Bonding-Link-Aggregation/#custom-hashing" text="Bonding - Link Aggregation" >}}.

For ECMP load balancing between multiple next hops of a layer 3 route, you can hash on these fields:

|   <div style="width:190px">Field   | Default Setting | NVUE Command | `traffic.conf`|
| -------- | --------------- | ------------ | --------------------------------------------- |
| IP protocol | on | `nv set system forwarding ecmp-hash ip-protocol on`<br><br>`nv set system forwarding ecmp-hash ip-protocol off`|`hash_config.ip_prot`|
| Source IP address| on | `nv set system forwarding ecmp-hash source-ip on`<br><br>`nv set system forwarding ecmp-hash source-ip off`|`hash_config.sip`|
| Destination IP address| on | `nv set system forwarding ecmp-hash destination-ip on`<br><br>`nv set system forwarding ecmp-hash destination-ip off`|`hash_config.dip`|
| Source port | on | `nv set system forwarding ecmp-hash source-port on`<br><br>`nv set system forwarding ecmp-hash source-port off`|`hash_config.sport` |
| Destination port| on | `nv set system forwarding ecmp-hash destination-port on`<br><br>`nv set system forwarding ecmp-hash destination-port off`| `hash_config.dport` |
| IPv6 flow label | on | `nv set system forwarding ecmp-hash ipv6-label on`<br><br>`nv set system forwarding ecmp-hash ipv6-label off`|`hash_config.ip6_label` |
| Ingress interface | off | `nv set system forwarding ecmp-hash ingress-interface on`<br><br>`nv set system forwarding ecmp-hash ingress-interface off`| `hash_config.ing_intf` |
| TEID (see {{<link url="#gtp-hashing" text="GTP Hashing" >}}) | off | `nv set system forwarding ecmp-hash gtp-teid on`<br><br>`nv set system forwarding ecmp-hash gtp-teid off`| `hash_config.gtp_teid`|
| Inner IP protocol| off | `nv set system forwarding ecmp-hash inner-ip-protocol on`<br><br>`nv set system forwarding ecmp-hash inner-ip-protocol off`|`hash_config.inner_ip_prot` |
| Inner source IP address| off | `nv set system forwarding ecmp-hash inner-source-ip on`<br><br>`nv set system forwarding ecmp-hash inner-source-ip off`|`hash_config.inner_sip` |
| Inner destination IP address| off | `nv set system forwarding ecmp-hash inner-destination-ip on`<br><br>`nv set system forwarding ecmp-hash inner-destination-ip off`|`hash_config.inner_dip` |
| Inner source port| off | `nv set system forwarding ecmp-hash inner-source-port on`<br><br>`nv set system forwarding ecmp-hash inner-source-port off`| `hash_config.inner-sport` |
| Inner destination port| off | `nv set system forwarding ecmp-hash inner-destination-port on`<br><br>`nv set system forwarding ecmp-hash inner-destination-port off`| `hash_config.inner_dport` |
| Inner IPv6 flow label | off | `nv set system forwarding ecmp-hash inner-ipv6-label on`<br><br>`nv set system forwarding ecmp-hash inner-ipv6-label off`|`hash_config.inner_ip6_label` |

The following example commands omit the source port and destination port from the hash calculation:

{{< tabs "TabID173 ">}}
{{< tab "NVUE Commands">}}

```
cumulus@switch:~$ nv set system forwarding ecmp-hash source-port off
cumulus@switch:~$ nv set system forwarding ecmp-hash destination-port off
cumulus@switch:~$ nv config apply
```

{{< /tab >}}
{{< tab "Linux Commands ">}}

{{%notice note%}}
Use the instructions below when NVUE is not enabled. If you are using NVUE to configure your switch, the NVUE commands change the settings in `/etc/cumulus/datapath/nvue_traffic.conf` which takes precedence over the settings in `/etc/cumulus/datapath/traffic.conf`.
{{%/notice%}}

1. Edit the `/etc/cumulus/datapath/traffic.conf` file:
   - Uncomment the `hash_config.enable = true` option.
   - Set the `hash_config.sport` and `hash_config.dport` options to `false`.

```
cumulus@switch:~$ sudo nano /etc/cumulus/datapath/traffic.conf
...
# HASH config for  ECMP to enable custom fields
# Fields will be applicable for ECMP hash
# calculation
#Note : Currently supported only for MLX platform
# Uncomment to enable custom fields configured below
hash_config.enable = true

#hash Fields available ( assign true to enable)
#ip protocol
hash_config.ip_prot = true
#source ip
hash_config.sip = true
#destination ip
hash_config.dip = true
#source port
hash_config.sport = false
#destination port
hash_config.dport = false
...
```

2. Run the `echo 1 > /cumulus/switchd/ctrl/hash_config_reload` command. This command does not cause any traffic interruptions.

   ```
   cumulus@switch:~$ echo 1 > /cumulus/switchd/ctrl/hash_config_reload
   ```

{{< /tab >}}
{{< /tabs >}}

{{%notice note%}}
Cumulus Linux enables symmetric hashing by default. Make sure that the settings for the source IP and destination IP fields match, and that the settings for the source port and destination port fields match; otherwise Cumulus Linux disables symmetric hashing automatically. If necessary, you can disable symmetric hashing manually in the `/etc/cumulus/datapath/traffic.conf` file by setting `symmetric_hash_enable = FALSE`.
{{%/notice%}}

### GTP Hashing

<span class="a-tooltip">[GTP](## "GPRS Tunneling Protocol")</span> carries mobile data within the core of the mobile operator’s network. Traffic in the 5G Mobility core cluster, from cell sites to compute nodes, have the same source and destination IP address. The only way to identify individual flows is with the GTP <span class="a-tooltip">[TEID](## "Tunnel Endpoint Identifier")</span>. Enabling GTP hashing adds the TEID as a hash parameter and helps the Cumulus Linux switches in the network to distribute mobile data traffic evenly across ECMP routes.

Cumulus Linux supports TEID-based *ECMP hashing* for:
- <span class="a-tooltip">[GTP-U](## "GPRS Tunnelling Protocol User")</span> packets ingressing physical ports.
- VXLAN encapsulated GTP-U packets terminating on egress <span class="a-tooltip">[VTEPs](## "Virtual Tunnel End Points")</span>.

For TEID-based load balancing for traffic on a bond, see {{<link url="Bonding-Link-Aggregation/#GTP Hashing" text="Bonding - Link Aggregation" >}}.

GTP TEID-based ECMP hashing is only applicable if the outer header egressing the port is GTP encapsulated and if the ingress packet is either a GTP-U packet or a VXLAN encapsulated GTP-U packet.

{{%notice note%}}
- Cumulus Linux supports GTP Hashing on NVIDIA Spectrum-2 and later.
- <span class="a-tooltip">[GTP-C](## "GPRS Tunnelling Protocol Control")</span> packets are not part of GTP hashing.
{{%/notice%}}

To enable TEID-based ECMP hashing:

{{< tabs "TabID221 ">}}
{{< tab "NVUE Commands">}}

```
cumulus@switch:~$ nv set system forwarding ecmp-hash gtp-teid on
cumulus@switch:~$ nv config apply
```

To disable TEID-based ECMP hashing, run the `nv set system forwarding ecmp-hash gtp-teid off` command.

{{< /tab >}}
{{< tab "Linux Commands ">}}

{{%notice note%}}
Use the instructions below when NVUE is not enabled. If you are using NVUE to configure your switch, the NVUE commands change the settings in `/etc/cumulus/datapath/nvue_traffic.conf` which takes precedence over the settings in `/etc/cumulus/datapath/traffic.conf`.
{{%/notice%}}

1. Edit the `/etc/cumulus/datapath/traffic.conf` file and change the `lag_hash_config.gtp_teid` parameter to `true`:

   ```
   cumulus@switch:~$ sudo nano /etc/cumulus/datapath/traffic.conf
   ...
   #GTP-U teid
   hash_config.gtp_teid = true
   ```

2. Run the `echo 1 > /cumulus/switchd/ctrl/hash_config_reload` command. This command does not cause any traffic interruptions.

   ```
   cumulus@switch:~$ echo 1 > /cumulus/switchd/ctrl/hash_config_reload
   ```

To disable TEID-based ECMP hashing, set the `hash_config.gtp_teid` parameter to `false`, then reload the configuration.

{{< /tab >}}
{{< /tabs >}}

To show that TEID-based ECMP hashing is on, run the command:

```
cumulus@switch:~$ nv show system forwarding ecmp-hash
                   applied 
-----------------  ------- 
destination-ip     enabled  
destination-port   enabled  
gtp-teid           enabled  
...
```

### ECMP Hash Buckets

When there are multiple routes in the routing table, Cumulus Linux assigns each route to an ECMP *bucket*. When the ECMP hash executes, the result of the hash determines which bucket to use.

In the following example, four next hops exist. Three different flows hash to different hash buckets. Each next hop goes to a unique hash bucket.

{{< img src = "/images/cumulus-linux/ecmp-hash-bucket.png" >}}

The addition of a next hop creates a new hash bucket. The assignment of next hops to hash buckets, as well as the hash result, sometimes changes with the addition of next hops.

{{< img src = "/images/cumulus-linux/ecmp-hash-bucket-added.png" >}}

With the addition of a new next hop, there is a new hash bucket. As a result, the hash and hash bucket assignment changes, so the existing flows go to different next hops.

When you remove a next hop, the remaining hash bucket assignments can change, which can also change the next hop selected for an existing flow.

{{< img src = "/images/cumulus-linux/ecmp-hash-failure.png" >}}

{{< img src = "/images/cumulus-linux/ecmp-hash-post-failure.png" >}}

A next hop fails, which removes the next hop and hash bucket. It is possible that Cumulus Linux reassigns the remaining next hops.

In most cases, modifying hash buckets has no impact on traffic flows as the switch forwards traffic to a single end host. In deployments where multiple end hosts use the same IP address (anycast), you must use *resilient hashing*.

### Unique Hash Seed

You can configure a unique hash seed for each switch to prevent *hash polarization*, a type of network congestion that occurs when multiple data flows try to reach a switch using the same switch ports.

You can set a hash seed value between 0 and 4294967295. If you do not specify a value, `switchd` creates a randomly generated seed.

To configure the hash seed:

{{< tabs "TabID125 ">}}
{{< tab "NVUE Commands">}}

```
cumulus@switch:~$ nv set system forwarding hash-seed 50
cumulus@switch:~$ nv config apply
```

{{%notice warning%}}
Configuring the hash seed restarts the `switchd` service, which causes all network ports to reset, interrupts network services, and resets the switch hardware configuration.
{{%/notice%}}

{{< /tab >}}
{{< tab "Linux Commands ">}}

{{%notice note%}}
If you do not enable NVUE, use the instructions below. If you are using NVUE to configure your switch, the NVUE commands change the settings in `/etc/cumulus/datapath/nvue_traffic.conf` which takes precedence over the settings in `/etc/cumulus/datapath/traffic.conf`.
{{%/notice%}}

Edit `/etc/cumulus/datapath/traffic.conf` file to change the `ecmp_hash_seed` parameter, then restart `switchd`.

```
cumulus@switch:~$ sudo nano /etc/cumulus/datapath/traffic.conf
...
#Specify the hash seed for Equal cost multipath entries
# and for custom ecmp and lag hash
# Default value: random
# Value Range: {0..4294967295}
ecmp_hash_seed = 50
...
```

{{<cl/restart-switchd>}}

{{< /tab >}}
{{< /tabs >}}
<!-- vale off -->
### cl-ecmpcalc
<!-- vale on -->
Run the `cl-ecmpcalc` command to determine a hardware hash result. For example, you can see which path a flow takes through a network. You must provide all fields in the hash, including the ingress interface, layer 3 source IP, layer 3 destination IP, layer 4 source port, and layer 4 destination port.

{{%notice note%}}
`cl-ecmpcalc` only supports input interfaces that convert to a single physical port in the port tab file, such as the physical switch ports (swp). You cannot specify virtual interfaces like bridges, bonds, or subinterfaces.
{{%/notice%}}

```
cumulus@switch:~$ sudo cl-ecmpcalc -i swp1 -s 10.0.0.1 -d 10.0.0.1 -p tcp --sport 20000 --dport 80
ecmpcalc: will query hardware
swp3
```

If you omit a field, `cl-ecmpcalc` fails.

```
cumulus@switch:~$ sudo cl-ecmpcalc -i swp1 -s 10.0.0.1 -d 10.0.0.1 -p tcp
ecmpcalc: will query hardware
usage: cl-ecmpcalc [-h] [-v] [-p PROTOCOL] [-s SRC] [--sport SPORT] [-d DST]
                   [--dport DPORT] [--vid VID] [-i IN_INTERFACE]
                   [--sportid SPORTID] [--smodid SMODID] [-o OUT_INTERFACE]
                   [--dportid DPORTID] [--dmodid DMODID] [--hardware]
                   [--nohardware] [-hs HASHSEED]
                   [-hf HASHFIELDS [HASHFIELDS ...]]
                   [--hashfunction {crc16-ccitt,crc16-bisync}] [-e EGRESS]
                   [-c MCOUNT]
cl-ecmpcalc: error: --sport and --dport required for TCP and UDP frames
```

## Resilient Hashing

In Cumulus Linux, when a next hop fails or you remove the next hop from an ECMP pool, the hashing or hash bucket assignment can change. For deployments where flows must always use the same next hop, this change can cause session failures. *Resilient hashing* is an alternate way to manage ECMP groups. Cumulus Linux assigns next hops to buckets using their hashing header fields and uses the resulting hash to index into the table of 2^n hash buckets. Because all packets in a given flow have the same header hash value, they all use the same flow bucket.

{{%notice note%}}
- Resilient hashing supports both IPv4 and IPv6 routes.
- Resilient hashing preserves flow stickiness when you remove next hops. Adding a next hop to an ECMP container does not guarantee flow stickiness.
{{%/notice%}}

When the set of next hops changes, resilient hashing behaves as follows:
- When you remove a next hop, Cumulus Linux distributes the assigned buckets to the remaining next hops.
- When you add a next hop, Cumulus Linux waits for the active timer to expire before it assigns buckets to the new next hop. The active timer (`active-timer`) sets how long a bucket must be idle before Cumulus Linux can reassign it to the new next hop.
- If inactive buckets are available when the active timer expires, the new next hop occupies those buckets.
- If there are no inactive buckets available, the new next hop does not receive any buckets until the maximum unbalanced timer (`max-unbalanced-timer`) expires. This timer sets the longest time Cumulus Linux waits for the load to rebalance. When it expires and the load is still not balanced, Cumulus Linux migrates buckets to the new next hop regardless of bucket activity, so flows on those buckets do not keep their next hop. The default value is 0, which means Cumulus Linux never forces a rebalance and waits for idle buckets.

To set the timers, refer to {{<link url="#configure-resilient-hashing" text="Configure Resilient Hashing">}}.

When you enable resilient hashing, Cumulus Linux assigns next hops in roundrobin fashion to a fixed number of buckets. This simplified example shows 12 buckets and four next hops. The switch uses the number of buckets you configure.

{{< img src = "/images/cumulus-linux/ecmp-reshash-bucket-assignment.png" >}}

Unlike default ECMP hashing, when you need to remove a next hop, the number of hash buckets does not change.

{{< img src = "/images/cumulus-linux/ecmp-reshash-failure.png" >}}

With 12 buckets and four next hops, instead of reducing the number of buckets, which moves flows to known good hosts to different next hops, the remaining next hops replace the failed next hop.

{{< img src = "/images/cumulus-linux/ecmp-reshash-restore.png" >}}

After you remove the failed next hop, the remaining next hops replace it. This preserves flow stickiness for all flows that hash to working next hops.

Resilient hashing does not guarantee flow stickiness when you add new next hops. Because there are a fixed number of buckets, a new next hop requires reassigning next hops to buckets.

{{< img src = "/images/cumulus-linux/ecmp-reshash-add.png" >}}

As a result, some flows hash to new next hops, which can affect anycast deployments.

Cumulus Linux does *not* enable resilient hashing by default. When you enable resilient hashing, all ECMP groups share a fixed pool of buckets. To see the ECMP resources on the switch, run the `nv show platform asic <asic-id> resource` command. Refer to {{<link url="Resource-Diagnostics" text="Resource Diagnostics">}}. An ECMP group is a list of unique next hops that multiple ECMP routes reference.

{{%notice note%}}
An ECMP route counts as a single route with multiple next hops.
{{%/notice%}}

All ECMP routes must use the same number of buckets (you cannot configure the number of buckets for each ECMP route).

{{%notice note%}}
A larger number of ECMP buckets reduces the number of flows that move to a different next hop when you add a new next hop to an ECMP route. However, the system supports fewer ECMP routes. If you install the maximum number of ECMP routes, new ECMP routes log an error and do not install.

You can configure route and MAC address hardware resources depending on ECMP bucket size changes. See {{%link title="Routing#NVIDIA Spectrum Switches" text="NVIDIA Spectrum routing resources" %}}.
{{%/notice%}}

### Configure Resilient Hashing

To configure resilient hashing:
- Set resilient hashing to enabled.
- Set the number of hash buckets to use for all ECMP routes. On Spectrum switches, you can set the number of buckets to 64, 512, 1024, 2048, or 4096. On NVIDIA Spectrum-2 and later, you can set the number of buckets to 64, 128, 256, 512, 1024, 2048, or 4096. The default value is 64.
- Set the number of milliseconds an idle bucket waits before the switch reassigns it to a new next hop after a next hop addition event. You can specify a value between 1 and 65535. The default value is 120.
- Set the maximum number of milliseconds Cumulus Linux waits before forcing a rebalance across next hops, regardless of bucket activity. You can specify a value between 0 and 4294967294. A value of 0 means Cumulus Linux never forces a rebalance and instead waits indefinitely for an idle bucket. The default value is 0.

{{%notice warning%}}
Enabling or disabling resilient hashing reloads `switchd` and restarts the FRR service. FRR withdraws and reinstalls every route during the restart. NVUE also configures FRR to stop installing next hop group IDs in the kernel as part of enabling resilient hashing — see {{<link url="#resilient-hashing-and-next-hop-groups" text="Resilient Hashing and Next Hop Groups">}} below. Plan for a brief, fabric-wide disruption when you change the resilient hashing state, and schedule the change for a maintenance window.
{{%/notice%}}

The following example enables resilient hashing, sets the number of hash buckets to use for all ECMP routes to 512, sets the number of milliseconds an idle bucket waits before the switch reassigns it to a new next hop after a next hop addition event to 500, and sets the maximum number of milliseconds Cumulus Linux waits before forcing a rebalance to 2000.

{{< tabs "TabID384 ">}}
{{< tab "NVUE Commands ">}}

```
cumulus@switch:~$ nv set system forwarding resilient-hash state enabled
cumulus@switch:~$ nv set system forwarding resilient-hash bucket-size 512
cumulus@switch:~$ nv set system forwarding resilient-hash active-timer 500
cumulus@switch:~$ nv set system forwarding resilient-hash max-unbalanced-timer 2000
cumulus@switch:~$ nv config apply
```

{{%notice note%}}
Changing the bucket size rebuilds every existing resilient ECMP container. Cumulus Linux does not preserve flow-to-bucket pinning for flows on those containers, so flow stickiness is not preserved for them, even though the change does not reload `switchd` or restart FRR. Changing the active timer or the maximum unbalanced timer applies the new value to existing resilient containers immediately and does not affect flow stickiness for existing flows.
{{%/notice%}}

To disable resilient hashing, run the `nv set system forwarding resilient-hash state disabled` command.

{{< /tab >}}
{{< tab "Linux Commands ">}}

Edit the `/etc/cumulus/datapath/traffic.conf` file, then restart `switchd` with the `sudo systemctl restart switchd.service` command.

```
cumulus@switch:~$ sudo nano /etc/cumulus/datapath/traffic.conf
# Enable resilient hashing
resilient_hash_enable = TRUE
# Resilient hashing flowset entries per ECMP group
# 
# Mellanox Spectrum platforms:
# Valid values - 64, 512, 1024, 2048, 4096
#
# Mellanox Spectrum2/3 platforms
# Valid values -  64, 128, 256, 512, 1024, 2048, 4096
#
resilient_hash_entries_ecmp = 512
#
resilient_hash_active_timer = 500
#
resilient_hash_max-unbalanced-timer = 2000
```

{{< /tab >}}
{{< /tabs >}}

To show resilient hashing information, such as its state (enabled or disabled), the number of hash buckets, the active timer, and the maximum unbalanced timer, run the `nv show system forwarding resilient-hash` command.

```
cumulus@switch:~$ nv show system forwarding resilient-hash 
                      operational  applied 
--------------------  -----------  ------- 
state                 enabled      enabled 
bucket-size           512          512 
active-timer          500          500 
max-unbalanced-timer  2000         2000
```

### Considerations

Be aware of the following considerations when configuring resilient hashing.

#### Resilient Hashing and Next Hop Groups

Resilient hashing in hardware does not work with next hop groups; the switch remaps flows to new next hops when the set of next hops changes. When you enable resilient hashing through NVUE, NVUE configures zebra not to install next hop IDs in the kernel for you, and restarts FRR to apply the change.

If you configure resilient hashing by editing `/etc/cumulus/datapath/traffic.conf` directly, configure zebra not to install next hop IDs in the kernel yourself with the following vtysh command:

```
cumulus@switch:~$ sudo vtysh
switch# configure terminal
switch(config)# zebra nexthop proto only
switch(config)# exit
switch# write memory
switch# exit
cumulus@switch:~$
```

#### Adaptive Routing

Resilient hashing and {{<link url="#adaptive-routing" text="adaptive routing">}} are mutually exclusive. If you try to enable resilient hashing while adaptive routing is active, Cumulus Linux rejects the change with `Cannot enable resilient hashing while adaptive routing is active`. If you try to enable adaptive routing while resilient hashing is active, Cumulus Linux rejects the change with `Cannot enable Adaptive Routing while resilient hashing is active`.

#### BGP Data Center Prefix Independent Convergence

Resilient hashing does not support {{<link url="Optional-BGP-Configuration/#bgp-dc-prefix-independent-convergence" text="BGP data center prefix independent convergence (BGP DC PIC)">}}.

#### Upgrade from an Earlier Release

If you configured resilient hashing in an earlier release by editing the `/etc/cumulus/datapath/traffic.conf` file, you must reconfigure resilient hashing after you upgrade.

## Adaptive Routing

Adaptive routing is a load balancing feature that improves network utilization for adaptive routing eligible IP packets by selecting forwarding paths dynamically based on the state of the switch, such as queue occupancy and port utilization.

The benefits of using adaptive routing include:
- The switch can forward adaptive routing eligible IP packets over all the available ECMP member ports to maximize the total traffic throughput, while removing potential ECMP flow collisions.
- The switch distributes incoming traffic equally (or according to their weights) between the available IP next hops, which helps to minimize latency and network congestion.
- If the cumulative rate of one or more flows exceeds the link bandwidth of the individual uplink port, adaptive routing can distribute the traffic dynamically between multiple uplink ports; the available bandwidth for these flows is not limited to the link bandwidth of an individual uplink port.

With adaptive routing, the switch forwards adaptive routing eligible packets to the less loaded path for each packet to best utilize the fabric resources and avoid congestion. The change decision for port selection is one microsecond; you cannot change it.

Cumulus Linux supports ECMP resource optimization for adaptive routing, which addresses the requirement of large numbers of ECMP groups during routing protocol convergence in transient scenarios.

Cumulus Linux supports adaptive routing with:
- Switches with the Spectrum-4 and later ASIC.
- Adaptive routing eligible {{<link url="RDMA-over-Converged-Ethernet-RoCE" text="RoCE2" >}} unicast traffic.
- VXLAN-encapsulated RoCE traffic.
- RoCE traffic that PSP or IPsec encrypts, when the NIC marks the traffic with a DSCP value; see {{<link url="#adaptive-routing-classification-by-dscp" text="Adaptive Routing Classification by DSCP">}}.
- Layer 3 interfaces.
- Next hop router interfaces in the default VRF.
- The NVIDIA Spectrum-X networking platform, which accelerates AI network performance. For information about NVIDIA Spectrum-X, refer to {{<exlink url="https://www.nvidia.com/en-in/networking/spectrumx/" text="NVIDIA Spectrum-X networking platform" >}}.
- For additional implementation requirements for adaptive routing consult the Spectrum-X Deployment Guide.

{{%notice note%}}
- Adaptive routing does not make use of resilient hashing.
- Cumulus Linux does not support adaptive routing on layer 3 subinterfaces, SVIs, bonds or bond members.
- The Spectrum-4 switch does not support adaptive routing on 800G links.
- Adaptive routing is only supported on the NVIDIA Spectrum-X networking platform, which accelerates AI network performance. For information about NVIDIA Spectrum-X, refer to {{<exlink url="https://www.nvidia.com/en-in/networking/spectrumx/" text="NVIDIA Spectrum-X networking platform" >}}.
{{%/notice%}}

Cumulus Linux also supports BGP W-ECMP with adaptive routing; see {{<link title="BGP Weighted Equal Cost Multipath/#bgp-w-ecmp-with-adaptive-routing" text="BGP Weighted Equal Cost Multipath ">}}.

### Enable Adaptive Routing

{{< tabs "TabID436 ">}}
{{< tab "NVUE Commands ">}}

To enable adaptive routing globally, run the `nv set router adaptive-routing state enabled` command:

```
cumulus@switch:~$ nv set router adaptive-routing state enabled
cumulus@switch:~$ nv config apply
```

To enable adaptive routing on ports that are part of the same ECMP route, run the `nv set interface <interface-id> router adaptive-routing state enabled` command.

```
cumulus@switch:~$ nv set interface swp51 router adaptive-routing state enabled
cumulus@switch:~$ nv set interface swp52 router adaptive-routing state enabled
cumulus@switch:~$ nv config apply
```

To disable adaptive routing, run the `nv set router adaptive-routing state disabled` command. To disable adaptive routing on a specific port, run the `nv set interface <interface-id> router adaptive-routing state disabled` command.

Enabling or disabling adaptive routing globally or on an interface reloads the `switchd` service.

{{< /tab >}}
{{< tab "Linux Commands ">}}

Edit the `/etc/cumulus/switchd.d/adaptive_routing.conf` file:
- Set the `adaptive_routing.enable` parameter to `TRUE` to enable the adaptive routing feature.
- Set the `interface.<port>.adaptive_routing.enable` parameter to `TRUE` in the `Per-port configuration` section to enable adaptive routing on all the ports that are part of the same ECMP route.

```
cumulus@switch:~$ sudo nano /etc/cumulus/switchd.d/adaptive_routing.conf
## Global adaptive-routing enable/disable setting
adaptive_routing.enable = TRUE
...
## Per-port configuration
interface.swp51.adaptive_routing.enable = TRUE
interface.swp51.adaptive_routing.link_util_thresh = 70
interface.swp52.adaptive_routing.enable = TRUE
interface.swp52.adaptive_routing.link_util_thresh = 70
...
```

Reload `switchd` with the `sudo systemctl reload switchd.service` command.

- To disable adaptive routing, set the `adaptive_routing.enable` parameter to `FALSE` in the `/etc/cumulus/switchd.d/adaptive_routing.conf` file.
- To disable adaptive routing on a specific port, set the `interface.<port>.adaptive_routing.enable` parameter to `FALSE` in the `/etc/cumulus/switchd.d/adaptive_routing.conf` file.

{{< /tab >}}
{{< /tabs >}}

{{%notice note%}}
- When you enable adaptive routing, Cumulus Linux uses the default profile settings for your switch ASIC type. If you need to make adjustments to the settings, contact NVIDIA Customer Support.
- Ensure that the switch routes traffic intended for adaptive routing over ports with adaptive routing enabled. Unexpected route hashing might occur when mixing adaptive routing traffic and regular ECMP routes egressing ports that do not have adaptive routing enabled.
{{%/notice%}}

### LAG Hash Randomizer

<!-- REVIEW: Drafted from the "Remove the default AR hash-randomizer ACL on Spectrum-6 and later" functional spec (FR 5357922, rev 0.2, 25 Nov 2026, CL 5.20). The spec says Spectrum-4 and Spectrum-5 keep the current default and Spectrum-5 is internal, so I named Spectrum-4 only; Spectrum-6 "and later" is written as Spectrum-6 or later. The spec describes a file key only (no NVUE command, no quality label); there is no NVUE equivalent, so confirm whether to document the Linux file edit here or only in a knowledge base article ("insurance policy; LAG random hash is not used in Spectrum-X deployments today"). The spec says setting the key to FALSE disables the LAG randomizer on every chip but documents the operator step for Spectrum-6 only; I documented Spectrum-6 only. The previous text said the randomizer is supported on static layer 3 bonds only; I kept that sentence, confirm it still applies. The spec describes the upgrade effect on a Spectrum-6 switch coming from 5.19 or earlier (no ISSU on Spectrum-6 in 5.19), and says an operator-set key survives A/B upgrade and warm boot because the file stays on disk. Delete this comment before publishing. -->

The LAG hash randomizer enables packet spraying on layer 3 bonds on the switch for adaptive routing eligible packets coming from the network and destined towards the NICs. This switch functionality aids the packet load balancer on the NICs for end-to-end performance and fully integrates with adaptive routing for congestion avoidance and load balancing, preserving in-order delivery for non-adaptive routing traffic while maximizing bandwidth utilization for adaptive routing flows.

Leaf switches use the LAG hash randomizer if there is more than one link connected between the switch and the NIC, and there is a bond configured between the switch and the NIC.

LAG hash randomizer is supported on a Spectrum-4 or later and only for static layer 3 bonds.

The default depends on the ASIC:
- On a Spectrum-4 switch, Cumulus Linux enables the LAG hash randomizer when you enable adaptive routing. You do not need to configure anything.
- On a Spectrum-6 or later switch, Cumulus Linux disables the LAG hash randomizer by default, and does not install the internal ingress ACL that implements it. The ASIC spreads adaptive routing lookups across its pipes without the ACL, so the ACL adds a lookup for every adaptive routing packet and no benefit.

To enable the LAG hash randomizer on a Spectrum-6 or later switch:

1. Edit the `/etc/cumulus/switchd.d/switchd_misc.conf` file and set the `adaptive_routing.lag_hash_random_enable` option to `TRUE`:

   ```
   cumulus@switch:~$ sudo nano /etc/cumulus/switchd.d/switchd_misc.conf
   adaptive_routing.lag_hash_random_enable = TRUE
   ```

2. Reload `switchd`:

   ```
   cumulus@switch:~$ sudo systemctl reload switchd
   ```

The switch installs the ACL with the LAG hash randomizer action only. The reload re-reads the configuration file and does not restart `switchd`.

To return to the default, delete the option or set it to `FALSE`, then reload `switchd`. The switch removes the ACL. The switch also removes the ACL when you disable adaptive routing.

{{%notice note%}}
- Cumulus Linux does not write the `adaptive_routing.lag_hash_random_enable` option to the `switchd_misc.conf` file. When you set the option, the setting persists across reboot, warm boot, and A/B upgrade because the file stays on the switch.
- When you upgrade a Spectrum-6 or later switch from Cumulus Linux 5.19 or earlier, the LAG hash randomizer is disabled after the upgrade unless the `switchd_misc.conf` file already sets `adaptive_routing.lag_hash_random_enable` to `TRUE`.
- A release earlier than 5.20 enables the LAG hash randomizer when the option is absent from the file.
{{%/notice%}}

### Link Utilization

Link utilization, when crossing a threshold, is one of the parameters in the adaptive routing decision. The default link utilization threshold percentage on an interface is 70. If you enable the adaptive routing `profile-custom`, you can change the percentage to a value between 1 and 100.

Link utilization is off by default; you must enable the global link utilization setting to use the link utilization thresholds set on adaptive routing interfaces. You cannot enable or disable link utilization for each interface.

{{%notice note%}}
- You can enable link utilization only when you enable the adaptive routing `profile-custom`.
{{%/notice%}}

{{< tabs "TabID624 ">}}
{{< tab "NVUE Commands ">}}

The following example enables link utilization and uses the default link utilization threshold percentage of 70:

```
cumulus@switch:~$ nv set router adaptive-routing link-utilization-threshold enabled
cumulus@switch:~$ nv config apply
```

The following example changes the link utilization threshold percentage to 100 on swp51 and enables link utilization:

```
cumulus@switch:~$ nv set interface swp51 router adaptive-routing link-utilization-threshold 100
cumulus@switch:~$ nv set router adaptive-routing link-utilization-threshold enabled
cumulus@switch:~$ nv config apply
```

Enabling or disabling link utilization reloads the `switchd` service.

{{< /tab >}}
{{< tab "Linux Commands ">}}

Edit the `/etc/cumulus/switchd.d/adaptive_routing.conf` file to set:
- `interface.<interface-id>.adaptive_routing.link_util_thresh` to a value between 1 and 100.
- `adaptive_routing.link_util_threshold_disabled` to TRUE.

```
cumulus@switch:~$ sudo nano /etc/cumulus/switchd.d/adaptive_routing.conf
## Global adaptive-routing enable/disable setting
adaptive_routing.enable = TRUE

## Global Link-utilization-threshold on/off
adaptive_routing.link_utilization_threshold_disabled = TRUE

## Per-port configuration
interface.swp51.adaptive_routing.enable = TRUE
interface.swp51.adaptive_routing.link_util_thresh = 100
```

Reload `switchd` with the `sudo systemctl reload switchd.service` command.

{{< /tab >}}
{{< /tabs >}}

### Example Configuration

{{< tabs "TabID693 ">}}
{{< tab "NVUE Commands ">}}

The following example enables adaptive routing on swp51 and swp52. Global link utilization is off (the default setting).

```
cumulus@switch:~$ nv set interface swp51 router adaptive-routing state enabled
cumulus@switch:~$ nv set interface swp52 router adaptive-routing state enabled
cumulus@switch:~$ nv config apply
```

The following example enables adaptive routing on swp51 and swp52, sets the link utilization threshold percentage to 100 on both swp51 and swp52, and enables global link utilization:

```
cumulus@switch:~$ nv set interface swp51 router adaptive-routing state enabled
cumulus@switch:~$ nv set interface swp52 router adaptive-routing state enabled
cumulus@switch:~$ nv set interface swp51 router adaptive-routing link-utilization-threshold 100
cumulus@switch:~$ nv set interface swp52 router adaptive-routing link-utilization-threshold 100
cumulus@switch:~$ nv set router adaptive-routing link-utilization-threshold enabled
cumulus@switch:~$ nv config apply 
```

{{< /tab >}}
{{< tab "Linux Commands ">}}

The following example enables adaptive routing on swp51 and swp52. Global link utilization is off (the default setting).

```
cumulus@switch:~$ sudo nano /etc/cumulus/switchd.d/adaptive_routing.conf
## Global adaptive-routing enable/disable setting
adaptive_routing.enable = TRUE

## Global Link-utilization-threshold on/off
adaptive_routing.link_utilization_threshold_disabled = FALSE

## Per-port configuration
interface.swp51.adaptive_routing.enable = TRUE
interface.swp51.adaptive_routing.link_util_thresh = 0
interface.swp52.adaptive_routing.enable = TRUE
interface.swp52.adaptive_routing.link_util_thresh = 0
...
```

Reload `switchd` with the `sudo systemctl reload switchd.service` command.

The following example enables adaptive routing on swp51 and swp52, sets the link utilization threshold percentage to 100 on both swp51 and swp52, and enables global link utilization.

```
cumulus@switch:~$ sudo nano /etc/cumulus/switchd.d/adaptive_routing.conf
## Global adaptive-routing enable/disable setting
adaptive_routing.enable = TRUE

## Global Link-utilization-threshold on/off
adaptive_routing.link_utilization_threshold_disabled = TRUE

## Per-port configuration
interface.swp51.adaptive_routing.enable = TRUE
interface.swp51.adaptive_routing.link_util_thresh = 100
interface.swp52.adaptive_routing.enable = TRUE
interface.swp52.adaptive_routing.link_util_thresh = 100

```

Reload `switchd` with the `sudo systemctl reload switchd.service` command.

{{< /tab >}}
{{< /tabs >}}

### Adaptive Routing Classification by DSCP

<!-- REVIEW: Drafted from the "FR5238474 AR DSCP Classification (PSP)" functional spec (FR 5238474, 5.20). The spec gives no quality label (Beta or GA); confirm. The spec describes no NVUE command: it says to provide ar_profile_custom.conf directly or as an NVUE flexible snippet, then select the custom profile with an existing NVUE command, which it writes as "nv set router adaptive-routing profile-custom". This page uses "nv set router adaptive-routing profile profile-custom"; confirm the syntax. The spec also says a customer-supplied custom file must carry the intended Spectrum-X (Spectrum-6) thresholds because the custom profile replaces the hardened grading profile; I wrote no threshold values. Delete this comment before publishing. -->

By default, Cumulus Linux treats a packet as adaptive routing eligible only when it is RoCEv2 traffic with the BTH.AR bit set (in the outer header or in the inner header of a VXLAN tunnel). When PSP or IPsec encrypts RDMA traffic, the BTH header moves into the encrypted payload, so the switch cannot see the bit and forwards the traffic with static ECMP instead of adaptive routing.

If the NIC copies the adaptive routing flag into the cleartext IP DSCP field, you can configure the DSCP values that identify adaptive routing eligible traffic. The switch then classifies a packet that matches a configured value as adaptive routing eligible, in addition to the existing BTH.AR classification. A packet that matches neither criterion uses static ECMP.

You configure two lists of DSCP values:

| Parameter | Description |
| --------- | ----------- |
| `ar.c.dscp` | The DSCP values of the outer IP header that make a packet adaptive routing eligible. |
| `ar.c.i.dscp` | The DSCP values of the inner IP header of a tunneled packet (VXLAN or IP-in-IP) that make a packet adaptive routing eligible. |

Each parameter takes a comma separated list of up to 64 values between 0 and 63. The default is an empty list, which disables DSCP classification. Both IPv4 and IPv6 packets match. The switch ignores whitespace around values and removes duplicate values with a warning. If a list has a value outside the range or more than 64 values, `switchd` rejects the custom profile, keeps the previous configuration, and logs an error.

DSCP classification requires a switch with the Spectrum-4 or later ASIC and the adaptive routing custom profile. Cumulus Linux reads the parameters only when you select `profile-custom`. There is no separate setting to enable the feature; DSCP classification is active when at least one list is not empty.

To configure DSCP classification, first {{<link url="#enable-adaptive-routing" text="enable adaptive routing" >}} and select the custom profile:

```
cumulus@switch:~$ nv set router adaptive-routing enable on
cumulus@switch:~$ nv set router adaptive-routing profile profile-custom
cumulus@switch:~$ nv config apply
```

Cumulus Linux reads the custom profile from the `/etc/cumulus/switchd.d/ar_profile_custom.conf` file. The following example matches outer DSCP values 21, 25, and 27, and inner DSCP values 29 and 31:

{{< tabs "TabID2380 ">}}
{{< tab "NVUE Commands ">}}

1. Create a flexible snippet in `yaml` format that sets `ar.c.dscp` and `ar.c.i.dscp`:

   ```
   cumulus@switch:~$ sudo nano /home/cumulus/ar-dscp.yaml
   - set:
       system:
         config:
           snippet:
             ar-dscp:
               file: "/etc/cumulus/switchd.d/ar_profile_custom.conf"
               content: |
                 ar.c.dscp = 21,25,27
                 ar.c.i.dscp = 29,31
   ```

2. Patch the configuration with the fully qualified path to the file:

   ```
   cumulus@switch:~$ nv config patch /home/cumulus/ar-dscp.yaml
   ```

3. Apply the configuration:

   ```
   cumulus@switch:~$ nv config apply
   ```

{{< /tab >}}
{{< tab "Linux Commands ">}}

Edit the `/etc/cumulus/switchd.d/ar_profile_custom.conf` file:

```
cumulus@switch:~$ sudo nano /etc/cumulus/switchd.d/ar_profile_custom.conf
ar.c.dscp = 21,25,27
ar.c.i.dscp = 29,31
```

Reload `switchd` with the `sudo systemctl reload switchd.service` command. The reload applies only the values that changed and does not affect forwarding.

{{< /tab >}}
{{< /tabs >}}

To add or remove values, edit the list and reload `switchd`. To check the configured values, read the following files:

```
cumulus@switch:~$ cat /cumulus/switchd/config/ar/c/dscp
21,25,27
cumulus@switch:~$ cat /cumulus/switchd/config/ar/c/i/dscp
29,31
```

<!-- REVIEW: The values shown above are my example output; the spec gives the file paths but no sample output. Also, the spec names a read-only node /cumulus/switchd/run/adaptive-routing/dscp_classification (applied lists, last error, and per-entry counters on Spectrum-4 and Spectrum-5) with no sample output; I did not document it. Capture real output before adding it. Delete this comment before publishing. -->

<!-- REVIEW: The ingress remark, packet trimming and TCAM bullets and the list rejection sentence above were added on the 16 Dec re-check from spec sections 1.3, 3.2, 5, 8.1 and 10.1. The spec lists no user-facing TCAM error text; the partial-apply behavior comes from the log table ("62 of 64 applied"). Confirm the TCAM wording with the owner. Delete this comment before publishing. -->

Adaptive routing DSCP classification has the following considerations:

- You list exact DSCP values, not a bit mask. The end-to-end map uses the lowest DSCP bit as the adaptive routing flag, but TCP also uses DSCP values 0 to 8, including odd values. List only the code points that mark adaptive routing traffic, such as 25, 33, and 49.
- Cumulus Linux supports adaptive routing profile 0 only. All DSCP matches use the same profile as the BTH.AR classification.
- Selecting the custom profile replaces the hardened grading profile with the profile 0 parameters in the file. The custom file must carry the thresholds you intend to use.
- DSCP is the only match criterion. You cannot combine DSCP with another field, such as a layer 4 port.
- On a Spectrum-6 switch, DSCP classification uses two of the four adaptive routing classifiers, so no further classifiers are available for other features while the lists are set.
- DSCP classification restores adaptive routing eligibility only. Functions that depend on the BTH header, such as BTH-based hashing, elephant flow detection keyed on the BTH, and RoCE validation, are not available for encrypted traffic.
- You are responsible for consistent DSCP marking on the NICs, and for the QoS trust and mapping of the DSCP values to the intended switch priority on every hop. When you set only `ar.c.dscp` on spine switches, keep the VXLAN DSCP encapsulation action at the default (`derive`).
- If an ingress QoS remark rule rewrites the DSCP value before adaptive routing classifies the packet, the rewritten value determines whether the packet is adaptive routing eligible.
- If you configure packet trimming or back-to-sender notification DSCP remarking, do not include the remark DSCP value in either list. The remark happens at egress, after the adaptive routing selection.
- On Spectrum-4 and Spectrum-5 switches, each configured DSCP value uses one entry in the shared ACL TCAM, up to 129 entries in total with the hash randomization entry. If the TCAM has no free entries, the switch applies the values it can and logs an error for the rest.
- A list that is not correct can make traffic that is not adaptive routing traffic eligible, which can reorder packets, or leave adaptive routing traffic on static ECMP. The switch has no data plane indication of wrongly marked traffic.
- Switches with the Spectrum-1, Spectrum-2, or Spectrum-3 ASIC do not support adaptive routing. These switches ignore the parameters and log a warning.
- Before you downgrade to a release that does not support DSCP classification, you do not need to remove the parameters; the earlier release ignores them and the traffic uses static ECMP. An ISSU downgrade is supported only when both lists are empty; otherwise, use a cold restart.

### ECMP Group Segregation

<!-- REVIEW: Drafted from the "Functional Specification for AR-ECMP group segregation for round-robin per ECMP, V2 (dynamic configuring without restarting switchd)" (FR 5346030, rev 2.0, Baorong Liu, CL 5.20). This replaces the hidden 5.19 block, which required a switchd restart and the ar.psm key alone. The spec states no quality level (Beta or GA); confirm. The spec contradicts itself on two points: (1) the round-robin value of ar.psm: its configuration table says 1 or 2 select round robin, while its Open Questions section and example file say 2 (with 1 "semi_rr, deprecated"); I used 2 because the code comment in the example file lists 2 as round_robin and 1 as deprecated. (2) What happens with ar.seg set and random-from-best port selection: the table says switchd rejects the setting, while integration test05 expects switchd to log an unsupported-config warning and use merge mode; I wrote the test behavior. The spec says a direct write of the FUSE nodes does not trigger a change; I documented reload only. The spec does not say whether the reload disrupts traffic; it requires only that nothing other than ar.psm and ar.seg change in the file. I wrote that the switch reprograms all next hop groups and added a maintenance window recommendation; confirm with the owner. The spec says the feature is "expected to work" on multi-ASIC switches; I made no multi-ASIC statement. Delete this comment before publishing. -->

{{%notice note%}}
ECMP group segregation is supported only on switches with the Spectrum-6 ASIC. Earlier ASICs always merge equivalent adaptive routing ECMP groups.
{{%/notice%}}

Adaptive routing can select an egress port in round-robin order, spraying packets across the ports in the group. The round-robin state for a group lives in the ASIC, and by default two adaptive routing ECMP groups that resolve to the same member ports share one hardware entry, and therefore one round-robin pointer. Their traffic distributions are correlated instead of independent. ECMP group segregation gives each adaptive routing ECMP group its own entry and its own round-robin pointer, which improves tail latency. Tail latency matters for AI training, where GPUs synchronize periodically and a single late packet stalls the whole cluster.

Segregation applies only to adaptive routing ECMP groups when adaptive routing uses round-robin port selection. Cumulus Linux continues to merge equivalent ECMP groups that are not adaptive routing eligible.

Segregation keeps apart the ECMP groups that the routing daemon already treats as distinct. Where the routing daemon merges routes into one nexthop group, the switch programs one adaptive routing group and segregation has no effect. To create a nexthop group for each origin, configure {{<link url="Optional-BGP-Configuration/#bgp-dc-prefix-independent-convergence" text="BGP DC prefix independent convergence">}} with `advertise-origin` on the leaf switches and `nhg-per-origin` on all switches.

#### Configure ECMP Group Segregation

There is no NVUE command for segregation. Cumulus Linux enables segregation when all of the following are true:

- Adaptive routing is enabled.
- The custom adaptive routing profile selects round-robin port selection with `ar.psm = 2`. The default value of `ar.psm` is `0` (random from best), which does not support segregation.
- `ar.seg` is `TRUE` in the custom adaptive routing profile. The default value of `ar.seg` is `FALSE`.

Cumulus Linux reads the profile from the `/etc/cumulus/switchd.d/ar_profile_custom.conf` file, so you configure it either by editing the file directly or by writing the file with an {{<link url="NVUE-Snippets/#flexible-snippets" text="NVUE flexible snippet">}}.

Before you configure segregation, {{<link url="#enable-adaptive-routing" text="enable adaptive routing">}} and select the custom profile with the `nv set router adaptive-routing profile profile-custom` command:

```
cumulus@switch:~$ nv set router adaptive-routing profile profile-custom
cumulus@switch:~$ nv config apply
```

{{< tabs "TabID2382 ">}}
{{< tab "NVUE Commands ">}}

1. Create a flexible snippet in `yaml` format that sets `ar.psm` to 2 and `ar.seg` to `TRUE`:

   ```
   cumulus@switch:~$ sudo nano /home/cumulus/ar-segregation.yaml
   - set:
       system:
         config:
           snippet:
             ar-segregation:
               file: "/etc/cumulus/switchd.d/ar_profile_custom.conf"
               content: |
                 ar.psm = 2
                 ar.seg = TRUE
   ```

2. Patch the configuration with the fully qualified path to the file:

   ```
   cumulus@switch:~$ nv config patch /home/cumulus/ar-segregation.yaml
   ```

3. Apply the configuration:

   ```
   cumulus@switch:~$ nv config apply
   ```

4. Reload `switchd`:

   ```
   cumulus@switch:~$ sudo systemctl reload switchd.service
   ```

{{< /tab >}}
{{< tab "Linux Commands ">}}

Edit the `/etc/cumulus/switchd.d/ar_profile_custom.conf` file:

```
cumulus@switch:~$ sudo nano /etc/cumulus/switchd.d/ar_profile_custom.conf
ar.psm = 2
ar.seg = TRUE
```

Reload `switchd` with the `sudo systemctl reload switchd.service` command.

{{< /tab >}}
{{< /tabs >}}

To return to merged grouping, set `ar.seg` to `FALSE` (or set `ar.psm` to `0`) and reload `switchd`.

{{%notice warning%}}
You do not need to restart `switchd` to change the grouping mode. When the grouping mode changes, the reload programs the new mode and reprograms every nexthop group, which moves the routes that use them to new ECMP entries. NVIDIA recommends that you make the change during a maintenance window.

- The reload changes the grouping mode only when you change `ar.psm` or `ar.seg`. Do not change other settings in the file in the same reload.
- Writing the `/cumulus/switchd/config/ar/seg` or `/cumulus/switchd/config/ar/psm` files directly does not change the grouping mode.
- Do not change the grouping mode as part of an ISSU upgrade. ISSU fails when the grouping mode changes during the reconfiguration stage.
{{%/notice%}}

If you set `ar.seg` to `TRUE` but the port selection is not round-robin, or you change only one of the two settings, the switch stays in merge mode. If a reload leaves `ar.seg` set to `TRUE` while the port selection is random from best, the switch returns to merge mode and logs a warning.

The `nhg_update_ecmp_sharing_enable` setting in the `/etc/cumulus/switchd.d/switchd_misc.conf` file also affects grouping. If you set it to `FALSE`, which turns off ECMP sharing, the switch keeps segregation mode even when `ar.seg` is `FALSE`.

Segregation consumes more hardware group table entries than merging, because equivalent groups no longer share an entry. On a Spectrum-6 switch in a standard two-level fat tree, the table is large enough for every destination group, including during an ISSU upgrade, when only half the table is available.

The `nv show router adaptive-routing` command does not show the grouping mode. To check the grouping mode the switch uses, read the `/cumulus/switchd/run/adaptive_routing/ar_ecmp_segregation` file, which shows `TRUE` when the switch uses segregation and `FALSE` when it uses merge mode. To check the configured value, read the `/cumulus/switchd/config/ar/seg` file:

```
cumulus@switch:~$ cat /cumulus/switchd/run/adaptive_routing/ar_ecmp_segregation
FALSE
cumulus@switch:~$ cat /cumulus/switchd/config/ar/seg
FALSE
```

### Show Adaptive Routing Settings

To show adaptive routing settings, run the `nv show router adaptive-routing` command:

```
cumulus@leaf01:mgmt:~$ nv show router adaptive-routing
                            operational   applied
--------------------------  ------------  -------
state                       enabled       enabled
```

To show adaptive routing configuration for an interface, run the `nv show interface <interface-id> router adaptive-routing`.

### Adaptive Routing Eligibility Counters

<!-- REVIEW: First drafted from the VT test plan for FR 4904179, then checked on 16 Dec against the "AR Eligibility Counters Functional Specification" (rev 0.2 draft, Jon Harrison). The command, gNMI path, and metric names match the spec, which still calls them proposals pending YANG working group review, so treat them as unverified. The spec states no quality level (Beta or GA); confirm. The spec leaves two items open: whether the feature is enabled by default (it is off by default now, and the default might change after a performance measurement), and the forwarding and latency impact, which is not measured yet. The sample show output below is adapted from the spec examples; capture real output on a switch. The spec contradicts itself on the OTEL export setting: its telemetry section says "nv set system telemetry ai-ethernet-stats export state enabled", while its architecture section and the resolution of its OTEL open issue say "adaptive-routing-stats export" under a new category. I used ai-ethernet-stats, which matches the Open Telemetry Export page; confirm. The spec does not mention multi-ASIC switches; the multi-ASIC note below comes from the test plan. Delete this comment before publishing. -->

Adaptive routing eligibility counters show the proportion of received RoCEv2 packets that the adaptive routing classifier marks as eligible for adaptive routing, for each interface and switch priority. Use the counters to find NICs that do not mark packets on a switch where adaptive routing is on globally.

The counters count received RoCEv2 packets (UDP destination port 4791) and split the count by the adaptive routing classifier mark:
- Eligible packets are packets that the classifier marks for adaptive routing. This includes packets that the classifier marks by the BTH.AR bit and, if you use {{<link url="#adaptive-routing-classification-by-dscp" text="DSCP classification">}}, packets that the classifier marks by DSCP value.
- Ineligible packets are RoCEv2 packets that the classifier does not mark.

Counting does not change forwarding. A rising counter does not show that the switch sprayed the packet. Enabling the counters on an interface does not enable adaptive routing on that interface. You must enable adaptive routing globally before you enable the counters.

To enable the counters on an interface, run the `nv set interface <interface-id> router adaptive-routing eligibility-counters state enabled` command. The default is `disabled`.

The following example enables the counters on swp1:

```
cumulus@leaf01:mgmt:~$ nv set interface swp1 router adaptive-routing eligibility-counters state enabled
cumulus@leaf01:mgmt:~$ nv config apply
```

You can set the following global options. The options apply to every interface where you enable the counters:

| Option | Description |
| ------ | ----------- |
| `nv set router adaptive-routing eligibility-counters ineligible-packets enabled`<br>`nv set router adaptive-routing eligibility-counters ineligible-packets disabled` | Counts ineligible packets. The default is `enabled`. |
| `nv set router adaptive-routing eligibility-counters eligible-packets enabled`<br>`nv set router adaptive-routing eligibility-counters eligible-packets disabled` | Counts eligible packets. The default is `disabled`. |
| `nv set router adaptive-routing eligibility-counters switch-priority <0-7 list>` | Sets the switch priorities to count, for example `3,4`. The default is `3`. |
| `nv set router adaptive-routing eligibility-counters header` | Sets the header to match. You can specify `outer`, which matches UDP destination port 4791 in the outer header, `inner`, which matches the inner UDP destination port 4791, or `both`, which matches either header. A packet matches only one header. The default is `outer`. |

To count packets in both marking states, enable both `eligible-packets` and `ineligible-packets`.

When you change an option or disable and enable the counters on an interface, the switch recreates the counters and the hardware counts start at 0.

To show the counters, run the `nv show router adaptive-routing eligibility-counters` command for the switch, or the `nv show interface <interface-id> router adaptive-routing eligibility-counters` command for an interface. The output includes the status of the counters (`active`, `resource-exhausted`, or `install-failed`), the time of the last clear, the count for each switch priority, and, when you count both marking states, the eligible percent. The switch show output also lists the interfaces where you enable the counters and the totals for the active interfaces.

The following example shows the counters for swp2 when you count both marking states:

<!-- REVIEW: This output is adapted from the functional specification example (hostname, prompt, and values); the spec marks the format as an example. Capture real output on a switch. Delete this comment before publishing. -->

```
cumulus@leaf01:mgmt:~$ nv show interface swp2 router adaptive-routing eligibility-counters
                 operational           applied
---------------  --------------------  -------
state            enabled
status           active
last-clear-time  2026-11-04T10:15:00Z

Switch priority  Eligible packets  Ineligible packets  Eligible %
---------------  ----------------  ------------------  ----------
3                921486999         2104443             99.8
```

To reset the displayed counts, run the `nv action clear router adaptive-routing eligibility-counters` command for the switch, or the `nv action clear interface <interface-id> router adaptive-routing eligibility-counters` command for an interface. The clear action affects the NVUE show output only; gNMI and OTEL continue to report the raw hardware counters.

The switch exports the counters with OTEL and gNMI when you enable telemetry export with the `nv set system telemetry ai-ethernet-stats export state enabled` command. Refer to {{<link url="New-and-Updated-Telemetry-Metrics" text="New and Updated Telemetry Metrics">}}.

{{%notice note%}}
- Eligibility counters require a switch with the Spectrum-4 ASIC or later. The switch refuses the configuration on Spectrum-3 and earlier switches.
- You can enable the counters on physical interfaces only. The switch refuses the configuration on bonds, bond members, subinterfaces, `lo`, and `eth0`.
- The switch refuses the configuration if adaptive routing is off globally, or if you disable both eligible and ineligible counting.
- Outer and inner header matches share one counter, and IPv4 and IPv6 packets share one counter. The output has no separate series for each header or address family.
- Counters are for each switch. On a multi-ASIC switch, each ASIC has its own counters; there is no total for the whole system.
- If the switch cannot install the counters, because ACL resources are exhausted, the interface status shows `resource-exhausted` or `install-failed`, and the switch does not report a count of 0.
- Warm boot (ISSU) preserves the counters and the NVUE baseline from the clear action. A `switchd` restart or reboot recreates the counters and the counts start at 0. Telemetry can show a gap while `switchd` restarts; the first value after the gap includes the packets received during the upgrade.
- The counters are for debugging and initial network setup. NVIDIA recommends that you enable them on demand and disable them when you finish, not permanently. Each enabled interface uses ACL and flow counter resources that user ACLs also use, and the counters add an ingress ACL lookup on the interface. Each interface uses one ACL rule for each combination of counted switch priority, marking state, and header, from 1 rule with the default options up to 8 rules. Enabling or disabling the counters on one interface does not reset the counts on other interfaces.
- The totals in the switch show output include only interfaces where you enable the counters and the status is `active`. The totals cover the whole switch only if you enable the counters on every host-facing interface.
- The counters do not count traffic that the switch cannot identify as RoCEv2, such as PSP encrypted traffic. To count packets for a specific DSCP value, use a user ACL.
- With the default options, the telemetry output has no series for eligible packets because the counters count ineligible packets only.
- The eligibility counters use an ingress ACL. The switch evaluates this ACL before user ACLs, so a user ACL that later drops a packet does not stop the count.
{{%/notice%}}

## Considerations

### IPv6 Next Hop Preference

Cumulus Linux uses IPv6 link-local addresses as BGP next hops when receiving a route with both link-local and global next hops. To configure a BGP peering to prefer global next hop addresses, configure the `ipv6-nexthop-prefer-global` option in an inbound route map applied to the peer. Use this configuration when there are multiple BGP peerings to the same router with adaptive routing enabled, or multiple peerings to the same router on interfaces that share the same MAC address or physical interface. Refer to {{<link url="Route-Filtering-and-Redistribution/#set-ipv6-prefer-global" text="Set IPv6 Prefer Global">}}.
