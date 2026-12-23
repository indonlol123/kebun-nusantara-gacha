# PRD: Kebun Nusantara Gacha

Game kebun idle 2,5D isometrik dengan mekanik Grow a Garden yang sama persis, semua unsurnya diganti unsur Indonesia, dan semua sistem perolehan memakai gacha.

## Keputusan visual: 2,5D isometrik, bukan 3D penuh

Game ini 2,5D. Artinya gambarnya 2D, tetapi terasa punya kedalaman seperti 3D. Tekniknya: kamera isometrik miring dari atas, sprite tanaman dan bangunan digambar dengan sisi dan bayangan sehingga terlihat bervolume, urutan gambar mengikuti posisi y agar yang di depan menutupi yang di belakang, lapisan latar gunung dan langit bergerak lebih lambat saat kamera digeser (parallax), bayangan lembut di bawah tiap tanaman, bangunan, petani, dan pet, serta skala sprite membesar saat tanaman tumbuh. Alasannya: satu berkas HTML5 ringan, lancar di HP kentang, 1.000 tanaman tetap mulus, aset digambar dengan kode canvas, dan mudah dibungkus APK Android, tetapi tampilannya jauh lebih hidup daripada 2D datar. Tampilan diorama kebun desa: petak kebun di tengah, joglo dan warung di sisi, gunung dan langit berubah mengikuti cuaca dan waktu, petani kecil berjalan di kebun, pet mengikuti. Semua sprite digambar orisinal dengan bentuk, warna, dan ikon tanaman, bukan aset curian dan bukan model 3D.

Target: web HTML5 satu berkas index.html, kontrol sentuh dan mouse, simpan otomatis lokal, kebun tetap tumbuh saat offline, tanpa login, tanpa iklan, tanpa koneksi eksternal. Semua teks bahasa Indonesia. Tidak ada em dash di teks game.

## 1. Tema dan latar

Pemain mewarisi kebun di desa kaki gunung di Jawa Timur. Di sekeliling kebun ada joglo, warung kopi, angkringan, kandang ternak, pohon beringin, dan sawah tetangga. Mata uangnya Koin Panen. Tujuan bebas: jadi juragan kebun terkaya, koleksi tanaman langka Nusantara, pet endemik, dan buah bermutasi bernilai miliaran.

NPC:
- Mbah Karso, penjaga Mesin Gacha Benih di warung benih.
- Bu Sari, pengepul hasil panen di lapak pasar, membeli semua buah.
- Pak Darto, bengkel alat tani, penjaga Mesin Gacha Gear.
- Mbak Rina, peternakan, penjaga Mesin Gacha Pet.
- Pak Lurah, papan quest harian dan hadiah login.

## 2. Aturan gacha semua

Tidak ada beli langsung untuk benih, gear, pet, dan lahan. Semua lewat gacha memakai Koin Panen dan Tiket Gacha.

- Rate tiap tingkat kelangkaan tampil terbuka di layar mesin sebelum menarik.
- Animasi tarik: kapsul kayu atau telur berguncang, cahaya sesuai kelangkaan, hasil muncul satu per satu, hasil langka ke atas dapat animasi khusus, bunyi gamelan singkat, dan banner nama hasil.
- Tarik 1x dan 10x. Tarik 10x dijamin minimal satu hasil Langka ke atas.
- Pity per mesin: dijamin hasil Mitos ke atas paling lambat tarikan ke-50, dan Dewa ke atas paling lambat tarikan ke-100. Penghitung pity tampil di mesin dan reset sesudah jaminan keluar.
- Duplikat tidak terbuang: benih dan gear menumpuk, pet duplikat digabung naik bintang.
- Tiket Gacha didapat dari quest harian Pak Lurah, login harian, menjual buah bermutasi langka, dan event cuaca.
- Riwayat 50 tarikan terakhir tiap mesin bisa dilihat.
- Tidak ada gacha uang asli. Semua mata uang dari bermain.

Tingkat kelangkaan bahasa Indonesia: Biasa, Tidak Biasa, Langka, Legendaris, Mitos, Dewa, Prisma, Transenden. Warna label: abu, hijau, biru, ungu, oranye, merah, pelangi prisma, emas transenden.

### Mesin 1: Gacha Benih Biasa, Mbah Karso
Harga 100 Koin Panen per tarik, 900 per 10 tarik. Tarikan pertama gratis dan dijamin benih Biasa siap tanam. Rate: Biasa 55 persen, Tidak Biasa 30 persen, Langka 10 persen, Legendaris 3,5 persen, Mitos 1,2 persen, Dewa 0,25 persen, Prisma 0,04 persen, Transenden 0,01 persen. Hasil Biasa minimal 3 biji per tarik.

