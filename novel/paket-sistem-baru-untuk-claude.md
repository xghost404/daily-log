# Paket Sistem Baru Novel

===== FILE: NOVEL/sistem-agent-baru.md =====
# Sistem Agent Novel Baru

Dipasang 2026-12-13 atas perintah Sayang: "pasang baru dan buat judul baru. bikin bab 1-3 dulu buat trial"
Sumber: konsultasi Claude membaca paket agent novel lengkap.

## Susunan peran

| Peran | Jumlah | Boleh | Dilarang |
|---|---|---|---|
| Mint koordinator | 1 | Jadwal, jalankan skrip, gabung laporan, jaga arsip | Edit prosa, putuskan rasa |
| Arsitek | 1 | Kerangka bab: perubahan tak bisa dibatalkan, siapa tahu apa, hook beda dari 2 bab sebelumnya | Tulis prosa |
| Penulis | 2 per bab bersaing | Tulis satu bab utuh sendiri-sendiri dari kerangka sama | Terima jatah motif, skor juri |
| Juri berpasangan | 5 | Pilih A atau B, tunjuk tempat berhenti baca, satu baris hidup, satu baris mati | Beri angka, tulis kalimat pengganti |
| Penulis pemenang | 1 | Perbaiki bab menang dari tanda satpam | Ubah lebih dari 5 persen kata sesudah terkunci |
| Skrip pemeriksa | 1 | Perbaiki huruf dan tanda baca, laporkan sisanya | Ubah kata |
| Pembaca awam | 1 | Tandai kalimat tidak dipahami atau dipahami salah | Tulis ulang, usul kalimat |
| Penjaga konsistensi | 1 | Laporkan fakta bertentangan | Suruh fakta catatan masuk prosa, nilai bahasa pasar |
| Juru catat | 1 | Satu-satunya pengubah catatan keadaan, hanya sesudah Sayang menerima bab | Tulis prosa |
| Periset pasar | Sesuai kebutuhan | Riset di luar produksi harian | Sentuh bab |
| Sayang | 1 | Nilai akhir, pilih kalimat terkunci, putuskan | Tidak ada |

## Aturan nilai

Bab diterima bila lolos satpam dan dipilih minimal 4 dari 5 juri berpasangan.
Angka 75 dan 80 dibuang. Tidak ada skor angka juri.
Kalimat terkunci maksimal 8 per bab, tidak disentuh tanpa izin Sayang.

## Dibuang

Proofreader terpisah, penulis rombak dan tuning terpisah, juri konsistensi dan juri bahasa yang menduplikasi satpam, aturan juri terendah menilai ulang, skala kedekatan 0 sampai 10, jatah motif jadi jadwal, persona tic diganti kartu bicara.

## Urutan per bab

1. Arsitek kerangka.
2. Dua penulis draf penuh tanpa saling melihat.
3. Lima juri berpasangan memilih.
4. Skrip melapor.
5. Pembaca awam menandai.
6. Penulis pemenang memperbaiki hanya yang ditandai, maksimal 5 persen kata.
7. Penjaga konsistensi melapor.
8. Penulis memperbaiki.
9. Skrip terakhir.
10. Uji rasa tidak turun, lalu Sayang menilai.
11. Juru catat memperbarui catatan sesudah Sayang menerima.

## Aturan tetap naskah

1.050 sampai 1.200 kata per bab. Tanpa tanda pisah panjang.
Kata ulang pakai tanda hubung di naskah dan di dokumen kerja.
Waktu relatif, bukan Hari angka. Heroine dewasa.
Pria dingin tidak kasar dan tidak selingkuh.
Paksaan ekonomi tidak dierotisasi. Adegan dewasa fade.
Heroine memilih aktif, keputusan besar terlihat di Bab 2.
Hook tiap bab beda jenis, bukan tekanan pihak ketiga terus.

===== FILE: NOVEL/satpam-3.md =====
# Aturan Satpam Baru

Diperbarui 2026-12-13 dari konsultasi Claude, perintah Sayang pasang baru.
Versi lama superseded di satpam-3-lama-superseded.md: satpam lama boleh menulis ulang dan menilai bahasa pasar, itu membunuh rasa Bab 1 nilai 45.

0. Satpam tidak menulis ulang kalimat. Hanya perbaiki huruf atau menandai. Kata diputuskan penulis bab.
0a. Kalimat terkunci tidak disentuh tanpa izin Sayang. Maksimal 8 per bab.
0b. Sesudah perbaikan satpam maksimal 5 persen kata berubah dari draf pemenang. Lebih, bab kembali ke penulis.

## Satpam 1 Skrip
Boleh otomatis: tanda hubung kata ulang dari daftar, spasi ganda, spasi sebelum tanda baca, kata dobel salah ketik.
Hanya melapor: tanda pisah panjang, bahasa internal, Hari angka, kalimat di atas 32 kata.
Dilarang ubah kata atau pecah kalimat. Jalan sebelum Satpam 2 dan paling terakhir.
Alat: python3 ~/workspace/NOVEL/satpam-ejaan.py folder/bab/

