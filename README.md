# DocScan – a CamScanner-style Android app

Kotlin + Jetpack Compose app built on Google ML Kit.

## Features
- **Scan + auto-crop** – Google's ML Kit document scanner: live edge detection, auto-capture, perspective correction, manual crop, filters (color / grayscale / B&W), stain & finger removal, import from gallery.
- **Multi-page PDF** – every document is kept as an A4-width PDF; share it or save it anywhere (Downloads, Drive…).
- **OCR** – on-device text recognition (offline, Latin script); copy or share the text.
- **Document library** – search, rename, delete, add pages, reorder pages, delete pages, full-screen page viewer.

Requirements: Android 8.0+ with Google Play services (the scanner UI is provided by Play services; no camera permission is needed by the app).

## Get the APK

### Option A – GitHub (no Android Studio needed)
1. Create a new GitHub repository and upload the contents of this folder (keep the `.github` folder).
2. Open the **Actions** tab → the **Build APK** workflow runs automatically (or click *Run workflow*).
3. When it finishes (~5 min), open the run and download the **DocScan-apk** artifact (a zip containing `app-debug.apk`).

### Option B – Android Studio
1. Open this folder in Android Studio (Ladybug 2024.2 or newer).
2. Let Gradle sync, then *Build → Build App Bundle(s) / APK(s) → Build APK(s)*.
   Output: `app/build/outputs/apk/debug/app-debug.apk`.

### Install on the phone
Copy the APK to the phone, open it, and allow "Install unknown apps" for the app you opened it with.

## Project layout
```
app/src/main/java/com/docscan/app/
  MainActivity.kt          app entry + simple navigation
  AppViewModel.kt          state + operations
  data/DocumentRepository  storage: filesDir/docs/<id>/{meta.json, page_XXXX.jpg, document.pdf, ocr.txt}
  data/PdfBuilder          JPEG pages -> PDF (android.graphics.pdf.PdfDocument)
  data/Ocr                 ML Kit text recognition
  ui/Scanner.kt            ML Kit document scanner launcher
  ui/LibraryScreen.kt      document list
  ui/DocumentScreen.kt     pages grid, share/save/OCR, page viewer
```

## Ideas for v2
Signed release build for the Play Store, cloud backup, password-protected PDFs, more OCR scripts (Chinese, Japanese, Korean, Devanagari models), ID-card mode, watermark/signature.
