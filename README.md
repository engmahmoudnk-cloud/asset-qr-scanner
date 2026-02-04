# Asset QR Scanner (Option A - Static Web App)

This package lets you scan a QR code on a mobile phone and display the matching asset details from your Excel file.

## Files
- `index.html` : Web app (camera scan + lookup + manual search)
- `assets.json` : Asset dataset (dictionary keyed by FULL UNIQUE ASSET TAG) **you will generate this from Excel**
- `convert_excel_to_assets_json.py` : Converter to create `assets.json` from your Excel
- `assets.sample.json` : Example dataset (for testing)

## Step 1) Convert Excel to assets.json
1. Put your Excel file in the same folder.
2. Run:

```bash
python convert_excel_to_assets_json.py --excel "YourFile.xlsx" --sheet "Sheet1" --out "assets.json"
```

If your column names are different, remap them, example:
```bash
python convert_excel_to_assets_json.py --excel "YourFile.xlsx" --map "FULL UNIQUE ASSET TAG=FULL UNIQUE ASSET TAG" "Qty.=Qty"
```

## Step 2) Host the folder (HTTPS required for camera)
Camera access requires HTTPS. Easy options:
- GitHub Pages (free)
- Cloudflare Pages (free)
- Any company HTTPS web server

Upload these files to the hosting root:
- index.html
- assets.json

Then open the URL on your phone and tap **Start Scan**.

## QR content requirement
Your QR must encode the exact text of **FULL UNIQUE ASSET TAG**.
Example QR text: `WS-ABC-0001`
