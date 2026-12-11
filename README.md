<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>قانون مور وطاقة الخوادم — المشروع الأول</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<style>
:root{--bg:#f4f7fb;--surface:#fff;--soft:#eef3f9;--mint:#e6f4f1;--ink:#132238;--muted:#53677f;--teal:#0d7377;--teal2:#095457;--blue:#2563eb;--border:#dce4ef;--shadow:0 8px 24px rgba(19,34,56,.07);--r:18px}
*{box-sizing:border-box}body{margin:0;font-family:'Cairo',sans-serif;background:var(--bg);color:var(--ink);line-height:1.8}
.container{width:min(1120px,calc(100% - 32px));margin:auto}
header{padding:28px 0 24px;background:linear-gradient(135deg,#fff,#eaf2fa);border-bottom:1px solid var(--border)}
.meta{display:flex;flex-wrap:wrap;justify-content:space-between;gap:10px;margin-bottom:14px}
.badge{display:inline-block;background:var(--mint);color:var(--teal2);border:1px solid #bce3dc;border-radius:30px;padding:5px 14px;font-weight:800;font-size:.85rem}
.meta small{color:var(--muted);font-weight:700}
.hero{background:#fff;border:1px solid var(--border);border-right:6px solid var(--teal);border-radius:var(--r);padding:20px 24px;box-shadow:var(--shadow)}
.hero span{color:var(--teal);font-weight:800}.hero h1{font-size:clamp(1.2rem,3vw,1.8rem);line-height:1.5;margin:6px 0 0}
nav{position:sticky;top:0;z-index:10;background:#fff;border-bottom:1px solid var(--border);box-shadow:0 2px 10px #1322380a}
.tabs{display:flex;gap:8px;overflow-x:auto;padding:10px 0}
.tab{flex:1 0 175px;text-align:right;background:var(--soft);border:1px solid var(--border);border-radius:12px;padding:9px 13px;font:700 .9rem 'Cairo';cursor:pointer;color:var(--muted)}
.tab span{display:block;font-size:.77rem;font-weight:500}.tab.active{background:var(--teal);color:#fff;border-color:var(--teal)}.tab.active span{color:#e0f5f3}
main{padding:26px 0 48px}.panel{display:none;animation:fade .2s ease}.panel.active{display:block}@keyframes fade{from{opacity:.4;transform:translateY(5px)}to{opacity:1;transform:none}}
.student,.card,.question{background:var(--surface);border:1px solid var(--border);border-radius:var(--r);padding:20px 22px;margin-bottom:18px;box-shadow:0 2px 8px #13223808}
.student{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap;background:linear-gradient(90deg,#f0f7ff,#f1fbf9)}
.student h2{margin:0;font-size:1.25rem}.student p{margin:2px 0 0;color:var(--muted);font-size:.9rem}
.pill{background:var(--blue);color:#fff;border-radius:30px;padding:6px 13px;font-size:.85rem;font-weight:700}
.question{background:#fffdf7;border-right:5px solid #d97706;border-color:#f0dfb0}
.question b{color:#b45309}.question p{font-weight:700;margin:5px 0 0}
h3{color:var(--teal2);font-size:1.12rem;margin:0 0 12px}.muted{color:var(--muted)}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:12px}
.item{background:var(--soft);border:1px solid #e1e9f3;border-radius:12px;padding:14px 16px}
.item strong{display:block;margin-bottom:4px}.item p{margin:0;color:var(--muted);font-size:.94rem}
.era-btn{background:var(--soft);border:1.5px solid var(--border);border-radius:12px;padding:13px;text-align:right;cursor:pointer;font:inherit}
.era-btn.active{background:var(--mint);border-color:var(--teal)}.era-btn b{display:block;color:var(--teal)}
.detail{margin-top:14px;background:#f8fbfe;border:1px solid var(--border);border-radius:12px;padding:16px;min-height:82px}
.timeline{display:flex;gap:8px;align-items:stretch;flex-wrap:wrap;margin-top:16px}
.timeline div{flex:1 1 150px;background:var(--soft);border-radius:12px;padding:12px;text-align:center;border-top:4px solid var(--teal)}
.timeline b{display:block}.timeline small{color:var(--muted)}
input,select{font:inherit;border:1px solid var(--border);border-radius:9px;padding:9px;background:white;color:var(--ink)}
button.primary{background:var(--teal);color:white;border:0;border-radius:9px;padding:9px 16px;font:700 .95rem 'Cairo';cursor:pointer}
.note-form{display:flex;flex-wrap:wrap;gap:8px;margin-top:14px}.note-form input{flex:1 1 220px}
.notes{display:grid;gap:7px;margin-top:12px}.note{background:var(--mint);border:1px solid #c2e5de;border-radius:9px;padding:9px 12px}
.range{width:100%;accent-color:var(--teal)}.bar{height:14px;background:var(--soft);border:1px solid var(--border);border-radius:20px;overflow:hidden}.fill{height:100%;background:linear-gradient(90deg,var(--blue),var(--teal));width:50%;transition:width .2s}
.table-wrap{overflow-x:auto}table{width:100%;border-collapse:collapse;margin-top:10px}th,td{border:1px solid var(--border);padding:10px;text-align:right}th{background:var(--soft)}
.footer-nav{display:flex;justify-content:space-between;gap:10px;margin-top:20px;padding-top:14px;border-top:1px solid var(--border)}
.secondary{background:white;border:1px solid var(--border);border-radius:9px;padding:8px 15px;font:700 .9rem 'Cairo';cursor:pointer}
footer{text-align:center;background:#fff;border-top:1px solid var(--border);padding:18px;color:var(--muted);font-size:.88rem}
@media(max-width:600px){.student{align-items:flex-start}.hero{padding:17px}.card{padding:17px}.footer-nav{flex-wrap:wrap}}
</style>
</head>
<body>
<header><div class="container">
<div class="meta"><span class="badge">الصف الثاني الثانوي — البرمجة والذكاء الاصطناعي</span><small>المشروع الأول: قانون مور وطاقة الخوادم</small></div>
<div class="hero"><span>السؤال الرئيس للمشروع</span><h1>ما أثر استمرار تصغير حجم معالجات الحواسيب (تطبيقاً لقانون مور) على خفض استهلاك الطاقة الكهربائية في أجهزة الخوادم (Servers)؟</h1></div>
</div></header>
<nav><div class="container"><div class="tabs" role="tablist">
<button class="tab active" data-page="0">صفحة 1 — طالب 1<span>معاذ رزق مرسي معروف</span></button>
<button class="tab" data-page="1">صفحة 2 — طالب 2<span>يوسف جرجس إليشع</span></button>
<button class="tab" data-page="2">صفحة 3 — طالب 3<span>مازن أشرف فاروق</span></button>
<button class="tab" data-page="3">صفحة 4 — طالب 4<span>محمد مصطفى علي محمد</span></button>
<button class="tab" data-page="4">صفحة 5 — طالب 5<span>محمد أحمد وحيد</span></button>
</div></div></nav>
<main class="container">
<section class="panel active" id="p0">
<div class="student"><div><h2>معاذ رزق مرسي معروف</h2><p>مراحل تطور الحواسيب وكفاءة الطاقة لكل عملية حسابية</p></div><span class="pill">التقييم العملي: طالب 1</span></div>
<div class="question"><b>السؤال الفرعي (1)</b><p>اشرح المراحل الرئيسة في تطور المعالجات والحواسيب منذ الأربعينيات حتى اليوم، موضحاً كيف ارتبط كل جيل بتغير استهلاك الطاقة لكل عملية حسابية؟</p></div>
<div class="card"><h3>الرد العلمي</h3><div class="grid">
<div class="item"><strong>الأربعينيات — الصمامات المفرغة</strong><p>اعتمدت الحواسيب الأولى على آلاف الصمامات الزجاجية الضخمة، وكانت كبيرة الحجم وتحتاج إلى طاقة هائلة للتشغيل والتبريد؛ لذلك كان استهلاك الطاقة لكل عملية حسابية مرتفعاً جداً.</p></div>
<div class="item"><strong>الخمسينيات — الترانزستور</strong><p>حلّ الترانزستور المصنوع من أشباه الموصلات محل الصمامات، فقلّ الحجم وزادت السرعة والاعتمادية، وانخفضت الحرارة المهدرة والطاقة المستهلكة لكل عملية.</p></div>
<div class="item"><strong>الستينيات — الدوائر المتكاملة</strong><p>أمكن دمج عدد كبير من الترانزستورات على شريحة سيليكون واحدة، مما قصّر مسار الإشارات ورفع الأداء وخفّض استهلاك الطاقة لكل عملية حسابية.</p></div>
<div class="item"><strong>السبعينيات وحتى اليوم — المعالجات الدقيقة</strong><p>أصبحت الشرائح تضم ملايين ثم مليارات الترانزستورات، فارتفعت القدرة الحسابية وتحسنت كفاءة الطاقة، وأسهم ذلك في انتشار الحواسيب والهواتف والخوادم.</p></div>
</div></div>
<div class="card"><h3>نشاط تفاعلي: المخطط الزمني</h3><p class="muted">اختر حقبة زمنية لعرض ملخصها.</p>
<div class="grid" id="eras">
<button class="era-btn active" data-era="0"><b>الأربعينيات</b>الصمامات المفرغة</button>
<button class="era-btn" data-era="1"><b>الخمسينيات</b>الترانزستور</button>
<button class="era-btn" data-era="2"><b>الستينيات</b>الدوائر المتكاملة</button>
<button class="era-btn" data-era="3"><b>السبعينيات – اليوم</b>المعالجات الدقيقة</button>
</div><div class="detail" id="eraDetail">كانت الصمامات المفرغة تستهلك طاقة كبيرة وتنتج حرارة مرتفعة، لذلك كانت كفاءة الطاقة ضعيفة.</div>
<div class="timeline"><div><b>1 — الأربعينيات</b><small>طاقة مرتفعة جداً</small></div><div><b>2 — الخمسينيات</b><small>انخفاض ملحوظ</small></div><div><b>3 — الستينيات</b><small>طاقة أقل</small></div><div><b>4 — اليوم</b><small>كفاءة أعلى</small></div></div>
<form class="note-form" id="noteForm"><input id="noteText" placeholder="أضف ملاحظة بحثية قصيرة..." maxlength="180"><button class="primary">إضافة ملاحظة</button></form><div class="notes" id="notes"></div>
</div>
</section>
<section class="panel" id="p1">
<div class="student"><div><h2>يوسف جرجس إليشع</h2><p>قانون مور وتطور كثافة الترانزستورات</p></div><span class="pill">التقييم العملي: طالب 2</span></div>
<div class="question"><b>محور الصفحة</b><p>ما المقصود بقانون مور، وكيف ساعد تطور تصنيع المعالجات على زيادة القدرة الحسابية؟</p></div>
<div class="card"><h3>شرح مبسط لقانون مور</h3><div class="item"><p>قانون مور ملاحظة تاريخية ارتبطت بغوردون مور، تفيد بأن عدد الترانزستورات التي يمكن وضعها على شريحة إلكترونية كان يتضاعف تقريباً خلال فترة تقارب عامين. وهو وصف لاتجاه تاريخي في صناعة الشرائح، وليس قانوناً طبيعياً يضمن استمرار الوتيرة نفسها إلى الأبد.</p></div></div>
<div class="card"><h3>كيف انعكس التطور على المعالجات؟</h3><div class="grid">
<div class="item"><strong>زيادة كثافة الترانزستورات</strong><p>إضافة وحدات معالجة وذاكرة مؤقتة أكبر داخل مساحة شريحة محدودة.</p></div>
<div class="item"><strong>تحسين الأداء</strong><p>تنفيذ عدد أكبر من العمليات في وقت أقل، مع تطور تصميم المعمارية والبرمجيات.</p></div>
<div class="item"><strong>تحديات التصغير</strong><p>تزداد صعوبة التصنيع وإدارة الحرارة والتسرب الكهربائي كلما صغر حجم المكونات.</p></div>
</div></div>
<div class="card"><h3>تجربة توضيحية</h3><p class="muted">حرّك المؤشر لمشاهدة مثال افتراضي لزيادة عدد الترانزستورات مع كل مرحلة تضاعف.</p><input class="range" id="doubling" type="range" min="0" max="5" value="2"><p>عدد مرات التضاعف: <strong id="doublingN">2</strong></p><h3 id="transistorCount">4 وحدات نسبية</h3><div class="bar"><div class="fill" id="transistorBar"></div></div><small class="muted">هذا نموذج تعليمي نسبي وليس بيانات فعلية لشريحة محددة.</small></div>
</section>
<section class="panel" id="p2">
<div class="student"><div><h2>مازن أشرف فاروق</h2><p>استهلاك الطاقة في الخوادم ومراكز البيانات</p></div><span class="pill">التقييم العملي: طالب 3</span></div>
<div class="question"><b>محور الصفحة</b><p>لماذا تحتاج الخوادم إلى الطاقة، وما العوامل التي تؤثر في استهلاك مراكز البيانات للكهرباء؟</p></div>
<div class="card"><h3>مصادر استهلاك الطاقة في مركز البيانات</h3><div class="grid">
<div class="item"><strong>الخوادم والمعالجات</strong><p>تشغّل التطبيقات وتعالج البيانات وتنفذ طلبات المستخدمين.</p></div>
<div class="item"><strong>أجهزة التخزين والشبكات</strong><p>تحفظ البيانات وتنقلها بين الخوادم والمستخدمين.</p></div>
<div class="item"><strong>التبريد</strong><p>يساعد على إبقاء الأجهزة ضمن درجات حرارة تشغيل مناسبة.</p></div>
<div class="item"><strong>أنظمة الطاقة المساندة</strong><p>تشمل وحدات توزيع الطاقة ومصادر الطاقة غير المنقطعة.</p></div>
</div></div>
<div class="card"><h3>لماذا لا يعني المعالج الأصغر دائماً مركز بيانات أقل استهلاكاً؟</h3><p class="muted">قد تصبح كل عملية حسابية أكثر كفاءة، لكن زيادة عدد الخوادم وحجم الخدمات والطلب على الحوسبة قد ترفع الاستهلاك الكلي. لذلك يجب التمييز بين كفاءة العملية الواحدة وإجمالي طاقة المركز.</p></div>
<div class="card"><h3>مقارنة مفاهيمية</h3><div class="table-wrap"><table><thead><tr><th>المقياس</th><th>ماذا يوضح؟</th></tr></thead><tbody><tr><td>الطاقة لكل عملية</td><td>كفاءة تنفيذ مهمة حسابية.</td></tr><tr><td>القدرة الكهربائية</td><td>معدل استهلاك الطاقة في لحظة معينة.</td></tr><tr><td>الطاقة الكلية</td><td>كمية الكهرباء المستخدمة خلال فترة زمنية.</td></tr></tbody></table></div></div>
</section>
<section class="panel" id="p3">
<div class="student"><div><h2>محمد مصطفى علي محمد</h2><p>طرق تحسين كفاءة الطاقة في الخوادم</p></div><span class="pill">التقييم العملي: طالب 4</span></div>
<div class="question"><b>محور الصفحة</b><p>ما الممارسات التقنية التي تساعد على تقليل استهلاك الكهرباء في الخوادم ومراكز البيانات؟</p></div>
<div class="card"><h3>أهم أساليب تحسين الكفاءة</h3><div class="grid">
<div class="item"><strong>معالجات عالية الكفاءة</strong><p>اختيار معالجات تحقق أداء مناسباً مقابل الطاقة المستهلكة.</p></div>
<div class="item"><strong>إدارة الأحمال</strong><p>توزيع المهام بذكاء وتجنب تشغيل موارد غير ضرورية عند انخفاض الطلب.</p></div>
<div class="item"><strong>الافتراضية ودمج الخوادم</strong><p>تشغيل عدة بيئات عمل على عدد أقل من الأجهزة المادية عند ملاءمة ذلك.</p></div>
<div class="item"><strong>التبريد الفعال</strong><p>تحسين تدفق الهواء واستخدام أنظمة تبريد مناسبة لظروف المركز.</p></div>
<div class="item"><strong>مراقبة الاستهلاك</strong><p>قياس الطاقة ودرجات الحرارة واستخدام النتائج لاكتشاف فرص التحسين.</p></div>
<div class="item"><strong>الطاقة المتجددة</strong><p>يمكن أن تسهم مصادر الطاقة المتجددة في خفض الأثر البيئي للكهرباء المستخدمة.</p></div>
</div></div>
<div class="card"><h3>اختبر فهمك</h3><p>أي اختيار يساعد غالباً على رفع الاستفادة من الخوادم الموجودة؟</p><div class="grid" id="quiz"><button class="era-btn" data-answer="no">ترك الخوادم تعمل دون متابعة</button><button class="era-btn" data-answer="yes">توزيع الأحمال ودمج الخدمات عند الإمكان</button><button class="era-btn" data-answer="no">إهمال أنظمة التبريد</button></div><p id="quizResult" class="muted" aria-live="polite"></p></div>
</section>
<section class="panel" id="p4">
<div class="student"><div><h2>محمد أحمد وحيد</h2><p>النتائج والتوازن بين كفاءة المعالج والطلب على الحوسبة</p></div><span class="pill">التقييم العملي: طالب 5</span></div>
<div class="question"><b>محور الصفحة</b><p>ما النتيجة العامة لتطور المعالجات على استهلاك الطاقة في الخوادم؟</p></div>
<div class="card"><h3>النتائج الرئيسة</h3><div class="grid">
<div class="item"><strong>كفاءة أعلى</strong><p>ساعد تطور الترانزستورات وتصميم المعالجات على خفض الطاقة اللازمة لكثير من العمليات الحسابية.</p></div>
<div class="item"><strong>أداء أكبر</strong><p>أصبحت الخوادم قادرة على معالجة كميات ضخمة من البيانات وتشغيل خدمات أكثر.</p></div>
<div class="item"><strong>الطلب المتزايد</strong><p>قد يؤدي انتشار الخدمات الرقمية والذكاء الاصطناعي إلى زيادة إجمالي الطلب على الحوسبة.</p></div>
</div></div>
<div class="card"><h3>الخلاصة</h3><p>يساعد استمرار تطور المعالجات وتصغير مكوناتها على تحسين كفاءة الأداء واستهلاك الطاقة لكل عملية حسابية. لكن مقدار الانخفاض في استهلاك الكهرباء على مستوى الخوادم ومراكز البيانات يتوقف أيضاً على عدد الأجهزة، وطبيعة الأحمال، والتبريد، وطريقة إدارة الموارد. لذلك فإن تحقيق الاستفادة الكاملة يتطلب الجمع بين معالجات كفؤة وإدارة ذكية للطاقة والتبريد.</p></div>
<div class="card"><h3>مصطلحات مهمة</h3><div class="table-wrap"><table><thead><tr><th>المصطلح</th><th>المعنى</th></tr></thead><tbody><tr><td>قانون مور</td><td>اتجاه تاريخي لزيادة عدد الترانزستورات على الشريحة.</td></tr><tr><td>الترانزستور</td><td>مكوّن إلكتروني يُستخدم للتحكم في الإشارات الكهربائية.</td></tr><tr><td>المعالج الدقيق</td><td>وحدة معالجة مركزية مبنية على شريحة إلكترونية.</td></tr><tr><td>الخادم</td><td>حاسوب يقدم خدمات أو موارد لأجهزة ومستخدمين آخرين.</td></tr><tr><td>كفاءة الطاقة</td><td>مقدار العمل أو الأداء المتحقق مقابل الطاقة المستخدمة.</td></tr></tbody></table></div></div>
</section>
<div class="footer-nav"><button class="secondary" id="prev">السابق</button><span class="muted" id="pageNumber">صفحة 1 من 5</span><button class="secondary" id="next">التالي</button></div>
</main>
<footer>المشروع الأول — قانون مور وطاقة الخوادم | تصميم عربي متجاوب</footer>
<script>
const tabs=[...document.querySelectorAll('.tab')],panels=[...document.querySelectorAll('.panel')];
let current=0;
function showPage(i){current=Math.max(0,Math.min(4,i));tabs.forEach((b,n)=>b.classList.toggle('active',n===current));panels.forEach((p,n)=>p.classList.toggle('active',n===current));document.getElementById('pageNumber').textContent=`صفحة ${current+1} من 5`;document.getElementById('prev').disabled=current===0;document.getElementById('next').disabled=current===4;}
tabs.forEach((b,i)=>b.addEventListener('click',()=>showPage(i)));
document.getElementById('prev').addEventListener('click',()=>showPage(current-1));
document.getElementById('next').addEventListener('click',()=>showPage(current+1));
const eraTexts=[
'كانت الصمامات المفرغة تستهلك طاقة كبيرة وتنتج حرارة مرتفعة، لذلك كانت كفاءة الطاقة ضعيفة.',
'ساهم الترانزستور في تقليل الحجم والحرارة والطاقة مقارنة بالصمامات المفرغة.',
'سمح دمج المكونات على شريحة واحدة بتقليل المسافات وتحسين الأداء وخفض الطاقة لكل عملية.',
'تطورت المعالجات الدقيقة لتقدم قدرة حسابية كبيرة وكفاءة طاقة أعلى، مع استمرار تحديات الحرارة والتصنيع.'
];
document.querySelectorAll('.era-btn[data-era]').forEach(b=>b.addEventListener('click',()=>{document.querySelectorAll('.era-btn[data-era]').forEach(x=>x.classList.remove('active'));b.classList.add('active');document.getElementById('eraDetail').textContent=eraTexts[Number(b.dataset.era)];}));
document.getElementById('noteForm').addEventListener('submit',e=>{e.preventDefault();const input=document.getElementById('noteText');const value=input.value.trim();if(!value)return;const div=document.createElement('div');div.className='note';div.textContent=value;document.getElementById('notes').appendChild(div);input.value='';});
const slider=document.getElementById('doubling');
if(slider)slider.addEventListener('input',()=>{const n=Number(slider.value),v=2**n;document.getElementById('doublingN').textContent=n;document.getElementById('transistorCount').textContent=v+' وحدات نسبية';document.getElementById('transistorBar').style.width=(v/32*100)+'%';});
document.querySelectorAll('#quiz button').forEach(b=>b.addEventListener('click',()=>{document.getElementById('quizResult').textContent=b.dataset.answer==='yes'?'إجابة صحيحة! إدارة الأحمال ودمج الخدمات يساعدان على الاستفادة من الموارد.':'حاول مرة أخرى: ابحث عن الاختيار الذي يحسن استخدام الموارد.';}));
showPage(0);
</script>
</body></html>
