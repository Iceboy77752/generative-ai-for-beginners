# ممیزی سازگاری نسخهٔ ۱.۷

**تاریخ:** ۲۶ آذر ۱۴۰۴ · **ممیز:** Claude (مدیر پروژه)
**اسناد مرجع:** COMMON RESEARCH STANDARD v1.2 · برگه‌های نقش ChatGPT و Gemini (۱.۳) و Meta AI (۱.۶)
**روش:** متن ۱.۷ بدون هیچ تغییری نصب شد. هیچ اصلاحی اعمال نشده. هر یافته با شمارهٔ بند دقیق و اصلاح پیشنهادی آمده.

**حکم کلی:** v1.7 از نظر معماری سالم است — مراحل، ایست‌ها، زنجیرهٔ اختیار و نقش اجرایی مشروط Meta درونا سازگارند. اما **چهار تعارض ماهوی** باقی است که دست‌کم دوتایشان پیش از اولین پروژه باید حل شوند، وگرنه دو محقق خروجی‌های ناهمگون می‌دهند.

---

## الف — تعارض‌های ماهوی

### الف‌۱ · بند ۵.۱، سطح E — تناقض درونی با بند ۲ قاعدهٔ ۹ و بند ۵.۵

**متن:** «E — Myth or unsupported claim: A claim lacking credible support **or contradicted by reliable evidence**.»

**مشکل:** ادعایی که *شواهد معتبر ردش می‌کند* با ادعایی که *هیچ پشتوانه‌ای ندارد* یکی نیست. بند ۲ قاعدهٔ ۹ و بند ۵.۵ کل ساختارشان برای حفظ همین تمایز است. سطح E هر دو را در یک سطل می‌ریزد. سناریونویسی که فقط از روی سطح کار کند، تمایز را از دست می‌دهد و «سندی در دست نیست» را مثل «سند نشان می‌دهد چنین نشد» روایت می‌کند — دقیقاً همان چیزی که اصل سوم صاحب کانال منع کرده.

**اصلاح پیشنهادی:** حذف «or contradicted by reliable evidence» از تعریف E و افزودن یک قید: «A claim contradicted or refuted by reliable evidence is also tier E for purposes of exclusion from assertion, but must be recorded in the Fact Ledger as REFUTED rather than UNSUPPORTED, because the two carry different narrative obligations.»

### الف‌۲ · بند ۵.۵ — تعارض مستقیم با طبقه‌بندی سه‌گانهٔ برگه‌های نقش

**متن:** بند ۵.۵ پنج دسته تعریف می‌کند.

**مشکل:** استاندارد مشترک ۱.۲ قاعدهٔ ۹ و فیلد COUNTER-EVIDENCE در هر دو برگهٔ نقش، **سه** دسته با برچسب‌های `(a) / (b) / (c)` را الزامی کرده‌اند. صاحب کانال تصریح کرده که برگه‌های نقش و استاندارد مشترک بدون تغییر و الزام‌آور می‌مانند. پس محقق دو سند متناقض در دست دارد: یکی سه برچسب می‌خواهد، دیگری پنج. **نتیجهٔ قطعی: ChatGPT و Gemini با دو طرح برچسب‌گذاری متفاوت گزارش می‌دهند و دفتر ادعاها ناهمگون می‌شود.** این عملیاتی‌ترین اشکال موجود است.

**اصلاح پیشنهادی:** افزودن جدول نگاشت به انتهای بند ۵.۵، بدون دست زدن به برگه‌ها:

```
Mapping to the three-category scheme in COMMON RESEARCH STANDARD v1.2 Rule 9,
which remains the labelling authority in research deliverables:
  v1.7 categories 1 and 2  ->  (a) no evidence found
  v1.7 categories 3 and 4  ->  (b) evidence against the claim
  v1.7 category 5          ->  (c) positive evidence the event did not occur
Researchers label with (a)/(b)/(c). The five categories are a finer
description to be given in the limitations field, not a competing label set.
```

### الف‌۳ · بند ۶ مرحلهٔ ۷ — مبنای باریکیِ مرحلهٔ ۱۱ را از بین می‌برد

**متن:** فهرست وظایف ChatGPT در مرحلهٔ ۷ شش قلم دارد و **هیچ اشاره‌ای به یادداشت‌های تولیدی درون‌خطی (بصری و صوتی) ندارد**، حال آنکه مرحلهٔ ۶ تصریح می‌کند سناریو این یادداشت‌ها را دارد.