### Mesin 2: Gacha Benih Premium, Mbah Karso
Harga 50.000 Koin Panen atau 1 Tiket Gacha per tarik. Rate: Langka 40 persen, Legendaris 30 persen, Mitos 20 persen, Dewa 7 persen, Prisma 2,5 persen, Transenden 0,5 persen.

### Mesin 3: Gacha Gear, Pak Darto
Harga 25.000 Koin Panen atau 1 Tiket Gacha per tarik. Isi semua gear bagian 9. Rate: alat biasa 60 persen, sprinkler bambu dan tembaga 25 persen, sprinkler perak dan alat khusus 10 persen, sprinkler emas dan alat akhir 4,5 persen, Sprinkler Keraton 0,5 persen.

### Mesin 4: Gacha Pet, Mbak Rina
Harga 100.000 Koin Panen atau 2 Tiket Gacha per tarik. Hasil telur menetas dengan animasi. Rate: Biasa 50 persen, Tidak Biasa 28 persen, Langka 14 persen, Legendaris 5,5 persen, Mitos 2 persen, Dewa 0,5 persen. Tiga pet sama digabung jadi bintang 2, kemampuan naik 50 persen, maks bintang 5.

### Mesin 5: Gacha Lahan, Pak Lurah
Harga mulai 500 Koin Panen, naik x3 tiap tahap. Hasil: buka 1 petak 50 persen, buka 2 petak 30 persen, buka satu baris penuh 15 persen, buka baris plus Tiket Gacha 5 persen. Lahan tidak pernah menyusut.

### Mesin 6: Gacha Cuaca, dukun hujan desa
Harga 1.000.000 Koin Panen atau 3 Tiket Gacha per tarik. Memanggil cuaca 3 menit: hujan 30 persen, angin kencang 15 persen, kabut Dieng 12 persen, lebah datang 12 persen, hujan tropis 10 persen, hujan abu Merapi 7 persen, puting beliung 5 persen, kemarau terik 4 persen, badai petir 3 persen, langit aurora selatan 1,5 persen, hujan bintang 0,5 persen.

## 3. Loop inti

1. Tarik Gacha Benih.
2. Pilih benih, ketuk petak tanah untuk menanam.
3. Tanaman tumbuh waktu nyata, tetap tumbuh offline, siram dan sprinkler mempercepat.
4. Panen buah matang masuk inventaris.
5. Jual ke Bu Sari, dapat Koin Panen sesuai nilai, buah bermutasi langka memberi Tiket Gacha.
6. Gacha lagi: benih premium, lahan, gear, pet, cuaca.
7. Kejar cuaca untuk mutasi, uang besar dari sini.

Mulai dengan 20 Koin Panen dan kebun 5x5 petak. Maks tanaman hidup 1.000, lahan maks 20x20 lewat Gacha Lahan. Tanaman bisa dicabut dengan cangkul, konfirmasi untuk Langka ke atas.

## 4. Tanaman Nusantara

Dua kategori: sekali panen hilang sesudah dipanen, dan panen berulang tanaman tetap hidup berbuah lagi. Panen berulang adalah tulang punggung ekonomi.

