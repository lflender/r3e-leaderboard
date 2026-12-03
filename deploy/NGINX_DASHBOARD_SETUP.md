# Nginx traffic dashboard (manual)

A one-off traffic report generated with [GoAccess](https://goaccess.io/) from
the nginx access logs. Run it on the server when you want to look at traffic.

## Generate the report

```bash
sudo apt install -y goaccess
sudo sh -c 'zcat -f /var/log/nginx/access.log* | grep -E "\"GET (/|/index.html)(\?[^ ]*)? HTTP" | goaccess - --log-format=COMBINED --no-progress --ignore-crawlers --unknowns-as-crawlers -o /var/www/html/nginx-dashboard.html'
```

What it does:

- Reads the live `access.log` and all rotated logs (plain and gzipped).
- Keeps only front-page loads (`GET /` or `/index.html`), so JSON cache
  fetches and scanner probes do not inflate the numbers.
- Drops known crawlers and unidentified user agents.
- Writes the report into the web root.

Add `--ignore-ip=YOUR.IP` to exclude your own visits.

## View it, then remove it

Open `https://r3e-leaderboards.info/nginx-dashboard.html`.

The report has **no password** and contains visitor IP addresses. Anyone with
the link can read it, so delete it when you are done:

```bash
sudo rm /var/www/html/nginx-dashboard.html
```

## Reading the numbers

Unique visitors are counted per IP, user agent and day, so the figure is an
upper bound: mobile users changing IPs count more than once, and bots that
fake a browser still get through. PostHog undercounts instead, because ad
blockers and browser tracking protection block it. The real figure lies
between the two.

## Troubleshooting

- Page not found: check `ls -l /var/www/html/nginx-dashboard.html`. If the file
  exists, nginx serves from another folder; check `root` in the site config.
- Empty report: your frontend may use entry URLs other than `/`. Adjust the
  `grep` pattern.
