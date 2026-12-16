# Demo Git conflict: pencarian produk

Demo ini merekam konflik yang muncul ketika Sri dan Boby mengubah form pencarian produk pada branch berbeda, serta cara menggabungkan kedua perubahan.

## Riwayat branch

```text
80ab16c  baseline
├── 01f25fb  Sri menambahkan search-product-3
│   └── 9559055  dokumentasi timeline branch
│       └── 00428c6  Sri menambahkan searchProduct()
│                                  ┐
└── 10ad059  Boby menambahkan search-product-4
    └── 996eeba  Boby menambahkan validateProductSearch()
                         └────────┴── d9978aa  merge main ke bobby
                                          └── edbe48c  PR bobby digabung ke main
```

Sri dan Boby mengubah baris input yang sama dari commit dasar yang sama. Sri memakai `search-product-3` dan menambahkan fungsi `searchProduct()`. Boby memakai `search-product-4` dan menambahkan validasi panjang kata kunci. Karena perubahan berada di baris yang sama, Git meminta resolusi manual saat perubahan `main` ditarik ke `bobby`.

## Flowchart proses perbaikan conflict

```mermaid
flowchart TD
    start([Mulai]) --> fetch["git fetch origin"]
    fetch --> switch["git switch bobby"]
    switch --> updateBobby["git pull<br/>Perbarui bobby lokal dari origin/bobby"]
    updateBobby --> pullMain["git pull origin main<br/>Tarik main ke bobby"]
    pullMain --> conflict{"Konflik ditemukan?"}

    conflict -->|Tidak| verify["Pastikan tidak ada konflik tersisa"]
    conflict -->|Ya| inspect["Analisis marker: HEAD = bobby (ours/current)<br/>main = incoming (theirs)"]
    inspect --> chooseInput["Pilih id dan name search-product-3 dari main<br/>Running number 3 menjaga urutan; hapus search-product-4"]
    chooseInput --> alignValidation["Gunakan validateProductSearch() dari bobby<br/>Ubah agar membaca search-product-3"]
    alignValidation --> validate["Di validateProductSearch(), tolak kata kunci<br/>yang kurang dari 3 karakter"]
    validate --> valid{"Validasi lolos?"}
    valid -->|Tidak| showError["Tampilkan pesan validasi"]
    showError --> editQuery["Minta pengguna memperbaiki kata kunci"]
    editQuery --> validate
    valid -->|Ya| search["Jalankan searchProduct() dari main<br/>Baca search-product-3 dan tampilkan kata kunci"]
    search --> removeMarkers["Hapus marker konflik<br/>dan pertahankan kode hasil resolusi"]
    removeMarkers --> verify

    verify --> continueMerge["Continue merge di GitHub Desktop"]
    continueMerge --> pushBobby["git push origin bobby"]
    pushBobby --> openPR["Buat PR<br/>base: main; compare: bobby<br/>Judul: Resolve product field and function conflict"]
    openPR --> mergeable{"GitHub menunjukkan Able to merge?"}
    mergeable -->|Ya| mergePR["Merge pull request"]
    mergeable -->|Belum| updateAgain["Tarik main ke bobby<br/>dan selesaikan konflik tersisa"]
    updateAgain --> inspect
    mergePR --> done([Selesai<br/>main memuat perubahan Sri dan Boby])
```

## Langkah penyelesaian konflik

1. Ambil informasi branch terbaru, pindah ke `bobby`, lalu perbarui branch lokal itu dari upstream `origin/bobby`:

   ```sh
   git fetch origin
   git switch bobby
   git pull
   ```

   `git pull` setelah pindah branch memastikan `bobby` lokal sudah up to date dengan `origin/bobby` sebelum perubahan `main` digabungkan.

2. Tarik perubahan `main` ke branch `bobby`. Di GitHub Desktop gunakan **Pull from main**; padanan CLI-nya:

   ```sh
   git pull origin main
   ```

3. Git menandai bagian yang bertentangan dengan marker seperti ini:

   ```text
   <<<<<<< HEAD
   perubahan branch bobby (ours / current branch)
   =======
   perubahan branch main (theirs / incoming branch)
   >>>>>>> main
   ```

   Pada proses ini, `HEAD` berarti perubahan yang sedang ada di `bobby`; bagian setelah `=======` sampai `>>>>>>> main` berasal dari `main`, yaitu branch yang sedang ditarik ke branch aktif. Marker menunjukkan batas pilihan dan harus dihapus setelah isi final ditentukan.

   Kondisi konflik yang muncul di `index.html`:

   ![Konflik antara perubahan Bobby dan main](docs/images/conflict-state.png)

