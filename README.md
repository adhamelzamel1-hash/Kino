# Kino Stream · كينو ستريم

**A free IPTV player for Windows and Android TV — live channels, movies, series, downloads, subtitles, and Chromecast from the PC app.**

**مشغّل IPTV مجاني لويندوز وأندرويد تي في — بث مباشر، أفلام، مسلسلات، تحميل، ترجمة، وبث إلى Chromecast من تطبيق الكمبيوتر.**

[English](#english) · [العربية](#arabic) · [All releases](https://github.com/adhamelzamel1-hash/Kino/releases)

| Windows PC | Android TV / Google TV |
|:---:|:---:|
| [![Kino on Windows](screenshots/pc-movies.png)](screenshots/pc-movies.png) | [![Kino on Android TV](screenshots/tv-main.png)](screenshots/tv-main.png) |
| Movies library | Main menu |

## Download · التحميل

| Platform · المنصة | File · الملف | Notes · ملاحظات |
|---|---|---|
| **Windows 10/11 (64-bit)** | [Kino-Windows-1.5.zip](https://github.com/adhamelzamel1-hash/Kino/releases/download/v2.1/Kino-Windows-1.5.zip) | ~250 MB zip · ~555 MB extracted. VLC and FFmpeg included. |
| **Android TV 9+** | [Kino-TV-2.1.apk](https://github.com/adhamelzamel1-hash/Kino/releases/download/v2.1/Kino-TV-2.1.apk) | ~11 MB. Works on Google TV / Android TV with a D-pad remote. |

[SHA-256 checksums](https://github.com/adhamelzamel1-hash/Kino/releases/download/v2.1/SHA256SUMS.txt) · [Release notes](https://github.com/adhamelzamel1-hash/Kino/releases/tag/v2.1)

Kino is free: no subscriptions, ads, or paid tiers. Downloads and updates are hosted on GitHub.

<h2 id="english">English</h2>

### What you get

- **Live TV** with provider groups, search, favourites, recent channels, and fast channel switching.
- **TV guide** from the provider's XMLTV feed: the current programme and progress on every live channel, plus NOW / next on Windows and Android TV.
- **Instant search** across channels, movies, and series — results appear while you type, no need to press a button.
- **Movies and series** with recently added rows, episode lists, and a player shortcut back to the series.
- **Continue watching per section** on Android TV: a Movies list and a Series list in the sidebar, with press-and-hold to remove an item.
- **Resume from the series page**: the detail screen offers "Resume Sx Ey" for your last-watched episode and pre-selects that season.
- **Downloads** with a queue, priority controls, progress, resume, and ETA based on real download speed.
- **Subtitles** with optional automatic search, plus a filter for titles that have Arabic subtitles.
- **Chromecast from Windows** for live HLS and on-demand playback, with queue and status controls.
- **New-episode alerts** for series you follow.
- **Arabic and English interface** on Android TV; colour themes on Windows.
- **Built-in updates** from GitHub in both apps.
- **On-device credentials** with no telemetry, analytics, or ads.

### Install on Windows

1. Download `Kino-Windows-1.5.zip` and extract the **whole** folder somewhere permanent.
2. Run `kino.exe` from inside that folder. Keep `kino.exe` together with its `_internal` folder.
3. Windows SmartScreen may warn because the build is not code-signed: choose **More info → Run anyway**.
4. Enter your Xtream Codes server, username, and password — or paste an M3U playlist URL — then choose **Save & connect**.

No installer or administrator rights are needed. Windows credentials are encrypted with Windows DPAPI for your user account.

### Install on Android TV / Google TV

1. Copy `Kino-TV-2.1.apk` to the TV (USB drive, phone, or a downloader app).
2. Open the APK on the TV and allow **Install unknown apps** for the file manager or browser you use.
3. Install and open Kino.
4. When Kino offers an update later, allow Kino itself under **Install unknown apps**, then tap **Download update** again.

Or install over ADB:

```bash
adb install -r Kino-TV-2.1.apk
```

The TV app downloads updates itself — no browser is needed on the TV.

### Updates

Both apps check the latest GitHub release:

- **Windows:** checks quietly at startup and can also check from **Settings → Check for updates**.
- **Android TV:** checks at launch, then downloads and opens the installer in-app.

### Your data and privacy

- Playlist credentials, favourites, history, and downloads stay on your device.
- No credentials are included in this repository or in any release file.
- The apps connect directly to your provider, your EPG, GitHub for updates, and — only if you enable it — the optional subtitle service.
- There is no analytics, telemetry, or advertising.
- Your provider may allow only **one stream connection**. Stop playback on one device before starting on another.

### Requirements

- An active Xtream Codes account or an M3U playlist URL. EPG is optional.
- Windows 10 or 11, 64-bit.
- Android TV / Google TV on Android 9 or newer, with a remote.
- An internet connection.

### Screenshots

**Windows**

| Live TV | Movies | Series |
|:---:|:---:|:---:|
| [![Live TV on Windows](screenshots/pc-live.png)](screenshots/pc-live.png) | [![Movies on Windows](screenshots/pc-movies.png)](screenshots/pc-movies.png) | [![Series on Windows](screenshots/pc-series.png)](screenshots/pc-series.png) |

**Android TV / Google TV**

| Main menu | Live TV |
|:---:|:---:|
| [![Kino main menu](screenshots/tv-main.png)](screenshots/tv-main.png) | [![Live TV on Android TV](screenshots/tv-live.png)](screenshots/tv-live.png) |

| Movies | Series | Search |
|:---:|:---:|:---:|
| [![Movies on Android TV](screenshots/tv-movies.png)](screenshots/tv-movies.png) | [![Series on Android TV](screenshots/tv-series.png)](screenshots/tv-series.png) | [![Search on Android TV](screenshots/tv-search.png)](screenshots/tv-search.png) |

### Verify the download (optional)

```powershell
Get-FileHash .\Kino-Windows-1.5.zip -Algorithm SHA256
Get-FileHash .\Kino-TV-2.1.apk -Algorithm SHA256
```

Known SHA-256 values:

- `Kino-Windows-1.5.zip` — `ce3e545185b2312594540cb723bcb7ecd8514896bccb35183d223877d2c61b84`
- `Kino-TV-2.1.apk` — `c1bfa04058444b155734a6544db4358254a8ca884e67bd7e45917d72ef5a5bcf`

---

<div dir="rtl">

<h2 id="arabic">العربية</h2>

### ما الذي تحصل عليه

- **بث مباشر** مع مجموعات المزوّد، والبحث، والمفضلة، والقنوات الأخيرة، وتنقّل سريع بين القنوات.
- **دليل البرامج** من ملف XMLTV الخاص بالمزوّد: البرنامج الحالي ونسبة تقدّمه على كل قناة مباشرة، مع NOW / التالي على ويندوز وأندرويد تي في.
- **بحث فوري** أثناء الكتابة عبر القنوات والأفلام والمسلسلات — تظهر النتائج تلقائيًا دون الحاجة إلى زر بحث.
- **أفلام ومسلسلات** مع صفوف «أُضيف حديثًا»، وقوائم الحلقات، وزر من المشغّل للعودة إلى صفحة المسلسل.
- **متابعة المشاهدة لكل قسم** على أندرويد تي في: قائمة للأفلام وقائمة للمسلسلات في الشريط الجانبي، مع الضغط المطوّل على زر OK لإزالة أي عنصر.
- **الاستئناف من صفحة المسلسل**: تعرض صفحة التفاصيل زر «استئناف Sx Ey» لآخر حلقة شاهدتها وتختار الموسم تلقائيًا.
- **تحميل** مع قائمة انتظار، وأولوية للتحميلات، ونسبة تقدّم، واستكمال التحميل، ووقت متبقٍّ محسوب من سرعة التحميل الفعلية.
- **ترجمة** مع بحث تلقائي اختياري، وفلتر للعناوين التي تحتوي على ترجمة عربية.
- **البث إلى Chromecast من تطبيق ويندوز** للبث المباشر والأفلام والمسلسلات، مع التحكم في قائمة التشغيل وحالة البث.
- **تنبيهات الحلقات الجديدة** للمسلسلات التي تتابعها.
- **واجهة عربية وإنجليزية** على أندرويد تي في، وثيمات ألوان على ويندوز.
- **تحديثات مدمجة** من GitHub في التطبيقين.
- **بيانات الاعتماد على جهازك فقط**، بدون إعلانات أو تتبّع.

### التثبيت على ويندوز

1. نزّل `Kino-Windows-1.5.zip` وفك ضغط **المجلد كاملًا** في مكان ثابت.
2. شغّل `kino.exe` من داخل المجلد. لا تنقل `kino.exe` بعيدًا عن مجلد `_internal`.
3. قد يعرض Windows SmartScreen تحذيرًا لأن الملف غير موقّع رقميًا: اختر **More info** ثم **Run anyway**.
4. أدخل بيانات Xtream Codes (السيرفر، اسم المستخدم، كلمة المرور) أو رابط قائمة M3U، ثم اختر **Save & connect**.

لا يحتاج التطبيق إلى تثبيت أو صلاحيات مدير. بيانات الدخول مشفّرة على ويندوز بحساب المستخدم عبر DPAPI.

### التثبيت على أندرويد تي في / جوجل تي في

1. انسخ `Kino-TV-2.1.apk` إلى التلفزيون (فلاشة USB أو هاتف أو تطبيق تنزيل).
2. افتح ملف APK على التلفزيون، واسمح بـ **تثبيت تطبيقات غير معروفة** لمدير الملفات أو المتصفح الذي تستخدمه.
3. ثبّت التطبيق وافتحه.
4. عند ظهور تحديث لاحقًا، اسمح لكينو نفسه ضمن **تثبيت تطبيقات غير معروفة**، ثم اضغط **Download update** مرة أخرى.

أو ثبّته عبر ADB:

```bash
adb install -r Kino-TV-2.1.apk
```

تطبيق التلفزيون ينزّل تحديثاته بنفسه، ولا يحتاج إلى متصفح على التلفزيون.

### التحديثات

يتحقق التطبيقان من أحدث إصدار على GitHub:

- **ويندوز:** يتحقق بصمت عند التشغيل، ويمكنك التحقق يدويًا من **Settings ← Check for updates**.
- **أندرويد تي في:** يتحقق عند التشغيل، ثم ينزّل التحديث ويفتح المثبّت داخل التطبيق.

### بياناتك وخصوصيتك

- بيانات القائمة والمفضلة وسجل المشاهدة والتحميلات تبقى على جهازك.
- لا توجد بيانات دخول داخل هذا المستودع أو داخل أي ملف إصدار.
- يتصل التطبيق مباشرة بمزوّدك، وبملف EPG، وبGitHub للتحديثات، وبخدمة الترجمة الاختيارية فقط إذا فعّلتها.
- لا يوجد تحليل استخدام أو تتبّع أو إعلانات.
- قد يسمح مزوّدك بـ **اتصال بث واحد فقط**. أوقف التشغيل على جهاز قبل البدء على جهاز آخر.

### المتطلبات

- حساب Xtream Codes نشط أو رابط قائمة M3U. ملف EPG اختياري.
- ويندوز 10 أو 11 بنسخة 64-bit.
- أندرويد تي في / جوجل تي في بإصدار أندرويد 9 أو أحدث، مع ريموت.
- اتصال بالإنترنت.

### لقطات الشاشة

**ويندوز**

| البث المباشر | الأفلام | المسلسلات |
|:---:|:---:|:---:|
| [![البث المباشر على ويندوز](screenshots/pc-live.png)](screenshots/pc-live.png) | [![الأفلام على ويندوز](screenshots/pc-movies.png)](screenshots/pc-movies.png) | [![المسلسلات على ويندوز](screenshots/pc-series.png)](screenshots/pc-series.png) |

**أندرويد تي في / جوجل تي في**

| القائمة الرئيسية | البث المباشر |
|:---:|:---:|
| [![القائمة الرئيسية](screenshots/tv-main.png)](screenshots/tv-main.png) | [![البث المباشر على التلفزيون](screenshots/tv-live.png)](screenshots/tv-live.png) |

| الأفلام | المسلسلات | البحث |
|:---:|:---:|:---:|
| [![الأفلام على التلفزيون](screenshots/tv-movies.png)](screenshots/tv-movies.png) | [![المسلسلات على التلفزيون](screenshots/tv-series.png)](screenshots/tv-series.png) | [![البحث على التلفزيون](screenshots/tv-search.png)](screenshots/tv-search.png) |

### التحقق من الملفات (اختياري)

```powershell
Get-FileHash .\Kino-Windows-1.5.zip -Algorithm SHA256
Get-FileHash .\Kino-TV-2.1.apk -Algorithm SHA256
```

قيم SHA-256 المعروفة:

- `Kino-Windows-1.5.zip` — `ce3e545185b2312594540cb723bcb7ecd8514896bccb35183d223877d2c61b84`
- `Kino-TV-2.1.apk` — `c1bfa04058444b155734a6544db4358254a8ca884e67bd7e45917d72ef5a5bcf`

</div>

---

Version 2.1 · [Release notes](https://github.com/adhamelzamel1-hash/Kino/releases/tag/v2.1) · [All releases](https://github.com/adhamelzamel1-hash/Kino/releases)
