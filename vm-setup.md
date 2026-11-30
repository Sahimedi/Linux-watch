# Four-server setup on VirtualBox

The original build used four Ubuntu VMs on one laptop.

1. Create one Ubuntu VM, install `node_exporter`, Prometheus and Grafana on it (this is the hub), then clone it three times (`VBoxManage clonevm`, new MAC addresses).
2. Give each VM a second network adapter on an internal network called `monnet`, with addresses 10.10.10.1 to 10.10.10.4 (netplan).
3. Use NAT with port forwarding (for example SSH 2222, 2223, ...) for access from the laptop.
4. On servers 2 to 4 run `sudo ./scripts/install_node_exporter.sh`.
5. On the hub, use `prometheus/prometheus.vm-fleet.yml` as the Prometheus config.
6. Check <http://HUB:9090/targets>: all four should be UP.
