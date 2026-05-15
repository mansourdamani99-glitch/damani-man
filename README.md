<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>الحقني | المساعدة العاجلة على الطريق - الفضاء الذكي</title>
    <!-- Fonts & Icons -->
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Cairo', sans-serif;
            background: radial-gradient(ellipse at 30% 40%, #0a0f1e, #03050b);
            color: #eef5ff;
            scroll-behavior: smooth;
            overflow-x: hidden;
            position: relative;
        }

        /* Stars background - enhanced with twinkling */
        .stars {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
            overflow: hidden;
        }

        .star {
            position: absolute;
            background-color: #fff;
            border-radius: 50%;
            opacity: 0.8;
            box-shadow: 0 0 8px rgba(255,255,200,0.8);
            animation: floatStar linear infinite;
        }

        @keyframes floatStar {
            0% {
                transform: translateY(0vh) translateX(0) rotate(0deg);
                opacity: 0.3;
            }
            50% {
                opacity: 1;
            }
            100% {
                transform: translateY(100vh) translateX(20px) rotate(360deg);
                opacity: 0.2;
            }
        }

        @keyframes twinkle {
            0% { opacity: 0.1; transform: scale(0.8); background: #fff9c4; box-shadow: 0 0 2px #fff;}
            50% { opacity: 1; transform: scale(1.4); background: #ffffaa; box-shadow: 0 0 12px gold;}
            100% { opacity: 0.1; transform: scale(0.8); background: #fff9c4; box-shadow: 0 0 2px #fff;}
        }
        
        /* Extra glowing star */
        .glowing-star {
            animation: twinkle 2.5s infinite ease-in-out;
        }

        /* Main content layer */
        .container {
            position: relative;
            z-index: 2;
            max-width: 1400px;
            margin: 0 auto;
            padding: 1rem 2rem;
        }

        /* Glowing text */
        .glow-text {
            text-shadow: 0 0 6px #b0f0ff, 0 0 12px #4effdc, 0 0 20px #00a6c4;
            transition: all 0.3s ease;
        }

        h1, h2, h3, .logo {
            font-weight: 700;
        }

        h2 {
            font-size: 2rem;
            margin-bottom: 1rem;
            border-right: 4px solid #0ff;
            padding-right: 1rem;
            display: inline-block;
            text-shadow: 0 0 5px cyan;
        }

        /* Navigation */
        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            background: rgba(0,0,0,0.65);
            backdrop-filter: blur(12px);
            border-radius: 60px;
            padding: 0.8rem 2rem;
            margin-bottom: 2rem;
            border: 1px solid rgba(0,255,255,0.2);
            box-shadow: 0 0 20px rgba(0,180,220,0.2);
        }

        .logo i {
            font-size: 2rem;
            color: #0ff;
            margin-left: 0.5rem;
        }

        .nav-links {
            display: flex;
            gap: 1rem;
            flex-wrap: wrap;
        }

        .nav-links a {
            color: #eef5ff;
            text-decoration: none;
            font-weight: 500;
            padding: 0.5rem 1rem;
            border-radius: 40px;
            transition: 0.2s;
            letter-spacing: 0.5px;
            position: relative;
        }

        .nav-links a:hover, .nav-links a.active {
            background: rgba(0, 255, 255, 0.2);
            text-shadow: 0 0 6px cyan;
            box-shadow: 0 0 10px rgba(0,255,255,0.4);
        }
        
        /* Page sections */
        .page {
            display: none;
            animation: fadeSlide 0.5s ease-out;
            background: rgba(8, 12, 25, 0.55);
            backdrop-filter: blur(2px);
            border-radius: 2rem;
            padding: 2rem;
            margin-top: 1rem;
            border: 1px solid rgba(0, 255, 255, 0.25);
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
        }

        .active-page {
            display: block;
        }

        @keyframes fadeSlide {
            from { opacity: 0; transform: translateY(15px);}
            to { opacity: 1; transform: translateY(0);}
        }

        /* Cards grid */
        .services-grid, .features-grid, .faq-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 1.8rem;
            margin-top: 2rem;
        }

        .card {
            background: rgba(0, 0, 0, 0.65);
            backdrop-filter: blur(5px);
            border-radius: 1.5rem;
            padding: 1.5rem;
            transition: 0.25s;
            border: 1px solid rgba(0, 255, 255, 0.3);
            box-shadow: 0 8px 20px rgba(0,0,0,0.5);
        }

        .card i {
            font-size: 2.5rem;
            color: #0ff;
            margin-bottom: 1rem;
        }

        .card h3 {
            margin-bottom: 0.8rem;
            font-size: 1.5rem;
        }

        .card p {
            color: #ccddf8;
            line-height: 1.5;
        }

        .card:hover {
            transform: translateY(-8px);
            border-color: #0ff;
            box-shadow: 0 0 25px rgba(0,255,255,0.4);
        }

        /* Book-style flip pages for About section */
        .book-container {
            perspective: 1500px;
            margin: 2rem auto;
            max-width: 900px;
        }
        .book {
            position: relative;
            width: 100%;
            height: 480px;
            transform-style: preserve-3d;
        }
        .page-flip {
            position: absolute;
            width: 100%;
            height: 100%;
            background: rgba(10, 20, 35, 0.85);
            backdrop-filter: blur(12px);
            border-radius: 1rem;
            padding: 2rem;
            border: 1px solid rgba(0, 255, 255, 0.5);
            box-shadow: 0 0 25px rgba(0,255,255,0.3);
            backface-visibility: hidden;
            transition: transform 0.8s cubic-bezier(0.23, 1, 0.32, 1);
            overflow-y: auto;
            color: #eef5ff;
        }
        .page-front {
            transform: rotateY(0deg);
            z-index: 2;
        }
        .page-back {
            transform: rotateY(180deg);
            z-index: 1;
        }
        .flipped .page-front {
            transform: rotateY(-180deg);
        }
        .flipped .page-back {
            transform: rotateY(0deg);
        }
        .book-controls {
            display: flex;
            justify-content: center;
            gap: 1.5rem;
            margin-top: 1.5rem;
        }
        .book-btn {
            background: rgba(0, 255, 255, 0.2);
            border: 1px solid cyan;
            padding: 0.5rem 1.8rem;
            border-radius: 40px;
            font-weight: bold;
            cursor: pointer;
            transition: 0.2s;
            color: cyan;
        }
        .book-btn:hover {
            background: cyan;
            color: #010101;
            box-shadow: 0 0 15px cyan;
        }
        .page-content h3 {
            color: #0ff;
            font-size: 1.8rem;
            margin-bottom: 1rem;
            border-right: 3px solid cyan;
            padding-right: 1rem;
        }
        .page-content p {
            line-height: 1.8;
            margin-bottom: 1rem;
            font-size: 1.05rem;
        }
        
        /* App download section */
        .app-showcase {
            background: rgba(0, 10, 25, 0.6);
            border-radius: 2rem;
            padding: 2rem;
            border: 1px solid rgba(0,255,255,0.4);
            margin-bottom: 2rem;
        }
        .download-buttons {
            display: flex;
            gap: 1.5rem;
            justify-content: center;
            flex-wrap: wrap;
            margin: 2rem 0;
        }
        .download-btn {
            background: linear-gradient(135deg, #1e2a3a, #0a0f1a);
            border: 1px solid cyan;
            padding: 0.8rem 2rem;
            border-radius: 60px;
            color: white;
            font-weight: bold;
            transition: 0.2s;
            text-decoration: none;
            display: inline-flex;
            align-items: center;
            gap: 0.7rem;
        }
        .download-btn i {
            font-size: 1.8rem;
            color: cyan;
        }
        .download-btn:hover {
            transform: scale(1.05);
            background: #0ff;
            color: black;
            box-shadow: 0 0 20px cyan;
        }
        .benefits-grid-alt {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px,1fr));
            gap: 1.5rem;
            margin: 2rem 0;
        }
        .highlight-card {
            background: rgba(0, 255, 255, 0.08);
            border-radius: 1.2rem;
            padding: 1.2rem;
            text-align: center;
            border: 1px solid rgba(0,255,255,0.3);
        }
        .btn {
            background: linear-gradient(95deg, #00b8b0, #0088aa);
            border: none;
            padding: 0.7rem 1.4rem;
            border-radius: 2rem;
            font-family: 'Cairo', sans-serif;
            font-weight: bold;
            color: white;
            cursor: pointer;
            transition: 0.2s;
            box-shadow: 0 0 8px cyan;
            font-size: 1rem;
        }
        .btn-outline {
            background: transparent;
            border: 1px solid #0ff;
            color: #0ff;
        }
        .btn:hover {
            transform: scale(1.02);
            background: #00d4ff;
            color: #010101;
            box-shadow: 0 0 15px cyan;
        }
        .footer-social {
            margin-top: 3rem;
            background: rgba(0,0,0,0.7);
            backdrop-filter: blur(12px);
            border-radius: 2rem;
            padding: 2rem;
            border: 1px solid rgba(0,255,255,0.3);
            text-align: center;
        }
        .social-icons {
            display: flex;
            justify-content: center;
            gap: 2rem;
            margin: 1.5rem 0;
            flex-wrap: wrap;
        }
        .social-icons a {
            color: #0ff;
            font-size: 2rem;
            transition: 0.2s;
            display: inline-block;
        }
        .social-icons a:hover {
            transform: scale(1.2);
            text-shadow: 0 0 15px cyan;
            color: white;
        }
        .contact-info p {
            margin: 0.5rem 0;
            font-size: 1rem;
        }
        hr {
            border-color: rgba(0,255,255,0.3);
            margin: 1rem 0;
        }
        @media (max-width: 780px) {
            .container { padding: 1rem; }
            nav { flex-direction: column; gap: 1rem; }
            h2 { font-size: 1.6rem; }
            .book { height: 580px; }
        }
        .developer-section {
            display: flex;
            justify-content: center;
            gap: 2rem;
            flex-wrap: wrap;
            margin: 1rem 0;
        }
        .dev-card {
            display: flex;
            align-items: center;
            gap: 0.8rem;
            background: rgba(0, 20, 40, 0.6);
            backdrop-filter: blur(10px);
            padding: 0.5rem 1.5rem;
            border-radius: 3rem;
            border: 1px solid rgba(0,255,200,0.5);
        }
        .fading-star {
            display: inline-block;
            font-size: 1.3rem;
            color: #ffdd44;
            text-shadow: 0 0 8px gold;
            animation: starFade 1.8s infinite ease-in-out;
        }
        @keyframes starFade {
            0% { opacity: 0.2; transform: scale(0.8);}
            100% { opacity: 1; transform: scale(1.2);}
        }
    </style>
</head>
<body>
<div class="stars" id="starsContainer"></div>
<div class="container">
    <nav>
        <div class="logo glow-text"><i class="fas fa-car-crash"></i> الحقني</div>
        <div class="nav-links" id="navLinks">
            <a href="#" data-page="home" class="active">🏠 الرئيسية</a>
            <a href="#" data-page="services">🛠️ الخدمات</a>
            <a href="#" data-page="about">📖 نبذة عن الموقع</a>
            <a href="#" data-page="ourapp">📱 تطبيقنا</a>
            <a href="#" data-page="features">✨ الميزات</a>
            <a href="#" data-page="faq">❓ الأسئلة</a>
            <a href="#" data-page="contact">📞 تواصل</a>
        </div>
    </nav>

    <!-- الرئيسية -->
    <div id="home" class="page active-page">
        <h2 class="glow-text">⭐ مرحباً بك في الحقني</h2>
        <p style="font-size:1.2rem; margin-top:1rem;">تطبيق المساعدة العاجلة للسيارات والشاحنات في الجزائر — 24 ساعة، سرعة فائقة، خدمات متكاملة.</p>
        <div class="services-grid" style="margin-top:2rem;">
            <div class="card"><i class="fas fa-wrench"></i><h3>ميكانيكي متنقل</h3><p>إصلاح عاجل في موقع العطل.</p></div>
            <div class="card"><i class="fas fa-gas-pump"></i><h3>توصيل وقود</h3><p>نفذ البنزين؟ نوصل لك الوقود أينما كنت.</p></div>
            <div class="card"><i class="fas fa-oil-can"></i><h3>زيوت وقطع غيار</h3><p>توصيل الزيوت المناسبة وقطع الغيار.</p></div>
            <div class="card"><i class="fas fa-truck"></i><h3>ديبناج (سحب)</h3><p>شاحنة رفع لنقل سيارتك إلى أقرب ورشة.</p></div>
        </div>
        <div class="extra-sections" style="margin-top:2rem;">
            <div class="info-block" style="background:rgba(5,10,25,0.7); border-radius:1.8rem; padding:1.5rem;">
                <h3><i class="fas fa-rocket"></i> مساعدتك خطوة واحدة</h3>
                <p>اختر الخدمة المناسبة، حدد موقعك، وسيصل فريقنا خلال دقائق. نحن نغطي الطرق السريعة والمناطق الحضرية في الجزائر.</p>
            </div>
        </div>
    </div>

    <!-- الخدمات -->
    <div id="services" class="page">
        <h2 class="glow-text">🚛 جميع الخدمات</h2>
        <div class="services-grid">
            <div class="card"><i class="fas fa-tools"></i><h3>إصلاح ميكانيكي</h3><p>ميكانيكي محترف يصل إلى موقعك خلال دقائق.</p></div>
            <div class="card"><i class="fas fa-tint"></i><h3>توصيل الزيوت</h3><p>زيت محرك, ناقل حركة, فرامل حسب الطلب.</p></div>
            <div class="card"><i class="fas fa-charging-station"></i><h3>توصيل الوقود</h3><p>بنزين، ديزل، غاز — نصل لأي مكان.</p></div>
            <div class="card"><i class="fas fa-car-battery"></i><h3>بطارية وقطع غيار</h3><p>توصيل بطاريات، إطارات، قطع غيار أصلية.</p></div>
            <div class="card"><i class="fas fa-map-marked-alt"></i><h3>توجيه إلى ورشات</h3><p>أقرب ورشة تصليح معتمدة.</p></div>
            <div class="card"><i class="fas fa-truck-moving"></i><h3>خدمة السحب</h3><p>سيارة ديبناج مجهزة لسحب جميع أنواع المركبات.</p></div>
        </div>
    </div>

    <!-- نبذة عن الموقع (كتاب متحرك) -->
    <div id="about" class="page">
        <h2 class="glow-text">📖 نبذة عن الموقع</h2>
        <div class="book-container">
            <div class="book" id="flipBook">
                <div class="page-flip page-front">
                    <div class="page-content">
                        <h3><i class="fas fa-star-of-life"></i> رؤيتنا</h3>
                        <p>“الحقني” منصة ذكية جزائرية 100% تهدف إلى إنقاذ السائقين من عناء البحث عن المساعدة عند تعطل مركباتهم على الطريق. نقدم خدمات الطوارئ المتنقلة (ميكانيكي، وقود، زيوت، ديبناج) بضغطة زر واحدة. نؤمن بأن كل دقيقة تأخير قد تكلفك وقتاً وأعصاباً، لذلك صممنا النظام ليكون فائق السرعة والموثوقية.</p>
                        <p>فريقنا يتكون من مهندسين ومطورين جزائريين خبراء في تقنيات GPS والذكاء الاصطناعي لتوجيه أقرب مزود خدمة إليك بدقة خارقة.</p>
                    </div>
                </div>
                <div class="page-flip page-back">
                    <div class="page-content">
                        <h3><i class="fas fa-globe-africa"></i> قصة النجاح والتوسع</h3>
                        <p>بدأت فكرة “الحقني” على طرقات الجزائر السريعة حيث يواجه السائقون صعوبة في إيجاد ميكانيكي أو ورشة موثوقة. اليوم، نخدم أكثر من 15 ولاية، ونخطط للتوسع إلى كامل التراب الوطني. نعمل على تطوير واجهة عربية بسيطة تدعم خاصية هز الهاتف للتبليغ العاجل، وتحديد الموقع التلقائي، ومتابعة الطلب لحظة بلحظة.</p>
                        <p>نطمح لأن نكون أول تطبيق عربي رائد في مجال خدمات الطريق، ونقدم تجربة سلسة وآمنة ومجانية تماماً للمستخدمين. مع “الحقني” ، الطريق دائماً آمن.</p>
                    </div>
                </div>
            </div>
            <div class="book-controls">
                <button class="book-btn" id="prevPageBtn">➡️ الصفحة السابقة</button>
                <button class="book-btn" id="nextPageBtn">الصفحة التالية ⬅️</button>
            </div>
        </div>
        <p style="text-align:center; margin-top:1rem;">✨ تصفح كالكتاب، تعرف على مهمتنا ✨</p>
    </div>

    <!-- تطبيقنا (كانت طلباتي سابقاً) - محتوى مطول عن التطبيق والحلول والتحميل -->
    <div id="ourapp" class="page">
        <h2 class="glow-text">📱 تطبيقنا - الحقني في جيبك</h2>
        <div class="app-showcase">
            <h3><i class="fas fa-mobile-alt"></i> فكرة التطبيق وكيفية حل مشكلاتكم</h3>
            <p>تطبيق "الحقني" ليس مجرد منصة طلب مساعدة، بل هو نظام متكامل يعتمد على الذكاء الجغرافي لربطك بأقرب ميكانيكي أو شاحنة سحب أو مزود وقود في أقل من 30 ثانية. بفضل واجهته البسيطة، يمكنك طلب الخدمة، تحديد موقعك، ومتابعة الحالة (قيد الانتظار، قيد التنفيذ، مكتمل). نحن نحل مشكلة العزلة على الطرقات، صعوبة العثور على ورشة في الليل، ونقص التواصل مع المهنيين الموثوقين. تطبيقنا متاح لجميع السيارات والشاحنات، ويعمل حتى في المناطق ذات التغطية الضعيفة عبر الإرسال الذكي للرسائل.</p>
            
            <h3 style="margin-top:1.5rem;"><i class="fas fa-download"></i> كيفية تحميل التطبيق</h3>
            <div class="download-buttons">
                <a href="#" class="download-btn"><i class="fab fa-google-play"></i> تحميل من Google Play</a>
                <a href="#" class="download-btn"><i class="fab fa-apple"></i> تحميل من App Store</a>
                <a href="#" class="download-btn"><i class="fas fa-globe"></i> النسخة الإلكترونية</a>
            </div>
            <p style="margin-top:0.5rem;">🔹 النسخة الأولى متاحة الآن مجاناً 🔹</p>
            
            <div class="benefits-grid-alt">
                <div class="highlight-card"><i class="fas fa-check-circle" style="color:#0ff; font-size:2rem;"></i><h3>سهولة الاستخدام</h3><p>ثلاث خطوات فقط: اختر الخدمة → حدد موقعك → أرسل الطلب</p></div>
                <div class="highlight-card"><i class="fas fa-bell" style="color:#0ff; font-size:2rem;"></i><h3>إشعارات فورية</h3><p>تلقَّ إشعارات بحالة طلبك وتحديثات وصول المساعدة</p></div>
                <div class="highlight-card"><i class="fas fa-shield-virus" style="color:#0ff; font-size:2rem;"></i><h3>أمان تام</h3><p>جميع مزودي الخدمة تمت مراجعتهم ولديهم تقييمات شفافة</p></div>
                <div class="highlight-card"><i class="fas fa-headset" style="color:#0ff; font-size:2rem;"></i><h3>دعم على مدار الساعة</h3><p>فريق متخصص للرد على استفساراتكم وحل أي مشكلة</p></div>
            </div>
            <div style="background: rgba(0,0,0,0.4); border-radius: 1.5rem; padding:1.2rem; text-align:center;">
                <p><i class="fas fa-star" style="color: gold;"></i> <strong>مميزات حصرية:</strong> هز الهاتف للطلب العاجل، مشاركة الموقع الحي، إمكانية إلغاء الطلب، وتقييم الخدمة بعد الانتهاء.</p>
                <button class="btn" style="margin-top:1rem;" onclick="alert('🚀 سيتم توجيهك إلى متجر التطبيقات قريباً! حالياً يمكنك طلب المساعدة من صفحة الرئيسية')">ابدأ الآن - اطلب المساعدة</button>
            </div>
        </div>
        <p style="text-align:center; margin-top:0.5rem;">⭐ نحن نؤمن بثورة خدمات الطريق في العالم العربي، الحقني هو رفيق دربك الموثوق ⭐</p>
    </div>

    <!-- الميزات -->
    <div id="features" class="page">
        <h2 class="glow-text">💎 مميزات التطبيق الفريدة</h2>
        <div class="features-grid">
            <div class="card"><i class="fas fa-bolt"></i><h3>هز الهاتف للتبليغ</h3><p>هز جهازك لفتح طلب مساعدة بسرعة البرق.</p></div>
            <div class="card"><i class="fas fa-moon"></i><h3>وضع ليلي مذهل</h3><p>واجهة مريحة مع نجوم متلألئة ليلاً.</p></div>
            <div class="card"><i class="fas fa-chart-line"></i><h3>متابعة الطلبات</h3><p>حالة الطلب: انتظار، تنفيذ، مكتمل، ملغي.</p></div>
            <div class="card"><i class="fas fa-map-pin"></i><h3>GPS دقيق</h3><p>تحديد موقعك وإرسال رابط Google Maps.</p></div>
            <div class="card"><i class="fas fa-shield-alt"></i><h3>أمان وخصوصية</h3><p>بياناتك آمنة بالكامل.</p></div>
            <div class="card"><i class="fas fa-headset"></i><h3>دعم مباشر 24/7</h3><p>قنوات اتصال سريعة عبر البريد والواتساب.</p></div>
        </div>
    </div>

    <!-- الأسئلة -->
    <div id="faq" class="page">
        <h2 class="glow-text">❓ الأسئلة الشائعة</h2>
        <div class="faq-grid">
            <div class="card"><h3>❓ كيف أطلب المساعدة؟</h3><p>اختر الخدمة من صفحة الرئيسية أو الخدمات، حدد موقعك، ثم أرسل الطلب.</p></div>
            <div class="card"><h3>⏱️ كم سرعة الاستجابة؟</h3><p>فريقنا المنتشر يستجيب خلال 15-30 دقيقة حسب الموقع.</p></div>
            <div class="card"><h3>💰 هل التطبيق مجاني؟</h3><p>نعم، جميع الخدمات الأساسية مجانية، رسوم الخدمات تحددها الجهة المقدمة.</p></div>
            <div class="card"><h3>🔧 ماذا لو احتجت ميكانيكي متخصص؟</h3><p>نوفر ميكانيكيين مدربين مع قطع الغيار إن أمكن.</p></div>
            <div class="card"><h3>🚗 هل تغطيون جميع مناطق الجزائر؟</h3><p>نعمل حالياً في كبرى المدن والطرق السريعة، والتوسع مستمر.</p></div>
            <div class="card"><h3>📱 كيف أتابع طلبي؟</h3><p>من واجهة التطبيق يمكنك متابعة كل الطلبات وتحديثاتها.</p></div>
        </div>
    </div>

    <!-- تواصل مع حذف الإبلاغ -->
    <div id="contact" class="page">
        <h2 class="glow-text">📞 تواصل مع فريق الحقني</h2>
        <div class="card" style="max-width:700px; margin:1rem auto;">
            <p><i class="fas fa-envelope"></i> البريد الإلكتروني: support@alhaqni.com</p>
            <p><i class="fas fa-phone-alt"></i> الخط الساخن: 1555 (رقم وهمي للتجربة)</p>
            <p><i class="fab fa-whatsapp"></i> واتساب: +213 789 456</p>
            <div style="text-align:center; margin: 1rem 0;">
                <i class="fas fa-code" style="color:#0ff;"></i>
                <span style="font-weight:bold;"> المطورون</span>
            </div>
            <div class="developer-section">
                <div class="dev-card"><span class="fading-star">⭐</span><i class="fas fa-user-astronaut"></i><span>دماني نعيمة</span></div>
                <div class="dev-card"><span class="fading-star">⭐</span><i class="fas fa-user-astronaut"></i><span>بلعدل فاطيمة</span></div>
            </div>
        </div>
    </div>

    <div class="footer-social">
        <div class="social-icons">
            <a href="#"><i class="fab fa-facebook-f"></i></a>
            <a href="#"><i class="fab fa-instagram"></i></a>
            <a href="#"><i class="fab fa-twitter"></i></a>
            <a href="#"><i class="fab fa-linkedin-in"></i></a>
            <a href="#"><i class="fab fa-youtube"></i></a>
            <a href="#"><i class="fab fa-tiktok"></i></a>
        </div>
        <div class="contact-info">
            <p><i class="fas fa-map-marker-alt"></i> الجزائر - الجزائر العاصمة، الطريق السريع شرق غرب</p>
            <p><i class="fas fa-envelope"></i> Email: contact@alhaqni.com  |  <i class="fas fa-phone"></i> الهاتف: +213 555 00 11 22</p>
            <p><i class="fas fa-clock"></i> خدمة العملاء متاحة 24/7 طوال أيام الأسبوع</p>
        </div>
        <hr>
        <p class="glow-text">© 2025 الحقني — مساعدة الطريق بلا حدود | تصميم فضائي احترافي</p>
    </div>
</div>

<script>
    // Enhanced Stars with extra glitter
    function generateMovingStars() {
        const starsDiv = document.getElementById('starsContainer');
        starsDiv.innerHTML = '';
        const starCount = 350;
        for(let i = 0; i < starCount; i++) {
            let star = document.createElement('div');
            star.classList.add('star');
            let size = Math.random() * 3 + 1;
            star.style.width = size + 'px';
            star.style.height = size + 'px';
            star.style.left = Math.random() * 100 + '%';
            star.style.top = Math.random() * 100 + '%';
            let duration = 8 + Math.random() * 18;
            let delay = Math.random() * 12;
            star.style.animation = `floatStar ${duration}s linear infinite`;
            star.style.animationDelay = `${delay}s`;
            star.style.opacity = 0.2 + Math.random() * 0.8;
            starsDiv.appendChild(star);
        }
        for(let i = 0; i < 200; i++) {
            let glitter = document.createElement('div');
            glitter.classList.add('star');
            let s = Math.random() * 2 + 0.8;
            glitter.style.width = s + 'px';
            glitter.style.height = s + 'px';
            glitter.style.left = Math.random() * 100 + '%';
            glitter.style.top = Math.random() * 100 + '%';
            glitter.style.animation = `twinkle ${1.5 + Math.random() * 4}s infinite alternate`;
            glitter.style.background = '#ffffbb';
            glitter.style.boxShadow = '0 0 6px gold';
            starsDiv.appendChild(glitter);
        }
    }
    generateMovingStars();

    const pages = ['home','services','about','ourapp','features','faq','contact'];
    function showPage(pageId) {
        pages.forEach(p => {
            const el = document.getElementById(p);
            if(el) el.classList.remove('active-page');
        });
        document.getElementById(pageId).classList.add('active-page');
        document.querySelectorAll('.nav-links a').forEach(link => {
            link.classList.remove('active');
            if(link.getAttribute('data-page') === pageId) link.classList.add('active');
        });
        localStorage.setItem('currentPage', pageId);
        window.scrollTo({ top: 0, behavior: 'smooth' });
    }
    
    document.querySelectorAll('.nav-links a').forEach(link => {
        link.addEventListener('click', (e) => {
            e.preventDefault();
            const page = link.getAttribute('data-page');
            if(page && pages.includes(page)) showPage(page);
        });
    });
    
    // Book flip logic
    let isFlipped = false;
    const book = document.getElementById('flipBook');
    const prevBtn = document.getElementById('prevPageBtn');
    const nextBtn = document.getElementById('nextPageBtn');
    if(book && prevBtn && nextBtn) {
        function updateFlip(flip) {
            if(flip) {
                book.classList.add('flipped');
                isFlipped = true;
            } else {
                book.classList.remove('flipped');
                isFlipped = false;
            }
        }
        prevBtn.addEventListener('click', () => { if(isFlipped) updateFlip(false); });
        nextBtn.addEventListener('click', () => { if(!isFlipped) updateFlip(true); });
    }
    
    // Restore page
    const saved = localStorage.getItem('currentPage');
    if(saved && pages.includes(saved)) showPage(saved);
    else showPage('home');
    
    // Shake detection remains for fun
    let lastShake = 0;
    if(window.DeviceMotionEvent) {
        window.addEventListener('devicemotion', (e) => {
            let acc = e.accelerationIncludingGravity;
            if(acc && (Math.abs(acc.x) > 15 || Math.abs(acc.y) > 15 || Math.abs(acc.z) > 15)) {
                const now = Date.now();
                if(now - lastShake > 1500) {
                    lastShake = now;
                    if(confirm('🚨 هزاز الهاتف تم تفعيله! هل تريد طلب مساعدة عاجلة؟')) {
                        showPage('home');
                        alert('يمكنك الآن طلب الخدمة من القائمة أعلاه أو التواصل معنا');
                    }
                }
            }
        });
    }
</script>
</body>
</html>
