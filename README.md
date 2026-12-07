<p align="center">
  <img src=".wordpress-org/banner-1544x500.png" alt="Admin Category Search for WooCommerce" width="100%">
</p>

<h1 align="center">Admin Category Search for WooCommerce</h1>

<p align="center">
  <strong>Live-Suche für Produktkategorien und Marken – im Produkt-Editor, in Quick Edit und in Bulk Edit.</strong>
</p>

<p align="center">
  <a href="https://github.com/simurech/admin-category-search-for-woocommerce/releases"><img src="https://img.shields.io/badge/stable-2.1.1-blue.svg" alt="Stable Tag"></a>
  <a href="https://wordpress.org/"><img src="https://img.shields.io/badge/WordPress-6.6%2B-21759b.svg" alt="WordPress 6.6+"></a>
  <a href="https://woocommerce.com/"><img src="https://img.shields.io/badge/WooCommerce-8.0%2B-96588a.svg" alt="WooCommerce 8.0+"></a>
  <a href="https://php.net/"><img src="https://img.shields.io/badge/PHP-7.4%2B-8892be.svg" alt="PHP 7.4+"></a>
  <a href="https://www.gnu.org/licenses/gpl-2.0.html"><img src="https://img.shields.io/badge/Lizenz-GPL--2.0--or--later-green.svg" alt="Lizenz GPL-2.0-or-later"></a>
</p>

<p align="center">
  <a href="https://github.com/simurech/admin-category-search-for-woocommerce/releases/latest">Download</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#verwendung">Verwendung</a> ·
  <a href="https://pulacha-labs.ch/">Pulacha Labs</a>
</p>

---

Statt bei vielen Kategorien endlos zu scrollen, tippst du einfach los: Das Suchfeld filtert die Checkbox-Liste in Echtzeit, hebt Treffer hervor und ist vollständig per Tastatur bedienbar.

