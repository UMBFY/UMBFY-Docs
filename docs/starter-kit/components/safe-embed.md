# Safe Embed

A booking calendar, form or other tool from an approved provider, such as Calendly, Google Forms, Typeform, Spotify or Power BI.

| | |
| --- | --- |
| **Find it under** | Add section or block → Media |
| **Styles** | 3 |
| **Licence** | Depends on your plan. Free to try on `localhost`. |

## Add Safe Embed

1. Open a page and select **Add section or block**.
2. Under **Media**, select **Safe Embed**.
3. On the **Content** tab, fill in the fields.
4. On the **Settings** tab, choose a **Style**.
5. Select **Create**, then **Save and publish**.

!!! warning "Known issue in 1.0.0-rc.2"
    On a phone, the top and bottom of the box shown before loading can be cut off with the 16:9 size. Choose a fixed height under **Size**.

## Styles

The pictures use the [Studio theme](../themes/studio.md). Select one to see it in full.

### Centred

Heading and the embedded content centred, in a readable width.

**Use it for:** A form or a calendar.

<div class="umbfy-shots" markdown>

[![Centred on a desktop screen](../../assets/starter-kit/components/safe-embed/contained-desktop.webp){ loading=lazy }](../../assets/starter-kit/components/safe-embed/contained-desktop.webp)

[![Centred on a phone](../../assets/starter-kit/components/safe-embed/contained-phone.webp){ loading=lazy }](../../assets/starter-kit/components/safe-embed/contained-phone.webp)

</div>

### Page Width

The embedded content across the page width.

**Use it for:** A dashboard or a wide tool.

<div class="umbfy-shots" markdown>

[![Page Width on a desktop screen](../../assets/starter-kit/components/safe-embed/wide-desktop.webp){ loading=lazy }](../../assets/starter-kit/components/safe-embed/wide-desktop.webp)

[![Page Width on a phone](../../assets/starter-kit/components/safe-embed/wide-phone.webp){ loading=lazy }](../../assets/starter-kit/components/safe-embed/wide-phone.webp)

</div>

### Text Beside

Heading, description and buttons beside the embedded content (above it on phones).

**Use it for:** A tool with an explanation.

<div class="umbfy-shots" markdown>

[![Text Beside on a desktop screen](../../assets/starter-kit/components/safe-embed/split-desktop.webp){ loading=lazy }](../../assets/starter-kit/components/safe-embed/split-desktop.webp)

[![Text Beside on a phone](../../assets/starter-kit/components/safe-embed/split-phone.webp){ loading=lazy }](../../assets/starter-kit/components/safe-embed/split-phone.webp)

</div>

## Content

| Field | What it does |
| --- | --- |
| Heading | The title of the block. Optional. |
| Embed Address or Code | The address of the page to show, or the provider's embed code. Only the address in the code is used. |
| Frame Title | Describes the content for screen readers. |
| Buttons | Optional [buttons](buttons.md) under the block. |

## Settings

| Setting | What it does |
| --- | --- |
| Size | A shape such as 16:9, or a fixed height for forms that scroll. |
| Loading | Click to load (default), or load automatically. |

The other settings, such as background, width and spacing, are the same for every block. See [settings every component has](shared-settings.md).

## Tips and accessibility

- **Only approved providers are shown.** A developer can approve others with the setting `UMBFY:StarterKit:Embed:AllowedHosts`.
- **The widget needs scripts?** Use [HTML Embed](html-embed.md).

## Next

- [HTML Embed](html-embed.md)
- [All components](README.md)
