# VOIDSTRIKE — Free Web Mirror

Static mirror of the VOIDSTRIKE Android install website. It is hosted free on GitHub Pages so the page and APK download stay online when the development PC is off.

- **Site:** https://voidstrike.rweb.site/
- **GitHub Pages mirror:** https://dasarisrisathya0-pixel.github.io/ (redirects to the custom domain)
- **APK:** https://voidstrike.rweb.site/VOIDSTRIKE.apk (1,021,115 bytes, SHA-256 `F15578CB629085C5504E8A7F948B1D8141FB332D1FBD20184A309E4071DB78BD`, build 1.0.7 / versionCode 8)
- **Game:** neon twin-stick survival with solo, 2-player Open World co-op (tasks, roles, wingmen, extraction), Duo Ops, 1v1 duels, friends and ship customization
- **Offline:** the APK bundles the full solo game and solo Open World, and runs with no server
- **Online:** accounts, Open World co-op, Duo Ops and 1v1 use the VOIDSTRIKE hub on the PC while it is running
- **Custom domain:** https://voidstrike.rweb.site/ (live; rweb.site PR katorlys/rweb.site#330 merged)
- **Preview:** https://voidstrike.rweb.site/preview.jpg

The page has no server-side code. It is generated from the main VOIDSTRIKE project by `tools/make-static-site.js` and published from this repository's `main` branch. The root `CNAME` file keeps the custom domain active; the build script preserves it on rebuild.
