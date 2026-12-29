# Cards

Cards with a picture, a short text and a link. Good for services, products and entry points to other pages.

| | |
| --- | --- |
| **Find it under** | Add section or block → Features & Lists |
| **Styles** | 7 |
| **Licence** | Depends on your plan. Free to try on `localhost`. |

## Add Cards

1. Open a page and select **Add section or block**.
2. Under **Features & Lists**, select **Cards**.
3. On the **Content** tab, fill in the fields.
4. On the **Settings** tab, choose a **Style**.
5. Select **Create**, then **Save and publish**.

## Styles

The pictures use the [Studio theme](../themes/studio.md). Select one to see it in full.

### Standard

Balanced card layout.

**Use it for:** Most cards.

<div class="umbfy-shots" markdown>

[![Standard on a desktop screen](../../assets/starter-kit/components/cards/standard-desktop.webp){ loading=lazy }](../../assets/starter-kit/components/cards/standard-desktop.webp)

[![Standard on a phone](../../assets/starter-kit/components/cards/standard-phone.webp){ loading=lazy }](../../assets/starter-kit/components/cards/standard-phone.webp)

</div>

### Image Top

Media above text.

**Use it for:** Cards led by a photo.

<div class="umbfy-shots" markdown>

[![Image Top on a desktop screen](../../assets/starter-kit/components/cards/image-top-desktop.webp){ loading=lazy }](../../assets/starter-kit/components/cards/image-top-desktop.webp)

[![Image Top on a phone](../../assets/starter-kit/components/cards/image-top-phone.webp){ loading=lazy }](../../assets/starter-kit/components/cards/image-top-phone.webp)

</div>

### Image Side

Inset image beside the text on wide cards (two columns or fewer); on top when narrow.

**Use it for:** One or two cards per row with a small picture.

<div class="umbfy-shots" markdown>

[![Image Side on a desktop screen](../../assets/starter-kit/components/cards/image-side-desktop.webp){ loading=lazy }](../../assets/starter-kit/components/cards/image-side-desktop.webp)

[![Image Side on a phone](../../assets/starter-kit/components/cards/image-side-phone.webp){ loading=lazy }](../../assets/starter-kit/components/cards/image-side-phone.webp)

</div>

!!! tip
    The picture sits beside the text only with two columns or fewer. Set **Columns** to 2.

### Horizontal

Image edge to edge beside the text on wide cards; on top when narrow.

**Use it for:** One or two cards per row with a large picture.

<div class="umbfy-shots" markdown>

[![Horizontal on a desktop screen](../../assets/starter-kit/components/cards/horizontal-desktop.webp){ loading=lazy }](../../assets/starter-kit/components/cards/horizontal-desktop.webp)

[![Horizontal on a phone](../../assets/starter-kit/components/cards/horizontal-phone.webp){ loading=lazy }](../../assets/starter-kit/components/cards/horizontal-phone.webp)

</div>

!!! tip
    The picture sits beside the text only with two columns or fewer. Set **Columns** to 2.

### Featured

Emphasized first card.

**Use it for:** One card that matters more than the rest.

<div class="umbfy-shots" markdown>

[![Featured on a desktop screen](../../assets/starter-kit/components/cards/featured-desktop.webp){ loading=lazy }](../../assets/starter-kit/components/cards/featured-desktop.webp)

[![Featured on a phone](../../assets/starter-kit/components/cards/featured-phone.webp){ loading=lazy }](../../assets/starter-kit/components/cards/featured-phone.webp)

</div>

### Minimal

Text-forward cards.

**Use it for:** Cards without pictures.

<div class="umbfy-shots" markdown>

[![Minimal on a desktop screen](../../assets/starter-kit/components/cards/minimal-desktop.webp){ loading=lazy }](../../assets/starter-kit/components/cards/minimal-desktop.webp)

[![Minimal on a phone](../../assets/starter-kit/components/cards/minimal-phone.webp){ loading=lazy }](../../assets/starter-kit/components/cards/minimal-phone.webp)

</div>

### Bento

A tiled layout: a large lead card, a wide card and smaller tiles, repeating every six cards. Even cards on phones.

**Use it for:** A home page with a more designed look.

<div class="umbfy-shots" markdown>

[![Bento on a desktop screen](../../assets/starter-kit/components/cards/bento-desktop.webp){ loading=lazy }](../../assets/starter-kit/components/cards/bento-desktop.webp)

[![Bento on a phone](../../assets/starter-kit/components/cards/bento-phone.webp){ loading=lazy }](../../assets/starter-kit/components/cards/bento-phone.webp)

</div>

## Content

| Field | What it does |
| --- | --- |
| Heading | The title of the block. Optional. |
| Items | Each has a **Title**, **Description**, **Eyebrow**, **Badge**, **Image**, **Link**, **Icon** and **Buttons**. |
| Columns | Cards per row on a desktop, 1 to 6. The default is 3. |
| Buttons | Optional [buttons](buttons.md) under the block. |

## Settings

| Setting | What it does |
| --- | --- |
| Grid Layout | Columns, gap and alignment for desktop, tablet and phone. It overrides **Columns**. |
| Gap | Space between the items. |

The other settings, such as background, width and spacing, are the same for every block. See [settings every component has](shared-settings.md).

### Settings of one card

Each card has settings of its own: open the block, then select **Edit settings** (the gear) on the card. Empty
settings follow the block's **Style**.

| Tab | Setting | What it does |
| --- | --- | --- |
| Design | Card type | How the card is built: **Standard** (image, then text), **Icon** (icon instead of an image), **Image** (large image, short text), **Image behind** (text on the photo), **Featured** (stands out in the grid), **Horizontal** (image beside the text) or **Minimal** (text only, no panel). |
| Design | Background | Colour scheme, gradient or photo of this card only. |
| Design | Card style | Look, corners, shadow, border, padding and hover of this card only. |
| Design | Title style | Heading level and look of the title. The default is Heading 3. |
| Design | Text style | Look of the description. |
| Layout | Image position | **Top**, **Left**, **Right** or **Behind text**. Left and Right need a card about 28rem wide or more (two columns or fewer on a desktop); narrower cards show the image on top. |
| Layout | Image shape | **Auto** (the grid's shape), **Wide** (16:9), **Cinema** (21:9), **Photo** (3:2), **Classic** (4:3), **Square** (1:1) or **Portrait** (3:4). |
| Layout | Width | Columns the card spans on a desktop: 1, 2 or 3. Tablets and phones show full-width cards. |
| Layout | Height | 1 or 2 rows on a desktop, for bento layouts. |
| Responsive | Visibility | Hides the card on phones or tablets. It keeps its place in the grid and its content. |

## Tips and accessibility

- **Use pictures of the same shape.**
- **Give each card one link.**

## Next

- [Case Studies](case-studies.md)
- [All components](README.md)
