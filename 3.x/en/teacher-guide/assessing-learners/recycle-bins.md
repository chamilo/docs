# Recycle Bins for Exercises, Learning Paths and Documents

Chamilo 3.1 keeps deleted exercise attempts, learning path tracking data and course documents in a recycle bin. Authorized teachers can restore them for a limited time. Recycle bins are not a substitute for database backups.

## Restore an exercise attempt

1. Open the affected exercise's **Reporting** page with the correct course or session selected.
2. Select **Recycle bin** to display archived attempts.
3. Identify the learner and attempt you need to recover.
4. Select **Restore**, confirm, and refresh the report to verify answers and scores.

You must have permission to manage exercise results. Restoration may be blocked when the exercise is locked by Gradebook or the platform restricts teachers' access to results.

## Restore learning path progress

1. Open the relevant learning path reporting screen for the intended course/session.
2. Open its **Recycle bin**.
3. Select the learner's archived progress and **Restore** it.
4. Check the restored lesson progress and associated exercise attempts.

When an exercise attempt is part of a pending learning path archive, restore the learning path archive first. Individual restoration is deliberately blocked to prevent inconsistent progress.

## Course documents

Deleting a course document or folder moves it into this same recycle bin. In the documents tool, open **Recycle bin**. **Restore** puts the item back in its original folder, including the contents of a folder. If that folder is gone or still in the bin, the item returns to the root of the course documents. **Delete permanently** removes the item and its file, including thumbnails and resized copies, unless another resource still uses the file.

While the document is in the bin, only course teachers, session coaches who can edit the course, and platform administrators can open it.

See [Documents](../adding-content/documents.md#recycle-bin) for the steps in the documents tool.

## Retention and cleanup (administrators)

The setting `tracking.recycle_bin_retention_hours` controls how long archives remain eligible for recovery. This covers exercise attempts, learning path progress and course documents. The initial default is **30 days** (720 hours). If the setting is unset, Chamilo uses 720 hours. Existing installations must synchronize the new setting through the project's settings-upsert migration before expecting the administration UI to display it.

Preview a cleanup without deleting anything:

```bash
php bin/console chamilo:recycle-bin:purge
```

Permanent deletion requires an explicit option:

```bash
php bin/console chamilo:recycle-bin:purge --execute
```

The command also purges expired documents. It supports `--hours` (retention override), `--scan-limit`, `--after-lp-id`, `--after-exercise-id` and `--after-document-id` for controlled processing. `--after-document-id` resumes the document scan after that archive id. Only schedule it after verifying retention policy and backup arrangements. There is **no implicit automatic purge schedule** merely because the feature is enabled.

See [Exercises](exercises.md), [Learning Paths](../adding-content/learning-paths.md) and [Documents](../adding-content/documents.md#recycle-bin). Implementation: [PR #9383](https://github.com/chamilo/chamilo-lms/pull/9383) and [PR #9979](https://github.com/chamilo/chamilo-lms/pull/9979).
