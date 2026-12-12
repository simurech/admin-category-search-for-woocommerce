<p align="center">
  <img src=".wordpress-org/banner-1544x500.png" alt="TaxoFind – Product Category &amp; Taxonomy Search for WooCommerce" width="100%">
</p>

<h1 align="center">TaxoFind – Product Category &amp; Taxonomy Search for WooCommerce</h1>

<p align="center">
  <strong>Live search for product categories and brands – in the product editor, Quick Edit and Bulk Edit.</strong>
</p>

<p align="center">
  <a href="https://wordpress.org/plugins/taxofind-product-category-search/"><img src="https://img.shields.io/badge/WordPress.org-2.2.1-21759b.svg?logo=wordpress" alt="WordPress.org plugin"></a>
  <a href="https://github.com/simurech/taxofind/releases"><img src="https://img.shields.io/badge/stable-2.2.1-blue.svg" alt="Stable Tag"></a>
  <a href="https://wordpress.org/"><img src="https://img.shields.io/badge/WordPress-6.6%2B-21759b.svg" alt="WordPress 6.6+"></a>
  <a href="https://woocommerce.com/"><img src="https://img.shields.io/badge/WooCommerce-8.0%2B-96588a.svg" alt="WooCommerce 8.0+"></a>
  <a href="https://php.net/"><img src="https://img.shields.io/badge/PHP-7.4%2B-8892be.svg" alt="PHP 7.4+"></a>
  <a href="https://www.gnu.org/licenses/gpl-2.0.html"><img src="https://img.shields.io/badge/License-GPL--2.0--or--later-green.svg" alt="License GPL-2.0-or-later"></a>
</p>

<p align="center">
  <a href="https://wordpress.org/plugins/taxofind-product-category-search/">WordPress.org</a> ·
  <a href="https://github.com/simurech/taxofind/releases/latest">Download</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#usage">Usage</a> ·
  <a href="https://pulacha-labs.ch/en/plugins/taxofind/">Plugin page</a>
</p>

---

Instead of scrolling endlessly through lots of categories, just start typing: the search field filters the checkbox list in real time, highlights matches and is fully keyboard accessible.

Plugin page with features, screenshots and FAQ: **[pulacha-labs.ch](https://pulacha-labs.ch/en/plugins/taxofind/)** (also [in German](https://pulacha-labs.ch/plugins/taxofind/)).

> [!NOTE]
> TaxoFind is available in the official plugin directory: **[wordpress.org/plugins/taxofind-product-category-search](https://wordpress.org/plugins/taxofind-product-category-search/)**. Questions and bug reports are welcome in the [support forum](https://wordpress.org/support/plugin/taxofind-product-category-search/) or as a [GitHub issue](https://github.com/simurech/taxofind/issues).

## Screenshots

<table>
  <tr>
    <td width="33%"><img src=".wordpress-org/screenshot-1.png" alt="Live search in the categories meta box"></td>
    <td width="33%"><img src=".wordpress-org/screenshot-2.png" alt="Search in Quick Edit"></td>
    <td width="33%"><img src=".wordpress-org/screenshot-3.png" alt="Brand search and Show selected only"></td>
  </tr>
  <tr>
    <td><sub>Live search above the category list – matches highlighted, parent categories stay visible</sub></td>
    <td><sub>The same search in Quick Edit on the products list</sub></td>
    <td><sub>A separate search field for brands; "Show selected only" hides everything that is not ticked</sub></td>
  </tr>
</table>

## Features

| Feature | Description |
|---|---|
| **Live search** | Filters the checkbox list of the categories meta box as you type |
| **Quick Edit & Bulk Edit** | The same search on the products list |
| **Brands & other taxonomies** | Every hierarchical product taxonomy gets its own search field with a matching placeholder |
| **"Show selected only"** | Hides everything that is not ticked, incl. a count of the selected items |
| **Match highlighting** | The search term is highlighted in the names |
| **Accent-insensitive** | "musli" finds "Müsli", "creme" finds "Crème" |
| **Hierarchy preserved** | Parent categories stay visible when only a subcategory matches |
| **Keyboard navigation** | `↑`/`↓` through the matches, `Enter` toggles the checkbox, `Esc` clears the field |
| **Accessible** | The number of matches is announced to screen readers, the search field has a label |
| **Fast** | A search index and the CSS Custom Highlight API instead of rebuilding the DOM – even with thousands of categories |
| **Lightweight** | Purely client-side: no AJAX requests, no database queries, no settings |

Newly added categories ("+ Add new category") are picked up automatically. The plugin is translatable (text domain `taxofind-product-category-search`).

> [!TIP]
> `Enter` toggles the checkbox without submitting the form or saving Quick Edit. In Quick Edit, a second `Esc` closes the editor as usual.

> [!IMPORTANT]
> TaxoFind works with WooCommerce's default product editor, including Quick Edit and Bulk Edit. The optional, experimental React-based product editor (switched on separately) uses a different interface without these checklists, so the search isn't available there.

## Requirements

| Component | Minimum | Tested up to |
|---|---|---|
| WordPress | 6.6 | 7.2 |
| WooCommerce | 8.0 | 11.3.1 |
| PHP | 7.4 | 8.5 |

## Installation

1. In the WordPress admin, go to **Plugins → Add New** and search for **TaxoFind**.
2. Click **Install Now**, then **Activate** – done, there is nothing to configure.

Alternatively, download the ZIP from [WordPress.org](https://wordpress.org/plugins/taxofind-product-category-search/) or from the current [GitHub release](https://github.com/simurech/taxofind/releases/latest) and upload it under **Plugins → Add New → Upload Plugin**.

> [!NOTE]
> The search in the plugin directory can take up to 72 hours after the first release to list a new plugin. The direct link above works right away.

## Usage

After activation, a search field appears automatically:

- in the product editor (**Products → Add New / Edit**) above the category and brand lists,
- on the products list in **Quick Edit** and **Bulk Edit**.

The search ignores upper/lower case as well as umlauts and accents. **"Show selected only"** can be combined with the search. Press `Esc` or clear the field to return the list to its original state.

## For developers

<details>
<summary><strong>Plugin structure</strong></summary>

```
taxofind-product-category-search/
├── taxofind-product-category-search.php       # Plugin header, constants, WooCommerce compatibility
├── includes/
│   └── class-wacs-category-search.php          # Loads assets in the product editor and the products list
├── assets/
│   └── admin-category-search.js                # Search logic (index, filter, keyboard, Quick/Bulk Edit)
├── readme.txt                                  # WordPress.org plugin description
└── .wordpress-org/                             # Icon, banner, screenshots for the WP.org directory (not in the ZIP)
```

</details>

<details>
<summary><strong>Creating a release</strong></summary>

Bump these in sync and push to `main`:

- `Version` in the plugin header and the `WACS_VERSION` constant
- `Stable tag` and changelog in `readme.txt`
- The version badge in this `README.md`

The **Auto Release** workflow then creates the tag, the GitHub release (notes taken from the changelog) and a clean distribution ZIP.

</details>

## License

GPL-2.0-or-later – see [gnu.org/licenses/gpl-2.0.html](https://www.gnu.org/licenses/gpl-2.0.html).

Developed by [Pulacha Labs](https://pulacha-labs.ch/en/) · [@simurech](https://github.com/simurech)
