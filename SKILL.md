---
name: "Animated Short Film Studio — Claude, Muse AI, ChatGPT, Gemini & Antigravity"
description: "Buat film animasi pendek 9:16 gaya stickman 2D / Melek Ilmu dari ide mentah sampai MP4: kunci durasi-bahasa-rasio, character sheet multi-sudut + ekspresi, story bible satu dokumen, keyframe + match-cut struktural, shot plan 7 bagian, VO TTS Indonesia (50–60% durasi + jeda hening), rakit ffmpeg. Diadaptasi dari skill Muse Animated Short Film (MIT, sonlovinbot) ke format vertikal 9:16 gaya stickman: Bahasa Indonesia, gambar digambar dengan kode — tanpa janji fitur generate video Muse yang sedang diblokir wilayah."
---

# Animated Short Film Studio — Claude, Muse AI, ChatGPT, Gemini & Antigravity

Skill membuat film animasi pendek dari ide mentah sampai file MP4, dengan cara
kerja yang sama seperti membuat satu film sungguhan: kunci dulu, gambar tokohnya,
tulis kitab ceritanya, kunci gambar kuncinya, baru produksi. Diadaptasi dari
skill "Muse Animated Short Film" (sonlovinbot-team, lisensi MIT — lihat §7
untuk asal-usul dan kredit) ke format vertikal 9:16 gaya stickman: Bahasa
Indonesia, gaya stickman 2D datar / Melek Ilmu, gambar digambar dengan kode
(Python + PIL/ffmpeg), narasi TTS Indonesia.

Skill ini BARU dan TERPISAH: bukan bagian dari skill video, skill horor,
atau skill stickman lainnya. Jangan mencampur isinya ke skill lain.

## 1. Identitas & format

- **Nama:** Animated Short Film Studio — Claude, Muse AI, ChatGPT, Gemini & Antigravity. **Versi:** v1 (5 Des 2026).
- **Format:** film pendek SATU cerita utuh (bukan serial); durasi bawaan
  **30–90 detik** (Shorts/Reels). Film lebih panjang dipecah jadi beberapa
  film pendek, bukan dipaksakan satu file.
- **Teknis:** 9:16, 1080×1920, 30 fps, h264 + AAC. Gambar digambar dengan kode
  (Python + PIL, mengikuti CATATAN-TEKNIS.md) — tanpa generator gambar AI.
- **Bahasa:** narasi + dialog Bahasa Indonesia. Subtitle satu baris, kata kunci
  diwarnai kuning/amber.
- **Gaya visual:** stickman 2D datar khas Melek Ilmu — garis bersih, warna cerah
  kontras tinggi, latar sederhana yang tidak berebut perhatian dengan tokoh.
  Tokoh manusia = stickman; benda dan tempat digambar datar 2D; TIDAK ada
  tokoh 3D di sini (itu wilayah skill Claude).
- **Aturan produksi yang tetap berlaku:** audio (narasi) dirender DULU, baru gambar
  dicocokkan ke audio; judul TIDAK dibaca di audio dan TIDAK ada di dalam video;
  audio = narasi/dialog saja; fakta diverifikasi dulu sebelum masuk naskah.

## 2. Alur 8 tahap (tahap 0 wajib dulu, baru 1–7)

Jangan loncat tahap. Tiap tahap punya file hasil dan titik kunci — lanjut ke
tahap berikut hanya bila titik kuncinya lolos.

### Tahap 0 — Kumpul input & kunci 3 hal

Tanyakan dan KUNCI tiga hal ini SEBELUM apa pun:

1. **Durasi → jumlah scene.** Jumlah scene = durasi ÷ 10 detik, dibulatkan
   ke atas. Contoh: film 60 detik = 6 scene; film 45 detik = 5 scene.
   Angka scene ini disepakati di sini; semua tahap sesudahnya memakai angka
   ini — tidak boleh berubah di tengah jalan tanpa mengulang dari tahap 2.
2. **Bahasa VO:** Bahasa Indonesia (bawaan). Bila ada dialog daerah/asing,
   tulis di story bible (§2 tahap 2) dan siapkan terjemahannya.
