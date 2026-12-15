# Website Portfolio Andhika Putradhitya — v37

## Isi paket

```
index.html                         — seluruh situs (CSS, JS, thumbnail, CV ter-embed)
assets/fonts/KahfSans-*.woff2      — font Kahf Sans (body copy & sub-headline)
assets/cv/CV_Andhika_Putradhitya.pdf — CV terbaru (View CV = buka di tab baru, Download CV = unduh)
assets/video/showcase.mp4          — showreel hero, 5,0 MB
assets/video/tsof-trailer.mp4      — trailer blok sorotan The Soul of Founder, 1,1 MB
assets/video/kahf-imx_v1.mp4       — Tanya Kahf Bro (IMX), 5,0 MB
assets/video/kahf-imx_v2.mp4       — Tanya Kahf Bro (IMX), 3,6 MB
assets/video/kahf/*.mp4            — 26 video bukti Paragon (file asli Drive, 540x960)
assets/img/kahf/*.webp             — poster video, foto aktivasi, feed IG + 2 frame seri IG
assets/img/briefs/*.webp           — slide terpilih tiap brief, dirender dari PDF asli
assets/img/xp/*.webp               — 7 gambar kartu Track Record, 1800 px
```

**Seluruh folder harus ikut.** Deploy: `vercel --prod` dari dalam folder ini
(pilih *Link to existing project*), atau seret folder ke app.netlify.com/drop.

## Perubahan v37 — CV terbaru (15 Des 2026)

- Teks 4 sorotan Paragon = 4 bullet CV terbaru persis (75 video, 10+ brief, 6 aktivasi, Instagram).
- CV jadi file PDF sungguhan di assets/cv/ (bukan lagi tertanam di index.html): View CV membuka PDF, Download CV mengunduhnya.
  Link langsung: dhika-portfolio-website.vercel.app/assets/cv/CV_Andhika_Putradhitya.pdf

## Perubahan v36

- Angka di semua sorotan Paragon ikut menghitung BYON Grand Prix (latest drop):
  01 = 75 video (grup baru "BYON Grand Prix" 4 video) · 02 = 10+ brief · 03 = 6 aktivasi. Summary ikut 75 / 10+.
- "Kahf x BYON" → "BYON GP Fighters Photoshoot" (grup foto) dan "BYON GP Fighters" (brief & teks). Grup video booth = "BYON GP · Kahf Booth".
- Foto face wash feature diberi nama Aditya Armadani; semua foto fighters diberi label "ft.".
- Video gagal dimuat: cover grayscale besar (±680 px) + ikon video-off + "Video unavailable", jelas bahwa yang tampil hanya cover.
- Tombol "Open original" di kanan atas penampil dihapus.

## Perubahan v35

- Products di blok tale of the tape memakai nama produk lengkap.
- Caption Latest drop divariasikan (tidak lagi semuanya "shot and edited on the spot").
- Label kecil "ft. nama KOL" di sudut kiri bawah video yang menampilkan talent: Andreas, Indra Priawan, King Haris, KKCal, Andrew (Michael Klakson).
- Pesan video gagal dimuat diperjelas (file video tidak ada di salinan situs ini).

## Perubahan v34

- Font body copy & sub-headline seluruh situs = **Kahf Sans** (Regular + Bold, woff2 17 KB total). Judul besar tetap Bricolage Grotesque.
- Penanda baru jadi tag datar yang tenang: [● NEW] LATEST DROP | DEC 2026 — tidak berputar, tidak melingkar. Versi mini di chip.
- Latar Latest drop gelap tapi tembus (situs di belakang samar terlihat, di-blur).
- Blok konteks "tale of the tape" ala kartu tarung (Venue, The drop, Products, Featuring) dengan garis sudut merah/biru.
  Diatur dari data (`tape`, `theme`), jadi latest drop berikutnya bisa membawa blok & tema sendiri.

## Perubahan v33

