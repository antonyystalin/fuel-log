# Fuel Log

## Features
- Opens on Fuel Entry by default; Analytics is a separate tab.
- Vehicle type dropdown: Bike (RE, Activa, Dio) or Car (WR-V).
- Upload fuel receipt and odometer photos separately.
- Attempts OCR extraction of litres, price per litre, total amount and odometer.
- Extracted values remain editable; user must press Confirm & save entry.
- Analytics shows vehicle-wise estimated mileage and fuel history.
- Data is stored locally in the browser on the device.

## OCR note
The app uses Tesseract.js from a CDN, so the first OCR scan requires an internet connection. OCR is approximate and depends on image clarity and receipt layout. Always verify the values before confirming. If OCR cannot read a value, enter it manually.

## Install on iPhone
1. Host the contents of this folder on an HTTPS static host (for example GitHub Pages or Netlify).
2. Open the HTTPS URL in Safari.
3. Tap Share -> Add to Home Screen.
4. Open Fuel Log from the Home Screen.

No Mac or App Store submission is required for this PWA.

## Data
Records are stored in Safari's local browser storage on this device. Clearing website data can erase them. Keep your own backup; a future version can add CSV export/import.
