# Architecture

![Architecture](architecture.svg)

1. **node_exporter** runs on every server and publishes CPU, memory, disk, network and uptime on port 9100. Its textfile collector also publishes `ssh_failed_logins_last5m`, written once a minute by `scripts/failed_logins.sh`.
2. **Prometheus** scrapes every server every 15 seconds (job name `node`), stores the history and evaluates `prometheus/alerts.yml`.
3. **Grafana** reads from Prometheus and draws the fleet dashboard. Grafana can also share a read-only public copy of it.

The dashboard and the alert rules filter on `job="node"`, so keep that job name.
