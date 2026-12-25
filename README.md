# RouteQR

QR codes you can change after printing.

A normal QR code has the link baked in. If the link changes, you print everything again. A RouteQR code always points to the same short address, and you decide where that address leads.

**[routeqr.com](https://routeqr.com)** (you can make a plain QR code there without signing up)

![A printed RouteQR card](images/cover.jpg)

## What it does

- Change the link behind a printed code whenever you want
- Print blank codes first and link them later from your phone
- See how many times each code was scanned
- Make codes for links, Wi-Fi, contact cards and WhatsApp, and download them as PNG, SVG or PDF

<table>
  <tr>
    <td width="50%"><img src="images/studio.jpg" alt="Designing a new QR code"></td>
    <td width="50%"><img src="images/analytics.jpg" alt="Scans over the last 7 days"></td>
  </tr>
</table>

The businesses and numbers in the screenshots are sample data.

## How a scan works

```
phone → qr.routeqr.com/CODE → Cloudflare Worker → looks up the link in D1 → redirect
```

The redirect is its own small service, separate from the website. If the website goes down, printed codes still work. The answer is never cached, so a changed link works on the very next scan.

## Built with

TypeScript, Next.js, Cloudflare Workers, Hono, D1 and Drizzle.

This is a product I'm still building, so the source is private. This page is here to show what it does.
