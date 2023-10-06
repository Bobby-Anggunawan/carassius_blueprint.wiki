## Note
> Untuk di extension, gunakan istilah `[nilai asli]` untuk merefer ke nilai yang didapat dari keyword `this`. Misalnya `4.panggilExtension()`, "4" disini adalah `[nilai asli]`

## Daftar item yang perlu ditulis dalam dokumentasi inline
* Penjelasan singkat apa yang dilakukan fungsi ini
* **Parameter**: Daftar parameter di fungsi ini termasuk yang optional
* **Ketentuan**: Biasanya optional. Ketentuan/aturan-aturan pemrosesan data yang direturn fungsi ini
* **Contoh**: Contoh input dan output data fungsi ini
* **WARNING**: Apa saja yang membuat fungsi ini error

## Contoh Dokumentasi inline di sebuah fungsi
```
/// Ubah int jadi string dengan x digit sesuai parameternya.
///
/// **Parameter**
/// * [digit]: Jumlah digit yang mau ditambahkan. Defaultnya adalah 2. Penjelasan lihat [Contoh] dibawah
///
/// **Ketentuan**
///  * Kalau jumlah digit [nilai asli] lebih besar dari parameter [digit], misalnya angka "100" dan parameter digit "2", Fungsi ini akan mereturn angka asli "100" tidak menambah nol lagi di belakang
///
/// **Contoh**
/// * 7 dengan digit = 2, akan diconvert jadi "07"
/// * 12 dengan digit = 2, akan diconvert jadi "12"
///
/// **WARNING**
/// * kalau [nilai asli]nya minus, fungsi ini akan mengembalikan error
/// * kalau parameter [digit] nilainya kurang dari 1, fungsi ini akan error
```