# Harvey Deck Studio (HDS)

[Français](README.md) · **English**

**A dashboard of keys for your PC, in the style of a Stream Deck.** You build it on the PC, and you use it on your phone or tablet.

<p align="center"><a href="docs/en/HDS-infographic.pdf"><img src="docs/en/HDS-preview.jpg" alt="Harvey Deck Studio: the same deck on the PC and on the phone" width="600"></a></p>

<details>
<summary><b>See the full infographic</b></summary>

<p align="center"><img src="docs/en/HDS-infographic.jpg" alt="HDS infographic: drag and drop, Honu, sensors, weather, news, overlay, extra screens, plugins and three-step installation" width="800"></p>

</details>

[Download the infographic as a PDF](docs/en/HDS-infographic.pdf)

<p align="center"><img src="docs/en/studio.webp" alt="The Studio: widget library on the left, the dashboard in the middle, the settings of the key on the right" width="800"></p>

<p align="center"><img src="docs/en/meteo.webp" alt="Weather widget with a seven-day forecast" width="32%"> <img src="docs/en/capteurs.webp" alt="Sensor widgets: processor, memory, graphics card, FPS and ping" width="32%"> <img src="docs/en/notifications.webp" alt="Notifications widget in several sizes" width="32%"></p>

## What HDS does
- **A Studio on the PC** to build your pages: drag a widget to the grid, then set it up. Profiles, pages, custom backgrounds, fonts and images. Four ready-made pages: Audio, Streaming, Music and Meeting.
- **The same board on your mobile**, identical: just scan a QR code, with nothing to install, on the same Wi-Fi network. An Android phone can also be plugged in over USB.
- **Ready-to-use widgets**:
  - **Monitoring**: processor, graphics card, memory, temperatures, frames per second, alerts and notifications;
  - **Network**: throughput, ping and Speedtest;
  - **Animated clocks and weather**;
  - **Audio and media**;
  - **OBS**: scenes, live, recording and mic;
  - **Discord, Twitch, YouTube and Steam**;
  - **News** from a site;
  - **Application launch and shortcuts.**
- **A Windows application** that runs near the clock, can start with Windows and backs up your profiles automatically. An “HDS status” card shows what works, what does not, and what to do.
- **In French or in English**: Settings → Language. The installer follows the language of Windows.

## Install on the PC
1. Open the **Releases** tab and choose the latest version.
2. Download `HarveyDeckStudio-Setup-<version>.exe`, then run it. No administrator rights are requested.
3. **To update**, install it over the previous version, without uninstalling. Your profiles and settings are kept.

**On a new PC, HDS starts in French.** Click “English” in the welcome window. Later: Paramètres → Langue → English.

Windows 10 or 11 (64-bit). Windows may show a warning, because HDS is not signed: **More info**, then **Run anyway**.

## Install on a phone or tablet
In the Studio: Settings → Paired devices → “Install HDS on a device”. The device must be on the same Wi-Fi as the PC.
- **iPad, iPhone**: scan the QR code. In Safari, tap Share → **Add to Home Screen** → Add.
- **Android, with the app** (Android 7 and later): scan the QR code and follow the page. The APK is also attached to each release. Its number may be older than that of HDS: it only changes when the app changes.
- **Android, with nothing to install**: open the address in Chrome.

## What a release contains
- `HarveyDeckStudio-Setup-<version>.exe`: the Windows installer;
- `HarveyDeckStudio-Android-<version>.apk`: the Android app, also shipped with HDS;
- the `.sha256` files: their checksums, to check the downloads.

## Privacy
HDS works on your local network. It only contacts the Internet for:
- **the weather** (Open-Meteo);
- **the place name**, only when you click “Locate me” (OpenStreetMap);
- **Speedtest** (Speedtest.net, or Cloudflare as a fallback) **and ping**, only if you use these widgets;
- **the adb tool** (Google), only when you click its download button;
- **the site of a news feed**, only if you use this widget. It sees your PC’s Internet address, just like when you open its page;
- **Discord and Twitch**, only if you connect their plugin;
- **updates** (one request to GitHub), only when you click “Check for updates” or if the automatic check is on.

## Suggestions and problems
An idea for an improvement, a missing feature, a problem? Post it in the [**Issues**](https://github.com/HarveyFrenchy/HDS/issues) tab (“New issue” button), in French or English. A free GitHub account is enough. I read everything, but I cannot promise to do it all. Messages are public: do not include any password, token or personal data.

## Terms of use
© 2026 HarveyFrenchy. HDS is free for personal use, including during your streams. Please do not resell it or redistribute a modified version without my permission. Third-party components keep their own licenses.

HDS is a personal project, provided “as is”, without warranty. You use it at your own risk. To the extent permitted by law, the author is not liable for any damage or data loss related to its use.

HDS is an independent project. It is not affiliated with or endorsed by Elgato, Corsair, Discord, Twitch, YouTube, Steam, OBS or the other brands mentioned. These trademarks belong to their owners.

## Licenses and credits
- Weather data by [Open-Meteo.com](https://open-meteo.com/) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
- Place names: [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright) (ODbL).
- Icons: [Lucide](https://lucide.dev), ISC license.
- Flags on the infographics: [flag-icons](https://github.com/lipis/flag-icons), MIT license ([text](docs/LICENCE_flag-icons.txt)).
- The other licenses are shipped with the application.
