# broroy.com

Blog pribadi Broy — catatan belajar, eksperimen kecil, dan hal-hal teknis
seputar web, keamanan, dan teknologi.

Dibangun dengan [Hugo](https://gohugo.io) dan tema
[Hulga](https://github.com/wlh320/hugo-theme-hulga) (MIT, oleh wlh320), dengan
tampilan dan template yang disesuaikan di folder `layouts/`.

## Struktur

```
archetypes/    kerangka front matter untuk `hugo new`
assets/        SCSS tambahan (broy.scss) di atas tema
content/       artikel, halaman Tentang, arsip, RSS, pencarian
data/          data tambahan untuk template
docs/          catatan desain
i18n/          label antarmuka bahasa Indonesia
layouts/       override template tema
static/        file statis (manifest web app)
themes/hulga/  tema Hulga
hugo.toml      konfigurasi situs
```

## Menulis artikel baru

```bash
hugo new content post/nama-file.md
```

Post akan tampil di `/post/<nama-file>/`. URL mengikuti nama file, bukan judul,
sehingga mengganti judul tidak memutus tautan yang sudah ada. Atur
`draft = false` saat artikel siap terbit.

## Menjalankan secara lokal

```bash
hugo server -D
```

Situs tersedia di <http://localhost:1313/>. Flag `-D` ikut menampilkan draf.

## Build

```bash
hugo --minify
```

Hasil build ada di `public/`. Hugo juga dapat membuat indeks pencarian statis
melalui [Pagefind](https://pagefind.app/):

```bash
npx pagefind --site public
```

## Pencarian, RSS, dan SEO

- Pencarian memakai Pagefind dan perlu dijalankan setelah build.
- Feed: `/index.xml` (semua artikel), plus `index.xml` per kategori dan tag.
  Daftar lengkap ada di halaman `/rss/`.
- Sitemap di `/sitemap.xml`, `robots.txt` menutup `/search/`.

## Lisensi

Konten dan tulisan: hak cipta Broy. Kode tema Hulga: MIT, lihat
`themes/hulga/LICENSE`.
