---
title: Open Telemetry Export
author: NVIDIA
weight: 1232
toc: 3
---
Telemetry enables you to collect, send, and analyze large amounts of data, such as traffic statistics, port status, device health and configuration, and events. This data helps you monitor switch performance, health and behavior, traffic patterns, and <span class="a-tooltip">[QoS](## "Quality of Service")</span>.

## Configure Open Telemetry

Cumulus Linux supports {{<exlink url="https://github.com/open-telemetry/" text="open telemetry (OTEL)">}} export. You can use <span class="a-tooltip">[OTLP](## "open telemetry protocol")</span> to export metrics, such as interface counters, buffer statistics, ACL metrics, 802.1X statistics, LLDP statistics, AI Ethernet metrics, control plane metrics, histogram collection, platform statistics, patch metrics, routing metrics, and `systemd` statistics to an external collector for analysis and visualization.

{{%notice note%}}
Cumulus Linux supports open telemetry export on switches with the Spectrum-2 ASIC and later. Switches with the Spectrum-1 ASIC support open telemetry export as a Beta feature with a reduced set of statistics. Refer to {{<link url="#open-telemetry-on-spectrum-1-switches" text="Open Telemetry on Spectrum-1 Switches">}}.
{{%/notice%}}

To enable open telemetry:

```
cumulus@switch:~$ nv set system telemetry export otlp state enabled 
cumulus@switch:~$ nv config apply
```

When you enable open telemetry, the switch collects and exports [system information](#system-information-format) metrics to the configured external collector by default. In addition, you can enable open telemetry to collect and export [interface statistics](#interface-statistics), [buffer statistics](#buffer-statistics), [histogram data](#histogram-data), [control plane statistics](#control-plane-statistics), [platform statistics](#platform-statistics), and [routing metrics](#routing-metrics).

### ACL Statistics

When you enable open telemetry for ACL statistics, the switch exports [ACL](#acl-statistic-format) interface metrics (such as packet and byte count) for all the interfaces to which you apply ACLs.

```
cumulus@switch:~$ nv set system telemetry acl-stats export state enabled 
cumulus@switch:~$ nv config apply
```

To enable open telemetry for ACL configuration and operational metrics (such as matches and actions for each ACL):

```
cumulus@switch:~$ nv set system telemetry acl-stats class acl-set state enabled 
cumulus@switch:~$ nv config apply
```

You can adjust the ACL statistics sample interval (in seconds). You can specify a value between 1 and 86400. The default value is 5.

```
cumulus@switch:~$ nv set system telemetry acl-stats sample-interval 100
cumulus@switch:~$ nv config apply
```

### AI Ethernet Statistics

When you enable open telemetry for AI Ethernet statistics, the switch exports [adaptive routing, SRv6, and packet trimming statistics](#ai-ethernet-statistic-format):

```
cumulus@switch:~$ nv set system telemetry ai-ethernet-stats export state enabled
cumulus@switch:~$ nv config apply
```

You can adjust the adaptive routing statistics sample interval (in seconds). You can specify a value between 1 and 86400. The default setting is 1 second.

```
cumulus@switch:~$ nv set system telemetry ai-ethernet-stats sample-interval 40
cumulus@switch:~$ nv config apply
```

{{%notice note%}}
- To export adaptive routing metrics, you must {{<link url="Equal-Cost-Multipath-Load-Sharing/#enable-adaptive-routing" text="enable adaptive routing">}}.
- To export packet trimming metrics, you must {{<link url="Packet-Trimming" text="enable packet trimming">}}.
- To export SRv6 metrics, you must {{<link url="Segment-Routing" text="enable segment routing">}}.
{{%/notice%}}

### Buffer Statistics

When you enable open telemetry for buffer statistics, the switch exports interface and switch [buffer occupancy and watermark](#buffer-statistic-format) metrics.

```
cumulus@switch:~$ nv set system telemetry buffer-stats export state enabled 
cumulus@switch:~$ nv config apply
```

To show buffer statistics configuration, run the `nv show system telemetry buffer-stats` command.

### Control Plane Statistics

When you enable open telemetry for control plane statistics, the switch exports all counters for [control plane packets](#control-plane-statistic-format):

```
cumulus@switch:~$ nv set system telemetry control-plane-stats export state enabled
cumulus@switch:~$ nv config apply
```

You can adjust the control plane statistics sample interval (in seconds). You can specify a value between 1 and 86400. The default value is 1.

```
cumulus@switch:~$ nv set system telemetry control-plane-stats sample-interval 100
cumulus@switch:~$ nv config apply
```

You can enable these additional control plane statistics:
- All ingress packets.
- Ingress IPv4 packets.
- Ingress IPv6 packets.
- All egress packets.
- Egress IPv4 packets.
- Egress IPv6 packets.

To enable all ingress packets:

```
cumulus@switch:~$ nv set system telemetry control-plane-stats ingress export state enabled
```

To enable all ingress IPv4 packets:

```
cumulus@switch:~$ nv set system telemetry control-plane-stats ingress ipv4 export state enabled
```

To enable all ingress IPv6 packets:

```
cumulus@switch:~$ nv set system telemetry control-plane-stats ingress ipv6 export state enabled 
```

To enable all egress packets:

```
cumulus@switch:~$ nv set system telemetry control-plane-stats egress export state enabled
```

To enable all egress IPv4 packets:

```
cumulus@switch:~$ nv set system telemetry control-plane-stats egress ipv4 export state enabled
```

To enable all egress IPv6 packets:

```
cumulus@switch:~$ nv set system telemetry control-plane-stats egress ipv6 export state enabled
```

To export the drop counters for the {{<link url="Access-Control-List-Configuration/#control-plane-punt-classifier" text="control plane punt classifier">}}, enable the `punt-classifier` class:

```
cumulus@switch:~$ nv set system telemetry control-plane-stats class punt-classifier state enabled
cumulus@switch:~$ nv config apply
```

To set the sample interval, in seconds, for this class, run the `nv set system telemetry control-plane-stats class punt-classifier sample-interval` command. You can specify a value between 10 and 86400. The default value is 60.

```
cumulus@switch:~$ nv set system telemetry control-plane-stats class punt-classifier sample-interval 60
cumulus@switch:~$ nv config apply
```

To export the punt classifier counters to a single destination when you export to more than one collector, enable the class in a statistics group instead of globally:

```
cumulus@switch:~$ nv set system telemetry stats-group PUNT-GROUP control-plane-stats class punt-classifier state enabled
cumulus@switch:~$ nv set system telemetry stats-group PUNT-GROUP control-plane-stats class punt-classifier sample-interval 60
cumulus@switch:~$ nv set system telemetry export otlp grpc destination 10.1.1.100 stats-group PUNT-GROUP
cumulus@switch:~$ nv config apply
```

To show the punt classifier telemetry configuration, run the `nv show system telemetry control-plane-stats class punt-classifier` command. Clearing the counters with the `nv action clear system control-plane punt-classifier` command does not change the exported values.

To show control plane statistics, run the `nv show system telemetry control-plane-stats` command.

```
cumulus@switch:~$ nv show system control-plane software-statistics 
                                   operational 
---------------------------------  ----------- 
ingress 
  ipv4 
    udp 
      rcv-buf-errors               0 
      no-ports                     0 
      in-errors                    0 
      in-datagrams                 4103 
    tcp 
      in-segs                      1224998 
      in-errs                      0 
    ipext 
      in-truncated-pkts            0 
      in-no-routes                 0 
      in-no-ect-pkts               0 
      in-mcast-pkts                0 
      in-mcast-octets              0 
      in-ect1-pkts                 0 
      in-ect0-pkts                 0 
      in-ce-pkts                   0 
      in-bcast-pkts                0 
    ip 
      reasm-reqds                  0 
      reasm-oks                    0 
      reasm-fails                  0 
      in-unknown-protos            0 
      in-receives                  0 
      in-hdr-errors                0 
      in-discards                  0 
      in-delivers                  0 
      in-addr-errors               0 
      forw-datagrams               0 
    icmp 
      in-time-excds                0 
      in-redirects                 0 
      in-msgs                      0 
      in-errors                    0 
      in-echos                     0 
      in-echo-reps                 0 
      in-dest-unreachs             0 
  ipv6 
    udp6 
      rcv-buf-errors               0 
      no-ports                     0 
      in-errors                    0
...
```

To show all control plane ingress statistics:

```
cumulus@switch:~$ nv show system control-plane software-statistics ingress 
```

To show all control plane ingress IPv4 statistics:

```
cumulus@switch:~$ nv show system control-plane software-statistics ingress ipv4 
```

To show all control plane ingress IPv6 statistics:

```
cumulus@switch:~$ nv show system control-plane software-statistics ingress ipv6  
```

To show all control plane egress statistics:

```
cumulus@switch:~$ nv show system control-plane software-statistics egress 
```

To show all control plane egress IPv4 statistics:

```
cumulus@switch:~$ nv show system control-plane software-statistics egress ipv4   
```

To show all control plane egress IPv6 statistics:

```
cumulus@switch:~$ nv show system control-plane software-statistics egress ipv6 
```

### 802.1X Statistics

When you enable open telemetry for 802.1X statistics, the switch exports [802.1X](#8021x-statistic-format) operational non-counter statistics for all interfaces configured for 802.1X:

```
cumulus@switch:~$ nv set system telemetry dot1x-stats export state enabled
cumulus@switch:~$ nv config apply
```

To enable open telemetry for 802.1X operational counters:

```
cumulus@switch:~$ nv set system telemetry dot1x-stats class supplicant-counters state enabled
cumulus@switch:~$ nv config apply
```

To enable open telemetry for informational 802.1X statistics:

```
cumulus@switch:~$ nv set system telemetry dot1x-stats class dot1x-info state enabled 
cumulus@switch:~$ nv config apply
```

You can adjust the 802.1X statistics sample interval (in seconds). You can specify a value between 1 and 86400 (86400 seconds is one day). The default value is 60.

```
cumulus@switch:~$ nv set system telemetry dot1x-stats sample-interval 100
cumulus@switch:~$ nv config apply
```

To enable open telemetry for RADIUS server 802.1X statistics:

```
cumulus@switch:~$ nv set system telemetry dot1x-stats class server-metrics state enabled 
cumulus@switch:~$ nv config apply
```

To export RADIUS server 802.1X statistics, you must also enable the parent 802.1X statistics (`nv set system telemetry dot1x-stats export state enabled`) and 802.1X operational counters (`nv set system telemetry dot1x-stats class dot1x-info state enabled`).

### Histogram Data

When you enable open telemetry for histogram data, your buffer, counter, latency, and microburst {{<link url="ASIC-Monitoring#histogram-collection" text="histogram collection configuration">}} defines the data that the switch exports:

```
cumulus@switch:~$ nv set system telemetry histogram export state enabled
cumulus@switch:~$ nv config apply
```

#### Temporality Mode

Histogram temporality mode lets you choose how to aggregate and report histogram data over time.

Cumulus Linux supports the following temporality modes:
- Delta mode captures only the new data recorded after the last export, reflecting the rate of change instead of cumulative totals. Each export includes only the counts collected within the latest time window; previous values do not carry over to the next reporting cycle. This is the default setting.
- Cumulative mode reports the total count from the beginning of the measurement period. Each export includes all previously reported values along with newly recorded data, ensuring that the metric continues to grow until the measurement cycle resets. This approach prevents the metric from resetting between reports.

{{%notice note%}}
Changing the temporality mode:
- Impacts both snapshot file collection and metric data export.
- Restarts the histogram service, initiating a new measurement cycle.
{{%/notice%}}

To change the temporality mode, run the `nv set system telemetry histogram temporality <mode>` command. The following command sets the temporality mode to cumulative:

```
cumulus@switch:~$ nv set system telemetry histogram temporality cumulative
cumulus@switch:~$ nv config apply
```

To reset the temporality mode to the default value (`delta`), run the `nv unset system telemetry histogram temporality` command or set the mode to delta with the `nv set system telemetry histogram temporality delta` command.

To show histogram data configuration, run the `nv show system telemetry histogram` command.

### Interface Statistics

When you enable open telemetry for interface statistics, the switch exports [interface statistics](#interface-statistic-format) on all configured interfaces:

```
cumulus@switch:~$ nv set system telemetry interface-stats export state enabled
cumulus@switch:~$ nv config apply
```

You can adjust the interface statistics sample interval (in seconds). You can specify a value between 1 and 86400. The default value is 1.

```
cumulus@switch:~$ nv set system telemetry interface-stats sample-interval 100
cumulus@switch:~$ nv config apply
```

You can enable these additional interface statistics:
- Traffic Class and Switch Priority metrics for ingress buffer traffic classes (0 through 15) and egress buffer priority groups (0 through 7)
- PHY for interface PHY metrics
- Link debounce metrics

{{< tabs "TabID35 ">}}
{{< tab "Traffic Class and Switch Priority ">}}

When you enable these settings, the switch exports `interface_pg` and `interface_tc` counters for the defined priority groups and traffic classes:

```
cumulus@switch:~$ nv set system telemetry interface-stats ingress-buffer priority-group 4
cumulus@switch:~$ nv set system telemetry interface-stats egress-buffer traffic-class 12
cumulus@switch:~$ nv config apply
```

You can enable additional switch priority interface statistic collection on all configured interfaces for specific switch priority values:

```
cumulus@switch:~$ nv set system telemetry interface-stats switch-priority 4
cumulus@switch:~$ nv config apply
```

{{< /tab >}}
{{< tab "PHY">}}

When you enable this setting, the switch exports `nvswitch_interface_phy` and `nvswitch_interface_raw` interface PHY counters:

```
cumulus@switch:~$ nv set system telemetry interface-stats class phy state enabled
cumulus@switch:~$ nv config apply
```

{{< /tab >}}
{{< tab "Link Debounce">}}

When you enable this setting, the switch exports `nvswitch_interface_link_debounce` counters:

```
cumulus@switch:~$ nv set system telemetry interface-stats class debounce state enabled
cumulus@switch:~$ nv config apply
```

You can adjust the link debounce statistics sample interval (in seconds). You can specify a value between 10 and 86400. The default value is 10.

```
cumulus@switch:~$ nv set system telemetry interface-stats class debounce sample-interval 40
cumulus@switch:~$ nv config apply
```

{{< /tab >}}
{{< /tabs >}}

To show interface statistics configuration, run the `nv show system telemetry interface-stats` command.

### PFC Watchdog Statistics

<!-- REVIEW: Drafted from the "PFC Watchdog and Queue Telemetry Export (xAI)" functional spec (rev 0.2, 2026-12-07; FR 4856490). The spec lists these commands as customer-facing; the command reference does not have them yet, so they are unverified. Delete this comment before publishing. -->

On a switch with the Spectrum-4 or Spectrum-6 ASIC, you can export [PFC watchdog statistics](#interface-statistic-format) for each physical interface that has PFC watchdog enabled. PFC watchdog statistics export is disabled by default. To enable the export, run the `nv set system telemetry pfc-watchdog-stats export state enabled` command:

```
cumulus@switch:~$ nv set system telemetry pfc-watchdog-stats export state enabled
cumulus@switch:~$ nv config apply
```

You can adjust the PFC watchdog statistics sample interval (in seconds). You can specify a value between 30 and 86400. The default value is 30, which is also the minimum.

```
cumulus@switch:~$ nv set system telemetry pfc-watchdog-stats sample-interval 60
cumulus@switch:~$ nv config apply
```

To show the PFC watchdog statistics configuration, run the `nv show system telemetry pfc-watchdog-stats` command.

{{%notice note%}}
- This setting controls only the OTLP and gNMI export of the PFC watchdog metrics. It does not affect the output of the `nv show interface <interface-id> qos pfc-watchdog` command.
- The switch exports the head-of-queue discard and RX pause transition statistics with interface statistics, not with this setting.
- Global telemetry and OTLP or gNMI export settings, such as `nv set system telemetry export otlp state enabled`, still apply.
{{%/notice%}}

### LLDP Statistics

When you enable LLDP statistic open telemetry, the switch exports neighbor, port, and chassis information. LLDP metrics are useful to get a network topology to optimize and efficiently use network resources. Knowing the network layout makes it easier to configure network devices. To enable the [LLDP statistics](#lldp-statistic-format):

```
cumulus@switch:~$ nv set system telemetry lldp export state enabled
cumulus@switch:~$ nv config apply
```

You can adjust the LLDP statistics sample interval (in seconds). You can specify a value between 1 and 86400. The default value is 5.

```
cumulus@switch:~$ nv set system telemetry lldp sample-interval 10
cumulus@switch:~$ nv config apply
```

### Platform Statistics

When you enable platform statistic open telemetry, the switch exports data about the CPU, disk, filesystem, memory, sensor health, transceiver information. To enable all [platform statistics](#platform-statistic-format) globally:

```
cumulus@switch:~$ nv set system telemetry platform-stats export state enabled
cumulus@switch:~$ nv config apply
```

If you do not want to enable all platform statistics, you can enable or disable individual platform telemetry components or adjust the sample interval for individual components. The default sample interval is 60 seconds.

{{< tabs "TabID393 ">}}
{{< tab "ASIC Resource">}}

To enable ASIC resource statistics:

```
cumulus@switch:~$ nv set system telemetry platform-stats class asic-resource state enabled
cumulus@switch:~$ nv config apply
```

To adjust the sample interval for ASIC resource statistics:

```
cumulus@switch:~$ nv set system telemetry platform-stats class asic-resource sample-interval 100
cumulus@switch:~$ nv config apply
```


{{< /tab >}}
{{< tab "CPU">}}

To enable CPU statistics:

```
cumulus@switch:~$ nv set system telemetry platform-stats class cpu state enabled
cumulus@switch:~$ nv config apply
```

To adjust the sample interval for CPU statistics:

```
cumulus@switch:~$ nv set system telemetry platform-stats class cpu sample-interval 100
cumulus@switch:~$ nv config apply
```

{{< /tab >}}
{{< tab "Disk">}}

To enable disk statistics:

```
cumulus@switch:~$ nv set system telemetry platform-stats class disk state enabled
cumulus@switch:~$ nv config apply
```

To adjust the sample interval for disk statistics:

```
cumulus@switch:~$ nv set system telemetry platform-stats class disk sample-interval 100
cumulus@switch:~$ nv config apply
```

{{< /tab >}}
{{< tab "Filesystem">}}

To enable filesystem statistics:

```
cumulus@switch:~$ nv set system telemetry platform-stats class file-system state enabled
cumulus@switch:~$ nv config apply
```

To adjust the sample interval for filesystem statistics:

```
cumulus@switch:~$ nv set system telemetry platform-stats class file-system sample-interval 100
cumulus@switch:~$ nv config apply
```

{{< /tab >}}
{{< tab "Memory">}}

To enable memory statistics:

```
cumulus@switch:~$ nv set system telemetry platform-stats class memory state enabled
cumulus@switch:~$ nv config apply
```

To adjust the sample interval for memory statistics:

```
cumulus@switch:~$ nv set system telemetry platform-stats class memory sample-interval 100
cumulus@switch:~$ nv config apply
```

{{< /tab >}}
{{< tab "Environment sensor and Power Supply">}}

To enable environment sensor and power supply statistics:

```
cumulus@switch:~$ nv set system telemetry platform-stats class environment-sensor state enabled
cumulus@switch:~$ nv config apply
```

To adjust the sample interval for environment sensor and power supply statistics:

```
cumulus@switch:~$ nv set system telemetry platform-stats class environment-sensor sample-interval 100
cumulus@switch:~$ nv config apply
```

{{< /tab >}}
{{< tab "Transceivers">}}

To enable transceiver statistics:

```
cumulus@switch:~$ nv set system telemetry platform-stats class transceiver-info state enabled
cumulus@switch:~$ nv config apply
```

To adjust the sample interval for transceiver statistics:

```
cumulus@switch:~$ nv set system telemetry platform-stats class transceiver-info sample-interval 100
cumulus@switch:~$ nv config apply
```

{{< /tab >}}
<!-- NOT SUPPORTED IN 5.19, commented out 2026-10-30 (Ilia Yanover: 5.19 does not officially support CPO). To restore, remove this comment wrapper and undo the escapes: put the inner comment delimiters (written with a slash inserted) and the Hugo shortcodes (written with a slash and asterisk) back to normal.
{{</* tab "Laser Source" */>}}

Laser source statistics cover the external laser sources (ELS) on a switch with co-packaged optics (CPO). The switch exports ELS inventory, operational and error status, temperature, power consumption, and ICC current. On a switch without CPO hardware, enabling the class has no effect.

To enable laser source statistics:

```
cumulus@switch:~$ nv set system telemetry platform-stats class laser-source-info state enabled
cumulus@switch:~$ nv config apply
```

To adjust the sample interval for laser source statistics, run the `nv set system telemetry platform-stats class laser-source-info sample-interval` command. You can set a value between 60 and 86400 seconds. The default value is 60 seconds.

```
cumulus@switch:~$ nv set system telemetry platform-stats class laser-source-info sample-interval 100
cumulus@switch:~$ nv config apply
```

To return the class to its default settings, run the `nv unset system telemetry platform-stats class laser-source-info` command.

To show the laser source data on the switch itself, see {{</* link url="Monitoring-Interfaces-and-Transceivers-with-NVUE/#show-laser-sources" text="Show Laser Sources" */>}}.

{{</* /tab */>}}
-->
{{< tab "Platform Information">}}

To enable platform information statistics, such as the time of last reboot, the last reboot reason, or hardware details such as the chassis version, model name, part number, serial number, and type:

```
cumulus@switch:~$ nv set system telemetry platform-stats class platform-info state enabled
cumulus@switch:~$ nv config apply
```

{{< /tab >}}
{{< /tabs >}}

To show platform statistics configuration, run the `nv show system telemetry platform-stats` command.

### Routing Metrics

To enable open telemetry for layer 3 [routing metrics](#routing-metrics-format), enable the OTEL routing service:

```
cumulus@switch:~$ nv set system telemetry router export state enabled
cumulus@switch:~$ nv config apply
```

{{%notice note%}}
To export any of the routing metrics, you must first enable the OTEL routing service.
{{%/notice%}}

To enable collection and export of BGP peer state statistics across all VRFs:

```
cumulus@switch:~$ nv set system telemetry router bgp export state enabled
cumulus@switch:~$ nv config apply
```

To enable collection and export of statistics for all BGP peers under a specific VRF, run the `nv set system telemetry router vrf <vrf-id> bgp export state enabled` command; for example:

```
cumulus@switch:~$ nv set system telemetry router vrf RED bgp export state enabled
cumulus@switch:~$ nv config apply
```

To enable collection and export of statistics for a specific BGP peer under a specific VRF, run the `nv set system telemetry router vrf <vrf-id> bgp peer <peer-id> export state enabled` command; for example:

```
cumulus@switch:~$ nv set system telemetry router vrf RED bgp peer swp1 export state enabled
cumulus@switch:~$ nv config apply
```

To enable collection and export of statistics for the IP routing table across all VRFs:

```
cumulus@switch:~$ nv set system telemetry router rib export state enabled
cumulus@switch:~$ nv config apply 
```

To enable collection and export of statistics for the IP routing table for a specific VRF, run the `nv set system telemetry router vrf <vrf-id> rib export state enabled` command; for example::

```
cumulus@switch:~$ nv set system telemetry router vrf RED rib export state enabled
cumulus@switch:~$ nv config apply
```

You can adjust the sample interval (in seconds) for routing metrics. You can specify a value in multiples of 10 up to 60. The default value is 30.

```
cumulus@switch:~$ nv set system telemetry router sample-interval 40
cumulus@switch:~$ nv config apply
```

{{%notice note%}}
- You can disable BGP export across all VRFs with the `nv set telemetry router bgp export state disabled` command and enable it only for specific VRFs with the `nv set telemetry router vrf <vrf-id> bgp export state enabled` command.
- You can also disable BGP export across all peers in a VRF with the `nv set telemetry router vrf <vrf-id> bgp export state disabled` command, and enable telemetry only for specific peers in the VRF with the `nv set telemetry router vrf <vrf-id> bgp peer <peer> export state enabled` command.
{{%/notice%}}

To show routing metrics configuration settings, run the `nv show system telemetry router` command.

### Software Statistics

[Software statistics](#software-statistics-format) telemetry currently includes `systemd` unit metrics. When you enable `systemd` metrics, the switch exports unit-level metrics, efficiently reporting only relevant data depending on the service state to ensure minimal performance overhead. You can collect additional `systemd` metrics by enabling process-level metrics.

To enable `systemd` unit metrics:

```
cumulus@switch:~$ nv set system telemetry software-stats systemd export state enabled
cumulus@switch:~$ nv config apply
```

To enable `systemd` process-level statistics:

```
cumulus@switch:~$ nv set system telemetry software-stats systemd process-level enabled 
cumulus@switch:~$ nv config apply
```

You can adjust the software routing statistics sample interval (in seconds). You can specify a value between 60 and 86400. The default setting is 60 seconds.

```
cumulus@switch:~$ nv set system telemetry software-stats systemd sample-interval 100
cumulus@switch:~$ nv config apply
```

By default, the switch collects statistics for the following units:

{{< expand "Units collected by default" >}}
- `asic-monitor.service`
- `frr.service`
- `hostapd.service`
- `hw-management-sync.service`
- `netq-agent.service`
- `netqd.service`
- `nginx.service`
- `ntpsec.service`
- `nv-telemetry.service`
- `nvued.service`
- `prometheus-node-exporter.service`
- `prometheus-sdk-stats.service`
- `ptp4l.service`
- `snmpd.service`
- `switchd.service`
- `sx_sdk.service`
- `wd_keepalive.service`
{{< /expand >}}
<br>
If a `systemd` unit is not active, the switch only collects the unit state, reducing unnecessary data processing.

You can configure custom profiles to collect statistics for specific units. To configure a custom profile, run the `nv set system telemetry software-stats systemd unit-profile <profile-name> unit <unit>` command to provide a custom profile name and the unit you want to monitor. You must then set the custom profile you want to use as the active profile. You can configure multiple units in a custom profile. Only one profile can be active at a time.

The following example configures a custom profile called CUSTOM1 that collects statistics about the NGINX unit and the NVUE unit, and a custom profile called CUSTOM2 that collects statistics about the FRR unit. The example then sets CUSTOM2 as the active profile:

```
cumulus@switch:~$ nv set system telemetry software-stats systemd unit-profile CUSTOM1 unit nginx.service
cumulus@switch:~$ nv set system telemetry software-stats systemd unit-profile CUSTOM1 unit nvued.service
cumulus@switch:~$ nv set system telemetry software-stats systemd unit-profile CUSTOM2 unit frr.service
cumulus@switch:~$ nv set system telemetry software-stats systemd active-profile CUSTOM2
cumulus@switch:~$ nv config apply
```

To show `systemd` software statistics configuration, run the `nv show system telemetry software-stats systemd` command:

```
cumulus@switch:~$ nv show system telemetry software-stats systemd 
                 applied 
---------------  --------
sample-interval  100     
process-level    disabled
active-profile   CUSTOM2 
export                   
  state          enabled 
[unit-profile]   CUSTOM1 
[unit-profile]   CUSTOM2 
[unit-profile]   default
```

To show the default profile and all configured custom profiles, run the `nv show system telemetry software-stats systemd unit-profile` command:

```
cumulus@switch:~$ nv show system telemetry software-stats systemd unit-profile 
         Summary                               
-------  --------------------------------------
CUSTOM1  unit:                    nginx.service
         unit:                    nvued.service
CUSTOM2  unit:                    frr.service
default  unit:             asic-monitor.service
         unit:                      frr.service
         unit:                  hostapd.service
         unit:       hw-management-sync.service
         unit:               netq-agent.service
         unit:                    netqd.service
         unit:                    nginx.service
         unit:                   ntpsec.service
         unit:             nv-telemetry.service
         unit:                    nvued.service
         unit: prometheus-node-exporter.service
         unit:     prometheus-sdk-stats.service
         unit:                    ptp4l.service
         unit:                    snmpd.service
         unit:                  switchd.service
         unit:                   sx_sdk.service
         unit:             wd_keepalive.service
```

To show the units configured for a specific profile, run the `nv show system telemetry software-stats systemd unit-profile <profile-id>` command:

```
cumulus@switch:~$ nv show system telemetry software-stats systemd unit-profile CUSTOM1
        operational    applied      
------  -------------  -------------
[unit]  nginx.service  nginx.service
[unit]  nvued.service  nvued.service
```

To show if {{<link url="#customize-export" text="exporting software statistics is enabled">}}, run the `nv show system telemetry software-stats systemd export` command:

```
cumulus@switch:~$ nv show system telemetry software-stats systemd export  
       applied 
-----  --------
state  enabled
```

### WJH Events and Metrics

When you enable WJH telemetry, the switch exports {{<link title="What Just Happened (WJH)" text="What Just Happened (WJH)">}} aggregate drop and layer 1 events as formatted OTEL log records. The switch also exports two {{<link url="#wjh-events-and-metrics-format" text="WJH metrics">}} about WJH channels: the total number of dropped packets reported for a channel and which triggers are enabled for each channel. The WJH channel and trigger configuration determines which events the switch produces.

To enable the WJH events and metrics export:

```
cumulus@switch:~$ nv set system telemetry wjh export state enabled
cumulus@switch:~$ nv config apply
```

To enable export of a specific WJH channel, run the `nv set system telemetry wjh channel <channel-name>` command:

```
cumulus@switch:~$ nv set system telemetry wjh channel acl
cumulus@switch:~$ nv config apply
```

You can adjust the WJH metrics sample interval (in seconds). You can specify a value in multiples of 10 up to 60. The default value is 30.

```
cumulus@switch:~$ nv set system telemetry wjh sample-interval 10
cumulus@switch:~$ nv config apply
```

To show WJH metrics configuration, run the `nv show system telemetry wjh` command.

### gRPC OTLP Export

To configure the open telemetry export destination:

1. Configure gRPC to communicate with the collector by providing the collector destination IP address or hostname. Specify the port to use for communication if it is different from the default port 8443:

   ```
   cumulus@switch:~$ nv set system telemetry export otlp grpc destination 10.1.1.100 
   cumulus@switch:~$ nv set system telemetry export otlp grpc port 4317
   cumulus@switch:~$ nv config apply
   ```

2. Configure an X.509 certificate to secure the gRPC connection:

   ```
   cumulus@switch:~$ nv set system telemetry export otlp grpc certificate <ca-certificate>
   cumulus@switch:~$ nv config apply
   ```

By default, OTLP export is in **secure** mode that requires a CA certificate. For connections without a configured certificate, you must enable `insecure` mode with the `nv set system telemetry export otlp grpc insecure enabled` command.

3. Configure the VRF where the export destination is reachable. The `default` VRF is the default value:

    ```
    cumulus@switch:~$ set system telemetry export vrf RED
    cumulus@switch:~$ nv config apply
    ```

### Customize Export

By default, the switch exports all statistics enabled {{<link url="#configure-open-telemetry" text="globally">}} (with the `nv set system telemetry <statistics>` command) to all configured OTLP destinations. If you want to export different metrics to different OTLP destinations, you can customize the export by specifying a statistics group to control which statistics you export and the sample interval for a destination.

{{%notice note%}}
Statistics groups inherit global OTLP export configurations by default. More specific configuration under a statistics group, such as enabling or disabling a statistic type or changing the sample interval overrides any global OTLP configuration.
{{%/notice%}}

The following example:
- Configures STAT-GROUP1 to export all platform statistics (`platform-stats`) but not interface statistics (`interface-stats`).
- Applies the STAT-GROUP1 configuration to the OTLP destination 10.1.1.100.

```
cumulus@switch:~$ nv set system telemetry stats-group STAT-GROUP1 platform-stats export state enabled
cumulus@switch:~$ nv set system telemetry stats-group STAT-GROUP1 interface-stats export state disabled
cumulus@switch:~$ nv set system telemetry export otlp grpc destination 10.1.1.100 stats-group STAT-GROUP1
cumulus@switch:~$ nv config apply
```

The following example:
- Configures STAT-GROUP2 to inherit all statistic configuration from the global telemetry configuration, but changes the sample interval of `router` statistics to 100:
- Applies the STAT-GROUP2 configuration to the OTLP destination 10.1.1.200.

```
cumulus@switch:~$ nv set system telemetry stats-group STAT-GROUP2 router sample-interval 100
cumulus@switch:~$ nv set system telemetry export otlp grpc destination 10.1.1.200 stats-group STAT-GROUP2
cumulus@switch:~$ nv config apply
```

The following example:
- Configures STAT-GROUP3 to disable histogram (`histogram`) and buffer (`buffer-stats`) statistics, and enables all platform statistics(`platform-stats`) except for disk state:
- Applies the STAT-GROUP3 configuration to the OTLP destination 10.1.1.30.

```
cumulus@switch:~$ nv set system telemetry stats-group STAT-GROUP3 buffer-stats export state disabled
cumulus@switch:~$ nv set system telemetry stats-group STAT-GROUP3 histogram export state disabled
cumulus@switch:~$ nv set system telemetry stats-group STAT-GROUP3 platform-stats export state enabled
cumulus@switch:~$ nv set system telemetry stats-group STAT-GROUP3 platform-stats class disk state disabled
cumulus@switch:~$ nv set system telemetry export otlp grpc destination 10.1.1.30 stats-group STAT-GROUP3
cumulus@switch:~$ nv config apply
```

The following example:
- Configures STAT-GROUP4 to disable histogram (`histogram`) statistics, and enables LLDP statistics (`lldp-stats`) and software statistics (`software-stats`).
- Sets the sample interval of `lldp` statistics to 40.
- Applies the STAT-GROUP4 configuration to the OTLP destination 10.1.1.30.

```
cumulus@switch:~$ nv set system telemetry stats-group STAT-GROUP4 histogram export state disabled
cumulus@switch:~$ nv set system telemetry stats-group STAT-GROUP4 lldp export state enabled
cumulus@switch:~$ nv set system telemetry stats-group STAT-GROUP4 lldp sample-interval 40
cumulus@switch:~$ nv set system telemetry stats-group STAT-GROUP4 software-stats systemd export state enabled
cumulus@switch:~$ nv set system telemetry export otlp grpc destination 10.1.1.30 stats-group STAT-GROUP4
cumulus@switch:~$ nv config apply
```

The following example:
- Configures STAT-GROUP5 to disable buffer statistics (`buffer-stats`) and enable platform information statistics (`platform-info`).
- Applies the STAT-GROUP5 configuration to the OTLP destination 10.1.1.30.

```
cumulus@switch:~$ nv set system telemetry stats-group STAT-GROUP5 buffer-stats export state disabled
cumulus@switch:~$ nv set system telemetry stats-group STAT-GROUP5 platform-stats class platform-info export state enabled
cumulus@switch:~$ nv set system telemetry export otlp grpc destination 10.1.1.30 stats-group STAT-GROUP5
cumulus@switch:~$ nv config apply
```

The following example:
- Configures STAT-GROUP6 to export ACL interface statistics.
- Applies the STAT-GROUP6 configuration to the OTLP destination 10.1.1.100.
- Sets the sample interval of the ACL set statistics to 3.

```
cumulus@switch:~$ nv set system telemetry stats-group STAT-GROUP6 acl-stats export state enabled
cumulus@switch:~$ nv set system telemetry export otlp grpc destination 10.1.1.30 stats-group STAT-GROUP6
cumulus@switch:~$ nv set system telemetry stats-group STAT-GROUP7 acl-stats sample-interval 3  
cumulus@switch:~$ nv config apply
```

The following example:
- Configures STAT-GROUP8 to export 802.1X statistics.
- Applies the STAT-GROUP8 configuration to the OTLP destination 10.1.1.100.
- Sets the sample interval of the 802.1X set statistics to 30.

```
cumulus@switch:~$ nv set system telemetry stats-group STAT-GROUP8 dot1x-stats export state enabled
cumulus@switch:~$ nv set system telemetry export otlp grpc destination 10.1.1.100 stats-group STAT-GROUP8
cumulus@switch:~$ nv set system telemetry stats-group STAT-GROUP8 dot1x-stats sample-interval 30 
cumulus@switch:~$ nv config apply
```

The following example:
- Configures STAT-GROUP9 to export link debounce statistics.
- Applies the STAT-GROUP9 configuration to the OTLP destination 10.1.1.100.
- Sets the sample interval of the debounce statistics to 120 seconds. You can set a value between 10 and 86400. The default is 10 seconds.

```
cumulus@switch:~$ nv set system telemetry stats-group STAT-GROUP9 interface-stats class debounce state enabled 
cumulus@switch:~$ nv set system telemetry export otlp grpc destination 10.1.1.100 stats-group STAT-GROUP9
cumulus@switch:~$ nv set system telemetry stats-group STAT-GROUP9 interface-stats class debounce sample-interval 120
cumulus@switch:~$ nv config apply
```

The following example:
- Configures STAT-GROUP10 to export WJH metrics.
- Applies the STAT-GROUP10 configuration to the OTLP destination 10.1.1.100.
- Sets the sample interval of the WJH metrics to 10 seconds. The default is 30 seconds.

```
cumulus@switch:~$ nv set system telemetry stats-group STAT-GROUP10 wjh export state enabled 
cumulus@switch:~$ nv set system telemetry export otlp grpc destination 10.1.1.100 stats-group STAT-GROUP10
cumulus@switch:~$ nv set system telemetry stats-group STAT-GROUP10 wjh sample-interval 10
cumulus@switch:~$ nv config apply
```

### Granular Metric Selection

To tailor metrics collection to your specific monitoring needs, you can collect individual metrics instead of all metrics in a category (such as interface, LLDP, platform) or sub category (such as platform memory or CPU). You can include or exclude metrics by name or wildcard, globally or for a destination with a statistics group and at varied collection frequencies.

To configure granular metric selection, configure a list with the metrics you want to collect, then apply the metric list by either including or excluding the list globally or in each statistics group.

{{%notice note%}}
You must enable the statistics category. For example, to configure specific control plane metrics, you must enable the control plane statistics group with the `nv set system telemetry control-plane-stats export state enabled` command. Refer to {{<link url="#configure-open-telemetry" text="Configure Open Telemetry">}}.
{{%/notice%}}

The following example configures the platform memory metrics `node_memory_MemTotal_bytes` and `node_memory_MemFree_bytes`, and all `nvswitch_env_` and `node_cpu_` metrics in a group called PLATFORM_METRICS.

```
cumulus@switch:~$ nv set system telemetry metric-list PLATFORM_METRICS description "Platform metrics" 
cumulus@switch:~$ nv set system telemetry metric-list PLATFORM_METRICS metric node_memory_MemTotal_bytes 
cumulus@switch:~$ nv set system telemetry metric-list PLATFORM_METRICS metric node_memory_MemFree_bytes 
cumulus@switch:~$ nv set system telemetry metric-list PLATFORM_METRICS metric nvswitch_env_* 
cumulus@switch:~$ nv set system telemetry metric-list PLATFORM_METRICS metric node_cpu_*
cumulus@switch:~$ nv config apply
```

To apply the metric list globally to all destinations, run the `nv set system telemetry include-list` command or the `nv set system telemetry exclude-list` command.

The following example includes the metrics in the PLATFORM_METRICS metric group in the collection:

```
cumulus@switch:~$ nv set system telemetry include-list PLATFORM_METRICS 
cumulus@switch:~$ nv config apply
```

You can also apply the metric list to a statistics group (`stats-group`) to get granular control for a destination. The following example includes the metrics in the PLATFORM_METRICS metric list in the statistics group STAT-GROUP3:

```
cumulus@switch:~$ nv set system telemetry stats-group STAT-GROUP3 include-list PLATFORM_METRICS
cumulus@switch:~$ nv config apply
```

{{%notice note%}}
The metric list under the statistics group overwrites the metric list under the global telemetry group.
{{%/notice%}}

### Show Telemetry Export Configuration

To show the telemetry export configuration, run the `nv show system telemetry export` command:

```
cumulus@switch:~$ nv show system telemetry export
                    applied   pending 
------------------  --------  --------
vrf                 default   default 
otlp                                  
  state             disabled  disabled
  grpc                                
    insecure        disabled  disabled
    port            8443      8443    
    [destination]             
```

To show the OTLP gRPC destination configuration, run the `nv show system telemetry export otlp grpc destination` command.

To show the configured metric lists, run the `nv show system telemetry metric-list` command. To show information about a specific metric list, run the `nv show system telemetry metric-list <metric-list-id>` command.

```
cumulus@switch:~$ nv show system telemetry metric-list
                  description       Summary                           
----------------  ----------------  ----------------------------------
PLATFORM_METRICS  Platform metrics  metric: node_memory_MemTotal_bytes
                                    metric:  node_memory_MemFree_bytes
                                    metric:             nvswitch_env_*
                                    metric:                 node_cpu_*
```

### Static Labels

You can apply static labels to switches and individual interfaces to configure descriptions for devices and interface roles. Exported OTLP data includes these label names and descriptions.

{{%notice note%}}
- Cumulus Linux supports up to 10 device labels and up to 10 interface labels.
- Label name and description strings can include alphanumeric characters with underscores, periods, or dashes. If you include spaces in the string, wrap the entire string inside double or single quotes.
{{%/notice%}}

To configure a switch device label `Data_Center_Location` and a string identifying it as part of `Data_Center_B`:

```
cumulus@switch:~$ nv set system telemetry label "Data Center Location" description "Data Center B"
cumulus@switch:~$ nv config apply
```

Validate device label configuration with the `nv show system telemetry label` command:

```
cumulus@switch:~$ nv show system telemetry label
                      description  
--------------------  -------------
Data Center Location  Data Center B
```

To configure a switch interface label `interface_swp10_label` with the description `Server 10 connection`:

```
cumulus@switch:~$ nv set interface swp10 telemetry label "interface_swp10_label" description "Server 10 connection"
cumulus@switch:~$ nv config apply
```

Validate the configuration with the `nv show system telemetry label` command:

```
cumulus@switch:~$ nv show system telemetry label
                      description  
--------------------  -------------
Data Center Location  Data Center B
```

Validate interface label configuration with the `nv show interface <interface-id> telemetry label` command:

```
cumulus@switch:~$ nv show interface swp10 telemetry label
                       description         
---------------------  --------------------
interface_swp10_label  Server 10 connection
```

### Congestion Notifications

You can configure the switch to monitor buffer occupancy for specific traffic classes per-port. When buffered data exceeds a defined threshold, the switch sends a notification to the {{<link url="Open-Telemetry-Export/#grpc-otlp-export" text="OpenTelemetry collector">}}. To configure congestion notifications:

1. Configure {{<link url="Open-Telemetry-Export" text="open telemetry">}} and add your collector as a gRPC export destination.

2. Configure the interfaces and traffic classes to monitor for buffer utilization. The following example enables congestion notifications for interface `swp1s0` on traffic classes 1 and 5 when the buffer crosses the 2000 byte threshold:

```
cumulus@switch:~$ nv set interface swp1s0 telemetry congestion-event egress-buffer traffic-class 1,5 buffer-threshold 2000
cumulus@switch:~$ nv config apply
```

You can configure the congestion throttle duration to set the interval, in milliseconds, between congestion notifications. The default is 10 seconds (10000ms). After the switch generates a notification, additional congestion events do not trigger a new notification until the interval expires. You configure the throttle duration in milliseconds. The following example configures the `throttle-duration` to 5 seconds:

```
cumulus@switch:~$ nv set system telemetry congestion-event throttle-duration 5000
cumulus@switch:~$ nv config apply
```

3. Enable congestion event notifications to export events to your configured {{<link url="Open-Telemetry-Export/#grpc-otlp-export" text="open telemetry export destination">}}:

```
cumulus@switch:~$ nv set system telemetry congestion-event export state enabled
cumulus@switch:~$ nv config apply
```

{{%notice note%}}
- When using {{<link url="Open-Telemetry-Export/#customize-export" text="statistic groups">}} to specify which metrics the switch exports, add `congestion-event` notifications to the `stats-group` configuration to include congestion notifications.
- If you configure congestion notifications while the buffer threshold for a traffic class is already exceeded, the switch does not send notifications until buffer occupancy drops below the threshold and then exceeds the threshold again.
{{%/notice%}}

To show congestion notification configuration, run the `nv show system telemetry congestion-event` command, and to view congestion event data for a specific port, run the `nv show interface <interface-id> telemetry congestion-event` command.

## Open Telemetry on Spectrum-1 Switches

<!-- REVIEW: Drafted from the "Functional Specification — OTLP Streaming Telemetry and gNMI on Spectrum-1 (Beta)" (rev 0.1, 2026-12-11, N. Kachhadiya; FR 5439698). The spec says Beta, and it is untested on SN2201 hardware (the test box was an MSN2100), untested with the customer collector, and untested for a soak longer than 15 minutes, a reboot, or a reload (open item OD-2). The spec leaves the merge order of the OM and nvue changes open (OD-1) and the Go or Rust UMF build open (OD-6). Memory and CPU: the spec measured +26 MB with nothing configured and about +183 MB with the recommended profile at 60 seconds on an MSN2100 with the Go UMF build; confirm whether to document numbers. The page also needs the final list of Spectrum-1 platforms; the spec lists SN2010, SN2100, SN2201, SN2410, SN2700 and variants. Delete this comment before publishing. -->

Switches with the Spectrum-1 ASIC (SN2010, SN2100, SN2201, SN2410, SN2700, and variants) support open telemetry export as a Beta feature. Spectrum-1 switches use the same configuration commands as other switches, but support a reduced set of statistics.

Spectrum-1 switches export the following statistics:
- Interface statistics
- Platform statistics: environment sensors, fans, power supplies, temperature, transceiver, platform information, CPU, memory, disk, file system, and ASIC resource
- `systemd` software statistics
- Routing metrics (BGP and route tables)
- ACL statistics
- LLDP statistics

Spectrum-1 switches do not support adaptive routing and multi-rail congestion statistics, packet trimming, shared buffer statistics, histogram collection, What Just Happened (WJH), high frequency telemetry (HFT), QoS statistics, or PHY statistics. The `nv set system telemetry` commands for these features return an error.

The default sample intervals are not 60 seconds: the interface statistics interval is 1 second, LLDP and ACL statistics are 5 seconds, routing metrics are 30 seconds, and ASIC resource statistics are 10 seconds. To export statistics every 60 seconds, set the sample interval for each group. The following example exports the supported statistics to a collector in the management VRF every 60 seconds:

```
cumulus@switch:~$ nv set system telemetry export otlp grpc destination 10.1.1.100 port 4317
cumulus@switch:~$ nv set system telemetry export otlp grpc insecure enabled
cumulus@switch:~$ nv set system telemetry export otlp grpc vrf mgmt
cumulus@switch:~$ nv set system telemetry export otlp state enabled
cumulus@switch:~$ nv set system telemetry state enabled
cumulus@switch:~$ nv set system telemetry interface-stats export state enabled
cumulus@switch:~$ nv set system telemetry interface-stats sample-interval 60
cumulus@switch:~$ nv set system telemetry platform-stats export state enabled
cumulus@switch:~$ nv set system telemetry platform-stats class asic-resource sample-interval 60
cumulus@switch:~$ nv set system telemetry lldp export state enabled
cumulus@switch:~$ nv set system telemetry lldp sample-interval 60
cumulus@switch:~$ nv set system telemetry acl-stats export state enabled
cumulus@switch:~$ nv set system telemetry acl-stats sample-interval 60
cumulus@switch:~$ nv set system telemetry router export state enabled
cumulus@switch:~$ nv set system telemetry router bgp export state enabled
cumulus@switch:~$ nv set system telemetry router rib export state enabled
cumulus@switch:~$ nv set system telemetry router sample-interval 60
cumulus@switch:~$ nv config apply
```

{{%notice note%}}
- The switch exports routing metrics only when BGP is configured and you enable all three of `router export state`, `router bgp export state`, and `router rib export state`. If you do not enable the global `router export state`, `nv config apply` fails with the message `pre-requisite to enable telemetry at global level is not met`.
- Telemetry uses more memory and CPU on a Spectrum-1 switch than on later switches. With the default sample intervals, especially the 1 second interface statistics interval, CPU usage is noticeably higher than with a 60 second interval.
- The `nv show system telemetry` command shows two settings that do nothing on Spectrum-1: `interface <interface-id> telemetry hft` and `snapshot-interval`.
{{%/notice%}}

For gNMI on Spectrum-1 switches, refer to {{<link url="gNMI-Streaming/#gnmi-with-cumulus-linux" text="gNMI with Cumulus Linux">}}.

## Telemetry Data Format

Cumulus Linux exports statistics and histogram data in the formats defined in this section.

### 802.1X Statistic Format

When you enable 802.1X statistic telemetry, the switch exports the following statistics:

| Name | Description |
|----- | ----------- |
| `nvswitch_dot1x_system_info` | Global 802.1X configuration (dynamic VLAN mode, dynamic IPv6 multi-tenant state, max stations per port, auth-fail VLAN ID, reauth-timeout-ignore state, reauthentication interval). |
| `nvswitch_dot1x_radius_client_info` | RADIUS client configuration (NAS identifier, NAS IP address, source IP). |
| `nvswitch_dot1x_radius_server_info` | RADIUS server configuration (IP address, authentication port, accounting port, priority, VRF). |
| `nvswitch_dot1x_supplicant_summary` | Summary showing MAC address, interface, authentication type, VLAN assignment, and session ID of each authenticated supplicant. |
| `nvswitch_dot1x_supplicant_eapol_counters` | EAPOL frame counters per supplicant, including start, logoff, request, response, invalid, and length-errored frames. |
| `nvswitch_dot1x_interface_info` | Per-interface 802.1X configuration (EAP, MBA, host mode, port-id, IPv6 profile, auth-fail VLAN).|
| `nvswitch_dot1x_supplicant_status` | Authentication status of the supplicant. |
| `nvswitch_dot1x_ipv6_profile_info` | IPv6 profile configuration (profile name and route tag). |
| `nvswitch_dot1x_ipv6_profile_property_info` | IPv6 profile property configuration (offset, length, value, isolation, summarization). |
| `nvswitch_dot1x_ipv6_profile_summary` | IPv6 prefix generated for each layer 3 authenticated session that is using an IPv6 profile. |
| `nvswitch_dot1x_reauth_timeouts` | Counter of reauthentication attempts with the RADIUS server that timed out but were ignored, keeping the supplicant in Authorized state when the `reauth-timeout-ignore` flag is enabled. |
| `nvswitch_dot1x_supplicant_dynamic_vrf` | Displays the VRF when an interface is dynamically associated to a VRF if the dynamic VRF assignment feature is enabled.|
| `nvswitch_dot1x_tx_identity_request_info` | Multicast EAPOL identity request information.|
| `nvswitch_dot1x_interface_eapol_counters` | Unsolicited Request/Identity TX counters.|
| `nvswitch_dot1x_tx-identity-request_interface_info`| Replaces `nvswitch_dot1x_interface_info`.|
| `nvswitch_dot1x_radius_server_errors_total` | All RADIUS error counters from `hostapd`, exposed per server. Each time-series is aggregated across 802.1x interfaces communicating with the server. |
| `nvswitch_dot1x_radius_server_requests_total` | Number of access and accounting requests. |
| `nvswitch_dot1x_radius_server_accounting_requests_total` | *Number of accounting requests. |
| `nvswitch_dot1x_radius_server_responses_total`  | Total number of responses. |
| `nvswitch_dot1x_radius_server_retransmissions_total` | Number of timeout retried access requests and accounting retransmissions. |
| `nvswitch_dot1x_radius_server_timeouts_total` | Number of timeout access requests and accounting timeouts. |
| `nvswitch_dot1x_radius_server_pending_requests` | Number of RADIUS requests destined for the server that have not yet received a response or been removed from the retransmit list after the maximum number of retransmit attempts. |
| `nvswitch_dot1x_radius_server_round_trip_time_ms`  | Most recent round-trip time, in milliseconds, between a RADIUS request and its matching response.  |
{{< expand "Example JSON data for 802.1X:" >}}
```
 {
              "name": "nvswitch_dot1x_supplicant_dynamic_vrf",
              "gauge": {
                "dataPoints": [
                  {
                    "attributes": [
                      {
                        "key": "interface",
                        "value": {
                          "stringValue": "swp31s0"
                        }
                      },
                      {
                        "key": "mac_address",
                        "value": {
                          "stringValue": "00:02:00:00:00:01"
                        }
                      },
                      {
                        "key": "vrf",
                        "value": {
                          "stringValue": "RED"
                        }
                      }
                    ],
                    "timeUnixNano": "1770866343520858618",
                    "asDouble": 1
                  }
                ]
              }
            },
```
{{< /expand >}}

### ACL Statistic Format

The switch collects and exports ACL interface statistics for all the interfaces to which you apply ACLs when you configure the `nv set system telemetry acl-stats export state enabled` command.

| Metric | Description |
| ---------- | ------- |
| `nvswitch_acl_interface_matched_pkts` | Matched packets on all interfaces. |
| `nvswitch_acl_interface_matched_ bytes` | Matched bytes on all interfaces. |

The switch collects and exports statistics for IPv4, IPv6, layer 2, and layer 4 ACLs when you configure the `nv set system telemetry acl-stats class acl-set export state enabled` command.

| Metric | Description |
| ---------- | ------- |
| `nvswitch_acl_set_ipv4_info` | IPv4 ACL information. |
| `nvswitch_acl_set_ipv6_info` | IPv6 ACL information. |
| `nvswitch_acl_set_l2_info` | Layer 2 ACL information. |
| `nvswitch_acl_set_l4_info` | Layer 4 ACL information. |

### AI Ethernet Statistic Format

The switch collects and exports the adaptive routing, SRv6, and packet trimming statistics when you configure the `nv set system telemetry ai-ethernet-stats export state enabled` command.

<!-- REVIEW: The two adaptive routing eligibility metrics at the end of the table come from the VT test plan for FR 4904179 (FS rev 0.2 draft, now retrieved; the FS contradicts itself on the gate, see the report); names are the FS proposal and can change with YANG. The test plan names both "adaptive-routing-stats export" and "ai-ethernet-stats export" as the gate; I kept ai-ethernet-stats, which this section uses. The series are omitted, not exported as 0, when the switch cannot read the counter. Delete this comment before publishing. -->

| Metric | Description |
| ---------- | ------- |
| `nvswitch_ar_congestion_changes`  | Number of adaptive routing egress port selections. The counter increments for each eligible packet that leaves an ECMP port with adaptive routing enabled. Despite the metric name, the counter does not count congestion events or link-down events.|
| `nvswitch_srv6_no_sid_drops`| Number of packets dropped due to no matching SID. |
| `nvswitch_srv6_in_pkts` | Number of packets received for this SID. |
| `nvswitch_qos_trimmed_unicast_pkts`| Number of packets that were trimmed. To see this metric you must enable packet trimming. Spectrum-3 switches do not support this metric.|
| `nvswitch_interface_trimmed_unicast_pkts [interface]`| Number of packets that were trimmed on the interface.|
| `nvswitch_interface_trimmed_tx_unicast_pkts [interface]`| Number of packets that were trimmed and sent successfully on the interface. Spectrum-4 switches do not support this metric.|
| `nvswitch_interface_tc_trimmed_unicast_pkts [interface][tc]`| Number of packets that were trimmed on the interface and traffic class.|
| `nvswitch_qos_trimmed_tx_unicast_pkts` | Number of packets that were trimmed and sent successfully. Spectrum-6 only. |
| `nvswitch_qos_trimmed_drop_unicast_pkts` | Number of packets that were trimmed and dropped. Spectrum-6 only. |
| `nvswitch_interface_trimmed_drop_unicast_pkts [interface]` | Number of packets that were trimmed and dropped on the interface. Spectrum-6 only. |
| `nvswitch_interface_tc_trimmed_tx_unicast_pkts [interface][tc]` | Number of packets that were trimmed and sent successfully on the interface and traffic class. Spectrum-6 only. |
| `nvswitch_interface_tc_trimmed_drop_unicast_pkts [interface][tc]` | Number of packets that were trimmed and dropped on the interface and traffic class. Spectrum-6 only. |
| `nvswitch_qos_spxm_notify_sender_link_down_pkts` | Number of packets that matched the back-to-sender classifier on link down, both while the route is still in hardware and after FRR withdraws it. Counts notifications the switch attempted, not notifications the switch confirmed the sender received. Spectrum-6 only. |
| `nvswitch_qos_notify_sender_trimmed_link_down_pkts` | Number of those packets the switch trimmed and sent as a back-to-sender notification. Spectrum-6 only. |
| `nvswitch_interface_sp_ar_eligible_rx_pkts [interface][sp]` | Number of received RoCEv2 packets that the classifier marks as eligible for adaptive routing, for the interface and switch priority. To see this metric you must enable adaptive routing eligibility counters and eligible packet counting. |
| `nvswitch_interface_sp_ar_ineligible_rx_pkts [interface][sp]` | Number of received RoCEv2 packets that the classifier does not mark as eligible for adaptive routing, for the interface and switch priority. To see this metric you must enable adaptive routing eligibility counters. |

{{%notice note%}}
`nvswitch_ar_congestion_changes` is a cumulative counter that only increases. Adaptive routing selects an egress port for each packet, so the counter tracks packet forwarding instead of congestion:

- The counter increments at least once for every eligible packet that leaves an ECMP port with adaptive routing enabled. Traffic that is eligible for adaptive routing, such as RoCEv2, increments the counter. The counter stays flat when the ports are idle or carry only TCP traffic.
- Congestion events and link-down events do not increment the counter. The counter shows no distinct jump when either occurs, and it does not stop increasing during sustained congestion.
- When congestion occurs, or when an ECMP member goes down, fewer packets leave the port, so the rate at which the counter increases drops.

{{%/notice%}}

{{< expand "Example JSON data for nvswitch_ar_congestion_changes:" >}}
```
{
      "name": "nvswitch_ar_congestion_changes",
      "description": "NVIDIA Ethernet Switch Adaptive Routing Congestion Changes counter",
      "sum": {
        "dataPoints": [
          {
            "startTimeUnixNano": "1752704043650000000",
            "timeUnixNano": "1752706797650000000",
            "asDouble": 11051568563473
          }
        ],
        "aggregationTemporality": 2,
        "isMonotonic": true
      },
      "metadata": [
        {
          "key": "prometheus.type",
          "value": {
            "stringValue": "counter"
          }
        }
      ]
    }
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_srv6_in_pkts:" >}}
```
    {
      "name": "nvswitch_srv6_in_pkts",
      "description": "NVIDIA Ethernet Switch SRv6 Processed Packets per SID",
      "sum": {
        "dataPoints": [
          {
            "attributes": [
              {
                "key": "sid",
                "value": {
                  "stringValue": "1389:1771:0fa1:0000:0000:0000:0000:0000"
                }
              },
              {
                "key": "vrf",
                "value": {
                  "stringValue": "default"
                }
              }
            ],
            "startTimeUnixNano": "1752704951198000000",
            "timeUnixNano": "1752704981198000000",
            "asDouble": 212
          }
        ]
      }
    }
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_qos_trimmed_unicast_pkts:" >}}
```
{
      "name": "nvswitch_qos_trimmed_unicast_pkts",
      "description": "NVIDIA Ethernet Switch QoS Trimmed Packets",
      "sum": {
        "dataPoints": [
          {
            "startTimeUnixNano": "1753852974184000000",
            "timeUnixNano": "1753852974184000000",
            "asDouble": 15322379
          }
        ],
        "aggregationTemporality": 2,
        "isMonotonic": true
      },
      "metadata": [
        {
          "key": "prometheus.type",
          "value": {
            "stringValue": "counter"
          }
        }
      ]
    }
```
{{< /expand >}}

### Buffer Statistic Format

The switch collects and exports the following interface and switch, buffer occupancy and watermark statistics when you configure the `nv set system telemetry buffer-stats export state enabled` command:

|  Name | Description |
|------ | ----------- |
| `nvswitch_interface_shared_buffer_port_pg_time_since_clear` | Time in milliseconds after buffer watermarks last cleared. |
| `nvswitch_interface_shared_buffer_port_pg_curr_occupancy` | Current buffer occupancy. |
| `nvswitch_interface_shared_buffer_port_pg_watermark` | Maximum buffer occupancy. |
| `nvswitch_interface_shared_buffer_port_pg_desc_curr_occupancy` | Current buffer occupancy for descriptors. |
| `nvswitch_interface_shared_buffer_port_pg_desc_watermark` | Maximum buffer occupancy for descriptors. |
| `nvswitch_interface_shared_buffer_port_pg_watermark_recorded_max` | Highest maximum buffer occupancy recorded after running sdk_stats. |
| `nvswitch_interface_shared_buffer_port_pg_desc_watermark_recorded_max` | Highest maximum buffer occupancy for descriptors recorded after running sdk_stats. |
| `nvswitch_interface_shared_buffer_port_ingress_pool_curr_occupancy` | Current ingress pool buffer occupancy. |
| `nvswitch_interface_shared_buffer_port_ingress_pool_watermark` | Maximum ingress pool buffer occupancy. |
| `nvswitch_interface_shared_buffer_port_ingress_pool_desc_curr_occupancy` | Current ingress pool buffer occupancy for descriptors. |
| `nvswitch_interface_shared_buffer_port_ingress_pool_desc_watermark` | Maximum ingress pool buffer occupancy for descriptors. |
| `nvswitch_interface_shared_buffer_port_ingress_pool_watermark_recorded_max` | Highest maximum ingress pool buffer occupancy recorded after running sdk_stats. |
| `nvswitch_interface_shared_buffer_port_ingress_pool_desc_watermark_recorded_max` | Highest maximum ingress pool buffer occupancy for descriptors recorded after running sdk_stats. |
| `nvswitch_interface_shared_buffer_port_tc_curr_occupancy` | Current buffer occupancy for traffic class. |
| `nvswitch_interface_shared_buffer_port_tc_time_since_clear`| Time in milliseconds after buffer watermarks last cleared. |
| `nvswitch_interface_shared_buffer_port_tc_watermark` | Maximum buffer occupancy for traffic class. |
| `nvswitch_interface_shared_buffer_port_tc_desc_curr_occupancy` | Current buffer occupancy for descriptors. |
| `nvswitch_interface_shared_buffer_port_tc_desc_watermark` | Maximum buffer occupancy for descriptors. |
| `nvswitch_interface_shared_buffer_port_tc_watermark_recorded_max` | Highest maximum buffer occupancy recorded after running sdk_stats. |
| `nvswitch_interface_shared_buffer_port_tc_desc_watermark_recorded_max` | Highest maximum buffer occupancy for TC descriptors recorded after running sdk_stats. |
| `nvswitch_interface_shared_buffer_port_egress_pool_curr_occupancy` | Current egress pool buffer occupancy. |
| `nvswitch_interface_shared_buffer_port_egress_pool_watermark` | Maximum egress pool buffer occupancy. |
| `nvswitch_interface_shared_buffer_port_egress_pool_desc_curr_occupancy` | Current egress pool buffer occupancy for descriptors. |
| `nvswitch_interface_shared_buffer_port_egress_pool_desc_watermark` | Maximum egress pool buffer occupancy for descriptors. |
| `nvswitch_interface_shared_buffer_port_egress_pool_watermark_recorded_max` | Highest maximum egress pool buffer occupancy recorded after running sdk_stats. |
| `nvswitch_interface_shared_buffer_port_egress_pool_desc_watermark_recorded_max` | Highest maximum egress pool buffer occupancy for pool desc recorded after running sdk_stats. |
| `nvswitch_interface_shared_buffer_mc_port_curr_occupancy`  | Current buffer occupancy for multicast port. |
| `nvswitch_interface_shared_buffer_mc_port_watermark` | Maximum buffer occupancy for multicast port. |
| `nvswitch_interface_shared_buffer_mc_port_watermark_recorded_max` | Highest maximum buffer occupancy for multicast port recorded after running sdk_stats. |
| `nvswitch_shared_buffer_mc_sp_curr_occupancy` | Current buffer occupancy for multicast switch priority. |
| `nvswitch_shared_buffer_mc_sp_watermark` | Maximum buffer occupancy for multicast switch priority. |
| `nvswitch_shared_buffer_mc_sp_watermark_recorded_max` | Highest maximum buffer occupancy for multicast switch priority recorded after running sdk_stats. |
| `nvswitch_shared_buffer_pool_curr_occupancy` | Current pool buffer occupancy. |
| `nvswitch_shared_buffer_pool_watermark` | Maximum pool buffer occupancy |
| `nvswitch_shared_buffer_pool_watermark_recorded_max` | Highest maximum pool buffer occupancy for multicast switch priority recorded after running sdk_stats. |
| `nvswitch_interface_headroom_buffer_pg_curr_occupancy` | Current headroom buffer occupancy for port buffer. |
| `nvswitch_interface_headroom_buffer_pg_watermark` | Maximum pool headroom buffer occupancy for port buffer. |
| `nvswitch_interface_headroom_buffer_pg_watermark_recorded_max` | Highest maximum headroom buffer occupancy for port buffer recorded after running sdk_stats. |
| `nvswitch_interface_headroom_shared_buffer_curr_occupancy` | Current headroom buffer occupancy for port shared buffer. |
| `nvswitch_interface_headroom_shared_buffer_watermark` | Maximum headroom buffer occupancy for port shared buffer. |
| `nvswitch_interface_headroom_shared_buffer_watermark_recorded_max` | Highest maximum headroom buffer occupancy for port shared buffer recorded after running sdk_stats. |
| `nvswitch_interface_headroom_buffer_pool_curr_occupancy` | Current headroom buffer occupancy for port shared pool buffer |
| `nvswitch_interface_headroom_buffer_pool_watermark` | Maximum headroom buffer occupancy for port shared pool buffer. |
| `nvswitch_interface_headroom_buffer_pool_watermark_recorded_max` | Highest maximum headroom buffer occupancy for port shared pool buffer. |
| `nvswitch_interface_shared_buffer_port_tc_watermark_recorded_max_bytes` | Interface shared buffer traffic class highest recorded watermark counter in bytes.|
| `nvswitch_interface_shared_buffer_port_pg_watermark_recorded_max_timestamp` | Time when highest shared buffer port group watermark is recorded.|
| `nvswitch_interface_shared_buffer_port_tc_watermark_recorded_max_timestamp` | Time when highest shared buffer traffic class watermark is recorded.|
| `nvswitch_interface_shared_buffer_port_ingress_pool_watermark_recorded_max_timestamp` | Time when highest shared pool buffer watermark is recorded.|
| `nvswitch_shared_buffer_pool_desc_curr_occupancy` | Current shared buffer occupancy as number of descriptors for the given pool.|
| `nvswitch_shared_buffer_pool_desc_watermark` | Maximum shared buffer occupancy for descriptors. |
| `nvswitch_shared_buffer_pool_desc_watermark_recorded_max` | Highest maximum shared buffer watermark for descriptors. |
| `nvswitch_shared_buffer_pool_desc_watermark_recorded_max_timestamp` | Time when the highest shared buffer descriptor watermark is recorded. |
| `nvswitch_shared_buffer_pool_desc_time_since_clear` | Time in milliseconds after shared buffer descriptor watermarks are last cleared.  |
| `nvswitch_interface_shared_buffer_port_pg_desc_time_since_clear` | Time in milliseconds after watermarks for the interface priority‑group descriptor are last cleared.|
| `nvswitch_interface_shared_buffer_port_tc_desc_time_since_clear` | Time in milliseconds after watermark counters for the interface traffic‑class queue descriptor are last cleared. |
| `nvswitch_interface_shared_buffer_port_ingress_pool_time_since_clear` | Time in milliseconds after watermark counters for the interface ingress pool are last cleared. |
| `nvswitch_interface_shared_buffer_port_ingress_pool_desc_time_since_clear` | Time in milliseconds after watermark counters for the interface ingress‑pool descriptor are last cleared.|
| `nvswitch_interface_shared_buffer_port_egress_pool_time_since_clear` | Time in milliseconds after watermark counters for the interface egress pool are last cleared. |
| `nvswitch_interface_shared_buffer_port_egress_pool_desc_time_since_clear` | Time in milliseconds after watermark counters for the interface egress‑pool descriptor are last cleared .|
| `nvswitch_interface_shared_buffer_mc_port_time_since_clear` | Time in milliseconds after watermark counters for multicast traffic on the interface are last cleared.|
| `nvswitch_shared_buffer_mc_sp_time_since_clear` | Time in milliseconds after watermark counters for multicast traffic in the specified switch priority are last cleared.|
| `nvswitch_shared_buffer_pool_time_since_clear` | Time in milliseconds after watermark counters for the given pool are last cleared. |
| `nvswitch_interface_headroom_buffer_pg_time_since_clear` | Time in milliseconds after watermark counters for the specified buffer type (primary or secondary) in the priority group on the interface are last cleared. |
| `nvswitch_interface_headroom_shared_buffer_time_since_clear` | Time in milliseconds after watermark counters for the specified buffer type (primary or secondary) on the interface are last cleared.|
| `nvswitch_buffer_cell_size_bytes` | Shared‑buffer allocation cell size in bytes. |

<!-- vale off -->
<br>
{{< expand "Example JSON data for nvswitch_interface_shared_buffer_port_tc_time_since_clear:" >}}
```
{
  "name": "nvswitch_interface_shared_buffer_port_tc_time_since_clear",
  "description": "Time in milliseconds since buffer watermarks were last cleared",
  "gauge": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "interface",
            "value": {
              "stringValue": "swp1s0"
            }
          },
          {
            "key": "tc",
            "value": {
              "stringValue": "0"
            }
          }
        ],
        "timeUnixNano": "1745875696361000000",
        "asDouble": 710562
      }
    ]
  }
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_interface_shared_buffer_port_pg_time_since_clear:" >}}
```
{
  "name": "nvswitch_interface_shared_buffer_port_pg_time_since_clear",
  "description": "Time in milliseconds since buffer watermarks were last cleared",
  "gauge": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "interface",
            "value": {
              "stringValue": "swp1s0"
            }
          },
          {
            "key": "pg",
            "value": {
              "stringValue": "0"
            }
          }
        ],
        "timeUnixNano": "1745875696361000000",
        "asDouble": 710562
      }
    ]
  }
}
```
{{< /expand >}}

### Control Plane Statistic Format

When you enable control plane statistic telemetry, the switch exports the following statistics:

| Name | Description |
|----- | ----------- |
| `node_netstat_Ip_InReceives` | The number of IP packets received. |
| `node_netstat_Ip_InAddrErrors` | The number of IP packets dropped upon receipt due to errors in the destination or source IP address.|
| `node_netstat_Ip_InDelivers` | The number of received IP packets that were successfully delivered to higher-level protocols (such as TCP or UDP).|
| `node_netstat_Ip_InDiscards` | The number of IP packets received but dropped, often due to errors.|
| `node_netstat_Ip_InHdrErrors` | The number of input IP packets discarded due to errors in their headers (bad checksums, version mismatch, or invalid length). |
| `node_netstat_Ip_InUnknownProtos` | The number of incoming IP packets received with an unknown or unsupported protocol. |
| `node_netstat_Ip_ForwDatagrams` | The number of IP packets forwarded. |
| `node_netstat_Ip_ReasmOKs` | The number of IP packets successfully reassembled after being fragmented.|
| `node_netstat_Ip_ReasmFails` | The number of IP packets that failed to reassemble.|
| `node_netstat_Ip_ReasmReqds` | The number of IP packets that required reassembly.|
| `node_netstat_IpExt_InNoRoutes` | The number of incoming IP packets discarded because no route could be found to the destination address. |
| `node_netstat_IpExt_InOctets` | The number of bytes received through IP, representing incoming network traffic. |
| `node_netstat_IpExt_InMcastPkts` | The number of IP multicast packets received.|
| `node_netstat_IpExt_InMcastOctets` | The number of IP multicast bytes received.|
| `node_netstat_IpExt_InBcastPkts` | The number of incoming IP broadcast packets received.|
| `node_netstat_IpExt_InTruncatedPkts` | The number of truncated packets received.|
| `node_netstat_Ip_OutRequests` | The number of packets sent.|
| `node_netstat_Ip_OutDiscards` | The number of outgoing IP packets that were discarded, even though no errors were detected to prevent their transmission.|
| `node_netstat_Ip_OutNoRoutes` |  The number of IP packets dropped because a route could not be found. |
| `node_netstat_Ip_FragOKs` | The number of IP packets that have been successfully fragmented. |
| `node_netstat_Ip_FragFails` |  The number of IP packets that have been discarded because they needed to be fragmented but could not be, or were otherwise failing fragmentation.|
| `node_netstat_Ip_FragCreates` | The number of IP packets that have been generated as a result of fragmentation.|
| `node_netstat_IpExt_OutOctets` |The number of bytes sent. |
| `node_netstat_IpExt_OutMcastPkts` | The number of IP multicast packets sent.|
| `node_netstat_IpExt_OutMcastOctets` | The number of IP multicast bytes sent. |
| `node_netstat_IpExt_OutBcastPkts` | The number of IP broadcast packets sent.|
| `node_netstat_Icmp_InMsgs` | The number of ICMP messages received.|
| `node_netstat_Icmp_InErrors` | The number of ICMP errors received.|
| `node_netstat_Icmp_InDestUnreachs` | The number of ICMP Destination Unreachable received. |
| `node_netstat_Icmp_InTimeExcds` | The number of ICMP Time Exceeded messages received.|
| `node_netstat_Icmp_InEchos` | The number of ICMP Echo Request messages (pings) received.|
| `node_netstat_Icmp_InEchoReps` | The number of ICMP Echo Reply messages received.|
| `node_netstat_Icmp_OutMsgs` | The number of ICMP messages sent.|
| `node_netstat_Icmp_OutErrors` | The number of ICMP errors sent.|
| `node_netstat_Icmp_OutDestUnreachs` | The number of outgoing ICMP Destination Unreachable packets sent.|
| `node_netstat_Icmp_OutTimeExcds` | The number of ICMP Time Exceeded messages sent.|
| `node_netstat_Icmp_OutEchos` | The number of ICMP Echo Request messages sent. |
| `node_netstat_Icmp_OutEchoReps` | The number of ICMP Echo Reply (ping reply) messages sent.|
| `node_netstat_Tcp_InSegs` | The number of TCP segments received.|
| `node_netstat_Tcp_InErrs` | The number of TCP segments received that contained errors.|
| `node_netstat_Tcp_OutSegs` | The number of TCP segments sent.|
| `node_netstat_Tcp_RetransSegs` | The number of TCP segments retransmitted.|
| `node_netstat_Tcp_ActiveOpens` | The number of TCP connections that have made a direct transition from the CLOSED state to the SYN-SENT state.|
| `node_netstat_Tcp_PassiveOpens` | The number of TCP connections with a SYN that moved directly from the LISTEN state to SYN-RCVD.|
| `node_netstat_Tcp_AttemptFails` | The number of times TCP connections have made a failed attempt to connect.|
| `node_netstat_Tcp_EstabResets` | The number of TCP connections that have directly transitioned from an ESTABLISHED state to a CLOSED state.|
| `node_netstat_Tcp_CurrEstab` | The number of TCP connections in the ESTABLISHED or CLOSE-WAIT state.|
| `node_netstat_Tcp_OutRsts` | The number of TCP resends.|
| `node_netstat_TcpExt_ListenDrops` | The number of TCP listen drops.|
| `node_netstat_TcpExt_ListenOverflows` | The number of TCP listen overflows.|
| `node_netstat_TcpExt_TCPTimeouts` | The number of TCP connections that timed out.|
| `node_netstat_TcpExt_TCPSynRetrans` | The number of TCP SYN retransmissions.|
| `node_netstat_Udp_InDatagrams` | The number of UDP packets received.|
| `node_netstat_Udp_InErrors` | The number of UDP errors opens.|
| `node_netstat_Udp_NoPorts` | The number of UDP no ports opens.|
| `node_netstat_Udp_RcvbufErrors` | The number of UDP receive buffer errors. |
| `node_netstat_Udp_OutDatagrams` | The number of UDP packets sent.|
| `node_netstat_Udp_SndbufErrors` | The number of UDP send buffer errors.|
| `node_netstat_Ip6_InReceives` | The number of IP packets received.|
| `node_netstat_Ip6_InAddrErrors` | The number of IPv6 packets dropped due to address errors.|
| `node_netstat_Ip6_InDelivers` | The number of incoming IPv6 packets delivered to upper-layer protocols.|
| `node_netstat_Ip6_InDiscards` |  The number of incoming IPv6 packets discarded.|
| `node_netstat_Ip6_InHdrErrors` | The number of incoming IPv6 packets with hardware errors.|
| `node_netstat_Ip6_InUnknownProtos` | The number of incoming IPv6 packets with unknown protocols.|
| `node_netstat_Ip6_InNoRoutes` | The number of incoming IPv6 packets with no routes.|
| `node_netstat_Ip6_InOctets` | The number of bytes received through IPv6. |
| `node_netstat_Ip6_InMcastPkts` | The number of incoming IPv6 multicast packets|
| `node_netstat_Ip6_InMcastOctets` | The number of incoming multicast bytes received through IPv6.|
| `node_netstat_Ip6_InTruncatedPkts` | The number of incoming IPv6 truncated packets.|
| `node_netstat_Ip6_OutRequests` | The number of IPv6 packets sent.|
| `node_netstat_Ip6_OutDiscards` | The number of outgoing IPv6 packets intentionally dropped.|
| `node_netstat_Ip6_OutNoRoutes` | The number of IPv6 packets dropped because no route could be found to their destination.|
| `node_netstat_Ip6_OutForwDatagrams` | The number of IPv6 packets that the local node forwarded to other destinations.|
| `node_netstat_Ip6_FragOKs` | The number of IPv6 packets successfully fragmented.|
| `node_netstat_Ip6_FragFails` | The number of IPv6 packets that could not be fragmented due to size restrictions or errors.|
| `node_netstat_Ip6_FragCreates` | The number of IPv6 packets fragmented into multiple packets. |
| `node_netstat_Ip6_OutOctets` | The number of bytes sent in IPv6 packets.|
| `node_netstat_Ip6_OutMcastPkts` | The number of IPv6 multicast packets sent.|
| `node_netstat_Ip6_OutMcastOctets` | The number of octets (bytes) transmitted in IPv6 multicast packets. |
| `node_netstat_Ip6_ReasmOKs` | The number of IPv6 packets successfully reassembled.|
| `node_netstat_Ip6_ReasmFails` | The number of IPv6 packets that failed to reassemble successfully.|
| `node_netstat_Ip6_ReasmReqds` | The number of IPv6 fragments that need to be reassembled. |
| `node_netstat_Icmp6_InMsgs` | The number of ICMPv6 messages received. |
| `node_netstat_Icmp6_InErrors` | The number of ICMPv6 errors received.|
| `node_netstat_Icmp6_InDestUnreachs` | The number of ICMPv6 Destination Unreachable packets received. |
| `node_netstat_Icmp6_InTimeExcds` | The number of ICMPv6 "Time Exceeded" messages received.|
| `node_netstat_Icmp6_InEchos` | The number of ICMPv6 Echo Request messages (pings) received.|
| `node_netstat_Icmp6_InEchoReplies` | The number of ICMPv6 Echo Reply messages (pings) received.|
| `node_netstat_Icmp6_OutMsgs` | The number of ICMPv6 messages sent. |
| `node_netstat_Icmp6_OutErrors` | The number of ICMPv6 errors sent.|
| `node_netstat_Icmp6_OutDestUnreachs` | The number of ICMPv6 Destination Unreachable packets sent.|
| `node_netstat_Icmp6_OutTimeExcds` | The number of ICMPv6 "Time Exceeded" messages sent.|
| `node_netstat_Icmp6_OutEchos` | The number of ICMPv6 Echo Request messages (pings) sent.|
| `node_netstat_Icmp6_OutEchoReplies` | The number of ICMPv6 Echo Reply messages (pings) sent.|
| `node_netstat_Udp6_InDatagrams` | The number of UDP packets delivered to IPv6 users.|
| `node_netstat_Udp6_InErrors` | The number of received UDP6 datagrams that could not be delivered, often due to errors.|
| `node_netstat_Udp6_NoPorts` | The number of UDP6 no ports.|
| `node_netstat_Udp6_RcvbufErrors` | The number of times a UDP6 packet was dropped because the receive buffer (Rcvbuf) was full.|
| `node_netstat_Udp6_OutDatagrams` | The number of UDP datagrams sent through IPv6.|
| `node_netstat_Udp6_SndbufErrors` | The number of UDPv6 packets that could not be sent due to send buffer errors.|
| `node_netstat_Icmp6_InNeighborAdvertisements` | The number of ICMPv6 Neighbor Advertisement messages received.|
| `node_netstat_Icmp6_InNeighborSolicits` | The number of ICMPv6 Neighbor Solicitation messages received.|
| `node_netstat_Icmp6_InRedirects` | The number of ICMPv6 redirect messages received. |
| `node_netstat_Icmp6_InRouterAdvertisements` | The number of ICMPv6 Type 134 messages (Router Advertisements) received.|
| `node_netstat_Icmp6_InRouterSolicits` | The number of ICMPv6 Router Solicitation (RS) messages received.|
| `node_netstat_Icmp6_OutNeighborAdvertisements` | The number of ICMPv6 Neighbor Advertisement messages sent.|
| `node_netstat_Icmp6_OutNeighborSolicits` | The number of ICMPv6 Neighbor Solicitation messages sent.|
| `node_netstat_Icmp6_OutRedirects` | The number of ICMPv6 Redirect messages sent.|
| `node_netstat_Icmp6_OutRouterAdvertisements` | The number of IPv6 Router Advertisement (RA) messages sent.|
| `node_netstat_Icmp6_OutRouterSolicits` | The number of ICMPv6 Router Solicitation (Type 133) messages sent.|
| `node_netstat_Icmp_InRedirects` | The number of ICMP Redirect messages received.|
| `node_netstat_Icmp_OutRedirects` | The number of ICMP Out Redirects.|
| `node_netstat_Ip6_InCEPkts` | The number of received IPv6 packets with the Congestion Experienced (CE) codepoint set.|
| `node_netstat_Ip6_InECT0Pkts` | The number of received IPv6 packets with the ECN-Capable Transport (ECT) codepoint '0' set (ECT(0)).|
| `node_netstat_Ip6_InECT1Pkts` | The number of incoming IPv6 packets received with the ECN (Explicit Congestion Notification) Codepoint 1 (ECT1) set. |
| `node_netstat_Ip6_InNoECTPkts` | The number of incoming IPv6 packets received that do not have the ECN-Capable Transport (ECT) codepoint set.|
| `node_netstat_IpExt_InCEPkts` | The number of incoming IP packets received with the Congestion Experienced (CE) codepoint set.|
| `node_netstat_IpExt_InECT0Pkts` | The number of IP datagrams received with the ECN (Explicit Congestion Notification) codepoint "ECT(0)".|
| `node_netstat_IpExt_InECT1Pkts` | The number of IP packets received with ECN (Explicit Congestion Notification) capable transport, specifically ECT(1) codepoint.|
| `node_netstat_IpExt_InNoECTPkts` | The number of IP packets received with no ECN (Explicit Congestion Notification) capable transport.|
| `nvswitch_control_plane_punt_classifier_matched_packets` | The number of packets that a {{<link url="Access-Control-List-Configuration/#control-plane-punt-classifier" text="control plane punt classifier">}} rule drops. |
| `nvswitch_control_plane_punt_classifier_matched_bytes` | The number of bytes that a {{<link url="Access-Control-List-Configuration/#control-plane-punt-classifier" text="control plane punt classifier">}} rule drops. |

The two punt classifier metrics are 64-bit counters. Each one carries a `rule_id` label holding the rule ID, a `packet_type` label (`spxm` or `ipv6`), a `udp_dport` label holding the destination port or `none`, and an `action` label, which is always `drop`. The switch exports these metrics only when you enable the `punt-classifier` class; refer to {{<link url="#control-plane-statistics" text="Control Plane Statistics">}}.

{{< expand "Example JSON data for nvswitch_control_plane_trap_rx_drop:" >}}
```
{
  "name": "nvswitch_control_plane_trap_rx_drop",
  "description": "NVIDIA Ethernet Switch trap t_drops counter",
  "sum": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "group",
            "value": {
              "stringValue": "25"
            }
          }
        ],
        "startTimeUnixNano": "1729836350747000000",
        "timeUnixNano": "1729839232747000000",
        "asDouble": 0
      },
      {
        "attributes": [
          {
            "key": "group",
            "value": {
              "stringValue": "3"
            }
          }
        ],
        "startTimeUnixNano": "1729836350747000000",
        "timeUnixNano": "1729839232747000000",
        "asDouble": 0
      },
      {
        "attributes": [
          {
            "key": "group",
            "value": {
              "stringValue": "5"
            }
          }
        ],
        "startTimeUnixNano": "1729836350747000000",
        "timeUnixNano": "1729839232747000000",
        "asDouble": 0
      },
      {
        "attributes": [
          {
            "key": "group",
            "value": {
              "stringValue": "53"
            }
          }
        ],
        "startTimeUnixNano": "1729836350747000000",
        "timeUnixNano": "1729839232747000000",
        "asDouble": 0
      },
      {
        "attributes": [
          {
            "key": "group",
            "value": {
              "stringValue": "78"
            }
          }
        ],
        "startTimeUnixNano": "1729836350747000000",
        "timeUnixNano": "1729839232747000000",
        "asDouble": 1
      },
      {
        "attributes": [
          {
            "key": "group",
            "value": {
              "stringValue": "80"
            }
          }
        ],
        "startTimeUnixNano": "1729836350747000000",
        "timeUnixNano": "1729839232747000000",
        "asDouble": 1
      }
    ],
    "aggregationTemporality": 2,
    "isMonotonic": true
  },
  "metadata": [
    {
      "key": "prometheus.type",
      "value": {
        "stringValue": "counter"
      }
    }
  ]
}
```

{{< /expand >}}

### Histogram Data Format
<!-- vale on -->
The histogram data samples that the switch exports to the OTEL collector are {{<exlink url="https://opentelemetry.io/docs/specs/otel/metrics/data-model/#histogram" text="histogram data points">}} that include the {{<link url="ASIC-Monitoring#histogram-collection-example" text="histogram bucket (bin)">}} counts and the respective queue length size boundaries for each bucket. The switch also exports latency, counter, and microburst histogram data, if configured.

{{% notice note %}}
Latency histogram bucket counts do not increment in exported telemetry data if there are no packets transmitted in the traffic class during the sample interval.
{{% /notice %}}

The switch sends a sample with the following names for each interface enabled for ingress and egress buffer, latency, counter, and microburst histogram collection:

| Name | Description |
|----- | ----------- |
| `nvswitch_histogram_interface_egress_buffer` | Histogram interface egress buffer queue depth. |
| `nvswitch_histogram_interface_ingress_buffer` | Histogram interface ingress buffer queue depth. |
| `nvswitch_histogram_interface_counter` | Histogram interface counter data. |
| `nvswitch_histogram_interface_counter_bucket` | Histogram interface counter bucket. |
| `nvswitch_histogram_interface_counter_count` | Histogram interface counter count. |
| `nvswitch_histogram_interface_latency` | Histogram interface latency data. |
| `nvswitch_histogram_interface_microburst` | Histogram interface microburst distribution for one direction and quantity. The bucket counts are the packet or byte delta for each sampling window. |
| `nvswitch_histogram_interface_microburst_score` | Burstiness score for the current window. |
| `nvswitch_histogram_interface_microburst_mean_bin_index` | Mean bin index for the current window. |
| `nvswitch_histogram_interface_microburst_distribution_variance` | Bin index variance for the current window. |
| `nvswitch_histogram_interface_microburst_peak_value` | Peak raw watermark for the current window, in packets or bytes. Omitted when no valid watermark is available for the window. |
| `nvswitch_histogram_interface_microburst_threshold_state` | Threshold state for the configured score threshold, where 0 is clear and 1 is triggered. Omitted when no threshold is configured. |
| `nvswitch_histogram_interface_microburst_last_triggered` | Timestamp, in Unix epoch nanoseconds, of the last transition into the triggered state. Omitted when the threshold has never triggered. |

The microburst metrics carry an `interface` label, a `direction` label (`rx` or `tx`), and a `quantity` label (`packets` or `bytes`). The `nvswitch_histogram_interface_microburst` metric is a histogram; the other microburst metrics are gauges. For information about configuring the microburst histogram, refer to {{<link url="ASIC-Monitoring/#microburst-histogram" text="Microburst Histogram">}}.

<!-- vale off -->
{{< expand "Example JSON data for interface_ingress_buffer:" >}}
```
{
  "name": "nvswitch_histogram_interface_ingress_buffer",
  "description": "NVIDIA Ethernet Switch Histogram Interface Ingress Buffer Queue Depth",
  "unit": "bytes",
  "histogram": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "interface",
            "value": {
              "stringValue": "swp1s1"
            }
          },
          {
            "key": "pg",
            "value": {
              "intValue": "0"
            }
          }
        ],
        "startTimeUnixNano": "1729839231624809212",
        "timeUnixNano": "1729839231628434909",
        "count": "1019165",
        "bucketCounts": [
          "1019165",
          "0",
          "0",
          "0",
          "0",
          "0",
          "0",
          "0",
          "0",
          "0"
        ],
        "explicitBounds": [
          863,
          295775,
          590687,
          885599,
          1180511,
          1475423,
          1770335,
          2065247,
          2360159
        ]
      }
    ]
  }
}
```

{{< /expand >}}
<br>
{{< expand "Example JSON data for interface_egress_buffer:" >}}
```
{
  "name": "nvswitch_histogram_interface_egress_buffer",
  "description": "NVIDIA Ethernet Switch Histogram Interface Egress Buffer Queue Depth",
  "unit": "bytes",
  "histogram": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "interface",
            "value": {
              "stringValue": "swp1s1"
            }
          },
          {
            "key": "tc",
            "value": {
              "intValue": "0"
            }
          }
        ],
        "startTimeUnixNano": "1729839232707032279",
        "timeUnixNano": "1729839232709312158",
        "count": "1077334",
        "bucketCounts": [
          "1077334",
          "0",
          "0",
          "0",
          "0",
          "0",
          "0",
          "0",
          "0",
          "0"
        ],
        "explicitBounds": [
          863,
          1180511,
          2360159,
          3539807,
          4719455,
          5899103,
          7078751,
          8258399,
          9438047
        ]
      }
