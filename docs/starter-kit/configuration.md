# Starter Kit Configuration

Most website setup is stored as Umbraco content, so editors can manage each site's branding, theme, navigation, and
layout in the Backoffice.

## Configure a website

1. Open **Content → Global Configuration** and select the website's settings.
2. In the **Company** settings, enter the site name and logo.
3. Open **Design** and choose the site's theme.
4. Configure the site's menu, header, footer, and domain as needed.
5. Open **Content → Getting Started** to review remaining setup steps.

Each website has its own settings. For theme controls, see [Themes and Block Grid](themes-and-block-grid.md); for
starter site creation, see [Starter Sites](starter-sites.md).

## Backoffice branding

With Starter Kit installed, the Umbraco login screen and the backoffice header show the UMBFY logo and login picture.
This comes from the UMBFY Hub, which Starter Kit installs with it.

| You want | Set |
| --- | --- |
| Umbraco's own login screen and logo | `UMBFY:Hub:Branding:Enabled` to `false` |
| Your client's logo, with the rest UMBFY | Umbraco's own `Umbraco:CMS:Content:BackOfficeLogo` (and `LoginLogoImage`, `LoginBackgroundImage`). Your value always wins. |

```json
{
  "UMBFY": {
    "Hub": {
      "Branding": {
        "Enabled": false
      }
    }
  }
}
```

Restart the site after changing it.

## Component schema options

The current package documentation shows these host-level options under `UMBFY:StarterKit`:

```json
{
  "UMBFY": {
    "StarterKit": {
      "AutoInstallComponentSchema": true,
      "InstallDemoDocumentTypes": false
    }
  }
}
```

These are example values, not a claim about defaults across package versions. Set host-level options in the
application's configuration source only after confirming the intended values for your package version with the
person responsible for your Umbraco deployment.

## Next

- [Installation](installation.md)
- [Quick Start](quick-start.md)
- [Troubleshooting](troubleshooting.md)
