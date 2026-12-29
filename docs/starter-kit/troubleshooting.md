# Starter Kit Troubleshooting

Use this page for common setup and editing issues. For site-specific workflow details, see the linked guides.

| Symptom | What to check |
| --- | --- |
| **Content → Getting Started** still shows an unfinished step | The checklist reads saved content. Save or publish the item it links to, then select **Check again**. |
| The home address shows **Page not found** on a new website | The website has no domain. See [the fix](tutorials/build-first-website.md#the-home-page-shows-page-not-found). |
| The website shown at a domain is not the site you just created | Confirm the hostname is assigned to the intended Home item or site settings. See [Starter Sites](starter-sites.md). |
| A page has no styled Starter Kit components | Confirm the site has a published theme selected. If the site uses custom templates, ask the site developer to verify Starter Kit's rendering assets are included. |
| The login screen shows broken images | The site runs UMBFY Hub 1.1.0 or earlier and was started with `dotnet run`. Update `UMBFY.Umbraco.Hub` to 1.1.1 or later; see [Installation](installation.md#5-sign-in). |
| Starter Kit sections do not appear in the Backoffice after installation | Confirm the site restarted after package installation and review the Umbraco startup log for schema or package-loading errors. |

## Related

- [Installation](installation.md)
- [Configuration](configuration.md)
- [FAQ](faq.md)
- [Reporting Issues](../shared/reporting-issues.md)
