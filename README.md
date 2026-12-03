# ProxView for the Omarchy bar

A server icon in the Omarchy bar that watches your Proxmox server. It stays
in the bar's own color while all is well, turns the theme's accent under
heavy load, with a failed service, or on a power cut, and the urgent color
when something is critical or the server can't be reached. Click it for a
small overview like Omarchy's own popups: CPU and temperature, memory, VMs
and containers, the UPS, what's wrong, and every node of your cluster (a standalone
server shows as its one node); right-click it to open
[ProxView](https://github.com/KushPaffer/proxview), the full dashboard.

![ProxView, which the icon opens](preview.png)

## Install

The icon reads the server through the ProxView app, so install that first
and connect your server in its window. This builds release
[v0.4.3](https://github.com/KushPaffer/proxview/releases/tag/v0.4.3) at its
exact commit, and stops before building if that checkout fails, so what you
build is what was reviewed:

```sh
git clone https://github.com/KushPaffer/proxview &&
  git -C proxview checkout --detach b8ee1e5a836fd96b5081b72239b7d3c4e3c39887 &&
  proxview/bin/install
```

Then add the icon:

```sh
omarchy plugin add https://github.com/KushPaffer/omarchy-proxview --enable
```

ProxView only reads: a Proxmox API token with the `PVEAuditor` role, and
optionally an SSH key that can run one read-only script for temperatures,
graphics load, and services. Details are in the
[ProxView README](https://github.com/KushPaffer/proxview#how-it-reads-the-server).

## Levels

| Color | When |
| --- | --- |
| Bar color | all is well |
| Accent | CPU ≥ 75 %, memory ≥ 85 %, CPU ≥ 75 °C, storage ≥ 85 % full, a failed service, SSH unavailable, or a UPS on battery (power cut) |
| Urgent | CPU ≥ 90 %, memory ≥ 92 %, CPU ≥ 85 °C, graphics ≥ 90 °C, storage ≥ 95 % full, a UPS battery low, or the server is down |
| Faded | ProxView isn't set up yet |

The icon asks `proxview status --json` every 15 seconds.

## Remove

```sh
omarchy plugin remove kushpaffer.proxview
```
