# Bennett Lab website

Static Jekyll site for the Applied Clinical Language Technology Lab, Ridgeway University.

## Layout

- `_data/publications.yml` — every publication record the site renders.
- `publications.md` — the publications page (loops over the data file).
- `index.md` — landing page.
- `reports/` — internal reports kept next to the site sources; not rendered.

## Publication record fields

| field | meaning |
| --- | --- |
| `id` | stable identifier used in anchors and in the audit reports |
| `title` | paper title |
| `venue` | venue label shown on the site |
| `year` | year of the record |
| `status` | one of `published`, `accepted`, `under_review`, `preprint` |
| `camera_ready_due` | ISO date (`YYYY-MM-DD`) or `null` |
| `repo` | internal tracking field: GitHub repository name, never rendered |
| `code_url` | public code link rendered on the site, or `null` |
