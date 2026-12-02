# Puzzle SU — catatan untuk Claude (baca ini dulu, jangan baca seluruh index.html)

Repo khusus `kanademonday/puzzle_su` (terpisah dari landing_otomatis). Aplikasi 1 berkas: `index.html` di root repo (HTML+CSS+JS murni, tanpa library, tanpa API berbayar, jalan offline).
Tujuan: menyusun gambar SU (surat ukur) sebagai potongan puzzle per **peta analog**, untuk membayangkan
lokasi bidang yang sudah / belum landing di Bhumi ATR. Bahasa UI & jawaban: **Bahasa Indonesia**.

## Model data (IndexedDB `puzzleSU`, store: `peta`, `bidang`, `img`, `antrian`)
- peta: `{id, nama, dibuat, kel, bayangan}` (kel = kelurahan Kota Samarinda dari `WIL_SMD`, kecamatan lewat `kecDari()`; pilihan peta di atas dikelompokkan per kelurahan, `isiPetaList()` menyaring daftar peta di editor; saringan kelurahan di panel `S.filterKel` HANYA memilih; ubah kelurahan peta hanya lewat tombol ✏️ `#pKelUbah`; `petaDariNama` tidak menimpa kelurahan peta lama)
- bidang: `{id, petaId, no, status:'landing'|'belum', luas, nib, su, catatan, img, poly:[[x,y]..] (px gambar),
  c:[x,y] pusat poly (px), s: meter per px (= sqrt(luas/luas_px)), x,y: posisi pusat di dunia (meter), rot (radian),
  kunci, tetangga:[{no,x,y}] (px gambar), diubah}`
- img: `{id, data: dataURL JPEG}`
- antrian (SU yang menunggu digitasi): `{id, nama, petaNama, su, tahun, luas, no, sekitar:[], img, thumb, status, pesan, dibuat}`
- Nomor dibandingkan dengan `norm()` (huruf besar, tanpa spasi). Nomor tetangga sama tapi No. Hak beda (`hakBeda`) = bidang lain, tidak dicocokkan lewat nomor. Panel bidang terpilih: "Disebut sebagai tetangga oleh" + coretan tanda yang tak dipakai susun terakhir (`S.tataBuang`).

