# Media Management

**Status:** Planned, not implemented. No images have been downloaded or generated.

## 1. Use

| Feature | Behavior |
|---|---|
| Recipe gallery | Swipe, full screen, pinch-to-zoom, with buttons and keyboard as alternatives |
| Ingredient image | One main image |
| Step images | Instructional, restricted when the recipe is locked |
| Correct and incorrect comparison | Two labelled images. The difference is also explained in text |
| User photographs | Future, with moderation |

Images load lazily, with fixed proportions to avoid layout jumps and a low-resolution preview.

## 2. Metadata and Storage Are Separate

PostgreSQL stores only metadata. Files are stored through a port:

```mermaid
flowchart LR
    B["Backoffice"] --> M["media module"]
    M --> D[("Metadata in PostgreSQL")]
    M --> P["MediaStoragePort"]
    P --> L["File system adapter (local and first deployment)"]
    P --> S["S3-compatible adapter (when needed)"]
    C["Client"] -->|"signed or public URL"| P
```

| Element | Content |
|---|---|
| `MediaAsset` | Purpose, owner, visibility: `PREVIEW` or `INSTRUCTIONAL` |
| `MediaVersion` | Storage key, checksum, type, size, dimensions. Immutable |
| `MediaRendition` | Generated sizes: 320, 640, 1280, and 1920 pixels wide, in WebP **(proposed)** |
| Translation | Alternative text and caption in `it` and `en` |
| Rights | Author, source, license, attribution text, expiry, proof reference |

Storage keys are random. They never contain recipe names or answers.

## 3. Upload

1. Permission and rate limit.
2. Maximum 10 MB and 8000 pixels per side **(proposed)**.
3. The type is checked from the content, not the extension. JPEG, PNG, and WebP only; SVG is rejected because it can contain scripts.
4. The image is decoded and encoded again, which removes metadata such as GPS position.
5. Renditions are created and the checksum is used to detect duplicates.
6. The asset stays a draft until its rights and alternative texts are complete.

## 4. Versions

Replacing an image creates a new `MediaVersion`. Published recipes and questions point to a precise version, so active sessions and history do not change. Files with no references are removed after 30 days **(proposed)**.

## 5. Delivery

- Preview images: public, long cache, random address.
- Instructional images: signed URL that expires in minutes, issued after the access check.
- Match images: opaque reference, sent before the timer starts.

## 6. Cost

400 recipes with about 10 images each are 4000 originals. With an assumed 600 KB for all renditions of an image, that is about 2.4 GB. This fits a small disk, but traffic can exceed free plans. Storage options are evaluated in `CHEF-028` ([COST_MANAGEMENT.md](../COST_MANAGEMENT.md)).
