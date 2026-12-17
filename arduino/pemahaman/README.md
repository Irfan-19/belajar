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

Terakhir dipelajari: 2026-12-18. Review berikutnya: 2026-12-19.
