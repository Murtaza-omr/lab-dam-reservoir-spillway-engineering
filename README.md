# LAB 67 — مختبر هندسة السدود والخزانات والمفيضات
# LAB 67 — Dam, Reservoir & Spillway Engineering Lab

**المطور مرتضى / Developer Mortada** · Developer: MURTAZA · MURTAZA ENGINEERING & TECHNOLOGY LABS

- معاينة / Preview: https://murtaza-omr.github.io/lab-dam-reservoir-spillway-engineering/
- مستودع / Repository: https://github.com/Murtaza-omr/lab-dam-reservoir-spillway-engineering
- منصة المختبرات الموحدة / Unified labs platform: https://murtaza-omr.github.io/murtaza-engineering-labs/
- منصة المطور مرتضى / Mortada Platform: https://murtaza-omr.github.io/

> **تعليمي فقط:** ليس تصميم سد ولا تقييم سلامة سد رسمي ولا فحص مطابقة كود ولا بديلاً عن مهندس سدود مرخّص أو جهة تنظيمية. كل النماذج مبسّطة وموسومة داخل كل قسم، والعيّنات الاصطناعية موسومة.
> **Educational only:** not dam design, not an official dam-safety assessment, not a code-compliance check, and not a substitute for a licensed dam engineer or a regulator. Every simplified model and synthetic sample is labelled in its section.

## الوصف / Description

مختبر جامعي تفاعلي ثنائي اللغة (عربي RTL / English LTR) بملف `index.html` واحد، لوحة تحكم حية بـ14 مؤشراً، ورسوم canvas من البيانات الحية، وصابونة AI (كرة حمراء بعينين تتبعان المؤشر؛ أسئلة المختبر تُجاب محلياً من بياناتك الحية، والعامة عبر خدمة صابونة، بلا حقل مفتاح API أبداً)، وتصدير CSV/JSON كامل المدخلات والنتائج وصفوف CSV، وسجل أحداث.

A bilingual (Arabic RTL / English LTR) interactive university lab in a single `index.html`: live 14-KPI dashboard, canvas charts from live data, Sabouna AI (red ball with cursor-tracking eyes; lab questions answered locally from your live data, general questions via the Sabouna service, never an API-key field), full CSV/JSON export of inputs, results and CSV rows, and an event log.

### الأقسام / Sections

1. **استقرار سد جاذبي لكل متر / Gravity-dam stability per metre** — وزن شبه منحرف، هيدروستاتيكي منبع/مصب، رفع بمصرف، زلزالي شبه ساكن kh وWestergaard مبسّط موسومان، محصلة ولامركزية وضغطا قاعدة، FS انزلاق/انقلاب، ثلث أوسط.
2. **خزان وتخزين / Reservoir & storage** — `A(z)=A₀(z/H)^m` وتكامل حجم، ميت/حي/فيضان، تبخر/تسرب/طلب، أيام إمداد، عائد مبسّط موسوم.
3. **مفيض وبوابات / Spillway & gates** — أوجي `Q=C·Le·H^1.5` بانكماش ركائز/دعامات، بوابة orifice، فرود وعمق تابع وطول حوض مبسّط موسوم، مؤشر تكهف مبسّط موسوم.
4. **توجيه فيضان / Flood routing** — Modified Puls فعلي على هيدروغراف اصطناعي موسوم (مثلثي/غاما): ذروة خارجة وتوهين وتأخر وأقصى منسوب.
5. **تسرب ورفع / Seepage & uplift** — Darcy وشبكة جريان `q=k·H·Nf/Nd`، تدرج خروج/حرج وFS أنابيب، توزيع رفع مع مصرف.
6. **سد ركامي / Embankment** — منحدر لانهائي بنسبة ru موسومة، مرشح Terzaghi، هبوط انضغاط بعامل زمن تقريبي موسوم.
7. **طاقة مائية / Hydropower** — `P=ρgQHη` وطاقة سنوية وعامل سعة، فقد Darcy–Weisbach، مطرقة Joukowsky بتخفيض إغلاق بطيء مبسّط موسوم.
8. **ترسيب وخلوص وفحص / Sediment, freeboard, checklist** — Brune مبسّطة موسومة وعمر خزان، خلوص بإعداد رياح وSMB مبسّطة موسومة، قائمة فحص تعليمية شفافة النقاط (ليست تقييماً رسمياً).
9. **CSV صارم / Strict CSV** — `hour,inflow_m3s,outflow_m3s,level_m`: تحقق صارم بلا تطبيع صامت، ذروات وتوهين وتوازن حجم وتغير تخزين وانحدار منسوب–تخزين. عيّنة اصطناعية موسومة قابلة للتحميل/التعبئة.