**مشکل:** مرحلهٔ ۱۱ فقط عناصر «new or changed» را بررسی می‌کند. «تغییریافته نسبت به چه؟» پاسخ باید یادداشت‌هایی باشد که در مرحلهٔ ۷ تأیید شده‌اند. اگر مرحلهٔ ۷ آن‌ها را بررسی نکند، در مرحلهٔ ۱۱ **همه چیز تازه است** و بررسی «باریک» عملاً یک بررسی کامل می‌شود — یعنی همان هزینه‌ای که باریک‌سازی قرار بود از آن جلوگیری کند. برگهٔ نقش ChatGPT (بخش VISUAL AND AUDIO ACCURACY) این را پوشش می‌دهد، اما بند ۶ خلافش را می‌رساند.

**اصلاح پیشنهادی:** افزودن یک قلم به فهرست ChatGPT در مرحلهٔ ۷: «Inline visual and audio production notes — factual implications (per the ChatGPT role brief, VISUAL AND AUDIO ACCURACY). This establishes the cleared baseline against which Stage 11 measures "new or changed".»

### الف‌۴ · بند ۶ مرحلهٔ ۱۱ — صدا حذف شده

**متن:** عنوان و هر پنج زیربند مرحلهٔ ۱۱ فقط به عناصر بصری می‌پردازند.

**مشکل:** برگهٔ نقش ChatGPT صریحاً «sound effects, music cues» را در ممیزی می‌آورد، و بند ۶ مرحلهٔ ۶ هم «Sound design» و «Music direction» را جزو یادداشت‌های تولیدی می‌شمارد. با متن فعلی، جلوهٔ صوتی یا موسیقی‌ای که رویدادی اثبات‌نشده را القا می‌کند، از ممیزی می‌گریزد.

**اصلاح پیشنهادی:** عنوان به «Narrow Visual and Audio Accuracy Check» تغییر کند و یک زیربند افزوده شود: «Sound effects and music cues do not imply an event, action or atmosphere that the evidence cannot establish.»

---

## ب — ابهام‌هایی که به تفسیرهای متفاوت می‌انجامند

### ب‌۱ · بند ۶ مرحلهٔ ۲ — هفت گلولهٔ خروجی در برابر هفت بخش استاندارد مشترک
فهرست «Required outputs» برای ChatGPT و Gemini هفت قلم دارد؛ قالب تحویل استاندارد مشترک ۱.۲ هم هفت بخش دارد، با نام‌های متفاوت. هم‌عدد بودنشان خطرناک است: محقق ممکن است این فهرست را **جایگزین** قالب بفهمد نه خلاصه‌اش.
**اصلاح:** جایگزینی فهرست با ارجاع صریح: «Deliverable format: the seven-section format defined in COMMON RESEARCH STANDARD v1.2, in full. The bullets below are a summary of its content, not a substitute format.»

### ب‌۲ · بند ۶ مرحلهٔ ۲ — خروجی Meta با بخش‌های A تا E برگه‌اش نمی‌خواند
پنج قلم فهرست‌شده با بخش‌های A–E برگهٔ Meta یکی نیستند؛ بخش E («آنچه با این موضوع نمی‌کردم») اصلاً معادلی ندارد.
**اصلاح:** ارجاع به قالب تحویل برگهٔ Meta (بخش‌های A تا E) به‌جای فهرست موازی.

### ب‌۳ · بند ۶ مرحلهٔ ۷ — «Factual accuracy» به Gemini هم داده شده
این قلم، مأموریت Gemini را با ChatGPT هم‌پوشان می‌کند و با دور دوم برگهٔ خودش (SOURCE-GAP AUDIT، چهار قلم مشخص) نمی‌خواند.
**اصلاح:** تغییر قلم نخست Gemini به «Factual accuracy *of sourcing* — single-source claims, non-independent sources, stronger primary sources not used» تا مرز با ChatGPT روشن بماند.

### ب‌۴ · بند ۵.۱ سطح B — تعریف نسبت به ۱.۲ گشادتر شده
«a strong body of evidence **or** accepted consensus, but not meeting the strict requirements of Tier A» دو خوانش دارد. ۱.۲ سطح B را «اجماع غالب» تعریف کرده بود. این گشادگی با قاعدهٔ ۷ استاندارد مشترک تداخل می‌کند، چون آنجا B پارکینگِ ادعایی است که استقلال منابعش هنوز تأیید نشده. حالا B هم «اجماع» را می‌گیرد، هم «شواهد قوی بدون اجماع»، هم «استقلال تأییدنشده».
**اصلاح:** تفکیک صریح: «B covers two distinct situations, which must be stated in the ledger: (i) prevailing consensus; (ii) a claim whose evidence is strong but whose source independence has not yet been confirmed under Rule 7.»

