# Excel → Column Config JSON Generator

A lightweight browser-based tool to convert Excel (tab-separated) data into **column configuration JSON** for grid/table components.

---

## ✨ Features

- ⚡ Instant conversion of pasted Excel data to JSON.
- 📊 Shows statistics: total fields, visible columns, hidden columns.
- 🧩 Supports `hidden`, `header`, `dataType`, and `field` columns.
- 🗑 Clear input and output easily.
- 📋 Copy JSON to clipboard.
- 🛠 Format or compress JSON output.
- 🎨 Clean, responsive UI for quick data visualization.

---

## 📸 Preview

- **Left Panel:** Paste your Excel data (tab-separated)  
- **Right Panel:** View generated JSON with options to copy, compress, or format

---

## 🚀 Getting Started

### 1. Open the HTML File

Open `excel_to_json_generator_with_compress.html` in your browser.

### 2. Paste Excel Data

- Copy data directly from Excel (Tab-separated)
- Example:


field hidden header dataType
cutTicket FALSE Cut Ticket string
status FALSE Status string
orderDate TRUE Order Date date


### 3. Generate JSON

- Click **Generate JSON** to produce a column configuration object.
- Optional: Use **Compress** or **Format** buttons to adjust JSON output.

### 4. Copy JSON

- Click **Copy JSON** to copy the generated configuration to clipboard.

### 5. Clear Input

- Click **Clear** to reset the tool for new data.

---

## ⚙️ Column Defaults

All generated columns include default properties:

```json
{
  "pinned": false,
  "sortable": true,
  "filterable": true,
  "editable": false,
  "sortingIgnoreCase": true,
  "filteringIgnoreCase": true,
  "headerClasses": "",
  "headerGroupClasses": "",
  "groupable": false,
  "movable": false,
  "resizable": true,
  "searchable": true,
  "selectable": true,
  "disableHiding": false,
  "disablePinning": false,
  "hasSummary": false,
  "width": "150px"
}

These can be customized in your JSON after generation.

💻 Technology Stack
HTML5 + CSS3 + Vanilla JavaScript
No external dependencies
Responsive and lightweight
🛠 License

This project is open-source and free to use for personal and commercial purposes.


This `README.md` is ready to place in your repo alongside `excel_to_json_generator_with_compress.html`.  

I can also create a **combined README** if you want one that covers **both GridSQL-Gen and this Excel JSON tool** for a single repo. Do you want me to do that?