```

{{< /expand >}}
<br>
{{< expand "Example JSON data for interface_counter:" >}}
```
{
  "name": "nvswitch_histogram_interface_counter",
  "description": "NVIDIA Ethernet Switch Histogram Interface Counter",
  "unit": "counter",
  "histogram": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "interface",
            "value": {
              "stringValue": "swp1s1"
            }
          },
          {
            "key": "type",
            "value": {
              "stringValue": "crc"
            }
          }
        ],
        "startTimeUnixNano": "1729839235935525147",
        "timeUnixNano": "1729839235937099838",
        "count": "1033926",
        "bucketCounts": [
          "1033926",
          "0",
          "0",
          "0",
          "0",
          "0",
          "0",
          "0",
          "0",
          "0"
        ],
        "explicitBounds": [
          99999,
          1337499,
          2574999,
          3812499,
          5049999,
          6287499,
          7524999,
          8762499,
          9999999
        ]
      }  
```

{{< /expand >}}
<br>
{{< expand "Example JSON data for interface_latency:" >}}
```
{
  "name": "nvswitch_histogram_interface_latency",
  "description": "NVIDIA Ethernet Switch Histogram Interface Latency",
  "unit": "packets",
  "histogram": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "interface",
            "value": {
              "stringValue": "swp1s1"
            }
          },
          {
            "key": "tc",
            "value": {
              "intValue": "0"
            }
          }
        ],
        "startTimeUnixNano": "1729839233815168456",
        "timeUnixNano": "1729839233818493910",
        "bucketCounts": [
          "0",
          "0",
          "0",
          "0",
          "0",
          "0",
          "0",
          "0",
          "0",
          "0"
        ],
        "explicitBounds": [
          319,
          831,
          1343,
          1855,
          2367,
          2879,
          3391,
          3903,
          4415
        ]
      }