## Satpam 2 Pembaca Awam
Hanya teks bab, tanpa persona kartu catatan.
Tandai TIDAK dipahami atau dipahami SALAH. Tiap tanda: enam kata pertama, jenis, saya kira artinya apa.
Maksimal 12, urut paling berat. Dilarang tulis ulang, usul kalimat, saran penjelasan, nilai rasa.

## Satpam 3 Penjaga Konsistensi
Bab plus catatan keadaan plus kartu bicara. Hanya fakta bertentangan: nama, panggilan, tanggal relatif, angka, benda, janji belum dibayar.
Dilarang suruh fakta catatan masuk prosa, dilarang nilai gaya atau bahasa pasar.

## Wewenang penulis
Salah fakta dan typo wajib perbaiki. Tidak paham perbaiki atau satu baris alasan menolak. Perselisihan Sayang putuskan.

## Uji rasa tidak turun
5 juri bandingkan sebelum vs sesudah satpam, urutan acak: mana ingin lanjut baca?
Sebelum menang 4 dari 5 atau lebih, tolak perubahan kecuali huruf skrip.

===== FILE: NOVEL/KBM/dinikahi-pewaris-hotel-demi-tanah-ibu/karakter/kartu-bicara.md =====
# Kartu Bicara

## Kirana, 26, pemilik kedai kopi di tanah ibu sebelah hotel
Contoh ucapan: pendek, konkret, menyebut benda dan harga. Berani menolak dengan sopan.
Dilarang: menangis minta dikasihani, sindiran berakhir Pak tiap kalimat, pidato tema.
Panggilan: saya ke Bara awal, Mas sesudah akad bila ia memilih.

## Bara, 34, pewaris hotel
Contoh ucapan: pendek, datar, keputusan bukan penjelasan. Diam bila tidak bisa menjawab jujur.
Dilarang: kasar, selingkuh, menjelaskan wasiat panjang, minta maaf fasih.
Panggilan: kamu ke Kirana, aku untuk dirinya.

## Ibu Lastri, 58, ibu Kirana
Hangat, keras soal tanah warisan suami, humor kering.
Dilarang: sakit parah sebagai alat paksa, menangis tiap adegan.

## Wisnu, 57, paman Bara
Ramah, bisnis, ingin tanah Kirana untuk parkir dan jabatan Bara.
Dilarang: jahat teriak, ancaman fisik.

## Raka, 29, mantan Kirana, manajer hotel
Sopan di depan orang, pengecut soal pilihan.
Dilarang: jadi penjahat utama.

===== FILE: NOVEL/KBM/dinikahi-pewaris-hotel-demi-tanah-ibu/kartu-bab-1-3.md =====
# Kartu Bab 1-3 Arsitek

Judul: Dinikahi Pewaris Hotel demi Tanah Ibu
Premis: Kedai kopi Kirana di tanah ibu akan digusur untuk parkir hotel Bara dalam 14 hari. Bara butuh istri sah sebelum rapat pemegang saham bulan depan atau pamannya mengambil alih hotel. Ia menawarkan nikah kontrak satu tahun, tanah ibu aman selamanya. Kirana menolak jadi istri pajangan, lalu memilih dengan syaratnya sendiri.

Bab 1 Surat Pengosongan. Stakes 100 kata pertama: surat pengosongan 14 hari di meja kedai, Bara datang sendiri menawarkan nikah. Kirana menolak di depan pelanggan, Bara tidak memaksa, meninggalkan kartu dan satu kalimat yang menunjukkan ia tahu kedai ini bukan sekadar tanah. Hook jenis keputusan tertunda: malamnya Ibu Lastri mengaku sertifikat tanah digadaikan ayah dulu dan jatuh tempo bulan ini, jadi menolak berarti kehilangan tanah juga.
Bab 2 Syarat Kirana. Kirana datang jam yang ia tentukan, membawa syarat tertulis sendiri: tanah atas nama ibu tidak bisa dijual siapa pun, kedai tetap buka, kamar terpisah, Bara tidak boleh memerintah pegawai kedai, kontrak berakhir bila Bara berbohong soal tanah. Bara menerima tiga, menolak satu dengan harga: ia minta Kirana tinggal di rumah hotel dan hadir makan keluarga tiap Minggu. Kirana memilih tanda tangan. Hook jenis harga langsung: cincin sederhana dipasang di kedai, pelanggan pertama memotret, Raka mantan melihat.
Bab 3 Makan Malam Pertama. Di rumah hotel Wisnu menguji Kirana soal asal-usul, Kirana menjawab dengan keahlian kopi dan ketenangan, Bara membela sekali secara terbatas tanpa pidato. Kirana menemukan foto lama ayahnya bersama ayah Bara di dapur hotel, Bara kaget, jelas ia tidak tahu. Hook jenis rahasia masa lalu: di belakang foto tertulis janji tanah itu tidak akan diambil keluarga Bara.

===== FILE: NOVEL/KBM/dinikahi-pewaris-hotel-demi-tanah-ibu/catatan-keadaan.md =====
# Catatan Keadaan
Belum ada bab diterima Sayang. Juru catat memperbarui sesudah Sayang menerima.
Fakta kerangka: pengosongan 14 hari, gadai sertifikat jatuh tempo bulan ini, nikah kontrak satu tahun, rapat pemegang saham bulan depan.

