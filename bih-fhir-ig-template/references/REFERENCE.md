# BIH FHIR IG Template - Technische Referenz

## Verzeichnisstruktur

```
ig-template/
├── config.json                          # IG Publisher Konfiguration (Layouts, Formate, Targets)
├── package-list.json                    # Package-Metadaten
├── README.md                            # Template-Beschreibung
├── config/
│   └── _config.yml                      # Jekyll-Konfiguration
├── content/
│   ├── searchform.html                  # Suchformular
│   └── assets/
│       ├── css/
│       │   ├── project.css              # ★ BIH Corporate Design Farben (CSS-Variablen)
│       │   ├── bootstrap-fhir.css       # Bootstrap Framework + FHIR Erweiterungen
│       │   ├── hl7.css                  # HL7 Standard-Styles (überschrieben durch project.css)
│       │   ├── cqf.css                  # CQF Family Styles (überschrieben durch project.css)
│       │   ├── prism.css                # Syntax-Highlighting (Code-Blöcke)
│       │   ├── prism-fhirpath.css       # FHIRPath Syntax-Highlighting
│       │   ├── xml.css                  # XML Syntax-Highlighting
│       │   ├── pygments-manni.css       # Pygments Syntax-Highlighting
│       │   ├── jquery-ui.css            # jQuery UI Styles
│       │   ├── jquery-ui.theme.min.css  # jQuery UI Theme
│       │   ├── jquery-ui.structure.min.css
│       │   └── bootstrap-glyphicons.css # Bootstrap Glyphicons
│       ├── fonts/                       # Webfonts
│       │   ├── OpenSans-CondBold-webfont.*   # OpenSans Condensed Bold (eot/svg/ttf/woff)
│       │   ├── OpenSans-CondLight-webfont.*  # OpenSans Condensed Light (eot/svg/ttf/woff)
│       │   └── glyphiconshalflings-regular.* # Bootstrap Glyphicons (eot/otf/svg/ttf/woff)
│       ├── ico/                         # Favicons und App-Icons
│       │   ├── favicon.png
│       │   └── icon-fhir-*.png          # FHIR App-Icons (57/72/114/144px)
│       ├── images/                      # ★ Logos und Bilder
│       │   ├── BIH-Logo_neu.png         # ★ BIH Logo
│       │   ├── BIH_Logo_at-Charite.jpg  # ★ BIH at Charité Kombilogo
│       │   ├── Logo_Charite.png         # ★ Charité Logo
│       │   ├── fhir-logo-www.png        # FHIR Logo
│       │   ├── hl7-logo-header.png      # HL7 Logo
│       │   ├── dragon.png               # STU-Warning Dragon
│       │   ├── lang-*.png               # Sprachflaggen (ar/de/en/es/fr/ja/kr/nl/pt/ru/zh)
│       │   └── ...                      # Weitere Icons (search, download, external, etc.)
│       └── js/                          # JavaScript-Bibliotheken
│           ├── jquery.js                # jQuery 3.7.0
│           ├── bootstrap.min.js         # Bootstrap
│           ├── fhir.js                  # FHIR-spezifische Funktionen
│           ├── fhir-table-scripts.js    # Tabellen-Interaktionen
│           ├── prism.js                 # Syntax-Highlighting
│           ├── mermaid.js               # Diagramme
│           ├── tabs.js                  # Tab-Navigation
│           └── ...                      # Weitere Bibliotheken (clipboard, anchor, etc.)
├── includes/                            # HTML-Fragmente
│   ├── fragment-header.html             # ★ BIH/Charité Logo-Header
│   ├── fragment-footer.html             # ★ Footer mit Links
│   ├── fragment-css.html                # CSS-Einbindung
│   ├── fragment-pagebegin.html          # Seitenanfang
│   ├── fragment-pageend.html            # Seitenende
│   ├── fragment-base-navtabs.html       # Navigations-Tabs
│   ├── fragment-profile-navtabs.html    # Profil-spezifische Tabs
│   ├── fragment-intro.html              # Intro-Fragment
│   ├── fragment-notes.html              # Notes-Fragment
│   ├── fragment-simpletable.html        # Einfache Tabellen
│   ├── fragment-igTable.html            # IG-Tabellen
│   ├── fragment-pageTable.html          # Seiten-Tabellen
│   ├── fragment-resourceTable.html      # Ressourcen-Tabellen
│   ├── fragment-modelType.html          # Model-Typ Fragment
│   ├── template-page.html              # Seiten-Template (HTML)
│   └── template-page-md.html           # Seiten-Template (Markdown)
├── layouts/                             # Layout-Templates für verschiedene Ressourcentypen
│   ├── layout-profile.html              # StructureDefinition Layout
│   ├── layout-profile-definitions.html
│   ├── layout-profile-examples.html
│   ├── layout-profile-mappings.html
│   ├── layout-profile-testing.html
│   ├── layout-profile-history.html
│   ├── layout-profile-format.html
│   ├── layout-ext.html                  # Extension Layout
│   ├── layout-valueset.html             # ValueSet Layout
│   ├── layout-codesystem.html           # CodeSystem Layout
│   ├── layout-canonical.html            # Generisches Canonical-Layout
│   ├── layout-canonical-testing.html
│   ├── layout-instance-base.html        # Instanz-Layout
│   ├── layout-instance-format.html
│   ├── layout-examplescenario.html
│   └── layout-changehistory.html
├── liquid/                              # Liquid-Templates für Ressourcen-Rendering
│   ├── default.html
│   ├── ActivityDefinition.liquid
│   ├── Library.liquid
│   ├── Measure.liquid
│   ├── PlanDefinition.liquid
│   └── ...                              # ~28 Hilfs-Templates (Measure, Narrative, etc.)
├── package/
│   └── package.json                     # NPM Package-Metadaten
└── scripts/                             # Build-Skripte
    ├── ant.xml                          # Ant Build-Datei
    ├── plantuml.jar                     # PlantUML für Diagramme
    ├── onGenerate.*.xslt                # XSLT-Transformationen (6 Dateien)
    ├── onLoad.xslt                      # Lade-Transformation
    └── ...                              # Weitere XSLT/Skripte
```

