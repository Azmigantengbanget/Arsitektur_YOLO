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


  { "en": "YOLO singkatan dari apa?", "id": "You Only Look Once." },
  { "en": "YOLO untuk tugas apa?", "id": "Deteksi objek secara real-time." },
  { "en": "Siapa pencipta asli YOLO?", "id": "Joseph Redmon, Ali Farhadi." },
  { "en": "YOLO pertama dirilis tahun?", "id": "Tahun 2016." },
  { "en": "Pendekatan YOLO disebut apa?", "id": "Masalah regresi tunggal." },
  { "en": "Apa beda YOLO & R-CNN?", "id": "YOLO jauh lebih cepat." },
  { "en": "Bagaimana YOLO memproses gambar?", "id": "Sebagai satu jaringan tunggal." },
  { "en": "Konsep dasar YOLO?", "id": "Membagi gambar menjadi grid." },
  { "en": "Apa itu grid cell?", "id": "Bagian dari gambar grid." },
  { "en": "Setiap grid cell memprediksi?", "id": "Bounding box dan probabilitas kelas." },
  { "en": "Apa itu bounding box?", "id": "Kotak pembatas di sekitar objek." },
  { "en": "Bounding box punya parameter apa?", "id": "x, y, w, h, confidence." },
  { "en": "Apa arti 'x' dan 'y'?", "id": "Koordinat pusat bounding box." },
  { "en": "Apa arti 'w' dan 'h'?", "id": "Lebar dan tinggi bounding box." },
  { "en": "Apa itu confidence score?", "id": "Keyakinan adanya objek dalam kotak." },
  { "en": "Confidence score dihitung dari?", "id": "Pr(Objek) * IoU." },
  { "en": "Apa itu IoU?", "id": "Intersection over Union." },
  { "en": "IoU mengukur apa?", "id": "Tumpang tindih dua kotak." },
  { "en": "Apa itu class probability?", "id": "Probabilitas objek untuk setiap kelas." },
  { "en": "Arsitektur dasar YOLOv1?", "id": "Terinspirasi dari GoogLeNet." },
  { "en": "Berapa layer konvolusi YOLOv1?", "id": "24 layer konvolusi." },
  { "en": "Berapa fully connected layer?", "id": "Dua fully connected layer." },
  { "en": "Ukuran input gambar YOLOv1?", "id": "448x448 piksel." },
  { "en": "Ukuran grid output YOLOv1?", "id": "7x7 grid." },
  { "en": "Berapa bounding box per grid?", "id": "Dua bounding box." },
  { "en": "Dataset pelatihan utama YOLOv1?", "id": "PASCAL VOC." },
  { "en": "Kelemahan utama YOLOv1?", "id": "Sulit deteksi objek kecil." },
  { "en": "Mengapa sulit deteksi objek kecil?", "id": "Satu grid hanya satu kelas." },
  { "en": "Masalah lain YOLOv1?", "id": "Tingkat kesalahan lokalisasi tinggi." },
  { "en": "Apa itu Non-Maximal Suppression?", "id": "Menghapus kotak prediksi ganda." },
  { "en": "Kapan NMS digunakan?", "id": "Tahap post-processing." },
  { "en": "Peningkatan utama di YOLOv2?", "id": "Lebih baik, cepat, kuat." },
  { "en": "YOLOv2 juga dikenal sebagai?", "id": "YOLO9000." },
  { "en": "Kenapa disebut YOLO9000?", "id": "Mendeteksi lebih dari 9000 kelas." },
  { "en": "Teknik baru di YOLOv2?", "id": "Batch Normalization, Anchor Boxes." },
  { "en": "Apa fungsi Batch Normalization?", "id": "Menstabilkan dan mempercepat training." },
  { "en": "Backbone YOLOv2 namanya apa?", "id": "Darknet-19." },
  { "en": "Berapa layer di Darknet-19?", "id": "19 layer konvolusi." },
  { "en": "Apa itu Anchor Boxes?", "id": "Kotak prior dengan bentuk tertentu." },
  { "en": "Bagaimana Anchor Box ditentukan?", "id": "Menggunakan k-means clustering." },
  { "en": "Fungsi Anchor Boxes?", "id": "Memudahkan prediksi bentuk objek." },
  { "en": "Apa itu Dimension Clusters?", "id": "Proses clustering untuk anchor box." },
  { "en": "Apa itu Direct Location Prediction?", "id": "Memprediksi lokasi relatif ke grid." },
  { "en": "Fitur baru lain YOLOv2?", "id": "Passthrough layer untuk fitur." },
  { "en": "Apa itu Multi-Scale Training?", "id": "Melatih dengan berbagai ukuran gambar." },
  { "en": "Tujuan Multi-Scale Training?", "id": "Membuat model lebih robust." },
  { "en": "Peningkatan utama YOLOv3?", "id": "Deteksi objek berbagai skala." },
  { "en": "Backbone YOLOv3 namanya apa?", "id": "Darknet-53." },
  { "en": "Berapa layer di Darknet-53?", "id": "53 layer konvolusi." },
  { "en": "Kelebihan Darknet-53?", "id": "Lebih akurat dan lebih kuat." },
  { "en": "Bagaimana YOLOv3 deteksi skala?", "id": "Prediksi pada tiga level berbeda." },
  { "en": "Konsep deteksi multi-skala?", "id": "Mirip Feature Pyramid Network (FPN)." },
  { "en": "Berapa anchor box YOLOv3?", "id": "Total sembilan anchor box." },
  { "en": "Distribusi anchor box YOLOv3?", "id": "Tiga anchor untuk setiap skala." },
  { "en": "Fungsi loss klasifikasi YOLOv3?", "id": "Binary cross-entropy." },
  { "en": "Mengapa binary cross-entropy?", "id": "Mengatasi kelas yang tumpang tindih." },
  { "en": "Perbaikan YOLOv3 dari v2?", "id": "Lebih baik deteksi objek kecil." },
  { "en": "Siapa pengembang YOLOv4?", "id": "Alexey Bochkovskiy dan lainnya." },
  { "en": "Tujuan utama YOLOv4?", "id": "Optimal untuk sistem produksi." },
  { "en": "Struktur arsitektur YOLOv4?", "id": "Backbone, Neck, dan Head." },
  { "en": "Backbone YOLOv4 namanya apa?", "id": "CSPDarknet53." },
  { "en": "Apa itu CSPNet?", "id": "Cross Stage Partial Network." },
  { "en": "Fungsi CSPNet?", "id": "Mengurangi beban komputasi." },
  { "en": "Bagian 'Neck' di YOLOv4?", "id": "SPP dan PANet." },
  { "en": "Apa itu SPP?", "id": "Spatial Pyramid Pooling." },
  { "en": "Fungsi SPP?", "id": "Meningkatkan receptive field." },
  { "en": "Apa itu PANet?", "id": "Path Aggregation Network." },
  { "en": "Fungsi PANet?", "id": "Memperkuat agregasi fitur." },
  { "en": "Bagian 'Head' di YOLOv4?", "id": "Head deteksi YOLOv3." },
  { "en": "Apa itu 'Bag of Freebies'?", "id": "Metode training tanpa biaya inferensi." },
  { "en": "Contoh 'Bag of Freebies'?", "id": "Augmentasi data CutMix, Mosaic." },
  { "en": "Apa itu 'Bag of Specials'?", "id": "Modul yang menambah sedikit biaya." },
  { "en": "Contoh 'Bag of Specials'?", "id": "Aktivasi Mish, SPP, SAM." },
  { "en": "Fungsi aktivasi YOLOv4?", "id": "Fungsi aktivasi Mish." },
  { "en": "Fungsi loss YOLOv4?", "id": "CIoU loss." },
  { "en": "Apa itu CIoU loss?", "id": "Complete Intersection over Union loss." },
  { "en": "Siapa pengembang YOLOv5?", "id": "Glenn Jocher dari Ultralytics." },
  { "en": "Kontroversi rilis YOLOv5?", "id": "Tidak ada paper, hanya kode." },
  { "en": "YOLOv5 diimplementasikan dengan?", "id": "Framework PyTorch." },
  { "en": "YOLO sebelumnya pakai framework?", "id": "Darknet C." },
  { "en": "Keuntungan YOLOv5 di PyTorch?", "id": "Mudah digunakan dan dikembangkan." },
  { "en": "Fitur baru di YOLOv5?", "id": "Auto-learning anchor boxes." },
  { "en": "YOLO termasuk detektor apa?", "id": "Detektor satu tahap (one-stage)." },
  { "en": "Apa itu detektor one-stage?", "id": "Deteksi dalam satu proses." },
  { "en": "Apa itu detektor two-stage?", "id": "Proposal wilayah lalu klasifikasi." },
  { "en": "Contoh detektor two-stage?", "id": "Keluarga R-CNN, Fast R-CNN." },
  { "en": "Keuntungan one-stage detector?", "id": "Sangat cepat, cocok untuk video." },
  { "en": "Kerugian one-stage detector?", "id": "Akurasi sedikit lebih rendah." },
  { "en": "Apa itu 'head' dalam YOLO?", "id": "Layer output untuk prediksi." },
  { "en": "Apa itu 'backbone'?", "id": "Ekstraktor fitur utama dari gambar." },
  { "en": "Apa itu 'neck'?", "id": "Penghubung backbone dan head." },
  { "en": "Fungsi 'neck' pada YOLO?", "id": "Mengumpulkan feature map." },
  { "en": "Apa itu data augmentation?", "id": "Memperbanyak variasi data latih." },
  { "en": "Contoh augmentasi data?", "id": "Rotasi, flip, perubahan warna." },
  { "en": "Apa itu Mosaic augmentation?", "id": "Menggabungkan empat gambar menjadi satu." },
  { "en": "YOLO cocok untuk aplikasi?", "id": "Mobil otonom, pengawasan video." },
  { "en": "Kerangka kerja (framework) YOLO?", "id": "Darknet, PyTorch, TensorFlow." },
  { "en": "YOLOv3 menggunakan berapa upsampling?", "id": "Dua layer upsampling." },
  { "en": "Apa itu leaky ReLU?", "id": "Varian dari fungsi aktivasi ReLU." },
  { "en": "Fungsi Leaky ReLU?", "id": "Mengatasi masalah 'dying ReLU'." },
  { "en": "Bagaimana YOLO prediksi bounding box?", "id": "Sebagai offset dari sel grid." },
  { "en": "Apa itu 'dying ReLU'?", "id": "Neuron menjadi tidak aktif permanen." },
  { "en": "YOLOv5 punya berapa varian?", "id": "Empat varian: s, m, l, x." },
  { "en": "Perbedaan varian YOLOv5?", "id": "Ukuran model dan kecepatan inferensi." },
  { "en": "YOLOv5s untuk apa?", "id": "Model terkecil, tercepat." },
  { "en": "YOLOv5x untuk apa?", "id": "Model terbesar, paling akurat." },
  { "en": "Siapa pengembang YOLOv6?", "id": "Meituan, perusahaan teknologi China." },
  { "en": "Fokus utama YOLOv6?", "id": "Efisiensi untuk aplikasi industri." },
  { "en": "Desain 'head' YOLOv6?", "id": "Decoupled Head." },
  { "en": "Apa itu Decoupled Head?", "id": "Memisahkan prediksi klasifikasi dan regresi." },
  { "en": "Keuntungan Decoupled Head?", "id": "Meningkatkan akurasi deteksi." },
  { "en": "Siapa pengembang YOLOv7?", "id": "Chien-Yao Wang, Alexey Bochkovskiy." },
  { "en": "Inovasi utama di YOLOv7?", "id": "Trainable 'bag-of-freebies'." },
  { "en": "Konsep arsitektur YOLOv7?", "id": "Extended Efficient Layer Aggregation Network." },
  { "en": "Singkatan E-ELAN?", "id": "Extended-ELAN." },
  { "en": "Siapa pengembang YOLOv8?", "id": "Ultralytics, pengembang YOLOv5." },
  { "en": "Fitur unggulan YOLOv8?", "id": "Bisa untuk deteksi, segmentasi, klasifikasi." },
  { "en": "Apakah YOLOv8 anchor-free?", "id": "Ya, YOLOv8 adalah anchor-free." },
  { "en": "Apa itu anchor-free?", "id": "Tidak menggunakan anchor box pre-defined." },
  { "en": "Keuntungan anchor-free?", "id": "Lebih sederhana dan lebih cepat." },
  { "en": "Backbone YOLOv8 mirip apa?", "id": "Backbone YOLOv5." },
  { "en": "Head YOLOv8 menggunakan apa?", "id": "Decoupled-Head, seperti YOLOv6." },
  { "en": "Siapa yang mengembangkan YOLOX?", "id": "Tim dari Megvii Technology." },
  { "en": "YOLOX juga anchor-free?", "id": "Ya, YOLOX juga anchor-free." },
  { "en": "Fitur unik YOLOX?", "id": "SimOTA, strategi pencocokan label." },
  { "en": "Apa itu 'objectness' score?", "id": "Probabilitas adanya objek dalam kotak." },
  { "en": "Bagaimana YOLO menangani oklusi?", "id": "Tergantung pada tingkat oklusi." },
  { "en": "Tantangan utama YOLO?", "id": "Akurasi pada objek sangat kecil." },
  { "en": "Apa itu 'fine-tuning'?", "id": "Melatih kembali model pada dataset baru." },
  { "en": "Metrik evaluasi YOLO?", "id": "Mean Average Precision (mAP)." },
  { "en": "Apa itu mAP?", "id": "Rata-rata presisi di berbagai recall." },
  { "en": "Tingkat presisi mengukur apa?", "id": "Seberapa akurat prediksi positif." },
  { "en": "Tingkat recall mengukur apa?", "id": "Seberapa banyak positif yang terdeteksi." },
  { "en": "Apa itu 'transfer learning'?", "id": "Menggunakan model terlatih untuk tugas lain." },
  { "en": "YOLO bisa untuk segmentasi?", "id": "YOLOv8 bisa, varian lain tidak." },
  { "en": "Apa itu segmentasi instans?", "id": "Mendeteksi dan menguraikan setiap objek." },
  { "en": "YOLO bisa untuk pelacakan objek?", "id": "Ya, dikombinasikan dengan algoritma pelacakan." },
  { "en": "Contoh algoritma pelacakan?", "id": "SORT, DeepSORT." },
  { "en": "Apa itu 'latency'?", "id": "Waktu yang dibutuhkan untuk inferensi." },
  { "en": "Apa itu 'throughput'?", "id": "Jumlah gambar diproses per detik." },
  { "en": "YOLO dioptimalkan untuk apa?", "id": "Latency rendah dan throughput tinggi." },
  { "en": "Format bobot (weights) YOLO?", "id": "Biasanya file .weights atau .pt." },
  { "en": "Apa itu file konfigurasi (.cfg)?", "id": "Mendefinisikan arsitektur jaringan." },
  { "en": "Versi YOLO mana paling populer?", "id": "YOLOv3, v5, dan v8 populer." },
  { "en": "Berapa banyak kelas COCO dataset?", "id": "80 kelas objek." },
  { "en": "Apakah YOLO memerlukan GPU?", "id": "Sangat direkomendasikan untuk kecepatan." },
  { "en": "Bisakah YOLO berjalan di CPU?", "id": "Bisa, tapi akan sangat lambat." },
  { "en": "Apa itu Tiny-YOLO?", "id": "Versi lebih kecil dan cepat." },
  { "en": "Kelemahan Tiny-YOLO?", "id": "Akurasi lebih rendah dari YOLO standar." },
  { "en": "Apa itu 'confidence threshold'?", "id": "Ambang batas untuk menyaring deteksi." },
  { "en": "Apa itu 'NMS threshold'?", "id": "Ambang batas IoU untuk supresi." },
  { "en": "Bagaimana YOLO memprediksi kelas?", "id": "Menggunakan layer softmax atau sigmoid." },
  { "en": "Apa itu 'feature map'?", "id": "Output dari layer konvolusi." },
  { "en": "Apa itu 'receptive field'?", "id": "Area gambar input yang dilihat neuron." },
  { "en": "Teknik kuantisasi pada YOLO?", "id": "Mengurangi presisi bobot model." },
  { "en": "Tujuan kuantisasi?", "id": "Mempercepat inferensi di perangkat edge." },
  { "en": "Apa itu 'pruning'?", "id": "Menghapus koneksi atau neuron tidak penting." },
  { "en": "Tujuan 'pruning'?", "id": "Membuat model lebih ringan." },
  { "en": "YOLO bisa deteksi teks?", "id": "Bisa, jika dilatih pada dataset teks." },
  { "en": "Apa itu 'hard negative mining'?", "id": "Melatih pada contoh negatif sulit." },
  { "en": "Perbedaan utama YOLO dan SSD?", "id": "SSD menggunakan anchor box multi-skala." },
  { "en": "SSD singkatan dari apa?", "id": "Single Shot MultiBox Detector." },
  { "en": "Mana lebih cepat, YOLO atau SSD?", "id": "YOLO umumnya sedikit lebih cepat." },
  { "en": "Mana lebih akurat, YOLO atau Faster R-CNN?", "id": "Faster R-CNN umumnya lebih akurat." },
  { "en": "Kenapa YOLO disebut 'unified'?", "id": "Mendeteksi dalam satu jaringan terpadu." },
  { "en": "Apa itu 'grid sensitivity'?", "id": "Masalah saat objek jatuh di perbatasan grid." },
  { "en": "Bahasa pemrograman utama YOLO?", "id": "C untuk Darknet, Python untuk PyTorch." },
  { "en": "Bagaimana YOLOv2 meningkatkan recall?", "id": "Menggunakan anchor boxes." },
  { "en": "Apa itu 'joint training'?", "id": "Melatih deteksi dan klasifikasi bersamaan." },
  { "en": "YOLOv2 menggunakan 'joint training'?", "id": "Ya, pada COCO dan ImageNet." },
  { "en": "Fungsi passthrough layer di YOLOv2?", "id": "Menggabungkan fitur resolusi tinggi." },
  { "en": "YOLOv3 menggunakan residual connection?", "id": "Ya, di dalam Darknet-53." },
  { "en": "Fungsi residual connection?", "id": "Memudahkan pelatihan jaringan dalam." },
  { "en": "YOLO bisa untuk 3D?", "id": "Ada varian seperti YOLO3D." },
  { "en": "YOLOv4 menggunakan augmentasi apa?", "id": "Mosaic dan CutMix." },
  { "en": "Apa itu CutMix augmentation?", "id": "Memotong dan menempelkan bagian gambar." },
  { "en": "Aktivasi default YOLOv3?", "id": "Leaky ReLU." },
  { "en": "Bagaimana YOLO menangani berbagai rasio aspek?", "id": "Dengan anchor boxes." },
  { "en": "Kapan YOLO dirilis secara open-source?", "id": "Sejak awal perilisannya." },
  { "en": "Kerugian utama Darknet framework?", "id": "Dokumentasi dan komunitas terbatas." },
  { "en": "YOLO bisa untuk citra medis?", "id": "Ya, dengan fine-tuning yang tepat." },
  { "en": "Tantangan di citra medis?", "id": "Variasi objek dan dataset kecil." },
  { "en": "Apa itu 'spatial transformer network'?", "id": "Jaringan untuk meluruskan objek." },
  { "en": "Apakah YOLO menggunakan STN?", "id": "Tidak, secara default tidak." },
  { "en": "Ukuran input YOLOv3?", "id": "Bisa beragam, contohnya 416x416." },
  { "en": "YOLOv3 lebih lambat dari v2?", "id": "Ya, karena model lebih kompleks." },
  { "en": "YOLOv4 lebih cepat dari v3?", "id": "Ya, pada GPU yang sama." },
  { "en": "Apa itu YOLO-LITE?", "id": "Versi sangat ringan untuk CPU." },
  { "en": "YOLO bisa untuk video?", "id": "Ya, dengan memproses frame per frame." },
  { "en": "Apa itu 'batch size'?", "id": "Jumlah gambar diproses sekali training." },
  { "en": "Apa itu 'epoch'?", "id": "Satu siklus penuh melewati dataset." },
  { "en": "Apa itu 'learning rate'?", "id": "Ukuran langkah pembaruan bobot." },
  { "en": "Optimizer umum untuk YOLO?", "id": "Adam atau SGD." },
  { "en": "Bagaimana YOLO mengatasi 'class imbalance'?", "id": "Dengan bobot pada fungsi loss." },
  { "en": "YOLOv5 terintegrasi dengan apa?", "id": "TensorBoard untuk visualisasi." },
  { "en": "Apa itu 'bottleneck layer'?", "id": "Layer yang mengurangi jumlah fitur." },
  { "en": "Fungsi bottleneck layer?", "id": "Meningkatkan efisiensi komputasi." },
  { "en": "Apa itu 'upsampling'?", "id": "Meningkatkan resolusi feature map." },
  { "en": "Bagaimana YOLO melakukan upsampling?", "id": "Menggunakan nearest neighbor atau deconvolution." },
  { "en": "Apa itu 'concatenation' layer?", "id": "Menggabungkan feature map dari layer berbeda." },
  { "en": "YOLOv4 menggunakan 'neck' apa?", "id": "PANet (Path Aggregation Network)." },
  { "en": "YOLOv5 menggunakan 'neck' apa?", "id": "Juga menggunakan varian PANet." },
  { "en": "Siapa yang menulis paper YOLOv1?", "id": "Joseph Redmon, Santosh Divvala, dkk." },
  { "en": "Mengapa Joseph Redmon berhenti meneliti?", "id": "Karena dampak sosial negatif CV." },
  { "en": "Apa itu 'convolutional layer'?", "id": "Layer utama untuk ekstraksi fitur." },
  { "en": "Apa itu 'kernel' atau 'filter'?", "id": "Matriks kecil yang digeser di gambar." },
  { "en": "Apa itu 'stride'?", "id": "Besar pergeseran kernel pada gambar." },
  { "en": "Apa itu 'padding'?", "id": "Menambahkan piksel di sekitar gambar." },
  { "en": "Tujuan 'padding'?", "id": "Menjaga ukuran spasial feature map." },
  { "en": "Apa itu 'max pooling'?", "id": "Mengambil nilai maksimum di suatu area." },
  { "en": "Tujuan 'max pooling'?", "id": "Mengurangi ukuran feature map." },
  { "en": "Bagaimana YOLO menghitung IoU loss?", "id": "Biasanya menggunakan varian seperti CIoU." },
  { "en": "Apa itu 'regression loss'?", "id": "Loss untuk kesalahan prediksi bounding box." },
  { "en": "Apa itu 'classification loss'?", "id": "Loss untuk kesalahan klasifikasi objek." },
  { "en": "Total loss YOLO adalah?", "id": "Kombinasi loss regresi dan klasifikasi." },
  { "en": "Apa itu 'hyperparameter'?", "id": "Parameter yang diatur sebelum training." },
  { "en": "Contoh 'hyperparameter'?", "id": "Learning rate, batch size, epoch." },
  { "en": "Apa itu 'overfitting'?", "id": "Model terlalu hafal data training." },
  { "en": "Cara mengatasi 'overfitting'?", "id": "Data augmentation, dropout, regularisasi." },
  { "en": "Apa itu 'dropout'?", "id": "Mematikan neuron secara acak saat training." },
  { "en": "Apa itu 'underfitting'?", "id": "Model gagal belajar dari data." },
  { "en": "Cara mengatasi 'underfitting'?", "id": "Model lebih kompleks, training lebih lama." },
  { "en": "YOLO bisa di-deploy di mana?", "id": "Server cloud, perangkat edge, mobile." },
  { "en": "Contoh perangkat edge?", "id": "NVIDIA Jetson, Raspberry Pi." },
  { "en": "Kerangka kerja untuk mobile?", "id": "TensorFlow Lite, Core ML." },
  { "en": "Apa itu TensorRT?", "id": "Optimizer dari NVIDIA untuk inferensi." },
  { "en": "Fungsi TensorRT?", "id": "Mempercepat inferensi model di GPU NVIDIA." },
  { "en": "YOLO-NAS dikembangkan oleh siapa?", "id": "Deci AI." },
  { "en": "Apa itu 'NAS'?", "id": "Neural Architecture Search." },
  { "en": "Tujuan NAS pada YOLO?", "id": "Mencari arsitektur optimal secara otomatis." },
  { "en": "Apa itu 'activation function'?", "id": "Menentukan output dari sebuah neuron." },
  { "en": "Aktivasi YOLOv5 default?", "id": "SiLU (Sigmoid Linear Unit)." },
  { "en": "Aktivasi YOLOv8 default?", "id": "Juga menggunakan SiLU (Swish)." },
  { "en": "Apa itu DAMO-YOLO?", "id": "Varian YOLO dari Alibaba Group." },
  { "en": "Keunggulan DAMO-YOLO?", "id": "Menggunakan Neural Architecture Search (NAS)." },
  { "en": "Bagaimana YOLO menangani rotasi objek?", "id": "Kurang baik tanpa augmentasi rotasi." },
  { "en": "Apakah YOLO invariansi terhadap skala?", "id": "Sebagian, berkat deteksi multi-skala." },
  { "en": "Apakah YOLO invariansi terhadap translasi?", "id": "Ya, berkat sifat konvolusi." },
  { "en": "Apa itu 'global average pooling'?", "id": "Mengambil rata-rata setiap feature map." },
  { "en": "Di mana GAP digunakan?", "id": "Menggantikan fully connected layer." },
  { "en": "YOLOv1 menggunakan dropout?", "id": "Ya, setelah layer konvolusi pertama." },
  { "en": "Apa itu 'label assignment'?", "id": "Menentukan grid mana yang bertanggung jawab." },
  { "en": "Di YOLOv1, grid mana bertanggung jawab?", "id": "Grid yang berisi pusat objek." },
  { "en": "Apa itu 'focal loss'?", "id": "Loss untuk mengatasi class imbalance." },
  { "en": "Apakah YOLO menggunakan focal loss?", "id": "Beberapa varian atau implementasi menggunakannya." },
  { "en": "Apa itu 'dense prediction'?", "id": "Membuat prediksi di setiap lokasi spasial." },
  { "en": "YOLO termasuk dense prediction?", "id": "Ya, pada level grid." },
  { "en": "Apa itu 'sparse prediction'?", "id": "Prediksi hanya pada beberapa lokasi." },
  { "en": "Contoh detektor sparse prediction?", "id": "Keluarga R-CNN." },
  { "en": "Ukuran gambar input harus tetap?", "id": "Tidak, YOLO modern mendukung multi-skala." },
  { "en": "Apa itu 'image pyramid'?", "id": "Membuat beberapa versi skala gambar." },
  { "en": "Apa itu 'feature pyramid'?", "id": "Membangun piramida dari feature map." },
  { "en": "Mana lebih efisien, image atau feature pyramid?", "id": "Feature pyramid lebih efisien." },
  { "en": "YOLO menggunakan piramida mana?", "id": "Feature pyramid (di neck)." },
  { "en": "Apa itu 'one-to-many assignment'?", "id": "Satu ground truth ke banyak anchor." },
  { "en": "Apa itu 'one-to-one assignment'?", "id": "Satu ground truth ke satu prediksi." },
  { "en": "Model seperti YOLOX menggunakan?", "id": "One-to-one assignment (SimOTA)." },
  { "en": "Apa itu 'generalized IoU' (GIoU)?", "id": "Varian IoU yang mengatasi kotak non-overlapping." },
  { "en": "Apa itu 'distance IoU' (DIoU)?", "id": "Varian GIoU dengan jarak pusat." },
  { "en": "CIoU menambahkan apa ke DIoU?", "id": "Konsistensi rasio aspek." },
  { "en": "YOLOv4 menggunakan loss apa?", "id": "CIoU loss untuk bounding box." },
  { "en": "Apa itu 'self-attention'?", "id": "Mekanisme untuk menimbang pentingnya fitur." },
  { "en": "Apakah YOLO menggunakan self-attention?", "id": "Beberapa varian baru telah mengadopsinya." },
  { "en": "Contohnya adalah?", "id": "Transformer-based YOLO (misal, DETR)." },
  { "en": "Apa itu DETR?", "id": "DEtection TRansformer." },
  { "en": "Perbedaan utama DETR dan YOLO?", "id": "DETR menggunakan transformer, tanpa NMS." },
  { "en": "Apa itu 'object query' di DETR?", "id": "Vektor yang belajar mendeteksi objek." },
  { "en": "Apakah YOLO bisa untuk 'pose estimation'?", "id": "Bisa, seperti YOLO-Pose." },
  { "en": "Apa itu 'pose estimation'?", "id": "Mendeteksi pose/kerangka tubuh manusia." },
  { "en": "Lisensi Darknet (YOLOv1-v4)?", "id": "Lisensi kustom yang permisif." },
  { "en": "Lisensi YOLOv5?", "id": "GNU General Public License (GPL)." },
  { "en": "Implikasi lisensi GPL?", "id": "Setiap modifikasi harus open-source." },
  { "en": "Lisensi YOLOv8?", "id": "Juga lisensi GPLv3." },
  { "en": "Bagaimana cara kerja 'passthrough layer'?", "id": "Mengubah resolusi tinggi menjadi dangkal." },
  { "en": "Apa itu 'depth-wise separable convolution'?", "id": "Jenis konvolusi yang lebih efisien." },
  { "en": "Apakah YOLO menggunakannya?", "id": "Beberapa varian ringan mungkin menggunakannya." },
  { "en": "Apa itu 'model distillation'?", "id": "Melatih model kecil dari model besar." },
  { "en": "Tujuannya?", "id": "Transfer pengetahuan ke model yang efisien." },
  { "en": "Apa itu 'knowledge distillation'?", "id": "Sinonim untuk model distillation." },
  { "en": "YOLO bisa mendeteksi lebih dari 1000 kelas?", "id": "Ya, dengan dataset dan training yang tepat." },
  { "en": "Contohnya?", "id": "YOLO9000." },
  { "en": "Bagaimana YOLO9000 melakukannya?", "id": "Menggunakan hierarki WordTree." },
  { "en": "Apa itu WordTree?", "id": "Struktur pohon untuk menggabungkan dataset." },
  { "en": "Resolusi input tertinggi YOLOv2?", "id": "544x544 piksel." },
  { "en": "Kenapa deteksi multi-skala penting?", "id": "Objek di dunia nyata beragam ukuran." },
  { "en": "Prediksi YOLO bersifat 'sparse' atau 'dense'?", "id": "Relatif dense dibandingkan R-CNN." },
  { "en": "Apa itu 'bottleneck' dalam performa?", "id": "Bagian paling lambat dari sistem." },
  { "en": "Bottleneck YOLO bisa di mana?", "id": "CPU, transfer data, atau model." },
  { "en": "Apa itu 'zero-shot' detection?", "id": "Mendeteksi kelas yang belum pernah dilihat." },
  { "en": "Apakah YOLO bisa zero-shot?", "id": "Tidak secara inheren, butuh modifikasi." },
  { "en": "Apa itu 'few-shot' detection?", "id": "Belajar dari sedikit contoh per kelas." },
  { "en": "Bagaimana YOLO mengatasi objek tumpang tindih?", "id": "Bergantung pada NMS dan anchor." },
  { "en": "Tantangan objek tumpang tindih?", "id": "Satu kotak bisa menekan yang lain." },
  { "en": "Apa itu 'soft-NMS'?", "id": "Varian NMS yang mengurangi skor, bukan menghapus." },
  { "en": "Keuntungan soft-NMS?", "id": "Lebih baik untuk objek yang padat." },
  { "en": "Apa itu 'grid-sensitive' problem?", "id": "Kesulitan deteksi jika pusat objek di perbatasan." },
  { "en": "Bagaimana YOLOv4 mengatasinya?", "id": "Menyesuaikan formula prediksi x, y." },
  { "en": "Apa itu 'Gaussian YOLOv3'?", "id": "Varian YOLO dengan uncertainty estimation." },
  { "en": "Bagaimana cara kerjanya?", "id": "Memodelkan bounding box sebagai distribusi Gaussian." },
  { "en": "Apa itu 'semantic segmentation'?", "id": "Memberi label kelas ke setiap piksel." },
  { "en": "Perbedaan dengan 'instance segmentation'?", "id": "Instance membedakan antar objek sejenis." },
  { "en": "YOLOv8 bisa melakukan apa saja?", "id": "Deteksi, segmentasi, klasifikasi, pose." },
  { "en": "Framework apa yang mendasari YOLO-NAS?", "id": "PyTorch." },
  { "en": "Apa itu 'quantization-aware training'?", "id": "Training yang mensimulasikan efek kuantisasi." },
  { "en": "Keuntungannya?", "id": "Akurasi lebih baik setelah kuantisasi." },
  { "en": "Apa itu 'channel pruning'?", "id": "Menghapus seluruh channel dari feature map." },
  { "en": "Apa itu 'filter pruning'?", "id": "Menghapus seluruh filter dalam layer." },
  { "en": "Bagaimana YOLO memilih anchor box?", "id": "Melalui clustering pada dataset training." },
  { "en": "Apa itu 'learning rate scheduler'?", "id": "Mengubah learning rate selama training." },
  { "en": "Contoh scheduler?", "id": "Step, Cosine, Polynomial." },
  { "en": "Mengapa learning rate perlu diubah?", "id": "Untuk konvergensi yang lebih baik." },
  { "en": "Apa itu 'warm-up' training?", "id": "Memulai dengan learning rate rendah." },
  { "en": "Tujuan 'warm-up'?", "id": "Menstabilkan training di awal." },
  { "en": "Metrik FPS singkatan dari?", "id": "Frames Per Second." },
  { "en": "FPS mengukur apa?", "id": "Kecepatan inferensi model." },
  { "en": "mAP@.5 artinya apa?", "id": "mAP dengan IoU threshold 0.5." },
  { "en": "mAP@.5:.95 artinya apa?", "id": "Rata-rata mAP dari IoU 0.5 hingga 0.95." },
  { "en": "Metrik mana yang lebih ketat?", "id": "mAP@.5:.95 lebih ketat." },
  { "en": "Apa itu 'fully convolutional network'?", "id": "Jaringan yang hanya berisi layer konvolusi." },
  { "en": "Apakah YOLO fully convolutional?", "id": "Versi modern cenderung fully convolutional." },
  { "en": "Keuntungan FCN?", "id": "Fleksibel terhadap ukuran input gambar." },
  { "en": "Apa itu '1x1 convolution'?", "id": "Konvolusi dengan kernel ukuran 1x1." },
  { "en": "Fungsi 1x1 convolution?", "id": "Mengurangi atau menambah kedalaman channel." },
  { "en": "Di mana 1x1 convolution digunakan?", "id": "Dalam bottleneck layer seperti di Darknet." },
  { "en": "Bagaimana YOLO menangani latar belakang?", "id": "Sebagai kelas negatif (tanpa objek)." },
  { "en": "Apa itu 'hard negative'?", "id": "Latar belakang yang mirip objek." },
  { "en": "Mengapa 'hard negative' jadi masalah?", "id": "Bisa menyebabkan prediksi false positive." },
  { "en": "Apa itu 'OHEM'?", "id": "Online Hard Example Mining." },
  { "en": "Cara kerja OHEM?", "id": "Fokus training pada contoh-contoh sulit." },
  { "en": "YOLOv4 menggunakan optimasi apa?", "id": "Banyak, termasuk Mish dan CIoU." },
  { "en": "YOLOv5 menggunakan augmentasi apa?", "id": "Mosaic, copy-paste, mixup." },
  { "en": "Apa itu 'copy-paste' augmentation?", "id": "Menyalin objek ke gambar lain." },
  { "en": "Apa itu 'mixup' augmentation?", "id": "Mencampur dua gambar dan labelnya." },
  { "en": "Lisensi YOLOv6?", "id": "Juga lisensi GPLv3." },
  { "en": "Lisensi YOLOv7?", "id": "Juga lisensi GPLv3." },
  { "en": "Lisensi YOLOX?", "id": "Lisensi Apache 2.0." },
  { "en": "Lisensi mana lebih permisif?", "id": "Apache 2.0 lebih permisif." },
  { "en": "Apakah YOLO bisa di-train dari awal?", "id": "Bisa, tapi butuh dataset besar." },
  { "en": "Apa itu 'pre-trained weights'?", "id": "Bobot model yang sudah dilatih." },
  { "en": "Keuntungan pakai pre-trained weights?", "id": "Mempercepat konvergensi dan meningkatkan akurasi." },
  { "en": "Pre-training biasanya di dataset apa?", "id": "ImageNet atau COCO." },
  { "en": "Apa itu 'gradient descent'?", "id": "Algoritma optimasi untuk minimalisasi loss." },
  { "en": "Apa itu 'stochastic gradient descent'?", "id": "Varian SGD dengan satu sampel." },
  { "en": "Apa itu 'mini-batch gradient descent'?", "id": "Varian SGD dengan batch kecil." },
  { "en": "YOLO umumnya menggunakan apa?", "id": "Mini-batch gradient descent." },
  { "en": "Apa itu 'convolutional feature'?", "id": "Fitur yang diekstrak oleh layer konvolusi." },
  { "en": "Fitur layer awal mendeteksi?", "id": "Tepi, sudut, dan warna." },
  { "en": "Fitur layer akhir mendeteksi?", "id": "Pola lebih kompleks, bagian objek." },
  { "en": "Bagaimana YOLO mendeteksi objek besar?", "id": "Menggunakan feature map resolusi rendah." },
  { "en": "Bagaimana YOLO mendeteksi objek kecil?", "id": "Menggunakan feature map resolusi tinggi." },
  { "en": "Hubungan 'neck' dan deteksi multi-skala?", "id": "Neck menggabungkan fitur untuk multi-skala." },
  { "en": "Apa itu 'vanishing gradient problem'?", "id": "Gradien menjadi sangat kecil." },
  { "en": "Apa itu 'exploding gradient problem'?", "id": "Gradien menjadi sangat besar." },
  { "en": "Bagaimana mengatasinya?", "id": "Batch norm, residual connection, gradient clipping." },
  { "en": "Apa itu 'gradient clipping'?", "id": "Membatasi nilai maksimum gradien." },
  { "en": "Apakah YOLO butuh banyak VRAM?", "id": "Ya, terutama saat training." },
  { "en": "Faktor yang mempengaruhi VRAM?", "id": "Ukuran model, batch size, resolusi." },
  { "en": "Bagaimana cara mengurangi penggunaan VRAM?", "id": "Kurangi batch size atau resolusi." },
  { "en": "YOLO bisa mendeteksi lebih satu objek?", "id": "Ya, itu tujuan utamanya." },
  { "en": "Berapa banyak objek bisa dideteksi?", "id": "Ratusan objek dalam satu gambar." },
  { "en": "Keterbatasan jumlah deteksi?", "id": "Jumlah total bounding box yang diprediksi." },
  { "en": "Apa itu 'label smoothing'?", "id": "Mencegah model terlalu percaya diri." },
  { "en": "Cara kerja 'label smoothing'?", "id": "Mengubah label 1 dan 0." },
  { "en": "Apakah YOLO menggunakan 'label smoothing'?", "id": "YOLOv4 dan versi setelahnya menggunakannya." },
  { "en": "Apa itu 'heatmap' dalam deteksi?", "id": "Visualisasi area fokus model." },
  { "en": "Apa itu 'saliency map'?", "id": "Mirip heatmap, menunjukkan fitur penting." },
  { "en": "Apakah YOLO bisa untuk anomali?", "id": "Bisa, jika anomali didefinisikan sebagai objek." },
  { "en": "Apa itu 'real-time'?", "id": "Memproses data secepat data datang." },
  { "en": "Berapa FPS untuk real-time?", "id": "Umumnya di atas 25-30 FPS." },
  { "en": "Apakah semua YOLO real-time?", "id": "Tergantung varian dan hardware." },
  { "en": "YOLO paling ringan?", "id": "Varian Nano atau Tiny." },
  { "en": "Apa itu 'anchor box clustering'?", "id": "Proses menemukan anchor box optimal." },
  { "en": "Metrik jarak untuk clustering?", "id": "Berdasarkan IoU, bukan jarak Euclidean." },
  { "en": "Mengapa pakai jarak IoU?", "id": "Lebih relevan untuk masalah bounding box." },
  { "en": "Apa itu 'aspect ratio'?", "id": "Rasio antara lebar dan tinggi." },
  { "en": "Bagaimana anchor box menangani rasio aspek?", "id": "Dengan memiliki berbagai rasio aspek." },
  { "en": "Apa itu 'feature fusion'?", "id": "Menggabungkan fitur dari level berbeda." },
  { "en": "PANet melakukan feature fusion?", "id": "Ya, top-down dan bottom-up." },
  { "en": "Apa itu 'top-down path'?", "id": "Aliran fitur dari dalam ke dangkal." },
  { "en": "Apa itu 'bottom-up path'?", "id": "Aliran fitur dari dangkal ke dalam." },
  { "en": "Perbedaan YOLO dan SLAM?", "id": "YOLO deteksi, SLAM lokalisasi dan pemetaan." },
  { "en": "Bisakah YOLO digunakan dalam SLAM?", "id": "Ya, untuk mendeteksi landmark." },
  { "en": "Apa itu 'landmark' dalam SLAM?", "id": "Objek statis yang bisa dikenali." },
  { "en": "YOLO bisa untuk 'visual question answering'?", "id": "Sebagai komponen deteksi objek." },
  { "en": "Apa itu 'panoptic segmentation'?", "id": "Gabungan semantic dan instance segmentation." },
  { "en": "YOLOv8 mendukung panoptic segmentation?", "id": "Tidak secara langsung, tapi bisa diadaptasi." },
  { "en": "Apa itu 'model zoo'?", "id": "Kumpulan model pre-trained yang tersedia." },
  { "en": "Ultralytics punya model zoo?", "id": "Ya, untuk YOLOv5 dan YOLOv8." },
  { "en": "Apa itu 'inference engine'?", "id": "Software untuk menjalankan model terlatih." },
  { "en": "Contoh inference engine?", "id": "ONNX Runtime, TensorRT, OpenVINO." },
  { "en": "Apa itu ONNX?", "id": "Format pertukaran model AI terbuka." },
  { "en": "YOLO bisa diekspor ke ONNX?", "id": "Ya, sebagian besar versi modern." },
  { "en": "Keuntungan format ONNX?", "id": "Portabilitas model antar framework." },
  { "en": "Apa itu OpenVINO?", "id": "Toolkit dari Intel untuk optimasi inferensi." },
  { "en": "YOLO bisa dioptimalkan dengan OpenVINO?", "id": "Ya, untuk performa di hardware Intel." },
  { "en": "Apa itu 'end-to-end' training?", "id": "Melatih seluruh sistem secara bersamaan." },
  { "en": "Apakah YOLO end-to-end?", "id": "Ya, dari gambar ke deteksi." },
  { "en": "Apa itu 'bounding box regression'?", "id": "Proses memprediksi koordinat kotak." },
  { "en": "Bagaimana YOLOv1 melakukan regresi?", "id": "Langsung memprediksi koordinat x,y,w,h." },
  { "en": "Masalah dengan regresi langsung?", "id": "Tidak stabil saat training awal." },
  { "en": "Bagaimana YOLOv2 memperbaikinya?", "id": "Memprediksi offset terhadap anchor box." },
  { "en": "Apa itu 'scale prediction'?", "id": "Memprediksi di beberapa skala fitur." },
  { "en": "YOLOv3 melakukan prediksi skala di?", "id": "Tiga lokasi berbeda di jaringan." },
  { "en": "Apa itu 'strides' dalam YOLO?", "id": "Rasio downsampling dari input ke grid." },
  { "en": "Contoh strides di YOLOv3?", "id": "8, 16, dan 32." },
  { "en": "Stride 8 untuk objek?", "id": "Objek berukuran kecil." },
  { "en": "Stride 32 untuk objek?", "id": "Objek berukuran besar." },
  { "en": "Apa itu 'spatial pyramid pooling-fast' (SPPF)?", "id": "Varian SPP yang lebih efisien." },
  { "en": "Di mana SPPF digunakan?", "id": "Di YOLOv5, v7, dan v8." },
  { "en": "Fungsi utama 'neck'?", "id": "Menggabungkan fitur kaya semantik dan spasial." },
  { "en": "Fitur kaya semantik dari?", "id": "Layer yang dalam (deep layers)." },
  { "en": "Fitur kaya spasial dari?", "id": "Layer yang dangkal (shallow layers)." },
  { "en": "Apa itu 'deconvolution'?", "id": "Operasi untuk upsampling feature map." },
  { "en": "Sinonim untuk deconvolution?", "id": "Transposed convolution." },
  { "en": "YOLO menggunakan 'deconvolution'?", "id": "Kadang, tapi upsampling lebih umum." },
  { "en": "Bagaimana melatih YOLO pada dataset custom?", "id": "Siapkan data, anotasi, dan konfigurasi." },
  { "en": "Apa itu 'anotasi'?", "id": "Memberi label dan bounding box." },
  { "en": "Format anotasi YOLO?", "id": "File teks (.txt) per gambar." },
  { "en": "Isi file anotasi YOLO?", "id": "Kelas, x_center, y_center, width, height." },
  { "en": "Koordinat anotasi dinormalisasi?", "id": "Ya, antara 0 dan 1." },
  { "en": "Software untuk anotasi?", "id": "LabelImg, CVAT, Roboflow." },
  { "en": "Apa itu 'Roboflow'?", "id": "Platform untuk manajemen dataset komputer visi." },
  { "en": "Apa itu 'class imbalance'?", "id": "Jumlah sampel antar kelas tidak seimbang." },
  { "en": "Dampak 'class imbalance'?", "id": "Model bias ke kelas mayoritas." },
  { "en": "Cara mengatasi di YOLO?", "id": "Focal loss atau pembobotan kelas." },
  { "en": "Apa itu 'average precision' (AP)?", "id": "Area di bawah kurva precision-recall." },
  { "en": "Apa itu kurva precision-recall?", "id": "Grafik presisi vs recall." },
  { "en": "AP dihitung untuk setiap?", "id": "Setiap kelas objek secara individu." },
  { "en": "mAP adalah singkatan dari?", "id": "mean Average Precision." },
  { "en": "Bagaimana mAP dihitung?", "id": "Rata-rata AP dari semua kelas." },
  { "en": "Apa itu 'convolutional block'?", "id": "Kombinasi Conv, BatchNorm, dan aktivasi." },
  { "en": "Contohnya?", "id": "Blok CBL di YOLOv5." },
  { "en": "Apa itu 'C3 block'?", "id": "Blok utama di backbone YOLOv5." },
  { "en": "C3 singkatan dari?", "id": "CSP Bottleneck with 3 convolutions." },
  { "en": "Apa itu 'task-aligned assigner'?", "id": "Metode pencocokan label di YOLOv6." },
  { "en": "RepVGG block digunakan di?", "id": "YOLOv6 dan YOLOv7." },
  { "en": "Apa itu 're-parameterization'?", "id": "Mengubah arsitektur saat inferensi." },
  { "en": "Tujuan 're-parameterization'?", "id": "Mempercepat inferensi tanpa kehilangan akurasi." },
  { "en": "Apa itu 'auxiliary head'?", "id": "Head tambahan selama training." },
  { "en": "Di mana auxiliary head digunakan?", "id": "Di YOLOv7." },
  { "en": "Fungsi 'auxiliary head'?", "id": "Membantu supervisi pada layer dalam." },
  { "en": "YOLOv8 anchor-free atau anchor-based?", "id": "Anchor-free." },
  { "en": "Keuntungan desain anchor-free?", "id": "Mengurangi hyperparameter dan komputasi." },
  { "en": "Bagaimana model anchor-free bekerja?", "id": "Langsung prediksi dari pusat objek." },
  { "en": "Apakah Darknet masih dikembangkan?", "id": "Pengembangan resmi oleh Redmon berhenti." },
  { "en": "Siapa yang melanjutkan Darknet?", "id": "Alexey Bochkovskiy (untuk YOLOv4)." },
  { "en": "Bagaimana cara deploy YOLO di Android?", "id": "Konversi ke TensorFlow Lite." },
  { "en": "Bagaimana cara deploy YOLO di iOS?", "id": "Konversi ke Core ML." },
  { "en": "Apa itu 'pipelining'?", "id": "Memproses beberapa frame secara bersamaan." },
  { "en": "Bisakah YOLO digunakan untuk OCR?", "id": "Bisa, untuk deteksi kotak teks." },
  { "en": "Apa itu OCR?", "id": "Optical Character Recognition." },
  { "en": "YOLO untuk deteksi wajah?", "id": "Ya, sangat umum digunakan." },
  { "en": "Perbedaan dengan detektor wajah khusus?", "id": "Detektor khusus bisa lebih akurat." },
  { "en": "Contoh detektor wajah khusus?", "id": "MTCNN, RetinaFace." },
  { "en": "Apa itu 'rotation augmentation'?", "id": "Memutar gambar saat training." },
  { "en": "Penting untuk objek apa?", "id": "Objek yang bisa muncul terbalik." },
  { "en": "Apa itu 'color space augmentation'?", "id": "Mengubah HSV, brightness, contrast." },
  { "en": "Tujuannya?", "id": "Membuat model robust terhadap pencahayaan." },
  { "en": "Apakah YOLO case-sensitive untuk kelas?", "id": "Tergantung implementasi dan dataset." },
  { "en": "Apa itu 'model compression'?", "id": "Teknik mengecilkan ukuran model." },
  { "en": "Contoh teknik kompresi?", "id": "Pruning, kuantisasi, knowledge distillation." },
  { "en": "Apa itu 'ensemble' model?", "id": "Menggabungkan prediksi beberapa model." },
  { "en": "Tujuan ensemble?", "id": "Meningkatkan akurasi dan robustnes." },
  { "en": "Kekurangan ensemble?", "id": "Lebih lambat dan butuh banyak sumber daya." },
  { "en": "Apa itu 'test-time augmentation' (TTA)?", "id": "Augmentasi gambar saat inferensi." },
  { "en": "Tujuan TTA?", "id": "Meningkatkan akurasi prediksi akhir." },
  { "en": "Kerugian TTA?", "id": "Memperlambat waktu inferensi secara signifikan." },
  { "en": "Bagaimana NMS menangani objek berdekatan?", "id": "Bisa salah menekan salah satunya." },
  { "en": "Solusinya?", "id": "Soft-NMS atau DIoU-NMS." },
  { "en": "Apa itu 'DIoU-NMS'?", "id": "NMS yang mempertimbangkan jarak pusat." },
  { "en": "YOLO bisa di-train di cloud?", "id": "Ya, di Google Colab, AWS, GCP." },
  { "en": "Keuntungan training di cloud?", "id": "Akses ke GPU yang kuat." },
  { "en": "Apa itu Google Colab?", "id": "Lingkungan notebook Jupyter gratis." },
  { "en": "Keterbatasan Colab gratis?", "id": "Waktu runtime dan jenis GPU terbatas." },
  { "en": "Bisakah YOLO berjalan di browser?", "id": "Ya, dengan TensorFlow.js atau ONNX.js." },
  { "en": "Keuntungan di browser?", "id": "Privasi data, tidak perlu server." },
  { "en": "Tantangan di browser?", "id": "Performa terbatas oleh hardware klien." },
  { "en": "Apa itu 'tensor'?", "id": "Struktur data multi-dimensi (array)." },
  { "en": "YOLO memproses data sebagai?", "id": "Tensor." },
  { "en": "Berapa dimensi tensor gambar?", "id": "Tiga (tinggi, lebar, channel)." },
  { "en": "Berapa dimensi batch gambar?", "id": "Empat (batch, tinggi, lebar, channel)." },
  { "en": "Apa itu 'channel' dalam gambar?", "id": "Komponen warna (misal, R, G, B)." },
  { "en": "Apa itu 'stride' dalam konvolusi?", "id": "Langkah pergeseran filter." },
  { "en": "Stride=1 berarti?", "id": "Filter bergeser satu piksel." },
  { "en": "Stride=2 berarti?", "id": "Filter bergeser dua piksel." },
  { "en": "Efek stride > 1?", "id": "Mengurangi ukuran output (downsampling)." },
  { "en": "YOLO adalah supervised learning?", "id": "Ya, butuh data berlabel." },
  { "en": "Apa itu 'unsupervised learning'?", "id": "Belajar tanpa data berlabel." },
  { "en": "Apa itu 'self-supervised learning'?", "id": "Belajar dari data tanpa label manual." },
  { "en": "YOLO bisa untuk 'domain adaptation'?", "id": "Bisa, untuk adaptasi ke domain baru." },
  { "en": "Apa itu 'domain' dalam CV?", "id": "Distribusi data (misal, gambar sintetis)." },
  { "en": "Apa itu 'adversarial attack'?", "id": "Input yang dirancang untuk menipu model." },
  { "en": "Apakah YOLO rentan terhadapnya?", "id": "Ya, seperti kebanyakan neural network." },
  { "en": "Apa itu 'explainable AI' (XAI)?", "id": "Membuat keputusan model bisa dipahami." },
  { "en": "Metode XAI untuk YOLO?", "id": "Grad-CAM, LIME." },
  { "en": "Apa itu 'Grad-CAM'?", "id": "Memvisualisasikan area penting bagi prediksi." },
  { "en": "Apa itu 'model calibration'?", "id": "Memastikan confidence score sesuai probabilitas." },
  { "en": "YOLO biasanya 'well-calibrated'?", "id": "Tidak selalu, seringkali overconfident." },
  { "en": "Apa itu 'convolutional kernel'?", "id": "Filter yang digunakan dalam layer konvolusi." },
  { "en": "YOLOv7 menggunakan 'reparameterized convolution'?", "id": "Ya, pada RepConv block." },
  { "en": "Apa itu 'efficient layer aggregation'?", "id": "Metode agregasi fitur di YOLOv7." },
  { "en": "Fungsi ELAN?", "id": "Meningkatkan kemampuan belajar jaringan." },
  { "en": "Apa itu 'compound scaling'?", "id": "Menyesuaikan lebar, kedalaman, resolusi bersamaan." },
  { "en": "Siapa yang mempopulerkannya?", "id": "Paper EfficientNet." },
  { "en": "YOLOv7 menggunakan 'compound scaling'?", "id": "Ya, untuk membuat varian model." },
  { "en": "Apa itu 'label assignment' di YOLOX?", "id": "SimOTA." },
  { "en": "Apa itu 'SimOTA'?", "id": "Strategi pencocokan label yang dinamis." },
  { "en": "Apa itu 'training from scratch'?", "id": "Melatih model tanpa bobot pre-trained." },
  { "en": "Kapan 'training from scratch' diperlukan?", "id": "Jika dataset sangat berbeda." },
  { "en": "Apa itu 'weight decay'?", "id": "Teknik regularisasi untuk mencegah overfitting." },
  { "en": "Bagaimana cara kerjanya?", "id": "Memberi penalti pada bobot besar." },
  { "en": "Apa itu 'momentum' dalam optimizer?", "id": "Membantu mempercepat konvergensi." },
  { "en": "Optimizer SGD sering menggunakan?", "id": "Momentum." },
  { "en": "YOLOv8 memiliki mode 'predict'?", "id": "Ya, untuk melakukan inferensi langsung." },
  { "en": "YOLOv8 memiliki mode 'track'?", "id": "Ya, untuk pelacakan objek." },
  { "en": "Algoritma pelacakan default YOLOv8?", "id": "BoT-SORT dan ByteTrack." },
  { "en": "Apa itu 'ByteTrack'?", "id": "Algoritma pelacakan objek efisien." },
  { "en": "Perbedaan YOLO dan RetinaNet?", "id": "RetinaNet menggunakan Focal Loss secara fundamental." },
  { "en": "Tujuan utama Focal Loss?", "id": "Mengatasi class imbalance di one-stage detector." },
  { "en": "Bagaimana YOLO atasi 'class imbalance'?", "id": "Dengan objectness loss dan pembobotan." },
  { "en": "Apa itu 'headless' YOLO?", "id": "Hanya menggunakan backbone untuk ekstraksi fitur." },
  { "en": "YOLO bisa untuk estimasi kedalaman?", "id": "Bisa dikombinasikan dengan metode lain." },
  { "en": "Contoh aplikasi di agrikultur?", "id": "Menghitung buah, deteksi penyakit tanaman." },
  { "en": "Contoh aplikasi di ritel?", "id": "Analisis keramaian, manajemen stok." },
  { "en": "Contoh aplikasi di keamanan?", "id": "Deteksi penyusup, pemantauan lalu lintas." },
  { "en": "Apa itu 'edge computing'?", "id": "Memproses data dekat sumbernya." },
  { "en": "YOLO cocok untuk edge computing?", "id": "Ya, terutama varian ringan (Tiny, Nano)." },
  { "en": "Bagaimana performa YOLO pada gambar kabur?", "id": "Akurasi akan menurun signifikan." },
  { "en": "Solusinya?", "id": "Augmentasi blur atau pre-processing." },
  { "en": "Bagaimana performa pada pencahayaan rendah?", "id": "Juga akan menurunkan akurasi." },
  { "en": "Solusinya?", "id": "Augmentasi pencahayaan, pre-processing (histogram equalization)." },
  { "en": "Apa itu 'histogram equalization'?", "id": "Meningkatkan kontras pada gambar." },
  { "en": "Apa itu 'giga-pixel' image?", "id": "Gambar dengan resolusi sangat tinggi." },
  { "en": "Bagaimana memprosesnya dengan YOLO?", "id": "Dengan memotong gambar menjadi patch." },
  { "en": "Tantangan deteksi di citra satelit?", "id": "Objek sangat kecil, rotasi beragam." },
  { "en": "Varian YOLO untuk citra satelit?", "id": "Ada varian khusus seperti YOLT." },
  { "en": "YOLT singkatan dari?", "id": "You Only Look Twice." },
  { "en": "Apa itu 'model quantization'?", "id": "Mengurangi presisi angka dalam model." },
  { "en": "Contohnya?", "id": "Dari float32 ke int8." },
  { "en": "Keuntungan kuantisasi?", "id": "Model lebih kecil, inferensi lebih cepat." },
  { "en": "Kerugian kuantisasi?", "id": "Bisa sedikit menurunkan akurasi." },
  { "en": "Apa itu 'post-training quantization'?", "id": "Kuantisasi setelah model dilatih." },
  { "en": "Apa itu 'quantization-aware training' (QAT)?", "id": "Kuantisasi selama proses pelatihan." },
  { "en": "Mana yang memberikan akurasi lebih baik?", "id": "Quantization-aware training (QAT)." },
  { "en": "Perpustakaan Python populer untuk YOLO?", "id": "OpenCV, PyTorch, TensorFlow." },
  { "en": "Fungsi OpenCV dengan YOLO?", "id": "Membaca gambar/video, post-processing." },
  { "en": "YOLOv8 menggunakan C++ backend?", "id": "Ya, untuk performa inferensi." },
  { "en": "Apa itu 'global context'?", "id": "Informasi dari keseluruhan gambar." },
  { "en": "Bagaimana YOLO menangkap global context?", "id": "Melalui receptive field yang besar." },
  { "en": "Apa itu 'dilated convolution'?", "id": "Konvolusi dengan celah antar piksel." },
  { "en": "Tujuan 'dilated convolution'?", "id": "Meningkatkan receptive field tanpa biaya." },
  { "en": "Apakah YOLO sering menggunakannya?", "id": "Tidak seumum di model segmentasi." },
  { "en": "SiLU sama dengan Swish?", "id": "Ya, SiLU adalah nama lain Swish." },
  { "en": "Siapa yang memperkenalkan Swish?", "id": "Tim riset Google Brain." },
  { "en": "Apa itu 'hard-swish'?", "id": "Varian Swish yang lebih efisien." },
  { "en": "Di mana 'hard-swish' digunakan?", "id": "Di arsitektur mobile seperti MobileNetV3." },
  { "en": "YOLO bisa mendeteksi objek transparan?", "id": "Sangat sulit, performa buruk." },
  { "en": "Apa itu 'dropout path'?", "id": "Teknik regularisasi seperti dropout." },
  { "en": "Di mana 'dropout path' digunakan?", "id": "Di arsitektur seperti FractalNet." },
  { "en": "Berapa parameter YOLOv3?", "id": "Sekitar 62 juta parameter." },
  { "en": "Berapa parameter YOLOv5s?", "id": "Sekitar 7.2 juta parameter." },
  { "en": "Mengapa YOLOv5 lebih sedikit parameter?", "id": "Desain arsitektur yang lebih efisien." },
  { "en": "Apa itu 'GFLOPs'?", "id": "Giga Floating Point Operations per Second." },
  { "en": "GFLOPs mengukur apa?", "id": "Kompleksitas komputasi sebuah model." },
  { "en": "Semakin rendah GFLOPs, maka?", "id": "Model semakin ringan dan cepat." },
  { "en": "Apa itu 'batch inference'?", "id": "Melakukan inferensi pada banyak gambar sekaligus." },
  { "en": "Keuntungan 'batch inference'?", "id": "Meningkatkan throughput pada GPU." },
  { "en": "Kerugian 'batch inference'?", "id": "Meningkatkan latency per gambar." },
  { "en": "YOLO lebih cocok untuk latency atau throughput?", "id": "Sangat baik untuk keduanya." },
  { "en": "Apa itu 'convolutional stride'?", "id": "Langkah pergeseran kernel saat konvolusi." },
  { "en": "Hubungan stride dan downsampling?", "id": "Stride > 1 menyebabkan downsampling." },
  { "en": "Berapa banyak skala di YOLOX?", "id": "Juga tiga skala seperti YOLOv3." },
  { "en": "Apa itu 'deformable convolution'?", "id": "Konvolusi yang bisa beradaptasi bentuknya." },
  { "en": "Tujuannya?", "id": "Lebih baik menangani variasi geometri objek." },
  { "en": "Apakah YOLO menggunakannya?", "id": "Tidak secara default, tapi ada risetnya." },
  { "en": "Apa itu 'model interpretability'?", "id": "Kemampuan untuk menjelaskan cara kerja model." },
  { "en": "Kenapa interpretability penting?", "id": "Untuk kepercayaan, debugging, dan keamanan." },
  { "en": "Bagaimana cara 'debug' model YOLO?", "id": "Visualisasi prediksi, analisis loss." },
  { "en": "Apa itu 'learning rate finder'?", "id": "Alat untuk menemukan learning rate optimal." },
  { "en": "Bagaimana cara kerjanya?", "id": "Menaikkan LR dan memplot loss." },
  { "en": "YOLOv5 punya LR finder?", "id": "Ya, terintegrasi dalam skrip training." },
  { "en": "Apa itu 'gradient accumulation'?", "id": "Mensimulasikan batch size besar." },
  { "en": "Kapan ini berguna?", "id": "Saat VRAM GPU terbatas." },
  { "en": "Bagaimana cara kerja anchor-free?", "id": "Memprediksi heatmap pusat dan dimensi." },
  { "en": "Contoh model anchor-free lain?", "id": "CenterNet, FCOS." },
  { "en": "FCOS singkatan dari?", "id": "Fully Convolutional One-Stage Object Detection." },
  { "en": "Apa itu 'EMA' model?", "id": "Exponential Moving Average of weights." },
  { "en": "Tujuan EMA model?", "id": "Menstabilkan dan meningkatkan performa akhir." },
  { "en": "YOLOv5 menggunakan EMA?", "id": "Ya, sebagai praktik standar." },
  { "en": "Apa itu 'stitching' dalam deteksi?", "id": "Menggabungkan prediksi dari patch gambar." },
  { "en": "Masalah saat 'stitching'?", "id": "Duplikasi deteksi di area tumpang tindih." },
  { "en": "Bagaimana mengatasinya?", "id": "Menggunakan NMS pada hasil gabungan." },
  { "en": "Apa itu 'bi-directional FPN' (BiFPN)?", "id": "Varian FPN yang lebih efisien." },
  { "en": "Siapa yang memperkenalkan BiFPN?", "id": "Tim Google Brain di EfficientDet." },
  { "en": "Apa itu 'weighted feature fusion'?", "id": "Menggabungkan fitur dengan bobot yang dipelajari." },
  { "en": "BiFPN menggunakan 'weighted feature fusion'?", "id": "Ya, itu adalah fitur utamanya." },
  { "en": "Apa itu 'YOLO-R'?", "id": "Varian YOLO yang menggunakan representasi implisit." },
  { "en": "Apa itu 'implicit knowledge'?", "id": "Pengetahuan yang dipelajari secara implisit." },
  { "en": "Bagaimana YOLO-R mempelajarinya?", "id": "Melalui 'unified network' yang inovatif." },
  { "en": "Apakah YOLOv8 modular?", "id": "Ya, desainnya sangat modular." },
  { "en": "Keuntungan desain modular?", "id": "Mudah untuk dikustomisasi dan diperluas." },
  { "en": "Bagaimana YOLO prediksi tanpa anchor?", "id": "Memprediksi 4 jarak dan objectness." },
  { "en": "Empat jarak yang diprediksi?", "id": "Jarak ke sisi atas, bawah, kiri, kanan." },
  { "en": "YOLO bisa untuk deteksi audio?", "id": "Tidak, YOLO untuk data visual." },
  { "en": "Data audio dianalisis sebagai?", "id": "Spektogram, yang bisa jadi gambar." },
  { "en": "Jadi, YOLO bisa untuk spektogram?", "id": "Ya, secara teknis bisa." },
  { "en": "Apa itu 'hyperparameter tuning'?", "id": "Proses mencari hyperparameter terbaik." },
  { "en": "Metode tuning?", "id": "Grid search, random search, Bayesian optimization." },
  { "en": "Apa itu 'grid search'?", "id": "Mencoba semua kombinasi hyperparameter." },
  { "en": "Kekurangan 'grid search'?", "id": "Sangat lambat dan tidak efisien." },
  { "en": "YOLOv5 mendukung 'hyperparameter evolution'?", "id": "Ya, menggunakan algoritma genetik." },
  { "en": "Apa itu 'genetic algorithm'?", "id": "Algoritma optimasi terinspirasi evolusi." },
  { "en": "Bagaimana YOLO menangani sudut pandang berbeda?", "id": "Melalui data augmentation dan fitur robust." },
  { "en": "Apa itu 'viewpoint invariance'?", "id": "Kemampuan mendeteksi dari berbagai sudut." },
  { "en": "Apa itu 'convolutional group'?", "id": "Membagi channel menjadi grup terpisah." },
  { "en": "Tujuan 'convolutional group'?", "id": "Mengurangi parameter dan komputasi." },
  { "en": "Di mana ini digunakan?", "id": "Di arsitektur seperti AlexNet, ResNeXt." },
  { "en": "P3, P4, P5 di YOLOv5?", "id": "Level feature map untuk deteksi." },
  { "en": "P3 untuk objek apa?", "id": "Objek kecil (stride 8)." },
  { "en": "P4 untuk objek apa?", "id": "Objek medium (stride 16)." },
  { "en": "P5 untuk objek apa?", "id": "Objek besar (stride 32)." },
  { "en": "Apa itu 'focus layer'?", "id": "Layer awal di arsitektur YOLOv5." },
  { "en": "Bagaimana 'focus layer' bekerja?", "id": "Mengubah gambar menjadi patch (slicing)." },
  { "en": "Tujuan 'focus layer'?", "id": "Mengurangi FLOPs tanpa kehilangan informasi." },
  { "en": "Apakah 'focus layer' masih ada?", "id": "Dihapus dan diganti di versi baru." },
  { "en": "Diganti dengan apa?", "id": "Layer konvolusi 6x6 stride 2." },
  { "en": "Mengapa diganti?", "id": "Lebih efisien di beberapa hardware." },
  { "en": "YOLO bisa mendeteksi cacat produk?", "id": "Ya, aplikasi industri yang umum." },
  { "en": "Apa itu 'data-centric AI'?", "id": "Fokus pada peningkatan kualitas data." },
  { "en": "YOLO sangat diuntungkan dari?", "id": "Data yang berkualitas dan bervariasi." },
  { "en": "Apa itu 'active learning'?", "id": "Model memilih data yang perlu dilabeli." },
  { "en": "Tujuan 'active learning'?", "id": "Mengurangi biaya dan usaha pelabelan." },
  { "en": "Bagaimana YOLO digunakan dalam 'active learning'?", "id": "Prediksi dengan confidence rendah dilabeli." },
  { "en": "Apa itu 'weakly supervised' detection?", "id": "Belajar hanya dari label level gambar." },
  { "en": "Tantangannya?", "id": "Jauh lebih sulit dari supervised." },
  { "en": "Apa itu 'Pyramid Vision Transformer'?", "id": "Arsitektur backbone berbasis transformer." },
  { "en": "Apa itu 'Swin Transformer'?", "id": "Varian transformer efisien dengan jendela geser." },
  { "en": "Ada YOLO berbasis Swin?", "id": "Ya, riset telah menggabungkannya." },
  { "en": "Keuntungan transformer sebagai backbone?", "id": "Kemampuan menangkap dependensi jarak jauh." },
  { "en": "Kerugian transformer sebagai backbone?", "id": "Kompleksitas komputasi yang tinggi." },
  { "en": "Apa itu 'attention mechanism'?", "id": "Mekanisme yang memungkinkan model fokus." },
  { "en": "Self-attention adalah jenis attention?", "id": "Ya, salah satu jenisnya." },
  { "en": "Bagaimana YOLO menangani gambar hitam putih?", "id": "Input diubah menjadi 3 channel." },
  { "en": "Bagaimana cara mengubahnya?", "id": "Menduplikasi channel grayscale tiga kali." },
  { "en": "Apa itu 'image normalization'?", "id": "Menyesuaikan rentang nilai piksel." },
  { "en": "Mengapa normalisasi penting?", "id": "Membantu stabilitas dan konvergensi training." },
  { "en": "Normalisasi umum untuk YOLO?", "id": "Membagi nilai piksel dengan 255." },
  { "en": "Apa itu 'activation map'?", "id": "Visualisasi output dari sebuah neuron/filter." },
  { "en": "Apa itu 'sparse tensor'?", "id": "Tensor yang sebagian besar elemennya nol." },
  { "en": "YOLO bisa menggunakan 'sparse tensor'?", "id": "Beberapa riset mengeksplorasi ini." },
  { "en": "Keuntungannya?", "id": "Potensi penghematan memori dan komputasi." },
  { "en": "Apa itu 'inference server'?", "id": "Server yang didedikasikan untuk inferensi model." },
  { "en": "Contoh 'inference server'?", "id": "NVIDIA Triton Inference Server." },
  { "en": "Fungsi Triton?", "id": "Menjalankan banyak model dari berbagai framework." },
  { "en": "Apa itu 'model versioning'?", "id": "Mengelola berbagai versi model terlatih." },
  { "en": "Apa itu 'AutoML'?", "id": "Automated Machine Learning." },
  { "en": "YOLO-NAS menggunakan pendekatan AutoML?", "id": "Ya, untuk mencari arsitektur." },
  { "en": "Apa itu 'conditional probability'?", "id": "Probabilitas suatu peristiwa terjadi, diberi peristiwa lain." },
  { "en": "YOLO menggunakan 'conditional probability'?", "id": "Ya, P(Kelas | Objek)." },
  { "en": "Arti P(Kelas | Objek)?", "id": "Probabilitas kelas, jika ada objek." },
  { "en": "Bagaimana YOLOv1 menangani banyak kotak?", "id": "Hanya satu kotak per grid bertanggung jawab." },
  { "en": "Kotak mana yang bertanggung jawab?", "id": "Kotak dengan IoU tertinggi." },
  { "en": "Apa itu 'coordinate encoding'?", "id": "Cara merepresentasikan koordinat bounding box." },
  { "en": "YOLOv2 menggunakan 'coordinate encoding'?", "id": "Ya, dengan fungsi sigmoid." },
  { "en": "Apa itu 'object tracking'?", "id": "Mengikuti objek yang sama antar frame." },
  { "en": "Bagaimana tracker bekerja dengan YOLO?", "id": "YOLO mendeteksi, tracker mengasosiasikan." },
  { "en": "Apa itu 're-identification' (ReID)?", "id": "Mengenali kembali objek setelah hilang." },
  { "en": "DeepSORT menggunakan ReID?", "id": "Ya, itu fitur utamanya." },
  { "en": "Tantangan pelacakan objek?", "id": "Oklusi, perubahan penampilan, ID switch." },
  { "en": "Apa itu 'ID switch'?", "id": "Tracker salah menukar identitas objek." },
  { "en": "YOLO bisa untuk 'action recognition'?", "id": "Sebagai langkah awal untuk deteksi orang." },
  { "en": "Apa itu 'action recognition'?", "id": "Mengenali tindakan dalam video." },
  { "en": "Model pelacakan default di YOLOv8?", "id": "ByteTrack." },
  { "en": "Apa itu 'federated learning'?", "id": "Melatih model tanpa berbagi data mentah." },
  { "en": "Bisakah YOLO dilatih dengan 'federated learning'?", "id": "Ya, secara teoretis mungkin." },
  { "en": "Kegunaannya?", "id": "Untuk aplikasi yang butuh privasi." },
  { "en": "Apa itu 'differential privacy'?", "id": "Teknik untuk melindungi privasi individu." },
  { "en": "Tantangan deteksi objek di udara (aerial)?", "id": "Sudut pandang top-down, skala bervariasi." },
  { "en": "YOLO bisa digunakan di drone?", "id": "Ya, aplikasi yang sangat populer." },
  { "en": "Keterbatasan di drone?", "id": "Daya komputasi dan baterai terbatas." },
  { "en": "Apa itu 'loss function'?", "id": "Mengukur seberapa salah prediksi model." },
  { "en": "Tujuan optimizer?", "id": "Meminimalkan nilai dari loss function." },
  { "en": "Bagaimana optimizer melakukannya?", "id": "Dengan memperbarui bobot (weights) model." },
  { "en": "YOLO adalah 'convolutional neural network'?", "id": "Ya, arsitektur utamanya adalah CNN." },
  { "en": "Apa itu 'feature extractor'?", "id": "Bagian model yang mengekstrak fitur." },
  { "en": "Backbone sama dengan feature extractor?", "id": "Ya, istilah tersebut sering digunakan bergantian." },
  { "en": "Apa itu 'API'?", "id": "Application Programming Interface." },
  { "en": "YOLOv8 menyediakan API Python?", "id": "Ya, sangat mudah digunakan." },
  { "en": "Apa itu 'CLI'?", "id": "Command-Line Interface." },
  { "en": "YOLOv8 bisa digunakan via CLI?", "id": "Ya, untuk training dan inferensi." },
  { "en": "Apa itu 'pre-processing'?", "id": "Persiapan data sebelum masuk ke model." },
  { "en": "Contoh pre-processing YOLO?", "id": "Resize gambar, normalisasi nilai piksel." },
  { "en": "Apa itu 'post-processing'?", "id": "Langkah setelah inferensi model." },
  { "en": "Contoh post-processing YOLO?", "id": "Menerapkan Non-Maximal Suppression (NMS)." },
  { "en": "Bagaimana YOLO prediksi rotasi?", "id": "Varian khusus bisa memprediksi sudut rotasi." },
  { "en": "Apa itu 'oriented bounding box'?", "id": "Bounding box yang bisa berotasi." },
  { "en": "Kapan OBB digunakan?", "id": "Untuk deteksi objek yang berotasi." },
  { "en": "Contoh objek yang berotasi?", "id": "Kapal, pesawat terbang, teks." },
  { "en": "Apa itu 'dot product'?", "id": "Operasi matematika dalam neural network." },
  { "en": "Apa itu 'matrix multiplication'?", "id": "Operasi fundamental dalam deep learning." },
  { "en": "YOLOv3 memiliki berapa downsampling?", "id": "Lima kali downsampling." },
  { "en": "Faktor downsampling total YOLOv3?", "id": "Faktor 32." },
  { "en": "Apa itu 'skip connection'?", "id": "Koneksi yang melompati beberapa layer." },
  { "en": "Residual connection adalah skip connection?", "id": "Ya, jenis skip connection tertentu." },
  { "en": "Fungsi skip connection?", "id": "Memudahkan aliran gradien, mencegah vanishing." },
  { "en": "Darknet-53 menggunakan skip connection?", "id": "Ya, secara ekstensif." },
  { "en": "Apa itu 'Gold-YOLO'?", "id": "Varian YOLO yang fokus pada efisiensi." },
  { "en": "YOLO-MS dikembangkan oleh siapa?", "id": "Tim dari Baidu." },
  { "en": "Fokus YOLO-MS?", "id": "Multi-skala dan efisiensi." },
  { "en": "Apa itu 'model deployment'?", "id": "Mengintegrasikan model ke aplikasi produksi." },
  { "en": "Apa itu 'Docker'?", "id": "Platform untuk membuat dan deploy aplikasi." },
  { "en": "YOLO bisa di-deploy dengan Docker?", "id": "Ya, ini praktik yang umum." },
  { "en": "Keuntungan menggunakan Docker?", "id": "Lingkungan yang konsisten dan terisolasi." },
  { "en": "Apa itu 'Kubernetes'?", "id": "Platform orkestrasi kontainer." },
  { "en": "Untuk apa Kubernetes dengan YOLO?", "id": "Manajemen deployment skala besar." },
  { "en": "Apa itu 'latency-accuracy trade-off'?", "id": "Kompromi antara kecepatan dan akurasi." },
  { "en": "Model cepat cenderung?", "id": "Kurang akurat." },
  { "en": "Model akurat cenderung?", "id": "Lebih lambat." },
  { "en": "YOLO menawarkan 'trade-off' apa?", "id": "Trade-off yang sangat baik." },
  { "en": "Bagaimana memilih varian YOLO?", "id": "Berdasarkan kebutuhan aplikasi (kecepatan/akurasi)." },
  { "en": "Untuk perangkat edge, pilih?", "id": "Varian Nano, Small, atau Tiny." },
  { "en": "Untuk server cloud, pilih?", "id": "Varian Large atau XLarge." },
  { "en": "YOLO bisa mendeteksi landmark wajah?", "id": "Bisa, dengan training pada dataset spesifik." },
  { "en": "Apa itu 'synthetic data'?", "id": "Data yang dibuat secara artifisial." },
  { "en": "Keuntungan data sintetis?", "id": "Bisa menghasilkan data dalam jumlah besar." },
  { "en": "Kerugian data sintetis?", "id": "Mungkin tidak realistis ('domain gap')." },
  { "en": "Apa itu 'domain gap'?", "id": "Perbedaan antara data sintetis dan nyata." },
  { "en": "Bagaimana YOLO menangani kondisi cuaca buruk?", "id": "Akurasi menurun; butuh augmentasi." },
  { "en": "Contoh augmentasi cuaca?", "id": "Menambahkan hujan, salju, atau kabut." },
  { "en": "Apa itu 'YOLO-World'?", "id": "Model YOLO untuk deteksi open-vocabulary." },
  { "en": "Apa itu 'open-vocabulary detection'?", "id": "Mendeteksi objek dari deskripsi teks." },
  { "en": "Bagaimana cara kerjanya?", "id": "Menggabungkan visi dan bahasa." },
  { "en": "Keluaran YOLO biasanya berupa?", "id": "Vektor berisi prediksi kotak." },
  { "en": "Berapa nilai di vektor YOLOv1?", "id": "7x7x30 = 1470 nilai." },
  { "en": "Bagaimana menghitungnya?", "id": "Grid(7x7) * (2*Box(5) + Kelas(20))." },
  { "en": "Apa itu 'pooling layer'?", "id": "Layer untuk downsampling feature map." },
  { "en": "Jenis pooling?", "id": "Max pooling, average pooling." },
  { "en": "YOLO lebih sering pakai apa?", "id": "Max pooling." },
  { "en": "Apa itu 'global max pooling'?", "id": "Mengambil nilai maksimum dari seluruh feature map." },
  { "en": "Apa itu 'backpropagation'?", "id": "Algoritma untuk menghitung gradien loss." },
  { "en": "YOLO dilatih dengan backpropagation?", "id": "Ya, seperti semua neural network." },
  { "en": "Apa itu 'chain rule'?", "id": "Aturan turunan yang mendasari backpropagation." },
  { "en": "Berapa IoU threshold untuk NMS?", "id": "Hyperparameter yang bisa diatur." },
  { "en": "Nilai IoU threshold umum?", "id": "Antara 0.4 hingga 0.6." },
  { "en": "Bagaimana jika threshold terlalu tinggi?", "id": "Banyak deteksi palsu (duplikat)." },
  { "en": "Bagaimana jika threshold terlalu rendah?", "id": "Bisa menghilangkan deteksi yang benar." },
  { "en": "Apa itu 'confidence score threshold'?", "id": "Ambang batas untuk menyaring kotak." },
  { "en": "Nilai confidence threshold umum?", "id": "Sekitar 0.25 atau 0.5." },
  { "en": "Bagaimana YOLO menangani multi-label?", "id": "Dengan aktivasi sigmoid per kelas." },
  { "en": "Contoh multi-label?", "id": "Objek adalah 'kucing' dan 'hewan'." },
  { "en": "Apa itu 'softmax'?", "id": "Fungsi aktivasi untuk klasifikasi tunggal." },
  { "en": "Kenapa YOLOv3 ganti ke sigmoid?", "id": "Untuk mendukung klasifikasi multi-label." },
  { "en": "Apa itu 'convolutional kernel size'?", "id": "Dimensi dari filter konvolusi." },
  { "en": "Ukuran kernel umum?", "id": "3x3, 5x5, 1x1." },
  { "en": "YOLO banyak menggunakan kernel?", "id": "Ukuran 3x3 dan 1x1." },
  { "en": "Apa itu 'bias' dalam neuron?", "id": "Parameter yang bisa dipelajari, seperti intercept." },
  { "en": "Setiap filter memiliki 'bias'?", "id": "Ya, biasanya satu bias per filter." },
  { "en": "Bagaimana jika Batch Norm digunakan?", "id": "Bias menjadi tidak perlu (redundant)." },
  { "en": "Apa itu 'transferability' model?", "id": "Kemampuan fitur untuk berguna di tugas lain." },
  { "en": "Fitur dari backbone YOLO?", "id": "Sangat bisa ditransfer (transferable)." },
  { "en": "Apa itu 'canonical' YOLO?", "id": "Versi asli atau standar YOLO." },
  { "en": "Kapan YOLO tidak cocok?", "id": "Saat akurasi sangat tinggi lebih penting." },
  { "en": "Contoh kasusnya?", "id": "Diagnosis medis dari citra statis." },
  { "en": "Framework deep learning tercepat?", "id": "Tergantung pada hardware dan tugas." },
  { "en": "PyTorch atau TensorFlow untuk YOLO?", "id": "Keduanya populer dan didukung baik." },
  { "en": "YOLOv5 dan v8 menggunakan?", "id": "PyTorch." },
  { "en": "Lisensi Darknet memperbolehkan penggunaan komersial?", "id": "Ya, lisensinya sangat permisif." },
  { "en": "Lisensi GPLv3 memperbolehkan penggunaan komersial?", "id": "Ya, tapi dengan batasan." },
  { "en": "Batasan utama GPLv3?", "id": "Kode sumber turunan harus dibuka." },
  { "en": "Apa itu 'floating point precision'?", "id": "Jumlah bit untuk merepresentasikan angka." },
  { "en": "Contohnya?", "id": "FP32 (presisi penuh), FP16 (setengah)." },
  { "en": "Training dengan FP16 mempercepat?", "id": "Ya, bisa mempercepat training signifikan." },
  { "en": "Apa itu 'mixed-precision training'?", "id": "Menggunakan FP16 dan FP32 bersamaan." },
  { "en": "Tujuannya?", "id": "Mempercepat training sambil menjaga stabilitas." },
  { "en": "GPU modern memiliki 'Tensor Cores'?", "id": "Ya, untuk mempercepat operasi matriks." },
  { "en": "Tensor Cores dioptimalkan untuk?", "id": "Mixed-precision dan presisi rendah." },
  { "en": "YOLO adalah algoritma 'state-of-the-art'?", "id": "Ya, selalu menjadi tolok ukur." }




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
