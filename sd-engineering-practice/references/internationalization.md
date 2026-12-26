# Internationalization and localization

**i18n** makes the system able to support any locale. **l10n** supplies one. i18n is architecture, and adding it late means touching every screen, table and email.

## Questions first

1. Which markets in 2 years? Any right-to-left (Arabic, Hebrew) or CJK?
2. Is it only language, or also selling: currency, tax, payment methods, legal entity, data residency?
3. Who translates (vendor, community, machine) and how fast must a new string ship?
4. Is user-generated content multilingual, and must search work across it?

Keep four settings **separate**: UI language, region (formats, law, catalogue), currency, time zone. A Spanish speaker in Germany paying in euro while travelling in Tokyo has four different answers. Do not infer language from IP; use `Accept-Language` as a first guess, then a saved preference.

## Locale handling

Use BCP 47 tags: `pt-BR`, `zh-Hant-TW`, `sr-Latn`. Resolve by fallback: `es-MX → es-419 → es → en`. Resolve once at the edge, then pass the locale explicitly. Vary caches by the *resolved* locale, not raw `Accept-Language`, which has thousands of variants. Give each language its own URL (`/de/...`) for SEO and sharing.

## Text and translation

- No literals in code; look up by key. Prefer meaningful keys (`checkout.pay_button`) with a description and screenshot for translators.
- No concatenation. Word order, gender and case differ. Whole sentences with named placeholders.
- No text inside images.
- Use CLDR plural rules. English has 2 forms, Russian and Polish 4 categories, Arabic 6, Japanese 1. `if (n == 1)` is wrong in most languages.

```
{count, plural,
  =0 {Your cart is empty}
  one {# item in your cart}
  other {# items in your cart}}
```

**Pipeline**: developer adds the source string → CI extracts → translation system (Lokalise, Crowdin, Phrase) → reviewed → bundles per locale, versioned with the build or fetched from a CDN. Fetching allows copy fixes without deployment; keep a bundled fallback and validate placeholders, since a broken `{name}` can crash rendering in one language only.

**Pseudo-localization** in CI catches most bugs before translators start: `Pay now` → `[Ƥåý ñöŵ ~~~]` reveals hard-coded text, clipping and encoding faults.

Machine translation suits help content and user content with a label. Keep humans on legal, payment and brand text.

## Layout

- German and Finnish often run 30% or more longer, and short labels can double. Avoid fixed widths; plan wrapping and truncation. Keep button labels short.
- CJK and Thai have no spaces between words: rely on the browser's or ICU's line breaking. Many CJK glyphs need larger sizes, and fonts of several MB must be subset.
- RTL: set `dir="rtl"`, use logical CSS (`margin-inline-start`), mirror directional icons but not logos, media controls or numbers. Isolate mixed text with `<bdi>`.

## Text storage and processing

- UTF-8 everywhere. In MySQL that means `utf8mb4`; the old `utf8` is 3-byte and rejects emoji.
- **Length has four meanings.** A family emoji of four people is 1 visible character, 7 code points, 11 UTF-16 units, 25 UTF-8 bytes. State which one a limit uses, and truncate on grapheme boundaries.
- Normalise to NFC on input: `é` can be one or two code points and will not compare equal otherwise.
- Case mapping depends on locale: Turkish `i` uppercases to `İ`. Use a fixed root locale for identifiers.
- **Collation** decides order and equality. Swedish sorts `ä` after `z`, German with `a`. A database index depends on the collation library's version; an OS upgrade that changes glibc or ICU can silently corrupt text indexes in PostgreSQL. Reindex after such upgrades, or use built-in/`C` collation for keys.
- Usernames: guard against look-alike characters (Cyrillic `а`) using Unicode's confusables guidance (UTS #39).
- Search needs an analyser per language, including segmentation for Japanese and Chinese. See sd-search-geo-bigdata.

## Dates and time zones

**Past instants**: store UTC (`timestamptz`), convert at display with the user's IANA zone (`Europe/Paris`, not `+01:00` or `CET`).

