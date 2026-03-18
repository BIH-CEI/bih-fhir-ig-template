---
name: bih-fhir-ig-template
description: >
  FHIR Implementation Guide Template im BIH Corporate Design (Berlin Institute of Health).
  Nutze diesen Skill, wenn ein neues FHIR IG-Projekt mit BIH-Branding aufgesetzt werden soll
  oder wenn ein bestehendes IG-Template an das BIH Corporate Design angepasst werden soll.
  Stellt Farben, Logos, Header/Footer und Layout bereit.
license: CC-BY-4.0
compatibility: Designed for Claude Code. Requires Java (FHIR IG Publisher) and SUSHI (FSH Compiler).
metadata:
  author: ceiros-bih
  version: "1.0"
  organization: "Berlin Institute of Health at Charité"
  fhir-version: "R4"
  base-template: "fhir.base.template"
---

# BIH FHIR IG Template

Dieses Template stellt ein vollständiges FHIR Implementation Guide Template im **BIH Corporate Design** bereit.

## Wann verwenden

- Neues FHIR IG-Projekt mit BIH-Branding aufsetzen
- Bestehendes IG-Template auf BIH-Farben umstellen
- Header/Footer mit BIH/Charité-Logos konfigurieren

## Schnellstart

### 1. Template in das Projekt kopieren

Kopiere den Ordner `assets/ig-template/` in das Wurzelverzeichnis deines FHIR IG-Projekts:

```
mein-ig-projekt/
├── ig.ini
├── ig-template/          ← Hierhin kopieren
│   ├── config.json
│   ├── content/
│   │   └── assets/
│   │       ├── css/
│   │       │   └── project.css   ← BIH Farben
│   │       └── images/           ← Logos hier ablegen
│   ├── includes/
│   │   ├── fragment-header.html  ← BIH/Charité Logos
│   │   └── fragment-footer.html
│   ├── layouts/
│   └── liquid/
├── input/
│   └── fsh/
└── sushi-config.yaml
```

### 2. ig.ini konfigurieren

In der `ig.ini` muss das lokale Template referenziert werden:

```ini
[IG]
ig = fsh-generated/resources/ImplementationGuide-DEIN-IG-NAME.json
template = ./ig-template
```

### 3. Logos anpassen

Lege deine Projekt-Logos in `ig-template/content/assets/images/` ab. Der Header erwartet standardmäßig:

- **Projekt-Logo** (links): Referenziert in `fragment-header.html` als `<img src="DEIN_LOGO.png">`
- **Charité-Logo** (mitte): `Logo_Charite.png`
- **BIH-Logo** (rechts): `BIH-Logo_neu.png`

Passe `ig-template/includes/fragment-header.html` an, um deine eigenen Logos und Links einzubinden.

### 4. Farben anpassen (optional)

Alle Farben sind als CSS-Variablen in `ig-template/content/assets/css/project.css` definiert (Zeilen 46-90). Dort findest du die vollständige BIH-Farbpalette mit Abstufungen als Referenz.

Die 5 BIH-Farben mit ihren Abstufungen (10%-100%):

| Farbe | 100% | 50% | 10% |
|-------|------|-----|-----|
| BIH-BLAU | `#003754` | `#809daa` | `#e6ecee` |
| BIH-KORALL | `#ea5451` | `#f5aaa8` | `#fdeeee` |
| BIH-GOLD | `#a08830` | `#d0c498` | `#f2ede6` |
| BIH-MINERAL | `#2bb8b2` | `#95dcd9` | `#e9f7f6` |
| BIH-LAVENDEL | `#8878b0` | `#c4bcd8` | `#edeaf2` |

## Dateistruktur

Siehe [references/REFERENCE.md](references/REFERENCE.md) für eine detaillierte Beschreibung aller Template-Dateien und CSS-Variablen.

## FHIR IG Publisher starten

```bash
# Ohne Terminology-Server
java -jar publisher.jar -ig ig.ini

# Mit Terminology-Server (empfohlen)
java -jar publisher.jar -ig ig.ini -tx http://localhost:3000
```

## Hinweise

- Das Template basiert auf dem HL7 `fhir.base.template` und überschreibt gezielt CSS und HTML-Fragmente
- Nur `project.css` und die HTML-Fragmente in `includes/` sind BIH-spezifisch angepasst
- Alle anderen Dateien (layouts, liquid, config.json) sind Standard-HL7-Template-Dateien
- Die CSS-Variablen kaskadieren: Bootstrap → HL7 → CQF → **project.css** (gewinnt)
