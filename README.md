# shaboink.com — domain sale landing page

Static, zero-dependency landing page for selling **shaboink.com**.

## Project structure

```
shaboink/
├── index.html    # the landing page
├── styles.css    # styling
├── _headers      # caching + security headers (Cloudflare Pages / Netlify)
├── .gitignore
└── README.md
```

No build step. No framework. Pure HTML + CSS + a tiny inline JS that
obfuscates the contact email.

## Before deploying — edit these

1. **Your email address.** Open `index.html`, find the `reversed`
   variable at the bottom, and replace it with your real email
   reversed, no `@`. Example: if your email is `me@example.com`, the
   reversed value is `"moc.elpmaxe@em"`.
2. **Open Graph URL.** The `og:url` meta tag points at
   `https://shaboink.com`. Leave it if you're deploying to that
   domain; change otherwise.

## Deploying

Any static host works. Three good options, easiest first:

### Cloudflare Pages (recommended — free, fast, your domain likely already at Cloudflare)

1. Push this repo to GitHub.
2. In Cloudflare dashboard → Pages → Create → connect GitHub repo.
3. **Build command:** leave empty. **Output directory:** `/`.
4. Attach the custom domain `shaboink.com` under the Pages project's
   "Custom domains" tab. Cloudflare handles TLS automatically.

### Vercel

1. `npm i -g vercel && vercel` from this directory.
2. Add the custom domain in the Vercel dashboard.

### Netlify

1. Drag-and-drop this folder onto `app.netlify.com/drop`.
2. Add the custom domain in the Netlify dashboard.

### GitHub Pages

1. Push to GitHub, Settings → Pages → deploy from branch (`main`, `/`).
2. Add a `CNAME` file with the content `shaboink.com`, and configure
   DNS.

## Selling the domain — how it actually works

A sale has three parts: **valuation → listing → transfer**.

### 1. Valuation

Get a rough ballpark from automated appraisers (they disagree, so use
several):

- [HumbleWorth](https://humbleworth.com) — free, modern, reasonable.
- [Estibot](https://www.estibot.com) — the industry classic.
- [GoDaddy Domain Appraisal](https://www.godaddy.com/domain-value-appraisal).

Automated appraisals are noisy — the real price is what a buyer will
pay. See rough market context in the section below.

### 2. Listing

Options, in order of effort:

- **Passive — point the domain's DNS at this landing page.** Inbound
  traffic / email from interested buyers. Slowest but highest margin
  (no marketplace cut).
- **Marketplace listing — recommended in addition to a landing page.**
  Free listings on:
  - [Afternic](https://www.afternic.com) (owned by GoDaddy — largest
    reach).
  - [Dan.com](https://dan.com) (now merged into Afternic).
  - [Sedo](https://sedo.com).
  - You can list on all three simultaneously. They take ~15–20%
    commission on sale.
- **Active outreach.** Identify businesses or startups whose name
  matches, email them. Higher sale prices but much more work.

### 3. Transfer

Never accept payment directly. Always use escrow:

- **[Escrow.com](https://escrow.com)** — the standard. Buyer pays
  Escrow, you push the domain, Escrow releases funds. Fees ~3.25% for
  domains.
- Sedo / Afternic have their **own escrow built in** if you sell
  through them — you don't need Escrow.com separately.

Mechanically, the transfer is one of:

- **Push at the same registrar** (fastest — both parties have an
  account at e.g. GoDaddy/Namecheap, you push the domain to their
  account, ~minutes).
- **Transfer out to a different registrar** (unlock the domain, get
  the auth/EPP code, buyer initiates a transfer, ~5–7 days).

Escrow coordinates whichever route applies.

## Market value — rough context

Public sales data (from NameBio, DNJournal) for comparable
**8-letter, one-word, made-up/brandable .com** domains:

- **Typical passive sale range:** ~$500 – $3,000.
- **With active marketing to the right buyer:** ~$2,000 – $10,000+.
- **Outlier sales** happen when a funded startup needs exactly that
  name — those can exceed $10k, but they're lottery tickets, not
  expectations.

What drives `shaboink.com` specifically:

- **Plus:** one word, .com, pronounceable, memorable, no numbers, no
  hyphens, no trademark issues, phonetically distinctive.
- **Minus:** no pre-existing SEO or traffic, no obvious commercial
  vertical it slots into (it's brandable, not descriptive), slightly
  goofy — could be a positive or negative depending on buyer.

**Reasonable starting ask:** $2,500–$5,000, with a "make an offer"
posture. You can always come down; it's much harder to come up. Don't
accept the first lowball ($100–$300) — those are professional domain
flippers hoping you don't know what you have.

**Important caveats:**

- These numbers are directional, based on general market norms, not a
  formal appraisal. Get real appraisals before listing.
- Brandable-domain sales are **slow** — expect months to years, not
  days. This is normal.
- Domain renewal fees (~$10/yr) are a rounding error against a
  potential 4-figure sale — keep it renewed.