**Source correction**: "UTC in the database" is not enough for **future local events**. A meeting at 09:00 in São Paulo next year must stay at 09:00 even if the government changes the offset. Store local date-time plus zone id, derive UTC for scheduling, and recompute when tzdata updates.

| Kind | Store |
|---|---|
| Event that happened | UTC instant |
| Future appointment | Local time + IANA zone (+ derived UTC) |
| Birthday, invoice date | Plain date, never a timestamp |
| Shop opening hours | Local time + zone, weekly rule |
| Billing day "31st" | Rule with a clamp for short months |

DST traps: 02:30 may not exist or may occur twice; a day can last 23 or 25 hours, so "+1 day" is not "+24 h"; daily jobs at 02:00 local may skip or repeat. Ship tzdata updates in containers. `03/04` is ambiguous: use ISO 8601 in APIs and locale formatting in the UI. Weeks start on different days.

## Numbers and currency

- `1,234.56` / `1.234,56` / `1 234,56` / Indian grouping `12,34,567`. Use `Intl.NumberFormat` or ICU; parse input with the same locale.
- Money is an integer in minor units **plus** an ISO 4217 code. Exponents vary: JPY 0, USD 2, KWD 3. Multiplying by 100 everywhere charges Japanese customers 100x.
- Separate **display**, **charge** and **settlement** currencies. Quote exchange rates with a source, timestamp and expiry, and save the rate used on the order.
- Round once, at a defined point; allocate remainders so lines sum to the total. Local price points (¥1,480, €9.99) are usually set, not converted.

```js
new Intl.NumberFormat('de-DE', {style:'currency', currency:'EUR'}).format(1234.5) // 1.234,50 €
new Intl.NumberFormat('ja-JP', {style:'currency', currency:'JPY'}).format(1480)   // ¥1,480 (full-width yen sign)
```

## Names, addresses, phones

Store one full-name field plus "what should we call you"; not everyone has a first and last name. Address fields and order vary, and postal codes are optional in some countries: use a per-country schema. Phones in E.164 (`+4930...`) through libphonenumber.

## Legal entities, tax and accounting

Selling in a country can require a local entity, its own books, invoice numbering, tax rules (VAT, GST, US sales tax), consent rules and data residency. Architecture consequences:

- Every order carries the **selling entity**; ledgers are per entity, with intercompany entries and consolidation in a group currency.
- Country rules live in versioned configuration or a rules service with effective dates, not in `if (country == ...)` across services.
- Tax engine and payment methods sit behind adapters. Use established tax providers rather than your own tables.
- Treasury (moving and hedging balances) is a separate concern from order flow.

Ledger design: sd-payments-fintech. Regional data placement: sd-security-identity and sd-data-scaling.

## Reference architecture

Edge resolves locale → app renders with ICU and bundles from a CDN → services return **data** (codes, amounts, instants), never formatted strings → notification service renders in the recipient's locale, not the sender's → catalogue stores translatable fields in a side table:

```sql
CREATE TABLE product_i18n (
  product_id bigint, locale text, name text, description text,
  status text NOT NULL DEFAULT 'draft',
  PRIMARY KEY (product_id, locale));
```

Error responses carry a stable code plus parameters; the client translates.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Raw keys on screen | Missing translation, no fallback | Fallback chain; CI completeness report |
| Wrong language served from cache | Cache key lacks locale | Locale in URL or key |
| `Ã©` in text | UTF-8 read as Latin-1 | Declare encoding at every hop |
| Date one day off | Plain date stored as UTC midnight | Date type |
| Reports disagree between countries | "Day" undefined | Define the reporting zone |
| Job ran twice in autumn | Local-time cron | UTC schedule or idempotent job |

Monitor translation coverage and age per locale, missing-key rate, conversion and error rate *by locale*, tzdata version across fleet.

## Level 5

Unicode CLDR and ICU documentation; UAX #9 (bidirectional), #14 (line break), #29 (segmentation), #15 (normalisation), UTS #10 (collation), #35 (locale data); W3C Internationalization pages; IANA tz mailing list. Newer: ECMAScript `Temporal`, MessageFormat 2.