English section summary: (1) gravity-dam stability per metre with drain uplift and labelled pseudo-static seismic; (2) reservoir area–elevation storage, dead/live/flood, days of supply, labelled simplified yield; (3) ogee spillway with pier/abutment contraction, gate orifice, Froude/sequent depth, labelled simplified basin length and cavitation index; (4) Modified Puls level-pool routing of a labelled synthetic triangular/gamma hydrograph; (5) Darcy/flow-net seepage, exit/critical gradient, piping FS, uplift with drain; (6) embankment infinite slope with labelled ru, Terzaghi filter, consolidation settlement with approximate labelled U(Tv); (7) hydropower P=ρgQHη, Darcy–Weisbach losses, Joukowsky hammer with labelled slow-closure reduction; (8) labelled simplified Brune sedimentation, reservoir life, wind-setup/SMB freeboard screen, transparent educational checklist (not an official assessment); (9) strict CSV inflow/outflow/level analysis with labelled synthetic sample.

## طريقة الاستخدام خطوة بخطوة / Step-by-step usage

1. افتح رابط المعاينة وابدأ من لوحة التحكم (14 مؤشراً حياً). / Open the preview and start at the dashboard (14 live KPIs).
2. غيّر أي مدخل موثّق الوحدات في الأقسام التسعة؛ النتائج والرسوم واللوحة تتحدث فوراً، والمدخل غير الصالح يُبطل نتائج قسمه (لا قيم قديمة) ويحجب التصدير. / Change any unit-labelled input in the nine sections; results, charts and dashboard update at once, and an invalid input invalidates its section (no stale values) and blocks export.
3. بدّل اللغة بزر English/العربية أعلى الصفحة. / Switch language with the English/العربية button.
4. في القسم 9 الصق CSV بالترويسة الدقيقة أو استورد ملفاً ثم اضغط «تحليل CSV»، أو أبقِ العيّنة الاصطناعية الموسومة ونزّلها. / In section 9 paste CSV with the exact header or import a file and press “Analyse CSV”, or keep/download the labelled synthetic sample.
5. صدّر CSV أو JSON من لوحة التحكم. / Export CSV or JSON from the dashboard.
6. اسأل صابونة AI (الكرة الحمراء) عن أي مؤشر أو قسم. / Ask Sabouna AI (red ball) about any KPI or section.
7. محلياً: افتح `index.html` مباشرة في المتصفح — لا خادم ولا بناء. / Locally: open `index.html` directly — no server or build step.

## المعادلات / Equations

المعادلات ظاهرة داخل كل قسم في الصفحة، وموثقة مع حدودها في `docs/MODEL_NOTES.md`.
Equations are shown in each section of the page and documented with their limits in `docs/MODEL_NOTES.md`.

## حدود النموذج / Model limits

نماذج مبسّطة موسومة صراحة بالعربي والإنجليزي: زلزالي شبه ساكن وWestergaard، عائد خزان، طول حوض وتكهف، هيدروغراف اصطناعي وسطح مستوٍ Level-pool، شبكة جريان بأعداد مدخلة، منحدر لانهائي وru وU(Tv)، تخفيض مطرقة إغلاق بطيء، Brune وSMB، وقائمة تعليمية. لا CFD ولا قياسات حقيقية ولا تصميم ولا تقييم سلامة رسمي.

Simplified models explicitly labelled in Arabic and English: pseudo-static seismic/Westergaard, reservoir yield, basin length/cavitation, synthetic hydrograph/level-pool, input-count flow net, infinite slope/ru/U(Tv), slow-closure hammer reduction, Brune/SMB, educational checklist. No CFD, no real measurements, no design, no official safety assessment.

## الاعتماد والتواصل / Credit & contact

المطور مرتضى / Developer Mortada · Developer: MURTAZA
Instagram [@hd34](https://instagram.com/hd34) · +17633422732 · +447576061496

## الترخيص / License

MIT — see `LICENSE`. المساهمة / Contributing: `CONTRIBUTING.md` · مدونة السلوك / Code of conduct: `CODE_OF_CONDUCT.md` · الاستشهاد / Citation: `CITATION.cff` · سجل الاختبار / Test log: `TEST_LOG.md`
