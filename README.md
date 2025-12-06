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


  { "en": "Apa Satuan Internasional Arus Listrik?", "id": "Ampere." },
  { "en": "Apa Satuan Internasional Tegangan Listrik?", "id": "Volt." },
  { "en": "Apa Satuan Internasional Daya Listrik?", "id": "Watt." },
  { "en": "Apa Satuan Internasional Hambatan Listrik?", "id": "Ohm." },
  { "en": "Apa Satuan Frekuensi Sinyal Listrik?", "id": "Hertz." },
  { "en": "Apa Fungsi Utama Komponen Resistor?", "id": "Menghambat Arus Listrik." },
  { "en": "Apa Fungsi Utama Komponen Kapasitor?", "id": "Menyimpan Muatan Listrik." },
  { "en": "Apa Fungsi Utama Komponen Induktor?", "id": "Menyimpan Energi Medan Magnet." },
  { "en": "Apa Itu Tegangan DC (Direct Current)?", "id": "Tegangan Arus Searah." },
  { "en": "Apa Itu Tegangan AC (Alternating Current)?", "id": "Tegangan Arus Bolak-Balik." },
  { "en": "Apa Alat Pengukur Tegangan Listrik?", "id": "Voltmeter." },
  { "en": "Apa Alat Pengukur Arus Listrik?", "id": "Amperemeter." },
  { "en": "Apa Alat Pengukur Hambatan Listrik?", "id": "Ohmmeter." },
  { "en": "Apa Alat Pengukur Daya Listrik?", "id": "Wattmeter." },
  { "en": "Apa Nama Alat Ukur Multiguna?", "id": "Multimeter Atau Avometer." },
  { "en": "Apa Fungsi Utama Sekering Atau Fuse?", "id": "Pemutus Arus Berlebih." },
  { "en": "Apa Fungsi Sakelar Atau Switch?", "id": "Memutus Dan Menyambung Arus." },
  { "en": "Apa Itu MCB (Miniature Circuit Breaker)?", "id": "Pemutus Sirkuit Miniatur." },
  { "en": "Apa Bahan Penghantar Listrik Terbaik?", "id": "Perak." },
  { "en": "Apa Bahan Penghantar Listrik Umum?", "id": "Tembaga." },
  { "en": "Apa Sifat Bahan Isolator Listrik?", "id": "Menghambat Aliran Listrik." },
  { "en": "Apa Contoh Bahan Isolator Listrik?", "id": "Karet Atau Plastik." },
  { "en": "Apa Sifat Bahan Konduktor Listrik?", "id": "Menghantarkan Aliran Listrik." },
  { "en": "Apa Sifat Bahan Semikonduktor Listrik?", "id": "Setengah Penghantar Listrik." },
  { "en": "Apa Komponen Semikonduktor Paling Dasar?", "id": "Dioda." },
  { "en": "Apa Fungsi Utama Komponen Dioda?", "id": "Penyearah Arus Listrik." },
  { "en": "Apa Itu LED (Light Emitting Diode)?", "id": "Dioda Pemancar Cahaya." },
  { "en": "Apa Tiga Terminal Pada Transistor Bipolar?", "id": "Basis, Kolektor, Emitor." },
  { "en": "Apa Fungsi Utama Komponen Transistor?", "id": "Penguat Dan Sakelar." },
  { "en": "Apa Satuan Kapasitansi Sebuah Kapasitor?", "id": "Farad." },
  { "en": "Apa Satuan Induktansi Sebuah Induktor?", "id": "Henry." },
  { "en": "Apa Bunyi Rumus Hukum Ohm?", "id": "V = I x R." },
  { "en": "Apa Hubungan Tegangan Dan Arus?", "id": "Berbanding Lurus." },
  { "en": "Apa Hubungan Arus Dan Hambatan?", "id": "Berbanding Terbalik." },
  { "en": "Apa Jenis Rangkaian Baterai Senter?", "id": "Rangkaian Seri." },
  { "en": "Apa Karakteristik Arus Rangkaian Seri?", "id": "Arus Sama Di Setiap Titik." },
  { "en": "Apa Karakteristik Tegangan Rangkaian Paralel?", "id": "Tegangan Sama Di Setiap Cabang." },
  { "en": "Apa Sumber Listrik Dinamo Sepeda?", "id": "Generator Listrik." },
  { "en": "Apa Perubahan Energi Pada Generator?", "id": "Gerak Menjadi Listrik." },
  { "en": "Apa Perubahan Energi Pada Motor?", "id": "Listrik Menjadi Gerak." },
  { "en": "Apa Fungsi Trafo Atau Transformator?", "id": "Menaikkan Atau Menurunkan Tegangan." },
  { "en": "Apa Itu Trafo Step Up?", "id": "Penaik Tegangan Listrik." },
  { "en": "Apa Itu Trafo Step Down?", "id": "Penurun Tegangan Listrik." },
  { "en": "Apa Itu PCB (Printed Circuit Board)?", "id": "Papan Rangkaian Cetak." },
  { "en": "Apa Itu IC (Integrated Circuit)?", "id": "Sirkuit Terpadu." },
  { "en": "Apa Kutub Positif Pada Baterai?", "id": "Anoda." },
  { "en": "Apa Kutub Negatif Pada Baterai?", "id": "Katoda." },
  { "en": "Apa Itu Tegangan Ekstra Tinggi?", "id": "SUTET." },
  { "en": "Apa Kepanjangan PLN (Perusahaan Listrik Negara)?", "id": "Perusahaan Listrik Negara." },
  { "en": "Apa Kepanjangan PLTA (Pembangkit Listrik Tenaga Air)?", "id": "Pembangkit Listrik Tenaga Air." },
  { "en": "Apa Kepanjangan PLTU (Pembangkit Listrik Tenaga Uap)?", "id": "Pembangkit Listrik Tenaga Uap." },
  { "en": "Apa Sumber Energi Panel Surya?", "id": "Cahaya Matahari." },
  { "en": "Apa Nama Lain Aki Mobil?", "id": "Accumulator." },
  { "en": "Apa Larutan Elektrolit Dalam Aki?", "id": "Asam Sulfat." },
  { "en": "Apa Warna Kabel Netral Standar?", "id": "Biru." },
  { "en": "Apa Warna Kabel Ground Standar?", "id": "Kuning Strip Hijau." },
  { "en": "Apa Warna Kabel Fasa Standar?", "id": "Hitam, Cokelat, Atau Abu-Abu." },
  { "en": "Apa Bahaya Hubungan Arus Pendek?", "id": "Kebakaran Atau Ledakan." },
  { "en": "Apa Istilah Lain Arus Pendek?", "id": "Korsleting Atau Short Circuit." },
  { "en": "Apa Fungsi Grounding Pada Instalasi?", "id": "Pengaman Arus Bocor." },
  { "en": "Apa Itu Muatan Listrik Positif?", "id": "Proton." },
  { "en": "Apa Itu Muatan Listrik Negatif?", "id": "Elektron." },
  { "en": "Apa Itu Muatan Listrik Netral?", "id": "Neutron." },
  { "en": "Apa Satuan Energi Listrik?", "id": "Joule." },
  { "en": "Apa Satuan Muatan Listrik?", "id": "Coulomb." },
  { "en": "Apa Alat Melihat Gelombang Sinyal?", "id": "Osiloskop." },
  { "en": "Apa Itu Sinyal Analog?", "id": "Sinyal Kontinu." },
  { "en": "Apa Itu Sinyal Digital?", "id": "Sinyal Diskrit O Dan 1." },
  { "en": "Apa Gerbang Logika Dasar Invers?", "id": "NOT Gate." },
  { "en": "Apa Gerbang Logika Perkalian Biner?", "id": "AND Gate." },
  { "en": "Apa Gerbang Logika Penjumlahan Biner?", "id": "OR Gate." },
  { "en": "Apa Sistem Bilangan Berbasis Dua?", "id": "Biner." },
  { "en": "Apa Sistem Bilangan Berbasis Sepuluh?", "id": "Desimal." },
  { "en": "Apa Sistem Bilangan Berbasis Enam Belas?", "id": "Heksadesimal." },
  { "en": "Apa Komponen Penyimpan Data Sementara?", "id": "RAM." },
  { "en": "Apa Komponen Penyimpan Data Tetap?", "id": "ROM." },
  { "en": "Apa Komponen Otak Komputer?", "id": "Prosesor Atau CPU." },
  { "en": "Apa Itu Kwh Meter?", "id": "Pengukur Pemakaian Energi." },
  { "en": "Apa Rumus Daya Listrik Dasar?", "id": "P = V x I." },
  { "en": "Apa Itu Medan Magnet?", "id": "Area Pengaruh Gaya Magnet." },
  { "en": "Apa Itu Medan Listrik?", "id": "Area Pengaruh Muatan Listrik." },
  { "en": "Apa Itu Fluks Magnetik?", "id": "Garis Gaya Magnet." },
  { "en": "Apa Satuan Fluks Magnetik?", "id": "Weber." },
  { "en": "Apa Satuan Densitas Fluks Magnetik?", "id": "Tesla." },
  { "en": "Apa Efek Panas Arus Listrik?", "id": "Efek Joule." },
  { "en": "Apa Komponen Pengubah AC Ke DC?", "id": "Adaptor Atau Power Supply." },
  { "en": "Apa Komponen Pengubah DC Ke AC?", "id": "Inverter." },
  { "en": "Apa Jenis Magnet Pada Speaker?", "id": "Magnet Permanen Dan Elektromagnet." },
  { "en": "Apa Cara Memperbesar Elektromagnet?", "id": "Menambah Lilitan Kawat." },
  { "en": "Apa Itu Gaya Gerak Listrik?", "id": "GGL." },
  { "en": "Apa Itu Beda Potensial?", "id": "Selisih Tegangan Dua Titik." },
  { "en": "Apa Itu Frekuensi 50 Hertz?", "id": "Lima Puluh Siklus Per Detik." },
  { "en": "Apa Itu Periode Gelombang?", "id": "Waktu Satu Gelombang Penuh." },
  { "en": "Apa Hubungan Frekuensi Dan Periode?", "id": "Berbanding Terbalik." },
  { "en": "Apa Rumus Periode Gelombang?", "id": "T = 1 / F." },
  { "en": "Apa Resistor Yang Bisa Diubah?", "id": "Potensiometer Atau Variabel Resistor." },
  { "en": "Apa Kapasitor Yang Bisa Diubah?", "id": "Varco Atau Variabel Kapasitor." },
  { "en": "Apa Dioda Penstabil Tegangan?", "id": "Dioda Zener." },
  { "en": "Apa Transistor Efek Medan?", "id": "FET (Field Effect Transistor)." },
  { "en": "Apa Itu LDR (Light Dependent Resistor)?", "id": "Resistor Peka Cahaya." },
  { "en": "Apa Bunyi Hukum I Kirchhoff?", "id": "Arus Masuk Sama Dengan Keluar." },
  { "en": "Apa Bunyi Hukum II Kirchhoff?", "id": "Total Tegangan Loop Adalah Nol." },
  { "en": "Apa Satuan Impedansi Listrik?", "id": "Ohm." },
  { "en": "Apa Rumus Reaktansi Induktif?", "id": "XL = Omega x L." },
  { "en": "Apa Rumus Reaktansi Kapasitif?", "id": "XC = 1 / (Omega x C)." },
  { "en": "Apa Kondisi Rangkaian Resonansi?", "id": "Reaktansi Induktif Sama Dengan Kapasitif." },
  { "en": "Apa Fungsi Komponen Relay?", "id": "Sakelar Mekanik Kendali Listrik." },
  { "en": "Apa Fungsi Komponen Thermistor?", "id": "Sensor Suhu Berbasis Hambatan." },
  { "en": "Apa Sifat Thermistor PTC (Positive Temperature Coefficient)?", "id": "Hambatan Naik Jika Suhu Naik." },
  { "en": "Apa Sifat Thermistor NTC (Negative Temperature Coefficient)?", "id": "Hambatan Turun Jika Suhu Naik." },
  { "en": "Apa Fungsi Varistor VDR (Voltage Dependent Resistor)?", "id": "Pelindung Lonjakan Tegangan." },
  { "en": "Apa Fungsi Crystal Oscillator?", "id": "Pembangkit Frekuensi Stabil." },
  { "en": "Apa Fungsi Breadboard?", "id": "Tempat Merakit Rangkaian Sementara." },
  { "en": "Apa Fungsi Timah Solder?", "id": "Bahan Penyambung Komponen Elektronika." },
  { "en": "Apa Alat Penyedot Timah Solder?", "id": "Atraktor." },
  { "en": "Apa Bagian Motor Yang Diam?", "id": "Stator." },
  { "en": "Apa Bagian Motor Yang Berputar?", "id": "Rotor." },
  { "en": "Apa Fungsi Komutator Motor DC?", "id": "Pembalik Arah Arus Rotor." },
  { "en": "Apa Fungsi Brush Pada Motor?", "id": "Penghantar Arus Ke Rotor." },
  { "en": "Apa Motor AC Paling Umum?", "id": "Motor Induksi." },
  { "en": "Apa Keunggulan Motor Stepper?", "id": "Pergerakan Sudut Yang Presisi." },
  { "en": "Apa Fungsi Motor Servo?", "id": "Pengendali Posisi Yang Akurat." },
  { "en": "Apa Fungsi Generator Sinkron?", "id": "Pembangkit Tegangan AC." },
  { "en": "Apa Satuan Kecepatan Putar Motor?", "id": "RPM." },
  { "en": "Apa Pengertian Torsi Motor?", "id": "Kekuatan Putar Poros Motor." },
  { "en": "Apa Rumus Efisiensi Daya?", "id": "Eta = Pout / Pin." },
  { "en": "Apa Pengertian Faktor Daya?", "id": "Rasio Daya Aktif Dan Semu." },
  { "en": "Apa Satuan Daya Semu?", "id": "Volt Ampere." },
  { "en": "Apa Satuan Daya Reaktif?", "id": "Volt Ampere Reactive." },
  { "en": "Apa Rumus Daya Aktif Satu Fasa?", "id": "P = V x I x Cos Phi." },
  { "en": "Apa Itu Arus Inrush?", "id": "Lonjakan Arus Saat Start." },
  { "en": "Apa Fungsi Rangkaian Star Delta?", "id": "Mengurangi Arus Start Motor." },
  { "en": "Apa Tegangan Sistem Tiga Fasa Indonesia?", "id": "380 Volt." },
  { "en": "Apa Tegangan Fasa Ke Netral Indonesia?", "id": "220 Volt." },
  { "en": "Apa Warna Kabel Fasa L1 (Line 1)?", "id": "Cokelat." },
  { "en": "Apa Warna Kabel Fasa L2 (Line 2)?", "id": "Hitam." },
  { "en": "Apa Warna Kabel Fasa L3 (Line 3)?", "id": "Abu-Abu." },
  { "en": "Apa Kepanjangan ELCB (Earth Leakage Circuit Breaker)?", "id": "Earth Leakage Circuit Breaker." },
  { "en": "Apa Fungsi Utama ELCB (Earth Leakage Circuit Breaker)?", "id": "Mencegah Kesetrum Dan Kebakaran." },
  { "en": "Apa Perbedaan MCB Dan MCCB?", "id": "MCCB Untuk Arus Lebih Besar." },
  { "en": "Apa Kepanjangan ADC (Analog To Digital Converter)?", "id": "Analog To Digital Converter." },
  { "en": "Apa Fungsi ADC (Analog To Digital Converter)?", "id": "Mengubah Analog Ke Digital." },
  { "en": "Apa Kepanjangan DAC (Digital To Analog Converter)?", "id": "Digital To Analog Converter." },
  { "en": "Apa Output Gerbang NAND Jika Input 1,1?", "id": "0." },
  { "en": "Apa Output Gerbang NOR Jika Input 0,0?", "id": "1." },
  { "en": "Apa Output Gerbang XOR Jika Input Beda?", "id": "1." },
  { "en": "Apa Fungsi Flip-Flop?", "id": "Menyimpan Satu Bit Data." },
  { "en": "Apa Fungsi Shift Register?", "id": "Menggeser Dan Menyimpan Data." },
  { "en": "Apa Itu Mikrokontroler?", "id": "Komputer Dalam Satu Chip." },
  { "en": "Apa Bahasa Pemrograman Arduino?", "id": "C++." },
  { "en": "Apa Kepanjangan PWM (Pulse Width Modulation)?", "id": "Pulse Width Modulation." },
  { "en": "Apa Manfaat PWM (Pulse Width Modulation) Pada Lampu?", "id": "Mengatur Terang Redup Lampu." },
  { "en": "Apa Definisi Bandwidth?", "id": "Lebar Pita Frekuensi." },
  { "en": "Apa Kepanjangan AM Pada Radio?", "id": "Amplitudo Modulation." },
  { "en": "Apa Kepanjangan FM Pada Radio?", "id": "Frequency Modulation." },
  { "en": "Apa Satuan Kekuatan Sinyal?", "id": "Decibel." },
  { "en": "Apa Istilah Noise Dalam Elektronika?", "id": "Sinyal Gangguan." },
  { "en": "Apa Karakteristik Amplifier Kelas A?", "id": "Kualitas Suara Sangat Baik." },
  { "en": "Apa Karakteristik Amplifier Kelas D?", "id": "Efisiensi Daya Tinggi." },
  { "en": "Apa Bahan Dasar Transistor?", "id": "Silikon Atau Germanium." },
  { "en": "Apa Itu Semikonduktor Tipe N?", "id": "Kelebihan Elektron." },
  { "en": "Apa Itu Semikonduktor Tipe P?", "id": "Kelebihan Hole." },
  { "en": "Apa Arti Forward Bias?", "id": "Bias Maju." },
  { "en": "Apa Arti Reverse Bias?", "id": "Bias Mundur." },
  { "en": "Apa Itu Tegangan Breakdown Dioda?", "id": "Tegangan Tembus Saat Mundur." },
  { "en": "Apa Baterai Yang Tidak Bisa Diisi?", "id": "Baterai Primer." },
  { "en": "Apa Baterai Yang Bisa Diisi Ulang?", "id": "Baterai Sekunder." },
  { "en": "Apa Kepanjangan mAh Pada Baterai?", "id": "Milli Ampere Hour." },
  { "en": "Apa Fungsi UPS (Uninterruptible Power Supply)?", "id": "Sumber Listrik Cadangan." },
  { "en": "Apa Fungsi Kapasitor Bank Di Industri?", "id": "Memperbaiki Faktor Daya." },
  { "en": "Apa Media Transmisi Fiber Optik?", "id": "Cahaya." },
  { "en": "Apa Keuntungan Fiber Optik?", "id": "Kecepatan Data Sangat Tinggi." },
  { "en": "Apa Perbedaan Multimeter Digital Dan Analog?", "id": "Tampilan Angka Dan Jarum." },
  { "en": "Apa Tujuan Kalibrasi?", "id": "Menjamin Keakuratan Alat Ukur." },
  { "en": "Apa Hukum Kekekalan Energi?", "id": "Energi Tidak Dapat Dimusnahkan." },
  { "en": "Apa Satuan Lumen?", "id": "Satuan Fluks Cahaya." },
  { "en": "Apa Satuan Lux?", "id": "Satuan Intensitas Penerangan." },
  { "en": "Apa Itu Solenoida?", "id": "Kumparan Kawat Panjang." },
  { "en": "Apa Itu Toroida?", "id": "Solenoida Melingkar." },
  { "en": "Apa Bunyi Hukum Faraday?", "id": "Perubahan Fluks Menghasilkan Tegangan." },
  { "en": "Apa Bunyi Hukum Lenz?", "id": "Arah Induksi Melawan Penyebabnya." },
  { "en": "Apa Itu Eddy Current?", "id": "Arus Pusar." },
  { "en": "Apa Kerugian Eddy Current?", "id": "Menimbulkan Panas Pada Inti." },
  { "en": "Apa Itu Histeresis Magnetik?", "id": "Keterlambatan Magnetisasi Bahan." },
  { "en": "Apa Fungsi Inti Besi Trafo?", "id": "Mengarahkan Fluks Magnetik." },
  { "en": "Apa Fungsi Laminasi Inti Trafo?", "id": "Mengurangi Arus Eddy." },
  { "en": "Apa Itu Trafo Isolasi?", "id": "Rasio Lilitan Satu Banding Satu." },
  { "en": "Apa Fungsi Trafo CT (Center Tap)?", "id": "Membagi Tegangan Simetris." },
  { "en": "Apa Itu Dioda Bridge?", "id": "Empat Dioda Penyearah Penuh." },
  { "en": "Apa Fungsi Heatsink?", "id": "Membuang Panas Komponen." },
  { "en": "Apa Itu Thermal Paste?", "id": "Penghantar Panas Ke Heatsink." },
  { "en": "Apa Itu Seven Segment?", "id": "Tampilan Tujuh Bagian Angka." },
  { "en": "Apa Itu LCD (Liquid Crystal Display)?", "id": "Layar Kristal Cair." },
  { "en": "Apa Itu Dot Matrix?", "id": "Tampilan Matriks Titik." },
  { "en": "Apa Itu Buzzer?", "id": "Penghasil Suara Beep." },
  { "en": "Apa Itu Mikrofon?", "id": "Pengubah Suara Jadi Listrik." },
  { "en": "Apa Itu Speaker?", "id": "Pengubah Listrik Jadi Suara." },
  { "en": "Apa Itu Antena?", "id": "Pemancar Atau Penerima Gelombang." },
  { "en": "Apa Itu Grounding Rod?", "id": "Batang Tembaga Tanam Tanah." },
  { "en": "Apa Kedalaman Grounding Yang Baik?", "id": "Hingga Mencapai Air Tanah." },
  { "en": "Apa Bunyi Teorema Thevenin Pada Rangkaian?", "id": "Sumber Tegangan Dan Resistor Seri." },
  { "en": "Apa Bunyi Teorema Norton Pada Rangkaian?", "id": "Sumber Arus Dan Resistor Paralel." },
  { "en": "Apa Syarat Terjadinya Transfer Daya Maksimum?", "id": "R Beban = R Sumber." },
  { "en": "Apa Rumus Total Resistor Hubungan Seri?", "id": "Rtotal = R1 + R2." },
  { "en": "Apa Rumus Total Resistor Hubungan Paralel?", "id": "1 / Rtotal = 1 / R1 + 1 / R2." },
  { "en": "Apa Rumus Total Kapasitor Hubungan Seri?", "id": "1 / Ctotal = 1 / C1 + 1 / C2." },
  { "en": "Apa Rumus Total Kapasitor Hubungan Paralel?", "id": "Ctotal = C1 + C2." },
  { "en": "Apa Itu Konstanta Waktu Rangkaian RC?", "id": "Waktu Pengisian Kapasitor." },
  { "en": "Apa Rumus Konstanta Waktu Tau?", "id": "Tau = R x C." },
  { "en": "Apa Rumus Muatan Listrik Kapasitor?", "id": "Q = C x V." },
  { "en": "Apa Kepanjangan PID (Proportional Integral Derivative)?", "id": "Proportional Integral Derivative." },
  { "en": "Apa Karakteristik Sistem Open Loop?", "id": "Tanpa Umpan Balik." },
  { "en": "Apa Karakteristik Sistem Closed Loop?", "id": "Menggunakan Umpan Balik." },
  { "en": "Apa Fungsi Setpoint Pada Sistem Kendali?", "id": "Nilai Target Yang Diinginkan." },
  { "en": "Apa Itu Sinyal Error Pada Kendali?", "id": "Selisih Setpoint Dan Nilai Aktual." },
  { "en": "Apa Kepanjangan SCADA (Supervisory Control And Data Acquisition)?", "id": "Supervisory Control And Data Acquisition." },
  { "en": "Apa Fungsi HMI (Human Machine Interface)?", "id": "Antarmuka Manusia Dan Mesin." },
  { "en": "Apa Kepanjangan PLC (Programmable Logic Controller)?", "id": "Programmable Logic Controller." },
  { "en": "Apa Bahasa Pemrograman PLC Paling Umum?", "id": "Ladder Diagram." },
  { "en": "Apa Itu Kontak NO (Normally Open)?", "id": "Terbuka Saat Normal." },
  { "en": "Apa Itu Kontak NC (Normally Closed)?", "id": "Tertutup Saat Normal." },
  { "en": "Apa Kepanjangan SUTET (Saluran Udara Tegangan Ekstra Tinggi)?", "id": "Saluran Udara Tegangan Ekstra Tinggi." },
  { "en": "Apa Fungsi Isolator Pada Tiang Listrik?", "id": "Memisahkan Kawat Dari Tiang." },
  { "en": "Apa Itu Efek Corona Pada Transmisi?", "id": "Pendaran Cahaya Dan Suara Desis." },
  { "en": "Apa Itu Skin Effect Pada Konduktor?", "id": "Arus Mengalir Di Permukaan Kabel." },
  { "en": "Apa Fungsi Gardu Induk?", "id": "Pusat Pengaturan Dan Transformasi Tegangan." },
  { "en": "Apa Kepanjangan CT (Current Transformer)?", "id": "Transformator Arus." },
  { "en": "Apa Kepanjangan PT (Potential Transformer)?", "id": "Transformator Tegangan." },
  { "en": "Apa Fungsi Arrester Pada Gardu Induk?", "id": "Pelindung Dari Sambaran Petir." },
  { "en": "Apa Itu Tegangan Langkah?", "id": "Beda Potensial Antara Dua Kaki." },
  { "en": "Apa Itu Tegangan Sentuh?", "id": "Beda Potensial Saat Menyentuh Benda." },
  { "en": "Apa Kepanjangan PUIL (Persyaratan Umum Instalasi Listrik)?", "id": "Persyaratan Umum Instalasi Listrik." },
  { "en": "Apa Fungsi Sakelar Tukar Atau Hotel?", "id": "Menyalakan Lampu Dari Dua Tempat." },
  { "en": "Apa Itu Rangkaian Flip-Flop JK?", "id": "Jenis Flip-Flop Universal." },
  { "en": "Apa Fungsi Multiplexer Atau Mux?", "id": "Pemilih Data Input Ke Output." },
  { "en": "Apa Fungsi Demultiplexer Atau Demux?", "id": "Penyalur Satu Input Ke Banyak Output." },
  { "en": "Apa Fungsi Encoder?", "id": "Mengubah Sinyal Ke Kode Biner." },
  { "en": "Apa Fungsi Decoder?", "id": "Mengubah Kode Biner Ke Sinyal." },
  { "en": "Apa Itu ALU (Arithmetic Logic Unit)?", "id": "Unit Operasi Matematika Dan Logika." },
  { "en": "Apa Fungsi Bus Data Pada Komputer?", "id": "Jalur Perpindahan Data." },
  { "en": "Apa Fungsi Bus Alamat Pada Komputer?", "id": "Menentukan Lokasi Memori." },
  { "en": "Apa Satuan Kecepatan Prosesor?", "id": "Hertz Atau Gigahertz." },
  { "en": "Apa Itu Komunikasi Simplex?", "id": "Komunikasi Satu Arah." },
  { "en": "Apa Itu Komunikasi Half Duplex?", "id": "Dua Arah Bergantian." },
  { "en": "Apa Itu Komunikasi Full Duplex?", "id": "Dua Arah Bersamaan." },
  { "en": "Apa Rumus Panjang Gelombang?", "id": "Lambda = C / F." },
  { "en": "Apa Kepanjangan GPS (Global Positioning System)?", "id": "Global Positioning System." },
  { "en": "Apa Kepanjangan GSM (Global System For Mobile)?", "id": "Global System For Mobile Communications." },
  { "en": "Apa Kepanjangan LTE (Long Term Evolution)?", "id": "Long Term Evolution." },
  { "en": "Apa Itu Bandwidth Internet?", "id": "Kapasitas Transfer Data Maksimum." },
  { "en": "Apa Fungsi Antena Yagi?", "id": "Antena Pengarah Sinyal." },
  { "en": "Apa Itu Gain Pada Antena?", "id": "Penguatan Sinyal Antena." },
  { "en": "Apa Komponen SCR (Silicon Controlled Rectifier)?", "id": "Dioda Dengan Kaki Gate." },
  { "en": "Apa Fungsi Kaki Gate Pada SCR?", "id": "Pemicu Aktifnya SCR." },
  { "en": "Apa Komponen TRIAC (Triode For Alternating Current)?", "id": "Sakelar AC Dua Arah." },
  { "en": "Apa Komponen DIAC (Diode For Alternating Current)?", "id": "Pemicu Gate Pada TRIAC." },
  { "en": "Apa Fungsi Optocoupler?", "id": "Pemisah Rangkaian Dengan Cahaya." },
  { "en": "Apa Kelebihan Solid State Relay (SSR)?", "id": "Tanpa Gerakan Mekanik Dan Cepat." },
  { "en": "Apa Sensor Pengukur Jarak Dengan Suara?", "id": "Sensor Ultrasonik." },
  { "en": "Apa Sensor Pendeteksi Gerakan Manusia?", "id": "Sensor PIR." },
  { "en": "Apa Kepanjangan PIR (Passive Infrared Receiver)?", "id": "Passive Infrared Receiver." },
  { "en": "Apa Sensor Pendeteksi Logam?", "id": "Proximity Inductive." },
  { "en": "Apa Sensor Pendeteksi Medan Magnet?", "id": "Hall Effect Sensor." },
  { "en": "Apa Sensor Pengukur Regangan Benda?", "id": "Strain Gauge." },
  { "en": "Apa Sensor Suhu Tegangan Tinggi?", "id": "Thermocouple." },
  { "en": "Apa Itu Efek Piezoelektrik?", "id": "Tekanan Menjadi Tegangan Listrik." },
  { "en": "Apa Bahan Superkonduktor?", "id": "Hambatan Nol Pada Suhu Rendah." },
  { "en": "Apa Itu Dielektrik Pada Kapasitor?", "id": "Isolator Di Antara Pelat Kapasitor." },
  { "en": "Apa Fungsi Tang Ampere Atau Clamp Meter?", "id": "Mengukur Arus Tanpa Memutus Kabel." },
  { "en": "Apa Fungsi Test Pen?", "id": "Mendeteksi Adanya Tegangan Fasa." },
  { "en": "Apa Fungsi Mega Ohm Meter Atau Megger?", "id": "Mengukur Tahanan Isolasi Tinggi." },
  { "en": "Apa Kepanjangan K3 (Keselamatan Dan Kesehatan Kerja)?", "id": "Keselamatan Dan Kesehatan Kerja." },
  { "en": "Apa Kepanjangan APD (Alat Pelindung Diri)?", "id": "Alat Pelindung Diri." },
  { "en": "Apa Warna Helm Safety Untuk Teknisi Listrik?", "id": "Kuning." },
  { "en": "Apa Fungsi Sepatu Safety Isolator?", "id": "Mencegah Aliran Arus Ke Bumi." },
  { "en": "Apa Itu LOTO (Lock Out Tag Out)?", "id": "Prosedur Penguncian Sumber Energi." },
  { "en": "Apa Rumus Energi Listrik?", "id": "W = P x T." },
  { "en": "Apa Rumus Biaya Listrik Bulanan?", "id": "Biaya = Kwh x Tarif." },
  { "en": "Apa Itu Beban Resistif?", "id": "Beban Pemanas Atau Lampu Pijar." },
  { "en": "Apa Itu Beban Induktif?", "id": "Beban Motor Atau Trafo." },
  { "en": "Apa Itu Beban Kapasitif?", "id": "Beban Kapasitor Bank." },
  { "en": "Apa Efek Beban Induktif Pada Fasa?", "id": "Arus Tertinggal Dari Tegangan." },
  { "en": "Apa Efek Beban Kapasitif Pada Fasa?", "id": "Arus Mendahului Tegangan." },
  { "en": "Apa Istilah Lagging Power Factor?", "id": "Faktor Daya Belakang." },
  { "en": "Apa Istilah Leading Power Factor?", "id": "Faktor Daya Mendahului." },
  { "en": "Apa Fungsi Inverter Pada Panel Surya?", "id": "Mengubah DC Surya Menjadi AC." },
  { "en": "Apa Itu Sistem Off Grid?", "id": "Tidak Terhubung Jaringan PLN." },
  { "en": "Apa Itu Sistem On Grid?", "id": "Terhubung Dengan Jaringan PLN." },
  { "en": "Apa Komponen SCC (Solar Charge Controller)?", "id": "Pengatur Pengisian Baterai Surya." },
  { "en": "Apa Satuan Kapasitas Baterai?", "id": "Ampere Hour." },
  { "en": "Apa Itu Rangkaian Ekivalen?", "id": "Rangkaian Pengganti Yang Sederhana." },
  { "en": "Apa Itu Node Dalam Rangkaian?", "id": "Titik Percabangan Kabel." },
  { "en": "Apa Itu Loop Dalam Rangkaian?", "id": "Lintasan Tertutup Arus." },
  { "en": "Apa Fungsi Filter Kapasitor?", "id": "Menghaluskan Tegangan DC." },
  { "en": "Apa Itu Ripple Voltage?", "id": "Sisa Gelombang AC Pada DC." },
  { "en": "Apa Rumus Tegangan Puncak Vp?", "id": "Vp = Vrms x Akar Dua." },
  { "en": "Apa Rumus Tegangan Efektif Vrms?", "id": "Vrms = 0.707 x Vp." },
  { "en": "Apa Fungsi Dioda Free Wheeling?", "id": "Membuang Arus Balik Induktor." },
  { "en": "Apa Itu Harmonisa Listrik?", "id": "Cacat Gelombang Frekuensi Kelipatan." },
  { "en": "Apa Penyebab Utama Harmonisa?", "id": "Beban Non Linear." },
  { "en": "Apa Kepanjangan MOSFET (Metal Oxide Semiconductor)?", "id": "Metal Oxide Semiconductor Field Effect Transistor." },
  { "en": "Apa Impedansi Input Pada MOSFET?", "id": "Sangat Tinggi." },
  { "en": "Apa Kepanjangan IGBT (Insulated Gate Bipolar)?", "id": "Insulated Gate Bipolar Transistor." },
  { "en": "Apa Gabungan Komponen Dalam IGBT?", "id": "Input MOSFET Dan Output Bipolar." },
  { "en": "Apa Fungsi Utama Operational Amplifier Atau Op-Amp?", "id": "Penguat Sinyal Analog Presisi." },
  { "en": "Apa Input Op-Amp Yang Bertanda Positif?", "id": "Input Non Inverting." },
  { "en": "Apa Input Op-Amp Yang Bertanda Negatif?", "id": "Input Inverting." },
  { "en": "Apa Kepanjangan CMRR Pada Op-Amp?", "id": "Common Mode Rejection Ratio." },
  { "en": "Apa Nilai Gelang Warna Hitam Resistor?", "id": "Nol." },
  { "en": "Apa Nilai Gelang Warna Cokelat Resistor?", "id": "Satu." },
  { "en": "Apa Nilai Gelang Warna Merah Resistor?", "id": "Dua." },
  { "en": "Apa Nilai Gelang Warna Oranye Resistor?", "id": "Tiga." },
  { "en": "Apa Nilai Gelang Warna Kuning Resistor?", "id": "Empat." },
  { "en": "Apa Nilai Gelang Warna Hijau Resistor?", "id": "Lima." },
  { "en": "Apa Nilai Gelang Warna Biru Resistor?", "id": "Enam." },
  { "en": "Apa Nilai Gelang Warna Ungu Resistor?", "id": "Tujuh." },
  { "en": "Apa Nilai Gelang Warna Abu-Abu Resistor?", "id": "Delapan." },
  { "en": "Apa Nilai Gelang Warna Putih Resistor?", "id": "Sembilan." },
  { "en": "Apa Nilai Toleransi Gelang Emas Resistor?", "id": "Lima Persen." },
  { "en": "Apa Nilai Toleransi Gelang Perak Resistor?", "id": "Sepuluh Persen." },
  { "en": "Apa Kepanjangan SMD (Surface Mount Device)?", "id": "Surface Mount Device." },
  { "en": "Apa Kepanjangan PCB Double Layer?", "id": "Dua Sisi Tembaga." },
  { "en": "Apa Bahan Dasar Pembuatan PCB Polos?", "id": "Pertinax Atau Fiber." },
  { "en": "Apa Cairan Pelarut Tembaga PCB?", "id": "Ferri Chloride." },
  { "en": "Apa Kepanjangan VCB (Vacuum Circuit Breaker)?", "id": "Vacuum Circuit Breaker." },
  { "en": "Apa Media Pemadam Busur Api VCB?", "id": "Ruang Hampa Udara." },
  { "en": "Apa Kepanjangan ACB (Air Circuit Breaker)?", "id": "Air Circuit Breaker." },
  { "en": "Apa Kepanjangan OCB (Oil Circuit Breaker)?", "id": "Oil Circuit Breaker." },
  { "en": "Apa Gas Isolator Pada Switchgear Tegangan Tinggi?", "id": "Gas SF6." },
  { "en": "Apa Kepanjangan SF6 Pada Kelistrikan?", "id": "Sulfur Hexafluoride." },
  { "en": "Apa Sifat Gas SF6 Terhadap Listrik?", "id": "Isolator Yang Sangat Baik." },
  { "en": "Apa Fungsi Magnetic Contactor?", "id": "Sakelar Magnetik Arus Besar." },
  { "en": "Apa Tegangan Kerja Koil Kontaktor Umum?", "id": "220 Volt Atau 24 Volt." },
  { "en": "Apa Fungsi TOR (Thermal Overload Relay)?", "id": "Pengaman Motor Dari Beban Lebih." },
  { "en": "Apa Prinsip Kerja Thermal Overload Relay?", "id": "Pemuaian Bimetal Akibat Panas." },
  { "en": "Apa Fungsi Tombol Push Button NO?", "id": "Tombol Start." },
  { "en": "Apa Fungsi Tombol Push Button NC?", "id": "Tombol Stop." },
  { "en": "Apa Warna Tombol Emergency Stop?", "id": "Merah." },
  { "en": "Apa Fungsi Lampu Indikator Pilot Lamp?", "id": "Menandakan Status Operasi Panel." },
  { "en": "Apa Warna Pilot Lamp Fasa R?", "id": "Merah." },
  { "en": "Apa Warna Pilot Lamp Fasa S?", "id": "Kuning." },
  { "en": "Apa Warna Pilot Lamp Fasa T?", "id": "Hijau." },
  { "en": "Apa Kepanjangan VSD (Variable Speed Drive)?", "id": "Variable Speed Drive." },
  { "en": "Apa Fungsi VSD Pada Motor Listrik?", "id": "Mengatur Kecepatan Putaran Motor." },
  { "en": "Apa Kepanjangan I2C (Inter Integrated Circuit)?", "id": "Inter Integrated Circuit." },
  { "en": "Apa Nama Dua Jalur Komunikasi I2C?", "id": "SDA Dan SCL." },
  { "en": "Apa Kepanjangan SPI (Serial Peripheral Interface)?", "id": "Serial Peripheral Interface." },
  { "en": "Apa Kepanjangan UART (Universal Asynchronous Receiver)?", "id": "Universal Asynchronous Receiver Transmitter." },
  { "en": "Apa Nama Jalur Kirim Data UART?", "id": "TX." },
  { "en": "Apa Nama Jalur Terima Data UART?", "id": "RX." },
  { "en": "Apa Kepanjangan USB (Universal Serial Bus)?", "id": "Universal Serial Bus." },
  { "en": "Apa Tegangan Standar Port USB?", "id": "5 Volt." },
  { "en": "Apa Kepanjangan IoT (Internet Of Things)?", "id": "Internet Of Things." },
  { "en": "Apa Modul Wi-Fi Populer Untuk Mikrokontroler?", "id": "ESP8266 Atau ESP32." },
  { "en": "Apa Frekuensi Standar Wi-Fi Umum?", "id": "2.4 Gigahertz." },
  { "en": "Apa Kepanjangan LAN (Local Area Network)?", "id": "Local Area Network." },
  { "en": "Apa Kepanjangan WAN (Wide Area Network)?", "id": "Wide Area Network." },
  { "en": "Apa Konektor Kabel LAN Standar?", "id": "RJ45." },
  { "en": "Apa Jenis Kabel Untuk Jaringan LAN?", "id": "Kabel UTP." },
  { "en": "Apa Kepanjangan IP Address?", "id": "Internet Protocol Address." },
  { "en": "Apa Kepanjangan MAC Address?", "id": "Media Access Control Address." },
  { "en": "Apa Itu Osilator Kristal?", "id": "Pembangkit Detak Jantung Prosesor." },
  { "en": "Apa Fungsi Bootloader Pada Arduino?", "id": "Program Awal Memuat Kode." },
  { "en": "Apa Pin PWM Pada Arduino Uno?", "id": "Pin Bertanda Tilde." },
  { "en": "Apa Kepanjangan GPIO Pada Mikrokontroler?", "id": "General Purpose Input Output." },
  { "en": "Apa Kepanjangan EEPROM?", "id": "Electrically Erasable Programmable ROM." },
  { "en": "Apa Sifat Memori EEPROM?", "id": "Data Tersimpan Meski Listrik Mati." },
  { "en": "Apa Itu Seven Segment Common Anode?", "id": "Kutub Positif Jadi Satu." },
  { "en": "Apa Itu Seven Segment Common Cathode?", "id": "Kutub Negatif Jadi Satu." },
  { "en": "Apa Fungsi Driver Motor L298N?", "id": "Mengontrol Arah Putaran Motor DC." },
  { "en": "Apa Fungsi Relay Module?", "id": "Sakelar Elektronik Terisolasi." },
  { "en": "Apa Kepanjangan TTL (Transistor Transistor Logic)?", "id": "Transistor Transistor Logic." },
  { "en": "Apa Tegangan Logika Tinggi TTL?", "id": "5 Volt." },
  { "en": "Apa Kepanjangan CMOS (Complementary Metal Oxide)?", "id": "Complementary Metal Oxide Semiconductor." },
  { "en": "Apa Kelebihan IC CMOS Dibanding TTL?", "id": "Konsumsi Daya Lebih Rendah." },
  { "en": "Apa Kepanjangan RFID (Radio Frequency Identification)?", "id": "Radio Frequency Identification." },
  { "en": "Apa Kepanjangan NFC (Near Field Communication)?", "id": "Near Field Communication." },
  { "en": "Apa Rumus Reaktansi Total Seri RLC?", "id": "X = XL - XC." },
  { "en": "Apa Rumus Impedansi Z Rangkaian RLC?", "id": "Z = Akar (R^2 + X^2)." },
  { "en": "Apa Sudut Fasa Pada Beban Resistif Murni?", "id": "Nol Derajat." },
  { "en": "Apa Sudut Fasa Pada Beban Induktif Murni?", "id": "90 Derajat Lagging." },
  { "en": "Apa Sudut Fasa Pada Beban Kapasitif Murni?", "id": "90 Derajat Leading." },
  { "en": "Apa Itu Daya Nyata Atau Real Power?", "id": "Daya Yang Benar-Benar Digunakan." },
  { "en": "Apa Itu Segitiga Daya?", "id": "Hubungan P, Q, Dan S." },
  { "en": "Apa Kepanjangan RPM?", "id": "Revolutions Per Minute." },
  { "en": "Apa Alat Mengukur Kecepatan Putaran Motor?", "id": "Tachometer." },
  { "en": "Apa Itu Slip Ring Pada Generator?", "id": "Cincin Geser Penyalur Arus." },
  { "en": "Apa Itu Brushless DC Motor (BLDC)?", "id": "Motor DC Tanpa Sikat Arang." },
  { "en": "Apa Kelebihan Motor BLDC?", "id": "Lebih Awet Dan Minim Perawatan." },
  { "en": "Apa Fungsi Ballast Pada Lampu Neon?", "id": "Membatasi Arus Dan Pemicu Tegangan." },
  { "en": "Apa Fungsi Starter Pada Lampu TL?", "id": "Sakelar Otomatis Pemanas Elektroda." },
  { "en": "Apa Kepanjangan LED COB?", "id": "Chip On Board." },
  { "en": "Apa Kepanjangan SMD LED?", "id": "Surface Mounted Device LED." },
  { "en": "Apa Itu Lumen Per Watt?", "id": "Efikasi Atau Efisiensi Cahaya." },
  { "en": "Apa Itu Temperatur Warna Lampu?", "id": "Warna Cahaya Dalam Kelvin." },
  { "en": "Apa Warna Cahaya 3000 Kelvin?", "id": "Warm White Atau Kuning." },
  { "en": "Apa Warna Cahaya 6500 Kelvin?", "id": "Cool Day Light Atau Putih." },
  { "en": "Apa Itu Grounding Sistem TN-C-S?", "id": "Gabungan Tanah Dan Netral." },
  { "en": "Apa Rumus Kecepatan Sinkron Motor AC?", "id": "Ns = (120 x F) / P." },
  { "en": "Apa Itu Slip Pada Motor Induksi?", "id": "Selisih Kecepatan Sinkron Dan Rotor." },
  { "en": "Apa Rumus Persentase Slip Motor?", "id": "S = (Ns - Nr) / Ns." },
  { "en": "Apa Karakteristik Motor Universal?", "id": "Bisa Pakai Listrik AC Dan DC." },
  { "en": "Apa Kelebihan Motor Induksi Tiga Fasa?", "id": "Torsi Awal Tinggi Dan Konstruksi Kokoh." },
  { "en": "Apa Fungsi Buchholz Relay Pada Trafo?", "id": "Proteksi Gangguan Internal Trafo." },
  { "en": "Apa Penyebab Utama Trafo Panas Berlebih?", "id": "Beban Lebih Atau Pendinginan Buruk." },
  { "en": "Apa Jenis Minyak Pendingin Transformator?", "id": "Minyak Dialectric Atau Trafo Oil." },
  { "en": "Apa Fungsi Silica Gel Pada Trafo?", "id": "Menyerap Kelembapan Udara Pernapasan Trafo." },
  { "en": "Apa Warna Silica Gel Yang Masih Bagus?", "id": "Biru Atau Oranye." },
  { "en": "Apa Warna Silica Gel Yang Sudah Jenuh?", "id": "Merah Muda Atau Putih." },
  { "en": "Apa Fungsi Tap Changer Pada Trafo?", "id": "Mengubah Rasio Belitan Untuk Mengatur Tegangan." },
  { "en": "Apa Kepanjangan OLTC (On Load Tap Changer)?", "id": "On Load Tap Changer." },
  { "en": "Apa Itu Autotransformator?", "id": "Trafo Dengan Satu Gulungan Bersama." },
  { "en": "Apa Keuntungan Autotransformator?", "id": "Ukuran Lebih Kecil Dan Efisien." },
  { "en": "Apa Fungsi Differential Relay?", "id": "Membandingkan Arus Masuk Dan Keluar." },
  { "en": "Apa Fungsi Distance Relay?", "id": "Mengukur Impedansi Saluran Transmisi." },
  { "en": "Apa Fungsi Over Current Relay (OCR)?", "id": "Proteksi Terhadap Arus Lebih." },
  { "en": "Apa Fungsi Ground Fault Relay (GFR)?", "id": "Proteksi Gangguan Hubung Tanah." },
  { "en": "Apa Fungsi Reverse Power Relay?", "id": "Mencegah Daya Balik Ke Generator." },
  { "en": "Apa Kepanjangan IP Rating?", "id": "Ingress Protection Rating." },
  { "en": "Apa Arti Angka Pertama IP Rating?", "id": "Perlindungan Terhadap Benda Padat." },
  { "en": "Apa Arti Angka Kedua IP Rating?", "id": "Perlindungan Terhadap Cairan." },
  { "en": "Apa Arti Kode IP68?", "id": "Tahan Debu Dan Rendaman Air." },
  { "en": "Apa Fungsi Kabel Tray?", "id": "Rak Penyangga Kabel Instalasi." },
  { "en": "Apa Fungsi Pipa Conduit?", "id": "Pelindung Kabel Instalasi Listrik." },
  { "en": "Apa Fungsi Busduct Pada Gedung?", "id": "Pengganti Kabel Untuk Arus Besar." },
  { "en": "Apa Kepanjangan XLPE Pada Kabel?", "id": "Cross Linked Polyethylene." },
  { "en": "Apa Kepanjangan PVC Pada Kabel?", "id": "Poly Vinyl Chloride." },
  { "en": "Apa Beda Kabel NYA Dan NYM?", "id": "NYA Tunggal, NYM Majemuk." },
  { "en": "Apa Beda Kabel NYM Dan NYY?", "id": "NYY Tahan Tanam Dalam Tanah." },
  { "en": "Apa Tegangan Nominal Baterai Li-Ion?", "id": "3.7 Volt." },
  { "en": "Apa Tegangan Nominal Baterai NiMH?", "id": "1.2 Volt." },
  { "en": "Apa Tegangan Nominal Sel Aki Timbal?", "id": "2 Volt Per Sel." },
  { "en": "Apa Itu Efek Memori Baterai?", "id": "Kapasitas Berkurang Jika Cas Belum Kosong." },
  { "en": "Apa Jenis Baterai Tanpa Efek Memori?", "id": "Lithium Ion." },
  { "en": "Apa Rangkaian Penambah Tegangan Baterai?", "id": "Rangkaian Seri." },
  { "en": "Apa Rangkaian Penambah Kapasitas Baterai?", "id": "Rangkaian Paralel." },
  { "en": "Apa Satuan Energi Baterai Watt-Hour?", "id": "Wh = V x Ah." },
  { "en": "Apa Fungsi BMS (Battery Management System)?", "id": "Mengamankan Dan Menyeimbangkan Baterai." },
  { "en": "Apa Itu Komponen Schottky Diode?", "id": "Dioda Dengan Drop Tegangan Rendah." },
  { "en": "Apa Kelebihan Schottky Diode?", "id": "Switching Cepat Dan Efisien." },
  { "en": "Apa Itu Varactor Diode?", "id": "Dioda Dengan Kapasitansi Berubah." },
  { "en": "Apa Itu Photodiode?", "id": "Dioda Pengubah Cahaya Jadi Arus." },
  { "en": "Apa Kaki Transistor NPN?", "id": "Panah Emitor Keluar." },
  { "en": "Apa Kaki Transistor PNP?", "id": "Panah Emitor Masuk." },
  { "en": "Apa Kondisi Transistor Cut-Off?", "id": "Sakelar Terbuka Atau Mati." },
  { "en": "Apa Kondisi Transistor Saturasi?", "id": "Sakelar Tertutup Atau On Penuh." },
  { "en": "Apa Rumus Penguatan Op-Amp Inverting?", "id": "Av = -Rf / Rin." },
  { "en": "Apa Rumus Penguatan Op-Amp Non-Inverting?", "id": "Av = 1 + (Rf / Rin)." },
  { "en": "Apa Fungsi Rangkaian Voltage Follower?", "id": "Buffer Atau Penyangga Impedansi." },
  { "en": "Apa Fungsi Schmitt Trigger?", "id": "Mengubah Gelombang Menjadi Kotak Bersih." },
  { "en": "Apa Fungsi IC Timer 555?", "id": "Pewaktu Dan Pembangkit Pulsa." },
  { "en": "Apa Mode Astable Multivibrator?", "id": "Output Berkedip Terus Menerus." },
  { "en": "Apa Mode Monostable Multivibrator?", "id": "Output Aktif Sekali Saat Dipicu." },
  { "en": "Apa Kepanjangan ASCII?", "id": "American Standard Code Information Interchange." },
  { "en": "Apa Itu Parity Bit?", "id": "Bit Pengecek Kesalahan Data." },
  { "en": "Apa Itu Baud Rate?", "id": "Kecepatan Simbol Data Per Detik." },
  { "en": "Apa Kepanjangan BCD (Binary Coded Decimal)?", "id": "Binary Coded Decimal." },
  { "en": "Apa Hukum De Morgan Pertama?", "id": "NOT (A AND B) = (NOT A) OR (NOT B)." },
  { "en": "Apa Fungsi Peta Karnaugh (K-Map)?", "id": "Menyederhanakan Persamaan Logika." },
  { "en": "Apa Kepanjangan LSB (Least Significant Bit)?", "id": "Least Significant Bit." },
  { "en": "Apa Kepanjangan MSB (Most Significant Bit)?", "id": "Most Significant Bit." },
  { "en": "Apa Fungsi Kabel Coaxial?", "id": "Transmisi Frekuensi Radio." },
  { "en": "Apa Impedansi Kabel Antena TV?", "id": "75 Ohm." },
  { "en": "Apa Impedansi Kabel Pemancar Radio?", "id": "50 Ohm." },
  { "en": "Apa Fungsi Waveguide?", "id": "Pemandu Gelombang Mikro." },
  { "en": "Apa Alat Sambung Fiber Optik?", "id": "Fusion Splicer." },
  { "en": "Apa Alat Ukur Putus Fiber Optik?", "id": "OTDR." },
  { "en": "Apa Fungsi Spectrum Analyzer?", "id": "Menganalisis Spektrum Frekuensi Sinyal." },
  { "en": "Apa Fungsi Function Generator?", "id": "Pembangkit Gelombang Sinus Kotak Segitiga." },
  { "en": "Apa Fungsi Logic Probe?", "id": "Mendeteksi Logika High Atau Low." },
  { "en": "Apa Fungsi Jembatan Wheatstone?", "id": "Mengukur Hambatan Dengan Presisi." },
  { "en": "Apa Syarat Jembatan Wheatstone Seimbang?", "id": "R1 x R3 = R2 x R4." },
  { "en": "Apa Fungsi Jembatan Kelvin?", "id": "Mengukur Hambatan Sangat Kecil." },
  { "en": "Apa Fungsi Jembatan Maxwell?", "id": "Mengukur Induktansi Kumparan." },
  { "en": "Apa Beda Potensiometer Linear Dan Logaritmik?", "id": "Perubahan Nilai Hambatan Per Putaran." },
  { "en": "Apa Fungsi Trimpot?", "id": "Potensiometer Setelan Obeng." },
  { "en": "Apa Fungsi Flux Saat Menyolder?", "id": "Membersihkan Oksidasi Dan Memudahkan Timah." },
  { "en": "Apa Fungsi Desoldering Pump?", "id": "Menyedot Timah Cair." },
  { "en": "Apa Lapisan Hijau Pada PCB?", "id": "Solder Mask." },
  { "en": "Apa Lapisan Teks Putih Pada PCB?", "id": "Silkscreen." },
  { "en": "Apa Itu Via Pada PCB?", "id": "Lubang Penghubung Antar Layer." },
  { "en": "Apa Kepanjangan THT (Through Hole Technology)?", "id": "Through Hole Technology." },
  { "en": "Apa Hukum Coulomb Tentang Gaya Listrik?", "id": "F = K x (Q1 x Q2) / R^2." },
  { "en": "Apa Itu Permeabilitas Magnetik?", "id": "Kemampuan Bahan Mengalirkan Fluks." },
  { "en": "Apa Itu Permitivitas Listrik?", "id": "Kemampuan Bahan Menyimpan Medan Listrik." },
  { "en": "Apa Aturan Tangan Kanan Fleming?", "id": "Untuk Generator Listrik." },
  { "en": "Apa Aturan Tangan Kiri Fleming?", "id": "Untuk Motor Listrik." },
  { "en": "Apa Fungsi Galvanometer?", "id": "Mendeteksi Arus Listrik Kecil." },
  { "en": "Apa Fungsi Resistor Shunt Pada Amperemeter?", "id": "Memperbesar Batas Ukur Arus." },
  { "en": "Apa Fungsi Resistor Multiplier Pada Voltmeter?", "id": "Memperbesar Batas Ukur Tegangan." },
  { "en": "Apa Prinsip Alat Ukur Besi Putar?", "id": "Gaya Tolak Menolak Medan Magnet." },
  { "en": "Apa Penyebab Meteran Listrik Berputar Mundur?", "id": "Kesalahan Sambungan Kabel." },
  { "en": "Apa Jumlah Digit Token Listrik PLN?", "id": "Dua Puluh Digit." },
  { "en": "Apa Itu Power Sag?", "id": "Penurunan Tegangan Sesaat." },
  { "en": "Apa Itu Power Swell?", "id": "Kenaikan Tegangan Sesaat." },
  { "en": "Apa Itu Flicker Pada Lampu?", "id": "Kedipan Akibat Fluktuasi Tegangan." },
  { "en": "Apa Kepanjangan GIS (Gas Insulated Switchgear)?", "id": "Gas Insulated Switchgear." },
  { "en": "Apa Kepanjangan AIS (Air Insulated Switchgear)?", "id": "Air Insulated Switchgear." },
  { "en": "Apa Kepanjangan MPPT Pada Panel Surya?", "id": "Maximum Power Point Tracking." },
  { "en": "Apa Fungsi MPPT Pada Solar Controller?", "id": "Mengoptimalkan Daya Keluaran Panel." },
  { "en": "Apa Bahan Utama Sel Surya Monokristalin?", "id": "Silikon Kristal Tunggal Murni." },
  { "en": "Apa Kelebihan Panel Surya Polikristalin?", "id": "Harga Lebih Ekonomis." },
  { "en": "Apa Satuan Intensitas Cahaya Matahari?", "id": "Watt Per Meter Persegi." },
  { "en": "Apa Itu Sistem PLTS Hybrid?", "id": "Gabungan Listrik Surya Dan PLN." },
  { "en": "Apa Komponen Pengaman Petir Panel Surya?", "id": "DC Surge Protection Device." },
  { "en": "Apa Fungsi Filter Low Pass?", "id": "Meloloskan Sinyal Frekuensi Rendah." },
  { "en": "Apa Fungsi Filter High Pass?", "id": "Meloloskan Sinyal Frekuensi Tinggi." },
  { "en": "Apa Fungsi Filter Band Pass?", "id": "Meloloskan Pita Frekuensi Tertentu." },
  { "en": "Apa Fungsi Filter Band Stop?", "id": "Menahan Pita Frekuensi Tertentu." },
  { "en": "Apa Itu Frekuensi Cut-Off?", "id": "Titik Batas Pemotongan Frekuensi." },
  { "en": "Apa Syarat Teorema Sampling Nyquist?", "id": "Fs >= 2 x Fmax." },
  { "en": "Apa Itu Aliasing Pada Sinyal Digital?", "id": "Cacat Sinyal Akibat Sampling Rendah." },
  { "en": "Apa Kepanjangan DSP (Digital Signal Processing)?", "id": "Digital Signal Processing." },
  { "en": "Apa Kepanjangan FFT (Fast Fourier Transform)?", "id": "Fast Fourier Transform." },
  { "en": "Apa Fungsi Transformasi Fourier?", "id": "Mengubah Domain Waktu Ke Frekuensi." },
  { "en": "Apa Sifat Bahan Ferromagnetik?", "id": "Sangat Kuat Ditarik Magnet." },
  { "en": "Apa Contoh Logam Ferromagnetik?", "id": "Besi, Nikel, Dan Kobalt." },
  { "en": "Apa Sifat Bahan Paramagnetik?", "id": "Ditarik Lemah Oleh Magnet." },
  { "en": "Apa Contoh Bahan Paramagnetik?", "id": "Aluminium Dan Platina." },
  { "en": "Apa Sifat Bahan Diamagnetik?", "id": "Ditolak Lemah Oleh Magnet." },
  { "en": "Apa Contoh Bahan Diamagnetik?", "id": "Tembaga Dan Emas." },
  { "en": "Apa Titik Curie Pada Magnet?", "id": "Suhu Hilangnya Sifat Kemagnetan." },
  { "en": "Apa Fungsi Soft Starter Motor?", "id": "Mengurangi Lonjakan Arus Awal." },
  { "en": "Apa Perbedaan Soft Starter Dan VSD?", "id": "VSD Bisa Mengatur Kecepatan." },
  { "en": "Apa Itu Pengereman Regeneratif Pada EV?", "id": "Pengereman Mengisi Ulang Baterai." },
  { "en": "Apa Satuan Kapasitas Baterai Mobil Listrik?", "id": "Kilowatt Hour." },
  { "en": "Apa Kepanjangan BEV (Battery Electric Vehicle)?", "id": "Battery Electric Vehicle." },
  { "en": "Apa Kepanjangan HEV (Hybrid Electric Vehicle)?", "id": "Hybrid Electric Vehicle." },
  { "en": "Apa Kepanjangan PHEV (Plug-in Hybrid)?", "id": "Plug-in Hybrid Electric Vehicle." },
  { "en": "Apa Fungsi On Board Charger EV?", "id": "Mengubah AC Grid Ke DC Baterai." },
  { "en": "Apa Konektor Cas Mobil Listrik Umum?", "id": "Type 2 Dan CCS." },
  { "en": "Apa Itu Transistor Darlington?", "id": "Dua Transistor Sambungan Ganda." },
  { "en": "Apa Keuntungan Pasangan Darlington?", "id": "Penguatan Arus Sangat Besar." },
  { "en": "Apa Fungsi Rangkaian Push-Pull Amplifier?", "id": "Menguatkan Sinyal Positif Dan Negatif." },
  { "en": "Apa Itu Crossover Distortion?", "id": "Cacat Sinyal Di Titik Nol." },
  { "en": "Apa Fungsi Kapasitor Kopling?", "id": "Memblokir DC Meloloskan AC." },
  { "en": "Apa Fungsi Kapasitor Bypass?", "id": "Membuang Noise Ke Ground." },
  { "en": "Apa Itu Impedansi Matching?", "id": "Menyamakan Impedansi Sumber Dan Beban." },
  { "en": "Apa Efek Mismatched Impedance?", "id": "Pantulan Sinyal Dan Rugi Daya." },
  { "en": "Apa Kepanjangan VSWR (Voltage Standing Wave)?", "id": "Voltage Standing Wave Ratio." },
  { "en": "Apa Nilai VSWR Yang Sempurna?", "id": "Satu Banding Satu." },
  { "en": "Apa Fungsi Dummy Load?", "id": "Beban Tiruan Untuk Pengujian." },
  { "en": "Apa Kepanjangan RF (Radio Frequency)?", "id": "Radio Frequency." },
  { "en": "Apa Pita Frekuensi UHF?", "id": "Ultra High Frequency." },
  { "en": "Apa Pita Frekuensi VHF?", "id": "Very High Frequency." },
  { "en": "Apa Fungsi Balun Pada Antena?", "id": "Penyesuai Balanced Dan Unbalanced." },
  { "en": "Apa Itu Pola Radiasi Antena?", "id": "Arah Pancaran Sinyal Antena." },
  { "en": "Apa Itu Antena Omnidirectional?", "id": "Memancar Ke Segala Arah." },
  { "en": "Apa Kepanjangan RTD (Resistance Temperature Detector)?", "id": "Resistance Temperature Detector." },
  { "en": "Apa Sensor RTD Paling Populer?", "id": "PT100." },
  { "en": "Apa Nilai Resistansi PT100 Saat 0°C?", "id": "100 Ohm." },
  { "en": "Apa Fungsi Load Cell?", "id": "Sensor Pengukur Berat." },
  { "en": "Apa Prinsip Kerja Load Cell?", "id": "Perubahan Hambatan Strain Gauge." },
  { "en": "Apa Fungsi Rotary Encoder?", "id": "Mengukur Posisi Sudut Putaran." },
  { "en": "Apa Itu Limit Switch?", "id": "Sakelar Pembatas Gerakan Mekanik." },
  { "en": "Apa Fungsi Solenoid Valve?", "id": "Katup Kran Kendali Listrik." },
  { "en": "Apa Kepanjangan HMI (Human Machine Interface)?", "id": "Human Machine Interface." },
  { "en": "Apa Fungsi Watchdog Timer Mikrokontroler?", "id": "Reset Sistem Jika Program Macet." },
  { "en": "Apa Itu Brown Out Reset?", "id": "Reset Saat Tegangan Turun." },
  { "en": "Apa Itu Clock Speed Prosesor?", "id": "Kecepatan Eksekusi Instruksi." },
  { "en": "Apa Fungsi Thermal Fuse Pada Kipas?", "id": "Putus Jika Suhu Terlalu Panas." },
  { "en": "Apa Komponen Utama Pembangkit Listrik Panas Bumi?", "id": "Turbin Uap Geotermal." },
  { "en": "Apa Sumber Energi Biomassa?", "id": "Limbah Organik Tumbuhan Hewan." },
  { "en": "Apa Kepanjangan AVR (Automatic Voltage Regulator)?", "id": "Automatic Voltage Regulator." },
  { "en": "Apa Fungsi AVR Pada Genset?", "id": "Menstabilkan Tegangan Output Genset." },
  { "en": "Apa Itu Andongan Atau Sag Kabel?", "id": "Lengkungan Kabel Antara Tiang." },
  { "en": "Apa Faktor Penyebab Sag Kabel?", "id": "Berat Kabel, Suhu, Jarak Tiang." },
  { "en": "Apa Fungsi Damper Pada SUTET?", "id": "Peredam Getaran Akibat Angin." },
  { "en": "Apa Kepanjangan OPGW (Optical Ground Wire)?", "id": "Optical Ground Wire." },
  { "en": "Apa Fungsi Ganda Kabel OPGW?", "id": "Grounding Dan Komunikasi Fiber." },
  { "en": "Apa Itu Isolator Piringan Atau Disc?", "id": "Isolator Gantung Tegangan Tinggi." },
  { "en": "Apa Bahan Isolator Piringan Umum?", "id": "Keramik, Kaca, Atau Polimer." },
  { "en": "Apa Kepanjangan SCADA Master Station?", "id": "Pusat Kontrol Dan Monitor." },
  { "en": "Apa Kepanjangan RTU (Remote Terminal Unit)?", "id": "Remote Terminal Unit." },
  { "en": "Apa Rumus Daya Reaktif Q?", "id": "Q = V x I x Sin Phi." },
  { "en": "Apa Rumus Daya Semu S?", "id": "S = V x I." },
  { "en": "Apa Rumus Energi Potensial Kapasitor?", "id": "E = 0.5 x C x V^2." },
  { "en": "Apa Rumus Energi Potensial Induktor?", "id": "E = 0.5 x L x I^2." },
  { "en": "Apa Satuan Konduktansi Listrik?", "id": "Siemens." },
  { "en": "Apa Kebalikan Dari Resistansi?", "id": "Konduktansi." },
  { "en": "Apa Alat Ukur Intensitas Cahaya?", "id": "Lux Meter." },
  { "en": "Apa Alat Ukur Kebisingan Suara?", "id": "Sound Level Meter." },
  { "en": "Apa Alat Ukur Kecepatan Angin?", "id": "Anemometer." },
  { "en": "Apa Kepanjangan SOP Dalam Bekerja?", "id": "Standar Operasional Prosedur." },
  { "en": "Apa Warna Kabel Positif DC Standar?", "id": "Merah." },
  { "en": "Apa Warna Kabel Negatif DC Standar?", "id": "Hitam." },
  { "en": "Apa Kepanjangan SPKLU (Stasiun Pengisian Kendaraan)?", "id": "Stasiun Pengisian Kendaraan Listrik Umum." },
  { "en": "Apa Tipe Baterai Laptop Umum?", "id": "Lithium Ion 18650." },
  { "en": "Apa Itu Power Bank?", "id": "Penyimpan Daya Portabel." },
  { "en": "Apa Kepanjangan mAh?", "id": "Milli Ampere Hour." },
  { "en": "Apa Arti Kapasitas 10000 mAh?", "id": "Sepuluh Ampere Selama Satu Jam." },
  { "en": "Apa Fungsi Protokol MQTT?", "id": "Komunikasi Ringan Untuk IoT." },
  { "en": "Apa Kepanjangan HTTP?", "id": "Hypertext Transfer Protocol." },
  { "en": "Apa Itu Server Broker Pada IoT?", "id": "Perantara Pesan Antar Perangkat." },
  { "en": "Apa Itu Firmware?", "id": "Perangkat Lunak Tertanam Di Hardware." },
  { "en": "Apa Proses Flashing Mikrokontroler?", "id": "Memasukkan Program Ke Chip." },
  { "en": "Apa Itu Debugging?", "id": "Mencari Dan Memperbaiki Kesalahan Program." },
  { "en": "Apa Kepanjangan SLD (Single Line Diagram)?", "id": "Single Line Diagram." },
  { "en": "Apa Fungsi Single Line Diagram?", "id": "Gambar Sederhana Sistem Tenaga Listrik." },
  { "en": "Apa Itu Beban Puncak Listrik?", "id": "Pemakaian Listrik Tertinggi Harian." },
  { "en": "Apa Kepanjangan WBP (Waktu Beban Puncak)?", "id": "Waktu Beban Puncak." },
  { "en": "Apa Jam Waktu Beban Puncak PLN?", "id": "Jam 17.00 Sampai 22.00." },
  { "en": "Apa Kepanjangan LWBP (Luar Waktu Beban Puncak)?", "id": "Luar Waktu Beban Puncak." },
  { "en": "Apa Itu Blackout Pada Sistem Listrik?", "id": "Padam Listrik Total Area Luas." },
  { "en": "Apa Itu Brownout Pada Sistem Listrik?", "id": "Penurunan Tegangan Bukan Padam Total." },
  { "en": "Apa Fungsi Kapasitor Coupling Pada Audio?", "id": "Memblokir Arus DC Meloloskan Audio." },
  { "en": "Apa Fungsi Kapasitor Decoupling Pada IC?", "id": "Menstabilkan Tegangan Suplai IC." },
  { "en": "Apa IC Regulator Tegangan Positif 5 Volt?", "id": "IC 7805." },
  { "en": "Apa IC Regulator Tegangan Negatif 5 Volt?", "id": "IC 7905." },
  { "en": "Apa IC Regulator Tegangan Positif 12 Volt?", "id": "IC 7812." },
  { "en": "Apa IC Regulator Tegangan Variabel Populer?", "id": "LM317." },
  { "en": "Apa Fungsi Pendingin Pada IC Regulator?", "id": "Membuang Panas Ke Udara." },
  { "en": "Apa Kepanjangan SMPS (Switching Mode Power Supply)?", "id": "Switching Mode Power Supply." },
  { "en": "Apa Kelebihan Power Supply Switching?", "id": "Efisien, Ringan, Dan Ukuran Kecil." },
  { "en": "Apa Kepanjangan EMI (Electromagnetic Interference)?", "id": "Electromagnetic Interference." },
  { "en": "Apa Fungsi Ferrite Bead Pada Kabel?", "id": "Meredam Gangguan Frekuensi Tinggi." },
  { "en": "Apa Itu Faraday Cage Atau Sangkar Faraday?", "id": "Pelindung Dari Medan Elektromagnetik." },
  { "en": "Apa Kepanjangan ASK (Amplitude Shift Keying)?", "id": "Amplitude Shift Keying." },
  { "en": "Apa Kepanjangan FSK (Frequency Shift Keying)?", "id": "Frequency Shift Keying." },
  { "en": "Apa Kepanjangan PSK (Phase Shift Keying)?", "id": "Phase Shift Keying." },
  { "en": "Apa Kepanjangan QAM (Quadrature Amplitude Modulation)?", "id": "Quadrature Amplitude Modulation." },
  { "en": "Apa Itu Modulasi Digital?", "id": "Pengubahan Sinyal Data Ke Gelombang." },
  { "en": "Apa Kepanjangan Modem (Modulator Demodulator)?", "id": "Modulator Demodulator." },
  { "en": "Apa Fungsi Utama Modem?", "id": "Mengubah Sinyal Digital Ke Analog." },
  { "en": "Apa Itu Fiber Optik Single Mode?", "id": "Serat Optik Inti Sangat Kecil." },
  { "en": "Apa Itu Fiber Optik Multi Mode?", "id": "Serat Optik Inti Lebih Besar." },
  { "en": "Apa Warna Kabel Patch Cord Single Mode?", "id": "Kuning." },
  { "en": "Apa Warna Kabel Patch Cord Multi Mode?", "id": "Oranye Atau Aqua." },
  { "en": "Apa Konektor Fiber Optik Kotak Biru?", "id": "Konektor SC." },
  { "en": "Apa Konektor Fiber Optik Bulat Logam?", "id": "Konektor ST." },
  { "en": "Apa Konektor Fiber Optik Kecil?", "id": "Konektor LC." },
  { "en": "Apa Kepanjangan FPGA (Field Programmable Gate Array)?", "id": "Field Programmable Gate Array." },
  { "en": "Apa Perbedaan FPGA Dan Mikrokontroler?", "id": "FPGA Berbasis Gerbang Logika Hardware." },
  { "en": "Apa Bahasa Pemrograman Untuk FPGA?", "id": "VHDL Atau Verilog." },
  { "en": "Apa Itu Clock Cycle?", "id": "Satu Siklus Detak Prosesor." },
  { "en": "Apa Itu Interrupt Pada Mikrokontroler?", "id": "Penghentian Sementara Program Utama." },
  { "en": "Apa Fungsi Pin Reset Pada Mikrokontroler?", "id": "Mengulang Program Dari Awal." },
  { "en": "Apa Kepanjangan SRAM (Static Random Access Memory)?", "id": "Static Random Access Memory." },
  { "en": "Apa Kepanjangan DRAM (Dynamic Random Access Memory)?", "id": "Dynamic Random Access Memory." },
  { "en": "Apa Beda SRAM Dan DRAM?", "id": "SRAM Lebih Cepat Tapi Mahal." },
  { "en": "Apa Fungsi Transistor Sebagai Penguat Kelas B?", "id": "Bekerja Setengah Siklus Gelombang." },
  { "en": "Apa Masalah Utama Penguat Kelas B?", "id": "Cacat Persimpangan Atau Crossover Distortion." },
  { "en": "Apa Solusi Cacat Crossover Kelas B?", "id": "Menggunakan Penguat Kelas AB." },
  { "en": "Apa Kepanjangan SoC (System On Chip)?", "id": "System On Chip." },
  { "en": "Apa Contoh Mikrokontroler Berbasis SoC?", "id": "ESP32 Atau Raspberry Pi." },
  { "en": "Apa Fungsi Sensor Gyroscope?", "id": "Mengukur Kecepatan Sudut Rotasi." },
  { "en": "Apa Fungsi Sensor Accelerometer?", "id": "Mengukur Percepatan Linear Objek." },
  { "en": "Apa Kepanjangan IMU (Inertial Measurement Unit)?", "id": "Inertial Measurement Unit." },
  { "en": "Apa Fungsi Sensor LVDT (Linear Variable Differential)?", "id": "Mengukur Pergeseran Posisi Linear." },
  { "en": "Apa Jenis Termokopel Paling Umum?", "id": "Tipe K." },
  { "en": "Apa Rentang Suhu Termokopel Tipe K?", "id": "-200 Hingga 1250 Derajat Celcius." },
  { "en": "Apa Kepanjangan NCV (Non Contact Voltage)?", "id": "Non Contact Voltage." },
  { "en": "Apa Fungsi Fitur NCV Pada Multimeter?", "id": "Deteksi Kabel Bertegangan Tanpa Sentuh." },
  { "en": "Apa Itu True RMS Pada Multimeter?", "id": "Akurasi Tinggi Gelombang Non Sinus." },
  { "en": "Apa Rumus Konstanta Dielektrik?", "id": "K = C / C0." },
  { "en": "Apa Satuan Kuat Medan Listrik?", "id": "Volt Per Meter." },
  { "en": "Apa Itu Creepage Distance Pada Isolator?", "id": "Jarak Rayap Permukaan Isolator." },
  { "en": "Apa Itu Clearance Distance Pada Panel?", "id": "Jarak Bebas Udara Antar Konduktor." },
  { "en": "Apa Fungsi Minyak Trafo Selain Pendingin?", "id": "Sebagai Isolator Cair." },
  { "en": "Apa Itu Breakdown Voltage Minyak Trafo?", "id": "Tegangan Tembus Minyak." },
  { "en": "Apa Istilah Flashover Pada Isolator?", "id": "Loncatan Api Melalui Permukaan." },
  { "en": "Apa Kepanjangan HVDC (High Voltage Direct Current)?", "id": "High Voltage Direct Current." },
  { "en": "Apa Keuntungan Transmisi HVDC Jarak Jauh?", "id": "Rugi Daya Lebih Kecil." },
  { "en": "Apa Kepanjangan PID Tuning?", "id": "Pengaturan Parameter Kontroler PID." },
  { "en": "Apa Itu Overshoot Pada Respon Sistem?", "id": "Lonjakan Melebihi Setpoint Awal." },
  { "en": "Apa Itu Settling Time?", "id": "Waktu Mencapai Kestabilan Output." },
  { "en": "Apa Itu Rise Time?", "id": "Waktu Naik Sinyal Ke Target." },
  { "en": "Apa Fungsi Transformasi Laplace Di Elektro?", "id": "Analisis Sistem Kendali Analog." },
  { "en": "Apa Fungsi Transformasi Z Di Elektro?", "id": "Analisis Sistem Kendali Digital." },
  { "en": "Apa Syarat Sistem Stabil Pada Bidang S?", "id": "Pole Di Sebelah Kiri." },
  { "en": "Apa Itu Diagram Bode?", "id": "Grafik Respon Frekuensi Sistem." },
  { "en": "Apa Itu Gain Margin?", "id": "Batas Penguatan Agar Tetap Stabil." },
  { "en": "Apa Kepanjangan HRC Fuse (High Rupturing Capacity)?", "id": "High Rupturing Capacity Fuse." },
  { "en": "Apa Kelebihan HRC Fuse?", "id": "Mampu Memutus Arus Hubung Singkat Besar." },
  { "en": "Apa Itu Kabel Twisted Pair?", "id": "Kabel Pasangan Berpilin." },
  { "en": "Apa Fungsi Pilinan Pada Kabel UTP?", "id": "Mengurangi Induksi Elektromagnetik Luar." },
  { "en": "Apa Kepanjangan STP (Shielded Twisted Pair)?", "id": "Shielded Twisted Pair." },
  { "en": "Apa Beda Kabel UTP Dan STP?", "id": "STP Memiliki Pelindung Aluminium." },
  { "en": "Apa Kepanjangan PoE (Power Over Ethernet)?", "id": "Power Over Ethernet." },
  { "en": "Apa Manfaat Teknologi PoE?", "id": "Listrik Dan Data Satu Kabel." },
  { "en": "Apa Tegangan PoE Standar?", "id": "48 Volt." },
  { "en": "Apa Kepanjangan CCTV (Closed Circuit Television)?", "id": "Closed Circuit Television." },
  { "en": "Apa Kepanjangan DVR (Digital Video Recorder)?", "id": "Digital Video Recorder." },
  { "en": "Apa Kepanjangan NVR (Network Video Recorder)?", "id": "Network Video Recorder." },
  { "en": "Apa Beda DVR Dan NVR?", "id": "NVR Untuk Kamera IP." },
  { "en": "Apa Satuan Resolusi Kamera CCTV?", "id": "Megapixel." },
  { "en": "Apa Fungsi Infrared Pada CCTV?", "id": "Melihat Dalam Kondisi Gelap." },
  { "en": "Apa Itu MCB Karakteristik C?", "id": "Trip Saat 5 Sampai 10 In." },
  { "en": "Apa Penggunaan MCB Karakteristik C?", "id": "Lampu Dan Motor Kecil." },
  { "en": "Apa Itu MCB Karakteristik D?", "id": "Trip Saat 10 Sampai 20 In." },
  { "en": "Apa Penggunaan MCB Karakteristik D?", "id": "Mesin Industri Arus Start Besar." },
  { "en": "Apa Rumus Kecepatan Sudut Omega?", "id": "ω = 2 x π x f." },
  { "en": "Apa Nilai Pi Dalam Matematika?", "id": "3.14 Atau 22 / 7." },
  { "en": "Apa Rumus Energi Kinetik Listrik?", "id": "E = q x V." },
  { "en": "Apa Nilai Muatan Satu Elektron?", "id": "1.6 x 10^-19 C." },
  { "en": "Apa Kecepatan Cahaya Dalam Vakum?", "id": "3 x 10^8 m/s." },
  { "en": "Apa Kepanjangan ONAN Pada Trafo?", "id": "Oil Natural Air Natural." },
  { "en": "Apa Kepanjangan ONAF Pada Trafo?", "id": "Oil Natural Air Forced." },
  { "en": "Apa Fungsi Conservator Pada Trafo?", "id": "Menampung Pemuaian Minyak Trafo." },
  { "en": "Apa Fungsi Breather Pada Trafo?", "id": "Saluran Pernapasan Udara Trafo." },
  { "en": "Apa Fungsi Bushing Trafo?", "id": "Isolator Terminal Tegangan Tinggi." },
  { "en": "Apa Itu Partial Discharge?", "id": "Peluahan Listrik Sebagian Pada Isolasi." },
  { "en": "Apa Fungsi Pengujian Tan Delta?", "id": "Mengetahui Kualitas Isolasi Trafo." },
  { "en": "Apa Alat Deteksi Panas Kabel?", "id": "Thermal Camera Atau Thermogun." },
  { "en": "Apa Fungsi Phase Sequence Indicator?", "id": "Mengecek Urutan Fasa R S T." },
  { "en": "Apa Fungsi Earth Tester?", "id": "Mengukur Tahanan Pembumian Tanah." },
  { "en": "Apa Satuan Tahanan Pentanahan?", "id": "Ohm." },
  { "en": "Apa Nilai Tahanan Grounding Yang Baik?", "id": "Di Bawah Lima Ohm." },
  { "en": "Apa Kepanjangan VVVF Pada Inverter?", "id": "Variable Voltage Variable Frequency." },
  { "en": "Apa Fungsi Chopper DC?", "id": "Pengubah Tegangan DC Ke DC." },
  { "en": "Apa Fungsi Buck Converter?", "id": "Menurunkan Tegangan DC." },
  { "en": "Apa Fungsi Boost Converter?", "id": "Menaikkan Tegangan DC." },
  { "en": "Apa Fungsi Buck-Boost Converter?", "id": "Bisa Menaikkan Dan Menurunkan Tegangan." },
  { "en": "Apa Definisi Duty Cycle?", "id": "Rasio Waktu On Terhadap Periode." },
  { "en": "Apa Rumus Tegangan Output Buck?", "id": "Vout = D x Vin." },
  { "en": "Apa Rumus Tegangan Output Boost?", "id": "Vout = Vin / (1 - D)." },
  { "en": "Apa Komponen Utama Snubber Circuit?", "id": "Resistor Dan Kapasitor." },
  { "en": "Apa Fungsi Snubber Circuit?", "id": "Meredam Lonjakan Tegangan Sesaat." },
  { "en": "Apa Perbedaan MOSFET Dan IGBT?", "id": "IGBT Tahan Tegangan Lebih Tinggi." },
  { "en": "Apa Itu Latching Current Thyristor?", "id": "Arus Minimal Agar Tetap On." },
  { "en": "Apa Itu Holding Current Thyristor?", "id": "Arus Minimal Sebelum Mati." },
  { "en": "Apa Operasi Quadrant TRIAC?", "id": "Bisa Memicu Di Empat Mode." },
  { "en": "Apa Fungsi Komponen DIAC?", "id": "Pemicu Gate TRIAC." },
  { "en": "Apa Komponen UJT (Unijunction Transistor)?", "id": "Transistor Satu Sambungan PN." },
  { "en": "Apa Batas Efisiensi Sel Surya?", "id": "Batas Shockley Queisser." },
  { "en": "Apa Itu Penstock PLTA?", "id": "Pipa Pesat Pengalir Air." },
  { "en": "Apa Fungsi Surge Tank PLTA?", "id": "Meredam Tekanan Water Hammer." },
  { "en": "Apa Fungsi Governor Generator?", "id": "Mengatur Putaran Dan Frekuensi." },
  { "en": "Apa Fungsi Exciter Generator?", "id": "Memberi Arus Penguatan Rotor." },
  { "en": "Apa Mode Operasi Islanding?", "id": "Terpisah Dari Jaringan Utama." },
  { "en": "Apa Itu Load Shedding?", "id": "Pelepasan Beban Saat Darurat." },
  { "en": "Apa Itu Black Start?", "id": "Menyalakan Pembangkit Tanpa Listrik Luar." },
  { "en": "Apa Protokol Komunikasi Industri Populer?", "id": "Modbus, Profibus, Dan Fieldbus." },
  { "en": "Apa Media Transmisi Modbus RTU?", "id": "Kabel Serial RS485." },
  { "en": "Apa Impedansi Kabel RS485?", "id": "120 Ohm." },
  { "en": "Apa Jumlah Kabel RS485?", "id": "Dua Kabel Data Twisted Pair." },
  { "en": "Apa Protokol Gardu Induk Modern?", "id": "IEC 61850." },
  { "en": "Apa Itu OSI Layer Physical?", "id": "Lapisan Fisik Kabel Dan Sinyal." },
  { "en": "Apa Itu OSI Layer Data Link?", "id": "Lapisan MAC Address Dan Frame." },
  { "en": "Apa Itu OSI Layer Network?", "id": "Lapisan IP Address Dan Routing." },
  { "en": "Apa Panjang Bit IPv4?", "id": "32 Bit." },
  { "en": "Apa Panjang Bit IPv6?", "id": "128 Bit." },
  { "en": "Apa Fungsi Subnet Mask?", "id": "Membedakan Network Dan Host ID." },
  { "en": "Apa Fungsi Gateway Jaringan?", "id": "Gerbang Ke Jaringan Lain." },
  { "en": "Apa Kepanjangan CAN Bus?", "id": "Controller Area Network." },
  { "en": "Apa Aplikasi Utama CAN Bus?", "id": "Sistem Kelistrikan Otomotif." },
  { "en": "Apa Nilai Resistor Terminasi CAN?", "id": "120 Ohm." },
  { "en": "Apa Level Tegangan RS232?", "id": "Positif Dan Negatif 12 Volt." },
  { "en": "Apa Sifat Komunikasi RS485?", "id": "Differential Signaling Half Duplex." },
  { "en": "Apa Sifat Sinyal HDMI?", "id": "Digital Tanpa Kompresi." },
  { "en": "Apa Sifat Sinyal VGA?", "id": "Analog Video." },
  { "en": "Apa Output Rangkaian Integrator?", "id": "Integral Dari Sinyal Input." },
  { "en": "Apa Output Rangkaian Differentiator?", "id": "Turunan Dari Sinyal Input." },
  { "en": "Apa Fungsi Schmitt Trigger Comparator?", "id": "Mengurangi Noise Pada Sinyal Digital." },
  { "en": "Apa Kelebihan Instrumentation Amplifier?", "id": "Noise Rendah Dan Presisi Tinggi." },
  { "en": "Apa Sensor Pengukur Regangan Material?", "id": "Strain Gauge." },
  { "en": "Apa Sensor Pengukur Medan Magnet?", "id": "Hall Effect Sensor." },
  { "en": "Apa Sensor Jarak Parkir Mobil?", "id": "Sensor Ultrasonik." },
  { "en": "Apa Teknologi Sensor LiDAR?", "id": "Light Detection And Ranging." },
  { "en": "Apa Fungsi Sensor Gyroscope HP?", "id": "Mendeteksi Rotasi Layar." },
  { "en": "Apa Fungsi Sensor Accelerometer HP?", "id": "Mendeteksi Guncangan Atau Langkah." },
  { "en": "Apa Sensor Pengukur Kelembapan Udara?", "id": "Hygrometer." },
  { "en": "Apa Sensor Pengukur Tekanan Udara?", "id": "Barometer." },
  { "en": "Apa Sensor Pengukur Curah Hujan?", "id": "Rain Gauge Tipping Bucket." },
  { "en": "Apa Sensor Pengukur Radiasi Matahari?", "id": "Pyranometer." },
  { "en": "Apa Satuan Kebisingan Suara?", "id": "Decibel A Weighting." },
  { "en": "Apa Kepanjangan THD (Total Harmonic Distortion)?", "id": "Total Harmonic Distortion." },
  { "en": "Apa Standar THD Tegangan Listrik?", "id": "Maksimal Lima Persen." },
  { "en": "Apa Harmonisa Urutan Ketiga?", "id": "Frekuensi 150 Hertz." },
  { "en": "Apa Bahaya Harmonisa Netral?", "id": "Kabel Netral Menjadi Panas." },
  { "en": "Apa Solusi Mengurangi Harmonisa?", "id": "Memasang Filter Harmonisa Aktif." },
  { "en": "Apa Jenis Kabel Tanah Tegangan Rendah?", "id": "NYFGBY." },
  { "en": "Apa Jenis Kabel Udara Tegangan Menengah?", "id": "MVTIC." },
  { "en": "Apa Fungsi Isolator Pin Post?", "id": "Penyangga Kabel Lurus." },
  { "en": "Apa Fungsi Isolator Suspension?", "id": "Penyangga Kabel Tarikan." },
  { "en": "Apa Fungsi Cross Arm Tiang?", "id": "Tempat Dudukan Isolator." },
  { "en": "Apa Baterai Paling Aman Meledak?", "id": "LiFePO4." },
  { "en": "Apa Tegangan Sel LiFePO4?", "id": "3.2 Volt." },
  { "en": "Apa Baterai Aki Kering UPS?", "id": "VRLA Valve Regulated Lead Acid." },
  { "en": "Apa Metode Pengereman Motor DC?", "id": "Pengereman Dinamis." },
  { "en": "Apa Metode Pengereman Motor AC?", "id": "DC Injection Braking." },
  { "en": "Apa Fungsi Thermal Overload Bimetal?", "id": "Proteksi Beban Lebih Lambat." },
  { "en": "Apa Fungsi Magnetic Trip MCB?", "id": "Proteksi Hubung Singkat Cepat." },
  { "en": "Apa Rumus Reaktansi Kapasitif XC?", "id": "XC = 1 / (2 x π x f x C)." },
  { "en": "Apa Rumus Reaktansi Induktif XL?", "id": "XL = 2 x π x f x L." },
  { "en": "Apa Rumus Frekuensi Resonansi?", "id": "f = 1 / (2 x π x √LC)." },
  { "en": "Apa Rumus Arus Efektif Irms?", "id": "Irms = Imax / √2." },
  { "en": "Apa Rumus Daya Tiga Fasa?", "id": "P = √3 x V x I x Cos φ." },
  { "en": "Apa Nilai Akar Tiga?", "id": "Sekitar 1.732." },
  { "en": "Apa Nilai Akar Dua?", "id": "Sekitar 1.414." },
  { "en": "Apa Itu Sistem Scada Open Loop?", "id": "Tanpa Feedback Ke Operator." },
  { "en": "Apa Kepanjangan DCS (Distributed Control System)?", "id": "Distributed Control System." },
  { "en": "Apa Beda DCS Dan SCADA?", "id": "DCS Fokus Proses SCADA Jarak." },
  { "en": "Apa Fungsi Watchdog Timer?", "id": "Reset Sistem Saat Error." },
  { "en": "Apa Fungsi Real Time Clock?", "id": "Menghitung Waktu Nyata." },
  { "en": "Apa Baterai Backup RTC Umum?", "id": "CR2032." },
  { "en": "Apa Itu Smith Chart?", "id": "Grafik Impedansi Saluran Transmisi." },
  { "en": "Apa Fungsi Attenuator?", "id": "Pelemahan Sinyal Yang Terukur." },
  { "en": "Apa Satuan Gain Antena dBi?", "id": "Decibel Isotropic." },
  { "en": "Apa Satuan Gain Antena dBd?", "id": "Decibel Dipole." },
  { "en": "Apa Itu Multipath Fading?", "id": "Sinyal Pantul Tiba Berbeda Waktu." },
  { "en": "Apa Orbit Satelit GEO?", "id": "Geostationary Earth Orbit." },
  { "en": "Apa Orbit Satelit LEO?", "id": "Low Earth Orbit." },
  { "en": "Apa Frekuensi Uplink Satelit?", "id": "Frekuensi Kirim Ke Satelit." },
  { "en": "Apa Frekuensi Downlink Satelit?", "id": "Frekuensi Terima Dari Satelit." },
  { "en": "Apa Itu Transponder Satelit?", "id": "Pengulang Sinyal Di Angkasa." },
  { "en": "Apa Nilai Tegangan Tembus Udara?", "id": "30 Kilovolt Per Sentimeter." },
  { "en": "Apa Uji Tegangan Impuls?", "id": "Simulasi Sambaran Petir." },
  { "en": "Apa Fungsi Bola Sela?", "id": "Pengaman Tegangan Lebih Sederhana." },
  { "en": "Apa Fungsi Corona Ring?", "id": "Meratakan Distribusi Medan Listrik." },
  { "en": "Apa Fungsi Isolator Gantung?", "id": "Menahan Kabel Tegangan Tinggi." },
  { "en": "Apa Itu String Efficiency?", "id": "Efisiensi Rangkaian Isolator Gantung." },
  { "en": "Apa Bahan Dielektrik Terbaik?", "id": "Vakum Atau Ruang Hampa." },
  { "en": "Apa Fungsi Minyak Kapasitor?", "id": "Pendingin Dan Dielektrik Cair." },
  { "en": "Apa Kepanjangan EPR (Ethylene Propylene Rubber)?", "id": "Ethylene Propylene Rubber." },
  { "en": "Apa Suhu Kritis Superkonduktor?", "id": "Suhu Hambatan Menjadi Nol." },
  { "en": "Apa Efek Meissner?", "id": "Penolakan Medan Magnet Superkonduktor." },
  { "en": "Apa Itu Root Locus?", "id": "Tempat Kedudukan Akar Karakteristik." },
  { "en": "Apa Syarat Kestabilan Routh Hurwitz?", "id": "Kolom Pertama Tidak Berubah Tanda." },
  { "en": "Apa Itu Umpan Balik Positif?", "id": "Memperkuat Sinyal Input." },
  { "en": "Apa Aplikasi Umpan Balik Positif?", "id": "Rangkaian Osilator." },
  { "en": "Apa Itu Umpan Balik Negatif?", "id": "Mengurangi Kesalahan Sistem." },
  { "en": "Apa Aplikasi Umpan Balik Negatif?", "id": "Penguat Sinyal Stabil." },
  { "en": "Apa Itu Dead Band?", "id": "Rentang Input Tanpa Respon Output." },
  { "en": "Apa Itu Histeresis?", "id": "Perbedaan Jalur Naik Dan Turun." },
  { "en": "Apa Itu Sampling Rate?", "id": "Jumlah Sampel Per Detik." },
  { "en": "Apa Itu Bit Depth Audio?", "id": "Resolusi Amplitudo Suara Digital." },
  { "en": "Apa Ukuran CD Audio Standar?", "id": "16 Bit 44.1 Kilohertz." },
  { "en": "Apa Format Kompresi Lossy?", "id": "MP3 Atau AAC." },
  { "en": "Apa Format Kompresi Lossless?", "id": "FLAC Atau WAV." },
  { "en": "Apa Fungsi Equalizer Audio?", "id": "Mengatur Gain Frekuensi Tertentu." },
  { "en": "Apa Fungsi Crossover Audio?", "id": "Membagi Frekuensi Ke Speaker." },
  { "en": "Apa Speaker Tweeter?", "id": "Pengeras Suara Nada Tinggi." },
  { "en": "Apa Speaker Woofer?", "id": "Pengeras Suara Nada Rendah." },
  { "en": "Apa Speaker Subwoofer?", "id": "Pengeras Suara Nada Sangat Rendah." },
  { "en": "Apa Impedansi Speaker Umum?", "id": "4 Ohm Atau 8 Ohm." },
  { "en": "Apa Rumus Pembagi Tegangan?", "id": "Vout = Vin x (R2 / (R1 + R2))." },
  { "en": "Apa Rumus Pembagi Arus?", "id": "I1 = Itotal x (R2 / (R1 + R2))." },
  { "en": "Apa Itu Beban Seimbang?", "id": "Arus Ketiga Fasa Sama." },
  { "en": "Apa Itu Beban Tidak Seimbang?", "id": "Arus Netral Tidak Nol." },
  { "en": "Apa Akibat Beban Tidak Seimbang?", "id": "Arus Mengalir Di Kabel Netral." },
  { "en": "Apa Fungsi Kapasitor Start?", "id": "Memberi Torsi Awal Motor." },
  { "en": "Apa Fungsi Kapasitor Run?", "id": "Meningkatkan Efisiensi Motor Berjalan." },
  { "en": "Apa Itu Motor Shaded Pole?", "id": "Motor Induksi Kutub Bayangan." },
  { "en": "Apa Arah Putaran Motor Shaded Pole?", "id": "Tetap Tidak Bisa Dibalik." },
  { "en": "Apa Rumus Frekuensi Cut Off RC?", "id": "fc = 1 / (2 x π x R x C)." },
  { "en": "Apa Itu High Pass Filter Orde 1?", "id": "Satu R Dan Satu C." },
  { "en": "Apa Kemiringan Roll Off Orde 1?", "id": "6 Decibel Per Oktaf." },
  { "en": "Apa Kemiringan Roll Off Orde 2?", "id": "12 Decibel Per Oktaf." },
  { "en": "Apa Fungsi Op-Amp Integrator?", "id": "Menghasilkan Gelombang Segitiga." },
  { "en": "Apa Fungsi Op-Amp Diferensiator?", "id": "Mendeteksi Tepi Sinyal." },
  { "en": "Apa Itu CMRR Op-Amp?", "id": "Kemampuan Menolak Sinyal Common." },
  { "en": "Apa Nilai Ideal CMRR?", "id": "Tak Hingga." },
  { "en": "Apa Itu Slew Rate Op-Amp?", "id": "Kecepatan Perubahan Tegangan Output." },
  { "en": "Apa Kepanjangan PCB Multilayer?", "id": "Papan Rangkaian Banyak Lapis." },
  { "en": "Apa Fungsi Ground Plane PCB?", "id": "Mengurangi Noise Dan Impedansi." },
  { "en": "Apa Itu Trace Width PCB?", "id": "Lebar Jalur Tembaga." },
  { "en": "Apa Satuan Ketebalan Tembaga PCB?", "id": "Ounce Per Square Foot." },
  { "en": "Apa Itu Through Hole?", "id": "Lubang Tembus Komponen Kaki." },
  { "en": "Apa Kepanjangan BGA (Ball Grid Array)?", "id": "Ball Grid Array." },
  { "en": "Apa Cara Solder Chip BGA?", "id": "Menggunakan Udara Panas Atau Oven." },
  { "en": "Apa Itu Reflow Soldering?", "id": "Pemanasan Pasta Timah Dalam Oven." },
  { "en": "Apa Itu Wave Soldering?", "id": "Solder Gelombang Untuk THT." },
  { "en": "Apa Fungsi Flux Rosin?", "id": "Mencegah Oksidasi Saat Menyolder." },
  { "en": "Apa Itu Cold Solder Joint?", "id": "Sambungan Solder Mentah Dan Rapuh." },
  { "en": "Apa Ciri Solderan Matang?", "id": "Mengkilap Dan Membasahi Pad." },
  { "en": "Apa Kepanjangan VLSI (Very Large Scale Integration)?", "id": "Very Large Scale Integration." },
  { "en": "Apa Hukum Moore?", "id": "Jumlah Transistor Ganda Tiap Dua Tahun." },
  { "en": "Apa Itu Wafer Silikon?", "id": "Piringan Dasar Pembuatan Chip." },
  { "en": "Apa Proses Doping Semikonduktor?", "id": "Menambah Zat Pengotor Ke Silikon." },
  { "en": "Apa Zat Doping Tipe N?", "id": "Fosfor Atau Arsenik." },
  { "en": "Apa Zat Doping Tipe P?", "id": "Boron Atau Gallium." },
  { "en": "Apa Itu Photovoltaic Effect?", "id": "Cahaya Menjadi Energi Listrik." },
  { "en": "Apa Efisiensi Panel Surya Rata-Rata?", "id": "15 Hingga 20 Persen." },
  { "en": "Apa Itu Azimuth Panel Surya?", "id": "Arah Mata Angin Hadap Panel." },
  { "en": "Apa Itu Tilt Angle Panel Surya?", "id": "Sudut Kemiringan Terhadap Tanah." },
  { "en": "Apa Fungsi Solar Tracker?", "id": "Mengikuti Pergerakan Matahari." },
  { "en": "Apa Jenis PLTA Run Of River?", "id": "Memanfaatkan Aliran Sungai Langsung." },
  { "en": "Apa Jenis PLTA Reservoir?", "id": "Menggunakan Bendungan Penampung Air." },
  { "en": "Apa Itu Pumped Storage Hydro?", "id": "Baterai Air Raksasa." },
  { "en": "Apa Fungsi Anemometer Ultrasonik?", "id": "Mengukur Angin Tanpa Bagian Bergerak." },
  { "en": "Apa Kincir Angin Sumbu Horizontal?", "id": "Poros Sejajar Dengan Tanah." },
  { "en": "Apa Kincir Angin Sumbu Vertikal?", "id": "Poros Tegak Lurus Tanah." },
  { "en": "Apa Kepanjangan VAWT (Vertical Axis Wind Turbine)?", "id": "Vertical Axis Wind Turbine." },
  { "en": "Apa Kepanjangan HAWT (Horizontal Axis Wind Turbine)?", "id": "Horizontal Axis Wind Turbine." },
  { "en": "Apa Itu Betz Limit Turbin Angin?", "id": "Efisiensi Maksimum 59.3 Persen." },
  { "en": "Apa Fungsi Gearbox Turbin Angin?", "id": "Meningkatkan RPM Generator." },
  { "en": "Apa Itu Nacelle Turbin Angin?", "id": "Rumah Mesin Di Atas Menara." },
  { "en": "Apa Fungsi Yaw Drive Turbin Angin?", "id": "Memutar Nacelle Menghadap Angin." },
  { "en": "Apa Fungsi Pitch Control Baling-Baling?", "id": "Mengatur Sudut Serang Angin." },
  { "en": "Apa Itu Geothermal Binary Cycle?", "id": "Menggunakan Fluida Kerja Sekunder." },
  { "en": "Apa Sumber Panas Radioisotop (RTG)?", "id": "Peluruhan Bahan Radioaktif." },
  { "en": "Apa Aplikasi Generator RTG?", "id": "Sumber Listrik Satelit Luar Angkasa." },
  { "en": "Apa Fungsi Thermopile?", "id": "Mengubah Panas Menjadi Tegangan." },
  { "en": "Apa Efek Seebeck?", "id": "Beda Suhu Menghasilkan Tegangan." },
  { "en": "Apa Efek Peltier?", "id": "Arus Listrik Menghasilkan Beda Suhu." },
  { "en": "Apa Itu Arsitektur Von Neumann?", "id": "Memori Data Dan Program Menyatu." },
  { "en": "Apa Itu Arsitektur Harvard?", "id": "Memori Data Dan Program Terpisah." },
  { "en": "Apa Fungsi Cache Memory Pada Prosesor?", "id": "Mempercepat Akses Data Prosesor." },
  { "en": "Apa Itu Register Pada CPU?", "id": "Memori Tercepat Di Dalam Prosesor." },
  { "en": "Apa Kepanjangan RISC (Reduced Instruction Set Computer)?", "id": "Reduced Instruction Set Computer." },
  { "en": "Apa Kepanjangan CISC (Complex Instruction Set Computer)?", "id": "Complex Instruction Set Computer." },
  { "en": "Apa Itu Pipelining Pada Prosesor?", "id": "Mengerjakan Instruksi Secara Paralel." },
  { "en": "Apa Penyebab Clock Jitter?", "id": "Variasi Waktu Sinyal Clock." },
  { "en": "Apa Itu Overclocking Komputer?", "id": "Meningkatkan Kecepatan Di Atas Standar." },
  { "en": "Apa Fungsi Heatsink Fan?", "id": "Mendinginkan Prosesor Secara Aktif." },
  { "en": "Apa Kepanjangan BIOS (Basic Input Output System)?", "id": "Basic Input Output System." },
  { "en": "Apa Fungsi UEFI Pada Komputer Modern?", "id": "Pengganti BIOS Yang Lebih Canggih." },
  { "en": "Apa Fungsi Actuator Pada Robot?", "id": "Penggerak Mekanik Robot." },
  { "en": "Apa Itu End Effector Robot?", "id": "Tangan Atau Gripper Robot." },
  { "en": "Apa Kepanjangan DOF (Degrees Of Freedom)?", "id": "Degrees Of Freedom." },
  { "en": "Apa Arti 6 DOF Pada Lengan Robot?", "id": "Enam Derajat Kebebasan Gerak." },
  { "en": "Apa Fungsi Inverse Kinematics?", "id": "Menghitung Sudut Sendi Dari Posisi." },
  { "en": "Apa Fungsi H-Bridge Driver Motor?", "id": "Mengatur Arah Putaran Motor DC." },
  { "en": "Apa Itu Stall Current Motor?", "id": "Arus Saat Poros Motor Ditahan." },
  { "en": "Apa Itu No Load Speed Motor?", "id": "Kecepatan Putar Tanpa Beban." },
  { "en": "Apa Fungsi Gearbox Ratio?", "id": "Menambah Torsi Mengurangi Kecepatan." },
  { "en": "Apa Kepanjangan ECG (Electrocardiogram)?", "id": "Electrocardiogram." },
  { "en": "Apa Fungsi Alat ECG?", "id": "Merekam Aktivitas Listrik Jantung." },
  { "en": "Apa Kepanjangan EEG (Electroencephalogram)?", "id": "Electroencephalogram." },
  { "en": "Apa Fungsi Alat EEG?", "id": "Merekam Gelombang Listrik Otak." },
  { "en": "Apa Kepanjangan EMG (Electromyogram)?", "id": "Electromyogram." },
  { "en": "Apa Fungsi Alat EMG?", "id": "Merekam Aktivitas Listrik Otot." },
  { "en": "Apa Fungsi Defibrillator?", "id": "Mengejutkan Jantung Agar Berdetak Normal." },
  { "en": "Apa Fungsi Pacemaker Jantung?", "id": "Pemicu Detak Jantung Buatan." },
  { "en": "Apa Bahaya Arc Flash?", "id": "Ledakan Panas Akibat Busur Listrik." },
  { "en": "Apa Penyebab Transient Overvoltage?", "id": "Petir Atau Switching Beban Besar." },
  { "en": "Apa Beda UPS Online Dan Offline?", "id": "Online Selalu Lewat Baterai." },
  { "en": "Apa Kepanjangan ATS (Automatic Transfer Switch)?", "id": "Automatic Transfer Switch." },
  { "en": "Apa Fungsi Panel Sinkron Genset?", "id": "Menggabungkan Daya Dua Genset." },
  { "en": "Apa Syarat Sinkronisasi Generator?", "id": "Tegangan Frekuensi Dan Fasa Sama." },
  { "en": "Apa Alat Melihat Kesamaan Fasa?", "id": "Synchroscope." },
  { "en": "Apa Fungsi NGR (Neutral Grounding Resistor)?", "id": "Membatasi Arus Gangguan Tanah." },
  { "en": "Apa Kepanjangan CRI (Color Rendering Index)?", "id": "Color Rendering Index." },
  { "en": "Apa Arti CRI 100?", "id": "Warna Tampak Seperti Cahaya Matahari." },
  { "en": "Apa Satuan Intensitas Cahaya Lilin?", "id": "Candela." },
  { "en": "Apa Itu Efek Stroboskopik?", "id": "Benda Berputar Tampak Diam." },
  { "en": "Apa Itu Dark Current Photodiode?", "id": "Arus Bocor Saat Gelap." },
  { "en": "Apa Itu Thermal Runaway?", "id": "Panas Berlebih Yang Tidak Terkendali." },
  { "en": "Apa Itu SOA (Safe Operating Area)?", "id": "Batas Aman Kerja Transistor." },
  { "en": "Apa Efek Avalanche Breakdown?", "id": "Dioda Tembus Karena Tegangan Tinggi." },
  { "en": "Apa Keunikan Tunnel Diode?", "id": "Resistansi Negatif Untuk Osilator." },
  { "en": "Apa Rumus Konstanta Waktu Induktor?", "id": "τ = L / R." },
  { "en": "Apa Kode Kapasitor 104?", "id": "100 Nano Farad." },
  { "en": "Apa Kode Kapasitor 103?", "id": "10 Nano Farad." },
  { "en": "Apa Kode Resistor 472?", "id": "4.7 Kilo Ohm." },
  { "en": "Apa Standar Tegangan Stopkontak Indonesia?", "id": "220 Volt 50 Hertz." },
  { "en": "Apa Kepanjangan NEMA (National Electrical Manufacturers)?", "id": "National Electrical Manufacturers Association." },
  { "en": "Apa Kepanjangan IEC (International Electrotechnical)?", "id": "International Electrotechnical Commission." },
  { "en": "Apa Kepanjangan IEEE (Institute Electrical Electronics)?", "id": "Institute Of Electrical Electronics Engineers." },
  { "en": "Apa Kepanjangan SNI?", "id": "Standar Nasional Indonesia." },
  { "en": "Apa Fungsi Squelch Pada Radio?", "id": "Meredam Suara Desis Saat Diam." },
  { "en": "Apa Fungsi Repeater Radio?", "id": "Memperluas Jangkauan Sinyal." },
  { "en": "Apa Itu Line Of Sight?", "id": "Jalur Pandang Lurus Tanpa Halangan." },
  { "en": "Apa Itu Zona Fresnel?", "id": "Area Ellips Jalur Sinyal Radio." },
  { "en": "Apa Kepanjangan BER (Bit Error Rate)?", "id": "Bit Error Rate." },
  { "en": "Apa Kepanjangan SNR (Signal To Noise)?", "id": "Signal To Noise Ratio." },
  { "en": "Apa Fungsi Half Adder?", "id": "Menjumlahkan Dua Bit Biner." },
  { "en": "Apa Fungsi Full Adder?", "id": "Menjumlahkan Tiga Bit Termasuk Carry." },
  { "en": "Apa Itu Carry Bit?", "id": "Bit Sisa Hasil Penjumlahan." },
  { "en": "Apa Itu Overflow Pada Register?", "id": "Hasil Hitung Melebihi Kapasitas Bit." },
  { "en": "Apa Beda Phototransistor Dan Photodiode?", "id": "Phototransistor Memiliki Penguatan Arus." },
  { "en": "Apa Fungsi Laser Diode?", "id": "Menghasilkan Cahaya Koheren Fokus." },
  { "en": "Apa Fungsi Cladding Fiber Optik?", "id": "Memantulkan Cahaya Kembali Ke Inti." },
  { "en": "Apa Fungsi Core Fiber Optik?", "id": "Jalur Utama Perambatan Cahaya." },
  { "en": "Apa Prinsip Total Internal Reflection?", "id": "Cahaya Terpantul Sempurna Dalam Kabel." },
  { "en": "Apa Itu Numerical Aperture?", "id": "Sudut Penerimaan Cahaya Fiber Optik." },
  { "en": "Apa Beda Step Index Dan Graded Index?", "id": "Profil Indeks Bias Inti Fiber." },
  { "en": "Apa Itu Splicing Loss?", "id": "Rugi Daya Sambungan Fiber Optik." },
  { "en": "Apa Itu Insertion Loss?", "id": "Rugi Daya Akibat Konektor." },
  { "en": "Apa Fungsi Galvanic Isolation?", "id": "Memisahkan Listrik Antara Dua Sirkuit." },
  { "en": "Apa Komponen Utama Opto-Isolator?", "id": "LED Dan Phototransistor." },
  { "en": "Apa Sifat Relay Latching?", "id": "Posisi Kontak Terkunci Tanpa Listrik." },
  { "en": "Apa Sifat Relay Non-Latching?", "id": "Kembali Semula Jika Listrik Mati." },
  { "en": "Apa Fungsi Solenoid Linear?", "id": "Gerakan Menarik Atau Mendorong Lurus." },
  { "en": "Apa Sensor Proximity Capacitive?", "id": "Mendeteksi Benda Logam Dan Non-Logam." },
  { "en": "Apa Sensor Proximity Inductive?", "id": "Khusus Mendeteksi Benda Logam." },
  { "en": "Apa Kelebihan Encoder Absolute?", "id": "Posisi Tetap Tahu Meski Mati." },
  { "en": "Apa Kelebihan Encoder Incremental?", "id": "Sederhana Dan Murah." },
  { "en": "Apa Satuan Resolusi Encoder?", "id": "Pulse Per Revolution (PPR)." },
  { "en": "Apa Itu PLC Scan Time?", "id": "Waktu Membaca Input Hingga Output." },
  { "en": "Apa Simbol Kontak Ladder Logic?", "id": "Dua Garis Vertikal Sejajar." },
  { "en": "Apa Simbol Coil Ladder Logic?", "id": "Tanda Kurung Buka Tutup." },
  { "en": "Apa Fungsi Timer On Delay (TON)?", "id": "Menunda Waktu Hidup Output." },
  { "en": "Apa Fungsi Timer Off Delay (TOF)?", "id": "Menunda Waktu Mati Output." },
  { "en": "Apa Fungsi Counter Up (CTU)?", "id": "Menghitung Naik Jumlah Pulsa." },
  { "en": "Apa Fungsi Counter Down (CTD)?", "id": "Menghitung Mundur Jumlah Pulsa." },
  { "en": "Apa Sifat Retentive Timer?", "id": "Menyimpan Waktu Meski Power Mati." },
  { "en": "Apa Fungsi Instruction Set Architecture?", "id": "Perintah Dasar Yang Dipahami CPU." },
  { "en": "Apa Itu Bus Width?", "id": "Jumlah Bit Data Sekali Kirim." },
  { "en": "Apa Rumus Energi Potensial Listrik?", "id": "E = V x Q." },
  { "en": "Apa Rumus Kapasitansi Keping Sejajar?", "id": "C = ε x A / d." },
  { "en": "Apa Itu Teorema Superposisi?", "id": "Analisis Rangkaian Dengan Banyak Sumber." },
  { "en": "Apa Itu Teorema Millman?", "id": "Menyederhanakan Sumber Tegangan Paralel." },
  { "en": "Apa Syarat Transfer Daya Maksimum DC?", "id": "R Beban = R Thevenin." },
  { "en": "Apa Transformasi Star Ke Delta?", "id": "Mengubah Rangkaian Bintang Ke Segitiga." },
  { "en": "Apa Transformasi Delta Ke Star?", "id": "Mengubah Rangkaian Segitiga Ke Bintang." },
  { "en": "Apa Itu Bandwidth Rangkaian RLC?", "id": "Lebar Pita Frekuensi Antara -3dB." },
  { "en": "Apa Rumus Faktor Kualitas Q?", "id": "Q = fc / BW." },
  { "en": "Apa Itu Filter Pasif?", "id": "Filter Menggunakan Komponen Pasif Saja." },
  { "en": "Apa Itu Filter Aktif?", "id": "Filter Menggunakan Op-Amp Dan Transistor." },
  { "en": "Apa Karakteristik Filter Butterworth?", "id": "Respon Frekuensi Datar Di Passband." },
  { "en": "Apa Karakteristik Filter Chebyshev?", "id": "Ripple Pada Passband Atau Stopband." },
  { "en": "Apa Karakteristik Filter Bessel?", "id": "Respon Fasa Paling Linear." },
  { "en": "Apa Ciri Khas Osilator Colpitts?", "id": "Menggunakan Dua Kapasitor Pembagi Tegangan." },
  { "en": "Apa Ciri Khas Osilator Hartley?", "id": "Menggunakan Dua Induktor Pembagi Tegangan." },
  { "en": "Apa Osilator Kristal Piezoelektrik?", "id": "Osilator Dengan Stabilitas Frekuensi Tinggi." },
  { "en": "Apa Itu Tegangan Histeresis?", "id": "Selisih Tegangan Threshold Atas Bawah." },
  { "en": "Apa Fungsi Multivibrator Bistabil?", "id": "Memiliki Dua Keadaan Stabil." },
  { "en": "Apa Nama Lain Multivibrator Bistabil?", "id": "Flip-Flop." },
  { "en": "Apa Fungsi Multivibrator Monostabil?", "id": "Pembangkit Pulsa Tunggal." },
  { "en": "Apa Itu Duty Cycle 50%?", "id": "Waktu On Sama Dengan Waktu Off." },
  { "en": "Apa Itu Dropout Voltage Regulator?", "id": "Beda Tegangan Input Output Minimal." },
  { "en": "Apa Keunggulan LDO (Low Dropout Regulator)?", "id": "Bisa Bekerja Beda Tegangan Kecil." },
  { "en": "Apa Rumus Disipasi Daya Regulator?", "id": "Pd = (Vin - Vout) x I." },
  { "en": "Apa Satuan Resistansi Termal?", "id": "Derajat Celcius Per Watt." },
  { "en": "Apa Fungsi Heat Sink Compound?", "id": "Mengisi Celah Udara Antara Komponen." },
  { "en": "Apa Fungsi MOV (Metal Oxide Varistor)?", "id": "Memotong Lonjakan Tegangan Tinggi." },
  { "en": "Apa Fungsi GDT (Gas Discharge Tube)?", "id": "Pengaman Petir Berbasis Gas." },
  { "en": "Apa Fungsi TVS Diode?", "id": "Peredam Transient Tegangan Sangat Cepat." },
  { "en": "Apa Fungsi Polyfuse Atau Resettable Fuse?", "id": "Sekering Otomatis Nyambung Saat Dingin." },
  { "en": "Apa Itu Arus Saturasi Induktor?", "id": "Arus Maksimal Sebelum Induktansi Turun." },
  { "en": "Apa Itu ESR Kapasitor?", "id": "Hambatan Seri Ekuivalen Dalam Kapasitor." },
  { "en": "Apa Pengaruh ESR Tinggi?", "id": "Kapasitor Menjadi Panas Dan Boros." },
  { "en": "Apa Itu Dielectric Absorption Kapasitor?", "id": "Kapasitor Menyimpan Muatan Sisa." },
  { "en": "Apa Efek Mikrofoni Pada Kapasitor?", "id": "Getaran Mekanik Menjadi Noise Listrik." },
  { "en": "Apa Rumus Panjang Antena Dipole?", "id": "L = λ / 2." },
  { "en": "Apa Efek Proximity Pada Kabel?", "id": "Distribusi Arus Terganggu Kabel Sebelah." },
  { "en": "Apa Efek Ferranti Pada Transmisi?", "id": "Tegangan Ujung Terima Lebih Tinggi." },
  { "en": "Apa Penyebab Efek Ferranti?", "id": "Beban Ringan Dan Kapasitansi Saluran." },
  { "en": "Apa Itu Impedansi Karakteristik?", "id": "Impedansi Alami Saluran Transmisi." },
  { "en": "Apa Nilai Impedansi Kabel Coaxial RG6?", "id": "75 Ohm." },
  { "en": "Apa Nilai Impedansi Kabel Coaxial RG58?", "id": "50 Ohm." },
  { "en": "Apa Itu Koefisien Refleksi?", "id": "Perbandingan Tegangan Pantul Dan Datang." },
  { "en": "Apa Rumus VSWR Dari Refleksi?", "id": "VSWR = (1 + Γ) / (1 - Γ)." },
  { "en": "Apa Itu Return Loss?", "id": "Rugi Daya Akibat Pantulan Sinyal." },
  { "en": "Apa Satuan Return Loss?", "id": "Decibel." },
  { "en": "Apa Itu Insertion Loss?", "id": "Rugi Daya Sinyal Melalui Komponen." },
  { "en": "Apa Polarisasi Antena Linear?", "id": "Medan Listrik Bergetar Satu Bidang." },
  { "en": "Apa Polarisasi Antena Circular?", "id": "Medan Listrik Berputar Spiral." },
  { "en": "Apa Elemen Aktif Antena Yagi?", "id": "Driven Element Atau Dipole." },
  { "en": "Apa Elemen Pemantul Antena Yagi?", "id": "Reflector." },
  { "en": "Apa Elemen Pengarah Antena Yagi?", "id": "Director." },
  { "en": "Apa Itu Konektor BNC?", "id": "Bayonet Neill Concelman Connector." },
  { "en": "Apa Penggunaan Konektor BNC?", "id": "Osiloskop Dan CCTV Analog." },
  { "en": "Apa Kepanjangan RCA Connector?", "id": "Radio Corporation Of America Connector." },
  { "en": "Apa Warna Konektor RCA Video?", "id": "Kuning." },
  { "en": "Apa Warna Konektor RCA Audio Kiri?", "id": "Putih." },
  { "en": "Apa Warna Konektor RCA Audio Kanan?", "id": "Merah." },
  { "en": "Apa Kepanjangan XLR Connector?", "id": "External Line Return Connector." },
  { "en": "Apa Kelebihan Kabel Balanced?", "id": "Kebal Terhadap Noise Interferensi." },
  { "en": "Apa Itu Phantom Power Audio?", "id": "Suplai Daya DC Melalui Kabel Mikrofon." },
  { "en": "Apa Tegangan Standar Phantom Power?", "id": "48 Volt." },
  { "en": "Apa Itu Kabel Speakon?", "id": "Konektor Kabel Speaker Profesional." },
  { "en": "Apa Itu TRS Connector?", "id": "Tip Ring Sleeve Connector." },
  { "en": "Apa Itu TS Connector?", "id": "Tip Sleeve Connector." },
  { "en": "Apa Beda TRS Dan TS?", "id": "TRS Stereo Balanced, TS Mono." },
  { "en": "Apa Itu Protokol I2S (Inter-IC Sound)?", "id": "Standar Antarmuka Audio Digital Serial." },
  { "en": "Apa Jalur Data Pada I2S?", "id": "SD, WS, Dan SCK." },
  { "en": "Apa Itu MIDI (Musical Instrument Digital)?", "id": "Musical Instrument Digital Interface." },
  { "en": "Apa Kecepatan Baud Rate MIDI?", "id": "31250 Baud." },
  { "en": "Apa Itu DMX512?", "id": "Protokol Kontrol Lampu Panggung Digital." },
  { "en": "Apa Media Fisik DMX512?", "id": "Kabel RS485." },
  { "en": "Apa Konektor Standar DMX512?", "id": "XLR 5 Pin Atau 3 Pin." },
  { "en": "Apa Itu Protokol HART?", "id": "Highway Addressable Remote Transducer." },
  { "en": "Apa Cara Kerja HART?", "id": "Sinyal Digital Di Atas Analog." },
  { "en": "Apa Itu Fieldbus Foundation?", "id": "Standar Komunikasi Digital Otomasi Industri." },
  { "en": "Apa Itu Profinet?", "id": "Standar Ethernet Untuk Otomasi Industri." },
  { "en": "Apa Itu EtherCAT?", "id": "Ethernet For Control Automation Technology." },
  { "en": "Apa Keunggulan EtherCAT?", "id": "Komunikasi Real Time Sangat Cepat." },
  { "en": "Apa Itu ZigBee?", "id": "Protokol Nirkabel Daya Rendah." },
  { "en": "Apa Standar IEEE ZigBee?", "id": "IEEE 802.15.4." },
  { "en": "Apa Standar IEEE Bluetooth?", "id": "IEEE 802.15.1." },
  { "en": "Apa Standar IEEE Wi-Fi?", "id": "IEEE 802.11." },
  { "en": "Apa Standar IEEE Ethernet?", "id": "IEEE 802.3." },
  { "en": "Apa Itu LoRa (Long Range)?", "id": "Modulasi Radio Jarak Jauh Daya Rendah." },
  { "en": "Apa Itu LoRaWAN?", "id": "Protokol Jaringan Berbasis LoRa." },
  { "en": "Apa Pita Frekuensi LoRa Indonesia?", "id": "920 Megahertz Hingga 923 Megahertz." },
  { "en": "Apa Itu Antena Helix?", "id": "Antena Berbentuk Spiral Kawat." },
  { "en": "Apa Mode Propagasi Gelombang Langit?", "id": "Pantulan Lapisan Ionosfer." },
  { "en": "Apa Mode Propagasi Gelombang Tanah?", "id": "Merambat Mengikuti Permukaan Bumi." },
  { "en": "Apa Itu Fading Rayleigh?", "id": "Fading Akibat Lingkungan Banyak Pantulan." },
  { "en": "Apa Itu Rangkaian Clamper?", "id": "Penggeser Level Tegangan DC Sinyal." },
  { "en": "Apa Itu Rangkaian Clipper?", "id": "Pemotong Puncak Gelombang Sinyal." },
  { "en": "Apa Fungsi Flyback Diode?", "id": "Mencegah Lonjakan Tegangan Beban Induktif." },
  { "en": "Apa Itu Zero Crossing Detector?", "id": "Deteksi Saat Gelombang AC Nol." },
  { "en": "Apa Komponen Utama Zero Crossing?", "id": "Op-Amp Atau Optocoupler." },
  { "en": "Apa Fungsi Dimmer Lampu?", "id": "Mengatur Kecerahan Lampu." },
  { "en": "Apa Komponen Utama Dimmer AC?", "id": "TRIAC Dan DIAC." },
  { "en": "Apa Itu Rangkaian Totem Pole?", "id": "Dua Transistor Tumpuk Output Driver." },
  { "en": "Apa Kelebihan Totem Pole?", "id": "Impedansi Output Rendah Switching Cepat." },
  { "en": "Apa Itu Cross Talk Pada Kabel?", "id": "Induksi Sinyal Ke Kabel Sebelah." },
  { "en": "Apa Cara Mengurangi Cross Talk?", "id": "Menggunakan Kabel Twisted Pair." },
  { "en": "Apa Kepanjangan DMA Pada Mikrokontroler?", "id": "Direct Memory Access." },
  { "en": "Apa Fungsi DMA (Direct Memory Access)?", "id": "Transfer Data Tanpa Lewat CPU." },
  { "en": "Apa Itu Stack Pointer?", "id": "Penunjuk Alamat Memori Tumpukan." },
  { "en": "Apa Itu Program Counter?", "id": "Penunjuk Alamat Instruksi Berikutnya." },
  { "en": "Apa Fungsi Flag Zero Pada Register?", "id": "Menandakan Hasil Operasi Adalah Nol." },
  { "en": "Apa Fungsi Flag Parity?", "id": "Menandakan Jumlah Bit Satu Ganjil Genap." },
  { "en": "Apa Itu Opcode Dalam Assembly?", "id": "Kode Operasi Instruksi Mesin." },
  { "en": "Apa Itu Operand Dalam Assembly?", "id": "Data Yang Diproses Instruksi." },
  { "en": "Apa Kepanjangan RTOS (Real Time Operating System)?", "id": "Real Time Operating System." },
  { "en": "Apa Itu Deadlock Pada Sistem Operasi?", "id": "Proses Saling Tunggu Tak Berujung." },
  { "en": "Apa Itu Race Condition?", "id": "Hasil Tergantung Urutan Eksekusi." },
  { "en": "Apa Rumus Thermal Noise Johnson?", "id": "Vn = √(4 x k x T x R x B)." },
  { "en": "Apa Itu White Noise?", "id": "Daya Sama Di Semua Frekuensi." },
  { "en": "Apa Itu Pink Noise?", "id": "Daya Turun 3 dB Per Oktaf." },
  { "en": "Apa Kepanjangan AGC (Automatic Gain Control)?", "id": "Automatic Gain Control." },
  { "en": "Apa Fungsi AGC Pada Radio?", "id": "Menstabilkan Level Sinyal Output." },
  { "en": "Apa Kepanjangan PLL (Phase Locked Loop)?", "id": "Phase Locked Loop." },
  { "en": "Apa Fungsi PLL Pada Komunikasi?", "id": "Menyamakan Fasa Dan Frekuensi Sinyal." },
  { "en": "Apa Komponen Utama PLL?", "id": "VCO, Phase Detector, Dan Loop Filter." },
  { "en": "Apa Kepanjangan VCO (Voltage Controlled Oscillator)?", "id": "Voltage Controlled Oscillator." },
  { "en": "Apa Fungsi Mixer Pada RF?", "id": "Mencampur Dua Frekuensi Sinyal." },
  { "en": "Apa Itu Frekuensi IF (Intermediate Frequency)?", "id": "Frekuensi Menengah Hasil Mixing." },
  { "en": "Apa Prinsip Superheterodyne?", "id": "Mengubah Frekuensi RF Ke IF Tetap." },
  { "en": "Apa Parameter S11 Pada S-Parameter?", "id": "Koefisien Refleksi Input." },
  { "en": "Apa Parameter S21 Pada S-Parameter?", "id": "Gain Transmisi Maju." },
  { "en": "Apa Itu Mode TE (Transverse Electric)?", "id": "Medan Listrik Tegak Lurus Arah Rambat." },
  { "en": "Apa Itu Mode TM (Transverse Magnetic)?", "id": "Medan Magnet Tegak Lurus Arah Rambat." },
  { "en": "Apa Itu Quarter Wave Transformer?", "id": "Pencocok Impedansi Seperempat Panjang Gelombang." },
  { "en": "Apa Rumus Impedansi Quarter Wave Transformer?", "id": "Z0 = √(Zin x ZL)." },
  { "en": "Apa Itu Nyquist Plot?", "id": "Grafik Respon Frekuensi Loop Terbuka." },
  { "en": "Apa Syarat Kestabilan Nyquist?", "id": "Tidak Melingkupi Titik -1+j0." },
  { "en": "Apa Itu Phase Margin?", "id": "Batas Fasa Sebelum Sistem Osilasi." },
  { "en": "Apa Fungsi Kontroler PID?", "id": "Memperbaiki Respon Transien Dan Steady State." },
  { "en": "Apa Efek Kontrol Proporsional P?", "id": "Mempercepat Respon Tapi Ada Error." },
  { "en": "Apa Efek Kontrol Integral I?", "id": "Menghilangkan Error Steady State." },
  { "en": "Apa Efek Kontrol Derivatif D?", "id": "Meredam Overshoot Dan Osilasi." },
  { "en": "Apa Itu Ziegler Nichols?", "id": "Metode Tuning Parameter PID." },
  { "en": "Apa Itu Fuzzy Logic Control?", "id": "Kendali Berbasis Logika Samar." },
  { "en": "Apa Itu Neural Network Control?", "id": "Kendali Berbasis Jaringan Saraf Tiruan." },
  { "en": "Apa Itu State Space Model?", "id": "Model Matematika Matriks Sistem." },
  { "en": "Apa Itu Zona Proteksi?", "id": "Area Yang Dilindungi Satu Relay." },
  { "en": "Apa Itu Blind Spot Proteksi?", "id": "Area Yang Tidak Terlindungi Relay." },
  { "en": "Apa Fungsi Recloser?", "id": "Menutup Pemutus Otomatis Setelah Trip." },
  { "en": "Apa Fungsi Sectionalizer?", "id": "Mengisolasi Bagian Jaringan Yang Gangguan." },
  { "en": "Apa Koordinasi Proteksi?", "id": "Urutan Kerja Relay Pengaman." },
  { "en": "Apa Itu Time Dial Setting?", "id": "Pengaturan Waktu Tunda Relay." },
  { "en": "Apa Itu Pickup Current?", "id": "Arus Ambang Batas Relay Bekerja." },
  { "en": "Apa Itu Drop Off Current?", "id": "Arus Saat Relay Kembali Normal." },
  { "en": "Apa Ratio Reset Relay?", "id": "Perbandingan Drop Off Dan Pickup." },
  { "en": "Apa Fungsi Directional Relay?", "id": "Mendeteksi Arah Aliran Arus Gangguan." },
  { "en": "Apa Fungsi Under Frequency Relay?", "id": "Proteksi Penurunan Frekuensi Sistem." },
  { "en": "Apa Itu Swing Curve?", "id": "Grafik Kestabilan Sudut Rotor Generator." },
  { "en": "Apa Itu Critical Clearing Time?", "id": "Waktu Maksimum Memutus Gangguan Stabil." },
  { "en": "Apa Itu Infinite Bus?", "id": "Sumber Tegangan Dan Frekuensi Tetap." },
  { "en": "Apa Rumus Konstanta Inersia H?", "id": "H = Ek / Srated." },
  { "en": "Apa Itu Energi Gap?", "id": "Energi Untuk Melepas Elektron Valensi." },
  { "en": "Apa Energi Gap Silikon?", "id": "1.1 Elektron Volt." },
  { "en": "Apa Energi Gap Germanium?", "id": "0.66 Elektron Volt." },
  { "en": "Apa Itu Rekombinasi Elektron?", "id": "Elektron Dan Hole Menyatu Kembali." },
  { "en": "Apa Itu Mobility Elektron?", "id": "Kemudahan Elektron Bergerak Dalam Bahan." },
  { "en": "Apa Itu Difusi Pembawa Muatan?", "id": "Gerakan Akibat Perbedaan Konsentrasi." },
  { "en": "Apa Itu Drift Pembawa Muatan?", "id": "Gerakan Akibat Medan Listrik." },
  { "en": "Apa Rumus Arus Drift?", "id": "J = σ x E." },
  { "en": "Apa Itu Efek Hall?", "id": "Tegangan Akibat Medan Magnet Melintang." },
  { "en": "Apa Fungsi Hall Probe?", "id": "Mengukur Kuat Medan Magnet." },
  { "en": "Apa Itu Lissajous Figure?", "id": "Pola Grafik Dua Gelombang Sinus." },
  { "en": "Apa Fungsi Pola Lissajous?", "id": "Mengukur Beda Fasa Dan Frekuensi." },
  { "en": "Apa Itu Probe 10x?", "id": "Probe Dengan Pelemahan Sepuluh Kali." },
  { "en": "Apa Fungsi Kompensasi Probe?", "id": "Menyesuaikan Kapasitansi Probe Osiloskop." },
  { "en": "Apa Itu Loading Effect?", "id": "Alat Ukur Membebani Rangkaian." },
  { "en": "Apa Impedansi Input Osiloskop Standar?", "id": "1 Mega Ohm." },
  { "en": "Apa Itu DAC R-2R Ladder?", "id": "Konverter Digital Analog Resistor Tangga." },
  { "en": "Apa Itu ADC Flash?", "id": "ADC Tercepat Dengan Komparator Paralel." },
  { "en": "Apa Itu ADC Successive Approximation?", "id": "ADC Dengan Pendekatan Bertahap." },
  { "en": "Apa Itu ADC Sigma Delta?", "id": "ADC Resolusi Tinggi Kecepatan Rendah." },
  { "en": "Apa Itu Depth Of Discharge DOD?", "id": "Persentase Kapasitas Baterai Terpakai." },
  { "en": "Apa Itu State Of Charge SOC?", "id": "Persentase Sisa Kapasitas Baterai." },
  { "en": "Apa Itu Cycle Life Baterai?", "id": "Jumlah Siklus Cas Hingga Rusak." },
  { "en": "Apa Itu C-Rate Baterai?", "id": "Laju Pengisian Atau Pengosongan Baterai." },
  { "en": "Apa Itu Float Charging?", "id": "Pengisian Tegangan Konstan Menjaga Penuh." },
  { "en": "Apa Itu Trickle Charging?", "id": "Pengisian Arus Kecil Kompensasi Bocor." },
  { "en": "Apa Tegangan Nominal NiCd?", "id": "1.2 Volt." },
  { "en": "Apa Tegangan Nominal Lead Acid Sel?", "id": "2.1 Volt." },
  { "en": "Apa Elektrolit Baterai Li-Ion?", "id": "Garam Lithium Dalam Pelarut Organik." },
  { "en": "Apa Bahaya Overcharge Li-Ion?", "id": "Gas, Panas, Api, Dan Ledakan." },
  { "en": "Apa Fungsi Separator Baterai?", "id": "Pemisah Anoda Dan Katoda." },
  { "en": "Apa Itu Impedansi Output Op-Amp Ideal?", "id": "Nol Ohm." },
  { "en": "Apa Itu Impedansi Input Op-Amp Ideal?", "id": "Tak Hingga." },
  { "en": "Apa Satuan Kuat Medan Magnet H?", "id": "Ampere Per Meter." },
  { "en": "Apa Fungsi Tachogenerator Pada Motor?", "id": "Mengukur Kecepatan Sudut Rotasi." },
  { "en": "Apa Rumus Gauge Factor Strain Gauge?", "id": "GF = (ΔR / R) / ε." },
  { "en": "Apa Satuan Koefisien Seebeck?", "id": "Volt Per Kelvin." },
  { "en": "Apa Contoh Bahan Piezoelektrik Alami?", "id": "Kuarsa Atau Quartz." },
  { "en": "Berapa Nilai Maksimum ADC 10 Bit?", "id": "1023." },
  { "en": "Apa Rumus Error Kuantisasi ADC?", "id": "Qe = VLSB / 2." },
  { "en": "Apa Bahaya Ground Loop Pada Audio?", "id": "Menimbulkan Noise Dengung." },
  { "en": "Apa Fungsi Penguat Diferensial?", "id": "Menguatkan Selisih Dua Tegangan Input." },
  { "en": "Apa Fungsi Penguat Penjumlah Summing?", "id": "Menjumlahkan Beberapa Tegangan Input." },
  { "en": "Apa Syarat Kriteria Barkhausen Osilasi?", "id": "Loop Gain Satu, Fasa Nol." },
  { "en": "Apa Itu Gain Crossover Frequency?", "id": "Frekuensi Saat Gain 0 dB." },
  { "en": "Apa Efek Dominant Pole Sistem?", "id": "Menentukan Kecepatan Respon Sistem." },
  { "en": "Apa Itu Persamaan Karakteristik Sistem?", "id": "Penyebut Fungsi Transfer Nol." },
  { "en": "Apa Transformasi Laplace Fungsi Step?", "id": "1 / s." },
  { "en": "Apa Transformasi Laplace Fungsi Impuls?", "id": "1." },
  { "en": "Apa Transformasi Laplace Fungsi Ramp?", "id": "1 / s^2." },
  { "en": "Apa Teorema Nilai Akhir Laplace?", "id": "Limit s Menuju Nol." },
  { "en": "Apa Teorema Nilai Awal Laplace?", "id": "Limit s Menuju Tak Hingga." },
  { "en": "Apa Fungsi Lead Compensator?", "id": "Mempercepat Respon Transien Sistem." },
  { "en": "Apa Fungsi Lag Compensator?", "id": "Mengurangi Error Steady State." },
  { "en": "Apa Bunyi Hukum Paschen?", "id": "Tegangan Tembus Tergantung Tekanan Jarak." },
  { "en": "Apa Itu Streamer Discharge?", "id": "Awal Terjadinya Busur Api Listrik." },
  { "en": "Apa Itu Tracking Pada Isolator?", "id": "Jalur Konduktif Akibat Kotoran." },
  { "en": "Apa Itu Water Treeing Kabel?", "id": "Kerusakan Isolasi Akibat Kelembapan." },
  { "en": "Apa Penyebab Ferroresonance Trafo?", "id": "Interaksi Induktansi Trafo Dan Kapasitansi." },
  { "en": "Apa Bahaya Current Chopping VCB?", "id": "Tegangan Lebih Transien Tinggi." },
  { "en": "Apa Kepanjangan TRV Pada Breaker?", "id": "Transient Recovery Voltage." },
  { "en": "Apa Kepanjangan RRRV Pemutus Tenaga?", "id": "Rate Of Rise Recovery Voltage." },
  { "en": "Apa Kepanjangan BIL Isolasi?", "id": "Basic Insulation Level." },
  { "en": "Apa Bahan Utama Surge Arrester?", "id": "Metal Oxide Varistor Atau MOV." },
  { "en": "Apa Fungsi Counterpoise Grounding?", "id": "Menurunkan Impedansi Tanah Menara." },
  { "en": "Apa Fungsi Panel AMF (Automatic Mains Failure)?", "id": "Menyalakan Genset Otomatis Saat PLN Padam." },
  { "en": "Apa Fungsi Panel ATS (Automatic Transfer Switch)?", "id": "Memindahkan Sumber Daya PLN Ke Genset." },
  { "en": "Apa Warna Busbar Fasa R Standar Lama?", "id": "Merah." },
  { "en": "Apa Warna Busbar Fasa S Standar Lama?", "id": "Kuning." },
  { "en": "Apa Warna Busbar Fasa T Standar Lama?", "id": "Hitam." },
  { "en": "Apa Warna Isolasi Kabel L1 Standar Baru?", "id": "Cokelat." },
  { "en": "Apa Warna Isolasi Kabel L2 Standar Baru?", "id": "Hitam." },
  { "en": "Apa Warna Isolasi Kabel L3 Standar Baru?", "id": "Abu-Abu." },
  { "en": "Apa Itu Drop Tegangan Pada Kabel?", "id": "Penurunan Tegangan Akibat Hambatan Penghantar." },
  { "en": "Apa Rumus Drop Tegangan DC?", "id": "Vdrop = 2 x L x I x R." },
  { "en": "Apa Kepanjangan SPLN (Standar Perusahaan Listrik Negara)?", "id": "Standar Perusahaan Listrik Negara." },
  { "en": "Apa Itu NH Fuse Atau HRC Fuse?", "id": "Sekering Lebur Kapasitas Pemutusan Tinggi." },
  { "en": "Apa Alat Untuk Melepas NH Fuse?", "id": "Puller Atau Fuse Puller." },
  { "en": "Apa Fungsi Arester Tegangan Rendah?", "id": "Melindungi Instalasi Rumah Dari Petir." },
  { "en": "Apa Itu Kwh Meter Prabayar?", "id": "Meteran Listrik Sistem Token Pulsa." },
  { "en": "Apa Itu Kwh Meter Pascabayar?", "id": "Meteran Listrik Tagihan Bulanan." },
  { "en": "Apa Kepanjangan MCB (Miniature Circuit Breaker)?", "id": "Miniature Circuit Breaker." },
  { "en": "Apa Kapasitas Arus MCB C6?", "id": "6 Ampere." },
  { "en": "Apa Kapasitas Daya Listrik 6 Ampere?", "id": "1300 Volt Ampere." },
  { "en": "Apa Kapasitas Arus MCB C4?", "id": "4 Ampere." },
  { "en": "Apa Kapasitas Daya Listrik 4 Ampere?", "id": "900 Volt Ampere." },
  { "en": "Apa Kapasitas Arus MCB C2?", "id": "2 Ampere." },
  { "en": "Apa Kapasitas Daya Listrik 2 Ampere?", "id": "450 Volt Ampere." },
  { "en": "Apa Bahaya Sambungan Kabel Longgar?", "id": "Menimbulkan Panas Dan Percikan Api." },
  { "en": "Apa Itu Jointing Kabel?", "id": "Penyambungan Dua Ujung Kabel." },
  { "en": "Apa Itu Terminating Kabel?", "id": "Penyelesaian Ujung Kabel Pada Terminal." },
  { "en": "Apa Fungsi Sepatu Kabel Atau Skun?", "id": "Menghubungkan Kabel Ke Terminal Baut." },
  { "en": "Apa Alat Pres Sepatu Kabel?", "id": "Tang Crimping." },
  { "en": "Apa Itu Heat Shrink Tube?", "id": "Selongsong Bakar Pelindung Sambungan." },
  { "en": "Apa Bahan Konduktor Kabel SUTM?", "id": "Aluminium Alloy." },
  { "en": "Apa Kepanjangan AAAC (All Aluminium Alloy Conductor)?", "id": "All Aluminium Alloy Conductor." },
  { "en": "Apa Kepanjangan ACSR (Aluminium Conductor Steel Reinforced)?", "id": "Aluminium Conductor Steel Reinforced." },
  { "en": "Apa Kelebihan Kabel ACSR?", "id": "Kuat Tarik Tinggi Karena Inti Baja." },
  { "en": "Apa Itu Effect Skin Pada AC?", "id": "Arus Mengalir Di Kulit Konduktor." },
  { "en": "Apa Rumus Kedalaman Skin Depth?", "id": "δ = √(2 / (ω x µ x σ))." },
  { "en": "Apa Itu Transistor GaN (Gallium Nitride)?", "id": "Semikonduktor Celah Pita Lebar." },
  { "en": "Apa Kelebihan Charger GaN?", "id": "Ukuran Kecil Dan Tidak Panas." },
  { "en": "Apa Itu Transistor SiC (Silicon Carbide)?", "id": "Semikonduktor Tahan Tegangan Tinggi." },
  { "en": "Apa Fungsi Heat Gun?", "id": "Pemanas Untuk Mengerutkan Heat Shrink." },
  { "en": "Apa Itu Desoldering Wick?", "id": "Pita Tembaga Penyerap Timah." },
  { "en": "Apa Itu Blind Via Pada PCB?", "id": "Lubang Lapisan Luar Ke Dalam." },
  { "en": "Apa Itu Buried Via Pada PCB?", "id": "Lubang Antar Lapisan Dalam Saja." },
  { "en": "Apa Fungsi Stencil PCB?", "id": "Cetakan Pasta Timah Pada Pad." },
  { "en": "Apa Itu Pick And Place Machine?", "id": "Mesin Pemasang Komponen SMD Otomatis." },
  { "en": "Apa Kepanjangan BOM (Bill Of Materials)?", "id": "Bill Of Materials." },
  { "en": "Apa Fungsi Gerber File?", "id": "File Desain Untuk Pabrikasi PCB." },
  { "en": "Apa Itu Fiducial Mark PCB?", "id": "Titik Referensi Kamera Mesin SMT." },
  { "en": "Apa Itu Conformal Coating?", "id": "Lapisan Pelindung Anti Lembap PCB." },
  { "en": "Apa Itu Kode Gray?", "id": "Sistem Biner Berubah Satu Bit." },
  { "en": "Apa Keunggulan Kode Gray?", "id": "Meminimalkan Kesalahan Pembacaan Encoder." },
  { "en": "Apa Itu Kode BCD?", "id": "Representasi Biner Digit Desimal." },
  { "en": "Apa Output Gerbang XNOR Jika Input Sama?", "id": "Satu." },
  { "en": "Apa Itu Rangkaian Multiplexer?", "id": "Pemilih Data Banyak Ke Satu." },
  { "en": "Apa Itu Rangkaian Demultiplexer?", "id": "Penyebar Data Satu Ke Banyak." },
  { "en": "Apa Fungsi Schmitt Trigger Inverter?", "id": "Memperbaiki Bentuk Gelombang Input." },
  { "en": "Apa Itu Glitch Pada Sinyal?", "id": "Gangguan Pulsa Sesaat Yang Salah." },
  { "en": "Apa Itu Debouncing Sakelar?", "id": "Menghilangkan Getaran Mekanik Kontak." },
  { "en": "Apa Solusi Debouncing Hardware?", "id": "Menambahkan Kapasitor Paralel Sakelar." },
  { "en": "Apa Kepanjangan MIMO (Multiple Input Multiple Output)?", "id": "Multiple Input Multiple Output." },
  { "en": "Apa Keuntungan Teknologi MIMO?", "id": "Meningkatkan Throughput Data Nirkabel." },
  { "en": "Apa Itu Beamforming?", "id": "Mengarahkan Sinyal Nirkabel Ke Perangkat." },
  { "en": "Apa Frekuensi Gelombang Mikro Oven?", "id": "2.45 Gigahertz." },
  { "en": "Apa Bahaya Radiasi Gelombang Mikro?", "id": "Memanaskan Jaringan Tubuh Manusia." },
  { "en": "Apa Itu Beamwidth Antena?", "id": "Sudut Pancaran Utama Antena." },
  { "en": "Apa Itu Front To Back Ratio?", "id": "Rasio Sinyal Depan Dan Belakang." },
  { "en": "Apa Fungsi LCR Meter?", "id": "Mengukur Induktansi Kapasitansi Resistansi." },
  { "en": "Apa Fungsi Logic Analyzer?", "id": "Menganalisis Banyak Sinyal Digital Sekaligus." },
  { "en": "Apa Itu Sampling Osiloskop?", "id": "Pengambilan Sampel Sinyal Berulang." },
  { "en": "Apa Fungsi FFT Pada Osiloskop?", "id": "Melihat Spektrum Frekuensi Sinyal." },
  { "en": "Apa Itu Galvanic Corrosion?", "id": "Korosi Dua Logam Beda Potensial." },
  { "en": "Apa Cara Mencegah Korosi Galvanik?", "id": "Menggunakan Bahan Logam Sejenis." },
  { "en": "Apa Bahan Filamen Lampu Pijar?", "id": "Tungsten Atau Wolfram." },
  { "en": "Apa Gas Pengisi Lampu Pijar?", "id": "Gas Argon Atau Nitrogen." },
  { "en": "Apa Efisiensi Lampu Pijar?", "id": "Sangat Rendah Di Bawah 10%." },
  { "en": "Apa Fungsi Starter Kapasitor Motor AC?", "id": "Menggeser Fasa Untuk Torsi Awal." },
  { "en": "Apa Itu Motor Sinkron Magnet Permanen?", "id": "Rotor Menggunakan Magnet Bukan Lilitan." },
  { "en": "Apa Kelebihan Motor PMSM?", "id": "Efisiensi Tinggi Dan Ukuran Kecil." },
  { "en": "Apa Itu Cogging Torque?", "id": "Torsi Denyut Akibat Slot Stator." },
  { "en": "Apa Rumus Reaktansi Total Paralel LC?", "id": "Z = (XL x XC) / (XL - XC)." },
  { "en": "Apa Sifat Rangkaian Resonansi Seri?", "id": "Impedansi Minimum Arus Maksimum." },
  { "en": "Apa Sifat Rangkaian Resonansi Paralel?", "id": "Impedansi Maksimum Arus Minimum." },
  { "en": "Apa Itu Band Stop Filter?", "id": "Menahan Pita Frekuensi Tertentu." },
  { "en": "Apa Nama Lain Band Stop Filter?", "id": "Notch Filter." },
  { "en": "Apa Fungsi Notch Filter Audio?", "id": "Menghilangkan Dengung Frekuensi Listrik." },
  { "en": "Apa Itu Crosstalk Audio?", "id": "Kebocoran Suara Ke Kanal Sebelah." },
  { "en": "Apa Itu Stereo Separation?", "id": "Pemisahan Suara Kiri Dan Kanan." },
  { "en": "Apa Satuan Kecepatan Bit Rate?", "id": "Bit Per Second." },
  { "en": "Apa Perbedaan Bit Dan Byte?", "id": "Satu Byte Sama Dengan Delapan Bit." },
  { "en": "Apa Itu Nibble?", "id": "Empat Bit Atau Setengah Byte." },
  { "en": "Apa Kepanjangan ASCII Extended?", "id": "American Standard Code Information Interchange." },
  { "en": "Apa Jumlah Karakter ASCII 7 Bit?", "id": "128 Karakter." },
  { "en": "Apa Itu Solar Inverter String?", "id": "Satu Inverter Banyak Panel Seri." },
  { "en": "Apa Itu Micro Inverter?", "id": "Satu Inverter Untuk Satu Panel." },
  { "en": "Apa Kelebihan Micro Inverter?", "id": "Optimalisasi Daya Per Panel." },
  { "en": "Apa Itu Efek Bayangan Pada Solar Panel?", "id": "Mengurangi Arus Seluruh String." },
  { "en": "Apa Fungsi Bypass Diode Panel Surya?", "id": "Mengalirkan Arus Saat Panel Tertutup." },
  { "en": "Apa Itu Hotspot Pada Panel Surya?", "id": "Titik Panas Akibat Sel Rusak." },
  { "en": "Apa Penyebab Hotspot Panel Surya?", "id": "Bayangan Atau Kotoran Pada Sel." },
  { "en": "Apa Itu Rugi Histeresis Trafo?", "id": "Energi Hilang Membalik Magnetisasi Inti." },
  { "en": "Apa Rumus Rugi Daya Tembaga?", "id": "Pcu = I^2 x R." },
  { "en": "Apa Itu Inrush Current Trafo?", "id": "Lonjakan Arus Saat Trafo Dinyalakan." },
  { "en": "Apa Itu Admitansi Listrik?", "id": "Kebalikan Dari Impedansi Listrik." },
  { "en": "Apa Simbol Admitansi Listrik?", "id": "Y." },
  { "en": "Apa Satuan Admitansi Listrik?", "id": "Siemens Atau Mho." },
  { "en": "Apa Rumus Hubungan Admitansi Impedansi?", "id": "Y = 1 / Z." },
  { "en": "Apa Bagian Real Dari Admitansi?", "id": "Konduktansi Atau G." },
  { "en": "Apa Bagian Imajiner Dari Admitansi?", "id": "Suseptansi Atau B." },
  { "en": "Apa Rumus Admitansi Kompleks?", "id": "Y = G + jB." },
  { "en": "Apa Itu Konduktansi Listrik?", "id": "Kemampuan Bahan Menghantarkan Arus." },
  { "en": "Apa Itu Suseptansi Listrik?", "id": "Kemampuan Melalukan Arus Bolak-Balik." },
  { "en": "Apa Satuan Konduktivitas Bahan?", "id": "Siemens Per Meter." },
  { "en": "Apa Satuan Resistivitas Bahan?", "id": "Ohm Meter." },
  { "en": "Apa Itu Efek Ferranti?", "id": "Tegangan Ujung Terima Lebih Tinggi." },
  { "en": "Apa Solusi Mengatasi Efek Ferranti?", "id": "Memasang Reaktor Shunt." },
  { "en": "Apa Fungsi Reaktor Shunt?", "id": "Menyerap Daya Reaktif Berlebih." },
  { "en": "Apa Fungsi Kapasitor Shunt?", "id": "Menyuplai Daya Reaktif." },
  { "en": "Apa Itu Penyalur Petir Elektrostatis?", "id": "Radius Proteksi Lebih Luas." },
  { "en": "Apa Itu Penyalur Petir Konvensional?", "id": "Sistem Franklin Rod Pasif." },
  { "en": "Apa Sudut Perlindungan Petir Franklin?", "id": "Empat Puluh Lima Derajat." },
  { "en": "Apa Itu Tegangan Langkah Kaki?", "id": "Step Voltage Saat Gangguan Tanah." },
  { "en": "Apa Itu Tegangan Sentuh Tangan?", "id": "Touch Voltage Saat Gangguan Tanah." },
  { "en": "Apa Material Grounding Terbaik?", "id": "Tembaga Murni." },
  { "en": "Apa Fungsi Bentonit Pada Grounding?", "id": "Menurunkan Resistansi Tanah." },
  { "en": "Apa Itu Megger Test?", "id": "Pengujian Tahanan Isolasi Kabel." },
  { "en": "Apa Tegangan Uji Kabel 220V?", "id": "Minimal 500 Volt DC." },
  { "en": "Apa Standar Tahanan Isolasi Minimum?", "id": "1000 Ohm Per Volt." },
  { "en": "Apa Itu Hi-Pot Test?", "id": "High Potential Test." },
  { "en": "Apa Tujuan Hi-Pot Test?", "id": "Menguji Kekuatan Dielektrik Isolasi." },
  { "en": "Apa Itu VLF Test Kabel?", "id": "Very Low Frequency Test." },
  { "en": "Apa Frekuensi VLF Test?", "id": "0.1 Hertz." },
  { "en": "Apa Keuntungan VLF Test?", "id": "Alat Uji Lebih Ringan Kecil." },
  { "en": "Apa Itu Tegangan Tembus?", "id": "Breakdown Voltage Isolator." },
  { "en": "Apa Itu Townsend Discharge?", "id": "Mekanisme Awal Kerusakan Dielektrik Gas." },
  { "en": "Apa Itu Hukum Paschen?", "id": "Tegangan Tembus Fungsi Tekanan Jarak." },
  { "en": "Apa Gas Isolasi GIS?", "id": "Sulfur Hexafluoride Atau SF6." },
  { "en": "Apa Sifat Gas SF6?", "id": "Tidak Berwarna, Tidak Berbau, Stabil." },
  { "en": "Apa Bahaya Gas SF6 Bekas?", "id": "Gas Rumah Kaca Sangat Kuat." },
  { "en": "Apa Fungsi Circuit Breaker Analyzer?", "id": "Menguji Waktu Buka Tutup CB." },
  { "en": "Apa Itu Contact Resistance Test?", "id": "Mengukur Tahanan Kontak Pemutus." },
  { "en": "Apa Satuan Contact Resistance?", "id": "Micro Ohm." },
  { "en": "Apa Alat Ukur Contact Resistance?", "id": "Micro Ohm Meter." },
  { "en": "Apa Fungsi Relay Buchholz?", "id": "Proteksi Gas Internal Trafo." },
  { "en": "Apa Fungsi Relay Jansen?", "id": "Proteksi Tap Changer Trafo." },
  { "en": "Apa Fungsi Sudden Pressure Relay?", "id": "Deteksi Lonjakan Tekanan Minyak Trafo." },
  { "en": "Apa Itu Rasio CT (Current Transformer)?", "id": "Perbandingan Arus Primer Sekunder." },
  { "en": "Apa Itu Burden Pada CT?", "id": "Beban Pada Sisi Sekunder CT." },
  { "en": "Apa Satuan Burden CT?", "id": "Volt Ampere." },
  { "en": "Apa Bahaya Sekunder CT Terbuka?", "id": "Tegangan Tinggi Yang Membahayakan." },
  { "en": "Apa Itu Knee Point Voltage CT?", "id": "Titik Jenuh Inti Magnetik CT." },
  { "en": "Apa Kelas Akurasi CT Metering?", "id": "Kelas 0.2 Atau 0.5." },
  { "en": "Apa Kelas Akurasi CT Proteksi?", "id": "Kelas 5P10 Atau 5P20." },
  { "en": "Apa Itu Voltage Sag?", "id": "Tegangan Turun Sesaat." },
  { "en": "Apa Itu Voltage Swell?", "id": "Tegangan Naik Sesaat." },
  { "en": "Apa Itu Voltage Unbalance?", "id": "Ketidakseimbangan Tegangan Antar Fasa." },
  { "en": "Apa Penyebab Voltage Sag Utama?", "id": "Start Motor Besar Atau Gangguan." },
  { "en": "Apa Itu Flicker Tegangan?", "id": "Variasi Tegangan Berulang Cepat." },
  { "en": "Apa Dampak Flicker Pada Lampu?", "id": "Cahaya Berkedip Mengganggu Mata." },
  { "en": "Apa Itu Interharmonics?", "id": "Frekuensi Bukan Kelipatan Bulat Dasar." },
  { "en": "Apa Itu Notching Tegangan?", "id": "Cacat Tegangan Akibat Switching Thyristor." },
  { "en": "Apa Itu Power Factor Correction?", "id": "Perbaikan Faktor Daya." },
  { "en": "Apa Fungsi Detuned Reactor?", "id": "Mencegah Resonansi Kapasitor Bank." },
  { "en": "Apa Itu Active Power Filter?", "id": "Menghilangkan Harmonisa Secara Aktif." },
  { "en": "Apa Itu Passive Power Filter?", "id": "Filter RLC Untuk Frekuensi Tertentu." },
  { "en": "Apa Itu K Factor Trafo?", "id": "Kemampuan Trafo Menangani Harmonisa." },
  { "en": "Apa Arti K Factor 13?", "id": "Tahan Beban Non Linear 100%." },
  { "en": "Apa Itu Derating Trafo?", "id": "Penurunan Kapasitas Akibat Panas Harmonisa." },
  { "en": "Apa Itu Eddy Current Loss?", "id": "Rugi Arus Pusar Inti Besi." },
  { "en": "Apa Rumus Rugi Eddy Current?", "id": "Pe = Ke x Bm^2 x f^2." },
  { "en": "Apa Itu Hysteresis Loss?", "id": "Rugi Magnetisasi Inti Besi." },
  { "en": "Apa Rumus Rugi Hysteresis?", "id": "Ph = Kh x Bm^1.6 x f." },
  { "en": "Apa Itu Superkonduktor Suhu Tinggi?", "id": "Bekerja Di Atas Titik Nitrogen Cair." },
  { "en": "Apa Bahan Superkonduktor YBCO?", "id": "Yttrium Barium Copper Oxide." },
  { "en": "Apa Pendingin Superkonduktor Umum?", "id": "Nitrogen Cair." },
  { "en": "Apa Suhu Nitrogen Cair?", "id": "-196 Derajat Celcius." },
  { "en": "Apa Itu Efek Josephson?", "id": "Arus Terowongan Antar Superkonduktor." },
  { "en": "Apa Aplikasi SQUID Sensor?", "id": "Deteksi Medan Magnet Sangat Lemah." },
  { "en": "Apa Kepanjangan MEMS?", "id": "Micro Electro Mechanical Systems." },
  { "en": "Apa Contoh Sensor MEMS?", "id": "Accelerometer Pada Smartphone." },
  { "en": "Apa Itu Lab On A Chip?", "id": "Laboratorium Mini Dalam Satu Chip." },
  { "en": "Apa Fungsi Piezoelectric Buzzer?", "id": "Menghasilkan Suara Dari Getaran Kristal." },
  { "en": "Apa Itu Frequency Response Audio?", "id": "Rentang Frekuensi Yang Bisa Direproduksi." },
  { "en": "Apa Rentang Pendengaran Manusia?", "id": "20 Hz Hingga 20 kHz." },
  { "en": "Apa Itu Oktaf Audio?", "id": "Kelipatan Dua Dari Frekuensi." },
  { "en": "Apa Itu Decade Frekuensi?", "id": "Kelipatan Sepuluh Dari Frekuensi." },
  { "en": "Apa Itu White Balance Kamera?", "id": "Penyesuaian Warna Putih Gambar." },
  { "en": "Apa Sensor Kamera CCD?", "id": "Charge Coupled Device." },
  { "en": "Apa Sensor Kamera CMOS?", "id": "Complementary Metal Oxide Semiconductor." },
  { "en": "Apa Kelebihan Sensor CMOS?", "id": "Daya Rendah Dan Murah." },
  { "en": "Apa Kelebihan Sensor CCD?", "id": "Noise Rendah Kualitas Tinggi." },
  { "en": "Apa Itu Pixel Binning?", "id": "Menggabungkan Pixel Untuk Sensitivitas." },
  { "en": "Apa Kepanjangan HDMI?", "id": "High Definition Multimedia Interface." },
  { "en": "Apa Kepanjangan VGA?", "id": "Video Graphics Array." },
  { "en": "Apa Kepanjangan DVI?", "id": "Digital Visual Interface." },
  { "en": "Apa Protokol DisplayPort?", "id": "Antarmuka Video Digital Paket Data." },
  { "en": "Apa Itu Refresh Rate Layar?", "id": "Jumlah Gambar Per Detik Hz." },
  { "en": "Apa Itu Frame Rate FPS?", "id": "Frame Per Second." },
  { "en": "Apa Beda Hertz Dan FPS?", "id": "Hertz Monitor, FPS Kartu Grafis." },
  { "en": "Apa Itu V-Sync?", "id": "Sinkronisasi FPS Dengan Refresh Rate." },
  { "en": "Apa Teknologi G-Sync?", "id": "Sinkronisasi Adaptif Perangkat Keras Nvidia." },
  { "en": "Apa Teknologi FreeSync?", "id": "Sinkronisasi Adaptif Perangkat Lunak AMD." },
  { "en": "Apa Definisi Akurasi Alat Ukur?", "id": "Kedekatan Hasil Ukur Dengan Nilai Sebenarnya." },
  { "en": "Apa Definisi Presisi Alat Ukur?", "id": "Konsistensi Hasil Pengukuran Berulang." },
  { "en": "Apa Definisi Resolusi Alat Ukur?", "id": "Perubahan Terkecil Yang Dapat Dideteksi." },
  { "en": "Apa Itu Kesalahan Paralaks?", "id": "Kesalahan Baca Akibat Sudut Pandang." },
  { "en": "Apa Itu Sensitivitas Voltmeter Analog?", "id": "Ohm Per Volt." },
  { "en": "Apa Itu Kalibrasi Instrumen?", "id": "Standarisasi Alat Ukur Dengan Acuan." },
  { "en": "Apa Lapisan OSI Pertama?", "id": "Physical Layer." },
  { "en": "Apa Lapisan OSI Kedua?", "id": "Data Link Layer." },
  { "en": "Apa Lapisan OSI Ketiga?", "id": "Network Layer." },
  { "en": "Apa Lapisan OSI Keempat?", "id": "Transport Layer." },
  { "en": "Apa Lapisan OSI Kelima?", "id": "Session Layer." },
  { "en": "Apa Lapisan OSI Keenam?", "id": "Presentation Layer." },
  { "en": "Apa Lapisan OSI Ketujuh?", "id": "Application Layer." },
  { "en": "Apa Protokol Lapisan Transport TCP?", "id": "Transmission Control Protocol." },
  { "en": "Apa Protokol Lapisan Transport UDP?", "id": "User Datagram Protocol." },
  { "en": "Apa Kelebihan TCP Dibanding UDP?", "id": "Pengiriman Data Terjamin Sampai." },
  { "en": "Apa Kelebihan UDP Dibanding TCP?", "id": "Pengiriman Data Lebih Cepat." },
  { "en": "Apa Itu Semikonduktor Intrinsik?", "id": "Semikonduktor Murni Tanpa Doping." },
  { "en": "Apa Itu Semikonduktor Ekstrinsik?", "id": "Semikonduktor Dengan Campuran Doping." },
  { "en": "Apa Pembawa Muatan Mayoritas Tipe N?", "id": "Elektron." },
  { "en": "Apa Pembawa Muatan Minoritas Tipe N?", "id": "Hole." },
  { "en": "Apa Pembawa Muatan Mayoritas Tipe P?", "id": "Hole." },
  { "en": "Apa Pembawa Muatan Minoritas Tipe P?", "id": "Elektron." },
  { "en": "Apa Tegangan Barrier Silikon?", "id": "0.7 Volt." },
  { "en": "Apa Tegangan Barrier Germanium?", "id": "0.3 Volt." },
  { "en": "Apa Rumus Tegangan Rata-Rata Gelombang Penuh?", "id": "Vavg = (2 x Vp) / π." },
  { "en": "Apa Rumus Tegangan Rata-Rata Setengah Gelombang?", "id": "Vavg = Vp / π." },
  { "en": "Apa Rumus Faktor Daya PF?", "id": "PF = P / S." },
  { "en": "Apa Rumus Efisiensi Transformator?", "id": "η = (Pout / Pin) x 100%." },
  { "en": "Apa Rumus Arus Basis Transistor?", "id": "Ib = Ic / β." },
  { "en": "Apa Simbol Beta Pada Transistor?", "id": "Faktor Penguatan Arus DC." },
  { "en": "Apa Itu SOH Baterai?", "id": "State Of Health." },
  { "en": "Apa Fungsi Battery Balancing?", "id": "Menyamakan Tegangan Antar Sel Baterai." },
  { "en": "Apa Mode Charging EV Mode 3?", "id": "Menggunakan Wallbox Charger AC." },
  { "en": "Apa Mode Charging EV Mode 4?", "id": "Menggunakan DC Fast Charging." },
  { "en": "Apa Itu Damping Ratio Zeta?", "id": "Rasio Redaman Sistem Kendali." },
  { "en": "Apa Itu Sistem Overdamped?", "id": "Respon Lambat Tanpa Osilasi." },
  { "en": "Apa Itu Sistem Underdamped?", "id": "Respon Cepat Tapi Berosilasi." },
  { "en": "Apa Itu Sistem Critically Damped?", "id": "Respon Tercepat Tanpa Osilasi." },
  { "en": "Apa Itu Time Constant Orde Satu?", "id": "Waktu Mencapai 63.2 Persen Respon." },
  { "en": "Apa Fungsi JTAG Interface?", "id": "Port Debugging Dan Pemrograman Chip." },
  { "en": "Apa Kepanjangan SWD Debugger?", "id": "Serial Wire Debug." },
  { "en": "Apa Itu Fuse Bit AVR?", "id": "Pengaturan Hardware Mikrokontroler AVR." },
  { "en": "Apa Itu Circulator RF?", "id": "Mengarahkan Sinyal RF Satu Arah." },
  { "en": "Apa Itu Isolator RF?", "id": "Mencegah Pantulan Sinyal Ke Sumber." },
  { "en": "Apa Itu Waveguide?", "id": "Pipa Pemandu Gelombang Mikro." },
  { "en": "Apa Mode Dominan Waveguide Persegi?", "id": "Mode TE10." },
  { "en": "Apa Itu Cutoff Frequency Waveguide?", "id": "Frekuensi Terendah Yang Bisa Lewat." },
  { "en": "Apa Satuan Attenuasi Kabel?", "id": "dB Per Meter." },
  { "en": "Apa Fungsi Restricted Earth Fault (REF)?", "id": "Proteksi Gangguan Tanah Terbatas Trafo." },
  { "en": "Apa Itu CT Jenuh?", "id": "Inti Magnetik CT Tidak Linear." },
  { "en": "Apa Akibat CT Jenuh?", "id": "Arus Sekunder Tidak Sesuai Rasio." },
  { "en": "Apa Itu Teorema Reciprocity?", "id": "Respon Sama Jika Sumber Ditukar." },
  { "en": "Apa Itu Rangkaian Dual?", "id": "Tegangan Jadi Arus, R Jadi G." },
  { "en": "Apa Fungsi Kapasitor Snubber Di Triac?", "id": "Mencegah Pemicuan Palsu dv/dt." },
  { "en": "Apa Itu DIAC Breakover Voltage?", "id": "Tegangan Saat DIAC Mulai Menghantar." },
  { "en": "Apa Nilai Umum DIAC Breakover?", "id": "32 Volt." },
  { "en": "Apa Itu Holding Current Triac?", "id": "Arus Minimum Agar Triac On." },
  { "en": "Apa Itu Latching Current Triac?", "id": "Arus Pemicuan Awal Agar On." },
  { "en": "Apa Beda Holding Dan Latching Current?", "id": "Latching Lebih Besar Dari Holding." },
  { "en": "Apa Itu Optotriac?", "id": "Triac Yang Dipicu Cahaya LED." },
  { "en": "Apa Fungsi Zero Crossing Optotriac?", "id": "Switching Saat Tegangan AC Nol." },
  { "en": "Apa Keuntungan Zero Crossing Switching?", "id": "Mengurangi Noise Interferensi RF." },
  { "en": "Apa Itu IGBT Tail Current?", "id": "Arus Sisa Saat IGBT Matikan." },
  { "en": "Apa Pengaruh Tail Current IGBT?", "id": "Meningkatkan Rugi Switching Off." },
  { "en": "Apa Itu Reverse Recovery Time Dioda?", "id": "Waktu Dioda Kembali Memblokir Arus." },
  { "en": "Apa Dioda Ultrafast Recovery?", "id": "Dioda Switching Kecepatan Tinggi." },
  { "en": "Apa Itu Current Mirror?", "id": "Rangkaian Penyalin Arus Konstan." },
  { "en": "Apa Komponen Utama Current Mirror?", "id": "Dua Transistor Identik." },
  { "en": "Apa Itu Differential Pair?", "id": "Pasangan Transistor Input Op-Amp." },
  { "en": "Apa Fungsi Miller Capacitor?", "id": "Kompensasi Frekuensi Agar Stabil." },
  { "en": "Apa Itu Bootstrapping Circuit?", "id": "Meningkatkan Impedansi Input Rangkaian." },
  { "en": "Apa Itu Virtual Ground Op-Amp?", "id": "Titik Tegangan Nol Semu." },
  { "en": "Apa Itu Virtual Short Op-Amp?", "id": "Beda Tegangan Input Dianggap Nol." },
  { "en": "Apa Fungsi Flyback Transformer?", "id": "Membangkitkan Tegangan Tinggi CRT." },
  { "en": "Apa Itu Lilitan Primer Trafo?", "id": "Lilitan Input Sumber Tegangan." },
  { "en": "Apa Itu Lilitan Sekunder Trafo?", "id": "Lilitan Output Ke Beban." },
  { "en": "Apa Itu Lilitan Tersier Trafo?", "id": "Lilitan Ketiga Untuk Harmonisa." },
  { "en": "Apa Hubungan Vektor Jam Trafo?", "id": "Beda Fasa Primer Dan Sekunder." },
  { "en": "Apa Arti Vektor Group Dyn5?", "id": "Sekunder Tertinggal 150 Derajat." },
  { "en": "Apa Arti Vektor Group YNd1?", "id": "Sekunder Tertinggal 30 Derajat." },
  { "en": "Apa Fungsi Neutral Earthing Resistor?", "id": "Membatasi Arus Gangguan Tanah." },
  { "en": "Apa Itu Solid Grounding?", "id": "Pentanahan Langsung Tanpa Hambatan." },
  { "en": "Apa Keuntungan Solid Grounding?", "id": "Tegangan Fasa Sehat Tidak Naik." },
  { "en": "Apa Kerugian Solid Grounding?", "id": "Arus Gangguan Tanah Sangat Besar." },
  { "en": "Apa Itu Floating Netral?", "id": "Titik Netral Tidak Ditanahkan." },
  { "en": "Apa Bahaya Floating Netral?", "id": "Tegangan Lebih Saat Gangguan Tanah." },
  { "en": "Apa Itu Arcing Ground?", "id": "Busur Api Putus Nyambung." },
  { "en": "Apa Fungsi Peterson Coil?", "id": "Meredam Arus Kapasitif Gangguan Tanah." },
  { "en": "Apa Itu Ferroresonansi Seri?", "id": "Resonansi Tegangan Sangat Tinggi." },
  { "en": "Apa Itu Ferroresonansi Paralel?", "id": "Resonansi Arus Sangat Tinggi." },
  { "en": "Apa Rumus Reaktansi Induktif 50Hz?", "id": "XL = 314 x L." },
  { "en": "Apa Rumus Reaktansi Kapasitif 50Hz?", "id": "XC = 1 / (314 x C)." },
  { "en": "Apa Nilai Omega Pada 60Hz?", "id": "377 Radian Per Detik." },
  { "en": "Apa Rumus Panjang Gelombang Lambda?", "id": "λ = v / f." },
  { "en": "Apa Kecepatan Suara Di Udara?", "id": "343 Meter Per Detik." },
  { "en": "Apa Fungsi Piezo Buzzer?", "id": "Mengubah Listrik Jadi Suara." },
  { "en": "Apa Kepanjangan FOC Pada Motor Control?", "id": "Field Oriented Control." },
  { "en": "Apa Tujuan Utama Metode FOC?", "id": "Mengontrol Torsi Dan Fluks Terpisah." },
  { "en": "Apa Kepanjangan DTC Pada Motor Control?", "id": "Direct Torque Control." },
  { "en": "Apa Kelebihan DTC Dibanding FOC?", "id": "Respon Torsi Lebih Cepat." },
  { "en": "Apa Kode ANSI Device 50?", "id": "Instantaneous Overcurrent Relay." },
  { "en": "Apa Kode ANSI Device 51?", "id": "AC Time Overcurrent Relay." },
  { "en": "Apa Kode ANSI Device 27?", "id": "Undervoltage Relay." },
  { "en": "Apa Kode ANSI Device 59?", "id": "Overvoltage Relay." },
  { "en": "Apa Kode ANSI Device 87?", "id": "Differential Protective Relay." },
  { "en": "Apa Kode ANSI Device 81?", "id": "Frequency Relay." },
  { "en": "Apa Kode ANSI Device 63?", "id": "Pressure Switch." },
  { "en": "Apa Kode ANSI Device 64?", "id": "Ground Detector Relay." },
  { "en": "Apa Standar Bahasa Pemrograman PLC?", "id": "IEC 61131-3." },
  { "en": "Apa Itu Ladder Diagram (LD)?", "id": "Bahasa PLC Berbasis Rangkaian Relay." },
  { "en": "Apa Itu Function Block Diagram (FBD)?", "id": "Bahasa PLC Berbasis Blok Fungsi." },
  { "en": "Apa Itu Structured Text (ST)?", "id": "Bahasa PLC Berbasis Teks Pascal." },
  { "en": "Apa Itu Instruction List (IL)?", "id": "Bahasa PLC Berbasis Assembly." },
  { "en": "Apa Itu Sequential Function Chart (SFC)?", "id": "Bahasa PLC Berbasis Alur Proses." },
  { "en": "Apa Itu Cycloconverter?", "id": "Pengubah Frekuensi AC Ke AC." },
  { "en": "Apa Itu Matrix Converter?", "id": "Konverter AC Ke AC Tanpa DC-Link." },
  { "en": "Apa Fungsi Snubber RCD?", "id": "Resistor Capacitor Diode Clamping." },
  { "en": "Apa Itu Hard Switching?", "id": "Sakelar Berubah Saat Tegangan Tinggi." },
  { "en": "Apa Itu Soft Switching?", "id": "Sakelar Berubah Saat Tegangan Nol." },
  { "en": "Apa Kepanjangan ZVS (Zero Voltage Switching)?", "id": "Zero Voltage Switching." },
  { "en": "Apa Kepanjangan ZCS (Zero Current Switching)?", "id": "Zero Current Switching." },
  { "en": "Apa Keuntungan Soft Switching?", "id": "Mengurangi Rugi Daya Dan EMI." },
  { "en": "Apa Itu Common Emitter Amplifier?", "id": "Penguat Sinyal Dengan Pembalikan Fasa." },
  { "en": "Apa Itu Common Collector Amplifier?", "id": "Penguat Penyangga Arus." },
  { "en": "Apa Nama Lain Common Collector?", "id": "Emitter Follower." },
  { "en": "Apa Itu Common Base Amplifier?", "id": "Penguat Tegangan Frekuensi Tinggi." },
  { "en": "Apa Impedansi Input Common Collector?", "id": "Sangat Tinggi." },
  { "en": "Apa Impedansi Output Common Collector?", "id": "Sangat Rendah." },
  { "en": "Apa Rumus Penguatan Tegangan Common Emitter?", "id": "Av = -Rc / Re." },
  { "en": "Apa Itu Efek Miller Pada Transistor?", "id": "Kenaikan Kapasitansi Input Akibat Penguatan." },
  { "en": "Apa Cara Mengatasi Efek Miller?", "id": "Menggunakan Rangkaian Cascode." },
  { "en": "Apa Itu Rangkaian Cascode?", "id": "Common Emitter Seri Common Base." },
  { "en": "Apa Itu Isotropic Radiator?", "id": "Antena Titik Memancar Segala Arah." },
  { "en": "Apa Itu Antena Dipole Setengah Gelombang?", "id": "Panjang Total Setengah Lambda." },
  { "en": "Apa Impedansi Antena Folded Dipole?", "id": "300 Ohm." },
  { "en": "Apa Fungsi Loading Coil Antena?", "id": "Memperpendek Ukuran Fisik Antena." },
  { "en": "Apa Itu Phased Array Antenna?", "id": "Mengatur Arah Sinyal Secara Elektronik." },
  { "en": "Apa Itu MIMO Massive?", "id": "Ratusan Antena Pada Base Station." },
  { "en": "Apa Itu Diversity Gain?", "id": "Peningkatan Kualitas Sinyal Dari Multipath." },
  { "en": "Apa Itu Fresnel Zone Pertama?", "id": "Area Utama Transmisi Sinyal Radio." },
  { "en": "Apa Syarat Line Of Sight Bersih?", "id": "60% Zona Fresnel Bebas Halangan." },
  { "en": "Apa Itu Baterai Primer?", "id": "Baterai Sekali Pakai." },
  { "en": "Apa Itu Baterai Sekunder?", "id": "Baterai Bisa Diisi Ulang." },
  { "en": "Apa Itu Self Discharge Baterai?", "id": "Kehilangan Muatan Saat Disimpan." },
  { "en": "Apa Baterai Dengan Self Discharge Terendah?", "id": "Lithium Ion." },
  { "en": "Apa Itu Peukert's Law?", "id": "Kapasitas Baterai Turun Jika Arus Besar." },
  { "en": "Apa Itu Thermal Runaway Baterai?", "id": "Reaksi Kimia Panas Tak Terkendali." },
  { "en": "Apa Itu Battery Cell Balancing Passive?", "id": "Membuang Energi Sel Tertinggi Ke Resistor." },
  { "en": "Apa Itu Battery Cell Balancing Active?", "id": "Memindahkan Energi Sel Tinggi Ke Rendah." },
  { "en": "Apa Kepanjangan SCADA Slave?", "id": "Perangkat Yang Diperintah Master." },
  { "en": "Apa Itu Polling Pada Komunikasi Data?", "id": "Master Bertanya Bergiliran Ke Slave." },
  { "en": "Apa Itu Token Ring?", "id": "Hak Kirim Data Berputar Melingkar." },
  { "en": "Apa Itu Collision Domain?", "id": "Area Potensi Tabrakan Data Ethernet." },
  { "en": "Apa Fungsi CSMA/CD?", "id": "Deteksi Tabrakan Pada Kabel Ethernet." },
  { "en": "Apa Fungsi CSMA/CA?", "id": "Menghindari Tabrakan Pada Wi-Fi." },
  { "en": "Apa Itu SSID Wi-Fi?", "id": "Service Set Identifier Atau Nama Jaringan." },
  { "en": "Apa Enkripsi Wi-Fi Paling Aman Saat Ini?", "id": "WPA3." },
  { "en": "Apa Itu Handover Pada Seluler?", "id": "Perpindahan Koneksi Antar Menara BTS." },
  { "en": "Apa Itu Latency Jaringan?", "id": "Waktu Tunda Pengiriman Data." },
  { "en": "Apa Itu Jitter Jaringan?", "id": "Variasi Dari Latency." },
  { "en": "Apa Itu Throughput Jaringan?", "id": "Kecepatan Transfer Data Nyata." },
  { "en": "Apa Itu Dark Fiber?", "id": "Kabel Optik Yang Belum Terpakai." },
  { "en": "Apa Itu FTTH (Fiber To The Home)?", "id": "Jaringan Fiber Optik Ke Rumah." },
  { "en": "Apa Perangkat ONT (Optical Network Terminal)?", "id": "Modem Optik Di Sisi Pelanggan." },
  { "en": "Apa Perangkat OLT (Optical Line Terminal)?", "id": "Pusat Pengendali Jaringan Optik." },
  { "en": "Apa Itu Splitter Fiber Optik?", "id": "Pembagi Sinyal Cahaya Pasif." },
  { "en": "Apa Rasio Splitter Umum?", "id": "1 Banding 8 Atau 1 Banding 16." },
  { "en": "Apa Itu Finite State Machine (FSM)?", "id": "Model Komputasi Berbasis Status." },
  { "en": "Apa Itu Moore Machine?", "id": "Output Hanya Tergantung State Saat Ini." },
  { "en": "Apa Itu Mealy Machine?", "id": "Output Tergantung State Dan Input." },
  { "en": "Apa Itu State Diagram?", "id": "Gambar Alur Perpindahan Status." },
  { "en": "Apa Itu Truth Table?", "id": "Tabel Kebenaran Logika Digital." },
  { "en": "Apa Itu Karnaugh Map 4 Variabel?", "id": "Tabel Grid 16 Kotak." },
  { "en": "Apa Itu Don't Care Condition?", "id": "Output Bebas Bernilai 0 Atau 1." },
  { "en": "Apa Itu Hazard Pada Rangkaian Logika?", "id": "Output Salah Sesaat Akibat Delay." },
  { "en": "Apa Itu Propagation Delay Gate?", "id": "Waktu Tunda Input Ke Output." },
  { "en": "Apa Itu Fan-Out Gerbang Logika?", "id": "Jumlah Gerbang Yang Bisa Didrive." },
  { "en": "Apa Itu Fan-In Gerbang Logika?", "id": "Jumlah Input Maksimum Gerbang." },
  { "en": "Apa Itu Noise Margin?", "id": "Batas Toleransi Gangguan Sinyal Logika." },
  { "en": "Apa Itu High Impedance State (Hi-Z)?", "id": "Kondisi Output Mengambang Putus." },
  { "en": "Apa Fungsi Tri-State Buffer?", "id": "Memiliki Output 0, 1, Dan Hi-Z." },
  { "en": "Apa Fungsi Bus Arbitration?", "id": "Mengatur Giliran Penggunaan Bus Data." },
  { "en": "Apa Itu Watchdog Timer Reset?", "id": "Restart Paksa Jika Sistem Hang." },
  { "en": "Apa Itu Thermistor NTC 10k?", "id": "Resistansi 10 Kilo Ohm Saat 25°C." },
  { "en": "Apa Itu Sensor Load Cell 4 Kabel?", "id": "Eksitasi Plus Minus, Sinyal Plus Minus." },
  { "en": "Apa Warna Kabel Eksitasi Load Cell?", "id": "Merah Dan Hitam." },
  { "en": "Apa Warna Kabel Sinyal Load Cell?", "id": "Hijau Dan Putih." },
  { "en": "Apa Itu Resolusi ADC 12 Bit?", "id": "4096 Tingkat Nilai Digital." },
  { "en": "Apa Itu Aliasing Frequency?", "id": "Frekuensi Palsu Akibat Sampling Rendah." },
  { "en": "Apa Fungsi Anti-Aliasing Filter?", "id": "Membuang Frekuensi Di Atas Nyquist." },
  { "en": "Apa Itu Op-Amp Rail To Rail?", "id": "Output Mencapai Tegangan Suplai Penuh." },
  { "en": "Apa Itu Single Supply Op-Amp?", "id": "Hanya Perlu Positif Dan Ground." },
  { "en": "Apa Itu Dual Supply Op-Amp?", "id": "Perlu Positif, Negatif, Dan Ground." },
  { "en": "Apa Rumus Reaktansi Kapasitif DC?", "id": "Tak Hingga." },
  { "en": "Apa Rumus Reaktansi Induktif DC?", "id": "Nol." },
  { "en": "Apa Itu Tellegen's Theorem?", "id": "Daya Total Rangkaian Adalah Nol." },
  { "en": "Apa Itu Surge Impedance Loading (SIL)?", "id": "Beban Alami Saluran Transmisi." },
  { "en": "Apa Satuan SIL (Surge Impedance Loading)?", "id": "Mega Watt." },
  { "en": "Apa Itu Konstanta Propagasi?", "id": "Ukuran Perubahan Amplitudo Dan Fasa." },
  { "en": "Apa Itu Skin Depth Pada 50Hz?", "id": "Sekitar 8.5 Milimeter Tembaga." },
  { "en": "Apa Fungsi Dioda Gunn?", "id": "Osilator Gelombang Mikro." },
  { "en": "Apa Fungsi Dioda IMPATT?", "id": "Pembangkit Sinyal Frekuensi Tinggi." },
  { "en": "Apa Fungsi Transistor UJT?", "id": "Pembangkit Pulsa Gigi Gergaji." },
  { "en": "Apa Fungsi DIAC Pada Rangkaian?", "id": "Pemicu Gate TRIAC Dua Arah." },
  { "en": "Apa Itu Dark Current Sensor?", "id": "Arus Bocor Tanpa Cahaya." },
  { "en": "Apa Itu Phase Crossover Frequency?", "id": "Fasa Sistem Mencapai -180 Derajat." },
  { "en": "Apa Itu Gain Crossover Frequency?", "id": "Gain Sistem Mencapai 0 Decibel." },
  { "en": "Apa Syarat Kestabilan Bode Plot?", "id": "Gain Margin Dan Phase Margin Positif." },
  { "en": "Apa Itu Steady State Error?", "id": "Kesalahan Akhir Respon Sistem." },
  { "en": "Apa Tipe Sistem Kendali Tipe 0?", "id": "Tidak Memiliki Pole Di Titik Asal." },
  { "en": "Apa Itu V/f Control Motor?", "id": "Menjaga Fluks Magnetik Konstan." },
  { "en": "Apa Kelemahan V/f Control?", "id": "Respon Torsi Lambat Kecepatan Rendah." },
  { "en": "Apa Itu Slip Compensation?", "id": "Menambah Frekuensi Saat Beban Naik." },
  { "en": "Apa Itu Dynamic Braking Resistor?", "id": "Membuang Energi Pengereman Jadi Panas." },
  { "en": "Apa Fungsi DC Injection Braking?", "id": "Menghentikan Putaran Motor Dengan Cepat." },
  { "en": "Apa Fungsi Jembatan Schering?", "id": "Mengukur Kapasitansi Dan Tan Delta." },
  { "en": "Apa Fungsi Jembatan Hay?", "id": "Mengukur Induktansi Q Tinggi." },
  { "en": "Apa Fungsi Jembatan Maxwell?", "id": "Mengukur Induktansi Q Rendah." },
  { "en": "Apa Fungsi Jembatan Kelvin Double?", "id": "Mengukur Resistansi Sangat Rendah." },
  { "en": "Apa Penyebab Kesalahan Sistematis?", "id": "Cacat Alat Atau Metode Salah." },
  { "en": "Apa Itu Standing Wave Ratio?", "id": "Rasio Tegangan Maksimum Dan Minimum." },
  { "en": "Apa Nilai SWR Ideal?", "id": "1 Banding 1." },
  { "en": "Apa Itu Return Loss 20dB?", "id": "Sinyal Terpantul Sangat Kecil." },
  { "en": "Apa Itu Isotropic Antenna Gain?", "id": "0 dBi." },
  { "en": "Apa Itu Dipole Antenna Gain?", "id": "2.15 dBi." },
  { "en": "Apa Kepanjangan EIRP Telekomunikasi?", "id": "Effective Isotropic Radiated Power." },
  { "en": "Apa Rumus EIRP?", "id": "EIRP = Pt + Gt - Lt." },
  { "en": "Apa Itu Gray Code 2 Bit?", "id": "00, 01, 11, 10." },
  { "en": "Apa Fungsi Priority Encoder?", "id": "Mengkodekan Input Prioritas Tertinggi." },
  { "en": "Apa Itu Ring Counter?", "id": "Data Bergeser Memutar Kembali." },
  { "en": "Apa Itu Johnson Counter?", "id": "Ring Counter Dengan Inversi Umpan Balik." },
  { "en": "Apa Output Johnson Counter 4 Bit?", "id": "8 Keadaan Berbeda." },
  { "en": "Apa Itu HASL Pada PCB?", "id": "Hot Air Solder Leveling." },
  { "en": "Apa Itu ENIG Pada PCB?", "id": "Electroless Nickel Immersion Gold." },
  { "en": "Apa Kelebihan ENIG Dibanding HASL?", "id": "Permukaan Lebih Rata Dan Tahan Oksidasi." },
  { "en": "Apa Itu FR4 Pada PCB?", "id": "Bahan Substrat Fiber Glass Epoxy." },
  { "en": "Apa Konstanta Dielektrik FR4?", "id": "Sekitar 4.4." },
  { "en": "Apa Itu Arc Flash Boundary?", "id": "Batas Aman Tanpa APD Khusus." },
  { "en": "Apa Itu IP20 Protection?", "id": "Tahan Sentuhan Jari Tidak Tahan Air." },
  { "en": "Apa Itu IP54 Protection?", "id": "Tahan Debu Dan Cipratan Air." },
  { "en": "Apa Itu IP65 Protection?", "id": "Tahan Debu Dan Semprotan Air." },
  { "en": "Apa Itu IP68 Protection?", "id": "Tahan Rendaman Air Terus Menerus." },
  { "en": "Apa Itu Peukert Exponent?", "id": "Konstanta Efisiensi Baterai Lead Acid." },
  { "en": "Apa Itu Sulfasi Pada Aki?", "id": "Kristal Timbal Sulfat Mengeras." },
  { "en": "Apa Cara Mengatasi Sulfasi Ringan?", "id": "Desulfator Atau Pulse Charging." },
  { "en": "Apa Rumus Energi Kapasitor C?", "id": "E = 0.5 x C x V^2." },
  { "en": "Apa Rumus Energi Induktor L?", "id": "E = 0.5 x L x I^2." },
  { "en": "Apa Rumus Frekuensi Sudut Resonansi?", "id": "ω0 = 1 / √(L x C)." },
  { "en": "Apa Rumus Faktor Daya Tanpa Cos?", "id": "PF = P / √(P^2 + Q^2)." },
  { "en": "Apa Rumus Arus Short Circuit Trafo?", "id": "Isc = In / Z%." },
  { "en": "Apa Itu Total Harmonic Distortion (THD)?", "id": "Cacat Sinyal Harmonisa Tambahan." },
  { "en": "Apa Itu Signal To Noise Ratio (SNR)?", "id": "Perbandingan Kekuatan Sinyal Dan Noise." },
  { "en": "Apa Satuan SNR Audio?", "id": "Decibel." },
  { "en": "Apa Itu Dynamic Range Audio?", "id": "Selisih Suara Terkeras Dan Terpelan." },
  { "en": "Apa Itu Clipping Pada Audio?", "id": "Puncak Gelombang Terpotong Datar." },
  { "en": "Apa Protokol Profibus DP?", "id": "Decentralized Peripherals Kecepatan Tinggi." },
  { "en": "Apa Protokol Profibus PA?", "id": "Process Automation Untuk Area Berbahaya." },
  { "en": "Apa Kecepatan Maksimum Profibus DP?", "id": "12 Megabit Per Detik." },
  { "en": "Apa Impedansi Kabel Profibus DP?", "id": "150 Ohm." },
  { "en": "Apa Itu AS-Interface (AS-i)?", "id": "Bus Sensor Aktuator Sederhana." },
  { "en": "Apa Sensor Suhu LM35?", "id": "Output Tegangan Linear Celsius." },
  { "en": "Apa Sensitivitas LM35?", "id": "10 milliVolt Per Derajat Celcius." },
  { "en": "Apa Sensor Suhu DS18B20?", "id": "Sensor Suhu Digital One Wire." },
  { "en": "Apa Itu MEMS Accelerometer?", "id": "Sensor Percepatan Mekanik Mikro." },
  { "en": "Apa Prinsip Kerja LVDT?", "id": "Induksi Elektromagnetik Posisi Linear." },
  { "en": "Apa Itu Regenerative Braking?", "id": "Mengubah Energi Gerak Jadi Listrik." },
  { "en": "Apa Konektor CHAdeMO?", "id": "Standar Fast Charging DC Jepang." },
  { "en": "Apa Konektor CCS2?", "id": "Standar Fast Charging DC Eropa." },
  { "en": "Apa Tegangan Baterai Mobil Listrik?", "id": "400 Volt Atau 800 Volt." },
  { "en": "Apa Fungsi OBC (On Board Charger)?", "id": "Mengisi Baterai Dari Sumber AC." },
  { "en": "Apa Itu Mesh Analysis?", "id": "Analisis Arus Loop Tertutup." },
  { "en": "Apa Itu Nodal Analysis?", "id": "Analisis Tegangan Titik Simpul." },
  { "en": "Apa Hukum Kirchoff Arus (KCL)?", "id": "ΣI masuk = ΣI keluar." },
  { "en": "Apa Hukum Kirchoff Tegangan (KVL)?", "id": "ΣV loop = 0." },
  { "en": "Apa Itu Sumber Tak Bebas?", "id": "Nilai Tergantung Variabel Lain." },
  { "en": "Apa Satuan Efikasi Cahaya?", "id": "Lumen Per Watt." },
  { "en": "Apa Itu Ballast Elektronik?", "id": "Pengendali Lampu Fluoresen Frekuensi Tinggi." },
  { "en": "Apa Kelebihan Lampu LED?", "id": "Efisiensi Tinggi Umur Panjang." },
  { "en": "Apa Itu Driver LED Constant Current?", "id": "Menjaga Arus LED Tetap Stabil." },
  { "en": "Apa Itu Driver LED Constant Voltage?", "id": "Menjaga Tegangan Output Stabil." },
  { "en": "Apa Itu Bahan Dielektrik?", "id": "Isolator Yang Dapat Terpolarisasi." },
  { "en": "Apa Itu Breakdown Strength?", "id": "Kekuatan Medan Listrik Maksimum." },
  { "en": "Apa Itu Curie Temperature?", "id": "Suhu Hilangnya Sifat Ferromagnetik." },
  { "en": "Apa Itu Bahan Piezoelektrik?", "id": "Menghasilkan Listrik Saat Ditekan." },
  { "en": "Apa Contoh Bahan Piezoelektrik?", "id": "Kuarsa Dan Keramik PZT." },
  { "en": "Apa Fungsi ADC SAR?", "id": "Konversi Analog Digital Successive Approximation." },
  { "en": "Apa Itu Brown Out Detector (BOD)?", "id": "Reset Saat Tegangan Suplai Turun." },
  { "en": "Apa Itu Power On Reset (POR)?", "id": "Reset Saat Daya Pertama Masuk." },
  { "en": "Apa Itu Sleep Mode Mikrokontroler?", "id": "Mode Hemat Daya CPU Mati." },
  { "en": "Apa Itu Deep Sleep Mode?", "id": "Hemat Daya Ekstrem Jam Mati." },
  { "en": "Apa Kepanjangan VRLA Battery?", "id": "Valve Regulated Lead Acid." },
  { "en": "Apa Baterai Gel?", "id": "Elektrolit Asam Dicampur Silika." },
  { "en": "Apa Kelebihan Baterai Gel?", "id": "Tahan Guncangan Dan Deep Cycle." },
  { "en": "Apa Itu CCA Aki Mobil?", "id": "Cold Cranking Amps." },
  { "en": "Apa Arti CCA 500?", "id": "500 Ampere Saat Suhu Dingin." },
  { "en": "Apa Itu Noise Figure?", "id": "Rasio SNR Input Dan Output." },
  { "en": "Apa Satuan Noise Figure?", "id": "Decibel." },
  { "en": "Apa Itu Low Noise Amplifier (LNA)?", "id": "Penguat Sinyal Lemah Noise Rendah." },
  { "en": "Apa Posisi LNA Pada Receiver?", "id": "Di Depan Dekat Antena." },
  { "en": "Apa Itu Power Amplifier (PA)?", "id": "Penguat Daya Sinyal Transmisi." },
  { "en": "Apa Kelas Power Amplifier Efisiensi Tinggi?", "id": "Kelas C Atau Kelas E." },
  { "en": "Apa Itu Intermodulation Distortion (IMD)?", "id": "Munculnya Frekuensi Baru Akibat Non-Linearitas." },
  { "en": "Apa Itu Third Order Intercept Point?", "id": "Titik Ukur Linearitas Penguat RF." },
  { "en": "Apa Itu Image Frequency?", "id": "Frekuensi Cermin Pengganggu Mixer." },
  { "en": "Apa Fungsi Image Rejection Filter?", "id": "Membuang Frekuensi Image Sebelum Mixer." },
  { "en": "Apa Itu Direct Conversion Receiver?", "id": "RF Langsung Turun Ke Baseband." },
  { "en": "Apa Nama Lain Direct Conversion?", "id": "Zero IF Receiver." },
  { "en": "Apa Itu Clock Skew?", "id": "Beda Waktu Tiba Sinyal Clock." },
  { "en": "Apa Itu Setup Time Flip-Flop?", "id": "Waktu Data Stabil Sebelum Clock." },
  { "en": "Apa Itu Hold Time Flip-Flop?", "id": "Waktu Data Stabil Setelah Clock." },
  { "en": "Apa Akibat Pelanggaran Setup Time?", "id": "Metastabilitas Output Flip-Flop." },
  { "en": "Apa Itu Metastabilitas?", "id": "Output Tidak Jelas 0 Atau 1." },
  { "en": "Apa Fungsi Synchronizer Flip-Flop?", "id": "Mencegah Metastabilitas Antar Domain Clock." },
  { "en": "Apa Itu Cross Domain Clocking?", "id": "Perpindahan Data Antar Frekuensi Beda." },
  { "en": "Apa Fungsi FIFO Buffer?", "id": "Penampung Data Antara Dua Sistem." },
  { "en": "Apa Kepanjangan FIFO?", "id": "First In First Out." },
  { "en": "Apa Kepanjangan LIFO?", "id": "Last In First Out." },
  { "en": "Apa Struktur Data Stack Menggunakan?", "id": "LIFO." },
  { "en": "Apa Struktur Data Queue Menggunakan?", "id": "FIFO." },
  { "en": "Apa Itu Gray Code 3 Bit?", "id": "000, 001, 011, 010, 110." },
  { "en": "Apa Fungsi Karnaugh Map 5 Variabel?", "id": "Menyederhanakan Logika 32 Kemungkinan." },
  { "en": "Apa Itu Static Hazard?", "id": "Glitch Sesaat Pada Output Stabil." },
  { "en": "Apa Itu Dynamic Hazard?", "id": "Glitch Berulang Saat Transisi Output." },
  { "en": "Apa Fungsi Pull Up Resistor?", "id": "Menjaga Logika High Saat Floating." },
  { "en": "Apa Fungsi Pull Down Resistor?", "id": "Menjaga Logika Low Saat Floating." },
  { "en": "Apa Nilai Umum Pull Up Resistor?", "id": "4.7k Hingga 10k Ohm." },
  { "en": "Apa Itu Open Collector Output?", "id": "Output Mengambang Perlu Pull Up." },
  { "en": "Apa Keuntungan Open Collector?", "id": "Bisa Menggerakkan Beban Tegangan Beda." },
  { "en": "Apa Itu Wired-AND Connection?", "id": "Menghubungkan Output Open Collector Bersama." },
  { "en": "Apa Itu Schmitt Trigger Input?", "id": "Input Dengan Histeresis Anti Noise." },
  { "en": "Apa Simbol Schmitt Trigger?", "id": "Kotak Dengan Tanda Histeresis." },
  { "en": "Apa Itu Ground Bounce?", "id": "Tegangan Ground Naik Sesaat." },
  { "en": "Apa Penyebab Ground Bounce?", "id": "Switching Cepat Arus Besar." },
  { "en": "Apa Solusi Ground Bounce?", "id": "Kapasitor Decoupling Dan Jalur Lebar." },
  { "en": "Apa Itu Crosstalk Near End (NEXT)?", "id": "Gangguan Sinyal Di Ujung Pengirim." },
  { "en": "Apa Itu Crosstalk Far End (FEXT)?", "id": "Gangguan Sinyal Di Ujung Penerima." },
  { "en": "Apa Itu Eye Diagram?", "id": "Pola Visual Kualitas Sinyal Digital." },
  { "en": "Apa Arti Mata Terbuka Eye Diagram?", "id": "Sinyal Bagus Minim Noise Jitter." },
  { "en": "Apa Arti Mata Tertutup Eye Diagram?", "id": "Sinyal Buruk Banyak Error." },
  { "en": "Apa Itu Bit Error Rate Tester?", "id": "Alat Ukur Tingkat Kesalahan Bit." },
  { "en": "Apa Itu Protocol Analyzer?", "id": "Alat Menganalisis Paket Data Komunikasi." },
  { "en": "Apa Fungsi Sniffer Jaringan?", "id": "Menangkap Paket Data Yang Lewat." },
  { "en": "Apa Itu Promiscuous Mode?", "id": "Menerima Semua Paket Tanpa Filter." },
  { "en": "Apa Itu Full Wave Bridge Rectifier?", "id": "Penyearah Gelombang Penuh 4 Dioda." },
  { "en": "Apa Itu Center Tap Rectifier?", "id": "Penyearah Gelombang Penuh 2 Dioda." },
  { "en": "Apa Syarat Trafo Center Tap?", "id": "Memiliki Terminal Tengah Sekunder." },
  { "en": "Apa Tegangan Balik Puncak Bridge?", "id": "PIV = Vp." },
  { "en": "Apa Tegangan Balik Puncak Center Tap?", "id": "PIV = 2 x Vp." },
  { "en": "Apa Rumus Tegangan Ripple?", "id": "Vr = I / (f x C)." },
  { "en": "Apa Cara Memperkecil Ripple Tegangan?", "id": "Memperbesar Nilai Kapasitor Filter." },
  { "en": "Apa Itu Bleeder Resistor?", "id": "Pengosong Muatan Kapasitor Saat Mati." },
  { "en": "Apa Fungsi NTC Inrush Limiter?", "id": "Membatasi Arus Start Power Supply." },
  { "en": "Apa Posisi Pasang NTC Inrush?", "id": "Seri Dengan Input AC." },
  { "en": "Apa Itu Galvanic Isolation Trafo?", "id": "Primer Dan Sekunder Terpisah Listrik." },
  { "en": "Apa Itu Coupling Coefficient K?", "id": "Efisiensi Transfer Fluks Antar Lilitan." },
  { "en": "Apa Nilai K Trafo Ideal?", "id": "Satu." },
  { "en": "Apa Itu Leakage Inductance?", "id": "Fluks Yang Tidak Memotong Sekunder." },
  { "en": "Apa Akibat Leakage Inductance?", "id": "Spike Tegangan Pada Sakelar Switching." },
  { "en": "Apa Itu Flyback Snubber?", "id": "Pelindung MOSFET Dari Spike Flyback." },
  { "en": "Apa Komponen RCD Snubber?", "id": "Resistor, Capacitor, Dan Diode." },
  { "en": "Apa Itu Quasi Resonant Switching?", "id": "Switching Saat Gelombang Lembah Tegangan." },
  { "en": "Apa Keuntungan Quasi Resonant?", "id": "Efisiensi Lebih Tinggi Dari PWM." },
  { "en": "Apa Itu Synchronous Rectification?", "id": "Mengganti Dioda Output Dengan MOSFET." },
  { "en": "Apa Keuntungan Synchronous Rectification?", "id": "Drop Tegangan Rendah Efisiensi Tinggi." },
  { "en": "Apa Itu Power Factor Leading?", "id": "Beban Bersifat Kapasitif." },
  { "en": "Apa Itu Power Factor Lagging?", "id": "Beban Bersifat Induktif." },
  { "en": "Apa Itu Power Factor Unity?", "id": "Beban Resistif Murni Bernilai Satu." },
  { "en": "Apa Rumus Segitiga Daya S?", "id": "S = √(P^2 + Q^2)." },
  { "en": "Apa Satuan Konduktivitas Termal?", "id": "Watt Per Meter Kelvin." },
  { "en": "Apa Bahan Pendingin Terbaik Non Logam?", "id": "Berlian Atau Diamond." },
  { "en": "Apa Bahan Pendingin Logam Terbaik?", "id": "Perak." },
  { "en": "Apa Bahan Pendingin Heatsink Umum?", "id": "Aluminium." },
  { "en": "Apa Itu Thermal Paste Keramik?", "id": "Pasta Putih Berbasis Oksida Logam." },
  { "en": "Apa Itu Thermal Paste Logam Cair?", "id": "Berbasis Gallium Sangat Konduktif." },
  { "en": "Apa Bahaya Thermal Paste Logam Cair?", "id": "Menghantar Listrik Dan Korosif Aluminium." },
  { "en": "Apa Itu Motor Servo AC?", "id": "Motor Sinkron Dengan Feedback Encoder." },
  { "en": "Apa Itu Motor Stepper Unipolar?", "id": "Memiliki Lilitan Center Tap 5/6 Kabel." },
  { "en": "Apa Itu Motor Stepper Bipolar?", "id": "Memiliki Dua Lilitan Terpisah 4 Kabel." },
  { "en": "Apa Driver Motor Stepper Populer?", "id": "A4988 Atau DRV8825." },
  { "en": "Apa Itu Microstepping?", "id": "Membagi Langkah Motor Jadi Halus." },
  { "en": "Apa Keuntungan Microstepping?", "id": "Gerakan Halus Dan Resonansi Berkurang." },
  { "en": "Apa Itu Holding Torque Stepper?", "id": "Torsi Menahan Posisi Saat Diam." },
  { "en": "Apa Itu Detent Torque?", "id": "Torsi Tahanan Saat Motor Mati." },
  { "en": "Apa Itu Back EMF Motor?", "id": "Tegangan Lawan Akibat Putaran Motor." },
  { "en": "Apa Rumus Tegangan Motor DC?", "id": "V = (I x R) + EMF." },
  { "en": "Apa Itu Konstanta Kecepatan Kv Motor?", "id": "RPM Per Volt." },
  { "en": "Apa Itu Konstanta Torsi Kt Motor?", "id": "Torsi Per Ampere." },
  { "en": "Apa Hubungan Kv Dan Kt?", "id": "Berbanding Terbalik." },
  { "en": "Apa Itu Field Weakening Motor?", "id": "Mengurangi Fluks Untuk Kecepatan Tinggi." },
  { "en": "Apa Itu Regenerative Drive?", "id": "Mengembalikan Energi Pengereman Ke Jaringan." },
  { "en": "Apa Itu 4 Quadrant Drive?", "id": "Bisa Maju Mundur Dan Pengereman." },
  { "en": "Apa Itu Slip Ring Motor Induksi?", "id": "Rotor Belitan Dengan Cincin Geser." },
  { "en": "Apa Fungsi External Resistor Slip Ring?", "id": "Menambah Torsi Awal Motor WRIM." },
  { "en": "Apa Kepanjangan WRIM?", "id": "Wound Rotor Induction Motor." },
  { "en": "Apa Itu Squirrel Cage Rotor?", "id": "Rotor Sangkar Tupai Batang Tembaga." },
  { "en": "Apa Kode ANSI Device 86?", "id": "Lockout Relay." },
  { "en": "Apa Fungsi Lockout Relay?", "id": "Mengunci Sistem Setelah Trip Gangguan." },
  { "en": "Apa Kode ANSI Device 25?", "id": "Synchronizing Check Relay." },
  { "en": "Apa Fungsi Synchronizing Check Relay?", "id": "Memastikan Kesamaan Fasa Sebelum Paralel." },
  { "en": "Apa Kode ANSI Device 52?", "id": "AC Circuit Breaker." },
  { "en": "Apa Kode ANSI Device 32?", "id": "Directional Power Relay." },
  { "en": "Apa Kode ANSI Device 40?", "id": "Loss Of Field Relay." },
  { "en": "Apa Kode ANSI Device 46?", "id": "Reverse Phase Atau Phase Balance." },
  { "en": "Apa Fungsi Relay Buchholz Trafo?", "id": "Deteksi Gas Akibat Arus Pendek." },
  { "en": "Apa Itu Constellation Diagram?", "id": "Representasi Visual Modulasi Digital." },
  { "en": "Apa Itu QPSK (Quadrature Phase Shift Keying)?", "id": "Modulasi Fasa Empat Simbol." },
  { "en": "Apa Jumlah Bit Per Simbol QPSK?", "id": "Dua Bit." },
  { "en": "Apa Itu 16-QAM?", "id": "Modulasi Amplitudo Fasa 16 Titik." },
  { "en": "Apa Jumlah Bit Per Simbol 16-QAM?", "id": "Empat Bit." },
  { "en": "Apa Keuntungan Modulasi OFDM?", "id": "Tahan Terhadap Multipath Fading." },
  { "en": "Apa Kepanjangan OFDM (Orthogonal Frequency Division)?", "id": "Orthogonal Frequency Division Multiplexing." },
  { "en": "Apa Itu Guard Interval OFDM?", "id": "Jeda Waktu Mencegah Interfensi Simbol." },
  { "en": "Apa Itu Bit Rate?", "id": "Jumlah Bit Terkirim Per Detik." },
  { "en": "Apa Itu Symbol Rate?", "id": "Jumlah Perubahan Sinyal Per Detik." },
  { "en": "Apa Hubungan Bit Rate Dan Baud Rate?", "id": "Bit Rate = Baud Rate x Bit/Simbol." },
  { "en": "Apa Itu Fermi Level Semikonduktor?", "id": "Tingkat Energi Probabilitas Setengah." },
  { "en": "Apa Itu Pita Valensi?", "id": "Pita Energi Elektron Terikat Atom." },
  { "en": "Apa Itu Pita Konduksi?", "id": "Pita Energi Elektron Bebas Bergerak." },
  { "en": "Apa Itu Band Gap Energy?", "id": "Celah Energi Antara Valensi Konduksi." },
  { "en": "Apa Jenis Band Gap Silikon?", "id": "Indirect Band Gap." },
  { "en": "Apa Jenis Band Gap Gallium Arsenide?", "id": "Direct Band Gap." },
  { "en": "Apa Kelebihan Direct Band Gap?", "id": "Efisien Memancarkan Cahaya LED." },
  { "en": "Apa Itu Schottky Barrier?", "id": "Sambungan Logam Dan Semikonduktor." },
  { "en": "Apa Itu Ohmic Contact?", "id": "Sambungan Resistansi Rendah Logam Semikonduktor." },
  { "en": "Apa Itu Rangkaian Clapp Oscillator?", "id": "Variasi Colpitts Dengan Kapasitor Tambahan." },
  { "en": "Apa Kelebihan Osilator Clapp?", "id": "Stabilitas Frekuensi Lebih Baik." },
  { "en": "Apa Itu Armstrong Oscillator?", "id": "Osilator Menggunakan Trafo Umpan Balik." },
  { "en": "Apa Nama Lain Armstrong Oscillator?", "id": "Tickler Coil Oscillator." },
  { "en": "Apa Itu Relaxation Oscillator?", "id": "Osilator Non Sinusoidal Kapasitor Resistor." },
  { "en": "Apa Bentuk Gelombang Relaxation Oscillator?", "id": "Gigi Gergaji Atau Segitiga." },
  { "en": "Apa Itu VCO (Voltage Controlled Oscillator)?", "id": "Frekuensi Output Dikendalikan Tegangan Input." },
  { "en": "Apa Itu Crystal Oven (OCXO)?", "id": "Osilator Kristal Pemanas Suhu Stabil." },
  { "en": "Apa Kelebihan OCXO?", "id": "Akurasi Frekuensi Sangat Tinggi." },
  { "en": "Apa Kepanjangan TCXO?", "id": "Temperature Compensated Crystal Oscillator." },
  { "en": "Apa Rumus Arus Kapasitor I?", "id": "I = C x (dV / dt)." },
  { "en": "Apa Rumus Tegangan Induktor V?", "id": "V = L x (dI / dt)." },
  { "en": "Apa Rumus Konstanta Waktu LR?", "id": "τ = L / R." },
  { "en": "Apa Rumus Frekuensi Cutoff High Pass?", "id": "fc = 1 / (2 x π x R x C)." },
  { "en": "Apa Rumus Tegangan Efektif Gelombang Kotak?", "id": "Vrms = Vp." },
  { "en": "Apa Rumus Tegangan Rata-Rata Gelombang Kotak?", "id": "Vavg = Vp x DutyCycle." },
  { "en": "Apa Itu Load Factor Listrik?", "id": "Rasio Beban Rata-Rata Dan Puncak." },
  { "en": "Apa Rumus Load Factor?", "id": "LF = Pavg / Ppeak." },
  { "en": "Apa Itu Diversity Factor?", "id": "Rasio Jumlah Beban Maksimum Dan Gabungan." },
  { "en": "Apa Nilai Diversity Factor?", "id": "Selalu Lebih Besar Dari Satu." },
  { "en": "Apa Itu Demand Factor?", "id": "Rasio Beban Maksimum Dan Terpasang." },
  { "en": "Apa Nilai Demand Factor?", "id": "Selalu Kurang Dari Satu." },
  { "en": "Apa Itu Coincidence Factor?", "id": "Kebalikan Dari Diversity Factor." },
  { "en": "Apa Fungsi Kapasitor Coupling Audio?", "id": "Meneruskan Sinyal AC Memblokir DC." },
  { "en": "Apa Itu DC Offset?", "id": "Pergeseran Tegangan Sinyal Dari Nol." },
  { "en": "Apa Bahaya DC Offset Pada Speaker?", "id": "Memanaskan Voice Coil Speaker." },
  { "en": "Apa Itu Speaker Impedance Curve?", "id": "Grafik Impedansi Terhadap Frekuensi." },
  { "en": "Apa Itu Resonansi Frekuensi Speaker Fs?", "id": "Frekuensi Resonansi Udara Bebas Driver." },
  { "en": "Apa Itu Qts Speaker?", "id": "Total Quality Factor Driver Speaker." },
  { "en": "Apa Itu Vas Speaker?", "id": "Volume Ekuivalen Kelenturan Suspensi." },
  { "en": "Apa Itu Box Speaker Sealed?", "id": "Kotak Tertutup Rapat Udara." },
  { "en": "Apa Itu Box Speaker Ported?", "id": "Kotak Dengan Lubang Angin Bass." },
  { "en": "Apa Itu Kabel Coaxial RG-59?", "id": "Kabel CCTV Impedansi 75 Ohm." },
  { "en": "Apa Itu Kabel Coaxial RG-6?", "id": "Kabel Antena TV Dan Satelit." },
  { "en": "Apa Itu Kabel Twin Lead?", "id": "Kabel Pita Antena TV Lama." },
  { "en": "Apa Impedansi Kabel Twin Lead?", "id": "300 Ohm." },
  { "en": "Apa Itu Balun 4:1?", "id": "Penyesuai Impedansi 300 Ke 75 Ohm." },
  { "en": "Apa Fungsi Ferrite Core Kabel?", "id": "Menghilangkan Noise Frekuensi Tinggi." },
  { "en": "Apa Itu Common Mode Noise?", "id": "Gangguan Sama Pada Kedua Kabel." },
  { "en": "Apa Itu Differential Mode Noise?", "id": "Gangguan Beda Fasa Antar Kabel." },
  { "en": "Apa Fungsi Common Mode Choke?", "id": "Meredam Common Mode Noise." },
  { "en": "Apa Kepanjangan VLSI?", "id": "Very Large Scale Integration." },
  { "en": "Apa Kepanjangan ULSI?", "id": "Ultra Large Scale Integration." },
  { "en": "Apa Itu Wafer Dicing?", "id": "Pemotongan Wafer Silikon Menjadi Chip." },
  { "en": "Apa Itu Wire Bonding?", "id": "Penyambungan Kaki Chip Ke Kemasan." },
  { "en": "Apa Bahan Kabel Wire Bonding?", "id": "Emas Atau Aluminium." },
  { "en": "Apa Itu Encapsulation IC?", "id": "Pembungkusan Chip Dengan Plastik Hitam." },
  { "en": "Apa Kepanjangan DIP IC?", "id": "Dual Inline Package." },
  { "en": "Apa Kepanjangan SOIC IC?", "id": "Small Outline Integrated Circuit." },
  { "en": "Apa Kepanjangan QFP IC?", "id": "Quad Flat Package." },
  { "en": "Apa Kepanjangan BGA IC?", "id": "Ball Grid Array." },
  { "en": "Apa Itu Hot Air Rework Station?", "id": "Alat Solder Uap Untuk SMD." },
  { "en": "Apa Fungsi Kapton Tape?", "id": "Isolasi Tahan Panas Tinggi." },
  { "en": "Apa Warna Kapton Tape?", "id": "Kuning Keemasan Transparan." },
  { "en": "Apa Itu Multilayer Ceramic Capacitor (MLCC)?", "id": "Kapasitor Keramik Berlapis Kecil." },
  { "en": "Apa Kode Dielektrik Stabil Suhu?", "id": "C0G Atau NP0." },
  { "en": "Apa Kode Dielektrik Kapasitas Tinggi?", "id": "X7R Atau X5R." },
  { "en": "Apa Kelemahan Kapasitor X7R?", "id": "Nilai Berubah Terhadap Suhu Tegangan." },
  { "en": "Apa Itu Tantalum Capacitor?", "id": "Kapasitor Elektrolit Ukuran Kecil Stabil." },
  { "en": "Apa Bahaya Kapasitor Tantalum?", "id": "Meledak Jika Tegangan Terbalik." },
  { "en": "Apa Itu Supercapacitor?", "id": "Kapasitor Kapasitas Sangat Besar Farad." },
  { "en": "Apa Aplikasi Supercapacitor?", "id": "Backup Daya Dan Regenerative Braking." },
  { "en": "Apa Itu Voltage Droop?", "id": "Tegangan Turun Saat Beban Mendadak." },
  { "en": "Apa Itu Load Regulation?", "id": "Kestabilan Tegangan Terhadap Perubahan Beban." },
  { "en": "Apa Itu Line Regulation?", "id": "Kestabilan Tegangan Terhadap Input Suplai." },
  { "en": "Apa Itu Ripple Rejection Ratio?", "id": "Kemampuan Menekan Noise Input AC." },
  { "en": "Apa Simbol PSRR Op-Amp?", "id": "Power Supply Rejection Ratio." },
  { "en": "Apa Itu Crowbar Circuit?", "id": "Pengaman Overvoltage Dengan Hubung Singkat." },
  { "en": "Apa Komponen Utama Crowbar?", "id": "Thyristor Atau SCR." },
  { "en": "Apa Itu Clamp Circuit?", "id": "Membatasi Tegangan Di Level Tertentu." },
  { "en": "Apa Komponen Utama Clamp?", "id": "Dioda Zener." },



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
