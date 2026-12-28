# Stock & Barcode Inventory

Mobile-first PWA απογραφής αποθήκης για Android Chrome.

1. Ανέβασε στο GitHub repo: `index.html`, `manifest.webmanifest`, `sw.js`, `README.md` και `.github/workflows/deploy.yml`.
2. **Settings → Pages → Source:** διάλεξε **GitHub Actions**.
3. Μετά το deploy, άνοιξε το `https://<username>.github.io/<repo>/` στο Chrome.
4. **Κάμερα / HTTPS:** Αν μπλοκαριστεί, πάτα το εικονίδιο ρυθμίσεων στο URL → **Permissions → Camera → Allow**.
5. **Export:** Εξάγει `.xlsx` (φύλλο `Export`) και `.csv` (UTF-8 BOM, `;`) με στήλες `Product ID`, `Product Combinations ID` (κενό), `Όνομα προϊόντος`, `Reference code` (MPN), `Enabled` (`1`), `Ποσότητα` (καταμετρημένη), `Displayed text when in-stock` (`Άμεση παραλαβή`).