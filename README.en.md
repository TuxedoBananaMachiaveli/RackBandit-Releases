<img src="icone.png" width="128" alt="Rack Bandit icon: a masked raccoon">

[Français](README.md) · **English**

# Rack Bandit for Mac

A dashboard for your services and a network toolbox, made for people who run a homelab.

**[Download the latest version](https://github.com/TuxedoBananaMachiaveli/RackBandit-Releases/releases)**: macOS 15 or later, Apple silicon or Intel. The app is available in English and French.

## Installation

1. Open the downloaded `.dmg` file.
2. Drag **Rack Bandit** to **Applications**, then open the app.
3. Allow access to your **local network**: without it, the app can't see any devices.

The app is signed and notarized by Apple. This is a pre-release: export a backup from time to time (Settings → Data).

## What the app connects to

Your services and settings stay on your Mac. Some tools rely on outside services, which can then see your public IP address:

- **Speed Test:** the server you choose: Cloudflare by default, a public LibreSpeed server (Sharktech, Clouvider, Turris, GARR) or your own.
- **Internet Quality:** Apple's servers, using the tool built into macOS.
- **Racks:** GitHub, to download the photo of devices picked from the brand catalog. You can turn it off for each device.
- **Updates:** GitHub, once a day, to find out whether a new version exists. You can turn this off in Settings.
- **Team (optional):** your company's own Rack Bandit server and, if it uses one, its SSO sign-in page. This server isn't publicly available yet.
- **Installations (optional):** Homebrew and GitHub.
- **Ping, Route, DNS and Ports:** the addresses you test.
- **Domain, and Full Audit with a domain:** Cert Spotter or crt.sh, which also receive the domain name you look up.

Only scan networks and domains you are authorized to test.

## Found a problem? Have an idea?

Post it in [Issues](https://github.com/TuxedoBananaMachiaveli/RackBandit-Releases/issues), in English or French. That page is public: don't include passwords, private addresses or scan reports.

---

This repository only contains the downloads, not the source code.
