# Common Files

Common files are files that the administrators of a portal put at everyone's disposal: a logo for the certificates, a picture for a system announcement, a document linked from several courses. Every user can insert them in the HTML editor, and they also appear in the PDF exports, such as certificates.

{% hint style="warning" %}
**Every common file is public.** Anyone who knows its address can open it, even without logging in, and no access right protects it. Never put a confidential document or personal data in the common files.
{% endhint %}

## Accessing the Common Files

From the administration panel, click **Platform management > Common files**. Only the administrators of the current portal can open this page.

## Managing the Files

* **Add a file** — Upload one or several files. Each file is stored under a name that starts with a random identifier, followed by its own name (`3f2b9c1e-…-logo.png`), so that its address cannot be guessed and an existing file is never overwritten.
* **Copy the address** — Copy the public address of the file, to paste it in a link or in a page.
* **Rename** — Change the title shown in the list and in the editor. The address of the file does not change.
* **Replace the file** — Upload a new version of the file. The address stays the same, so every content that uses the file shows the new version. The new file must be of the same type (a PNG replaces a PNG).
* **Delete** — Remove the file. The contents that still use it show a missing image or a broken link instead.

The allowed types are pictures (PNG, JPEG, GIF, WebP), PDF documents and office documents (OpenDocument and Microsoft Office). SVG pictures and HTML pages are refused, because a browser could run a script they contain. Pictures and PDF documents open in the browser; the other types are downloaded. The maximum size is the upload limit of the platform.

## Using a Common File in the Editor

In the HTML editor, the button to insert a picture or a link opens the file manager. Its **Common files** tab lists the common files of the portal: click one to insert it. This tab is available to every logged-in user who has an editor, teachers included, but only the administrators can add, replace or delete the files.

## Common Files in PDF Exports

The PDF exports of the platform (certificates, reports, exported documents) include the common pictures of the portal. To put a logo on a certificate template, upload the logo as a common file and insert it in the template from the **Common files** tab.

## Multiple Access URLs

Each common file belongs to the portal where it was uploaded, and is stored in `var/upload/assets/common/<portal id>/`. Only the administrators of that portal can see it in the **Common files** page, replace it or delete it, and the **Common files** tab of the editor only lists the files of the current portal.

The file itself can be opened from every portal, and the PDF exports of every portal include it. This way, a content shared by all the portals, such as a system template, shows its pictures wherever it is used.
