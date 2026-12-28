PixTap - Free Online Image & PDF Tools
======================================

Production address: https://pixtap.abslorank.top/
Contact email used by the site: info@abslorank.top

WHAT IS IN THIS ZIP
-------------------
CNAME                 Contains only: pixtap.abslorank.top
index.html            The complete website in ONE file: homepage, all 27 tools,
                      blog (10 articles), About, Contact, Privacy, Terms,
                      Cookie Policy, DMCA, sitemap page and Deploy page.
                      Every tool runs in the visitor's browser; no file is
                      uploaded to a server.
404.html              Same page, so GitHub Pages can serve clean tool paths
                      such as /image-compressor through the in-page router.
sitemap.xml           All production URLs on pixtap.abslorank.top.
robots.txt            Allows all crawlers and points to the sitemap.
ads.txt               AdSense placeholder (update only after approval).
manifest.webmanifest  PWA manifest (icons included).
sw.js                 Service worker file for offline caching.
icon-192.png / icon-512.png   App icons (minimalist PixTap mark: one pixel
                      inside fading tap rings, single flat colour).
assets/pixtap-logo.svg        Horizontal logo (mark + PixTap wordmark).
assets/pixtap-logo.png        Same logo, transparent PNG (1200x320).
assets/pixtap-icon.svg        Icon-only logo, vector.
assets/pixtap-icon-512.png    Icon-only logo, 512x512 PNG.
assets/pixtap.zip     A copy of the site package, so the "Download ZIP"
                      button on the Deploy page also works after deployment.

TESTED
------
The underlying tools were tested on 28 December 2026 in a real Chromium
browser with real files: 41 of 41 checks passed with zero console errors.
Coverage included the homepage, search, dark mode, cookie banner, all
routes, image compression and conversion, PDF tools, OCR, downloads and
mobile layout. HEIC conversion was not exercised with a real .heic sample;
it uses the heic2any library loaded from CDN. This package applies the
final PixTap name, minimalist logo and pixtap.abslorank.top production URLs to that tested
site; re-check the homepage and one tool after DNS goes live.

DEPLOY TO pixtap.abslorank.top (GitHub Pages + Spaceship)
---------------------------------------------------------
1. The GitHub repository is developersbiuro/pixtap (public).
2. Upload the CONTENTS of the unzipped "pixtap" folder to the repository
   root. CNAME, index.html and 404.html must be at the root, not nested.
3. In GitHub: Settings > Pages > deploy from the main branch root.
   Set the custom domain to pixtap.abslorank.top.
4. In Spaceship DNS for abslorank.top, add exactly one new record:
      Type:  CNAME
      Host:  pixtap
      Value: developersbiuro.github.io
   Do not change the existing apex, www, MX, SPF or DKIM records. The main
   Abslorank website and info@abslorank.top email must stay untouched.
5. Wait for DNS and GitHub's certificate check, then enable
   "Enforce HTTPS" in GitHub Pages settings.
6. Verify:
      https://pixtap.abslorank.top/
      https://pixtap.abslorank.top/image-compressor
      https://pixtap.abslorank.top/sitemap.xml
      https://pixtap.abslorank.top/robots.txt
7. Google Search Console: the existing abslorank.top domain property
   covers this subdomain. Submit:
      https://pixtap.abslorank.top/sitemap.xml
8. AdSense: apply only after the subdomain is live. After approval, paste
   the loader script into the <head> of index.html with the publisher ID,
   create ad units for the marked slots, and update ads.txt.

URL NOTE
--------
Internal navigation uses hash routes (for example /#/image-compressor),
while canonicals and the sitemap use clean production paths (for example
/image-compressor). The router recognises those clean paths when GitHub
Pages serves 404.html as the fallback.
