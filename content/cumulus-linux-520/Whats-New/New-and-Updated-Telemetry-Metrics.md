---
title: New and Updated Telemetry Metrics
author: Cumulus Networks
weight: -30
product: Cumulus Linux
version: "5.20"
toc: 1
---
The following tables list the new, updated, and discontinued gNMI and OTEL metrics in Cumulus Linux 5.20.

## New gNMI Metrics

<!-- REVIEW: From the PFC watchdog and queue telemetry export functional spec (rev 0.2, 2026-12-07). The spec still lists final YANG node names and the schema review as open (OI-2, OI-3); confirm before publishing. Delete this comment before publishing. -->

{{< tabs "TabID15 ">}}
{{< tab "CPO and Laser Source" >}}

The following paths are present on a switch with co-packaged optics (CPO) only. The `name` key is the CPO module, optical engine, or laser source identifier, such as `cpo1`, `oe1`, or `els1`. For the commands that show the same data on the switch, refer to {{<link url="Monitoring-Interfaces-and-Transceivers-with-NVUE/#show-cpo-module-and-laser-source-information" text="Show CPO Module and Laser Source Information">}}.

|  Name | Description |
|------ | ----------- |
| `/components/component[name=<cpo-id>]/state/name` | CPO module name. |
| `/components/component[name=<cpo-id>]/state/type` | OpenConfig component type for the CPO module. |
| `/components/component[name=<cpo-id>]/state/description` | CPO module identifier string. |
| `/components/component[name=<cpo-id>]/state/firmware-version` | Firmware version of the CPO module. |
| `/components/component[name=<cpo-id>]/state/oper-status` | Operational status of the CPO module. |
| `/components/component[name=<cpo-id>]/subcomponents/subcomponent[name]` | The laser source and optical engines that belong to the CPO module. |
| `/components/component[name=<cpo-id>]/cpo/physical-channels/channel[index]/state/laser-source-input-power/instant` | Power the laser source delivers into the optical engine for the channel. |
| `/components/component[name=<cpo-id>]/cpo/physical-channels/channel[index]/state/laser-source-input-power/alarm-status` | Whether the laser source input power for the channel is in alarm. |
| `/components/component[name=<cpo-id>]/cpo/physical-channels/channel[index]/state/laser-source-input-power/alarm-severity` | Severity of the laser source input power alarm for the channel. |
| `/components/component[name=<cpo-id>]/cpo/physical-channels/channel[index]/state/input-power/instant` | Received optical power on the channel. |
| `/components/component[name=<cpo-id>]/cpo/physical-channels/channel[index]/state/input-power/alarm-status` | Whether the received optical power on the channel is in alarm. |
| `/components/component[name=<cpo-id>]/cpo/physical-channels/channel[index]/state/input-power/alarm-severity` | Severity of the received optical power alarm for the channel. |
| `/components/component[name=<cpo-id>]/cpo/physical-channels/channel[index]/state/output-power/instant` | Transmitted optical power on the channel. |
| `/components/component[name=<cpo-id>]/cpo/physical-channels/channel[index]/state/output-power/alarm-status` | Whether the transmitted optical power on the channel is in alarm. |
| `/components/component[name=<cpo-id>]/cpo/physical-channels/channel[index]/state/output-power/alarm-severity` | Severity of the transmitted optical power alarm for the channel. |
| `/components/component[name=<cpo-id>]/cpo/physical-channels/channel[index]/state/rx-los` | Whether the channel has loss of received signal. |
| `/components/component[name=<cpo-id>]/cpo/physical-channels/channel[index]/state/tx-failure` | Whether the channel has a transmit failure. |
| `/components/component[name=<cpo-id>]/cpo/physical-channels/channel[index]/state/fault-opcode` | Advanced troubleshooting fault opcode for the channel. |
| `/components/component[name=<cpo-id>]/cpo/host-lanes/lane[lane-number]/lane-number` | Host lane number on the CPO module. |
| `/components/component[name=<cpo-id>]/cpo/host-lanes/lane[lane-number]/state/tx-los` | Whether the host lane has loss of transmitted signal. |
| `/components/component[name=<cpo-id>]/cpo/host-lanes/lane[lane-number]/state/dp-state` | Data path state of the host lane. |
| `/components/component[name=<oe-id>]/state/name` | Optical engine name. |
| `/components/component[name=<oe-id>]/state/description` | Optical engine identifier string. |
| `/components/component[name=<oe-id>]/state/parent` | The CPO module the optical engine belongs to. |
| `/components/component[name=<oe-id>]/state/type` | OpenConfig component type for the optical engine. |
| `/components/component[name=<oe-id>]/state/firmware-version` | Firmware version of the optical engine. |
| `/components/component[name=<oe-id>]/state/serial-no` | Serial number of the optical engine. |
| `/components/component[name=<els-id>]/state/name` | Laser source name. |
| `/components/component[name=<els-id>]/state/description` | Laser source identifier string. |
| `/components/component[name=<els-id>]/state/parent` | The CPO module the laser source feeds. |
| `/components/component[name=<els-id>]/state/type` | OpenConfig component type for the laser source. |
| `/components/component[name=<els-id>]/state/serial-no` | Serial number of the laser source. |
| `/components/component[name=<els-id>]/state/part-no` | Part number of the laser source. |
| `/components/component[name=<els-id>]/state/firmware-version` | Firmware version of the laser source. |
| `/components/component[name=<els-id>]/state/oper-status` | Operational status of the laser source. |
| `/components/component[name=<els-id>]/state/error-status` | Error status of the laser source. |
| `/components/component[name=<els-id>]/state/used-power` | Power the laser source consumes. |
| `/components/component[name=<els-id>]/state/temperature/instant` | Current laser source temperature. |
| `/components/component[name=<els-id>]/state/temperature/avg` | Average laser source temperature over the interval. |
| `/components/component[name=<els-id>]/state/temperature/min` | Minimum laser source temperature over the interval. |
| `/components/component[name=<els-id>]/state/temperature/max` | Maximum laser source temperature over the interval. |
| `/components/component[name=<els-id>]/state/temperature/interval` | Length of the interval the average, minimum, and maximum cover. |
| `/components/component[name=<els-id>]/state/temperature/min-time` | Time within the interval at which the minimum occurred. |
| `/components/component[name=<els-id>]/state/temperature/max-time` | Time within the interval at which the maximum occurred. |
| `/components/component[name=<els-id>]/state/temperature/alarm-status` | Whether the laser source temperature is in alarm. |
| `/components/component[name=<els-id>]/state/temperature/alarm-severity` | Severity of the laser source temperature alarm. |
| `/components/component[name=<els-id>]/state/temperature/alarm-threshold` | Threshold at which the laser source temperature alarm triggers. |
| `/components/component[name=<els-id>]/laser-source/state/vendor` | Laser source vendor. |
| `/components/component[name=<els-id>]/laser-source/state/date-code` | Laser source vendor date code. |
| `/components/component[name=<els-id>]/laser-source/state/present` | Whether the laser source is present. |
| `/components/component[name=<els-id>]/laser-source/state/icc-current` | ICC current the laser source draws. |

