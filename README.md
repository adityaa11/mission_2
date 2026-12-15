# Demo Git conflict: pencarian produk

Demo ini menggambarkan skenario di slide 2–3. Sri dan Boby mulai dari commit dasar yang sama, lalu mengubah baris input pencarian yang sama di branch masing-masing:

- `main` mempertahankan field `search-product`.
- `sri` mengganti field itu menjadi `search-product-3`.
- `bobby` menggantinya menjadi `search-product-4`.

## Timeline commit

```text
                         ┌─ 01f25fb  sri
80ab16c  main ───────────┤
                         └─ 10ad059  bobby
```

`80ab16c` adalah titik awal bersama. Dari commit itu, Sri dan Boby membuat commit terpisah. Jadi branch `sri` dan `bobby` divergen; tidak ada commit satu sama lain di riwayat masing-masing. Branch `main` masih menunjuk ke titik awal.

| Branch | Commit terakhir | Isi field |
| --- | --- | --- |
| `main` | `80ab16c` — Add product search conflict demo baseline | `search-product` |
| `sri` | `01f25fb` — Sri adds product search field | `search-product-3` |
| `bobby` | `10ad059` — Boby adds product search field | `search-product-4` |

Karena kedua branch mengganti baris input yang sama dengan nama berbeda, Git tidak bisa memilih perubahan secara otomatis saat digabungkan.

## Reproduksi konflik

Jalankan dari branch `main`:

```sh
git switch sri
git merge bobby
```

Merge akan berhenti dengan konflik di `index.html`. Pilih nama field yang akan digunakan tim, simpan resolusinya, lalu commit hasil merge.

Buka `index.html` di browser untuk melihat form pada branch yang sedang aktif.
