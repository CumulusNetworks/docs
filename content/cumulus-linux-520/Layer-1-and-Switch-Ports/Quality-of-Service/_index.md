---
title: Quality of Service
author: NVIDIA
weight: 320
right_toc_levels: 2
---

This section refers to frames for all internal QoS functionality. Unless explicitly stated, the actions are independent of layer 2 frames or layer 3 packets.

Cumulus Linux supports several different <span class="a-tooltip">[QoS](## "Quality of Service")</span> features and standards including:
- <span class="a-tooltip">[COS](## "Class of Service")</span> and <span class="a-tooltip">[DSCP](## "Differentiated Services Code Point")</span> marking and remarking
- Shaping and policing
- Egress traffic scheduling (802.1Qaz, Enhanced Transmission Selection (ETS))
- Flow control with IEEE Link Pause and <span class="a-tooltip">[PFC](## "Priority Flow Control")</span>, and congestion control with <span class="a-tooltip">[ECN](## "Explicit Congestion Notification")</span>
- {{<link title="RDMA over Converged Ethernet - RoCE" text="Lossless and lossy RoCE ">}}

Cumulus Linux uses two configuration files for QoS:
- `/etc/cumulus/datapath/qos/qos_features.conf` includes all standard QoS configuration, such as marking, shaping and flow control.
- `/etc/mlx/datapath/qos/qos_infra.conf` includes all platform specific configurations, such as buffer allocations and [Alpha values](https://enterprise-support.nvidia.com/s/article/understanding-the-alpha-parameter-in-the-buffer-configuration-of-mellanox-spectrum-switches).

## switchd and QoS

When you run **Linux commands** to configure QoS, you must apply QoS changes to the ASIC with the following command:

```
cumulus@switch:~$ sudo systemctl reload switchd.service
```

Unlike the `restart` command, the `reload switchd.service` command does not impact traffic forwarding except when the `qos_infra.conf` file changes, or when the switch [pauses frames](#link-pause) or controls [priority flow](#priority-flow-control-pfc), which require modifications to the ASIC buffer and might result in momentary packet loss.

NVUE reloads the `switchd` service automatically. You do **not** have to run the `reload switchd.service` command to apply changes when configuring QoS with NVUE commands.

## Classification

When a frame or packet arrives on the switch, Cumulus Linux maps it to an internal COS (switch priority) value. This value never writes to the frame or packet but classifies and schedules traffic internally through the switch.

You can define which values are `trusted`: 802.1p, DSCP, or both.

The following table describes the default classifications for various frame and switch priority configurations:

| Setting | VLAN Tagged? | IP or Non-IP | Result |
| ------------------------------------------ | ------ | ---- | ---- |
| PCP (802.1p) | Yes | IP | Accept incoming 802.1p marking. |
| PCP (802.1p)| Yes | Non-IP | Accept incoming 802.1p  marking. |
| PCP (802.1p)| No | IP | Use the default priority setting. |
| PCP (802.1p)| No | Non-IP | Use the default priority setting. |
| DSCP | Yes | IP | Accept incoming DSCP IP header marking. |
| DSCP | Yes | Non-IP | Use the default priority setting. |
| DSCP | No | IP | Accept incoming DSCP IP header marking. |
| DSCP | No | Non-IP | Use the default priority setting. |
| PCP (802.1p) and DSCP | Yes | IP | Accept incoming DSCP IP header marking. |
| PCP (802.1p) and DSCP | Yes | Non-IP | Accept incoming 802.1p marking. |
| PCP (802.1p) and DSCP | No | IP | Accept incoming DSCP IP header marking. |
| PCP (802.1p) and DSCP | No | Non-IP | Use the default priority setting. |
| port | Either | Either | Ignore any existing markings and use the default priority setting. |

- If you use NVUE to configure QoS, you define which values are `trusted` with the `nv set qos mapping <profile> trust l2` command (802.1p) or the `nv set qos mapping <profile> trust l3` command (DSCP) .
- If you use Linux commands to configure QoS, you define which values are `trusted` in the `/etc/cumulus/datapath/qos/qos_features.conf` file by configuring the `traffic.packet_priority_source_set` setting to `802.1p` or `dscp`.
<!-- vale off -->
### Trust 802.1p Marking
<!-- vale on -->
To trust 802.1p marking:

{{< tabs "TabID97 ">}}
{{< tab "NVUE Commands ">}}

When 802.1p (`l2`) is `trusted`, Cumulus Linux classifies these ingress 802.1p values to switch priority values:

|Switch Priority |802.1p (PCP) |
| ----------- | ---------- |
|0 |0|
|1 |1|
|2 |2|
|3 |3|
|4 |4|
|5 |5|
|6 |6|
|7 |7|

The PCP number is the incoming 802.1p marking; for example PCP 0 maps to switch priority 0.

To change the default profile to map PCP 0 to switch priority 4:

```
cumulus@switch:~$ nv set qos mapping default-global trust l2
cumulus@switch:~$ nv set qos mapping default-global pcp 0 switch-priority 4 
cumulus@switch:~$ nv config apply
```

You can map multiple PCP values to the same switch priority value. For example, to map PCP values 2, 3, and 4 to switch priority 0:

```
cumulus@switch:~$ nv set qos mapping default-global trust l2 
cumulus@switch:~$ nv set qos mapping default-global pcp 2,3,4 switch-priority 0
cumulus@switch:~$ nv config apply
```

If you configure the trust to be `l2` but do not specify any PCP to switch priority mappings, Cumulus Linux uses the default values.

To show the ingress 802.1p mapping for the default profile, run the `nv show qos mapping default-global pcp` command. To show the PCP mapping for a specific switch priority in the default profile, run the `nv show qos mapping default-global pcp <value>` command. The following example shows that PCP 0 maps to switch priority 4:

```
cumulus@switch:~$ nv show qos mapping default-global pcp 0
                 operational  applied  description
---------------  -----------  -------  ------------------------
switch-priority  4            4        Internal Switch Priority
```

{{< /tab >}}
{{< tab "Linux Commands ">}}

In the `/etc/cumulus/datapath/qos/qos_features.conf` file, set `traffic.packet_priority_source_set = [802.1p]`.

When 802.1p marking is `trusted`, the following lines classify ingress 802.1p values to switch priority (internal COS) values:

```
traffic.cos_0.priority_source.8021p = [0]
traffic.cos_1.priority_source.8021p = [1]
traffic.cos_2.priority_source.8021p = [2]
traffic.cos_3.priority_source.8021p = [3]
traffic.cos_4.priority_source.8021p = [4]
traffic.cos_5.priority_source.8021p = [5]
traffic.cos_6.priority_source.8021p = [6]
traffic.cos_7.priority_source.8021p = [7]
```

The `traffic.cos_` number is the switch priority value; for example 802.1p 0 maps to switch priority 0.

To map 802.1p 4 to switch priority 0, configure the `traffic.cos_0.priority_source.8021p` setting to 4.

```
traffic.cos_0.priority_source.8021p = [4]
```

You can map multiple values to the same switch priority value. For example, to map 802.1p values 0, 1, and 2 to switch priority 0:

```
traffic.cos_0.priority_source.8021p = [0, 1, 2]
```

You can also choose not to use a switch priority value. This example does not use switch priority values 3 and 4.

```
traffic.cos_0.priority_source.8021p = [0]
traffic.cos_1.priority_source.8021p = [1]
traffic.cos_2.priority_source.8021p = [2,3,4]
traffic.cos_3.priority_source.8021p = []
traffic.cos_4.priority_source.8021p = []
traffic.cos_5.priority_source.8021p = [5]
traffic.cos_6.priority_source.8021p = [6]
traffic.cos_7.priority_source.8021p = [7]
```

{{< /tab >}}
{{< /tabs >}}

To apply a custom profile to specific interfaces, see [Port Groups](#port-groups).

### Trust DSCP

To trust ingress DSCP markings:

{{< tabs "TabID138 ">}}
{{< tab "NVUE Commands ">}}

If DSCP (`l3`) is `trusted`, Cumulus Linux classifies these ingress DSCP values to switch priority values:

| Switch Priority | Ingress DSCP |
|------------- | ------------ |
| 0 | [0,1,2,3,4,5,6,7]|
| 1 | [8,9,10,11,12,13,14,15]|
| 2 | [16,17,18,19,20,21,22,23]|
| 3 | [24,25,26,27,28,29,30,31]|
| 4 | [32,33,34,35,36,37,38,39]|
| 5 | [40,41,42,43,44,45,46,47]|
| 6 | [48,49,50,51,52,53,54,55]|
| 7 | [56,57,58,59,60,61,62,63]|

The DSCP number is the ingress DSCP value; for example DSCP 0 through 7 maps to switch priority 0.

To change the default profile to map ingress DSCP 22 to switch priority 4:

```
cumulus@switch:~$ nv set qos mapping default-global trust l3 
cumulus@switch:~$ nv set qos mapping default-global dscp 22 switch-priority 4 
cumulus@switch:~$ nv config apply
```

You can map multiple ingress DSCP values to the same switch priority value. For example, to change the default profile to map ingress DSCP values 10, 21, and 36 to switch priority 0:

```
cumulus@switch:~$ nv set qos mapping default-global trust l3 
cumulus@switch:~$ nv set qos mapping default-global dscp 10,21,36 switch-priority 0
cumulus@switch:~$ nv config apply
```

If you configure the trust to be `l3` but do not specify any DSCP to switch priority mappings, Cumulus Linux uses the default values.

To show the DSCP mapping in the default profile, run the `nv show qos mapping default-global dscp` command. To show the DSCP mapping for a specific switch priority in the default profile, run the `nv show qos mapping default-global dscp <value>` command. The following example shows that DSCP 22 maps to switch priority 4:

```
cumulus@switch:~$ nv show qos mapping default-global dscp 22
                 operational  applied  description
---------------  -----------  -------  ------------------------
switch-priority  4            4        Internal Switch Priority
```

{{< /tab >}}
{{< tab "Linux Commands ">}}

In the `/etc/cumulus/datapath/qos/qos_features.conf` file, configure `traffic.packet_priority_source_set = [dscp]`.

If DSCP is `trusted`, the following lines classify ingress DSCP values to switch priority (internal COS) values:

```
traffic.cos_0.priority_source.dscp = [0,1,2,3,4,5,6,7]
traffic.cos_1.priority_source.dscp = [8,9,10,11,12,13,14,15]
traffic.cos_2.priority_source.dscp = [16,17,18,19,20,21,22,23]
traffic.cos_3.priority_source.dscp = [24,25,26,27,28,29,30,31]
traffic.cos_4.priority_source.dscp = [32,33,34,35,36,37,38,39]
traffic.cos_5.priority_source.dscp = [40,41,42,43,44,45,46,47]
traffic.cos_6.priority_source.dscp = [48,49,50,51,52,53,54,55]
traffic.cos_7.priority_source.dscp = [56,57,58,59,60,61,62,63]
```

{{% notice note %}}
The `#` in the configuration file is a comment. By default, the file comments out the `traffic.cos_*.priority_source.dscp` lines.  
You must uncomment them for them to take effect.  
{{% /notice %}}

The `traffic.cos_` number is the switch priority value; for example DSCP values 0 through 7 map to switch priority 0. To map ingress DSCP 22 to switch priority 4, configure the `traffic.cos_4.priority_source.dscp` setting.

```
traffic.cos_4.priority_source.dscp = [22]
```

You can map multiple ingress DSCP values to the same switch priority value. For example, to map ingress DSCP values 10, 21, and 36 to switch priority 0:

```
traffic.cos_0.priority_source.dscp = [10,21,36]
```

You can also choose not to use an switch priority value. This example does not use switch priority values 3 and 4:

```
traffic.cos_0.priority_source.dscp = [0,1,2,3,4,5,6,7]
traffic.cos_1.priority_source.dscp = [8,9,10,11,12,13,14,15]
traffic.cos_2.priority_source.dscp = [16,17,18,19,20,21,22,23,24,25,26,27,28,29,30,31]
traffic.cos_3.priority_source.dscp = []
traffic.cos_4.priority_source.dscp = []
traffic.cos_5.priority_source.dscp = [40,41,42,43,44,45,46,47,32,33,34,35,36,37,38,39]
traffic.cos_6.priority_source.dscp = [48,49,50,51,52,53,54,55]
traffic.cos_7.priority_source.dscp = [56,57,58,59,60,61,62,63]
```

{{< /tab >}}
{{< /tabs >}}

To apply a custom DSCP profile to specific interfaces, see [Port Groups](#port-groups).

### Trust Port

You can assign all traffic to a switch priority regardless of the ingress marking.

{{< tabs "TabID183 ">}}
{{< tab "NVUE Commands ">}}

The following commands assign all traffic to switch priority 3 regardless of the ingress marking.

```
cumulus@switch:~$ nv set qos mapping default-global trust port 
cumulus@switch:~$ nv set qos mapping default-global port-default-sp 3 
cumulus@switch:~$ nv config apply
```

To show the switch priority setting in the default profile for all traffic regardless of the ingress marking, run the `nv show qos mapping default-global` command:

```
cumulus@switch:~$ nv show qos mapping default-global
                 operational  applied  description
---------------  -----------  -------  ----------------------------
port-default-sp  3            3        Port Default Switch Priority
trust            port         port     Port Trust configuration
```

{{< /tab >}}
{{< tab "Linux Commands ">}}

In the `/etc/cumulus/datapath/qos/qos_features.conf` file, configure `traffic.packet_priority_source_set = [port]`.

The `traffic.port_default_priority` setting defines the switch priority that all traffic uses.

{{< /tab >}}
{{< /tabs >}}

To apply a custom profile to specific interfaces, see [Port Groups](#port-groups).

## Mark and Remark Traffic

You can mark or remark traffic in two ways:

- Use ingress COS or DSCP to remark an existing 802.1p COS or DSCP value to a new value.
- Use [iptables](#policy-based-marking) to match packets and set 802.1p COS or DSCP values (policy-based marking).

<!-- vale off -->
### 802.1p or DSCP for Marking
<!-- vale on -->

To enable global remarking of 802.1p, DSCP or both 802.1p and DSCP values:

{{< tabs "TabID383 ">}}
{{< tab "NVUE Commands">}}

To remark switch priority 0 to egress 802.1p 4

```
cumulus@switch:~$ nv set qos remark default-global rewrite l2
cumulus@switch:~$ nv set qos remark default-global switch-priority 0 pcp 4
cumulus@switch:~$ nv config apply
```

To remark switch priority 0 to egress DSCP 22:

```
cumulus@switch:~$ nv set qos remark default-global rewrite l3
cumulus@switch:~$ nv set qos remark default-global switch-priority 0 dscp 22
cumulus@switch:~$ nv config apply
```

You can remap multiple switch priority values to the same external 802.1p or DSCP value. For example, to map switch priority 1 and 2 to 802.1p 3:

```
cumulus@switch:~$ nv set qos remark default-global rewrite l2
cumulus@switch:~$ nv set qos remark default-global switch-priority 1 pcp 3
cumulus@switch:~$ nv set qos remark default-global switch-priority 2 pcp 3
cumulus@switch:~$ nv config apply
```

To map switch priority 1 and 2 to DSCP 40:

```
cumulus@switch:~$ nv set qos remark default-global rewrite l3
cumulus@switch:~$ nv set qos remark default-global switch-priority 1 dscp 40
cumulus@switch:~$ nv set qos remark default-global switch-priority 2 dscp 40
cumulus@switch:~$ nv config apply
```

To show global remarking configuration, run the `nv show qos remark default-global` command:

```
cumulus@switch:~$ nv show qos remark default-global
         operational  applied
-------  -----------  -------
rewrite  l2           l2

SP->PCP/DSCP mapping configuration
=====================================
    switch-priority  pcp  dscp
    ---------------  ---  ----
    0                0    0
    1                7    8
    2                2    16
    3                3    24
    4                4    32
    5                5    40
    6                6    48
    7                7    56
```

To show global remarking configuration for a specific interface, run the `nv show interface <interface-id> qos remark` command:

```
cumulus@switch:~$ nv show interface swp5 qos remark
         operational  applied
-------  -----------  -------
rewrite  l2

SP->PCP/DSCP remark configuration
====================================
    switch-priority  pcp  dscp
    ---------------  ---  ----
    0                0    0
    1                1    8
    2                2    16
    3                3    24
    4                4    32
    5                5    40
    6                6    48
    7                7    56
```

{{%notice note%}}
When you configure global QoS remarking with `default-global`, the `nv show interface <interface-id> qos remark` command displays the default PCP and DSCP mappings derived from SDK defaults; however, the `nv show qos remark default-global` command only displays the PCP and DSCP mappings if you configure them.
{{%/notice%}}

{{< /tab >}}
{{< tab "Linux Commands ">}}

In the `/etc/cumulus/datapath/qos/qos_features.conf` file, modify the `traffic.packet_priority_remark_set` value to `[802.1p]`, `[dscp]` or `[802.1p,dscp]`. For example, to enable the remarking of only 802.1p values:

```
traffic.packet_priority_remark_set = [802.1p]
```

You remark 802.1p or DSCP with the `priority_remark.8021p` or `priority_remark.dscp` setting. The switch priority (internal `cos_`) value determines the egress 802.1p or DSCP remarking. For example, to remark switch priority 0 to egress 802.1p 4:

```
traffic.cos_0.priority_remark.8021p = [4]
```

To remark switch priority 0 to egress DSCP 22:

```
traffic.cos_0.priority_remark.dscp = [22]
```

{{% notice note %}}
The `#` in the configuration file is a comment. The file comments out the `traffic.cos_*.priority_remark.8021p` and the `traffic.cos_*.priority_remark.dscp` lines by default. You must uncomment them to set the configuration.
{{% /notice %}}

You can remap multiple switch priority values to the same external 802.1p or DSCP value. For example, to map switch priority 1 and 2 to 802.1p 3:

```
traffic.cos_1.priority_remark.8021p = [3]
traffic.cos_2.priority_remark.8021p = [3]
```

To map switch priority 1 and 2 to DSCP 40:

```
traffic.cos_1.priority_remark.dscp = [40]
traffic.cos_2.priority_remark.dscp = [40]
```

{{< /tab >}}
{{< /tabs >}}

To apply a custom profile to specific interfaces, see [Port Groups](#remarking).
<!-- vale off -->
### Policy-based Marking
<!-- vale on -->
Cumulus Linux supports ACLs through `ebtables`, `iptables` or `ip6tables` for _egress_ packet marking and remarking.

Cumulus Linux uses `ebtables` to mark layer 2, 802.1p COS values.
Cumulus Linux uses `iptables` to match IPv4 traffic and `ip6tables` to match IPv6 traffic for DSCP marking.

{{% notice info %}}
For more information on configuring and applying ACLs, refer to {{<link title="Access Control List Configuration" text="Access Control List Configuration" >}}.
{{% /notice %}}

#### Mark Layer 2 COS

You must use `ebtables` to match and mark layer 2 bridged traffic. You can match traffic with any supported ebtables rule.

To set the new 802.1p COS value when traffic matches, use `-A FORWARD -o <interface-id> -j setqos --set-cos <value>`.

{{% notice info %}}
You can only set COS on a *per-egress interface* basis. Cumulus Linux does not support `ebtables` based matching on ingress.
{{% /notice %}}

The configured action always has the following conditions:
- The rule is always part of the `FORWARD` chain.
- The interface (`<interface-id>`) is a physical swp port.
- The *jump* action is always `setqos` (lowercase).
- The `--set-cos` value is a 802.1p COS value between 0 and 7.

For example, to set traffic leaving interface `swp5` to 802.1p COS value `4`:

```
-A FORWARD -o swp5 -j setqos --set-cos 4
```

#### Mark Layer 3 DSCP

You must use `iptables` (for IPv4 traffic) or `ip6tables` (for IPv6 traffic) to match and mark layer 3 traffic.

You can match traffic with any supported iptable or ip6tables rule.
To set the new COS or DSCP value when traffic matches, use `-A FORWARD -o <interface-id> -j SETQOS [--set-dscp <value> | --set-cos <value> | --set-dscp-class <name>]`.

The configured action always has the following conditions:
- The rule is always configured as part of the `FORWARD` chain.
- The interface (`<interface-id>`) is a physical swp port.
- The *jump* action is always `SETQOS` (uppercase).

You can configure COS markings with `--set-cos` and a value between 0 and 7 (inclusive).

You can use only one of `--set-dscp` or `--set-dscp-class`.  
`--set-dscp` supports decimal or hex DSCP values between 0 and 77.
`--set-dscp-class` supports standard DSCP naming, described in [RFC3260](https://datatracker.ietf.org/doc/html/rfc3260), including `ef`, `be`, CS and AF classes.

{{%notice note%}}
You can specify either `--set-dscp` or `--set-dscp-class`, but not both.
{{%/notice%}}

For example, to set traffic leaving interface swp5 to DSCP value `32`:

```
-A FORWARD -o swp5 -j SETQOS --set-dscp 32
```

To set traffic leaving interface swp11 to DSCP class value `CS6`:

```
-A FORWARD -o swp11 -j SETQOS --set-dscp-class cs6
```

## Flow Control

Flow control influences data transmission to manage congestion along a network path.

Cumulus Linux supports the following flow control mechanisms:
- Link pause (IEEE 802.3x), sends specialized ethernet frames to an adjacent layer 2 switch to stop or *pause* **all** traffic on the link during times of congestion.
- Priority Flow Control (PFC), which is an upgrade of link pause that IEEE 802.1bb defines, extends the pause frame concept to act on each switch priority value instead of an entire link. A PFC pause frame indicates to the peer which specific switch priority value to pause, while other switch priority values or queues continue transmitting.

{{%notice note%}}
You cannot configure link pause and PFC on the same port.
{{%/notice%}}

### Flow Control Buffers

Before configuring link pause or PFC, configure the buffer pool memory allocated for lossless and lossy flows. The following example sets each to fifty percent:

{{< tabs "TabID445 ">}}
{{< tab "NVUE Commands">}}

```
cumulus@switch:~$ nv set qos traffic-pool default-lossless memory-percent 50
cumulus@switch:~$ nv set qos traffic-pool default-lossy memory-percent 50
cumulus@switch:~$ nv config apply
```

{{%notice note%}}
Cumulus Linux allocates 100% of the buffer memory to the default-lossy traffic pool by default. The total memory allocation across pools must not exceed 100%.
{{%/notice%}}

{{< /tab >}}
{{< tab "Linux Commands ">}}

Edit the following lines in the `/etc/mlx/datapath/qos/qos_infra.conf` file:

1. Modify the existing `ingress_service_pool.0.percent` and `egress_service_pool.0.percent` buffer allocation. Change the existing ingress setting to `ingress_service_pool.0.percent = 50`. Change the existing egress setting to `egress_service_pool.0.percent = 50`.

2. Add the following lines to create a new `service_pool`, set `flow_control` to the service pool, and define buffer reservations:

```
ingress_service_pool.1.percent = 50.0
ingress_service_pool.1.mode = 1
egress_service_pool.1.percent = 50.0
egress_service_pool.1.mode = 1
egress_service_pool.1.infinite_flag = TRUE
#
flow_control.ingress_service_pool = 1
flow_control.egress_service_pool = 1
#
port.service_pool.1.ingress_buffer.reserved = 0
port.service_pool.1.ingress_buffer.dynamic_quota = ALPHA_1
port.service_pool.1.egress_buffer.uc.reserved = 0
port.service_pool.1.egress_buffer.uc.dynamic_quota = ALPHA_INFINITY
#
flow_control.ingress_buffer.dynamic_quota = ALPHA_1
flow_control.egress_buffer.reserved = 0
flow_control.egress_buffer.dynamic_quota = ALPHA_INFINITY
```

{{< /tab >}}
{{< /tabs >}}

### Link Pause

Link pause is an older flow control mechanism that causes all traffic on a link between two switches, or between a host and switch, to stop transmitting during times of congestion. Link pause starts and stops depending on buffer congestion. You configure link pause on a per-direction, per-interface basis. You can receive pause frames to stop the switch from transmitting when requested, send pause frames to request neighboring devices to stop transmitting, or both.

{{% notice note %}}
- NVIDIA recommends that you use Priority Flow Control (PFC) instead of link pause.
- Before configuring link pause, you must first modify the switch buffer allocation. Refer to {{<link title="#Flow Control Buffers" text="Flow Control Buffers">}}.
{{% /notice %}}

{{% notice warning %}}
Link pause buffer calculation is a complex topic that IEEE 802.1Q-2012 defines. This attempts to incorporate the delay between signaling congestion and the reception of the signal by the neighboring device. This calculation includes the delay that the PHY and MAC layers (interface delay) introduce as well as the distance between end points (cable length).

Incorrect cable length settings can cause wasted buffer space (triggering congestion too early) or packet drops (congestion occurs before flow control activates).
{{% /notice %}}

The following example configuration:
- Creates a profile (port group) called `my_pause_ports`.
- Enables sending pause frames and disables receiving pause frames.
- Sets the cable length to 50 meters.
- Sets link pause on swp1 through swp4, and swp6.

{{% notice note %}}
Cumulus Linux also includes frame transmission start and stop threshold, and port buffer settings. NVIDIA recommends that you do not change these settings but, instead, let Cumulus Linux configure the settings dynamically. Only change the threshold and buffer settings if you are an advanced user who understands the buffer configuration requirements for lossless traffic to work seamlessly.
{{% /notice %}}

{{< tabs "TabID495 ">}}
{{< tab "NVUE Commands">}}

```
cumulus@switch:~$ nv set qos link-pause my_pause_ports tx enable
cumulus@switch:~$ nv set qos link-pause my_pause_ports rx disable
cumulus@switch:~$ nv set qos link-pause my_pause_ports cable-length 50
cumulus@switch:~$ nv set interface swp1-4,swp6 qos link-pause profile my_pause_ports
cumulus@switch:~$ nv config apply
```

To show the link pause settings for a profile, run the `nv show qos link-pause <profile>` command

{{< /tab >}}
{{< tab "Linux Commands ">}}

Uncomment and edit the `link_pause` section of the `/etc/cumulus/datapath/qos/qos_features.conf` file.

```
link_pause.port_group_list = [my_pause_ports]
link_pause.my_pause_ports.port_set = swp1-swp4,swp6
link_pause.my_pause_ports.port_buffer_bytes = 25000
link_pause.my_pause_ports.xoff_size = 10000
link_pause.my_pause_ports.xon_delta = 2000
link_pause.my_pause_ports.rx_enable = false
link_pause.my_pause_ports.tx_enable = true
link_pause.my_pause_ports.cable_length = 10
```

To process pause frames, you must enable link pause on the specific interfaces.

{{< /tab >}}
{{< /tabs >}}

### Priority Flow Control (PFC)

Priority flow control extends the capabilities of link pause by the frames for a specific 802.1p value instead of stopping all traffic on a link. If a switch supports PFC and receives a PFC pause frame for a given 802.1p value, the switch stops transmitting frames from that queue, but continues transmitting frames for other queues.

You use PFC with {{<link title="RDMA over Converged Ethernet - RoCE" text="RDMA over Converged Ethernet - RoCE">}}. The RoCE section provides information to specifically deploy PFC and ECN for RoCE environments.

{{% notice note %}}
Before configuring PFC, first modify the switch buffer allocation according to {{<link title="#Flow Control Buffers" text="Flow Control Buffers">}}.
{{% /notice %}}

{{% notice warning %}}
PFC buffer calculation is a complex topic defined in IEEE 802.1Q-2012, which attempts to incorporate the delay between signaling congestion and receiving the signal by the neighboring device. This calculation includes the delay that the PHY and MAC layers (called the interface delay) introduce as well as the distance between end points (cable length).  
Incorrect cable length settings cause wasted buffer space (triggering congestion too early) or packet drops (congestion occurs before flow control activates).
{{% /notice %}}

To apply PFC settings on all ports, modify the default PFC profile (`default-global`).

The following example modifies the default profile and configures:
- PFC on egress queue 0.
- Enables sending pause frames and disables receiving pause frames.
- The cable length to 50 meters.

{{% notice note %}}
Cumulus Linux also includes frame transmission start and stop threshold, and port buffer settings. NVIDIA recommends that you do not change these settings but, instead, let Cumulus Linux configure the settings dynamically. Only change the threshold and buffer settings if you are an advanced user who understands the buffer configuration requirements for lossless traffic to work seamlessly.
{{% /notice %}}

{{< tabs "TabID535 ">}}
{{< tab "NVUE Commands ">}}

```
cumulus@switch:~$ nv set qos pfc default-global switch-priority 0 
cumulus@switch:~$ nv set qos pfc default-global tx enable 
cumulus@switch:~$ nv set qos pfc default-global rx disable 
cumulus@switch:~$ nv set qos pfc default-global cable-length 50
cumulus@switch:~$ nv config apply
```

{{< /tab >}}
{{< tab "Linux Commands ">}}

Edit the `priority flow control` section of the `/etc/cumulus/datapath/qos/qos_features.conf` file.

```
pfc.port_group_list = [default-global]
pfc.default-global.port_set = allports
pfc.default-global.cos_list = [0]
pfc.default-global.port_buffer_bytes = 25000
pfc.default-global.xoff_size = 10000
pfc.default-global.xon_delta = 2000
pfc.default-global.tx_enable = true
pfc.default-global.rx_enable = false
pfc.default-global.cable_length = 50
```

{{< /tab >}}
{{< /tabs >}}

To apply a custom profile to specific interfaces, see [Port Groups](#pfc).

To show the PFC settings for the default profile, run the `nv show qos pfc default-global` command:

```
cumulus@switch:~$ nv show qos pfc default-global
                          operational  applied 
------------------------  -----------  ------- 
cable-length              105          105     
small-packet-probability               60
tx                        enable       enable
rx                        enable       enable
[switch-priority]         3            3
```

To show the PFC settings for an interface, run the `nv show interface <interface-id> qos pfc` command:

```
cumulus@switch:~$ nv show interface swp1-5 qos pfc
                 operational  applied 
---------------  -----------  ------- 
xoff-threshold   18.94 KB 
xon-threshold    18.94 KB 
port-buffer      35.25 KB 
cable-length     100 
tx               enable 
rx               enable 
switch-priority  3 
small-packet-probability 60 
```

### PFC Receive Only

<!-- REVIEW: Drafted from the "Functional Specification PFC with Tx Disabled and Rx Enabled" (rev 0.1, 23 Nov 2026, Uday Kumar Talluri, CL 5.20). The spec gives no quality label (Beta or GA); confirm. The spec says the relaxation applies only when every configured PFC profile under "nv set qos pfc" has tx explicitly disabled; it does not say whether the default-global profile, which has tx enabled by default, counts as a configured profile. If it does, the example below also needs "nv set qos pfc default-global tx disable". Confirm and test. The spec lists no sample output and no error text for the rejected cases; I wrote none. The spec says it applies on every platform where PFC is supported; I stated no platform limits. Delete this comment before publishing. -->

A PFC profile that sets `tx` to `disable` and `rx` to `enable` makes the switch honor PFC pause frames from the peer on the configured switch priorities, but never send them. Because the switch never sends pause frames, it does not need lossless headroom or a lossless service pool for these priorities. You do not need to configure a lossless traffic pool (`default-lossless` or `roce-lossless`), advanced lossless buffers, or RoCE lossless mode (`lossless` or `lossless-single-ipool`) to apply a receive only profile.

The following example creates a receive only PFC profile for switch priority 3 and applies it to swp1:

{{< tabs "TabID2660 ">}}
{{< tab "NVUE Commands ">}}

```
cumulus@switch:~$ nv set qos pfc rx-only-pfc switch-priority 3
cumulus@switch:~$ nv set qos pfc rx-only-pfc tx disable
cumulus@switch:~$ nv set qos pfc rx-only-pfc rx enable
cumulus@switch:~$ nv set interface swp1 qos pfc profile rx-only-pfc
cumulus@switch:~$ nv config apply
```

{{< /tab >}}
{{< /tabs >}}

{{%notice note%}}
- You must explicitly set `tx` to `disable`. A profile that does not set `tx` keeps the default of `enable` and requires a lossless pool.
- If any PFC profile on the switch has `tx` enabled, the lossless pool requirement applies to the whole switch, even when other profiles are receive only.
- If you change the `tx` setting of a receive only profile to `enable`, `nv config apply` fails unless you configure a lossless pool, advanced lossless buffers, or RoCE lossless mode first.
- Link pause profiles are not affected and continue to require the flow control service pool.
- The switch honors pause frames only if the peer sends them. For a receive only profile, the `nv show interface <interface-id> qos pfc counters` output shows received pause frames and always shows 0 transmitted pause frames.
- A receive only profile provides no back-pressure protection for traffic that enters this switch.
- If you downgrade to a release earlier than 5.20 while a receive only PFC profile is configured and there is no lossless pool, the earlier release rejects the configuration. Before you downgrade, configure a lossless pool or remove the receive only profile.
{{%/notice%}}

### Lossless Headroom Based on Small Packet Probability

Cumulus Linux calculates the headroom size for lossless priority groups based on the assumption that all packets are small (64 bytes). The switch assumes a 100 percent probability of such packets arriving at line rate. As a result, the configured headroom is often larger than necessary, as traffic typically consists of a mix of packet sizes.

To enable more accurate headroom calculations, providing for better buffer allocation and improved shared buffer utilization, you can configure the probability of small packets on ports applied with a {{<link url="#priority-flow-control-(pfc)" text="priority flow control profile">}}. Based on the configured small packet probability, `switchd` calculates the headroom reservation required for the lossless priority group.

{{< tabs "TabID679 ">}}
{{< tab "NVUE Commands ">}}

To configure the probability of small packets for PFC, run the `nv set qos pfc <profile> small-packet-probability <percent>` command. To configure a profile for PFC, refer to {{<link url="#priority-flow-control-(pfc)" text="priority flow control">}}.

The following command sets the small packet probability for all ports in the PFC `default-global` profile to 60 percent.

```
cumulus@switch:~$ nv set qos pfc default-global small-packet-probability 60
cumulus@switch:~$ nv config apply
```
<!--
To configure the probability of small packets for link pause, run the `nv set qos link-pause <profile> small-packet-probability <percent>` command. To configure a profile for link pause, refer to {{<link url="#link-pause" text="Link Pause">}}.

The following command sets the small packet probability for all ports in the link pause `default-global` profile to 60 percent.

```
cumulus@switch:~$ nv set qos link-pause default-global small-packet-probability 60
cumulus@switch:~$ nv config apply
```
-->
{{< /tab >}}
{{< tab "Linux Commands ">}}

To configure the probability of small packets for PFC, edit the `priority flow control` section of the `/etc/cumulus/datapath/qos/qos_features.conf` file.

```
pfc.default-global.small_packet_probability = 60
```
<!--
To configure the probability of small packets for link pause, edit the `link-pause` section of the `/etc/cumulus/datapath/qos/qos_features.conf` file.

```
link-pause.default-global.small_packet_probability = 60
```
-->
{{< /tab >}}
{{< /tabs >}}

To show the PFC small packet probability setting for a profile, run the `nv show qos pfc <profile-id>` command. To show the PFC small packet probability setting for an interface, run the `nv show interface <interface-id> qos pfc` command.

```
cumulus@switch:~$ nv show qos pfc default-global
                          operational  applied
------------------------  -----------  -------
cable-length              100          100    
small-packet-probability  40           40     
tx                        enable       enable 
rx                        enable       enable 
[switch-priority]         3            3
```

### PFC Watchdog

PFC watchdog detects and mitigates pause storms on PFC-enabled ports.

In lossless Ethernet, the switch sends PFC PAUSE frames to instruct the link partner to pause sending packets on a traffic class. This back pressure might propagate across the network and, if it persists, can cause the network to stop forwarding traffic. PFC watchdog detects abnormal back pressure caused by receiving an excessive number of pause frames and disables PFC temporarily.

When a lossless queue receives a pause storm from its link partner and the queue is in a paused state for a certain period of time, PFC watchdog mitigates the pause storm. The watchdog stops processing received pause frames on every switch priority corresponding to the traffic class that detects the storm and discards new incoming packets to this egress queue.

The watchdog continues to count pause frames received on the port. If there are no pause frames received in any polling interval period, it restores the PFC configuration on the port and stops dropping packets.

PFC watchdog also detects and mitigates pause storms on link pause-enabled ports. The watchdog configuration for link pause-enabled ports is the same as the configuration for PFC-enabled ports. For a link pause-enabled port, the watchdog stops processing received pause frames on the egress port that detects the storm and discards new incoming packets to all egress queues on the port until congestion diminishes.

{{%notice note%}}
- PFC watchdog only works for lossless traffic queues.
- You can only configure PFC watchdog on a port with PFC (or link pause) configuration.
- You can only enable PFC watchdog on a physical interface (swp).
- You cannot enable the watchdog on a bond (for example, bond0) but you can enable the watchdog on a port that is a member of a bond (for example, swp1).
{{%/notice%}}

To enable PFC watchdog:

{{< tabs "TabID694 ">}}
{{< tab "NVUE Commands ">}}

Enable PFC watchdog on the interfaces where you enable PFC:

```
cumulus@switch:~$ nv set interface swp1 qos pfc-watchdog
cumulus@switch:~$ nv set interface swp3 qos pfc-watchdog
cumulus@switch:~$ nv config apply
```

To disable PFC watchdog, run the `nv unset interface <interface-id> qos pfc-watchdog` command or the `nv set interface <interface-id> qos pfc-watchdog state disabled` command.

{{< /tab >}}
{{< tab "Linux Commands ">}}

Edit the `PFC Watchdog Configuration` section of the `/etc/cumulus/datapath/qos/qos_features.conf` file, then reload `switchd`.

```
...
# PFC Watchdog Configuration
# Add the port to the port_group_list where you want to enable PFC Watchdog
# It will enable PFC Watchdog on all the traffic-class corresponding to
# the lossless switch-priority configured on the port.
pfc_watchdog.port_group_list = [pfc_wd_port_group]
pfc_watchdog.pfc_wd_port_group.port_set = swp1,swp2
...
```

```
cumulus@switch:~$ sudo systemctl reload switchd
```

{{< /tab >}}
{{< /tabs >}}

You can control the PFC watchdog polling interval and how many polling intervals the PFC watchdog must wait before it mitigates the storm condition. The default polling interval is 100 milliseconds. You can specify a value between 100 and 5000. The default number of polling intervals is 3. You can specify a value between 1 and 1000.

The following example sets the PFC watchdog polling interval to 200 milliseconds and the number of polling intervals to 5:

{{< tabs "TabID712 ">}}
{{< tab "NVUE Commands ">}}

```
cumulus@switch:~$ nv set qos pfc-watchdog polling-interval 200
cumulus@switch:~$ nv set qos pfc-watchdog robustness 5
cumulus@switch:~$ nv config apply
```

{{< /tab >}}
{{< tab "Linux Commands ">}}

Edit the `/etc/cumulus/switchd.conf` file to set the `pfc_wd.poll_interval` parameter and the `pfc_wd.robustness` parameter.

```
...
# PFC Watchdog poll interval (in msec)
#pfc_wd.poll_interval = 200

# PFC Watchdog robustness (# of iterations)
#pfc_wd.robustness = 5
...
```

Run the following commands to apply the configuration:

```
cumulus@switch:~$ echo 5 > /cumulus/switchd/config/pfc_wd/robustness
cumulus@switch:~$ echo 200 > /cumulus/switchd/config/pfc_wd/poll_interval
```

{{< /tab >}}
{{< /tabs >}}

PFC watchdog distinguishes a real deadlock from steady-state congestion. Instead of declaring a deadlock from received pause alone, the watchdog evaluates up to three conditions in each polling interval and requires every enabled condition to be true before it counts a detection hit:

- The egress queue occupancy is above `transmit-queue-threshold`.
- The number of frames the queue transmits in the interval is at or below `tx-frames-threshold`.
- The received pause duration in the interval is above the threshold derived from `rx-pause-duration multiplier`.

Each condition has its own state parameter. When you disable a condition, the watchdog ignores it. A queue that is both occupied and unable to transmit while it receives sustained pause is deadlocked; a queue that continues to transmit is congested but still making progress.

Recovery works the same way. The watchdog requires `recovery-interval` consecutive polling intervals in which received pause frames stay at or below `rx-pause-threshold` before it restores the port.

The following table shows the detection and recovery parameters:

| Parameter | Default | Range | Description |
|---|---|---|---|
| `recovery-interval` | 2 | 1-1000 | Consecutive recovery hits the watchdog requires before it restores the port. |
| `rx-pause-threshold` | 0 | 0-100000 | Maximum received pause frames in a polling interval for that interval to count as a recovery hit. |
| `rx-pause-duration state` | enabled | enabled, disabled | Whether the watchdog evaluates the pause duration condition. |
| `rx-pause-duration multiplier` | 9900 | 1-9999 | Pause duration threshold, as a fraction (multiplier divided by 10000) of the polling interval. |
| `tx-frames-threshold state` | enabled | enabled, disabled | Whether the watchdog evaluates the transmitted frames condition. |
| `tx-frames-threshold value` | 0 | 0-100000 | Maximum frames transmitted in a polling interval for that interval to count as a detection hit. |
| `transmit-queue-threshold state` | disabled | enabled, disabled | Whether the watchdog evaluates the queue occupancy condition. |
| `transmit-queue-threshold percent` | 0 | 0-100 | Minimum egress queue occupancy, as a percentage, for that interval to count as a detection hit. |

{{%notice note%}}
- You can only enable `transmit-queue-threshold` when the polling interval is greater than 300 milliseconds.
- The default multiplier of 9900 sets the pause duration threshold to 99 percent of the polling interval. With the default polling interval of 100 milliseconds, the watchdog counts a detection hit when it receives more than 99 milliseconds of pause in that interval.
{{%/notice%}}

The following example enables all three detection conditions, sets the queue occupancy threshold to 10 percent, sets the transmitted frames threshold to 10, and requires five consecutive clean intervals before recovery:

{{< tabs "TabID2001 ">}}
{{< tab "NVUE Commands ">}}

```
cumulus@switch:~$ nv set qos pfc-watchdog polling-interval 400
cumulus@switch:~$ nv set qos pfc-watchdog transmit-queue-threshold state enabled
cumulus@switch:~$ nv set qos pfc-watchdog transmit-queue-threshold percent 10
cumulus@switch:~$ nv set qos pfc-watchdog tx-frames-threshold state enabled
cumulus@switch:~$ nv set qos pfc-watchdog tx-frames-threshold value 10
cumulus@switch:~$ nv set qos pfc-watchdog rx-pause-duration state enabled
cumulus@switch:~$ nv set qos pfc-watchdog rx-pause-duration multiplier 9900
cumulus@switch:~$ nv set qos pfc-watchdog rx-pause-threshold 0
cumulus@switch:~$ nv set qos pfc-watchdog recovery-interval 5
cumulus@switch:~$ nv config apply
```

{{< /tab >}}
{{< tab "Linux Commands ">}}

```
cumulus@switch:~$ echo 400 > /cumulus/switchd/config/pfc_wd/poll_interval
cumulus@switch:~$ echo 1 > /cumulus/switchd/config/pfc_wd/tx_queue_occupancy_threshold_enabled
cumulus@switch:~$ echo 10 > /cumulus/switchd/config/pfc_wd/tx_queue_occupancy_threshold
cumulus@switch:~$ echo 1 > /cumulus/switchd/config/pfc_wd/tx_frames_threshold_enabled
cumulus@switch:~$ echo 10 > /cumulus/switchd/config/pfc_wd/tx_frames_threshold
cumulus@switch:~$ echo 1 > /cumulus/switchd/config/pfc_wd/rx_pause_duration_enabled
cumulus@switch:~$ echo 9900 > /cumulus/switchd/config/pfc_wd/rx_pause_duration_multiplier
cumulus@switch:~$ echo 0 > /cumulus/switchd/config/pfc_wd/rx_pause_threshold
cumulus@switch:~$ echo 5 > /cumulus/switchd/config/pfc_wd/restoration_time
```

{{< /tab >}}
{{< /tabs >}}

To show the PFC watchdog parameters and their applied values, run the `nv show qos pfc-watchdog` command:

```
cumulus@switch:~$ nv show qos pfc-watchdog
                          operational  applied
------------------------  -----------  --------------
polling-interval                       0:00:00.100000
robustness                             10
recovery-interval                      111
rx-pause-threshold                     100
transmit-queue-threshold
  state                                enabled
  percent                                10
tx-frames-threshold
  state                                enabled
  value                                100
rx-pause-duration
  state                                enabled
  multiplier                           99
```

To show an individual parameter, run the `nv show qos pfc-watchdog <parameter>` command. For example, run the `nv show qos pfc-watchdog rx-pause-duration` command:

```
cumulus@switch:~$ nv show qos pfc-watchdog rx-pause-duration
            operational  applied
----------  -----------  -------
state                    enabled
multiplier               99
```

To show if PFC watchdog is on and to show the status for each traffic class, run the `nv show interface <interface-id> qos pfc-watchdog` command:

<!-- REVIEW: Drafted from the "PFC Watchdog and Queue Telemetry Export (xAI)" functional spec (rev 0.2, 2026-12-07; FR 4856490). Output, column names and the UTC timestamp format come from the spec; replace with captured output. The spec shows the status values as pfc-wd-queue-ok and pfc-wd-queue-deadlock and the state line as "state enable enable"; I used OK, DEADLOCK and "enabled" to match the rest of this page. Confirm. Rev 0.2 removes the recovery-count column that rev 0.1 proposed. The command reads data from prometheus-sdk-stats.service (spec open item OI-9). The design is not approved. Delete this comment before publishing. -->

```
cumulus@switch:~$ nv show interface swp1 qos pfc-watchdog
                 operational  applied 
---------------  -----------  ------- 
state            enabled      enabled 

PFC WD Status 
=========================== 
    traffic-class  Deadlock Count  Status    Last Detection Time   Last Recovery Time 
    -------------  --------------  --------  --------------------  -------------------- 

    0              0               OK        never                 never 
    1              3               OK        2026-12-07T09:12:40Z  2026-12-07T09:12:52Z 
    2              2               DEADLOCK  2026-12-07T09:14:05Z  2026-12-07T09:13:11Z 
    3              0               OK        never                 never 
    4              0               OK        never                 never 
    5              0               OK        never                 never 
    6              0               OK        never                 never 
    7              0               OK        never                 never 
```

The output shows:
- `Deadlock Count` is the number of times the traffic class entered the deadlock state (PFC watchdog mitigation) since you enabled PFC watchdog or last cleared the count.
- `Status` is the PFC watchdog status of the traffic class.
- `Last Detection Time` is the UTC time of the last deadlock detection.
- `Last Recovery Time` is the UTC time that the traffic class last left the deadlock state.

The switch shows `never` for the last detection and recovery times if the traffic class has not entered or left the deadlock state since you enabled PFC watchdog or since `switchd` started. The `nv show interface <interface-id> qos pfc-watchdog -o json` command shows these times with the `last-detection-time` and `last-recovery-time` keys.

The switch resets the deadlock count when you disable PFC watchdog on the interface, when `switchd` restarts or the switch reboots, and when you clear the count.

The `nv show interface <interface-id> qos pfc-watchdog` command requires the `prometheus-sdk-stats.service` to be active, whether or not you enable PFC watchdog telemetry export. If the service is not active, the command fails with the message `Unable to fetch PFC watchdog status. The prometheus-sdk-stats.service is not active.`

To show PFC watchdog data for a specific traffic class, run the `nv show interface <interface-id> qos pfc-watchdog status <traffic-class>` command.

To clear the PFC watchdog `deadlock-count` on an interface, run the `nv action clear interface <interface-id> qos pfc-watchdog deadlock-count` command. If a traffic class is in the deadlock state when you run the command, the switch sets its `deadlock-count` to 1; otherwise, it sets the count to 0. Clearing the count does not reset the last detection and last recovery times.

To export the PFC watchdog status, deadlock count, and last detection and recovery times with OTEL or gNMI, refer to {{<link url="Open-Telemetry-Export/#pfc-watchdog-statistics" text="PFC Watchdog Statistics">}}.

## Congestion Control (ECN)

Explicit Congestion Notification (ECN) is an end-to-end layer 3 congestion control protocol. Defined by RFC 3168, ECN relies on bits in the IPv4 header Traffic Class to signal congestion conditions. ECN requires one or both server endpoints to support ECN to be effective.

Instead of signaling to adjacent devices to stop transmitting during times of buffer congestion, ECN sets the ECN bits of the transit IPv4 or IPv6 header to indicate to end hosts that congestion might occur. As a result, the sending hosts reduce their sending rate until the transit switch no longer sets ECN bits.

You use ECN with {{<link title="RDMA over Converged Ethernet - RoCE" text="RDMA over Converged Ethernet - RoCE">}}. The RoCE section describes how to deploy PFC and ECN for RoCE environments.

ECN operates by having a transit switch that marks packets between two end hosts.
1. The transmitting host indicates it is ECN-capable by setting the ECN bits in the outgoing IP header to `01` or `10`
2. If the buffer of a transit switch is greater than the configured minimum threshold of the buffer, the switch remarks the ECN bits to `11` indicating *Congestion Encountered* or *CE*.
3. The receiving host marks any reply packets, like a TCP-ACK, as CE (`11`).
4. The original transmitting host reduces its transmission rate.
5. When the switch buffer congestion falls below the configured minimum threshold of the buffer, the switch stops remarking ECN bits, setting them back to `01` or `10`.
6. A receiving host reflects this new ECN marking in the next reply so that the transmitting host resumes sending at normal speeds.

The default profile (`default-global`) enables ECN by default on egress queue 0 for all ports with the following settings:
- A minimum buffer threshold of 150000 bytes. Random ECN marking starts when buffer congestion crosses this threshold and ECN marking probability ramps up as the queue depth increases towards the maximum threshold value.
- A maximum buffer threshold of 1500000 bytes. Cumulus Linux marks all ECN-capable packets when buffer congestion crosses this threshold.
- Random Early Detection (RED) disabled. ECN prevents packet drops in the network due to congestion by signaling hosts to transmit less. However, if congestion continues after ECN marking, packets drop after the switch buffer is full. By default, Cumulus Linux tail-drops packets when the buffer is full. You can enable RED to drop packets that are in the queue randomly instead of always dropping the last arriving packet. This might improve overall performance of TCP based flows.

The following example commands change the default ECN profile that applies to all ports. The commands enable ECN on egress queue 4, 5, and 7, set the minimum buffer threshold to 40000 and the maximum buffer threshold to 200000, and enable RED.

{{< tabs "TabID480 ">}}
{{< tab "NVUE Commands ">}}

```
cumulus@switch:~$ nv set qos congestion-control default-global traffic-class 4,5,7 min-threshold 40000
cumulus@switch:~$ nv set qos congestion-control default-global traffic-class 4,5,7 max-threshold 200000 
cumulus@switch:~$ nv set qos congestion-control default-global traffic-class 4,5,7 red enable
cumulus@switch:~$ nv config apply
```

The following example disables ECN bit marking in the default profile for all ports.

```
cumulus@switch:~$ nv set qos congestion-control default-global traffic-class 0 ecn disable
cumulus@switch:~$ nv config apply
```

To show the ECN settings for the default profile, run the `nv show qos congestion-control default-global` command:

```
cumulus@switch:~$ nv show qos congestion-control default-global
    operational  applied  description
--  -----------  -------  -----------

ECN Configurations
=====================
    traffic-class  ECN     RED     Min Th   Max Th    Probability
    -------------  ------  ------  -------  --------  -----------
    4              enable  enable  40000 B  200000 B  100
    5              enable  enable  40000 B  200000 B  100
    7              enable  enable  40000 B  200000 B  100
```

To show the ECN settings in the default profile for a specific egress queue, run the `nv show qos congestion-control default-global traffic-class <value>` command:

```
cumulus@switch:~$ nv show qos congestion-control default-global traffic-class 4 
               operational  applied   description
-------------  -----------  --------  -----------------------------------
ecn            enable       enable    Early Congestion Notification State
max-threshold  200000 B     200000 B  Maximum Threshold (in bytes)
min-threshold  40000 B      40000 B   Minimum Threshold (in bytes)
probability    100          100       Probability
red            enable       enable    Random Early Detection State
```

{{< /tab >}}
{{< tab "Linux Commands ">}}

Edit the `Explicit Congestion Notification` section of the `/etc/cumulus/datapath/qos/qos_features.conf` file.

```
default_ecn_red_conf.egress_queue_list = [4,5,7]
default_ecn_red_conf.ecn_enable = true
default_ecn_red_conf.red_enable = true
default_ecn_red_conf.min_threshold_bytes = 40000
default_ecn_red_conf.max_threshold_bytes = 200000
default_ecn_red_conf.probability = 100
```

To disable ECN bit marking, set `ecn_enable` to false. The following example disables ECN bit marking in the default profile for all ports.

```
...
default_ecn_red_conf.ecn_enable = false 
...
```

{{< /tab >}}
{{< /tabs >}}

To apply a custom ECN profile to specific interfaces, see [Port Groups](#ecn).

### Dynamic ECN

Dynamic ECN is a congestion marking mechanism optimized for high-performance traffic, where bursty traffic requires immediate congestion signals to prevent buffer exhaustion. This feature provides extremely fast and aggressive feedback to mitigate microbursts and sudden congestion by triggering ECN marking based on the percentage of available shared buffer instead of static byte thresholds.

{{%notice note%}}
- Cumulus Linux supports dynamic ECN on switches with Spectrum-4 and later.
- ECN marking probability has a hardware granularity of one percent; effective probabilities below one percent do not produce any marking.
{{%/notice%}}

To configure dynamic ECN, determine which traffic classes carry loss-sensitive or bursty traffic (such as RoCE on traffic class 3), determine the percentage of dynamic buffer allowance you want to trigger congestion marking, then set dynamic ECN:
- Set the dynamic ECN mode to `relative` for the `default-global` profile to apply system-wide default settings or for a custom profile for specific port groups. The default value is `absolute`.

  When you set dynamic ECN mode to `relative`, the switch hardware ignores any configured byte-based thresholds. The ASIC begins marking traffic based on percentage thresholds relative to the dynamically allocated buffer allowance of the traffic class, which is continuously recalculated based on current buffer usage and pool occupancy.

  When you set dynamic ECN mode to `absolute`, the switch hardware ignores percentage-based thresholds. The ASIC marks traffic using the configured absolute byte thresholds, which the switch treats as fixed limits.

- Configure the minimum ECN marking threshold as a percentage (0 through 100) of the dynamic buffer allowance. The switch marks packets when queue occupancy exceeds this percentage. The default value is 0.
- Configure the maximum ECN marking threshold as a percentage (0 through 100) of the dynamic buffer allowance. The value must be greater than or equal to the minimum threshold percent. The default value is 100.
<!--
{{%notice note%}}
To maintain statistical integrity and prevent mixing `absolute` mark counts with `relative` mark counts in historical data, Cumulus Linux resets ECN counters for the affected traffic class to zero for any mode transition.
{{%/notice%}}
-->
The following commands set dynamic ECN mode to `relative` for the default profile, configure the minimum ECN marking threshold to 20 percent and the maximum ECN marking threshold to 80 percent.

{{%notice note%}}
You can set both absolute and relative mode in the same configuration when applied on different traffic classes.
{{%/notice%}}

{{< tabs "TabID936 ">}}
{{< tab "NVUE Commands ">}}

```
cumulus@switch:~$ nv set qos congestion-control default-global traffic-class 3 mode relative
cumulus@switch:~$ nv set qos congestion-control default-global traffic-class 3 min-threshold-percent 20 
cumulus@switch:~$ nv set qos congestion-control default-global traffic-class 3 max-threshold-percent 80 
cumulus@switch:~$ nv config apply
```

To disable dynamic ECN, set the mode to `absolute` with the `nv set qos congestion-control <profile> traffic-class <traffic-class> mode absolute` command. Reconfigure the {{<link title="#congestion-control-(ecn)" text="byte thresholds">}} if you do not want to use the default values.

```
cumulus@switch:~$ nv set qos congestion-control default-global traffic-class 3 mode absolute
cumulus@switch:~$ nv config apply
```

{{< /tab >}}
{{< tab "Linux Commands ">}}

Edit the `Default ECN configuration` section of the `/etc/cumulus/datapath/qos/qos_features.conf` file to add relative mode, and the minimum and maximum threshold percentages.

```
# Default ECN configuration
# Relative Mode (Dynamic) for TC [3]
# ---------------------------------------------------------
default_ecn_red_conf@1.egress_queue_list = [3]
default_ecn_red_conf@1.ecn_enable = true
default_ecn_red_conf@1.red_enable = true
# Mode Setting
default_ecn_red_conf@1.mode = relative
# Byte Thresholds (Ignored/Zero)
default_ecn_red_conf@1.min_threshold_bytes = 0
default_ecn_red_conf@1.max_threshold_bytes = 0
# Percent Thresholds (Active)
default_ecn_red_conf@1.min_threshold_percent = 20
default_ecn_red_conf@1.max_threshold_percent = 80
default_ecn_red_conf@1.probability = 100
```

The following example sets relative mode for traffic class 3 and absolute mode for traffic class 4 and 5:

```
#Default ECN configuration
# Block 1: Relative Mode (Dynamic) for TC [3]
# ---------------------------------------------------------
default_ecn_red_conf@1.egress_queue_list = [3]
default_ecn_red_conf@1.ecn_enable = true
default_ecn_red_conf@1.red_enable = true
# Mode Setting
default_ecn_red_conf@1.mode = relative
# Byte Thresholds (Ignored/Zero)
default_ecn_red_conf@1.min_threshold_bytes = 0
default_ecn_red_conf@1.max_threshold_bytes = 0
# Percent Thresholds (Active)
default_ecn_red_conf@1.min_threshold_percent = 20
default_ecn_red_conf@1.max_threshold_percent = 80
default_ecn_red_conf@1.probability = 100

# Block 2: Absolute Mode (Legacy) for TC [4,5]
# ---------------------------------------------------------
default_ecn_red_conf@2.egress_queue_list = [4,5]
default_ecn_red_conf@2.ecn_enable = true
default_ecn_red_conf@2.red_enable = true
# Mode Setting
default_ecn_red_conf@2.mode = absolute
# Byte Thresholds (Active)
default_ecn_red_conf@2.min_threshold_bytes = 150000
default_ecn_red_conf@2.max_threshold_bytes = 1500000
# Percent Thresholds (Ignored/Zero)
default_ecn_red_conf@2.min_threshold_percent = 0
default_ecn_red_conf@2.max_threshold_percent = 0
default_ecn_red_conf@2.probability = 100
```

{{< /tab >}}
{{< /tabs >}}

To show dynamic ECN configuration in the default profile, run the `nv show qos congestion-control default-global` command:

```
cumulus@switch:~$ nv show qos congestion-control default-global 
ECN Configurations 
===================== 
  traffic-class  Mode      ECN     RED     Min Th     Max Th   Min Th %  Max Th %  Probability
  -------------  --------  ------  ------  ---------  -------  --------  --------  -----------     
  0              relative  enable  enable  0 Bytes    0 Bytes  35        80        2
  3              absolute  enable  enable  143.05 KB  1.40 MB  0         0         2
```

To show dynamic ECN configuration for an interface, run the `nv show interface <interface-id> qos congestion-control` command:

```
cumulus@switch:~$ nv show interface swp1 qos congestion-control 
ECN configuration for Interface: swp1 
======================================================================= 
  traffic-class  ECN     RED      Mode       Min Th     Max Th     Min Th %   Max Th %   Probability 
  -------------  ------  -------  ---------  ---------  ---------  ---------  ---------  ----------- 
  0              enable  disable  relative   0 B        0 B        10          90          100     
  3              enable  disable  relative   0 B        0 B        10          90          100 
```

## Egress Queues

Cumulus Linux supports eight egress queues to provide different classes of service. By default switch priority values map directly to the matching egress queue. For example, switch priority value 0 maps to egress queue 0.

You can remap queues by changing the switch priority value to the corresponding queue value. You can map multiple switch priority values to a single egress queue.

{{% notice note %}}
You do not have to assign all egress queues.
{{% /notice %}}

The following command examples assign switch priority 2 to egress queue 7:

{{< tabs "TabID580 ">}}
{{< tab "NVUE Commands ">}}

```
cumulus@switch:~$ nv set qos egress-queue-mapping default-global switch-priority 2 traffic-class 7
cumulus@switch:~$ nv config apply
```

NVUE only supports the `default-global` profile.

To show the egress queue mapping configuration for the default profile, run the `nv show qos egress-queue-mapping default-global` command:

```
cumulus@switch:~$ nv show qos egress-queue-mapping default-global
    operational  applied  description
--  -----------  -------  -----------

SP->TC mapping configuration
===============================
    switch-priority  traffic-class
    ---------------  -------------
    0                0
    1                1
    2                7
    3                3
    4                4
    5                5
    6                6
    7                7
```

To show the egress queue mapping for a specific switch priority in the default profile, run the `nv show qos egress-queue-mapping default-global switch-priority <value>` command. The following example command shows that switch priority 2 maps to egress queue 7.

```
cumulus@switch:~$ nv show qos egress-queue-mapping default-global switch-priority 2
               operational  applied  description
-------------  -----------  -------  -------------
traffic-class  7            7        Traffic Class
```

{{< /tab >}}
{{< tab "Linux Commands ">}}

You configure egress queues in the `qos_infra.conf` file.

```
cos_egr_queue.cos_0.uc  = 0
cos_egr_queue.cos_1.uc  = 1
cos_egr_queue.cos_2.uc  = 7
cos_egr_queue.cos_3.uc  = 3
cos_egr_queue.cos_4.uc  = 4
cos_egr_queue.cos_5.uc  = 5
cos_egr_queue.cos_6.uc  = 6
cos_egr_queue.cos_7.uc  = 7
```

{{< /tab >}}
{{< /tabs >}}

## Egress Scheduler

Cumulus Linux supports 802.1Qaz, Enhanced Transmission Selection, which allows the switch to assign bandwidth to egress queues and then schedule the transmission of traffic from each queue. 802.1Qaz supports Priority Queuing.

Cumulus Linux provides a default egress scheduler that applies to all ports, where the bandwidth allocated to egress queues 0,2,4,6 is 12 percent and the bandwidth allocated to egress queues 1,3,5,7 is 13 percent. You can also apply a custom egress scheduler for specific ports; see [Port Groups](#egress-scheduling).

The following example modifies the default profile. The commands change the bandwidth allocation for egress queues 0, 1, 5, and 7 to strict, bandwidth allocation for egress queues 2 and 6 to 30 percent and bandwidth allocation for egress queues 3 and 4 to 20 percent.

{{< tabs "TabID546 ">}}
{{< tab "NVUE Commands ">}}

- The `traffic-class` value defines the [egress queue](#egress-queues) where you want to assign bandwidth. For example, `traffic-class 2` defines the bandwidth allocation for egress queue 2.
- For each egress queue, you can either define the mode as `dwrr` or `strict`. In `dwrr` mode, you must define a bandwidth percent value between 1 and 100. If you do not specify a value for an egress queue, Cumulus Linux uses a DWRR value of 0 (no egress scheduling). The combined total of values you assign to `bw_percent` must be less than or equal to 100.

```
cumulus@switch:~$ nv set qos egress-scheduler default-global traffic-class 2,6 mode dwrr 
cumulus@switch:~$ nv set qos egress-scheduler default-global traffic-class 2,6 bw-percent 30 
cumulus@switch:~$ nv set qos egress-scheduler default-global traffic-class 3,4 mode dwrr
cumulus@switch:~$ nv set qos egress-scheduler default-global traffic-class 3,4 bw-percent 20 
cumulus@switch:~$ nv set qos egress-scheduler default-global traffic-class 0,1,5,7 mode strict
cumulus@switch:~$ nv config apply
```

To show the egress scheduling policy for the default profile, run the `nv show qos egress-scheduler default-global` command:

```
cumulus@switch:~$ nv show qos egress-scheduler default-global
    operational  applied  description
--  -----------  -------  -----------

TC->DWRR weight configuration
================================
    traffic-class  mode    bw-percent
    -------------  ------  ----------
    0              strict
    1              strict
    2              dwrr    30
    3              dwrr    20
    4              dwrr    20
    5              strict
    6              dwrr    30
    7              strict
```

{{< /tab >}}
{{< tab "Linux Commands ">}}

You configure the egress scheduling policy in the `egress scheduling` section of the `/etc/cumulus/datapath/qos/qos_features.conf` file.
- The `egr_queue_` value defines the [egress queue](#egress-queues) where you want to assign bandwidth. For example, `egr_queue_0` defines the bandwidth allocation for egress queue 0.
- The `bw_percent` value defines the bandwidth allocation you want to assign to an egress queue. If you do not specify a value for an egress queue, there is no egress scheduling. If you specify a value of 0 for an egress queue, Cumulus Linux assigns `strict` priority mode to the egress queue and always processes it ahead of other queues. The combined total of values you assign to `bw_percent` must be less than or equal to 100.

```
default_egress_sched.egr_queue_0.bw_percent = 0
default_egress_sched.egr_queue_1.bw_percent = 0
default_egress_sched.egr_queue_2.bw_percent = 30
default_egress_sched.egr_queue_3.bw_percent = 20
default_egress_sched.egr_queue_4.bw_percent = 20
default_egress_sched.egr_queue_5.bw_percent = 0
default_egress_sched.egr_queue_6.bw_percent = 30
default_egress_sched.egr_queue_7.bw_percent = 0
```

{{< /tab >}}
{{< /tabs >}}

{{% notice note %}}
`strict` mode does not define a maximum bandwidth allocation. This can lead to starvation of other queues.
{{% /notice %}}

To apply a custom egress scheduler for specific ports, see [Port Groups](#egress-scheduling).

## Policing and Shaping

Traffic shaping and policing control the rate at which the switch sends or receives traffic on a network to prevent congestion.

{{% notice note %}}
Traffic shaping typically occurs at egress and traffic policing at ingress.
{{% /notice %}}

### Shaping

Traffic shaping allows a switch to send traffic at an average rate lower than the physical interface. Traffic shaping prevents a receiving device from dropping bursty traffic if the device is either not capable of that rate of traffic or has a policer that limits what it accepts.

Traffic shaping works by holding packets in the buffer and releasing them at specific time intervals.

Cumulus Linux supports two levels of hierarchical traffic shaping: one at the egress queue level and one at the port level. This allows for minimum and maximum bandwidth guarantees for each egress queue and a defined port traffic shaping rate.

The following example configuration:
- Sets the profile name (port group) to use with the traffic shaping settings to `shaper1`.
- Sets the mode to packets per second. You can set this option to either packets per second or kilobits per second. The default setting is kilobits per second.
- Sets the minimum bandwidth for egress queue 2 to 100 packets per second. The default minimum bandwidth is 0.
- Sets the maximum bandwidth for egress queue 2 to 500 packets per second. The default maximum bandwidth is 2147483647.
- Sets the maximum packet shaper rate for the port group to 200000 packets per second. The default maximum packet shaper rate is 2147483647.
- Applies the traffic shaping configuration to swp1, swp2, swp3, and swp5.

{{% notice note %}}
- When the minimum bandwidth for an egress queue is `0`, there is no bandwidth guarantee for this queue.
- The maximum bandwidth for an egress queue must not exceed the maximum packet shaper rate for the port group.
- The maximum packet shaper rate for the port group must not exceed the physical interface speed.
- Cumulus Linux only shapes traffic for the traffic classes in a profile that include shaper configuration.
{{% /notice %}}

{{< tabs "TabID868 ">}}
{{< tab "NVUE Commands ">}}

```
cumulus@switch:~$ nv set qos egress-shaper shaper1 mode pps
cumulus@switch:~$ nv set qos egress-shaper shaper1 traffic-class 2 min-rate 100
cumulus@switch:~$ nv set qos egress-shaper shaper1 traffic-class 2 max-rate 500
cumulus@switch:~$ nv set qos egress-shaper shaper1 port-max-rate 200000
cumulus@switch:~$ nv set interface swp1,swp2,swp3,swp5 qos egress-shaper profile shaper1
cumulus@switch:~$ nv config apply
```

{{< /tab >}}
{{< tab "Linux Commands ">}}

Edit the `shaping` section of the `/etc/cumulus/datapath/qos/qos_features.conf` file.

Cumulus Linux bases the `egr_queue` value on the configured [egress queue](#egress-queues).

```
shaping.port_group_list = [shaper1]
shaping.shaper_port_group.mode = 1 
shaping.shaper1.port_set = swp1-swp3,swp5
shaping.shaper1.egr_queue_0.shaper = [50000, 100000]
shaping.shaper1.port.shaper = 900000
```

To set the mode to kilobits per second, set `shaping.shaper_port_group.mode = 0`. To set the mode to packets per second, set `shaping.shaper_port_group.mode = 1`.

{{< /tab >}}
{{< /tabs >}}

To show traffic shaping configuration for an interface, run the `nv show interface <interface-id> qos egress-shaper` command:

```
cumulus@switch:~$ nv show interface swp1 qos egress-shaper
                       operational  applied
---------------------  -----------  -------
profile                shaper1      shaper1
port-max-rate          200000
port-max-shaper-state  enable
mode                   pps

Shaper Min/Max Rate
======================
    traffic-class  min-shaper-state  min-rate(kbps/pps)  max-shaper-state  max-rate(kbps/pps)
    -------------  ----------------  ------------------  ----------------  ------------------
    0              disable           0                   disable           0
    1              disable           0                   disable           0
    2              enable            100                 enable            500
    3              disable           0                   disable           0
    4              disable           0                   disable           0
    5              disable           0                   disable           0
    6              disable           0                   disable           0
    7              disable           0                   disable           0
```

### Policing

Traffic policing prevents an interface from receiving more traffic than intended. You use policing to enforce a maximum transmission rate on an interface. The switch drops any traffic above the policing level.

Cumulus Linux supports both a single-rate policer and a dual-rate policer (*tricolor policer*).

You configure traffic policing using ebtables, iptables, or ip6table rules.

{{% notice info %}}
For more information on configuring and applying ACLs, refer to {{<link title="Access Control List Configuration" text="Access Control List Configuration" >}}.
{{% /notice %}}
<!-- vale off -->
#### Single-rate Policer
<!-- vale on -->
To configure a single-rate policer, use iptables `JUMP` action `-j POLICE`.

Cumulus Linux supports the following iptable flags with a single-rate policer.

| iptables Flag | Description |
| ---  | --- |
| `--set-mode [pkt \| KB]` | Define the policer to count packets or kilobytes. |
| `--set-rate [<kbytes> \| <packets>]` | The maximum rate of traffic in kilobytes or packets per second. |
| `--set-burst <kilobytes>` | The allowed burst size in kilobytes. |

For example, to create a policer to allow 400 packets per second with 100 packet burst:  
`-j POLICE --set-mode pkt --set-rate 400 --set-burst 100`
<!-- vale off -->
#### Dual-rate Policer
<!-- vale on -->
To configure a dual-rate policer, use the iptables `JUMP` action `-j TRICOLORPOLICE`.

Cumulus Linux supports the following iptable flags with a dual-rate policer.

| iptables Flag | Description |
| ---  | --- |
| `--set-color-mode [blind \| aware]` |The policing mode: single-rate (`blind`) or dual-rate (`aware`). The default is `aware`. |
| `--set-cir <kbps>` | The committed information rate (CIR) in kilobits per second. |
| `--set-cbs <kbytes>` | The committed burst size (CBS) in kilobytes. |
| `--set-pir <kbps>` |  The peak information rate (PIR) in kilobits per second. |
| `--set-ebs <kbytes>` | The excess burst size (EBS) in kilobytes. |
| `--set-conform-action-dscp <dscp value>` | The numerical DSCP value to mark for traffic that conforms to the policer rate. |
| `--set-exceed-action-dscp <dscp value>` | The numerical DSCP value to mark for traffic that exceeds the policer rate. |
| `--set-violate-action-dscp <dscp value>` | The numerical DSCP value to mark for traffic that violates the policer rate. |
| `--set-violate-action [accept \| drop]` | Cumulus Linux either accepts and remarks, or drops packets that violate the policer rate. |

For example, to configure a dual-rate, three-color policer, with a 3 Mbps CIR, 500 KB CBS, 10 Mbps PIR, and 1 MB EBS and drops packets that violate the policer:

`-j TRICOLORPOLICE --set-color-mode blind --set-cir 3000 --set-cbs 500 --set-pir 10000 --set-ebs 1000 --set-violate-action drop`

## Port Groups

Cumulus Linux supports profiles (port groups) for all features including [ECN](#congestion-control-ecn) and [RED](#congestion-control-ecn). Profiles apply similar QoS configurations to a set of ports.

{{% notice note %}}
- Configurations with a profile override the global settings for the ingress ports in the port group.
- Ports not in a profile use the global settings.
- To apply a profile to all ports, use the global profile.
{{% /notice %}}

### Trust and Marking

You can use port groups to assign different profiles to different ports. A profile is a label for a group of configuration settings.

{{< tabs "TabID975 ">}}
{{< tab "NVUE Commands ">}}

The following example configures two profiles. `customer1` applies to swp1, swp4, and swp6. `customer2` applies to swp5 and swp7.

```
cumulus@switch:~$ nv set qos mapping customer1 trust l3 
cumulus@switch:~$ nv set qos mapping customer1 dscp 0 switch-priority 1-7
cumulus@switch:~$ nv set interface swp1,swp4,swp6 qos mapping profile customer1
cumulus@switch:~$ nv set qos mapping customer2 trust l2
cumulus@switch:~$ nv set qos mapping customer2 pcp 1 switch-priority 4 
cumulus@switch:~$ nv set interface swp5,swp7 qos mapping profile customer2
cumulus@switch:~$ nv config apply
```

The following example configures the profile `customports`, which assigns traffic on swp1, swp2, and swp3 to switch priority 4 regardless of the ingress marking.

```
cumulus@switch:~$ nv set qos mapping customports trust port 
cumulus@switch:~$ nv set qos mapping customports port-default-sp 4
cumulus@switch:~$ nv set interface swp1,swp2,swp3 qos mapping profile customports
cumulus@switch:~$ nv config apply
```

{{< /tab >}}
{{< tab "Linux Commands ">}}

You define profiles with the `source.port_group_list` configuration in the `/etc/cumulus/datapath/qos/qos_features.conf` file. A `source.port_group_list` is one or more names used for a group of settings.

The following example configures two profiles. `customer1` applies to swp1, swp4, and swp6. `customer2` applies to swp5 and swp7.

```
source.port_group_list = [customer1,customer2]
source.customer1.packet_priority_source_set = [dscp]
source.customer1.port_set = swp1-swp4,swp6
source.customer1.port_default_priority = 0
source.customer1.cos_0.priority_source.dscp = [0-7]
source.customer2.packet_priority_source_set = [802.1p]
source.customer2.port_set = swp5,swp7
source.customer2.port_default_priority = 0
source.customer2.cos_1.priority_source.8021p = [4]
```

| Configuration | Description  |
| ------------- | -----------  |
| `source.port_group_list` | The names of the port groups (profiles) you want to use.<br>The following example defines `customer1` and `customer2`:<br>`source.port_group_list = [customer1,customer2]`  |
| `source.customer1.packet_priority_source_set` | The ingress marking trust.<br>In the following example, ingress DSCP values are for group `customer1`:<br>`source.customer1.packet_priority_source_set = [dscp]` |
| `source.customer1.port_set` | The set of ports on which to apply the ingress marking trust policy.<br>In the following example, ports swp1, swp2, swp3, swp4, and swp6 are for `customer1`:<br>`source.customer1.port_set = swp1-swp4,swp6` |
| `source.customer1.port_default_priority` | The default switch priority marking for unmarked or untrusted traffic.<br>In the following example, Cumulus Linux marks unmarked traffic or layer 2 traffic for `customer1` ports with switch priority 0:<br>`source.customer1.port_default_priority = 0` |
| `source.customer1.cos_0.priority_source`  | The ingress DSCP values to a switch priority value mapping for `customer1`.<br>In the following example, the set of DSCP values from 0 through 7 map to switch priority 0:<br>`source.customer1.cos_0.priority_source.dscp = [0,1,2,3,4,5,6,7]` |
| `source.customer2.packet_priority_source_set` | The ingress marking trust for `customer2`.<br>In the following example, 802.1p is `trusted`:<br>`source.packet_priority_source_set = [802.1p]`  |
| `source.customer2.port_set` | The set of ports on which to apply the ingress marking trust policy.<br>In the following example, swp5 and swp7 apply for `customer2`:<br>`source.customer2.port_set = swp5,swp7` |
| `source.customer2.port_default_priority` | The default switch priority marking for unmarked or untrusted traffic.<br>In the following example, Cumulus Linux marks unmarked tagged layer 2 traffic or unmarked VLAN tagged traffic for `customer1` ports with switch priority 0:<br>`source.customer2.port_default_priority = 0` |
| `source.customer2.cos_0.priority_source` | The switch priority value to an ingress 802.1p value mapping for `customer2`.<br>The following example maps ingress 802.1p value 4 to switch priority 1:<br>`source.customer2.cos_1.priority_source.8021p = [4]` |

The following example configures the profile `customports`, which assigns traffic on swp1, swp2, and swp3 to switch priority 4 regardless of the ingress marking.

```
source.port_group_list = [customports]
source.customports.packet_priority_source_set = [port]
source.customports.port_default_priority = 4
source.customports.port_set = swp1,swp2,swp3
```

{{< /tab >}}
{{< /tabs >}}

### Remarking

You can use profiles to remark 802.1p or DSCP on egress according to the switch priority (internal COS) value.

To change the marked value on a packet, the switch ASIC reads the enable or disable rewrite flag on the ingress port and refers to the mapping configuration on the egress port to change the marked value. To remark 802.1p or DSCP values, you have to enable the rewrite on the ingress port and configure the mapping on the egress port.

In the following example configuration, only packets that *ingress* on swp1 and *egress* on swp2 change the marked value of the packet. Packets that ingress on other ports and egress on swp2 do **not** change the marked value of the packet. The commands map switch priority 0 and 1 to egress DSCP 37.

{{< tabs "TabID1129 ">}}
{{< tab "NVUE Commands ">}}

```
cumulus@switch:~$ nv set qos remark remark_port_group1 rewrite l3
cumulus@switch:~$ nv set interface swp1 qos remark profile remark_port_group1
cumulus@switch:~$ nv set qos remark remark_port_group2 switch-priority 0 dscp 37
cumulus@switch:~$ nv set qos remark remark_port_group2 switch-priority 1 dscp 37
cumulus@switch:~$ nv set interface swp2 qos remark profile remark_port_group2
cumulus@switch:~$ nv config apply
```

{{< /tab >}}
{{< tab "Linux Commands ">}}

You define these profiles with `remark.port_group_list` in the `/etc/cumulus/datapath/qos/qos_features.conf` file. The name is a label for configuration settings.

```
remark.port_group_list = [remark_port_group1,remark_port_group2]
remark.remark_port_group1.packet_priority_remark_set = [dscp]
remark.remark_port_group1.port_set = swp1
remark.remark_port_group2.packet_priority_remark_set = []
remark.remark_port_group2.port_set = swp2
remark.remark_port_group2.cos_0.priority_remark.dscp = [37]
remark.remark_port_group2.cos_1.priority_remark.dscp = [37]
```

{{< /tab >}}
{{< /tabs >}}

### Egress Scheduling

You can use port groups with egress scheduling weights to assign different profiles to different egress ports.

In the following example, the profile `list2` applies to swp1, swp3, and swp18. `list2` only assigns weights to queues 2, 5, and 6, and schedules the other queues on a best-effort basis when there is no congestion in queues 2, 5, or 6. `list1` applies to swp2 and assigns weights to all queues.

{{< tabs "TabID884 ">}}
{{< tab "NVUE Commands ">}}

```
cumulus@switch:~$ nv set qos egress-scheduler list2 traffic-class 2,5,6 mode dwrr 
cumulus@switch:~$ nv set qos egress-scheduler list2 traffic-class 2,5 bw-percent 50 
cumulus@switch:~$ nv set qos egress-scheduler list2 traffic-class 6 mode strict
cumulus@switch:~$ nv set interface swp1,swp3,swp18 qos egress-scheduler profile list2
cumulus@switch:~$ nv set qos egress-scheduler list1 traffic-class 0,3,4,5,6 mode dwrr 
cumulus@switch:~$ nv set qos egress-scheduler list1 traffic-class 0,3,4,5,6 bw-percent 10 
cumulus@switch:~$ nv set qos egress-scheduler list1 traffic-class 1 mode dwrr
cumulus@switch:~$ nv set qos egress-scheduler list1 traffic-class 1 bw-percent 20 
cumulus@switch:~$ nv set qos egress-scheduler list1 traffic-class 2 mode dwrr
cumulus@switch:~$ nv set qos egress-scheduler list1 traffic-class 2 bw-percent 30 
cumulus@switch:~$ nv set qos egress-scheduler list1 traffic-class 7 mode strict
cumulus@switch:~$ nv set interface swp2 qos egress-scheduler profile list1
cumulus@switch:~$ nv config apply
```

{{< /tab >}}
{{< tab "Linux Commands ">}}

You define port groups with `egress_sched.port_group_list` in the `/etc/cumulus/datapath/qos/qos_features.conf` file. An `egress_sched.port_group_list` includes the names for the group settings. The name is a label (profile) for the configuration settings.

```
egress_sched.port_group_list = [list1,list2]
egress_sched.list1.port_set = swp2
egress_sched.list1.egr_queue_0.bw_percent = 10
egress_sched.list1.egr_queue_1.bw_percent = 20
egress_sched.list1.egr_queue_2.bw_percent = 30
egress_sched.list1.egr_queue_3.bw_percent = 10
egress_sched.list1.egr_queue_4.bw_percent = 10
egress_sched.list1.egr_queue_5.bw_percent = 10
egress_sched.list1.egr_queue_6.bw_percent = 10
egress_sched.list1.egr_queue_7.bw_percent = 0
#
egress_sched.list2.port_set = [swp1,swp3,swp18]
egress_sched.list2.egr_queue_2.bw_percent = 50
egress_sched.list2.egr_queue_5.bw_percent = 50
egress_sched.list2.egr_queue_6.bw_percent = 0
```

|Configuration |Description |
|-------------  |----------- |
| `egress_sched.port_group_list` |  The names of the port groups (labels) to use.<br>The following example defines port groups list1 snd list2:<br>`egress_sched.port_group_list = [list1,list2]` |
| `egress_sched.list1.port_set` |The interfaces on which you want to apply the port group.<br>`egress_sched.list1.port_set = swp2`  |
| `egress_sched.list1.egr_queue_0.bw_percent` | The percentage of bandwidth for egress queue 0.<br>`egress_sched.list1.egr_queue_0.bw_percent = 10` |
| `egress_sched.list1.egr_queue_1.bw_percent`  | The percentage of bandwidth for egress queue 1.<br>`egress_sched.list1.egr_queue_1.bw_percent = 20`  |
| `egress_sched.list1.egr_queue_2.bw_percent` | The percentage of bandwidth for egress queue 2.<br>`egress_sched.list1.egr_queue_2.bw_percent = 30`|
| `egress_sched.list1.egr_queue_3.bw_percent` | The percentage of bandwidth for egress queue 3.<br>`egress_sched.list1.egr_queue_3.bw_percent = 10`     |
| `egress_sched.list1.egr_queue_4.bw_percent` | The percentage of bandwidth for egress queue 4.<br>`egress_sched.list1.egr_queue_4.bw_percent = 10`|
| `egress_sched.list1.egr_queue_5.bw_percent` | The percentage of bandwidth for egress queue 5.<br><br>`egress_sched.list1.egr_queue_5.bw_percent = 10` |
| `egress_sched.list1.egr_queue_6.bw_percent` | The percentage of bandwidth for egress queue 6.<br>`egress_sched.list1.egr_queue_6.bw_percent = 10` |
| `egress_sched.list1.egr_queue_7.bw_percent` |  The percentage of bandwidth for egress queue 7.<br>`0` indicates a strict priority queue:<br>`egress_sched.list1.egr_queue_7.bw_percent = 0`|
| `egress_sched.list2.port_set` | The interfaces you want to apply to the port group.<br>The following example applies `swp1`, `swp3` and `swp18` to port group `list2`:<br>`egress_sched.list2.port_set = [swp1,swp3,swp18]`  |
| `egress_sched.list2.egr_queue_2.bw_percent` | The percentage of bandwidth for egress queue 2.<br>`egress_sched.list2.egr_queue_2.bw_percent = 50`  |
| `egress_sched.list2.egr_queue_5.bw_percent`  | The percentage of bandwidth for egress queue 5.<br>`egress_sched.list2.egr_queue_5.bw_percent = 50` |
| `egress_sched.list2.egr_queue_6.bw_percent`  | The percentage of bandwidth for egress queue 6.<br>`0` indicates a strict priority queue:<br>`egress_sched.list2.egr_queue_6.bw_percent = 0` |

{{< /tab >}}
{{< /tabs >}}

### PFC

To set priority flow control on a group of ports, you create a profile to define the egress queues that support sending PFC pause frames and define the set of interfaces to which you want to apply PFC pause frame configuration. Cumulus Linux automatically enables PFC frame transmit and PFC frame receive, and derives all other PFC settings, such as the buffer limits that trigger PFC frames transmit to start and stop, the amount of reserved buffer space, and the cable length.

{{< tabs "TabID1050 ">}}
{{< tab "NVUE Commands ">}}

The following example applies a PFC profile called `my_pfc_ports` for egress queue 3 and 5 on swp1, swp2, swp3, swp4, and swp6.

```
cumulus@switch:~$ nv set qos pfc my_pfc_ports switch-priority 3,5
cumulus@switch:~$ nv set interface swp1-4,swp6 qos pfc profile my_pfc_ports
cumulus@switch:~$ nv config apply
```

The following example applies a PFC profile called `my_pfc_ports2` for egress queue 0 on swp1. The commands disable PFC frame receive, and set the buffer limit that triggers PFC frame transmission to stop to 1500 bytes and to start to 1000 bytes. The commands also set the amount of reserved buffer space to 2000 bytes, and the cable length to 50 meters:

```
cumulus@switch:~$ nv set qos pfc my_pfc_ports2 switch-priority 0 
cumulus@switch:~$ nv set qos pfc my_pfc_ports2 xoff-threshold 1500 
cumulus@switch:~$ nv set qos pfc my_pfc_ports2 xon-threshold 1000 
cumulus@switch:~$ nv set qos pfc my_pfc_ports2 tx enable 
cumulus@switch:~$ nv set qos pfc my_pfc_ports2 rx disable 
cumulus@switch:~$ nv set qos pfc my_pfc_ports2 port-buffer 2000 
cumulus@switch:~$ nv set qos pfc my_pfc_ports2 cable-length 50
cumulus@switch:~$ nv set interface swp1 qos pfc profile my_pfc_ports2
cumulus@switch:~$ nv config apply
```

<details>
<summary>All PFC commands</summary>

| <div style="width:450px">Command | Description |
| ------------- | ----------- |
| `nv set qos pfc <profile> port-buffer <value>` | The amount of reserved buffer space (from the global shared buffer) for the interfaces defined in the port group list .<br>The following example sets the amount of reserved buffer space to 25000 bytes:<br>`nv set qos pfc my_pfc_ports port-buffer 25000` |
| `nv set qos pfc <profile> xoff-threshold <value>` | The amount of reserved buffer that the switch must consume before sending a PFC pause frame out of the set of interfaces in the port group list.<br>The following example sends PFC pause frames after consuming 20000 bytes of reserved buffer:<br>`nv set qos pfc my_pfc_ports xoff-threshold 20000` |
| `nv set qos pfc <profile> xon-threshold <value>` | The number of bytes below the `xoff` threshold that the buffer consumption must drop below before sending PFC pause frames stops.<br>In the following example, the buffer congestion must reduce by 1000 bytes (to 8000 bytes) before PFC pause frames stop:<br>`nv set qos pfc my_pfc_ports xon-threshold 1000`|
| `nv set qos pfc <profile> rx enable`<br>`nv set qos pfc <profile> rx disable` | Enables or disables sending PFC pause frames. The default value is enable.<br>The following example disables sending PFC pause frames:<br>`nv set qos pfc my_pfc_ports rx disable`  |
| `nv set qos pfc <profile> tx enable`<br>`nv set qos pfc <profile> tx disable` | Enables or disables receiving PFC pause frames. You do not need to define the COS values for `rx enable`. The switch receives any COS value. The default value is enable.<br>The following example disables receiving PFC pause frames:<br>`nv set qos pfc my_pfc_ports tx disable` |
| `nv set qos pfc <profile> cable-length <value>` | The length, in meters, of the cable that attaches to the ports. Cumulus Linux uses this value internally to determine the latency between generating a PFC pause frame and receiving the PFC pause frame. The default is `10` meters.<br>The following example sets the cable length to `5` meters:<br>`nv set qos pfc my_pfc_ports cable-length 5`|
</details>

{{< /tab >}}
{{< tab "Linux Commands ">}}

Edit the `priority flow control` section of the `/etc/cumulus/datapath/qos/qos_features.conf` file.

The following example applies a PFC profile called `my_pfc_ports` for egress queue 3 and 5 on swp1, swp2, swp3, swp4, and swp6.

```
pfc.port_group_list = [my_pfc_ports2]
pfc.my_pfc_ports2.cos_list = [0]
pfc.my_pfc_ports2.port_set = swp1
```

The following example applies a PFC profile called `my_pfc_ports2` for egress queue 0 on swp1. The commands also disable PFC frame receive, and set the xoff-size to 1500 bytes, the xon-size to 1000 bytes, the headroom to 2000 bytes, and the cable length to 10 meters:

```
pfc.port_group_list = [my_pfc_ports2]
pfc.my_pfc_ports2.cos_list = [0]
pfc.my_pfc_ports2.port_set = swp1
pfc.my_pfc_ports2.port_buffer_bytes = 2000
pfc.my_pfc_ports2.xoff_size = 1500
pfc.my_pfc_ports2.xon_delta = 1000
pfc.my_pfc_ports2.tx_enable = true
pfc.my_pfc_ports2.rx_enable = false
pfc.my_pfc_ports2.cable_length = 10
```

<details>
<summary>All PFC configuration options</summary>

| Configuration | Description |
| ------------- | ------- |
| `pfc.my_pfc_ports.port_buffer_bytes` | The amount of reserved buffer space (from the global shared buffer) for the interfaces defined in the port group list.<br>The following example sets the amount of reserved buffer space to 25000 bytes:<br>`pfc.my_pfc_ports.port_buffer_bytes = 25000`  |
| `pfc.my_pfc_ports.xoff_size` | The amount of reserved buffer that the switch must consume before sending a PFC pause frame out the set of interfaces in the port group list.<br>The following example sends PFC pause frames after consuming 10000 bytes of reserved buffer:<br>`pfc.my_pfc_ports.xoff_size = 10000`|
| `pfc.my_pfc_ports.xon_delta` | The number of bytes below the `xoff` threshold that the buffer consumption must drop below before sending PFC pause frames stops.<br>The following example the buffer congestion must reduce by 2000 bytes (to 8000 bytes) before PFC pause frames stop:<br>`pfc.my_pfc_ports.xon_delta = 2000`|
| `pfc.my_pfc_ports.rx_enable` | Enables (`true`) or disables (`false`) sending PFC pause frames. The default value is `true`.<br>The following example enables sending PFC pause frames:<br>`pfc.my_pfc_ports.tx_enable = true` |
| `pfc.my_pfc_ports.tx_enable` | Enables (`true`) or disables (`false`) receiving PFC pause frames. You do not need to define the COS values for `rx_enable`. The switch receives any COS value. The default value is `true`.<br>The following example enables receiving PFC pause frames:<br> `pfc.my_pfc_ports.rx_enable = true` |
| `pfc.my_pfc_ports.cable_length` | The length, in meters, of the cable that attaches to the port in the port group list. Cumulus Linux uses this value internally to determine the latency between generating a PFC pause frame and receiving the PFC pause frame. The default is `10` meters<br>In this example, the cable is `5` meters:<br> `pfc.my_pfc_ports.cable_length = 5`|
</details>

{{< /tab >}}
{{< /tabs >}}

### ECN

You can create ECN profiles and assign them to different ports.

{{< tabs "TabID1114 ">}}
{{< tab "NVUE Commands ">}}

The following example creates a custom ECN profile called `my-red-profile` for egress queue (`traffic-class`) 1 and 2. The commands set the minimum buffer threshold to 40000 bytes, maximum buffer threshold to 200000 bytes, and the probability to 10. The commands also enable RED and apply the ECN profile to swp1 and swp2.

```
cumulus@switch:~$ nv set qos congestion-control my-red-profile traffic-class 1,2 min-threshold 40000 
cumulus@switch:~$ nv set qos congestion-control my-red-profile traffic-class 1,2 max-threshold 200000 
cumulus@switch:~$ nv set qos congestion-control my-red-profile traffic-class 1,2 probability 10
cumulus@switch:~$ nv set qos congestion-control my-red-profile traffic-class 1,2 red enable
cumulus@switch:~$ nv set interface swp1,swp2 qos congestion-control profile my-red-profile
cumulus@switch:~$ nv config apply
```

You can configure different thresholds and probability values for different traffic classes in a custom profile:

```
cumulus@switch:~$ nv set qos congestion-control my-red-profile traffic-class 1,2 min-threshold 40000 
cumulus@switch:~$ nv set qos congestion-control my-red-profile traffic-class 1,2 max-threshold 200000 
cumulus@switch:~$ nv set qos congestion-control my-red-profile traffic-class 1,2 probability 10
cumulus@switch:~$ nv set qos congestion-control my-red-profile traffic-class 1,2 red enable
cumulus@switch:~$ nv set qos congestion-control my-red-profile traffic-class 4 min-threshold 30000 
cumulus@switch:~$ nv set qos congestion-control my-red-profile traffic-class 4 max-threshold 150000 
cumulus@switch:~$ nv set qos congestion-control my-red-profile traffic-class 4 probability 80
cumulus@switch:~$ nv set interface swp1,swp2 qos congestion-control profile my-red-profile
cumulus@switch:~$ nv config apply
```

You can disable ECN bit marking for an ECN profile. The following example disables ECN bit marking in the `my-red-profile` profile:

```
cumulus@switch:~$ nv set qos congestion-control my-red-profile traffic-class 1 ecn disable
cumulus@switch:~$ nv config apply
```

{{< /tab >}}
{{< tab "Linux Commands ">}}

Edit the `Explicit Congestion Notification` section of the `/etc/cumulus/datapath/qos/qos_features.conf` file.

The following example creates a custom ECN profile called `my-red-profile` for egress queue 1 and 2, with a minimum buffer threshold of 40000 bytes, maximum buffer threshold of 200000 bytes, and a probability of 10. The commands also enable RED and apply the ECN profile to swp1 and swp2.

```
ecn_red.port_group_list = [my-red-profile] 
my-red-profile.egress_queue_list = [1,2]
my-red-profile.port_set = swp1,swp2
my-red-profile.ecn_enable = true
my-red-profile.red_enable = true
my-red-profile.min_threshold_bytes = 40000
my-red-profile.max_threshold_bytes = 200000
my-red-profile.probability = 10
```

To disable ECN bit marking, set `ecn_enable` to false. The following example disables ECN bit marking in the `my-red-profile`.

```
...
my-red-profile.ecn_enable = false 
...
```

{{< /tab >}}
{{< /tabs >}}

## Traffic Pools

Cumulus Linux supports adjusting the following traffic pools:

|Traffic Pool |Description |
|------------- |----------- |
| `default-lossy` | The default traffic pool for all switch priorities. |
| `default-lossless` | The traffic pool for lossless traffic when you enable {{<link title="#Flow Control Buffers" text="flow control">}}. |
| `mc-lossy` | The traffic pool for multicast traffic. |
| `roce-lossy` | The traffic pool for {{<link title="RDMA over Converged Ethernet - RoCE" text="RoCE">}} lossy mode. |
| `roce-lossless` | The traffic pool for {{<link title="RDMA over Converged Ethernet - RoCE" text="RoCE">}} lossless mode. |

{{%notice note%}}
-  You can only have a single lossless pool configured on the switch at a time. Configure the `roce-lossless` pool when you are using RoCE, otherwise configure the `default-lossless` pool.

- You can configure multiple lossy pools concurrently.
{{%/notice%}}

You configure a traffic pool by associating switch priorities and defining the buffer memory percentages allocated to the pools. The following example associates switch priority 2 and allocates a memory percentage of 30 for the `mc-lossy` pool:

{{< tabs "TabID1166 ">}}
{{< tab "NVUE Commands">}}

```
cumulus@switch:~$ nv set qos traffic-pool default-lossy switch-priority 0,1,3,4,5,6,7
cumulus@switch:~$ nv set qos traffic-pool default-lossy memory-percent 70
cumulus@switch:~$ nv set qos traffic-pool mc-lossy switch-priority 2
cumulus@switch:~$ nv set qos traffic-pool mc-lossy memory-percent 30
cumulus@switch:~$ nv config apply
```

{{< /tab >}}
{{< tab "Linux Commands ">}}

Configure the following settings in the `/etc/mlx/datapath/qos/qos_infra.conf` file:

```
traffic.priority_group_list = [service2,bulk]

priority_group.service2.cos_list = [2]
priority_group.bulk.cos_list = [0,1,3,4,5,6,7]

priority_group.service2.id = 2

priority_group.service2.service_pool = 2

ingress_service_pool.2.percent = 30
ingress_service_pool.0.percent = 70

port.service_pool.2.ingress_buffer.reserved = 10240

ingress_service_pool.2.mode = 1

port.service_pool.2.ingress_buffer.dynamic_quota = ALPHA_8

priority_group.service2.ingress_buffer.dynamic_quota = ALPHA_8

egress_buffer.egr_queue_2.uc.service_pool = 2

egress_service_pool.2.percent = 30
egress_service_pool.0.percent = 70

port.service_pool.2.egress_buffer.uc.reserved = 0

egress_buffer.cos_2.mc.service_pool = 2

egress_buffer.egr_queue_2.uc.reserved = 1024

port.egress_buffer.mc.reserved = 10240
port.egress_buffer.mc.shared_size = 2097152
egress_service_pool.2.mode = 1

port.service_pool.2.egress_buffer.uc.dynamic_quota = ALPHA_8

egress_buffer.egr_queue_2.uc.dynamic_quota = ALPHA_8

egress_buffer.cos_2.mc.dynamic_quota = ALPHA_8
```

{{< /tab >}}
{{< /tabs >}}

For additional `default-lossless` and RoCE pool examples, see {{<link title="#Flow Control Buffers" text="Flow Control Buffers">}} and {{<link title="RDMA over Converged Ethernet - RoCE" text="RoCE">}}. You can view traffic-pool configuration with the `nv show qos traffic-pool <pool name>` command:

```
cumulus@switch:~$  nv show qos traffic-pool default-lossy
                   applied
-----------------  -------
memory-percent     80     
[switch-priority]  0      
[switch-priority]  1      
[switch-priority]  2      
[switch-priority]  3      
[switch-priority]  4      
[switch-priority]  5      
[switch-priority]  6      
[switch-priority]  7      
```

## Advanced Buffer Tuning

You can use NVUE commands to tune advanced buffer properties in addition to the supported {{<link title="#Traffic Pools" text="traffic pool">}} configurations. Advanced buffer configuration can override the base traffic-pool profiles configured on the system.

{{%notice note%}}
You can only configure advanced buffer settings for the `default-global` profile.
{{%/notice%}}

### Buffer Regions

You can adjust advanced buffer settings with the following NVUE command:

- `nv set qos advance-buffer-config default-global <buffer> <priority-group | property> <value>`

You can adjust settings for the following supported buffer regions and properties:

|Buffers | Supported Property Values |
|------------- |----------- |
|`ingress-lossy-buffer` | <ul>Cumulus Linux supports the following properties for the `bulk` and `service[1-7]` priority groups: <br> `name` - The priority group alias name.<br>`reserved` -  The reserved buffer allocation in bytes. <br>`service-pool` - Service pool mapping. <br>`shared-alpha` - The dynamic shared buffer alpha allocation.<br>`shared-bytes` - The static shared buffer allocation in bytes.<br>`switch-priority` - Switch priority values. |
|`egress-lossless-buffer` | <ul>`reserved` -  The reserved buffer allocation in bytes.<br>`service-pool` - Service pool mapping. <br>`shared-alpha` - The dynamic shared buffer alpha allocation.<br>`shared-bytes` - The static shared buffer allocation in bytes.</ul> |
|`ingress-lossless-buffer` | <ul>`priority-group` - The lossless priority group properties. Refer to {{<link url="#multiple-lossless-priority-groups" text="Multiple Lossless Priority Groups">}}.<br>`service-pool` - Service pool mapping. <br>`shared-alpha` - The dynamic shared buffer alpha allocation.<br>`shared-bytes` - The static shared buffer allocation in bytes.</ul> |
|`egress-lossy-buffer` | <ul> `multicast-port` - Multicast port `reserved` or `shared-bytes` allocation in bytes. <br> `multicast-switch-priority [0-7]` - Set the `reserved`, `service-pool`,`shared-alpha`, or `shared-bytes` properties for each multicast switch priority.<br>`traffic-class [0-15]` - Set the `reserved`, `service-pool`,`shared-alpha`, or `shared-bytes` properties for each traffic class.</ul> |

{{%notice note%}}
Configure `shared-bytes` for buffer regions mapped to static service pools, and `shared-alpha` for buffer regions mapped to dynamic service pools.
{{%/notice%}}

The shared buffer alpha value determines the proportion of available shared memory allocated across buffer regions. Regions with higher alpha values receive a higher proportion of available shared buffer memory. The following example changes the `ingress-lossless-buffer` shared alpha value to `alpha_2` when using RoCE lossless mode:

```
cumulus@switch:~$ nv set qos advance-buffer-config default-global ingress-lossless-buffer shared-alpha alpha_2
cumulus@switch:~$ nv config apply
```

### Service Pools

You can configure ingress and egress service pool profile properties with the following NVUE commands:

- `nv set qos advance-buffer-config default-global ingress-service-pool <pool-id> <property> <value>`
- `nv set qos advance-buffer-config default-global egress-service-pool <pool-id> <property> <value>`

You can adjust the following properties for each pool:

|Property | Description |
|------------- |----------- |
| `infinite`	| The pool infinite flag. |
| `memory-percent` | The pool memory percent allocation. |
| `mode` | The pool mode: static or dynamic. |
| `reserved ` |The reserved buffer allocation in bytes. |
| `shared-alpha ` | The dynamic shared buffer alpha allocation. |
| `shared-bytes` | The static shared buffer allocation in bytes. |

A relationship exists between the default traffic pools and the advanced buffer configuration settings.

{{%notice note%}}
Use caution when configuring advanced buffer settings. NVUE presents a warning if you attempt to apply incompatible traffic pool and advanced buffer configurations. NVUE performs the following validation checks before applying advanced buffer configurations:

- You must map all switch priorities (0-7) to a priority group. You can map more than one switch priority to the same priority group.
- The sum of `memory-percent` values across all ingress pools must be less than or equal to 100 percent.
- The sum of `memory-percent` values across all egress pools must be less than or equal to 100 percent.
{{%/notice%}}

Reference the table below to view the mappings between the default traffic pool and advanced buffer properties:

| Default Traffic Pool | Default Traffic Pool Properties | Advanced Buffer Region or Service Pool | Advanced Buffer Properties |
|------------- |----------- | ----------- | ----------- |
| `default-lossy` | `memory-percent` | `ingress-service-pool 0`<br>`egress-service-pool 0` | `memory-percent` |
| `default-lossy` | `switch-priority` | `ingress-lossy-buffer` | `priority-group bulk switch-priority` |
| `default-lossless` | `memory-percent` | `ingress-service-pool 1`<br>`egress-service-pool 1` | `memory-percent` |
| `roce-lossless` | `memory-percent` | `ingress-service-pool 1`<br>`egress-service-pool 1` | `memory-percent` |
| `mc-lossy` | `memory-percent` | `ingress-service-pool 2`<br>`egress-service-pool 2` | `memory-percent` |
| `mc-lossy` | `switch-priority` | `ingress-lossy-buffer` | `priority-group service2 switch-priority` |

For example, to assign 20 percent of memory to a new static service pool, you must allow 20 percent of memory to be available from the default traffic pools. The following commands reduce the `default-lossy` traffic pool to 80 percent memory, allowing you to assign the memory to `ingress-service-pool 3`:

```
cumulus@switch:~$ nv set qos traffic-pool default-lossy memory-percent 80
cumulus@switch:~$ nv set qos advance-buffer-config default-global ingress-service-pool 3 memory-percent 20
cumulus@switch:~$ nv config apply
```

You can view advanced buffer configuration with the `nv show qos advance-buffer-config default-global <buffer/pool name>` command:

```
cumulus@switch:~$ nv show qos advance-buffer-config default-global ingress-service-pool
Pool-Id  infinite  memory-percent  mode     reserved  shared-alpha  shared-bytes
-------  --------  --------------  -------  --------  ------------  ------------
0                  80              dynamic                                      
3                  20    
```

### Lossy Headroom

Lossy headroom is the buffer that stores packets waiting for the switch to process them. If the expected processing latency is longer than normal (for example, if there are multiple ACL rules), increase the lossy headroom.

To change the lossy headroom for a priority group, run the following commands. The switch calculates the default value internally based on the MTU and internal latency.

{{< tabs "TabID1663 ">}}
{{< tab "NVUE Commands ">}}

Run the `nv set qos advance-buffer-config default-global ingress-lossy-buffer priority-group <priority-group> headroom <bytes>` command, where `<priority-group>` is `bulk` or `service1` through `service7`.

The following example configures the lossy headroom to 50000 bytes for priority group `service1`:

```
cumulus@switch:~$ nv set qos advance-buffer-config default-global ingress-lossy-buffer priority-group service1 headroom 50000
cumulus@switch:~$ nv config apply
```

To unset the lossy headroom for a priority group, run the `nv unset qos advance-buffer-config default-global ingress-lossy-buffer priority-group <priority-group> headroom` command.

{{< /tab >}}
{{< tab "Linux Commands ">}}

Edit the `/etc/mlx/datapath/qos/qos_infra.conf` file to adjust the `priority_group.<priority-group>.ingress_buffer.lossy_headroom` parameter. `<priority-group>` can be `bulk` or `service1` through `service7`.

The following example configures the lossy headroom to 50000 bytes for priority group `service1`:

```
cumulus@switch:~$ sudo nano /etc/mlx/datapath/qos/qos_infra.conf
...
priority_group.service1.ingress_buffer.lossy_headroom = 50000 
```

To unset the lossy headroom for a priority group, comment out the `priority_group.<priority-group>.ingress_buffer.lossy_headroom` parameter.

{{< /tab >}}
{{< /tabs >}}

### Extra Lossy Headroom

In certain cases, higher forwarding latency and a high probability of small packets increase the risk of headroom buffer exhaustion on lossy traffic and the current default maximum headroom of 150 KB (153600 bytes) for each port might be insufficient.

To configure additional headroom (on top of the default threshold of 153600 bytes) for lossy priority groups before the switch drops packets, run the `nv set interface <interface-id> qos headroom lossy extra-threshold` command. You can specify a value between 192 and 1236480 bytes.

{{%notice note%}}
Switches with Spectrum-3 and later support extra lossy headroom.
{{%/notice%}}

The following example configures the extra lossy headroom to 50000 bytes for swp1:

{{< tabs "TabID1728 ">}}
{{< tab "NVUE Commands ">}}

```
cumulus@switch:~$ nv set interface swp1 qos headroom lossy extra-threshold 50000
cumulus@switch:~$ nv config apply
```

To unset the additional headroom for lossy priority groups, run the `nv unset interface <interface-id> qos headroom lossy extra-threshold` command.

{{< /tab >}}
{{< tab "Linux Commands ">}}

Edit the `/etc/mlx/datapath/qos/qos_infra.conf` file to adjust the `<interface>.headroom.lossy.extra-threshold` parameter.

```
cumulus@switch:~$ sudo nano /etc/mlx/datapath/qos/qos_infra.conf
...
swp1.headroom.lossy.extra-threshold = 50000
```

To unset the extra lossy headroom for a priority group, comment out the `<interface>.headroom.lossy.extra-threshold` parameter.

{{< /tab >}}
{{< /tabs >}}

To show extra lossy headroom configuration, run the `nv show interface <interface-id> qos headroom lossy` command:

```
cumulus@switch:~$ nv show interface swp1 qos headroom lossy 
                        operational  applied 
----------------------  -----------  ------- 
extra-threshold         9984         50000   
default-headroom        153600       153600 
effective-max-headroom  163584
```
### Lossless Shared Headroom Pool

Ports that have a lossless priority group enabled with priority flow control can share a single buffer pool allowing different PFC-enabled priority groups to have their own share of exclusive headroom.

<!-- REVIEW: The spec says the multiple lossless priority group feature is "supported on chips from SPC4", but its meeting minutes list the Spectrum-7 headroom layout as an open item. I wrote "Spectrum-4 and later". Confirm the supported ASICs. Delete this comment before publishing. -->

By default, QoS uses a single lossless priority group. On switches with Spectrum-4 and later, you can configure up to two lossless priority groups; see {{<link url="#multiple-lossless-priority-groups" text="Multiple Lossless Priority Groups">}}.

You can configure the following headroom settings:
- Required headroom for each priority group in bytes. The switch converts this value to cells. You can set a value between 19456 and 2621440.
- Exclusive headroom for each priority group in bytes. The switch converts this value to cells. You can set a value between 19456 and 2621440.
- Oversubscription ratio for the shared headroom pool. You can set a value between 1 and 256.

{{%notice note%}}
Before you configure the lossless shared headroom pool, make sure you enable RoCE lossless with the `nv set qos roce` command.
{{%/notice%}}

The following example sets the required headroom to 21024, the exclusive headroom to 21010, and oversubscription ratio to 2. The example enables the shared headroom pool on swp10.

{{< tabs "TabID1935 ">}}
{{< tab "NVUE Commands ">}}

```
cumulus@switch:~$ nv set qos advance-buffer-config default-global shared-headroom required-headroom-per-pg 21024 
cumulus@switch:~$ nv set qos advance-buffer-config default-global shared-headroom exclusive-headroom-per-pg 21010
cumulus@switch:~$ nv set qos advance-buffer-config default-global shared-headroom oversubscription-ratio 2
cumulus@switch:~$ nv set interface swp10 qos shared-headroom-pool enabled
cumulus@switch:~$ nv config apply
```

{{< /tab >}}
{{< tab "Linux Commands ">}}

Edit the `/etc/mlx/datapath/qos/qos_infra.conf` file.

```
cumulus@switch:~$ sudo nano /etc/mlx/datapath/qos/qos_infra.conf
...
# Shared headroom pool configuration
shared_headroom_pool.port_list = [swp10]
shp.pg.oversubscription_ratio = 2
shp.pg.exclusive_headroom = 21010
shp.pg.required_headroom = 21024
```

{{< /tab >}}
{{< /tabs >}}

To show shared headroom information for an interface, run the `nv show interface <interface-id> qos buffer shared-headroom-pool` command:

```
cumulus@switch:~$ nv show interface swp1 qos buffer shared-headroom-pool
                  operational
----------------  -----------
pool-id           41         
shared-pool-size  49.22 KB   
port-shp-size     2.81 KB    
max-pool-loan     49.22 KB   
xoff              18.98 KB   
xon               18.98 KB
```

`max-pool-loan`is the shared headroom buffer for the pool. `max-pool-loan` together with the exclusive headroom buffer becomes the required headroom for a PFC-enabled priority group for a port.

### Multiple Lossless Priority Groups

{{%notice note%}}
Switches with Spectrum-4 and later support multiple lossless priority groups.
{{%/notice%}}

By default, all PFC-enabled switch priorities on a port share a single lossless priority group. With multiple lossless priority groups, you map PFC-enabled switch priorities to separate lossless priority groups, each with its own buffer settings. For example, you can map storage traffic to one lossless priority group and application traffic to another, so that each traffic class has its own flow control behavior.

{{%notice note%}}
- You can configure a maximum of two lossless priority groups.
- Both lossless priority groups must use the same service pool.
- You can map more than one switch priority to the same priority group, but you must map each switch priority to only one priority group.
- Existing configuration continues to use a single lossless priority group until you configure a lossless priority group.
{{%/notice%}}

To configure a lossless priority group, run the `nv set qos advance-buffer-config default-global ingress-lossless-buffer priority-group <priority-group> <property> <value>` command. You can set the following properties:

| Property | Description |
| -------- | ----------- |
| `switch-priority` | The switch priority to map to the priority group. |
| `service-pool` | The service pool for the priority group. |
| `shared-alpha` | The dynamic shared buffer alpha allocation. |
| `shared-bytes` | The static shared buffer allocation in bytes. |

Configure `shared-bytes` for a priority group mapped to a static service pool, and `shared-alpha` for a priority group mapped to a dynamic service pool.

The following example enables PFC on switch priorities 3 and 4, and maps switch priority 3 to the service3 lossless priority group and switch priority 4 to the service4 lossless priority group. Both priority groups use service pool 1.

{{< tabs "TabID2150 ">}}
{{< tab "NVUE Commands ">}}

```
cumulus@switch:~$ nv set qos pfc default-global switch-priority 3
cumulus@switch:~$ nv set qos pfc default-global switch-priority 4
cumulus@switch:~$ nv set qos pfc default-global tx enable
cumulus@switch:~$ nv set qos pfc default-global rx enable
cumulus@switch:~$ nv set qos advance-buffer-config default-global ingress-lossless-buffer priority-group service3 switch-priority 3
cumulus@switch:~$ nv set qos advance-buffer-config default-global ingress-lossless-buffer priority-group service3 service-pool 1
cumulus@switch:~$ nv set qos advance-buffer-config default-global ingress-lossless-buffer priority-group service3 shared-alpha alpha_2
cumulus@switch:~$ nv set qos advance-buffer-config default-global ingress-lossless-buffer priority-group service4 switch-priority 4
cumulus@switch:~$ nv set qos advance-buffer-config default-global ingress-lossless-buffer priority-group service4 service-pool 1
cumulus@switch:~$ nv set qos advance-buffer-config default-global ingress-lossless-buffer priority-group service4 shared-alpha alpha_4
cumulus@switch:~$ nv set qos advance-buffer-config default-global ingress-lossy-buffer priority-group bulk switch-priority 0
cumulus@switch:~$ nv set qos advance-buffer-config default-global ingress-lossy-buffer priority-group bulk switch-priority 1
cumulus@switch:~$ nv set qos advance-buffer-config default-global ingress-lossy-buffer priority-group bulk switch-priority 2
cumulus@switch:~$ nv set qos advance-buffer-config default-global ingress-lossy-buffer priority-group bulk switch-priority 5
cumulus@switch:~$ nv set qos advance-buffer-config default-global ingress-lossy-buffer priority-group bulk switch-priority 6
cumulus@switch:~$ nv set qos advance-buffer-config default-global ingress-lossy-buffer priority-group bulk switch-priority 7
cumulus@switch:~$ nv config apply
```

To remove a lossless priority group, run the `nv unset qos advance-buffer-config default-global ingress-lossless-buffer priority-group <priority-group>` command. After you remove all lossless priority groups, QoS returns to a single lossless priority group.

{{< /tab >}}
{{< tab "Linux Commands ">}}

Edit the `/etc/mlx/datapath/qos/qos_infra.conf` file.

```
cumulus@switch:~$ sudo nano /etc/mlx/datapath/qos/qos_infra.conf
...
priority_flow_control.cos_3.lossless_pg = 3
priority_flow_control.cos_3.service_pool = 1
priority_flow_control.cos_3.dynamic_quota = ALPHA_2
priority_flow_control.cos_4.lossless_pg = 4
priority_flow_control.cos_4.service_pool = 1
priority_flow_control.cos_4.dynamic_quota = ALPHA_4
```

{{< /tab >}}
{{< /tabs >}}

A PFC-enabled switch priority that you do not map to a lossless priority group continues to use the single lossless priority group. When you apply the configuration, Cumulus Linux reprograms the ports whose effective configuration changed, with the same impact as changing a PFC priority group mapping or a buffer setting.

#### Use Multiple Lossless Priority Groups with the Shared Headroom Pool

You can use multiple lossless priority groups with the {{<link url="#lossless-shared-headroom-pool" text="lossless shared headroom pool">}}. Each lossless priority group on a port has its own exclusive headroom. On a port with the shared headroom pool enabled, the switch stores a lossless packet in the following order:

1. The exclusive headroom of the priority group.
2. The port shared buffer, a small buffer reserved for the port and shared by all lossless priority groups on the port.
3. The shared headroom pool, up to the `max-pool-loan` value of the port.

If the shared headroom pool is empty, or the port reaches its `max-pool-loan` limit, the switch drops the packet. Under extreme incast traffic, expect some packet loss after the shared headroom pool is exhausted.

#### Show Lossless Priority Group Information

To show the configuration of all lossless priority groups, or of one lossless priority group, run the `nv show qos advance-buffer-config default-global ingress-lossless-buffer priority-group` command or the `nv show qos advance-buffer-config default-global ingress-lossless-buffer priority-group <priority-group>` command.

To show the buffer allocation for an interface, run the `nv show interface <interface-id> qos buffer` command. To show the buffer pools for the switch, run the `nv show qos buffer` command.

#### Downgrade Considerations

{{%notice note%}}
Before you downgrade to an earlier Cumulus Linux release, run the `nv unset qos advance-buffer-config default-global ingress-lossless-buffer priority-group <priority-group>` command for each lossless priority group, then apply the configuration. An earlier release can reject the saved configuration, or ignore the lossless priority groups so that all lossless traffic shares a single lossless priority group.
{{%/notice%}}

### Ingress and Egress Management Buffers

Management traffic consists of control traffic originating from or destined to the switch CPU.

To configure the ingress management buffer:

{{< tabs "TabID1689 ">}}
{{< tab "NVUE Commands ">}}

Run the `nv set qos advance-buffer-config default-global ingress-mgmt-buffer <option> <value>` command. You can adjust the following options:

| Option         | Description |
|----------------|------------ |
| `headroom`     | The ingress management buffer headroom allocation in bytes.|
| `reserved`     | The ingress management reserved buffer allocation in bytes.|
| `service-pool` | The ingress management buffer service pool mapping. You can specify a value between 0 and 7. |
| `shared-alpha` | The dynamic ingress management shared buffer alpha allocation. You can specify one of these values: `alpha_0`, `alpha_1_128`, `alpha_1_64`, `alpha_1_32`, `alpha_1_16`, `alpha_1_8`, `alpha_1_4`, `alpha_1_2`, `alpha_1`, `alpha_2`, `alpha_4`, `alpha_8`, `alpha_16`, `alpha_32`, `alpha_64`, or `alpha_infinity`.|
| `shared-bytes` | The static ingress management shared buffer allocation in bytes. |

{{%notice note%}}
If the `service-pool` to which the ingress management buffer maps is dynamic, use the `shared-alpha` value. If the mapped `service-pool` is static, use the `shared-bytes` value.
{{%/notice%}}

The following example configures the ingress management buffer headroom to 20000 bytes:

```
cumulus@switch:~$ nv set qos advance-buffer-config default-global ingress-mgmt-buffer headroom 20000
cumulus@switch:~$ nv config apply
```

The following example configures the ingress management reserved buffer allocation to 45000 bytes:

```
cumulus@switch:~$ nv set qos advance-buffer-config default-global ingress-mgmt-buffer reserved 45000
cumulus@switch:~$ nv config apply
```

The following example configures the ingress management buffer service pool mapping to 0:

```
cumulus@switch:~$ nv set qos advance-buffer-config default-global ingress-mgmt-buffer service-pool 0
cumulus@switch:~$ nv config apply
```

The following example configures the static shared ingress management buffer to 14000 bytes:

```
cumulus@switch:~$ nv set qos advance-buffer-config default-global ingress-mgmt-buffer shared-bytes 14000
cumulus@switch:~$ nv config apply
```

The following example configures the dynamic shared ingress management buffer alpha allocation to alpha_2:

```
cumulus@switch:~$ nv set qos advance-buffer-config default-global ingress-mgmt-buffer shared-alpha alpha_2
cumulus@switch:~$ nv config apply
```

To unset the ingress management buffer settings, run the `nv unset qos advance-buffer-config default-global ingress-mgmt-buffer <option>` command; for example,

```
cumulus@switch:~$ nv unset qos advance-buffer-config default-global ingress-mgmt-buffer reserved
cumulus@switch:~$ nv config apply
```

{{< /tab >}}
{{< tab "Linux Commands ">}}

Edit the `/etc/mlx/datapath/qos/qos_infra.conf` file to add the following parameters.

| Parameter        | Description |
|----------------- |------------ |
| `management.ingress_service_pool`   | The ingress management buffer service pool mapping. You can specify a value between 0 and 7. |
| `management.ingress_buffer.lossy_headroom` | The ingress management buffer headroom allocation in bytes.  |
| `management.ingress_buffer.reserved`       | The ingress management reserved buffer allocation in bytes. |
| `management.ingress_buffer.shared-size`    | The static ingress management shared buffer allocation in bytes. You can specify a value between 0 and 4294967295.|
| `management.ingress_buffer.dynamic_quota`  | The dynamic ingress management shared buffer alpha allocation. You can specify one of these values: `alpha_0`, `alpha_1_128`, `alpha_1_64`, `alpha_1_32`, `alpha_1_16`, `alpha_1_8`, `alpha_1_4`, `alpha_1_2`, `alpha_1`, `alpha_2`, `alpha_4`, `alpha_8`, `alpha_16`, `alpha_32`, `alpha_64`, or `alpha_infinity`.|

{{%notice note%}}
If the `service-pool` to which the ingress management buffer maps is dynamic, use the `shared-alpha` value. If the mapped `service-pool` is static, use the `shared-bytes` value.
{{%/notice%}}

```
cumulus@switch:~$ sudo nano /etc/mlx/datapath/qos/qos_infra.conf
...
# all priority groups share a service pool on Spectrum
management.ingress_service_pool = 0
...
# priority group minimum buffer allocation: size in bytes
# priority group shared buffer allocation: shared buffer size in bytes
# if a priority group has no packet priority values assigned to it, the buffers will not be allocated
...
management.ingress_buffer.reserved = 45000
management.ingress_buffer.shared_size = 14000
management.ingress_buffer.lossy_headroom = 20000 
...
# Ingress buffer per-PG dynamic buffering alpha (Default: ALPHA_8)
...
management.ingress_buffer.dynamic_quota = alpha_2
```

To unset the ingress management buffer settings, delete or comment out the `management.ingress_service_pool` or `management.ingress_buffer` parameters.

{{< /tab >}}
{{< /tabs >}}

To configure the egress management buffer:

{{< tabs "TabID1719 ">}}
{{< tab "NVUE Commands ">}}

Run the `nv set qos advance-buffer-config default-global egress-mgmt-buffer <option> <value>` command. You can adjust the following options:

| Option         | Description |
|----------------|------------ |
| `reserved`     | The egress management reserved buffer allocation in bytes.|
| `service-pool` | The egress management buffer service pool mapping. You can specify a value between 0 and 7.|
| `shared-alpha` | The dynamic egress management shared buffer alpha allocation. You can specify one of these values: `alpha_0`, `alpha_1_128`, `alpha_1_64`, `alpha_1_32`, `alpha_1_16`, `alpha_1_8`, `alpha_1_4`, `alpha_1_2`, `alpha_1`, `alpha_2`, `alpha_4`, `alpha_8`, `alpha_16`, `alpha_32`, `alpha_64`, or `alpha_infinity`. |
| `shared-bytes` | The static egress management shared buffer allocation in bytes. You can specify a value between 0 and 4294967295. |

{{%notice note%}}
If the `service-pool` to which the egress management buffer maps is dynamic, use the `shared-alpha` value. If the mapped `service-pool` is static, use the `shared-bytes` value.
{{%/notice%}}

The following example configures the egress management reserved buffer to 30000 bytes:

```
cumulus@switch:~$ nv set qos advance-buffer-config default-global egress-mgmt-buffer reserved 30000
cumulus@switch:~$ nv config apply
```

The following example configures the egress management buffer service pool mapping to 0:

```
cumulus@switch:~$ nv set qos advance-buffer-config default-global egress-mgmt-buffer service-pool 0
cumulus@switch:~$ nv config apply
```

The following example configures the dynamic egress management shared buffer alpha allocation to alpha_2:

```
cumulus@switch:~$ nv set qos advance-buffer-config default-global egress-mgmt-buffer shared-alpha alpha_2
cumulus@switch:~$ nv config apply
```

The following example configures the static egress management shared buffer to 20000 bytes:

```
cumulus@switch:~$ nv set qos advance-buffer-config default-global egress-mgmt-buffer shared-bytes 20000 
cumulus@switch:~$ nv config apply
```

To unset the egress management buffer settings, run the `nv unset qos advance-buffer-config default-global egress-mgmt-buffer <option>` command; for example,

```
cumulus@switch:~$ nv unset qos advance-buffer-config default-global egress-mgmt-buffer reserved
cumulus@switch:~$ nv config apply
```

{{< /tab >}}
{{< tab "Linux Commands ">}}

Edit the `/etc/mlx/datapath/qos/qos_infra.conf` file to add the following parameters.

| Parameter      | Description |
|----------------|------------ |
|` management.egress_service_pool` | The egress management buffer service pool mapping. You can specify a value between 0 and 7.|
| `management.egress_buffer.reserved`     | The egress management reserved buffer allocation in bytes.|
| `management.egress_buffer.shared-alpha` | The dynamic egress management shared buffer alpha allocation. You can specify one of these values: `alpha_0`, `alpha_1_128`, `alpha_1_64`, `alpha_1_32`, `alpha_1_16`, `alpha_1_8`, `alpha_1_4`, `alpha_1_2`, `alpha_1`, `alpha_2`, `alpha_4`, `alpha_8`, `alpha_16`, `alpha_32`, `alpha_64`, or `alpha_infinity`.|
| `management.egress_buffer.shared-size` | The static egress management shared buffer allocation in bytes.|

{{%notice note%}}
If the `service-pool` to which the egress management buffer maps is dynamic, use the `shared-alpha` value. If the mapped `service-pool` is static, use the `shared-bytes` value.
{{%/notice%}}

```
cumulus@switch:~$ sudo nano /etc/mlx/datapath/qos/qos_infra.conf
...
# service pool assigned for egress queues
management.egress_service_pool = 0
...
# Shared buffer allocation for ePort.TC region : size in bytes.
...
management.egress_buffer.shared_size = 20000
...
# Minimum buffer allocation for ePort.TC region: size in bytes
...
management.egress_buffer.reserved = 30000
...
# Egress buffer per-egress-queue dynamic buffering quota (alpha) for multicast (Default: ALPHA_INFINITY)
...
management.egress_buffer.dynamic_quota = alpha_2
```

To unset the egress management buffer settings, delete or comment out the `management.egress_service_pool` or `management.egress_buffer` parameters.

{{< /tab >}}
{{< /tabs >}}

To show the ingress management buffer configuration, run the `nv show qos advance-buffer-config default-global ingress-mgmt-buffer` command:

```
cumulus@switch:~$ nv show qos advance-buffer-config default-global ingress-mgmt-buffer
              operational       applied
------------  -----------       ---- 
headroom      30000 Bytes       30000 Bytes 
shared-bytes   19.53 KB         19.53 KB 
```

To show the egress management buffer configuration, run the `nv show qos advance-buffer-config default-global egress-mgmt-buffer` command:

```
cumulus@switch:~$ nv show qos advance-buffer-config default-global egress-mgmt-buffer 
              operational       applied 
------------  -----------       ---- 
reserved       1200 Bytes       1200 Bytes 
shared-bytes   13.53 KB         13.53 KB 
```

### Service Port Buffers

{{%notice note%}}
Service port buffers apply only to switches with the Spectrum-6 ASIC. On earlier ASICs, service ports use the same buffer model as regular switch ports.
{{%/notice%}}

On a Spectrum-6 switch, the service ports share a single dedicated ingress buffer pool instead of drawing on the shared buffer that regular switch ports use. A service port is a bonus port; refer to {{<link url="Switch-Port-Attributes/#breakout-ports" text="Switch Port Attributes">}} for the bonus ports on your switch. Cumulus Linux allocates every ingress region on a service port from this pool, including the port reserved buffer, lossy priority group headroom, and the management priority group.

Because a service port cannot borrow from the shared buffer that the regular ports use, its ingress memory is fixed. Under congestion, a service port drops lossy traffic sooner than a regular port does. Excluding the service port memory also makes the shared buffer available to regular ports slightly smaller.

{{%notice warning%}}
Cumulus Linux does not support lossless traffic or priority flow control (PFC) on a Spectrum-6 service port. The dedicated service port buffer pool is too small to guarantee lossless behavior. Service ports carry lossy traffic only.

- When you configure a lossless RoCE mode, Cumulus Linux does not create a lossless priority group on a service port. The service ports keep a lossy priority group.
- NVUE rejects a PFC profile on a service port when you apply the configuration, with an error such as `qos pfc profile is not supported on service port <port-id>`.
- PFC settings in the `default-global` profile do not affect service ports.

Use a regular switch port for traffic that requires lossless treatment.
{{%/notice%}}

{{%notice note%}}
- Cumulus Linux does not expose the service port pool as a service pool object. You cannot create, bind, resize, or delete it. The `nv show` commands read it.
- All service ports on the switch use the same pool. You cannot bind an individual service port to a different pool.
- Cumulus Linux does not support the shared headroom pool or the port shared buffer on a service port. NVUE rejects `nv set interface <interface-id> qos shared-headroom-pool enabled` before it applies the configuration, with an error such as `shared-headroom-pool config is not supported on service port <port-id>`.
- Egress pools on service ports are unchanged.
- On a multi-ASIC switch, service port numbers are local to each ASIC.
- The service port buffer configuration persists across a reboot, an upgrade, and ISSU.
{{%/notice%}}

{{< tabs "TabID2440 ">}}
{{< tab "NVUE Commands ">}}

To change the buffer allocations for the service ports, run the `nv set qos advance-buffer-config default-global <buffer> <option> <value>` command. You can adjust the following buffers and options:

| Buffer | Options | Description |
| ------ | ------- | ----------- |
| `ingress-srvcp-service-pool` | `reserved`, `shared-bytes` | The service port pool's port-level reserved and shared buffer allocation, in bytes. |
| `ingress-srvcp-lossy-buffer priority-group <priority-group-id>` | `headroom`, `name`, `reserved`, `service-pool`, `shared-bytes`, `switch-priority` | The buffer allocation for a lossy priority group on the service ports. |
| `ingress-srvcp-mgmt-buffer` | `headroom`, `reserved`, `shared-bytes` | The management priority group buffer allocation for the service ports, in bytes. |

For a lossy priority group, the `<priority-group-id>` is `bulk`, `service1` through `service7`, or a string. The options for a lossy priority group are:

| Option | Description |
| ------ | ----------- |
| `headroom` | The lossy headroom buffer allocation, in bytes. |
| `name` | An alias name for the priority group. |
| `reserved` | The reserved buffer allocation, in bytes. |
| `service-pool` | The service port ingress pool. Service ports have one pool, so the only value is `0`. |
| `shared-bytes` | The static shared buffer allocation, in bytes. |
| `switch-priority` | The switch priority that the priority group carries. |

{{%notice note%}}
- `shared-alpha` is not available on any service port buffer; Cumulus Linux creates the service port pool as a static pool, so a service port buffer cannot take a dynamic alpha allocation. Set `shared-bytes` directly instead. If you unset `shared-bytes`, Cumulus Linux restores the default for that buffer.
- `shared-bytes` is a ceiling, not a reservation. When you raise the reserved or headroom allocation of a service port, the available pool shrinks and the ceilings on the other service port buffers adjust to match, with no change to the configured value. The `nv show interface <interface-id> qos buffer` command shows the operational ceiling, not the configured value.
- The cumulative allocation across the service port pool and its priority groups, for all service ports, must stay within the service port pool size. If a configuration would exceed it, the switch rejects the apply or reduces the allocation; refer to {{<link url="#service-port-buffer-limits" text="Service Port Buffer Limits">}}.
{{%/notice%}}

The following example sets the headroom of the `bulk` lossy priority group on the service ports to 50000 bytes:

```
cumulus@switch:~$ nv set qos advance-buffer-config default-global ingress-srvcp-lossy-buffer priority-group bulk headroom 50000
cumulus@switch:~$ nv config apply
```

The following example creates the `service2` priority group for switch priority 2 on the service ports, with a reserved buffer of 2560 bytes and a static shared buffer of 25600 bytes:

```
cumulus@switch:~$ nv set qos advance-buffer-config default-global ingress-srvcp-lossy-buffer priority-group service2 switch-priority 2
cumulus@switch:~$ nv set qos advance-buffer-config default-global ingress-srvcp-lossy-buffer priority-group service2 service-pool 0
cumulus@switch:~$ nv set qos advance-buffer-config default-global ingress-srvcp-lossy-buffer priority-group service2 reserved 2560
cumulus@switch:~$ nv set qos advance-buffer-config default-global ingress-srvcp-lossy-buffer priority-group service2 shared-bytes 25600
cumulus@switch:~$ nv config apply
```

To return a setting to its default, run the `nv unset qos advance-buffer-config default-global <buffer> <option>` command:

```
cumulus@switch:~$ nv unset qos advance-buffer-config default-global ingress-srvcp-lossy-buffer priority-group bulk headroom
cumulus@switch:~$ nv config apply
```

{{< /tab >}}
{{< tab "Linux Commands ">}}

Edit the `/etc/mlx/datapath/qos/qos_infra.conf` file to add the following parameters.

| Parameter | Description |
| --------- | ----------- |
| `port.srvcp_service_pool.0.ingress_buffer.reserved` | The service port pool's port-level reserved buffer allocation, in bytes. |
| `port.srvcp_service_pool.0.ingress_buffer.shared_size` | The service port pool's port-level static shared buffer allocation, in bytes. |
| `priority_group.srvcp_lossy.ingress_buffer.reserved` | The lossy priority group reserved buffer allocation for the service ports, in bytes. |
| `priority_group.srvcp_lossy.ingress_buffer.shared_size` | The lossy priority group static shared buffer allocation for the service ports, in bytes. |
| `priority_group.srvcp_lossy.ingress_buffer.lossy_headroom` | The lossy priority group headroom allocation for the service ports, in bytes. |
| `traffic.srvcp_priority_group_list` | The lossy priority groups for the service ports, for example `[srvcp_pg_service2,srvcp_pg_bulk]`. A priority group name is `srvcp_pg_bulk` or `srvcp_pg_service1` through `srvcp_pg_service7`. A configured list replaces `priority_group.srvcp_lossy`. |
| `priority_group.srvcp_pg_<name>.id` | The priority group ID. |
| `priority_group.srvcp_pg_<name>.cos_list` | The switch priorities that the priority group carries. |
| `priority_group.srvcp_pg_<name>.service_pool` | The service port ingress pool. Service ports have one pool, so the only value is `0`. |
| `priority_group.srvcp_pg_<name>.ingress_buffer.reserved` | The reserved buffer allocation for a priority group in the list, in bytes. |
| `priority_group.srvcp_pg_<name>.ingress_buffer.shared_size` | The static shared buffer allocation for a priority group in the list, in bytes. |
| `priority_group.srvcp_pg_<name>.ingress_buffer.lossy_headroom` | The headroom allocation for a priority group in the list, in bytes. |
| `priority_group.srvcp_mgmt.ingress_buffer.reserved` | The management priority group reserved buffer allocation for the service ports, in bytes. |
| `priority_group.srvcp_mgmt.ingress_buffer.shared_size` | The management priority group static shared buffer allocation for the service ports, in bytes. |
| `priority_group.srvcp_mgmt.ingress_buffer.lossy_headroom` | The management priority group headroom allocation for the service ports, in bytes. |

```
cumulus@switch:~$ sudo nano /etc/mlx/datapath/qos/qos_infra.conf
...
priority_group.srvcp_lossy.ingress_buffer.lossy_headroom = 50000
...
```

The following example creates the `service2` priority group for switch priority 2 on the service ports, with a reserved buffer of 2560 bytes and a static shared buffer of 25600 bytes. The `srvcp_pg_bulk` priority group carries the other switch priorities:

```
traffic.srvcp_priority_group_list = [srvcp_pg_service2,srvcp_pg_bulk]

priority_group.srvcp_pg_service2.id = 2
priority_group.srvcp_pg_service2.cos_list = [2]
priority_group.srvcp_pg_service2.service_pool = 0
priority_group.srvcp_pg_service2.ingress_buffer.reserved = 2560
priority_group.srvcp_pg_service2.ingress_buffer.shared_size = 25600

priority_group.srvcp_pg_bulk.id = 0
priority_group.srvcp_pg_bulk.cos_list = [0,1,3,4,5,6,7]
priority_group.srvcp_pg_bulk.service_pool = 0
```

To return a parameter to its default, delete or comment out the line.

{{< /tab >}}
{{< /tabs >}}

The default allocations consume part of the pool before you tune anything. The service port pool is 1946 KB, and Cumulus Linux reserves 256 KB of it for the traffic queue, which leaves 1690 KB. Cumulus Linux carves the remaining pool for each service port: each service port draws the same fixed 49 KB default lossy allocation, and the switch multiplies that per-port amount by the number of service ports on your platform. It does not divide a single shared total across the ports. The following table shows what the defaults use and what remains, on a switch with two service ports and on a switch with four. The remaining pool includes the 128 KB that always stays unallocated as shared buffer.

| Allocation | Two service ports | Four service ports |
| ---------- | ----------------- | ------------------ |
| Pool available after the 256 KB traffic queue reservation | 1690 KB | 1690 KB |
| Default lossy allocation, including the port reserved buffer and the management priority group | 98 KB | 196 KB |
| Remaining pool | 1592 KB | 1494 KB |

To show the service port ingress pool, run the `nv show qos buffer` command. The pool has hardware pool ID `43` and no service pool ID. The pool size is the space currently available in the pool, so it depends on the service port configuration:

```
cumulus@switch:~$ nv show qos buffer
Pool Buffers Occupancy Counters
==================================
    Hw Pool ID  Service Pool  Pool Type             Direction  Mode    Pool Size  Current Usage  Max Usage
    ----------  ------------  --------------------  ---------  ------  ---------  -------------  ---------
...
    43          -             Service Port Ingress  INGRESS    STATIC  1.52 MB    0 Bytes        0 Bytes
...
```

#### Service Port Buffer Limits

Each switch port, including a service port, has a fixed amount of headroom: 1946 cells (498176 bytes). When you explicitly set buffer sizes, such as the lossy headroom and the management headroom, in the `default-global` profile or in a named profile, `nv config apply` checks the total against the 1946-cell limit. If the total exceeds the limit, NVUE rejects the change with an error and applies nothing.

The service ports also share the service port pool. After the switch reserves the cells for the traffic queue and the shared floor, all service ports together can use at most 6248 cells (1562 KB). `cl-consistency-check` and `switchd` check the buffer usage of the service ports against this limit. If the usage exceeds the limit, `switchd` reduces the usage of the port until it fits. It removes the excess in the following order and stops as soon as the port fits:

1. The port reserved buffer
2. The lossy priority group headroom
3. The lossy priority group reserved buffer (the management priority group counts as lossy in both steps)

If the other service ports already use all 6248 cells, `switchd` sets every buffer field on this port to 0.

Each layer reports a problem in a different place:

- NVUE rejects a configuration that exceeds the headroom limit, and `nv config apply` shows `Invalid config`. The error names the interfaces the setting applies to: `swp65s0,swp65s1` for the `default-global` profile, or the interface for a named profile. For example:

  ```
  Service port buffer headroom config cannot exceed port headroom max of 498176 bytes(cells 1946)
  ```

- `cl-consistency-check` rejects a configuration that exceeds the service port pool. `nv config apply` shows the error under `Failure during apply`, after `Validation of consistency-checker failed.`, and rolls back the configuration. For example:

  ```
  ERROR: The service port buffer configuration is invalid (1604608 bytes asked, allowed 1599488 bytes). 5120 bytes over.
  ```

- `switchd` logs a warning in the `switchd` journal and in the `/var/log/switchd.log` file when it reduces a buffer or repairs the pool, and the apply succeeds. For example:

  ```
  WARN Total port headroom count 198176 exceeds the maximum value 1946. Reset the priority group 1 headroom to 1830
  [SRVCP_INGRESS] REPAIR hal_port=514 avail_bytes=<bytes> asked_bytes=<bytes> exclusive_bytes=<bytes>
  ```

To show the pool, mode, and buffer sizes for a service port, run the `nv show interface <interface-id> qos buffer` command. A service port reports hardware pool `43` as its ingress pool instead of the pool a regular port reports. The egress pools are unchanged:

```
cumulus@switch:~$ nv show interface swp65s0 qos buffer
Buffer Statistics - Ingress Port
===================================
    Hw Pool ID  Mode    Reserved Size  Current Usage  Max Usage  Shared Max
    ----------  ------  -------------  -------------  ---------  ----------
    43          STATIC  10.00 KB       0 Bytes        512 Bytes  1.38 MB

Buffer Statistics - Ingress Priority Group
=============================================
    priority-group  Pool ID  Mode    Reserved Size  Current Usage  Max Usage  Shared Max  Lossy/Lossless  XON Th   XOFF Th  HR        HR/PL Usage  HR/PL Max
    --------------  -------  ------  -------------  -------------  ---------  ----------  --------------  -------  -------  --------  -----------  ---------
    0               43       STATIC  0 Bytes        0 Bytes        512 Bytes  1.38 MB     Lossy           0 Bytes  0 Bytes  19.00 KB  0 Bytes      512 Bytes
    9               43       STATIC  10.00 KB       0 Bytes        256 Bytes  1.38 MB     Lossy           0 Bytes  0 Bytes  10.00 KB  0 Bytes      256 Bytes

Buffer Statistics - Egress Port
==================================
    Hw Pool ID  Mode     Reserved Size  Current Usage  Max Usage  Shared Max
    ----------  -------  -------------  -------------  ---------  ----------
    12          DYNAMIC  0 Bytes        0 Bytes        512 Bytes  ALPHA_8
    13          DYNAMIC  10.00 KB       0 Bytes        0 Bytes    ALPHA_2

Buffer - Egress Traffic Class
================================
    traffic-class  Pool ID  Mode     Reserved Size  Current Usage  Max Usage  Shared Max
    -------------  -------  -------  -------------  -------------  ---------  ----------
    0              13       DYNAMIC  1.00 KB        0 Bytes        0 Bytes    ALPHA_1
    1              13       DYNAMIC  1.00 KB        0 Bytes        0 Bytes    ALPHA_1
    2              13       DYNAMIC  1.00 KB        0 Bytes        0 Bytes    ALPHA_1
    3              13       DYNAMIC  1.00 KB        0 Bytes        0 Bytes    ALPHA_1
    4              13       DYNAMIC  1.00 KB        0 Bytes        0 Bytes    ALPHA_1
    5              13       DYNAMIC  1.00 KB        0 Bytes        0 Bytes    ALPHA_1
    6              13       DYNAMIC  1.00 KB        0 Bytes        0 Bytes    ALPHA_1
    7              13       DYNAMIC  1.00 KB        0 Bytes        0 Bytes    ALPHA_1
    16             12       DYNAMIC  1.00 KB        0 Bytes        512 Bytes  ALPHA_8

Buffer - Egress Multicast
============================
    Hw Pool ID  Mode          Reserved Size  Current Usage  Max Usage  Shared Max
    ----------  ------------  -------------  -------------  ---------  ----------
    10          BUFFER UNITS  10.00 KB       0 Bytes        0 Bytes    90.00 KB
```

## Syntax Checker

Cumulus Linux provides a syntax checker for the `/etc/cumulus/datapath/qos/qos_features.conf` and `qos_infra.conf` files to check for errors, such as missing parameters or invalid parameter labels and values.

The syntax checker runs automatically with every `switchd reload`.

You can run the syntax checker manually from the command line with the `cl-consistency-check --datapath-syntax-check` command. If errors exist, they write to `stderr` by default. If you run the command with `-q`, errors write to the `/var/log/switchd.log` file.

The `cl-consistency-check --datapath-syntax-check` command takes the following options:

| <div style="width:120px">Option | Description |
| ------------------------------- | ----------- |
| `-h` | Displays this list of command options. |
| `-q` | Runs the command in quiet mode. Errors write to the `/var/log/switchd.log` file instead of `stderr`. |
| `-qi` | Runs the syntax checker against a specified `qos_infra.conf` file. |
| `-qf` | Runs the syntax checker against a specified `/etc/cumulus/datapath/qos/qos_features.conf` file. |

By default the syntax checker assumes:
- The `qos_infra.conf` file is in the `/etc/mlx/datapath/qos/qos_infra.conf` directory.
- The `qos_features.conf` file is in the `/etc/cumulus/datapath/qos/qos_features.conf` directory.

You can run the syntax checker when `switchd` is either running or stopped.

## Show Qos Counters

NVUE provides the following commands to show QoS statistics for an interface:

| <div style="width:430px">NVUE Command | Description |
| ----------- | ------------ |
| `nv show interface <interface-id> counters qos` | Shows all QoS statistics for a specific interface.|
| `nv show interface <interface-id> counters qos egress-queue-stats` | Shows QoS egress queue statistics for a specific interface.|
| `nv show interface <interface-id> counters qos ingress-buffer-stats` |Shows QoS ingress buffer statistics for a specific interface. |
| `nv show interface <interface-id> counters qos pfc-stats`| Shows QoS PFC statistics for a specific interface.|
| `nv show interface <interface-id> counters qos port-stats`| Shows QoS port statistics for a specific interface.|

The following example shows all QoS statistics for swp1:

```
cumulus@switch:~$ nv show interface swp1 counters qos
Ingress Buffer Statistics
============================
    priority-group  rx-frames  rx-buffer-discards  rx-shared-buffer-discards
    --------------  ---------  ------------------  -------------------------
    0               0          0 Bytes             0 Bytes                  
    1               0          0 Bytes             0 Bytes                  
    2               0          0 Bytes             0 Bytes                  
    3               0          0 Bytes             0 Bytes                  
    4               0          0 Bytes             0 Bytes                  
    5               0          0 Bytes             0 Bytes                  
    6               0          0 Bytes             0 Bytes                  
    7               0          0 Bytes             0 Bytes                  

Egress Queue Statistics
==========================
    traffic-class  tx-frames  tx-bytes  tx-uc-buffer-discards  wred-discards
    -------------  ---------  --------  ---------------------  -------------
    0              0          0 Bytes   0 Bytes                0            
    1              0          0 Bytes   0 Bytes                0            
    2              0          0 Bytes   0 Bytes                0            
    3              0          0 Bytes   0 Bytes                0            
    4              0          0 Bytes   0 Bytes                0            
    5              0          0 Bytes   0 Bytes                0            
    6              0          0 Bytes   0 Bytes                0            
    7              0          0 Bytes   0 Bytes                0            

PFC Statistics
=================
    switch-priority  rx-pause-frames  rx-pause-duration  tx-pause-frames  tx-pause-duration
    ---------------  ---------------  -----------------  ---------------  -----------------
    0                0                0                  0                0                
    1                0                0                  0                0                
    2                0                0                  0                0                
    3                0                0                  0                0                
    4                0                0                  0                0                
    5                0                0                  0                0                
    6                0                0                  0                0                
    7                0                0                  0                0                

Qos Port Statistics
======================
    Counter             Receive  Transmit
    ------------------  -------  --------
    ecn-marked-packets  n/a      0       
    hoq-discards        n/a      0       
    hoq-stall-discards  n/a      0       
    mc-buffer-discards  n/a      0       
    pause-frames        0        0
... 
```

<!-- REVIEW: From the PFC watchdog and queue telemetry export spec (rev 0.2, 2026-12-07): "HOQ Discards" and "HOQ Stall Discards" rows are new in the port statistics output (receive n/a, transmit shown), and the NVUE clear for QoS counters rebases only the CLI view of these counters while gNMI and OTEL show the raw SDK values (spec section 3.6). The spec writes the command as "nv show interface <if> qos counters port-stats" while this page uses "counters qos port-stats"; I kept this page's form and used the lowercase hyphenated row names this page uses. Spec open item OI-8 says the CLI source might change if the kernel interface cannot take the new fields. The spec also adds an optional rx-pause-transitions column to the PFC statistics, but only if SDK and firmware confirm Spectrum-4 and Spectrum-6 support (OI-1); I did not document it. Delete this comment before publishing. -->

The `hoq-discards` and `hoq-stall-discards` counters show the packets the switch discards because of head-of-queue timeout and head-of-queue stall on the interface. These counters are for the interface; the switch does not count them for each traffic class.

## Clear QoS Buffers

To clear the QoS pool buffers, run the `nv action clear qos buffer pool` command.

```
cumulus@switch:~$ nv action clear qos buffer pool
QoS pool buffers cleared.
Action succeeded
```

To clear the QoS multicast switch priority buffers, run the `nv action clear qos buffer multicast-switch-priority` command.

```
cumulus@switch:~$ nv action clear qos buffer multicast-switch-priority
QoS multicast buffers cleared.
Action succeeded
```

To clear the Qos buffers on an interface, run the `nv action clear interface <interface-id> qos buffer` command.

```
cumulus@switch:~$ nv action clear interface swp1 qos buffer
QoS buffers cleared on swp1.
Action succeeded
```

To clear the Qos buffers on a set of interfaces, run the `nv action clear interface <interface-list> qos buffer` command. You can specify the list of interfaces in a range or in a comma-separated list.

```
cumulus@switch:~$ nv action clear interface swp1-5,swp20,swp25 qos buffer
QoS buffers cleared on swp1,swp2,swp3,swp4,swp5,swp20,swp25.
Action succeeded
```

{{%notice note%}}
Depending on the number of interfaces on which you want to clear QoS buffers, the `nv action clear interface <interface-list> qos buffer` command might take longer to complete. For example, for more than 1000 interfaces, the command might take 5 or more seconds to complete.
{{%/notice%}}

## Default Configuration Files

<details>
<summary>qos_features.conf</summary>

```
# /etc/cumulus/datapath/qos/qos_features.conf
#
# Copyright © 2021 NVIDIA CORPORATION & AFFILIATES. ALL RIGHTS RESERVED.
#
# This software product is a proprietary product of Nvidia Corporation and its affiliates
# (the "Company") and all right, title, and interest in and to the software
# product, including all associated intellectual property rights, are and
# shall remain exclusively with the Company.
#
# This software product is governed by the End User License Agreement
# provided with the software product. 

# packet header field used to determine the packet priority level
# fields include {802.1p, dscp, port}
traffic.packet_priority_source_set = [802.1p]
traffic.port_default_priority      = 0

# packet priority source values assigned to each internal cos value
# internal cos values {cos_0..cos_7}
# (internal cos 3 has been reserved for CPU-generated traffic)
# 802.1p values = {0..7}
traffic.cos_0.priority_source.8021p = [0]
traffic.cos_1.priority_source.8021p = [1]
traffic.cos_2.priority_source.8021p = [2]
traffic.cos_3.priority_source.8021p = [3]
traffic.cos_4.priority_source.8021p = [4]
traffic.cos_5.priority_source.8021p = [5]
traffic.cos_6.priority_source.8021p = [6]
traffic.cos_7.priority_source.8021p = [7]

# dscp values = {0..63}
#traffic.cos_0.priority_source.dscp = [0,1,2,3,4,5,6,7]
#traffic.cos_1.priority_source.dscp = [8,9,10,11,12,13,14,15]
#traffic.cos_2.priority_source.dscp = [16,17,18,19,20,21,22,23]
#traffic.cos_3.priority_source.dscp = [24,25,26,27,28,29,30,31]
#traffic.cos_4.priority_source.dscp = [32,33,34,35,36,37,38,39]
#traffic.cos_5.priority_source.dscp = [40,41,42,43,44,45,46,47]
#traffic.cos_6.priority_source.dscp = [48,49,50,51,52,53,54,55]
#traffic.cos_7.priority_source.dscp = [56,57,58,59,60,61,62,63]
# remark packet priority value
# fields include {802.1p, dscp}
traffic.packet_priority_remark_set = []

# packet priority remark values assigned from each internal cos value
# internal cos values {cos_0..cos_7}
# (internal cos 3 has been reserved for CPU-generated traffic)
# 802.1p values = {0..7}
#traffic.cos_0.priority_remark.8021p = [0]
#traffic.cos_1.priority_remark.8021p = [1]
#traffic.cos_2.priority_remark.8021p = [2]
#traffic.cos_3.priority_remark.8021p = [3]
#traffic.cos_4.priority_remark.8021p = [4]
#traffic.cos_5.priority_remark.8021p = [5]
#traffic.cos_6.priority_remark.8021p = [6]
#traffic.cos_7.priority_remark.8021p = [7]

# dscp values = {0..63}
#traffic.cos_0.priority_remark.dscp = [0]
#traffic.cos_1.priority_remark.dscp = [8]
#traffic.cos_2.priority_remark.dscp = [16]
#traffic.cos_3.priority_remark.dscp = [24]
#traffic.cos_4.priority_remark.dscp = [32]
#traffic.cos_5.priority_remark.dscp = [40]
#traffic.cos_6.priority_remark.dscp = [48]
#traffic.cos_7.priority_remark.dscp = [56]

# source.port_group_list = [source_port_group]
# source.source_port_group.packet_priority_source_set = [dscp]
# source.source_port_group.port_set = swp1-swp4,swp6
# source.source_port_group.port_default_priority = 0
# source.source_port_group.cos_0.priority_source.dscp = [0,1,2,3,4,5,6,7]
# source.source_port_group.cos_1.priority_source.dscp = [8,9,10,11,12,13,14,15]
# source.source_port_group.cos_2.priority_source.dscp = [16,17,18,19,20,21,22,23]
# source.source_port_group.cos_3.priority_source.dscp = [24,25,26,27,28,29,30,31]
# source.source_port_group.cos_4.priority_source.dscp = [32,33,34,35,36,37,38,39]
# source.source_port_group.cos_5.priority_source.dscp = [40,41,42,43,44,45,46,47]
# source.source_port_group.cos_6.priority_source.dscp = [48,49,50,51,52,53,54,55]
# source.source_port_group.cos_7.priority_source.dscp = [56,57,58,59,60,61,62,63]

# remark.port_group_list = [remark_port_group]
# remark.remark_port_group.packet_priority_remark_set = [dscp]
# remark.remark_port_group.port_set = swp1-swp4,swp6
# remark.remark_port_group.cos_0.priority_remark.dscp = [0]
# remark.remark_port_group.cos_1.priority_remark.dscp = [8]
# remark.remark_port_group.cos_2.priority_remark.dscp = [16]
# remark.remark_port_group.cos_3.priority_remark.dscp = [24]
# remark.remark_port_group.cos_4.priority_remark.dscp = [32]
# remark.remark_port_group.cos_5.priority_remark.dscp = [40]
# remark.remark_port_group.cos_6.priority_remark.dscp = [48]
# remark.remark_port_group.cos_7.priority_remark.dscp = [56]

# to configure priority flow control on a group of ports:
# -- assign cos value(s) to the cos list
# -- add or replace a port group names in the port group list
# -- for each port group in the list
#    -- populate the port set, e.g.
#       swp1-swp4,swp8,swp50s0-swp50s3
#    -- set a PFC buffer size in bytes for each port in the group
#    -- set the xoff byte limit (buffer limit that triggers PFC frames transmit to start)
#    -- set the xon byte delta (buffer limit that triggers PFC frames transmit to stop)
#    -- enable PFC frame transmit and/or PFC frame receive

# priority flow control
#pfc.port_group_list = [pfc_port_group]
#pfc.pfc_port_group.cos_list = []
#pfc.pfc_port_group.port_set = swp1-swp4,swp6
#pfc.pfc_port_group.port_buffer_bytes = 25000
#pfc.pfc_port_group.xoff_size = 10000
#pfc.pfc_port_group.xon_delta = 2000
#pfc.pfc_port_group.tx_enable = true
#pfc.pfc_port_group.rx_enable = true
#Specify cable length in mts
#pfc.pfc_port_group.cable_length = 10

# to configure pause on a group of ports:
# -- add or replace port group names in the port group list
# -- for each port group in the list
#    -- populate the port set, e.g.
#       swp1-swp4,swp8,swp50s0-swp50s3
#    -- set a pause buffer size in bytes for each port
#    -- set the xoff byte limit (buffer limit that triggers pause frames transmit to start)
#    -- set the xon byte delta (buffer limit that triggers pause frames transmit to stop)
#    -- enable pause frame transmit and/or pause frame receive

# link pause
# link_pause.port_group_list = [pause_port_group]
# link_pause.pause_port_group.port_set = swp1-swp4,swp6
# link_pause.pause_port_group.port_buffer_bytes = 25000
# link_pause.pause_port_group.xoff_size = 10000
# link_pause.pause_port_group.xon_delta = 2000
# link_pause.pause_port_group.rx_enable = true
# link_pause.pause_port_group.tx_enable = true
# Specify cable length in mts
# link_pause.pause_port_group.cable_length = 10

# Explicit Congestion Notification
# to configure ECN and RED on a group of ports:
# -- add or replace port group names in the port group list
# -- assign cos value(s) to the cos list
# -- for each port group in the list
#    -- populate the port set, e.g.
#       swp1-swp4,swp8,swp50s0-swp50s3
# -- to enable RED requires the latest traffic.conf
#Default ECN configuration on TC0
default_ecn_red_conf.egress_queue_list = [0]
default_ecn_red_conf.ecn_enable = true
default_ecn_red_conf.red_enable = false
default_ecn_red_conf.min_threshold_bytes = 150000
default_ecn_red_conf.max_threshold_bytes = 1500000
default_ecn_red_conf.probability = 100

#ecn_red.port_group_list = [ecn_red_port_group]
#ecn_red.ecn_red_port_group.egress_queue_list = [1]
#ecn_red.ecn_red_port_group.port_set = allports
#ecn_red.ecn_red_port_group.ecn_enable = true
#ecn_red.ecn_red_port_group.red_enable = false
#ecn_red.ecn_red_port_group.min_threshold_bytes = 40000
#ecn_red.ecn_red_port_group.max_threshold_bytes = 200000
#ecn_red.ecn_red_port_group.probability = 100

# Hierarchical traffic shaping
# to configure shaping at 2 levels:
#     - per egress queue egr_queue_0 - egr_queue_7
#     - port level aggregate
# -- add or replace a port group names in the port group list
# -- for each port group in the list
#    -- populate the port set, e.g.
#       swp1-swp4,swp8,swp50s0-swp50s3
#    -- set min and max rates in kbps for each egr_queue [min, max]
#    -- set max rate in kbps at port level
# shaping.port_group_list = [shaper_port_group]
# shaping.shaper_port_group.port_set = swp1-swp3,swp5,swp7s0-swp7s3
# shaping.shaper_port_group.egr_queue_0.shaper = [50000, 100000]
# shaping.shaper_port_group.egr_queue_1.shaper = [51000, 150000]
# shaping.shaper_port_group.egr_queue_2.shaper = [52000, 200000]
# shaping.shaper_port_group.egr_queue_3.shaper = [53000, 250000]
# shaping.shaper_port_group.egr_queue_4.shaper = [54000, 300000]
# shaping.shaper_port_group.egr_queue_5.shaper = [55000, 350000]
# shaping.shaper_port_group.egr_queue_6.shaper = [56000, 400000]
# shaping.shaper_port_group.egr_queue_7.shaper = [57000, 450000]
# shaping.shaper_port_group.port.shaper = 900000

# default egress scheduling weight per egress queue
# To be applied to all the ports if port_group profile not configured
# If you do not specify any bw_percent of egress_queues, those egress queues
# will assume DWRR weight 0 - no egress scheduling for those queues
# '0' indicates strict priority

default_egress_sched.egr_queue_0.bw_percent = 12
default_egress_sched.egr_queue_1.bw_percent = 13
default_egress_sched.egr_queue_2.bw_percent = 12
default_egress_sched.egr_queue_3.bw_percent = 13
default_egress_sched.egr_queue_4.bw_percent = 12
default_egress_sched.egr_queue_5.bw_percent = 13
default_egress_sched.egr_queue_6.bw_percent = 12
default_egress_sched.egr_queue_7.bw_percent = 13

# port_group profile for egress scheduling weight per egress queue
# If you do not specify any bw_percent of egress_queues, those egress queues
# will assume DWRR weight 0 - no egress scheduling for those queues
# '0' indicates strict priority
#egress_sched.port_group_list = [sched_port_group1]
#egress_sched.sched_port_group1.port_set = swp2
#egress_sched.sched_port_group1.egr_queue_0.bw_percent = 10
#egress_sched.sched_port_group1.egr_queue_1.bw_percent = 20
#egress_sched.sched_port_group1.egr_queue_2.bw_percent = 30
#egress_sched.sched_port_group1.egr_queue_3.bw_percent = 10
#egress_sched.sched_port_group1.egr_queue_4.bw_percent = 10
#egress_sched.sched_port_group1.egr_queue_5.bw_percent = 10
#egress_sched.sched_port_group1.egr_queue_6.bw_percent = 10
#egress_sched.sched_port_group1.egr_queue_7.bw_percent = 0

# PFC Watchdog Configuration
# Add the port to the port_group_list where you want to enable PFC Watchdog
# It will enable PFC Watchdog on all the traffic-class corresponding to
# the lossless switch-priority configured on the port.
#pfc_watchdog.port_group_list = [pfc_wd_port_group]
#pfc_watchdog.pfc_wd_port_group.port_set = swp3

# Cut-through is disabled by default on all chips with the exception of
# Spectrum.  On Spectrum cut-through cannot be disabled.
#cut_through_enable = false
```
</details>

<details>
<summary>qos_infra.conf</summary>

```
#
# Default qos-infra configuration for Mellanox Spectrum chip
#
# Copyright © 2021 NVIDIA CORPORATION & AFFILIATES. ALL RIGHTS RESERVED.
#
# This software product is a proprietary product of Nvidia Corporation and its affiliates
# (the "Company") and all right, title, and interest in and to the software
# product, including all associated intellectual property rights, are and
# shall remain exclusively with the Company.
#
# This software product is governed by the End User License Agreement
# provided with the software product. 

# scheduling algorithm: algorithm values = {dwrr}
scheduling.algorithm = dwrr

# priority groups
# supported group names are control, bulk, service1-6
traffic.priority_group_list = [bulk]

# internal cos values assigned to each priority group
# each cos value should be assigned exactly once
# internal cos values {0..7}
priority_group.bulk.cos_list = [0,1,2,3,4,5,6,7]

# Alias Name defined for each priority group
# Valid string between 0-255 chars
# Sample alias support for naming priority groups
#priority_group.bulk.alias = "Bulk"

# priority group ID assigned to each priority group
#priority_group.control.id = 7
#priority_group.service2.id = 2
priority_group.bulk.id = 0

# all priority groups share a service pool on Spectrum
# service pools assigned to each priority group
priority_group.bulk.service_pool = 0

# service pool assigned for lossless PGs
#flow_control.ingress_service_pool = 0

# --- ingress buffer space allocations ---
# total buffer
#  - ingress minimum buffer allocations
#  - ingress service pool buffer allocations
#  - priority group ingress headroom allocations
#  - ingress global headroom allocations
#  = total ingress shared buffer size

# ingress service pool buffer allocation: percent of total buffer
# If a service pool has no priority groups, the buffer is added
# to the shared buffer space.
ingress_service_pool.0.percent = 100

# Ingress buffer port.pool buffer : size in bytes
#port.service_pool.0.ingress_buffer.reserved = 10240
#port.service_pool.0.ingress_buffer.shared_size = 9000
#port.management.ingress_buffer.reserved = 0


# priority group minimum buffer allocation: size in bytes
# priority group shared buffer allocation: shared buffer size in bytes
# if a priority group has no packet priority values assigned to it, the buffers will not be allocated

#priority_group.bulk.ingress_buffer.reserved           = 0
#priority_group.bulk.ingress_buffer.shared_size        = 15

# ---- ingress dynamic buffering settings
# To enable ingress static pool, set the mode to 0
ingress_service_pool.0.mode = 1

# The ALPHA defines the max% of buffers (quota) available on a
# per ingress port OR ipool, Ingress PG, Egress TC, Egress port OR epool.
# ALPHA value equates to the following buffer limit calculated as:
# alpha%(alpha+1) = Max Buffer percentage

# https://community.mellanox.com/s/article/understanding-the-alpha-parameter-in-the-buffer-configuration-of-mellanox-spectrum-switches
# Each shared buffer pool can use a maximum of [total_buffer * (alpha / (alpha+1))]
# Configure quota values mapped to the following alpha values:
# Configuration value = alpha level:
# Both ALPHA_*(string representation) as well as integer values (old representation) will be supported for alpha
# 0/ALPHA_0  = alpha 0
# 1/ALPHA_1_128  = alpha 1/128
# 2/ALPHA_1_64  = alpha 1/64
# 3/ALPHA_1_32  = alpha 1/32
# 4/ALPHA_1_16  = alpha 1/16
# 5/ALPHA_1_8  = alpha 1/8
# 6/ALPHA_1_4  = alpha 1/4
# 7/ALPHA_1_2  = alpha 1/2
# 8/ALPHA_1  = alpha  1
# 9/ALPHA_2  = alpha  2
# 10/ALPHA_4 = alpha  4
# 11/ALPHA_8 = alpha  8
# 12/ALPHA_16 = alpha 16
# 13/ALPHA_32 = alpha 32
# 14/ALPHA_64 = alpha 64
# 15/ALPHA_INFINITY = alpha Infinity

# Ingress buffer per-port dynamic buffering alpha (Default: ALPHA_8)
#port.service_pool.0.ingress_buffer.dynamic_quota = ALPHA_8
#port.management.ingress_buffer.dynamic_quota = ALPHA_8


# Ingress buffer dynamic buffering alpha for lossless PGs (if any; Default: ALPHA_1)
#flow_control.ingress_buffer.dynamic_quota = ALPHA_1

# Ingress buffer per-PG dynamic buffering alpha (Default: ALPHA_8)
#priority_group.bulk.ingress_buffer.dynamic_quota = ALPHA_8

# --- egress buffer space allocations ---
# total egress buffer
#  - minimum buffer allocations
#  = total service pool buffer size
# service pool assigned for lossless PGs
#flow_control.egress_service_pool = 0

# service pool assigned for egress queues
egress_buffer.egr_queue_0.uc.service_pool = 0
egress_buffer.egr_queue_1.uc.service_pool = 0
egress_buffer.egr_queue_2.uc.service_pool = 0
egress_buffer.egr_queue_3.uc.service_pool = 0
egress_buffer.egr_queue_4.uc.service_pool = 0
egress_buffer.egr_queue_5.uc.service_pool = 0
egress_buffer.egr_queue_6.uc.service_pool = 0
egress_buffer.egr_queue_7.uc.service_pool = 0

# Service pool buffer allocation: percent of total
# buffer size.
egress_service_pool.0.percent = 100

# Egress buffer port.pool buffer : size in bytes
#port.service_pool.0.egress_buffer.uc.reserved = 10240
#port.service_pool.0.egress_buffer.uc.shared_size = 9000
#port.management.egress_buffer.reserved = 0

# Front panel port egress buffer limits enforced for each
# priority group.
# Unlimited egress buffers not supported on Spectrum.
#priority_group.bulk.unlimited_egress_buffer     = false

# if a priority group has no cos values assigned to it, the buffers will not be allocated

# Service pool mapping for MC.SP region
egress_buffer.cos_0.mc.service_pool = 0
egress_buffer.cos_1.mc.service_pool = 0
egress_buffer.cos_2.mc.service_pool = 0
egress_buffer.cos_3.mc.service_pool = 0
egress_buffer.cos_4.mc.service_pool = 0
egress_buffer.cos_5.mc.service_pool = 0
egress_buffer.cos_6.mc.service_pool = 0
egress_buffer.cos_7.mc.service_pool = 0
# Reserved and static shared buffer allocation for MC.SP region: size in bytes
#egress_buffer.cos_0.mc.reserved = 10240
#egress_buffer.cos_1.mc.reserved = 10240
#egress_buffer.cos_2.mc.reserved = 10240
#egress_buffer.cos_3.mc.reserved = 10240
#egress_buffer.cos_4.mc.reserved = 10240
#egress_buffer.cos_5.mc.reserved = 10240
#egress_buffer.cos_6.mc.reserved = 10240
#egress_buffer.cos_7.mc.reserved = 10240
#egress_buffer.cos_0.mc.shared_size = 40
#egress_buffer.cos_1.mc.shared_size = 40
#egress_buffer.cos_2.mc.shared_size = 40
#egress_buffer.cos_3.mc.shared_size = 40
#egress_buffer.cos_4.mc.shared_size = 40
#egress_buffer.cos_5.mc.shared_size = 40
#egress_buffer.cos_6.mc.shared_size = 40
#egress_buffer.cos_7.mc.shared_size = 40

# Shared buffer allocation for ePort.TC region : size in bytes.
#egress_buffer.egr_queue_0.uc.shared_size   = 40
#egress_buffer.egr_queue_1.uc.shared_size   = 40
#egress_buffer.egr_queue_2.uc.shared_size   = 40
#egress_buffer.egr_queue_3.uc.shared_size   = 40
#egress_buffer.egr_queue_4.uc.shared_size   = 40
#egress_buffer.egr_queue_5.uc.shared_size   = 40
#egress_buffer.egr_queue_6.uc.shared_size   = 40
#egress_buffer.egr_queue_7.uc.shared_size   = 40

# Minimum buffer allocation for ePort.TC region: size in bytes
#egress_buffer.egr_queue_0.uc.reserved = 1024
#egress_buffer.egr_queue_1.uc.reserved = 1024
#egress_buffer.egr_queue_2.uc.reserved = 1024
#egress_buffer.egr_queue_3.uc.reserved = 1024
#egress_buffer.egr_queue_4.uc.reserved = 1024
#egress_buffer.egr_queue_5.uc.reserved = 1024
#egress_buffer.egr_queue_6.uc.reserved = 1024
#egress_buffer.egr_queue_7.uc.reserved = 1024

# Reserved Egress buffer for TCs mapped to lossless SPs
#flow_control.egress_buffer.reserved = 0

# Egress buffer ePort.MC buffer : size in bytes
# the per-port limit on multicast packets (applies to all switch priorities)
#port.egress_buffer.mc.reserved = 10240
#port.egress_buffer.mc.shared_size = 92160

# To enable egress static pool, set the mode to 0
egress_service_pool.0.mode = 1

# Egress dynamic buffer pool configuration
# Replace the shared_size parameter with the dynamic_quota=n/ALPHA_x,
# where ‘n’ should be the configuration value for alpha.
# 		‘ALPHA_x’ should be string representation for alpha.
# Pls note : Same alpha configuration values can be used as mentioned in Ingress Dynamic Buffering section above
# Egress buffer per-port dynamic buffering quota (alpha ; Default: ALPHA_16)
#port.service_pool.0.egress_buffer.uc.dynamic_quota = ALPHA_16
#port.management.egress_buffer.dynamic_quota = ALPHA_8


# Egress buffer per-egress-queue dynamic buffering quota (alpha) for lossless egress queues (Default: ALPHA_INFINITY)
#flow_control.egress_buffer.dynamic_quota = ALPHA_1

# Egress buffer per-egress-queue dynamic buffering quota (alpha) for unicast (Default: ALPHA_8)
#egress_buffer.egr_queue_0.uc.dynamic_quota = ALPHA_8
#egress_buffer.egr_queue_1.uc.dynamic_quota = ALPHA_8
#egress_buffer.egr_queue_2.uc.dynamic_quota = ALPHA_8
#egress_buffer.egr_queue_3.uc.dynamic_quota = ALPHA_8
#egress_buffer.egr_queue_4.uc.dynamic_quota = ALPHA_8
#egress_buffer.egr_queue_5.uc.dynamic_quota = ALPHA_8
#egress_buffer.egr_queue_6.uc.dynamic_quota = ALPHA_8
#egress_buffer.egr_queue_7.uc.dynamic_quota = ALPHA_8

# Egress buffer per-egress-queue dynamic buffering quota (alpha) for multicast (Default: ALPHA_INFINITY)
#egress_buffer.egr_queue_0.mc.dynamic_quota = ALPHA_8
#egress_buffer.egr_queue_1.mc.dynamic_quota = ALPHA_8
#egress_buffer.egr_queue_2.mc.dynamic_quota = ALPHA_8
#egress_buffer.egr_queue_3.mc.dynamic_quota = ALPHA_8
#egress_buffer.egr_queue_4.mc.dynamic_quota = ALPHA_8
#egress_buffer.egr_queue_5.mc.dynamic_quota = ALPHA_8
#egress_buffer.egr_queue_6.mc.dynamic_quota = ALPHA_8
#egress_buffer.egr_queue_7.mc.dynamic_quota = ALPHA_8

# These parameters can be assigned to the virtual Multicast port as well (Default: ALPHA_1_4)
#egress_buffer.cos_0.mc.dynamic_quota = ALPHA_1_4
#egress_buffer.cos_1.mc.dynamic_quota = ALPHA_1_4
#egress_buffer.cos_2.mc.dynamic_quota = ALPHA_1_4
#egress_buffer.cos_3.mc.dynamic_quota = ALPHA_1_4
#egress_buffer.cos_4.mc.dynamic_quota = ALPHA_1_4
#egress_buffer.cos_5.mc.dynamic_quota = ALPHA_1_4
#egress_buffer.cos_6.mc.dynamic_quota = ALPHA_1_4
#egress_buffer.cos_7.mc.dynamic_quota = ALPHA_1_4

# internal cos values mapped to egress queues
# multicast queue: same as unicast queue
cos_egr_queue.cos_0.uc  = 0
cos_egr_queue.cos_0.cpu = 0

cos_egr_queue.cos_1.uc  = 1
cos_egr_queue.cos_1.cpu = 1

cos_egr_queue.cos_2.uc  = 2
cos_egr_queue.cos_2.cpu = 2

cos_egr_queue.cos_3.uc  = 3
cos_egr_queue.cos_3.cpu = 3

cos_egr_queue.cos_4.uc  = 4
cos_egr_queue.cos_4.cpu = 4

cos_egr_queue.cos_5.uc  = 5
cos_egr_queue.cos_5.cpu = 5

cos_egr_queue.cos_6.uc  = 6
cos_egr_queue.cos_6.cpu = 6

cos_egr_queue.cos_7.uc  = 7
cos_egr_queue.cos_7.cpu = 7
```
</details>

## Caveats

### Configure QoS and Breakout Ports Simultaneously

If you configure both breakout ports and QoS settings for breakout interfaces at the same time, errors might occur.

You must apply breakout port configuration before QoS configuration on the breakout ports. If you are using NVUE, configure breakout ports and perform an `nv config apply` first, then configure QoS settings on the breakout ports followed by another `nv config apply`. If you are using linux file configuration, modify `ports.conf` first, `reload switchd`, then modify `/etc/cumulus/datapath/qos/qos_features.conf` and `reload switchd` a second time.

### QoS Settings on Bond Member Interfaces

If you use Linux commands to apply QoS settings on bond member interfaces instead of the logical bond interface, the members must share identical QoS configuration. If the configuration is not identical between bond interfaces, the bond inherits the `_last_ interface` you apply to the bond.

If QoS settings do not match, `switchd reload` fails; however, `switchd restart` does not fail.

NVUE rejects QoS configurations on bond member interfaces and shows an error when you try to apply the configurations; you must apply all QoS configuration on logical bond interfaces.

<!-- vale off -->
### Cut-through Switching
<!-- vale on -->
You cannot disable cut-through switching on Spectrum ASICs. Cumulus Linux ignores the `cut_through_enable = false` setting in the `/etc/cumulus/datapath/qos/qos_features.conf` file.
