# Payment Data Analysis

A web-based Excel transaction analyzer and reporting tool built with HTML, CSS, JavaScript, and Python.

**Status:** Available (client-side web UI + Python analysis script `analyze.py`)

## Key Capabilities

- **Excel File Upload & Parsing** (`index.html`, `script.js`): Drag-and-drop `.xlsx` / `.xls` transaction upload with CSV export and print report actions.
- **Themeable Dashboard** (`styles.css`, `script.js`): Light/dark theme toggle and interactive report rendering.
- **Python Analysis Script** (`analyze.py`): Companion Python script for transaction data analysis.

## Architecture

```mermaid
flowchart LR
    Excel[".xlsx / .xls Transaction File"] --> UI["Web UI (index.html + script.js + styles.css)"]
    UI --> Export["CSV Export & Print Report"]
    Excel --> Py["Python Analyzer (analyze.py)"]
```

## Quick Start

### Web Interface
Open `index.html` in a modern browser and upload an `.xlsx` or `.xls` file.

### Python Script
```bash
python analyze.py
```

## Tech Stack
- HTML5, CSS3, JavaScript, Python 3.

## License
No license file is currently present in this repository.