```

{{< /expand >}}
<!-- vale on -->
### Interface Statistic Format

The interface statistic data samples that the switch exports to the OTEL collector are {{<exlink url="https://opentelemetry.io/docs/specs/otel/metrics/data-model/#gauge" text="gauge streams">}} that include the interface name as an attribute and the statistics value reported in the asDouble {{<exlink url="https://opentelemetry.io/docs/specs/otel/metrics/data-model/#exemplars" text="exemplar">}}.

<!-- REVIEW: The PFC Watchdog tab below is drafted from the "PFC Watchdog and Queue Telemetry Export (xAI)" functional spec (rev 0.2, 2026-12-07; FR 4856490). The spec still lists the YANG node names and schema review as open (OI-2, OI-3) and multi-ASIC applicability as undecided (OI-6, OI-10). Confirm every metric name before publishing. The spec describes the existing sp_rx_pause_transition metric as exported only if SDK and firmware confirm Spectrum-4 and Spectrum-6 support (OI-1); it is not documented here. A storm that starts and ends within one export interval shows only in the counters and timestamps, not in the status metric. Delete this comment before publishing. -->

{{< tabs "TabID319 ">}}
{{< tab "Interface Statistics ">}}

|  Name | Description |
|------ | ----------- |
| `nvswitch_interface_oper_state` | Interface operational state as a bitmap: (None[0], Up[1], Down[2], Invalid[4], Error[8]) |
| `nvswitch_interface_dot3_control_in_unknown_opcodes` | Input 802.3 unknown opcode counter. |
| `nvswitch_interface_dot3_in_pause_frames` | Input 802.3 pause frame counter. |
| `nvswitch_interface_dot3_out_pause_frames` | Output 802.3 pause frame counter. |
| `nvswitch_interface_dot3_stats_carrier_sense_errors` | 802.3 interface carrier sense error counter. |
| `nvswitch_interface_dot3_stats_deferred_transmissions` | 802.3 deferred transmission counter. |
| `nvswitch_interface_dot3_stats_fcs_errors` | 802.3 FCS error counter. |
| `nvswitch_interface_dot3_stats_frame_too_longs` | 802.3 excessive frame size counter. |
| `nvswitch_interface_dot3_stats_symbol_errors` | 802.3 symbol error counter. |
| `nvswitch_interface_802_dot3_a_frames_transmitted_ok` | Number of 802.3a frames transmitted.|
| `nvswitch_interface_performance_marked_packets` | Interface performance marked packets, with marking as `ece` or `ecn`. |
| `nvswitch_interface_discards_ingress_policy_engine` | Interface ingress policy engine discards counter. |
| `nvswitch_interface_discards_ingress_vlan_membership` | Interface ingress VLAN membership filter discards counter. |
| `nvswitch_interface_discards_ingress_tag_frame_type` | Interface ingress VLAN tag filter discards counter. |
| `nvswitch_interface_discards_egress_vlan_membership` | Interface egress VLAN membership filter discards counter. |
| `nvswitch_interface_discards_loopback_filter` | Interface loopback filter discards counter. |
| `nvswitch_interface_discards_egress_hoq` | Interface egress head-of-queue timeout discards. |
| `nvswitch_interface_discards_egress_policy_engine` | Interface egress policy engine discards. |
| `nvswitch_interface_discards_ingress_tx_link_down` | Interface ingress transmit link down discards. |
| `nvswitch_interface_discards_egress_stp_filter` | Interface egress spanning tree filter discards. |
| `nvswitch_interface_discards_egress_hoq_stall` | Interface egress head-of-queue stall discards.|
| `nvswitch_interface_discards_egress_sll` | Interface egress switch lifetime limit discards. |
| `nvswitch_interface_ether_stats_pkts64octets` | Total packets received, 64 octets in length. |
| `nvswitch_interface_ether_stats_pkts65to127octets` | Total packets received, 65 to 127 octets in length. |
| `nvswitch_interface_ether_stats_pkts128to255octets` | Total packets received, 12 to 255 octets in length. |
| `nvswitch_interface_ether_stats_pkts256to511octets` | Total packets received, 256 to 511 octets in length. |
| `nvswitch_interface_ether_stats_pkts512to1023octets` | Total packets received, 512 to 1023 octets in length. |
| `nvswitch_interface_ether_stats_pkts1024to1518octets` | Total packets received, 1024 to 1518 octets in length. |
| `nvswitch_interface_ether_stats_pkts1519to2047octets` | Total packets received, 1519 to 2047 octets in length. |
| `nvswitch_interface_ether_stats_pkts2048to4095octets` | Total packets received, 2048 to 4095 octets in length. |
| `nvswitch_interface_ether_stats_pkts4096to8191octets` | Total packets received, 4096 to 8191 octets in length. |
| `nvswitch_interface_ether_stats_pkts8192to10239octets` | Total packets received, 8192 to 10239 octets in length. |
| `nvswitch_interface_carrier_up_changes_total` | Total number of carrier up transitions for the interface. |
| `nvswitch_interface_carrier_last_change_time_ms` | Time of last carrier change for the interface as Unix epoch timestamp, with millisecond granularity. |
|`nvswitch_interface_ether_stats_broadcast_pkts` | The total number of good packets received and directed to the broadcast address.|
| `nvswitch_interface_ether_stats_crc_align_errors` | The total number of packets received that had a length (excluding framing bits, but including FCS octets) of between 64 and MTU octets, inclusive, but had either a bad frame check sequence (FCS) with an integral number of octets (FCS error) or a bad FCS with a non-integral number of octets (alignment error).|
| `nvswitch_interface_ether_stats_drop_events` | The total number of events in which packets are dropped due to lack of resources. |
| `nvswitch_interface_ether_stats_fragments` | The total number of packets received that were less than 64 octets in length (excluding framing bits but including FCS octets) and had either a bad FCS with an integral number of octets (FCS error) or a bad FCS with a non- integral number of octets (alignment error).|
| `nvswitch_interface_ether_stats_jabbers` | The total number of packets received that were longer than MTU octets (excluding framing bits, but including FCS octets), and had either a bad FCS with an integral number of octets (FCS error) or a bad FCS with a non-integral number of octets (alignment error).|
| `nvswitch_interface_ether_stats_multicast_pkts` | The total number of good packets received and directed to a multicast MAC address. This number does not include packets directed to the broadcast address. |
| `nvswitch_interface_ether_stats_octets` | The total number of octets of data (including those in bad packets) received (excluding framing bits but including FCS octets). |
| `nvswitch_interface_ether_stats_oversize_pkts` | The total number of packets received that were longer than MTU octets (excluding framing bits, but including FCS octets) but were otherwise well formed. |
| `nvswitch_interface_ether_stats_pkts` | The total number of packets (including bad packets, broadcast packets, and multicast packets) received. |
| `nvswitch_interface_ether_stats_undersize_pkts` | The total number of packets received that were less than 64 octets long (excluding framing bits, but including FCS octets) and were otherwise well formed. |
| `nvswitch_interface_if_out_ucast_pkts` | The total number of packets that higher-level protocols requested to be transmitted and were not addressed to a multicast or broadcast MAC address, including discarded packets or those not sent. |
| `nvswitch_interface_no_buffer_discard_mc` | The number of multicast packets dropped due to lack of egress buffer resources. Valid only for Spectrum. |
| `nvswitch_interface_rx_buffer_almost_full` | The number of events where the port rx buffer has passed a fullness threshold. |
| `nvswitch_interface_rx_buffer_full` |The number of events where the port rx buffer has reached 100% fullness. |
| `nvswitch_interface_rx_ebp` | The number of received EBP packets. |
| `nvswitch_interface_tx_ebp` | The number of transmitted EBP packets. |
| `nvswitch_interface_tx_int_cksm_err` | Counter increments when there is a packet payload internal checksum error. |
| `nvswitch_interface_tx_stats_pkts64octets` | Total packets transmitted, 64 octets in length. |
| `nvswitch_interface_tx_stats_pkts65to127octets`| Total packets transmitted, 65 to 127 octets in length. |
| `nvswitch_interface_tx_stats_pkts128to255octets`| Total packets transmitted, 128 to 255 octets in length.|
| `nvswitch_interface_tx_stats_pkts256to511octets` | Total packets transmitted, 256 to 511 octets in length.|
| `nvswitch_interface_tx_stats_pkts512to1023octets` | Total packets transmitted, 512 to 1023 octets in length. |
| `nvswitch_interface_tx_stats_pkts1024to1518octets` | Total packets transmitted, 1024 to 1518 octets in length.|
| `nvswitch_interface_tx_stats_pkts1519to2047octets` | Total packets transmitted, 1519 to 2047 octets in length.|
| `nvswitch_interface_tx_stats_pkts2048to4095octets` | Total packets transmitted, 2048 to 4095 octets in length.|
| `nvswitch_interface_tx_stats_pkts4096to8191octets` | Total packets transmitted, 4096 to 8191 octets in length.|
| `nvswitch_interface_tx_stats_pkts8192to10239octets` | Total packets transmitted, 8192 to 10239 octets in length.|
| `nvswitch_interface_tx_wait` | The time (in ns resolution) during which the port selected has data to transmit but no data was sent.|
| `nvswitch_interface_carrier_down_changes_total` | Total number of carrier down transitions for the interface. |
| `nvswitch_interface_carrier_changes_total` | Total number of carrier changes for the interface. |
| `nvswitch_interface_mtu_bytes` | Operational MTU for the interface in bytes. |
| `nvswitch_interface_info` | Provides information about the interface: MAC address, duplex, ifalias, interface name, operstate. |
| `nvswitch_interface_iface_id` | The ifindex for the interface. |
| `nvswitch_interface_flags` | Kernel device flags set for an interface as an integer representing the {{<exlink url="https://github.com/torvalds/linux/blob/c1e939a21eb111a6d6067b38e8e04b8809b64c4e/include/uapi/linux/if.h#L43" text="kernel `net_device` flags bitmask">}}. |
| `nvswitch_interface_proto_down` | Interface protocol down status. |
| `nvswitch_interface_oper_aggregate_speed` | Speed in bits per second for the connected interface. |
| `nvswitch_interface_number_of_lanes` | Number of lanes used by the interface. |
| `nvswitch_interface_if_in_discards` | Number of interface in discards.|
| `nvswitch_interface_if_in_errors`| Number of interface in errors.|
| `nvswitch_interface_if_in_ucast_pkts`| Number of interface in unicast packets.|
| `nvswitch_interface_if_out_broadcast_pkts`| Number of interface out broadcast packets. |
| `nvswitch_interface_if_out_discards` | Number of interface out discards.|
| `nvswitch_interface_if_out_errors` | Number of interface out errors. |
| `nvswitch_interface_if_out_multicast_pkts`|Number of interface out multicast packets. |
| `nvswitch_interface_if_out_octets`| Number of interface out octets.|
| `nvswitch_interface_if_out_pkts`| Number of interface out unicast packets.|
| `nvswitch_interface_type`|Link-layer interface type.|
| `nvswitch_interface_ether_stats_jabbers` | Jabber frames received on this interface.|
| `nvswitch_interface_hw_address_info` | System defined default MAC address for the interface.|

{{< /tab >}}
{{< tab "Link Debounce ">}}

|  Name | Description |
|------ | ----------- |
| `nvswitch_interface_link_debounce_ignored_events[up-event][interface]` | Events suppressed because debounce timer had not yet expired (transient UP spikes filtered). This metric indicates Noise or short UP spikes being filtered. |
| `nvswitch_interface_link_debounce_ignored_events[down-event][interface]` | Events suppressed because debounce timer had not yet expired (transient link loss filtered). This metric indicates short interruptions being filtered. |
| `nvswitch_interface_link_debounce_received_events[up-event][interface]` |  Events accepted and propagated after debounce delay (stable link recovery). This metric indicates stable link recovery events. |
| `nvswitch_interface_link_debounce_received_events[down-event][interface]` |  Events accepted and propagated after debounce delay (sustained link failure). This metric indicates sustained link failure events.  |
| `nvswitch_interface_link_debounce_timer_cancellations[interface]` | Timer aborted because link state reverted before timer expired (quick reversal). This metric indicates Link flapping or oscillation. |
| `nvswitch_interface_link_debounce_timer_expirations[interface]` | Timer completed successfully, event sent after debounce delay (stable state change). This metric indicates Valid and stable state changes. |

{{< /tab >}}
{{< tab "Traffic Class ">}}

The switch collects and exports the following additional interface traffic class statistics when you configure the `nv set system telemetry interface-stats egress-buffer traffic-class <class>` command:

|  Name | Description |
|------ | ----------- |
| `nvswitch_interface_tc_tx_ecn_marked_tc` | Interface egress traffic class transmit ECN marked counter. |
| `nvswitch_interface_tc_tx_frames` | Interface egress traffic class transmit frames counter. |
| `nvswitch_interface_tc_tx_no_buffer_discard_uc` | Interface egress traffic class transmit unicast no buffer discard counter. |
| `nvswitch_interface_tc_tx_octet` | Interface egress traffic class transmit bytes counter.|
| `nvswitch_interface_tc_tx_queue` | Interface egress traffic class transmit queue counter. |
| `nvswitch_interface_tc_tx_uc_frames` | Interface egress traffic class transmit unicast frames counter. |
| `nvswitch_interface_tc_tx_wred_discard` | Interface egress traffic class transmit WRED discard counter. |

{{< /tab >}}
{{< tab "PFC Watchdog ">}}

On a switch with the Spectrum-4 or Spectrum-6 ASIC, the switch exports the following PFC watchdog statistics for each physical interface when you enable [PFC watchdog statistics export](#pfc-watchdog-statistics). The switch exports the traffic class metrics for all eight traffic classes (0 through 7) on each eligible port.

|  Name | Description |
|------ | ----------- |
| `nvswitch_interface_pfc_watchdog_enabled [interface]` | PFC watchdog state of the interface: 1 if PFC watchdog is enabled, 0 if disabled. |
| `nvswitch_interface_tc_pfc_watchdog_status [interface][tc]` | PFC watchdog status of the traffic class: 0 (`NO_CONFIG`), 1 (`INIT`), 2 (`OK`), or 3 (`DEADLOCK`). |
| `nvswitch_interface_tc_pfc_watchdog_deadlock_count [interface][tc]` | Number of times the traffic class entered the deadlock state (PFC watchdog mitigation entries). |
| `nvswitch_interface_tc_pfc_watchdog_last_detection_timestamp [interface][tc]` | Time of the last deadlock detection for the traffic class, in nanoseconds since the Unix epoch. The value is 0 if the traffic class has not entered the deadlock state. |
| `nvswitch_interface_tc_pfc_watchdog_last_recovery_timestamp [interface][tc]` | Time that the traffic class last left the deadlock state, in nanoseconds since the Unix epoch. The value is 0 if the traffic class has not left the deadlock state. |

The deadlock count resets when you disable PFC watchdog on the interface, when `switchd` restarts, when the switch reboots, and when you clear the count with the `nv action clear interface <interface-id> qos pfc-watchdog deadlock-count` command. The exported count updates at the next export interval. Clearing the count does not reset the last detection and last recovery timestamps. ISSU preserves the counts.

The switch exports the existing `nvswitch_interface_discards_egress_hoq` and `nvswitch_interface_discards_egress_hoq_stall` metrics for head-of-queue discards with interface statistics.

{{< /tab >}}
{{< tab "Priority Group ">}}

The switch collects and exports the following additional interface priority group statistics when you configure the `nv set system telemetry interface-stats ingress-buffer priority-group <priority>` command:

|  Name | Description |
|------ | ----------- |
| `nvswitch_interface_pg_rx_frames` | Interface ingress priority group receive frames counter.|
| `nvswitch_interface_pg_rx_octet` | Interface ingress priority group receive bytes counter. |

{{< /tab >}}
{{< tab "Switch Priority ">}}

The switch collects and exports the following additional interface switch priority statistics when you configure the `nv set system telemetry interfaces-stats switch-priority <priority>` command:

|  Name | Description |
|------ | ----------- |
| `nvswitch_interface_sp_rx_discard` | Receive discard counter for the switch priority |
| `nvswitch_interface_sp_rx_pause` | Receive pause counter for the switch priority. |
| `nvswitch_interface_sp_rx_pause_duration` | Receive pause duration counter for the switch priority. |
| `nvswitch_interface_sp_tx_pause` | Transmit pause counter for the switch priority. |
| `nvswitch_interface_sp_tx_pause_duration` | Transmit pause duration for the switch priority. |

{{< /tab >}}
{{< tab "PHY">}}

The switch collects and exports the following additional interface statistics when you configure the `nv set system telemetry interface-stats class phy state enabled` command:

|  Name | Description |
|------ | ----------- |
| `nvswitch_interface_phy_stats_phy_received_bits` | Total amount of traffic (bits) received. |
| `nvswitch_interface_phy_stats_phy_symbol_errors` | Error bits not corrected by the FEC correction algorithm or when FEC is not active. |
| `nvswitch_interface_phy_stats_phy_effective_errors` | Number of errors after applying FEC. |
| `nvswitch_interface_phy_stats_phy_raw_errors` | Error bits identified on lane 0 through lane 7. When you enable FEC, this induction corresponds to corrected errors. |
| `nvswitch_interface_phy_stats_raw_ber` | raw_ber_coef_laneX*10^(raw_ber_magnitude) |
| `nvswitch_interface_phy_stats_symbol_ber` | Symbol BER errors. |
| `nvswitch_interface_phy_layer_time_since_last_clear` | Time after counters clear.|
| `nvswitch_interface_phy_layer_fec_per_lane_corrections` | FEC corrections per lane. |
| `nvswitch_interface_phy_layer_fec_block_state_count`| Number of FEC block states.|
| `nvswitch_interface_phy_stats_phy_corrected_bits` | Corrected bits by FEC engine. |
| `nvswitch_interface_phy_stats_time_since_last_clear` | Time after counters clear.|
| `nvswitch_interface_phy_stats_effective_ber` | FEC BER errors. |
| `nvswitch_interface_phy_rs_fec_histogram` | Firmware version information for the transceiver.|
| `nvswitch_interface_phy_stats_link_down_events` | Total PHY link down events. |
| `nvswitch_interface_phy_stats_intentional_link_down_events` | Intentional link down events. |
| `nvswitch_interface_phy_stats_unintentional_link_down_events` | Unintentional link down events. |
| `nvswitch_interface_phy_stats_link_down_reason_code_local ` | Opcode of link down reason at the local end.|
| `nvswitch_interface_phy_stats_link_down_reason_code_remote ` | Opcode of link down reason at the remote end. |
| `nvswitch_interface_phy_stats_total_successful_recovery_events` | Total number of successful PHY link recovery events. Spectrum-6 only. |
| `nvswitch_interface_phy_stats_total_unsuccessful_recovery_events` | Total number of unsuccessful PHY link recovery events. Spectrum-6 only. |

{{< /tab >}}
{{< /tabs >}}

#### Interface Example JSON
<!-- vale off -->
{{< expand "Example JSON data for nvswitch_interface_oper_state:" >}}
```
{
  "name": "nvswitch_interface_oper_state",
  "description": "NVIDIA Ethernet Switch Interface operational state",
  "gauge": {
    "dataPoints": [
      {
         "attributes": [
          {
            "key": "interface",
            "value": {
              "stringValue": "swp61s0"
            }
          }
        ],
        "timeUnixNano": "1722458198491000000",
        "asDouble": 1
      },
      {
        "attributes": [
          {
            "key": "interface",
            "value": {
              "stringValue": "swp1"
            }
          }
        ],
        "timeUnixNano": "1722458198491000000",
        "asDouble": 2
      }
    ]
  }
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_interface_dot3_stats_fcs_errors:" >}}
```
{
  "name": "nvswitch_interface_dot3_stats_fcs_errors",
  "description": "NVIDIA Ethernet Switch Interface dot3 stats fcs errors counter",
  "gauge": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "interface",
            "value": {
              "stringValue": "swp1"
            }
          }
        ],
        "timeUnixNano": "1722458205491000000",
        "asDouble": 0
      }
    ]
  }
}
```

{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_interface_if_in_discards:" >}}
```
{
  "name": "nvswitch_interface_if_in_discards",
  "description": "NVIDIA Ethernet Switch Interface if in discards counter",
  "gauge": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "interface",
            "value": {
              "stringValue": "swp1s0"
            }
          }
        ],
        "timeUnixNano": "1745875691233000000",
        "asDouble": 0
      },
      {
        "attributes": [
          {
            "key": "interface",
            "value": {
              "stringValue": "swp1s1"
            }
          }
        ],
        "timeUnixNano": "1745875691233000000",
        "asDouble": 0
      }
    ]
  }
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_interface_if_in_errors:" >}}
```
{
  "name": "nvswitch_interface_if_in_errors",
  "description": "NVIDIA Ethernet Switch Interface if in errors counter",
  "gauge": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "interface",
            "value": {
              "stringValue": "swp1s0"
            }
          }
        ],
        "timeUnixNano": "1745875520233000000",
        "asDouble": 0
      }
    ]
  }
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_interface_if_in_ucast_pkts:" >}}
```
{
  "name": "nvswitch_interface_if_in_ucast_pkts",
  "description": "NVIDIA Ethernet Switch Interface if in ucast pkts counter",
  "gauge": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "interface",
            "value": {
              "stringValue": "swp1s0"
            }
          }
        ],
        "timeUnixNano": "1745875646233000000",
        "asDouble": 0
      }
    ]
  }
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_interface_if_in_unknown_protos:" >}}
```
{
  "name": "nvswitch_interface_if_in_unknown_protos",
  "description": "NVIDIA Ethernet Switch Interface if in unknown protos counter",
  "gauge": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "interface",
            "value": {
              "stringValue": "swp1s0"
            }
          }
        ],
        "timeUnixNano": "1745875697233000000",
        "asDouble": 0
      }
    ]
  }
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_interface_if_out_broadcast_pkts:" >}}
```
{
  "name": "nvswitch_interface_if_out_broadcast_pkts",
  "description": "NVIDIA Ethernet Switch Interface if out broadcast pkts counter",
  "gauge": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "interface",
            "value": {
              "stringValue": "swp1s0"
            }
          }
        ],
        "timeUnixNano": "1745875697233000000",
        "asDouble": 0
      }
    ]
  }
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_interface_if_out_discards:" >}}
```
{
  "name": "nvswitch_interface_if_out_discards",
  "description": "NVIDIA Ethernet Switch Interface if out discards counter",
  "gauge": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "interface",
            "value": {
              "stringValue": "swp1s0"
            }
          }
        ],
        "timeUnixNano": "1745875256232000000",
        "asDouble": 0
      }
    ]
  }
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_interface_if_out_errors:" >}}
```
{
  "name": "nvswitch_interface_if_out_errors",
  "description": "NVIDIA Ethernet Switch Interface if out errors counter",
  "gauge": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "interface",
            "value": {
              "stringValue": "swp1s0"
            }
          }
        ],
        "timeUnixNano": "1745875697233000000",
        "asDouble": 0
      }
    ]
  }
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_interface_if_out_multicast_pkts:" >}}
```
{
  "name": "nvswitch_interface_if_out_multicast_pkts",
  "description": "NVIDIA Ethernet Switch Interface if out multicast pkts counter",
  "gauge": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "interface",
            "value": {
              "stringValue": "swp1s0"
            }
          }
        ],
        "timeUnixNano": "1745875697233000000",
        "asDouble": 22
      }
    ]
  }
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_interface_if_out_octets:" >}}
```
{
  "name": "nvswitch_interface_if_out_octets",
  "description": "NVIDIA Ethernet Switch Interface if out octets counter",
  "gauge": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "interface",
            "value": {
              "stringValue": "swp1s0"
            }
          }
        ],
        "timeUnixNano": "1745875697233000000",
        "asDouble": 4928
      }
    ]
  }
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_interface_if_out_ucast_pkts:" >}}
```
{
  "name": "nvswitch_interface_if_out_ucast_pkts",
  "description": "NVIDIA Ethernet Switch Interface if out ucast pkts counter",
  "gauge": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "interface",
            "value": {
              "stringValue": "swp1s0"
            }
          }
        ],
        "timeUnixNano": "1745875697233000000",
        "asDouble": 0
      }
    ]
  }
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_interface_802_dot3_a_frames_transmitted_ok:" >}}
```
{
  "name": "nvswitch_interface_802_dot3_a_frames_transmitted_ok",
  "description": "NVIDIA Ethernet Switch Interface 802.3a frames transmitted ok counter",
  "gauge": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "interface",
            "value": {
              "stringValue": "swp1s0"
            }
          }
        ],
        "timeUnixNano": "1745875697233000000",
        "asDouble": 22
      },
      {
        "attributes": [
          {
            "key": "interface",
            "value": {
              "stringValue": "swp1s1"
            }
          }
        ],
        "timeUnixNano": "1745875697233000000",
        "asDouble": 22
      }
    ]
  }
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_interface_ether_stats_jabbers:" >}}
```
 {
      "name": "nvswitch_interface_ether_stats_jabbers",
      "description": "NVIDIA Ethernet Switch Interface ether stats jabbers counter",
      "gauge": {
        "dataPoints": [
          {
            "attributes": [
              {
                "key": "interface",
                "value": {
                  "stringValue": "swp1s0"
                }
              }
            ],
            "timeUnixNano": "1753901194269000000",
            "asDouble": 0
          },
          {
            "attributes": [
              {
                "key": "interface",
                "value": {
                  "stringValue": "swp1s1"
                }
              }
            ],
            "timeUnixNano": "1753901194269000000",
            "asDouble": 0
          },
          {
            "attributes": [
              {
                "key": "interface",
                "value": {
                  "stringValue": "swp1s2"
                }
              }
            ],
            "timeUnixNano": "1753901194269000000",
            "asDouble": 0
          },
          {
            "attributes": [
              {
                "key": "interface",
                "value": {
                  "stringValue": "swp1s3"
                }
              }
            ],
            "timeUnixNano": "1753901194269000000",
            "asDouble": 0
          },
          {
            "attributes": [
              {
                "key": "interface",
                "value": {
                  "stringValue": "swp61s0"
                }
              }
            ],
            "timeUnixNano": "1753901194269000000",
            "asDouble": 0
          },
          {
            "attributes": [
              {
                "key": "interface",
                "value": {
                  "stringValue": "swp61s1"
                }
              }
            ],
            "timeUnixNano": "1753901194269000000",
            "asDouble": 0
          }
        ]
      },
      "metadata": [
        {
          "key": "prometheus.type",
          "value": {
            "stringValue": "gauge"
          }
        }
      ]
    }
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_interface_hw_address_info:" >}}
```
{
      "name": "nvswitch_interface_hw_address_info",
      "description": "Hardware (MAC) address information for network interface.",
      "gauge": {
        "dataPoints": [
          {
            "attributes": [
              {
                "key": "address",
                "value": {
                  "stringValue": "1c:34:da:28:01:00"
                }
              },
              {
                "key": "interface",
                "value": {
                  "stringValue": "swp35"
                }
              }
            ],
            "timeUnixNano": "1753901194568000000",
            "asDouble": 1
          },
          {
            "attributes": [
              {
                "key": "address",
                "value": {
                  "stringValue": "1c:34:da:28:01:02"
                }
              },
              {
                "key": "interface",
                "value": {
                  "stringValue": "swp36"
                }
              }
            ],
            "timeUnixNano": "1753901194568000000",
            "asDouble": 1
          },
          {
            "attributes": [
              {
                "key": "address",
                "value": {
                  "stringValue": "1c:34:da:28:01:04"
                }
              },
              {
                "key": "interface",
                "value": {
                  "stringValue": "swp33"
                }
              }
            ],
            "timeUnixNano": "1753901194568000000",
            "asDouble": 1
          },
          {
            "attributes": [
              {
                "key": "address",
                "value": {
                  "stringValue": "1c:34:da:28:01:06"
                }
              },
              {
                "key": "interface",
                "value": {
                  "stringValue": "swp34"
                }
              }
            ],
            "timeUnixNano": "1753901194568000000",
            "asDouble": 1
          },
          {
            "attributes": [
              {
                "key": "address",
                "value": {
                  "stringValue": "1c:34:da:28:01:08"
                }
              },
              {
                "key": "interface",
                "value": {
                  "stringValue": "swp39"
                }
              }
            ],
            "timeUnixNano": "1753901194568000000",
            "asDouble": 1
          },
          {
            "attributes": [
              {
                "key": "address",
                "value": {
                  "stringValue": "1c:34:da:28:01:0a"
                }
              },
              {
                "key": "interface",
                "value": {
                  "stringValue": "swp40"
                }
              }
...
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_interface_type:" >}}
```
{
      "name": "nvswitch_interface_type",
      "description": "Network device property: type",
      "gauge": {
        "dataPoints": [
          {
            "attributes": [
              {
                "key": "interface",
                "value": {
                  "stringValue": "swp10"
                }
              }
            ],
            "timeUnixNano": "1753901194568000000",
            "asDouble": 1
          },
          {
            "attributes": [
              {
                "key": "interface",
                "value": {
                  "stringValue": "swp11"
                }
              }
            ],
            "timeUnixNano": "1753901194568000000",
            "asDouble": 1
          },
          {
            "attributes": [
              {
                "key": "interface",
                "value": {
                  "stringValue": "swp12"
                }
              }
            ],
            "timeUnixNano": "1753901194568000000",
            "asDouble": 1
          },
          {
            "attributes": [
              {
                "key": "interface",
                "value": {
                  "stringValue": "swp13"
                }
              }
            ],
            "timeUnixNano": "1753901194568000000",
            "asDouble": 1
          },
          {
            "attributes": [
              {
                "key": "interface",
                "value": {
                  "stringValue": "swp14"
                }
              }
            ],
            "timeUnixNano": "1753901194568000000",
            "asDouble": 1
          },
          {
            "attributes": [
              {
                "key": "interface",
                "value": {
                  "stringValue": "swp15"
                }
              }
...
```
{{< /expand >}}

#### PHY Example JSON

{{< expand "Example JSON data for nvswitch_interface_phy_layer_fec_block_state_count:" >}}
```
{
  "name": "nvswitch_interface_phy_layer_fec_block_state_count",
  "description": "NVIDIA Ethernet Switch Interface phy layer FEC block state counter",
  "gauge": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "interface",
            "value": {
              "stringValue": "swp1s0"
            }
          },
          {
            "key": "mechanism",
            "value": {
              "stringValue": "rs"
            }
          },
          {
            "key": "state",
            "value": {
              "stringValue": "clean"
            }
          }
        ],
        "timeUnixNano": "1745875697233000000",
        "asDouble": 0
      }
    ]
  }
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_interface_phy_layer_fec_per_lane_corrections:" >}}
```
{
  "name": "nvswitch_interface_phy_layer_fec_per_lane_corrections",
  "description": "NVIDIA Ethernet Switch Interface phy layer FEC corrections for lane",
  "gauge": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "interface",
            "value": {
              "stringValue": "swp1s0"
            }
          },
          {
            "key": "lane",
            "value": {
              "stringValue": "0"
            }
          },
          {
            "key": "mechanism",
            "value": {
              "stringValue": "fc"
            }
          },
          {
            "key": "state",
            "value": {
              "stringValue": "corrected"
            }
          }
        ],
        "timeUnixNano": "1745875697233000000",
        "asDouble": 0
      }
    ]
  }
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_interface_phy_layer_time_since_last_clear:" >}}
```
{
  "name": "nvswitch_interface_phy_layer_time_since_last_clear",
  "description": "NVIDIA Ethernet Switch Interface phy layer time since counters were cleared",
  "gauge": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "interface",
            "value": {
              "stringValue": "swp1s0"
            }
          }
        ],
        "timeUnixNano": "1745875697233000000",
        "asDouble": 494848
      }
    ]
  }
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_interface_phy_stats_effective_ber:" >}}
```
{
  "name": "nvswitch_interface_phy_stats_effective_ber",
  "description": "NVIDIA Ethernet Switch Interface phy effective BER errors",
  "gauge": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "interface",
            "value": {
              "stringValue": "swp1s0"
            }
          }
        ],
        "timeUnixNano": "1745875697233000000",
        "asDouble": 1.4999999999999995e-254
      }
    ]
  }
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_interface_phy_stats_symbol_ber:" >}}
```
{
  "name": "nvswitch_interface_phy_stats_symbol_ber",
  "description": "NVIDIA Ethernet Switch Interface phy symber BER errors",
  "gauge": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "interface",
            "value": {
              "stringValue": "swp1s0"
            }
          }
        ],
        "timeUnixNano": "1745875697233000000",
        "asDouble": 1.4999999999999995e-254
      }
    ]
  }
}
```
{{< /expand >}}
<!-- vale on -->
### LLDP Statistic Format

When you enable LLDP statistic telemetry, the switch exports the following statistics:

| Name | Description |
|----- | ----------- |
| `nvswitch_lldp_chassis_info` | LLDP chassis information. |
| `nvswitch_lldp_chassis_capabilities` | LLDP chassis capabilities as a bitmap. IEEE 802.1AB defines the capabilities.|
| `nvswitch_lldp_neighbor_age` | LLDP neighbor age information in seconds.|
| `nvswitch_lldp_neighbor_capabilities` | LLDP neighbor capabilities as a bitmap. IEEE 802.1AB defines the capabilities. |
| `nvswitch_lldp_neighbor_info` | LLDP neighbor information.|
| `nvswitch_lldp_neighbor_ttl` | LLDP neighbor port TTL in seconds.|
| `nvswitch_lldp_neighbor_management_address-info` | LLDP neighbor management address information.|
| `nvswitch_lldp_interface_enabled` | Per-directional status on whether LLDP is enabled per interface.|

{{< expand "Example JSON data for nvswitch_lldp_chassis_info:" >}}

```
{
  "name": "nvswitch_lldp_chassis_info",
  "description": "NVIDIA Ethernet Switch LLDP Chassis information",
  "gauge": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "chassis_id",
            "value": {
              "stringValue": "94:6d:ae:ab:00:ea"
            }
          },
          {
            "key": "chassis_id_type",
            "value": {
              "stringValue": "mac"
            }
          },
          {
            "key": "system_description",
            "value": {
              "stringValue": "Cumulus Linux version 5.13.0 running on Nvidia SN5600"
            }
          },
          {
            "key": "system_name",
            "value": {
              "stringValue": "mlx-5600-12"
            }
          }
        ],
        "timeUnixNano": "1745868046553000000",
        "asDouble": 1
      }
    ]
  }
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_lldp_chassis_capabilities:" >}}
```
{
    "name": "nvswitch_lldp_chassis_capabilities",
    "description": "NVIDIA Ethernet Switch LLDP Chassis Capabilities as a bitmap. The capabilities are defined in IEEE 802.1AB",
    "gauge": {
      "dataPoints": [
        {
          "attributes": [
            {
              "key": "chassis_id",
              "value": {
                "stringValue": "94:6d:ae:ab:00:ea"
              }
            },
            {
              "key": "system_name",
              "value": {
                "stringValue": "mlx-5600-12"
              }
            }
          ],
          "timeUnixNano": "1745868428817000000",
          "asDouble": 16
        }
      ]
    },
    "metadata": [
      {
        "key": "prometheus.type",
        "value": {
          "stringValue": "gauge"
        }
      }
    ]
  }
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_lldp_neighbor_age:" >}}
```
  {
    "name": "nvswitch_lldp_neighbor_age",
    "description": "NVIDIA Ethernet Switch LLDP Neighbor Age in seconds",
    "sum": {
      "dataPoints": [
        {
          "attributes": [
            {
              "key": "interface",
              "value": {
                "stringValue": "swp10s0"
              }
            },
            {
              "key": "port_id",
              "value": {
                "stringValue": "swp10s0"
              }
            },
            {
              "key": "system_name",
              "value": {
                "stringValue": "mlx-5600-13"
              }
            },
            {
              "key": "mgmtVrfNoTls-l1",
              "value": {
                "stringValue": "Management VRF Insecure Label-1"
              }
            }
          ],
          "startTimeUnixNano": "1745866926553000000",
          "timeUnixNano": "1745868457768000000",
          "asDouble": 2608
        }
      ]
    }
  }
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_lldp_neighbor_capabilities:" >}}