{{< /tab >}}
{{< tab "PFC Watchdog">}}

The following paths are for PFC watchdog on physical interfaces. Enable them with the `nv set system telemetry pfc-watchdog-stats export state enabled` command. In the paths, `<queue>` is `/qos/interfaces/interface[interface-id=<interface-id>]/output/queues/queue[name=<traffic-class>]`.

| Path | Description |
| ---- | ----------- |
| `/qos/interfaces/interface[interface-id=<interface-id>]/pfc-watchdog/state/enabled` | PFC watchdog state of the interface (boolean). Supports ON_CHANGE and TARGET_DEFINED subscriptions. |
| `<queue>/pfc-watchdog/state/status` | PFC watchdog status of the traffic class: `NO_CONFIG`, `INIT`, `OK`, or `DEADLOCK`. Supports ON_CHANGE and TARGET_DEFINED subscriptions. |
| `<queue>/pfc-watchdog/state/deadlock-count` | Number of times the traffic class entered the deadlock state. Supports SAMPLE and TARGET_DEFINED subscriptions. |
| `<queue>/pfc-watchdog/state/last-detection-time` | Time of the last deadlock detection, in nanoseconds since the Unix epoch. The value is 0 if no deadlock occurred. Supports SAMPLE and TARGET_DEFINED subscriptions. |
| `<queue>/pfc-watchdog/state/last-recovery-time` | Time that the traffic class last left the deadlock state, in nanoseconds since the Unix epoch. The value is 0 if the traffic class has not left the deadlock state. Supports SAMPLE and TARGET_DEFINED subscriptions. |

