# Ambitype website

The website of Ambitype, a keyboard layout switcher that fixes words typed in the wrong layout as you type.

**Site:** https://nauroman.github.io/ambitype-site/

Ambitype for Mac is a free download from this repository's
[Releases](https://github.com/nauroman/ambitype-site/releases): a signed and notarized installer. The Windows
version is in the [Microsoft Store](https://apps.microsoft.com/detail/9MTKJSZ9W3QK). This repository holds the website (`docs/`, served by GitHub Pages),
the Mac releases and the questions: [ask one in Issues](https://github.com/nauroman/ambitype-site/issues).

- `docs/index.html`: the page, with no build step and no requests to other sites.
- `docs/privacy.html`: the privacy policy.
- `docs/appcast.xml`: the newest Mac version, which the installed apps read once a day to update themselves
  (Sparkle). The app's `build-installer.sh` writes it; publish it only after the release it points at.
- `docs/words/<language>.js`: frequent words for the live demo on the page, one file per language, loaded when the
  demo needs it, from [FrequencyWords](https://github.com/hermitdave/FrequencyWords) (Hermit Dave, OpenSubtitles 2018),
  CC BY-SA 4.0. The demo shows the visitor's own language (the first one the browser lists that Ambitype has, other
  than English) next to English; otherwise each round takes the next language. `?lang=de` picks one, `?lang=en`
  shows them all in turn.

The page links to `releases/latest/download/Ambitype.pkg`, so every release attaches its installer under that
name and the links never change. The app's source is private; its `mac/scripts/build-installer.sh` builds the
installer and says how to publish it.