## CSS-Variablen (project.css)

Die folgenden CSS-Variablen steuern das gesamte Farbschema. Sie sind in `:root` definiert und kaskadieren über alle Template-Dateien.

### Navigation & Struktur

| Variable | Beschreibung | Standard (BIH weich) |
|----------|-------------|---------------------|
| `--navbar-bg-color` | Header-Hintergrund | `#335f77` (BLAU 80%) |
| `--footer-bg-color` | Footer-Hintergrund | `#335f77` (BLAU 80%) |
| `--footer-container-bg-color` | Footer-Container | `#335f77` (BLAU 80%) |
| `--stripe-bg-color` | Farbstreifen unter Header | `#f5aaa8` (KORALL 50%) |
| `--ig-header-color` | Header-Seitenbereich | `#f5f8fa` |
| `--ig-header-container-color` | Header-Mitte | `#ffffff` |
| `--breadcrumb-bg-color` | Breadcrumb-Hintergrund | `#f5f8fa` |

### Buttons & Links

| Variable | Beschreibung | Standard (BIH weich) |
|----------|-------------|---------------------|
| `--btn-hover-color` | Button-Hover | `#f29897` (KORALL 60%) |
| `--btn-active-color` | Button-Active | `#f08785` (KORALL 70%) |
| `--btn-text-color` | Button-Textfarbe | `#ffffff` |
| `--btn-gradient-start-color` | Gradient-Start | `#4d7388` (BLAU 70%) |
| `--btn-gradient-end-color` | Gradient-Ende | `#335f77` (BLAU 80%) |
| `--link-color` | Link-Farbe | `#4d7388` (BLAU 70%) |
| `--link-hover-color` | Link-Hover | `#f08785` (KORALL 70%) |

### Content-Boxen

| Variable | Beschreibung | Standard (BIH weich) |
|----------|-------------|---------------------|
| `--publish-box-bg-color` | Publish-Box Hintergrund | `#fdeeee` (KORALL 10%) |
| `--publish-box-border` | Publish-Box Rahmen | `1px solid #f7bbba` (KORALL 40%) |
| `--toc-box-bg-color` | TOC-Box Hintergrund | `#e6ecee` (BLAU 10%) |
| `--toc-box-border` | TOC-Box Rahmen | `1px solid #b3c5cc` (BLAU 30%) |
| `--stu-note-background-color` | STU-Note Hintergrund | `#fdeeee` (KORALL 10%) |
| `--stu-note-border-left-color` | STU-Note linker Rand | `#f5aaa8` (KORALL 50%) |
| `--dragon-background-color` | Dragon-Warning Hintergrund | `#fdeeee` (KORALL 10%) |