{{< /tab >}}
{{< tab "PHY Link Recovery">}}

<!-- REVIEW: PHY link recovery counter paths from the PHY Link Recovery functional spec (rev 2.0, FR 5364841). Enabled by the existing PHY telemetry class (nv set system telemetry interface-stats class phy state enabled). Confirm supported subscription modes, which the spec does not state. Delete this comment before publishing. -->

The following paths are for PHY link recovery counters on Spectrum-6 physical interfaces.

| Path | Description |
| ---- | ----------- |
| `/interfaces/interface[name=<swp>]/phy/recovery-information/state/total-successful-recovery-events` | Total number of successful PHY link recovery events. |
| `/interfaces/interface[name=<swp>]/phy/recovery-information/state/total-unsuccessful-recovery-events` | Total number of unsuccessful PHY link recovery events. |

{{< /tab >}}
{{< tab "Adaptive Routing Eligibility Counters">}}

<!-- REVIEW: Adaptive routing eligibility counter paths from the VT test plan for FR 4904179 and checked on 16 Dec against the functional specification (rev 0.2 draft); names are the FS proposal and can change with YANG. Confirm subscription modes, which the test plan does not state. Delete this comment before publishing. -->

The following paths are for adaptive routing eligibility counters on physical interfaces.

| Path | Description |
| ---- | ----------- |
| `/qos/interfaces/interface[interface-id=<swp>]/switch-priority[priority=<sp>]/state/counters/in-ar-eligible-pkts` | Number of received RoCEv2 packets that the classifier marks as eligible for adaptive routing. |
| `/qos/interfaces/interface[interface-id=<swp>]/switch-priority[priority=<sp>]/state/counters/in-ar-ineligible-pkts` | Number of received RoCEv2 packets that the classifier does not mark as eligible for adaptive routing. |

{{< /tab >}}
{{< /tabs >}}

For information about gNMI, refer to {{<link url="gNMI-Streaming" text="gNMI Streaming">}}.

## Updated gNMI Metrics

The following gNMI paths report different values in Cumulus Linux 5.20. Refer to {{<link url="gNMI-Streaming/#interface-discard-counters" text="Interface Discard Counters">}}.

| Path | Change |
| ---- | ------ |
| `/interfaces/interface[name]/state/counters/in-discards` | Reports the total of all ingress discard reasons, the same value as the NVUE `in-drops` field and the `HwIfInDiscards` counter. |
| `/interfaces/interface[name]/state/counters/out-discards` | Reports the total of all egress discard reasons, the same value as the NVUE `out-drops` field and the `HwIfOutDiscards` counter. |


## New OTEL Metrics

{{< tabs "TabID108 ">}}
{{< tab "CPO and Laser Source">}}

The switch exports these metrics on a switch with CPO only. Enable them with the `transceiver-info` and `laser-source-info` platform statistic classes, where `transceiver-info` covers the CPO modules and optical engines and `laser-source-info` covers the laser sources; refer to {{<link url="Open-Telemetry-Export/#platform-statistics" text="Platform Statistics">}}.

