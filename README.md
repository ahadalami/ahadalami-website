# ahadalami.com

My personal portfolio site: IT support work, certifications and home lab networking projects.

**Live site:** [ahadalami.com](https://ahadalami.com)

## What's on the site

- **Black and white design** with a large animated hero: thin grid lines, points of light moving along them and a soft colored glow
- **Certifications strip** for CompTIA A+, Microsoft SC-900 and Microsoft AZ-900, with CompTIA Network+ marked as in progress
- **Half-peeled project cards** with a blue folded corner that visitors grab and pull (or tap) to unwrap
- **Light, Dark and System themes**, remembered per visitor
- **Project pages**
  - My UniFi Home Network: seven VLANs (Default, Main, Security, IoT, Guest, Game, Printers), bandwidth limits, one-way firewall rules, weekend game schedules, region blocking, intrusion prevention, a WireGuard and Teleport VPN, what broke and how I fixed it, what I learned, and why I chose UniFi. It includes ten UniFi screenshots, with WiFi names, device names and addresses blurred
  - Multi-Monitor Wallpapers on Windows: a PowerShell script that gives each screen its own wallpaper
- **About page** with an at-a-glance box, certification cards with verify links and what's next in my home lab
- **Work page** as a timeline of my IT roles

## Tech

- This site started from the [Astro Nano](https://github.com/markhorn-dev/astro-nano) theme by Mark Horn, which I redesigned with my own layout, animations, project pages and black and white look.
- Built with [Astro](https://astro.build) and Tailwind CSS
- Hosted on Cloudflare Pages, deployed automatically from the `main` branch to ahadalami.com and www.ahadalami.com

## Run it locally

```bash
npm install
npm run dev     # local dev server
npm run build   # type-check and build to dist/
```

## License

MIT. See [LICENSE](LICENSE).
