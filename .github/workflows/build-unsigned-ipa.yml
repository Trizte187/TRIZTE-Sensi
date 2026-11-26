name: Build Sensi Trizte unsigned IPA

on:
  workflow_dispatch:
  push:
    branches: [main]
    paths:
      - 'Sensi-Trizte-interface-source.zip'
      - '.github/workflows/build-unsigned-ipa.yml'

permissions:
  contents: read

jobs:
  build:
    runs-on: macos-15
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Extract updated source
        run: |
          test -f Sensi-Trizte-interface-source.zip
          unzip -q Sensi-Trizte-interface-source.zip -d "$RUNNER_TEMP/source"
          echo "SOURCE_DIR=$RUNNER_TEMP/source/3106-main" >> "$GITHUB_ENV"

      - name: Build unsigned iOS app
        run: |
          cd "$SOURCE_DIR"
          xcodebuild -version
          xcodebuild -list -project ThreeOneOSSix.xcodeproj
          xcodebuild \
            -project ThreeOneOSSix.xcodeproj \
            -scheme 3106 \
            -configuration Release \
            -sdk iphoneos \
            -derivedDataPath "$RUNNER_TEMP/DerivedData" \
            CODE_SIGNING_ALLOWED=NO \
            CODE_SIGNING_REQUIRED=NO \
            CODE_SIGN_IDENTITY="" \
            build

      - name: Package unsigned IPA
        run: |
          APP="$RUNNER_TEMP/DerivedData/Build/Products/Release-iphoneos/3106.app"
          test -d "$APP"
          /usr/libexec/PlistBuddy -c 'Print :CFBundleDisplayName' "$APP/Info.plist" | grep -Fx 'Sensi Trizte'
          VERSION=$(/usr/libexec/PlistBuddy -c 'Print :CFBundleShortVersionString' "$APP/Info.plist")
          BUILD=$(/usr/libexec/PlistBuddy -c 'Print :CFBundleVersion' "$APP/Info.plist")
          mkdir -p "$RUNNER_TEMP/ipa/Payload"
          cp -R "$APP" "$RUNNER_TEMP/ipa/Payload/"
          IPA="Sensi-Trizte-${VERSION}-${BUILD}-unsigned.ipa"
          (cd "$RUNNER_TEMP/ipa" && /usr/bin/zip -qry "$GITHUB_WORKSPACE/$IPA" Payload)
          /usr/bin/unzip -t "$IPA"

      - name: Upload unsigned IPA artifact
        uses: actions/upload-artifact@v4
        with:
          name: Sensi-Trizte-unsigned-IPA
          path: Sensi-Trizte-*-unsigned.ipa
          if-no-files-found: error
          retention-days: 14
