# 🐻 Russian ABC

A simple, audio-focused web app to help young children (around age 6) who already know the English alphabet learn the 33 letters of the Russian Cyrillic alphabet.

Designed for iPads and touchscreen tablets, everything lives in a single [`index.html`](index.html) file — no installation, build tools, or internet connection required once downloaded.

## What's Inside

- **📖 Learn:** Large, colorful letter cards with English sound hints (e.g., *Like "A" in apple*) and an example Russian word. Tap the card or button to hear it spoken, and swipe left/right or tap the arrows to move through the alphabet.
- **🎮 Quiz:** Listen to a spoken letter and tap the matching card to earn stars.
- **🔤 All:** A full grid of all 33 letters to browse and jump straight to any card.

---

## Requirements

1. **A modern web browser** with built-in speech support (Web Speech API), such as Safari, Chrome, Edge, or Firefox.
2. **A Russian (Cyrillic) text-to-speech voice installed on the device** *(recommended)*:
   - The app uses your device's built-in voices to pronounce each Cyrillic letter and example word in Russian.
   - If no Russian voice is installed, the app automatically falls back to reading English phonetic hints so it still works—but installing a Russian voice gives accurate pronunciation.
3. **Sound turned on** (on iPad/iPhone, make sure Silent Mode is off and media volume is up).

---

## Installing a Russian Voice Pack

### iPad / iPhone (iPadOS / iOS)
1. Open **Settings** → **Accessibility** → **Spoken Content** → **Voices**.
2. Tap **Russian**.
3. Download a voice (for example, **Milena** or **Yuri**).
4. Refresh the page in Safari.

### Mac (macOS)
1. Open **System Settings** → **Accessibility** → **Spoken Content**.
2. Next to **System Voice**, open the dropdown and select **Manage Voices…**
3. Scroll to **Russian** and click the download button next to a voice (e.g., **Milena** or **Yuri**).
4. Reload the page (restart Chrome if using Chrome).

### Windows 10 / 11
1. Open **Settings** → **Time & language** → **Speech** (or **Language & region**).
2. Under **Manage voices**, click **Add voices** and search for **Russian**.
3. Install the Russian voice pack, then restart your browser.

---

## Running Locally

No server or dependencies are needed:

1. Download or clone this repository.
2. Double-click `index.html` to open it in your browser.

**On an iPad:**
- Copy `index.html` to the iPad (e.g., via AirDrop or iCloud Drive) and open it from the **Files** app in Safari, **or**
- Enable GitHub Pages on this repository and bookmark the URL to the iPad Home Screen for a full-screen app experience.