|  Name | Description |
|------ | ----------- |
| `nvswitch_platform_cpo_info` | CPO module inventory. Carries `name`, `type`, `description`, and `fw_version` labels. |
| `nvswitch_platform_cpo_status` | Operational status of the CPO module. Carries a `name` label. |
| `nvswitch_platform_cpo_subcomponent_info` | The laser source and optical engines that belong to the CPO module. Carries `name`, `subcomponent_type`, and `subcomponent_name` labels. |
| `nvswitch_platform_cpo_channel_laser_source_input_power` | Power the laser source delivers into the optical engine for a channel. Carries `name` and `channel` labels. |
| `nvswitch_platform_cpo_channel_laser_source_input_power_alarm` | Alarm status and severity for the laser source input power on a channel. Carries `name` and `channel` labels. |
| `nvswitch_platform_cpo_channel_power` | Received and transmitted optical power on a channel. Carries `name`, `channel`, and `direction` labels. |
| `nvswitch_platform_cpo_channel_power_alarm` | Alarm status and severity for the optical power on a channel. Carries `name`, `channel`, and `direction` labels. |
| `nvswitch_platform_cpo_channel_state` | Loss of received signal and transmit failure state for a channel. Carries `name`, `channel`, and `state` labels. |
| `nvswitch_platform_cpo_channel_fault_opcode` | Advanced troubleshooting fault opcode for a channel. Carries `name` and `channel` labels. |
| `nvswitch_platform_cpo_host_lane_state` | Loss of transmitted signal state for a host lane. Carries `name`, `lane`, and `state` labels. |
| `nvswitch_platform_cpo_host_lane_dp_state` | Data path state of a host lane. Carries `name` and `lane` labels. |
| `nvswitch_platform_oe_info` | Optical engine inventory. Carries `name`, `type`, `description`, `serial_no`, `firmware_version`, and `cpo_module` labels. |
| `nvswitch_platform_els_info` | Laser source inventory. Carries `name`, `type`, `description`, `vendor`, `vendor_rev`, `part_no`, `serial_no`, `date_code`, `firmware_version`, `present`, and `cpo_module` labels. |
| `nvswitch_platform_els_status` | Operational status of the laser source. Carries a `name` label. |
| `nvswitch_platform_els_error_status` | Error status of the laser source. Carries `name` and `error_status` labels. |
| `nvswitch_platform_els_power_consumption` | Power the laser source consumes. Carries a `name` label. |
| `nvswitch_platform_els_temperature` | Laser source temperature, with the average, minimum, and maximum over the interval. Carries a `name` label. |
| `nvswitch_platform_els_temperature_alarm` | Alarm status and severity for the laser source temperature. Carries a `name` label. |
| `nvswitch_platform_els_temperature_threshold_info` | Threshold at which the laser source temperature alarm triggers. Carries a `name` label. |
| `nvswitch_platform_els_icc_current` | ICC current the laser source draws. Carries a `name` label. |

{{< /tab >}}
{{< tab "PFC Watchdog">}}

The following metrics are for PFC watchdog on physical interfaces. Refer to {{<link url="Open-Telemetry-Export/#interface-statistic-format" text="Interface Statistic Format">}}.

| Name | Description |
| ---- | ----------- |
| `nvswitch_interface_pfc_watchdog_enabled` | PFC watchdog state of the interface: 1 (enabled) or 0 (disabled). |
| `nvswitch_interface_tc_pfc_watchdog_status` | PFC watchdog status of the traffic class: 0 (`NO_CONFIG`), 1 (`INIT`), 2 (`OK`), or 3 (`DEADLOCK`). |
| `nvswitch_interface_tc_pfc_watchdog_deadlock_count` | Number of times the traffic class entered the deadlock state. |
| `nvswitch_interface_tc_pfc_watchdog_last_detection_timestamp` | Time of the last deadlock detection, in nanoseconds since the Unix epoch. |
| `nvswitch_interface_tc_pfc_watchdog_last_recovery_timestamp` | Time that the traffic class last left the deadlock state, in nanoseconds since the Unix epoch. |

{{< /tab >}}
{{< tab "PHY Link Recovery">}}

The following metrics are for PHY link recovery counters on Spectrum-6 physical interfaces. Refer to {{<link url="Open-Telemetry-Export/#interface-statistic-format" text="Interface Statistic Format">}}.

| Name | Description |
| ---- | ----------- |
| `nvswitch_interface_phy_stats_total_successful_recovery_events` | Total number of successful PHY link recovery events. |
| `nvswitch_interface_phy_stats_total_unsuccessful_recovery_events` | Total number of unsuccessful PHY link recovery events. |

{{< /tab >}}
{{< tab "Adaptive Routing Eligibility Counters">}}

The following metrics are for adaptive routing eligibility counters on physical interfaces. Each metric has the `interface` and `sp` (switch priority) labels.

| Name | Description |
| ---- | ----------- |
| `nvswitch_interface_sp_ar_eligible_rx_pkts` | Number of received RoCEv2 packets that the classifier marks as eligible for adaptive routing. |
| `nvswitch_interface_sp_ar_ineligible_rx_pkts` | Number of received RoCEv2 packets that the classifier does not mark as eligible for adaptive routing. |

{{< /tab >}}
{{< /tabs >}}

For information about OTEL, refer to {{<link url="Open-Telemetry-Export" text="OTEL Telemetry Export">}}.

## Updated OTEL Metrics
