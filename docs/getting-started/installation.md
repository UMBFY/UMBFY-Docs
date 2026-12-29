# Installing a UMBFY Package

UMBFY packages install from [NuGet](https://www.nuget.org/packages?q=UMBFY.Umbraco) like any other Umbraco package. You
do not need Node.js.

## Before you begin

- Check that your site meets the [requirements](supported-umbraco-versions.md).
- Back up the database of an existing site. Some packages add tables or document types when the site starts.

## Install the package

1. Open a terminal in the folder of your Umbraco project, where the `.csproj` file is.
2. Add the package. For example, to install Content Guard:

    ```bash
    dotnet add package UMBFY.Umbraco.ContentGuard
    ```

3. Start the site and wait until it has finished starting:

    ```bash
    dotnet run
    ```

!!! note "Pre-release versions"
    NuGet skips pre-releases unless you name the version, for example
    `dotnet add package UMBFY.Umbraco.StarterKit --version 1.0.0-rc.2`.

## Choose a package

| Package | NuGet package | Guide |
| --- | --- | --- |
| Hub | `UMBFY.Umbraco.Hub` | [Install Hub](../hub/installation.md) |
| Starter Kit | `UMBFY.Umbraco.StarterKit` (pre-release) | [Install Starter Kit](../starter-kit/installation.md) |
| Content Guard | `UMBFY.Umbraco.ContentGuard` | [Install Content Guard](../content-guard/installation.md) |
| Collaboration | `UMBFY.Umbraco.Collaboration` | [Install Collaboration](../collaboration/installation.md) |
| Property Rules | `UMBFY.Umbraco.PropertyRules` | [Install Property Rules](../property-rules/installation.md) |
| Media Order | `UMBFY.Umbraco.MediaOrder` | [Install Media Order](../media-order/installation.md) |

[Site Transfer](../site-transfer/README.md) is a release candidate and is not on NuGet yet.

## Next

- Follow the **Quick Start** of the package you installed.
- If something does not work, see [Troubleshooting](troubleshooting.md).
