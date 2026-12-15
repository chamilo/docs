# Color Themes

Chamilo 2.0 introduces a color theme system that lets you customize the visual appearance of the platform.

## How Themes Work

Color themes define the palette used across the Chamilo interface — primary colors, accent colors, backgrounds, and text colors. A theme is associated to an access URL: in a single-URL portal it effectively becomes the global theme, and in a multi-URL setup each URL can have its own.

## Applying a Theme

![The color themes page showing available themes with preview swatches and an Apply button](../../../.gitbook/assets/admin-color-themes.png)

1. From the administration panel, navigate to **Color themes**
2. Browse the available themes
3. Select a theme and click **Apply**
4. The theme is immediately applied to the platform

## Page Backgrounds

Some pages show a decorative image at their bottom, repeated horizontally: **My courses** and **My sessions** (a landscape), the **Administration** pages (a cityscape), the **Sessions management** pages (fields) and the **Social network** (a seascape). Each visual theme ships these images.

On the color themes page, the **Page backgrounds** section shows the image of each of these places in the active visual theme. For each one, you can:

* **Replace it** — Click **Choose file**, select a PNG, JPEG or WebP image of 2 MB at most, then click **Upload**. The image is displayed 180 pixels high and repeated across the page, so a wide band whose edges join gives the best result.
* **Hide it** — Click **Hide** to remove the image from those pages, and **Show** to bring it back. Hiding an uploaded image keeps it for later.
* **Restore the image of the theme** — Deletes the uploaded image, after confirmation, and shows the image the theme ships again.

Like the logos, these images belong to the active visual theme: in a multi-URL setup, each URL with its own theme has its own images. Avoid changing them in the default `chamilo` theme, whose images are the defaults of every other theme.

The uploaded images are stored in the theme directory (`var/themes/<theme>/images/bg-<place>-custom.<extension>`, or the remote storage of the themes), next to a `page-backgrounds.json` file that records the choices. To replace an image directly on the server instead, put a file named `images/bg-landscape.png` (or `bg-cityscape.png`, `bg-fieldscape.png`, `bg-seascape.png`) in the directory of the active theme: it is used whenever no image was uploaded from the page. Browsers keep these images for a day, so a file replaced on the server can take that long to show, while an uploaded image shows at once.

## Per-URL Themes

In a multi-URL setup, each access URL can have its own color theme. This allows different portals to have distinct visual identities while sharing the same Chamilo installation.

## Importing, exporting and maintaining color themes

Portal administrators can manage reusable color-theme ZIP packages from the color-theme configuration interface:

1. Select an existing theme and choose **Export theme ZIP** to download a package.
2. To import a package, choose **Import color theme ZIP**, provide a **New theme name**, select the ZIP file and confirm. The upload control accepts ZIP files smaller than 10 MB. The imported theme stays inactive until you click **Apply**.
3. Use **Rename theme** to change a theme's display name without changing its technical slug.
4. Use **Delete theme** only for an unused custom theme. Built-in themes and themes referenced by the platform are protected from deletion.

A package can include an optional `custom.css` file. See [Custom CSS](#custom-css).

Duplicate imports and invalid archives are rejected. Check theme use across access URLs before deleting custom assets; multi-portal scenarios deserve additional testing. See [color-theme packages PR #9404](https://github.com/chamilo/chamilo-lms/pull/9404).

## Custom CSS

A color theme ZIP can include an optional `custom.css` file at the root of the archive, next to `theme.json`. The file must be 256 KB or smaller. Chamilo stores it next to `colors.css` in the theme directory (`var/themes/<theme>/custom.css`, or the remote storage of the themes) and loads it immediately after `colors.css` on every page that uses the theme, including the login page.

Custom CSS changes the appearance of the platform for every user. Import a theme that contains this file only when you trust its author.

When the ZIP contains `custom.css`, Chamilo opens a warning titled **This theme contains custom CSS**. Select **I trust the source of this theme**, then click **Import theme ZIP**. The warning says:

> Custom CSS can change how any page of the platform looks, for every user, including the login page. A malicious theme could use it to hide or fake buttons, links or messages, for example to trick users into entering their password on a fake form, or to make administration pages unusable. Such changes can be limited to specific pages, roles or devices, so they may not show up in a quick preview.
>
> Chamilo removes external resources and known dangerous instructions from this file, but cannot detect misleading visual changes.
>
> Only import themes from a source you trust. The theme is added as inactive: preview it on several pages before making it the current theme. If a theme breaks the interface, you can disable its custom CSS from Administration > System > Colors, or by adding ?nocustomcss=1 to any page URL as an administrator.

The imported theme stays inactive. Preview it on several pages before you click **Apply**. **Export theme ZIP** includes `custom.css` when the theme has that file.

Chamilo rewrites the file before saving it. It removes:

* external addresses
* `@import` and `@namespace`
* `@font-face` rules that load a file (a rule that only names a font already installed on the computer is kept)
* `expression()`, `behavior` and `-moz-binding`
* `javascript:` and `vbscript:` addresses
* attribute selectors that match a value, such as `[value="secret"]`

Animations, media queries, gradients and CSS variables are kept. A file that is not valid CSS is rejected.

If a theme makes the interface unusable:

* On **Administration > System > Colors**, select the theme and enable **Disable custom CSS**. The checkbox appears when that theme has a `custom.css` file. Chamilo keeps the file and stops loading it. Clear the checkbox to load it again. The page confirms with **Custom CSS setting saved**.
* As a platform administrator, add `?nocustomcss=1` to any page address. When the address already contains `?`, add `&nocustomcss=1`. That request skips the file. Other users still receive it, and the theme setting stays unchanged.

Saving the theme colors rebuilds `colors.css` and leaves `custom.css` in place.

See [color theme custom CSS PR #9980](https://github.com/chamilo/chamilo-lms/pull/9980).

## Tips

* **Match your brand** — Choose or customize a theme that matches your organization's brand colors
* **Test readability** — After applying a theme, check that text is readable against background colors, especially in high-contrast situations
* **Consider accessibility** — Ensure sufficient color contrast for users with visual impairments