| Tanaman | Kelangkaan | Nilai dasar buah | Berat normal | Berulang | Tumbuh |
|---|---|---|---|---|---|
| Wortel | Biasa | 20 | 0,275 kg | Tidak | 30 dtk |
| Stroberi Lembang | Biasa | 15 | 0,3 kg | Ya | 1 mnt |
| Kangkung | Biasa | 18 | 0,2 kg | Ya | 1 mnt |
| Bayam | Biasa | 22 | 0,25 kg | Tidak | 45 dtk |
| Cabai Rawit | Tidak Biasa | 35 | 0,05 kg | Ya | 2 mnt |
| Tomat | Tidak Biasa | 30 | 0,5 kg | Ya | 3 mnt |
| Jagung | Tidak Biasa | 40 | 2 kg | Ya | 4 mnt |
| Singkong | Tidak Biasa | 60 | 1,5 kg | Tidak | 5 mnt |
| Ubi Jalar | Tidak Biasa | 80 | 0,8 kg | Tidak | 5 mnt |
| Semangka | Tidak Biasa | 3.000 | 7 kg | Tidak | 6 mnt |
| Labu Kuning | Langka | 3.700 | 7 kg | Tidak | 8 mnt |
| Apel Malang | Langka | 275 | 3 kg | Ya | 8 mnt |
| Bambu Petung | Langka | 3.615 | 3,5 kg | Ya | 10 mnt |
| Pisang Raja | Langka | 900 | 2 kg | Ya | 12 mnt |
| Pepaya California | Langka | 1.200 | 1,8 kg | Ya | 12 mnt |
| Kelapa | Mitos | 360 | 13,5 kg | Ya | 15 mnt |
| Salak Pondoh | Mitos | 2.400 | 0,4 kg | Ya | 18 mnt |
| Rambutan Binjai | Mitos | 3.069 | 0,6 kg | Ya | 20 mnt |
| Durian Musang King | Mitos | 4.287 | 11,5 kg | Ya | 25 mnt |
| Mangga Arumanis | Mitos | 5.866 | 14 kg | Ya | 30 mnt |
| Anggur Bali | Dewa | 7.085 | 2,85 kg | Ya | 45 mnt |
| Jamur Tiram Raksasa | Dewa | 151.000 | 25 kg | Tidak | 60 mnt |
| Kopi Arabika Gayo | Dewa | 7.220 | 4,7 kg | Ya | 60 mnt |
| Kakao | Dewa | 10.863 | 7,6 kg | Ya | 90 mnt |
| Manggis | Prisma | 18.767 | 9,5 kg | Ya | 2 jam |
| Cengkeh | Prisma | 76.825 | 11,4 kg | Ya | 2,5 jam |
| Pala Banda | Prisma | 43.320 | 8,5 kg | Ya | 3 jam |
| Vanili | Transenden | 70.000 | 12 kg | Ya | 4 jam |
| Anggrek Bulan | Transenden | 120.000 | 1 kg | Ya | 5 jam |
| Bunga Bangkai | Transenden | 250.000 | 30 kg | Tidak | 6 jam |

Tahap visual: benih, tunas, tumbuh, berbuah. Buah muncul satu per satu, maks buah per tanaman 6 sampai 15 tergantung jenis. Buah matang tidak membusuk. Ukuran buah acak kurva normal sekitar berat normal, peluang kecil buah raksasa x3 sampai x10, naik dengan sprinkler. Pertumbuhan offline dihitung dari selisih waktu, mutasi cuaca tidak didapat offline.

## 5. Rumus nilai jual

Harga satu buah = nilai dasar x faktor ukuran x pengali varian x pengali mutasi.

- Faktor ukuran: (berat buah / berat normal) pangkat 1,5, dibatasi wajar.
- Varian satu per buah: Normal x1, Perak x5 peluang 5 persen, Emas x20 peluang 1 persen, Pelangi x50 peluang 0,1 persen. Peluang naik oleh sprinkler tinggi dan pet.
- Mutasi menumpuk ADITIF: pengali mutasi = 1 + jumlah (pengali tiap mutasi dikurangi 1). Kesamber Petir x100 plus Beku x10 menjadi x109, bukan x1.000.
- Varian mengalikan total sesudah mutasi dijumlahkan.
- Kurva akhir melembutkan harga di atas 10 juta agar ekonomi tidak runtuh. Harga pasti tampil di inventaris sebelum jual.

## 6. Mutasi Nusantara

Mutasi menempel pada buah yang sudah terbentuk saat event terjadi. Tidak pernah menurunkan nilai. Mutasi sama tidak menumpuk dua kali.

| Mutasi | Pengali | Sumber |
|---|---|---|
| Basah | x2 | Hujan |
| Tertimpa Angin | x2 | Angin kencang |
| Dingin Kabut | x2 | Kabut Dieng, pet Beruang Madu |
| Bulan Purnama | x2 | Malam, Tiang Bulan |
| Gula Aren | x2 | Sprinkler Gula Aren |
| Diserbuki Lebah | x3 | Lebah datang, pet lebah |
| Berabu Merapi | x3 | Hujan abu |
| Gerhana Bulan | x4 | Gerhana, 33 persen tiap malam |
| Terbakar | x4 | Kemarau terik, pet Burung Api |
| Basah Kuyup | x5 | Hujan tropis, menggantikan Basah |
| Puting Beliung | x5 | Tornado desa |
| Dilapis Madu | x5 | Sprinkler Madu |
| Tanah Liat | x5 | Gabungan Basah atau Basah Kuyup plus Berabu Merapi |
| Embun Beku | x10 | Gabungan Basah atau Basah Kuyup plus Dingin Kabut |
| Matang Oven | x10 | Gabungan Terbakar plus Basah |
| Getah Damar | x10 | Pet dinosaurus lokal, event |
| Kering Kemarau | x85 | Heatwave kemarau panjang |
| Langit Selatan | x90 | Aurora selatan |
| Kesamber Petir | x100 | Petir menyambar, Penangkal Petir mengarahkan |
| Bintang Jatuh | x120 | Meteor kena buah, Pemanggil Bintang menarik |
| Lubang Hitam | x135 | Event langit langka |
| Fajar Menyingsing | x150 | Event matahari terbit |
| Kosmik | x240 | Gabungan Bintang Jatuh plus Langit Selatan |
| Astral | x365 | Gabungan Kosmik plus Galaksi, tertinggi |