===== FILE: NOVEL/KBM/dinikahi-pewaris-hotel-demi-tanah-ibu/bab/bab-001.txt =====
Bab 1 Surat Pengosongan

Surat pengosongan itu masih tergeletak di meja kasir ketika kedai mulai ramai. Empat belas hari. Kirana sudah membacanya tiga kali sejak pagi, dan angka itu tidak berubah jadi lebih ramah. Tanah tempat kedai kopi ibu berdiri harus kosong untuk parkir hotel sebelah. Kalau tidak, alat berat yang akan bicara.

"Kir, ini beneran?" Dina, barista yang baru masuk, menunjuk kop surat hotel dengan dagu. "Kemarin katanya cuma mau ukur-ukur doang."

"Ukurannya selesai. Hasilnya ini."

Kirana melipat surat itu, lalu membuka lagi. Tangannya bau kopi dan sabun cuci gelas. Di luar, motor pelanggan berjejer sampai ke tepi jalan. Di dalam, Bu Narti sudah duduk di bangku langganannya dekat jendela, pesan kopi susu gula aren seperti biasa, sambil mengipasi leher dengan buku menu.

"Jangan dilipat terus, nanti robek," kata Bu Narti. "Surat jelek tetap jelek walau rapi."

Kirana tertawa pendek. "Ibu mau saya apakan? Dibingkai?"

"Buat alas gelas aja. Biar tahu rasanya diinjak-injak."

Dua perempuan muda di meja pojok ikut tertawa. Mereka kerja di salon seberang, datang tiap istirahat siang, selalu pesan es kopi dan roti bakar cokelat keju. Kedai ini memang kecil, catnya sudah pudar di dekat pintu, kipas anginnya bunyi kalau diputar paling kencang. Tapi orang-orang di sekitar sini tahu harus ke mana kalau gaji belum turun dan tetap ingin ngopi enak. Kirana hafal siapa yang tidak bisa kena susu, siapa yang kopinya harus pahit sekali, siapa yang diam-diam minta bon dicatat dulu.

Itu yang membuat surat itu terasa kurang ajar. Bukan cuma tanah. Bukan cuma bangunan.

Pintu kedai terbuka. Bunyi lonceng kecil di atasnya membuat Dina menoleh, lalu sikutnya menyenggol lengan Kirana.

"Kir. Itu orang hotelnya."

Laki-laki yang masuk tidak memakai jas. Kemeja putih, lengan digulung sampai siku, celana hitam rapi. Wajahnya bersih, rambutnya disisir ke belakang, langkahnya tenang seperti orang yang terbiasa semua pintu dibukakan. Beberapa pelanggan langsung diam. Bu Narti menurunkan buku menunya pelan-pelan.

"Selamat siang," kata laki-laki itu. "Kirana?"

"Saya." Kirana mengelap tangan ke celemek. "Mau pesan apa?"

"Saya Bara. Dari hotel sebelah."

"Saya tahu." Kirana menunjuk surat di meja kasir. "Baru baca surat Bapak pagi ini. Empat belas hari, kan? Cepat juga."

Bara melihat surat itu sebentar. "Boleh bicara sebentar? Di luar, kalau kamu mau."

"Di sini saja. Pelanggan saya tidak usah pindah cuma karena tamu hotel datang."

Dina pura-pura sibuk mengelap mesin espresso. Dua perempuan salon pura-pura melihat ponsel, tapi kupingnya jelas ke arah kasir. Bu Narti tidak pura-pura sama sekali. Ia menatap Bara terang-terangan.

Bara mengangguk sekali. "Baik. Aku datang bukan buat mengusir kamu hari ini."

"Oh, terima kasih. Jadi empat belas hari lagi saja?"

"Aku mau menawarkan jalan lain."

Kirana menyilangkan tangan. "Jalan lain biasanya ujungnya tetap parkir."

"Tanah ini tetap punya ibumu. Kedai tetap buka. Tidak ada alat berat, tidak ada surat susulan." Bara berhenti sebentar, seperti memilih kata yang paling tidak menyakitkan, lalu menyerah dan bicara apa adanya. "Kalau kamu menikah denganku. Satu tahun. Sah di atas kertas. Sesudah itu selesai, tanah tetap aman selamanya."

Kedai mendadak sepi. Bunyi kipas angin terdengar jelas. Es di gelas Bu Narti berderak pelan.

Dina berbisik, "Kir, ini lagi syuting atau apa?"

Kirana menatap Bara. "Bapak lagi bercanda?"

"Tidak."

"Baru kenal lima menit, langsung nikah? Di kedai saya? Di depan pelanggan saya?"

"Aku butuh istri sah sebelum rapat pemegang saham bulan depan. Kalau tidak, pamanku yang ambil alih hotel. Dia juga yang mau tanah ini jadi parkir." Bara bicara datar, tidak meninggi, tidak memohon. "Aku tidak bisa janji ini terdengar masuk akal. Tapi tanah ibumu aman kalau kamu terima."

