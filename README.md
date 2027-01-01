# Smart Label Cropper — iPhone web app starter

## Included in this first version
- Open PDF and image files from the device
- Preview PDF pages and images
- Draw a crop rectangle with touch
- Add selected crops from multiple pages
- Export a print-ready PDF in 4×6, 3×5, or A4 page size
- Processing is performed in the browser; files are not sent to an app server

## Run / host
This is a Progressive Web App (PWA), not a signed native iOS IPA.
1. Create a free GitHub account and a new public repository.
2. Upload `index.html`, `manifest.webmanifest`, and `sw.js` to the repository root.
3. In repository Settings → Pages, deploy from the `main` branch and `/ (root)`.
4. Open the generated HTTPS GitHub Pages URL in Safari on iPhone.
5. Tap Share → Add to Home Screen.

PDF.js and pdf-lib are loaded from public CDNs, so the first load needs internet access. This MVP supports manual cropping. Marketplace-specific automatic detection, invoice separation, courier sorting, SKU picklists, bulk merging and direct Bluetooth printing are not implemented yet.

## Important
The app is an independent utility and is not affiliated with Meesho, Flipkart, Amazon or the Android app developer. Test the generated PDF on a sample label before using it for live dispatch.