4. Untuk conflict pada field, gunakan `id` dan `name` **`search-product-3`** dari `main`, karena penulisan menggunakan running number maka angka 3 akan digunakan agar tidak ada nomor urut yang tidak sesuai. Hapus duplikasi elemen `search-product-4`.

5. Untuk conflict pada function, lakukan penyesuaian dengan menggunakan function `validateProductSearch()` dari branch `bobby`, ubah fungsi itu agar mencari input dengan ID `search-product-3` lalu gabungkan kegunaan fungsi Boby dan Sri pada elemen yang dipilih:

   - Fungsi `validateProductSearch()` dari `bobby` membaca input `search-product-3`. Jika kata kunci kurang dari 3 karakter, fungsi menampilkan pesan validasi dan berhenti.
   - Jika validasi di `validateProductSearch()` lolos, fungsi memanggil `searchProduct()` dari `main`.
   - Fungsi `searchProduct()` dari `main` juga membaca `search-product-3`, lalu menampilkan kata kunci yang dimasukkan.
   - Handler submit menjalankan `validateProductSearch()` terlebih dahulu; fungsi itu baru menjalankan `searchProduct()` jika kata kunci valid.

   Hapus semua marker `<<<<<<< HEAD`, `=======`, dan `>>>>>>> main`; jangan hapus kode final yang sudah dipilih atau digabungkan.

   Contoh hasil resolusi: satu field `search-product-3`, divalidasi lebih dulu, lalu dipakai untuk pencarian.

   ![Kode setelah konflik diselesaikan](docs/images/conflict-resolved.png)

6. Pastikan tidak ada konflik tersisa, lalu pilih **Continue merge** di GitHub Desktop. Push hasil merge ke branch Boby:

   ```sh
   git push origin bobby
   ```

7. Buat pull request dengan `main` sebagai base dan `bobby` sebagai compare. Setelah `main` ditarik ke `bobby`, GitHub menunjukkan **Able to merge** karena branch dapat digabungkan otomatis. Gunakan judul yang menjelaskan resolusi, misalnya **Resolve product field and function conflict**, lalu merge pull request.

   Perbandingan branch menunjukkan pull request bisa di-merge:

   ![Branch bobby siap di-merge ke main](docs/images/pr-merge-ready.png)

   Detail pembuatan pull request:

   ![Judul dan form pull request](docs/images/pr-details.png)

## Hasil akhir

Branch `main` kini memuat satu field pencarian `search-product-3`, validasi minimal 3 karakter dari Boby, dan pencarian dari Sri. Kedua fungsi berjalan berurutan saat form dikirim.

## Review

### Penyebab konflik

Sri dan Boby membuat perubahan dari titik awal yang sama dan mengedit bagian form pencarian serta handler submit yang sama. Sri memakai `search-product-3` dan `searchProduct()`, sementara Boby memakai `search-product-4` dan `validateProductSearch()`. Ketika perubahan `main` ditarik ke `bobby`, Git menemukan baris yang bertumpang tindih dan tidak dapat menentukan sendiri ID serta alur fungsi mana yang harus dipakai.

### Cara mencegah konflik

#### Work discipline

- Sepakati nama field dan kontrak fungsi sebelum beberapa orang mengubah komponen yang sama. Untuk form ini, tentukan satu ID input dan gunakan ID itu di semua fungsi.
- Bagi pekerjaan berdasarkan file atau komponen bila memungkinkan, dan gabungkan perubahan kecil secara berkala agar konflik terlihat lebih awal.

#### Git discipline

- Perbarui branch fitur secara berkala dari remote dan `main`, termasuk sebelum membuka pull request. Contoh pada branch `bobby`:

  ```sh
  git fetch origin
  git switch bobby
  git pull
  git pull origin main
  ```

- Gunakan branch fitur dan pull request untuk mengintegrasikan perubahan ke `main`. Tinjauan pull request memberi tim kesempatan menyamakan nama field, memastikan fungsi merujuk ke elemen yang benar, dan menguji alur gabungannya.
