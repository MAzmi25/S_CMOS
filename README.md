<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


  { "en": "Apa Itu Complementary Metal-Oxide-Semiconductor?", "id": "Teknologi Sirkuit Terpadu." },
  { "en": "Apa Komponen Utama Cmos?", "id": "Transistor Nmos Pmos." },
  { "en": "Mengapa Cmos Menggunakan Daya Rendah?", "id": "Hampir Tidak Ada Arus." },
  { "en": "Apa Fungsi Gerbang Inverter Cmos?", "id": "Membalik Sinyal Logika." },
  { "en": "Berapa Jumlah Transistor Inverter Cmos?", "id": "Dua Buah Transistor." },
  { "en": "Apa Jenis Transistor Pull-Up Cmos?", "id": "Transistor Jenis Pmos." },
  { "en": "Apa Jenis Transistor Pull-Down Cmos?", "id": "Transistor Jenis Nmos." },
  { "en": "Apa Keuntungan Utama Teknologi Cmos?", "id": "Konsumsi Daya Rendah." },
  { "en": "Apa Sebutan Untuk Tegangan Suplai?", "id": "Tegangan Vdd Positif." },
  { "en": "Apa Sebutan Untuk Tegangan Ground?", "id": "Tegangan Vss Negatif." },
  { "en": "Bagaimana Kondisi Cmos Saat Diam?", "id": "Daya Statis Rendah." },
  { "en": "Apa Yang Dimaksud Tegangan Threshold?", "id": "Tegangan Aktivasi Transistor." },
  { "en": "Apa Bahan Dasar Substrat Cmos?", "id": "Silikon Tipe-P." },
  { "en": "Apa Fungsi Lapisan Oksida Gerbang?", "id": "Sebagai Lapisan Isolator." },
  { "en": "Bagaimana Struktur Dasar Gerbang Nand?", "id": "Dua Nmos Seri." },
  { "en": "Bagaimana Struktur Dasar Gerbang Nor?", "id": "Dua Pmos Seri." },
  { "en": "Apa Itu Efek Saluran Pendek?", "id": "Karakteristik Transistor Berubah." },
  { "en": "Apa Kerugian Dari Teknologi Cmos?", "id": "Rentan Terhadap Esd." },
  { "en": "Apa Itu Latch-Up Pada Cmos?", "id": "Korsleting Arus Tinggi." },
  { "en": "Kapan Cmos Mengkonsumsi Daya Paling Banyak?", "id": "Saat Proses Switching." },
  { "en": "Apa Nama Lain Untuk Daerah Operasi?", "id": "Daerah Cut-Off." },
  { "en": "Apa Nama Daerah Operasi Lainnya?", "id": "Daerah Triode Jenuh." },
  { "en": "Apa Fungsi Dari Sumur-N?", "id": "Mengisolasi Transistor Pmos." },
  { "en": "Apa Fungsi Dari Sumur-P?", "id": "Mengisolasi Transistor Nmos." },
  { "en": "Apa Itu Skala Teknologi Cmos?", "id": "Pengecilan Ukuran Transistor." },
  { "en": "Apa Manfaat Skala Teknologi Cmos?", "id": "Kinerja Lebih Cepat." },
  { "en": "Apa Dampak Negatif Skala Cmos?", "id": "Arus Bocor Meningkat." },
  { "en": "Apa Itu Fotolitografi Dalam Fabrikasi?", "id": "Proses Pencetakan Pola." },
  { "en": "Apa Fungsi Doping Dalam Semikonduktor?", "id": "Mengubah Konduktivitas Listrik." },
  { "en": "Gerbang Logika Apa Paling Dasar?", "id": "Gerbang Inverter Cmos." },
  { "en": "Apa Itu Disipasi Daya Dinamis?", "id": "Daya Saat Beralih." },
  { "en": "Apa Itu Disipasi Daya Statis?", "id": "Daya Saat Diam." },
  { "en": "Bahan Apa Untuk Gerbang Transistor?", "id": "Bahan Polikristalin Silikon." },
  { "en": "Apa Itu Kapasitansi Beban Cmos?", "id": "Kapasitansi Output Total." },
  { "en": "Bagaimana Kebisingan Mempengaruhi Sirkuit Cmos?", "id": "Menyebabkan Kesalahan Logika." },
  { "en": "Apa Itu Margin Kebisingan Cmos?", "id": "Toleransi Terhadap Kebisingan." },
  { "en": "Mengapa Margin Kebisingan Penting?", "id": "Menjamin Operasi Andal." },
  { "en": "Apa Itu Waktu Tunda Propagasi?", "id": "Waktu Sinyal Merambat." },
  { "en": "Faktor Apa Mempengaruhi Waktu Tunda?", "id": "Kapasitansi Dan Resistansi." },
  { "en": "Apa Itu Produk Power-Delay?", "id": "Ukuran Efisiensi Energi." },
  { "en": "Bagaimana Cara Mengurangi Daya Dinamis?", "id": "Turunkan Tegangan Suplai." },
  { "en": "Apa Itu Logika Pass-Transistor?", "id": "Transistor Sebagai Saklar." },
  { "en": "Apa Peran Jam Dalam Sirkuit?", "id": "Sinkronisasi Operasi Sirkuit." },
  { "en": "Apa Itu Sirkuit Logika Kombinasional?", "id": "Output Tergantung Input." },
  { "en": "Apa Itu Sirkuit Logika Sekuensial?", "id": "Output Tergantung Memori." },
  { "en": "Apa Contoh Sirkuit Logika Sekuensial?", "id": "Flip-Flop Dan Latch." },
  { "en": "Apa Itu Static Random-Access Memory?", "id": "Sel Memori Cmos." },
  { "en": "Berapa Transistor Sel Sram Cmos?", "id": "Enam Buah Transistor." },
  { "en": "Apa Fungsi Dari Transistor Akses?", "id": "Mengontrol Akses Sel." },
  { "en": "Apa Itu Desain Full-Custom?", "id": "Desain Manual Layout." },
  { "en": "Apa Itu Desain Semi-Custom?", "id": "Menggunakan Sel Standar." },
  { "en": "Apa Itu Aturan Desain Cmos?", "id": "Panduan Geometri Layout." },
  { "en": "Mengapa Aturan Desain Diperlukan?", "id": "Memastikan Hasil Produksi." },
  { "en": "Apa Itu Verifikasi Desain Fisik?", "id": "Pemeriksaan Layout Fisik." },
  { "en": "Apa Itu Ekstraksi Parasitik?", "id": "Menghitung Komponen Tambahan." },
  { "en": "Bagaimana Esd Merusak Perangkat Cmos?", "id": "Melalui Tegangan Tinggi." },
  { "en": "Bagaimana Cara Melindungi Dari Esd?", "id": "Gunakan Sirkuit Proteksi." },
  { "en": "Apa Itu Proses Twin-Tub?", "id": "Fabrikasi N-Well P-Well." },
  { "en": "Apa Itu Implantasi Ion?", "id": "Memasukkan Ion Dopant." },
  { "en": "Apa Itu Proses Annealing?", "id": "Memperbaiki Kerusakan Kristal." },
  { "en": "Apa Itu Chemical-Mechanical Planarization?", "id": "Proses Perataan Permukaan." },
  { "en": "Apa Itu Efek Bodi Transistor?", "id": "Perubahan Tegangan Threshold." },
  { "en": "Apa Itu Daerah Sub-Threshold?", "id": "Arus Bocor Mengalir." },
  { "en": "Apa Itu Inversi Muatan Kuat?", "id": "Kondisi Kanal Terbentuk." },
  { "en": "Apa Itu Kecepatan Saturasi Pembawa?", "id": "Kecepatan Maksimum Elektron." },
  { "en": "Apa Itu Hot Carrier Injection?", "id": "Elektron Energi Tinggi." },
  { "en": "Apa Dampak Hot Carrier Injection?", "id": "Mendegradasi Kinerja Transistor." },
  { "en": "Apa Itu Electromigration Pada Interkoneksi?", "id": "Perpindahan Atom Logam." },
  { "en": "Apa Akibat Dari Electromigration?", "id": "Menyebabkan Sirkuit Terbuka." },
  { "en": "Apa Itu Variasi Proses Manufaktur?", "id": "Perbedaan Karakteristik Perangkat." },
  { "en": "Mengapa Perlu Model Transistor Cmos?", "id": "Untuk Simulasi Sirkuit." },
  { "en": "Apa Itu Model Spice Transistor?", "id": "Model Matematika Perilaku." },
  { "en": "Apa Fungsi Daerah Source Dan Drain?", "id": "Terminal Input Output." },
  { "en": "Bagaimana Arus Mengalir Di Nmos?", "id": "Melalui Elektron Bebas." },
  { "en": "Bagaimana Arus Mengalir Di Pmos?", "id": "Melalui Lubang Elektron." },
  { "en": "Apa Itu Mobilitas Pembawa Muatan?", "id": "Kemudahan Pembawa Bergerak." },
  { "en": "Mobilitas Mana Yang Lebih Tinggi?", "id": "Mobilitas Elektron Tinggi." },
  { "en": "Apa Dampak Mobilitas Lebih Tinggi?", "id": "Transistor Nmos Cepat." },
  { "en": "Apa Itu Cmos Tegang (Strained Cmos)?", "id": "Meningkatkan Mobilitas Pembawa." },
  { "en": "Apa Itu Teknologi Silicon-On-Insulator?", "id": "Mengurangi Kapasitansi Parasitik." },
  { "en": "Apa Keuntungan Teknologi Soi?", "id": "Kinerja Lebih Tinggi." },
  { "en": "Apa Itu Transistor Finfet Cmos?", "id": "Struktur Gerbang Tiga-Dimensi." },
  { "en": "Mengapa Finfet Dikembangkan?", "id": "Mengontrol Saluran Pendek." },
  { "en": "Apa Itu Gerbang Logika Dinamis?", "id": "Menggunakan Kapasitor Penyimpan." },
  { "en": "Apa Kerugian Logika Dinamis Cmos?", "id": "Membutuhkan Sinyal Jam." },
  { "en": "Apa Itu Sirkuit Bi-Cmos?", "id": "Gabungan Cmos Bipolar." },
  { "en": "Apa Keuntungan Dari Sirkuit Bi-Cmos?", "id": "Kemampuan Arus Tinggi." },
  { "en": "Apa Itu Sirkuit Analog Cmos?", "id": "Penguat Dan Filter." },
  { "en": "Apa Itu Tegangan Saturasi Drain?", "id": "Tegangan Batas Jenuh." },
  { "en": "Apa Yang Terjadi Di Daerah Jenuh?", "id": "Arus Menjadi Konstan." },
  { "en": "Apa Itu Konduktansi Output Transistor?", "id": "Ukuran Arus Output." },
  { "en": "Apa Itu Transkonduktansi Transistor Cmos?", "id": "Penguatan Arus Tegangan." },
  { "en": "Apa Itu Efek Modulasi Panjang Kanal?", "id": "Perubahan Arus Drain." },
  { "en": "Bagaimana Suhu Mempengaruhi Kinerja Cmos?", "id": "Mobilitas Pembawa Menurun." },
  { "en": "Apa Itu Kebocoran Arus Gerbang?", "id": "Arus Melalui Isolator." },
  { "en": "Apa Penyebab Kebocoran Arus Gerbang?", "id": "Lapisan Oksida Tipis." },
  { "en": "Apa Itu Very Large-Scale Integration?", "id": "Jutaan Transistor Terintegrasi." },
  { "en": "Apa Itu Rise Time Sinyal?", "id": "Waktu Sinyal Naik." },
  { "en": "Apa Itu Fall Time Sinyal?", "id": "Waktu Sinyal Turun." },
  { "en": "Bagaimana Nmos Menghantarkan Arus Listrik?", "id": "Melalui Kanal Elektron." },
  { "en": "Bagaimana Pmos Menghantarkan Arus Listrik?", "id": "Melalui Kanal Lubang." },
  { "en": "Apa Kelemahan Dari Logika Pass-Transistor?", "id": "Degradasi Tegangan Output." },
  { "en": "Apa Itu Gerbang Transmisi Cmos?", "id": "Saklar Dua Arah." },
  { "en": "Berapa Transistor Gerbang Transmisi Cmos?", "id": "Dua Buah Transistor." },
  { "en": "Apa Fungsi Gerbang Transmisi Cmos?", "id": "Melewatkan Sinyal Penuh." },
  { "en": "Apa Itu Diagram Stick Cmos?", "id": "Representasi Topologi Sirkuit." },
  { "en": "Warna Apa Mewakili Lapisan Polysilicon?", "id": "Warna Merah Terang." },
  { "en": "Warna Apa Mewakili Lapisan Metal?", "id": "Warna Biru Terang." },
  { "en": "Warna Apa Mewakili Difusi N?", "id": "Warna Hijau Terang." },
  { "en": "Warna Apa Mewakili Difusi P?", "id": "Warna Kuning Coklat." },
  { "en": "Apa Itu Aturan Desain Lambda?", "id": "Aturan Skala Geometri." },
  { "en": "Apa Tujuan Utama Aturan Desain?", "id": "Memastikan Keandalan Pabrikasi." },
  { "en": "Apa Itu Kapasitansi Gerbang Oksida?", "id": "Kapasitansi Antara Gerbang." },
  { "en": "Apa Itu Kapasitansi Tumpang Tindih?", "id": "Kapasitansi Gerbang-Drain." },
  { "en": "Apa Itu Kapasitansi Junction Bawah?", "id": "Kapasitansi Substrat-Drain." },
  { "en": "Bagaimana Kapasitansi Mempengaruhi Kecepatan Sirkuit?", "id": "Semakin Lambat Sirkuit." },
  { "en": "Apa Itu Logical Effort Method?", "id": "Metode Analisis Penundaan." },
  { "en": "Apa Itu Fan-In Gerbang Logika?", "id": "Jumlah Input Gerbang." },
  { "en": "Apa Itu Fan-Out Gerbang Logika?", "id": "Jumlah Beban Output." },
  { "en": "Bagaimana Fan-Out Mempengaruhi Penundaan?", "id": "Meningkatkan Waktu Tunda." },
  { "en": "Apa Itu Logika Dinamis Domino?", "id": "Rangkaian Logika Berjenjang." },
  { "en": "Apa Keuntungan Logika Domino Cmos?", "id": "Implementasi Sangat Cepat." },
  { "en": "Apa Kelemahan Logika Domino Cmos?", "id": "Bukan Gerbang Inverting." },
  { "en": "Apa Itu Masalah Berbagi Muatan?", "id": "Penurunan Tegangan Internal." },
  { "en": "Apa Itu Penjaga Gerbang (Keeper)?", "id": "Mencegah Kehilangan Muatan." },
  { "en": "Apa Itu Sirkuit Sense Amplifier?", "id": "Memperkuat Sinyal Kecil." },
  { "en": "Dimana Sense Amplifier Digunakan?", "id": "Dalam Desain Memori." },
  { "en": "Apa Itu Sirkuit Dekoder Alamat?", "id": "Memilih Lokasi Memori." },
  { "en": "Apa Itu Sirkuit Multiplexer Cmos?", "id": "Memilih Satu Input." },
  { "en": "Apa Itu Sirkuit Demultiplexer Cmos?", "id": "Mendistribusikan Satu Input." },
  { "en": "Bagaimana Cara Membuat Gerbang Xor?", "id": "Menggunakan Gerbang Lain." },
  { "en": "Apa Itu Sel Standar Cmos?", "id": "Blok Bangunan Desain." },
  { "en": "Apa Isi Pustaka Sel Standar?", "id": "Gerbang Logika Dasar." },
  { "en": "Apa Itu Desain Place And Route?", "id": "Otomatisasi Tata Letak." },
  { "en": "Apa Itu Jaringan Distribusi Daya?", "id": "Menyalurkan Vdd Vss." },
  { "en": "Apa Itu Masalah Ir Drop?", "id": "Penurunan Tegangan Suplai." },
  { "en": "Apa Penyebab Utama Ir Drop?", "id": "Resistansi Kabel Logam." },
  { "en": "Apa Itu Decoupling Capacitor Cmos?", "id": "Menstabilkan Tegangan Suplai." },
  { "en": "Apa Itu Clock Skew Dalam Cmos?", "id": "Perbedaan Waktu Kedatangan." },
  { "en": "Apa Dampak Dari Clock Skew?", "id": "Menyebabkan Kesalahan Waktu." },
  { "en": "Apa Itu Jaringan Distribusi Clock?", "id": "Mendistribusikan Sinyal Clock." },
  { "en": "Apa Itu Clock Gating Technique?", "id": "Mengurangi Konsumsi Daya." },
  { "en": "Bagaimana Clock Gating Bekerja?", "id": "Mematikan Clock Tidak Aktif." },
  { "en": "Apa Itu Yield Manufaktur Cmos?", "id": "Persentase Chip Berfungsi." },
  { "en": "Apa Yang Menyebabkan Cacat Pabrikasi?", "id": "Partikel Debu Kecil." },
  { "en": "Apa Itu Pengujian Wafer Cmos?", "id": "Pengujian Sebelum Pemotongan." },
  { "en": "Apa Itu Pengujian Paket Chip?", "id": "Pengujian Setelah Pengemasan." },
  { "en": "Apa Itu Design For Testability?", "id": "Memudahkan Proses Pengujian." },
  { "en": "Apa Itu Metode Scan Chain?", "id": "Teknik Pengujian Sirkuit." },
  { "en": "Apa Itu Built-In Self-Test?", "id": "Sirkuit Menguji Diri." },
  { "en": "Apa Itu Gerbang Logika Tri-State?", "id": "Memiliki Tiga Keadaan." },
  { "en": "Apa Keadaan Ketiga Buffer Tri-State?", "id": "Impedansi Sangat Tinggi." },
  { "en": "Kapan Buffer Tri-State Digunakan?", "id": "Pada Jalur Bus." },
  { "en": "Apa Itu Schmitt Trigger Inverter?", "id": "Inverter Dengan Histeresis." },
  { "en": "Apa Fungsi Dari Histeresis?", "id": "Meningkatkan Kekebalan Kebisingan." },
  { "en": "Apa Itu Level Shifter Circuit?", "id": "Mengubah Level Tegangan." },
  { "en": "Kapan Level Shifter Diperlukan?", "id": "Antarmuka Beda Tegangan." },
  { "en": "Apa Itu Proses Oksidasi Termal?", "id": "Menumbuhkan Lapisan Oksida." },
  { "en": "Apa Itu Proses Deposisi Uap?", "id": "Melapisi Material Tipis." },
  { "en": "Apa Itu Proses Etsa Plasma?", "id": "Menghilangkan Material Tertentu." },
  { "en": "Apa Perbedaan Etsa Basah Kering?", "id": "Menggunakan Cairan Gas." },
  { "en": "Apa Itu Interkoneksi Tembaga Cmos?", "id": "Resistivitas Lebih Rendah." },
  { "en": "Mengapa Tembaga Memerlukan Lapisan Penghalang?", "id": "Mencegah Difusi Atom." },
  { "en": "Apa Itu Dielektrik Low-K?", "id": "Mengurangi Kapasitansi Parasitik." },
  { "en": "Apa Manfaat Dielektrik Low-K?", "id": "Mengurangi Penundaan Interkoneksi." },
  { "en": "Apa Itu Efek Antena Fabrikasi?", "id": "Kerusakan Gerbang Oksida." },
  { "en": "Bagaimana Cara Mencegah Efek Antena?", "id": "Menggunakan Dioda Jumper." },
  { "en": "Apa Itu Kebocoran Arus Sub-Threshold?", "id": "Arus Saat Transistor Off." },
  { "en": "Apa Itu Kebocoran Arus Gate-Induced?", "id": "Kebocoran Dekat Drain." },
  { "en": "Apa Itu Tegangan Breakdown Oksida?", "id": "Tegangan Rusak Isolator." },
  { "en": "Apa Itu Resistansi Kontak Cmos?", "id": "Hambatan Antara Metal." },
  { "en": "Apa Itu Resistansi Lapisan (Sheet Resistance)?", "id": "Ukuran Resistivitas Lapisan." },
  { "en": "Apa Itu Cmos Tahan Radiasi?", "id": "Desain Untuk Luar Angkasa." },
  { "en": "Apa Itu Single Event Upset?", "id": "Kesalahan Bit Tunggal." },
  { "en": "Apa Itu Single Event Latch-Up?", "id": "Latch-Up Akibat Radiasi." },
  { "en": "Apa Itu Teknologi High-K Dielectric?", "id": "Mengurangi Kebocoran Gerbang." },
  { "en": "Apa Itu Teknologi Metal Gate?", "id": "Menggantikan Gerbang Polysilicon." },
  { "en": "Apa Kombinasi Teknologi Hk+Mg?", "id": "Solusi Skala Lanjut." },
  { "en": "Apa Itu Moore's Law (Hukum Moore)?", "id": "Kepadatan Transistor Ganda." },
  { "en": "Apakah Hukum Moore Masih Berlaku?", "id": "Melambat Secara Bertahap." },
  { "en": "Apa Itu Desain Sirkuit Asinkron?", "id": "Tidak Menggunakan Clock." },
  { "en": "Apa Keuntungan Sirkuit Asinkron Cmos?", "id": "Konsumsi Daya Rendah." },
  { "en": "Apa Itu Verifikasi Formal Desain?", "id": "Pembuktian Matematis Desain." },
  { "en": "Apa Itu Simulasi Level Transistor?", "id": "Simulasi Sirkuit Akurat." },
  { "en": "Apa Itu Abstraksi Level Gerbang?", "id": "Menyederhanakan Representasi Sirkuit." },
  { "en": "Apa Itu Register-Transfer Level?", "id": "Deskripsi Aliran Data." },
  { "en": "Bahasa Apa Digunakan Untuk Deskripsi Hardware?", "id": "Verilog Dan Vhdl." },
  { "en": "Apa Itu Proses Sintesis Logika?", "id": "Mengubah Rtl Ke Gerbang." },
  { "en": "Apa Itu Floorplanning Dalam Desain?", "id": "Penempatan Blok Fungsional." },
  { "en": "Apa Itu Analisis Waktu Statis?", "id": "Verifikasi Waktu Sirkuit." },
  { "en": "Apa Itu Violasi Setup Time?", "id": "Data Tiba Terlambat." },
  { "en": "Apa Itu Violasi Hold Time?", "id": "Data Berubah Cepat." },
  { "en": "Apa Itu Sirkuit Cermin Arus?", "id": "Menyalin Arus Referensi." },
  { "en": "Apa Fungsi Utama Cermin Arus?", "id": "Sumber Arus Stabil." },
  { "en": "Apa Itu Pasangan Diferensial Cmos?", "id": "Penguat Sinyal Perbedaan." },
  { "en": "Apa Itu Common-Mode Rejection Ratio?", "id": "Ukuran Penolakan Derau." },
  { "en": "Apa Blok Bangunan Op-Amp Cmos?", "id": "Pasangan Diferensial Input." },
  { "en": "Apa Itu Tegangan Offset Input?", "id": "Ketidaksempurnaan Penguat Operasional." },
  { "en": "Apa Itu Slew Rate Op-Amp?", "id": "Kecepatan Perubahan Output." },
  { "en": "Apa Itu Gain-Bandwidth Product?", "id": "Karakteristik Frekuensi Op-Amp." },
  { "en": "Apa Itu Sirkuit Analog-To-Digital Converter?", "id": "Mengubah Analog Ke Digital." },
  { "en": "Apa Itu Sirkuit Digital-To-Analog Converter?", "id": "Mengubah Digital Ke Analog." },
  { "en": "Apa Itu Resolusi Sebuah Adc?", "id": "Jumlah Bit Output." },
  { "en": "Apa Itu Tingkat Pengambilan Sampel?", "id": "Frekuensi Konversi Adc." },
  { "en": "Apa Itu Dynamic Random-Access Memory?", "id": "Sel Memori Kapasitor." },
  { "en": "Berapa Transistor Sel Dram Cmos?", "id": "Satu Buah Transistor." },
  { "en": "Mengapa Dram Perlu Di-Refresh?", "id": "Muatan Kapasitor Bocor." },
  { "en": "Apa Itu Memori Flash Cmos?", "id": "Memori Non-Volatile." },
  { "en": "Bagaimana Memori Flash Menyimpan Data?", "id": "Menjebak Muatan Elektron." },
  { "en": "Apa Itu Floating Gate Transistor?", "id": "Komponen Memori Flash." },
  { "en": "Apa Itu Power Gating Cmos?", "id": "Mematikan Blok Sirkuit." },
  { "en": "Apa Tujuan Dari Power Gating?", "id": "Mengurangi Kebocoran Arus." },
  { "en": "Apa Itu Regulator Tegangan Cmos?", "id": "Menghasilkan Tegangan Stabil." },
  { "en": "Apa Itu Low-Dropout Regulator?", "id": "Regulator Efisiensi Tinggi." },
  { "en": "Apa Itu Derau Termal (Thermal Noise)?", "id": "Derau Akibat Agitasi." },
  { "en": "Apa Itu Derau Kedip (Flicker Noise)?", "id": "Derau Frekuensi Rendah." },
  { "en": "Apa Itu Variasi Pengecekan Proses?", "id": "Perbedaan Karakteristik Pabrikasi." },
  { "en": "Apa Itu Process Voltage Temperature?", "id": "Kondisi Operasi Ekstrem." },
  { "en": "Apa Itu Sudut Proses Cepat?", "id": "Transistor Berkinerja Tinggi." },
  { "en": "Apa Itu Sudut Proses Lambat?", "id": "Transistor Berkinerja Rendah." },
  { "en": "Apa Itu Lithography Uv Ekstrem?", "id": "Teknik Pencetakan Canggih." },
  { "en": "Apa Keuntungan Utama Dari Euv?", "id": "Resolusi Pola Tinggi." },
  { "en": "Apa Itu Double Patterning Lithography?", "id": "Meningkatkan Kepadatan Pola." },
  { "en": "Apa Itu Sirkuit Input/Output Pad?", "id": "Antarmuka Ke Dunia Luar." },
  { "en": "Apa Fungsi Dari Pad I/O?", "id": "Proteksi Esd Koneksi." },
  { "en": "Apa Itu Buffer Output Cmos?", "id": "Mendorong Beban Eksternal." },
  { "en": "Apa Itu Cmos Image Sensor?", "id": "Sensor Pengambilan Gambar." },
  { "en": "Apa Komponen Dasar Piksel Cis?", "id": "Fotodioda Dan Transistor." },
  { "en": "Apa Itu Active Pixel Sensor?", "id": "Sensor Dengan Penguatan." },
  { "en": "Apa Itu Ring Oscillator Cmos?", "id": "Sirkuit Pembangkit Clock." },
  { "en": "Bagaimana Cara Kerja Ring Oscillator?", "id": "Inverter Terhubung Melingkar." },
  { "en": "Apa Itu Phase-Locked Loop Cmos?", "id": "Sirkuit Sintesis Frekuensi." },
  { "en": "Apa Fungsi Utama Sebuah Pll?", "id": "Menghasilkan Clock Stabil." },
  { "en": "Apa Itu Voltage-Controlled Oscillator?", "id": "Osilator Terkendali Tegangan." },
  { "en": "Apa Itu Phase Frequency Detector?", "id": "Membandingkan Fasa Frekuensi." },
  { "en": "Apa Itu Charge Pump Cmos?", "id": "Mengubah Sinyal Digital." },
  { "en": "Apa Itu Filter Loop Pll?", "id": "Menstabilkan Tegangan Kontrol." },
  { "en": "Apa Itu Jitter Dalam Sinyal?", "id": "Variasi Waktu Sinyal." },
  { "en": "Apa Efek Jitter Pada Sistem?", "id": "Menyebabkan Kesalahan Data." },
  { "en": "Apa Itu Matching Dalam Desain Analog?", "id": "Membuat Komponen Identik." },
  { "en": "Mengapa Matching Komponen Itu Penting?", "id": "Meningkatkan Akurasi Sirkuit." },
  { "en": "Apa Itu Tata Letak Common-Centroid?", "id": "Teknik Meningkatkan Matching." },
  { "en": "Apa Itu Efek Tepi (Well Proximity)?", "id": "Karakteristik Berubah Dekat Tepi." },
  { "en": "Apa Itu Resistansi Saluran Transistor?", "id": "Hambatan Saat Transistor On." },
  { "en": "Bagaimana Ukuran Transistor Mempengaruhi Arus?", "id": "Lebar Besar Arus Besar." },
  { "en": "Apa Itu Rasio W/L Transistor?", "id": "Perbandingan Lebar Panjang." },
  { "en": "Bagaimana Cara Meningkatkan Kecepatan Inverter?", "id": "Tingkatkan Rasio W/L." },
  { "en": "Apa Itu Self-Heating Effect Transistor?", "id": "Peningkatan Suhu Perangkat." },
  { "en": "Apa Dampak Dari Self-Heating?", "id": "Mengurangi Keandalan Perangkat." },
  { "en": "Apa Itu Gerbang Logika Rasio?", "id": "Ukuran Transistor Berbeda." },
  { "en": "Apa Itu Gerbang Logika Tanpa Rasio?", "id": "Ukuran Transistor Sama." },
  { "en": "Apa Itu Skema Logika Cpl?", "id": "Logika Pass-Transistor Komplementer." },
  { "en": "Apa Keuntungan Utama Dari Logika Cpl?", "id": "Tata Letak Padat." },
  { "en": "Apa Itu Negative-Bias Temperature Instability?", "id": "Degradasi Transistor Pmos." },
  { "en": "Apa Dampak Dari Efek Nbti?", "id": "Tegangan Threshold Bergeser." },
  { "en": "Apa Itu Time-Dependent Dielectric Breakdown?", "id": "Kerusakan Isolator Gerbang." },
  { "en": "Apa Itu Sirkuit Bandgap Reference?", "id": "Sumber Tegangan Stabil." },
  { "en": "Bagaimana Suhu Mempengaruhi Bandgap Reference?", "id": "Hampir Tidak Berpengaruh." },
  { "en": "Apa Itu Current-Steering Dac?", "id": "Dac Berbasis Sumber Arus." },
  { "en": "Apa Itu Resistor-String Dac?", "id": "Dac Berbasis Pembagi Tegangan." },
  { "en": "Apa Itu Flash Adc Cmos?", "id": "Adc Paralel Cepat." },
  { "en": "Apa Kerugian Dari Flash Adc?", "id": "Membutuhkan Banyak Komparator." },
  { "en": "Apa Itu Successive-Approximation-Register Adc?", "id": "Adc Efisiensi Tinggi." },
  { "en": "Apa Itu Sigma-Delta Adc?", "id": "Adc Resolusi Tinggi." },
  { "en": "Apa Itu Oversampling Dalam Adc?", "id": "Sampling Diatas Nyquist." },
  { "en": "Apa Itu Noise Shaping Technique?", "id": "Memindahkan Derau Frekuensi." },
  { "en": "Apa Itu Sirkuit Komparator Cmos?", "id": "Membandingkan Dua Tegangan." },
  { "en": "Apa Itu Sirkuit Sample-And-Hold?", "id": "Mencuplik Sinyal Analog." },
  { "en": "Apa Itu Through-Silicon Via (Tsv)?", "id": "Koneksi Vertikal Antar Chip." },
  { "en": "Apa Keuntungan Teknologi 3d-Ic?", "id": "Kepadatan Integrasi Tinggi." },
  { "en": "Apa Itu Substrat Doping Gradasi?", "id": "Konsentrasi Dopant Bervariasi." },
  { "en": "Apa Itu Efek Doping Retrograde?", "id": "Mengurangi Efek Kanal Pendek." },
  { "en": "Apa Itu Silisida Dalam Kontak?", "id": "Mengurangi Resistansi Kontak." },
  { "en": "Bahan Apa Untuk Proses Silisida?", "id": "Titanium Atau Kobalt." },
  { "en": "Apa Itu Shallow Trench Isolation?", "id": "Mengisolasi Perangkat Transistor." },
  { "en": "Apa Keuntungan Dari Metode Sti?", "id": "Meningkatkan Kepadatan Perangkat." },
  { "en": "Apa Itu Local Oxidation Of Silicon?", "id": "Metode Isolasi Lama." },
  { "en": "Apa Itu Masalah Bird's Beak?", "id": "Oksida Tumbuh Menyamping." },
  { "en": "Apa Itu Guard Ring Cmos?", "id": "Struktur Pencegah Latch-Up." },
  { "en": "Bagaimana Guard Ring Mencegah Latch-Up?", "id": "Menangkap Pembawa Minoritas." },
  { "en": "Apa Itu Critical Dimension Cmos?", "id": "Ukuran Fitur Terkecil." },
  { "en": "Apa Itu Optical Proximity Correction?", "id": "Memperbaiki Distorsi Litografi." },
  { "en": "Apa Itu Phase-Shift Mask?", "id": "Meningkatkan Resolusi Pencetakan." },
  { "en": "Apa Itu Yield Ramalan Model?", "id": "Memprediksi Hasil Produksi." },
  { "en": "Apa Itu Body-Biasing Technique?", "id": "Mengubah Tegangan Substrat." },
  { "en": "Apa Tujuan Dari Body-Biasing?", "id": "Mengontrol Tegangan Threshold." },
  { "en": "Apa Itu Forward Body-Biasing?", "id": "Mengurangi Tegangan Threshold." },
  { "en": "Apa Itu Reverse Body-Biasing?", "id": "Meningkatkan Tegangan Threshold." },
  { "en": "Apa Itu Sirkuit Rf Cmos?", "id": "Cmos Frekuensi Radio." },
  { "en": "Apa Itu Low Noise Amplifier?", "id": "Penguat Sinyal Lemah." },
  { "en": "Apa Fungsi Utama Sebuah Lna?", "id": "Memperkuat Sinyal Diterima." },
  { "en": "Apa Itu Mixer Dalam Rf?", "id": "Mengubah Frekuensi Sinyal." },
  { "en": "Apa Itu Induktor Spiral On-Chip?", "id": "Induktor Dibuat Di Chip." },
  { "en": "Apa Itu Faktor Kualitas Induktor?", "id": "Ukuran Efisiensi Induktor." },
  { "en": "Apa Itu Kapasitor Metal-Insulator-Metal?", "id": "Kapasitor Presisi Tinggi." },
  { "en": "Apa Itu System-On-A-Chip (Soc)?", "id": "Sistem Lengkap Satu Chip." },
  { "en": "Apa Itu Blok Intellectual Property?", "id": "Komponen Desain Siap Pakai." },
  { "en": "Apa Itu Network-On-Chip (Noc)?", "id": "Infrastruktur Komunikasi Soc." },
  { "en": "Apa Itu Dynamic Voltage Scaling?", "id": "Mengubah Tegangan Suplai." },
  { "en": "Apa Itu Dynamic Frequency Scaling?", "id": "Mengubah Frekuensi Clock." },
  { "en": "Apa Tujuan Utama Teknik Dvfs?", "id": "Menghemat Energi Baterai." },
  { "en": "Apa Itu Multi-Vt Cmos?", "id": "Transistor Berbeda Threshold." },
  { "en": "Mengapa Multi-Vt Digunakan?", "id": "Optimasi Daya Kecepatan." },
  { "en": "Apa Itu Transistor High-Vt?", "id": "Kebocoran Rendah Lambat." },
  { "en": "Apa Itu Transistor Low-Vt?", "id": "Kebocoran Tinggi Cepat." },
  { "en": "Apa Itu Stress Migration Cmos?", "id": "Perpindahan Atom Akibat Stres." },
  { "en": "Apa Itu Positive-Bias Temperature Instability?", "id": "Degradasi Transistor Nmos." },
  { "en": "Apa Itu Chip-Scale Package (Csp)?", "id": "Ukuran Paket Seukuran Chip." },
  { "en": "Apa Itu System-In-Package (Sip)?", "id": "Beberapa Chip Satu Paket." },
  { "en": "Apa Itu Flip-Chip Bonding?", "id": "Metode Koneksi Chip." },
  { "en": "Apa Itu Underfill Material Csp?", "id": "Melindungi Sambungan Solder." },
  { "en": "Apa Itu Crosstalk Antar Sinyal?", "id": "Interferensi Antar Jalur." },
  { "en": "Bagaimana Cara Mengurangi Efek Crosstalk?", "id": "Jaga Jarak Antar Jalur." },
  { "en": "Apa Itu Ground Bounce Noise?", "id": "Fluktuasi Tegangan Ground." },
  { "en": "Apa Penyebab Utama Ground Bounce?", "id": "Induktansi Jalur Ground." },
  { "en": "Apa Itu Dioda Proteksi Esd?", "id": "Menyalurkan Arus Esd." },
  { "en": "Apa Itu Silicon Controlled Rectifier?", "id": "Struktur Proteksi Esd." },
  { "en": "Apa Itu Human Body Model?", "id": "Model Uji Esd." },
  { "en": "Apa Itu Charged Device Model?", "id": "Model Uji Lainnya." },
  { "en": "Apa Itu Efek Terowongan Kuantum?", "id": "Partikel Menembus Penghalang." },
  { "en": "Kapan Efek Terowongan Menjadi Signifikan?", "id": "Saat Oksida Tipis." },
  { "en": "Apa Itu Kuantisasi Energi Level?", "id": "Level Energi Diskrit." },
  { "en": "Apa Itu Desain Tahan Variasi?", "id": "Desain Andal Variasi Proses." },
  { "en": "Apa Itu Analisis Monte Carlo?", "id": "Simulasi Statistik Sirkuit." },
  { "en": "Apa Itu Finfet Double-Gate?", "id": "Gerbang Di Dua Sisi." },
  { "en": "Apa Itu Finfet Tri-Gate?", "id": "Gerbang Di Tiga Sisi." },
  { "en": "Apa Itu Gate-All-Around Fet?", "id": "Gerbang Mengelilingi Saluran." },
  { "en": "Apa Keuntungan Utama Arsitektur Gaa?", "id": "Kontrol Gerbang Maksimal." },
  { "en": "Apa Itu Sirkuit Adiabatik Cmos?", "id": "Sirkuit Pemulihan Energi." },
  { "en": "Bagaimana Sirkuit Adiabatik Menghemat Daya?", "id": "Mendaur Ulang Muatan." },
  { "en": "Apa Itu Logika Reversibel Cmos?", "id": "Komputasi Tanpa Kehilangan Informasi." },
  { "en": "Apa Itu Tunnel Fet (Tfet)?", "id": "Transistor Berbasis Terowongan." },
  { "en": "Apa Potensi Keuntungan Dari Tfet?", "id": "Tegangan Operasi Rendah." },
  { "en": "Apa Itu Layout Driven Design?", "id": "Tata Letak Mempengaruhi Desain." },
  { "en": "Apa Itu Lithography-Friendly Design?", "id": "Desain Mudah Diproduksi." },
  { "en": "Apa Itu Redaman (Damping) Sinyal?", "id": "Pengurangan Amplitudo Sinyal." },
  { "en": "Apa Itu Impedansi Karakteristik Jalur?", "id": "Impedansi Jalur Transmisi." },
  { "en": "Mengapa Perlu Pencocokan Impedansi?", "id": "Mencegah Pantulan Sinyal." },
  { "en": "Apa Itu Diagram Mata (Eye Diagram)?", "id": "Ukuran Kualitas Sinyal." },
  { "en": "Apa Yang Diwakili Mata Terbuka?", "id": "Sinyal Dengan Derau Rendah." },
  { "en": "Apa Itu Sirkuit Delay-Locked Loop?", "id": "Sinkronisasi Fasa Sinyal." },
  { "en": "Apa Beda Dll Dengan Pll?", "id": "Tidak Mengalikan Frekuensi." },
  { "en": "Apa Itu Inter-Symbol Interference (Isi)?", "id": "Tumpang Tindih Simbol." },
  { "en": "Apa Itu Teknik Pre-Emphasis Sinyal?", "id": "Meningkatkan Komponen Frekuensi Tinggi." },
  { "en": "Apa Itu Teknik Equalization Sinyal?", "id": "Mengkompensasi Distorsi Saluran." },
  { "en": "Apa Itu Gerbang C-Element Muller?", "id": "Elemen Sirkuit Asinkron." },
  { "en": "Apa Itu Metastabilitas Dalam Flip-Flop?", "id": "Keadaan Output Tidak Stabil." },
  { "en": "Kapan Metastabilitas Bisa Terjadi?", "id": "Pelanggaran Waktu Setup-Hold." },
  { "en": "Apa Itu Mean Time Between Failures?", "id": "Ukuran Keandalan Sistem." },
  { "en": "Apa Itu Sirkuit Sinkronisasi Cmos?", "id": "Mengurangi Risiko Metastabilitas." },
  { "en": "Apa Itu Desain Toleran Kesalahan?", "id": "Sistem Tetap Berfungsi." },
  { "en": "Apa Itu Redundansi Tiga Modular?", "id": "Tiga Sistem Identik." },
  { "en": "Apa Itu Logic Built-In Self-Test?", "id": "Pengujian Logika Internal." },
  { "en": "Apa Itu Pattern Generator Lfsr?", "id": "Pembangkit Pola Uji." },
  { "en": "Apa Itu Signature Analyzer Cmos?", "id": "Meringkas Respon Uji." },
  { "en": "Apa Itu Bathtub Curve Keandalan?", "id": "Grafik Tingkat Kegagalan." },
  { "en": "Apa Itu Fase Infant Mortality?", "id": "Kegagalan Awal Produk." },
  { "en": "Apa Itu Fase Wear-Out?", "id": "Kegagalan Akhir Usia." },
  { "en": "Apa Itu Analisis Stres Termal?", "id": "Simulasi Efek Suhu." },
  { "en": "Apa Itu Power Delivery Network?", "id": "Jaringan Distribusi Daya." },
  { "en": "Apa Itu Analisis Integritas Daya?", "id": "Memastikan Suplai Daya Stabil." },
  { "en": "Apa Itu Desain Pustaka Memori?", "id": "Pembuatan Blok Memori." },
  { "en": "Apa Itu Memory Compiler Cmos?", "id": "Alat Pembuat Memori." },
  { "en": "Apa Itu Sense Amplifier Tipe Latch?", "id": "Penguat Dengan Umpan Balik." },
  { "en": "Apa Itu Sirkuit Pre-Charge?", "id": "Mengatur Tegangan Awal." },
  { "en": "Apa Itu Bit-Line Dalam Memori?", "id": "Jalur Data Kolom." },
  { "en": "Apa Itu Word-Line Dalam Memori?", "id": "Jalur Aktivasi Baris." },
  { "en": "Apa Itu Efek Kapasitansi Miller?", "id": "Peningkatan Kapasitansi Input." },
  { "en": "Bagaimana Efek Miller Mempengaruhi Penguat?", "id": "Mengurangi Bandwidth Frekuensi." },
  { "en": "Apa Itu Topologi Penguat Cascode?", "id": "Meningkatkan Gain Penguatan." },
  { "en": "Apa Keuntungan Penguat Cascode Cmos?", "id": "Mengurangi Efek Miller." },
  { "en": "Apa Itu Penguat Common-Source Cmos?", "id": "Topologi Penguat Dasar." },
  { "en": "Apa Itu Penguat Common-Drain Cmos?", "id": "Disebut Juga Source Follower." },
  { "en": "Apa Itu Penguat Common-Gate Cmos?", "id": "Buffer Arus Baik." },
  { "en": "Apa Itu Sirkuit Gilbert Cell Mixer?", "id": "Mixer Pengali Empat Kuadran." },
  { "en": "Apa Itu Perangkat Pasif Cmos?", "id": "Resistor Kapasitor Induktor." },
  { "en": "Apa Itu Resistor Polysilicon Cmos?", "id": "Resistor Dibuat Dari Poly." },
  { "en": "Apa Itu Efek Skin Frekuensi Tinggi?", "id": "Arus Mengalir Di Permukaan." },
  { "en": "Apa Itu Substrate Noise Coupling?", "id": "Derau Menyebar Lewat Substrat." },
  { "en": "Bagaimana Cara Mengurangi Substrate Noise?", "id": "Gunakan Guard Ring Substrat." },
  { "en": "Apa Itu Verilog-A Dalam Desain?", "id": "Bahasa Pemodelan Analog." },
  { "en": "Apa Itu Simulasi Mixed-Signal?", "id": "Simulasi Analog Digital Bersama." },
  { "en": "Apa Itu Figure Of Merit?", "id": "Ukuran Kinerja Sirkuit." },
  { "en": "Apa Itu Teknologi Cmos Fotonik?", "id": "Integrasi Cahaya Silikon." },
  { "en": "Apa Itu Modulator Optik Cmos?", "id": "Mengubah Sinyal Listrik Cahaya." },
  { "en": "Apa Itu Diagram Pita Energi?", "id": "Visualisasi Energi Elektron." },
  { "en": "Apa Itu Level Energi Fermi?", "id": "Tingkat Energi Elektron." },
  { "en": "Apa Itu Hamburan Pembawa Muatan?", "id": "Tabrakan Elektron Lubang." },
  { "en": "Apa Dampak Hamburan Pada Mobilitas?", "id": "Mengurangi Mobilitas Pembawa." },
  { "en": "Apa Itu Magnetoresistive Random-Access Memory?", "id": "Memori Berbasis Spin." },
  { "en": "Apa Itu Ferroelectric Random-Access Memory?", "id": "Memori Berbasis Polarisasi." },
  { "en": "Apa Itu Resistive Random-Access Memory?", "id": "Memori Berbasis Resistansi." },
  { "en": "Apa Itu Memori Phase-Change?", "id": "Memori Berbasis Fasa." },
  { "en": "Apa Itu Desain Untuk Manufakturabilitas?", "id": "Desain Mudah Diproduksi." },
  { "en": "Apa Itu Analisis Titik Panas?", "id": "Mencari Area Sulit Cetak." },
  { "en": "Apa Itu Pengisian Slot Dummy?", "id": "Menjaga Kepadatan Pola." },
  { "en": "Apa Itu Sensor Suhu Cmos?", "id": "Mengukur Suhu Chip." },
  { "en": "Apa Itu Sensor Tekanan Cmos?", "id": "Mengukur Tekanan Fisik." },
  { "en": "Apa Itu Bio-Cmos Sensor?", "id": "Sensor Untuk Aplikasi Biologis." },
  { "en": "Apa Itu Physical Unclonable Function?", "id": "Sidik Jari Fisik Chip." },
  { "en": "Apa Fungsi Utama Dari Puf?", "id": "Untuk Keamanan Kriptografi." },
  { "en": "Apa Itu Trojan Perangkat Keras?", "id": "Sirkuit Jahat Tersembunyi." },
  { "en": "Apa Itu Interkoneksi Optik On-Chip?", "id": "Menggunakan Cahaya Untuk Data." },
  { "en": "Apa Itu Interkoneksi Karbon Nanotube?", "id": "Material Interkoneksi Masa Depan." },
  { "en": "Apa Itu Integrasi Heterogen Cmos?", "id": "Menggabungkan Teknologi Berbeda." },
  { "en": "Apa Contoh Integrasi Heterogen?", "id": "Cmos Dengan Galium Nitrida." },
  { "en": "Apa Itu Litografi Komputasional?", "id": "Simulasi Proses Litografi." },
  { "en": "Apa Itu Model Perangkat Bsim?", "id": "Model Transistor Standar Industri." },
  { "en": "Apa Itu Verifikasi Ekuivalensi Logika?", "id": "Membandingkan Dua Desain." },
  { "en": "Apa Itu Sirkuit Penjumlah (Adder)?", "id": "Melakukan Operasi Penjumlahan." },
  { "en": "Apa Itu Sirkuit Pengali (Multiplier)?", "id": "Melakukan Operasi Perkalian." },
  { "en": "Apa Itu Sirkuit Barrel Shifter?", "id": "Menggeser Bit Data." },
  { "en": "Apa Itu Arithmetic Logic Unit?", "id": "Unit Komputasi Prosesor." },
  { "en": "Apa Itu Finite State Machine?", "id": "Model Komputasi Sekuensial." },
  { "en": "Apa Itu Keadaan Dalam Fsm?", "id": "Representasi Memori Sistem." },
  { "en": "Apa Itu Sirkuit Detektor Tepi?", "id": "Mendeteksi Transisi Sinyal." },
  { "en": "Apa Itu One-Hot Encoding?", "id": "Metode Representasi Keadaan." },
  { "en": "Apa Itu Gray Code Counter?", "id": "Pencacah Urutan Khusus." },
  { "en": "Apa Itu Efek Kirk Transistor?", "id": "Perluasan Daerah Basis." },
  { "en": "Apa Itu Daerah Pinch-Off?", "id": "Titik Awal Saturasi." },
  { "en": "Apa Itu Arus Bocor Drain-Induced?", "id": "Kebocoran Dekat Drain." },
  { "en": "Apa Itu Arus Bocor Band-To-Band?", "id": "Terowongan Antar Pita." },
  { "en": "Apa Itu Tegangan Early Transistor?", "id": "Parameter Modulasi Kanal." },
  { "en": "Apa Itu Model Ebers-Moll?", "id": "Model Transistor Bipolar." },
  { "en": "Apa Itu Model Gummel-Poon?", "id": "Model Bipolar Lengkap." },
  { "en": "Apa Itu Non-Volatile Memory Express?", "id": "Protokol Akses Memori Cepat." },
  { "en": "Apa Itu Sirkuit Konverter Muatan?", "id": "Pembangkit Tegangan Internal." },
  { "en": "Apa Itu Topologi Doubler Tegangan?", "id": "Menggandakan Tegangan Input." },
  { "en": "Apa Itu Teknik Bootstrapping Cmos?", "id": "Meningkatkan Tegangan Gerbang." },
  { "en": "Apa Manfaat Dari Bootstrapping?", "id": "Mengurangi Resistansi Transistor." },
  { "en": "Apa Itu Sirkuit Power-On Reset?", "id": "Inisialisasi Sistem Awal." },
  { "en": "Apa Fungsi Sirkuit Brown-Out?", "id": "Mendeteksi Tegangan Rendah." },
  { "en": "Apa Itu Sirkuit Watchdog Timer?", "id": "Mencegah Sistem Hang." },
  { "en": "Apa Itu Library Characterization?", "id": "Proses Pengukuran Sel." },
  { "en": "Apa Itu Timing Arc Pustaka?", "id": "Informasi Penundaan Sel." },
  { "en": "Apa Itu Power Arc Pustaka?", "id": "Informasi Daya Sel." },
  { "en": "Apa Itu Noise Arc Pustaka?", "id": "Informasi Derau Sel." },
  { "en": "Apa Itu Desain Berbasis Platform?", "id": "Menggunakan Arsitektur Terdefinisi." },
  { "en": "Apa Itu Application-Specific Integrated Circuit?", "id": "Chip Untuk Tugas Spesifik." },
  { "en": "Apa Beda Asic Dan Fpga?", "id": "Asic Tetap Fpga Diprogram." },
  { "en": "Apa Itu Field-Programmable Gate Array?", "id": "Sirkuit Logika Diprogram." },
  { "en": "Apa Itu Look-Up Table Fpga?", "id": "Elemen Logika Dasar." },
  { "en": "Apa Itu Configurable Logic Block?", "id": "Blok Logika Fpga." },
  { "en": "Apa Itu Soft-Core Processor?", "id": "Prosesor Diimplementasikan Di Fpga." },
  { "en": "Apa Itu Hard-Core Processor?", "id": "Prosesor Fisik Di Fpga." },
  { "en": "Apa Itu Material Substrat Soi?", "id": "Silikon Oksida Terkubur." },
  { "en": "Apa Itu Fully Depleted Soi?", "id": "Kanal Sepenuhnya Habis." },
  { "en": "Apa Itu Partially Depleted Soi?", "id": "Kanal Sebagian Habis." },
  { "en": "Apa Itu Floating Body Effect?", "id": "Efek Di Sirkuit Soi." },
  { "en": "Apa Itu Desain Tahan Radiasi?", "id": "Desain Keras Radiasi." },
  { "en": "Apa Itu Teknik Layout Annular?", "id": "Layout Transistor Melingkar." },
  { "en": "Apa Itu Wafer-Level Chip-Scale Package?", "id": "Pengemasan Di Level Wafer." },
  { "en": "Apa Itu Interposer Dalam Kemasan?", "id": "Antarmuka Koneksi Antar Chip." },
  { "en": "Apa Itu Integrasi Monolitik 3d?", "id": "Menumpuk Lapisan Sirkuit." },
  { "en": "Apa Itu Sirkuit Penerima Optik?", "id": "Mengubah Cahaya Ke Listrik." },
  { "en": "Apa Itu Fotodetektor Germanium Cmos?", "id": "Sensor Cahaya Terintegrasi." },
  { "en": "Apa Itu Efek Piezoelektrik Cmos?", "id": "Stres Menghasilkan Tegangan." },
  { "en": "Apa Itu Microelectromechanical Systems (Mems)?", "id": "Sistem Mekanis Mikro." },
  { "en": "Bagaimana Mems Terintegrasi Dengan Cmos?", "id": "Sensor Aktuator Cerdas." },
  { "en": "Apa Itu Resonator Mems Cmos?", "id": "Elemen Pewaktu Frekuensi." },
  { "en": "Apa Itu Time-To-Digital Converter?", "id": "Mengukur Interval Waktu." },
  { "en": "Apa Itu All-Digital Pll?", "id": "Pll Tanpa Komponen Analog." },
  { "en": "Apa Itu Sirkuit Logika Nmos?", "id": "Hanya Menggunakan Transistor Nmos." },
  { "en": "Apa Kerugian Logika Nmos Murni?", "id": "Disipasi Daya Statis." },
  { "en": "Apa Itu Sirkuit Logika Pmos?", "id": "Hanya Menggunakan Transistor Pmos." },
  { "en": "Siapa Penemu Efek Medan Transistor?", "id": "Julius Edgar Lilienfeld." },
  { "en": "Siapa Yang Membuat Mosfet Praktis Pertama?", "id": "Dawon Kahng Bell Labs." },
  { "en": "Tahun Berapa Cmos Ditemukan?", "id": "Tahun Seribu Sembilan Ratus Enam Puluh Tiga." },
  { "en": "Siapa Penemu Teknologi Cmos?", "id": "Frank Wanlass Fairchild." },
  { "en": "Apa Aplikasi Awal Teknologi Cmos?", "id": "Kalkulator Jam Tangan." },
  { "en": "Apa Itu Aturan Desain N-Well?", "id": "Aturan Jarak Sumur-N." },
  { "en": "Apa Itu Antenna Ratio Rule?", "id": "Aturan Pencegahan Kerusakan Gerbang." },
  { "en": "Apa Itu Chemical Etching Cmos?", "id": "Proses Etsa Menggunakan Cairan." },
  { "en": "Apa Itu Reactive-Ion Etching?", "id": "Etsa Plasma Anisotropik." },
  { "en": "Apa Itu Anisotropik Dalam Etsa?", "id": "Etsa Dalam Satu Arah." },
  { "en": "Apa Itu Etsa Isotropik?", "id": "Etsa Ke Segala Arah." },
  { "en": "Apa Itu Wafer Silikon Cmos?", "id": "Dasar Pembuatan Chip." },
  { "en": "Apa Itu Ingot Kristal Silikon?", "id": "Bahan Awal Wafer." },
  { "en": "Apa Itu Proses Czochralski?", "id": "Metode Penumbuhan Kristal." },
  { "en": "Apa Itu Epitaksi Dalam Fabrikasi?", "id": "Penumbuhan Lapisan Kristal." },
  { "en": "Apa Itu Atomic Layer Deposition?", "id": "Deposisi Lapisan Per Atom." },
  { "en": "Apa Itu Physical Vapor Deposition?", "id": "Deposisi Menggunakan Plasma." },
  { "en": "Apa Itu Proses Damascene Tembaga?", "id": "Proses Pengisian Celah." },
  { "en": "Apa Itu Degradasi Mobilitas Efektif?", "id": "Penurunan Mobilitas Dekat Permukaan." },
  { "en": "Apa Itu Gate-Induced Drain Leakage?", "id": "Kebocoran Akibat Medan Tinggi." },
  { "en": "Apa Itu Efek Quantum Confinement?", "id": "Pembatasan Gerakan Elektron." },
  { "en": "Apa Itu Titik Intersep Orde Tiga?", "id": "Ukuran Linieritas Sirkuit." },
  { "en": "Apa Itu Noise Figure Sirkuit Rf?", "id": "Ukuran Degradasi Derau." },
  { "en": "Apa Itu Derau Fasa Osilator?", "id": "Ketidakstabilan Frekuensi Jangka Pendek." },
  { "en": "Apa Itu Setup Time Slack?", "id": "Margin Waktu Setup." },
  { "en": "Apa Itu Hold Time Slack?", "id": "Margin Waktu Hold." },
  { "en": "Apa Itu Analisis Jalur Kritis?", "id": "Mencari Jalur Terlambat." },
  { "en": "Apa Itu Technology Mapping Sintesis?", "id": "Memetakan Gerbang Ke Sel." },
  { "en": "Apa Itu Clock Domain Crossing?", "id": "Sinyal Antar Domain Clock." },
  { "en": "Apa Masalah Utama Pada Cdc?", "id": "Risiko Tinggi Metastabilitas." },
  { "en": "Apa Itu Retention Register Cmos?", "id": "Menyimpan Keadaan Saat Tidur." },
  { "en": "Apa Itu Desain Multi-Supply Voltage?", "id": "Beberapa Level Tegangan Suplai." },
  { "en": "Apa Itu Memory Built-In Self-Test?", "id": "Pengujian Mandiri Memori." },
  { "en": "Apa Itu Model Kesalahan Stuck-At?", "id": "Asumsi Jalur Terjebak." },
  { "en": "Apa Itu Model Kesalahan Transisi?", "id": "Asumsi Transisi Lambat." },
  { "en": "Apa Contoh Bahan Dielektrik High-K?", "id": "Bahan Hafnium Oksida." },
  { "en": "Apa Itu Teknik Rekayasa Regangan?", "id": "Meningkatkan Mobilitas Pembawa." },
  { "en": "Bagaimana Silikon-Germanium Menciptakan Regangan?", "id": "Perbedaan Jarak Atom." },
  { "en": "Apa Itu Kawat Bonding Emas?", "id": "Koneksi Chip Ke Paket." },
  { "en": "Apa Itu Lead Frame Kemasan?", "id": "Kerangka Logam Kaki Chip." },
  { "en": "Bagaimana Shielding Mengurangi Crosstalk?", "id": "Menyisipkan Jalur Ground." },
  { "en": "Apa Itu Spintronics Berbasis Cmos?", "id": "Elektronik Berbasis Spin." },
  { "en": "Apa Itu Komputasi Neuromorfik Cmos?", "id": "Meniru Arsitektur Otak." },
  { "en": "Apa Itu Sirkuit Synapse Cmos?", "id": "Meniru Koneksi Saraf." },
  { "en": "Apa Itu Sirkuit Neuron Cmos?", "id": "Meniru Sel Saraf." },
  { "en": "Apa Itu Arus Avalanche Breakdown?", "id": "Arus Akibat Ionisasi." },
  { "en": "Apa Itu Arus Zener Breakdown?", "id": "Arus Akibat Medan Kuantum." },
  { "en": "Apa Itu Doping Tipe-N Cmos?", "id": "Menambahkan Elektron Donor." },
  { "en": "Apa Contoh Dopant Tipe-N?", "id": "Fosfor Atau Arsenik." },
  { "en": "Apa Itu Doping Tipe-P Cmos?", "id": "Menambahkan Lubang Akseptor." },
  { "en": "Apa Contoh Dopant Tipe-P?", "id": "Boron Atau Galium." },
  { "en": "Apa Itu Daerah Deplesi Dioda?", "id": "Daerah Tanpa Pembawa." },
  { "en": "Apa Itu Tegangan Built-In Dioda?", "id": "Potensial Bawaan Sambungan." },
  { "en": "Apa Itu Reverse Bias Dioda?", "id": "Tidak Menghantarkan Arus." },
  { "en": "Apa Itu Forward Bias Dioda?", "id": "Dapat Menghantarkan Arus." },
  { "en": "Apa Itu Efek Saluran Buried?", "id": "Kanal Terbentuk Di Bawah." },
  { "en": "Apa Itu Scaling Tegangan Konstan?", "id": "Tegangan Suplai Tetap." },
  { "en": "Apa Itu Scaling Tegangan Penuh?", "id": "Semua Dimensi Diskalakan." },
  { "en": "Apa Itu Desain Rasio Beta?", "id": "Rasio Transkonduktansi Driver-Load." },
  { "en": "Apa Dampak Rasio Beta Salah?", "id": "Level Logika Buruk." },
  { "en": "Apa Itu Critical Path Analysis?", "id": "Analisis Jalur Terpanjang." },
  { "en": "Apa Itu False Path Analysis?", "id": "Jalur Logika Tidak Mungkin." },
  { "en": "Apa Itu Multi-Cycle Path?", "id": "Jalur Dengan Waktu Ekstra." },
  { "en": "Apa Itu On-Chip Variation (Ocv)?", "id": "Variasi Dalam Satu Chip." },
  { "en": "Apa Itu Wire Load Model?", "id": "Model Estimasi Interkoneksi." },
  { "en": "Apa Itu Zero Wire Load Model?", "id": "Asumsi Interkoneksi Ideal." },
  { "en": "Apa Itu Buffer Insertion Cmos?", "id": "Memperbaiki Waktu Sinyal." },
  { "en": "Apa Itu Clone Sizing Cmos?", "id": "Duplikasi Sel Penggerak." },
  { "en": "Apa Itu Power Integrity Analysis?", "id": "Analisis Kualitas Daya." },
  { "en": "Apa Itu Elektromigrasi Pada Vias?", "id": "Kelemahan Koneksi Vertikal." },
  { "en": "Apa Itu Thermal Cycling Cmos?", "id": "Perubahan Suhu Berulang." },
  { "en": "Apa Itu Failure In Time (Fit)?", "id": "Ukuran Tingkat Kegagalan." },
  { "en": "Apa Itu Gerbang Logika Epl?", "id": "Logika Pass-Gate Dioda." },
  { "en": "Apa Itu Logika Non-Volatile?", "id": "Menyimpan Keadaan Tanpa Daya." },
  { "en": "Apa Itu In-Situ Monitoring?", "id": "Pemantauan Proses Real-Time." },
  { "en": "Apa Itu Metrologi Wafer Cmos?", "id": "Pengukuran Dimensi Kritis." },
  { "en": "Apa Itu Resist Fotokimia Cmos?", "id": "Material Sensitif Cahaya." },
  { "en": "Apa Itu Resist Positif Fotokimia?", "id": "Area Terekspos Larut." },
  { "en": "Apa Itu Resist Negatif Fotokimia?", "id": "Area Terekspos Mengeras." },
  { "en": "Apa Itu Stepper Dalam Litografi?", "id": "Mesin Pencetak Pola." },
  { "en": "Apa Itu Reticle Atau Photomask?", "id": "Cetakan Pola Sirkuit." },
  { "en": "Apa Itu Pellicle Pada Mask?", "id": "Melindungi Mask Dari Debu." },
  { "en": "Apa Itu Yield Sistematik Cmos?", "id": "Kehilangan Akibat Desain." },
  { "en": "Apa Itu Yield Acak Cmos?", "id": "Kehilangan Akibat Cacat." },
  { "en": "Apa Itu At-Speed Scan Testing?", "id": "Pengujian Pada Kecepatan Operasi." },
  { "en": "Apa Itu Boundary Scan Testing?", "id": "Pengujian Koneksi Pin." },
  { "en": "Apa Itu Standar Jtag Ieee?", "id": "Standar Untuk Boundary Scan." },
  { "en": "Apa Itu Test Access Port?", "id": "Antarmuka Untuk Pengujian." },
  { "en": "Apa Itu Sirkuit Kunci Digital?", "id": "Kunci Aman Berbasis Puf." },
  { "en": "Apa Itu Serangan Side-Channel?", "id": "Serangan Berbasis Informasi Fisik." },
  { "en": "Apa Contoh Serangan Side-Channel?", "id": "Analisis Konsumsi Daya." },
  { "en": "Apa Itu Countermeasure Terhadap Serangan?", "id": "Teknik Melindungi Sirkuit." },
  { "en": "Apa Itu Masking Dalam Kriptografi?", "id": "Menyembunyikan Data Dengan Derau." },
  { "en": "Apa Itu Teknologi Memristor Cmos?", "id": "Resistor Dengan Memori." },
  { "en": "Apa Potensi Aplikasi Memristor?", "id": "Komputasi Dalam Memori." },
  { "en": "Apa Itu Cmos Sub-Threshold?", "id": "Operasi Pada Tegangan Rendah." },
  { "en": "Apa Keuntungan Cmos Sub-Threshold?", "id": "Konsumsi Daya Ekstrem Rendah." },
  { "en": "Apa Kerugian Cmos Sub-Threshold?", "id": "Sangat Lambat Rentan Variasi." },
  { "en": "Apa Itu Design Technology Co-Optimization?", "id": "Optimasi Desain Proses Bersama." },
  { "en": "Apa Itu Efek Kedekatan (Proximity Effect)?", "id": "Fitur Berdekatan Berinteraksi." },
  { "en": "Apa Itu Resolusi Enhancing Techniques?", "id": "Teknik Perbaikan Resolusi." },
  { "en": "Apa Itu Silikon Amorf Cmos?", "id": "Silikon Tanpa Struktur Kristal." },
  { "en": "Apa Itu Silikon Polikristalin Cmos?", "id": "Gabungan Butiran Kristal Kecil." },
  { "en": "Apa Itu Perangkat Cmos Fleksibel?", "id": "Sirkuit Pada Substrat Lentur." },
  { "en": "Apa Itu Elektronik Organik Cmos?", "id": "Semikonduktor Berbasis Karbon." },
  { "en": "Apa Itu Transistor Terowongan Grafena?", "id": "Transistor Berbasis Grafena." },
  { "en": "Apa Itu Sirkuit Terpadu Fotonik?", "id": "Integrasi Komponen Optik." },
  { "en": "Apa Itu Waveguide Silikon Fotonik?", "id": "Pemandu Gelombang Cahaya." },
  { "en": "Apa Itu Ring Resonator Fotonik?", "id": "Filter Atau Saklar Optik." },
  { "en": "Apa Itu Gerbang Logika Optik?", "id": "Logika Menggunakan Sinyal Cahaya." },
  { "en": "Apa Itu Interposer Kaca Cmos?", "id": "Interposer Performa Tinggi." },
  { "en": "Apa Itu Algoritma Floorplanning Cmos?", "id": "Penempatan Blok Otomatis." },
  { "en": "Apa Itu Algoritma Maze Routing?", "id": "Pencarian Jalur Koneksi." },
  { "en": "Apa Itu Verifikasi Formal Properti?", "id": "Pembuktian Sifat Desain." },
  { "en": "Apa Itu Yield Limiter Cmos?", "id": "Penyebab Utama Kegagalan." },
  { "en": "Apa Itu Process Control Monitor?", "id": "Struktur Uji Di Wafer." },
  { "en": "Apa Fungsi Utama Struktur Pcm?", "id": "Memantau Kesehatan Proses." },
  { "en": "Apa Itu Tata Letak Interdigitation?", "id": "Layout Jari Berselang-Seling." },
  { "en": "Tujuan Apa Dari Interdigitation?", "id": "Meningkatkan Pencocokan Perangkat." },
  { "en": "Apa Itu Perangkat Dummy Cmos?", "id": "Perangkat Tambahan Di Tepi." },
  { "en": "Mengapa Perangkat Dummy Digunakan?", "id": "Mengurangi Efek Tepi." },
  { "en": "Apa Itu Impedansi Jaringan PdN?", "id": "Impedansi Jaringan Daya." },
  { "en": "Apa Itu Target Impedansi PdN?", "id": "Impedansi Maksimum Diijinkan." },
  { "en": "Apa Itu Integrasi Chiplet 2.5d?", "id": "Chiplet Di Atas Interposer." },
  { "en": "Apa Itu Fan-Out Wafer-Level Packaging?", "id": "Teknik Pengemasan Canggih." },
  { "en": "Apa Itu Cmos Suhu Tinggi?", "id": "Operasi Di Atas 125°c." },
  { "en": "Apa Itu Cmos Kriogenik?", "id": "Operasi Pada Suhu Rendah." },
  { "en": "Untuk Apa Cmos Kriogenik Digunakan?", "id": "Kontrol Komputer Kuantum." },
  { "en": "Apa Itu Efek Velocity Overshoot?", "id": "Elektron Melebihi Kecepatan." },
  { "en": "Apa Itu Proses Ionisasi Tumbukan?", "id": "Pembentukan Pasangan Elektron-Lubang." },
  { "en": "Apa Itu Efek Bipolar Parasitik?", "id": "Aktivasi Transistor Bjt." },
  { "en": "Apa Itu Logika Transistor-Transistor?", "id": "Keluarga Logika Bipolar." },
  { "en": "Apa Itu Emitter-Coupled Logic?", "id": "Logika Bipolar Cepat." },
  { "en": "Mengapa Cmos Menggantikan Logika Bipolar?", "id": "Daya Jauh Lebih Rendah." },
  { "en": "Apa Itu Biaya Non-Recurring Engineering?", "id": "Biaya Desain Satu Kali." },
  { "en": "Apa Komponen Biaya Nre Terbesar?", "id": "Biaya Pembuatan Photomask." },
  { "en": "Apa Itu Optical Shrink Proses?", "id": "Pengecilan Desain Optik." },
  { "en": "Apa Itu Process Design Kit?", "id": "Informasi Proses Manufaktur." },
  { "en": "Apa Isi Dari Sebuah Pdk?", "id": "Model Transistor Aturan Desain." },
  { "en": "Apa Itu Glitch Dalam Sinyal?", "id": "Transisi Palsu Sesaat." },
  { "en": "Apa Penyebab Utama Glitch Logika?", "id": "Penundaan Jalur Berbeda." },
  { "en": "Apa Itu Sirkuit De-Glitching?", "id": "Filter Penghilang Glitch." },
  { "en": "Apa Itu Skew-Tolerant Domino Logic?", "id": "Domino Tahan Clock Skew." },
  { "en": "Apa Itu Logika Adiabatik Efisiensi Kuasi?", "id": "Logika Pemulihan Muatan." },
  { "en": "Apa Itu Arus Crowbar Cmos?", "id": "Arus Singkat Saat Transisi." },
  { "en": "Bagaimana Arus Crowbar Terjadi?", "id": "Nmos Pmos Menyala Bersamaan." },
  { "en": "Apa Itu Desain Full Adder?", "id": "Penjumlah Tiga Bit." },
  { "en": "Apa Itu Desain Half Adder?", "id": "Penjumlah Dua Bit." },
  { "en": "Apa Itu Ripple-Carry Adder?", "id": "Penjumlah Dengan Perambatan Carry." },
  { "en": "Apa Itu Carry-Lookahead Adder?", "id": "Penjumlah Dengan Carry Cepat." },
  { "en": "Apa Itu Pipeline Dalam Desain?", "id": "Membagi Tugas Menjadi Tahapan." },
  { "en": "Apa Manfaat Dari Teknik Pipeline?", "id": "Meningkatkan Throughput Sistem." },
  { "en": "Apa Itu Latency Dalam Pipeline?", "id": "Waktu Total Satu Tugas." },
  { "en": "Apa Itu Hazard Dalam Pipeline?", "id": "Kondisi Yang Menyebabkan Kesalahan." },
  { "en": "Apa Itu Data Hazard Pipeline?", "id": "Ketergantungan Data Antar Instruksi." },
  { "en": "Apa Itu Control Hazard Pipeline?", "id": "Masalah Dengan Instruksi Percabangan." },
  { "en": "Apa Itu Teknologi Tembaga Porositas Rendah?", "id": "Mengurangi Kapasitansi Interkoneksi." },
  { "en": "Apa Itu Self-Aligned Double Patterning?", "id": "Teknik Litografi Canggih." },
  { "en": "Apa Itu Directed Self-Assembly?", "id": "Metode Pembuatan Pola Nano." },
  { "en": "Apa Itu Transistor Karbon Nanotube?", "id": "Transistor Berbasis Cnt." },
  { "en": "Apa Keunggulan Transistor Cnt?", "id": "Potensi Kinerja Tinggi." },
  { "en": "Apa Itu Gerbang Logika Reconfigurable?", "id": "Fungsi Logika Dapat Berubah." },
  { "en": "Apa Itu Thermal-Aware Design?", "id": "Desain Memperhitungkan Panas." },
  { "en": "Apa Itu Analisis Hotspot Termal?", "id": "Identifikasi Area Panas." },
  { "en": "Apa Itu Manajemen Termal Dinamis?", "id": "Mengontrol Suhu Saat Operasi." },
  { "en": "Apa Itu Desain Toleran Proses?", "id": "Desain Tahan Variasi." },
  { "en": "Apa Itu Statistical Static Timing Analysis?", "id": "Analisis Waktu Statistik." },
  { "en": "Apa Itu Desain Berbasis Yield?", "id": "Desain Mengoptimalkan Yield." },
  { "en": "Apa Itu Optical Interconnect Cmos?", "id": "Komunikasi Cahaya Dalam Chip." },
  { "en": "Apa Itu Silicon Nanophotonics?", "id": "Perangkat Fotonik Skala Nano." },
  { "en": "Apa Itu Single-Electron Transistor?", "id": "Transistor Berbasis Satu Elektron." },
  { "en": "Apa Itu Teknologi Beyond Cmos?", "id": "Teknologi Penerus Cmos." },
  { "en": "Apa Itu Layout Compaction Cmos?", "id": "Proses Pengecilan Layout." },
  { "en": "Apa Itu Symbolic Layout Editor?", "id": "Editor Layout Abstrak." },
  { "en": "Apa Itu Pitch Dalam Layout?", "id": "Jarak Antar Fitur Berulang." },
  { "en": "Apa Itu Tiled Layout Cmos?", "id": "Layout Berbasis Ubin Berulang." },
  { "en": "Apa Itu Sirkuit Ternary Logic?", "id": "Logika Berbasis Tiga Nilai." },
  { "en": "Apa Itu Desain Berbasis Sel?", "id": "Desain Menggunakan Pustaka Sel." },
  { "en": "Apa Itu Sel Filler Cmos?", "id": "Sel Pengisi Ruang Kosong." },
  { "en": "Mengapa Sel Filler Digunakan?", "id": "Menjaga Kontinuitas N-Well." },
  { "en": "Apa Itu Decap Cell Cmos?", "id": "Sel Kapasitor Decoupling." },
  { "en": "Apa Itu End-Cap Cell?", "id": "Sel Penutup Ujung Baris." },
  { "en": "Apa Itu Physical Verification?", "id": "Pemeriksaan Aturan Desain." },
  { "en": "Apa Itu Drc (Design Rule Check)?", "id": "Pemeriksaan Aturan Geometri." },
  { "en": "Apa Itu Lvs (Layout Versus Schematic)?", "id": "Perbandingan Layout Skematik." },
  { "en": "Apa Itu Erc (Electrical Rule Check)?", "id": "Pemeriksaan Aturan Kelistrikan." },
  { "en": "Apa Itu Standar Liberty (.Lib)?", "id": "Format Pustaka Waktu." },
  { "en": "Apa Itu Format Gdsii?", "id": "Format Data Layout Standar." },
  { "en": "Apa Itu Format Oasis?", "id": "Format Layout Lebih Efisien." },
  { "en": "Apa Itu Advanced Process Control?", "id": "Kontrol Proses Manufaktur Lanjut." },
  { "en": "Apa Itu Fault-Tolerant Computing?", "id": "Komputasi Tahan Kesalahan." },
  { "en": "Apa Itu Efek Memori Radiasi?", "id": "Kerusakan Akumulatif Radiasi." },
  { "en": "Apa Itu Single-Event Transient?", "id": "Pulsa Sinyal Akibat Partikel." },
  { "en": "Apa Itu Cross-Section Sirkuit?", "id": "Ukuran Sensitivitas Radiasi." },
  { "en": "Apa Itu Uji Radiasi Laser?", "id": "Simulasi Efek Radiasi." },
  { "en": "Apa Itu Pemodelan Perangkat Kompak?", "id": "Pembuatan Model Simulasi." },
  { "en": "Apa Itu Ekstraksi Parameter Perangkat?", "id": "Pengukuran Karakteristik Transistor." },
  { "en": "Apa Itu Noise Figure Minimum?", "id": "Derau Terendah Sebuah Penguat." },
  { "en": "Apa Itu Linearity Figure-Of-Merit?", "id": "Ukuran Kinerja Linieritas." },
  { "en": "Apa Itu Sirkuit Bootstrap Switch?", "id": "Saklar Dengan Peningkatan Tegangan." },
  { "en": "Apa Itu Junction Temperature Cmos?", "id": "Suhu Internal Transistor." },
  { "en": "Apa Itu Resistansi Termal Paket?", "id": "Ukuran Disipasi Panas." },
  { "en": "Apa Itu Peta Termal Chip?", "id": "Distribusi Suhu Pada Chip." },
  { "en": "Apa Itu Tunneling Fowler-Nordheim?", "id": "Mekanisme Injeksi Gerbang." },
  { "en": "Apa Itu Substrate-Induced Body Effect?", "id": "Efek Bodi Akibat Derau." },
  { "en": "Apa Itu Desain Hierarkis Cmos?", "id": "Desain Dibagi Menjadi Modul." },
  { "en": "Apa Keuntungan Desain Hierarkis?", "id": "Mengelola Kompleksitas Desain." },
  { "en": "Apa Itu Bottom-Up Design?", "id": "Desain Dari Detail Ke Sistem." },
  { "en": "Apa Itu Top-Down Design?", "id": "Desain Dari Sistem Ke Detail." },
  { "en": "Apa Itu Slurry Cmp Cmos?", "id": "Cairan Abrasif Untuk Poles." },
  { "en": "Apa Itu Kelas Ruang Bersih?", "id": "Ukuran Kebersihan Udara." },
  { "en": "Apa Itu Die Singulation Wafer?", "id": "Proses Pemotongan Chip." },
  { "en": "Apa Itu Format File Spef?", "id": "Format Parasitik Standar." },
  { "en": "Apa Itu Format File Lef?", "id": "Deskripsi Abstrak Pustaka." },
  { "en": "Apa Itu Format File Def?", "id": "Deskripsi Penempatan Desain." },
  { "en": "Apa Itu Algoritma Clock Tree Synthesis?", "id": "Algoritma Distribusi Clock." },
  { "en": "Apa Itu Frekuensi Pojok Derau?", "id": "Batas Derau Kedip." },
  { "en": "Apa Itu Stress-Induced Leakage Current?", "id": "Kebocoran Akibat Stres Mekanis." },
  { "en": "Apa Itu Model Black's Equation?", "id": "Model Kegagalan Elektromigrasi." },
  { "en": "Apa Itu Sirkuit Switched-Capacitor?", "id": "Sirkuit Meniru Resistor." },
  { "en": "Apa Keuntungan Sirkuit Switched-Capacitor?", "id": "Implementasi Presisi Tinggi." },
  { "en": "Apa Itu Teknik Chopping Penguat?", "id": "Mengurangi Offset Derau." },
  { "en": "Apa Itu Operational Transconductance Amplifier?", "id": "Penguat Output Arus." },
  { "en": "Apa Itu Wallace Tree Multiplier?", "id": "Arsitektur Pengali Cepat." },
  { "en": "Apa Itu Carry-Save Adder?", "id": "Penjumlah Tanpa Propagasi Carry." },
  { "en": "Apa Itu Induktansi Kawat Bond?", "id": "Induktansi Parasitik Kemasan." },
  { "en": "Apa Itu Penjepit Esd Berbasis Scr?", "id": "Proteksi Esd Efisiensi Tinggi." },
  { "en": "Apa Itu Komputasi Near-Threshold?", "id": "Operasi Dekat Tegangan Threshold." },
  { "en": "Apa Itu Integrasi Material Iii-V?", "id": "Menggabungkan Material Berbeda." },
  { "en": "Apa Peran Insinyur Verifikasi?", "id": "Memastikan Desain Benar." },
  { "en": "Apa Peran Insinyur Desain Fisik?", "id": "Mengimplementasikan Tata Letak." },
  { "en": "Apa Itu Model Bisnis Foundry?", "id": "Memproduksi Desain Orang Lain." },
  { "en": "Apa Itu Tape-Out Dalam Desain?", "id": "Finalisasi Desain Untuk Produksi." },
  { "en": "Apa Itu Shuttle Run Manufaktur?", "id": "Berbagi Biaya Masker." },
  { "en": "Apa Itu Hot-Electron Degradation?", "id": "Kerusakan Akibat Elektron Panas." },
  { "en": "Apa Itu Sirkuit Detektor Fasa?", "id": "Membandingkan Fasa Dua Sinyal." },
  { "en": "Apa Itu Pulling Frekuensi Osilator?", "id": "Pergeseran Frekuensi Akibat Beban." },
  { "en": "Apa Itu Pushing Frekuensi Osilator?", "id": "Pergeseran Akibat Suplai." },
  { "en": "Apa Itu Sirkuit Power-Down Mode?", "id": "Mode Operasi Daya Rendah." },
  { "en": "Apa Itu Sirkuit Wake-Up Timer?", "id": "Membangunkan Sistem Dari Tidur." },
  { "en": "Apa Itu Latch-Up Guard Ring?", "id": "Struktur Pencegah Latch-Up." },
  { "en": "Apa Itu Channel Hot Electron Injection?", "id": "Injeksi Elektron Ke Oksida." },
  { "en": "Apa Itu Design Intent Cmos?", "id": "Tujuan Fungsional Desain." },
  { "en": "Apa Itu Abstraksi Perilaku (Behavioral)?", "id": "Model Level Tertinggi." },
  { "en": "Apa Itu Model Waktu Siklus Akurat?", "id": "Model Dengan Detail Waktu." },
  { "en": "Apa Itu Universal Verification Methodology?", "id": "Metodologi Verifikasi Standar." },
  { "en": "Apa Itu Constrained-Random Verification?", "id": "Verifikasi Dengan Stimulus Acak." },
  { "en": "Apa Itu Code Coverage Verifikasi?", "id": "Ukuran Seberapa Banyak Kode." },
  { "en": "Apa Itu Functional Coverage Verifikasi?", "id": "Ukuran Seberapa Banyak Fitur." },
  { "en": "Apa Itu Emulasi Perangkat Keras?", "id": "Verifikasi Menggunakan Hardware Khusus." },
  { "en": "Apa Itu Prototyping Fpga Asic?", "id": "Verifikasi Desain Di Fpga." },
  { "en": "Apa Itu Logic Equivalence Checking?", "id": "Memastikan Konsistensi Logika." },
  { "en": "Apa Itu Desain Sinkron Penuh?", "id": "Semua Flip-Flop Satu Clock." },
  { "en": "Apa Itu Desain Multi-Clock?", "id": "Menggunakan Beberapa Sinyal Clock." },
  { "en": "Apa Itu Gated Clock Network?", "id": "Jaringan Clock Dengan Gerbang." },
  { "en": "Apa Itu Analisis Integritas Sinyal?", "id": "Memastikan Kualitas Sinyal." },
  { "en": "Apa Itu Over-etching Dalam Fabrikasi?", "id": "Etsa Berlebihan Material." },
  { "en": "Apa Itu Under-etching Dalam Fabrikasi?", "id": "Etsa Kurang Dari Target." },
  { "en": "Apa Itu Efek Loading Litografi?", "id": "Variasi Etsa Akibat Kepadatan." },
  { "en": "Apa Itu Disuniformitas Ketebalan Wafer?", "id": "Ketebalan Wafer Tidak Merata." },
  { "en": "Apa Itu Warpage Wafer Cmos?", "id": "Wafer Melengkung Akibat Stres." },
  { "en": "Apa Itu Gettering Dalam Fabrikasi?", "id": "Menghilangkan Kontaminasi Logam." },
  { "en": "Apa Itu Intrinsic Gettering?", "id": "Gettering Menggunakan Cacat Internal." },
  { "en": "Apa Itu Extrinsic Gettering?", "id": "Gettering Menggunakan Lapisan Eksternal." },
  { "en": "Apa Itu Analisis Kegagalan Fisik?", "id": "Mencari Akar Penyebab Kegagalan." },
  { "en": "Apa Itu Teknik De-Processing?", "id": "Membuka Lapisan Chip." },
  { "en": "Apa Itu Focused Ion Beam?", "id": "Alat Untuk Modifikasi Sirkuit." },
  { "en": "Apa Itu Voltage Contrast Microscopy?", "id": "Teknik Pencitraan Untuk Debug." },
  { "en": "Apa Itu Time Domain Reflectometry?", "id": "Mendeteksi Lokasi Kegagalan." },
  { "en": "Apa Itu Model Kegagalan Jembatan?", "id": "Hubungan Singkat Antar Jalur." },
  { "en": "Apa Itu Model Kegagalan Terbuka?", "id": "Jalur Terputus Tidak Terhubung." },
  { "en": "Apa Itu Automatic Test Pattern Generation?", "id": "Pembuatan Pola Uji Otomatis." },
  { "en": "Apa Itu Fault Coverage Atpg?", "id": "Persentase Kesalahan Terdeteksi." },
  { "en": "Apa Itu Test Compression Cmos?", "id": "Mengurangi Data Uji." },
  { "en": "Apa Itu Burn-In Testing?", "id": "Pengujian Stres Suhu Tinggi." },
  { "en": "Tujuan Apa Dari Burn-In?", "id": "Menyingkirkan Kegagalan Awal." },
  { "en": "Apa Itu Highly Accelerated Stress Test?", "id": "Uji Keandalan Dipercepat." },
  { "en": "Apa Itu Desain Elektromagnetik Kompatibel?", "id": "Desain Tahan Interferensi." },
  { "en": "Apa Itu Emisi Elektromagnetik?", "id": "Radiasi Energi Dari Chip." },
  { "en": "Apa Itu Imunitas Elektromagnetik?", "id": "Ketahanan Terhadap Gangguan." },
  { "en": "Apa Itu Faraday Cage (Sangkar Faraday)?", "id": "Perisai Terhadap Medan Elektromagnetik." },
  { "en": "Apa Itu Common-Mode Noise Filter?", "id": "Filter Derau Pada Jalur." },
  { "en": "Apa Itu Differential Signaling Cmos?", "id": "Menggunakan Dua Sinyal Komplementer." },
  { "en": "Apa Keuntungan Sinyal Diferensial?", "id": "Kekebalan Derau Tinggi." },
  { "en": "Apa Itu Low-Voltage Differential Signaling?", "id": "Standar Sinyal Diferensial." },
  { "en": "Apa Itu Serdes (Serializer/Deserializer)?", "id": "Mengubah Data Paralel Serial." },
  { "en": "Dimana Sirkuit Serdes Digunakan?", "id": "Antarmuka Komunikasi Kecepatan Tinggi." },
  { "en": "Apa Itu Time-To-Failure (Ttf)?", "id": "Waktu Hingga Perangkat Gagal." },
  { "en": "Apa Itu Weibull Distribution?", "id": "Model Statistik Kegagalan." },
  { "en": "Apa Itu Arus Substrat Cmos?", "id": "Arus Yang Mengalir Ke Substrat." },
  { "en": "Apa Itu Resistansi Spreading Substrat?", "id": "Resistansi Aliran Arus Substrat." },
  { "en": "Apa Itu Kontak Substrat Cmos?", "id": "Menghubungkan Substrat Ke Tegangan." },
  { "en": "Apa Itu Salisida (Self-Aligned Silicide)?", "id": "Proses Pembentukan Silisida." },
  { "en": "Apa Keuntungan Proses Salisida?", "id": "Mengurangi Resistansi Gerbang Source-Drain." },
  { "en": "Apa Itu Efek Stres Mekanis?", "id": "Perubahan Kinerja Akibat Stres." },
  { "en": "Apa Itu Solder Bump Flip-Chip?", "id": "Bola Solder Untuk Koneksi." },
  { "en": "Apa Itu Electroless Nickel Immersion Gold?", "id": "Pelapisan Permukaan Untuk Solder." },
  { "en": "Apa Itu Wire Sweep Kemasan?", "id": "Pergeseran Kawat Akibat Molding." },
  { "en": "Apa Itu Die Attach Material?", "id": "Perekat Chip Ke Substrat." },
  { "en": "Apa Itu Koefisien Ekspansi Termal?", "id": "Ukuran Pemuaian Material." },
  { "en": "Apa Itu Mismatch Tce Cmos?", "id": "Perbedaan Pemuaian Material." },
  { "en": "Apa Dampak Mismatch Tce?", "id": "Menimbulkan Stres Mekanis." },
  { "en": "Apa Itu Underfill Void Kemasan?", "id": "Gelembung Udara Di Underfill." },
  { "en": "Apa Itu Desain Berbasis Fungsionalitas?", "id": "Fokus Pada Fungsi Sistem." },
  { "en": "Apa Itu Skenario Sudut Kasus?", "id": "Kombinasi Ekstrem Variasi." }



        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
