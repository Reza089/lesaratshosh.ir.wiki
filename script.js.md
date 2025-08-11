// script.js

document.addEventListener("DOMContentLoaded", function () {
  // منوی موبایل
  const menuToggle = document.querySelector(".menu-toggle");
  const navLinks = document.querySelector("nav ul");

  menuToggle.addEventListener("click", () => {
    navLinks.classList.toggle("show");
  });

  // تغییر زبان سایت (فارسی، انگلیسی، عربی)
  const langButtons = document.querySelectorAll(".lang-btn");
  const elementsToTranslate = document.querySelectorAll("[data-lang-key]");

  // متن‌های ترجمه برای سه زبان
  const translations = {
    fa: {
      home: "خانه",
      about: "درباره ما",
      programs: "برنامه‌ها",
      gallery: "گالری",
      archive: "آرشیو",
      "about-title": "درباره هیئت لثارات الحسین",
      "programs-title": "برنامه‌های پیش رو",
      "gallery-title": "گالری تصاویر و ویدیوها",
      "archive-title": "آرشیو صوت و تصویر و ویدیو",
    },
    en: {
      home: "Home",
      about: "About Us",
      programs: "Programs",
      gallery: "Gallery",
      archive: "Archive",
      "about-title": "About Heyat Latharat Al-Hussain",
      "programs-title": "Upcoming Programs",
      "gallery-title": "Images and Videos Gallery",
      "archive-title": "Audio, Image, and Video Archive",
    },
    ar: {
      home: "الرئيسية",
      about: "من نحن",
      programs: "البرامج",
      gallery: "المعرض",
      archive: "الأرشيف",
      "about-title": "عن هيئة الثارات الحسین",
      "programs-title": "البرامج القادمة",
      "gallery-title": "معرض الصور والفيديو",
      "archive-title": "أرشيف الصوت والصورة والفيديو",
    },
  };

  langButtons.forEach((btn) => {
    btn.addEventListener("click", () => {
      // حذف کلاس فعال از همه دکمه‌ها و افزودن به دکمه انتخاب شده
      langButtons.forEach((b) => b.classList.remove("active"));
      btn.classList.add("active");

      const lang = btn.getAttribute("data-lang");

      elementsToTranslate.forEach((el) => {
        const key = el.getAttribute("data-lang-key");
        if (translations[lang] && translations[lang][key]) {
          el.textContent = translations[lang][key];
        }
      });
    });
  });
});
