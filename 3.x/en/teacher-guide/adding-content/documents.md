# Documents

The documents tool is your course's file repository. You can upload files, create documents in HTML format, organize content into folders, and give learners access to all the materials they need.

## Accessing the Documents Tool

Open the **Documents** <img src="../../.gitbook/assets/icons/mdi-bookshelf.svg" alt="Documents" data-size="line"> tool from the course homepage. You will see a file browser showing the root folder of your course's document library.

![The documents file browser showing folders and files with action icons](../../.gitbook/assets/documents-file-browser.png)

## Uploading Files

1. Click the **Upload** <img src="../../.gitbook/assets/icons/mdi-upload.svg" alt="Upload" data-size="line"> button
2. Select one or more files from your computer (you can drag and drop files into the upload area)
3. The files are uploaded and appear in the current folder

Chamilo supports most common file types: PDF, office documents (.docx, .odt), presentations (.pptx, .odp), spreadsheets (.xlsx, .ods), images (PNG, JPG, SVG, GIF), audio files, video files (including WEBM), HTML files, and more.

Some formats might be forbidden by the portal administrator through a whitelist/blacklist filtering setting in the security section of the administration.

For better readability by learners, we do recommend uploading files a browser can view or open without additional tools. This makes your course more portable and, as such, more accessible to mobile devices and more readable for people with special abilities.

## Creating Content

In addition to uploading files, you can create content directly in Chamilo:

### Web Pages

1. Click **New document**
2. Use the rich-text editor to write your content with formatting, images, tables, and links
3. Enter a **title** for the page
4. Save

The rich-text editor (TinyMCE) provides word-processor-like features including:

* Text formatting (bold, italic, headings, lists)
* Tables
* Images (upload or link to existing images)
* Embedded videos and audio
* Links to other resources
* HTML source editing for advanced users

### Saving in fullscreen mode (Chamilo 3.1)

When creating or editing an HTML document, enter fullscreen mode using the fullscreen button in the TinyMCE toolbar. The editor displays a **Save** button while in fullscreen mode. Enter the document title and complete any required fields before entering fullscreen, then use this button to save without first returning to the normal view. Outside fullscreen, use the document form's regular **Save** button.

### Interactive image maps (Chamilo 3.1)

If the administrator has enabled image maps, insert an image in the HTML document, select it and click **Image map** in the editor toolbar. In the image map editor, define a rectangular, circular or polygonal area, enter its destination URL and alternative text, and save the area. Repeat for any additional areas. Save the image map and then save the document itself.

Use a preview or the learner view to check the links. The clickable areas scale with the displayed image. When image map authoring is disabled, existing image maps are retained; the authoring button is no longer available.

### Interactive GeoGebra materials **v3.1**