### ب‌۵ · بند ۷.۴ — متولی بررسی پذیرش نام‌برده نشده
بند می‌گوید اختیار پذیرش نهایی با صاحب کانال است، اما نمی‌گوید **چه کسی بررسی را انجام می‌دهد**. یکی از معیارهایش «دقت جزئیات مهم تاریخی یا علمی» است که در جای دیگر کار ChatGPT است.
**اصلاح:** افزودن: «Claude performs the acceptance check and reports its result. Where the check turns on a historical or scientific detail, Claude routes that item to ChatGPT rather than ruling on it. The owner retains final acceptance authority.»

---

## ج — حفاظت‌هایی که در گذر از ۱.۶ به ۱.۷ افتادند

### ج‌۱ · «عین عبارت ادعاهای مورد اختلاف حفظ می‌شود» — قاعدهٔ ۱۱ اساس‌نامه
در هفده قاعدهٔ بند ۲ نیست. قاعدهٔ ۵ فقط ادغام نکردن را پوشش می‌دهد و بند ۴.۴ فقط حذف نکردن را. بازنویسی ادعای مورد مناقشه به زبان خودمان، اختلاف را محو می‌کند بی‌آنکه چیزی ادغام یا حذف شود.
**اصلاح:** افزودن قاعدهٔ ۱۸: «A disputed claim must be recorded in its original wording. Paraphrasing a contested claim erases the dispute.»

### ج‌۲ · بند ۸.۳ — دفتر عملکرد اختیاری شده و الزام خواندنش افتاده
«may be maintained» و هیچ تکلیفی به خواندنش پیش از بریف تازه نیست. بند ۸.۲ فقط خواندن Project State را الزامی می‌کند، که سند وضعیت یک پروژه است نه حافظهٔ عملکرد بین پروژه‌ها. بدون الزام خواندن، این فایل نوشته می‌شود و هرگز خوانده نمی‌شود.
**اصلاح:** «Claude must read PERFORMANCE_LOG.md before preparing a research brief for a new project.»

---

## د — آنچه تأیید می‌شود

- **مراحل و ایست‌ها:** دوازده مرحلهٔ ۰ تا ۱۱، سه ایست پس از مراحل ۴، ۵ و ۹ — درونا سازگار، بدون شماره‌گذاری موازی. ✅
- **ایست ۱ مشروط:** پنج شرط فعال‌سازی، پاک‌شدن خودکار، و حفظ اختیار صاحب کانال — منطقاً کامل. ✅
- **نقش اجرایی مشروط Meta:** بندهای ۳.۵، ۷.۱، ۷.۲ و ۷.۳ با هم سازگارند؛ دسته‌بندی سه‌گانهٔ توان، منع جایگزینی خروجی، و «Meta پیش‌فرض نیست» در هر چهار جا یکدست است. ✅
- **زنجیرهٔ اختیار:** هیچ جا به عضوی اختیار تصمیم نهایی تحریریه داده نشده. محدودیت اختیار Claude در تأیید کاهش دامنه (بند ۷.۲) دقیق و درست است. ✅
- **بندهای تازه که بهبود واقعی‌اند:** ۵.۷ (معیار توقف تحقیق)، ۸.۲ (Project State)، ۷.۴ (بررسی پذیرش پس از تولید)، ۹ (کنترل تغییر). بند ۸.۲ مشکل نداشتن حافظهٔ بین‌جلسه‌ای را درست‌تر از نسخه‌های قبلی حل می‌کند.

---

## ه — حکم

v1.7 **آمادهٔ عمل نیست** تا وقتی دست‌کم الف‌۱ و الف‌۲ حل شوند. این دو، تعارض مستقیم با اسنادی‌اند که صاحب کانال آن‌ها را الزام‌آور و بدون تغییر اعلام کرده، و الف‌۲ به‌طور قطعی باعث می‌شود دو محقق با دو طرح برچسب متفاوت گزارش بدهند.

الف‌۳ و الف‌۴ پیش از مرحلهٔ ۷ باید حل شوند، نه لزوماً پیش از مرحلهٔ ۰.

بندهای ب و ج پیش از مرحلهٔ ۱ بهتر است حل شوند اما مانع شروع نیستند.

تصمیم با صاحب کانال است. هیچ اصلاحی بدون تأیید او اعمال نمی‌شود.
