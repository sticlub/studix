# studix

<!DOCTYPE html>
<html lang="fa" dir="rtl">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>درباره ما | Studix</title>

    <link rel="stylesheet" href="about.css">
    <link rel="stylesheet" href="footer.css">

    <style>
        /* Project Information Card */

        .project-info {
            padding: 60px 8%;
            text-align: center;
        }

        .project-info-header {
            margin-bottom: 30px;
        }

        .project-info-header h2 {
            color: #302544;
            font-size: 28px;
            margin: 15px 0;
        }

        .project-info-header p {
            color: #777;
            font-size: 14px;
        }

        .info-card {
            max-width: 650px;
            margin: 0 auto;
            padding: 35px;
            background: linear-gradient(135deg, #eee7ff, #e4edff);
            border: 1px solid #e4d8ff;
            border-radius: 25px;
            box-shadow: 0 10px 30px rgba(100, 75, 150, 0.10);
            text-align: right;
        }

        .info-card-top {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 15px;
            color: #7952b5;
        }

        .info-card-top h3 {
            font-size: 22px;
        }

        .info-star {
            font-size: 22px;
        }

        .school-description {
            text-align: center;
            line-height: 2.2;
            color: #51465f;
            margin: 20px 0;
        }

        .info-divider {
            height: 1px;
            background: #d5c6ef;
            margin: 25px 0;
        }

        .info-item {
            display: flex;
            align-items: center;
            gap: 18px;
            padding: 16px;
            margin: 12px 0;
            background: rgba(255, 255, 255, 0.65);
            border-radius: 15px;
        }

        .info-icon {
            width: 42px;
            height: 42px;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
            background: #eee5ff;
            color: #936ac6;
            border-radius: 12px;
            font-size: 22px;
        }

        .info-label {
            color: #8d78a9;
            font-size: 13px;
        }

        .info-item h4 {
            color: #352a47;
            font-size: 15px;
            margin: 7px 0 0;
        }

        .info-footer {
            text-align: center;
            color: #8965b5;
            font-size: 13px;
            margin-top: 25px;
        }

        @media (max-width: 600px) {
            .info-card {
                padding: 22px;
            }

            .info-item h4 {
                font-size: 13px;
            }

            .project-info-header h2 {
                font-size: 23px;
            }
        }
    </style>

</head>

<body>

    <header class="site-header">
        <nav class="nav-wrap">

            <span class="brand">✦ Studix</span>

            <ul class="nav-list">
                <li><a href="./index.html">صفحه اصلی</a></li>
                <li><a href="./about.html">درباره ما</a></li>
                <li><a href="./login.html">ورود / ثبت‌نام</a></li>
            </ul>

        </nav>
    </header>

    <main>

        <!-- About Story -->

        <section class="about-story">

            <span class="small-title">OUR STORY</span>

            <h2>داستان ما چیست؟</h2>

            <p>
                Studix با یک ایده ساده شکل گرفت:
                ایجاد فضایی که برنامه‌ریزی و مدیریت
                فعالیت‌های روزانه را آسان‌تر کند.

                ما می‌خواهیم همه ابزارهای موردنیاز
                برای نظم دادن به روزها را در یک محیط
                ساده و کاربردی کنار هم قرار دهیم.

                هدف ما کمک به ساختن روزهایی منظم‌تر،
                افزایش تمرکز و مدیریت بهتر زمان است.
            </p>

        </section>

        <!-- Our Goals -->

        <section class="about-goals">

            <span class="small-title">OUR GOALS</span>

            <h2>هدف ما</h2>

            <div class="goal-grid">

                <div class="goal-card">
                    <div class="goal-icon">◷</div>
                    <h3>مدیریت زمان</h3>
                    <p>
                        استفاده بهتر از زمان و برنامه‌ریزی برای فعالیت‌های روزانه.
                    </p>
                </div>

                <div class="goal-card">
                    <div class="goal-icon">✎</div>
                    <h3>ثبت ایده‌ها</h3>
                    <p>
                        نگهداری یادداشت‌ها، ایده‌ها و مطالب مهم در یک مکان.
                    </p>
                </div>

                <div class="goal-card">
                    <div class="goal-icon">▦</div>
                    <h3>برنامه‌ریزی</h3>
                    <p>
                        سامان‌دهی کارها و مشخص کردن اولویت‌های روزانه.
                    </p>
                </div>

                <div class="goal-card">
                    <div class="goal-icon">✓</div>
                    <h3>پیشرفت</h3>
                    <p>
                        پیگیری فعالیت‌ها و حرکت قدم‌به‌قدم به سمت اهداف.
                    </p>
                </div>

            </div>

        </section>

        <!-- Project Information -->

        <section class="project-info">

            <div class="project-info-header">

                <span class="small-title">ABOUT THE CREATORS</span>

                <h2>درباره سازندگان Studix</h2>

                <p>
                    آشنایی با طراحان این وب‌سایت و مجموعه آموزشی ما
                </p>

            </div>

            <div class="info-card">

                <div class="info-card-top">
                    
                    <h3>اطلاعات پروژه</h3>
                 
                </div>

                <p class="school-description">
                    ما دانش‌آموزان دبیرستان دوره اول فرزانگان ۶ هستیم.
                    این وب‌سایت را در دوران تحصیل در پایه هشتم طراحی کردیم.
                </p>

                <div class="info-divider"></div>

                <div class="info-item">

                    <span class="info-icon">✎</span>

                    <div>
                        <span class="info-label">طراحان وب‌سایت</span>
                        <h4>نیکا شکورزارع و انیتا عباسی</h4>
                    </div>

                </div>

                <div class="info-item">

                    <span class="info-icon">♙</span>

                    <div>
                        <span class="info-label">دبیر راهنما</span>
                        <h4>سرکار خانم زهرا کرباسی</h4>
                    </div>

                </div>

                <div class="info-item">

                    <span class="info-icon">⌂</span>

                    <div>
                        <span class="info-label">مدیریت محترم مدرسه</span>
                        <h4>سرکار خانم میناوند</h4>
                    </div>

                </div>

                <div class="info-footer">
                    ساخته‌شده با علاقه و خلاقیت برای Studix ♥
                </div>

            </div>

        </section>

    </main>

    <!-- Footer -->

    <footer class="site-footer">

        <div class="footer-container">

            <div class="footer-about">

                <h2 class="footer-logo">✦ Studix</h2>

                <p>
                    Studix همراه تو برای برنامه‌ریزی بهتر،
                    مدیریت زمان و ساختن روزهایی منظم‌تر است.
                    قدم‌های کوچک، موفقیت‌های بزرگ می‌سازند!
                </p>

            </div>

            <div class="footer-links">

                <h3>دسترسی سریع</h3>

                <ul>
                    <li><a href="./index.html">صفحه اصلی</a></li>
                    <li><a href="./about.html">درباره ما</a></li>
                    <li><a href="notebook.html">دفترچه یادداشت</a></li>
                    <li><a href="calendar.html">تقویم</a></li>
                    <li><a href="planner.html">برنامه‌ریزی</a></li>
                </ul>

            </div>

            <div class="footer-contact">

                <h3>راه‌های ارتباطی</h3>

                <ul>

                    <li>
                        <span>✉</span>
                        <a href="mailto:studix@example.com">
                            ایمیل ما
                        </a>
                    </li>

                    <li>
                        <span>◎</span>
                        <a href="https://web.bale.ai/chat?uid=5225285235">
                            بله
                        </a>
                    </li>

                    <li>
                        <span>⌘</span>
                        <a href="#">
                            گیت‌هاب
                        </a>
                    </li>

                </ul>

            </div>

        </div>

        <div class="footer-bottom">

            <p>© تمامی حقوق برای Studix محفوظ است.</p>

            <p>ساخته شده با ♥ برای برنامه‌ریزی بهتر</p>

        </div>

    </footer>

</body>
</html>

