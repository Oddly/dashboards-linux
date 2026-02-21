# Linux Dashboards for Grafana

> **Work in progress.** These dashboards are under active development. Layouts, panel queries, and field references may change without notice.

Grafana dashboards for monitoring Linux hosts. Designed for use with an Elasticsearch backend datasource and data collected by standard Elastic Agent integrations (Fleet-managed).

## Dashboards

| ID | Title | Description |
|---|---|---|
| LX-00 | Linux Overview | Fleet-wide host summary with health and key metrics |
| LX-01 | Linux Metrics | Single-host detail with CPU, memory, disk, network |
| LX-02 | CPU Scheduler | CPU utilization breakdown, load averages, per-core stats |
| LX-03 | Memory & Swap | Memory usage, swap activity, page faults, caching |
| LX-04 | Disk I/O | Disk throughput, IOPS, latency, queue depth per device |
| LX-05 | Network Protocols | TCP/UDP stats, retransmits, connection states |
| LX-06 | Systemd Services | Service status, unit states, failed units |
| LX-07 | Process & System | Process counts, context switches, interrupts, entropy |
| LX-08 | Resource Efficiency | Saturation and utilization ratios across subsystems |

## Data Sources

These dashboards use template variables for datasource selection, so they work with any Elasticsearch datasource name or UID. The expected data comes from:

- **Elastic Agent** `system` integration (CPU, memory, disk, network, process metrics)
- **Elastic Agent** `linux` integration (pressure stall, entropy, conntrack, and other kernel metrics)

## Installation

Copy the JSON files from `dashboards/` into Grafana via the UI import, the HTTP API, or the [grafana-dashboards-role](https://github.com/Oddly/grafana-dashboards-role) Ansible role.
