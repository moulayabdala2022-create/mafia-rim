<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>لعبة المافيا الموريتانية | Mafia Rim</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700&family=Montserrat:wght@300;500;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script src="https://unpkg.com/scrollreveal"></script>

    <style>
        :root {
            --gold: #d4af37;
            --deep-red: #8b0000;
            --dark-bg: #0a0a0a;
            --card-bg: #161616;
        }

        body {
            font-family: 'Cairo', 'Montserrat', sans-serif;
            background-color: var(--dark-bg);
            color: #ffffff;
            scroll-behavior: smooth;
            overflow-x: hidden;
        }

        .gold-gradient {
            background: linear-gradient(45deg, #d4af37, #f2d06b);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .btn-premium {
            background: linear-gradient(45deg, var(--gold), #b38f2d);
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            color: black;
            font-weight: bold;
        }

        .btn-premium:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(212, 175, 55, 0.3);
        }

        .mafia-card {
            background: var(--card-bg);
            border: 1px solid rgba(212, 175, 55, 0.1);
            transition: all 0.4s ease;
        }

        .mafia-card:hover {
            border-color: var(--gold);
            transform: translateY(-10px);
        }

        .payment-card {
            cursor: pointer;
            transition: all 0.3s ease;
            border: 2px solid transparent;
            background: rgba(255, 255, 255, 0.03);
        }

        .payment-card.active {
            border-color: var(--gold);
            background: rgba(212, 175, 55, 0.1);
        }

        .upload-area {
            border: 2px dashed rgba(212, 175, 55, 0.3);
            transition: all 0.3s ease;
        }

        /* Accordion for FAQ */
        .faq-content {
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.3s ease-out;
        }
        .faq-item.active .faq-content {
            max-height: 200px;
        }
        .faq-item.active i {
            transform: rotate(180deg);
        }

        /* Loading Screen */
        #loading-screen {
            position: fixed;
            inset: 0;
            background: var(--dark-bg);
            z-index: 9999;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        /* Success Overlay */
        #success-overlay {
            display: none;
            position: fixed;
            inset: 0;
            background: rgba(0,0,0,0.95);
            z-index: 1000;
            align-items: center;
            justify-content: center;
            backdrop-filter: blur(15px);
        }
    </style>
