# Privacy Policy

Effective date: April 24, 2026

Gallery Privacy Mask Protect helps you find and redact private information in screenshots and images. This policy explains what the app accesses, what it stores, and how privacy features work.

## Summary

- Image scanning and redaction are designed to run on your device.
- The app does not upload your screenshots or photos for scanning or redaction.
- The app does not sell personal data or use an account system.
- The app displays ads through Google AdMob.
- Optional auto-redaction can overwrite newly added images only when you enable overwrite behavior.
- The optional OpenAI privacy-filter model is downloaded to your device and used locally when enabled.

## Information the app accesses

The app may access:

- Photos and screenshots you allow through Android photo/media permissions.
- Images you share directly into the app from another app.
- Basic image metadata from Android MediaStore, such as display name, size, folder name, and modified date, so the gallery can be shown and sorted.
- Text, face, barcode, QR code, and privacy-detection results created while scanning an image.
- App settings, such as privacy mode, redaction style, face detection, barcode detection, metadata stripping, overwrite behavior, auto-redaction, and local model preferences.
- Advertising identifiers and ad interaction signals used by Google AdMob to load, measure, and protect ads from abuse, subject to Google's policies and user device settings.

## How the app uses this information

The app uses allowed images and scan results to:

- Show your image gallery inside the app.
- Detect possible private information, including names, phone numbers, emails, addresses, IDs, cards, faces, barcodes, QR codes, dates, and secrets.
- Let you preview, edit, protect, export, restore, and rescan protected images.
- Automatically protect newly added images if you enable both overwrite behavior and auto-redaction.
- Keep scan status and recent protected items available inside the app.

## On-device processing

Gallery Privacy Mask Protect uses local processing for privacy detection and redaction. OCR, face detection, barcode detection, rule-based detection, and the optional privacy-filter model are intended to run on the device. Your images are not sent to a remote server by the app for scanning or redaction.

The app uses Google ML Kit on-device APIs for OCR, face, and barcode detection. The app uses those APIs locally and does not intentionally send your image content to Google for OCR or redaction.

## Optional model download

If you choose to download the OpenAI privacy-filter model, the app uses the internet permission to download model files into app-private storage. The current model files are downloaded from Hugging Face URLs for the OpenAI privacy-filter model.

Downloading model files can expose normal network information, such as your IP address, to the model hosting provider. The app does not send your photos, screenshots, OCR text, or redaction results as part of that model download.

You can remove downloaded model files from Settings.

## Advertising

The app uses Google AdMob to show ads, including native ads in the image list and rewarded interstitial ads during some export or batch-processing flows. AdMob may collect or use device information, advertising identifiers, approximate location derived from network information, ad performance data, and interaction signals to deliver, measure, limit, and protect ads.

The app does not send your screenshots, photos, OCR text, scan results, or redaction results to AdMob for ad targeting. AdMob receives ad requests and standard ad-related signals required by the Google Mobile Ads SDK.

## Local storage

The app stores some data locally on your device:

- App settings in private app preferences.
- Scan cache in private app preferences, so previously scanned images do not need to be scanned again unnecessarily.
- Processed image records in private app preferences.
- Private editor source copies for restore/recent flows when needed.
- Downloaded privacy model files in app-private storage, if you choose to download them.
- Protected image exports in your device gallery when you save or export them.

The app disables Android cloud backup for its private files and preferences. Data may still remain in exported images saved to your gallery until you delete those files.

## Exporting and restoring images

Protected exports are saved as PNG files through Android MediaStore. By default, exports are saved under `Pictures/Gallery Privacy Mask Protect` when the app creates a new protected image.

If you enable overwrite behavior and Android grants write access, the app can save the protected result back to the original gallery item. In that flow, the app may keep a private copy of the original source so you can restore it later.

If you enable auto-redaction for new images, the app can scan newly added gallery images and overwrite them with protected versions after Android grants write access. Auto-redaction is disabled unless overwrite behavior is enabled.

The metadata stripping setting is intended to avoid carrying over original EXIF metadata, such as location metadata, when exporting protected PNG files.

## Sharing

The app can receive images shared from other apps. Shared images are processed using the same local privacy workflow. The app does not share protected images with another app unless you choose to export, save, or share them through Android.

## Data sharing

The app does not sell your personal data. The app does not include an account system or app-owned analytics based on the current project implementation.

The app may contact external servers for optional model downloads, Google AdMob ads, or normal platform/library behavior required by Android and Google ML Kit. The app does not intentionally upload your images or detection results.

## Your controls

You can:

- Revoke photo/media permissions in Android Settings.
- Use Android selected-photo access where available.
- Turn detection options on or off in Settings.
- Turn overwrite behavior and auto-redaction on or off in Settings.
- Remove the downloaded privacy model in Settings.
- Reset or limit your advertising ID in Android settings where supported.
- Delete exported protected images from your gallery.
- Clear app data or uninstall the app to remove private app storage.

## Children

The app is not directed to children. It is a utility for processing screenshots and images on a device.

## Security

The app uses Android app-private storage for settings, scan cache, restore sources, and downloaded model files. No app can guarantee perfect security, so avoid processing images you do not want stored on the device.

## Changes to this policy

This policy may be updated when app behavior changes. The effective date above will be updated when changes are made.

## Contact

For privacy questions, contact the developer using the support email listed on the app's Google Play Store page.
