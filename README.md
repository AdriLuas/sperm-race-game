# Sel Terakhir — Balapan Menuju Telur 3D

Game HTML5 original satu file (`index.html`), vertikal, ramah Android/mobile.
**3D first-person**: kamera di belakang sel kuning kecilmu, berenang di
terowongan raksasa berdinding daging yang berbelok, menuju telur bercahaya
di ujung. Proyeksi perspektif nyata di canvas — tanpa dependensi, tanpa build,
jalan offline.

## Cara main
- **Joystick virtual kiri** (atau seret jari/mouse) untuk berenang segala arah.
- **Tahan tombol BOOST** (atau Spasi) untuk ngebut — stamina terbatas, FOV melebar.
- Selmu kecil (diameter ~3% lebar terowongan), rutenya panjang dan lebar.
- Rintangan: **sel darah putih** lebih banyak, **36 rival**, **gerbang cincin**
  berurutan, **gelembung** yang mendorongmu, **puing sel mati** yang melukai,
  **lendir lengket** yang menguras stamina dan memperlambat.
- Kondisi jalur berganti-ganti: **arus melawan/mendorong/menyamping**
  (hug the wall untuk arus terlemah), **pusaran** yang memutar posisimu,
  **zona gelap**, **lorong menyempit**, dan **percabangan** pembatas tengah
  (pilih lubang kiri atau kanan).
- Kejar indikator **TOP 50 / TOP 10**, ikuti narator PIT per zona.
- Di akhir, **tahan BOOST + tap HAMMER** untuk menembus cangkang telur.
- Menang = layar **YOU EXIST!** + waktu + leaderboard + tombol main lagi.

Durasi satu run sekitar 90–150 detik. Suara WebAudio opsional (tombol 🔊).

## Jalankan
Buka `index.html` langsung di browser, atau host statis apa pun
(GitHub Pages, OpenGame, dll). Tanpa dependensi, tanpa build.