```
{
    "name": "nvswitch_lldp_neighbor_capabilities",
    "description": "NVIDIA Ethernet Switch LLDP Neighbor Capabilities as a bitmap. The capabilities are defined in IEEE 802.1AB",
    "gauge": {
      "dataPoints": [
        {
          "attributes": [
            {
              "key": "interface",
              "value": {
                "stringValue": "swp10s0"
              }
            },
            {
              "key": "port_id",
              "value": {
                "stringValue": "swp10s0"
              }
            },
            {
              "key": "system_name",
              "value": {
                "stringValue": "mlx-5600-13"
              }
            },
            {
              "key": "mgmtVrfNoTls-l1",
              "value": {
                "stringValue": "Management VRF Insecure Label-1"
              }
            }
          ],
          "timeUnixNano": "1745868465982000000",
          "asDouble": 20
        }
    ]
  }
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_lldp_neighbor_info:" >}}
```
{
    "name": "nvswitch_lldp_neighbor_info",
    "description": "NVIDIA Ethernet Switch LLDP Neighbor information",
    "gauge": {
      "dataPoints": [
        {
          "attributes": [
            {
              "key": "chassis_id",
              "value": {
                "stringValue": "94:6d:ae:ab:00:42"
              }
            },
            {
              "key": "chassis_id_type",
              "value": {
                "stringValue": "mac"
              }
            },
            {
              "key": "interface",
              "value": {
                "stringValue": "swp10s0"
              }
            },
            {
              "key": "port_description",
              "value": {
                "stringValue": "swp10s0"
              }
            },
            {
              "key": "port_id",
              "value": {
                "stringValue": "swp10s0"
              }
            },
            {
              "key": "port_id_type",
              "value": {
                "stringValue": "ifname"
              }
            },
            {
              "key": "system_description",
              "value": {
                "stringValue": "Cumulus Linux version 5.13.0 running on Nvidia SN5600"
              }
            },
            {
              "key": "system_name",
              "value": {
                "stringValue": "mlx-5600-13"
              }
            },
            {
              "key": "mgmtVrfNoTls-l1",
              "value": {
                "stringValue": "Management VRF Insecure Label-1"
              }
            }
          ],
          "timeUnixNano": "1745868465982000000",
          "asDouble": 1
        }
    }
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_lldp_neighbor_ttl:" >}}
```
{
    "name": "nvswitch_lldp_neighbor_ttl",
    "description": "NVIDIA Ethernet Switch LLDP Neighbor Port TTL in seconds",
    "gauge": {
      "dataPoints": [
        {
          "attributes": [
            {
              "key": "interface",
              "value": {
                "stringValue": "eth0"
              }
            },
            {
              "key": "port_id",
              "value": {
                "stringValue": "swp26"
              }
            },
            {
              "key": "system_name",
              "value": {
                "stringValue": "removed_for_privacy"
              }
            }
          ],
          "timeUnixNano": "1745868465982000000",
          "asDouble": 120
        }
      ]
    }
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_lldp_neighbor_management_address_info:" >}}
```
{
    "name": "nvswitch_lldp_neighbor_management_address_info",
    "description": "NVIDIA Ethernet Switch LLDP Neighbor Management Address Information",
    "gauge": {
      "dataPoints": [
        {
          "attributes": [
            {
              "key": "interface",
              "value": {
                "stringValue": "eth0"
              }
            },
            {
              "key": "management_address",
              "value": {
                "stringValue": "10.112.129.193"
              }
            },
            {
              "key": "management_address_type",
              "value": {
                "stringValue": "IPv4"
              }
            },
            {
              "key": "port_id",
              "value": {
                "stringValue": "swp26"
              }
            },
            {
              "key": "system_name",
              "value": {
                "stringValue": "removed_for_privacy"
              }
            }
          ],
          "timeUnixNano": "1745868478250000000",
          "asDouble": 1
        }
      ]
    }
}
```
{{< /expand >}}

### Patches

|  Name | Description |
|------ | ----------- |
| `nvswitch_platform_package_archive_failure_state` | The failure state if the patch archive installation fails: (0: none, 1: PRE_INSTALL_FAILED_ROLLBACK_SUCCESSFULL, 2: PRE_INSTALL_FAILED_ROLLBACK_FAILED, 3: PRE_INSTALL_FAILED_ROLLBACK_IN_PROGRESS, 4: APT_FAILED_ROLLBACK_SUCCESSFULL, 5: APT_FAILED_ROLLBACK_FAILED, 6: APT_FAILED_ROLLBACK_IN_PROGRESS, 7: POST_INSTALL_FAILED_ROLLBACK_SUCCESSFULL, 8: POST_INSTALL_FAILED_ROLLBACK_FAILED, 9: POST_INSTALL_FAILED_ROLLBACK_IN_PROGRESS, 10: UNKNOWN_FAILURE_ROLLBACK_SUCCESSFULL, 11: UNKNOWN_FAILURE_ROLLBACK_FAILED, 12: UNKNOWN_FAILURE_ROLLBACK_IN_PROGRESS)|
| `nvswitch_platform_package_archive_status` | The patch status (0: not-installed, 1: installed, 2: partially-installed, 3: failed, 4: operation-in-progress).|
| `nvswitch_platform_package_archive_installed_time` | The time the patch archive was installed (Unix timestamp). |

### Performance Statistics

When you enable {{<link url="Latency-Monitoring/" text="latency monitoring">}}, the switch exports the following statistics:

| Name | Description |
|----- | ----------- |
| `nvswitch_interface_latency_measurement_timestamp` | The timestamp when the latency measurement was recorded. |
| `nvswitch_interface_latency_measurement_rtt_usec` | The measured latency in microseconds for the specified traffic class and protocol. |
| `nvswitch_interface_latency_measurement_error_code` | The measurement error code. [`0` indicates success, non-zero values indicate an error code] |
| `nvswitch_interface_latency_measurement_error_info` | The type of error encountered, if any, during the latency measurement. |

### Platform Statistic Format

When you enable platform statistic telemetry globally, or when you enable telemetry for the individual components, the switch exports the following statistics:

{{< tabs "TabID723 ">}}
{{< tab "ASIC Resource">}}

ASIC statistics include the ASIC resource used percentage, the maximum number of entries, the number of free entries, the high watermark, and the high watermark timestamp.

| Name | Description |
|----- | ----------- |
| `nvswitch_platform_asic_resource_used{resource_name="<name>"}` | The number of entries used for an ASIC resource. |
| `nvswitch_platform_asic_resource_free{resource_name="<name>"}` | The number of free entries available for an ASIC resource. |
| `nvswitch_platform_asic_resource_max_limit{resource_name="<name>"}` | The maximum limit of possible entries for an ASIC resource.|
| `nvswitch_platform_asic_resource_high_watermark{resource_name="<name>"}` | The highest number of entries used for an ASIC resource. |
| `nvswitch_platform_asic_resource_high_watermark_timestamp{resource_name="<name>"}` | The timestamp when the high-watermark was last updated.|

The ASIC resource is one of the following:

| Name | Description |
|----- | ----------- |
| `MAC-entries` | Layer 2 MAC address table entries.|
| `IPv4-Routes` | IPv4 routing table entries.|
| `IPv6-Routes` | IPv6 routing table entries.|
| `Total-Mcast-Routes` | Multicast routing entries.|
| `IPv4-host-entries` | IPv4 neighbor entries. |
| `IPv6-host-entries` | IPv6 neighbor entries. |
| `ECMP-nexthops` | Equal-Cost Multi-Path (ECMP) next-hop paths. |
| `ACL-Regions` | Hardware regions allocated for Access Control Lists (ACLs). |
| `ACL-18B-Rules-Key` | ACL rules using an 18-byte key. |
| `ACL-36B-Rules-Key` | ACL rules using a 36-byte key. |
| `ACL-54B-Rules-Key` | ACL rules using a 54-byte key. |
| `Flow-Counters` | Hardware counters for tracking specific traffic flows.|
| `RIF-Basic-Counters` | Basic statistics counters for router interfaces (RIFs). |
| `RIF-Enhanced-Counters` | Detailed statistics counters for router interfaces (RIFs). |

For example, `nvswitch_platform_asic_resource_free{resource_name="MAC-entries"}`.

{{%notice note%}}
- ACL maximum limits are dynamic and depend on the distribution of 18B, 36B, and 54B ACL rules.
- The maximum value for the `IPv6-Routes` ASIC resource represents the number of single-width IPv6 route entries. In hardware, IPv6 routes with prefix lengths from /0 to /64 consume one entry each, whereas routes with prefix lengths from /65 to /128 consume two entries each. As a result, the actual number of free hardware entries depends on the mix of IPv6 route prefix lengths programmed into the table.
{{%/notice%}}

{{< /tab >}}
{{< tab "Disk ">}}

CPU statistics include the CPU core number and operation mode (user, system, idle, iowait, irq, softirq, steal, guest, guest_nice).

| Name | Description |
|----- | ----------- |
| `node_cpu_core_throttles_total` | Number of times a CPU core has been throttled. |
| `node_cpu_frequency_max_hertz` | Maximum CPU thread frequency in hertz. |
| `node_cpu_frequency_min_hertz` | Minimum CPU thread frequency in hertz. |
| `node_cpu_guest_seconds_total` | Seconds the CPUs spent in guests for each mode. |
| `node_cpu_package_throttles_total` | Number of times the CPU package has been throttled. |
| `node_cpu_scaling_frequency_hertz` | Current scaled CPU thread frequency in hertz. |
| `node_cpu_scaling_frequency_max_hertz` | Maximum scaled CPU thread frequency in hertz. |
| `node_cpu_scaling_frequency_min_hertz` | Minimum scaled CPU thread frequency in hertz. |
| `node_cpu_seconds_total` | Seconds the CPU spent in each mode. |

{{< /tab >}}
{{< tab "Disk ">}}

| Name | Description |
|----- | ----------- |
| `node_disk_ata_rotation_rate_rpm` | ATA disk rotate rate in RPMs. (0 for SSDs). |
| `node_disk_ata_write_cache` | ATA disk write cache presence. |
| `node_disk_ata_write_cache_enabled` | ATA disk write cache status (enabled or disabled). |
| `node_disk_discard_time_seconds_total` | Total number of seconds spent by all discards. |
| `node_disk_discarded_sectors_total` | Total number of sectors discarded successfully. |
| `node_disk_discards_completed_total` | Total number of discards completed. |
| `node_disk_discards_merged_total` |  Total number of discards merged. |
| `node_disk_flush_requests_time_seconds_total` | Total number of seconds spent by all flush requests. |
| `node_disk_flush_requests_total` | The total number of flush requests completed successfully. |
| `node_disk_info` | Disk information from `/sys/block/<block_device>`. |
| `node_disk_io_now` | Number of I/Os in progress. |
| `node_disk_io_time_seconds_total` | Total seconds spent during I/O. |
| `node_disk_io_time_weighted_seconds_total` | Weighted number of seconds spent during I/O. |
| `node_disk_read_bytes_total` | Total number of bytes read successfully. |
| `node_disk_read_time_seconds_total` | Total number of seconds spent by all reads. |
| `node_disk_reads_completed_total` | Total number of reads completed successfully. |
| `node_disk_reads_merged_total` | Total number of reads merged. |
| `node_disk_write_time_seconds_total` | Total number of seconds spent by all writes. |
| `node_disk_writes_completed_total` | Total number of writes completed successfully. |
| `node_disk_writes_merged_total` | Number of writes merged. |
| `node_disk_written_bytes_total` | Total number of bytes written successfully. |

{{< /tab >}}
{{< tab "Filesystem ">}}

| Name | Description |
|----- | ----------- |
| `node_filesystem_avail_bytes` | Filesystem space available to non-root users in bytes.|
| `node_filesystem_device_error` | Whether an error occurred while getting statistics for the given device. |
| `node_filesystem_files` | Filesystem total file nodes.|
| `node_filesystem_files_free` | Filesystem total free file nodes. |
| `node_filesystem_free_bytes` | Filesystem free space in bytes. |
| `node_filesystem_readonly` | Filesystem read-only status. |
| `node_filesystem_size_bytes` |  Filesystem size in bytes. |

{{< /tab >}}
{{< tab "Memory ">}}

| Name | Description |
|----- | ----------- |
| `node_memory_Active_anon_bytes` | `/proc/meminfo` Active_anon bytes. |
| `node_memory_Active_bytes` | `/proc/meminfo` Active bytes. |
| `node_memory_Active_file_bytes` | `/proc/meminfo` Active_file bytes. |
| `node_memory_AnonHugePages_bytes` | `/proc/meminfo` AnonHugePages bytes. |
| `node_memory_AnonPages_bytes` | `/proc/meminfo` AnonPages bytes. |
| `node_memory_Bounce_bytes` | `/proc/meminfo` Bounce bytes. |
| `node_memory_Buffers_bytes` | `/proc/meminfo` Buffers bytes. |
| `node_memory_Cached_bytes` | `/proc/meminfo` Cached bytes. |
| `node_memory_CommitLimit_bytes` | `/proc/meminfo` CommitLimit bytes. |
| `node_memory_Committed_AS_bytes` | `/proc/meminfo` Committed_AS bytes. |
| `node_memory_DirectMap1G_bytes` | `/proc/meminfo` DirectMap1G bytes. |
| `node_memory_DirectMap2M_bytes` | `/proc/meminfo` DirectMap2M bytes. |
| `node_memory_DirectMap4k_bytes` | `/proc/meminfo` DirectMap4k bytes. |
| `node_memory_Dirty_bytes` | `/proc/meminfo` Dirty bytes. |
| `node_memory_FileHugePages_bytes` | `/proc/meminfo` FileHugePages bytes. |
| `node_memory_FilePmdMapped_bytes` | `/proc/meminfo` FilePmdMapped bytes. |
| `node_memory_HardwareCorrupted_bytes` | `/proc/meminfo` HardwareCorrupted bytes. |
| `node_memory_HugePages_Free` | `/proc/meminfo` HugePages_Free. |
| `node_memory_HugePages_Rsvd` | `/proc/meminfo` HugePages_Rsvd. |
| `node_memory_HugePages_Surp` | `/proc/meminfo` HugePages_Surp. |
| `node_memory_HugePages_Total` | `/proc/meminfo` HugePages_Total.|
| `node_memory_Hugepagesize_bytes` | `/proc/meminfo` Hugepagesize bytes. |
| `node_memory_Hugetlb_bytes` | `/proc/meminfo` Hugetlb bytes. |
| `node_memory_Inactive_anon_bytes` | `/proc/meminfo` Inactive_anon bytes. |
| `node_memory_Inactive_bytes` | `/proc/meminfo` Inactive bytes. |
| `node_memory_Inactive_file_bytes` | `/proc/meminfo` Inactive_file bytes. |
| `node_memory_KReclaimable_bytes` | `/proc/meminfo` KReclaimable bytes. |
| `node_memory_KernelStack_bytes` | `/proc/meminfo` KernelStack bytes. |
| `node_memory_Mapped_bytes` | `/proc/meminfo` Mapped bytes. |
| `node_memory_MemAvailable_bytes` | `/proc/meminfo` MemAvailable bytes. |
| `node_memory_MemFree_bytes` | `/proc/meminfo` MemFree bytes. |
| `node_memory_MemTotal_bytes` | `/proc/meminfo` MemTotal bytes. |
| `node_memory_Mlocked_bytes` | `/proc/meminfo` Mlocked bytes. |
| `node_memory_NFS_Unstable_bytes` | `/proc/meminfo` NFS_Unstable bytes. |
| `node_memory_PageTables_bytes` | `/proc/meminfo` PageTables bytes. |
| `node_memory_Percpu_bytes` | `/proc/meminfo` Percpu bytes. |
| `node_memory_SReclaimable_bytes` | `/proc/meminfo` SReclaimable bytes. |
| `node_memory_SUnreclaim_bytes` | `/proc/meminfo` SUnreclaim bytes. |
| `node_memory_SecPageTables_bytes` | `/proc/meminfo` SecPageTables bytes. |
| `node_memory_ShmemHugePages_bytes` | `/proc/meminfo` ShmemHugePages bytes. |
| `node_memory_ShmemPmdMapped_bytes` | `/proc/meminfo` ShmemPmdMapped bytes. |
| `node_memory_Shmem_bytes` | `/proc/meminfo` Shmem bytes. |
| `node_memory_Slab_bytes` | `/proc/meminfo` Slab bytes. |
| `node_memory_SwapCached_bytes` | `/proc/meminfo` SwapCached bytes. |
| `node_memory_SwapFree_bytes` | `/proc/meminfo` SwapFree bytes. |
| `node_memory_SwapTotal_bytes` | `/proc/meminfo` SwapTotal bytes. |
| `node_memory_Unevictable_bytes` | `/proc/meminfo` Unevictable bytes. |
| `node_memory_VmallocChunk_bytes` | `/proc/meminfo` VmallocChunk bytes. |
| `node_memory_VmallocTotal_bytes` | `/proc/meminfo` VmallocTotal bytes. |
| `node_memory_VmallocUsed_bytes` | `/proc/meminfo` VmallocUsed bytes. |
| `node_memory_WritebackTmp_bytes` | `/proc/meminfo` WritebackTmp bytes. |
| `node_memory_Writeback_bytes` | `/proc/meminfo` Writeback bytes. |
| `node_memory_Zswap_bytes` | `/proc/meminfo` Zswap bytes. |
| `node_memory_Zswapped_bytes` | `/proc/meminfo` Zswapped bytes. |

{{< /tab >}}
{{< tab "Environment Sensor ">}}

| Name | Description |
|----- | ----------- |
| `nvswitch_platform_environment_fan_cur_speed` | Current fan speed in RPM. |
| `nvswitch_platform_environment_fan_dir` | Fan direction (0: Front2Back, 1: Back2Front). |
| `nvswitch_platform_environment_fan_max` | Fan maximum speed in RPM. |
| `nvswitch_platform_environment_fan_min` | Fan minimum speed in RPM. |
| `nvswitch_platform_environment_fan_state` | Fan status (0: ABSENT, 1: OK, 2: FAILED, 3: BAD). |
| `nvswitch_platform_environment_psu_capacity` | PSU capacity in watts. |
| `nvswitch_platform_environment_psu_current` | PSU current in amperes. |
| `nvswitch_platform_environment_psu_power` | PSU power in watts. |
| `nvswitch_platform_environment_psu_state` | PSU state (0: ABSENT, 1: OK, 2: FAILED, 3: BAD). |
| `nvswitch_platform_environment_psu_voltage` | PSU voltage in volts. |
| `nvswitch_platform_environment_temp_crit` | Critical temperature threshold in centigrade. |
| `nvswitch_platform_environment_temp_current` | Current temperature in centigrade. |
| `nvswitch_platform_environment_temp_max` | Maximum temperature threshold in centigrade. |
| `nvswitch_platform_environment_temp_min` | Minimum temperature threshold in centigrade. |
| `nvswitch_platform_environment_temp_state` | Temperature sensor status (0: ABSENT, 1: OK, 2: FAILED, 3: BAD). |
| `nvswitch_platform_environment_psu_input_voltage` | Input voltage to the PSU.|
| `nvswitch_platform_environment_psu_input_current` | Input current to the PSU.|

{{%notice note%}}
The `psu_*` metrics in this table are the legacy PSU metric family. For the common `power_supply_*` metrics that replace them, refer to the Power Supply tab.
{{%/notice%}}

{{< /tab >}}
{{< tab "Transceivers ">}}

| Metric | Description |
| ---------- | ------- |
| `nvswitch_platform_transceiver_vendor_info` | The transceiver vendor information, such as which port the transceiver plugs into, the date of manufacture, the revision, the name of the manufacturer, the manufacturer part number, the serial number, and the IEEE company ID of the vendor.  |
| `nvswitch_platform_transceiver_info` | General information for the transceiver, such as which port the transceiver plugs into, the cable type, the cable length in meters, the status (plugged-enabled, plugged-disabled, plugged-error, or unplugged), the error status, the identifier, and the Ethernet compliance revision. |
| `nvswitch_platform_transceiver_temperature` |The temperature of the module in Celsius as a 64bit decimal value. |
| `nvswitch_platform_transceiver_temperature_alarm`| The alarm status due to temperature crossing thresholds defined for the module. The value sent for the temperature alarm is a bit mask:<br> Bit 0: high_temp_alarm<br>Bit 1: low_temp_alarm<br>Bit 2: high_temp_warning<br>Bit 3: low_temp_warning  |
| `nvswitch_platform_transceiver_temperature_threshold_info`| Temperature thresholds defined for the module (low or high). |
| `nvswitch_platform_transceiver_voltage` | The internally measured supply voltage for the module in volts (a 64bit decimal value). |
| `nvswitch_platform_transceiver_voltage_alarm` | The alarm status due to Voltage crossing thresholds defined for the module:<br>Bit 0: high_vcc_alarm<br>Bit 1: low_vcc_alarm<br>Bit 2: high_vcc_warning<br>Bit 3: low_vcc_warning |
| `nvswitch_platform_transceiver_voltage_threshold_info` | Voltage thresholds defined for the module. The level is alarm or warning. The threshold is low or high.|
| `nvswitch_platform_transceiver_channel_power` | The transceiver channel power value in dBm units (logarithmic scale) for each channel in both rx and tx directions.|
| `nvswitch_platform_transceiver_channel_power_alarm` | The alarm state for power value compared with the defined thresholds for the module as a bit mask value for each channel and for both rx and tx directions:<br>Bit 0: tx_power_hi_al<br>Bit 1: l tx_power_lo_al<br>Bit 2: tx_power_hi_war<br>Bit 3: l tx_power_lo_war. |
| `nvswitch_platform_transceiver_power_threshold_info` | Threshold information for the power for both rx and tx directions. These threshold values are applicable for all channels. The units are in dBm and represented by a 32bit decimal value. |
| `nvswitch_platform_transceiver_channel_tx_bias_current` | tx bias current measured for the channel in Amps units and represented by a 32bit decimal value. |
| `nvswitch_platform_transceiver_channel_tx_bias_current_alarm` | tx bias current alarm state of tx bias current measure for the channel when compared to the threshold values for the channel defined for the module. This is a bit mask value:<br>Bit 0: tx_bias_hi_al<br>Bit 1: l tx_bias_lo_al<br>Bit 2: tx_bia_hi_war<br>Bit 3: l tx_bias_lo_war |
| `nvswitch_platform_transceiver_channel_tx_bias_current_threshold_info` | tx bias current thresholds defined for the channel in Amps units and represented by a 32bit decimal value. |
| `nvswitch_platform_transceiver_firmware_version`| Firmware version information for the transceiver.|
| `nvswitch_platform_transceiver_ethernet_pmd` | Ethernet PMD information for the transceiver. <b>Note</b>: In Cumulus Linux 5.19 and later, this metric reports the PMD of the transceiver media instead of the host interface:<br>- Optical modules report the advertised media type, such as `ETH_400GBASE_DR4`.<br>- Active optical and active copper cables report `ETH_100G_AOC` or `ETH_100G_ACC` at 100G. Other speeds report `OTHER`.<br>- Passive copper cables report the operating PMD, such as `ETH_100GBASE_CR4`, only while the link is up.<br>For CMIS transceivers (QSFP-DD and OSFP), the reported PMD comes from the first application the module advertises. If the first application is not the full rate of the module, such as a twin-port 800G module that advertises 400GAUI-4, the metric shows the lower rate. If the first application is InfiniBand, an active cable reports its PMD only while the link is up. |
| `nvswitch_platform_transceiver_physical_channel_state` | Per physical channel LOS and CDR LOL state.|
| `nvswitch_platform_transceiver_host_lane_state` | Per host lane LOS and CDR LOL state.|

{{< /tab >}}
{{< tab "CPO and Laser Source" >}}

The switch exports these metrics on a switch with CPO only. Enable them with the `transceiver-info` and `laser-source-info` platform statistic classes, where `transceiver-info` covers the CPO modules and optical engines and `laser-source-info` covers the laser sources; refer to {{</* link url="Open-Telemetry-Export/#platform-statistics" text="Platform Statistics" */>}}.

|  Name | Description |
|------ | ----------- |
| `nvswitch_platform_cpo_info` | *CPO module inventory. Carries `name`, `type`, `description`, and `fw_version` labels. |
| `nvswitch_platform_cpo_status` | *Operational status of the CPO module. Carries a `name` label. |
| `nvswitch_platform_cpo_subcomponent_info` | *The laser source and optical engines that belong to the CPO module. Carries `name`, `subcomponent_type`, and `subcomponent_name` labels. |
| `nvswitch_platform_cpo_channel_laser_source_input_power` | *Power the laser source delivers into the optical engine for a channel. Carries `name` and `channel` labels. |
| `nvswitch_platform_cpo_channel_laser_source_input_power_alarm` | *Alarm status and severity for the laser source input power on a channel. Carries `name` and `channel` labels. |
| `nvswitch_platform_cpo_channel_power` | *Received and transmitted optical power on a channel. Carries `name`, `channel`, and `direction` labels. |
| `nvswitch_platform_cpo_channel_power_alarm` | *Alarm status and severity for the optical power on a channel. Carries `name`, `channel`, and `direction` labels. |
| `nvswitch_platform_cpo_channel_state` | *Loss of received signal and transmit failure state for a channel. Carries `name`, `channel`, and `state` labels. |
| `nvswitch_platform_cpo_channel_fault_opcode` | *Advanced troubleshooting fault opcode for a channel. Carries `name` and `channel` labels. |
| `nvswitch_platform_cpo_host_lane_state` | *Loss of transmitted signal state for a host lane. Carries `name`, `lane`, and `state` labels. |
| `nvswitch_platform_cpo_host_lane_dp_state` | *Data path state of a host lane. Carries `name` and `lane` labels. |
| `nvswitch_platform_oe_info` | *Optical engine inventory. Carries `name`, `type`, `description`, `serial_no`, `firmware_version`, and `cpo_module` labels. |
| `nvswitch_platform_els_info` | *Laser source inventory. Carries `name`, `type`, `description`, `vendor`, `vendor_rev`, `part_no`, `serial_no`, `date_code`, `firmware_version`, `present`, and `cpo_module` labels. |
| `nvswitch_platform_els_status` | *Operational status of the laser source. Carries a `name` label. |
| `nvswitch_platform_els_error_status` | *Error status of the laser source. Carries `name` and `error_status` labels. |
| `nvswitch_platform_els_power_consumption` | *Power the laser source consumes. Carries a `name` label. |
| `nvswitch_platform_els_temperature` | *Laser source temperature, with the average, minimum, and maximum over the interval. Carries a `name` label. |
| `nvswitch_platform_els_temperature_alarm` | *Alarm status and severity for the laser source temperature. Carries a `name` label. |
| `nvswitch_platform_els_temperature_threshold_info` | *Threshold at which the laser source temperature alarm triggers. Carries a `name` label. |
| `nvswitch_platform_els_icc_current` | *ICC current the laser source draws. Carries a `name` label. |

{{< /tab >}}
{{< tab "Platform Information ">}}

| Metric | Description |
| ---------- | ------- |
| `nvswitch_platform_info_last_reboot_time` | Time of last reboot in ns since epoch.|
| `nvswitch_platform_info_last_reboot_reason` | Information about the last reboot reason of a component.|
| `nvswitch_platform_info_firmware_version` | Information about the firmware version of a component.|
| `nvswitch_platform_info_hw_details` | Component hardware details such as the version, model name, part number, serial number, type, and name. (Not emitted for PDBn-HSCm on the Spectrum-6 switch because a hotswap controller has no EEPROM/VPD.) |

{{< /tab >}}
{{< tab "Leakage Sensor">}}

|  Name | Description |
|------ | ----------- |
| `nvswitch_platform_environment_leak_sensor_status` | Leak sensor status. Liquid-cooled NVIDIA switch only.|
| `nvswitch_platform_environment_leakage_status` | Leakage status. Liquid-cooled NVIDIA switch only. |

{{< /tab >}}
{{< tab "Power Supply">}}

|  Name | Description |
|------ | ----------- |
| `nvswitch_platform_environment_power_supply_state` | Operational state of the power component (1 = OK or present, 0 = absent). |
| `nvswitch_platform_environment_power_supply_capacity` | Power supply capacity in Watts. For input-only PDBs this is the hotswap-controller power1_max (max INPUT power the HSC can handle, not a PSU rated OUTPUT capacity).
| `nvswitch_platform_environment_power_supply_input_voltage` | Input-side voltage measured at the hotswap controller. |
| `nvswitch_platform_environment_power_supply_input_current` | Input-side current measured at the hotswap controller. |
| `nvswitch_platform_environment_power_supply_power` | Power-supply power in Watts (normative power metric). For input-only PDBs, this is the input-side power surfaced as the input-power leaf. |
| `nvswitch_platform_environment_power_supply_current` | Output current (PSU output side). Emitted on PSU platforms only; not applicable to input-only PDB/HSC. |
| `nvswitch_platform_environment_power_supply_voltage`| Output voltage (PSU output side). Emitted on PSU platforms only; not applicable to input-only PDB/HSC.|

{{%notice note%}}
On PSU-based platforms, the switch emits the legacy `psu_*` metric family and the common `power_supply_*` family together for a three-release migration window. Cumulus Linux removes the legacy `psu_*` family after that window; make sure to migrate your dashboards and queries to `power_supply_*` during the window. The gNMI/OpenConfig PSU representation is unchanged.
{{%/notice%}}

{{< /tab >}}
{{< /tabs >}}

#### Environment Sensor Example JSON

{{< expand "Example JSON data for nvswitch_platform_environment_psu_state:" >}}

```
{
  "name": "nvswitch_platform_environment_psu_state",
  "description": "PSU state. 0:ABSENT 1:OK 2:FAILED 3:BAD",
  "gauge": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "description",
            "value": {
              "stringValue": "Power Supply Unit 1"
            }
          },
          {
            "key": "name",
            "value": {
              "stringValue": "PSU1"
            }
          }
        ],
        "timeUnixNano": "1729113543218000000",
        "asDouble": 1
      },
      {
        "attributes": [
          {
            "key": "description",
            "value": {
              "stringValue": "Power Supply Unit 2"
            }
          },
          {
            "key": "name",
            "value": {
              "stringValue": "PSU2"
            }
          }
        ],
        "timeUnixNano": "1729113543218000000",
        "asDouble": 3
      }
            "value": {
              "stringValue": "Power Supply Unit 1"
            }
          },
          {
            "key": "name",
            "value": {
              "stringValue": "PSU1"
            }
          }
        ],
        "timeUnixNano": "1729113543218000000",
        "asDouble": 1
      },
      {
        "attributes": [
          {
            "key": "description",
            "value": {
              "stringValue": "Power Supply Unit 2"
            }
          },
          {
            "key": "name",
            "value": {
              "stringValue": "PSU2"
            }
          }
        ],
        "timeUnixNano": "1729113543218000000",
        "asDouble": 3
      }
    ]
  },
  "metadata": [
    {
      "key": "prometheus.type",
      "value": {
        "stringValue": "gauge"
      }
    }
  ]
}
```

{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_platform_environment_temp_crit:" >}}

```
{
  "name": "nvswitch_platform_environment_temp_crit",
  "description": "Critical temperature in Centigrade.",
  "gauge": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "description",
            "value": {
              "stringValue": "Asic Temp Sensor"
            }
          },
          {
            "key": "name",
            "value": {
              "stringValue": "Temp4"
            }
          }
        ],
        "timeUnixNano": "1729113543218000000",
        "asDouble": 120
      },
      {
        "attributes": [
          {
            "key": "description",
            "value": {
              "stringValue": "CPU Core Sensor 0"
            }
          },
          {
            "key": "name",
            "value": {
              "stringValue": "Temp5"
            }
          }
        ],
        "timeUnixNano": "1729113543218000000",
        "asDouble": 100
      },
      {
        "attributes": [
          {
            "key": "description",
            "value": {
              "stringValue": "CPU Core Sensor 1"
            }
          },
          {
            "key": "name",
            "value": {
              "stringValue": "Temp6"
            }
          }
        ],
        "timeUnixNano": "1729113543218000000",
        "asDouble": 100
      },
      {
        "attributes": [
          {
            "key": "description",
            "value": {
              "stringValue": "CPU Core Sensor 2"
            }
          },
          {
            "key": "name",
            "value": {
              "stringValue": "Temp7"
            }
          }
        ],
        "timeUnixNano": "1729113543218000000",
        "asDouble": 100
      },
      {
        "attributes": [
          {
            "key": "description",
            "value": {
              "stringValue": "CPU Core Sensor 3"
            }
          },
          {
            "key": "name",
            "value": {
              "stringValue": "Temp8"
            }
          }
        ],
        "timeUnixNano": "1729113543218000000",
        "asDouble": 100
      },
      {
        "attributes": [
          {
            "key": "description",
            "value": {
              "stringValue": "CPU Core Sensor 4"
            }
          },
          {
            "key": "name",
            "value": {
              "stringValue": "Temp9"
            }
          }
        ],
        "timeUnixNano": "1729113543218000000",
        "asDouble": 100
      },
      {
        "attributes": [
          {
            "key": "description",
            "value": {
              "stringValue": "CPU Core Sensor 5"
            }
          },
          {
            "key": "name",
            "value": {
              "stringValue": "Temp10"
            }
          }
        ],
        "timeUnixNano": "1729113543218000000",
        "asDouble": 100
      },
      {
        "attributes": [
          {
            "key": "description",
            "value": {
              "stringValue": "CPU Package Sensor"
            }
          },
          {
            "key": "name",
            "value": {
              "stringValue": "Temp1"
            }
          }
        ],
        "timeUnixNano": "1729113543218000000",
        "asDouble": 100
      },
      {
        "attributes": [
          {
            "key": "description",
            "value": {
              "stringValue": "Main Board Ambient Sensor"
            }
          },
          {
            "key": "name",
            "value": {
              "stringValue": "Temp3"
            }
          }
        ],
        "timeUnixNano": "1729113543218000000",
        "asDouble": 85
      },
      {
        "attributes": [
          {
            "key": "description",
            "value": {
              "stringValue": "PSU1 Temp Sensor"
            }
          },
          {
            "key": "name",
            "value": {
              "stringValue": "PSU1Temp1"
            }
          }
        ],
        "timeUnixNano": "1729113543218000000",
        "asDouble": 85
      },
      {
        "attributes": [
          {
            "key": "description",
            "value": {
              "stringValue": "PSU2 Temp Sensor"
            }
          },
          {
            "key": "name",
            "value": {
              "stringValue": "PSU2Temp1"
            }
          }
        ],
        "timeUnixNano": "1729113543218000000",
        "asDouble": 0
      },
      {
        "attributes": [
          {
            "key": "description",
            "value": {
              "stringValue": "Port Ambient Sensor"
            }
          },
          {
            "key": "name",
            "value": {
              "stringValue": "Temp2"
            }
          }
        ],
        "timeUnixNano": "1729113543218000000",
        "asDouble": 85
      }
    ]
  },
  "metadata": [
    {
      "key": "prometheus.type",
      "value": {
        "stringValue": "gauge"
      }
    }
  ]
}
```

{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_platform_environment_temp_current:" >}}

```
{
  "name": "nvswitch_platform_environment_temp_current",
      },
      {
        "attributes": [
          {
            "key": "description",
            "value": {
              "stringValue": "Port Ambient Sensor"
            }
          },
          {
            "key": "name",
            "value": {
              "stringValue": "Temp2"
            }
          }
        ],
        "timeUnixNano": "1729113543218000000",
        "asDouble": 85
      }
    ]
  },
  "metadata": [
    {
      "key": "prometheus.type",
      "value": {
        "stringValue": "gauge"
      }
    }
  ]
}
```

{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_platform_environment_temp_current:" >}}

```
{
  "name": "nvswitch_platform_environment_temp_current",
  "description": "Current temperature in Centigrade.",
  "gauge": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "description",
            "value": {
              "stringValue": "Asic Temp Sensor"
            }
          },
          {
            "key": "name",
            "value": {
              "stringValue": "Temp4"
            }
          }
        ],
        "timeUnixNano": "1729113543218000000",
        "asDouble": 50
      },
      {
        "attributes": [
          {
            "key": "description",
            "value": {
              "stringValue": "CPU Core Sensor 0"
            }
          },
          {
            "key": "name",
            "value": {
              "stringValue": "Temp5"
            }
          }
        ],
        "timeUnixNano": "1729113543218000000",
        "asDouble": 52
      },
      {
        "attributes": [
          {
            "key": "description",
            "value": {
              "stringValue": "CPU Core Sensor 1"
            }
          },
          {
            "key": "name",
            "value": {
              "stringValue": "Temp6"
            }
          }
        ],
        "timeUnixNano": "1729113543218000000",
        "asDouble": 69
      },
      {
        "attributes": [
          {
            "key": "description",
            "value": {
              "stringValue": "CPU Core Sensor 2"
            }
          },
          {
            "key": "name",
            "value": {
              "stringValue": "Temp7"
            }
          }
        ],
        "timeUnixNano": "1729113543218000000",
        "asDouble": 55
      },
      {
        "attributes": [
          {
            "key": "description",
            "value": {
              "stringValue": "CPU Core Sensor 3"
            }
          },
          {
            "key": "name",
            "value": {
              "stringValue": "Temp8"
            }
          }
        ],
        "timeUnixNano": "1729113543218000000",
        "asDouble": 54
      },
      {
        "attributes": [
          {
            "key": "description",
            "value": {
              "stringValue": "CPU Core Sensor 4"
            }
          },
          {
            "key": "name",
            "value": {
              "stringValue": "Temp9"
            }
          }
        ],
        "timeUnixNano": "1729113543218000000",
        "asDouble": 52
      },
      {
        "attributes": [
          {
            "key": "description",
            "value": {
              "stringValue": "CPU Core Sensor 5"
            }
          },
          {
            "key": "name",
            "value": {
              "stringValue": "Temp10"
            }
          }
        ],
        "timeUnixNano": "1729113543218000000",
        "asDouble": 52
      },
      {
        "attributes": [
          {
            "key": "description",
            "value": {
              "stringValue": "CPU Package Sensor"
            }
          },
          {
            "key": "name",
            "value": {
              "stringValue": "Temp1"
            }
          }
        ],
        "timeUnixNano": "1729113543218000000",
        "asDouble": 69
      },
      {
        "attributes": [
          {
            "key": "description",
            "value": {
              "stringValue": "Main Board Ambient Sensor"
            }
          },
          {
            "key": "name",
            "value": {
              "stringValue": "Temp3"
            }
          }
        ],
        "timeUnixNano": "1729113543218000000",
        "asDouble": 24.687
      },
      {
        "attributes": [
          {
            "key": "description",
            "value": {
              "stringValue": "PSU1 Temp Sensor"
            }
          },
          {
            "key": "name",
            "value": {
              "stringValue": "PSU1Temp1"
            }
          }
        ],
        "timeUnixNano": "1729113543218000000",
        "asDouble": 24.531
      },
      {
        "attributes": [
          {
            "key": "description",
            "value": {
              "stringValue": "PSU2 Temp Sensor"
            }
          },
          {
            "key": "name",
            "value": {
              "stringValue": "PSU2Temp1"
            }
          }
        ],
        "timeUnixNano": "1729113543218000000",
        "asDouble": 0
      },
      {
        "attributes": [
          {
            "key": "description",
            "value": {
              "stringValue": "Port Ambient Sensor"
            }
          },
          {
            "key": "name",
            "value": {
              "stringValue": "Temp2"
            }
          }
        ],
        "timeUnixNano": "1729113543218000000",
        "asDouble": 22.312
      }
    ]
  },
  "metadata": [
    {
      "key": "prometheus.type",
      "value": {
        "stringValue": "gauge"
      }
    }
  ]
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_platform_environment_psu_input_voltage:" >}}
```
{
      "name": "nvswitch_platform_environment_psu_input_voltage",
      "description": "PSU input voltage in Volts.",
      "gauge": {
        "dataPoints": [
          {
            "attributes": [
              {
                "key": "description",
                "value": {
                  "stringValue": "Power Supply Unit 1"
                }
              },
              {
                "key": "name",
                "value": {
                  "stringValue": "PSU1"
                }
              }
            ],
            "timeUnixNano": "1753901249206000000",
            "asDouble": 239.5
          },
          {
            "attributes": [
              {
                "key": "description",
                "value": {
                  "stringValue": "Power Supply Unit 2"
                }
              },
              {
                "key": "name",
                "value": {
                  "stringValue": "PSU2"
                }
              }
            ],
            "timeUnixNano": "1753901249206000000",
            "asDouble": 240
          }
        ]
      },
      "metadata": [
        {
          "key": "prometheus.type",
          "value": {
            "stringValue": "gauge"
          }
        }
      ]
    },
...
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_platform_environment_psu_input_current:" >}}
```
{
      "name": "nvswitch_platform_environment_psu_input_current",
      "description": "PSU input current in Amperes.",
      "gauge": {
        "dataPoints": [
          {
            "attributes": [
              {
                "key": "description",
                "value": {
                  "stringValue": "Power Supply Unit 1"
                }
              },
              {
                "key": "name",
                "value": {
                  "stringValue": "PSU1"
                }
              }
            ],
            "timeUnixNano": "1753901249206000000",
            "asDouble": 10
          },
          {
            "attributes": [
              {
                "key": "description",
                "value": {
                  "stringValue": "Power Supply Unit 2"
                }
              },
              {
                "key": "name",
                "value": {
                  "stringValue": "PSU2"
                }
              }
            ],
            "timeUnixNano": "1753901249206000000",
            "asDouble": 11.75
          }
        ]
      },
      "metadata": [
        {
          "key": "prometheus.type",
          "value": {
            "stringValue": "gauge"
          }
        }
      ]
    },