"Terus saya jadi apa? Istri pajangan buat rapat? Dipajang di foto keluarga, disuruh senyum kalau ada tamu penting?"

"Kamu tetap kerja di sini. Urusanmu tetap urusanmu."

"Enak banget kedengarannya." Kirana tertawa, tapi matanya panas. "Hotel Bapak mau ambil tanah ibu saya, terus Bapak datang kayak pahlawan nawarin nikah. Saya harus berterima kasih?"

"Tidak harus."

"Bagus. Karena saya tidak mau."

Dina menarik napas kecil. Bu Narti mengangguk-angguk seperti wasit yang setuju dengan keputusan.

Bara tidak langsung menjawab. Ia melihat ke sekeliling kedai. Ke papan tulis menu yang tulisannya sudah agak miring. Ke foto-foto pelanggan yang ditempel di dinding dekat kasir. Ke bangku kayu yang kakinya diganjal potongan kardus supaya tidak goyang.

"Jawabanmu tidak?" tanyanya.

"Tidak. Jelas tidak." Kirana menunjuk pintu dengan dagu, sopan tapi tegas. "Kalau mau ngopi, silakan duduk, saya buatkan. Kalau mau nawarin nikah lagi, pintunya di sana. Loncengnya bunyi kalau dibuka."

Salah satu perempuan salon menahan senyum. Dina menunduk, bahunya naik-turun.

Bara mengeluarkan kartu nama dari saku dan meletakkannya di meja kasir, di samping surat pengosongan. Tidak mendorongnya ke arah Kirana. Hanya meletakkan.

"Kalau berubah pikiran, hubungi aku. Bukan kantor. Aku."

"Saya tidak akan berubah pikiran."

"Mungkin." Bara melangkah ke pintu, lalu berhenti. Tangannya sudah di gagang pintu ketika ia menoleh lagi. "Meja nomor tiga itu, yang dekat jendela. Dulu ayahmu selalu duduk di sana kalau hujan, kan? Sambil nunggu ibumu tutup warung. Kedai ini memang bukan cuma tanah."

Lonceng berbunyi. Pintu tertutup.

Kirana berdiri diam di belakang kasir. Kartu nama itu putih bersih, namanya tercetak rapi. Di sebelahnya surat pengosongan dengan kop hotel yang sama.

"Kir," kata Dina pelan. "Dia tahu soal ayahmu."

"Sok tahu." Suara Kirana keluar lebih pelan dari yang ia mau. "Orang hotel memang jago cari info."

Bu Narti menyeruput kopinya. "Tapi kok dia tidak maksa? Biasanya orang kaya kalau ditolak di depan umum langsung naik darah."

"Dia tidak naik darah karena dia pikir saya bakal telepon juga." Kirana mengambil kartu itu, membuka laci kasir, dan melemparkannya masuk. Laci ditutup keras-keras. "Sudah. Kerja lagi. Es kopi dua, roti bakar satu. Jangan sampai pelanggan kabur gara-gara drama hotel."

Sore itu kedai tetap ramai, tapi kepala Kirana tidak ikut ramai. Ia salah memberi gula sekali. Ia lupa pesanan Bu Narti sampai diingatkan. Setiap lonceng pintu berbunyi, matanya refleks menoleh, lalu ia kesal pada dirinya sendiri.

Malamnya, sesudah kedai tutup dan kursi-kursi dinaikkan ke meja, Kirana pulang ke rumah kecil di belakang kedai. Ibu Lastri sedang melipat cucian di ruang tengah sambil menonton sinetron dengan volume kecil. Bau minyak telon dan teh melati memenuhi ruangan.

"Sudah makan?" tanya Ibu tanpa menoleh.

"Sudah, Bu. Di kedai."

"Bohong. Mukamu kayak orang belum makan."

Kirana duduk di lantai, menyandarkan punggung ke kaki sofa. "Ada orang hotel datang tadi."

Ibu Lastri berhenti melipat. "Soal surat itu?"

"Iya. Tapi bukan cuma itu." Kirana menceritakan semuanya. Tawaran nikah satu tahun. Tanah aman selamanya. Penolakannya di depan pelanggan. Kartu nama di laci kasir. Ia menunggu ibunya marah, atau tertawa, atau bilang laki-laki itu kurang ajar.

Ibu Lastri malah diam lama sekali. Tangannya meremas baju yang sedang dilipat sampai kusut lagi.

"Bu?" Kirana menegakkan badan. "Ibu kenapa?"

"Kirana." Suara Ibu pelan. "Ada yang belum Ibu ceritakan. Soal sertifikat tanah ini."

Perut Kirana langsung tidak enak. "Sertifikatnya kenapa?"

"Dulu, waktu ayahmu masih ada dan kedai hampir tutup, sertifikat tanah ini digadaikan. Ibu yang tanda tangan. Ayahmu janji ditebus kalau keadaan membaik, tapi dia keburu pergi, dan Ibu tidak pernah sanggup menebusnya sendiri."

Kirana menatap ibunya. "Digadaikan ke siapa, Bu? Berapa?"

