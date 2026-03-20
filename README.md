# App Download Portal (HTML/CSS/JS)

A responsive, high-tech looking mini "app store" page for clients to download APK and install iOS apps via plist manifest.

## How to use
1. Open `index.html` in a browser (or host these files on your server).
2. Put your files in the `downloads/` folder and update links in `app.js`.

## iOS note (important)
iOS OTA install uses:
`itms-services://?action=download-manifest&url=<HTTPS URL to manifest.plist>`

When hosted online:
- Your site and plist URL must be **HTTPS**.
- Your IPA must be properly signed (enterprise/ad-hoc).
- Device must trust the enterprise/developer profile.

## Add new projects
Edit `app.js` and add items to `PROJECTS`.
