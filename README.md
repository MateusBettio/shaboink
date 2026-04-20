# shaboinkapp.com — domain sale landing page

Static, zero-dependency landing page for selling **shaboinkapp.com**.
Domain is registered at **Namecheap**.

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

---

## Before deploying — edit these

1. **Your email address.** Open `index.html`, find the `reversed`
   variable at the bottom, and replace it with your real email
   reversed. Example: if your email is `me@example.com`, the reversed
   value is `"moc.elpmaxe@em"`.
2. **Open Graph URL.** The `og:url` meta tag points at
   `https://shaboinkapp.com`. Leave it as-is once deployed to that domain.

---

## Deploying — Namecheap DNS setup

The domain lives at Namecheap. You need to point DNS at your chosen
host. All options below work with Namecheap's default nameservers — no
need to change nameservers unless you go the Cloudflare route.

### Option A — Cloudflare Pages (recommended: free, global CDN, automatic TLS)

Cloudflare requires you to delegate DNS to them first:

1. Create a free Cloudflare account at [dash.cloudflare.com](https://dash.cloudflare.com).
2. Add the site (`shaboinkapp.com`) → Cloudflare gives you two nameservers,
   e.g. `ada.ns.cloudflare.com` and `bob.ns.cloudflare.com`.
3. In **Namecheap → Domain List → Manage → Nameservers**, switch to
   "Custom DNS" and paste those two nameservers. Propagation: up to 24h,
   usually under 1h.
4. Back in Cloudflare: push this repo to GitHub → Pages → Create project
   → connect the GitHub repo → **Build command:** empty, **Output:** `/`.
5. Under the Pages project → Custom domains → add `shaboinkapp.com` and
   `www.shaboinkapp.com`. Cloudflare handles TLS automatically.

### Option B — Vercel (simple, great DX)

Keep Namecheap's default nameservers. Just add two DNS records in
**Namecheap → Advanced DNS**:

| Type  | Host | Value                  | TTL  |
|-------|------|------------------------|------|
| A     | @    | `76.76.21.21`          | Auto |
| CNAME | www  | `cname.vercel-dns.com` | Auto |

Then:
1. Deploy via `npx vercel` (or connect GitHub repo in Vercel dashboard).
2. Vercel dashboard → Domains → add `shaboinkapp.com`. It auto-provisions TLS.

### Option C — Netlify (drag-and-drop option)

Keep Namecheap's default nameservers. Add these DNS records in
**Namecheap → Advanced DNS**:

| Type  | Host | Value                        | TTL  |
|-------|------|------------------------------|------|
| A     | @    | `75.2.60.5`                  | Auto |
| CNAME | www  | `your-site.netlify.app`      | Auto |

1. Drag-and-drop the `shaboink/` folder at `app.netlify.com/drop`.
2. Netlify dashboard → Domain settings → add custom domain `shaboinkapp.com`.

### Option D — GitHub Pages (free, minimal)

1. Push to GitHub. Settings → Pages → deploy from branch `main`, folder `/`.
2. Add a `CNAME` file to the repo root containing just: `shaboinkapp.com`
3. In **Namecheap → Advanced DNS**, add:

| Type  | Host | Value                       | TTL  |
|-------|------|-----------------------------|------|
| A     | @    | `185.199.108.153`           | Auto |
| A     | @    | `185.199.109.153`           | Auto |
| A     | @    | `185.199.110.153`           | Auto |
| A     | @    | `185.199.111.153`           | Auto |
| CNAME | www  | `your-username.github.io`   | Auto |

---

## Selling — transfer process from Namecheap

When a buyer is ready and funds are in escrow, the transfer works like this:

### If the buyer is also on Namecheap (fastest — minutes)

1. Namecheap dashboard → Domain List → **Manage** → scroll to "Sharing &
   Transfer" → **Push Domain**.
2. Enter the buyer's Namecheap username. The domain moves instantly.
3. Escrow.com (or the marketplace's built-in escrow) releases funds to you.

### If the buyer is at a different registrar (5–7 business days)

1. **Disable privacy protection (WhoisGuard):** Namecheap → Domain List →
   Manage → the WhoisGuard toggle. Must be OFF before transfer.
2. **Unlock the domain:** Domain List → Manage → "Domain Lock" → set to OFF.
3. **Get the EPP/Auth code:** Domain List → Manage → "Auth Code" button.
   Namecheap emails it to you. Share it with the buyer (or give it to
   Escrow.com — they coordinate).
4. Buyer initiates the transfer at their registrar using the auth code.
5. Namecheap sends you an approval email — confirm it to speed up the
   transfer (otherwise it auto-approves after 5 days).
6. Transfer completes → Escrow releases payment.

> **Never share the auth code before escrow is funded.** The auth code
> is the key to the domain. Escrow.com coordinates the handoff safely.

### Escrow options

- **[Escrow.com](https://escrow.com)** — ~3.25% fee, industry standard.
  Use this for any direct sale (buyer found via your landing page or cold
  outreach).
- **[Afternic](https://afternic.com) / [Sedo](https://sedo.com)** — if
  listed on a marketplace, they have built-in escrow. No separate setup.
- **Namecheap Marketplace** — you can list directly from your Namecheap
  account (Domain List → Manage → List for Sale). Lower reach than
  Afternic/Sedo but zero friction since you're already there.

---

## Selling strategy — targeting a founder buyer

The current asking price on the landing page is **$25,000 minimum**.
This is intentional: it signals seriousness and filters low-ballers.
Your actual target with the right motivated buyer is $35k–$75k+.

### Where to find the right buyer

- YC company directories (batches are public at yclombinator.com/companies)
- Twitter/X: founders tweeting about naming, rebranding, or launching
- Crunchbase / LinkedIn: recently seed-funded ($1M–$5M) consumer-facing
  startups with weak or generic domain names
- ProductHunt: newly launched apps, especially gaming, AI, or social

### Cold outreach template

> Hey [name] — I own shaboinkapp.com and have been following [Company].
> It's a clean one-word .com with no prior use or trademark conflicts.
> If you're ever revisiting your brand, happy to share details. No
> pressure.

Short, personal, no price in the first message. Only share acquisition
details if they respond.

### Negotiation notes

- Never drop more than 20% in the first round — signals the floor is fake.
- "We have other parties reviewing" is a legitimate response even if you
  don't (it buys you time and creates urgency).
- If a broker approach interests you: **MediaOptions**, **DomainAgents**,
  and **GoDaddy Broker** actively pitch on your behalf for 15–20% commission.

---

## Market context

Automated appraisals for reference (use several — they disagree):

- [HumbleWorth](https://humbleworth.com)
- [Estibot](https://www.estibot.com)
- [GoDaddy Domain Appraisal](https://www.godaddy.com/domain-value-appraisal)

Comparable brandable one-word .com sales (NameBio / DNJournal data):

| Scenario | Range |
|---|---|
| Passive marketplace listing | $500 – $5,000 |
| Active marketing, right buyer | $10,000 – $50,000 |
| Motivated funded startup | $50,000+ |

Brandable domain sales are **slow by nature** — months to years is normal.
At ~$10/yr renewal, keeping it registered while you wait is a non-issue.