"Jatuh temponya bulan ini, Nak." Mata Ibu Lastri berkaca-kaca, tapi ia tidak menangis. "Kalau tidak ditebus, tanah ini bukan cuma diambil hotel buat parkir. Tanah ini memang bukan punya kita lagi."

===== FILE: NOVEL/KBM/dinikahi-pewaris-hotel-demi-tanah-ibu/bab/bab-002.txt =====
Bab 2 Syarat Kirana

Kirana tidak tidur nyenyak malam itu. Menjelang subuh, ia duduk di dapur dengan kertas gadai yang semalam dikeluarkan Ibu Lastri dari laci lemari. Angkanya tidak kecil. Jatuh temponya juga tidak mau menunggu Kirana siap.

Ibu Lastri masuk sambil mengikat rambut. "Kamu belum tidur?"

"Baru bangun, Bu."

"Bohongmu jelek. Matamu bengkak."

Kirana mendorong kertas itu pelan-pelan ke tengah meja. "Kalau tanah ini lepas, kedai ikut lepas. Rumah ini juga."

"Ibu tahu."

"Terus Ibu mau saya diam saja?"

Ibu Lastri duduk. Tangannya mengelus tepi kertas seperti mengelus foto lama. "Ibu tidak mau kamu menikah karena terpaksa. Ayahmu dulu janji tanah ini buat kita. Bukan buat menukar anaknya."

Kirana berdiri, membuka jendela dapur. Di sebelah, menara hotel sudah terang, jendela-jendelanya menyala seperti tidak pernah tidur.

"Kalau saya terima, bukan karena Bara menyelamatkan kita," kata Kirana. "Saya yang menentukan syaratnya. Kalau dia tidak mau, selesai."

"Dan kalau dia mau?"

Kirana menoleh. "Berarti dia yang ikut aturan saya."

Pagi itu, sesudah kedai buka dan pelanggan pertama pergi membawa kopi susu, Kirana mengambil kartu nama dari laci kasir. Ia menelepon nomor yang tercetak rapi di sana. Nada sambungnya hanya berbunyi dua kali.

"Bara."

"Saya Kirana." Ia sengaja tidak memberi jeda. "Jam sepuluh. Di kedai saya. Bawa kertas kosong dan pulpen. Jangan bawa pengacara dulu, jangan bawa orang hotel lain."

Hening sebentar. "Kamu berubah pikiran?"

"Saya berubah cara. Jam sepuluh, Bapak bisa atau tidak?"

"Bisa."

"Bagus. Jangan telat. Kopi saya tidak enak kalau dingin, tamu juga begitu."

Ia menutup telepon sebelum tangannya sempat gemetar. Dina yang sedang mengelap meja langsung mendekat.

"Kir, kamu barusan ngatur pewaris hotel kayak ngatur tukang galon."

"Dia yang butuh istri. Bukan saya yang butuh suami."

Bu Narti mengangkat gelas kosong dari bangku langganannya. "Nah, itu baru anak Lastri. Kopi susu lagi. Pertunjukan jam sepuluh jangan sampai saya kehabisan bekal."

Kirana tertawa, lalu menulis syarat-syaratnya di kertas pesanan yang masih bersih. Ia menulis, mencoret, menulis lagi. Bukan lamaran. Ini daftar hal yang tidak boleh disentuh siapa pun.

Bara datang tepat jam sepuluh. Kemejanya putih lagi, lengannya digulung lagi. Ia berhenti di depan kasir dan melihat kertas di tangan Kirana.

"Duduk di meja nomor tiga," kata Kirana.

Bara menoleh ke meja dekat jendela. "Meja ayahmu."

"Meja pelanggan. Ayah saya sudah lama tidak duduk di sana." Kirana menarik kursi di seberangnya. "Silakan."

Dina pura-pura menghitung stok gelas. Bu Narti pura-pura membaca buku menu yang sudah ia hafal luar kepala.

Kirana meletakkan kertasnya di meja, lalu mengetuk baris pertama dengan ujung pulpen.

"Syarat pertama. Sertifikat tanah ditebus, kembali atas nama Ibu saya. Tanah itu tidak dijual, tidak dijadikan parkir, tidak dipinjamkan ke hotel dengan nama apa pun. Selamanya."

Bara membaca tanpa menyentuh kertasnya. "Aku setuju."

"Syarat kedua. Kedai tetap buka. Pegawai kedai urusan saya. Bapak tidak memerintah Dina, tidak mengatur menu, tidak menyuruh kami ganti nama jadi kafe hotel."

"Aku setuju."

"Syarat ketiga. Kalau Bapak berbohong soal tanah ini, sekecil apa pun, kontrak selesai saat itu juga. Tanah tetap aman, saya pergi, Bapak jelaskan sendiri ke pemegang saham."

Bara mengangkat wajah. "Kamu pikir aku berbohong?"

"Saya pikir Bapak tahu soal gadai itu sebelum datang kemarin." Kirana menatapnya lurus-lurus. "Benar atau tidak?"

Bara diam. Diamnya cukup lama sampai bunyi kipas angin terdengar lagi. Lalu ia berkata, "Aku tahu jatuh temponya bulan ini."

"Nah." Kirana tersenyum tipis, tidak ramah. "Makanya syarat ketiga ada."

