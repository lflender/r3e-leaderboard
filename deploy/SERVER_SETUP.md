# Linux server setup

This is a recovery guide for the supplied installation: Linux amd64, a systemd
service running as root from `/root`, nginx, and an optional swap file. Replace
`SERVER` and `example.com` with your own host and domain. Never put passwords,
SSH keys, or other credentials in this document or the repository.

The service runs as root to match the existing setup. A dedicated unprivileged
user and application directory are preferable for a new installation; if you
change them, update the unit, deployment paths, permissions, and nginx
configuration together.

## Build and deploy

Connect to the server using your own host name or address and SSH credentials:

```bash
ssh root@SERVER
```

On the Linux amd64 server, with Go and the project source available, build from
the project directory:

```bash
go test -v ./internal &&
go build -o r3e-leaderboard-linux-amd64.new .
```

After a successful build, stop the existing service before replacing the
binary. Skip the stop command on a fresh install:

```bash
sudo systemctl stop r3e-leaderboard
sudo install -m 755 ./r3e-leaderboard-linux-amd64.new /root/r3e-leaderboard-linux-amd64
```

Then create the service below or, if it already exists, start it with
`sudo systemctl start r3e-leaderboard`. Back up `/root/cache/` if you want to
preserve the existing data and avoid a fresh fetch after recovery.

## systemd service

Create `/etc/systemd/system/r3e-leaderboard.service` with
`sudo nano /etc/systemd/system/r3e-leaderboard.service`:

```ini
[Unit]
Description=R3E Leaderboard
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=root
WorkingDirectory=/root
ExecStart=/root/r3e-leaderboard-linux-amd64
Restart=always
RestartSec=5
Environment=GOMEMLIMIT=3GiB
Environment=GODEBUG=madvdontneed=1
MemoryHigh=3G

[Install]
WantedBy=multi-user.target
```

`GOMEMLIMIT` is a soft Go runtime memory limit; `MemoryHigh` is a systemd
throttling threshold, not a hard cap. Tune both to the server. Do not also set
`MEMORY_LIMIT_MB` unless you intend it to override `GOMEMLIMIT` in the app.

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now r3e-leaderboard
sudo systemctl status r3e-leaderboard --no-pager
```

After editing an existing unit, reload systemd and restart the service.

## nginx and HTTPS

```bash
sudo apt update
sudo apt install -y nginx certbot python3-certbot-nginx
```

The supplied notes do not include the nginx site configuration or frontend
files. Back up and restore those separately; this Go application only generates
files and does not listen on a port to reverse proxy. Configure nginx to serve
the frontend and its expected cache paths, and ensure the nginx worker can
read those files. In particular, `/root` is normally not traversable by nginx:
use an appropriately accessible publication directory or adjust the deployment
layout rather than exposing `/root`. Preserve the frontend's expected gzip
handling and HTTP headers.

Restore the site configuration to
`/etc/nginx/sites-available/r3e-leaderboards` (for example with
`sudo nano /etc/nginx/sites-available/r3e-leaderboards`), enable it as
appropriate, and check it before reloading:

```bash
sudo ln -s /etc/nginx/sites-available/r3e-leaderboards /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

Only remove the default site if your restored configuration replaces it:

```bash
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl reload nginx
```

Before requesting a certificate, point the domain to the server, allow
HTTP/HTTPS through the firewall, and configure the nginx `server_name`:

```bash
sudo certbot --nginx -d example.com
```

See the separate [nginx dashboard guide](NGINX_DASHBOARD_SETUP.md) for the
optional GoAccess report.

## Swap

Swap is optional and its size depends on available RAM and disk space. Before
creating it, check `swapon --show` and `free -h`; do not overwrite an existing
swap file. The following creates a new 4 GiB file at `/swapfile`:

```bash
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
swapon --show
free -h
```

The filesystem must support swap files; `swapon` will report an error if it
does not. After verifying activation, check `/etc/fstab` and add the following
line **only if it is not already present**:

```bash
grep -F '/swapfile none swap sw 0 0' /etc/fstab
# If absent:
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

To increase an existing `/swapfile` to 8 GiB, first confirm that the system has
enough available memory to disable swap and enough disk space for the new file.
`swapoff` can fail or cause memory pressure; do not continue if it fails.
Then run:

```bash
sudo swapoff /swapfile &&
sudo rm /swapfile &&
sudo fallocate -l 8G /swapfile &&
sudo chmod 600 /swapfile &&
sudo mkswap /swapfile &&
sudo swapon /swapfile
swapon --show
free -h
```

The existing `/etc/fstab` entry remains valid. If recreation fails, repair it
before rebooting.

## Operations and troubleshooting

```bash
sudo systemctl status r3e-leaderboard --no-pager
sudo journalctl -u r3e-leaderboard -n 100 --no-pager
sudo journalctl -u r3e-leaderboard -f
sudo systemctl restart r3e-leaderboard
ps aux | grep '[r]3e-leaderboard'

# Request a full refresh (checked every 60 seconds)
: > /root/cache/refresh_now

# Inspect the binary and nginx
ls -l /root/r3e-leaderboard-linux-amd64
file /root/r3e-leaderboard-linux-amd64
sudo nginx -t
sudo systemctl status nginx --no-pager
sudo ss -tlnp | grep ':80'
curl -I http://127.0.0.1
```

The refresh trigger must be under the service's working directory; see the
[README](../README.md#configuration-and-operations) for targeted refreshes
and busy-fetch behavior. Inspect `cache/status.json` and the journal for
fetch, export, or API discovery errors. To run the binary manually for
diagnosis, stop the service first, run it from `/root`, then stop it with
Ctrl+C and restart the service:

```bash
sudo systemctl stop r3e-leaderboard
cd /root
sudo ./r3e-leaderboard-linux-amd64
sudo systemctl start r3e-leaderboard
```
