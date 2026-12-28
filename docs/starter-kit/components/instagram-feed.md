# Instagram Feed

Your latest Instagram posts, or posts you choose yourself.

| | |
| --- | --- |
| **Find it under** | Add section or block → Media |
| **Styles** | 3 |
| **Licence** | Depends on your plan. Free to try on `localhost`. |

## Add Instagram Feed

1. Open a page and select **Add section or block**.
2. Under **Media**, select **Instagram Feed**.
3. On the **Content** tab, fill in the fields.
4. On the **Settings** tab, choose a **Style**.
5. Select **Create**, then **Save and publish**.

## Styles

The pictures use the [Studio theme](../themes/studio.md). Select one to see it in full.

### Grid

Posts in even responsive columns.

**Use it for:** Most pages.

<div class="umbfy-shots" markdown>

[![Grid on a desktop screen](../../assets/starter-kit/components/instagram-feed/grid-desktop.webp){ loading=lazy }](../../assets/starter-kit/components/instagram-feed/grid-desktop.webp)

[![Grid on a phone](../../assets/starter-kit/components/instagram-feed/grid-phone.webp){ loading=lazy }](../../assets/starter-kit/components/instagram-feed/grid-phone.webp)

</div>

### Carousel

A horizontal row with previous / next controls.

**Use it for:** A home page with little room.

<div class="umbfy-shots" markdown>

[![Carousel on a desktop screen](../../assets/starter-kit/components/instagram-feed/carousel-desktop.webp){ loading=lazy }](../../assets/starter-kit/components/instagram-feed/carousel-desktop.webp)

[![Carousel on a phone](../../assets/starter-kit/components/instagram-feed/carousel-phone.webp){ loading=lazy }](../../assets/starter-kit/components/instagram-feed/carousel-phone.webp)

</div>

### Masonry

Mixed-height tiles in columns.

**Use it for:** Posts of different shapes.

<div class="umbfy-shots" markdown>

[![Masonry on a desktop screen](../../assets/starter-kit/components/instagram-feed/masonry-desktop.webp){ loading=lazy }](../../assets/starter-kit/components/instagram-feed/masonry-desktop.webp)

[![Masonry on a phone](../../assets/starter-kit/components/instagram-feed/masonry-phone.webp){ loading=lazy }](../../assets/starter-kit/components/instagram-feed/masonry-phone.webp)

</div>

## Content

| Field | What it does |
| --- | --- |
| Heading | The title of the block. Optional. |
| Connection Id | Which connected account to show. Empty uses the only account of your website. |
| Instagram Username | For the Follow button, without @. |
| Number of posts | 1 to 24. Empty shows 9. |
| Show captions, icon, Reels, Follow button | Shows or hides that part. |
| Curated post URLs | One post address per line. Shows these posts without a connected account. |
| Buttons | Optional [buttons](buttons.md) under the block. |

## Settings

| Setting | What it does |
| --- | --- |
| Image Shape | The shape of every post. **Masonry** keeps each post's own shape. |
| Grid Layout | Columns, gap and alignment for desktop, tablet and phone. |

The other settings, such as background, width and spacing, are the same for every block. See [settings every component has](shared-settings.md).

## Tips and accessibility

- **New posts appear within about an hour.** The website checks Instagram in the background, so pages stay fast.
- **Connecting an account needs a developer** once, to add the app details of Meta.

## Next

- [Gallery](gallery.md)
- [All components](README.md)