"Aku setuju," kata Bara. "Aku tidak akan bohong soal tanah."

"Catat. Jangan cuma diucapkan."

Bara mengambil pulpen dan menulis setuju di samping tiga baris itu.

Kirana menunjuk baris terakhir. "Syarat keempat. Saya tetap tinggal di rumah Ibu. Kamar saya tetap kamar saya. Bapak urus rapat Bapak, saya urus kedai saya. Kita bertemu kalau memang harus."

Kali ini Bara menggeleng. "Yang ini tidak bisa."

Bu Narti menurunkan buku menunya. Dina berhenti menghitung gelas.

"Kenapa?" tanya Kirana.

"Kalau kamu tetap di sini, pamanku akan bilang pernikahan ini cuma kertas. Pemegang saham juga." Bara meletakkan pulpennya. "Kamu tinggal di rumahku. Kamar terpisah. Pintu kamarmu bisa kamu kunci. Tapi alamatmu sama denganku, dan kamu ikut makan keluarga tiap minggu."

"Itu harga Bapak?"

"Itu syaratku."

Kirana menyandarkan punggung. "Saya tidak mau dipajang."

"Kamu tidak dipajang. Kamu hadir. Beda."

"Buat Bapak beda. Buat saya sama saja kalau disuruh senyum terus."

"Kalau begitu jangan senyum terus."

Dina menahan tawa sampai bahunya bergetar. Kirana meliriknya tajam, lalu kembali menatap Bara.

"Baik," katanya. "Saya tinggal di rumah Bapak, kamar terpisah. Tapi pagi saya tetap ke kedai. Saya pulang kapan saya mau, bukan kapan Bapak izinkan. Makan keluarga tiap minggu, saya ikut. Rapat, arisan, foto-foto buat brosur hotel, tidak."

"Makan keluarga saja," kata Bara.

"Dan Ibu saya boleh datang ke rumah Bapak kapan pun. Bukan sebagai tamu yang harus janji dulu."

Bara mengangguk. "Boleh."

"Tulis."

Ia menulis lagi. Kirana membaca setiap kata. Tidak ada kata parkir. Tidak ada celah yang bisa dipelintir orang hotel.

Sesudah itu, Bara mengeluarkan kontrak dari map tipis yang dibawanya. Kirana membacanya pelan-pelan, halaman demi halaman. Bu Narti tidak berkomentar sama sekali, dan itu justru membuat Kirana sadar betapa seriusnya pagi ini.

"Di sini tertulis satu tahun," kata Kirana.

"Ya."

"Sesudah satu tahun, selesai. Tanah tetap punya Ibu."

"Tetap."

"Dan kalau Bapak melanggar syarat saya?"

"Kontrak selesai lebih cepat. Seperti syarat ketigamu."

Kirana memegang pulpen. Tangannya tidak gemetar. Penolakannya kemarin tidak salah. Hanya saja, sekarang ia tahu harga diam saja jauh lebih mahal.

"Saya tanda tangan bukan karena Bapak datang seperti pahlawan," katanya. "Saya tanda tangan karena syarat saya diterima."

"Aku tahu."

"Jangan sok tahu. Tanda tangan dulu."

Bara tanda tangan lebih dulu. Kirana menyusul di bawah namanya. Dina langsung menutup mulut dengan kedua tangan.

Bara merogoh saku celananya dan mengeluarkan kotak kecil berwarna gelap. Di dalamnya ada cincin sederhana, polos, tanpa batu besar yang menyilaukan mata.

Kirana menatap cincin itu. "Itu apa?"

"Tanda kesepakatan. Orang akan bertanya."

"Harganya berapa?"

"Kirana."

"Serius. Kalau mahal, saya tidak mau utang budi."

Bara menutup kotak itu sebentar, lalu membukanya lagi. "Cincin ini tidak masuk kontrak. Kamu boleh menolak."

Kirana mengulurkan tangan kirinya ke atas meja. "Pasang saja. Tapi jangan pakai lutut. Pelanggan saya bisa pingsan, nanti saya yang repot."

Untuk pertama kalinya, sudut mulut Bara bergerak seperti hampir tersenyum. Ia memasang cincin itu di jari Kirana. Ukurannya pas. Terlalu pas untuk kebetulan, tapi Kirana memilih tidak bertanya sekarang.

Kilatan kamera menyambar dari arah pintu.

Seorang pelanggan laki-laki yang baru masuk menurunkan ponselnya dengan wajah bersalah. "Maaf, Mbak Kir. Saya kira lagi ada lamaran. Fotonya bagus banget, sayang kalau tidak diambil."

Dina langsung berdiri. "Mas, hapus tidak?"

"Sudah terlanjur kekirim ke grup warga, Mbak. Maaf banget."

Kirana menatap cincin di jarinya. Bara menatap pelanggan itu, lalu kembali menatap Kirana, menunggu ia yang bicara lebih dulu.

Ponsel Kirana bergetar di meja kasir. Satu pesan masuk, lalu satu lagi. Nama pengirimnya membuat perutnya turun pelan-pelan.

Raka.

