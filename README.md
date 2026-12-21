# akdigitalhub-website

Official website of **AK Digital Hub**: IT support, software development and IT consultancy across the UK.

Live site: https://akdigitalhub.co.uk

## What's on the site

- **Home**: animated hero, services, about, projects, "How we work", a 3-question service finder and a quick enquiry form that opens a ready-written email to info@akdigitalhub.co.uk.
- **Our Projects**: links to the live masjid displays, mobile app and fundraising screens, with in-page live previews.
- **Live Demo**: the real Al-Amin and Shahjalal prayer displays, the Shahjalal fundraising screen and the Al-Amin phone app, running with **sample data**. Visitors can try a mock admin panel (publish a notice, show an urgent announcement, change fundraising figures). The demo never connects to the live displays or their Cloudflare storage.

The whole site is static: no build step, no server code.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The website: all pages, styles and scripts in one file. The interactive logo is built in as SVG. |
| `demo-alamin.html` | Copy of the Al-Amin masjid display for the Live Demo |
| `demo-shahjalal.html` | Copy of the Shahjalal masjid display for the Live Demo |
| `demo-fundraising.html` | Copy of the Shahjalal fundraising screen for the Live Demo |
| `demo-phone.html` | Copy of the Al-Amin phone app for the Live Demo |
| `demo-*-logo*.png`, `demo-fundraising-sjm-logo.jpg` | Logos used by the demo screens |
| `demo-timetable-alamin.json`, `demo-timetable-shahjalal.json` | Prayer timetables used by the demo screens |
| `favicon.png` | Browser tab icon |
| `ak-digital-hub-circular-icon.png` | Home-screen icon (Apple touch icon) |
| `ak-digital-hub-social-icon.png` | Image shown when the site is shared (WhatsApp, social media) |
| `ak-digital-hub-logo.png` | Full logo, referenced in the site's search-engine details |

Keep every file in the top folder. The demo files must sit next to `index.html`, not inside a sub-folder.

## Updating the site

1. Edit or replace `index.html` (or a `demo-` file).
2. In GitHub: **Add file → Upload files**, drag the file(s) in, then **Commit changes**.
3. Wait a minute or two, then refresh the site with Ctrl+F5 (Cmd+Shift+R on a Mac).

### Refreshing the Live Demo after changing a real display

The `demo-` pages are copies of the real display projects with a small block added at the top of each page. That block supplies sample notices, settings and fundraising figures in place of the live Cloudflare API, and turns sound off. If a real display is updated, its demo copy needs rebuilding from the new project files with the same block added.

## Contact

info@akdigitalhub.co.uk
