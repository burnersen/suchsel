# Suchsel

**Deutsch** · [English](README.en.md)

### Wortsuchrätsel für Handy, Tablet und Rechner, auch ohne Internet und zum Ausdrucken

[![PHP 7.4+](https://img.shields.io/badge/PHP-7.4%2B-777BB4?logo=php&logoColor=white)](#voraussetzungen)
[![Lizenz: AGPLv3](https://img.shields.io/badge/Lizenz-AGPLv3-blue)](#lizenz)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Unterst%C3%BCtze%20mich-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/burnersen)

Wortsuchrätsel als App zum Selbsthosten. Wörter mit dem Finger oder der Maus markieren, groß zoomen, eigene Wörter eintippen und als A4-PDF ausdrucken. Mit über 26.000 Wörtern in sechs Sprachen. Auf dem Server läuft PHP, im Browser schlichtes JavaScript und CSS. Keine Frameworks, keine Abhängigkeiten, kein Build-Schritt, kein MySQL.

## 🎮 [Jetzt spielen: suchsel.burnersen.de](https://suchsel.burnersen.de)

**Kostenlos für alle, ohne Anmeldung und ohne Werbung.** Einfach im Browser ausprobieren und bei Gefallen mit einem Klick als App auf Handy, Tablet oder Rechner installieren. Ganz ohne eigenen Webspace.

Wer Suchsel lieber auf dem eigenen Server betreiben möchte, kann das gern tun: **[⬇️ Neuestes Release herunterladen](../../releases/latest)**, siehe [Installation](#installation).

**[☕ Spendier mir einen Kaffee](https://ko-fi.com/burnersen)**

<p align="center">
  <a href="promo/suchsel-promo.mp4"><img src="promo/suchsel-promo.gif" alt="Suchsel in einer Minute: Thema wählen, Wörter wischen, Konfetti, Ausdrucken als PDF, eigene Wörter, dunkles Design, Zoom und Installieren als App" width="270"></a><br>
  <sub>🎬 Suchsel in einer Minute · <a href="promo/suchsel-promo.mp4">Video als MP4 zum Teilen</a></sub>
</p>

Die App wird einmal vom Server geladen und läuft danach komplett auf dem Gerät, auch ohne Internet. Wer die Webseite im Browser öffnet, darf ein paar Rätsel ausprobieren (von Haus aus 10). Danach geht es mit der installierten App kostenlos und unbegrenzt weiter. Ein Hinweis oben auf der Seite lädt bei jedem Besuch dazu ein.

`suchsel-install.php` hochladen, im Browser öffnen, auf „Jetzt installieren“ klicken. Das ist die ganze Installation. Neue Versionen spielt Suchsel danach von selbst ein.

<p align="center">
  <img src="docs/de/spiel.png" alt="Ein Rätsel zum Thema „Im Sommer“: oben die Wörter, gefundene bunt und durchgestrichen, darunter das Gitter mit farbigen Markierungen, die sich kreuzen" width="320">
</p>

> 💜 Gefällt dir Suchsel? Ein ⭐ auf GitHub ist die einfachste Art, mir das zu sagen.

## Voraussetzungen

- PHP 7.4 oder neuer (empfohlen 8.x).
- Die Erweiterung `pdo_sqlite` für die Sperre nach ein paar Spielen im Browser. Fehlt sie, läuft Suchsel trotzdem, nur ohne Sperre.
- Für Updates von selbst: `curl` oder `allow_url_fopen`, und der Webspace muss ausgehende Verbindungen erlauben.
- **HTTPS.** Ohne HTTPS lässt sich die App nicht installieren und läuft nicht offline.
- Ein Webserver mit PHP. **Apache** und LiteSpeed sperren die internen Ordner von selbst über `.htaccess`. **nginx** braucht zwei Zeilen in der Konfiguration, siehe [Datenschutz und Sicherheit](ANLEITUNG.md#datenschutz-und-sicherheit).

## Installation

1. Aus dem [neuesten Release](../../releases/latest) die Datei `suchsel-install.php` herunterladen und in ein Verzeichnis auf dem Webserver kopieren, zum Beispiel `/suchsel/`.
2. PHP muss in dieses Verzeichnis schreiben dürfen (es legt dort `index.php`, den Ordner `app/` und später `data/` an).
3. `suchsel-install.php` im Browser aufrufen und auf „Jetzt installieren“ klicken. Die Datei packt das Programm aus, löscht sich selbst und leitet zu Suchsel weiter. Meldet der Installer, dass er sich nicht löschen konnte, die Datei bitte von Hand löschen.
4. **Prüfen, dass die internen Ordner gesperrt sind:** `https://deine-adresse/suchsel/data/config.php` und `https://deine-adresse/suchsel/app/lib/core.php` aufrufen. Beide müssen „403 Forbidden“ oder „404 Not Found“ zeigen.

Fertig. Konten oder eine Einrichtung gibt es nicht.

**Lieber von Hand?** Im Release liegt auch `suchsel-<Version>.zip`. Entpacken und den Inhalt des Ordners `suchsel/` hochladen, also `index.php`, `LICENSE` **und** den Ordner `app/`.

## Updates

**Von selbst:** Suchsel schaut höchstens alle 15 Minuten beim neuesten Release auf GitHub nach, und zwar erst, nachdem eine Seite ausgeliefert ist, damit niemand warten muss. Gibt es eine neue Version, wird der Installer heruntergeladen, per Prüfsumme kontrolliert und eingespielt. Die laufende Version wird vorher in `data/update-prev.txt` gesichert. Ersetzt werden nur die Programmdateien, `data/` bleibt unangetastet. Die Geräte holen sich die neue Version beim nächsten Öffnen und zeigen einen Hinweis zum Neuladen.

Dafür muss PHP die Programmdateien überschreiben dürfen und Verbindungen nach außen aufbauen können. Abschalten mit `'auto_update' => false` in `data/config.php`.

**Von Hand:** den neuen `suchsel-install.php` hochladen und aufrufen.

## 📖 Mehr

**[Ausführliche Anleitung](ANLEITUNG.md):** alle Bilder, So geht's, alle Funktionen, Einstellungen auf dem Server, Datenschutz und Sicherheit mit nginx, Aufbau, Wortschatz erweitern und Gut zu wissen.

## ☕ Unterstützen und Haftung

Wenn dir Suchsel Freude macht, kannst du mir [auf Ko-fi einen Kaffee spendieren](https://ko-fi.com/burnersen). ☕

Suchsel ist kostenlose Hobby-Software ohne jede Gewähr, Nutzung auf eigene Gefahr. Soweit gesetzlich zulässig, haftet der Autor nicht für Schäden oder Datenverlust. Siehe Abschnitte 15 und 16 der [Lizenz](LICENSE).

## Lizenz

GNU Affero General Public License v3.0, siehe [LICENSE](LICENSE).
