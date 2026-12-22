# Workflow bersama rydevstudio

Reusable workflow GitHub Actions untuk repositori di organisasi `rydevstudio`.

## `publish-docs.yml`

Mengirim semua file Markdown (`*.md`) sebuah repo ke menu **Dokumentasi** di Rydev
(workspace `portal`, folder `Dokumentasi Proyek/<pemilik>/<nama>/`, khusus admin).

Pasang di repo proyek sebagai `.github/workflows/publish-docs.yml`:

```yaml
name: Publikasi dokumentasi

on:
  push:
    branches: [main]
    paths: ['**/*.md', '**/*.MD']
  release:
    types: [published]
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: publish-docs
  cancel-in-progress: false

jobs:
  docs:
    uses: rydevstudio/workflows/.github/workflows/publish-docs.yml@v1
    secrets:
      RW_DOCS_TOKEN: ${{ secrets.RW_DOCS_TOKEN }}
```

Lalu buat token di Rydev (**Dokumentasi → Token**) untuk repo itu dan simpan sebagai
secret `RW_DOCS_TOKEN` (Settings → Secrets and variables → Actions). Jangan menaruh
token di file, chat, atau log.

Perilaku keamanan:

- Hanya berjalan dari branch default (push/manual) dan dari rilis yang tag-nya bagian
  dari branch default.
- Isi file dibaca dari objek git; symlink dilewati.
- Token tidak pernah dicetak; Rydev hanya menyimpan hash-nya.

Perubahan yang mengubah perilaku dirilis sebagai tag baru (`v1`, `v2`, …). Tag `v1`
hanya dipindah untuk perbaikan yang kompatibel.
