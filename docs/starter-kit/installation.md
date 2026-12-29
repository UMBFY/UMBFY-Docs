---
description: Install UMBFY Starter Kit on a new or existing Umbraco 17 or 18 site.
---

# Starter Kit Installation

Install Starter Kit on a new Umbraco site, or add it to a site you already have. Check the
[requirements](requirements.md) first.

## Install on a new site

### 1. Create the Umbraco site

Install the Umbraco templates for the version you want:

=== "Umbraco 18"

    ```bash
    dotnet new install Umbraco.Templates::18.4.0
    ```

=== "Umbraco 17"

    ```bash
    dotnet new install Umbraco.Templates::17.9.0
    ```

Then create the site. Use your own name, email and password:

```bash
dotnet new umbraco --name MyWebsite --friendly-name "Your Name" --email "you@example.com" --password "<a strong password>" --development-database-type SQLite
```

```bash
cd MyWebsite
```

!!! note
    The template saves this login in `appsettings.Development.json`. Do not commit that file with a real password.

### 2. Add Starter Kit

```bash
dotnet add package UMBFY.Umbraco.StarterKit --version 1.0.0-rc.2
```

Starter Kit is a release candidate, so you have to name the version.

### 3. Fix the Umbraco security warning

Umbraco 17.9.0 and 18.4.0 show warning `NU1903` about `Microsoft.Bcl.Cryptography`. It comes from Umbraco, not from
Starter Kit. This command fixes it:

```bash
dotnet add package Microsoft.Bcl.Cryptography --version 10.0.16
```

### 4. Start the site

```bash
dotnet run
```

The first start takes about half a minute. Umbraco creates its database, then Starter Kit adds its content types. Until
that is finished, the site shows an **Updating** page.

### 5. Sign in

Open the `https://` address from the terminal and add `/umbraco`. Sign in with the email and password from step 1.

The login screen and the backoffice header show the UMBFY logo. Starter Kit turns this on; see
[Configuration](configuration.md#backoffice-branding) to keep Umbraco's own look or use your client's logo.

!!! warning "Known issue in 1.0.0-rc.2: login images missing with `dotnet run`"
    When you start the site with `dotnet run`, the login screen shows broken images instead of the UMBFY logo and
    picture. A published site (`dotnet publish`), which is how you deploy, shows them correctly. Until a fix is
    released, you can start the site with the images switched off:

    ```bash
    UMBFY__Hub__Branding__Enabled=false dotnet run
    ```

    On Windows PowerShell, run `$env:UMBFY__Hub__Branding__Enabled="false"` first, then `dotnet run`.

The **Content** section opens on **Starter Sites**:

![The Starter Sites tab in the Content section, with five starter sites to choose from](../assets/starter-kit/starter-sites.jpg)

## Install on an existing site

1. Back up the database and the project.
2. Check that the site runs Umbraco 17 or 18.
3. Run this in the folder of the site's `.csproj` file:

    ```bash
    dotnet add package UMBFY.Umbraco.StarterKit --version 1.0.0-rc.2
    ```

4. Start the site. Visitors see an **Updating** page while the content types are added, so choose a quiet moment on a
   live site.

Starter Kit adds its own content types next to yours.

## Check the installation

Open **UMBFY → Starter Kit → Installation**. It should say **Up to date**.

![The Installation page, showing that the content structure is up to date](../assets/starter-kit/installation-status.jpg)

If you do not see the **UMBFY** section, ask an administrator to add it to your user group. The Administrators group gets
it automatically.

## If something goes wrong

| What you see | What to do |
| --- | --- |
| `There are no stable versions available` | Add `--version 1.0.0-rc.2` to the command. |
| `NU1107: Version conflict detected for Umbraco.Cms.Core` | The site runs Umbraco 19. Create it with the Umbraco 17 or 18 template. |
| `NU1008: ... cannot define a value for Version` | The project keeps its versions in `Directory.Packages.props`. Use `dotnet add package` instead of editing the `.csproj` file. |
| `This server only accepts HTTPS requests` | Open the `https://` address of the site, not the `http://` one. |
| The site keeps showing **Updating** | Look for errors in the log files in `umbraco/Logs`. |
| The login screen shows broken images | You started the site with `dotnet run`. See the known issue under [Sign in](#5-sign-in). |

More help: [Troubleshooting](troubleshooting.md).

## Next

- [Build your first website](tutorials/build-first-website.md)
- [Starter Sites](starter-sites.md)
