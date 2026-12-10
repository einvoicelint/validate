# EinvoiceLint GitHub Action

Fail the build when an XRechnung, ZUGFeRD, Factur-X or EN 16931 invoice is invalid. Errors show up as annotations in the pull request, with a plain-language fix and a link to the rule.

```yaml
name: e-invoices
on: [push, pull_request]
jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: einvoicelint/validate@v1
        with:
          path: test/fixtures/invoices
          api-key: ${{ secrets.EINVOICELINT_API_KEY }}
```

| Input | Default | |
|---|---|---|
| `path` | required | Files or directories, space-separated |
| `api-key` | empty | Free key (100 validations/month): <https://einvoicelint.com/#pricing>. Without a key a small hourly limit applies. |
| `lang` | `en` | `en` or `de` |
| `fail-on` | `error` | `error` or `warning` |

Typical use: generate invoices in your test suite (from your ERP, shop plugin or invoice library) and validate them on every commit, so a refactoring never ships a broken XRechnung.

Files are validated in memory by the EinvoiceLint API and not stored. Uses the [`einvoicelint`](https://www.npmjs.com/package/einvoicelint) CLI.

License: MIT
