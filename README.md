# VOIDSTRIKE — Free Web Mirror

Static mirror of the VOIDSTRIKE Android install website. It is hosted free on GitHub Pages so the page and APK download stay online when the development PC is off.

- **Site:** https://voidstrike.rweb.site/
- **GitHub Pages mirror:** https://dasarisrisathya0-pixel.github.io/ (redirects to the custom domain)
- **APK:** https://voidstrike.rweb.site/VOIDSTRIKE.apk (857,275 bytes, SHA-256 `606902E9B677A1EB1E3588B37CF6AE8DF656C7BC55849DB056A2FE9BB1E619B5`)
- **Game:** neon twin-stick survival with solo, Duo Ops, 1v1 duels, friends and ship customization
- **Offline:** the APK bundles the full solo game and runs with no server
- **Online:** accounts and online matches use the VOIDSTRIKE hub on the PC while it is running
- **Custom domain:** https://voidstrike.rweb.site/ (live; PR katorlys/rweb.site#330 pending merge)
- **Preview:** https://voidstrike.rweb.site/preview.jpg

The page has no server-side code. It is generated from the main VOIDSTRIKE project by `tools/make-static-site.js` and published from this repository's `main` branch. After `voidstrike.rweb.site` is active, keep a root `CNAME` file containing that domain when regenerating the mirror.
