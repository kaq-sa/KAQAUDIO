# KAQAUDIO

**معالجة صوت المايك وتوجيهه على Windows x64** · واجهة عربية وإنجليزية

[تحميل المثبّت Setup.exe](https://github.com/kaq-sa/KAQAUDIO/releases/latest/download/Setup.exe) · [الإصدارات والتغييرات](https://github.com/kaq-sa/KAQAUDIO/releases) · [الإبلاغ عن مشكلة](https://github.com/kaq-sa/KAQAUDIO/issues)

اختر المايك والقناة ثم «وجهة الصوت المعالج». تبدأ الفلاتر مطفأة والكسب صفر مع محدّد حماية للذروة. تقدر تضيف عزل ضجيج عند 48 kHz، وبوابة، وEQ، وكمبرسر، وتثبيت مستوى ومؤثرات. تبويب «اختبار الصوت» يقارن نفس اللقطة قبل المعالجة وبعدها في الذاكرة لمدة خمس ثوانٍ.

## اختر مسارك

| الحالة | المايك في KAQAUDIO | الوجهة والخطوة التالية |
|---|---|---|
| بدون مكسر، اختبار فقط | مايك USB أو سماعة أو كرت صوت | **بدون مكسر**. يتيح التسجيل وسماع النفس، ولا ينشئ مايكًا في ويندوز. |
| بدون مكسر، ديسكورد أو OBS | المايك الحقيقي | ثبّت [VB-CABLE](https://vb-audio.com/Cable/) بشكل منفصل. اختر **CABLE Input** هنا و**CABLE Output** كميكروفون في التطبيق. |
| BEACN Mix Create | مايك خارجي | **Mic Relay**. احذف المايك الأصلي من مصادر Mic في BEACN واستخدم Voice Chat Mic للمحادثة. |
| GoXLR أو Mini | مايك خارجي مستقل | خصّص **Music** أو **Sample** للصوت المعالج فقط. فعّل القناة في صف **Broadcast Stream Mix** داخل Routing واستخدم المزيج في OBS. لا توجّه الموسيقى لنفس القناة. |
| RØDECaster Pro II أو Duo | مايك خارجي مستقل | خصّص **Chat** أو **Secondary** للقناة المعالجة. أضفها للمزيج المطلوب فقط واضبط Custom Routing وMix-minus. Secondary يتطلب اتصال USB 2. |
| المايك موصّل بالمكسر نفسه | **Chat Mic** في GoXLR أو **Chat / Secondary** في RØDECaster بعد تخصيص مخرج USB للمايك وحده | اختر **CABLE Input** ثم **CABLE Output** داخل التطبيق. لا ترسل الصوت لنفس المكسر. |
| VoiceMeeter Banana أو Potato | المايك الحقيقي | **VoiceMeeter AUX Input** ← فعّل B2 على AUX وحده واختر Out B2 كميكروفون في التطبيق. |

### تجنّب الصدى وتكرار الصوت

- ابدأ بـ WASAPI المشترك. إذا احتجز برنامج آخر تعريف ASIO استخدم WASAPI أو اترك ASIO لتطبيق واحد. البرنامج لا يغيّر أجهزة ويندوز الافتراضية ولا يستبدل تطبيق المكسر.
- استخدم سماعات رأس للمراقبة. اختر مسار سماع واحدًا: المراقبة المباشرة من الكرت أو «سماع نفسك». عطّل «الاستماع إلى هذا الجهاز» في ويندوز إذا كان يكرّر الصوت.
- لا تجعل الكابل الافتراضي مخرج ويندوز العام. إذا استعملت مايكًا منفصلًا في OBS، احذف صوته الخام من مزيج البث.
- تظهر الوجهات المعروفة حسب أسماء أجهزة ويندوز المتصلة. يخفي البرنامج مسارات الرجوع المعروفة لنفس المكسر. لو غابت الوجهة لا يحوّل الصوت للسماعات تلقائيًا. راجع أيضًا التوجيه داخل المكسر؛ البرنامج لا يقرأ مصفوفة التوجيه الداخلية. عند تبديل نوع المكسر اختر الوضع المحلي أولًا.
- اختُبر فعليًا على BEACN Mix Create وFocusrite، واختُبر الوضع المحلي. مسارات GoXLR وRØDECaster وVB-CABLE وVoiceMeeter **تجريبية**: اختُبرت قواعد التوجيه برمجيًا وقد تختلف الأسماء حسب التعريف واللغة. أرفق أسماء الأجهزة والإصدار عند الإبلاغ عن مشكلة، بدون بيانات شخصية.

## التثبيت والتحديث

الإصدار التجريبي موقّع بشهادة تطوير محلية وليست شهادة ناشر موثوقة لدى ويندوز. ملفات الإصدار تتضمن SHA256.txt. يفحص البرنامج وجود تحديث عند فتح الواجهة ومرة يوميًا أثناء ظهورها. اختر التثبيت من الإعدادات عندما يناسبك توقف الصوت لإعادة التشغيل. يتحقق البرنامج من توقيع التحديث بمفتاح منفصل. إغلاق النافذة يبقي الصوت شغّالًا؛ الخروج الكامل من الأيقونة بجانب الساعة.

## English

KAQAUDIO processes a microphone in real time on Windows x64. Select the physical input and a dedicated output. **Local** provides testing and monitoring only. For a virtual microphone, install VB-CABLE separately, send to **CABLE Input** and select **CABLE Output** in your app. BEACN uses **Mic Relay**. For experimental mixer routes, reserve **GoXLR Music/Sample**, **RØDECaster Chat/Secondary** or **VoiceMeeter AUX** exclusively for the processed signal. If capturing a mixer mic, isolate it first and use a separate virtual cable. Do not return the mix to its own input. Use headphones and a single monitoring path.

This repository hosts Windows releases and documentation. The installer uses a local development certificate; in-app updates are verified separately. The app checks daily when open and asks before installing.

[GoXLR routing guide](https://goxlr.io/goxlr-routing-guide) · [RØDE USB routing](https://rode.com/en-us/user-guides/rodecaster-pro-ii/a-guide-to-setting-up-usb-connections-on-the-rodecaster-pro-ii) · [RØDE virtual devices](https://help.rode.com/hc/en-us/articles/10559691454991-Optimal-Settings-for-R%C3%98DECaster-Pro-II-Duo-Virtual-Devices) · [VoiceMeeter I/O](https://voicemeeter.com/quick-tips-voicemeeter-virtual-inputs-and-outputs-windows-10-and-up) · [Third-party notices](THIRD-PARTY-NOTICES.txt)