- Latest drop dirapikan: kolom teks kiri, panggung kartu tengah (kartu dijepit agar tak keluar kolomnya), ronde & tombol kanan. Tidak ada teks/gambar/dekorasi yang menumpuk.
- Nama produk masuk ke body copy penjelasan, bukan blok sendiri.
- Penanda baru = komponen **Fresh seal** (`freshSeal()`): segel bulat berputar "LATEST DROP" + NEW. Pakai ulang dengan `new: true` pada grup/media.
- Gerak diam (sway) hanya di Latest drop; sorotan di bawahnya diam, hanya "napas" saat hover.
- Tahan & geser: semua kartu ikut kursor; lepas = terkunci ke kartu terdekat (geser kiri = kartu kanan maju).
- Kartu depan autoplay tanpa syarat (juga saat mode hemat animasi); suara on/off di pojok.
- Geometri panggung tetap → tidak ada lagi kartu membesar lalu mengecil saat pindah dari Latest drop.
- On-ground interviews: King Haris deo, King Haris × KKCal, GAW dihapus dari tampilan. Grup "BYON GP Photoshoot".
- Video gagal dimuat → cover + tombol "Watch the original".

## Perubahan v32 — Latest drop versi "fight night"

- Kartu depan dibuat setinggi panggung (±640 px di laptop 1440×900), panggung naik ke pita judul.
- Judul kartu bukan nama file lagi: Inside the Kahf Booth · Fresh Face, Fight Night · Stay Dry Ringside · Andrew's Booth Skit · The Crowd Take Brief.
  Subjudul: Face Wash Skin Energizing and Brightening, Antiperspirant Deodorant Extra Dry.
- Kartu depan autoplay; tombol suara on/off di pojok kartu. Tahan klik kiri + geser = swipe manual. Hover = membesar-mengecil pelan.
- Penanda "NEW CHALLENGER!" (stempel gaya game tarung) + penghitung "Round 01/05" + tali ring tipis sebagai aksen.
- Susunan kartu tidak simetris (tinggi & kemiringan beda tiap posisi).
- Mode gelap: badge, chip aktif, tombol panah, label kategori sekarang kontras.

## Perubahan v31 — Latest drop: BYON Grand Prix 2026

- Buka kartu ParagonCorp → layar pertama **Latest drop** (tanpa kotak putih, latar gelap): kartu melayang sesuai rasio aslinya.
  Tengah = KAHF BOOTH @ BYON GP, kiri = FW biru, kanan = DEO hitam; lalu Andrew (Michael Klakson) dan brief.
  Hover = goyang kecil · klik kartu samping/ruang kosong/tombol Shuffle = kartu dikocok · klik kartu depan = putar di penampil.
- Scroll ke bawah = 4 sorotan lama (01–04), layout dipisah: panel teks kiri, bukti melayang di kanan.
- On-ground interviews (26 = 12 + 14 BYON Q&A, digabung): KOL/figur dulu (Andreas, Andrew, Indra Priawan, King Haris, KKCal), baru pengunjung.
- Brief BYON GP (slide 1, 2, 8, 12, 18) di grup Campaign briefs; grup baru "BYON GP 2026" di halaman aktivasi.
- Cover kartu ParagonCorp = kolase Kahf baru.

## Perubahan v30 — semua brief dari PDF asli

- Sumber brief = folder PDF Andhika (Drive 188lrg2C…). Halaman dirender langsung dari PDF, jadi teks/layout 1:1. Tombol "Open original" membuka PDF-nya.
- Slide: Super Brand Day 1, 2, 6, 7, 10 · Bigbet Creator 1, 2, 6, 11 · Kahf x BYON 1, 2, 5, 12 · Sunscreen EP 1, 2, 6 · lainnya cover + slide 2.
- Halaman 04: Sunscreen tampil sebagai 3 set carousel utuh (2 + 3 + 2 slide) + deck. Bigbet: hanya seri "Kalo … bisa ngomong" + deck (post Alfamidi dihapus).
- Layout fit: karya diberi porsi lebih besar dari deck, tinggi baris seimbang. Di HP: satu kartu per baris, digulir di dalam kotak.
- Deck Bigbet feeds concept (slide 1, 2, 6) memakai ekspor PDF dari Google sendiri (sebelumnya render PPTX yang gepeng). Banjir dari PDF aslinya.

## Perubahan v29 — CV terbaru (9 Des 2026)

| Halaman | Perubahan |
|---|---|
| 01 Video | Teks = bullet 1 CV baru. Urutan grup: On-ground interviews → Motion Series (Des) → 12.12 Banjir (Des) → Kahf x BYON → 11.11 LIVE → E-commerce (Okt) |
| 02 Brief | Teks = bullet 2. Tiap deck maks 2 slide (cover + slide 2). Layout **fit**: semua kartu terlihat tanpa digulir |
| 03 Aktivasi | Teks = bullet 3. Brightspot hanya video (deck dihapus dari halaman ini). Indra Priawan +2 video (P1 rutinitas sensitive, P2 deodorant Invisible Care) |
| 04 Instagram | Teks = bullet 4. Bigbet: 1 frame seri 3 postingan + Alfamidi + deck (slide 1, 2, 6). Sunscreen Acne Calming: 1 frame 3 postingan + deck (slide 1, 2, 6). Layout fit, postingan tidak di-crop |