```
{{< /expand >}}

#### Transceiver Example JSON

{{< expand "Example JSON data for nvswitch_platform_transceiver_info:" >}}
```
{
      "name": "nvswitch_platform_transceiver_info",
      "description": "NVIDIA Ethernet Switch Transceiver Information",
      "gauge": {
        "dataPoints": [
          {
            "attributes": [
              {
                "key": "cable_length",
                "value": {
                  "stringValue": "2.0m"
                }
              },
              {
                "key": "cable_type",
                "value": {
                  "stringValue": "Passive copper cable"
                }
              },
              {
                "key": "error_status",
                "value": {
                  "stringValue": "N/A"
                }
              },
              {
                "key": "identifier",
                "value": {
                  "stringValue": "OSFP"
                }
              },
              {
                "key": "name",
                "value": {
                  "stringValue": "transceiver36"
                }
              },
              {
                "key": "port",
                "value": {
                  "stringValue": "36"
                }
              },
              {
                "key": "revision_compliance",
                "value": {
                  "stringValue": "Rev 5.0"
                }
              },
              {
                "key": "status",
                "value": {
                  "stringValue": "plugged, enabled"
                }
              }
            ],
            "timeUnixNano": "1753399762615000000",
            "asDouble": 1
          }
        ]
      },
      "metadata": [
        {
          "key": "prometheus.type",
          "value": {
            "stringValue": "gauge"
          }
        }
      ]
    },
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_platform_transceiver_voltage:" >}}
```
    {
      "name": "nvswitch_platform_transceiver_voltage",
      "description": "NVIDIA Ethernet Switch Transceiver Voltage in V",
      "gauge": {
        "dataPoints": [
          {
            "attributes": [
              {
                "key": "name",
                "value": {
                  "stringValue": "transceiver33"
                }
              },
              {
                "key": "port",
                "value": {
                  "stringValue": "33"
                }
              }
            ],
            "timeUnixNano": "1753399700615000000",
            "asDouble": 3.2324
          }
        ]
      },
      "metadata": [
        {
          "key": "prometheus.type",
          "value": {
            "stringValue": "gauge"
          }
        }
      ]
    },
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_platform_transceiver_firmware_version:" >}}
```
    {
      "name": "nvswitch_platform_transceiver_firmware_version",
      "description": "NVIDIA Ethernet Switch Transceiver Firmware Version",
      "gauge": {
        "dataPoints": [
          {
            "attributes": [
              {
                "key": "fw_version",
                "value": {
                  "stringValue": "47.171.10"
                }
              },
              {
                "key": "name",
                "value": {
                  "stringValue": "transceiver33"
                }
              },
              {
                "key": "port",
                "value": {
                  "stringValue": "33"
                }
              }
            ],
            "timeUnixNano": "1753399700615000000",
            "asDouble": 1
          }
        ]
      },
      "metadata": [
        {
          "key": "prometheus.type",
          "value": {
            "stringValue": "gauge"
          }
        }
      ]
    },
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_platform_transceiver_ethernet_pmd:" >}}
```
    {
      "name": "nvswitch_platform_transceiver_ethernet_pmd",
      "description": "NVIDIA Ethernet Switch Transceiver Ethernet PMD Type",
      "gauge": {
        "dataPoints": [
          {
            "attributes": [
              {
                "key": "name",
                "value": {
                  "stringValue": "transceiver9"
                }
              },
              {
                "key": "pmd_type",
                "value": {
                  "stringValue": "400G_AUI4_CR4"
                }
              },
              {
                "key": "port",
                "value": {
                  "stringValue": "9"
                }
              }
            ],
            "timeUnixNano": "1753399700615000000",
            "asDouble": 1
          }
        ]
      },
      "metadata": [
        {
          "key": "prometheus.type",
          "value": {
            "stringValue": "gauge"
          }
        }
      ]
    },
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_platform_transceiver_physical_channel_state:" >}}
```
    {
      "name": "nvswitch_platform_transceiver_physical_channel_state",
      "description": "NVIDIA Ethernet Switch Transceiver Physical Channel State (rx-los, rx-cdr-lol)",
      "gauge": {
        "dataPoints": [
          {
            "attributes": [
              {
                "key": "channel",
                "value": {
                  "stringValue": "1"
                }
              },
              {
                "key": "name",
                "value": {
                  "stringValue": "transceiver33"
                }
              },
              {
                "key": "port",
                "value": {
                  "stringValue": "33"
                }
              },
              {
                "key": "state",
                "value": {
                  "stringValue": "rx-cdr-lol"
                }
              }
            ],
            "timeUnixNano": "1753399700615000000",
            "asDouble": 0
          }
        ]
      },
      "metadata": [
    {
      "key": "prometheus.type",
      "value": {
        "stringValue": "gauge"
      }
        }
      ]
    },
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_platform_transceiver_host_lane_state:" >}}
```
    {
      "name": "nvswitch_platform_transceiver_host_lane_state",
      "description": "NVIDIA Ethernet Switch Transceiver Host Lane State (tx-los, tx-cdr-lol)",
      "gauge": {
        "dataPoints": [
          {
            "attributes": [
              {
                "key": "lane",
                "value": {
                  "stringValue": "1"
                }
              },
              {
                "key": "name",
                "value": {
                  "stringValue": "transceiver33"
                }
              },
              {
                "key": "port",
                "value": {
                  "stringValue": "33"
                }
              },
              {
                "key": "state",
                "value": {
                  "stringValue": "tx-cdr-lol"
                }
              }
            ],
            "timeUnixNano": "1753399700615000000",
            "asDouble": 0
          }
        ]
      },
      "metadata": [
        {
          "key": "prometheus.type",
          "value": {
            "stringValue": "gauge"
          }
        }
      ]
    }
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_platform_transceiver_vendor_info:" >}}
```
{
    "name": "nvswitch_platform_transceiver_vendor_info",
    "description": "NVIDIA Ethernet Switch Transceiver Vendor Information",
    "gauge": {
      "dataPoints": [
        {
          "attributes": [
            {
              "key": "date_code",
              "value": {
                "stringValue": "220705"
              }
            },
            {
              "key": "name",
              "value": {
                "stringValue": "transceiver1"
              }
            },
            {
              "key": "name_name",
              "value": {
                "stringValue": "NVIDIA"
              }
            },
            {
              "key": "oui",
              "value": {
                "stringValue": "48:B0:2D"
              }
            },
            {
              "key": "part_no",
              "value": {
                "stringValue": "MCP4Y10-N001"
              }
            },
            {
              "key": "port",
              "value": {
                "stringValue": "1"
              }
            },
            {
              "key": "rev",
              "value": {
                "stringValue": "A3"
              }
            },
            {
              "key": "serial_no",
              "value": {
                "stringValue": "MT2230VS00663"
              }
            }
          ],
          "timeUnixNano": "1745875376987000000",
          "asDouble": 1
        }
      ]
    }
  }
