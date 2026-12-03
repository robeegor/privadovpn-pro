<h1 align="center">Privadovpn Pro - Privacy and VPN Client on Windows 10/11</h1>

<p align="center"><i>Privadovpn Pro is a VPN client and privacy suite that pairs WireGuard and OpenVPN with a kill switch, split tunneling, and ad blocking. It is built for people who work remotely, join public Wi-Fi, or simply want their daily browsing to leave less of a trail on Windows.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-ff8c00?style=flat&labelColor=161b22" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Privadovpn Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://robeegor.github.io/privadovpn-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Privadovpn Pro

Privadovpn Pro is a desktop VPN and privacy suite from Privadovpn, built for Windows 10 and 11. Unlike a bare VPN toggle, it bundles two protocol stacks (WireGuard and OpenVPN), a kill switch that holds the line if the tunnel drops, split tunneling that decides which apps use the VPN and which go direct, and an ad blocker that filters requests at the system level.

The program was made for the everyday messiness of remote work: a laptop that hops between home broadband, hotel Wi-Fi, and a cafe hotspot in the same week. It sits in the system tray, connects before the rest of your apps reach the network, and hands traffic to the tunnel without asking you to reconfigure browsers or command-line tools. Files and apps keep working; they just travel a longer, quieter route.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 version 1809 (64-bit) | Windows 11 22H2 or later |
| CPU | Dual-core 1.6 GHz | Quad-core 2.4 GHz or better |
| RAM | 2 GB | 4 GB or more |
| Network | 10 Mbps connection | 50 Mbps or faster |
| Storage | 200 MB free space | 500 MB free space |
| Protocol | OpenVPN (TCP/UDP) | WireGuard for lower overhead |

## What It Does

* Encrypts all outbound traffic through a WireGuard or OpenVPN tunnel.
* Cuts internet access the moment the tunnel drops, unless the kill switch is disabled.
* Routes selected apps or IP ranges outside the VPN through split tunneling rules.
* Filters ad and tracker requests on every browser tab using the built-in blocker.
* Remembers Wi-Fi networks and reconnects automatically when you join one you trust.
* Shows live upload, download, and latency readings while a session is active.

## Why It's Useful

Public Wi-Fi is the obvious case. Airport, hotel, and coffee shop networks still hand out unencrypted traffic to anyone on the same subnet, and a login page over that network is readable by a stranger with the right tool. Privadovpn Pro turns the connection into a private tunnel before your browser, mail client, or chat app sends a byte, and the kill switch means a dropped connection does not quietly fall back to the open network.

Remote work mixes networks that should stay separate. Split tunneling lets you keep a corporate VPN for work apps while your personal browser and game launcher go direct, or the reverse. You decide per app instead of per session, which removes a lot of manual toggling throughout the day.

The ad blocker is the quieter benefit. It filters trackers at the system level, so pages load with less junk and fewer third-party calls, even in apps that do not ship an ad blocker of their own. It is not a replacement for a browser extension, but it covers the parts of your machine a browser extension never sees.

## Getting Started

1. Download the Privadovpn Pro installer from the vendor site and run it, accepting the Windows network adapter prompt when it appears.
2. Open the app from the Start menu or tray icon and sign in with your Privadovpn account.
3. Open Settings > General and turn on "Launch at startup" so the client is running before other apps reach the network.
4. On the main screen, pick WireGuard as the protocol and press Connect.
5. Open Settings > Kill Switch and enable it, then connect once more and confirm the dashboard shows your encrypted IP.
6. Visit a plain "what is my IP" page in a browser and check that the address belongs to the VPN server, not your home provider.

## Common Tasks

**Connect to a server near you.** Open the server list, sort by ping, and pick the closest location. Press Connect and wait for the status dot to turn green before opening anything sensitive.

**Keep one app off the VPN.** Open Settings > Split Tunneling, choose "Exclude selected apps," and add the executable you want routed directly. Save the rule, reconnect, and that app will use your normal connection while everything else stays tunneled.

**Block ads across the system.** Go to Settings > Ad Blocker, enable the filter list, and choose whether to update it automatically. Toggle it off temporarily from the same screen if a site misbehaves.

**Reconnect automatically on a trusted Wi-Fi network.** In Settings > Auto-Connect, add the network name and pick the server you prefer. The client will establish the tunnel as soon as Windows joins that network.

## FAQ

### Does Privadovpn Pro work if my network blocks WireGuard?

Yes. Switch the protocol to OpenVPN over TCP port 443 in Settings > Protocol. That combination is harder for restrictive networks to block, at some cost to speed.

### Can I use split tunneling with apps installed outside Program Files?

Yes. The exclusion list accepts any executable path, including portable apps on a secondary drive. Point it at the .exe and save the rule.

### What happens to my traffic if the VPN server stops responding?

With the kill switch enabled, Windows network access is cut until the client restores the tunnel or you turn the kill switch off. Without it, traffic falls back to your normal connection.

### Does the ad blocker filter traffic inside the VPN tunnel?

Yes. Filtering happens on the local adapter before the traffic enters the tunnel, so it applies to pages fetched through the VPN as well as direct connections.

## Notes

Privadovpn Pro is a product of Privadovpn. Windows is a trademark of Microsoft Corporation. WireGuard and OpenVPN are the property of their respective projects. Features and system requirements may change between releases.