- Cover deck diambil dari render Google sendiri (teks/font tidak bergeser).
- Klik frame seri → postingan aslinya satu per satu di penampil.
- CV ter-embed = CV terbaru.

## Perubahan v28 — CV Desember 2026 + bukti dari Notion "Portfolio Tracker - Kahf (Paragon)"

Bagian ParagonCorp dibangun ulang mengikuti 4 poin CV baru; bukti diambil dari
folder Drive yang ditautkan di tracker Notion (file asli Andhika, bukan rip TikTok).

| Halaman | Poin CV | Bukti |
|---|---|---|
| 01 Short-form video production | 71 video (17/14/13/10/5/12) | 6 grup, chip memakai angka CV; 20 video contoh diputar di situs |
| 02 Campaign briefing & strategy | 9+ brief | 8 deck brief, tiap deck bisa dibaca semua halamannya di penampil |
| 03 On-ground activations | 5 aktivasi + Indra Priawan | IMX, Shake-Out Run, Kahf x BYON, GAW 2026, Brightspot 2026, Festive |
| 04 Multi-channel Instagram | Story 11.11/12.12, Bigbet, BAU | 4 feed Bigbet + deck, 6 feed Sunscreen + editorial plan |

- 23 video baru di `assets/video/kahf/` (540×960, H.264, total 46 MB).
- 124 halaman brief di `assets/img/briefs/` (PPTX dirender dengan font aslinya).
- Video TikTok hasil unduhan dari @kahfeveryday dihapus; semua klip kini file kerja Andhika.
- ASEAN Cup dihapus dari aktivasi (tidak ada di CV).
- Summary = CV; CV terbaru tertanam.

## Perubahan v27 — CV 19 November (revisi 2)

- CV terbaru tertanam (tepat 1 PDF).
- Paragon halaman 3: "…around the fighters’ brotherhood" (kata "and respect" dihapus, sesuai CV).
- Paragon halaman 4: judul "TikTok & Instagram", teks = CV (17 video promo
  e-commerce di TikTok; di Instagram: Story 11.11 untuk 6 kanal, feed concept
  Bigbet, BAU feed brief Sunscreen Acne Calming & Deodorant Antiperspirant
  Invisible Care; 6 campaign briefs). Galeri bukti kembali: key visual Bigbet,
  brief Sunscreen Acne Calming, dan brief konten Super Brand Day (Promo 48) —
  brief dipindah dari halaman 1 ke sini karena masuk kategori planning/konsep
  konten.
- Subjudul Paragon: "Kahf · TikTok & Instagram" (CV tidak lagi menyebut marketplaces).

## Perubahan v26

### Disamakan dengan CV 19 November 2026
- CV baru tertanam (tepat 1 PDF, CV lama tidak tersisa).
- Pendidikan: **Diploma IV (D4) in Media Production · GPA 3.83 / 4.00**. Kotak
  statistik GPA 3.85 → **3.83 (Final GPA)**; 3.85 tetap disebut sebagai prestasi
  IPK tertinggi semester 1–3, sama seperti di CV.
- Paragon halaman 1: teks = CV ("Wrote the Super Brand Day brief…"). Angka
  260K+/200K+/100K+ dihapus dari tile karena CV tidak lagi mengklaimnya. Brief
  Super Brand Day pindah ke halaman ini.
- Paragon halaman 2: "Contributed to 3 on-ground activations…".
- Paragon halaman 4: teks = CV (17 video promo e-commerce, Story 11.11 untuk 6
  kanal). Key visual Sunscreen dan Bigbet dihapus karena klaimnya dicabut dari
  CV; diganti tiga angka besar.
- MAP Active poin 1: "Planned content and designed assets for the social media
  workstream of 3 major campaigns… built around 5 sporting moments".
- JSON-LD: `url` = https://dhika-portfolio-website.vercel.app/ (alamat di CV).

### Video TikTok diputar langsung di situs
Player embed TikTok tidak dipakai lagi — di Chrome desktop ia menolak dengan
"Player authentication failed". Empat klip sekarang file sendiri
(`assets/video/kahf-tt1..4.mp4`, H.264 720p, total 12,9 MB) dan diputar di
penampil situs, di laptop maupun HP; tombol "Open original" tetap ke TikTok.

