# Farmora Android Downloads — v0.9.4

flutter pub get
flutter analyze
flutter test
flutter build apk --release

# Rename generated APK
cp build/app/outputs/flutter-apk/app-release.apk farmora.apk

# Create GitHub release
gh release create v0.9.4 farmora.apk \
  --repo Magatijoel9620/farmora-downloads \
  --title "Farmora v0.9.4" \
  --notes "Farmora v0.9.4 — UI/UX improvements, refinements and bug fixes."


# Confirm 
gh release view v0.9.4 \
  --repo Magatijoel9620/farmora-downloads \
  --json name,tagName,url,assets
