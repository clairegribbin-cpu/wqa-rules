# West Queen Anne — Resident Rules Lookup

A private, offline, single-page web app that lets residents type a plain-language
situation and get back the relevant rule(s), the section reference, and a clear
verdict (**Allowed / Not allowed / Conditional / Good to know**).

There is **no backend, no API key, and no external calls** — all searching happens
in the browser. It works two ways:

1. **Open locally** — double-click `index.html` to open it in any browser.
2. **Host it** — upload these files unchanged to GitHub Pages, Netlify, or the
   association's own web host. Residents visit the URL from any device.

## Files

| File | What it is |
|------|------------|
| `index.html` | The whole app — layout, styling, and search logic, all inline. |
| `rules.js`   | **The rules data.** This is what you edit to update rules. |
| `README.md`  | This file. |

## How to update the rules (no coding needed)

All rule content lives in **`rules.js`**. It is plain data: each rule is a block
with a title, the section reference, a verdict, optional conditions, the exact
rule text, and search tags. To change a rule, edit its text in place. To add a
rule, copy an existing block and change the fields.

Each rule looks like this:

```js
{
  "id": "hr-gen-9",
  "source": "HR2025",
  "category": "General Rules",
  "section": "House Rules — General Rules §9",
  "title": "Grilling / BBQ near the building",
  "verdict": "not_allowed",          // allowed | not_allowed | conditional | info
  "summary": "Plain-language explanation shown in results.",
  "conditions": ["Listed as bullet points when the rule is conditional."],
  "text": "The exact quoted rule text from the source document.",
  "tags": ["grill","bbq","barbecue","propane","patio"]   // words residents might search
}
```

Tips:
- Put alternate words residents might type into `tags` (e.g. `grill`, `bbq`,
  `barbecue`). Shared-topic words are also handled by the `synonyms` list near the
  top of `rules.js`.
- Keep `text` as a faithful quote of the source so residents see the real wording.
- After editing, reload the page. If you host it, re-upload `rules.js`.

## Sources of truth

- **WQA House Rules and Regulations 2025** — primary, most current operational rules.
- **WQACA Declaration / CC&Rs, as amended** — the recorded legal Declaration
  (Article 11 covers use restrictions). Where the House Rules and the Declaration
  conflict, **the Declaration controls.**

The 212-page compiled Declarations archive duplicates the CC&Rs content and was
intentionally not indexed, to keep search results clean.

## Disclaimer

This tool is a convenience for finding relevant rules quickly. It is **not legal
advice** and is not a substitute for the official recorded documents. For an
official determination, contact the Board or the property manager (Kappes Miller).
