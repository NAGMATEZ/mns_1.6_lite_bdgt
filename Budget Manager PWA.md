# Budget Manager PWA

This is an offline-first Progressive Web App for personal budget management, built with Vanilla HTML, CSS, and JavaScript. It uses IndexedDB via Dexie.js for local data storage, Chart.js for data visualization, and Tesseract.js for on-device OCR.

## Local Testing

To run this application locally, you need a web server. Python's built-in HTTP server is a convenient option:

1. Navigate to the project directory in your terminal:
   ```bash
   cd /home/ubuntu
   ```
2. Start the HTTP server:
   ```bash
   python3 -m http.server 8080
   ```
3. Open your web browser and go to `http://localhost:8080`.

**Note:** The Service Worker will not function correctly if you open `index.html` directly using the `file://` protocol. A local HTTP server is required.

## PWA Installation Steps

### On Chrome (Android/Desktop)

1. Open the application in Chrome (e.g., `http://localhost:8080`).
2. Look for the 
install prompt (usually a small icon in the address bar or a banner at the bottom of the screen).
3. Click/tap the install prompt and follow the instructions to add the app to your Home Screen.

### On Safari (iOS)

1. Open the application in Safari.
2. Tap the **Share** button (the square with an arrow pointing upwards) at the bottom of the screen.
3. Scroll down and select **Add to Home Screen**.
4. Tap **Add** in the top right corner.

## OCR Testing

The OCR feature allows you to scan bank statements or wallet screenshots to automatically extract transaction amounts and dates.

**Recommended Image Format:** PNG or JPG.
**Minimum Resolution:** For best results, ensure the text in the image is clear and readable. Higher resolution images generally yield better OCR accuracy.

To test:
1. Navigate to the "Tranzakciók" (Transactions) view.
2. Click the "OCR Beolvasás" (OCR Scan) button.
3. Upload an image containing financial data.
4. The app will attempt to extract the amount and date based on the selected currency.
5. Review the extracted data and manually adjust if necessary before saving the transaction.

**Supported Currency Regex Patterns:**
- **HUF:** `\d[\d\s]*\s?(Ft|HUF)`
- **EUR:** `€?\s?\d+[.,]\d{2}`
- **USD:** `\$?\s?\d+[.,]\d{2}`
- **Date:** `\d{4}[-./]\d{2}[-./]\d{2}` or `\d{2}[-./]\d{2}[-./]\d{4}`
