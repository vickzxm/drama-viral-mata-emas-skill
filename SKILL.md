---
name: drama_viral_mata_emas
description: "Buat seri mini drama vertikal 9:16 gaya viral 'tokoh biasa bermata emas menyembuhkan orang penting' untuk Vick: hook visual aneh 0-3 detik, klaim mustahil, ancaman/status terungkap, kemampuan supernatural ditunjukkan visual (mata berubah emas, jaringan saraf/organ menyala), diagnosis dan bukti spesifik, skeptis tokoh lawan, cliffhanger sebelum payoff. Dialog Bahasa Indonesia, 5 scene per episode ~50 detik, satu pembicara per scene, karakter terkunci, sadar kuota video. Pakai skill ini bila Vick minta drama gaya referensi mata emas / dokter jalanan / penyembuh supernatural, episode lanjutan seri ini, atau naskah+prompt scene-nya. Adaptasi orisinal saja: jangan menjiplak dialog, nama, atau karakter persis dari video referensi mana pun."
metadata:
  version: "1.0.0"
---

# Drama Viral Mata Emas — Skill Vick

Formula dari analisis referensi yang dikirim Vick 2026-12-20, diadaptasi orisinal sebagai seri **"Dokter Jalanan Bermata Emas"**. Tiru polanya, bukan kata-katanya.

## Formula wajib per episode (~50 detik, 9:16, 5 scene × ~10 detik)

1. **Hook visual aneh (0–3 dtk)** — tanpa penjelasan: punggung/organ bercahaya pola jaringan saraf merah-emas, mata berubah, cahaya dari ujung jari. Penonton harus berhenti scroll sebelum paham.
2. **Klaim mustahil** — tokoh yang terlihat miskin/biasa menyatakan bisa menyembuhkan penyakit yang dokter pun gagal.
3. **Ancaman / status terungkap** — pengawal bersenjata muncul; ternyata pasiennya orang penting. Taruhan naik seketika.
4. **Kemampuan ditunjukkan visual** — close-up mata berubah emas berpola lingkaran, visual otak/saraf/organ menyala mengikuti diagnosis.
5. **Diagnosis + bukti spesifik** — sebut penyakit, penyebab, lalu gejala rahasia yang hanya pasien tahu (jam terbangun, kebiasaan gagal, nyeri khas).
6. **Skeptis tokoh lawan** — pasien/pengawal meremehkan penampilan tokoh utama; ini bahan bakar ketegangan.
7. **Cliffhanger sebelum payoff** — potong tepat sebelum penyembuhan/jawaban. Jangan selesaikan di episode yang sama.

Dialog pendek, satu klaim mengejutkan per scene, reaksi wajah close-up di antara klaim.

## Character bible terkunci (pakai kata-kata persis ini di tiap prompt)

- **Raka**: pria 27 tahun, rambut hitam bergelombang, hoodie abu-abu, kaus hitam, mata cokelat yang berubah emas berpola lingkaran saat kemampuan aktif, suara pria muda tenang dan yakin.
- **Nadia**: perempuan 26 tahun, rambut cokelat kemerahan, hoodie hitam, celana abu-abu, suara perempuan tegas.
- **Pengawal**: dua pria jas hitam, satu berkacamata hitam, suara pria dewasa keras.

Boleh ganti nama/penyakit/lokasi per seri baru, tapi setelah dikunci jangan berubah antar-scene dan antar-episode. Kostum, warna, posisi, dan properti diteruskan dari akhir scene sebelumnya ke awal scene berikutnya.

## Aturan suara dan bahasa (tidak boleh dilanggar)

- **Satu pembicara per scene.** Tokoh lain hanya reaksi wajah, mulut tertutup. Dialog padat = pembicara tunggal bicara lebih banyak, bukan tambah pembicara. Ini mencegah suara tertukar (generator tidak punya voice casting terpisah).
- **Bahasa Indonesia eksplisit di setiap prompt scene**, bukan hanya di awal proyek: tulis "Dialog hanya Bahasa Indonesia, dilarang bahasa lain" di tiap prompt.
- Ikat tiap baris ke pembicaranya dalam satu kalimat: nama + deskripsi suara + baris persisnya, plus "hanya [nama] yang bicara, tidak ada tokoh lain memakai suara ini".
- Muse tidak bisa mendengar hasil klip: jangan klaim suara sudah benar, minta Vick verifikasi suara dan bahasa tiap episode sebelum lanjut episode berikutnya dengan pemeran sama.

## Template prompt per scene

