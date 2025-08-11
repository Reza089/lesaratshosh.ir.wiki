<!-- gallery.html -->
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>گالری تصاویر و ویدیو - هیئت لثارات الحسین</title>
    <link rel="icon" href="https://uploadkon.ir/uploads/d32c11_25InShot-۲۰۲۵۰۸۱۱-۱۳۳۰۳۰۲۸۱.png" type="image/png" />
    <link href="https://cdn.jsdelivr.net/gh/rastikerdar/vazir-font@v30.1.0/dist/font-face.css" rel="stylesheet" />
    <link href="https://fonts.googleapis.com/css2?family=Vazir&display=swap" rel="stylesheet" />
    <link rel="stylesheet" href="css/style.css" />
</head>
<body>
    <header>
        <div class="container header-container">
            <a href="index.html" class="logo">
                <img src="https://uploadkon.ir/uploads/d32c11_25InShot-۲۰۲۵۰۸۱۱-۱۳۳۰۳۰۲۸۱.png" alt="لوگوی هیئت لثارات الحسین" />
                <span>هیئت لثارات الحسین</span>
            </a>
            <nav>
                <ul class="nav-links">
                    <li><a href="index.html" data-lang-key="home">خانه</a></li>
                    <li><a href="about.html" data-lang-key="about">درباره ما</a></li>
                    <li><a href="programs.html" data-lang-key="programs">برنامه‌ها</a></li>
                    <li><a href="gallery.html" data-lang-key="gallery" class="active">گالری</a></li>
                    <li><a href="archive.html" data-lang-key="archive">آرشیو</a></li>
                </ul>
            </nav>
            <div class="lang-switcher">
                <button class="lang-btn active" data-lang="fa">فارسی</button>
                <button class="lang-btn" data-lang="en">English</button>
                <button class="lang-btn" data-lang="ar">العربية</button>
            </div>
            <button class="menu-toggle" aria-label="Toggle menu">&#9776;</button>
        </div>
    </header>

    <main class="gallery-page container">
        <h1 data-lang-key="gallery-title">گالری تصاویر و ویدیوها</h1>
        
        <section class="gallery-section">
            <h2>تصاویر مراسم</h2>
            <div class="gallery-grid">
                <img src="https://uploadkon.ir/uploads/3b8c31_1.jpg" alt="مراسم ۱" />
                <img src="https://uploadkon.ir/uploads/3b8c31_2.jpg" alt="مراسم ۲" />
                <img src="https://uploadkon.ir/uploads/3b8c31_3.jpg" alt="مراسم ۳" />
                <img src="https://uploadkon.ir/uploads/3b8c31_4.jpg" alt="مراسم ۴" />
                <img src="https://uploadkon.ir/uploads/3b8c31_5.jpg" alt="مراسم ۵" />
            </div>
        </section>

        <section class="gallery-section">
            <h2>ویدیوها</h2>
            <div class="video-grid">
                <video controls>
                    <source src="https://uploadkon.ir/uploads/sample-video-1.mp4" type="video/mp4" />
                    مرورگر شما از تماشای ویدیو پشتیبانی نمی‌کند.
                </video>
                <video controls>
                    <source src="https://uploadkon.ir/uploads/sample-video-2.mp4" type="video/mp4" />
                    مرورگر شما از تماشای ویدیو پشتیبانی نمی‌کند.
                </video>
            </div>
        </section>

        <section class="gallery-section">
            <h2>پخش صوتی مداحی‌ها</h2>
            <audio controls>
                <source src="https://uploadkon.ir/uploads/sample-audio-1.mp3" type="audio/mpeg" />
                مرورگر شما از پخش صوت پشتیبانی نمی‌کند.
            </audio>
            <audio controls>
                <source src="https://uploadkon.ir/uploads/sample-audio-2.mp3" type="audio/mpeg" />
                مرورگر شما از پخش صوت پشتیبانی نمی‌کند.
            </audio>
        </section>
    </main>

    <footer>
        <div class="container footer-container">
            <p>&copy; ۲۰۲۵ هیئت لثارات الحسین | همه حقوق محفوظ است.</p>
            <p>آدرس: منطقه ۱۰ شوش، خیابان فضل‌الله نوری، مسجد امام خمینی (ره)</p>
        </div>
    </footer>

    <script src="js/script.js"></script>
</body>
</html>
