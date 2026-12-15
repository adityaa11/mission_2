# Demo Git conflict: pencarian produk

Demo ini mereplikasi skenario di slide 2–3. Sri dan Boby bekerja dari commit dasar yang sama, lalu mengubah baris input pencarian yang sama dengan nama field berbeda.

- Branch `sri`: `search-product-3`
- Branch `bobby`: `search-product-4`

## Reproduksi konflik

Dari branch `main`, pindah ke branch Sri lalu gabungkan perubahan Boby:

```sh
git switch sri
git merge bobby
```

Git akan menandai konflik di baris input pada `index.html`, karena kedua branch mengganti baris yang sama. Setelah melihat konflik, pilih satu nama field atau gabungkan perubahan sesuai keputusan tim, lalu simpan dan commit resolusinya.

Buka `index.html` langsung di browser untuk mencoba form pencarian pada masing-masing branch.
