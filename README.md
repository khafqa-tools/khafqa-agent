# خفقة إيجنت | Khafqa Agent

🌐 **[khafqa.com](https://khafqa.com)** | [الخدمات / Services](https://khafqa.com/services/) | [techtopapp.com](https://techtopapp.com)

**[العربية](#العربية) | [English](#english)**

## العربية

**خفقة إيجنت** تطبيق مكتبي للويندوز والماك، فيه شات تكتب له اللي عايزه والمساعد ينفّذه بنفسه: يفتح المتصفح، يشتغل على موقعك، يراجع النتيجة ويرجّعلك الخلاصة. من غير Terminal، بتفتحه بدبل كليك. تقدر كمان ترفق ملفات في الشات (زر 📎 أو سحب وإفلات).

الموقع والأدوات: [khafqa.com](https://khafqa.com) و [techtopapp.com](https://techtopapp.com) (جرّب أدواتنا على الموقعين).

### الأدوات (25 أداة في الإصدار 2.4.6)

**ووردبريس**
- `wp_request`: التعامل مع موقعك عن طريق واجهة ووردبريس (مسودات وقراءة).
- `wp_upload_media`: رفع صور وملفات لمكتبة الوسائط.
- `wp_backup`: نسخة احتياطية قبل أي تغيير.

**الفيديو**
- `video_info`، `analyze_video`: معلومات وتحليل الفيديو.
- `video_download`: تنزيل فيديو.
- `video_edit`، `video_task`: قص ودمج وتعديل الفيديو.

**التصفح والإنترنت**
- `browser`: التحكم في Chrome (فتح صفحات، ضغط، كتابة، قراءة، ورفع ملف لموقع بموافقتك).
- `browse_page`، `fetch_url`، `open_url`، `http_check`، `api_request`، `fb_search`: قراءة الصفحات وفحص الروابط والـAPI والبحث.

**الملفات والصور**
- `read_file`، `write_file`، `list_dir`، `run_command`: شغل على ملفاتك (بموافقتك في الخطوات الحساسة، ومن غير حذف ومن غير استبدال ملف موجود).
- `view_image`: الإيجنت يشوف صورة ويفهمها.
- `gen_image`: توليد صور (من غير صور نساء).

**بروفايل الموقع والمهام**
- `site_profile_get`، `site_profile_save`، `site_profile_note`: الإيجنت يفتكر معلومات موقعك وقواعده.
- `kit_task`: مهام جاهزة من أدوات خفقة.

### التحميل والتشغيل
1. من صفحة **Releases** حمّل ملف جهازك: `KhafqaAgent-2.4.6-win.zip` للويندوز أو `KhafqaAgent-2.4.6-mac-arm64-signed.zip` للماك (Apple Silicon).
2. تأكد من الملف بمقارنة SHA256 مع `SHA256.txt`.
3. فك الضغط وشغّل التطبيق بدبل كليك.
   - **ماك:** التطبيق مش موقّع من Apple، فعند أول فتح روح **System Settings > Privacy & Security** واضغط **Open Anyway**.
   - **ويندوز:** لو ظهرت رسالة SmartScreen اضغط **More info** ثم **Run anyway**.
4. في الإعدادات حط مفاتيح الـAPI بتاعتك. بتتخزن في مخزن مفاتيح النظام (Keychain / Credential Manager)، مش في ملفات، ومش موجودة في التطبيق.

### الأمان
- الخطوات الحساسة (رفع ملف، تحكم بالماوس والكيبورد، تغييرات، أوامر) بتطلب موافقتك.
- التطبيق لا يحذف ولا يغيّر باسوردات.
- لم يتم اختبار الإصدار على كل أجهزة ويندوز وماك بعد. لو لقيت مشكلة ابعتلنا.

### الترخيص
التطبيق **مجاني للتحميل والاستخدام**، لكنه **غير مفتوح المصدر**. الكود المصدري **غير منشور**. جميع الحقوق محفوظة لخفقة. ممنوع إعادة التوزيع أو التعديل أو الهندسة العكسية. التفاصيل في ملف [LICENSE](LICENSE) وإشعارات المكوّنات الخارجية في [NOTICE.md](NOTICE.md).

---

## English

**Khafqa Agent** is a desktop app for Windows and Mac. You chat with it, and it does the work itself: it opens the browser, works on your site, checks the result and reports back. No Terminal needed, just double-click. You can attach files in the chat (paperclip button or drag and drop).

Try our tools on [khafqa.com](https://khafqa.com) and [techtopapp.com](https://techtopapp.com).

### Tools (25 in version 2.4.6)

- **WordPress:** `wp_request`, `wp_upload_media`, `wp_backup`.
- **Video:** `video_info`, `analyze_video`, `video_download`, `video_edit`, `video_task`.
- **Browsing and web:** `browser` (controls Chrome: open pages, click, type, read, and upload a file to a site with your approval), `browse_page`, `fetch_url`, `open_url`, `http_check`, `api_request`, `fb_search`.
- **Files and images:** `read_file`, `write_file`, `list_dir`, `run_command`, `view_image`, `gen_image`.
- **Site profile and tasks:** `site_profile_get`, `site_profile_save`, `site_profile_note`, `kit_task`.

### Download and run

1. Open **Releases** and download `KhafqaAgent-2.4.6-win.zip` (Windows x64) or `KhafqaAgent-2.4.6-mac-arm64-signed.zip` (Mac, Apple Silicon).
2. Check the SHA256 against `SHA256.txt`.
3. Unzip and double-click the app. The Mac build is ad-hoc signed, not notarized: use **System Settings > Privacy & Security > Open Anyway**. On Windows, SmartScreen may warn: **More info > Run anyway**.
4. Enter your own API keys in Settings. They are stored in the OS keystore, never in files, and none ship with the app.

### Safety

Sensitive steps (file upload, mouse and keyboard control, changes, commands) ask for your approval. The app never deletes files, never overwrites existing files and never changes passwords. It has not yet been tested on every Windows and Mac setup.

### License

Free to download and use. **Not open source: the source code is not published.** All rights reserved by Khafqa. No redistribution, modification or reverse engineering. See [LICENSE](LICENSE). Third-party components are listed in [NOTICE.md](NOTICE.md).