To include an interactive graph or geometry activity in a web page, use the **GeoGebra** toolbar button when available. See [Interactive GeoGebra materials](math-formulas.md#interactive-geogebra-materials-chamilo-31) for the supported URL format, configuration and insertion steps.

### AI media generation

When AI helpers are enabled on the platform, you can ask the AI to generate an **image** or a **short video** to illustrate a paragraph in the document you are editing. Select a paragraph, open the **Generate AI media** dialog, and the AI will produce a media item that you can review and insert. The dialog respects course-level permissions and only appears in courses where AI media generation is allowed.

### Audio Recording

If your browser supports it, you can record audio directly within the documents tool — useful for creating audio instructions or language learning content. This requires an HTTPS configuration for Chamilo, as audio recording uses technology that the browser only allows if the connection is secure.

## Organizing with Folders

Keep your document library organized using folders:

1. Click **New folder** <img src="../../.gitbook/assets/icons/mdi-folder-plus.svg" alt="New folder" data-size="line">
2. Enter a folder name
3. Save

You can create nested folders to build a logical content hierarchy (e.g., `Module 1 > Week 1 > Readings`).

### Moving Files

* Locate your file in the list
* Click **Move** <img src="../../.gitbook/assets/icons/mdi-folder-move.svg" alt="Move" data-size="line">
* Select the destination folder
* Confirm

## Managing Documents

For each file or folder, you can:

| Action | Icon | Description |
|--------|------|-------------|
| **Edit** | <img src="../../.gitbook/assets/icons/mdi-pencil.svg" alt="Edit" data-size="line"> | Rename the file or edit its content (for web pages) |
| **Delete** | <img src="../../.gitbook/assets/icons/mdi-delete.svg" alt="Delete" data-size="line"> | Move the file or folder to the course recycle bin |
| **Download** | <img src="../../.gitbook/assets/icons/mdi-download-box.svg" alt="Download" data-size="line"> | Download the file to your computer |
| **Visibility** | <img src="../../.gitbook/assets/icons/mdi-eye.svg" alt="Visibility" data-size="line"> | Hide or show the file to learners |
| **Replace** | <img src="../../.gitbook/assets/icons/mdi-file-replace.svg" alt="Replace" data-size="line"> | Replace the file with an updated version |
| **Move** | <img src="../../.gitbook/assets/icons/mdi-folder-move.svg" alt="Move" data-size="line"> | Move to a different folder |

Replacing a file is an important feature when you use documents to build learning paths, as replacing the document will allow the document to be refreshed without learners loosing the progress saved for that document.

### Recycle bin

Deleting a document or a folder moves it to the course **Recycle bin** <img src="../../.gitbook/assets/icons/mdi-delete.svg" alt="Recycle bin" data-size="line">. This is the same recycle bin used for learning paths and exercises. The file stays on the platform until it is deleted permanently.

Open **Recycle bin** in the documents toolbar. The button shows only the icon. Point at the icon to see the name **Recycle bin**. The button is available when you can edit the course, and it is hidden in student view.

The list shows **Title**, **Type** and **Deleted at**. A folder has the type **Folder**. An empty bin says **No deleted documents**. Above the list, Chamilo shows **Deleted documents can be restored until they are permanently removed.**

**Restore** <img src="../../.gitbook/assets/icons/mdi-refresh.svg" alt="Restore" data-size="line"> puts the item back in its original folder. A folder comes back with the files and folders inside it. Chamilo asks **Restore this document and its contents?** Confirm to continue. If the original folder is gone, or if that folder is still in the recycle bin, the item returns to the root of the course documents.

**Delete permanently** <img src="../../.gitbook/assets/icons/mdi-delete.svg" alt="Delete permanently" data-size="line"> removes the item and its file, including thumbnails and resized copies. If another resource still uses that file, Chamilo keeps the file. Chamilo asks **Are you sure you want to delete this item?** Confirm to continue.

While a document is in the recycle bin, only these people can open it:

* course teachers
* session coaches who can edit the course
* platform administrators

Learners cannot open it. Files inside a deleted folder follow the same rule. Documents deleted before this recycle bin existed do not appear in the list.

An administrator sets how long items stay in the bin. See [Recycle bins](../assessing-learners/recycle-bins.md#retention-and-cleanup-administrators).

See [documents recycle bin PR #9979](https://github.com/chamilo/chamilo-lms/pull/9979).

### Alternative media formats (Chamilo 3.1)

For supported video, audio and image documents, you can offer multiple versions of the same media file, for example a smaller video for learners with slower connections. Chamilo keeps the original file and stores the additional versions under the same document.

1. Open the media document from the Documents list.
2. Expand **Alternative formats** in the document view (available to users with edit permission).
3. Enter a descriptive **Format label**, such as `360p - low bandwidth`, and use **Choose file** to select a compatible version that you have prepared.
4. Click **Upload format**. The **Format** selector lists the original and available versions with their sizes. Select a version to check that it displays or plays correctly.

Alternatives must belong to the same media family as the original: video for video, audio for audio, or image for image. Supported examples include MP4 and WebM video, MP3 and Ogg audio, and JPEG, PNG and WebP images. Normal file validation, permissions and storage limits apply. Delete an unwanted alternative from the management section; remove all alternative formats before replacing the original file.

Learners can use the **Format** selector in the document view to choose a suitable version. The player attempts to retain the playback position, volume and playback speed when switching audio or video versions. Use equivalent content in each version so that changing formats does not change the lesson itself. Chamilo does not transcode files automatically or switch quality based on network speed.

### Bulk Actions

Select multiple files using checkboxes, then use the toolbar to delete or download all selected items at once. Delete moves the selected items to the [recycle bin](#recycle-bin).

#### Moving several documents at once

In the Documents list, select the files or folders that need to be moved, then use the **Move** action for the selection. Choose the destination folder and confirm. This moves the selected documents together instead of repeating the operation for each item.

The operation respects document edit permissions and the existing folder-move safeguards; an item for which you lack edit rights is not a valid move target. Check the destination and the resulting folder contents after confirmation, especially when moving a mixed selection of files and subfolders. See [bulk document move PR #9349](https://github.com/chamilo/chamilo-lms/pull/9349).

## OnlyOffice Integration

If your administrator has configured the **OnlyOffice** plugin, you can edit Word, Excel, and PowerPoint (or LibreOffice) files directly in the browser without downloading them. Look for the **Edit with OnlyOffice** <img src="../../.gitbook/assets/icons/mdi-file-document-edit-outline.svg" alt="OnlyOffice" data-size="line"> option when viewing a supported file.

Documents are stored in Chamilo, OnlyOffice is only used to **view** or edit the documents in the browser, without the need for any additional tool.

## Cloud Files

If you use cloud storage (Azure Blob, AWS S3, or Google Cloud) for your files, these are stored in the cloud but you can link them from here. This is transparent to you and your learners — the document tool works the same way regardless of the storage backend.

## Tips

* **Organize early** — Create your folder structure before uploading content so you don't have to reorganize later. If you have created other courses with the right structure, you can use those courses as template later on
* **Use descriptive file names** — Help learners find what they need with clear, meaningful names
* **Hide work-in-progress** — Use the visibility toggle to hide documents you are still preparing
* **Link from learning paths** — Reference documents within your learning paths to create guided learning sequences
* **Check the disk quota** — If your course has a storage limit, use **Delete permanently** in the **Recycle bin** to free space. A normal delete only moves the file to the bin
