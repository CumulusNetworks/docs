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

<!-- REVIEW: From the PFC watchdog and queue telemetry export functional spec (rev 0.1 draft). Path style and final YANG node names are still open in the spec (OI-3: existing QoS paths use interface[interface-id], the architecture spec says interface[name=...]); confirm before publishing. Delete this comment before publishing. -->

The following paths are for PFC watchdog on physical interfaces. The `index` key is the traffic class.

| Path | Description |
| ---- | ----------- |
| `/qos/interfaces/interface[interface-id]/pfc-watchdog/state/state` | PFC watchdog state of the interface: `enabled` or `disabled`. Supports ON_CHANGE and TARGET_DEFINED subscriptions. |
| `/qos/interfaces/interface[interface-id]/pfc-watchdog/traffic-classes/traffic-class[index]/state/status` | PFC watchdog status of the traffic class: `NO_CONFIG`, `INIT`, `OK`, or `DEADLOCK`. Supports ON_CHANGE and TARGET_DEFINED subscriptions. |
| `/qos/interfaces/interface[interface-id]/pfc-watchdog/traffic-classes/traffic-class[index]/state/deadlock-count` | Number of times the traffic class entered the deadlock state. Supports SAMPLE and TARGET_DEFINED subscriptions. |
| `/qos/interfaces/interface[interface-id]/pfc-watchdog/traffic-classes/traffic-class[index]/state/recovery-count` | Number of times the traffic class left the deadlock state. Supports SAMPLE and TARGET_DEFINED subscriptions. |

For information about gNMI, refer to {{<link url="gNMI-Streaming" text="gNMI Streaming">}}.

## Updated gNMI Metrics


## New OTEL Metrics

The following metrics are for PFC watchdog on physical interfaces. Refer to {{<link url="Open-Telemetry-Export/#interface-statistic-format" text="Interface Statistic Format">}}.

| Name | Description |
| ---- | ----------- |
| `nvswitch_interface_pfc_watchdog_state_info` | PFC watchdog state of the interface: `enabled` or `disabled`. |
| `nvswitch_interface_tc_pfc_watchdog_status_info` | PFC watchdog status of the traffic class: `NO_CONFIG`, `INIT`, `OK`, or `DEADLOCK`. |
| `nvswitch_interface_tc_pfc_watchdog_deadlock_count` | Number of times the traffic class entered the deadlock state. |
| `nvswitch_interface_tc_pfc_watchdog_recovery_count` | Number of times the traffic class left the deadlock state. |

For information about OTEL, refer to {{<link url="Open-Telemetry-Export" text="OTEL Telemetry Export">}}.

## Updated OTEL Metrics