3. **Rasio: 9:16 — DIKUNCI.** Semua gambar referensi, character sheet, dan
   keyframe HARUS 9:16 (1080×1920). STRICT ASPECT RATIO LOCK: ref yang
   rasionya beda harus dipotong/digambar ulang dulu, tidak boleh dipakai
   sementara — satu ref 16:9 dipakai untuk video 9:16 = komposisi rusak.

### Tahap 1 — Character sheets ("KTP gambar" tokoh)

Untuk SETIAP tokoh, buat SATU lembar referensi:

- **4 sudut:** depan, samping, belakang, 3/4 — pakaian dan warna SAMA di semua
  sudut.
- **3 ekspresi close-up:** senang, sedih, tegas (tambah ekspresi lain bila
  cerita butuh: takut, marah, heran).
- **Deskripsi tertulis yang sangat spesifik** — bukan "baju biru", tapi
  "kemeja biru muda lengan panjang, kancing putih, peci hitam tinggi
  meruncing". Deskripsi ini yang ditempel mentah ke setiap gambar sesudahnya.
- **Latar polos, tanpa teks** di dalam sheet.
- **Sheet dimuat/dibandingkan PERTAMA** sebelum gambar apa pun dibuat —
  urutan ini menentukan seberapa on-model hasilnya. Sheet dibalik urutannya
  dengan keyframe = tokoh mulai "melenceng".
- **Titik kunci:** deskripsi tokoh disetujui Ade dulu sebelum lanjut.
- **File hasil:** `character_sheets/<nama>-sheet-9x16.png` (lihat template §4).

### Tahap 2 — Story bible (STORY.md, "konstitusi" proyek)

Diskusikan 7 pertanyaan, lalu tulis SATU dokumen `STORY.md` yang mengunci
SEMUAnya sebelum satu gambar pun dibuat:

1. Siapa tokohnya (nama + 1 kalimat per tokoh)?
2. Logline — cerita ini dalam 1 kalimat?
3. Dunia + gaya gambar (di mana, kapan, gaya visual apa)?
4. Berapa scene (angka dari tahap 0) + beat tiap scene?
5. Bahasa VO?
6. Motif musik/suara (satu melodi atau bunyi yang berulang)?
7. Kurva emosi — penonton merasa apa di awal, tengah, dan akhir?

Isi STORY.md: logline, character lock (deskripsi tokoh ditempel mentah dari
tahap 1), style lock, aturan continuity, per scene (beat, frame awal, frame
akhir, VO, musik), motif musik.

**Titik kunci: Ade MENYETUJUI STORY.md dulu, baru boleh gambar.** Ganti naskah
setelah gambar dibuat = buat ulang dari nol. Ini aturan keras, bukan saran.

### Tahap 3 — Keyframes + match-cut struktural

Gambar keyframe K1..K(N+1) untuk N scene: K1 = frame awal scene 1, K(N+1) =
frame akhir scene N. **Aturan match-cut: frame akhir scene N dan frame awal
scene N+1 adalah FILE/GAMBAR YANG SAMA** — sambungan jadi tidak terlihat.
Ini harus dirancang dari tahap ini; tidak bisa "diperbaiki saat merakit".

- Tiap keyframe memuat character sheet sebagai ref DULU, baru deskripsi
  adegannya.
- Semua rasio terkunci 9:16 (§2 tahap 0).
- Untuk video render-kode (bukan generate): padanannya — shot terakhir
  scene N dan shot pertama scene N+1 memakai pose/komposisi yang sama persis.
- **File hasil:** `keyframes/k1-….png` … `k(N+1)-….png`.

### Tahap 4 — Shot plan 7 bagian ("mega prompt" versi studio)

Untuk SETIAP scene, tulis SATU shot plan dengan 7 bagian (di kepala setiap
shot plan: global locks — style lock + character lock + STRICT ASPECT RATIO
LOCK 9:16):

1. **FIRST FRAME** — gambar awal scene (keyframe K-N).
2. **MOTION** — gerakan, langkah demi langkah sesuai urutan waktu. Tiap kata
   kerja diperiksa realism-nya (§3).
3. **CAMERA** — push-in pelan, pan, zoom, statis, close-up. Satu gerakan
   kamera per shot.
