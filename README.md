<div dir="rtl">

# 📙 کتاب جامع آموزش Rust 
## 📙 The Rust Programming Language : Persian Edition

<p align="center">
  <strong>مرجع جامع و متن‌باز آموزش زبان برنامه‌نویسی Rust به زبان فارسی</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/language-Rust-orange.svg" alt="Rust">
  <img src="https://img.shields.io/badge/docs-mdBook-blue.svg" alt="mdBook">
  <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License">
  <img src="https://img.shields.io/badge/status-active-success.svg" alt="Status">
</p>
<div class="star-banner">
  <div class="star-icon">
    <!-- SVG ستاره گیت‌هاب -->
    <svg viewBox="0 0 16 16" width="28" height="28" fill="currentColor">
      <path d="M8 .25a.75.75 0 0 1 .673.418l1.882 3.815 4.21.612a.75.75 0 0 1 .416 1.279l-3.046 2.97.719 4.192a.75.75 0 0 1-1.088.791L8 12.347l-3.766 1.98a.75.75 0 0 1-1.088-.79l.72-4.194L.818 6.374a.75.75 0 0 1 .416-1.28l4.21-.611L7.327.668A.75.75 0 0 1 8 .25z"/>
    </svg>
  </div>
  
  <div class="content">
    <h3>این Repository روزانه به‌روزرسانی می‌شود</h3>
    <p>
      برای حمایت از پروژه و مستندات، و برای دریافت آپدیت‌های بعدی
      <strong>پر از مطالب بهتر و جدیدتر</strong>،
      لطفاً به پروژه <span class="highlight">⭐ ستاره</span> بدهید.
    </p>
  </div>
</div>

<style>
  .star-banner {
    display: flex;
    align-items: center;
    gap: 18px;
    background: linear-gradient(135deg, #0f172a, #1e293b);
    border: 1px solid #334155;
    border-radius: 16px;
    padding: 20px 24px;
    color: #e2e8f0;
    font-family: 'Vazirmatn', 'Tahoma', sans-serif;
    box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.4);
    direction: rtl;
    max-width: 680px;
    margin: 30px auto;
    position: relative;
    overflow: hidden;
  }

  .star-banner::before {
    content: '';
    position: absolute;
    top: -50%;
    right: -50%;
    width: 200%;
    height: 200%;
    background: radial-gradient(circle, rgba(251, 191, 36, 0.15) 0%, transparent 70%);
    animation: pulse 4s ease-in-out infinite;
  }

  .star-icon {
    flex-shrink: 0;
    width: 56px;
    height: 56px;
    background: linear-gradient(135deg, #fbbf24, #f59e0b);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    color: #1e293b;
    box-shadow: 0 0 20px rgba(251, 191, 36, 0.5);
    animation: bounce 2s infinite;
  }

  .content h3 {
    margin: 0 0 8px 0;
    font-size: 1.25rem;
    font-weight: 700;
    color: #f8fafc;
  }

  .content p {
    margin: 0;
    font-size: 1rem;
    line-height: 1.7;
    color: #cbd5e1;
  }

  .highlight {
    color: #fbbf24;
    font-weight: 700;
  }

  @keyframes bounce {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-6px); }
  }

  @keyframes pulse {
    0%, 100% { opacity: 0.6; }
    50% { opacity: 1; }
  }

  /* حالت موبایل */
  @media (max-width: 600px) {
    .star-banner {
      flex-direction: column;
      text-align: center;
      padding: 24px 20px;
    }
  }
</style>
---

# 📖 درباره پروژه

کتاب جامع آموزش Rust یک پروژه متن‌باز است که با هدف ارائه یک مرجع آموزشی دقیق، ساختاریافته و کاربردی برای یادگیری زبان برنامه‌نویسی Rust از سطح مقدماتی تا پیشرفته توسعه یافته است.

این پروژه تلاش می‌کند با ارائه مفاهیم به زبان فارسی روان و استفاده از مثال‌های واقعی، مسیر یادگیری Rust را برای فارسی‌زبانان هموارتر سازد.

---

# 🎯 اهداف پروژه

· 🦀 آموزش اصولی و گام‌به‌گام زبان Rust
· 🧠 تبیین مفاهیم پیچیده به زبان فارسی روان
· 💡 ارائه مثال‌های واقعی و قابل اجرا
· 🔐 آموزش عمیق مالکیت حافظه (Ownership) و سیستم Borrowing
· ⚡ آموزش برنامه‌نویسی هم‌زمان (Concurrency) و Async
· 🏗 ساخت پروژه‌های کاربردی و عملی
· 🌍 ایجاد یک مرجع فارسی متن‌باز و قابل توسعه

---

# 📚 سرفصل‌ها

ردیف عنوان فصل موضوع
## 00 مقدمه معرفی و نصب Rust

---

# 🚀 شروع مطالعه:
## بخش نخست: معرفی زبان برنامه نویسی Rust


---

# 🤝 مشارکت در توسعه

مشارکت در توسعه این پروژه برای همه آزاد و مورد استقبال است. اگر مایل به همکاری هستید، لطفاً پیش از ارسال Pull Request، فایل CONTRIBUTING.md را به‌دقت مطالعه فرمایید.

راه‌های مشارکت:

· 🐛 گزارش خطاها و اشکالات
· ✍️ اصلاح و بهبود محتوا
· ➕ افزودن فصل‌ها یا مثال‌های جدید
· 🌐 ترجمه و بازبینی متون
· ⭐ ستاره دادن به پروژه برای حمایت

---

# 📄 مجوز

این پروژه تحت مجوز MIT منتشر شده است. برای اطلاعات بیشتر فایل LICENSE را مطالعه کنید.

---

<p align="center">
  <sub>ساخته‌شده با ❤️ برای جامعه فارسی‌زبان Rust</sub>
</p>

</div>

---