## Peta kode di index.html (cari judul bagian `/* ===== ... ===== */`)
- UTIL, GEOMETRI (`keDunia`, `keLokal`, `pusat`, `luasPoly`)
- PENYIMPANAN (IndexedDB, `ambilGambar`)
- DATA: `infoTetangga()` → `{ada, kosong, garis}`; `letakkanOtomatis()` → posisi awal bidang baru
- JALAN: mode editor `jalan` (poligon tepi jalan, bisa banyak; selesai = klik titik pertama / klik 2× / Enter → `selesaiJalan()` otomatis ditutup) → `b.jalan=[{pts}]` (px gambar, hanya bentuk, gambar SU tidak disimpan); geometri editor dipindah bersama lewat `snapGeom`/`pakaiGeom`/`ubahGeom`; di puzzle semua jalan digambar gabung (garis dulu lalu isi), susun otomatis ikut menyatukan titik jalan antar tetangga (`JL`), DXF/LISP layer `JALAN`
- KINERJA: `draw()` hanya menjadwalkan `gambar()` sekali per frame (requestAnimationFrame); `memo()` + `VER` (naik di simpanBidang & renderSide) untuk hasil berat; `potongan()` cache gambar terpotong sesuai batas & diperkecil (maks 900 px), gambar asli hanya saat sangat diperbesar; bidang di luar layar dilewati
- PUZZLE: Ctrl+klik = pilih banyak (`S.multi`, seret = geser bersama, Ctrl+C / tombol = `salinKeAcad`, Esc = batal); `gambar()` (gambar SU: `potongan()` + `tingkatPot()` ukuran bertingkat sesuai zoom, detail ≤2400 px LRU 24 – gambar besar diputar itu mahal), interaksi pointer (geser, putar via handle, snap titik sudut), `fit()`
- PANEL SAMPING: `renderSide()`
- EDITOR SU: mode batas / tetangga / geser, popup nomor tetangga, tombol Simpan (`#eSave`)
- SUSUN GLOBAL: `susunTata(tahap 1a MERAKIT ala puzzle: mulai dari bidang paling banyak hubungan, tempel satu-satu di posisi yang disetujui paling banyak tanda (timbal-balik `k.mut` bobot 1, sepihak 0,4) & tidak menumpuk (per rakitan `rakit[]`), tanda bertentangan k.w=0 (`r.buang` di toast); 1b kuadrat terkecil dgn tanda terpakai; daftar,bebas)` (tahap 2 kelompok tak terhubung `KOMP` digeser utuh sampai tak bertumpuk (`pindah[]` juga disimpan); tahap 3 penghalusan, penyatuan sudut ditolak bila menimbulkan tumpang-tindih; kendala dari semua nomor tetangga + dorong tumpang-tindih SAT `mtv` + satukan titik sudut terdekat antar tetangga `PAIR` (titik di tengah garis = pertemuan batas tetangga), putaran tetap, bidang terkunci = patokan), `susunSemua()`, `kembalikanPerkiraan(b)`, undo `S.undoTata`/`batalTata()`, opsi `S.opt.autoSusun`
- TANPA TETANGGA (prioritas terakhir): bidang tanpa hubungan tetangga (`iso`) tidak ikut solver; setelah selesai diletakkan berantai lewat `letakDekatNomor(b,lain)` – menempel ke bidang dengan nomor pendaftaran terdekat (`angkaNo`), coba semua pasangan sudut, tanpa tumpang-tindih, skor = panjang batas yang berimpit (`jarakSeg`, minimal 1 m), selisih nomor ≤ `BEDA_NO` (5), tidak boleh menimpa jalan; yang tidak dapat tempat diparkir berjajar di kanan peta (`r.parkir`). Juga dipakai `letakkanOtomatis` bila tak ada tetangga.
- EDITOR juga: sambung halaman (opsional, tombol 🧩 `sambungHal(k,pos)` → mode `smb`: halaman tempelan bisa diseret/panah, skala `sc` (+/−), potong tepi putih `trim` (otomatis `tepiPutih()`; tepi putih halaman ini ditutup tempelan lewat dx awal), tembus pandang, lalu ✅ Selesai (`smbSumber`, `smbLetak`, `smbAtur`, `selesaiSambung`, `batalSambung`), tombol 🗑️ Hapus sambungan `hapusSambungan()` (kembali ke entri `E.stack` terakhir bertanda `smb`), putar halaman `putarGambar(±1|2)` (batas & titik ikut diputar, halaman antrian ikut tersimpan), mode potong (`potong()`, undo via `E.stack`), popup nomor tetangga otomatis OK saat klik tempat lain, chip saran `E.saran`
- BANYAK SU: `masukkanBanyak()` → `prosesSatu()` (pdf.js, nama file `bacaNamaFile`, AI berantai Groq→Gemini→OpenRouter→Ollama `panggilAI`/`panggilProv`, penyedia penuh dicatat di `penuh{}` lalu pindah; kunci di localStorage `plotkw.ai` (sama dengan landing_otomatis), aktif/nonaktif di `puzzleSU.aiAktif`; `bacaUlang()` tombol ↻); `masukkanBanyak(files,pakaiAI)`: tanpa AI langsung siap; dengan AI → `jalankanAI()` antrian belakang `AIQ`, `aiPaksa()` menunggu kuota sampai selesai/dihentikan (`hentikanAI`), hasil mengisi editor bila SU itu sedang dibuka; saat kuota habis muncul `#aiBanner` (atas tengah, bisa dikecilkan jadi `#aiMini` kanan bawah atau ditutup, `AIQ.banner`) + panel dengan 2 waktu: perkiraan pulih (`pulihAI`, dari pesan AI) dan coba lagi (≤2 menit)
- DAFTAR SU: `bukaDaftar()`/`renderDaftar()` (semua bidang + antrian, pencarian), `cekNama()` hanya baca nama file → `#cekMasuk` memasukkan yang baru ke antrian; hapus bidang lama / kartu antrian yang SU-nya sama per baris atau sekaligus (`hapusBidang()`), lalu dicek ulang; kunci duplikat dari `petaSUada()`
- BAYANGAN: nomor tetangga tanpa SU jadi kotak bayangan (`peta.bayangan`, `posKosong()`, `ukuranBayangan()`), ikut disusun di `susunTata` tapi tidak mendorong bidang asli
- NO. HAK TETANGGA: tanda tetangga `{no, hak?, x, y}`; `tujuanTet(A,t)` cari lewat nomor persil (peta sama) lalu No. Hak (peta sama atau peta lain SEKELURAHAN, `kelBidang`); `hakLink`, kandidat landing lintas peta, kendala susun lewat hak (peta sama), chip 🔗 di panel; `labelTet()` = "no · Hhak"
- RAGU PETA: `b.raguPeta` hanya penanda (❓ di label, daftar, kartu, Daftar SU, CSV `ragu_peta`); ketik "ragu" di pencarian daftar bidang untuk menyaring
- LANDING OFFLINE: `b.offline` (belum landing di Bhumi tapi sudah diproses offline), biru muda `COL.off`, jadi sumber kandidat seperti sudah landing (bukan kandidat), layer `SU_LANDING_OFFLINE`; tidak bisa bersamaan dengan `tidakAda`
- TIDAK ADA DI SPREADSHEET: `b.tidakAda` (hanya untuk belum landing), warna coklat `COL.tdk` lewat `wB(b)`, garis putus-putus, bukan kandidat landing tapi tetap penyambung rantai, layer `SU_TIDAK_ADA_SPREADSHEET`
- BIDANG DOBEL: `cariDobel()` (nomor pendaftaran sama HANYA di peta analog yang sama, atau No. SU sama di peta mana pun), peringatan `#eDobel` di editor (`updDobel`), pop up `#dobDlg` dengan tab SU baru vs bidang lama (`bukaDobel`/`renderDobel`, edit bidang lama langsung), nomor sama di peta yang sama = tidak bisa disimpan
- DUPLIKAT SU: `kunciBidang()` (pemisah / \ - . spasi), `kunciSemuaBidang()` (No.SU + nama file + catatan), peringatan saat simpan `E.konfSU`
- MODE LANDING (tingkat 1 merah muda, 2 ungu, 3 biru tua = tingkat 3 dan seterusnya yang menyambung, `hubung()`): `kandidatLanding()` (jarak poligon ≤ `TOL_DEMPET` m atau saling tercatat sebagai tetangga di SU), tombol `#btnLanding`
- PANEL - KE AUTOCAD: KARTU INFO: `aturPanel(tutup)` (☰ / otomatis tutup bila lebar < 1100 px lewat `cekSempit`), `renderInfo()` kartu kiri atas saat panel tertutup + bidang terpilih; `ukurCanvas` menggeser `S.view.x` agar tampilan tidak bergeser
- NO. HAK: `b.hak` = `normHak()` 5 angka terakhir dengan nol depan; tombol salin `cpBtn` (No. SU tanpa tahun `suTanpaTahun`, No. Hak, NIB)
- UNDUH PAKET: `unduhPaket(jenis,daftar)` ZIP buatan sendiri (`buatZip`, `crc32`, tanpa kompresi): DXF (`teksDXF`) + CSV (`teksCSV`) + gambar/*.jpg + .jgw (`teksJGW`) + CARA_PAKAI.txt; jenis lengkap/gambar; per peta atau satu bidang
- KE AUTOCAD: `lispBidang()` (MULTI-BARIS ≤ ±200 karakter – baris raksasa gagal di command line; fungsi bantu psu:pl/psu:tx; MOVE+pause wajib baris terakhir; `unduhLisp()` = file .lsp untuk diseret ke AutoCAD; entmake LWPOLYLINE+TEXT, Y dibalik, lalu MOVE + pause dari titik tengah: bidang menempel di kursor sampai diklik), `salinGambar()`, `simpanGambar()` (JPG + world file .jgw untuk MAPIINSERT)
- EKSPOR/IMPOR: JSON cadangan (gabung berdasarkan nomor + `diubah` terbaru), DXF R12 (Y dibalik, meter lokal), CSV, PNG

## Aturan kerja
- Ubah dengan Edit kecil pada bagian yang relevan; jangan menulis ulang seluruh berkas.
- Setelah ubah: cek sintaks dengan `node --check` pada isi <script>.
- Commit & push langsung ke `main` tanpa bertanya.
