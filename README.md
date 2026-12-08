# rei

The website of a small real-estate agency in Ivrea, in the Canavese area of Piedmont. It is more than a brochure. It estimates what a home is worth and hands the estimate to the agent as a lead, it shows the agency's listings, and it publishes a page for each town and each kind of search, so the agency can be found town by town.

The site is in Italian. It is not launched yet.

![Home page](docs/screenshots/home.jpg)

## What it does

**A valuation that produces leads.** A three-step form asks where the home is, how big it is, its condition, its floor and what comes with it. The estimate starts from the town's average price per square metre (Borsino Immobiliare data for the province of Turin) and applies corrections for condition, floor, lift and type of house. The visitor gets a range, not a single number. The agent gets the lead by email, with the property data attached.

![The valuation form](docs/screenshots/valuation.jpg)

**Listings.** Search by contract, type, price, rooms, bedrooms, condition and heating, or by distance from a place. Registered visitors can save homes. Each listing has a gallery and a contact form.

**A page for each town.** For every town covered there is a page for homes for sale, one for homes to rent and one for valuations. Each has its own listings, the local average prices and text written for that search. The sitemap and robots.txt are generated.

![Homes for sale in Ivrea, with local market prices](docs/screenshots/local-page.jpg)

**Admin.** The agent manages listings, valuation requests and the text of the town pages from the site's own admin area.

**On a phone.**

<p>
<img src="docs/screenshots/mobile-home.jpg" width="260" alt="Home page on a phone">
<img src="docs/screenshots/mobile-valuation.jpg" width="260" alt="Valuation form on a phone">
</p>

## Stack

SvelteKit 2 and Svelte 5, TypeScript, Tailwind CSS, bits-ui. PocketBase for data, accounts and images. Paraglide for the Italian and English messages. Email over SMTP with Resend. Place search with Nominatim. Deployed on Vercel. Tests with Vitest.

## Run it locally

You need [Bun](https://bun.sh) and [PocketBase 0.24.2](https://github.com/pocketbase/pocketbase/releases/tag/v0.24.2).

```bash
bun install
cp .env.example .env

# Put the PocketBase binary for your system in admin/, then:
./admin/pocketbase serve        # applies the migrations in admin/pb_migrations
                                # create the admin account at http://127.0.0.1:8090/_/

bun run dev
```

`bun run test` runs the tests. `bun run build` builds for Vercel.

## Documentation

- [PocketBase collections and access rules](docs/pocketbase-setup.md)
- [Valuation leads](docs/valuation-leads.md)
- [SEO collections for the town pages](docs/seo-collections.md)
- [Where the market prices come from, and how to refresh them](docs/borsino-market-data.md)

## How it is made

Written by [phoebus-84](https://github.com/phoebus-84) with coding agents. The agents' instructions are in `AGENTS.md`, and the work is tracked with [beads](https://github.com/steveyegge/beads) in `.beads/`.
