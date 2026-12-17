# SPF [SPACE PILOT COMBAT] — Free Web Mirror

Static mirror of the SPF Android install website. It is hosted free on GitHub Pages so the page, screenshots, preview image and APK download stay online when the development PC is off.

- **Site:** https://voidstrike.rweb.site/
- **GitHub Pages mirror:** https://dasarisrisathya0-pixel.github.io/ (redirects to the custom domain)
- **APK:** https://voidstrike.rweb.site/VOIDSTRIKE.apk (1,447,099 bytes, SHA-256 `250A7926AD4871B0BF6E97057B499BC93D04C8F5732E075D65DEFBB15FE28DE9`, build 1.1.0 / versionCode 9, package `com.voidstrike.app`, same signing certificate as 1.0.7)
- **Game:** cinematic twin-stick space combat with Solo, infinite Open World (live star map, anomaly signals, raider aces, warp progression), 2-player Duo Ops and 1v1 duels, permanent squads and guild levels, six fighter frames, 12 avatar colors and nine emblems
- **Offline:** the APK bundles the full solo game and Offline Open World and runs with no server; this site and the APK download work with the PC off
- **Online:** accounts, friends, squads, rooms and online matches reach the SPF hub on the PC over the internet (current hub URL published in `hub.json`, Cloudflare quick tunnel; PC must be on). Online rooms support one host + one guest; raider ace AI pilots provide hostile-pilot combat in Open World.
- **Updates:** 1.1.0+ checks `version.json` on launch, prompts when a newer versionCode is published, downloads the APK and opens the Android installer. Builds before 1.1.0 need one manual install of 1.1.0 first.
- **Custom domain:** https://voidstrike.rweb.site/ (live; `CNAME` keeps the domain active)
- **Preview:** https://voidstrike.rweb.site/preview.jpg

`hub.json` and `version.json` are published app configuration files (current public hub URL and latest version metadata). They intentionally contain no account, session, keystore or certificate data. Never commit `server-data.json`, backups, `.certs/`, keystore files or tunnel logs to this repository.

The page has no server-side code. It is generated from the main SPF project by `tools/make-static-site.js` and published from this repository's `main` branch. The root `CNAME` file keeps the custom domain active; the build script preserves it, `hub.json`, `version.json` and `README.md` on rebuild.