Visual tiap mutasi: partikel dan warna sendiri, nama mutasi tampil di label, contoh Kesamber Petir Pelangi Durian Musang King.

## 7. Cuaca dan event desa

- Siang malam berganti tiap 10 menit. Malam peluang Bulan Purnama pada buah acak.
- Gerhana Bulan peluang 33 persen tiap malam.
- Cuaca acak berganti tiap beberapa menit dengan banner dan ikon cuaca berikutnya: cerah, hujan, hujan tropis, badai petir, kabut Dieng, angin kencang, puting beliung, hujan abu Merapi, kemarau terik, aurora selatan, hujan bintang, lebah datang.
- Selama cuaca, tiap beberapa detik buah acak kena mutasi cuaca itu, hujan memberi Basah sekitar 50 persen per buah selama event.
- Petir menyambar titik acak, buah sekitar kena Kesamber Petir. Penangkal Petir menarik sambaran.
- Meteor jatuh titik acak, buah kena Bintang Jatuh.
- Event hanya saat online. Banner besar, suara khas, hitung mundur jelas. Cuaca juga bisa dipanggil Gacha Cuaca.

## 8. Lapak dan NPC

Peta satu layar diorama 2,5D isometrik: kebun di tengah, warung benih dan lapak Bu Sari di kiri, bengkel Pak Darto dan peternakan Mbak Rina di kanan, joglo Pak Lurah di belakang.

- Bu Sari membeli satu buah, semua buah, atau pilihan. Harga per buah tampil sebelum jual. Buah favorit berbintang tidak ikut jual semua. Bu Sari juga membeli pet dan gear bekas harga rendah.
- Quest harian Pak Lurah: 3 quest, hadiah Koin Panen dan Tiket Gacha, reset tengah malam.
- Login harian bertingkat 7 hari: Tiket Gacha dan benih premium.
- Papan juragan lokal: kekayaan tertinggi dan buah termahal pernah dijual.

## 9. Gear alat tani

| Gear | Efek |
|---|---|
| Gayung Air | Mempercepat satu tanaman |
| Sprinkler Bambu | Area kecil, tumbuh cepat, buah lebih besar |
| Sprinkler Tembaga | Area sedang, peluang mutasi naik |
| Sprinkler Perak | Area besar, peluang Emas dan Pelangi naik |
| Sprinkler Emas | Area sangat besar, semua efek naik besar |
| Sprinkler Keraton | Capstone akhir, semua efek maksimum |
| Sprinkler Madu | Memberi Dilapis Madu di area |
| Sprinkler Gula Aren | Memberi Gula Aren di area |
| Penangkal Petir | Menarik petir, buah sekitar Kesamber Petir, 3 kali pakai |
| Tiang Bulan | Bulan Purnama pada buah acak saat malam |
| Pemanggil Bintang | Menarik meteor, peluang Bintang Jatuh |
| Semprotan Mutasi | Satu buah langsung dapat mutasi pilihan semprotan |
| Cetok Pindah | Pindah tanaman ke petak lain |
| Kunci Warung | Teleport ke lapak |
| Pita Favorit | Tandai buah agar tidak ikut jual semua |
| Sabun Cuci Buah | Hapus semua mutasi satu buah |
| Keranjang Panen | Panen semua buah matang satu tanaman sekali ketuk |

Sprinkler dipasang di petak, aktif berdurasi 5 sampai 30 menit, area melingkar, beda tingkat bisa ditumpuk efeknya pada tanaman sama. Ini strategi pemain akhir.

## 10. Pet hewan Indonesia