```
{{< /expand >}}

### Routing Metrics Format

When you enable layer 3 routing metrics telemetry, the switch exports the following statistics:

| Name | Description |
|----- | ----------- |
| `nvrouting_bgp_peer_state` |  BGP peer state: `Established`, `Idle`, `Connect`, `Active`, `OpenSent`.  |
| `nvrouting_bgp_peer_fsm_established_transitions` | Number of BGP peer state transitions to the `Established` state for the peer session.|
| `nvrouting_bgp_peer_rib_adj_in_installed` | Tracks the number of prefixes received from the neighbor, installed in the RIB and actively used for forwarding.  |
| `nvrouting_bgp_peer_rib_adj_out_advertised` | Tracks the number of prefixes advertised to the neighbor after applying any policies. |
| `nvrouting_bgp_peer_total_msgs_sent` | Number of BGP messages sent to the neighbor. |
| `nvrouting_bgp_peer_total_msgs_recvd` | Number of BGP messages received from the neighbor.|
| `nvrouting_bgp_peer_rib_adj_in` | Number of IPv4, IPv6, and EVPN prefixes received from the peer after applying any policies. This count is the number of prefixes present in the post-policy Adj-RIB-In for the peer. |
| `nvrouting_bgp_peer_socket_in_queue` | Number of messages queued to be received from the BGP neighbor.|
| `nvrouting_bgp_peer_socket_out_queue` | Number of messages queued to be sent to the BGP neighbor.|
| `nvrouting_bgp_peer_rx_updates` | Number of BGP messages received from the neighbor.|
| `nvrouting_bgp_peer_tx_updates` | Number of BGP messages sent to the neighbor. |
| `nvrouting_bgp_peer_info` | BGP peer information.|
| `nvrouting_bgp_peer_last_established` | Last established time of the BGP peer.|
| `nvrouting_bgp_peer_as` | Autonomous system number of the BGP peer.|
| `nvrouting_bgp_peer_local_as` | Local autonomous system number.|
 |`nvrouting_bgp_peer_graceful_shutdown` | Graceful shutdown information for a peer. |
| `nvrouting_rib_count` | Number of IPv4 and IPv6 routes in the IP routing table for each route source. |
| `nvrouting_rib_count_connected` | Number of IPv4 connected routes in the IP routing table. |
| `nvrouting_rib_count_bgp` | Number of IPv4 BGP routes in the IP routing table. |
| `nvrouting_rib_count_kernel` | Number of IPv4 kernel routes in the IP routing table.|
| `nvrouting_rib_count_static` | Number of IPv4 static routes in the IP routing table. |
| `nvrouting_rib_count_pbr` | Number of IPv4 PBR routes in the IP routing table. |
| `nvrouting_rib_count_ospf` | Number of IPv4 OSPF routes in the IP routing table. |
| `nvrouting_rib_count_connected_ipv6` | Number of IPv6 connected routes in the IP routing table. |
| `nvrouting_rib_count_bgp_ipv6` | Number of IPv6 BGP routes in the IP routing table. |
| `nvrouting_rib_count_kernel_ipv6` | Number of IPv6 kernel routes in the IP routing table. |
| `nvrouting_rib_count_static_ipv6` | Number of IPv6 static routes in the IP routing table. |
| `nvrouting_rib_count_pbr_ipv6` | Number of IPv6 PBR routes in the IP routing table. |
| `nvrouting_rib_count_ospf_ipv6` | Number of IPv6 OSPF routes in the IP routing table. |
| `nvrouting_rib_nhg_count` | Number of next hop groups in the routing table. |
| `nvrouting_bgp_unreach_prefix_count*` | Number of prefixes in the BGP unreachability table. |
| `nvrouting_lldp_exception_count` | Number of unreachable prefixes the switch holds to export to LLDP, excluding the default route exception. |
| `nvrouting_lldp_default_exception_active_count` | Whether the default route exception is active. |
| `nvrouting_lldp_exception_add_total` | Number of unreachable prefixes sent to LLDP since the routing service started, including resynchronization replays. |
| `nvrouting_lldp_exception_remove_total` | Number of unreachable prefix withdrawals sent to LLDP since the routing service started. |
| `nvrouting_lldp_default_exception_add_total` | Number of default route exceptions sent to LLDP since the routing service started, counted separately for each VRF and address family. |
| `nvrouting_lldp_default_exception_remove_total` | Number of default route exception withdrawals sent to LLDP since the routing service started. |
| `nvrouting_lldp_export_channel_connected` | Whether the LLDP export channel is up. |
| `nvrouting_lldp_export_channel_errors_total` | Number of unreachable prefix updates that failed to reach LLDP since the routing service started. |

{{%notice note%}}
- The unreachability and LLDP exception metrics carry a `vrf` label. The metrics that report a value for each address family also carry an `afi` label that identifies whether the value is for IPv4 or IPv6.
- The LLDP exception metrics only report a value in disjoined plane deployments, where the switch signals link failures to NICs with LLDP. In a merged plane deployment, BGP conditional disaggregation handles a link failure instead, the switch generates no LLDP exception, and these metrics stay at zero.
{{%/notice%}}

For information about the unreachability and LLDP exception metrics, refer to {{<link url="Optional-BGP-Configuration/#bgp-lldp-unreachability-in-disjoined-planes" text="BGP-LLDP Unreachability in Disjoined Planes">}}.

<!-- vale off -->
{{< expand "Example JSON data for nvrouting_bgp_peer_state:" >}}
```
{
  "name": "nvrouting_bgp_peer_state",
  "description": "Tracks BGP peer state information (Established:1,Idle:2,Connect:3, Active:4, Opensent:5 )",
  "gauge" {
  "data_points" [
    "start_time_unix_nano": "1738017981273381011",
    "time_unix_nano": "1738017981275774678",
    "as_int": "1"
    "attributes" [
      "key": "peer-id",
      "value" {
        "string_value": "swp17.100"
      }
    ]
    "attributes" [
      "key": "state",
      "value" {
        "string_value": "Established"
      }
    ]
    "attributes" [
      "key": "vrf",
      "value" {
        "string_value": "default"
      }
    ]
  }
  "data_points" {
    "start_time_unix_nano": "1738017981273381011",
    "time_unix_nano": "1738017981275774678",
    "as_int": "1"
    "attributes" [
      "key": "peer-id",
      "value" {
        "string_value": "swp17.101"
      }
    ]
    "attributes" [
      "key": "state",
      "value" {
        "string_value": "Established"
      }
    ]
    "attributes" [
      "key": "vrf",
      "value" {
        "string_value": "default"
      }
    ]
  }
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvrouting_rib_count_bgp_ipv6:" >}}

```
{
  "name": "nvrouting_rib_count_bgp_ipv6",
  "description": "Total Number of ipv6 BGP routes in Zebra",
  "gauge" {
    "data_points" {
      "start_time_unix_nano": "1738016804524747485",
      "time_unix_nano": "1738016804529163046",
      "as_int": "2062"
      "attributes" {
        "key": "vrf",
        "value" {
          "string_value": "vrf2"
        }
      }
    }
    "data_points" {
      "start_time_unix_nano": "1738016804524747485",
      "time_unix_nano": "1738016804529163046",
      "as_int": "2062"
      "attributes" {
        "key": "vrf",
        "value" {
          "string_value": "vrf6"
        }
      }
    }
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvrouting_bgp_peer_fsm_established_transitions:" >}}

```
{
    "name": "nvrouting_bgp_peer_fsm_established_transitions",
    "description": "Tracks BGP peer state transitions to the Established state",
    "gauge": {
      "dataPoints": [
        {
          "attributes": [
            {
              "key": "peer-id",
              "value": {
                "stringValue": "2.1.1.1"
              }
            },
            {
              "key": "state",
              "value": {
                "stringValue": "Established"
              }
            },
            {
              "key": "vrf",
              "value": {
                "stringValue": "default"
              }
            }
          ],
          "startTimeUnixNano": "1745875680082453094",
          "timeUnixNano": "1745875680086100106",
          "asInt": "1"
        }
      ]
    }
  }
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvrouting_bgp_peer_rib_adj_in_installed:" >}}
```
{
"name": "nvrouting_bgp_peer_rib_adj_in_installed",
"description": "Tracks received prefixes installed post policy",
"gauge": {
    "dataPoints": [
    {
        "attributes": [
            {
            "key": "afi",
            "value": {
                "stringValue": "IPv6"
            }
            },
            {
            "key": "afi-safi-name",
            "value": {
                "stringValue": "IPV6_UNICAST"
            }
            },
            {
            "key": "peer-id",
            "value": {
                "stringValue": "20.2.0.1"
            }
            },
            {
            "key": "safi",
            "value": {
                "stringValue": "unicast"
            }
            },
            {
            "key": "vrf",
            "value": {
                "stringValue": "default"
            }
            }
        ],
        "startTimeUnixNano": "1745875260035122804",
        "timeUnixNano": "1745875260038241158",
        "asInt": "6"
        },
        {
        "attributes": [
            {
            "key": "afi",
            "value": {
                "stringValue": "l2vpn"
            }
            },
            {
            "key": "afi-safi-name",
            "value": {
                "stringValue": "L2VPN_EVPN"
            }
            },
            {
            "key": "peer-id",
            "value": {
                "stringValue": "20.2.0.1"
            }
            },
            {
            "key": "safi",
            "value": {
                "stringValue": "evpn"
            }
            },
            {
            "key": "vrf",
            "value": {
                "stringValue": "default"
            }
            }
        ],
        "startTimeUnixNano": "1745875260035122804",
        "timeUnixNano": "1745875260038241158",
        "asInt": "0"
        }
    ]
  }
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvrouting_bgp_peer_rib_adj_in:" >}}
```
{
"name": "nvrouting_bgp_peer_rib_adj_in",
"description": "Tracks received prefixes post policy",
"gauge": {
    "dataPoints": [
    {
        "attributes": [
        {
            "key": "afi",
            "value": {
            "stringValue": "IPv4"
            }
        },
        {
            "key": "afi-safi-name",
            "value": {
            "stringValue": "IPV4_UNICAST"
            }
        },
        {
            "key": "peer-id",
            "value": {
            "stringValue": "20.1.0.1"
            }
        },
        {
            "key": "safi",
            "value": {
            "stringValue": "unicast"
            }
        },
        {
            "key": "vrf",
            "value": {
            "stringValue": "default"
            }
        }
        ],
        "startTimeUnixNano": "1745875680082504240",
        "timeUnixNano": "1745875680086131030",
        "asInt": "9"
    },
    {
        "attributes": [
        {
            "key": "afi",
            "value": {
            "stringValue": "IPv6"
            }
        },
        {
            "key": "afi-safi-name",
            "value": {
            "stringValue": "IPV6_UNICAST"
            }
        },
        {
            "key": "peer-id",
            "value": {
            "stringValue": "20.1.0.1"
            }
        },
        {
            "key": "safi",
            "value": {
            "stringValue": "unicast"
            }
        },
        {
            "key": "vrf",
            "value": {
            "stringValue": "default"
            }
        }
        ],
        "startTimeUnixNano": "1745875680082504240",
        "timeUnixNano": "1745875680086131030",
        "asInt": "9"
    }
    ]
}
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvrouting_bgp_peer_rib_adj_out_advertised:" >}}
```
{
"name": "nvrouting_bgp_peer_rib_adj_out_advertised",
"description": "Tracks route count advertised per BGP peer with afi and safi as attributes",
"gauge": {
    "dataPoints": [
    {
        "attributes": [
        {
            "key": "afi",
            "value": {
            "stringValue": "IPv4"
            }
        },
        {
            "key": "afi-safi-name",
            "value": {
            "stringValue": "IPV4_UNICAST"
            }
        },
        {
            "key": "peer-id",
            "value": {
            "stringValue": "20.2.0.1"
            }
        },
        {
            "key": "safi",
            "value": {
            "stringValue": "unicast"
            }
        },
        {
            "key": "vrf",
            "value": {
            "stringValue": "default"
            }
        }
        ],
        "startTimeUnixNano": "1745875680082526528",
        "timeUnixNano": "1745875680086148380",
        "asInt": "9"
    },
    {
        "attributes": [
        {
            "key": "afi",
            "value": {
            "stringValue": "l2vpn"
            }
        },
        {
            "key": "afi-safi-name",
            "value": {
            "stringValue": "L2VPN_EVPN"
            }
        },
        {
            "key": "peer-id",
            "value": {
            "stringValue": "2.1.1.2"
            }
        },
        {
            "key": "safi",
            "value": {
            "stringValue": "evpn"
            }
        },
        {
            "key": "vrf",
            "value": {
            "stringValue": "default"
            }
        }
        ],
        "startTimeUnixNano": "1745875680082526528",
        "timeUnixNano": "1745875680086148380",
        "asInt": "21610"
    }
    ]
}
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvrouting_bgp_peer_rx_updates:" >}}
```
{
"name": "nvrouting_bgp_peer_rx_updates",
"description": "Tracks total number of BGP received packets",
"gauge": {
    "dataPoints": [
    {
        "attributes": [
        {
            "key": "peer-id",
            "value": {
            "stringValue": "2.1.1.1"
            }
        },
        {
            "key": "state",
            "value": {
            "stringValue": "Established"
            }
        },
        {
            "key": "vrf",
            "value": {
            "stringValue": "default"
            }
        }
        ],
        "startTimeUnixNano": "1745875680082484874",
        "timeUnixNano": "1745875680086118678",
        "asInt": "16702"
     }
    ]
  }
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvrouting_bgp_peer_socket_in_queue:" >}}
```
{
"name": "nvrouting_bgp_peer_socket_in_queue",
"description": "Tracks total number of BGP messages enqueued into InQ buffer",
"gauge": {
    "dataPoints": [
        {
            "attributes": [
            {
                "key": "peer-id",
                "value": {
                "stringValue": "20.0.0.1"
                }
            },
            {
                "key": "state",
                "value": {
                "stringValue": "Established"
                }
            },
            {
                "key": "vrf",
                "value": {
                "stringValue": "default"
                }
            }
            ],
            "startTimeUnixNano": "1745875680082467806",
            "timeUnixNano": "1745875680086105359",
            "asInt": "0"
        }
        ]
    }
    }
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvrouting_bgp_peer_socket_out_queue:" >}}
```
{
"name": "nvrouting_bgp_peer_socket_out_queue",
"description": "Tracks total number of BGP messages enqueued into OutQ buffer",
"gauge": {
    "dataPoints": [
    {
        "attributes": [
        {
            "key": "peer-id",
            "value": {
            "stringValue": "2.1.1.1"
            }
        },
        {
            "key": "state",
            "value": {
            "stringValue": "Established"
            }
        },
        {
            "key": "vrf",
            "value": {
            "stringValue": "default"
            }
        }
        ],
        "startTimeUnixNano": "1745875680082473745",
        "timeUnixNano": "1745875680086109500",
        "asInt": "0"
    }
    ]
}
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvrouting_bgp_peer_state:" >}}
```
{
"name": "nvrouting_bgp_peer_state",
"description": "Tracks BGP peer state information (Established:1,Idle:2,Connect:3, Active:4, Opensent:5 )",
"gauge": {
    "dataPoints": [
    {
        "attributes": [
        {
            "key": "peer-id",
            "value": {
            "stringValue": "20.0.0.1"
            }
        },
        {
            "key": "state",
            "value": {
            "stringValue": "Established"
            }
        },
        {
            "key": "vrf",
            "value": {
            "stringValue": "default"
            }
        }
        ],
        "startTimeUnixNano": "1745875680082426701",
        "timeUnixNano": "1745875680086082560",
        "asInt": "1"
    }
    ]
}
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvrouting_bgp_peer_total_msgs_recvd:" >}}
```
{
"name": "nvrouting_bgp_peer_total_msgs_recvd",
"description": "Tracks the total number of BGP messages received per BGP peer",
"gauge": {
    "dataPoints": [
    {
        "attributes": [
        {
            "key": "peer-id",
            "value": {
            "stringValue": "2.1.1.2"
            }
        },
        {
            "key": "vrf",
            "value": {
            "stringValue": "default"
            }
        }
        ],
        "startTimeUnixNano": "1745875680082495292",
        "timeUnixNano": "1745875680086126857",
        "asInt": "17160"
    }
    ]
}
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvrouting_bgp_peer_total_msgs_sent:" >}}
```
{
"name": "nvrouting_bgp_peer_total_msgs_sent",
"description": "Tracks the total number of BGP messages sent per BGP peer",
"gauge": {
    "dataPoints": [
    {
        "attributes": [
        {
            "key": "peer-id",
            "value": {
            "stringValue": "20.1.0.1"
            }
        },
        {
            "key": "vrf",
            "value": {
            "stringValue": "default"
            }
        }
        ],
        "startTimeUnixNano": "1745875680082489967",
        "timeUnixNano": "1745875680086122997",
        "asInt": "26388"
    }
    ]
}
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvrouting_bgp_peer_tx_updates:" >}}
```
{
"name": "nvrouting_bgp_peer_tx_updates",
"description": "Tracks total number of BGP sent packets",
"gauge": {
    "dataPoints": [
    {
        "attributes": [
        {
            "key": "peer-id",
            "value": {
            "stringValue": "2.1.1.1"
            }
        },
        {
            "key": "state",
            "value": {
            "stringValue": "Established"
            }
        },
        {
            "key": "vrf",
            "value": {
            "stringValue": "default"
            }
        }
        ],
        "startTimeUnixNano": "1745875680082478563",
        "timeUnixNano": "1745875680086114010",
        "asInt": "26220"
    }
    ]
}
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvrouting_rib_count:" >}}
```
{
"name": "nvrouting_rib_count",
"description": "Tracks RIB counts with attributes for BGP, connected, PBR, and AF",
"gauge": {
    "dataPoints": [
    {
        "attributes": [
            {
            "key": "AF",
            "value": {
                "stringValue": "ipv6"
            }
            },
            {
            "key": "type",
            "value": {
                "stringValue": "total"
            }
            },
            {
            "key": "vrf",
            "value": {
                "stringValue": "vrf5"
            }
            }
        ],
        "startTimeUnixNano": "1745875680327436353",
        "timeUnixNano": "1745875680344618037",
        "asInt": "806"
        },
        {
        "attributes": [
            {
            "key": "AF",
            "value": {
                "stringValue": "ipv4"
            }
            },
            {
            "key": "type",
            "value": {
                "stringValue": "kernel"
            }
            },
            {
            "key": "vrf",
            "value": {
                "stringValue": "vrf7"
            }
            }
        ],
        "startTimeUnixNano": "1745875680327436353",
        "timeUnixNano": "1745875680344618037",
        "asInt": "1"
        },
        {
        "attributes": [
            {
            "key": "AF",
            "value": {
                "stringValue": "ipv6"
            }
            },
            {
            "key": "type",
            "value": {
                "stringValue": "bgp"
            }
            },
            {
            "key": "vrf",
            "value": {
                "stringValue": "vrf3"
            }
            }
        ],
        "startTimeUnixNano": "1745875680327436353",
        "timeUnixNano": "1745875680344618037",
        "asInt": "603"
        },
        {
        "attributes": [
            {
            "key": "AF",
            "value": {
                "stringValue": "ipv4"
            }
            },
            {
            "key": "type",
            "value": {
                "stringValue": "connected"
            }
            },
            {
            "key": "vrf",
            "value": {
                "stringValue": "vrf33"
            }
            }
        ],
        "startTimeUnixNano": "1745875680327436353",
        "timeUnixNano": "1745875680344618037",
        "asInt": "1"
        }
    ]
}
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvrouting_rib_nhg_count:" >}}
```
{
"name": "nvrouting_rib_nhg_count",
"description": "Tracks next-hop group counts globally",
"gauge": {
    "dataPoints": [
    {
        "startTimeUnixNano": "1745875680327449169",
        "timeUnixNano": "1745875680345545247",
        "asInt": "1725"
    }
    ]
}
}
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvrouting_bgp_peer_last_established:" >}}
```
{
      "name": "nvrouting_bgp_peer_last_established",
      "description": "Tracks the last established time of the bgp peer",
      "gauge": {
        "dataPoints": [
          {
            "attributes": [
              {
                "key": "peer-id",
                "value": {
                  "stringValue": "2.1.1.1"
                }
              },
              {
                "key": "vrf",
                "value": {
                  "stringValue": "default"
                }
              }
            ],
            "startTimeUnixNano": "1753901204066649250",
            "timeUnixNano": "1753901204069100927",
            "asInt": "1753901145"
          },
          {
            "attributes": [
              {
                "key": "peer-id",
                "value": {
                  "stringValue": "2.1.1.2"
                }
              },
              {
                "key": "vrf",
                "value": {
                  "stringValue": "default"
                }
              }
            ],
            "startTimeUnixNano": "1753901204066649250",
            "timeUnixNano": "1753901204069100927",
            "asInt": "1753901145"
          },
          {
            "attributes": [
              {
                "key": "peer-id",
                "value": {
                  "stringValue": "20.0.0.1"
                }
              },
              {
                "key": "vrf",
                "value": {
                  "stringValue": "default"
                }
              }
            ],
            "startTimeUnixNano": "1753901204066649250",
            "timeUnixNano": "1753901204069100927",
            "asInt": "1753901144"
          },
          {
            "attributes": [
              {
                "key": "peer-id",
                "value": {
                  "stringValue": "20.1.0.1"
                }
              },
              {
                "key": "vrf",
                "value": {
                  "stringValue": "default"
                }
              }
            ],
            "startTimeUnixNano": "1753901204066649250",
            "timeUnixNano": "1753901204069100927",
            "asInt": "1753901144"
          },
          {
            "attributes": [
              {
                "key": "peer-id",
                "value": {
                  "stringValue": "20.2.0.1"
                }
              },
              {
                "key": "vrf",
                "value": {
                  "stringValue": "default"
                }
              }
            ],
            "startTimeUnixNano": "1753901204066649250",
            "timeUnixNano": "1753901204069100927",
            "asInt": "1753901144"
          }
        ]
      }
    },
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvrouting_bgp_peer_info:" >}}
```
    {
      "name": "nvrouting_bgp_peer_info",
      "description": "Tracks the peer information of the bgp peer",
      "gauge": {
        "dataPoints": [
          {
            "attributes": [
              {
                "key": "description",
                "value": {
                  "stringValue": "ebgp_mulithop_neighbor_2.1.1.1"
                }
              },
              {
                "key": "last-notification-error-code-received",
                "value": {
                  "stringValue": ""
                }
              },
              {
                "key": "last-notification-error-code-sent",
                "value": {
                  "stringValue": ""
                }
              },
              {
                "key": "peer-address",
                "value": {
                  "stringValue": "2.1.1.1"
                }
              },
              {
                "key": "peer-group",
                "value": {
                  "stringValue": "ebgp_mulithop"
                }
              },
              {
                "key": "peer-id",
                "value": {
                  "stringValue": "2.1.1.1"
                }
              },
              {
                "key": "peer-type",
                "value": {
                  "stringValue": "EXTERNAL"
                }
              },
              {
                "key": "vrf",
                "value": {
                  "stringValue": "default"
                }
              }
            ],
            "startTimeUnixNano": "1753901204066661716",
            "timeUnixNano": "1753901204069104448",
            "asInt": "1"
          },
          {
            "attributes": [
              {
                "key": "description",
                "value": {
                  "stringValue": "ebgp_mulithop_neighbor_2.1.1.2"
                }
              },
              {
                "key": "last-notification-error-code-received",
                "value": {
                  "stringValue": ""
                }
              },
              {
                "key": "last-notification-error-code-sent",
                "value": {
                  "stringValue": ""
                }
              },
              {
                "key": "peer-address",
                "value": {
                  "stringValue": "2.1.1.2"
                }
              },
              {
                "key": "peer-group",
                "value": {
                  "stringValue": "ebgp_mulithop"
                }
              },
              {
                "key": "peer-id",
                "value": {
                  "stringValue": "2.1.1.2"
                }
              },
              {
                "key": "peer-type",
                "value": {
                  "stringValue": "EXTERNAL"
                }
              },
              {
                "key": "vrf",
                "value": {
                  "stringValue": "default"
                }
              }
            ],
            "startTimeUnixNano": "1753901204066661716",
            "timeUnixNano": "1753901204069104448",
            "asInt": "1"
          },
          {
            "attributes": [
              {
                "key": "description",
                "value": {
                  "stringValue": "fabric_neighbor_20.0.0.1"
                }
              },
              {
                "key": "last-notification-error-code-received",
                "value": {
                  "stringValue": ""
                }
              },
              {
                "key": "last-notification-error-code-sent",
                "value": {
                  "stringValue": ""
                }
              },
              {
                "key": "peer-address",
                "value": {
                  "stringValue": "20.0.0.1"
                }
              },
              {
                "key": "peer-group",
                "value": {
                  "stringValue": "fabric"
                }
              },
              {
                "key": "peer-id",
                "value": {
                  "stringValue": "20.0.0.1"
                }
              },
              {
                "key": "peer-type",
                "value": {
                  "stringValue": "EXTERNAL"
                }
              },
              {
                "key": "vrf",
                "value": {
                  "stringValue": "default"
                }
              }
            ],
            "startTimeUnixNano": "1753901204066661716",
            "timeUnixNano": "1753901204069104448",
            "asInt": "1"
          },
          {
            "attributes": [
              {
                "key": "description",
                "value": {
                  "stringValue": "fabric_neighbor_20.1.0.1"
                }
              },
              {
                "key": "last-notification-error-code-received",
                "value": {
                  "stringValue": ""
                }
              },
              {
                "key": "last-notification-error-code-sent",
                "value": {
                  "stringValue": ""
                }
              },
              {
                "key": "peer-address",
                "value": {
                  "stringValue": "20.1.0.1"
                }
              },
              {
                "key": "peer-group",
                "value": {
                  "stringValue": "fabric"
                }
              },
              {
                "key": "peer-id",
                "value": {
                  "stringValue": "20.1.0.1"
                }
              },
              {
                "key": "peer-type",
                "value": {
                  "stringValue": "EXTERNAL"
                }
              },
              {
                "key": "vrf",
                "value": {
                  "stringValue": "default"
                }
              }
            ],
            "startTimeUnixNano": "1753901204066661716",
            "timeUnixNano": "1753901204069104448",
            "asInt": "1"
          },
          {
            "attributes": [
              {
                "key": "description",
                "value": {
                  "stringValue": "fabric_neighbor_20.2.0.1"
                }
              },
              {
                "key": "last-notification-error-code-received",
                "value": {
                  "stringValue": ""
                }
              },
              {
                "key": "last-notification-error-code-sent",
                "value": {
                  "stringValue": ""
                }
              },
              {
                "key": "peer-address",
                "value": {
                  "stringValue": "20.2.0.1"
                }
              },
              {
                "key": "peer-group",
                "value": {
                  "stringValue": "fabric"
                }
              },
              {
                "key": "peer-id",
                "value": {
                  "stringValue": "20.2.0.1"
                }
              },
              {
                "key": "peer-type",
                "value": {
                  "stringValue": "EXTERNAL"
                }
              },
              {
                "key": "vrf",
                "value": {
                  "stringValue": "default"
                }
              }
            ],
            "startTimeUnixNano": "1753901204066661716",
            "timeUnixNano": "1753901204069104448",
            "asInt": "1"
          }
        ]
      }
    },
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvrouting_bgp_peer_as:" >}}
```
    {
      "name": "nvrouting_bgp_peer_as",
      "description": "Tracks the autonomous system number of the bgp peer",
      "gauge": {
        "dataPoints": [
          {
            "attributes": [
              {
                "key": "peer-id",
                "value": {
                  "stringValue": "2.1.1.1"
                }
              },
              {
                "key": "vrf",
                "value": {
                  "stringValue": "default"
                }
              }
            ],
            "startTimeUnixNano": "1753901204066643656",
            "timeUnixNano": "1753901204069096194",
            "asInt": "744603565"
          },
          {
            "attributes": [
              {
                "key": "peer-id",
                "value": {
                  "stringValue": "2.1.1.2"
                }
              },
              {
                "key": "vrf",
                "value": {
                  "stringValue": "default"
                }
              }
            ],
            "startTimeUnixNano": "1753901204066643656",
            "timeUnixNano": "1753901204069096194",
            "asInt": "744603565"
          },
          {
            "attributes": [
              {
                "key": "peer-id",
                "value": {
                  "stringValue": "20.0.0.1"
                }
              },
              {
                "key": "vrf",
                "value": {
                  "stringValue": "default"
                }
              }
            ],
            "startTimeUnixNano": "1753901204066643656",
            "timeUnixNano": "1753901204069096194",
            "asInt": "744603564"
          },
          {
            "attributes": [
              {
                "key": "peer-id",
                "value": {
                  "stringValue": "20.1.0.1"
                }
              },
              {
                "key": "vrf",
                "value": {
                  "stringValue": "default"
                }
              }
            ],
            "startTimeUnixNano": "1753901204066643656",
            "timeUnixNano": "1753901204069096194",
            "asInt": "744603564"
          },
          {
            "attributes": [
              {
                "key": "peer-id",
                "value": {
                  "stringValue": "20.2.0.1"
                }
              },
              {
                "key": "vrf",
                "value": {
                  "stringValue": "default"
                }
              }
            ],
            "startTimeUnixNano": "1753901204066643656",
            "timeUnixNano": "1753901204069096194",
            "asInt": "744603564"
          }
        ]
      }
    },
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvrouting_bgp_peer_local_as:" >}}
```
    {
      "name": "nvrouting_bgp_peer_local_as",
      "description": "Tracks the local autonomous system number",
      "gauge": {
        "dataPoints": [
          {
            "attributes": [
              {
                "key": "peer-id",
                "value": {
                  "stringValue": "2.1.1.1"
                }
              },
              {
                "key": "vrf",
                "value": {
                  "stringValue": "default"
                }
              }
            ],
            "startTimeUnixNano": "1753901204066640069",
            "timeUnixNano": "1753901204069092308",
            "asInt": "744603563"
          },
          {
            "attributes": [
              {
                "key": "peer-id",
                "value": {
                  "stringValue": "2.1.1.2"
                }
              },
              {
                "key": "vrf",
                "value": {
                  "stringValue": "default"
                }
              }
            ],
            "startTimeUnixNano": "1753901204066640069",
            "timeUnixNano": "1753901204069092308",
            "asInt": "744603563"
          },
          {
            "attributes": [
              {
                "key": "peer-id",
                "value": {
                  "stringValue": "20.0.0.1"
                }
              },
              {
                "key": "vrf",
                "value": {
                  "stringValue": "default"
                }
              }
            ],
            "startTimeUnixNano": "1753901204066640069",
            "timeUnixNano": "1753901204069092308",
            "asInt": "744603563"
          },
          {
            "attributes": [
              {
                "key": "peer-id",
                "value": {
                  "stringValue": "20.1.0.1"
                }
              },
              {
                "key": "vrf",
                "value": {
                  "stringValue": "default"
                }
              }
            ],
            "startTimeUnixNano": "1753901204066640069",
            "timeUnixNano": "1753901204069092308",
            "asInt": "744603563"
          },
          {
            "attributes": [
              {
                "key": "peer-id",
                "value": {
                  "stringValue": "20.2.0.1"
                }
              },
              {
                "key": "vrf",
                "value": {
                  "stringValue": "default"
                }
              }
            ],
            "startTimeUnixNano": "1753901204066640069",
            "timeUnixNano": "1753901204069092308",
            "asInt": "744603563"
          }
        ]
      }
    }
```
{{< /expand >}}

### Software Statistics Format

When you enable `systemd` software statistic telemetry, the switch collects the following `systemd` unit statistics:

|  Name | Description |
|------ | ----------- |
| `nvswitch_systemd_unit_main_pid ` | The main process ID of the unit. |
| `nvswitch_systemd_unit_state`| The active status of the unit. |
| `nvswitch_systemd_unit_running` | The running status of the unit.|
| `nvswitch_systemd_unit_exe_path` | The executable path of the unit. |
| `nvswitch_systemd_unit_restart`| The `systemd` managed restart count of the unit. |
| `nvswitch_systemd_unit_cpu_usage_seconds` | The CPU usage of the unit (in seconds).|
| `nvswitch_systemd_unit_memory_usage_bytes` |  The memory usage of the unit (in bytes). |
| `nvswitch_systemd_unit_start_time_seconds` | The start time of the unit in seconds since epoch.|
| `nvswitch_systemd_unit_uptime_seconds` | The uptime of the unit (in seconds). |
| `nvswitch_systemd_unit_threads` | The number of threads in the unit. |
| `nvswitch_systemd_unit_processes`| The number of processes in the unit. |

If you enable `systemd` process-level statistics, the switch collects the following metrics:

|  Name | Description |
|------ | ----------- |
| `nvswitch_systemd_unit_process_parent_pid` | The parent process ID. |
| `nvswitch_systemd_unit_process_start_time_seconds` | The start time of the process in seconds since epoch.|
| `nvswitch_systemd_unit_process_state` | The process running status.|
| `nvswitch_systemd_unit_process_threads` | The number of threads in the process.|
| `nvswitch_systemd_unit_process_subprocesses` | The number of child processes.|
| `nvswitch_systemd_unit_process_context_switches` | The number of context switches based on context type after the main process was created.|
| `nvswitch_systemd_unit_process_cpu_usage_seconds` | The CPU usage of the process (user and kernel mode, including children).|
| `nvswitch_systemd_unit_process_cpu_usage_user_seconds` | CPU usage of the process (User mode) in seconds.|
| `nvswitch_systemd_unit_process_cpu_usage_system_seconds`| CPU usage of the process (System mode) in seconds.|
| `nvswitch_systemd_unit_process_info` | Process information includes pid, name and args. |
| `nvswitch_systemd_unit_process_virtual_memory_usage_bytes` | The virtual memory usage of the process (in bytes).|
| `nvswitch_systemd_unit_process_resident_memory_usage_bytes` | The resident memory usage of the process (in bytes).|
| `nvswitch_systemd_unit_process_shared_memory_usage_bytes` | The shared memory usage of the process (in bytes).|

{{< expand "Example JSON data for nvswitch_systemd_unit_cpu_usage_seconds:" >}}

```
{
  "name": "nvswitch_systemd_unit_cpu_usage_seconds",
  "description": "CPU usage of the unit (in seconds)",
  "sum": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "unit_name",
            "value": {
              "stringValue": "frr.service"
            }
          }
        ],
        "startTimeUnixNano": "1745866936115000000",
        "timeUnixNano": "1745869936115000000",
        "asDouble": 6.903563
      },
      {
        "attributes": [
          {
            "key": "unit_name",
            "value": {
              "stringValue": "hw-management-sync.service"
            }
          }
        ],
        "startTimeUnixNano": "1745866936115000000",
        "timeUnixNano": "1745869936115000000",
        "asDouble": 4.948827
      },
      {
        "attributes": [
          {
            "key": "unit_name",
            "value": {
              "stringValue": "nginx.service"
            }
          }
        ],
        "startTimeUnixNano": "1745866936115000000",
        "timeUnixNano": "1745869936115000000",
        "asDouble": 0.114203
      }
    ]
  }
}
```

{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_systemd_unit_exe_path:" >}}

```
{
  "name": "nvswitch_systemd_unit_exe_path",
  "description": "Executable path of the unit",
  "gauge": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "exe_path",
            "value": {
              "stringValue": "/bin/sh"
            }
          },
          {
            "key": "unit_name",
            "value": {
              "stringValue": "hw-management-sync.service"
            }
          }
        ],
        "timeUnixNano": "1745869876115000000",
        "asDouble": 1
      },
      {
        "attributes": [
          {
            "key": "exe_path",
            "value": {
              "stringValue": "/usr/bin/prometheus-node-exporter"
            }
          },
          {
            "key": "unit_name",
            "value": {
              "stringValue": "prometheus-node-exporter.service"
            }
          }
        ],
        "timeUnixNano": "1745869876115000000",
        "asDouble": 1
      }
    ]
  }
}

