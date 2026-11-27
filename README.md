# ReadTest v1.0

A standalone Android diagnostic app for comparing how the Android system renders the exact same Unicode text in:

- `TextView` (read-only)
- `EditText` (editable)

## Purpose

This project isolates the emoji-rendering behavior from the full STE editor. It deliberately uses Android's default typeface and does not include EmojiCompat, a bundled emoji font, syntax-highlighting spans, or editor-specific transformations.

## Test procedure

1. Build and install the APK.
2. Use **Open TXT** to select the same UTF-8 `.txt` file used in the other tests.
3. Inspect the content in **TextView**.
4. Switch to **EditText** and inspect the exact same content.
5. Use **Sample** to restore the built-in Unicode test sample.
6. Capture both screens at the same text section and font size.

Please note whether a sequence is:
- displayed correctly,
- replaced by a square/tofu glyph,
- split into separate emoji,
- missing a variation or skin-tone modifier,
- or visually different between read-only and editable mode.

## Technical details

- Application ID: `com.readtest.emoji`
- Java 17
- Gradle 8.9
- Android Gradle Plugin 8.7.3
- Kotlin 2.0.21
- compileSdk 35
- minSdk 23
- UTF-8 file input

This is a diagnostic test app, not a production text editor. It does not save modified files.

## GitHub Actions

The workflow builds on pushes to all branches (`**`) and supports manual runs using `workflow_dispatch`. The debug APK is uploaded as the `ReadTest_v1.0` artifact.
