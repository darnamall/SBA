# SBA — Skander Ben Aissa

Premium personal-trainer website for **SKANDER BEN AISSA**.

## Brand
- Tagline: **BUILD YOUR BODY. OWN YOUR POWER.**
- Palette: black, metallic gold, silver and white.
- Primary language: French, with a French/Arabic switch.
- Static, responsive website designed for GitHub Pages.

## Add the coach portrait
Upload the approved Skander portrait to:

`assets/skander.jpg`

The page already references this path in the coach section. Create the `assets` folder if it does not exist. Use a photo Skander has approved for public use.

## Complete WhatsApp contact
Open `index.html`, find:

`const phone='';`

Replace the empty value with the coach's WhatsApp number in international format, digits only (Tunisia example: `216XXXXXXXX`). Do not include a plus sign or spaces.

## Publish with GitHub Pages
In the repository:
1. Open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then Save.
4. Wait for GitHub Pages to finish publishing.

The site is a first public-facing landing page. Client accounts, workout dashboards, bookings, trainer administration and progress tracking require a backend and authentication setup before they can be used securely.
