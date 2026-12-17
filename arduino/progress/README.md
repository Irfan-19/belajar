# Progress Belajar — Arduino

## 2026-12-18 03:10 Asia/Bangkok

- Titik awal: sudah pernah membuat proyek, yaitu merakit/meneruskan box IoT
  monitoring OEE dari senior. Board di dalam box belum disebutkan.
- Arah belajar: kode Arduino yang langsung dipakai untuk skripsi cek barang
  OK/NG (sensor, conveyor, servo gripper, komunikasi dengan PC).
- Modul 1 selesai: **setup()** dan **loop()**, **pinMode**,
  **digitalWrite**, **digitalRead**, **INPUT** vs **OUTPUT**, **HIGH** vs
  **LOW**, dan LED kedip dengan **delay**.
- Awalnya sempat tertukar: mengira LED mati pada `digitalWrite(13, HIGH)`
  dan mengira pin LED adalah INPUT. Setelah dijelaskan dari sisi Arduino,
  cek berikutnya benar.
- Penjelasan dengan kata sendiri juga benar: loop membaca pin 2; kalau HIGH
  maka pin 13 HIGH, kalau tidak maka pin 13 LOW/mati.
- Bagian yang masih perlu diulang: **HIGH** dan **LOW**.
- Lanjut latihan menulis kode tombol dan LED. Sempat bingung tanda baca
  kode `()`, `{}`, `;`, `==`, variabel `bacaan`, beda **digitalRead** dan
  **digitalWrite**, dan kenapa LED tetap butuh `pinMode(8, OUTPUT)` sebelum
  `digitalWrite`. Setelah dikoreksi pelan-pelan, berhasil menulis sendiri
  baris `if (digitalRead(2) == HIGH) {` dengan benar.
- Review berikutnya: **2026-12-19**.

## Cara mencatat

Setiap sesi belajar dicatat dengan tanggal dan jam, materi, hasil kuis,
bagian yang masih lemah, dan tanggal review berikutnya. Review memakai
pengulangan terjadwal: materi yang masih salah diulang lebih cepat, materi
yang sudah lancar jarak review-nya makin jauh.