4. **LAST FRAME** — gambar akhir scene (keyframe K-(N+1)).
5. **SOUND** — suara detail: angin, langkah kaki, pintu, api, hujan.
6. **MUSIC** — motif musik di scene ini (samar / jelas / tanpa musik).
7. **VO** — narasi/dialog di scene ini (1–2 kalimat, §2 tahap 6).

**File hasil:** `SHOT_PLAN.md` — satu dokumen, satu shot plan per scene,
berurutan.

### Tahap 5 — Produksi gambar (pipeline studio, BUKAN janji fitur Muse)

**CATATAN JUJUR — baca dulu:** skill aslinya memakai fitur generate video
bawaan Muse (Muse Video). Fitur itu sedang **DIBLOKIR wilayah** (403
`video_not_available`, masih diblokir per 1 Des 2026). Jadi tahap ini TIDAK
menjanjikan generate video Muse. Produksi gambar di skill ini memakai
pipeline studio sendiri:

1. **Gambar digambar dengan kode** (Python + PIL) mengikuti keyframe tahap 3
   dan character sheet tahap 1 — tokoh tidak pernah digambar dari ingatan,
   selalu dibandingkan ke sheet.
2. **Audio dirender DULU** (tahap 6), baru gambar dicocokkan ke audio —
   bukan sebaliknya.
3. **Verifikasi tiap segmen** sebelum lanjut ke tahap 7:
   - ffprobe: rasio 9:16 (1080×1920) + durasi segmen ~10 detik;
   - on-model: bandingkan gambar ke character sheet — tokoh melenceng =
     gambar ulang;
   - continuity: frame akhir scene N ≈ frame awal scene N+1 (match-cut §2
     tahap 3);
   - catat audio asli tiap segmen (jangan berasumsi segmen itu bisu).
4. **File hasil:** `segments/scene<N>-<nama-beat>.png` (gambar kunci) dan
   `segments/scene<N>-<nama-beat>.mp4` (segmen bergerak, bila ada).

### Tahap 6 — VO (narasi adalah bumbu, bukan hidangan utama)

- **Suara:** TTS Indonesia (suara Considerate Bell sebagai narator bawaan;
  tokoh lain memakai suara berbeda — satu suara per tokoh, dicatat di
  STORY.md).
- **VO hanya ~50–60% durasi film.** Tiap scene 1–2 kalimat di AWAL scene,
  lalu diam — biarkan gambar, suara, dan musik bernapas. Scene puncak emosi
  boleh TANPA VO sama sekali (momennya yang "berbicara").
- **Penempatan:** VO masuk ~1 detik setelah scene mulai, selesai ~2 detik
  sebelum scene habis. Tiap file VO lebih pendek dari scene-nya.
- **Tanda `...` dalam naskah VO = jeda ~0,5 detik.**
- **Render per segmen** berdasarkan tag intonasi (bukan satu kecepatan untuk
  seluruh naskah): [curious]/tanya dan [calm] speed 100, [excited] speed 105,
  [short pause] jeda hening 0,4 detik, [pause] 0,25 detik, [long pause]
  0,8 detik.
- **File hasil:** `VO_SCRIPT.md` (naskah VO + timecode + arahan nada) dan
  `audio/vo_scene<N>.mp3`.

### Tahap 7 — Rakit (ffmpeg)

1. **Cek audio asli segmen** dengan ffprobe SEBELUM mix — kalau ada suara
   latar, pertahankan dan redupkan (duck) di bawah VO, jangan dibuang diam-diam.
2. **Normalisasi DULU, baru sambung:** semua segmen disamakan ke 1080×1920,
   30 fps, AAC 48 kHz. Mencampur ukuran berbeda dalam satu concat = error
   atau gambar rusak.
3. **Sambung (concat)** segmen sesuai urutan SHOT_PLAN.md.
4. **Mix VO di timecode yang benar:** VO scene N di-offset
   (N−1)×durasi-scene + 1 detik.
5. **Verifikasi file akhir:** ffprobe (durasi total = jumlah scene × 10 detik
   ± toleransi, rasio 9:16), tonton penuh 1× dari awal sampai akhir, cek
   subtitle tidak keluar frame.
6. **File hasil:** `<judul-film>.mp4` (nama bermakna sejak hari pertama —
   bukan nama acak + UUID).

## 3. Uji realism — periksa tiap kata kerja

