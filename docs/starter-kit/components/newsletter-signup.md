# Newsletter Signup

A form that adds visitors to your mailing list in Mailchimp, Brevo, HubSpot, Klaviyo, Kit, ActiveCampaign or MailerLite.

| | |
| --- | --- |
| **Find it under** | Add section or block → Conversion |
| **Styles** | 4 |
| **Licence** | Depends on your plan. Free to try on `localhost`. |

## Add Newsletter Signup

1. Open a page and select **Add section or block**.
2. Under **Conversion**, select **Newsletter Signup**.
3. On the **Content** tab, fill in the fields.
4. On the **Settings** tab, choose a **Style**.
5. Select **Create**, then **Save and publish**.

!!! note "Connect your mailing list first"
    Visitors see this block only when your website has a list. A developer adds the connection to `appsettings.json` under `UMBFY:StarterKit:Marketing:Connections`. You then pick the list in your website settings, on the **Marketing** tab.

## Styles

The pictures use the [Studio theme](../themes/studio.md). Select one to see it in full.

### Stacked

The fields under each other. The default.

**Use it for:** Most pages.

<div class="umbfy-shots" markdown>

[![Stacked on a desktop screen](../../assets/starter-kit/components/newsletter-signup/stacked-desktop.webp){ loading=lazy }](../../assets/starter-kit/components/newsletter-signup/stacked-desktop.webp)

[![Stacked on a phone](../../assets/starter-kit/components/newsletter-signup/stacked-phone.webp){ loading=lazy }](../../assets/starter-kit/components/newsletter-signup/stacked-phone.webp)

</div>

### Inline

The email field and the button on one line.

**Use it for:** A short signup between other content.

<div class="umbfy-shots" markdown>

[![Inline on a desktop screen](../../assets/starter-kit/components/newsletter-signup/inline-desktop.webp){ loading=lazy }](../../assets/starter-kit/components/newsletter-signup/inline-desktop.webp)

[![Inline on a phone](../../assets/starter-kit/components/newsletter-signup/inline-phone.webp){ loading=lazy }](../../assets/starter-kit/components/newsletter-signup/inline-phone.webp)

</div>

### Card

The form on a card.

**Use it for:** The end of an article.

<div class="umbfy-shots" markdown>

[![Card on a desktop screen](../../assets/starter-kit/components/newsletter-signup/card-desktop.webp){ loading=lazy }](../../assets/starter-kit/components/newsletter-signup/card-desktop.webp)

[![Card on a phone](../../assets/starter-kit/components/newsletter-signup/card-phone.webp){ loading=lazy }](../../assets/starter-kit/components/newsletter-signup/card-phone.webp)

</div>

### Banner

A full-width band in your brand colour.

**Use it for:** A strong break between two sections.

<div class="umbfy-shots" markdown>

[![Banner on a desktop screen](../../assets/starter-kit/components/newsletter-signup/banner-desktop.webp){ loading=lazy }](../../assets/starter-kit/components/newsletter-signup/banner-desktop.webp)

[![Banner on a phone](../../assets/starter-kit/components/newsletter-signup/banner-phone.webp){ loading=lazy }](../../assets/starter-kit/components/newsletter-signup/banner-phone.webp)

</div>

!!! warning "Known issue in 1.0.0-rc.3"
    In a theme with a dark brand colour, the small text above the heading can't be read in this style, and the heading has low contrast. Leave the small text empty, or choose another style.

## Content

| Field | What it does |
| --- | --- |
| Heading | The title of the block. Optional. |
| Intro Text | Why visitors should subscribe. |
| Ask for Name | Fewer fields bring more signups. |
| Consent Checkbox Text | A box visitors must tick. Recommended under the GDPR. |
| Privacy Policy Link | Shown next to that box. |
| Button Text | Empty shows "Subscribe". |
| Thank-you Message | Shown when no confirmation email is needed. |
| Check-your-inbox Message | Shown when visitors must confirm by email. |
| Use a Different List | Empty uses the list of your website. |
| Thank-you Page | Opens this page after signing up. |

## Settings

Background, width, spacing and the other settings are the same for every block. See [settings every component has](shared-settings.md).

## Tips and accessibility

- **Test it with your own address** before you go live.

## Next

- [Call to Action](call-to-action.md)
- [All components](README.md)
