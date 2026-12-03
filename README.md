# Ambitype website

The website of Ambitype, a keyboard layout switcher that fixes words typed in the wrong layout as you type.

**Site:** https://nauroman.github.io/ambitype-site/

Ambitype for Mac is a free download from this repository's
[Releases](https://github.com/nauroman/ambitype-site/releases): a signed and notarized installer. The Windows
version will come from the Microsoft Store. This repository holds the website (`docs/`, served by GitHub Pages),
the Mac releases and the questions: [ask one in Issues](https://github.com/nauroman/ambitype-site/issues).

- `docs/index.html`: the page, with no build step and no external requests.
- `docs/privacy.html`: the privacy policy.
- `docs/appcast.xml`: the newest Mac version, which the installed apps read once a day to update themselves
  (Sparkle). The app's `build-installer.sh` writes it; publish it only after the release it points at.
- `docs/words.js`: frequent words for the live demo on the page, from
  [FrequencyWords](https://github.com/hermitdave/FrequencyWords) (Hermit Dave, OpenSubtitles 2018), CC BY-SA 4.0.

The page links to `releases/latest/download/Ambitype.pkg`, so every release attaches its installer under that
name and the links never change. The app's source is private; its `mac/scripts/build-installer.sh` builds the
installer and says how to publish it.

When the Microsoft Store goes live, replace its "Coming soon" badges in `docs/index.html` (the comment at the top
of the file says where).