Setiap aksi fisik kecil dalam MOTION (tahap 4) harus benar secara mekanisme
nyata. Uji: **"apakah ini bisa terjadi seperti itu di dunia nyata?"**
Kalau tidak, tulis ulang gerakannya — jangan lanjut produksi.

- Menyalakan lampu berkaca = buka pintu kaca → masukkan sumbu → tutup lagi
  (bukan "menyalakan menembus kaca").
- Badai memadamkan api = angin merobek lampu kertas, api berkedip di dalam
  rumah kaca yang berguncang, lalu padam.
- Orang duduk bersila = kaki bersilang di atas tikar, badan tegak, tangan di
  atas paha (bukan melayang).
- Tokoh berjalan = kaki bergantian menyentuh tanah, badan sedikit condong ke
  depan, bayangan mengikuti langkah.
- Pintu dibuka = tangan memegang gagang, pintu berayun pada engselnya, celah
  gelap melebar dari sisi engsel.

Aturan ini berlaku juga untuk gerakan ibadah (wudhu, sholat, sujud) dan
gerakan makhluk dalam cerita horor: tiap gerakan harus masuk akal secara
fisik, bukan sekadar "terlihat". Gerakan yang tidak lolos uji realism =
shot plan-nya yang salah, bukan gambarnya.

## 4. Template story bible + character sheet

### Template STORY.md (salin, isi, minta persetujuan dulu)

```markdown
# STORY — <Judul film>

- Logline (1 kalimat):
- Durasi: ___ detik → ___ scene (durasi ÷ 10, bulatkan ke atas)
- Bahasa VO: Indonesia
- Rasio: 9:16 (DIKUNCI)
- Dunia + gaya gambar:
- Motif musik/suara:
- Kurva emosi: awal ___ → tengah ___ → akhir ___

## Character lock (tempel mentah dari tahap 1)
- <Tokoh 1>: <deskripsi spesifik lengkap>
- <Tokoh 2>: <deskripsi spesifik lengkap>

## Style lock
- <palet, garis, latar, tipografi>

## Continuity
- <aturan yang tidak boleh berubah antar scene>

## Scene
### Scene 1 — <nama beat>
- First frame: <keyframe K1>
- Last frame: <keyframe K2>
- VO: <1–2 kalimat>
- Musik: <samar/jelas/tanpa musik>
### Scene 2 — ...
```

### Template character sheet (satu lembar per tokoh)

```markdown
# CHARACTER SHEET — <Nama tokoh>

- Peran: <tokoh utama / pendukung / cameo>
- Deskripsi spesifik (tempel mentah ke semua gambar):
  <contoh: "anak laki-laki 10 tahun, tinggi-kurus, peci hitam tinggi
  meruncing dengan pita terang, kemeja biru muda lengan panjang,
  sarung cokelat, sandal jepit">
- Sudut (4): depan / samping / belakang / 3/4
- Ekspresi (3): senang / sedih / tegas
- Warna kunci: <hex atau nama warna per elemen>
- Yang TIDAK BOLEH berubah: <mis. bentuk peci, warna kemeja>
- File: character_sheets/<nama>-sheet-9x16.png
```

## 5. Aturan "perbaiki rencananya, bukan render ulang terus"

- **Jangan gambar/render ulang satu segmen lebih dari 2–3 kali.** Kalau masih
  melenceng, masalahnya di shot plan (MOTION kabur / character lock kurang /
  aksi tidak realistis), bukan di keberuntungan. Perbaiki shot plan-nya,
  lalu gambar ulang sekali.
- **Cek audio asli segmen sebelum mix** (§2 tahap 7 langkah 1).
- **Normalisasi dulu, baru sambung** (§2 tahap 7 langkah 2).
- **Nama file bermakna sejak hari pertama** (`scene1-lampu-padam.mp4`,
  bukan nama acak + UUID) — saat file sudah 30+, ini menyelamatkan waktu.
- **Verifikasi 2 ronde sebelum selesai:** ronde 1 cek piksel (ukuran, rasio,
  posisi, teks di dalam frame), ronde 2 cek visual per zona (tokoh, latar,
  cahaya, subtitle). Satu ronde saja tidak cukup — cacat kecil lolos dari
  satu ronde cek.

## 6. Aturan produksi bersama

