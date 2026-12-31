# Customise CSS and Views

Starter Kit gives you several ways to change how a website looks, from settings an editor changes in the backoffice to
Razor files a developer deploys. Start at the top and go down only when the level above cannot do what you need:
each step down gives you more control and more to maintain.

| You want | Use | Who |
| --- | --- | --- |
| Brand colours, fonts, spacing, corners, buttons | [The theme](#1-change-the-theme) | Editor |
| A few CSS tweaks without a deployment | [Custom CSS in the theme](#2-add-custom-css-in-the-theme) | Editor |
| Site-wide CSS kept in source control | [Your own stylesheet](#3-add-your-own-stylesheet) | Developer |
| An extra layout editors can choose for a component | [A custom layout](#4-add-a-custom-layout) | Developer |
| Different markup for a packaged layout | [A view override](#5-override-a-packaged-view) | Developer |
| A different page shell (head, header, footer order) | [A layout override](#6-override-the-page-layout) | Developer |

!!! note "Razor is never uploaded from the backoffice"
    Views are files a developer deploys with the site. Editors can change the theme and its custom CSS, but they
    cannot add or run Razor, and a content value can never point a block at a file.

## 1. Change the theme

Most re-branding needs no code. Everything in the theme reaches every component, because the packaged stylesheet
reads its colours, fonts, spacing and corners from the theme.

1. Open **Content → Global Configuration → your website → Designs** and open the theme the site uses.
2. Change the tabs you need: **Colours**, **Fonts**, **Headings**, **Spaces**, **Buttons**, **Sections** and
   **Effects**.
3. Select **Save and publish**.
4. Reload the website. The change applies to every page that uses this theme.

See [Themes](themes/README.md) for what each tab does.

## 2. Add custom CSS in the theme

Use this for small changes that no theme setting covers.

1. Open the theme under **Designs**, as in step 1.
2. Open the **Advanced** tab.
3. Enter your CSS in **Custom CSS**.
4. Select **Save and publish**, then reload the website.

You can write it in two ways:

=== "Declarations only"

    Lines without braces are applied to the theme as a whole, so you can change design tokens directly:

    ```css
    --umbfy-color-primary: #0f766e;
    --umbfy-radius-button: 999px;
    ```

=== "Full rules"

    Rules with selectors are kept as written:

    ```css
    .umbfy-cta-banner { border-top: 4px solid var(--umbfy-color-primary); }
    .umbfy-site h2 { letter-spacing: -0.01em; }
    ```

What to know:

- The CSS is part of the theme's stylesheet, so it applies only to pages that use this theme, and it comes after
  every other theme setting.
- It can be up to 8,000 characters.
- It is checked before it is published. CSS containing `<script>`, `<style>`, `@import`, `javascript:`,
  `expression(`, `behavior:` or a `url()` that points to another site or to a `data:` URI is not published at all,
  and the rest of the theme still is. Put images in the Media library or the site's own files and refer to them by
  a path on the site, such as `url(/media/abc/pattern.svg)`.
- Prefer a theme setting where one exists: a setting keeps working when you change the theme's design later.

!!! tip
    The **Custom JavaScript** field on the same tab is published as its own file, never inline in the page.

## 3. Add your own stylesheet

For CSS you want in source control and code review, add a stylesheet to the site and load it after Starter Kit's.

1. Create the file in your Umbraco project, for example `wwwroot/css/site.css`. It is served as `/css/site.css`.
2. Style through the theme's tokens, so the file follows whatever theme an editor chooses:

    ```css
    .umbfy-cta-banner {
      border-radius: var(--umbfy-radius-large, 1rem);
      padding-block: var(--umbfy-space-8, 2rem);
    }

    .umbfy-hero h1 {
      font-family: var(--umbfy-font-family-heading, serif);
      color: var(--umbfy-color-text-heading, inherit);
    }
    ```

3. Load it after `@await Html.UmbfyHeadAsync()`. If you use Starter Kit's packaged page layout, copy that layout
   into your site first (see [step 6](#6-override-the-page-layout)) and add the link there:

    ```razor
    @await Html.UmbfyHeadAsync()
    <link rel="stylesheet" href="~/css/site.css" asp-append-version="true" />
    @RenderSection("head", required: false)
    ```

    `asp-append-version` adds a version to the file's address, so visitors get the new file after each deployment.

4. Deploy the site and reload a page. In the browser's developer tools, check that `site.css` comes after the
   Starter Kit stylesheets in the page's `<head>`.

Find the class to target by inspecting the page: every block's outer element carries `data-umbfy-component` and
`data-umbfy-variant`, along with its `umbfy-…` classes.

!!! tip "Use the tokens, not fixed values"
    `var(--umbfy-color-primary)`, `var(--umbfy-space-6)`, `var(--umbfy-radius-button)` and the other
    `--umbfy-*` properties come from the theme. A rule written with them changes with the theme; a fixed colour
    does not.

## 4. Add a custom layout

A custom layout adds a new choice to a component's style picker, beside the packaged ones. Use it when you want a
different design for a component and still want the packaged layouts and their fixes. It is the recommended way to
change a component's markup.

### Step 1: register the layout

Add a composer to your Umbraco project:

```csharp
using UMBFY.Umbraco.StarterKit.Components;
using Umbraco.Cms.Core.Composing;

public sealed class AcmeLayoutsComposer : IComposer
{
    public void Compose(IUmbracoBuilder builder)
    {
        builder.Services.AddUmbfyComponentVariant(new CustomComponentVariant(
            ComponentId: "umbfy.component.hero",
            Id: "acme.split-hero",
            Name: "Split hero",
            Description: "Headline beside a full-bleed photograph.",
            Stylesheet: "/App_Plugins/Acme/acme-layouts.css"));
    }
}
```

To register several at once, use `AddUmbfyComponentVariants([...])`.

The **Id** is `vendor.name`, in lower case letters, digits and hyphens, for example `acme.split-hero`:

- The vendor half (`acme`) is your own name. It keeps your layouts apart from other developers' and names the folder
  the view lives in. `umbfy` is reserved.
- The id is saved on every block that uses the layout. Treat it as permanent: renaming it loses the editors' choice.

### Step 2: create the view

Create the Razor file at:

```text
Views/Partials/Umbfy/Components/{ComponentFolder}/{vendor}/{LayoutName}.cshtml
```

For `acme.split-hero` on the Hero, that is `Views/Partials/Umbfy/Components/Hero/acme/SplitHero.cshtml`. The part of
the id after the dot becomes the file name in Pascal case.

The view receives the same model as the component's packaged views. The simplest layout wraps the packaged markup,
so it keeps the site's theme and every future fix:

```razor
@model UMBFY.Umbraco.StarterKit.Components.Sections.HeroRenderModel
@inject UMBFY.Umbraco.StarterKit.Components.Rendering.IFoundationMarkupRenderer Renderer

<div class="acme-split-hero">
    @Html.Raw(Renderer.RenderHero(Model))
</div>
```

To write the markup yourself, use the model's properties directly. The `@model` line of the component's packaged
view (step 5's table) tells you the model type.

### Step 3: add the stylesheet

Create the file named on the registration, for example `wwwroot/App_Plugins/Acme/acme-layouts.css`:

```css
.acme-split-hero {
  border-block-end: 4px solid var(--umbfy-color-primary, #2563eb);
  padding-block-end: var(--umbfy-space-6, 1.5rem);
}
```

Starter Kit links it only on pages that use one of your layouts, once per page, after the theme and Starter Kit's
own stylesheet. The path must start with `/App_Plugins/` and end in `.css`; any other address is refused when the
site starts. To make browsers fetch a new version, change the address yourself, for example
`/App_Plugins/Acme/acme-layouts.css?v=2`.

### Step 4: deploy and use it

1. Build and deploy the site, then restart it.
2. In the backoffice, open a page, open a Hero block's settings and open its style picker.
3. Choose **Split hero**. It is marked "Added by acme".
4. Save and publish, then check the page.

What happens if something goes wrong:

| Problem | Result |
| --- | --- |
| The registration breaks a rule (bad id, unknown component, id already used) | The layout is left out and the reason is written to the log. The site still starts. |
| The view file is missing | The block shows the component's default layout. The editor's choice is kept, so the layout comes back when you deploy the file. |
| The view throws an error | The error is logged and the block falls back to the default layout. The page still renders. |

The `acme` folder is yours: upgrading Starter Kit never writes to it.

## 5. Override a packaged view

An override replaces the packaged markup of a layout with your own file at the same path. Use it when you need
every block of a component to render differently.

!!! warning "An overridden view no longer receives fixes"
    Once your file replaces a packaged view, improvements to that view in later Starter Kit releases do not reach
    your site. Prefer the theme, CSS or [a custom layout](#4-add-a-custom-layout), and check your overrides after
    each upgrade.

### Step 1: find the file to create

Starter Kit looks for a block's view in this order and uses the first file it finds:

1. `Views/Partials/Umbfy/Components/{Folder}/{Variant}.cshtml`: one layout only.
2. `Views/Partials/Umbfy/Components/{Folder}/Default.cshtml`: every layout of the component.
3. The packaged markup.

`{Variant}` is the layout's id in Pascal case. Inspect a block on the page to see it: `data-umbfy-variant="split-left"`
means `SplitLeft.cshtml`.

| Component | Folder | Model (`@model`) |
| --- | --- | --- |
| Hero | `Hero` | `UMBFY.Umbraco.StarterKit.Components.Sections.HeroRenderModel` |
| Text | `TextSection` | `UMBFY.Umbraco.StarterKit.Components.Models.TextSectionRenderModel` |
| Call to Action | `CtaBanner` | `UMBFY.Umbraco.StarterKit.Components.Marketing.MarketingRenderModel<UMBFY.Umbraco.StarterKit.Components.Marketing.CtaBannerContent>` |
| Cards | `CardGrid` | `UMBFY.Umbraco.StarterKit.Components.Marketing.MarketingRenderModel<UMBFY.Umbraco.StarterKit.Components.Marketing.CardGridContent>` |
| Features | `FeatureGrid` | `UMBFY.Umbraco.StarterKit.Components.Marketing.MarketingRenderModel<UMBFY.Umbraco.StarterKit.Components.Marketing.FeatureGridContent>` |

Every other component works the same way; the first line of its packaged view names its model. Its folder is one of `CaseStudy`, `CodeBlock`, `ContentMedia`, `Countdown`,
`Embed`, `FaqAccordion`, `HtmlEmbed`, `IconList`, `Image`, `ImageGallery`, `InstagramFeed`, `LogoCloud`, `Map`,
`PricingTable`, `Process`, `RelatedContent`, `Schedule`, `Section`, `SiteMap`, `Spacer`, `Statistics`, `Tabs`,
`Team`, `Testimonials`, `ThreeColumns`, `TwoColumns` and `VideoEmbed`.

### Step 2: start from the packaged view

Each packaged view states its model on its first lines. Most of them hand the model to Starter Kit's renderer, for
example the Call to Action:

```razor
@model UMBFY.Umbraco.StarterKit.Components.Marketing.MarketingRenderModel<UMBFY.Umbraco.StarterKit.Components.Marketing.CtaBannerContent>
@inject UMBFY.Umbraco.StarterKit.Components.Marketing.IMarketingMarkupRenderer Renderer
@Html.Raw(Renderer.RenderCtaBanner(Model))
```

### Step 3: create your file

Create `Views/Partials/Umbfy/Components/CtaBanner/Default.cshtml` in your project with the same `@model` line, then
either wrap the packaged markup or write your own:

```razor
@model UMBFY.Umbraco.StarterKit.Components.Marketing.MarketingRenderModel<UMBFY.Umbraco.StarterKit.Components.Marketing.CtaBannerContent>
@inject UMBFY.Umbraco.StarterKit.Components.Marketing.IMarketingMarkupRenderer Renderer

<div class="acme-cta">
    @Html.Raw(Renderer.RenderCtaBanner(Model))
</div>
```

When you write your own markup, keep these on your outer element so the theme and the block's settings still apply:

- `data-umbfy-theme="@Model.ThemeScopeAttribute"`
- `class="@Model.CssClasses"`
- `style="@Model.InlineStyle"` and `id="@Model.AnchorId"` when they are set

Razor encodes values for you. Do not use `Html.Raw` on content values that came from editors; the packaged
renderer has already cleaned the rich text it outputs.

### Step 4: deploy and check

1. Build and deploy the site.
2. **Restart the site.** Starter Kit remembers which views exist when it first renders them, so a new file is only
   picked up after a restart.
3. Reload a page that uses the component and check it in preview and on the live site.

If your view throws an error, the block falls back to the packaged markup and the error is written to the log.

## 6. Override the page layout

Every Starter Kit page renders through two views:

- `Views/Umbfy/Layout.cshtml`: the `<html>` and `<head>`, the header, breadcrumbs and footer.
- `Views/Umbfy/Page.cshtml`: the page title banner and the page's blocks.

To change them:

1. Create `Views/Umbfy/Layout.cshtml` (or `Page.cshtml`) in your project with the packaged content as a starting
   point. The packaged layout is:

    ```razor
    @inherits Umbraco.Cms.Web.Common.Views.UmbracoViewPage
    @using UMBFY.Umbraco.StarterKit.SiteBuilder
    @using UMBFY.Umbraco.StarterKit.SiteBuilder.Site
    @{
        var site = await Html.UmbfySiteAsync();
        var crumbs = site.BreadcrumbChrome;
    }
    <!DOCTYPE html>
    <html lang="@site.Seo.Language" dir="@(site.Render.Rtl ? "rtl" : "ltr")" data-umbfy-theme="@site.Render.ThemeScope">
    <head>
        <meta charset="utf-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1" />
        @await Html.UmbfyHeadAsync()
        @RenderSection("head", required: false)
    </head>
    <body class="umbfy-site" data-umbfy-theme="@site.Render.ThemeScope">
        <a class="umbfy-skip-link" href="#umbfy-main">@site.Render.Texts[UMBFY.Umbraco.StarterKit.SiteBuilder.Forms.FormTexts.SkipToContent]</a>
        @await Html.UmbfyHeaderAsync()
        @if (crumbs.Placement == BreadcrumbPlacement.AfterHeader)
        {
            @await Html.UmbfyBreadcrumbsAsync()
        }
        <main id="umbfy-main" class="@site.MainClass" tabindex="-1">
            @if (crumbs.Placement == BreadcrumbPlacement.InBanner)
            {
                @await Html.UmbfyBreadcrumbsAsync(inBanner: Model.UmbfyStartsWithHero())
            }
            else if (crumbs.Placement == BreadcrumbPlacement.AfterBanner && !Model.UmbfyStartsWithHero())
            {
                @await Html.UmbfyBreadcrumbsAsync()
            }
            @RenderBody()
        </main>
        @if (crumbs.Placement == BreadcrumbPlacement.BeforeFooter)
        {
            @await Html.UmbfyBreadcrumbsAsync()
        }
        @await Html.UmbfyCommonNoticeAsync()
        @await Html.UmbfyFooterAsync()
        @Html.UmbfyScripts()
        @await Html.UmbfyConsentAsync()
        @RenderSection("scripts", required: false)
    </body>
    </html>
    ```

2. Make your change, for example the stylesheet link from [step 3](#3-add-your-own-stylesheet), an analytics tag,
   or extra markup around the header.
3. Keep `UmbfyHeadAsync()`, `UmbfyScripts()` and `UmbfyConsentAsync()`. They load the theme, the component styles
   and scripts, the page's SEO tags and cookie consent; without them components lose their styling or behaviour.
4. Deploy and restart the site.

You can also assign your own Umbraco template to the Home or Page document type. Starter Kit then renders that
template instead of its own. Inside any template, the same helpers work:

```razor
@inherits Umbraco.Cms.Web.Common.Views.UmbracoViewPage
@using UMBFY.Umbraco.StarterKit.SiteBuilder
<!DOCTYPE html>
<html>
<head>@await Html.UmbfyHeadAsync()</head>
<body data-umbfy-theme="@((await Html.UmbfySiteAsync()).Render.ThemeScope)">
    @await Html.UmbfyHeaderAsync()
    @await Html.UmbfyBlocksAsync(Model, "myBlockGrid")
    @await Html.UmbfyFooterAsync()
    @Html.UmbfyScripts()
</body>
</html>
```

`UmbfyBlocksAsync` renders a Block Grid or Block List property by its alias. Sites that render blocks with
Umbraco's own `GetBlockGridHtmlAsync()` also work: Starter Kit ships a `Views/Partials/blockgrid/Components` view
for every block it adds.

## After an upgrade

When you update the Starter Kit package:

1. Read the package's release notes for changes to the components you have overridden.
2. Compare your overridden views and your copied `Layout.cshtml` with the new packaged ones, and bring over
   anything you want to keep.
3. Custom layouts, your own stylesheets and the theme's custom CSS need no changes: the package never writes to
   them.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| A new view file is ignored | Restart the site. Check the path and the file name's Pascal case against `data-umbfy-variant`. |
| A block shows the default layout instead of yours | The view threw an error or is missing. Check the site log. |
| A custom layout is not in the style picker | Check the log at start-up for the reason it was left out: the id, the component id or the stylesheet path. |
| Custom CSS in the theme has no effect | Check the CSS for a refused item (see [step 2](#2-add-custom-css-in-the-theme)), publish the theme, and check that the page uses that theme. |
| Your stylesheet loses to Starter Kit's | Load it after `UmbfyHeadAsync()`, or use a selector that is at least as specific. |

## Related guides

- [Themes](themes/README.md): the theme tabs and the ready designs.
- [Themes and Block Grid](themes-and-block-grid.md): choosing a theme and building pages.
- [Configuration](configuration.md): website settings.
