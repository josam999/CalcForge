# Calc Forge

**خمس حاسبات في صفحة واحدة، وكل حساب بيتعمل على جهازك.** قرض بجدول سداد كامل تقدر تنسخه، زكاة بالخطوات على أساس الذهب أو الفضة، تحويل وحدات في الاتجاهين، هجري وميلادي والعمر والأيام الباقية، ونِسب وخصم وضريبة وبقشيش. ملف HTML واحد، بدون مكتبات وبدون بناء وبدون سيرفر، وبيشتغل أوفلاين بعد أول فتحة.

عربي أولًا، والإنجليزي في الآخر تحت.

**[افتح Calc Forge](https://josam999.github.io/CalcForge/)** · [الحاسبات](#الحاسبات) · [إزاي بيحسب](#إزاي-بيحسب) · [اللي اتاختبر](#اللي-اتاختبر) · [حدود](#حدود-لازم-تعرفها)

## الحاسبات

| | |
| --- | --- |
| **القرض** | المبلغ، الفايدة السنوية، المدة بالشهور أو السنين. القسط الشهري، إجمالي المدفوع، إجمالي الفايدة، والفايدة كنسبة من المبلغ. جدول سداد كامل (قسط، فايدة، أصل، رصيد) بيتنسخ بزرار أو بيتنزّل CSV. المعادلة المكتوبة في الصفحة هي نفسها اللي بتتحسب، بالتعويض بالأرقام بتاعتك. |
| **الزكاة** | نقد، أرصدة بنكية، جرامات ذهب وفضة بسعر الجرام اللي إنت بتدخله، أسهم، بضاعة، فلوس لك عند الناس، ناقص فلوس عليك. النصاب على أساس الذهب (85 جم) أو الفضة (595 جم) وبتغيّر الجرامات لو مذهبك مختلف. الخطوات مكتوبة سطر سطر: كل بند، الإجمالي، المخصوم، الوعاء، قيمة النصاب، المقارنة، وبعدها 2.5%. |
| **الوحدات** | طول، وزن، مساحة، حجم، حرارة، وحجم بيانات. اكتب في أي خانة والطرف التاني بيتحول في نفس اللحظة، مع سطر بيقول 1 وحدة = كام من التانية والوحدة الأساسية. |
| **التواريخ** | ميلادي ← هجري وهجري ← ميلادي بتقويم أم القرى، العمر من تاريخ الميلاد (سنين وشهور وأيام + إجمالي الأيام + عيد الميلاد الجاي)، والأيام الباقية لتاريخ أو اللي فاتت منه. |
| **النِسب** | نسبة من رقم مع الزيادة والنقصان، خصم (السعر النهائي والموفّر)، ضريبة (إضافة 14% أو أي نسبة بتغيّرها، وإزالة الضريبة من مبلغ شامل)، وبقشيش وتقسيم الفاتورة على عدد أشخاص. |

## إزاي بيحسب

- **`index.html` هو التطبيق كله**: markup وCSS وكل الدوال في ملف واحد. مفيش framework، مفيش CDN، مفيش build، ومفيش أي طلب شبكة غير تحميل الصفحة نفسها.
- **القرض** بمعادلة الأقساط المتساوية: `PMT = P × r ÷ (1 − (1 + r)^−n)` حيث `r` = الفايدة السنوية ÷ 12 ÷ 100 و`n` = عدد الشهور. فيه اختيار قسط أول الشهر (annuity due) وفايدة 0%. كل صف في الجدول بيتقرب لخانتين، وآخر قسط بيتظبط عشان الرصيد يقفل على صفر، عشان كده مجموع الصفوف بيساوي الإجمالي بالظبط.
- **الزكاة** جمع كل بند، طرح اللي عليك، مقارنة الوعاء بقيمة النصاب (جرامات النصاب × سعر الجرام)، وبعدين النسبة (2.5% افتراضيًا). مفيش سعر بييجي من النت ومفيش فتوى جوه الصفحة.
- **التحويل** بمعاملات ثابتة للوحدة الأساسية (متر، كيلوجرام، متر مربع، لتر، بايت)، والحرارة بدوال تحويل خاصة مش معامل. حجم البيانات ثنائي: 1 كيلوبايت = 1024 بايت.
- **الهجري** بجدول أطوال شهور أم القرى من 1400 لـ 1499 هجري (1979 – 2076 ميلادي) مخزّن في الصفحة كأرقام، والتحويل بيتعمل على رقم اليوم اليولياني، ونفس الطريقة اللي بتخلي التحويل في الاتجاهين يرجع لنفس التاريخ بالظبط.
- **`sw.js`** بيخلي الصفحة تفتح من غير نت بعد أول زيارة. مفيش أي حاجة تانية بتتخزن ومفيش أي حاجة بتتبعت.

## اللي اتاختبر

**759 فحص على الدوال نفسها في Node**، مقارنة بحسابات مستقلة: Python لتحويل التواريخ (حزمة `hijri-converter` اللي بتستخدم بيانات أم القرى)، وتعريفات الوحدات الدولية الدقيقة، وحساب الفايدة والنسب بالآلة الحاسبة. النتيجة: 759 ناجح، 0 فاشل.

**والموقع الحقيقي في متصفح بعرض تليفون (390×844):** 36 تحويل وحدة في الاتجاهين، 10 تحويلات تاريخ (بما فيها حدود المدى 1400 و1499 هجري)، 3 تواريخ غلط اترفضت، 4 حالات قرض، 3 حالات زكاة، و13 رقم في النسب، كلها مقروءة من الخانات اللي على الشاشة مش من الكود.

أرقام بعينها من اللي اتأكدت منه:

- **قرض 100,000 بفايدة 12% على 24 شهر**: القسط **4,707.35**، إجمالي المدفوع **112,976.34**، إجمالي الفايدة **12,976.34**. الـ 24 صف في الجدول مجموعهم 112,976.34 و12,976.34 بالظبط، ومجموع الأصل 100,000، والرصيد في آخر صف 0.00. أول صف: فايدة 1,000.00 وأصل 3,707.35.
- **قرض 200,000 بفايدة 18.5% على 5 سنين**: القسط **5,133.24** على 60 شهر، وإجمالي الفايدة **107,994.58**.
- **قرض 100,000 بفايدة 12% والقسط في أول الشهر**: القسط **4,660.74** (أقل من 4,707.35 بنسبة الفايدة الشهرية).
- **زكاة**: 50,000 نقد + 120,000 بنك + 60 جم ذهب بسعر 4,000 + 300 جم فضة بسعر 45 + 80,000 أسهم + 20,000 بضاعة + 10,000 لك عند الناس − 30,000 عليك = وعاء **503,500.00**. على أساس الذهب النصاب **340,000.00** والزكاة **12,587.50**. على أساس الفضة النصاب **26,775.00** والزكاة برضه **12,587.50**.
- **وحدات**: 1 ميل = 1.609344 كم، 1 كم = 0.621371 ميل، 1 بوصة = 2.54 سم، 1 كجم = 2.2046 باوند، 1 فدان = 4,200.833 م²، 1 أكر = 4,046.8564224 م²، 1 جالون أمريكي = 3.7854118 لتر، 1 م³ = 1,000 لتر، 100°م = 212°ف، 32°ف = 0°م، 0°م = 273.15 كلفن، 1 جيجابايت = 1,024 ميجابايت، 1 بايت = 8 بت.
- **تواريخ**: 10 ديسمبر 2026 = **1 رجب 1448 هـ** (الخميس)، واتأكدت منه على تقويم أم القرى المنشور على aladhan.com. 18 فبراير 2026 = **1 رمضان 1447**، 20 نوفمبر 1979 = **1 محرم 1400**، و1 رجب 1448 رجع لـ 10 ديسمبر 2026. 31 فبراير 2026 و31 رجب 1448 اترفضوا برسالة واضحة.
- **عمر** من 10 أبريل 1998 لـ 10 ديسمبر 2026: **28 سنة و8 شهور**، **10,471 يوم**، وعيد الميلاد الجاي باقي **121 يوم**.
- **نسب**: 15% من 2,400 = **360**، +15% = **2,760**، −15% = **2,040**. خصم 25% على 1,200 = **900** (وفّرت 300). 1,000 + ضريبة 14% = **1,140** وقيمة الضريبة **140**، وإزالة الضريبة من 1,140 = **1,000**. فاتورة 600 ببقشيش 12% على 4 = **672**، نصيب الشخص **168**.

## حدود لازم تعرفها

- **الهجري بأم القرى بس.** بلاد وطرق تانية ممكن تفرق يوم. المدى 1400 – 1499 هجري، وبعيد عن المدى الصفحة بتقول كده بدل ما تخمّن.
- **القرض بفايدة ثابتة.** مفيش مصاريف إدارية ولا تأمين ولا غرامة سداد مبكر ولا فايدة متغيرة، ولو البنك بيحسبها بطريقة تانية الرقم هيختلف.
- **الزكاة آلة حساب مش فتوى.** أسعار الجرام وجرامات النصاب أرقام إنت اللي بتكتبها، والحاسبة مش بتجيب سعر ومش بتفتي. الحول والديون المشكوك فيها والحالات الغريبة اسأل فيها شيخ.
- **حجم البيانات ثنائي (1024)**، مش عشري (1000).
- **مفيش حفظ ولا مزامنة.** اقفل الصفحة وكل الخانات تفضل فاضية زي أول مرة.
- **الأرقام بتظهر بفاصل ألوف إنجليزي (1,234.56)** وعلامة عشرية نقطة، عشان تنسخ منها لأي مكان.

## الملفات

- `index.html`: التطبيق كله: الشكل والستايل والدوال والواجهة.
- `sw.js`: service worker بسيط يخلي الصفحة تفتح أوفلاين.
- `og.png`: كارت المشاركة 1200×630.

مجاني، بدون حساب، بدون تتبع، بدون رفع. اتعمل بواسطة [josam999](https://github.com/josam999).

---

## English

**Five calculators in one page, and every calculation runs on your device.** A loan with a full amortisation table you can copy out, zakat worked step by step on a gold or silver nisab, unit conversion in both directions, Gregorian ↔ Hijri dates with age and days-left, and percentages, discounts, VAT and bill splitting. One HTML file: no framework, no CDN, no build step, no server, and it opens offline after the first visit.

| | |
| --- | --- |
| **Loan** | Principal, annual rate, term in months or years. Monthly payment, total paid, total interest, interest as a share of the principal, and a full amortisation table (payment, interest, principal, balance) with a copy button and a CSV download. The formula on the page is the formula it runs, with your numbers substituted. |
| **Zakat** | Cash, bank balances, gold and silver grams at the gram price you enter, stocks, trade goods, money owed to you, minus what you owe. Nisab on the gold basis (85 g) or the silver basis (595 g), with the gram figure editable. Every step is printed: each line, the total, the deduction, the net, the nisab value, the comparison, then the rate. |
| **Units** | Length, weight, area, volume, temperature and data size. Type in either box and the other follows, with the "1 unit = n units" line and the base unit named. |
| **Dates** | Gregorian → Hijri and Hijri → Gregorian on the Umm al-Qura calendar, age from a birth date (years, months, days, total days, next birthday), and days until or since a date. |
| **Percent** | Percent of a number with the increase and the decrease, a discount (final price and what you save), VAT (add at 14% or any rate you set, and strip VAT out of a gross amount), and a tip with a bill split. |

How it works: `index.html` is the whole app. The loan uses the annuity formula `PMT = P × r ÷ (1 − (1 + r)^−n)` with an annuity-due option and a zero-rate case; each table row is rounded to two decimals and the final payment is adjusted so the balance closes at exactly zero. Units convert through fixed base-unit factors, with real functions for temperature; data sizes are binary. Hijri conversion uses the Umm al-Qura month-length table for 1400–1499 AH stored in the page, converted over Julian day numbers so both directions round-trip exactly. `sw.js` keeps the page openable offline.

**Tested:** 759 assertions on the page's own functions in Node, compared against independent implementations (Python's `hijri-converter` for Umm al-Qura dates, the exact international unit definitions, and plain arithmetic for the loan and percentages): 759 passed, 0 failed. Then the live page in a 390×844 phone viewport: 36 unit conversions both ways, 10 date conversions including the 1400 and 1499 AH range edges, 3 invalid dates rejected, 4 loan configurations, 3 zakat configurations and 13 percentage values, all read from the boxes on screen.

**Limits:** Umm al-Qura only, so other methods and countries can differ by a day; the loan assumes a fixed rate with no fees, insurance or early-repayment charge; zakat is arithmetic, not a ruling, and takes the gold and silver prices you type; data sizes are binary (1024); nothing is saved between visits.

Free, no account, no tracking, no upload. Made by [josam999](https://github.com/josam999).