Dua klip (King Haris, KKCal) tayang sebagai iklan/promoted post, dan TikTok
tidak menyediakan file videonya di luar aplikasi. Untuk dua ini penampil
menampilkan kartu bersih (poster + "Watch on TikTok"), bukan layar error.
Kirim MP4 aslinya dan keduanya bisa diputar di situs juga.

Diuji: 0 request ke tiktok.com saat penampil dibuka, video `readyState 4`,
0 error JS di 1440px dan 390px.

## Perubahan v25

- **Pulau berjarak 12 px** ("air" selebar 12 px di antara keping), bentuk
  gabungannya tetap satu persegi utuh; jembatan titik-titik menyeberangi air.
- **Hover:** hanya pulau yang disentuh kursor (beserta labelnya) mengambang
  ringan dan bergoyang kecil, dengan bayangan; kembali saat kursor pergi.
  Di mode kurangi-gerak cuma terangkat 4 px tanpa goyang.
- **YOU'RE HERE** sekarang tepat di sebelah pin LV 4.
- Label "HTML · CSS · JavaScript · build" di footer dihapus; footer tinggal hak cipta.
- **Ukuran keempat pulau berbeda.** Tata letak jadi dua kolom (kiri LV1/LV4,
  kanan LV2/LV3) dengan garis pantai yang tingginya beda tiap kolom. Bobot:
  1 karya = 1, 1 peran = 2, 1 bukti (klip/foto) = 0,5; luas ∝ bobot^0,6.
  Hasil: 2023 (28) > 2026 (19) > 2025 (7) > 2024 (6).

## Perubahan v24

Roadmap jadi **puzzle pulau**: empat keping dengan garis pantai bergelombang
dan satu tab puzzle di tiap sambungan; digabung jadi satu persegi utuh. Luas
keping tetap mengikuti bobot tahun (karya + peran + bukti), tapi angkanya
tidak lagi ditampilkan. Tiap keping beda nada warna. Jalur antar-level jadi
"jembatan" titik-titik yang menyeberang di tab puzzle — semuanya sama persis:
panjang 56 px, 5 titik, satu penanda kuning di ujung. Di layar sempit keping
berubah jadi empat pita bertumpuk dengan aturan yang sama.

## Perubahan v23

1. **Halaman Paragon jadi satu kotak per sorotan, bukti diutamakan.** Teks di
   kolom kiri yang ramping, galeri di kanan dengan kartu setinggi panel
   (±490 px di desktop, sebelumnya ±170 px). Halaman sebelum/sesudah hanya
   mengintip tipis — efek drum 3D tetap ada.
2. **Tidak ada lagi yang menutupi wajah.** Tombol play besar di tengah diganti
   ikon kecil di sudut kanan-bawah; keterangan dan angka (260K+ dst.) pindah
   ke bawah gambar. Ukuran kartu dihitung dari ruang yang tersedia, gambar
   melebar dikecilkan sampai muat utuh — tidak ada yang dipotong paksa.
3. **ASEAN Cup:** tile Instagram sekarang memakai gambar slide 2 itu sendiri,
   tanpa tulisan "slide 2".
4. **Foto tidak pecah lagi.** Penyebabnya: tile memakai thumbnail 360 px yang
   ditanam di HTML lalu diperbesar 2–3×. Sekarang tiap tile memakai file
   resolusi penuh (foto 1600 px, cover TikTok 1280 px) yang diambil lebih
   dulu saat halaman menganggur. Kartu Track Record juga naik dari 900 px ke
   1800 px. Bonus: HTML turun dari 3,2 MB ke 2,3 MB.
5. **Roadmap jadi papan level ala game.** Baris 1 kiri→kanan, turun, baris 2
   kanan→kiri, disambung jalur titik-titik; mengisi lebar kolom. Lebar dan
   ukuran huruf tiap kotak = bobot tahun itu di portofolio (karya + peran +
   bukti), dihitung otomatis dari data:

   | Tahun | Isi | Bobot |
   |---|---|---|
   | 2023 | 22 karya · 3 peran | 25 |
   | 2024 | 6 karya | 6 |
   | 2025 | 5 karya · 1 peran | 6 |
   | 2026 | 1 karya · 3 peran · 24 bukti | 28 |

## Perubahan v22

