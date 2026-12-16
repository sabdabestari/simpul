# Deploy landing page (Cloudflare Pages)

Situs statis ada di `site/`. Tidak ada build step.

1. Push repo ke https://github.com/sabdabestari/simpul (pastikan folder `site/` ikut ter-commit).
2. Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git** → pilih repo `simpul`.
3. Pengaturan build:
   - Framework preset: **None**
   - Build command: *(kosongkan)*
   - Build output directory: `site`
4. **Save and Deploy**. Hasilnya tersedia di `https://<project>.pages.dev`.
5. Tab **Custom domains** → **Set up a custom domain** → `simpul.dev`. DNS dan SSL dibuat otomatis karena domain sudah di Cloudflare.
6. (Opsional) Tambahkan juga `www.simpul.dev`, lalu buat redirect ke `simpul.dev`.

Setiap push ke branch `main` akan otomatis ter-deploy. Pull request mendapat URL preview.
