# Kino Stream · كينو ستريم

**A free IPTV player for Windows, Android TV and phones — live channels, movies, series, smart search, your own group order, local Wi-Fi sync between your devices, downloads, subtitles, and Chromecast from the PC or the phone.**

**مشغّل IPTV مجاني لويندوز وأندرويد تي في والهواتف — بث مباشر، أفلام، مسلسلات، بحث ذكي، ترتيب مجموعاتك، مزامنة محلية عبر الواي فاي بين أجهزتك، تحميل، ترجمة، وبث إلى Chromecast من الكمبيوتر أو الهاتف.**

[English](#english) · [العربية](#arabic) · [All releases](https://github.com/adhamelzamel1-hash/Kino/releases)

| Windows PC | Android TV / Google TV | Phone layout |
|:---:|:---:|:---:|
| [![Kino on Windows](screenshots/pc-movies.png)](screenshots/pc-movies.png) | [![Kino on Android TV](screenshots/tv-main.png)](screenshots/tv-main.png) | [![Kino phone layout](screenshots/phone-home-landscape.png)](screenshots/phone-home-landscape.png) |
| Movies library | Main menu | Phone layout |

## Download · التحميل

| Platform · المنصة | File · الملف | Notes · ملاحظات |
|---|---|---|
| **Windows 10/11 (64-bit)** | [Kino-Windows-1.10.zip](https://github.com/adhamelzamel1-hash/Kino/releases/download/v2.16/Kino-Windows-1.10.zip) | ~250 MB zip · ~555 MB extracted. VLC and FFmpeg included. Adds **Kino Sync**, the **Update playlist** On/Off switch, sliding On/Off switches for every on/off setting, and fixes synced episodes missing from PC **Continue watching** when the library is stale. |
| **Android TV 9+ / phone** | [Kino-TV-2.20.apk](https://github.com/adhamelzamel1-hash/Kino/releases/download/v2.20/Kino-TV-2.20.apk) | ~13 MB. TV layout with a D-pad remote, or switch to Phone layout in Settings for touch. 2.20 adds **tap to pause** and a **seek preview** in the phone-layout player (tap the video to pause or resume; double-tap a side to skip 10 seconds; dragging the seek bar shows the target time above your finger), and fixes the seek bar shaking while you hold or drag it; includes everything from 2.18 (**Are You Still Watching?** fix, **A–Z** sort on Search) and 2.16 (synced **Continue watching** fix, **Update playlist** On/Off switch, sliding On/Off switches, and compact rectangle **Favourites** cards). |

[SHA-256 checksums](https://github.com/adhamelzamel1-hash/Kino/releases/download/v2.20/SHA256SUMS.txt) · [Release notes](https://github.com/adhamelzamel1-hash/Kino/releases/tag/v2.20)

Kino is free: no subscriptions, ads, or paid tiers. Downloads and updates are hosted on GitHub.

<h2 id="english">English</h2>

### What you get

- **New in 2.19 — tap the video to pause (phone layout):** in the phone-layout player, tap anywhere on the video to pause it and tap again to resume. Double-tap the left or right half to jump 10 seconds back or forward. Swiping up or down on the sides still changes brightness and volume.
- **Fixed in 2.20 — seek bar no longer shakes (phone layout):** holding or dragging the seek bar keeps the thumb, the bubble and the time steady under your finger; the time labels now keep a fixed width so the bar no longer shifts sideways while the preview time changes.
- **New in 2.19 — seek bar time preview (phone layout):** hold and drag the seek bar in the phone-layout player and the target time appears in a small bubble above your finger and in the time on the left of the bar; release to jump there. Works in the player and while casting.
- **Fixed in 2.18 — Are You Still Watching?:** it now pauses and asks right after the number of episodes you picked — **After 3** asks before episode 4 and **After 5** asks before episode 6, and the prompt shows the same count. **Continue Watching** starts a fresh count; **Stop Playback** closes the player. Works in the TV layout and the phone layout.
- **New in 2.18 — sort search results A–Z:** on the **Search** screen (Android TV and phone) switch **Best match** ↔ **A–Z** for movies and series results; live channels keep their relevance order. When A–Z is on, Kino picks the matches alphabetically from the whole matching set (up to the 80-result limit per section) with the same Arabic-aware ordering as groups A–Z, including smart-search typo matches. Your choice is remembered. (Windows already has A–Z in the sort dropdown on Movies and Series.)
- **Kino Sync (local, no cloud):** keep your **favourites, watch progress, recent live channels, group customisation and a few settings** in step between your Windows PC and your Android phone, tablet and TV — directly over your own Wi‑Fi, with no account and no cloud server. Turn it on in **Settings → Kino Sync** on each device; one device shows a 6-digit code (valid 2 minutes) and the other joins with that code. Pair each pair of devices once (PC↔phone, PC↔TV, PC↔tablet, phone↔TV…). Everything is encrypted end-to-end with keys created at pairing, deletions propagate too, and sync stays scoped to the same provider (server + username) so different providers never mix. A backup is written before sync is first turned on, nothing changes if you never enable it, and **Sync Diagnostics** shows devices, pending changes, last sync, records sent/received and recent errors — never your credentials. Both devices need Kino open on the same Wi‑Fi to sync. *Windows 1.8 adds Kino Sync (1.10 is the latest Windows build); on Android it is in 2.14 and newer (2.20 is the latest Android build).*
- **Fixed in 2.16 / Windows 1.10 — Continue watching when the library is stale:** episodes you watched on another device now appear in **Continue watching** even if that series is missing from this device's local movie/series list (for example an old TV or PC library that has not been refreshed since the series was added). Kino fetches the series details directly by its ID, adds the episode, applies the progress and shows the fetched poster; removed series are not retried in a loop.
- **Update playlist switch:** in **Settings → Update playlist** turn automatic updates **On** or **Off** (On by default). When On, Kino refreshes the movie and series list automatically — at app start if the saved list is older than 24 hours, and once a day while Kino stays open (never during playback); live channels on Android always load fresh each time the app opens. When Off, Kino keeps your saved list and opens instantly; **Refresh library** still works any time.
- **Sliding On/Off switches everywhere:** every setting that is simply on or off now uses the same sliding On/Off switch. On Android (TV and phone): Program guide (EPG), Ambient Mode, Snowfall, Auto Frame-Rate Matching, Kino Sync and its five sync categories, Next Episode Autoplay, Skip Ending Credits, Hide empty groups and Update playlist. On Windows: Dolby/DTS bitstream, graphics-card decoding, Next Episode Autoplay, Skip Ending Credits, load Arabic subtitles automatically, tray icon, Start with Windows, Kino Sync and its sync categories, the player's audio bitstream switch, the Cast relay switch and the Arabic subtitles only sidebar filter. Options with more than two choices (quality badge, Are You Still Watching, countdown, sync mode, language, layout, theme) keep their dropdowns or chips.
- **Favourites as compact rectangles (Android TV and phone):** the Favourites screen now uses the same compact horizontal cards as **Continue watching** — thumbnail on the left, title and type (Channel / Movie / Series) on the right — in two columns on TV and full-width rows on the phone, so many more favourites fit on screen. Press and hold OK on TV (tap and hold on the phone) still removes just that item.
- **Fixed in Windows 1.9 — Continue watching on the PC:** episodes you watched on your phone, tablet or TV now appear in **Continue watching** on Windows even if you never opened that series on the PC before. 1.8 left progress for episodes of series it had not opened under "Waiting for matching content"; 1.9 fetches the series' episode list automatically and adds the progress to Continue watching.
- **Fixed in Android 2.15 — Continue watching on Android:** episodes you watched on your phone, tablet, TV or PC now appear in **Continue watching** on Android even if you never opened that series on that device before — Kino fetches the series' episode list in the background and applies the progress. Continue watching cards also show the series poster or movie cover for synced items.
- **Ratings on movie and series cards:** the provider's rating now appears on the top corner of each movie and series poster card (for example ★ 7.5), rounded to one decimal.
- **Live TV** with provider groups, search, favourites, recent channels, and fast channel switching — with **Previous / Next channel** buttons in the player (and Up/Down on the TV remote, wrapping around the list).
- **Smooth, continuous live playback:** live channels use a separate connection from library and guide downloads, and Kino reconnects automatically when a live stream drops — tap the message card to retry the channel you are watching.
- **TV guide** from the provider's XMLTV feed: the current programme and progress on every live channel, plus NOW / next on Windows and Android TV. **Off by default on Android** — turn it on in **Settings → Program guide (EPG)** when you want programme listings.
- **Instant search** across channels, movies, and series — results appear while you type, no need to press a button.
- **Smart search:** results still appear while you type, and small spelling mistakes no longer hide a title — “harry poter” finds Harry Potter and “game of trones” finds Game of Thrones. Arabic and English are both understood: letters are normalised (ة/ه، ى/ي, accents, tatweel, Arabic-Indic digits), so “قصه حب” finds قصة حب.
- **Manage groups & sorting:** open **Settings → Groups & sorting → Manage groups** for Live TV, Movies or Series to make the provider's own groups yours — **reorder** them (drag the handle on a touchscreen, or focus a row and use **Move up / Move down** with the remote), **pin** groups to the top, **hide** the ones you never watch, and **rename** them locally. **Search groups** in long lists, switch on **Hide empty groups**, and use **Frequently used** — Kino remembers the groups you open and **Pin frequently used** pins the top ones with one tap. **Reset to provider order** restores the original list. Your changes are saved on this device for each provider and section, survive playlist refreshes (new provider groups join at the end of your order), and never modify the provider's playlist; groups are tracked by the provider's stable category ID (M3U: `group-title`).
- **Sort inside groups:** choose **Provider order**, **A–Z**, **Top rated**, **Newest** or **Oldest** for the movies and series inside each group. Sorting that needs ratings or dates only appears when the provider actually supplies them — Kino never invents ratings, genres, years or dates.
- **Always-fresh library:** with **Update playlist** On (the default), Kino refreshes its search index by itself once a day — at app start when the saved list is older than 24 hours, and while Kino stays open (never during playback) — so newly added movies and series show up in search without a manual refresh. Turn it **Off** in **Settings → Update playlist** and Kino keeps your saved list until you press **Refresh library**. A refresh replaces one provider category at a time, so the old catalogue stays searchable and the TV stays smooth while it runs, and an interrupted refresh resumes where it left off.
- **Phone layout** on Android: choose **Settings → Screen layout → Phone layout** for a full touch interface in portrait or landscape, with a bottom tab bar, an immersive fullscreen player, swipe up/down for volume (right side) and brightness (left side), and double-tap the left/right half to skip −10 s / +10 s. TV layout stays the default. The same touch gestures (volume/brightness swipe, double-tap skip, tap controls) and tappable buttons also work in **TV layout** on a touchscreen.
- **Drag the seeker:** in the TV layout player, tap once to show the controls, then swipe along the progress bar to jump anywhere in a movie or show. Full-screen playback hides the phone and tablet system buttons.
- **Full names on focus:** provider groups and channel names that are cut off now show their full text in a card beside the selection as the remote focus moves onto them — no OK press needed.
- **What's new after each update:** Kino shows a one-time card with the highlights of the version you just installed, then stays out of the way.
- **Themes:** pick a colour skin in **Settings → Themes** — **Kino Navy & Gold** (default), **OLED Black**, **Ramadan**, **Football Green**, or **Retro Cinema**. Each has a preview card, applies instantly without a restart, and is remembered.
- **Ambient Mode:** the background glows with colours taken from the poster you focus, blended with the active theme. On by default; turn it off in **Settings → Ambient Mode**.
- **TV focus design:** focused cards get a glowing ring, lift up and cast a shadow, rows keep a little margin so the glow is not clipped, missing or broken posters show the Kino logo with the title, and loading posters show a soft shimmer. In the phone layout a tap flashes the focus ring briefly.
- **Quality badge:** a small pill in the player shows the real resolution and frame rate (for example `1080p · 50fps`) and a buffer-health dot (green, yellow, red). In **Auto** it appears with the controls and fades after about 4 seconds. **Settings → Quality Badge:** Auto (default), Always, Off.
- **Auto Frame-Rate Matching (Android TV):** the TV matches its refresh rate to the video (50 fps → 50 Hz, 24 fps → 24 Hz) and switches back when playback stops. **Settings → Auto Frame-Rate Matching**, on by default; hidden on devices that cannot switch refresh rate. Phones show the badge only.
- **Cast from your phone:** send live TV, movies, or series from the phone player to your TV / Chromecast — or to any DLNA screen such as a Samsung or Sony Smart TV. While casting, the phone becomes a remote — **Previous / Next channel** for live TV, play/pause, **−10 s / +10 s** and a seek bar for movies and series, **Volume − / +** (or swipe up/down on the right side), and **Stop casting** to continue on the phone.
- **Movies and series** with recently added rows, episode lists, and a player shortcut back to the series.
- **In-player episode controls:** inside a movie or episode the player now has **Next episode**, **Start from beginning** and **Episodes** buttons, and the next episode starts automatically when one ends (Windows and Android TV).
- **Next Episode Countdown & Autoplay:** in the last seconds of an episode a card slides in with the next episode and a live countdown; the following episode starts by itself when the countdown reaches zero. **Play Now** starts it immediately, while **Watch Credits** (or Back) stays on the current episode. The timer follows the video — pausing freezes it, seeking out hides the card, seeking back brings it back — and when a stream does not report its length, auto-advance waits for the real end so nothing is cut early. **Are You Still Watching?** pauses and asks after 3 or 5 episodes in a row. In **Settings → Playback:** Next Episode Autoplay, Countdown Duration (5 / 10 / 15 / 30 s), Skip Ending Credits and Are You Still Watching.
- **Falling snow:** a light snowfall drifts over the TV and phone screens. On by default; turn it off in **Settings → Snowfall**.
- **Remote: Up/Down picks buttons:** on the TV remote, Up and Down inside a movie or episode now move onto the on-screen buttons instead of opening playback settings — Up to the top row (starting at Episodes), Down to the bottom row (starting at Play/Pause). Arrows move between buttons, OK selects, and Back returns to normal controls. Live TV channel switching is unchanged.
- **Search history:** your recent searches appear on the Search screen — pick one to search again, remove it, or clear the whole list.
- **Update badge:** a small **Update available** badge appears beside the **Menu map** icon when a newer Kino version is ready.
- **Every season listed:** fixed missing seasons on some series pages — all seasons offered by the provider now appear.
- **Continue watching per section** on Android TV: a Movies list and a Series list in the sidebar, with press-and-hold OK to remove only the focused item — the same way in Favourites. Favourites uses the same compact horizontal cards as Continue watching (two columns on TV, full-width rows on the phone).
- **Resume from the series page**: the detail screen offers "Resume Sx Ey" for your last-watched episode and pre-selects that season.
- **Downloads** with a queue, priority controls, the real progress percentage, per-item pause/resume, automatic resume after an app restart, and ETA based on real download speed. A failed download now retries by itself until it finishes, and **Retry** works on a failed item. Active downloads show in your notifications with the movie title and **Downloading · N%**, and a notification tells you when one finishes. Downloaded movies and episodes play offline on the phone and the TV.
- **Download folder and Gallery (Android):** finished downloads are saved to a normal video file in **Movies/Kino** by default and appear in the device Gallery — still playable offline inside Kino. Change the folder in **Settings → Download folder** (internal storage or SD card); when you change it, Kino offers to move your finished downloads to the new folder. Deleting a download in Kino deletes the file from the device.
- **Subtitles** with optional automatic search, and a filter for titles that have Arabic subtitles. External subtitle files (`.srt` / `.vtt`) chosen with **Add subtitles** in the player now show on screen during playback, including offline movies.
- **Compact player buttons:** the player controls are now smaller icon-only buttons (no text labels) — still large enough to tap on phone and tablet.
- **Chromecast from Windows** for live HLS and on-demand playback, with queue and status controls.
- **New-episode alerts** for series you follow.
- **Arabic and English interface** on Android; colour themes on Windows.
- **Built-in updates** from GitHub in both apps.
- **On-device credentials** with no telemetry, analytics, or ads.

### Install on Windows

1. Download `Kino-Windows-1.10.zip` and extract the **whole** folder somewhere permanent.
2. Run `kino.exe` from inside that folder. Keep `kino.exe` together with its `_internal` folder.
3. Windows SmartScreen may warn because the build is not code-signed: choose **More info → Run anyway**.
4. Enter your Xtream Codes server, username, and password — or paste an M3U playlist URL — then choose **Save & connect**.

No installer or administrator rights are needed. Windows credentials are encrypted with Windows DPAPI for your user account.

### Install on Android TV / Google TV / phone

1. Copy `Kino-TV-2.20.apk` to the device (USB drive, phone, or a downloader app).
2. Open the APK and allow **Install unknown apps** for the file manager or browser you use.
3. Install and open Kino.
4. On a phone, open **Settings → Screen layout** and choose **Phone layout** (the app starts in TV layout until you switch; the choice is remembered).
5. When Kino offers an update later, allow Kino itself under **Install unknown apps**, then tap **Download update** again.

Or install over ADB:

```bash
adb install -r Kino-TV-2.20.apk
```

The Android app downloads updates itself — no browser is needed on the device.

### Updates

Both apps check the latest GitHub release:

- **Windows:** checks quietly at startup and can also check from **Settings → Check for updates**.
- **Android TV:** checks at launch, then downloads and opens the installer in-app. After each update a one-time "What's new" card lists what changed.

### Your data and privacy

- Playlist credentials, favourites, history, and downloads stay on your device.
- No credentials are included in this repository or in any release file.
- The apps connect directly to your provider, your EPG, GitHub for updates, and — only if you enable it — the optional subtitle service. Kino Sync, if you turn it on, talks only to your other paired Kino devices on the same local Wi‑Fi (never to the internet) and sends only favourites, progress, recent channels, group settings and the three synced settings — never your provider credentials.
- There is no analytics, telemetry, or advertising.
- Your provider may allow only **one stream connection**. Stop playback on one device before starting on another.

### Requirements

- An active Xtream Codes account or an M3U playlist URL. EPG is optional.
- Windows 10 or 11, 64-bit.
- Android 9 or newer: Android TV / Google TV with a remote, or a phone / tablet using Phone layout.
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

**Phone layout**

| Home | Live TV | Movies |
|:---:|:---:|:---:|
| [![Phone home](screenshots/phone-home.png)](screenshots/phone-home.png) | [![Phone Live TV](screenshots/phone-live.png)](screenshots/phone-live.png) | [![Phone Movies](screenshots/phone-movies.png)](screenshots/phone-movies.png) |

| Screen layout setting | Landscape home | Landscape detail |
|:---:|:---:|:---:|
| [![Phone screen layout setting](screenshots/phone-settings-layout.png)](screenshots/phone-settings-layout.png) | [![Phone landscape home](screenshots/phone-home-landscape.png)](screenshots/phone-home-landscape.png) | [![Phone landscape detail](screenshots/phone-detail-landscape.png)](screenshots/phone-detail-landscape.png) |

[![Phone fullscreen player](screenshots/phone-player-landscape.png)](screenshots/phone-player-landscape.png)

*Phone layout: fullscreen player with immersive controls in landscape.*

[![Phone cast remote](screenshots/phone-cast.png)](screenshots/phone-cast.png)

*Phone layout: casting to the TV — the phone controls channels, volume and playback.*

**Groups & sorting**

| Manage groups (TV layout) | Manage groups (phone layout) |
|:---:|:---:|
| [![Manage groups on the TV layout](screenshots/tv-groups.png)](screenshots/tv-groups.png) | [![Manage groups in the phone layout](screenshots/phone-groups.png)](screenshots/phone-groups.png) |

*Reorder, pin, hide or rename the provider's groups; hide empty groups; pin your frequently used groups; sort the items inside each group.*

### Verify the download (optional)

```powershell
Get-FileHash .\Kino-Windows-1.10.zip -Algorithm SHA256
Get-FileHash .\Kino-TV-2.20.apk -Algorithm SHA256
```

Known SHA-256 values:

- `Kino-Windows-1.10.zip` — `127b55c7f2d21b2f59f79aacc0fdad6943ae1d75a83c7abec8aa5be0659ccc08`
- `Kino-TV-2.20.apk` — `680653e8f8e14b100e2d3b589308fe955c4f347c3f67e2486e8b9f5141245b17`

---

<div dir="rtl">

<h2 id="arabic">العربية</h2>

### ما الذي تحصل عليه

- **جديد في 2.19 — اضغط على الفيديو للإيقاف المؤقت (تخطيط الهاتف):** في مشغّل تخطيط الهاتف اضغط في أي مكان على الفيديو لإيقافه مؤقتًا واضغط مرة أخرى للمتابعة. وانقر نقرتين على النصف الأيسر أو الأيمن للرجوع أو التقدّم 10 ثوانٍ. ويظل السحب لأعلى أو لأسفل على الجانبين يغيّر السطوع والصوت.
- **إصلاح في 2.20 — شريط التقدّم لم يعد يهتز (تخطيط الهاتف):** الضغط على شريط التقدّم أو سحبه يُبقي المقبض والفقاعة والوقت ثابتين تحت إصبعك؛ فأصبحت تسميتا الوقت في خانة ثابتة العرض فلا يتحرك الشريط جانبيًا أثناء تغيّر وقت المعاينة.
- **جديد في 2.19 — معاينة وقت شريط التقدّم (تخطيط الهاتف):** اضغط مع السحب على شريط التقدّم في مشغّل تخطيط الهاتف فيظهر الوقت المستهدف في فقاعة صغيرة أعلى إصبعك وفي الوقت على يسار الشريط؛ وارفع إصبعك للانتقال إلى هناك. يعمل في المشغّل وأثناء البث إلى التلفزيون.
- **إصلاح في 2.18 — «هل ما زلت تشاهد؟»:** يوقف التشغيل مؤقتًا ويسألك الآن مباشرةً بعد عدد الحلقات الذي اخترته — **بعد 3** يسأل قبل الحلقة 4 و**بعد 5** يسأل قبل الحلقة 6، وتعرض الرسالة نفس العدد. اختيار **متابعة المشاهدة** يبدأ عدًّا جديدًا، و**إيقاف التشغيل** يغلق المشغّل. يعمل في تخطيط التلفزيون وتخطيط الهاتف.
- **جديد في 2.18 — ترتيب نتائج البحث أبجديًا:** في شاشة **البحث** (أندرويد تي في والهاتف) بدّل بين **الأفضل تطابقًا** و**أبجديًا** لنتائج الأفلام والمسلسلات؛ وتبقى القنوات المباشرة بترتيب الأفضلية. عند اختيار أبجديًا يختار كينو النتائج أبجديًا من كل المطابقات (حتى حد 80 نتيجة لكل قسم) بنفس الترتيب الذي يراعي العربية المستخدم في المجموعات، بما في ذلك نتائج البحث الذكي مع الأخطاء الإملائية. ويُحفظ اختيارك. (ويندوز لديه أصلًا ترتيب أبجدي في قائمة الترتيب أعلى شاشتي الأفلام والمسلسلات.)
- **كينو سينك (مزامنة محلية بدون سحابة):** أبقِ **المفضلة وتقدّم المشاهدة والقنوات الأخيرة وتخصيص المجموعات وبعض الإعدادات** متزامنة بين كمبيوتر ويندوز وهاتفك وجهازك اللوحي وتلفزيون أندرويد — مباشرة عبر شبكة الواي فاي الخاصة بك، بدون حساب وبدون سيرفر سحابي. فعّلها من **الإعدادات ← Kino Sync** على كل جهاز؛ يعرض جهاز رمزًا من 6 أرقام (صالح دقيقتين) والجهاز الآخر ينضم بهذا الرمز. ازوِج كل زوج أجهزة مرة واحدة (الكمبيوتر↔الهاتف، الكمبيوتر↔التلفزيون، الكمبيوتر↔الجهاز اللوحي، الهاتف↔التلفزيون…). كل شيء مشفّر من الطرف إلى الطرف بمفاتيح تُنشأ عند الازدواج، والحذف ينتقل أيضًا، والمزامنة محصورة بنفس المزوّد (السيرفر + اسم المستخدم) فلا تختلط مزوّدات مختلفة أبدًا. تُكتب نسخة احتياطية قبل أول تفعيل للمزامنة، ولا يتغيّر شيء إن لم تفعّلها، وتعرض **تشخيص المزامنة** الأجهزة والتغييرات المعلّقة وآخر مزامنة والمرسل والمستلم والأخطاء الأخيرة — ولا تعرض بيانات دخولك أبدًا. يجب أن يكون كينو مفتوحًا على الجهازين على نفس شبكة الواي فاي للمزامنة. *مزامنة كينو متوفرة في ويندوز 1.8 وأندرويد 2.14 وما بعده (وأحدث نسخة لأندرويد هي 2.20، وأحدث نسخة لويندوز هي 1.10).*
- **إصلاح في 2.16 / ويندوز 1.10 — استكمال المشاهدة عند قِدَم المكتبة:** الحلقات التي شاهدتها على جهاز آخر تظهر الآن في **استكمال المشاهدة** حتى لو لم يكن ذلك المسلسل موجودًا في قائمة الأفلام والمسلسلات المحلية على هذا الجهاز (مثل مكتبة قديمة على التلفزيون أو الكمبيوتر لم تُحدَّث منذ إضافة المسلسل). يجلب كينو تفاصيل المسلسل مباشرة برقمه، ويضيف الحلقة، ويطبّق التقدّم، ويعرض البوستر المجلوب؛ ولا يعيد المحاولة باستمرار للمسلسلات التي حذفها المزوّد.
- **مفتاح تحديث قائمة التشغيل:** من **الإعدادات ← تحديث قائمة التشغيل** فعّل التحديث التلقائي أو أوقفه (مفعّل افتراضيًا). عند التفعيل يحدّث كينو قائمة الأفلام والمسلسلات تلقائيًا — عند بدء التطبيق إذا كانت القائمة المحفوظة أقدم من 24 ساعة، ومرة كل يوم أثناء بقاء كينو مفتوحًا (وليس أثناء التشغيل)؛ وتُحمَّل قنوات البث المباشر على أندرويد من جديد في كل مرة يُفتح فيها التطبيق. وعند الإيقاف يُبقي كينو قائمتك المحفوظة ويفتح التطبيق فورًا؛ ويظل زر **تحديث المكتبة** يعمل في أي وقت.
- **مفاتيح تشغيل/إيقاف منزلقة في كل مكان:** كل إعداد يكون مجرد تشغيل أو إيقاف يستخدم الآن نفس المفتاح المنزلق. على أندرويد (التلفزيون والهاتف): دليل البرامج (EPG)، والوضع المحيط، وتساقط الثلج، ومطابقة معدل الإطارات التلقائية، وKino Sync وفئات المزامنة الخمس، وتشغيل الحلقة التالية تلقائيًا، وتخطّي شارة النهاية، وإخفاء المجموعات الفارغة، وتحديث قائمة التشغيل. وعلى ويندوز: بث Dolby/DTS، وفك ترميز الفيديو بكرت الشاشة، وتشغيل الحلقة التالية تلقائيًا، وتخطّي شارة النهاية، وتحميل الترجمة العربية تلقائيًا، وأيقونة شريط النظام، والبدء مع ويندوز، وKino Sync وفئات المزامنة، ومفتاح البث في نافذة الصوت، ومفتاح التمرير في نافذة البث إلى التلفزيون، وفلتر الترجمة العربية فقط في الشريط الجانبي. أما الخيارات التي لها أكثر من احتمالين (شارة الجودة، هل ما زلت تشاهد، العدّاد، وضع المزامنة، اللغة، التخطيط، الثيم) فتبقى بقوائمها أو أزرارها.
- **المفضلة كبطاقات مستطيلة مدمجة (أندرويد تي في والهاتف):** شاشة المفضلة تستخدم الآن نفس بطاقات **استكمال المشاهدة** الأفقية المدمجة — الصورة المصغّرة على اليسار والعنوان والنوع (قناة / فيلم / مسلسل) على اليمين — في عمودين على التلفزيون وصفوف بعرض الشاشة على الهاتف، فتظهر مفضلة أكثر بكثير على الشاشة. والضغط المطوّل على OK في التلفزيون (أو الضغط المطوّل على الهاتف) لا يزال يزيل العنصر المحدد فقط.
- **إصلاح في ويندوز 1.9 — استكمال المشاهدة على الكمبيوتر:** الحلقات التي شاهدتها على الهاتف أو الجهاز اللوحي أو التلفزيون تظهر الآن في **استكمال المشاهدة** على ويندوز حتى لو لم تفتح هذا المسلسل على الكمبيوتر من قبل. كانت نسخة 1.8 تترك تقدّم حلقات المسلسلات التي لم تُفتح على الكمبيوتر في «في انتظار محتوى مطابق»؛ ونسخة 1.9 تجلب قائمة حلقات المسلسل تلقائيًا وتضيف التقدّم إلى استكمال المشاهدة.
- **إصلاح في أندرويد 2.15 — استكمال المشاهدة على أندرويد:** الحلقات التي شاهدتها على الهاتف أو الجهاز اللوحي أو التلفزيون أو الكمبيوتر تظهر الآن في **استكمال المشاهدة** على أندرويد حتى لو لم تفتح ذلك المسلسل على ذلك الجهاز من قبل — يجلب كينو قائمة حلقات المسلسل في الخلفية ويطبّق التقدّم. كما تعرض بطاقات استكمال المشاهدة بوستر المسلسل أو غلاف الفيلم للعناصر المزامنة.
- **تقييم الأفلام والمسلسلات على البطاقات:** يظهر تقييم المزوّد الآن على الزاوية العلوية لبطاقة كل فيلم ومسلسل (مثل ★ 7.5)، مقرّبًا إلى رقم عشري واحد.
- **بث مباشر** مع مجموعات المزوّد، والبحث، والمفضلة، والقنوات الأخيرة، وتنقّل سريع بين القنوات — مع زرّي **السابق / التالي** في المشغّل (وأعلى/أسفل في ريموت التلفزيون، مع العودة من آخر قناة إلى أولها).
- **بث مباشر مستمر وسلس:** القنوات المباشرة تستخدم اتصالًا منفصلًا عن تحميل المكتبة والدليل، ويعيد كينو الاتصال تلقائيًا عند انقطاع البث — واضغط على رسالة الخطأ لإعادة المحاولة على القناة التي تشاهدها.
- **دليل البرامج** من ملف XMLTV الخاص بالمزوّد: البرنامج الحالي ونسبة تقدّمه على كل قناة مباشرة، مع NOW / التالي على ويندوز وأندرويد تي في. **مغلق افتراضيًا على أندرويد** — فعّله من **الإعدادات ← Program guide (EPG)** عندما تريد دليل البرامج.
- **بحث فوري** أثناء الكتابة عبر القنوات والأفلام والمسلسلات — تظهر النتائج تلقائيًا دون الحاجة إلى زر بحث.
- **البحث الذكي:** تظهر النتائج أثناء الكتابة، ولم تعد الأخطاء الإملائية الصغيرة تخفي عنوانًا — «harry poter» يجد Harry Potter و«game of trones» يجد Game of Thrones. ويفهم العربية والإنجليزية: تُطبَّع الحروف (ة/ه، ى/ي، والتشكيل والتطويل والأرقام العربية)، لذا «قصه حب» تجد قصة حب.
- **إدارة المجموعات والترتيب:** افتح **الإعدادات ← المجموعات والترتيب ← إدارة المجموعات** للبث المباشر أو الأفلام أو المسلسلات لتجعل مجموعات المزوّد كما تريد — **أعد ترتيبها** (اسحب المقبض على شاشة اللمس، أو ركّز على الصف واستخدم **تحريك لأعلى / تحريك لأسفل** من الريموت)، و**ثبّت** المجموعات في الأعلى، و**أخفِ** ما لا تشاهده، و**أعد تسميتها** محليًا. **ابحث في المجموعات** في القوائم الطويلة، وفعّل **إخفاء المجموعات الفارغة**، واستخدم **الأكثر استخدامًا** — يتذكّر كينو المجموعات التي تفتحها وزر **تثبيت الأكثر استخدامًا** يثبّت أعلاها بلمسة واحدة. وزر **إعادة ترتيب المزوّد الأصلي** يعيد القائمة الأصلية. تُحفظ تغييراتك على هذا الجهاز لكل مزوّد وقسم، وتبقى بعد تحديث قائمة التشغيل (تنضم مجموعات المزوّد الجديدة إلى نهاية ترتيبك)، ولا تعدّل قائمة تشغيل المزوّد أبدًا؛ وتُتتبَّع المجموعات بمعرّف التصنيف الثابت لدى المزوّد (وفي M3U: `group-title`).
- **الترتيب داخل المجموعات:** اختر **ترتيب المزوّد** أو **أبجديًا** أو **الأعلى تقييمًا** أو **الأحدث** أو **الأقدم** للأفلام والمسلسلات داخل كل مجموعة. والترتيب الذي يحتاج تقييمات أو تواريخ يظهر فقط عندما يوفّرها المزوّد فعلًا — ولا يخترع كينو تقييمات أو أنواعًا أو سنوات أو تواريخ.
- **مكتبة محدَّثة دائمًا:** مع تفعيل **تحديث قائمة التشغيل** (مفعّل افتراضيًا) يحدّث كينو فهرس البحث تلقائيًا مرة كل يوم — عند بدء التطبيق إذا كانت القائمة المحفوظة أقدم من 24 ساعة، وأثناء بقاء كينو مفتوحًا (وليس أثناء التشغيل) — فتظهر الأفلام والمسلسلات المضافة حديثًا في البحث دون تحديث يدوي. وإذا أوقفته من **الإعدادات ← تحديث قائمة التشغيل** يُبقي كينو قائمتك المحفوظة حتى تضغط **تحديث المكتبة**. ويستبدل التحديث تصنيفًا واحدًا من المزوّد في كل مرة، فتبقى المكتبة القديمة قابلة للبحث ويبقى التلفزيون سريعًا أثناء عمله، ويكمل التحديث المنقطع من حيث توقّف.
- **واجهة الهاتف** على أندرويد: اختر **الإعدادات ← Screen layout ← Phone layout** للحصول على واجهة لمس كاملة في الوضع الطولي أو الأفقي، مع شريط تبويبات سفلي، ومشغّل ملء الشاشة، والسحب لأعلى/لأسفل على الجانب الأيمن للصوت وعلى الجانب الأيسر للسطوع، والضغط المزدوج على نصف الشاشة الأيسر/الأيمن للتقديم أو التأخير 10 ثوانٍ. يبقى تخطيط التلفزيون هو الافتراضي. وتعمل نفس حركات اللمس (سحب الصوت/السطوع، والضغط المزدوج للتقديم/التأخير، والضغط لإظهار الأدوات) والأزرار القابلة للمس أيضًا في **تخطيط التلفزيون** على الشاشات التي تدعم اللمس.
- **اسحب شريط التقدم:** في مشغّل تخطيط التلفزيون اضغط مرة واحدة لإظهار أدوات التحكم ثم اسحب على شريط التقدم للانتقال إلى أي مكان في الفيلم أو المسلسل. والتشغيل بملء الشاشة يخفي أزرار النظام في الهاتف والجهاز اللوحي.
- **الأسماء الكاملة عند التركيز:** مجموعات المزوّد وأسماء القنوات المقطوعة تعرض الآن النص الكامل في بطاقة بجانب العنصر عند انتقال مؤشر الريموت إليه — دون الضغط على OK.
- **ما الجديد بعد كل تحديث:** يعرض كينو بطاقة مرة واحدة بعد كل تحديث بأهم ما تغيّر في الإصدار المثبّت، ثم لا تظهر مجددًا.
- **الثيمات:** اختر شكل الألوان من **الإعدادات ← الثيمات** — **كينو الكحلي والذهبي** (الافتراضي)، **OLED أسود**، **رمضان**، **أخضر كرة القدم**، أو **سينما ريترو**. لكل ثيم بطاقة معاينة، ويُطبَّق فورًا دون إعادة تشغيل، ويُحفظ اختيارك.
- **الوضع المحيط:** تتوهّج الخلفية بألوان البوستر المحدد وممتزجة مع الثيم الحالي. مفعّل افتراضيًا؛ أوقفه من **الإعدادات ← الوضع المحيط**.
- **تصميم التركيز للتلفزيون:** البطاقات المحددة تحصل على إطار متوهّج وترتفع قليلًا وتُلقي ظلًا، وللصفوف هامش صغير حتى لا يُقتطع التوهّج، والبوسترات الناقصة أو المعطوبة تعرض شعار كينو مع العنوان، والبوسترات قيد التحميل تعرض وميضًا ناعمًا. وفي واجهة الهاتف تُضيء حلقة التركيز لحظة عند اللمس.
- **شارة الجودة:** شارة صغيرة في المشغّل تعرض الدقة ومعدل الإطارات الحقيقيين (مثل `1080p · 50fps`) ونقطة لصحة التخزين المؤقت (أخضر، أصفر، أحمر). في وضع **تلقائي** تظهر مع أدوات التحكم وتختفي بعد نحو 4 ثوانٍ. **الإعدادات ← شارة الجودة:** تلقائي (الافتراضي)، دائمًا، إيقاف.
- **مطابقة معدل الإطارات تلقائيًا (أندرويد تي في):** يطابق التلفزيون معدل تحديث الشاشة مع الفيديو (50 إطارًا/ث → 50 هرتز، 24 إطارًا/ث → 24 هرتز) ويعيده عند إيقاف التشغيل. **الإعدادات ← مطابقة معدل الإطارات تلقائيًا**، مفعّلة افتراضيًا، وتُخفى على الأجهزة التي لا تدعم تغيير معدل التحديث. الهواتف تعرض الشارة فقط.
- **البث من الهاتف:** أرسل البث المباشر أو الأفلام أو المسلسلات من مشغّل الهاتف إلى التلفزيون / Chromecast — أو إلى أي شاشة DLNA مثل تلفزيونات Samsung وSony الذكية. أثناء البث يتحوّل الهاتف إلى ريموت — **القناة السابقة / التالية** للبث المباشر، والتشغيل/الإيقاف المؤقت و**±10 ثوانٍ** وشريط التقديم للأفلام والمسلسلات، و**خفض/رفع الصوت** (أو السحب لأعلى/لأسفل على الجانب الأيمن)، و**إيقاف البث** لمتابعة المشاهدة على الهاتف.
- **أفلام ومسلسلات** مع صفوف «أُضيف حديثًا»، وقوائم الحلقات، وزر من المشغّل للعودة إلى صفحة المسلسل.
- **أزرار الحلقات داخل المشغّل:** أصبح داخل الفيلم أو الحلقة أزرار **الحلقة التالية** و**البدء من البداية** و**الحلقات**، وتبدأ الحلقة التالية تلقائيًا عند انتهاء الحالية (ويندوز وأندرويد تي في).
- **العدّ التنازلي للحلقة التالية والتشغيل التلقائي:** في آخر ثواني الحلقة تظهر بطاقة «التالي» بالحلقة التالية مع عدّ تنازلي مباشر، وتبدأ الحلقة التالية تلقائيًا عند وصول العدّ إلى الصفر. **تشغيل الآن** يبدأها فورًا، و**مشاهدة النهاية** (أو رجوع) يُبقيك على الحلقة الحالية. العدّ يتبع الفيديو — الإيقاف المؤقت يجمّده، والانتقال خارج نافذة العدّ يخفي البطاقة والعودة إليها تُعيدها — وإذا لم يُبلّغ البث عن مدّته ينتظر التشغيل التلقائي النهاية الحقيقية حتى لا تُقطع الحلقة. **هل ما زلت تشاهد؟** يوقف التشغيل مؤقتًا ويسألك بعد 3 أو 5 حلقات متتالية. ومن **الإعدادات ← التشغيل:** التشغيل التلقائي للحلقة التالية، ومدة العد التنازلي (5 / 10 / 15 / 30 ث)، وتخطي اعتمادات النهاية، وهل ما زلت تشاهد.
- **تساقط الثلوج:** ثلوج خفيفة تتساقط فوق شاشات التلفزيون والهاتف. مفعّلة افتراضيًا؛ أوقفها من **الإعدادات ← تساقط الثلوج**.
- **الريموت: أعلى/أسفل للأزرار:** في ريموت التلفزيون، ينقل زرّا أعلى وأسفل داخل الفيلم أو الحلقة الآن إلى الأزرار الظاهرة على الشاشة بدلًا من فتح إعدادات التشغيل — «أعلى» إلى الصف العلوي (بدءًا من الحلقات) و«أسفل» إلى الصف السفلي (بدءًا من التشغيل/الإيقاف). والأسهم تتنقل بين الأزرار، وOK للاختيار، ورجوع للعودة إلى التحكم العادي. وتغيير قنوات البث المباشر كما هو.
- **سجل البحث:** تظهر عمليات البحث الأخيرة في شاشة البحث — اختر واحدة للبحث مجددًا، أو احذفها، أو امسح القائمة كلها.
- **شارة التحديث:** تظهر شارة صغيرة **يتوفر تحديث** بجانب أيقونة **خريطة القائمة** عند توفر إصدار أحدث من كينو.
- **كل المواسم ظاهرة:** إصلاح المواسم المفقودة في بعض صفحات المسلسلات — تظهر الآن كل المواسم التي يوفّرها المزوّد.
- **متابعة المشاهدة لكل قسم** على أندرويد تي في: قائمة للأفلام وقائمة للمسلسلات في الشريط الجانبي، والضغط المطوّل على زر OK يزيل العنصر المحدد فقط — بنفس الطريقة في المفضلة، التي تعرض الآن نفس بطاقات استكمال المشاهدة الأفقية المدمجة (عمودان على التلفزيون وصفوف بعرض الشاشة على الهاتف).
- **الاستئناف من صفحة المسلسل**: تعرض صفحة التفاصيل زر «استئناف Sx Ey» لآخر حلقة شاهدتها وتختار الموسم تلقائيًا.
- **تحميل** مع قائمة انتظار، وأولوية للتحميلات، ونسبة تقدّم حقيقية، وإيقاف/استكمال لكل عنصر، واستكمال تلقائي بعد إعادة تشغيل التطبيق، ووقت متبقٍّ محسوب من سرعة التحميل الفعلية. التحميل الفاشل يعيد المحاولة تلقائيًا حتى يكتمل، وزر **إعادة المحاولة** يعمل الآن. تظهر التحميلات الجارية في الإشعارات مع اسم الفيلم و**جارٍ التنزيل · N%**، ويصلك إشعار عند اكتمال التحميل. وتُشغَّل الأفلام والحلقات المحمّلة دون اتصال على الهاتف والتلفزيون.
- **مجلد التنزيلات ومعرض الصور (أندرويد):** تُحفظ التنزيلات المكتملة كملف فيديو عادي في **Movies/Kino** افتراضيًا وتظهر في معرض الصور — وتظل قابلة للتشغيل دون اتصال داخل كينو. غيّر المجلد من **الإعدادات ← مجلد التنزيلات** (التخزين الداخلي أو بطاقة SD)؛ وعند تغييره يعرض كينو نقل التنزيلات المكتملة إلى المجلد الجديد. حذف تنزيل من كينو يحذف الملف من الجهاز.
- **ترجمة** مع بحث تلقائي اختياري، وفلتر للعناوين التي تحتوي على ترجمة عربية. وملفات الترجمة الخارجية (`.srt` / `.vtt`) المختارة من **Add subtitles** في المشغّل تظهر الآن على الشاشة أثناء التشغيل، بما فيها الأفلام المحمّلة.
- **البث إلى Chromecast من تطبيق ويندوز** للبث المباشر والأفلام والمسلسلات، مع التحكم في قائمة التشغيل وحالة البث.
- **أزرار مشغّل مدمجة:** أدوات التحكم في المشغّل أصبحت أيقونات أصغر بدون نصوص — وما زالت كبيرة بما يكفي للضغط على الهاتف والجهاز اللوحي.
- **تنبيهات الحلقات الجديدة** للمسلسلات التي تتابعها.
- **واجهة عربية وإنجليزية** على أندرويد، وثيمات ألوان على ويندوز.
- **تحديثات مدمجة** من GitHub في التطبيقين.
- **بيانات الاعتماد على جهازك فقط**، بدون إعلانات أو تتبّع.

### التثبيت على ويندوز

1. نزّل `Kino-Windows-1.10.zip` وفك ضغط **المجلد كاملًا** في مكان ثابت.
2. شغّل `kino.exe` من داخل المجلد. لا تنقل `kino.exe` بعيدًا عن مجلد `_internal`.
3. قد يعرض Windows SmartScreen تحذيرًا لأن الملف غير موقّع رقميًا: اختر **More info** ثم **Run anyway**.
4. أدخل بيانات Xtream Codes (السيرفر، اسم المستخدم، كلمة المرور) أو رابط قائمة M3U، ثم اختر **Save & connect**.

لا يحتاج التطبيق إلى تثبيت أو صلاحيات مدير. بيانات الدخول مشفّرة على ويندوز بحساب المستخدم عبر DPAPI.

### التثبيت على أندرويد تي في / جوجل تي في / الهاتف

1. انسخ `Kino-TV-2.20.apk` إلى الجهاز (فلاشة USB أو هاتف أو تطبيق تنزيل).
2. افتح ملف APK واسمح بـ **تثبيت تطبيقات غير معروفة** لمدير الملفات أو المتصفح الذي تستخدمه.
3. ثبّت التطبيق وافتحه.
4. على الهاتف افتح **الإعدادات ← Screen layout** واختر **Phone layout** (يبدأ التطبيق بتخطيط التلفزيون حتى تغيّره، ويُحفظ اختيارك).
5. عند ظهور تحديث لاحقًا، اسمح لكينو نفسه ضمن **تثبيت تطبيقات غير معروفة**، ثم اضغط **Download update** مرة أخرى.

أو ثبّته عبر ADB:

```bash
adb install -r Kino-TV-2.20.apk
```

تطبيق أندرويد ينزّل تحديثاته بنفسه، ولا يحتاج إلى متصفح على الجهاز.

### التحديثات

يتحقق التطبيقان من أحدث إصدار على GitHub:

- **ويندوز:** يتحقق بصمت عند التشغيل، ويمكنك التحقق يدويًا من **Settings ← Check for updates**.
- **أندرويد تي في:** يتحقق عند التشغيل، ثم ينزّل التحديث ويفتح المثبّت داخل التطبيق. وبعد كل تحديث تظهر بطاقة «ما الجديد» مرة واحدة بما تغيّر في الإصدار.

### بياناتك وخصوصيتك

- بيانات القائمة والمفضلة وسجل المشاهدة والتحميلات تبقى على جهازك.
- لا توجد بيانات دخول داخل هذا المستودع أو داخل أي ملف إصدار.
- يتصل التطبيق مباشرة بمزوّدك، وبملف EPG، وبGitHub للتحديثات، وبخدمة الترجمة الاختيارية فقط إذا فعّلتها. ومزامنة Kino Sync إن فعّلتها تتواصل فقط مع أجهزة كينو الأخرى المزدوجة على نفس شبكة الواي فاي المحلية (لا تتصل بالإنترنت أبدًا) وترسل فقط المفضلة وتقدّم المشاهدة والقنوات الأخيرة وإعدادات المجموعات والإعدادات الثلاثة المتزامنة — ولا ترسل بيانات دخول مزوّدك أبدًا.
- لا يوجد تحليل استخدام أو تتبّع أو إعلانات.
- قد يسمح مزوّدك بـ **اتصال بث واحد فقط**. أوقف التشغيل على جهاز قبل البدء على جهاز آخر.

### المتطلبات

- حساب Xtream Codes نشط أو رابط قائمة M3U. ملف EPG اختياري.
- ويندوز 10 أو 11 بنسخة 64-bit.
- أندرويد 9 أو أحدث: أندرويد تي في / جوجل تي في مع ريموت، أو هاتف / جهاز لوحي باستخدام Phone layout.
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

**واجهة الهاتف**

| الرئيسية | البث المباشر | الأفلام |
|:---:|:---:|:---:|
| [![الرئيسية على الهاتف](screenshots/phone-home.png)](screenshots/phone-home.png) | [![البث المباشر على الهاتف](screenshots/phone-live.png)](screenshots/phone-live.png) | [![الأفلام على الهاتف](screenshots/phone-movies.png)](screenshots/phone-movies.png) |

| إعداد Screen layout | الرئيسية بالوضع الأفقي | التفاصيل بالوضع الأفقي |
|:---:|:---:|:---:|
| [![إعداد Screen layout](screenshots/phone-settings-layout.png)](screenshots/phone-settings-layout.png) | [![الرئيسية بالوضع الأفقي](screenshots/phone-home-landscape.png)](screenshots/phone-home-landscape.png) | [![التفاصيل بالوضع الأفقي](screenshots/phone-detail-landscape.png)](screenshots/phone-detail-landscape.png) |

[![مشغّل الهاتف بملء الشاشة](screenshots/phone-player-landscape.png)](screenshots/phone-player-landscape.png)

*واجهة الهاتف: مشغّل بملء الشاشة مع أدوات تحكم مدمجة في الوضع الأفقي.*

[![ريموت البث على الهاتف](screenshots/phone-cast.png)](screenshots/phone-cast.png)

*واجهة الهاتف: البث إلى التلفزيون — الهاتف يتحكّم في القنوات والصوت والتشغيل.*

**المجموعات والترتيب**

| إدارة المجموعات (تخطيط التلفزيون) | إدارة المجموعات (واجهة الهاتف) |
|:---:|:---:|
| [![إدارة المجموعات في تخطيط التلفزيون](screenshots/tv-groups.png)](screenshots/tv-groups.png) | [![إدارة المجموعات في واجهة الهاتف](screenshots/phone-groups.png)](screenshots/phone-groups.png) |

*أعد ترتيب مجموعات المزوّد أو ثبّتها أو أخفِها أو أعد تسميتها؛ أخفِ المجموعات الفارغة؛ ثبّت الأكثر استخدامًا؛ ورتّب العناصر داخل كل مجموعة.*

### التحقق من الملفات (اختياري)

```powershell
Get-FileHash .\Kino-Windows-1.10.zip -Algorithm SHA256
Get-FileHash .\Kino-TV-2.20.apk -Algorithm SHA256
```

قيم SHA-256 المعروفة:

- `Kino-Windows-1.10.zip` — `127b55c7f2d21b2f59f79aacc0fdad6943ae1d75a83c7abec8aa5be0659ccc08`
- `Kino-TV-2.20.apk` — `680653e8f8e14b100e2d3b589308fe955c4f347c3f67e2486e8b9f5141245b17`

</div>

---

Version 2.20 · [Release notes](https://github.com/adhamelzamel1-hash/Kino/releases/tag/v2.20) · [All releases](https://github.com/adhamelzamel1-hash/Kino/releases)
