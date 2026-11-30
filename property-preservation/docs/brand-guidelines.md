# PreserveDesk — Brand Guidelines (interim)

Firm name is **official** (Boss decided 2026-11-30). This is the interim
spec until a full brandbook is warranted. One source of truth:
`website/styles.css` `:root` tokens.

## Name
- **PreserveDesk** — one word, capital P and D. Never "Preserve Desk",
  never "PreserveDesk BPO" as the display name (BPO describes the service,
  not the firm).

## Colours
| Role | Hex | Token |
|------|-----|-------|
| Deep green (header, dark sections) | `#0b3d2e` | `--green` |
| Green 2 (gradient) | `#10573f` | `--green2` |
| Deepest (footer) | `#082a20` | `--deep` |
| Pine (dark cards) | `#0e4a38` | `--pine` |
| Gold (CTA, accents) | `#c9a227` | `--gold` |
| Gold light (on green) | `#e3c766` | `--gold2` |
| Gold dark (small text on light) | `#7a5f0a` | `--gold-dark` |
| Gold soft (tints) | `#f4ead0` | `--gold-soft` |
| Ink | `#1a2420` | `--ink` |
| Muted text | `#55665d` | `--muted` |
| Ivory background | `#f7f6f1` | `--bg` |
| Card white | `#ffffff` | `--card` |
| Line | `#e5e0d2` | `--line` |

Rules: gold is CTA-only on light backgrounds; on green, gold is text
accents only. Never use gold `#c9a227` as small text on ivory (2.24:1 —
fails); use `--gold-dark`. No other hues. No purple/blue gradients.

## Typography
- Display/headings: Georgia, 'Times New Roman', serif. Bold.
- Body/UI: system sans (-apple-system, Segoe UI, Helvetica, Arial).
- Base 16.5px, line-height 1.65. H1 clamp(34px, 5vw, 52px);
  H2 clamp(28px, 3.6vw, 38px); H3 21px.

## Logo
- Wordmark: "Preserve" white + "Desk" gold, serif bold, preceded by the
  SVG mark (gold house-check in a green square) — see `website/favicon.svg`
  and the inline `.logo` SVG in the header.
- Do not stretch, recolour, or set the wordmark in sans.

## Voice
Plain, direct, vendor-language. Short sentences. Specifics over
adjectives. Signature lines: "Photos are the product — no proof, no pay."
Full profile in `DESIGN-LEDGER.md` (Voice profile).

## Contact
- Email: `hello@preservedesk.com` — **placeholder** (domain not bought).
  Display it as the contact address; do not invent any other address,
  phone number, or street address.
- Reply promise: "within one US business day".

## Imagery
- Real photos only, local files in `website/images/`. Every photo carries
  an honest caption ("Illustrative photo.") — never presented as client
  work or a real property we processed.
- No AI-generated people, no fake team photos, no stock "handshake" art.