```
Vertikal 9:16, sinematik realistis, [lokasi terkunci], pencahayaan [mood scene].
Karakter: [character bible persis untuk tokoh yang tampil].
Aksi: [aksi visual scene ini, mulai dari posisi akhir scene sebelumnya].
Efek kemampuan (bila ada): mata Raka berubah emas berpola lingkaran, jaringan
saraf/organ menyala merah-emas dari dalam tubuh, cahaya lembut dari ujung jari.
Dialog hanya Bahasa Indonesia, dilarang bahasa lain. Hanya [NAMA] yang bicara
dengan [deskripsi suara], berkata persis: "[baris dialog]". Tokoh lain diam,
mulut tertutup, hanya bereaksi dengan wajah.
Akhiri scene dengan: [posisi, ekspresi, properti akhir untuk kontinuitas scene berikut].
Tanpa teks di layar selain yang diminta, tanpa watermark.
```

Satu scene = satu generate. Selesaikan naskah + audit label pembicara semua scene sebelum generate apa pun.

## Backsound

- Mengikuti mood tiap scene (tegang saat ancaman, misterius saat diagnosis, hangat saat bukti kena), bukan satu trek seragam.
- Di bawah dialog: suara asli/dialog harus jelas terdengar, tidak tenggelam.
- Simpan versi bersih tanpa backsound tambahan agar penghapusan tidak perlu generate ulang.

## Kuota dan checkpoint (wajib)

- Generate video memakai kuota mingguan tersendiri, terpisah dari token chat; bisa habis di tengah seri. Satu episode = 5 scene = 5 generate, belum termasuk perbaikan.
- **Prioritas kuota Vick: Telur Naga Ep5–15 dulu.** Jangan generate seri ini mengambil kuota selama Telur Naga belum selesai, kecuali Vick mengubah prioritasnya secara eksplisit.
- Checkpoint per scene: simpan tiap klip yang berhasil beserta posisinya segera; gabungkan episode setelah 5 scene lengkap; lanjutkan dari scene pertama yang belum ada, jangan generate ulang yang sudah jadi.
- Kena limit sekali = berhenti, catat episode/scene terakhir, jangan coba-coba varian. Jangan janjikan jam reset pasti; reset chat tidak membuktikan kuota video pulih.
- Perbaiki hanya scene yang cacat, bukan seluruh episode. Suara tertukar yang bertahan setelah satu perbaikan = perketat struktur (pindahkan dialog tokoh yang membingungkan ke pembicara lain), bukan sekadar prompt lebih keras.

## Caption dan hook text

- Hook text besar di frame pertama: klaim paling mustahil episode itu (mis. "Dokter jalanan ini melihat tumor di otaknya?!").
- Caption Bahasa Indonesia pendek + pertanyaan pemancing komentar + hashtag secukupnya (#dramamini #dramaviral #fyp dan sejenisnya), label AI-generated dinyalakan saat upload.
- **Jangan upload ke platform mana pun tanpa persetujuan Vick** dan akun tujuan yang jelas. Tunjukkan klip + caption dulu.

## Contoh naskah Ep1 (orisinal, siap generate saat kuota ada)

Detail lengkap: `references/naskah-ep1.md`. Ringkasnya:

1. **Hook**: keramaian kota, punggung Nadia berpola cahaya saraf merah-emas. Raka saja: "Tunggu... penyakitmu, aku bisa menyembuhkannya."
2. **Ancaman**: ujung jari Raka bercahaya dekat dahi Nadia. Raka saja: "Jangan bergerak." (dialog pengawal "Lepaskan dia!" dipisah ke scene sendiri bila dipakai)
3. **Diagnosis**: mata Raka berubah emas, visual otak menyala. Raka saja: "Ada tumor menekan kelenjar di otakmu. Hormonmu kacau, itu sebabnya berat badanmu naik tiba-tiba."
4. **Skeptis**: Nadia saja: "Kau terlihat seperti belum makan hari ini. Sekarang kau bilang bisa memperbaiki otakku?"
5. **Bukti + cliffhanger**: Raka saja: "Setiap jam tiga pagi kau terbangun karena nyeri seperti paku di pelipis. Diet sekeras apa pun, beratmu tetap naik." Reaksi Nadia terpisah: "Bagaimana kau tahu?" Potong sebelum jawaban.

## Batasan

- Adaptasi orisinal: jangan salin dialog, nama, wajah, atau karakter persis dari referensi; pola cerita boleh, kata-kata tidak.
- Tanpa pembelian/trial/API berbayar; generator Muse saja.
- Laporan ke Vick singkat Bahasa Indonesia santai, irit token.
