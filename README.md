# Kemmer Theme

[![Validate](https://github.com/Johnyboy1984/kemmer-theme/actions/workflows/validate.yaml/badge.svg)](https://github.com/Johnyboy1984/kemmer-theme/actions/workflows/validate.yaml)
[![Im Marketplace öffnen](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=Johnyboy1984&repository=kemmer-theme&category=theme)

Eigenständiges Home-Assistant-Theme mit Petrol-Akzent, ruhigen Oberflächen und Hell-/Dunkelmodus. Version 0.1.1.

## Vorschau

Die folgenden Bilder sind echte Home-Assistant-Screenshots mit Kemmer Theme und ausschließlich fiktiven Beispieldaten. Persönliche Inhalte und die Seitenleiste wurden ausgeschnitten. Benutzerdefinierte Karten können anders aussehen.

### Hell

![Kemmer Theme: heller Modus](docs/screenshot-light.jpg)

### Dunkel

![Kemmer Theme: dunkler Modus](docs/screenshot-dark.jpg)

## Gestaltung

- Heller Modus: kühles Grau, weiße Karten und dunkler Text.
- Dunkler Modus: blaugraue Flächen und heller Petrol-Akzent.
- 16-px-Kartenrundungen, feine Ränder, keine zusätzlichen Kartenschatten.
- Native Statusfarben der Geräte bleiben erhalten; Warnungen werden nicht pauschal durch die Akzentfarbe ersetzt.
- Keine externen Schriftarten, Bilder, JavaScript oder card-mod-Abhängigkeit.

## Installation

### Über Marketplace / HACS

Kemmer Theme ist im gemeinsamen Marketplace-/HACS-Katalog enthalten. Ein benutzerdefiniertes Repository muss nicht hinzugefügt werden.

1. Öffne den **Marketplace / HACS** in Home Assistant.
2. Suche nach **Kemmer Theme**, öffne den Eintrag und lade das Theme herunter.
3. Richte bei Bedarf das Theme-Verzeichnis wie unten beschrieben ein und wähle anschließend **Kemmer Theme** in deinem Benutzerprofil aus.

Falls der Eintrag direkt nach der Katalogaufnahme noch fehlt, aktualisiere den Marketplace-/HACS-Katalog und suche erneut.

### Manuelle Installation

Kopiere `themes/kemmer_theme.yaml` in deinen HA-Konfigurationsordner, z. B. nach `themes/kemmer/kemmer_theme.yaml`.

### Theme-Verzeichnis einrichten und Theme auswählen

Falls noch nicht eingerichtet, ergänze in `configuration.yaml`:

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

Bestehende frontend-Einstellungen zusammenführen, keinen zweiten frontend-Block anlegen. Wenn du die Theme-Verzeichnis-Einstellung neu ergänzt hast, prüfe die Konfiguration und starte Home Assistant neu. Bei bereits aktiviertem Theme-Verzeichnis genügt die Aktion `frontend.reload_themes`.

Öffne danach dein **Benutzerprofil**, wähle **Kemmer Theme** und teste Hell/Dunkel. Das bisherige Theme bleibt parallel verfügbar. Dashboard- oder Kartenangaben mit `theme: Google Theme` überschreiben die Profilauswahl und müssen für einen Vergleich gezielt angepasst werden.

## Prüfung und Grenzen

YAML-Struktur und Textkontraste werden mit `python validate.py` geprüft (PyYAML erforderlich). Haupt- und Sekundärtext müssen mindestens 4,5:1 gegen die Kartenfläche erreichen.

Visuell geprüfte Home-Assistant-Versionen:

- **2026.11:** Beispielansicht in Hell und Dunkel.
- **2026.12.0** (4. Dezember 2026, Kemmer Theme 0.1.1): native Entities-, Tile-, Markdown- und Shortcut-Karten, Schalter, Zahleneingabe sowie Heizungs- und Update-Dialog in Hell und Dunkel. Dabei wurden keine Darstellungsprobleme festgestellt; eine Anpassung der Theme-Definition war nicht erforderlich. Geräte wurden für diese Darstellungsprüfung nicht geschaltet.

Diese Prüfung deckt die genannten Oberflächen ab. Die neuen Rollladen- und Kamera-Dialoge wurden nicht praktisch geprüft. Benutzerdefinierte Karten können eigene Farben und Layouts verwenden. Einige Frontend-Variablen sind versionsabhängig; die Prüfung gilt nicht pauschal für alle Karten, Geräte oder künftigen HA-Versionen.

## Einheitliche Diagramm- und Messwertfarben

Der aktuelle Entwicklungsstand definiert acht Diagrammfarben für Hell und Dunkel. Native Verlaufskarten verwenden die Standardvariablen `color-1` bis `color-8`. Karten mit eigenen, festen Farben müssen ausdrücklich auf Theme-Variablen umgestellt werden.

Für benutzerdefinierte Karten stehen zusätzlich diese CSS-Variablen bereit:

| Variable | Verwendung |
| --- | --- |
| `--kemmer-chart-1` bis `--kemmer-chart-8` | Petrol, Kupfer, Grün, Violett, Ocker, Rot, Blau und Beere |
| `--kemmer-value-color` | Neutrale Messwerte; folgt der primären Textfarbe |
| `--kemmer-chart-axis-color` | Achsenbeschriftungen; folgt der sekundären Textfarbe |
| `--kemmer-chart-grid-color` | Diagrammraster; folgt der Trennlinienfarbe |

Beispiel für ApexCharts Card oder Mini Graph Card: `color: var(--kemmer-chart-1)` beziehungsweise `line_color: var(--kemmer-chart-1)`. Die jeweilige Karte muss CSS-Variablen unterstützen. Bei einem festen farbigen Diagrammhintergrund muss die Beschriftung dazu passend gewählt werden; die allgemeine Textfarbe allein genügt dort nicht.

Die Prüfung in `validate.py` verlangt für alle acht Farben in beiden Modi mindestens 4,5:1 Kontrast zur Kartenfläche und zur allgemeinen Hintergrundfläche. Das unterstützt lesbare Messwerte und Diagrammlinien, ersetzt aber keine Prüfung komplexer Überlagerungen oder der Unterscheidbarkeit für alle Formen von Farbsehschwäche.

## Herkunft und Lizenz

Eigenständig erstellte Theme-Definition; kein Fork und kein übernommener Quellcode des Google Themes von JuanMTech. Kein Google-Logo, keine Google-Schrift oder sonstigen fremden Medien enthalten. Keine Verbindung zu Google oder zum Home-Assistant-Projekt. MIT-Lizenz, siehe LICENSE.
