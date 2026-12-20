# مختبر حمولة المسيّرة واتزان مركز الثقل | Drone Payload & Center-of-Gravity Balance Lab

**المبرمج مرتضى / Programmer Mortada** · هندسة طائرات مسيّرة / Drone Engineering

▶️ المعاينة / Live preview: https://murtaza-omr.github.io/drone-payload-cg-balance-lab/
💻 المستودع / Repository: https://github.com/Murtaza-omr/drone-payload-cg-balance-lab
🌐 منصة المبرمج مرتضى / Mortada Platform: https://murtaza-omr.github.io/

## الوصف (عربي)
أداة حقيقية لاتزان حمولة المسيّرات الرباعية — من نوع أدوات الوزن والاتزان المنتشرة في أمريكا وأوروبا والنادر بالعربية. أدخل مكوناتك الحقيقية (الكتلة بالغرام والموضع X/Y/Z بالسنتيمتر من مركز الدفع) وقيم طائرتك (قاعدة العجلات، MTOW، أقصى دفع للمحرك، طاقة البطارية، قدرة تحويم مقاسة مرجعية)، فيحسب المختبر محلياً بالكامل: مركز الثقل وانحرافه، أحمال المحركات الأربعة عند التحويم بمعادلات العزم، عزم القصور بنموذج الكتل النقطية، نسبة الدفع إلى الوزن، خانق التحويم، هامش الحمولة حتى MTOW، وزمن طيران تقديري بقانون الكتلة^1.5 من قياسك المرجعي — مع لوحة تحكم بارزة من 8 مؤشرات، منظر علوي مرسوم من بياناتك، حلّال موازنة يقترح إزاحة البطارية الدقيقة لتصفير الانحراف، حساسية حمولة، تحذيرات سلامة، حفظ سيناريوهات، وتصدير JSON/CSV. مساعد صابونة AI داخل المشروع يجيب عن أسئلة الاتزان وطائرتك الحالية من بياناتك الحية. ثنائي اللغة عربي RTL / إنجليزي LTR.

## Description (English)
A real quadcopter payload-balance tool — the kind of weight-and-balance tool common in the US and Europe and rare in Arabic. Enter your real components (mass in grams, X/Y/Z position in cm from the thrust center) and aircraft values (wheelbase, MTOW, max thrust per motor, battery energy, a measured hover-power reference), and the lab computes fully locally: center of gravity and its offset, all four hover motor loads from moment equations, point-mass moment of inertia, thrust-to-weight, hover throttle, payload margin to MTOW, and estimated flight time via the mass^1.5 law from your reference measurement — with a prominent 8-KPI dashboard, a top-view map drawn from your data, a balance solver suggesting the exact battery shift to zero the offset, payload sensitivity, safety warnings, saved scenarios, and JSON/CSV export. The Sabouna AI assistant inside answers balance and live-aircraft questions from your data. Fully bilingual Arabic RTL / English LTR.

## طريقة الاستخدام (عربي)
1. زِن كل مكون وقِس موضعه من مركز الدفع (X للأمام، Y لليمين، Z للأعلى) وعدّل الجدول أو أضف مكونات.
2. أدخل قاعدة العجلات وMTOW وأقصى دفع للمحرك وطاقة البطارية من دليل طائرتك.
3. قِس قدرة التحويم عند كتلة معلومة وأدخلها كمرجع لتقدير زمن الطيران.
4. راقب لوحة التحكم والمنظر العلوي والتحذيرات — كل شيء يتحدث فوراً.
5. اضغط «وازِن بإزاحة البطارية» لمعرفة الإزاحة الدقيقة لتصفير انحراف CG.
6. جرّب حساسية الحمولة قبل تركيب حمولة أثقل، واحفظ سيناريوهاتك وصدّر JSON/CSV.
7. اسأل صابونة AI (الكرة الحمراء) عن اتزان طائرتك الحالية.
8. تحقق دائماً من دليل طائرتك وحدود الشركة المصنعة قبل الطيران.

## How to use (English)
1. Weigh each component, measure its position from the thrust center (X forward, Y right, Z up), and edit the table or add components.
2. Enter wheelbase, MTOW, max thrust per motor and battery energy from your manual.
3. Measure hover power at a known mass and enter it as the reference for flight-time estimation.
4. Watch the dashboard, top-view map and warnings — everything updates instantly.
5. Press "Balance by shifting battery" for the exact shift that zeroes the CG offset.
6. Check payload sensitivity before fitting a heavier payload, save scenarios, export JSON/CSV.
7. Ask Sabouna AI (the red ball) about your current aircraft balance.
8. Always check your aircraft manual and manufacturer limits before flying.

## المعادلات / Formulas
- CG = Σ(m·r) / Σm
- Quad-X motor loads: Tᵢ = W/4 ± W·xCG/(4a) ± W·yCG/(4a), a = wheelbase/(2√2)
- Hover power ∝ mass^1.5 (from your measured reference — disclosed estimate)

## التواصل / Contact
- Instagram: [@hd34](https://instagram.com/hd34)
- Phone / WhatsApp: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المبرمج مرتضى / Programmer Mortada**
