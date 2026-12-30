---
layout: post
title: "SmartRSS for Windows Is Now on the Microsoft Store"
author: "Vinson Guo"
categories: [apps, rss, smartrss, windows]
image: assets/img/smartrss/2026/desktop_03.png
---

**SmartRSS for Windows** is now officially available on the **Microsoft Store**.

Previously, Windows users had to manually download and extract `Release.zip` from GitHub Releases for every update. Moving to the Microsoft Store brings automatic background updates, clean installation and uninstallation, and a much smoother experience out of the box.

<p style="text-align: center;">
  <img src="{{ site.github.url }}/assets/img/smartrss/2026/desktop_03.png" alt="SmartRSS on Windows Desktop" style="max-width: 100%; height: auto; border-radius: 12px; box-shadow: 0 4px 12px rgba(0,0,0,0.12);">
</p>

## How to Get SmartRSS on Windows

You can install SmartRSS using either of these two official channels:

* **Microsoft Store**: [Download SmartRSS from the Microsoft Store](https://apps.microsoft.com/detail/9n4b5dxrkrm7)
* **winget (Windows Package Manager)**:

```powershell
winget install --id 9N4B5DXRKRM7 --source msstore
```

## Switching from GitHub Releases

If you are currently using the portable build from GitHub Releases, I recommend switching to the Microsoft Store or `winget` version so you receive future updates automatically. Before switching, you can export your subscriptions and settings from **Settings → Import & Export** to bring everything over cleanly.

<div class="app-download-section">
  <h3>📱 Download SmartRSS</h3>
  <p>Available on iOS, Android, macOS, Windows, and Linux</p>
  <div class="download-buttons">
    <a href="https://apps.apple.com/app/smartrss-ai-rss-reader/id6749771900" class="download-btn">
      <span class="btn-icon">🍎</span>
      Download for iOS/macOS
    </a>
    <a href="https://play.google.com/store/apps/details?id=com.vinsonguo.flutter_rss_reader" class="download-btn">
      <span class="btn-icon">🤖</span>
      Download for Android
    </a>
    <a href="https://apps.microsoft.com/detail/9n4b5dxrkrm7" class="download-btn">
      <span class="btn-icon">💻</span>
      Download for Windows
    </a>
    <a href="https://github.com/VinsonGuo/SmartRSS-Linux/releases" class="download-btn">
      <span class="btn-icon">🐧</span>
      Download for Linux
    </a>
  </div>
</div>
