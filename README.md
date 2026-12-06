# caltrans-snaps 📷🚗

<p align="center"><img src="web/logo.png" width="110" alt="Sac Valley Cams — lens looking down a valley road"></p>

Continuous local recording of Caltrans traffic cameras into a rolling
**30-day rolling HLS archive** (retention is one config line — raise it when
you add disks), with a GitHub Pages front-end. Starting region:
the **SR-70 corridor + SR-99 (Oroville · Yuba City · Marysville)** — an area
no public traffic-cam archive covers yet.

Architecture credit: the recorder pattern (ffmpeg copy-mode segments,
auto-reconnect on Caltrans's periodic 404s) and the Caltrans **ArcGIS CCTV
API** data source were inspired by
[Freeway-Snapshot/traffic-camera-archive](https://github.com/Freeway-Snapshot/traffic-camera-archive)
(an S3/AWS-oriented project without a license — this is an independent
implementation retargeted at local storage + Cloudflare Tunnel serving).

## ⚠️ Service notice — rate-limited by Caltrans (since 2026-11-23 08:14 PST)

All recording is **paused**. Since 08:14 PST on Nov 23 the Caltrans video edge
(`wzmedia.dot.ca.gov`) has been silently dropping every TCP connection from the
residential IP this archive runs on — while Caltrans' other hosts work fine and
the very same streams play normally from elsewhere (verified via an external
relay). That's a targeted IP block, not an outage: ~49 simultaneous HLS streams
(~60 segment requests/s sustained) from one home address is exactly the
signature their edge abuse-filtering drops. This is the second such block
(the first cleared by itself the same day).

**What this does and doesn't mean:**
- The cameras are fine — feeds play worldwide.
- The archive is fine — everything recorded through **07:00 PST Nov 23** stays
  browsable and exportable, and the whole 30-day window is unaffected.
- The recording gap is honest: nothing after 08:00 PST Nov 23 until the block
  clears; the recorder appends around gaps, so nothing is corrupted.
- The recorder service is **deliberately stopped** while blocked — retrying
  only prolongs a firewall block. On resume it walks cameras back in one by
  one (5 s apart) to avoid instantly tripping the filter again.

Caltrans District 3 has been contacted with a whitelist/usage request. When
access returns: one `curl` test, then `systemctl start caltrans-snaps`.

## How it works

```
Caltrans HLS feeds ──► src/snaps (1 ffmpeg per camera, copy-mode, no transcoding)
                          │  one session per clock hour → seekable HLS playlist
                          ▼
        /mnt/8tb/caltrans-snaps/hls/<camera>/<YYYY-MM-DD>/<HH>/
            index.m3u8 · a0_000.ts … · thumb.jpg      (+ status/ heartbeats)
                          │
   Caddy file_server :8090 ──► Cloudflare Tunnel (no open ports, free HTTPS)
                          │
        GitHub Pages site (web/) → https://www.sacvalleycams.com  ← canonical
          (custom domain via web/CNAME; DNS: www CNAME→adesas.github.io grey-cloud
           so GitHub issues TLS; apex proxied to tunnel, Caddy 301s it to www;
           GitHub 301s old adesas.github.io/caltrans-snaps links automatically)
          county/camera picker + 🗺 map, day+hour scrubber, clip/hour export,
          per-camera SEO landing pages (/cams/<id>/, built by scripts/build_seo_pages.py),
          "Request a county" → GitHub Issue
```

- Caltrans feeds 404 every ~20–30 min (normal). The recorder restarts with
  capped backoff and **appends** new segments to the hour's playlist
  (`append_list`, per-attempt segment prefix) so mid-hour drops don't clobber
  earlier footage. Gaps in the archive = downtime only.
- A retention thread deletes hour-directories older than `retention_hours`.

## Current camera set (49 recording · 22 offline)

| Route | Cameras |
|---|---|
| SR-70 | Hwy 70 at Ramirez (Yuba City) · Hwy 70wo Cox Ln (Oroville) · ~~Hwy 70 at Feather River (Marysville)~~ · ~~Hwy 70 at Saddleback (Marysville)~~ |
| SR-99 | Hwy 99 at Fruitridge (Sacramento) · Hwy 99 at Hwy 162 (Oroville) · Hwy 99 at Hwy 32 1 (Chico) · Hwy 99 at Hwy 32 2 (Chico) · Hwy 99 at Hwy 5 1 (Sacramento) · Hwy 99 at Hwy 5 2 (Sacramento) · Hwy 99 at Martin Luther King (Sacramento) · Hwy 99 at Neal (Durham) · Hwy 99 at Riego NB (Nicolaus) · Hwy 99 at Skyway 1 (Chico) · Hwy 99 at Southgate 1 (Chico) · Hwy 99 at Southgate 2 (Chico) · ~~Hwy 99 at Calvine (Elk Grove)~~ · ~~Hwy 99 at Dillard (Elk Grove)~~ · ~~Hwy 99 at Florin Rd JSO SAC99 NB 1 (SR99 at Florin Rd)~~ · ~~Hwy 99 at Florin Rd JSO SAC99 NB 2 (SR99 at Florin Rd)~~ · ~~Hwy 99 at Sheldon (Elk Grove)~~ · ~~Hwy 99 at Twin Cities (Galt)~~ |
| I-5 | Hwy 5 at 43rd Ave (Sacramento) · Hwy 5 at Hwy 50 (Sacramento) · Hwy 5 at Hwy 80 (Sacramento) · Hwy 5 at Richards (Sacramento) · ~~Hwy 5 at Airport (Sacramento)~~ · ~~Hwy 5 at Arena Blvd 1 (Sacramento)~~ · ~~Hwy 5 at Arena Blvd 2 (Sacramento)~~ · ~~Hwy 5 at Cosumnes (Sacramento)~~ · ~~Hwy 5 at Elk Grove (Elk Grove)~~ · ~~Hwy 5 at Florin (Sacramento)~~ · ~~Hwy 5 at Laguna NB (Elk Grove)~~ · ~~Hwy 5 at Laguna SB (Sacramento)~~ · ~~Hwy 5 at P St (Sacramento)~~ · ~~Hwy 5 at Twin Cities (Elk Grove)~~ |
| I-80 | Hwy 80 at 51/80 Split (North Highlands) · Hwy 80 at Antelope (Citrus Heights) · Hwy 80 at Bryte Bend (Sacramento) · Hwy 80 at JCT244 EB (Sacramento) · Hwy 80 at Northgate (Sacramento) · Hwy 80 at Norwood (Sacramento) · Hwy 80 at Reed (West Sacramento) · Hwy 80 at Truxel (Sacramento) · Hwy 80 at Watt (North Highlands) · Hwy 80 at West Capitol (West Sacramento) · ~~Hwy 80 at Chiles (Davis)~~ · ~~Hwy 80 at Enterprise (West Sacramento)~~ · ~~Hwy 80 at Greenback (Sacramento)~~ · ~~Hwy 80 at Raley (Sacramento)~~ |
| US-50 | *(1 cam per POC site; 15th St added via [issue #1](https://github.com/adesas/caltrans-snaps/issues/1))* Hwy 50 at Bradshaw Rd 1 (Sacramento) · Hwy 50 at E Bidwell St SAC50 WB 1 (Folsom) · Hwy 50 at Folsom Blvd SAC50 WB 1 (Folsom) · Hwy 50 at Hazel OC JEO WB 1 (Rancho Cordova) · Hwy 50 at Manlove POC 1 (Sacramento) · Hwy 50 at Mather Field EB 1 (Sacramento) · Hwy 50 at Mayhew Rd 1 (Sacramento) · Hwy 50 at Prairie City (Folsom) · Hwy 50 at Routier Rd JWO 1 (Sacramento) · Hwy 50 at Sunrise Blvd OC JWO WB 1 (Rancho Cordova) · Hwy 50 at White Rock POC EO 1 (Rancho Cordova) · Hwy 50 at Zinfandel Dr EB 1 (Rancho Cordova) · US-50 at 15th St (Sacramento) |
| SR-51 | Hwy 51 at Arden (Sacramento) · Hwy 51 at E St (Sacramento) · Hwy 51 at El Camino Ave (Sacramento) · Hwy 51 at Exposition Blvd (Sacramento) · Hwy 51 at Hwy 160 1 (Sacramento) · Hwy 51 at N St (Sacramento) · Hwy 51 at T St (Sacramento) · Hwy 51 at Watt (Sacramento) |

Tier 2 (added 2026-10-14): the US-50 signalised-intersection POC sites
(Mather/Mulford/La Gama had high-profile fatal T-bones) record one camera
each — all three per site would triple bandwidth for near-identical coverage.
At Mayhew the `Mayhew Rd WO 1` feed was 404 at add time, so the healthy
`Mayhew Rd 1` sibling is recorded instead.

Marking a camera `offline: true` in the config skips it in the recorder but
keeps its history browsable on the site (shown greyed with an *offline* tag);
drop the flag to resume recording.

Regenerate/expand anytime (selection = route preference, distance from an
anchor, demotions, explicit include/exclude):

```bash
make catalog          # or python -m snaps.catalog --help
# grow to all of the 4 counties later:
PYTHONPATH=src python3 -m snaps.catalog --counties Butte Yuba Sutter Sacramento \
  --near 39.5124,-121.5417 --prefer-route SR-70 --limit 147 ... && git commit
```

`hls_url` patterns are stable; a daily catalog refresh is optional
(`url_refresh_hours`). Stream health: the two Yuba feeds (Feather River,
Saddleback) were 404 at testing time and are now marked `offline: true`
(recorder skips them); re-enable by removing the flag when Caltrans restores
them — watch `status/*.json`.

## Storage / bandwidth budget (measured on this machine)

Measured per-camera: **~300–450 kbps**, 720×480 H.264 → **~4.3 GB/camera/day**.

| Scope | /day | 30 days | fits in ~7.2 TB free? |
|---|---|---|---|
| 58 cams recording (today, 12 offline) | ~249 GB | **~7.4 TB** | **tight/no** — measured load is running lower (~1.6–2 GB/cam/day vs 4.3 budgeted), but watch `df`; plan one 4 TB drive (~$90) or trim retention to ~27 d |
| + the 12 dead feeds recovering | ~300 GB | ~9 TB | needs the extra drive |
| everything @ 90 days | ~300 GB | ~27 TB | needs a ~26 TB array (or per-camera retention) |
Disk write load ~5 MB/s, RAM ~80 MB/ffmpeg proc — nothing on this box is a
constraint (16 cores / 46 GB).

**Bandwidth:** 10 cams ≈ 4 Mbps sustained; 147 ≈ **~60 Mbps (~19 TB/month)** —
check your ISP cap before scaling out.

**Caltrans policy note:** their conditions of use flag "bulk streaming (10+
simultaneous) requires written agreement". At 10 you're borderline-by-design;
if you scale to counties-wide coverage, consider emailing Caltrans District 3
for blessing.

## Run it

```bash
# one-off recording session (foreground):
make run                     # writes to storage_root in config/cameras.yaml

# permanent service:
sudo apt install caddy       # file server for HLS
make install-service         # systemd unit: caltrans-snaps
systemctl status caltrans-snaps

# serving via Cloudflare (no router ports opened):
cloudflared tunnel create caltrans-media
#   → deploy/cloudflared-config.example.yml + deploy/Caddyfile
caddy run --config deploy/Caddyfile &
cloudflared tunnel --config /etc/cloudflared/config.yml run &
```

## Website (GitHub Pages)

1. Create the GitHub repo, push, enable Pages (**Actions** deploy on every
   `web/**` push — see `.github/workflows/pages.yml`).
   **Custom domain** (live: `https://www.sacvalleycams.com`): bind it via
   `web/CNAME`; DNS = `www` CNAME → `adesas.github.io` with Cloudflare proxy
   **OFF** (grey cloud — GitHub must issue its own TLS cert), apex proxied to
   the tunnel where Caddy 301s everything to `www` (one canonical host). GitHub
   then 301s any old `adesas.github.io/caltrans-snaps/...` links to the domain,
   so early shares/backlinks keep working. `canonical`, `og:url`, sitemap and
   robots all point at `https://www.sacvalleycams.com/`.
   **Custom domain** (live: `https://www.sacvalleycams.com`): bind it via
   `web/CNAME`; DNS = `www` CNAME → `adesas.github.io` with Cloudflare proxy
   **OFF** (grey cloud — GitHub must issue its own TLS cert), apex proxied to
   the tunnel where Caddy 301s everything to `www` (one canonical host). GitHub
   then 301s any old `adesas.github.io/caltrans-snaps/...` links to the domain,
   so early shares/backlinks keep working. `canonical`, `og:url`, sitemap and
   robots all point at `https://www.sacvalleycams.com/`.
2. Edit `web/config.js`: set `MEDIA_BASE` to your tunnel hostname
   (e.g. `https://media.example.com`) and `REPO` to `you/caltrans-snaps`.
3. The site reads `web/cameras.json` (generated by `make catalog`), shows a
   camera rail with live thumbnails, a day + hour scrubber (green = recorded),
   and an hls.js player. **🗺 Camera map** (header button, or deep-link `#map`)
   opens a full-screen Leaflet map — one route-coloured pin per camera (grey
   dashed = offline feed), markercluster over the dense metro areas,
   dark-filtered OSM tiles; every popup carries the latest thumbnail and a
   *Watch this camera* button that closes the map and loads that feed.
   **Export** downloads the whole hour or a clip from
   the playhead: the browser fetches the hour's `.ts` segments and joins them
   into one MPEG‑TS file (plays in VLC; `ffmpeg -i x.ts -c copy out.mp4` to
   remux) — zero backend, no transcoding. Export names carry exact
   wall-clock times (`…_180526-181030.ts`); an optional `x.clock.vtt` sidecar
   (deliberately not auto-paired by players — load it from the subtitle menu)
   shows the clock while playing. The player also overlays a live recording
   wall-clock on the video. **Request a county** opens a prefilled GitHub
   Issue.
4. Wall-clock accuracy: new recordings carry `#EXT-X-PROGRAM-DATE-TIME` tags,
   so the clock stays exact even across mid-hour reconnect gaps (repaired
   retroactively by `scripts/repair_playlists.py`, which also rebuilds any
   hour whose playlist drifted from the segments on disk).

### Usage / access report (localhost-only)

Caddy logs every media request as JSON (`logs/access.log`, rotated 20 MiB ×14);
behind cloudflared the real visitor IP comes from `Cf-Connecting-Ip` /
`X-Forwarded-For`. A systemd timer runs `scripts/usage_report.py` every minute,
which groups traffic per client IP and flags **exports** (≥15 segments of one
hour within 60 s, or a `.vtt` fetch). View it on the recording box at
`http://localhost:8090/admin/usage.html` — Caddy serves `/admin/*` only to
direct localhost connections; anything through the tunnel gets 403.

```bash
sudo cp deploy/caltrans-usage.{service,timer} /etc/systemd/system/
sudo systemctl daemon-reload && sudo systemctl enable --now caltrans-usage.timer
```

## Repo layout

```
src/snaps/     catalog.py (ArcGIS selection) · recorder.py · retention.py · main.py
config/        cameras.yaml  (recorder config; generated, hand-editable)
web/           static GitHub Pages site + cameras.json
deploy/        systemd units (recorder, usage timer) · Caddyfile · cloudflared example
scripts/       usage_report.py (per-IP usage/export report) · repair_playlists.py · build_seo_pages.py (SEO landing pages + sitemap + og-cover from real footage) · measure_latency.py · setup-tunnel.sh
legacy_snapshots/  old still-image experiments (not part of the system)
```

## Ideas / roadmap

- Incident-of-the-day highlights + still exports (`ffmpeg -ss` from hour dirs)
- "Request a county" triage → `make catalog --counties X && git push`
- Watcher that pings you when `status/*.json` shows `consecutive_failures > 5`
- Optional: mirror interesting hours to object storage (R2/B2) for permanence