> [!NOTE]
> Das Plugin ist bei WordPress.org eingereicht und befindet sich im Review. Bis zur Freigabe gibt es das ZIP unter [Releases](https://github.com/simurech/admin-category-search-for-woocommerce/releases/latest).

## Screenshots

<table>
  <tr>
    <td width="33%"><img src=".wordpress-org/screenshot-1.png" alt="Live-Suche in der Kategorien-Metabox"></td>
    <td width="33%"><img src=".wordpress-org/screenshot-2.png" alt="Suche in Quick Edit"></td>
    <td width="33%"><img src=".wordpress-org/screenshot-3.png" alt="Marken-Suche und Nur ausgewählte"></td>
  </tr>
  <tr>
    <td><sub>Live-Suche über der Kategorien-Liste – Treffer hervorgehoben, Oberkategorien bleiben sichtbar</sub></td>
    <td><sub>Dieselbe Suche in Quick Edit in der Produktliste</sub></td>
    <td><sub>Eigenes Suchfeld für Marken, „Nur ausgewählte“ blendet alles Nicht-Angehakte aus</sub></td>
  </tr>
</table>

## Funktionen

| Funktion | Beschreibung |
|---|---|
| **Live-Suche** | Filtert die Checkbox-Liste der Kategorien-Metabox während des Tippens |
| **Quick Edit & Bulk Edit** | Dieselbe Suche auch in der Produktliste |
| **Marken & weitere Taxonomien** | Jede hierarchische Produkt-Taxonomie erhält ein eigenes Suchfeld mit passendem Platzhalter |
| **„Nur ausgewählte“** | Blendet alles aus, was nicht angehakt ist, inkl. Zähler der gewählten Einträge |
| **Trefferhervorhebung** | Der Suchbegriff wird in den Namen markiert |
| **Umlaut- und Akzent-tolerant** | „musli“ findet „Müsli“, „creme“ findet „Crème“ |
| **Hierarchie bleibt erhalten** | Oberkategorien bleiben sichtbar, wenn nur eine Unterkategorie passt |
| **Tastatur-Navigation** | `↑`/`↓` durch die Treffer, `Enter` setzt das Häkchen, `Esc` leert das Feld |
| **Barrierefrei** | Trefferzahl wird Screenreadern angesagt, Suchfeld mit Label |
| **Schnell** | Suchindex und CSS Custom Highlight API statt DOM-Umbau – auch bei tausenden Kategorien |
| **Leichtgewichtig** | Rein clientseitig: keine AJAX-Anfragen, keine Datenbankabfragen, keine Einstellungen |

Neu angelegte Kategorien („+ Neue Kategorie hinzufügen“) werden automatisch erfasst. Das Plugin ist übersetzbar (Text Domain `admin-category-search-for-woocommerce`).

> [!TIP]
> `Enter` setzt das Häkchen, ohne das Formular abzusenden oder Quick Edit zu speichern. In Quick Edit schliesst ein zweites `Esc` den Editor wie gewohnt.

> [!IMPORTANT]
> Das Plugin erweitert die klassischen Checklisten (`.categorydiv`, Quick Edit, Bulk Edit). Der React-basierte WooCommerce-Produkt-Editor verwendet diese nicht – dort steht die Suche nicht zur Verfügung.

## Systemanforderungen

| Komponente | Minimum | Getestet bis |
|---|---|---|
| WordPress | 6.6 | 7.2 |
| WooCommerce | 8.0 | 11.3.1 |
| PHP | 7.4 | 8.5 |

## Installation

1. Das ZIP des aktuellen [Releases](https://github.com/simurech/admin-category-search-for-woocommerce/releases/latest) herunterladen.
2. Im WordPress-Backend unter **Plugins → Installieren → Plugin hochladen** installieren.
3. Das Plugin aktivieren – fertig, es gibt nichts einzustellen.

Nach der Freigabe auf WordPress.org lässt es sich direkt über **Plugins → Installieren** finden.

## Verwendung

Nach der Aktivierung erscheint automatisch ein Suchfeld:

- im Produkt-Editor (**Produkte → Neu / Bearbeiten**) über der Kategorien- und der Marken-Liste,
- in der Produktliste beim **Quick Edit** und beim **Bulk Edit**.

Die Suche ignoriert Gross-/Kleinschreibung sowie Umlaute und Akzente. **„Show selected only“** lässt sich mit der Suche kombinieren. Mit `Esc` oder durch Leeren des Felds kehrt die Liste in den Ausgangszustand zurück.

## Für Entwickler

<details>
<summary><strong>Aufbau des Plugins</strong></summary>

```
admin-category-search-for-woocommerce/
├── admin-category-search-for-woocommerce.php   # Plugin-Header, Konstanten, WooCommerce-Kompatibilität
├── includes/
│   └── class-wacs-category-search.php          # Lädt Assets im Produkt-Editor und in der Produktliste
├── assets/
│   └── admin-category-search.js                # Such-Logik (Index, Filter, Tastatur, Quick/Bulk Edit)
├── readme.txt                                  # wordpress.org-Plugin-Beschreibung
└── .wordpress-org/                             # Icon, Banner, Screenshots fürs WP.org-Verzeichnis (nicht im ZIP)
```

</details>

<details>
<summary><strong>Release erstellen</strong></summary>

Folgende Stellen synchron erhöhen und auf `main` pushen:

- `Version` im Plugin-Header und die Konstante `WACS_VERSION`
- `Stable tag` und Changelog in `readme.txt`
- Versions-Badge in dieser `README.md`

Der Workflow **Auto Release** erstellt daraufhin Tag, GitHub-Release (Notizen aus dem Changelog) und ein sauberes Distributions-ZIP.

</details>

## Lizenz

GPL-2.0-or-later – siehe [gnu.org/licenses/gpl-2.0.html](https://www.gnu.org/licenses/gpl-2.0.html).

Entwickelt von [Pulacha Labs](https://pulacha-labs.ch/) · [@simurech](https://github.com/simurech)
