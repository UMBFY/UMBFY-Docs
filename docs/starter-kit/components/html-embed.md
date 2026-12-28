# HTML Embed

A provider's widget code, including its scripts, such as weather, reviews or booking. Only administrators can add or change it.

| | |
| --- | --- |
| **Find it under** | Add section or block → Media |
| **Styles** | 3 |
| **Licence** | Depends on your plan. Free to try on `localhost`. |

## Add HTML Embed

1. Open a page and select **Add section or block**.
2. Under **Media**, select **HTML Embed**.
3. On the **Content** tab, fill in the fields.
4. On the **Settings** tab, choose a **Style**.
5. Select **Create**, then **Save and publish**.

## Styles

The pictures use the [Studio theme](../themes/studio.md). Select one to see it in full.

### Centred

Heading and the widget centred, in a readable width.

**Use it for:** A single widget.

<div class="umbfy-shots" markdown>

[![Centred on a desktop screen](../../assets/starter-kit/components/html-embed/contained-desktop.webp){ loading=lazy }](../../assets/starter-kit/components/html-embed/contained-desktop.webp)

[![Centred on a phone](../../assets/starter-kit/components/html-embed/contained-phone.webp){ loading=lazy }](../../assets/starter-kit/components/html-embed/contained-phone.webp)

</div>

### Page Width

The widget across the page width.

**Use it for:** A wide widget, such as reviews.

<div class="umbfy-shots" markdown>

[![Page Width on a desktop screen](../../assets/starter-kit/components/html-embed/wide-desktop.webp){ loading=lazy }](../../assets/starter-kit/components/html-embed/wide-desktop.webp)

[![Page Width on a phone](../../assets/starter-kit/components/html-embed/wide-phone.webp){ loading=lazy }](../../assets/starter-kit/components/html-embed/wide-phone.webp)

</div>

### Text Beside

Heading, description and buttons beside the widget (above it on phones).

**Use it for:** A widget with an explanation.

<div class="umbfy-shots" markdown>

[![Text Beside on a desktop screen](../../assets/starter-kit/components/html-embed/split-desktop.webp){ loading=lazy }](../../assets/starter-kit/components/html-embed/split-desktop.webp)

[![Text Beside on a phone](../../assets/starter-kit/components/html-embed/split-phone.webp){ loading=lazy }](../../assets/starter-kit/components/html-embed/split-phone.webp)

</div>

## Content

| Field | What it does |
| --- | --- |
| Heading | The title of the block. Optional. |
| HTML and Scripts | The code exactly as the provider gives it. |
| Frame Title | Describes the widget for screen readers. |
| Buttons | Optional [buttons](buttons.md) under the block. |

## Settings

| Setting | What it does |
| --- | --- |
| Size | Fit content (default), a shape, or a fixed height. |
| Loading | Click to load (default), or load automatically. |

The other settings, such as background, width and spacing, are the same for every block. See [settings every component has](shared-settings.md).

## Tips and accessibility

- **The code runs in a closed frame.** It can't read your website, your visitors' logins or the backoffice.
- **Use [Safe Embed](safe-embed.md) when you can.** It is simpler, and editors can use it too.

## Next

- [Instagram Feed](instagram-feed.md)
- [All components](README.md)
