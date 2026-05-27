## 👾 Mr Robot Cyber Workstation Simulation

**Sebuah terminal cyber simulasi sinematik — terinspirasi oleh atmosfer Mr. Robot, estetika hacker underground, dan realisme psikologis techno-thriller.**  
*Proyek frontend murni, data dummy, untuk tujuan edukasi dan visualisasi legal.*

---

## 📖 Deskripsi

`fsociety_workstation` adalah replika lingkungan kerja hacker bawah tanah yang dibangun dengan HTML, CSS, dan JavaScript murni.  
Tidak ada malware, RAT, spyware, phishing tools, exploit framework, atau fitur intrusi ilegal — semua yang terlihat adalah **simulasi** dengan data palsu.  
Antarmuka menampilkan nuansa ruang hacker yang sunyi, monitor CRT berlatar gelap, dan terminal Linux gritty yang imersif.

Proyek ini diciptakan oleh **SPY-E & 123Tool** sebagai pernyataan seni digital dan alat edukasi.

---


## 🧠 Fitur

## Terminal Simulasi
- Multi‑tab terminal dengan prompt `user@hostname:path$`
- 20+ perintah simulasi: `scan`, `trace`, `inspect`, `monitor`, `analyze`, `grep`, `ssh`, `ping`, `systemctl`, `whoami`, `netstat`, `journalctl`, dll.
- Output dinamis dengan animasi pengetikan real‑time
- Riwayat perintah (↑/↓) dan autocomplete (Tab)
- Efek CRT flicker, scanline, grain, dan vignette

## Panel Monitoring
- Status sistem (CPU, memori, disk, jaringan) yang diperbarui secara berkala
- Grafik CPU mini real‑time
- Daftar proses aktif
- Peta koneksi node jaringan
- Log real‑time yang terus bergulir
- Panel catatan terenkripsi

## Atmosfer Ruangan
- Sekuens boot sinematik dengan ASCII art
- Efek glitch sesekali
- Jam digital dan uptime sistem
- Overlay suara klik keyboard visual (bayangan halus)
- Ambient glow merah untuk kesan waspada

---

---

## 💻 Penggunaan Terminal

Setelah boot selesai, kamu akan masuk ke shell elliot@fsociety-node-07F:~$.
Ketik help untuk melihat daftar perintah. Contoh interaksi:

```
elliot@fsociety-node-07F:~$ scan 192.168.1.0/24
[*] Initializing scan on 192.168.1.0/24...
[*] TTL=64 | OS: Linux 5.15 | Open ports:
  22/tcp   OPEN   SSH
  80/tcp   OPEN   HTTP
  ...
```

Semua output hanyalah simulasi — tidak ada koneksi jaringan nyata yang dilakukan.

---

## ⚠️ Disclaimer

Proyek ini murni untuk tujuan edukasi, visualisasi sinematik, dan seni digital.
Tidak mengandung perangkat lunak berbahaya, alat peretasan, atau fitur intrusi ilegal.
Setiap kemiripan dengan alat peretasan nyata adalah kebetulan dan hanya berfungsi sebagai elemen fiksi.
Pengembang tidak bertanggung jawab atas penyalahgunaan.
