# Linux Watch

A small monitoring system for Linux servers. It collects health data from every server, shows it on one live dashboard, and raises an alert when something looks wrong (a server goes down, CPU stays high, the disk fills up, or someone keeps failing to log in over SSH).

Built as my MSIT capstone project at Clark University.

![CPU spike shown live in Grafana](docs/screenshots/cpu-spike.png)

**Live demo:** [Open the live dashboard](http://34.68.63.75/public-dashboards/694490039967474f927684dcedfdb430?from=now-15m&to=now&timezone=browser) (read-only, one cloud server; it only works while the server is running)

## What it does

- **Collects** CPU, memory, disk, network and uptime from each server with `node_exporter`.
- **Counts failed SSH logins** with a small Bash script (`scripts/failed_logins.sh`) and publishes the number as a metric.
- **Stores and checks** everything in Prometheus, with four alert rules.
- **Shows** a fleet overview dashboard in Grafana: status tiles, a health table with one row per server, and graphs over time.

## How it fits together

```
 server(s)                    hub                          browser
┌──────────────────┐   ┌──────────────────┐   ┌────────────────────┐
│ node_exporter    │──▶│ Prometheus       │──▶│ Grafana :3000      │
│ + failed_logins  │   │ + alert rules    │   │ fleet dashboard    │
└──────────────────┘   └──────────────────┘   └────────────────────┘
```

See [docs/architecture.md](docs/architecture.md) for more.

## Quick start (Docker)

You need Docker with the Compose plugin.

```bash
git clone <your-repo-url> linux-watch
cd linux-watch
cp .env.example .env        # then edit .env and set your own Grafana password
docker compose up -d
```

Open <http://localhost:3000>, log in as `admin` with the password from `.env`. The dashboard **Linux Watch / Fleet Overview** is already loaded. Prometheus is at <http://localhost:9090> (local only).

Stop it with `docker compose down`.

### Failed-login metric with Docker

The script reads the SSH log of the machine it runs on, so run it on the host and write into the `textfile/` folder that the exporter reads:

```bash
./scripts/failed_logins.sh ./textfile      # run once
# or every minute:
( crontab -l 2>/dev/null; echo "* * * * * $PWD/scripts/failed_logins.sh $PWD/textfile" ) | crontab -
```

On systems where the SSH unit is called `sshd`, run it with `SSH_UNIT=sshd`.

## Monitoring more than one server

Install the exporter on each extra server (Ubuntu/Debian):

```bash
sudo ./scripts/install_node_exporter.sh
```

It installs `node_exporter` as a systemd service on port 9100 and sets up the failed-login script in cron. Then add the server addresses to `prometheus/prometheus.yml` under `targets:` (see `prometheus/prometheus.vm-fleet.yml` for a four-server example) and run `docker compose restart prometheus`. Open port 9100 only to the Prometheus machine, not to the internet.

More detail: [docs/vm-setup.md](docs/vm-setup.md) (VirtualBox fleet) and [docs/cloud-setup.md](docs/cloud-setup.md) (Google Cloud).

## Alert rules

| Alert | Fires when | Severity |
|---|---|---|
| ServerDown | a server has not answered for 1 minute | critical |
| HighCPU | CPU is over 80% for 2 minutes | warning |
| FailedLogins | 3 or more failed SSH logins in 5 minutes | warning |
| DiskAlmostFull | `/` is over 85% full for 5 minutes | warning |

Rules live in [prometheus/alerts.yml](prometheus/alerts.yml). Firing alerts show at <http://localhost:9090/alerts>. Sending them to email or chat is not set up yet (see Roadmap).

## Repository layout

```
docker-compose.yml           Prometheus + node_exporter + Grafana
prometheus/                  scrape configs and alert rules
grafana/provisioning/        data source and dashboard loading
grafana/dashboards/          fleet dashboard (provisioned + importable copy)
scripts/failed_logins.sh     failed SSH login counter
scripts/install_node_exporter.sh   per-server installer
tests/test_failed_logins.sh  test for the counter
docs/                        setup guides, architecture, screenshots
```

To import the dashboard by hand instead, use `grafana/dashboards/linuxwatch-fleet-overview.import.json` (Grafana: Dashboards, New, Import) and pick your Prometheus data source. The job in Prometheus must be named `node`.

## Tests

```bash
make test
```

## Troubleshooting (problems I actually hit)

- **apt packages for Prometheus failed with a dpkg error.** I installed the official release tarballs instead.
- **VM address kept changing with bridged networking.** I moved to NAT with port forwarding, plus a private network between the VMs.
- **Disk filled up on a 12 GB VM.** Delete large test files; the DiskAlmostFull alert is there for this.
- **The public dashboard link pointed to `localhost`.** Set `GRAFANA_ROOT_URL` in `.env` (or `root_url` in Grafana's config) to the server's public address.
- **Grafana sluggish on a 1 GB cloud VM.** Add 2 GB of swap.

## Roadmap

- User testing with Linux administrators (test plan is written)
- Start every service on boot
- Log collection with Loki and Promtail
- Alert delivery to email or chat (Alertmanager)

## Security notes

- Set your own Grafana password in `.env`; never commit `.env`.
- Only expose Grafana (or its read-only public dashboard) to the internet, not Prometheus or port 9100.

## License

MIT, see [LICENSE](LICENSE).

## Author

Sahitya Medi, MSIT, Clark University.