### 1. ParagonCorp masuk Track Record — dengan pager 3D

Kartu pertama di Track Record sekarang ParagonCorp (Social Media Management
Intern, Kahf · Sep 2026 — Present), thumbnail kolase Kahf. Kartunya bertuliskan
"Explore 4 highlights".

Saat dibuka, panelnya tidak berisi daftar poin biasa tapi **empat halaman
bertumpuk vertikal** — satu halaman per poin CV:

| # | Halaman | Media |
|---|---|---|
| 01 | 11.11 LIVE push · Super Brand Day | 3 TikTok (260K+ / 200K+ / 100K+) + 1 foto |
| 02 | On-ground activations | 4 grup: IMX 2026 (2 video, 3 foto) · Shake-Out Run (2) · Kahf x BYON (4) · ASEAN Cup (IG + 2) |
| 03 | Kahf x BYON · Road to Grand Prix 2026 | 3 TikTok |
| 04 | Content pipeline | 3 key visual / brief |

Perilakunya:

- Halaman aktif di tengah; halaman sebelumnya mengintip di atas dan halaman
  berikutnya di bawah, **opacity rendah dan miring menjauh** (`rotateX` dengan
  `perspective`) — efek drum 3D.
- Tombol **panah bawah** berlabel "Next highlight · 2 / 4" + judul halaman
  berikutnya, chevron yang memantul, dan cincin berdenyut sampai pengguna
  pertama kali berpindah halaman. Ada juga tombol atas, rel titik di kanan,
  dan halaman yang mengintip bisa diklik langsung.
- Pindah halaman: halaman bawah **naik ke tengah sambil opacity-nya penuh**
  (0,82 detik).
- Juga bisa lewat keyboard (↓ ↑ PageDown PageUp), roda mouse, dan usap di
  layar sentuh. Roda/usap baru membalik halaman setelah isi halaman mentok;
  satu kibasan trackpad = satu halaman (diuji: sebelum perbaikan kunci
  inersia, satu kibasan melompati 3 halaman).
- Klik media → penampil di dalam panel: TikTok (player resmi), video lokal,
  foto ukuran penuh, embed Instagram, dengan tombol "Open original".
  Esc menutup penampil dulu, baru panelnya.

Peran lain tetap memakai panel teks biasa.

### 2. Disamakan dengan CV terbaru

- CV baru tertanam; CV lama tidak tersisa (tepat 1 PDF di berkas).
- Summary = summary CV, kata per kata.
- Hero: chip **Social Media Management** + "Content calendars, campaign briefs
  & talent-led content". Chip foto: Social Media · Media Production · Art Direction.
- `<title>`, meta description, og:description, keywords, dan JSON-LD
  (`jobTitle`, `worksFor: ParagonCorp`, `knowsAbout`).
- Pendidikan: + *Relevant coursework: Social Media, Advertising Content
  Production, Transmedia*.
- Technical skills = daftar di CV.
- Wording MAP Active (KOL pool Back to School/Agustus/September; urutan poin
  desain), OB Golf, dan Transvision disamakan dengan CV.
- "Seven roles since 2023", statistik "Teams & companies" 6 → 7.

### 3. Kedipan thumbnail dihilangkan

Penyebab: kartu menampilkan poster lama dulu, lalu menukarnya dengan
thumbnail Drive/YouTube begitu termuat. Sekarang thumbnail final itu yang
ditanam langsung saat build — **28 kartu Works, 6 kartu Track Record, 2 gambar
MedEdu**. Tidak ada penukaran di browser.

Diuji: **0 permintaan** ke googleusercontent / drive thumbnail / ytimg saat
halaman dibuka. Efek samping yang bagus: thumbnail tidak lagi bergantung pada
permission folder Drive.

### 4. Dibangun ulang di atas situs live

Situs live ternyata masih build v18/v19; v20 dan v21 belum pernah ter-deploy.
v22 dibangun ulang di atas berkas live dengan menerapkan ulang seluruh
perubahan v20 dan v21 (blok sorotan TSOF + trailer, angka 3.9M, perbaikan
urutan pause video, teks galat Inggris).

## Hasil uji

Chrome headless, 1440px dan 390px: **0 error JavaScript**, 35 karya,
7 kartu Track Record (semua gambar ter-embed), 0 overflow horizontal, pager
4 halaman berpindah benar lewat tombol, keyboard, dan roda mouse; penampil
TikTok/foto/video terbuka dan tertutup benar.
