---
layout: post
title: "SmartRSS for Linux Is Now on Flathub"
author: "Vinson Guo"
categories: [apps, rss, smartrss, linux]
image: assets/img/smartrss/flathub/desktop_01.png
---

**SmartRSS for Linux** is now officially available on **Flathub**, with native builds for both **x86_64** and **ARM64 (`aarch64`)**.

<p style="text-align: center;">
  <img src="{{ site.github.url }}/assets/img/smartrss/flathub/desktop_01.png" alt="SmartRSS on Linux Desktop" style="max-width: 100%; height: auto; border-radius: 12px; box-shadow: 0 4px 12px rgba(0,0,0,0.12);">
</p>

## How to Install SmartRSS on Linux

You can install SmartRSS directly from Flathub or via the command line:

* **Flathub**: [Download SmartRSS on Flathub](https://flathub.org/en/apps/io.github.vinsonguo.SmartRSS)
* **Terminal**:

```bash
flatpak install flathub io.github.vinsonguo.SmartRSS
flatpak run io.github.vinsonguo.SmartRSS
```

## Switching from GitHub Releases

If you are currently using the portable build from GitHub Releases, I recommend switching to the Flathub version so future updates arrive automatically. Before switching, export your subscriptions and settings from **Settings → Import & Export** to bring everything over cleanly.

{% include smartrss-download.html %}
