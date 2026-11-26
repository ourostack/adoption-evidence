# adoption-evidence

Evidence a product in a private repository publishes about itself for the [Ouro UI adoption ledger](https://ui.ouroboros.bot/adoption/), which a public run can't read from the product's repository or its CI runs.

Each product's own CI writes one file, `<product id>.json`, with a write deploy key of its own, after a release ships. The ledger's config (`scripts/adoption/ledger.config.json` in [ourostack/ouro-ui](https://github.com/ourostack/ouro-ui)) names the file under the product's `published`, and the ledger reads it.

```json
{
  "schema": 1,
  "product": "<product id>",
  "publishedAt": "<ISO time>",
  "commit": "<the product's commit>",
  "pins": { "Ouro HX": "v1.3.0" },
  "hx": { "installed": 0, "used": 0, "otherControls": 0, "statesRead": 0 },
  "xray": { "reports": [{ "tool": "ax-xray", "at": "<ISO time>", "checker": "1.8.0", "claimSet": { "version": "1.9.0", "hash": "<sha256>" }, "surfaces": ["cli"], "summary": { "claims": 0, "holding": 0, "must": 0, "mustHolding": 0 } }] }
}
```

The ledger counts a file only when it is schema 1, for that product, dated in the past, at most 7 days old and in whole numbers. Files carry counts, versions and component names only: no names, text or ids from the product's data.