</head>
<body class="font-primary">

    <div id="loading-screen">
        <div class="w-16 h-16 border-4 border-[var(--gold)] border-t-transparent rounded-full animate-spin"></div>
    </div>

    <nav class="fixed top-0 w-full z-50 bg-black/80 backdrop-blur-md px-6 py-4 border-b border-white/5">
        <div class="max-w-7xl mx-auto flex justify-between items-center">
            <div class="flex items-center gap-2">
                <span class="text-2xl font-bold tracking-tighter">MAFIA <span class="text-[var(--gold)]">RIM</span></span>
            </div>
            <div class="hidden md:flex items-center gap-8 text-sm font-medium">
                <a href="#hero" class="hover:text-[var(--gold)] transition" data-i18n="nav_home">الرئيسية</a>
                <a href="#about" class="hover:text-[var(--gold)] transition" data-i18n="nav_about">عن اللعبة</a>
                <a href="#product" class="hover:text-[var(--gold)] transition" data-i18n="nav_buy">اطلب الآن</a>
                <a href="#testimonials" class="hover:text-[var(--gold)] transition" data-i18n="nav_reviews">آراء العملاء</a>
                <a href="#faq" class="hover:text-[var(--gold)] transition" data-i18n="nav_faq">الأسئلة الشائعة</a>
            </div>
            <div class="flex items-center gap-4">
                <button onclick="toggleLanguage()" class="border border-[var(--gold)]/30 px-3 py-1 rounded text-xs hover:bg-[var(--gold)] hover:text-black transition uppercase font-bold" id="lang-btn">FR</button>
                <a href="#product" class="bg-[var(--gold)] text-black px-5 py-2 rounded-lg text-sm font-bold btn-premium hidden sm:block" data-i18n="order_now">اطلب الآن</a>
            </div>
        </div>
    </nav>

    <section id="hero" class="relative min-h-screen flex items-center justify-center overflow-hidden pt-20">
        <div class="absolute inset-0 z-0">
            <img src="https://images.unsplash.com/photo-1534447677768-be436bb09401?auto=format&fit=crop&q=80&w=2000" class="w-full h-full object-cover opacity-20">
            <div class="absolute inset-0 bg-gradient-to-t from-[var(--dark-bg)] via-transparent to-[var(--dark-bg)]"></div>
        </div>
        <div class="relative z-10 text-center px-6 max-w-4xl">
            <h1 class="text-5xl md:text-8xl font-extrabold mb-6 reveal tracking-tight leading-tight" data-i18n="hero_title">
                لعبة المافيا <br><span class="gold-gradient">الموريتانية</span>
            </h1>
            <p class="text-lg md:text-2xl text-gray-400 mb-10 reveal" data-i18n="hero_subtitle">أول لعبة ذكاء اجتماعي موريتانية، حيث الغموض والخداع هما طريقك للسيادة.</p>
            <div class="flex flex-col md:flex-row gap-6 justify-center reveal">
                <a href="#product" class="btn-premium px-12 py-4 rounded-xl text-lg text-center" data-i18n="buy_btn">اطلب الآن</a>
                <a href="#about" class="bg-white/5 border border-white/10 hover:bg-white/10 px-12 py-4 rounded-xl font-bold text-lg transition text-center" data-i18n="discover_btn">اكتشف اللعبة</a>
            </div>
        </div>
    </section>

    <section id="about" class="py-24 px-6 bg-zinc-950">
        <div class="max-w-7xl mx-auto">
            <div class="text-center mb-16 reveal">
                <h2 class="text-4xl font-bold mb-4" data-i18n="about_title">لماذا لعبة المافيا؟</h2>
                <div class="w-20 h-1 bg-[var(--gold)] mx-auto"></div>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
                <div class="mafia-card p-8 rounded-3xl reveal">
                    <i class="fas fa-chess text-4xl text-[var(--gold)] mb-6"></i>
                    <h3 class="text-xl font-bold mb-3" data-i18n="feat_1_title">إستراتيجية</h3>
                    <p class="text-gray-400 text-sm leading-relaxed" data-i18n="feat_1_desc">خطط لكل خطوة، وراقب تحركات خصومك بدقة للفوز.</p>
                </div>
                <div class="mafia-card p-8 rounded-3xl reveal" style="transition-delay: 100ms;">
                    <i class="fas fa-users text-4xl text-[var(--gold)] mb-6"></i>
                    <h3 class="text-xl font-bold mb-3" data-i18n="feat_2_title">عمل جماعي</h3>
                    <p class="text-gray-400 text-sm leading-relaxed" data-i18n="feat_2_desc">ثق بحلفائك، ولكن كن حذراً، فالخائن قد يكون بجانبك.</p>
                </div>
                <div class="mafia-card p-8 rounded-3xl reveal" style="transition-delay: 200ms;">
                    <i class="fas fa-mask text-4xl text-[var(--gold)] mb-6"></i>
                    <h3 class="text-xl font-bold mb-3" data-i18n="feat_3_title">غموض</h3>
                    <p class="text-gray-400 text-sm leading-relaxed" data-i18n="feat_3_desc">أجواء مليئة بالتشويق حيث لا أحد يعرف هوية الآخر.</p>
                </div>
                <div class="mafia-card p-8 rounded-3xl reveal" style="transition-delay: 300ms;">
                    <i class="fas fa-comments text-4xl text-[var(--gold)] mb-6"></i>
                    <h3 class="text-xl font-bold mb-3" data-i18n="feat_4_title">تفاعل اجتماعي</h3>
                    <p class="text-gray-400 text-sm leading-relaxed" data-i18n="feat_4_desc">اللعبة المثالية للجلسات الموريتانية وتجمعات الأصدقاء.</p>
                </div>
            </div>
        </div>
    </section>

    <section id="product" class="py-24 px-6">
        <div class="max-w-7xl mx-auto grid grid-cols-1 lg:grid-cols-2 gap-16 items-start">
            <div class="reveal sticky top-24">
                <div class="bg-zinc-900 rounded-3xl p-4 shadow-2xl border border-white/5 overflow-hidden group">
                    <img src="https://placehold.co/800x800/111/d4af37?text=MAFIA+RIM+BOX" class="w-full rounded-2xl transform group-hover:scale-105 transition duration-700">
                    <div class="flex gap-4 mt-4">
                        <div class="w-1/4 aspect-square bg-white/5 rounded-xl border border-white/10"></div>
                        <div class="w-1/4 aspect-square bg-white/5 rounded-xl border border-white/10"></div>
                        <div class="w-1/4 aspect-square bg-white/5 rounded-xl border border-white/10"></div>
                        <div class="w-1/4 aspect-square bg-white/5 rounded-xl border border-white/10"></div>
                    </div>
                </div>
            </div>

            <div class="reveal">
                <span class="text-[var(--gold)] font-bold tracking-[0.3em] text-xs uppercase" data-i18n="limited_edition">إصدار محدود</span>
                <h2 class="text-4xl font-bold mt-4 mb-6" data-i18n="prod_name">باقة المافيا المتكاملة</h2>
                <div class="flex items-center gap-3 mb-10">
                    <span class="text-4xl font-bold">500 MRU</span>
                    <span class="text-xl text-gray-500 line-through">800 MRU</span>
                </div>

                <div class="bg-white/5 p-8 rounded-3xl border border-white/10 space-y-6">
                    <h4 class="font-bold text-xl" data-i18n="checkout_title">إتمام الطلب</h4>
                    
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                        <input type="text" id="order-name" placeholder="الاسم الكامل" class="w-full bg-black/50 border border-white/10 rounded-xl px-5 py-4 focus:border-[var(--gold)] outline-none">
                        <input type="tel" id="order-phone" placeholder="رقم الواتساب" class="w-full bg-black/50 border border-white/10 rounded-xl px-5 py-4 focus:border-[var(--gold)] outline-none">
                    </div>
                    
                    <div class="flex items-center justify-between bg-black/30 p-4 rounded-xl border border-white/5">
                        <span data-i18n="quantity">الكمية:</span>
                        <div class="flex items-center gap-4">
                            <button onclick="updateQty(-1)" class="w-8 h-8 rounded-full border border-white/20 hover:bg-[var(--gold)] hover:text-black transition">-</button>
                            <span id="qty-display" class="font-bold text-xl">1</span>
                            <button onclick="updateQty(1)" class="w-8 h-8 rounded-full border border-white/20 hover:bg-[var(--gold)] hover:text-black transition">+</button>
                        </div>
                    </div>

                    <div>
                        <label class="text-sm text-gray-400 block mb-4" data-i18n="select_payment">اختر وسيلة الدفع ليظهر الرقم:</label>
                        <div class="grid grid-cols-2 md:grid-cols-4 gap-3">
                            <div onclick="selectPayment('Bankily', '44 12 34 56')" id="pay-Bankily" class="payment-card p-3 rounded-2xl text-center flex flex-col justify-center h-20">
                                <div class="font-bold text-emerald-500">Bankily</div>
                            </div>
                            <div onclick="selectPayment('Masrvi', '33 65 43 21')" id="pay-Masrvi" class="payment-card p-3 rounded-2xl text-center flex flex-col justify-center h-20">
                                <div class="font-bold text-blue-500">Masrvi</div>
                            </div>
                            <div onclick="selectPayment('Saddad', '22 00 11 22')" id="pay-Saddad" class="payment-card p-3 rounded-2xl text-center flex flex-col justify-center h-20">
                                <div class="font-bold text-red-500 leading-tight">سداد <br><span class="text-[9px] opacity-60">بيم بانك</span></div>
                            </div>
                            <div onclick="selectPayment('Other', 'تواصل معنا للتنسيق')" id="pay-Other" class="payment-card p-3 rounded-2xl text-center flex flex-col justify-center h-20">
                                <div class="font-bold text-gray-400" data-i18n="other">أخرى</div>
                            </div>
                        </div>
                    </div>

                    <div id="bank-info" class="hidden bg-[var(--gold)]/10 border border-[var(--gold)]/20 p-6 rounded-2xl animate-pulse">
                        <p class="text-xs text-gray-400 mb-2" data-i18n="transfer_to">يرجى التحويل إلى هذا الرقم:</p>
                        <div class="flex justify-between items-center">
                            <span id="bank-account-number" class="text-2xl font-mono font-bold text-[var(--gold)] tracking-widest"></span>
                            <button onclick="copyAccount()" class="text-xs bg-white/10 px-3 py-1 rounded-lg hover:bg-white/20">
                                <i class="fas fa-copy"></i> نسخ
                            </button>
                        </div>
                    </div>

                    <div id="upload-section" class="hidden space-y-4">
                        <label class="text-sm text-gray-400 block" data-i18n="upload_receipt">ارفع صورة الإيصال (Screenshot):</label>
                        <div class="upload-area rounded-2xl p-8 text-center cursor-pointer hover:bg-white/5 transition" onclick="document.getElementById('proof-file').click()">
                            <i class="fas fa-cloud-upload-alt text-[var(--gold)] text-3xl mb-3"></i>
                            <p class="text-sm text-gray-400" id="file-name" data-i18n="click_to_upload">اضغط هنا لتحميل صورة المعاملة</p>
                            <input type="file" id="proof-file" class="hidden" accept="image/*" onchange="handleFile(this)">
                        </div>
                    </div>

                    <div>
                        <label class="text-xs text-gray-500 uppercase tracking-widest block mb-2" data-i18n="promo_label">كود المروج (3 حروف)</label>
                        <input type="text" id="promo-code" maxlength="3" placeholder="---" class="w-full bg-black/50 border border-white/10 rounded-xl px-5 py-3 text-center font-bold tracking-[0.5em] uppercase outline-none focus:border-[var(--gold)]">
                    </div>

                    <button onclick="submitOrder()" class="w-full btn-premium py-5 rounded-xl text-xl shadow-xl uppercase" data-i18n="confirm_order">تأكيد الطلب</button>
                </div>
            </div>
        </div>
    </section>

    <section id="testimonials" class="py-24 px-6 bg-zinc-950">
        <div class="max-w-7xl mx-auto">
            <div class="text-center mb-16 reveal">
                <h2 class="text-4xl font-bold mb-4" data-i18n="reviews_title">ماذا يقول اللاعبون؟</h2>
                <div class="w-20 h-1 bg-[var(--gold)] mx-auto"></div>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div class="bg-zinc-900 p-8 rounded-3xl border border-white/5 reveal">
                    <div class="flex text-[var(--gold)] mb-4"><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i></div>
                    <p class="text-gray-400 italic mb-6">"أفضل لعبة اقتنيتها هذا العام. الأجواء رائعة والتعليمات واضحة جداً."</p>
                    <p class="font-bold">- محمد الأمين</p>
                </div>
                <div class="bg-zinc-900 p-8 rounded-3xl border border-white/5 reveal" style="transition-delay: 100ms;">
                    <div class="flex text-[var(--gold)] mb-4"><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i></div>
                    <p class="text-gray-400 italic mb-6">"أخيراً لعبة موريتانية تضاهي الألعاب العالمية في جودة التصنيع."</p>
                    <p class="font-bold">- فاطمة الزهراء</p>
                </div>
                <div class="bg-zinc-900 p-8 rounded-3xl border border-white/5 reveal" style="transition-delay: 200ms;">
                    <div class="flex text-[var(--gold)] mb-4"><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i></div>
                    <p class="text-gray-400 italic mb-6">"مناسبة جداً للعائلات والجمعات الكبيرة. أنصح بها بشدة."</p>
                    <p class="font-bold">- أحمد سالم</p>
                </div>
            </div>
        </div>
    </section>

    <section id="faq" class="py-24 px-6">
        <div class="max-w-3xl mx-auto">
            <div class="text-center mb-16 reveal">
                <h2 class="text-4xl font-bold mb-4" data-i18n="faq_title">الأسئلة الشائعة</h2>
            </div>
            <div class="space-y-4">
                <div class="faq-item border border-white/10 rounded-2xl bg-zinc-900/50 overflow-hidden reveal">
                    <button onclick="toggleFaq(this)" class="w-full p-6 text-right flex justify-between items-center font-bold">
                        <span data-i18n="q1">كم عدد اللاعبين المطلوب؟</span>
                        <i class="fas fa-chevron-down text-[var(--gold)]"></i>
                    </button>
                    <div class="faq-content px-6 pb-6 text-gray-400 text-sm">
                        <p data-i18n="a1">يمكن لعب المافيا بـ 6 إلى 16 لاعباً، وكلما زاد العدد زادت المتعة!</p>
                    </div>
                </div>
                <div class="faq-item border border-white/10 rounded-2xl bg-zinc-900/50 overflow-hidden reveal">
                    <button onclick="toggleFaq(this)" class="w-full p-6 text-right flex justify-between items-center font-bold">
                        <span data-i18n="q2">هل يوجد توصيل للولايات؟</span>
                        <i class="fas fa-chevron-down text-[var(--gold)]"></i>
                    </button>
                    <div class="faq-content px-6 pb-6 text-gray-400 text-sm">
                        <p data-i18n="a2">نعم، نوفر خدمة التوصيل لجميع ولايات موريتانيا عبر شركات النقل المعتمدة.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <footer class="bg-black pt-20 pb-10 border-t border-white/5 text-center px-6">
        <div class="max-w-7xl mx-auto">
            <h3 class="text-3xl font-bold gold-gradient mb-4 italic">MAFIA RIM</h3>
            <p class="text-gray-500 text-sm max-w-md mx-auto mb-10" data-i18n="footer_desc">اللعبة التي ستغير جلساتكم في موريتانيا. هل أنت مستعد لكشف الخائن؟</p>
            
            <div class="flex justify-center gap-6 mb-12">
                <a href="#" class="w-12 h-12 bg-white/5 rounded-full flex items-center justify-center hover:bg-[var(--gold)] hover:text-black transition"><i class="fab fa-instagram"></i></a>
                <a href="#" class="w-12 h-12 bg-white/5 rounded-full flex items-center justify-center hover:bg-[var(--gold)] hover:text-black transition"><i class="fab fa-whatsapp"></i></a>
                <a href="#" class="w-12 h-12 bg-white/5 rounded-full flex items-center justify-center hover:bg-[var(--gold)] hover:text-black transition"><i class="fab fa-tiktok"></i></a>
            </div>

            <div class="text-[10px] text-gray-800 flex items-center justify-center gap-2">
                <span>&copy; 2024 Mafia RIM. All rights reserved.</span>
                <span class="cursor-pointer hover:text-gray-400 transition" onclick="toggleAdminPanel()">&bull;</span>
            </div>
        </div>
    </footer>

    <div id="success-overlay" class="p-6">
        <div class="bg-zinc-900 border border-[var(--gold)]/30 p-10 rounded-3xl max-w-md w-full text-center">
            <div class="w-20 h-20 bg-emerald-500/20 text-emerald-500 rounded-full flex items-center justify-center mx-auto mb-6 text-4xl">
                <i class="fas fa-hourglass-half animate-pulse"></i>
            </div>
            <h2 class="text-2xl font-bold mb-4" data-i18n="order_processed_title">طلبك قيد المعالجة!</h2>
            <p class="text-gray-400 mb-8 leading-relaxed" data-i18n="order_processed_msg">لقد استلمنا بياناتك. سيقوم فريقنا بمراجعة الدفع والتواصل معك عبر الواتساب لتأكيد الشحن فوراً.</p>
            <button onclick="closeSuccess()" class="w-full btn-premium py-3 rounded-xl">حسناً، فهمت</button>
        </div>
    </div>

    <div id="admin-panel" class="fixed inset-0 bg-black/98 z-[200] hidden overflow-y-auto p-8 md:p-16">
        <div class="max-w-6xl mx-auto text-right">
            <div class="flex justify-between items-center mb-12">
                <button onclick="toggleAdminPanel()" class="bg-red-900/20 text-red-500 border border-red-500/30 px-6 py-2 rounded-xl">إغلاق</button>
                <h2 class="text-4xl font-bold"><i class="fas fa-user-shield text-[var(--gold)] ml-2"></i> الإدارة المركزية</h2>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-4 gap-6 mb-12" id="admin-stats"></div>

            <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                <div class="lg:col-span-2 space-y-6">
                    <div class="bg-zinc-900/50 p-8 rounded-3xl border border-white/5">
                        <h3 class="text-xl font-bold mb-6">قائمة الطلبات الأخيرة</h3>
                        <div id="orders-list" class="space-y-4"></div>
                    </div>
                </div>
                <div class="space-y-6">
                    <div class="bg-zinc-900/50 p-8 rounded-3xl border border-white/5">
                        <h3 class="text-xl font-bold mb-6">إدارة المروجين</h3>
                        <div class="flex gap-2 mb-6">
                            <input type="text" id="new-promoter-name" placeholder="الاسم" class="flex-1 bg-black p-2 rounded-lg text-sm">
                            <input type="text" id="new-promoter-code" placeholder="XYZ" maxlength="3" class="w-20 bg-black p-2 rounded-lg text-sm text-center">
                            <button onclick="addPromoter()" class="bg-[var(--gold)] text-black px-4 rounded-lg"><i class="fas fa-plus"></i></button>
                        </div>
                        <div id="promoters-list" class="space-y-3 text-sm"></div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script>
        // قم بتغيير هذا الرقم إلى رقم واتساب الخاص بك (مع مفتاح الدولة)
        const ADMIN_WHATSAPP = "22244123456"; 

        const translations = {
            ar: {
                nav_home: "الرئيسية", nav_about: "عن اللعبة", nav_buy: "اطلب الآن", nav_reviews: "الآراء", nav_faq: "الأسئلة",
                hero_title: "لعبة المافيا <br><span class='gold-gradient'>الموريتانية</span>",
                hero_subtitle: "أول لعبة ذكاء اجتماعي موريتانية، حيث الغموض والخداع هما طريقك للسيادة.",
                order_now: "اطلب الآن", buy_btn: "اطلب الآن", discover_btn: "اكتشف اللعبة",
                about_title: "لماذا لعبة المافيا؟", feat_1_title: "إستراتيجية", feat_2_title: "عمل جماعي",
                feat_3_title: "غموض", feat_4_title: "تفاعل اجتماعي",
                limited_edition: "إصدار محدود", prod_name: "باقة المافيا المتكاملة",
                checkout_title: "إتمام الطلب", quantity: "الكمية:",
                select_payment: "اختر وسيلة الدفع ليظهر الرقم:", other: "أخرى",
                transfer_to: "يرجى التحويل إلى هذا الرقم:", upload_receipt: "ارفع صورة الإيصال (Screenshot):",
                click_to_upload: "اضغط هنا لتحميل صورة المعاملة", promo_label: "كود المروج (3 حروف)",
                confirm_order: "تأكيد الطلب", reviews_title: "ماذا يقول اللاعبون؟", faq_title: "الأسئلة الشائعة",
                q1: "كم عدد اللاعبين المطلوب؟", a1: "يمكن لعب المافيا بـ 6 إلى 16 لاعباً.",
                q2: "هل يوجد توصيل للولايات؟", a2: "نعم، نوفر خدمة التوصيل لجميع ولايات موريتانيا.",
                footer_desc: "اللعبة التي ستغير جلساتكم. هل أنت مستعد لكشف الخائن؟",
                order_processed_title: "طلبك قيد المعالجة!", order_processed_msg: "لقد استلمنا بياناتك. سنتواصل معك عبر الواتساب فوراً."
            },
            fr: {
                nav_home: "Accueil", nav_about: "À propos", nav_buy: "Acheter", nav_reviews: "Avis", nav_faq: "FAQ",
                hero_title: "LE JEU MAFIA <br><span class='gold-gradient'>MAURITANIENNE</span>",
                hero_subtitle: "Le premier jeu d'intelligence sociale en Mauritanie, où mystère et trahison mènent au sommet.",
                order_now: "Acheter", buy_btn: "Acheter maintenant", discover_btn: "Découvrir",
                about_title: "Pourquoi Mafia Rim ?", feat_1_title: "Stratégie", feat_2_title: "Travail d'équipe",
                feat_3_title: "Mystère", feat_4_title: "Interaction",
                limited_edition: "ÉDITION LIMITÉE", prod_name: "Pack Mafia Complet",
                checkout_title: "Commander", quantity: "Quantité:",
                select_payment: "Mode de paiement (Le numéro s'affichera):", other: "Autre",
                transfer_to: "Veuillez transférer à ce numéro :", upload_receipt: "Uploader le reçu (Capture) :",
                click_to_upload: "Cliquez pour uploader le reçu", promo_label: "Code Promo (3 lettres)",
                confirm_order: "Confirmer", reviews_title: "Avis des joueurs", faq_title: "FAQ",
                q1: "Combien de joueurs ?", a1: "Le jeu se joue de 6 à 16 joueurs.",
                q2: "Livraison disponible ?", a2: "Oui, nous livrons dans toutes les wilayas de Mauritanie.",
                footer_desc: "Le jeu qui changera vos soirées. Prêt à démasquer le traître ?",
                order_processed_title: "Commande en cours !", order_processed_msg: "Nous avons reçu vos données. Nous vous contacterons sur WhatsApp."
            }
        };

        let currentLang = 'ar';
        let quantity = 1;
        let selectedMethod = null;
        let uploadedFile = null;

        let orders = JSON.parse(localStorage.getItem('mafia_orders') || '[]');
        let promoters = JSON.parse(localStorage.getItem('mafia_promoters') || '[{"name":"RIM Promo","code":"RIM","sales":0,"balance":0}]');

        window.onload = () => {
            document.getElementById('loading-screen').style.display = 'none';
            ScrollReveal().reveal('.reveal', { delay: 300, distance: '60px', origin: 'bottom', duration: 1000 });
            updateTranslations();
        };

        function toggleLanguage() {
            currentLang = currentLang === 'ar' ? 'fr' : 'ar';
            document.documentElement.dir = currentLang === 'ar' ? 'rtl' : 'ltr';
            document.getElementById('lang-btn').innerText = currentLang === 'ar' ? 'FR' : 'AR';
            updateTranslations();
        }

        function updateTranslations() {
            document.querySelectorAll('[data-i18n]').forEach(el => {
                const key = el.getAttribute('data-i18n');
                el.innerHTML = translations[currentLang][key];
            });
        }

        function updateQty(val) {
            quantity = Math.max(1, quantity + val);
            document.getElementById('qty-display').innerText = quantity;
        }

        function selectPayment(method, number) {
            selectedMethod = method;
            document.querySelectorAll('.payment-card').forEach(c => c.classList.remove('active'));
            document.getElementById(`pay-${method}`).classList.add('active');
            document.getElementById('bank-account-number').innerText = number;
            document.getElementById('bank-info').classList.remove('hidden');
            document.getElementById('upload-section').classList.remove('hidden');
        }

        function copyAccount() {
            const num = document.getElementById('bank-account-number').innerText;
            const temp = document.createElement('input');
            document.body.appendChild(temp);
            temp.value = num;
            temp.select();
            document.execCommand('copy');
            document.body.removeChild(temp);
        }

        function handleFile(input) {
            if(input.files && input.files[0]) {
                uploadedFile = input.files[0].name;
                document.getElementById('file-name').innerHTML = `<span class="text-emerald-500 font-bold">✅ ${uploadedFile}</span>`;
            }
        }

        function toggleFaq(btn) {
            const item = btn.parentElement;
            item.classList.toggle('active');
        }

        function submitOrder() {
            const name = document.getElementById('order-name').value;
            const phone = document.getElementById('order-phone').value;
            const promoCode = document.getElementById('promo-code').value.toUpperCase();

            if(!name || !phone || !selectedMethod || !uploadedFile) {
                alert("يرجى إكمال البيانات ورفع صورة الإيصال");
                return;
            }

            let usedPromo = "None";
            const promoter = promoters.find(p => p.code === promoCode);
            if(promoter) {
                usedPromo = promoCode;
                promoter.sales++;
                promoter.balance += 1;
                localStorage.setItem('mafia_promoters', JSON.stringify(promoters));
            }

            const orderData = {
                id: Date.now(), name, phone, quantity, payment: selectedMethod,
                promo: usedPromo, file: uploadedFile, date: new Date().toLocaleString()
            };

            orders.push(orderData);
            localStorage.setItem('mafia_orders', JSON.stringify(orders));
            
            // إرسال البيانات للواتساب
            sendWhatsApp(orderData);
            
            document.getElementById('success-overlay').style.display = 'flex';
        }

        function sendWhatsApp(order) {
            const message = `*طلب جديد: لعبة المافيا الموريتانية* %0A%0A` +
                            `👤 *الاسم:* ${order.name}%0A` +
                            `📞 *الهاتف:* ${order.phone}%0A` +
                            `📦 *الكمية:* ${order.quantity}%0A` +
                            `💰 *وسيلة الدفع:* ${order.payment}%0A` +
                            `🏷️ *كود المروج:* ${order.promo}%0A` +
                            `📂 *الإيصال:* ${order.file}%0A` +
                            `📅 *التاريخ:* ${order.date}`;
            
            const whatsappUrl = `https://wa.me/${ADMIN_WHATSAPP}?text=${message}`;
            window.open(whatsappUrl, '_blank');
        }

        function closeSuccess() {
            document.getElementById('success-overlay').style.display = 'none';
            window.location.reload();
        }

        function toggleAdminPanel() {
            const panel = document.getElementById('admin-panel');
            panel.classList.toggle('hidden');
            if(!panel.classList.contains('hidden')) renderAdmin();
        }

        function renderAdmin() {
            const stats = document.getElementById('admin-stats');
            const totalRev = orders.reduce((sum, o) => sum + (o.quantity * 500), 0);
            const totalPromoBal = promoters.reduce((sum, p) => sum + p.balance, 0);

            stats.innerHTML = `
                <div class="bg-zinc-900 p-6 rounded-2xl border border-white/5">
                    <p class="text-gray-500 text-xs">إجمالي المبيعات</p>
                    <p class="text-2xl font-bold text-[var(--gold)]">${totalRev} MRU</p>
                </div>
                <div class="bg-zinc-900 p-6 rounded-2xl border border-white/5">
                    <p class="text-gray-500 text-xs">المروجين</p>
                    <p class="text-2xl font-bold text-red-500">$${totalPromoBal}</p>
                </div>
            `;

            document.getElementById('orders-list').innerHTML = orders.slice().reverse().map(o => `
                <div class="bg-black/40 p-4 rounded-xl flex justify-between items-center border border-white/5 text-sm">
                    <div><p class="font-bold">${o.name} (x${o.quantity})</p><p class="text-xs text-gray-500">${o.phone}</p></div>
                    <div class="text-center"><p class="text-xs">${o.payment}</p><p class="text-[10px] text-gray-600">Promo: ${o.promo}</p></div>
                    <span class="text-xs bg-white/5 px-2 py-1 rounded">${o.file}</span>
                </div>
            `).join('');

            document.getElementById('promoters-list').innerHTML = promoters.map(p => `
                <div class="bg-black/40 p-3 rounded-lg flex justify-between items-center">
                    <div><p class="font-bold">${p.name} (${p.code})</p></div>
                    <p class="text-emerald-500 font-bold">$${p.balance} ${p.balance >= 10 ? '🔥' : ''}</p>
                </div>
            `).join('');
        }

        function addPromoter() {
            const name = document.getElementById('new-promoter-name').value;
            const code = document.getElementById('new-promoter-code').value.toUpperCase();
            if(name && code.length === 3) {
                promoters.push({ name, code, sales: 0, balance: 0 });
                localStorage.setItem('mafia_promoters', JSON.stringify(promoters));
                renderAdmin();
            }
        }
    </script>
</body>
</html>
