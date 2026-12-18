# Publish steps — BK GTA 6 India site (GitHub Pages)

Status: cleaned, reader-facing package. Nothing published, no repo
created, no signup done. This file is excluded from the Jekyll build
(see `_config.yml`), so it never appears on the live site.

## What changed in the cleanup (17 Dec 2026)

The previous draft was NOT publish-ready: it contained visible
editorial scaffolding that would have shipped publicly. That draft is
preserved unchanged at `../site-draft-with-markers/`. The `site/`
folder now contains reader-facing text only:

- All `[VERIFY LIVE: ...]`, `[AMAZON-LINK: ...]`, `[CROMA-LINK: ...]`,
  `[PUBLISH BLOCKER]`, `[CHECK AVAILABILITY]`, `[INTERNAL-LINK: ...]`
  and `[PUBLISH DATE ...]` markers removed (grep-verified zero outside
  this README), along with "re-verify on publish morning" style
  editorial instructions, internal commission-strategy notes, and
  references to internal files/research.
- Markers were resolved with facts verified on 17 Dec 2026 where they
  exist: GTA VI Standard ₹5,999 / Ultimate ₹7,499 (PlayStation Store
  India + Xbox Store India); PS5 Slim Digital ₹64,990 at Croma +
  Reliance Digital (stock/pincode varies); PS5 Slim Disc ₹69,990
  listed at Reliance Digital, currently unavailable online (₹5,000
  Disc premium); Series S Flipkart 512GB ₹59,999 out of stock, 1TB
  ₹69,999 out of stock, Amazon.in marketplace ₹65,990 in stock,
  Croma/Vijay Sales no listing; PS5 route ₹70,989 vs Series S
  in-stock route ₹71,989; Ultimate upgrade ₹1,500 on Xbox Store India
  confirmed, ₹1,499 on PlayStation reported.
- Unverified specifics were either dropped or kept honestly labelled
  REPORTED/RUMOUR with date/source. No numbers were invented. The
  days-of-work section no longer promises a median-earnings
  calculation it does not show; it now states plainly that no such
  figure is repeated without a named earnings source, and uses only
  the verified ₹5,999 vs ₹70,989 gap.
- "Where to buy" sections now name plain retailers/stores only. There
  are no affiliate links and no "(paid link)" labels, because there
  are no affiliate links yet.
- The false present-tense "As an Amazon Associate I earn from
  qualifying purchases" claim was removed from every post, the site
  footer, and `disclosure.md`. The site now states honestly that it
  currently carries no affiliate links; if affiliate links are added,
  they will be marked and the disclosure updated — Amazon's required
  wording gets added at that point, after signup/acceptance.
- Permalinks, post titles, and the honest BK/about identity ($0
  verified earnings, Amisha disclosed) are unchanged.
- `_config.yml` is set for a GitHub Pages project site:
  `url: "https://bk7893.github.io"`, `baseurl: "/gta6-india-guide"`.

## Repo name — read before creating anything

**The repo must be named exactly `gta6-india-guide`** (under the
bk7893 account), because `_config.yml` already points `baseurl` at
`/gta6-india-guide`. If Karthik wants a different repo name, he must
tell Muse the different name BEFORE uploading, so the config can be
fixed first — otherwise every internal link on the live site breaks.

## Karthik-only steps

1. Approve the final cleaned text + give the publish yes (per-item).
2. Publish-morning price re-verification (see below) — Muse re-checks
   live prices/stock and updates any changed numbers before upload.
3. GitHub account bk7893: create the Pages repo named exactly
   `gta6-india-guide` (or tell Muse a different name first), then
   upload the CONTENTS of this `site/` folder to the repo root
   (including `_posts/`, `_layouts/`, `assets/`, `_config.yml`).
   GitHub's web upload needs the extracted files/folder — do not
   upload a zip. A zip of the cleaned site exists for
   transfer/backup at
   `~/workspace/proactivity/2026-12-17-gta6-site-clean/gta6-india-guide-site.zip`;
   extract it first if using it.
4. Repo Settings → Pages → deploy from branch (main, root). Enable.
5. Share the live URL with Muse so internal links, sitemap and
   robots can be checked against the real address.
6. EarnKaro signup on his phone (mobile + OTP) — only if/when Croma
   affiliate links are wanted, after the site is live.
7. Amazon Associates signup ONLY after the site is live (180-day /
   3-qualifying-sales clock): legal name/address, NEFT bank + IFSC,
   PAN, OTP — entered only on Amazon's page, never via chat. Then
   share the tracking tag (not a secret) + signup date with Muse.
   Only after acceptance do affiliate links and Amazon's required
   disclosure wording get added, each link shown to Karthik for a
   per-link yes first.

## Still required before publishing

Publish-morning price re-verification is still required: every price
and stock statement in the posts is dated 17 Dec 2026 (or November
2026 where labelled REPORTED), and Indian console/game prices and
stock move fast. The full list of items to re-check that morning is
in `../publish-notes-remaining-verifications.md`.

## Order that protects the clock

Site live → EarnKaro (if wanted) → Amazon Associates signup →
tagged link swap + disclosure update → Reddit distribution.
Never sign up for Associates before the site is live.
