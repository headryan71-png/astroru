# Astroru website

Single-file site. Everything lives in `index.html`.

## Edit
- Text, version, contact and download links: the `CONFIG` block near the bottom of `index.html`.
- Colours and fonts: the `:root` tokens at the top of the `<style>` section.
- Open `index.html` in a browser to preview. No build step.

## Put it online (astroru.st)
1. Pick a host that serves static files (GitHub Pages, Netlify, Cloudflare Pages, or your own web hosting).
2. Upload the contents of this folder so `index.html` sits at the root.
3. At your domain registrar, point `astroru.st` and `www.astroru.st` to that host (the host's dashboard shows the exact DNS records).
4. Turn on HTTPS in the host's settings. Browsers and app stores expect https, and most hosts do it free.

## Put app files online
Upload your `.apk`, `.exe`, `.dmg` and so on to the same host (for example in a `files/` folder), then paste their URLs into `CONFIG.downloads`.
