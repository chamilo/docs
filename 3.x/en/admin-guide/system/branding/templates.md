# Templates

Chamilo uses templates for certificates, documents, and emails. You can customize these templates to match your organization's branding and requirements.

## Certificate Templates

Certificate templates define the layout and content of certificates awarded to learners who meet gradebook thresholds.

### Customizing a Certificate Template

Certificate templates use HTML and CSS with placeholder variables:

| Variable | Replaced with |
|----------|-------------|
| Student name | The learner's full name |
| Course name | The name of the course |
| Date | The date the certificate was earned |
| Score | The learner's final score |
| Barcode | A barcode placeholder (`((certificate_barcode))`) used for verification |

To put a logo or another picture on a certificate, upload it as a [common file](../../platform/common-files.md) and insert it from the **Common files** tab of the editor: every learner sees it, and the PDF of the certificate includes it. A picture inserted from **My files** also appears in the PDF of a learner who is allowed to view it.

### Uploading a Template

1. Navigate to certificate template management
2. Upload or edit the HTML template
3. Use the placeholder variables where dynamic content should appear
4. Save

## Document Templates

Teachers can use document templates when creating content in the Documents tool. Templates provide a starting layout for common document types.

### Managing Document Templates

1. Navigate to template management in the administration panel
2. Add new templates by uploading HTML files
3. Templates become available to teachers when they create new documents

### System Templates in Multi-URL Installations **v3.1**

An access URL represents a portal within a shared Chamilo installation. When an administrator creates a new system template from the **Templates** administration page, it belongs to the current portal. Teachers in that portal can use it in the Documents tool; teachers in other portals cannot see it or retrieve its private preview image.

* Existing system templates and the installed default templates remain shared across portals. The upgrade does not automatically assign older templates to a particular portal.
* In a multi-URL installation, a shared template can only be edited or deleted by an unrestricted global administrator operating on the main portal. Other portal administrators can use shared templates but can manage only templates belonging to their current portal.
* In a single-portal installation, administrators can continue managing shared templates as before.
* The existing template language filter still applies when enabled. Deleting a portal does not make its private templates shared.

To check isolation, create a new system template in one portal, open the Documents editor as a teacher in that portal and look for the template. Repeat in another portal: the new template should not be listed there, while shared templates remain available (subject to the language filter). Review older templates for portal-specific information before relying on this separation.

## Tips

* **Include your logo** — Add your organization's logo to certificate templates for a professional look
* **Test with real data** — Preview certificates with actual learner data before deploying the template
* **Keep templates simple** — Simple designs print better and look professional
