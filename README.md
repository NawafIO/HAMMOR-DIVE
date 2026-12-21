# HAMMOR Dive | هامور دايف

Experimental Android voice assistant. Current build: v0.4.3.

مساعد صوتي تجريبي لأندرويد.

**ملف APK لم يُنشر بعد** · APK pending · [الإصدارات / Releases](https://github.com/NawafIO/HAMMOR-DIVE/releases)

[![مخطط متحرك يوضح التحميل والفحص ومراجعة الأذونات](docs/android-flow.svg)](docs/android-flow.svg)

رسم توضيحي للمراحل. اضغط على عنوان الخطوة لفتح التفاصيل.  
Illustrated guide. Tap each step to expand it.

<details open>
<summary><b>01 · تحميل التطبيق وتثبيته | Download and install</b></summary>

بعد نشر الإصدار، افتح **Releases** ثم **Assets** واختر ملف **APK**. إذا ما وجدت الملف، انتظر نشره. ملفات **Source code** لا تثبّت التطبيق.

إذا طلب أندرويد إذن التثبيت من هذا المصدر، راجع اسم المتصفح أو مدير الملفات الذي فتحت منه الملف. امنح الإذن فقط إذا وثقت بالمصدر، ثم ألغِه بعد التثبيت من إعدادات **تثبيت تطبيقات غير معروفة**.

Once published, select the APK under **Releases → Assets**. If Android requests permission to install from this source, check which browser or file manager is requesting it. Allow only a trusted source and revoke that permission after installation.

</details>

<details>
<summary><b>02 · ماذا ظهر لك؟ | Play Protect</b></summary>

| الرسالة | الإجراء | Action |
| --- | --- | --- |
| طلب فحص التطبيق | وافق على الفحص وانتظر النتيجة | Accept the scan and wait for the result. |
| حظر التثبيت أو تحذير من ضرر | توقّف وسجّل نص التحذير ورقم الإصدار دون بيانات شخصية | Stop. Record the warning and version without personal data. |

إذن التثبيت من مصدر خارجي منفصل عن فحص **Play Protect**. أبقِ الحماية مفعّلة.  
Keep Play Protect on. The installation permission is separate from the security scan.

[دليل Google للتثبيت](https://support.google.com/android/answer/9457058?hl=ar) · [Google Play Protect](https://support.google.com/android/answer/2812853)

</details>

<details>
<summary><b>03 · بدء الجلسة وإيقافها | Start and stop</b></summary>

1. افتح **Full Access** وراجع سبب كل إذن. اسمح بالميكروفون عند استخدام الصوت فقط.
2. أغلق المحتوى الحساس قبل الموافقة على مشاركة الشاشة. جرّب أمرًا بسيطًا مثل «وش ظاهر على الشاشة؟».
3. أوقف الجلسة وتأكد من انتهاء مشاركة الشاشة من إشعارات أندرويد.

Review permissions in **Full Access**. Allow the microphone only for voice input. Close private content before sharing your screen. Try asking “What’s on screen?” End the session and check that screen sharing has stopped.

</details>

## Privacy | الخصوصية

Screen and audio may be sent to a cloud service. Avoid sensitive information. Live device compatibility is not yet verified. Keep Play Protect enabled.

قد تُرسل الشاشة والصوت إلى خدمة سحابية. تجنب المعلومات الحساسة. لم يُتحقق بعد من التوافق الفعلي على الجهاز. أبقِ Play Protect مفعلاً.

Based on [Joyride](https://github.com/fundotinc/joyride). Third-party license obligations apply. Independent project, not affiliated with OpenAI.
