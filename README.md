# Base64 Image Block

[English](#english) | [한국어](#한국어)

---

## English

Paste or drag-and-drop images directly into an Obsidian note to insert them as `base64-img` code blocks instead of saving separate attachment files.

### Features

- **Paste & Drag-and-Drop Conversion:** Intercepts clipboard image paste and file drag-and-drop events to insert a `base64-img` code block on the line immediately below the target position.
- **Custom Block Titles:** Supports a per-block `title:` field, falling back to a configurable default header label when omitted.
- **Full-Width Preview & Lightbox Zoom:** Renders previews across the full container width with proportional height. Click the image or the **크기보기 (Zoom)** button to open a lightbox viewer and click the image inside to toggle between fit-to-screen and actual pixel size.
- **One-Click Delete & Download:** Remove the entire `base64-img` code block from the top header or save the decoded image file from the bottom bar.

### Block Format Example

````markdown
```base64-img
title: Example Title
name: example.png
mime: image/png
<base64-string>
