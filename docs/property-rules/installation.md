# Property Rules Installation

Install Property Rules to configure conditional property behavior on document types and element types.

## Requirements

Umbraco 17 or 18 on .NET 10. Property Rules does not need another UMBFY package.

## Install and verify

1. Add the package from the folder of your Umbraco project:

    ```bash
    dotnet add package UMBFY.Umbraco.PropertyRules
    ```

2. Start the site.
3. On first boot, the package migration creates its Property Rules storage tables.
4. In the Backoffice, open **Settings → Document Types** (or **Element Types**) and check for the **Property Rules** tab.
5. Follow [Quick Start](quick-start.md) to create a rule.

## Next

- [Configuration](configuration.md) — where rules are managed and who can manage them.
- [Writing Rules](writing-rules.md)
- [Troubleshooting](troubleshooting.md)
