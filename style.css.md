/* style.css */

/* فونت‌ها */
@import url('https://fonts.googleapis.com/css2?family=Vazir&display=swap');

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Vazir', Tahoma, sans-serif;
    background-color: #121212; /* تم تیره */
    color: #eee;
    line-height: 1.6;
    direction: rtl;
}

a {
    color: #f0a500;
    text-decoration: none;
    transition: color 0.3s ease;
}

a:hover {
    color: #ffcb6b;
}

.container {
    max-width: 1100px;
    margin: 0 auto;
    padding: 0 20px;
}

header {
    background-color: #1e1e1e;
    padding: 10px 0;
    border-bottom: 2px solid #f0a500;
    position: sticky;
    top: 0;
    z-index: 1000;
}

.header-container {
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.logo {
    display: flex;
    align-items: center;
    gap: 10px;
    font-weight: bold;
    font-size: 1.3rem;
    color: #f0a500;
}

.logo img {
    height: 50px;
    width: auto;
}

nav ul {
    list-style: none;
    display: flex;
    gap: 25px;
}

nav ul li a {
    font-weight: 600;
    font-size: 1rem;
    padding: 6px 8px;
}

nav ul li a.active,
nav ul li a:hover {
    color: #ffcb6b;
    border-bottom: 2px solid #ffcb6b;
}

.lang-switcher {
    display: flex;
    gap: 10px;
}

.lang-btn {
    background: none;
    border: none;
    color: #eee;
    font-weight: 600;
    cursor: pointer;
    padding: 6px 10px;
    font-size: 0.9rem;
    border-radius: 4px;
    transition: background-color 0.3s ease;
}

.lang-btn.active,
.lang-btn:hover {
    background-color: #f0a500;
    color: #121212;
}

.menu-toggle {
    display: none;
    font-size: 1.8rem;
    color: #f0a500;
    background: none;
    border: none;
    cursor: pointer;
}

main {
    padding: 40px 0;
}

.hero-section {
    text-align: center;
    margin-bottom: 50px;
}

.hero-section h1 {
    font-size: 2.6rem;
    margin-bottom: 15px;
}

.hero-section p {
    font-size: 1.2rem;
    max-width: 700px;
    margin: 0 auto 25px auto;
}

.btn {
    background-color: #f0a500;
    color: #121212;
    padding: 12px 25px;
    border-radius: 5px;
    font-weight: 700;
    cursor: pointer;
    display: inline-block;
    transition: background-color 0.3s ease;
    text-align: center;
}

.btn:hover {
    background-color: #ffcb6b;
}

.about-preview,
.programs-preview,
.gallery-preview {
    margin-bottom: 50px;
}

.about-preview h2,
.programs-preview h2,
.gallery-preview h2,
.archive-page h1,
.programs-page h1,
.gallery-page h1,
.about-page h1 {
    font-size: 2rem;
    color: #f0a500;
    margin-bottom: 15px;
}

.program-list {
    list-style: none;
    padding: 0;
}

.program-list li {
    background-color: #1e1e1e;
    margin-bottom: 15px;
    padding: 15px 20px;
    border-radius: 7px;
}

.program-list li h3 {
    margin-bottom: 8px;
    color: #ffcb6b;
}

.gallery-thumbs {
    display: flex;
    gap: 15px;
    flex-wrap: wrap;
    justify-content: center;
}

.gallery-thumbs img {
    width: 170px;
    height: 110px;
    object-fit: cover;
    border-radius: 6px;
    cursor: pointer;
    border: 2px solid transparent;
    transition: border-color 0.3s ease;
}

.gallery-thumbs img:hover {
    border-color: #f0a500;
}

.gallery-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
    gap: 15px;
    margin-bottom: 30px;
}

.gallery-grid img {
    width: 100%;
    height: 130px;
    object-fit: cover;
    border-radius: 6px;
    cursor: pointer;
    border: 2px solid transparent;
    transition: border-color 0.3s ease;
}

.gallery-grid img:hover {
    border-color: #f0a500;
}

.video-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 20px;
    margin-bottom: 30px;
}

video {
    width: 100%;
    border-radius: 8px;
    background-color: #000;
}

audio {
    width: 100%;
    margin-bottom: 15px;
    outline: none;
}

.archive-list {
    list-style: none;
    padding: 0;
}

.archive-list li {
    margin-bottom: 10px;
}

.archive-list li a {
    padding: 8px 12px;
    display: inline-block;
    background-color: #1e1e1e;
    border-radius: 5px;
    color: #f0a500;
    font-weight: 600;
    transition: background-color 0.3s ease;
}

.archive-list li a:hover {
    background-color: #ffcb6b;
    color: #121212;
}

footer {
    background-color: #1e1e1e;
    padding: 20px 0;
    text-align: center;
    color: #888;
    border-top: 2px solid #f0a500;
    font-size: 0.9rem;
}

footer p {
    margin: 5px 0;
}

/* صفحه درباره و برنامه و گالری و آرشیو padding */
.about-page .container,
.programs-page.container,
.gallery-page.container,
.archive-page.container {
    max-width: 900px;
    margin: 40px auto;
}

/* ریسپانسیو */
@media (max-width: 768px) {
    nav ul {
        flex-direction: column;
        background-color: #1e1e1e;
        position: absolute;
        top: 70px;
        right: 0;
        width: 200px;
        display: none;
        border-radius: 0 0 0 10px;
    }

    nav ul.show {
        display: flex;
    }

    nav ul li {
        margin-bottom: 15px;
    }

    .menu-toggle {
        display: block;
    }

    .header-container {
        position: relative;
    }

    .lang-switcher {
        margin-left: 10px;
    }
}