```

{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_systemd_unit_main_pid:" >}}

```
{
  "name": "nvswitch_systemd_unit_main_pid",
  "description": "Main Process ID of the unit",
  "gauge": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "unit_name",
            "value": {
              "stringValue": "hw-management-sync.service"
            }
          }
        ],
        "timeUnixNano": "1745869216115000000",
        "asDouble": 20845
      },
      {
        "attributes": [
          {
            "key": "unit_name",
            "value": {
              "stringValue": "nginx.service"
            }
          }
        ],
        "timeUnixNano": "1745869216115000000",
        "asDouble": 23135
      }
    ]
  }
}

```

{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_systemd_unit_memory_usage_bytes:" >}}

```
{
  "name": "nvswitch_systemd_unit_memory_usage_bytes",
  "description": "Memory usage of the unit (in bytes)",
  "gauge": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "unit_name",
            "value": {
              "stringValue": "frr.service"
            }
          }
        ],
        "timeUnixNano": "1745869936115000000",
        "asDouble": 48377856
      },
      {
        "attributes": [
          {
            "key": "unit_name",
            "value": {
              "stringValue": "hw-management-sync.service"
            }
          }
        ],
        "timeUnixNano": "1745869936115000000",
        "asDouble": 13131776
      }
    ]
  }
}

