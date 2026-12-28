# Plans and Licensing

Some UMBFY features are free and others need a licence. Each package lists what is included.

| Package | What is free and what is paid |
| --- | --- |
| Starter Kit | [Starter Kit licensing](#starter-kit) |
| Content Guard | [Content Guard editions](../content-guard/editions.md) |
| Site Transfer | [Site Transfer editions](../site-transfer/editions-and-licensing.md) |

## Two ways to license a site

- **UMBFY account:** connect the site with [Hub](../hub/account.md) and it picks up your subscription.
- **Licence key:** paste a key in the Backoffice, or deploy it with the site's configuration.

Licences are checked on your own server. A network problem never removes a licence key that is already installed.

## Starter Kit

### What is included without a licence

Sections, columns, images and spacers, Text, Hero, the contact form, search results, Site Map, the Neutral look and the Blank
website. Header and footer items are always included too, except the phone bottom bar.

Other blocks, looks, starter sites and modules depend on your plan. If a plan does not include a block that is already
on a page, visitors no longer see it. The content is kept and comes back when the plan includes it.

### Where a licence applies

| Address | Covered |
| --- | --- |
| The licensed domain, with and without `www.` | Yes |
| Staging and test subdomains, such as `staging.` or `uat.` | Yes |
| Other subdomains, such as `shop.` | No, only the free features |
| Local development: `localhost`, `*.localhost`, `*.local` and `*.test` | Every feature, no licence needed |

!!! tip "Check your plan before you go live"
    A local site shows every feature. Open **UMBFY → Starter Kit → Licence** to see what the live site will include.

### Add a licence key

1. Sign in to the Backoffice as an administrator.
2. Open **UMBFY → Starter Kit → Licence**.
3. Paste the key, which starts with `UMBFY1.`, and choose **Add licence**.
4. Check the plan, the end date and the list of features.

You can also deploy the key with the site. Keep it in an environment variable or a secret store, not in source control:

```json
{
  "UMBFY": {
    "StarterKit": {
      "Licensing": {
        "Keys": [ "UMBFY1.<your key>" ]
      }
    }
  }
}
```

### When a licence key ends

An expired key keeps working for 14 days, and the Licence page shows a warning. After that the site goes back to the
free features.
