# Snappi website

A single static page: the setup guide and the downloads. It knows nothing about any home, so the same page serves you, your brother, anyone.

## What goes where

```
site/
  index.html
  icon.svg, icon-180.png
  downloads/
    Snappi-2.7.zip        <- the Windows zip
    Snappi-TV.wgt         <- the Samsung TV app
    Snappi.apk            <- the Android app (same file the PC carries)
```

On a new release, replace the two files in `downloads/` and update the two version lines in `index.html` (search for "Version").

## Putting it on photos.enom8.com (free, about 10 minutes)

1. Make a GitHub repository (it can be private if you have GitHub Pro, otherwise public: the page holds nothing personal).
2. Upload the contents of `site/` to it. In the repository: Settings, Pages, Source: "Deploy from a branch", branch `main`, folder `/`.
3. In the same Pages screen, Custom domain: `photos.enom8.com`. Tick "Enforce HTTPS" once it's offered.
4. At GoDaddy: My Products, enom8.com, DNS. Add a record: Type `CNAME`, Name `photos`, Value `<your-github-username>.github.io`, TTL 1 hour.
5. Wait for DNS (usually minutes), then open https://photos.enom8.com.

Any static host works the same way (Azure Static Web Apps, Cloudflare Pages, GoDaddy's own hosting): upload the folder, point a `photos` CNAME at it.
