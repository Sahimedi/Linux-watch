# Running it on Google Cloud (one server)

Used so the dashboard can be opened from anywhere. An always-free `e2-micro` VM works.

1. Create an Ubuntu `e2-micro` VM in us-central1, us-east1 or us-west1 (30 GB standard disk).
2. Add 2 GB swap, because the VM has only 1 GB of RAM.
3. Install Docker, copy this repo to the VM, create `.env` with a strong password, set `GRAFANA_ROOT_URL=http://YOUR-VM-IP:3000/`.
4. Run `docker compose up -d`.
5. In the VPC firewall, allow TCP 3000 (or 80 if you redirect it) only. Do not open 9090 or 9100.
6. In Grafana, open the dashboard, Share, Share externally, to get a read-only public link.
