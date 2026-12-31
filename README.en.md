# Suchsel

[Deutsch](README.md) · **English**

### Word search puzzles for phone, tablet and computer, even offline and ready to print

[![PHP 7.4+](https://img.shields.io/badge/PHP-7.4%2B-777BB4?logo=php&logoColor=white)](#requirements)
[![License: AGPLv3](https://img.shields.io/badge/License-AGPLv3-blue)](#license)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20me-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/burnersen)

Word search puzzles as a self-hosted app. Mark words with your finger or the mouse, zoom in, type your own words and print A4 PDFs. With more than 26,000 words in six languages. The server runs PHP, the browser plain JavaScript and CSS. No frameworks, no dependencies, no build step, no MySQL.

## 🎮 [Play now: suchsel.burnersen.de](https://suchsel.burnersen.de)

**Free for everyone, no sign-up and no ads.** Just try it in your browser and, if you like it, install it as an app on your phone, tablet or computer with one click. No web hosting of your own needed.

If you prefer to run Suchsel on your own server, feel free: **[⬇️ Download the latest release](../../releases/latest)**, see [Installation](#installation).

**[☕ Buy me a coffee](https://ko-fi.com/burnersen)**

<p align="center">
  <a href="promo/suchsel-promo.mp4"><img src="promo/suchsel-promo.gif" alt="Suchsel in one minute: pick a topic, swipe words, confetti, print as PDF, your own words, dark theme, zoom and installing as an app" width="270"></a><br>
  <sub>🎬 Suchsel in one minute (German captions) · <a href="promo/suchsel-promo.mp4">Video as MP4, for sharing</a></sub>
</p>

The app is loaded from the server once and then runs entirely on the device, even without internet. Anyone opening the website in a browser may try a few puzzles (10 by default). After that they keep playing for free and without limits in the installed app. A banner at the top invites them to do so on every visit.

Upload `suchsel-install.php`, open it in the browser, click "Install now". That is the whole installation. New versions are installed automatically afterwards.

<p align="center">
  <img src="docs/en/game.png" alt="A puzzle on the topic Summer: the words at the top, found ones coloured and crossed out, below the grid with crossing coloured markers" width="320">
</p>

> 💜 Do you like Suchsel? A ⭐ on GitHub is the easiest way to tell me.

## Requirements

- PHP 7.4 or newer (8.x recommended).
- The `pdo_sqlite` extension for the limit after a few games in the browser. Without it Suchsel still works, just without the limit.
- For automatic updates: `curl` or `allow_url_fopen`, and outgoing connections must be allowed.
- **HTTPS.** Without HTTPS the app cannot be installed and does not work offline.
- A web server with PHP. **Apache** and LiteSpeed lock the internal folders by themselves via `.htaccess`. **nginx** needs two lines in the configuration, see [Privacy and security](MANUAL.md#privacy-and-security).

## Installation

1. Download `suchsel-install.php` from the [latest release](../../releases/latest) and copy it into a directory on the web server, e.g. `/suchsel/`.
2. PHP must be allowed to write to this directory (it creates `index.php`, the folder `app/` and later `data/` there).
3. Open `suchsel-install.php` in the browser and click "Install now". The file unpacks the program, deletes itself and redirects to Suchsel. If the installer reports that it could not delete itself, please delete it by hand.
4. **Check that the internal folders are locked:** open `https://your-address/suchsel/data/config.php` and `https://your-address/suchsel/app/lib/core.php`. Both must show "403 Forbidden" or "404 Not Found".

Done. There are no accounts and no setup.

**Prefer doing it by hand?** The release also contains `suchsel-<version>.zip`. Unpack it and upload the contents of the folder `suchsel/`, i.e. `index.php`, `LICENSE` **and** the folder `app/`.

## Updates

**Automatically:** at most every 15 minutes Suchsel checks the latest release on GitHub, only after a page has been delivered, so nobody has to wait. If there is a new version, the installer is downloaded, verified by checksum and installed. The running version is saved to `data/update-prev.txt` first. Only program files are replaced, `data/` is never touched. Devices pick up the new version the next time they open the app and show a hint to reload.

PHP must be allowed to overwrite the program files and to make outgoing connections. Turn it off with `'auto_update' => false` in `data/config.php`.

**By hand:** upload the new `suchsel-install.php` and open it.

## 📖 More

**[Full guide](MANUAL.md):** all pictures, how to play, all features, server settings, privacy and security on nginx, structure, extending the vocabulary and good to know.

## ☕ Support and disclaimer

If you enjoy Suchsel, you can [buy me a coffee on Ko-fi](https://ko-fi.com/burnersen). ☕

Suchsel is free hobby software provided as is, without any warranty, at your own risk. As far as the law allows, the author is not liable for damages or data loss. See sections 15 and 16 of the [license](LICENSE).

## License

GNU Affero General Public License v3.0, see [LICENSE](LICENSE).
