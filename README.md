# FreshRSS Theme – Ink & Sakura

Ein dunkles Terminal-HUD Theme für **FreshRSS** im Stil von **Ink & Sakura**:

- **Farbpalette:** *Ink & Sakura* (`#17191a` Ink-Canvas, `#1d2021` Panels, `#ede4cf` warmes Elfenbein, `#c84b6b` Sakura-Akzent, `#7cbaa4` Mint-HUD)
- **Typografie:** **Pure Mono** (durchgehend Monospace-Schrift in Navigation, Metadaten und Artikeltext, `tabular-nums` für Zähler & Zeitstempel)
- **Eckenklammern (Dezent):** Zweifarbige Mint-/Sakura-Eckenklammern auf Hauptpanels, ungelesenen Artikeln, aktiven Artikeln und bei Hover; gelesene Artikel bleiben ruhig im Hintergrund
- **Hintergrund & Atmosphäre:** Feine Dotted-Matrix + dezenter Lamellen-Halo oben rechts
- **Volle FreshRSS-Kompatibilität:** Normal-, Global- und Reader-Ansicht, Sidebar, Abonnementverwaltung, Slider, Dropdowns, Einstellungen, Login, Mobile & RTL (`ink-sakura.rtl.css`)
- **Custom SVG-Icons:** Eigenes `KUB // WARE`-Header-Logo sowie Read/Unread- & Favoriten-Icons im Theme-Stil; übrige Basis-Icons werden automatisch auf warmes Elfenbein getönt (Favicons & Artikelbilder bleiben unverändert)

![Ink & Sakura Theme Preview](ink-sakura/thumbs/original.png)

## Projektstruktur

```text
ink-sakura/
├── metadata.json
├── ink-sakura.css
├── ink-sakura.rtl.css
├── icons/
│   ├── FreshRSS-logo.svg
│   ├── non-starred.svg
│   ├── read.svg
│   ├── starred.svg
│   └── unread.svg
└── thumbs/
    └── original.png
```

## Installation

### Variante A: Docker / Docker Compose (empfohlen)

Den Ordner `ink-sakura` direkt in das aktive Theme-Verzeichnis des Containers mounten (**nicht** das gesamte `themes`-Verzeichnis überschreiben, damit `base-theme` erhalten bleibt):

**Offizielles Image (`freshrss/freshrss`):**
```yaml
services:
  freshrss:
    image: freshrss/freshrss:latest
    volumes:
      - ./ink-sakura:/var/www/FreshRSS/p/themes/ink-sakura:ro
```

**LinuxServer.io Image (`lscr.io/linuxserver/freshrss`):**
```yaml
services:
  freshrss:
    image: lscr.io/linuxserver/freshrss:latest
    volumes:
      - ./ink-sakura:/app/www/p/themes/ink-sakura:ro
```

Danach den Container neu starten (`docker compose up -d`).

### Variante B: Lokale / Bare-Metal-Installation

Den Ordner `ink-sakura/` in den öffentlichen Theme-Ordner deiner FreshRSS-Instanz kopieren oder verlinken:

```bash
cp -r ink-sakura /pfad/zu/FreshRSS/p/themes/ink-sakura
```

## Aktivierung in FreshRSS

1. In FreshRSS anmelden.
2. **Einstellungen (⚙) → Anzeige** öffnen.
3. Bei **Theme** den Eintrag **Ink & Sakura** auswählen und speichern.

## Anpassung

Alle Farben und Schriftarten sind am Anfang von `ink-sakura/ink-sakura.css` über CSS-Variablen in `:root` definiert (`--h-bg`, `--h-panel`, `--h-text`, `--h-accent`, `--h-accent-2`, `--h-font-mono`) und lassen sich bei Bedarf zentral anpassen.