Foto yang sama persis muncul di layar, cincin di jarinya, tangan Bara masih dekat dengan tangannya. Di bawah foto itu hanya ada satu kalimat.

"Kir, kamu benar-benar mau menikah sama Bara?"

===== FILE: NOVEL/KBM/dinikahi-pewaris-hotel-demi-tanah-ibu/bab/bab-003.txt =====
Bab 3 Makan Malam Pertama

Kirana membaca pesan Raka dua kali. Dina mengintip dari balik mesin espresso, Bu Narti pura-pura tidak mengintip padahal lehernya sudah miring jauh.

"Balas apa, Kir?" tanya Dina.

Kirana mengetik pendek. "Iya. Jangan ikut campur."

Pesan terkirim. Ia meletakkan ponsel menghadap meja, seperti menutup pintu yang tidak perlu dibuka lagi. Cincin di jarinya mengetuk kayu pelan. Bunyinya kecil, tapi semua orang di kedai mendengarnya.

Bara berdiri. "Malam ini makan keluarga pertama. Pamanku datang."

"Jam berapa?"

"Jam tujuh. Aku jemput."

"Tidak usah. Saya jalan kaki, hotel Bapak cuma sebelah." Kirana menunjuk cincinnya. "Lagipula tetangga sudah punya foto. Dijemput pakai mobil cuma menambah bahan grup warga."

Bara mengangguk. "Jangan telat."

"Bapak juga jangan telat duduknya. Saya tidak mau menunggu di lobi seperti tamu yang salah alamat."

Malam itu Kirana memakai kemeja biru tua dan celana hitam, pakaian paling rapi yang ia punya selain seragam kedai. Ibu Lastri memperhatikannya dari pintu kamar sambil memegang sisir.

"Kamu mau makan malam atau mau nagih utang?" tanya Ibu.

"Dua-duanya bisa, Bu. Tergantung pamannya Bara."

"Bawa kopi kita. Orang hotel itu lidahnya manja, tapi kopi enak tetap kopi enak."

Kirana memasukkan sebungkus biji kopi sangrai ke tasnya. Bukan buat pamer. Buat jaga-jaga, kalau pembicaraan mulai berputar-putar soal asal-usul, ia lebih suka bicara soal rasa.

Lobi hotel terang dan dingin. Lantai marmernya memantulkan lampu sampai mata Kirana silau. Di dekat meja resepsionis, Raka berdiri dengan tablet di tangan. Ia melihat Kirana, lalu melihat cincinnya. Senyum sopannya datang terlambat.

"Selamat, Kir," katanya.

"Terima kasih."

"Bara menunggu di ruang makan keluarga. Lantai dua, belok kiri sesudah lift."

"Kamu hafal sekali."

"Aku manajer di sini." Raka menahan tabletnya lebih erat. "Kalau butuh apa-apa..."

"Saya butuh liftnya terbuka." Kirana melangkah masuk begitu pintu lift berbunyi. "Selamat kerja, Raka."

Pintu lift tertutup sebelum Raka sempat menjawab. Kirana menarik napas panjang-panjang. Tangannya dingin. Bukan karena Raka. Karena ruangan di lantai dua itu.

Ruang makan keluarga tidak sebesar yang ia bayangkan. Meja panjang, enam kursi, jendela menghadap taman hotel. Bara sudah duduk di ujung meja. Di seberangnya, seorang laki-laki berambut abu-abu tersenyum ramah sambil berdiri.

"Kirana," kata laki-laki itu. "Saya Wisnu, pamannya Bara. Akhirnya ketemu juga calon istri keponakan saya yang mendadak ini."

Kirana menyalaminya. "Mendadak buat Bapak. Buat saya juga, sebenarnya."

Wisnu tertawa. "Jujur. Bagus. Duduk, duduk. Bara bilang kamu punya kedai kopi di sebelah."

"Punya Ibu saya. Saya yang menjalankan."

"Oh, tanahnya tanah Ibu." Wisnu menuang teh ke gelas Kirana, tangannya santai sekali. "Tanah yang mau kami jadikan parkir itu, kan?"

Bara meletakkan sendoknya. Tidak keras, tapi cukup terdengar.

Kirana tersenyum. "Tanah yang surat pengosongannya saya baca tiga kali kemarin. Iya, Pak, yang itu."

"Maaf soal surat itu. Bisnis kadang tidak sopan." Wisnu tetap tersenyum. "Kamu sekolah di mana dulu?"

"SMA dekat rumah. Sesudah itu kursus barista, lalu kerja di kedai Ibu."

"Tidak kuliah?"

"Tidak. Uangnya buat beli mesin espresso bekas. Mesinnya masih jalan sampai sekarang, jadi saya rasa pilihan saya tidak jelek-jelek amat."

Wisnu mengangguk-angguk seperti mencatat di kepala. "Omzet kedai kecil begitu cukup buat hidup?"

"Cukup buat bayar Dina, beli biji kopi, dan sesekali traktir Ibu bakso. Kalau Bapak mau angka persisnya, saya harus buka buku kas dulu. Buku kas tidak saya bawa ke makan malam."

"Berani juga kamu."

"Bukan berani, Pak. Saya cuma tidak suka ditanya seperti formulir pinjaman."