- **Urutan render:** audio dulu, baru gambar. Gambar yang dibuat sebelum
  audionya ada = gambar yang harus dibuat ulang.
- **Judul:** tidak dibaca di audio, tidak ada di dalam video. Audio = narasi
  dan dialog saja.
- **Fakta:** angka, nama, dan peristiwa dalam naskah diverifikasi dulu
  sebelum masuk STORY.md — aplikasi tidak memeriksa apa pun sendiri.
- **Kesopanan dan syariat:** konten Islami mengikuti tafsir yang benar dan
  terverifikasi; tidak ada adegan yang melecehkan ibadah; makhluk gaib dalam
  cerita fiksi selalu dilabeli fiksi dan tidak disajikan sebagai fakta.
- **Tidak ada yang melayang:** tokoh harus berpijak (duduk di kursi, berdiri
  di tanah, berbaring di tikar); rambut menempel di kepala; pohon yang
  jadi fokus harus terlihat akarnya di tanah.
- **Teks di dalam gambar:** hanya muncul saat narasi menyebutnya, dan selalu
  di dalam papan/bidang — tidak keluar frame.

## 7. Asal-usul & kredit

Skill ini adalah **adaptasi** (bukan salinan) dari:

- **"Muse Animated Short Film"** oleh **Đặng Hữu Sơn (sonlovinbot)**,
  repo https://github.com/sonlovinbot-team/Muse-animated-short-film,
  lisensi **MIT**. Struktur 8 tahap, story bible, character sheet,
  match-cut, format mega prompt, aturan realism, dan disiplin VO diambil
  dari skill tersebut, lalu diadaptasi: Bahasa Indonesia, format 9:16,
  gaya stickman 2D, gambar digambar dengan kode, dan tahap generate
  ditulis ulang memakai pipeline studio sendiri karena fitur generate
  video bawaan Muse sedang diblokir wilayah (lihat §2 tahap 5).
- Lisensi MIT mengizinkan adaptasi dengan syarat kredit penulis asli
  tetap dicantumkan — kredit di atas adalah pemenuhannya. Repo aslinya
  tidak disalin mentah-mentah; tidak ada file repo asli di dalam paket ini.

## 8. More Skills from the Same Creator

- **Stickman World Unstoppable Shorts — Claude, Muse AI, ChatGPT & Gemini** (free) — vertical 9:16 animated shorts with cute 3D stickman characters, a stylized 3D cartoon world, and professional camera moves. https://github.com/shadowxrimuru/Melek-ilmu-stickman-shorts-claude
- **Oyen Stick Figure Shorts — Claude, Muse AI, ChatGPT & Gemini** (free) — vertical 9:16 stick-figure Shorts: a thin-line blue figure under a full moon, a minimalist house, and big bilingual text (Indonesian + English). https://github.com/shadowxrimuru/Oyen-stick-figure-shorts-Claude-Muse-ai-cgpt-Gemini-
- **Stickman World Unstoppable Shorts — Claude, Muse AI, ChatGPT & Gemini** ($2) — full version on Agensi.io. https://www.agensi.io/skills/stickman-world-unstoppable-shorts
- **Oyen Stick Figure Shorts — Claude, Muse AI, ChatGPT & Gemini** ($2) — full version on Agensi.io. https://www.agensi.io/skills/oyen-stick-figure-shorts-claude-muse-ai-chatgpt-gemini
- **Animated Short Film Studio — Claude, Muse AI, ChatGPT, Gemini & Antigravity** (free) — make a vertical 9:16 animated short film from a raw idea to a finished MP4: character sheets, story bible, keyframes, shot plans, Indonesian TTS narration, ffmpeg assembly. https://github.com/shadowxrimuru/Animated-short-film-studio-Claude-Muse-ai-ChatGPT-Gemini-Antigravity
- **YouTube Chapter Clipper — Claude, Muse AI, ChatGPT, Gemini & Antigravity** (free) — turn a YouTube video into meaningful chapter clips: semantic chapter map, frame-accurate cuts, batch English → Indonesian subtitles, bilingual SRT, burned subtitles. https://github.com/shadowxrimuru/YouTube-chapter-clipper-Claude-Muse-ai-ChatGPT-Gemini-Antigravity
