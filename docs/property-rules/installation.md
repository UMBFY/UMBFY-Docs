# Property Rules Installation

Install Property Rules to configure conditional property behavior on document types and element types.

## Requirements

The package documentation lists Umbraco CMS 17 and 18 as supported. The package ID is
`UMBFY.Umbraco.PropertyRules`. Property Rules does not require another UMBFY package.

## Install and verify

1. Add `UMBFY.Umbraco.PropertyRules` to the Umbraco project from your configured package source.
2. Restore the project and start the site.
3. On first boot, the package migration creates its Property Rules storage tables.
4. In the Backoffice, open **Settings → Document Types** (or **Element Types**) and check for the **Property Rules** tab.
5. Follow [Quick Start](quick-start.md) to create a rule.

## Next

- [Configuration](configuration.md) — where rules are managed and who can manage them.
- [Writing Rules](writing-rules.md)
- [Troubleshooting](troubleshooting.md)
