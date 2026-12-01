# ProxView for the Omarchy bar

A server icon in the Omarchy bar that watches your Proxmox server. It stays
in the bar's own color while all is well, turns the theme's accent under
heavy load or with a failed service, and the urgent color when something is
critical or the server can't be reached. Hover it for CPU, temperature,
memory, graphics, VMs and containers, and what's wrong; click it to open
[ProxView](https://github.com/KushPaffer/proxview), the full dashboard.

![ProxView, which the icon opens](preview.png)

## Install

The icon reads the server through the ProxView app, so install that first
and connect your server in its window. This builds release
[v0.1.0](https://github.com/KushPaffer/proxview/releases/tag/v0.1.0) at its
exact commit, and stops before building if that checkout fails, so what you
build is what was reviewed:

```sh
git clone https://github.com/KushPaffer/proxview &&
  git -C proxview checkout --detach dcf0e282b91fa5efdb9ac20423e2236655b89383 &&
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
