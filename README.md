# 📺 NovaTV — Free & Local Live TV

A single-file browser app to watch **free and local live TV** (US & UK) — no installs, no dependencies to build. Pure HTML/CSS/JS + [hls.js](https://github.com/video-dev/hls.js).

🔴 **Live demo:** https://apps.mahdi-nmoghadasi.com/tv

## Features
- US & UK channels from the public **[iptv-org](https://github.com/iptv-org/iptv)** catalog
- **Health-checked streams** — only channels that actually play are shown (verified via hls.js)
- 📍 **Local** filter (US broadcast affiliates by call sign, with network badges: CBS/ABC/NBC/FOX…)
- ⭐ **Favorites** (saved in your browser), search, category chips
- On-screen **remote** (D-pad, number pad, volume/channel), keyboard shortcuts
- **Picture-in-Picture**, **Cast** (Chromecast/AirPlay), and a **2nd-screen** window for two TVs
- Mobile-responsive with touch controls

## Run
Just open `index.html` in a browser, or serve the folder:
```bash
python3 -m http.server 8080   # then open http://localhost:8080
```
Needs internet (it pulls the live channel list and streams).

## Notes
- Stream availability for free IPTV varies; geo-blocked/offline ones are filtered out.
- On an **HTTPS** host, browsers block HTTP-only streams (mixed content), so you'll see fewer channels than over plain HTTP.

## Tech
Vanilla JS · hls.js · iptv-org public API. No build step.
