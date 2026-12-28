# Starter Kit Installation

Install Starter Kit in an Umbraco project to add its website-building features to the Backoffice.

## Requirements

Umbraco 17 or 18 on .NET 10. Starter Kit installs [Hub](../hub/README.md) for you.

Starter Kit is a release candidate, so name the version when you install it.

## Install and verify

1. Add the package from the folder of your Umbraco project:

    ```bash
    dotnet add package UMBFY.Umbraco.StarterKit --version 1.0.0-rc.1
    ```

2. Start the site.
3. Allow the package schema to install during startup. The schema setup is automatic; no separate Node.js build step is required.
4. Open the Backoffice and confirm **Content → Getting Started** and **Content → Starter Sites** are available.
5. Follow [Quick Start](quick-start.md) to create a site or complete the setup checklist for an existing website.

## Next

- [Configuration](configuration.md) — site settings and component-schema options.
- [Starter Sites](starter-sites.md) — create an editable website.
- [Troubleshooting](troubleshooting.md)
