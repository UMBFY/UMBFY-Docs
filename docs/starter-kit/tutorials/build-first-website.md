# Build your first website

Create a complete website from a starter site, change its look and add a page of your own. The steps are the same on
Umbraco 17 and 18.

You need Starter Kit [installed](../installation.md) and an administrator account.

![The finished website: a header, a large heading with two buttons, and a photo](../../assets/starter-kit/first-website-home.webp)

## 1. Choose a starter site

Open **Content → Starter Sites** and pick the one closest to your business. This tutorial uses **Agency & Studio**.

| Starter site | Made for | Pages |
| --- | --- | --- |
| Blank Website | Building your own design | 8 |
| Agency & Studio | Agencies, studios, freelancers | 18 |
| Consultant & Professional Services | Advisors, accountants, law firms | 15 |
| Local Business | Clinics, salons, trades | 15 |
| SaaS & Product | Software and apps | 13 |

Then choose a theme. The recommended one is already selected, and you can change it later.

!!! note "Licence"
    On `localhost` you can use everything. On a live domain, **Blank Website** and the **Neutral** theme are always
    included; the other starter sites and themes depend on your plan.

## 2. Name the website

1. Enter a **Site name**.
2. In **Domain**, enter the address you use now, including the port. For example, if the Backoffice is at
   `https://localhost:5018/umbraco`, enter `localhost:5018`.
3. Keep **Include the Component Showcase** ticked. It adds a page for every component, so you can see them all in your
   own colours.

![The name and domain fields, with localhost:5018 as the domain](../../assets/starter-kit/first-website-name.webp)

!!! warning "Do not leave Domain empty"
    In version 1.0.0-rc.1 the home address shows **Page not found** when the website has no domain. If you already
    created it, see [The home page shows Page not found](#the-home-page-shows-page-not-found).

## 3. Create it

Select **Create website** and wait for **Your website is ready**. This usually takes less than half a minute.

Open your address, such as `https://localhost:5018`, in a new tab. You now have a working website with pages, images,
a menu, a footer and a contact form.

## 4. Make it yours

Open **Content → Getting Started**. It lists what is left to do, and each step has a button that opens the right place.

Start with these two:

- **Company name and logo:** **Global Configuration → your website → Company**.
- **Colours:** **Global Configuration → your website → Designs → your theme → Colours**. Open a palette, select
  **Use this palette**, then **Save and publish**.

!!! warning "Known issue in 1.0.0-rc.1"
    The first time you save a theme, it can lose its corners, shadows and similar choices. See
    [Change a theme](../themes/README.md#change-a-theme).

## 5. Change the home page

1. In the content tree, open your website's home page.
2. Select the first block, **Hero**.
3. Change the heading, the description and the buttons, then select **Update**.
4. Select **Save and publish** and refresh the website.

## 6. Add a page

1. Next to your website in the content tree, select **+** and choose **Page**.
2. Enter a name, such as *Summer campaign*.
3. Select **Add section or block**, then **Hero**.
4. Write a heading. Under **Heading options**, set **HTML tag** to **H1**, because this is the page's main heading.
5. Open **Settings** and choose a style, such as **Split — Text Left**.
6. Select **Create**, then **Save and publish**.

The page is added to the website's menu automatically.

## Before you go live

- Add your real domain: open the home page, then **… → Culture and Hostnames → Add new hostname**.
- Remove the showcase: open **Content → Getting Started**. Next to **Component Showcase**, select **Remove**, then
  **Remove the showcase**. Your own pages are kept.

## If something goes wrong

### The home page shows Page not found

The website has no domain for the address you are using.

1. Open the home page of your website in the content tree.
2. Select **…** next to its name, then **Culture and Hostnames**.
3. Open the arrow next to **Add new hostname** and select **Add current hostname**.
4. Select **Save** and refresh the website.

![Culture and Hostnames, with the Add current hostname option open](../../assets/starter-kit/culture-and-hostnames.webp)

### The showcase was not created

On a SQLite database, this can happen when the Backoffice is open in a second tab. Close the other tab, open
**Content → Getting Started** and select **Install missing pages** or **Install Component Showcase**, whichever is shown.

## Next

- [Components](../components/README.md): every block and style, with pictures
- [Themes](../themes/README.md): what they look like and how to change one
- [Configuration](../configuration.md)
