# OMNIVERSE — Personal New Tab Dashboard

A customisable Chrome New Tab experience for your everyday browser workflow. OMNIVERSE brings quick links, tasks, local time, weather, voice controls and market information into one responsive dashboard.

Built with **HTML, CSS and vanilla JavaScript** using **Chrome Extensions Manifest V3**. No build step or JavaScript framework is required.

## Preview

![OMNIVERSE dashboard overview](screenshots/dashboard-overview.png)

![OMNIVERSE dashboard widgets](screenshots/dashboard-widgets.png)

![OMNIVERSE Chrome extension](screenshots/chrome-installation.png)

## Features

- **Personalised wallpapers** — choose a JPG, PNG or WebP image; OMNIVERSE resizes and compresses it before saving locally in Chrome extension storage. Restore the default cosmic gradient at any time.
- **Quick access** — add, edit and remove website shortcuts.
- **Focus tasks** — add, complete and delete tasks; import a plain-text list or JSON array.
- **Search** — search the web with Google.
- **Clock and date** — uses your device's local time.
- **Weather** — current conditions from Open-Meteo; the default city is Delhi and can be changed in Settings.
- **Gold information** — displays the published MMTC-PAMP 24K rate and available daily history. The 22K figure is a purity-based reference calculated from the 24K value, not an official 22K quote.
- **Voice greeting and commands** — browser speech synthesis and Web Speech recognition where supported.
- **Themes and responsive layout** — switch accent themes and use the dashboard in smaller browser windows.

## Installation

1. Download this repository as a ZIP and extract it, or clone it.
2. Open `chrome://extensions` in Google Chrome.
3. Enable **Developer mode**.
4. Select **Load unpacked**.
5. Choose the extracted project folder containing `manifest.json`.
6. Open a new tab.

After changing source files, return to `chrome://extensions` and press the extension's **Reload** button.

## Customise your wallpaper

1. Select **SET WALLPAPER**.
2. Choose a JPG, PNG or WebP image (up to 15 MB before processing).
3. The image is scaled down and compressed before being saved in Chrome's local extension storage.
4. To restore the default, open **Settings** and choose **USE DEFAULT BACKGROUND**.

Your selected wallpaper stays in your current Chrome profile. It is not uploaded to an OMNIVERSE server.

## Permissions and privacy

The extension requests the Chrome `storage` permission for shortcuts, tasks, theme, city, voice preferences, optional GoldAPI token, cached gold history and the selected background.

Network requests are used for:
- Open-Meteo geocoding and weather data.
- Google favicon images and Google Search.
- Jina Reader to retrieve the public MMTC-PAMP rate page.
- GoldAPI only if a user supplies a GoldAPI token in Settings.

OMNIVERSE does not request browsing history, tabs, bookmarks or geolocation permissions. It does not include analytics or telemetry. Browser speech recognition may process audio through an online speech service depending on Chrome and device settings.

## Limitations

- This is an unpacked developer build, not a Chrome Web Store release.
- Speech recognition, speech playback and battery information depend on browser/device support.
- Weather and gold data require an internet connection and depend on third-party providers.
- Tasks and preferences are stored in the current Chrome profile; they are not synced with an external task manager.
- The 22K gold figure is an estimate derived from the displayed 24K rate. Published rates may exclude GST.

## Project structure

```text
OMNIVERSE/
├── icon.svg
├── screenshots/
│   ├── dashboard-overview.png
│   ├── dashboard-widgets.png
│   └── chrome-installation.png
├── app.js
├── manifest.json
├── newtab.html
├── README.md
└── style.css
```

## Technology

HTML5 · CSS3 · JavaScript · Chrome Extensions Manifest V3 · Chrome Storage API · Open-Meteo API · Web Speech API

## License and assets

Source code is provided under the MIT License (see [LICENSE](LICENSE)). This public repository does not bundle Marvel, Disney, Sony or other third-party franchise artwork. Add only wallpapers you own or are authorised to use.