- Awal 3 slot aktif, maks 8 slot dari hadiah pity dan quest. Kapasitas inventaris 60.
- Pet mengikuti petani, punya umur, berat, dan lapar. Diberi makan buah inventaris. Kemampuan menguat dengan umur, berat, dan bintang gabungan.
- Contoh pet dan kemampuan berkala:
  - Ayam Kampung: mematuk benih acak.
  - Bebek: menyiram tanaman acak, peluang Basah.
  - Kucing Kampung: tidur dekat tanaman, mempercepat area.
  - Anjing Kintamani: menggali Koin Panen dan gear.
  - Kambing Etawa: aura peluang varian Perak naik.
  - Sapi Madura: aura peluang Emas naik.
  - Kerbau: aura peluang Pelangi naik.
  - Lebah Madu dan Ratu Lebah: peluang Diserbuki Lebah, ratu menyegarkan mutasi.
  - Capung: mengubah satu buah jadi Emas berkala.
  - Kupu-kupu Raja: mengubah buah bermutasi banyak jadi Pelangi.
  - Jalak Bali: peluang mutasi langka berkala.
  - Beruang Madu: peluang Dingin Kabut atau Embun Beku.
  - Orangutan: memanen buah matang otomatis berkala.
  - Komodo: peluang Terbakar dan Matang Oven.
  - Harimau Sumatra: kemampuan akhir bernilai besar.
  - Badak Jawa: kemampuan akhir sangat langka.
  - Garuda: pet Transenden, aura semua peluang naik.
- Pet bisa dijual ke Bu Sari, nilai naik dengan umur, bintang, kelangkaan.
- Mesin mutasi pet akhir: pet umur 50 ke atas dimutasi biaya sangat besar, proses 1 jam, sifat tambahan.

## 11. Antarmuka

- Hotbar bawah: benih, gear, buah, pet terpilih.
- Panel inventaris tab Benih, Buah, Gear, Pet. Buah tampil nama lengkap mutasi dan varian, berat, harga pasti, urut harga tertinggi.
- Label buah matang: nama dan ikon mutasi, bintang untuk favorit.
- HUD atas: Koin Panen, Tiket Gacha, cuaca sekarang dan berikutnya, jumlah tanaman.
- Layar gacha: mesin besar, rate terbuka, pity, tombol tarik 1x dan 10x, riwayat.
- Banner cuaca besar tidak menghalangi lama.
- Angka format Indonesia: 1.000, 25rb, 1,5jt, 2,3M, 4T untuk ringkas.

## 12. Progres dan balancing

- 10 menit pertama: tarikan gratis, wortel dan stroberi, target 500 Koin Panen.
- Jam pertama: cabai, tomat, jagung, bambu, sprinkler pertama, target 50 ribu.
- Hari pertama: tanaman Mitos, pet pertama, target 1 juta.
- Akhir: Dewa dan Prisma, Sprinkler Emas, berburu Kesamber Petir dan Bintang Jatuh, target miliaran.
- Kelangkaan dibatasi peluang gacha dan pity. Tidak ada paywall.

## 13. Teknis

- Satu berkas index.html, canvas 2,5D isometrik: sprite bervolume dengan bayangan, urutan gambar per posisi y, parallax lapisan latar, tanpa pustaka eksternal wajib.
- Simpan localStorage tiap perubahan penting dan tiap 10 detik: Koin Panen, Tiket Gacha, petak, tanaman, buah mutasi varian, inventaris, pet, pity tiap mesin, cuaca, quest.
- Pertumbuhan offline dari timestamp, mutasi offline tidak terjadi.
- Suara: gamelan singkat untuk gacha langka, panen, jual, petir, hujan. Bisa dimatikan.
- Performa 1.000 tanaman lancar, batasi partikel.
- Responsif HP dan desktop, tombol besar.

## 14. Kriteria selesai

1. Visual 2,5D isometrik diorama desa Indonesia, sprite bervolume berbayangan dengan parallax, bukan 3D penuh.
2. Semua unsur Indonesia: tanaman, pet, NPC, mata uang, cuaca, mutasi, gear, latar.
3. Loop penuh: gacha benih, tanam, tumbuh, panen, jual, gacha lagi.
4. Enam mesin gacha bekerja, rate terbuka, 1x dan 10x, jaminan Langka di 10x, pity 50 dan 100.
5. Tanaman sekali panen dan berulang benar.
6. Rumus nilai persis bagian 5, mutasi aditif, varian mengalikan.
7. Cuaca berganti, mutasi menempel buah terbentuk, gabungan Embun Beku dan Tanah Liat bekerja.
8. Sprinkler area dan tumpuk efek, gear lain berfungsi.
9. Pet menetas dari gacha, 3 slot, kemampuan berkala, umur lapar bintang bekerja.
10. Simpan muat otomatis, offline benar.
11. Bahasa Indonesia penuh, tanpa em dash.

