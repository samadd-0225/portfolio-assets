# Content folders

- `content/work-gallery.json` — metadata for the Work Gallery section. Each entry:
  { "file": "my-photo.jpg", "title": "...", "description": "...", "date": "2026-12-12", "order": 1 }
  Photo files go in `images/work-gallery/`.

- `content/articles/*.md` — Knowledge Hub articles. One Markdown file per article, with
  YAML front matter (title, date, description, coverImage, published). Cover/inline images
  go in `images/articles/`. See the article template Claude provided for the exact format.
