# Drama Viral Mata Emas — Skill

Skill buat AI agent (Muse dan agent lain yang bisa membaca `SKILL.md`) untuk memproduksi seri mini drama vertikal gaya viral: tokoh yang terlihat biasa/miskin ternyata punya kemampuan supernatural bermata emas dan bisa menyembuhkan orang penting.

Tiru **polanya**, bukan kata-katanya — semua naskah adaptasi orisinal, jangan menjiplak dialog/karakter dari video referensi mana pun.

## Formula per episode (~50 detik, 9:16, 5 scene)

1. **Hook visual aneh (0–3 detik)** — punggung/organ bercahaya pola jaringan saraf, tanpa penjelasan.
2. **Klaim mustahil** — tokoh biasa menyatakan bisa menyembuhkan penyakit yang dokter pun gagal.
3. **Ancaman / status terungkap** — pengawal bersenjata muncul, ternyata pasiennya orang penting.
4. **Kemampuan ditunjukkan visual** — mata berubah emas, saraf/organ menyala mengikuti diagnosis.
5. **Diagnosis + bukti spesifik** — penyakit, penyebab, gejala rahasia yang hanya pasien tahu.
6. **Skeptis tokoh lawan** — pasien meremehkan penampilan tokoh utama.
7. **Cliffhanger sebelum payoff** — potong tepat sebelum penyembuhan.

Aturan produksi: dialog Bahasa Indonesia, satu pembicara per scene (anti suara tertukar), character bible terkunci, scene menyambung seamless, backsound mengikuti mood scene di bawah dialog.

## Cara instal

### Muse
Salin folder ini ke custom skills, lalu skill otomatis terbaca:

```bash
cp -r drama-viral-mata-emas-skill ~/workspace/custom-skills/drama_viral_mata_emas
```

### Agent lain
Taruh `SKILL.md` di folder skills agent kamu, atau tempel isinya sebagai instruksi sistem. `references/naskah-ep1.md` adalah contoh naskah episode pertama.

## Contoh perintah

- "Buat Ep1 drama mata emas"
- "Lanjut Ep2, pasiennya pengusaha yang lumpuh"
- "Buatkan naskah 5 scene saja, belum generate"

## Isi repo

- `SKILL.md` — instruksi lengkap skill (formula, character bible, template prompt per scene, aturan kuota)
- `references/naskah-ep1.md` — analisis format + naskah contoh "Dokter Jalanan Bermata Emas" Ep1
- `LICENSE` — MIT

## Catatan

Generate video memakai kuota generator masing-masing platform; skill ini mengatur checkpoint per scene dan berhenti setelah satu kegagalan limit. Jangan upload hasil tanpa persetujuan pemilik akun.
