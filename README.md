<p align="center">
  <img src="banner.svg" alt="RateBook Banner" width="100%"/>
</p>

# RateBook

**Inventory Management App for Indian Shopkeepers**

A simple, powerful Android app designed for small shop owners in India to manage their product inventory with ease. Features multi-language search (Hindi/English/Hinglish), photo support, and easy data backup via ZIP export.

---

A visual walkthrough of the app.

<table align="center">
  <tr>
    <td width="33%" align="center"><img src="assets/01_product_list.png" width="230" alt="Product List"/><br/><sub>Product list with search & sort</sub></td>
    <td width="33%" align="center"><img src="assets/02_nav_drawer.png" width="230" alt="Navigation Drawer"/><br/><sub>Navigation drawer</sub></td>
    <td width="33%" align="center"><img src="assets/03_categories.png" width="230" alt="Categories"/><br/><sub>Manage categories</sub></td>
  </tr>
  <tr>
    <td width="33%" align="center"><img src="assets/04_units.png" width="230" alt="Units"/><br/><sub>Bilingual measurement units</sub></td>
    <td width="33%" align="center"><img src="assets/05_settings.png" width="230" alt="Settings"/><br/><sub>Backup & restore</sub></td>
    <td width="33%" align="center"><img src="assets/06_add_product.png" width="230" alt="Add Product"/><br/><sub>Add a product</sub></td>
  </tr>
</table>

---

## Features

### Product Management
- **Add/Edit/Delete Products** - Full CRUD operations with intuitive UI
- **Photo Support** - Capture from camera or select from gallery
- **Auto-generated SKU** - Format: `CAT-YYYYMM-NNNN` (e.g., `GUT-202602-0001`)
- **Cost & Selling Price** - Track both prices in INR

### Data Backup & Restore
- **ZIP Export** - Complete backup including all data and photos
- **Save to Device** - Save backup file directly to phone storage
- **Share Backup** - Send via WhatsApp, Email, or any app
- **Import Backup** - Restore data on any device

---

## Technical Details

### Architecture
- **MVVM Pattern** - Clean separation of concerns
- **Room Database** - Local SQLite storage with type-safe queries
- **Kotlin Coroutines** - Asynchronous operations
- **StateFlow** - Reactive UI updates
- **Material 3** - Modern Android design system

### Database Schema

```
products
├── id (PK)
├── sku (UNIQUE) - Auto-generated
├── name
├── name_normalized - For search
├── cost_price
├── selling_price
├── category_id (FK)
├── measurement_unit_id (FK)
├── notes
├── photo_path
├── created_at
└── updated_at

categories
├── id 
├── name (UNIQUE)
├── name_normalized
├── display_order
└── created_at

measurement_units
├── id (PK)
├── code (UNIQUE)
├── name
├── symbol
├── display_order
└── created_at
```

### Backup Format

```
ratebook_backup_YYYYMMDD_HHMMSS.zip
├── manifest.json
├── data/
│   ├── products.json
│   ├── categories.json
│   └── measurement_units.json
└── photos/
    └── YYYY/MM/
        └── product_*.jpg
```

---

## Requirements

- Android 7.0 (API 24) or higher
- ~50 MB storage space
- Camera permission (for product photos)
- Storage permission (for backup export)

---

## Tech Stack

| Component | Technology |
|-----------|------------|
| Language | Kotlin |
| UI | Material 3 Components |
| Database | Room (SQLite) |
| Async | Kotlin Coroutines |
| Image Loading | Coil |
| Serialization | Kotlinx Serialization |
| Navigation | Jetpack Navigation Component |

---