### Text & Footer

| Variable | Beschreibung | Standard (BIH weich) |
|----------|-------------|---------------------|
| `--ig-status-text-color` | IG-Titel/Status | `#4d7388` (BLAU 70%) |
| `--breadcrumb-text-color` | Breadcrumb-Text | `#4d7388` (BLAU 70%) |
| `--dragon-text-color` | Dragon-Text | `#4d7388` (BLAU 70%) |
| `--footer-text-color` | Footer-Text | `#ffffff` |
| `--footer-hyperlink-text-color` | Footer-Links | `#b3d8e8` |
| `--footer-highlight-text-color` | Footer-Hervorhebung | `#f5aaa8` (KORALL 50%) |
| `--footer-nav-bg-color` | Footer-Navigation | `#f5f8fa` |

## BIH Farbpalette (Vollständig)

Farbabstufungen nach BIH-Markenportal, jeweils als Tint mit Weiß:

### BIH-BLAU (#003754)

| Stufe | Hex | Verwendung |
|-------|-----|-----------|
| 100% | `#003754` | Volle Intensität (nur bei Bedarf) |
| 90% | `#1a4b65` | - |
| 80% | `#335f77` | Navbar, Footer |
| 70% | `#4d7388` | Links, Text, Gradients |
| 60% | `#668899` | - |
| 50% | `#809daa` | - |
| 40% | `#99b1bb` | - |
| 30% | `#b3c5cc` | Box-Borders |
| 20% | `#ccd9dd` | - |
| 10% | `#e6ecee` | Box-Hintergründe |

### BIH-KORALL (#ea5451)

| Stufe | Hex | Verwendung |
|-------|-----|-----------|
| 100% | `#ea5451` | Volle Intensität (nur bei Bedarf) |
| 90% | `#ec6562` | - |
| 80% | `#ee7674` | - |
| 70% | `#f08785` | Button-Active, Link-Hover |
| 60% | `#f29897` | Button-Hover |
| 50% | `#f5aaa8` | Stripe, STU-Note Border, Footer-Highlight |
| 40% | `#f7bbba` | Box-Borders |
| 30% | `#f9cccb` | - |
| 20% | `#fbdddc` | - |
| 10% | `#fdeeee` | Box-Hintergründe |

### BIH-GOLD (#a08830)

| Stufe | Hex |
|-------|-----|
| 100% | `#a08830` |
| 50% | `#d0c498` |
| 10% | `#f2ede6` |

### BIH-MINERAL (#2bb8b2)

| Stufe | Hex |
|-------|-----|
| 100% | `#2bb8b2` |
| 50% | `#95dcd9` |
| 10% | `#e9f7f6` |

### BIH-LAVENDEL (#8878b0)

| Stufe | Hex |
|-------|-----|
| 100% | `#8878b0` |
| 50% | `#c4bcd8` |
| 10% | `#edeaf2` |

## Header-Konfiguration (fragment-header.html)

```html
<!-- Drei Logo-Bereiche im Header -->
<div id="project-nav">
    <a id="project-logo" href="PROJEKT-URL">
        <img alt="Projektname" height="50" src="PROJEKT_LOGO.png"/>
    </a>
</div>
<div id="charite-nav">
    <a id="charite-logo" href="https://www.charite.de/">
        <img alt="Charité" height="50" src="Logo_Charite.png"/>
    </a>
</div>
<div id="family-nav">
    <a id="family-logo" href="https://www.bihealth.org/">
        <img alt="BIH" height="50" src="BIH-Logo_neu.png"/>
    </a>
</div>
```

Die BIH- und Charité-Logos (`BIH-Logo_neu.png`, `Logo_Charite.png`, `BIH_Logo_at-Charite.jpg`) sind bereits im Template enthalten. Passe den linken Logo-Bereich (`project-nav`) an dein Projekt an. Die Logo-Dateien werden aus `content/assets/images/` geladen.

## ig.ini Konfiguration

```ini
[IG]
ig = fsh-generated/resources/ImplementationGuide-DEIN-IG-NAME.json
template = ./ig-template
```

Der Pfad `./ig-template` verweist auf den lokalen Template-Ordner. Alternativ kann ein Remote-Template referenziert werden.