```

{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_systemd_unit_start_time_seconds:" >}}

```
{
  "name": "nvswitch_systemd_unit_start_time_seconds",
  "description": "Start time of the unit in seconds since epoch",
  "gauge": {
    "dataPoints": [
      {
        "attributes": [
          {
            "key": "unit_name",
            "value": {
              "stringValue": "frr.service"
            }
          }
        ],
        "timeUnixNano": "1745869876115000000",
        "asDouble": 1745864324.62
      },
      {
        "attributes": [
          {
            "key": "unit_name",
            "value": {
              "stringValue": "hw-management-sync.service"
            }
          }
        ],
        "timeUnixNano": "1745869876115000000",
        "asDouble": 1745864182
      }
    ]
  }
}

```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_systemd_unit_process_cpu_usage_system_seconds:" >}}
```
{
      "name": "nvswitch_systemd_unit_process_cpu_usage_system_seconds",
      "description": "CPU usage of the process (kernel mode) in seconds",
      "sum": {
        "dataPoints": [
          {
            "attributes": [
              {
                "key": "pid",
                "value": {
                  "stringValue": "17976"
                }
              },
              {
                "key": "unit_name",
                "value": {
                  "stringValue": "hw-management-sync.service"
                }
              }
            ],
            "startTimeUnixNano": "1753901249206000000",
            "timeUnixNano": "1753901249206000000",
            "asDouble": 0
          },
          {
            "attributes": [
              {
                "key": "pid",
                "value": {
                  "stringValue": "17977"
                }
              },
              {
                "key": "unit_name",
                "value": {
                  "stringValue": "hw-management-sync.service"
                }
              }
            ],
            "startTimeUnixNano": "1753901249206000000",
            "timeUnixNano": "1753901249206000000",
            "asDouble": 93.07
          },
          {
            "attributes": [
              {
                "key": "pid",
                "value": {
                  "stringValue": "19594"
                }
              },
              {
                "key": "unit_name",
                "value": {
                  "stringValue": "nginx.service"
                }
              }
            ],
            "startTimeUnixNano": "1753901249206000000",
            "timeUnixNano": "1753901249206000000",
            "asDouble": 0.01
          },
          {
            "attributes": [
              {
                "key": "pid",
                "value": {
                  "stringValue": "19595"
                }
              },
              {
                "key": "unit_name",
                "value": {
                  "stringValue": "nginx.service"
                }
              }
            ],
            "startTimeUnixNano": "1753901249206000000",
            "timeUnixNano": "1753901249206000000",
            "asDouble": 0.04
          },
          {
            "attributes": [
              {
                "key": "pid",
                "value": {
                  "stringValue": "19596"
                }
              },
              {
                "key": "unit_name",
                "value": {
                  "stringValue": "nginx.service"
                }
              }
            ],
            "startTimeUnixNano": "1753901249206000000",
            "timeUnixNano": "1753901249206000000",
            "asDouble": 0.07
          },
          {
            "attributes": [
              {
                "key": "pid",
                "value": {
                  "stringValue": "19597"
                }
              },
              {
                "key": "unit_name",
                "value": {
                  "stringValue": "nginx.service"
                }
              }
            ],
            "startTimeUnixNano": "1753901249206000000",
            "timeUnixNano": "1753901249206000000",
            "asDouble": 0.04
          },
          {
            "attributes": [
              {
                "key": "pid",
                "value": {
                  "stringValue": "19598"
                }
              },
              {
                "key": "unit_name",
                "value": {
                  "stringValue": "nginx.service"
                }
              }
            ],
            "startTimeUnixNano": "1753901249206000000",
            "timeUnixNano": "1753901249206000000",
            "asDouble": 0.09
          },
...
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_systemd_unit_process_info:" >}}
```
{
      "name": "nvswitch_systemd_unit_process_info",
      "description": "Process information includes PID, name and args ",
      "gauge": {
        "dataPoints": [
          {
            "attributes": [
              {
                "key": "args",
                "value": {
                  "stringValue": "/bin/sh -c /usr/bin/hw_management_sync.py"
                }
              },
              {
                "key": "name",
                "value": {
                  "stringValue": "sh"
                }
              },
              {
                "key": "pid",
                "value": {
                  "stringValue": "17976"
                }
              },
              {
                "key": "unit_name",
                "value": {
                  "stringValue": "hw-management-sync.service"
                }
              }
            ],
            "timeUnixNano": "1753901249206000000",
            "asDouble": 1
          },
          {
            "attributes": [
              {
                "key": "args",
                "value": {
                  "stringValue": "/usr/bin/prometheus-node-exporter --web.disable-exporter-metrics --collector.nvsystemd_unit --collector.nvsystemd_unit.process_level"
                }
              },
              {
                "key": "name",
                "value": {
                  "stringValue": "prometheus-node"
                }
              },
              {
                "key": "pid",
                "value": {
                  "stringValue": "680926"
                }
              },
              {
                "key": "unit_name",
                "value": {
                  "stringValue": "prometheus-node-exporter.service"
                }
              }
            ],
            "timeUnixNano": "1753901249206000000",
            "asDouble": 1
          },
...
```
{{< /expand >}}
<br>
{{< expand "Example JSON data for nvswitch_systemd_unit_process_cpu_usage_user_seconds:" >}}
```
{
      "name": "nvswitch_systemd_unit_process_cpu_usage_user_seconds",
      "description": "CPU usage of the process (user mode) in seconds",
      "sum": {
        "dataPoints": [
          {
            "attributes": [
              {
                "key": "pid",
                "value": {
                  "stringValue": "17976"
                }
              },
              {
                "key": "unit_name",
                "value": {
                  "stringValue": "hw-management-sync.service"
                }
              }
            ],
            "startTimeUnixNano": "1753901249206000000",
            "timeUnixNano": "1753901249206000000",
            "asDouble": 0
          },
          {
            "attributes": [
              {
                "key": "pid",
                "value": {
                  "stringValue": "17977"
                }
              },
              {
                "key": "unit_name",
                "value": {
                  "stringValue": "hw-management-sync.service"
                }
              }
            ],
            "startTimeUnixNano": "1753901249206000000",
            "timeUnixNano": "1753901249206000000",
            "asDouble": 118.2
          },
          {
            "attributes": [
              {
                "key": "pid",
                "value": {
                  "stringValue": "19594"
                }
              },
              {
                "key": "unit_name",
                "value": {
                  "stringValue": "nginx.service"
                }
              }
            ],
            "startTimeUnixNano": "1753901249206000000",
            "timeUnixNano": "1753901249206000000",
            "asDouble": 0
          },
...
```
{{< /expand >}}

### System Information Format

When you enable open telemetry with the `nv set system telemetry export otlp state enabled` command, the switch exports the following system information metrics to the configured OTEL collector by default:

|  Name | Description |
|------ | ----------- |
| `node_boot_time_seconds` | Node boot time, in unixtime. |
| `node_time_seconds` | System time in seconds since epoch (1970). |
| `node_os_info` |  Operating system and image information, such as name and version. |

### WJH Events and Metrics Format

When you enable {{<link url="/#wjh-events-and-metrics" text="WJH events and metrics">}}, the switch exports the following WJH events as OTEL log records. These are log records, not metrics.

|  Name | Description |
|------ | ----------- |
| `wjh.aggregate_drop` | A WJH aggregate drop event. |
| `wjh.l1` | A WJH layer 1 event. |

{{< expand "Example JSON data for a WJH aggregate drop event:" >}}
```
{
  "timeUnixNano": "1786726338791785172",
  "observedTimeUnixNano": "1786726338791785172",
  "severityNumber": 9,
  "severityText": "NOTICE",
  "body": { "stringValue": "acl drops: ingress port acl" },
  "eventName": "wjh.aggregate_drop",
  "attributes": [
    { "key": "wjh.event_id",   "value": { "intValue": "27" } },
    { "key": "wjh.reason_id",  "value": { "intValue": "601" } },
    { "key": "wjh.non_ip",     "value": { "boolValue": false } },
    { "key": "wjh.acl_rule_id","value": { "stringValue": "0x2000400000000" } }
  ]
}
```
{{< /expand >}}

The switch also exports the following metrics:

|  Name | Description |
|------ | ----------- |
| `nvswitch_wjh_total_events` | The total number of WJH drop-trap events received on the channel, before aggregation. |
| `nvswitch_wjh_channel_trigger` | Which triggers are enabled for each channel.|

### Static Label Format

The switch exports device static labels in the {{<exlink url="https://opentelemetry.io/docs/specs/otel/resource/sdk/" text="resource">}} metric section of OTLP data:

{{< expand "Example JSON data for static device label:" >}}
```
{ 
  "resourceMetrics": [ 
    { 
      "resource": { 
        "attributes": [ 
          { 
            "key": "net.host.name", 
            "value": { 
              "stringValue": "switch-hostname" 
            } 
          }, 
          { 
            "key": "static_label_1", 
            "value": { 
              "stringValue": "label_1_string" 
            } 
          } 
        ] 
      }
    }
  ]
}
```
{{< /expand >}}
<br>
The switch exports interface static labels as attributes in the gauge metrics for each interface.

{{< expand "Example JSON data for static interface label:" >}}

          "metrics": [
              "name": "nvswitch_interface_iface_id",
              "description": "Network device property: iface_id",
              "gauge": {
                "dataPoints": [
                  {
                    "attributes": [
                      {
                        "key": "interface",
                        "value": {
                          "stringValue": "swp10"
                        }
                      }
                    ],
                    "timeUnixNano": "1727942163835000000",
                    "asDouble": 13
                  },
                  {
                    "attributes": [
                      {
                        "key": "interface_swp10_label",
                        "value": {
                          "stringValue": "swp10_label_string"
                        }
                      }

{{< /expand >}}

## Show Telemetry Health Metrics

To show telemetry health information, run the `nv show system telemetry health` command:

```
cumulus@switch:~$ nv show system telemetry health
                                     operational
---------------------------          -----------
service-status    
  nv-telemetry-service                active                      
  platform-stats-service             active
  histogram-export-service           active
  sdk-stats-service                  active
  routing-telemetry-service           inactive
internal-metrics 
  process 
    cpu-seconds                      3020
    memory-rss-kilobytes             182812672
    runtime-heap-alloc-bytes         28617960
    runtime-total-alloc-bytes        915541979208
    runtime-total-sys-memory-bytes   151368752
    uptime-seconds                   65313
[receivers]                          otlp/global
[receivers]                          prometheus/global
processors
  [memory-limiter]                   memory_limiter/1
  [batch]                            batch/1
[exporters]                          otlp/global

Export Destination Status
=======================
    Destination         Connectivity          Export Counter       Drop Counter
    -----------         ------------          --------------       ------------
    11.0.10.2:4317      Pass                  51534586             7087
```

Cumulus Linux Open telemetry also provides a set of internal metrics exposed by the collector to monitor its performance and behavior. These metrics are essential to understand the health and efficiency of the collector.

To show information about the telemetry health internal metrics, run the `nv show system telemetry health internal-metrics` command:

```
cumulus@switch:~$ nv show system telemetry health internal-metrics
                                     operational
------------------------             -----------
process        
  cpu-seconds                        029
  memory-rss-kilobytes               182812672
  runtime-heap-alloc-bytes           28617960
  runtime-total-alloc-bytes          915541979208
  runtime-total-sys-memory-bytes     151368752
  uptime-seconds                     65313
[receivers]                          otlp/global
[receivers]                          prometheus/global
processors
  [memory-limiter]                   memory_limiter/1
  [batch]                            batch/1
[exporters]                          otlp/global
```

To show information about the telemetry health internal metrics process, run the `nv show system telemetry health internal-metrics process` command:

```
cumulus@switch:~$ nv show system telemetry health internal-metrics process
                                   operational
------------------------           -----------
cpu-seconds                        029
memory-rss-kilobytes               182812672
runtime-heap-alloc-bytes           28617960
runtime-total-alloc-bytes          915541979208
runtime-total-sys-memory-bytes     151368752
uptime-seconds                     65313
```

To show information about the telemetry health internal metrics receivers, run the `nv show system telemetry health internal-metrics receivers` command:

```
cumulus@switch:~$ nv show system telemetry health internal-metrics receivers
Receivers            Accepted Metric Points      Refused Metric Points
---------            ----------------------      ---------------------
otlp/global          4967144                     0
prometheus/global    46989135                    0
```

To show information about the telemetry health internal metrics processors, run the `nv show system telemetry health internal-metrics processors` command:

```
cumulus@switch:~$ nv show system telemetry health internal-metrics processors
  Memory-limiter
  ==============
    memory_limiter/1
     Accepted Metric Points: 25002370
     Dropped Metric Points: 0
     Inserted Metric Points: 0
     Refused Metric Points: 0

  Batch Processor
  ===============
    batch/1
     Batch Send Size Bucket 10: 828620
     Batch Send Size Bucket 25: 828620
     Batch Send Size Bucket 50: 828620
     Batch Send Size Bucket 75: 828620
     Batch Send Size Bucket 100: 828620
...
```

To show information about the telemetry health internal metrics exporters, run the `nv show system telemetry health internal-metrics exporters` command:

```
cumulus@switch:~$ nv show system telemetry health internal-metrics exporters
Exporters       Enqueue Failed Metric Points   Queue Capacity   Queue Size   Send Failed Metric Points   Sent Metric Points
---------       ----------------------------   --------------   ----------   -------------------------   ------------------
otlp/global     0                              1000             0            7087                        52000844
```
<!-- vale on -->

## Scale Considerations

When you use OTEL at scale on Cumulus Linux, you must update a configuration parameter on the OTEL server to accept the export from the switch after decompression. For more information, refer to {{<exlink url="https://enterprise-support.nvidia.com/s/article/NVIDIA-Cumulus-Linux-OTEL-Export-Not-Seen-On-Collector---grpc-received-message-after-decompression-larger-than-max" text="this KB article" >}}.
