# Bulk Content Import

**Status:** Planned (`CHEF-027`), not implemented. Limits are **proposed**.

Imported data is **never trusted and never published automatically**. An import only creates drafts, which follow the normal [lifecycle](./CONTENT_LIFECYCLE.md).

## 1. Formats

| Format | Use |
|---|---|
| JSON | Complete recipes and questions. This is the reference format |
| Excel, CSV | Tables: ingredients, translations, simple questions |
| ZIP | Media files with a `manifest.json` |

Excel and CSV are converted to the JSON model before validation, so there is only one set of rules.

## 2. File Contract

```json
{
  "schemaVersion": "1.0",
  "batchId": "lazio-001",
  "contentOrigin": "HUMAN",
  "items": [
    {
      "type": "RECIPE",
      "externalId": "it-62-carbonara",
      "translations": { "it": { "name": "Spaghetti alla carbonara" }, "en": { "name": "Spaghetti alla carbonara" } }
    }
  ]
}
```

- `schemaVersion` is mandatory. The system supports the current and the previous major version. Templates can be downloaded for each version.
- `externalId` is stable and identifies the same item in later imports.
- `contentOrigin` is `HUMAN` or `AI_GENERATED`. AI-generated drafts carry a visible label until a person has reviewed them.

## 3. Process

```mermaid
stateDiagram-v2
    [*] --> UPLOADED
    UPLOADED --> VALIDATING
    VALIDATING --> REJECTED : unreadable, unsafe, or unsupported file
    VALIDATING --> VALIDATED : report ready
    VALIDATED --> RUNNING : confirmed by an administrator
    VALIDATED --> CANCELLED
    RUNNING --> COMPLETED
    RUNNING --> PARTIAL : some groups failed
    COMPLETED --> REVERTED : drafts removed
    PARTIAL --> REVERTED : drafts removed
    REJECTED --> [*]
    CANCELLED --> [*]
    REVERTED --> [*]
    COMPLETED --> [*]
```

1. **Upload:** maximum 20 MB for data and 500 MB for ZIP. The checksum is stored.
2. **Dry run:** validates everything and writes no content.
3. **Preview:** new, changed, unchanged, and invalid items, with a sample of how they look.
4. **Confirmation:** needs `import:execute`. The file is checked again, because data can have changed since the dry run.
5. **Execution:** creates drafts in the background, with progress.
6. **Human review** and publication.

## 4. Validation

| Check | Examples |
|---|---|
| Structure | Types, required fields, unknown fields |
| Localization | Missing language, empty text, same text in both languages (warning) |
| References | Unknown region, ingredient, technique, unit |
| Domain | Valid scaling rule, correct answer among the options, temperatures and times in plausible limits |
| Duplicates | Same `externalId`, same normalized name in a region, very similar questions (warning) |
| Safety | Allergens missing for a known allergenic ingredient |
| Media | Type, size, rights, alternative text |

Errors block the item. Warnings need confirmation. Each issue has a code, severity, position (row or JSON path), and suggestion, and the report can be downloaded.

## 5. Consistency

- **Idempotency:** the same checksum with the same `batchId` returns the existing job. The same `externalId` updates the draft instead of creating another one. Published versions are never changed; a new draft is created.
- **Transactions:** one per group, meaning a recipe with its steps, ingredients, and questions. A group is saved completely or not at all. One transaction for the whole file would hold locks for too long.
- **Rollback:** reverting a job deletes drafts that nobody has edited since the import. Edited drafts are listed for a manual decision. Published content is never touched.

## 6. Security

- ZIP: protection against path traversal, excessive compression ratio, too many files, and nested archives.
- Excel: macros and external links are ignored, and formulas are read as text.
- CSV: exported values that start with `=`, `+`, `-`, or `@` are escaped.
- Text is stored as plain text or limited Markdown and is escaped when displayed.
- Remote URLs in a file are never downloaded.
