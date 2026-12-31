# Themes

A theme sets the colours, fonts, corners and spacing of your whole website. Change the theme, and every page follows.

## Ready themes

You choose one of these when you create a website. You can change it later.

| Theme | Best for |
| --- | --- |
| [Neutral](neutral.md) | Any website |
| [Studio](studio.md) | Agencies, studios, freelancers |
| [Launch](launch.md) | Software, apps, product launches |
| [Harbor](harbor.md) | Local businesses, clinics, trades |
| [Advisor](advisor.md) | Consultants, finance, legal |

There are six [more designs](more-designs.md) in the theme editor.

## Change a theme

Open **Content → Global Configuration → your website → Designs** and open your theme. Each tab holds one part.

!!! note "Upgrading from 1.0.0-rc.1"
    In 1.0.0-rc.1, saving a theme could lose its corners, shadows, heading size and similar choices. From 1.0.0-rc.2
    every choice is kept, and the first start after the upgrade repairs the choices that were still there. A choice
    that was already lost cannot be told apart from one left empty on purpose, so it stays empty: open each theme you
    saved on rc.1, check its choices (or pick its design again under **Based on**), then publish. Each theme page lists
    what its design sets.

| Tab | What you change |
| --- | --- |
| General | The design to start from, and dark mode. |
| Colours | Your brand colours, or one of 12 ready palettes. |
| Fonts | The heading font and the body font. |
| Headings | The size, weight and spacing of each heading. |
| Spaces | Page width, and the space between and inside sections. |
| Buttons | The look of your buttons, and extra button styles. |
| Sections | Ready sets of colours and spacing for blocks. |
| Effects | Corners, borders, shadows and movement. |
| Advanced | Logo size, custom CSS and JavaScript. See [Customise CSS and Views](../customise-css-and-views.md). |

### Colours

1. On the **Colours** tab, open a ready palette and select **Use this palette**. To adjust one instead, select **Copy to my palettes**.
2. Select **Save and publish**.

To undo a colour you changed, select **Reset** next to it. It goes back to the colour of your palette or design. On
the **Colours** tab you can also reset a whole block of colours (Brand, Text, Page, Sections) with **Reset … colours**,
or everything with **Reset all colours**. Nothing is saved until you save the theme.

### Fonts

1. On the **Fonts** tab, select a **Font set**. It fills in the heading font and the body font.
2. Select **Save and publish**.

### Pick another design or palette

On the **General** tab, **Based on** fills in every tab from a ready design. When your theme has values that the new
design or palette would change, a dialog lists them, each with what it becomes:

- **Changed since** the previous design: values you set yourself.
- **From the … palette**: colours of the palette you use now.
- **Left over from** the previous design: values the new design does not set.

Select **Keep values** to keep them, **Replace values** (or **Clear values** when they would all become empty) to take
the new design's, or **Cancel**. Nothing is asked when only the previous design's own values change, and nothing is
saved until you save the theme. Custom CSS and JavaScript, logo size and height, card and field corners and your
named button and section styles are always kept.

## Use another theme on one page

1. Under **Designs**, create a second theme and publish it.
2. Open the page and go to its **Layout** tab.
3. Under **Theme (common)**, pick that theme.
4. Select **Save and publish**.

## Next

- [Components](../components/README.md)
- [Themes and Block Grid](../themes-and-block-grid.md)
