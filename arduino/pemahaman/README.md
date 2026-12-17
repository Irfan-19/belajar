# Pemahaman Saya — Arduino

## setup dan loop

- **setup()** jalan sekali pas alat baru nyala, buat persiapan.
- **loop()** jalan berulang-ulang terus, tempat kerja utamanya.

## INPUT dan OUTPUT

- Dilihat dari sisi Arduino. Arduino mengirim keluar = **OUTPUT**, contohnya
  menyalakan LED. Arduino menerima masuk = **INPUT**, contohnya membaca
  sensor.
- Pin LED diset OUTPUT karena Arduino yang mengirim listrik ke LED.

## HIGH dan LOW

- **digitalWrite(13, HIGH)** = pin 13 mengirim listrik, LED nyala.
- **digitalWrite(13, LOW)** = pin 13 berhenti mengirim, LED mati.
- **delay(1000)** = menunggu 1 detik. HIGH, delay, LOW, delay membuat LED
  kedip.

## Membaca sensor

- **digitalRead(2)** membaca pin 2, hasilnya HIGH atau LOW.
- Pemahaman saya: loop membaca pin 2; jika HIGH maka keluaran pin 13 HIGH,
  jika tidak maka pin 13 LOW/mati. Jadi kalau sensor mengirim LOW, LED mati.

## Tanda baca kode

- `( )` kurung biasa = tempat isi perintah, contohnya
  `digitalWrite(13, HIGH)`.
- `{ }` kurung kurawal = ruangan kelompok perintah, contohnya ruangan
  `loop() { ... }`.
- `;` titik koma = akhir satu perintah.
- `==` = bertanya “sama nggak?”, contohnya
  `if (digitalRead(2) == HIGH) {`.
- `=` tunggal = mengisi kotak variabel, contohnya
  `int bacaan = digitalRead(2);`.
- Huruf besar-kecil penting: **pinMode**, **digitalRead**, **digitalWrite**,
  **HIGH**, **LOW**, dan **if** semua kecil.
- **pinMode** menentukan arah pin dulu di setup, baru **digitalWrite**
  menjalankan perintahnya di loop. LED tetap butuh
  `pinMode(8, OUTPUT);` sebelum `digitalWrite(8, HIGH);`.

Terakhir dipelajari: 2026-12-18. Review berikutnya: 2026-12-19.
