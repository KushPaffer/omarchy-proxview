# ProxView for the Omarchy bar

A server icon in the Omarchy bar that watches your Proxmox server. It stays
in the bar's own color while all is well, turns the theme's accent under
heavy load or with a failed service, and the urgent color when something is
critical or the server can't be reached. Click it for a small overview
like Omarchy's own popups: CPU and temperature, memory, VMs and containers,
what's wrong, and every node of your cluster (a standalone
server shows as its one node); right-click it to open
[ProxView](https://github.com/KushPaffer/proxview), the full dashboard.

![ProxView, which the icon opens](preview.png)

## Install

The icon reads the server through the ProxView app, so install that first
and connect your server in its window. This builds release
[v0.2.0](https://github.com/KushPaffer/proxview/releases/tag/v0.2.0) at its
exact commit, and stops before building if that checkout fails, so what you
build is what was reviewed:

```sh
git clone https://github.com/KushPaffer/proxview &&
  git -C proxview checkout --detach 2fe6d690f8e36b0427983c30c3fe0d8becf509d0 &&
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
| Accent | CPU ≥ 75 %, memory ≥ 85 %, CPU ≥ 75 °C, storage ≥ 85 % full, a failed service, or SSH unavailable |
| Urgent | CPU ≥ 90 %, memory ≥ 92 %, CPU ≥ 85 °C, graphics ≥ 90 °C, storage ≥ 95 % full, or the server is down |
| Faded | ProxView isn't set up yet |

The icon asks `proxview status --json` every 15 seconds.

## Remove

```sh
omarchy plugin remove kushpaffer.proxview
```