## 15. Mode pengembang untuk cek gameplay

Game wajib punya panel Mode Pengembang tersembunyi agar pemilik bisa menguji semua gameplay tanpa grind. Panel ini bukan cheat untuk pemain biasa dan tidak tampil di permainan normal.

Cara membuka, dua jalur:
- Ketuk logo game 7 kali berturut-turut di layar utama, lalu masukkan kode pengembang yang diatur di kode sumber.
- Atau buka game dengan parameter alamat ?dev=1 untuk versi web.

Panel tampil sebagai laci geser dari kanan, bisa ditutup, permainan tetap berjalan di belakangnya. Semua tombol bahasa Indonesia. Setiap aksi dev dicatat di log kecil di panel agar jelas apa yang diubah.

Isi panel:

### Sumber daya
- Tambah Koin Panen: +1.000, +1 juta, +1 miliar, dan isi angka bebas.
- Tambah Tiket Gacha: +10, +100, angka bebas.
- Koin dan tiket tidak terbatas, saklar nyala mati.

### Gacha
- Tarik gratis tanpa biaya, saklar.
- Paksa hasil tarikan berikutnya: pilih tingkat kelangkaan atau item persisnya, untuk semua enam mesin.
- Atur pity tiap mesin ke angka bebas, reset pity.
- Tarik massal uji: 100 dan 1.000 tarikan sekaligus, tampil ringkasan distribusi hasil untuk cek rate sesuai tabel.
- Matikan animasi gacha untuk uji cepat.

### Tanaman dan kebun
- Beri semua benih, beri benih pilihan jumlah bebas.
- Tanam otomatis seluruh kebun dengan tanaman pilihan.
- Percepat pertumbuhan: x10, x100, dan matangkan semua tanaman sekarang.
- Munculkan buah raksasa, paksa varian Perak, Emas, Pelangi pada buah pilihan atau semua buah.
- Beri mutasi pilihan ke satu buah atau semua buah, hapus semua mutasi.
- Buka semua lahan 20x20, kosongkan kebun.

### Cuaca dan waktu
- Panggil cuaca pilihan sekarang, termasuk badai petir dan hujan bintang, atur durasi.
- Hentikan cuaca, kunci cuaca agar tidak berganti.
- Lompat waktu: +1 jam, +1 hari, untuk uji offline dan quest harian.
- Atur siang malam manual.

### Gear dan pet
- Beri semua gear, beri gear pilihan.
- Pasang sprinkler pilihan tanpa durasi habis.
- Beri pet pilihan, beri semua pet, atur umur, berat, bintang, dan lapar pet.
- Picu kemampuan pet sekarang tanpa menunggu jadwal.

### Ekonomi dan progres
- Selesaikan quest harian sekarang, reset quest dan login harian.
- Tampilkan statistik uji: total tarikan per mesin, distribusi kelangkaan, total panen, total penjualan, buah termahal, Koin Panen per menit.
- Ekspor dan impor data simpan sebagai teks, untuk memindah progres dan menguji keadaan tertentu.
- Reset total permainan dengan konfirmasi dua kali.

### Aturan mode pengembang
- Keadaan dev tidak mengotori simpan normal: ada saklar Simpan Terpisah, bila nyala semua perubahan dev masuk slot simpan uji dan progres asli aman. Bila mati, perubahan dev menimpa simpan asli dan panel memberi peringatan jelas sebelum aksi pertama.
- Panel tidak bisa dibuka dari tombol biasa, tidak ada petunjuk di antarmuka pemain.
- Semua fungsi dev bekerja offline sama seperti game utama.
- Kriteria uji: dari panel ini pemilik bisa mencapai tanaman Transenden, mutasi Astral, Sprinkler Keraton, dan pet Garuda dalam waktu kurang dari lima menit untuk memeriksa tampilannya.

## 16. Di luar cakupan versi pertama

Multiplayer, kunjung kebun pemain lain, trading, event musiman penuh seperti Ramadan dan panen raya, kosmetik berbayar. Struktur data disiapkan untuk ditambah nanti.
