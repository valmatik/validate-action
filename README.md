# ValMatik Validate Action

GitHub Action for validating e-invoices (`EN 16931`, `Peppol BIS 3.0 / 3.1`, `W3C XSD 1.0`, `ISO Schematron`) using the zero-dependency Rust **[ValMatik](https://github.com/valmatik/valmatik)** CLI.

- Downloads the pinned Linux (`x86_64` or `aarch64`) release binary from `valmatik/valmatik` and verifies its SHA-256 digest against `SHA256SUMS.txt`.
- Runs 100% offline inside the GitHub Actions runner — zero external API calls, zero document uploads.
- Emits native GitHub Actions annotations (`--format github`), SARIF 2.1.0 (`--format sarif`), JSON, or standalone HTML reports.

## Usage

```yaml
name: Validate E-Invoices

on: [pull_request]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: valmatik/validate-action@v1
        with:
          files: "fixtures/*.xml"
          schematron: "rules/CEN-EN16931-UBL.sch rules/PEPPOL-EN16931-UBL.sch"
          format: "github"
```

## Inputs

| Input | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `files` | Yes | — | Space-separated file paths or glob patterns of XML / Factur-X PDF invoices. |
| `schematron` | No | `""` | Space-separated `.sch` rule files passed via `--sch`. |
| `xsd` | No | `""` | Optional W3C XSD 1.0 schema path passed via `--xsd`. |
| `format` | No | `github` | Output format (`github`, `pretty`, `json`, `sarif`, `html`). |
| `version` | No | `v1.1.0` | Pinned `valmatik/valmatik` release tag. |

## License

Dual-licensed under `Apache-2.0 OR MIT` (`Copyright (c) 2025-2026 Can Matik`).
