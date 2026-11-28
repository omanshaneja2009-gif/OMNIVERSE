# OMNIVERSE — Personal New Tab Dashboard

OMNIVERSE replaces Chrome's New Tab page with a customisable dashboard for shortcuts, tasks, local time, weather, voice commands and market information. It is a plain HTML/CSS/JavaScript Chrome Extension using Manifest V3; there is no build step or third-party JavaScript framework.

## Features

- **Custom backgrounds:** choose a JPG, PNG or WebP image from your device. The image is resized to a maximum 1920 × 1200 and compressed before being saved in Chrome's local extension storage. Use Settings to return to the default cosmic gradient. No bundled franchise artwork is included.
- **Search:** submit a query to Google Search.
- **Quick links:** add, edit and remove website shortcuts. Links open in a new tab. Site favicons are requested from Google's favicon service; a saved symbol is used as a fallback.
- **Tasks:** add, complete and delete tasks. Import a plain-text list or a JSON array from the Import dialog. Tasks are stored in the current Chrome profile.
- **Clock and date:** displays local device time and date.
- **Weather:** retrieves current conditions from Open-Meteo. The default city is Delhi and can be changed in Settings or from the location control.
- **Gold information:** retrieves the published MMTC-PAMP 24K rate page through Jina Reader and displays available daily history. The displayed 22K value is a purity-based reference calculated from the 24K value, not an official 22K quote. Published rates may exclude GST. This panel depends on the source page and intermediary remaining available.
- **Voice greeting and commands:** uses browser speech synthesis and Web Speech recognition when supported. Commands include opening a saved shortcut and searching for a spoken query. Microphone access and an internet connection may be required.
- **Themes:** cycle cyan, warm and mint accent themes.
- **Responsive layout:** adapts to smaller browser windows and mobile-sized layouts.

## Install in Chrome

1. Download or clone this repository and extract it if necessary.
2. Open `chrome://extensions` in Chrome.
3. Enable **Developer mode**.
4. Select **Load unpacked**.
5. Choose the project folder containing `manifest.json`.
6. Open a new tab to use OMNIVERSE.

To apply code changes, return to `chrome://extensions` and select the extension's reload icon.

## Customise your background

1. Select **SET WALLPAPER** in the top bar.
2. Choose a JPG, PNG or WebP image (up to 15 MB before processing).
3. OMNIVERSE scales the image down and compresses it to reduce local storage use.
4. To restore the built-in cosmic gradient, open **Settings** and select **USE DEFAULT BACKGROUND**.

The chosen image is saved locally in Chrome extension storage for the current browser profile. It is not uploaded to an OMNIVERSE server.

## Permissions and data handling

The extension requests Chrome's `storage` permission to save shortcuts, tasks, theme, city, voice preferences, the optional GoldAPI token, cached gold history and the selected background in local extension storage.

Network requests are used for:

- Open-Meteo geocoding and weather data (the selected city and weather coordinates are sent to Open-Meteo).
- Google favicon images for saved shortcut domains.
- Google Search when a search is submitted.
- Jina Reader to retrieve the public MMTC-PAMP rate page. The intermediary receives the public page URL, not the extension's task list or saved shortcuts.
- GoldAPI only if the user enters a GoldAPI token in Settings.

The extension does not request browsing history, tabs, bookmarks or geolocation permissions. It does not include analytics or telemetry. Speech recognition is provided by the browser and may process audio through an online speech service depending on Chrome and device settings. Users can disable the voice greeting in Settings.

## Limitations

- This is an unpacked developer build, not a Chrome Web Store release.
- Chrome may block automatic speech playback; use the replay button after interacting with the page.
- Speech recognition and battery information depend on browser and device support.
- Weather and gold data require an internet connection and may be unavailable if their providers change or limit access.
- Tasks and preferences are local to the current Chrome profile and are not synchronised with ChatGPT or another task manager.
- A custom background is stored in Chrome local extension storage. Very large or unusually detailed images may use more storage than expected; the upload flow compresses the selected image to reduce this.

## Project structure

```text
omniverse-extension/
├── assets/
│   └── icon.svg
├── app.js
├── manifest.json
├── newtab.html
├── README.md
└── style.css
```

## Technology

- HTML5
- CSS3
- JavaScript
- Chrome Extensions Manifest V3
- Chrome Storage API
- Open-Meteo API
- Web Speech API (browser support varies)

## License and third-party assets

The source code in this repository is provided under the MIT License (see `LICENSE`). OMNIVERSE does not bundle Marvel, Disney, Sony or other third-party franchise artwork. Add only backgrounds that you own or are authorised to use.
