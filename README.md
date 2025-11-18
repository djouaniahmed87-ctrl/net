+ 5
- 5
تم تغيير الخطوط: 5 إضافات و 5 حذف
رقم سطر الملف الأصلي	رقم خط الاختلاف	تغيير خط الاختلاف
@@ -1,15 +1,15 @@
<!doctype html>
<html lang="ar">
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>404 — غير موجود</title>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>٤٠٤ — الصفحة غير موجودة — Dark-flix</title>
  <link rel="stylesheet" href="/assets/css/style.css">
</head>
<body>
  <main>
    <h1>404</h1>
    <h1>٤٠٤ — الصفحة غير موجودة</h1>
    <p>عذراً، الصفحة التي تبحث عنها غير موجودة.</p>
    <p><a href="/index.html">العودة إلى الصفحة الرئيسية</a></p>
  </main>
</body>
‎assets/css/style.css‎
+ 18
- 6
تم تغيير الخطوط: 18 إضافة و 6 حذف
رقم سطر الملف الأصلي	رقم خط الاختلاف	تغيير خط الاختلاف
@@ -1,6 +1,18 @@
/* ملف CSS أساسي لـ Dark-flix */
:root{--bg:#0b0b0d;--fg:#e6e6e6;--accent:#ff6b6b}
body{background:var(--bg);color:var(--fg);font-family:sans-serif;margin:0;padding:16px}
header{margin-bottom:16px}
a{color:var(--accent);text-decoration:none}
main{max-width:800px;margin:0 auto}
:root{
	--bg: #07070a;
	--text: #ffffff;
	--accent: #e50914;
	--muted: #cfcfcf;
	--card: #0c0c0f;
}
*{box-sizing:border-box}
body{background:var(--bg);color:var(--text);font-family:system-ui,-apple-system,Segoe UI,Roboto,"Helvetica Neue",Arial;margin:0;padding:20px}
header{display:flex;align-items:center;justify-content:space-between;margin-bottom:18px}
nav a{color:var(--accent);text-decoration:none;margin-left:8px}
.hero h2{margin:0 0 8px}
.movie-list{list-style:none;padding:0;margin:0}
.movie-list li{padding:6px 0}
.poster-placeholder{width:200px;height:300px;background:linear-gradient(180deg,#111,#222);display:inline-block}
.movie-page{max-width:900px;margin:0 auto}
.actions a{display:inline-block;background:var(--accent);color:#fff;padding:8px 12px;border-radius:6px;text-decoration:none;margin-left:8px}
‎index.html‎
+ 18
- 7
تم تغيير الخطوط: 18 إضافة و 7 حذف
رقم سطر الملف الأصلي	رقم خط الاختلاف	تغيير خط الاختلاف
@@ -1,9 +1,9 @@
<!doctype html>
<html lang="ar">
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Dark-flix — الصفحة الرئيسية</title>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Dark-flix — الرئيسية</title>
  <link rel="stylesheet" href="/assets/css/style.css">
</head>
<body>
@@ -15,11 +15,22 @@ <h1>Dark-flix</h1>
    </nav>
  </header>
  <main>
    <h2>مرحباً بك في Dark-flix</h2>
    <p>اختَر فيلمًا من صفحة <a href="/movies.html">الأفلام</a>.</p>
    <section class="hero">
      <h2>مرحبًا في Dark-flix</h2>
      <p>موقع تجريبي لعرض صفحات الأفلام — اختَر فيلمًا من صفحة جميع الأفلام.</p>
    </section>
    <section class="new-releases">
      <h3>إصدارات مختارة</h3>
      <ul>
        <li><a href="/movies/lilo-stitch.html">Lilo &amp; Stitch (2025)</a></li>
        <li><a href="/movies/minecraft.html">A Minecraft Movie (2025)</a></li>
        <li><a href="/movies/mickey17.html">Mickey 17 (2025)</a></li>
      </ul>
    </section>
  </main>
  <footer>
    <p>&copy; 2025 Dark-flix</p>
  </footer>
</body>
</html>
</html>
‎movies.html‎
+ 17
- 9
تم تغيير الأسطر: 17 إضافة و 9 حذف
رقم سطر الملف الأصلي	رقم خط الاختلاف	تغيير خط الاختلاف
@@ -1,23 +1,31 @@
<!doctype html>
<html lang="ar">
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Dark-flix — الأفلام</title>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>جميع الأفلام — Dark-flix</title>
  <link rel="stylesheet" href="/assets/css/style.css">
</head>
<body>
  <header>
    <h1>قائمة الأفلام</h1>
    <h1>جميع الأفلام</h1>
    <nav>
      <a href="/index.html">الرئيسية</a>
    </nav>
  </header>
  <main>
    <ul>
      <li><a href="/movies/inception.html">Inception</a></li>
      <li><a href="/movies/interstellar.html">Interstellar</a></li>
      <li><a href="/movies/the-matrix.html">The Matrix</a></li>
    <ul class="movie-list">
      <li><a href="/movies/lilo-stitch.html">Lilo &amp; Stitch (2025)</a></li>
      <li><a href="/movies/minecraft.html">A Minecraft Movie (2025)</a></li>
      <li><a href="/movies/mickey17.html">Mickey 17 (2025)</a></li>
      <li><a href="/movies/mission-final-reckoning.html">Mission: Impossible — The Final Reckoning (2025)</a></li>
      <li><a href="/movies/m3gan2.html">M3GAN 2.0 (2025)</a></li>
      <li><a href="/movies/the-conjuring-last-rites.html">The Conjuring: Last Rites (2025)</a></li>
      <li><a href="/movies/snow-white.html">Snow White (2025)</a></li>
      <li><a href="/movies/jurassic-world-rebirth.html">Jurassic World Rebirth (2025)</a></li>
      <li><a href="/movies/ne-zha-2.html">Ne Zha 2 (2025)</a></li>
      <li><a href="/movies/the-smashing-machine.html">The Smashing Machine (2025)</a></li>
      <li><a href="/movies/wicked-for-good.html">Wicked: For Good (2025)</a></li>
    </ul>
  </main>
  <footer>
‎movies/jurassic-world-rebirth.html‎
+ 31
تم تغيير الأسطر: 31 إضافة و 0 حذف
رقم سطر الملف الأصلي	رقم خط الاختلاف	تغيير خط الاختلاف
@@ -0,0 +1,31 @@
<!doctype html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Jurassic World Rebirth (2025) — Dark-flix</title>
  <link rel="stylesheet" href="/assets/css/style.css">
</head>
<body>
  <div class="movie-page">
    <header>
      <h1>Jurassic World Rebirth (2025)</h1>
      <nav><a href="/movies.html">العودة إلى قائمة الأفلام</a></nav>
    </header>
    <main>
      <div class="poster-placeholder" aria-hidden="true"></div>
      <section>
        <h2>نبذة</h2>
        <p>صفحة توضيحية لفيلم Jurassic World Rebirth (2025). استبدل هذا النص بالمعلومات الحقيقية والملصق.</p>
        <div class="actions">
          <a href="#">مشاهدة</a>
          <a href="#">تحميل</a>
        </div>
      </section>
    </main>
    <footer>
      <p>&copy; 2025 Dark-flix</p>
    </footer>
  </div>
</body>
</html>
‎movies/lilo-stitch.html‎
+ 31
تم تغيير الأسطر: 31 إضافة و 0 حذف
رقم سطر الملف الأصلي	رقم خط الاختلاف	تغيير خط الاختلاف
@@ -0,0 +1,31 @@
<!doctype html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Lilo &amp; Stitch (2025) — Dark-flix</title>
  <link rel="stylesheet" href="/assets/css/style.css">
</head>
<body>
  <div class="movie-page">
    <header>
      <h1>Lilo &amp; Stitch (2025)</h1>
      <nav><a href="/movies.html">العودة إلى قائمة الأفلام</a></nav>
    </header>
    <main>
      <div class="poster-placeholder" aria-hidden="true"></div>
      <section>
        <h2>نبذة</h2>
        <p>صفحة توضيحية لفيلم Lilo &amp; Stitch (2025). استبدل هذا النص بالمعلومات الحقيقية والملصق.</p>
        <div class="actions">
          <a href="#">مشاهدة</a>
          <a href="#">تحميل</a>
        </div>
      </section>
    </main>
    <footer>
      <p>&copy; 2025 Dark-flix</p>
    </footer>
  </div>
</body>
</html>
‎movies/m3gan2.html‎
+ 31
تم تغيير الأسطر: 31 إضافة و 0 حذف
رقم سطر الملف الأصلي	رقم خط الاختلاف	تغيير خط الاختلاف
@@ -0,0 +1,31 @@
<!doctype html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>M3GAN 2.0 (2025) — Dark-flix</title>
  <link rel="stylesheet" href="/assets/css/style.css">
</head>
<body>
  <div class="movie-page">
    <header>
      <h1>M3GAN 2.0 (2025)</h1>
      <nav><a href="/movies.html">العودة إلى قائمة الأفلام</a></nav>
    </header>
    <main>
      <div class="poster-placeholder" aria-hidden="true"></div>
      <section>
        <h2>نبذة</h2>
        <p>صفحة توضيحية لفيلم M3GAN 2.0 (2025). استبدل هذا النص بالمعلومات الحقيقية والملصق.</p>
        <div class="actions">
          <a href="#">مشاهدة</a>
          <a href="#">تحميل</a>
        </div>
      </section>
    </main>
    <footer>
      <p>&copy; 2025 Dark-flix</p>
    </footer>
  </div>
</body>
</html>
‎movies/mickey17.html‎
+ 31
تم تغيير الأسطر: 31 إضافة و 0 حذف
رقم سطر الملف الأصلي	رقم خط الاختلاف	تغيير خط الاختلاف
@@ -0,0 +1,31 @@
<!doctype html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Mickey 17 (2025) — Dark-flix</title>
  <link rel="stylesheet" href="/assets/css/style.css">
</head>
<body>
  <div class="movie-page">
    <header>
      <h1>Mickey 17 (2025)</h1>
      <nav><a href="/movies.html">العودة إلى قائمة الأفلام</a></nav>
    </header>
    <main>
      <div class="poster-placeholder" aria-hidden="true"></div>
      <section>
        <h2>نبذة</h2>
        <p>صفحة توضيحية لفيلم Mickey 17 (2025). استبدل هذا النص بالمعلومات الحقيقية والملصق.</p>
        <div class="actions">
          <a href="#">مشاهدة</a>
          <a href="#">تحميل</a>
        </div>
      </section>
    </main>
    <footer>
      <p>&copy; 2025 Dark-flix</p>
    </footer>
  </div>
</body>
</html>
‎movies/minecraft.html‎
+ 31
تم تغيير الأسطر: 31 إضافة و 0 حذف
رقم سطر الملف الأصلي	رقم خط الاختلاف	تغيير خط الاختلاف
@@ -0,0 +1,31 @@
<!doctype html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>A Minecraft Movie (2025) — Dark-flix</title>
  <link rel="stylesheet" href="/assets/css/style.css">
</head>
<body>
  <div class="movie-page">
    <header>
      <h1>A Minecraft Movie (2025)</h1>
      <nav><a href="/movies.html">العودة إلى قائمة الأفلام</a></nav>
    </header>
    <main>
      <div class="poster-placeholder" aria-hidden="true"></div>
      <section>
        <h2>نبذة</h2>
        <p>صفحة توضيحية لفيلم A Minecraft Movie (2025). استبدل هذا النص بالمعلومات الحقيقية والملصق.</p>
        <div class="actions">
          <a href="#">مشاهدة</a>
          <a href="#">تحميل</a>
        </div>
      </section>
    </main>
    <footer>
      <p>&copy; 2025 Dark-flix</p>
    </footer>
  </div>
</body>
</html>
‎movies/mission-final-reckoning.html‎
+ 31
تم تغيير الأسطر: 31 إضافة و 0 حذف
رقم سطر الملف الأصلي	رقم خط الاختلاف	تغيير خط الاختلاف
@@ -0,0 +1,31 @@
<!doctype html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Mission: Impossible — The Final Reckoning (2025) — Dark-flix</title>
  <link rel="stylesheet" href="/assets/css/style.css">
</head>
<body>
  <div class="movie-page">
    <header>
      <h1>Mission: Impossible — The Final Reckoning (2025)</h1>
      <nav><a href="/movies.html">العودة إلى قائمة الأفلام</a></nav>
    </header>
    <main>
      <div class="poster-placeholder" aria-hidden="true"></div>
      <section>
        <h2>نبذة</h2>
        <p>صفحة توضيحية لفيلم Mission: Impossible — The Final Reckoning (2025). استبدل هذا النص بالمعلومات الحقيقية والملصق.</p>
        <div class="actions">
          <a href="#">مشاهدة</a>
          <a href="#">تحميل</a>
        </div>
      </section>
    </main>
    <footer>
      <p>&copy; 2025 Dark-flix</p>
    </footer>
  </div>
</body>
</html>
‎movies/ne-zha-2.html‎
+ 31
تم تغيير الأسطر: 31 إضافة و 0 حذف
رقم سطر الملف الأصلي	رقم خط الاختلاف	تغيير خط الاختلاف
@@ -0,0 +1,31 @@
<!doctype html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Ne Zha 2 (2025) — Dark-flix</title>
  <link rel="stylesheet" href="/assets/css/style.css">
</head>
<body>
  <div class="movie-page">
    <header>
      <h1>Ne Zha 2 (2025)</h1>
      <nav><a href="/movies.html">العودة إلى قائمة الأفلام</a></nav>
    </header>
    <main>
      <div class="poster-placeholder" aria-hidden="true"></div>
      <section>
        <h2>نبذة</h2>
        <p>صفحة توضيحية لفيلم Ne Zha 2 (2025). استبدل هذا النص بالمعلومات الحقيقية والملصق.</p>
        <div class="actions">
          <a href="#">مشاهدة</a>
          <a href="#">تحميل</a>
        </div>
      </section>
    </main>
    <footer>
      <p>&copy; 2025 Dark-flix</p>
    </footer>
  </div>
</body>
</html>
‎movies/snow-white.html‎
+ 31
تم تغيير الأسطر: 31 إضافة و 0 حذف
رقم سطر الملف الأصلي	رقم خط الاختلاف	تغيير خط الاختلاف
@@ -0,0 +1,31 @@
<!doctype html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Snow White (2025) — Dark-flix</title>
  <link rel="stylesheet" href="/assets/css/style.css">
</head>
<body>
  <div class="movie-page">
    <header>
      <h1>Snow White (2025)</h1>
      <nav><a href="/movies.html">العودة إلى قائمة الأفلام</a></nav>
    </header>
    <main>
      <div class="poster-placeholder" aria-hidden="true"></div>
      <section>
        <h2>نبذة</h2>
        <p>صفحة توضيحية لفيلم Snow White (2025). استبدل هذا النص بالمعلومات الحقيقية والملصق.</p>
        <div class="actions">
          <a href="#">مشاهدة</a>
          <a href="#">تحميل</a>
        </div>
      </section>
    </main>
    <footer>
      <p>&copy; 2025 Dark-flix</p>
    </footer>
  </div>
</body>
</html>
‎movies/the-conjuring-last-rites.html‎
+ 31
تم تغيير الأسطر: 31 إضافة و 0 حذف
رقم سطر الملف الأصلي	رقم خط الاختلاف	تغيير خط الاختلاف
@@ -0,0 +1,31 @@
<!doctype html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>The Conjuring: Last Rites (2025) — Dark-flix</title>
  <link rel="stylesheet" href="/assets/css/style.css">
</head>
<body>
  <div class="movie-page">
    <header>
      <h1>The Conjuring: Last Rites (2025)</h1>
      <nav><a href="/movies.html">العودة إلى قائمة الأفلام</a></nav>
    </header>
    <main>
      <div class="poster-placeholder" aria-hidden="true"></div>
      <section>
        <h2>نبذة</h2>
        <p>صفحة توضيحية لفيلم The Conjuring: Last Rites (2025). استبدل هذا النص بالمعلومات الحقيقية والملصق.</p>
        <div class="actions">
          <a href="#">مشاهدة</a>
          <a href="#">تحميل</a>
        </div>
      </section>
    </main>
    <footer>
      <p>&copy; 2025 Dark-flix</p>
    </footer>
  </div>
</body>
</html>
‎movies/the-smashing-machine.html‎
+ 31
تم تغيير الأسطر: 31 إضافة و 0 حذف
رقم سطر الملف الأصلي	رقم خط الاختلاف	تغيير خط الاختلاف
@@ -0,0 +1,31 @@
<!doctype html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>The Smashing Machine (2025) — Dark-flix</title>
  <link rel="stylesheet" href="/assets/css/style.css">
</head>
<body>
  <div class="movie-page">
    <header>
      <h1>The Smashing Machine (2025)</h1>
      <nav><a href="/movies.html">العودة إلى قائمة الأفلام</a></nav>
    </header>
    <main>
      <div class="poster-placeholder" aria-hidden="true"></div>
      <section>
        <h2>نبذة</h2>
        <p>صفحة توضيحية لفيلم The Smashing Machine (2025). استبدل هذا النص بالمعلومات الحقيقية والملصق.</p>
        <div class="actions">
          <a href="#">مشاهدة</a>
          <a href="#">تحميل</a>
        </div>
      </section>
    </main>
    <footer>
      <p>&copy; 2025 Dark-flix</p>
    </footer>
  </div>
</body>
</html>
‎movies/wicked-for-good.html‎
+ 31
تم تغيير الأسطر: 31 إضافة و 0 حذف
رقم سطر الملف الأصلي	رقم خط الاختلاف	تغيير خط الاختلاف
@@ -0,0 +1,31 @@
<!doctype html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Wicked: For Good (2025) — Dark-flix</title>
  <link rel="stylesheet" href="/assets/css/style.css">
</head>
<body>
  <div class="movie-page">
    <header>
      <h1>Wicked: For Good (2025)</h1>
      <nav><a href="/movies.html">العودة إلى قائمة الأفلام</a></nav>
    </header>
    <main>
      <div class="poster-placeholder" aria-hidden="true"></div>
      <section>
        <h2>نبذة</h2>
        <p>صفحة توضيحية لفيلم Wicked: For Good (2025). استبدل هذا النص بالمعلومات الحقيقية والملصق.</p>
        <div class="actions">
          <a href="#">مشاهدة</a>
          <a href="#">تحميل</a>
        </div>
      </section>
    </main>
    <footer>
      <p>&copy; 2025 Dark-flix</p>
    </footer>
  </div>
</body>
</html>
