# Workflow bersama rydevstudio

Reusable workflow GitHub Actions untuk repositori di organisasi `rydevstudio`.

## `publish-docs.yml`

Mengirim semua file Markdown (`*.md`) sebuah repo ke menu **Dokumentasi** di Rydev
(folder `Dokumentasi Proyek/<pemilik>/<nama>/`, khusus admin).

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
  id-token: write

concurrency:
  group: publish-docs
  cancel-in-progress: false

jobs:
  docs:
    uses: rydevstudio/workflows/.github/workflows/publish-docs.yml@v2
```

Tidak ada secret. Job meminta token OIDC GitHub (audience = `<origin Rydev>/w/<workspace>`)
dan Rydev memverifikasinya. Bawaan: `rydev-url: https://reyzal.web.id`, `workspace: personal`.
Syarat sekali saja: admin workspace itu mengizinkan owner `rydevstudio` di
**Dokumentasi → GitHub OIDC**.

Alternatif (CI lain atau repo lama): teruskan secret `RW_DOCS_TOKEN` dengan
`secrets: { RW_DOCS_TOKEN: ${{ secrets.RW_DOCS_TOKEN }} }`. Bila secret terisi,
workflow memakai token; bila kosong, memakai OIDC.

Perilaku keamanan:

- Hanya berjalan dari branch default (push/manual) dan dari rilis yang tag-nya bagian
  dari branch default.
- Isi file dibaca dari objek git; symlink dilewati.
- Token tidak pernah dicetak; Rydev hanya menyimpan hash token tersimpan.
- Rydev hanya menerima token OIDC dari workflow ini, dari owner tepercaya (ID akun
  dikunci pada pemakaian pertama), untuk push, rilis, atau jalan manual.

Perubahan yang mengubah perilaku dirilis sebagai tag baru. `v1` = khusus token,
`v2` = OIDC dengan token sebagai alternatif. Tag hanya dipindah untuk perbaikan yang kompatibel.
