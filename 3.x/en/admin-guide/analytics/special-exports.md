# Special Exports **v3.1**

**Analytics > Special exports** builds one zip file with the documents of your courses. It is meant for an instructional controller who needs all the course documents of the platform in one step, or the documents of a chosen set of courses and of the sessions in which those courses are used.

> This is a heavy operation. The zip is built while you wait, so run it in a quiet period of the platform rather than during normal usage hours. If you only need the documents of one course, use the export of the course maintenance tool inside that course instead.

## Who can use it

* **Platform administrators** can export every course and every session.
* **Session administrators** only see the sessions they administer and the courses those sessions contain. They also receive the documents of the course itself (the base course) of those courses, because they need them to work in the context of their sessions.
* On a platform with several access URLs, you only see the courses and sessions registered on the access URLs you manage. A session registered only on other URLs does not appear, even when its course does.

Teachers and learners do not have the link and are refused if they open the page by its address.

## Exporting

1. Open the administration panel, then **Analytics** and click **Special exports**.
2. Choose one of the two options:
   * **Special create full backup**: every course and every session you may export.
   * **Special let me select items**: you choose the courses and sessions.
3. Click **Create a backup**.
4. With the full backup, the download of the zip starts as soon as the file is ready. With the selection option, a list of the courses opens: tick, for each course, **Documents** (the documents of the course itself) and/or the sessions to include, then click **Validate**. The download starts when the file is ready.

A course appears in the export as soon as one of its boxes is ticked, and the documents of the course itself are then always included; ticking a session adds the documents that were added inside that session.

If no document can be exported, the page shows the error "There were no courses registered or may not have made the association with the sessions" instead of a file.

Both steps are sent as forms with the platform's security token. A request made without the token (for example from another website) is refused with "Not allowed".

## The zip file

The file is named `full_export_YYYYMMDD.zip`, with the date of the day (for example `full_export_20261209.zip`).

Inside, the folders follow the **directory of each course** (the code used in the course folder, not its title):

```
<course directory>/<document path>
<course directory>/<session title>/<document path>
```

* Documents of the course itself are placed directly under the course folder, keeping the folder structure of the Documents tool (the titles of the folders, then the original file name).
* Documents that were added in a session are placed under a folder named after the session, inside the course folder.
* Two files that would get the same name in the zip are kept: the second one becomes `name (2).ext`.
* Characters that could escape the archive (slashes, control characters, `..`) are replaced in folder and file names.

### What is included and what is not

Included:

* Document **files** of each course and of each selected session (also draft and pending documents, which are marked with ` (#)` as described below: the rule is "everything that is not deleted").

Left out:

* Group documents (documents that belong to a course group).
* The system folders of learning paths.
* Documents that were deleted.
* The alternative formats that the platform generates from a document (they are not documents of their own).
* Folders as such, and any file whose stored content cannot be read (it is skipped and the export goes on).

### Draft documents are marked in the zip

Documents that are not published in the exported context (draft or pending) are exported too, and their file name gets ` (#)` before the extension: `report (#).pdf`, or `report (#)` when the file has no extension. If two files would then share a name, the second becomes `report (#) (2).pdf`. Only the file name changes, not the folders. The Special exports page tells you so: "Documents that are drafts (not published) are included in the export: their file name ends with (#) before the extension."

## Good to know

* The export is recorded in the platform's download log as `full_export_YYYYMMDD.zip (folder)`.
* The zip is built in a temporary file of the platform's `archive/special_export/` folder, deleted as soon as it is sent. A file left behind by an interrupted export is deleted after four hours.
* The page raises the time and memory limits of the request, but a very large platform may still hit the limits of the web server. In that case, export fewer courses at a time.
