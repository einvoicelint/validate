# EinvoiceLint GitHub Action

Fail the build when an XRechnung, ZUGFeRD, Factur-X or EN 16931 invoice is invalid. Errors show up as annotations in the pull request, with a plain-language fix and a link to the rule.

```yaml
name: e-invoices
on: [push, pull_request]
jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - id: einvoice
        uses: einvoicelint/validate@v1
        with:
          path: test/fixtures/invoices
          api-key: ${{ secrets.EINVOICELINT_API_KEY }}
          strict-hybrid: true
          report-path: artifacts/einvoicelint-report.json
      - if: always()
        uses: actions/upload-artifact@v4
        with:
          name: einvoicelint-report
          path: ${{ steps.einvoice.outputs.report-path }}
```

| Input | Default | |
|---|---|---|
| `path` | required | Files or directories, space-separated |
| `api-key` | empty | Free key (100 validations/month): <https://einvoicelint.com/#pricing>. Without a key the API allows 10 calls per day. |
| `lang` | `en` | `en`, `de`, or `fr` |
| `fail-on` | `error` | `error` or `warning` |
| `strict-hybrid` | `false` | Require all 3 layers (XML, PDF/A-3, and visual PDF-to-XML consistency with > 0 checked fields) to be verified on every PDF. Fails the build if visual consistency was skipped or checked 0 fields. |
| `report-path` | empty | Save the full JSON validation report (all layer results, `rulesVersion`/`ruleSets`, and signed Ed25519 `attestation`) to this path. Written even when validation fails so it can be uploaded as a CI artifact. |

| Output | |
|---|---|
| `report-path` | Path to the written JSON report (when `report-path` input is set and the file was created). |

Typical use: generate invoices in your test suite (from your ERP, shop plugin or invoice library) and validate them on every commit, so a refactoring never ships a broken XRechnung or mismatched ZUGFeRD PDF.

Files are validated in memory by the EinvoiceLint API and not stored. Uses the [`einvoicelint`](https://www.npmjs.com/package/einvoicelint) CLI.

License: MIT
