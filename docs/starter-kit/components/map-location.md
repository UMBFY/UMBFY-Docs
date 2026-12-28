# Map & Location

A map with your address, opening hours and a directions button.

| | |
| --- | --- |
| **Find it under** | Add section or block → Media |
| **Styles** | 6 |
| **Licence** | Depends on your plan. Free to try on `localhost`. |

## Add Map & Location

1. Open a page and select **Add section or block**.
2. Under **Media**, select **Map & Location**.
3. On the **Content** tab, fill in the fields.
4. On the **Settings** tab, choose a **Style**.
5. Select **Create**, then **Save and publish**.

## Styles

The pictures use the [Studio theme](../themes/studio.md). Select one to see it in full.

### Map Beside Details

Address, contact details, opening hours and buttons on one side, the map on the other.

**Use it for:** Most contact pages.

<div class="umbfy-shots" markdown>

[![Map Beside Details on a desktop screen](../../assets/starter-kit/components/map-location/split-desktop.webp){ loading=lazy }](../../assets/starter-kit/components/map-location/split-desktop.webp)

[![Map Beside Details on a phone](../../assets/starter-kit/components/map-location/split-phone.webp){ loading=lazy }](../../assets/starter-kit/components/map-location/split-phone.webp)

</div>

### Map First

The map on the left, the details on the right. The details still come first on phones.

**Use it for:** Alternating with **Map Beside Details**.

<div class="umbfy-shots" markdown>

[![Map First on a desktop screen](../../assets/starter-kit/components/map-location/split-reverse-desktop.webp){ loading=lazy }](../../assets/starter-kit/components/map-location/split-reverse-desktop.webp)

[![Map First on a phone](../../assets/starter-kit/components/map-location/split-reverse-phone.webp){ loading=lazy }](../../assets/starter-kit/components/map-location/split-reverse-phone.webp)

</div>

### Map Banner

The map across the full width of the page, with the heading and details on a card over it (under it on phones).

**Use it for:** A large map at the top of a contact page.

<div class="umbfy-shots" markdown>

[![Map Banner on a desktop screen](../../assets/starter-kit/components/map-location/banner-desktop.webp){ loading=lazy }](../../assets/starter-kit/components/map-location/banner-desktop.webp)

[![Map Banner on a phone](../../assets/starter-kit/components/map-location/banner-phone.webp){ loading=lazy }](../../assets/starter-kit/components/map-location/banner-phone.webp)

</div>

### Map with Card

The map in the page width with the details on a card over its corner.

**Use it for:** A designed look that keeps the page width.

<div class="umbfy-shots" markdown>

[![Map with Card on a desktop screen](../../assets/starter-kit/components/map-location/overlay-desktop.webp){ loading=lazy }](../../assets/starter-kit/components/map-location/overlay-desktop.webp)

[![Map with Card on a phone](../../assets/starter-kit/components/map-location/overlay-phone.webp){ loading=lazy }](../../assets/starter-kit/components/map-location/overlay-phone.webp)

</div>

### Map Above Details

The map, then the details in columns underneath.

**Use it for:** Long opening hours or several details.

<div class="umbfy-shots" markdown>

[![Map Above Details on a desktop screen](../../assets/starter-kit/components/map-location/stacked-desktop.webp){ loading=lazy }](../../assets/starter-kit/components/map-location/stacked-desktop.webp)

[![Map Above Details on a phone](../../assets/starter-kit/components/map-location/stacked-phone.webp){ loading=lazy }](../../assets/starter-kit/components/map-location/stacked-phone.webp)

</div>

### Map Only

Just the heading and the map.

**Use it for:** A page that already shows the address.

<div class="umbfy-shots" markdown>

[![Map Only on a desktop screen](../../assets/starter-kit/components/map-location/map-only-desktop.webp){ loading=lazy }](../../assets/starter-kit/components/map-location/map-only-desktop.webp)

[![Map Only on a phone](../../assets/starter-kit/components/map-location/map-only-phone.webp){ loading=lazy }](../../assets/starter-kit/components/map-location/map-only-phone.webp)

</div>

### After the visitor loads the map

With **Click to load**, visitors first see a button. This is the map after they select it.

<div class="umbfy-shots" markdown>

[![A loaded map on a desktop screen](../../assets/starter-kit/components/map-location/loaded-desktop.webp){ loading=lazy }](../../assets/starter-kit/components/map-location/loaded-desktop.webp)

[![A loaded map on a phone](../../assets/starter-kit/components/map-location/loaded-phone.webp){ loading=lazy }](../../assets/starter-kit/components/map-location/loaded-phone.webp)

</div>

## Content

| Field | What it does |
| --- | --- |
| Heading | The title of the block. Optional. |
| Location Name | Shown above the address. |
| Address | One line per row. |
| Coordinates | Latitude and longitude, such as `51.9225, 4.47917`. OpenStreetMap needs them. |
| Phone, Email | Shown as links. |
| Opening Hours | One line per row. |
| Get Directions Button | Opens the route planner of the map provider. |
| Buttons | Optional [buttons](buttons.md) under the block. |

## Settings

| Setting | What it does |
| --- | --- |
| Map Provider | OpenStreetMap (default) or Google Maps. |
| Zoom | Street, Neighbourhood (default), City or Region. |
| Map Height | Short, Medium (default) or Tall. |
| Loading | Click to load (default), or load automatically. |

The other settings, such as background, width and spacing, are the same for every block. See [settings every component has](shared-settings.md).

## Tips and accessibility

- **To find the coordinates**, right-click the place in Google Maps and select the numbers.
- **Keep "Click to load"** if you don't want the map provider to be contacted before the visitor chooses.

## Next

- [Safe Embed](safe-embed.md)
- [All components](README.md)
