---
name: animasi-cerita-vertikal
description: "Gunakan saat diminta membuat animasi cerita kartun vertikal (9:16) bergaya video referensi referensi.mp4 di folder skill ini: karakter kepala bulat beroutline tebal, suasana desa, cahaya hangat, potongan adegan cepat, dan caption satu kata per kata."
---

# Skill: Animasi Cerita Vertikal

Skill ini dipakai untuk membuat animasi cerita pendek bergaya video referensi
(`referensi.mp4` di folder skill ini): kartun desa, narasi, caption muncul kata per kata.

## Format output
- Rasio 9:16, resolusi 1080x1920 (referensi asli 576x1024), 30 fps.
- Durasi bebas, tapi tiap adegan 1-3 detik. Potong cepat, jangan menggantung.
- Stack default: **Remotion** (React + TypeScript) untuk video.
  Adegan boleh dibuat dengan SVG, CSS, atau Three.js di dalam komponen Remotion.
- Struktur proyek:
  - `src/scenes/` satu komponen per adegan
  - `src/components/Caption.tsx` caption per kata
  - `src/data/script.ts` naskah, timing, dan kata kunci
  - `public/audio/` narasi

## Gaya visual
- Karakter: kepala bulat besar, outline gelap tebal, mata dan mulut sangat sederhana
  (titik, garis bergelombang, mata spiral untuk pusing, mata melotot untuk kaget).
  Badan sederhana, baju satu warna (biru), topi caping untuk warga desa.
- Latar: rumah bata dengan atap genteng merah, tanah cokelat bertekstur, pohon palem,
  bukit hijau, langit biru. Objek: sumur batu, tangga kayu, ember, tali, lentera.
- Palet hangat: oranye, cokelat tanah, krem, biru baju.
- Adegan di dalam sumur: gelap kecokelatan, satu sumber cahaya oranye dari lentera.
  Adegan "bahaya" boleh bergeser ke biru gelap dingin.
- Shading lembut seperti 3D ringan (gradasi dan bayangan), bukan flat murni.
- Diagram penjelasan (irisan tanah, level air, partikel gas) pakai gaya flat sederhana
  dengan lapisan tanah berwarna.

## Gerak dan kamera
- Dominan close-up: wajah, ember, lentera, lubang sumur dari atas.
- Push-in pelan (scale 1.0 -> 1.1 selama adegan) agar gambar terasa hidup.
- Objek bercahaya (lentera, ember) bergoyang halus, pakai `spring` atau sinus kecil.
- Karakter bernapas/bergoyang 1-2 px, kedip tiap 2-4 detik.
- Transisi antar adegan: cut langsung. Hindari fade panjang.
- Untuk turun ke sumur: kamera meluncur vertikal ke bawah, bukan zoom.

## Caption (wajib)
- Satu kata per kata, sinkron dengan narasi.
- Posisi tengah bawah, sekitar 20% dari tepi bawah. Jangan menutupi wajah karakter.
- Font sans tebal (Poppins ExtraBold / Montserrat Black), huruf kecil atau kapital konsisten.
- Warna putih dengan stroke/shadow hitam 4-6 px.
- Angka, satuan, dan kata kunci berwarna kuning `#FFD400` (contoh: `4 m`, `5 m`, `CO2`).
- Animasi muncul: scale 0.8 -> 1 dalam 4 frame (sekitar 130 ms), lalu diam.
- Kata ditampilkan dari `script.ts`, tiap kata punya `start` (frame) dan `end`.

Contoh data:

```ts
export const words = [
  { text: "sumur", start: 0, end: 12 },
  { text: "menyala", start: 12, end: 28 },
  { text: "4 m", start: 60, end: 90, highlight: true },
];
```

## Langkah kerja
1. Pecah naskah jadi adegan. Tulis tabel: adegan, durasi, visual, kata caption.
2. Tentukan sumber cahaya tiap adegan (terang siang, lentera, gelap).
3. Buat komponen karakter dan latar yang bisa dipakai ulang sebelum membuat adegan.
4. Susun adegan di `Sequence` Remotion sesuai timing.
5. Pasang caption dari `script.ts`, cek sinkron dengan audio.
6. Render: `npx remotion render src/index.ts Main out/video.mp4`.

## Jangan
- Jangan pakai gaya realistis atau foto.
- Jangan pakai transisi berlebihan (spin, wipe, glitch).
- Jangan taruh caption lebih dari satu kata sekaligus.
- Jangan menyalin karakter, logo, atau watermark dari video referensi.
  Tiru gaya dan ritme, buat karakter dan latar sendiri.
