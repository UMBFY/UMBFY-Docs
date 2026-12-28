---
description: What you need before you install UMBFY Starter Kit on Umbraco 17 or 18.
---

# Starter Kit Requirements

Check these before you install Starter Kit.

| Requirement | Supported |
| --- | --- |
| Umbraco | 17 and 18 |
| .NET SDK | 10 |
| Database | SQLite for local development, SQL Server for a live site |
| Node.js | Not needed |

This guide was tested on new sites with Umbraco 17.9.0 and 18.4.0 on SQLite, and Umbraco 18.4.0 on SQL Server.

!!! warning "Umbraco 19 is not supported yet"
    Umbraco 19 is now the latest version, so `dotnet new install Umbraco.Templates` gives you Umbraco 19 unless you name
    a version. [Installation](installation.md) shows the command to use.

## Your computer

- Check the .NET SDK with `dotnet --list-sdks`. The list must include a version that starts with `10.0`.
- The Backoffice needs HTTPS. If your browser does not trust your local site, run `dotnet dev-certs https --trust` once.

## What Starter Kit adds

- **[Hub](../hub/README.md)**, which adds the **UMBFY** section to the Backoffice.
- Document types, data types and blocks for building websites. They are created when the site starts.
- Database tables for themes, form submissions and newsletter sign-ups.

Installing it does not create pages. You choose when to [create a website](starter-sites.md).

## Licence

You do not need a licence on a local site: every feature works on `localhost`. See
[Plans and Licensing](../getting-started/licensing.md#starter-kit) before you go live.

## Next

- [Installation](installation.md)
