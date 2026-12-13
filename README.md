# DANGAI — iPhone-friendly website package

## Only two files to upload
- `index.html` — complete website, including all CSS, JavaScript, and supplied artwork embedded inside it. No separate JS or asset folders are needed.
- `videos.json` — separate editable video catalogue. Keep it beside `index.html` in the repository root.

## Upload on iPhone
In your GitHub repository, use **Add file → Upload files** and select `index.html` and `videos.json` from the extracted folder. Both files belong in the repository root. If selecting two files is awkward, upload them one at a time.

## Add an edit
Open `videos.json` on GitHub and add a new object inside the array, separated by commas. Example:

```json
{
  "id": "edit-004",
  "title": "Ichigo — Bankai",
  "anime": "Bleach",
  "character": "Ichigo Kurosaki",
  "category": "Bleach",
  "thumbnail": "https://example.com/thumbnail.jpg",
  "video": "https://your-video-host.example/edit.mp4",
  "description": "Your edit description."
}
```

Use a unique `id`. `video` must be a browser-playable video URL (usually MP4) or a compatible hosted embed handled by its provider. `thumbnail` may be a public image URL; it can be left empty. The website itself does not upload video files.

## Publish
For GitHub Pages on a free plan, use a public repository. Put both files in the root, then go to **Settings → Pages → Deploy from a branch → main → /(root) → Save**.

The site is an independent fan project. Publish only media you own, have permission to use, or are licensed to publish.
