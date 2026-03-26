🌊 Smart Water Level Monitor (Arduino Uno) 🌊

Projek ini dirancang untuk memantau ketinggian air secara real-time menggunakan sensor ultrasonik. Sistem akan memberikan peringatan bertahap melalui indikator lampu dan suara.

🛠️ Komponen Utama

- Microcontroller: 🧠 Arduino Uno R3

- Sensor Jarak: 🦇 HC-SR04 (Prinsip Gelombang Ultrasonik)

- Indikator Visual: 🚥 3x LED (Merah, Kuning, Biru)

- Indikator Suara: 🔊 Buzzer (Alarm Bahaya)

- Media Rakit: 🔌 Breadboard & Kabel Jumper

🔌 Pemetaan Pin (Hardware Mapping)
Sesuai dengan skema yang kita buat, berikut adalah jalur kabelnya:

| Komponen       | Simbol | Pin Arduino | Warna Kabel | Deskripsi                |
| :------------- | :----: | :---------: | :---------- | :----------------------- |
| **VCC Sensor** |   ⚡   |   **5V**    | Merah       | Power (+) 5 Volt         |
| **GND Sensor** |   🔌   |   **GND**   | Hitam       | Ground (-)               |
| **Trig Pin**   |   📤   |    **6**    | Oranye      | Trigger (Output Sinyal)  |
| **Echo Pin**   |   📥   |    **7**    | Putih       | Echo (Input Pantulan)    |
| **LED Merah**  |   🔴   |   **11**    | Merah       | Indikator Bahaya (Penuh) |
| **LED Kuning** |   🟡   |   **10**    | Kuning      | Indikator Waspada        |
| **LED Biru**   |   🔵   |    **9**    | Biru        | Indikator Aman           |
| **Buzzer**     |   🚨   |    **8**    | Hijau       | Alarm Suara              |

⚙️ Quick Start

- Clone repo ini ke PC kamu.

- Buka via VS Code (Pastikan extension PlatformIO sudah aktif).

- Ikuti wiring seperti pada bagian pemetaan atau sesuai kebutuhan

- Jika sudah tepat wiring upload kode ke arduino

⚠️ Catatan Penting

- Resistor: Gunakan resistor 220Ω pada setiap LED untuk mencegah kerusakan akibat arus berlebih dari pin 5V Arduino Uno.

- Kalibrasi: Pastikan sensor terpasang tegak lurus menghadap permukaan air untuk hasil pembacaan yang akurat dan menghindari echo yang meleset.

🚀 Saran Peningkatan

- Gunakan MCU yang include WiFi agar bisa dihubungkan dengan internet dan dashboard responsive