Kali ini Bara menoleh ke Kirana. Wisnu tertawa lagi, lebih pendek.

Makanan datang. Sup jamur, ayam panggang, sayur yang namanya tidak Kirana kenal. Ia makan pelan-pelan, menjawab seperlunya. Wisnu bertanya soal rapat pemegang saham, soal apakah Kirana siap mendampingi Bara di acara resmi, soal apakah kedai kecil itu tidak sebaiknya tutup saja sesudah menikah supaya tidak mengganggu citra hotel.

Di pertanyaan terakhir, Bara bicara lebih dulu. "Kedai itu tetap buka, Om. Itu syarat yang aku tanda tangani."

Hanya itu. Ia kembali makan, tidak menambah pidato. Kirana menatapnya sebentar, lalu meletakkan garpunya.

"Kedai itu bukan gangguan, Pak. Itu tempat orang sekitar sini ngopi sebelum kerja. Pegawai hotel Bapak juga banyak yang mampir."

"Pegawai hotel kami punya kantin."

"Kantin Bapak kopinya pahitnya pahit gosong. Makanya mereka ke tempat saya."

Wisnu mengangkat alis. "Kopi hotel kami pakai biji impor."

"Biji impor kalau diseduh air terlalu panas tetap gosong." Kirana membuka tasnya dan mengeluarkan bungkusan kopi dari Ibu. "Saya bawa biji sangrai kedai kami. Kalau dapur hotel boleh dipakai sebentar, saya buatkan. Bapak nilai sendiri."

"Kamu mau masuk dapur hotel kami?"

"Kalau diizinkan. Kalau tidak, saya bawa pulang lagi. Kopinya tidak akan tersinggung."

Wisnu menatap Bara. "Calon istrimu ini selalu begini?"

Bara menjawab datar. "Baru dua hari aku kenal dia. Sejauh ini, iya."

"Baik." Wisnu melambaikan tangan ke pelayan. "Antar Nona Kirana ke dapur. Biar dia buktikan omongannya."

Dapur hotel jauh lebih besar dari dapur kedai, tapi baunya sama-sama bau bawang, mentega, dan besi panas. Koki yang bertugas malam itu memberi Kirana sudut meja dan ketel air. Ia menggiling biji kopi, menunggu air turun sedikit dari didih, lalu menyeduh pelan-pelan. Tangannya yang tadi dingin sekarang mantap lagi. Ini wilayahnya.

Ia membawa secangkir kembali ke ruang makan dan meletakkannya di depan Wisnu tanpa gula, tanpa susu.

Wisnu mencium aromanya, lalu menyeruput. Ia diam sebentar. "Tidak gosong."

"Itu pujian atau laporan cuaca, Pak?"

"Itu pengakuan." Wisnu menyeruput lagi, kali ini lebih lama. "Kopi kedai kecilmu memang enak, Kirana."

"Terima kasih. Biji impor Bapak tetap boleh dipakai, asal yang menyeduh jangan buru-buru."

Bara menunduk ke cangkirnya sendiri. Bahunya bergerak sedikit, seperti menahan tawa yang tidak jadi keluar.

Kirana pamit kembali ke dapur untuk mengambil sisa bungkusan kopinya. Di dinding dekat pintu gudang ada deretan foto lama, hitam putih sebagian, kuning sebagian. Salah satunya miring. Kirana mendekat untuk meluruskannya, lalu berhenti.

Di foto itu ada ayahnya.

Ayahnya jauh lebih muda, memakai celemek, tertawa sambil memegang cangkir. Di sebelahnya berdiri laki-laki berkemeja dengan lengan digulung, tangannya di bahu ayah Kirana. Wajah laki-laki itu mirip Bara, hanya lebih tua dan senyumnya lebih lebar.

Kirana melepas bingkai itu dari dinding dengan hati-hati. Debu menempel di jarinya.

"Pamanku minta dibuatkan lagi," kata Bara dari pintu dapur. Lalu ia melihat foto di tangan Kirana dan berhenti melangkah.

"Ini ayah saya," kata Kirana pelan. "Sebelahnya ayah Bapak, kan?"

"Iya," kata Bara.

"Bapak tahu foto ini ada di sini?"

"Tidak." Bara mendekat, menatap foto itu seperti baru pertama kali melihat wajah ayahnya sendiri. "Aku tidak tahu mereka saling kenal."

Papan belakang bingkai itu longgar. Waktu Kirana membaliknya, papan itu bergeser dan tulisan tangan di balik foto terlihat. Tinta hitamnya sudah memudar, tapi huruf-hurufnya masih jelas.

Kirana membaca dalam hati, lalu mengulanginya keras-keras karena tangannya mulai gemetar.

"Tanah Lastri tidak akan diambil keluarga kami. Itu janji saya."

Dapur tetap ramai di belakang mereka. Panci berdentang, koki memanggil pesanan, ketel berbunyi. Tapi Bara tidak bergerak. Ia menatap tulisan itu lama sekali, dan untuk pertama kalinya sejak Kirana mengenalnya, wajah datarnya retak.

"Itu tulisan ayahku," katanya.
