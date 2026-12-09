name: Build DeskOS APK & AAB

on:
  push:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - name: Prepare Keystore
        run: |
          chmod +x gradlew || true
          if [ ! -f debug.keystore ]; then
            if [ -f debug.keystore.base64 ]; then
              base64 -d debug.keystore.base64 > debug.keystore
            else
              keytool -genkeypair -v -keystore debug.keystore -storepass android -alias androiddebugkey -keypass android -keyalg RSA -keysize 2048 -validity 10000 -dname "CN=Android Debug,O=Android,C=US"
            fi
          fi
      - uses: gradle/actions/setup-gradle@v4
      - name: Build APK & AAB
        run: ./gradlew :app:assembleDebug :app:bundleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: DeskOS-debug-apk
          path: app/build/outputs/apk/debug/app-debug.apk
      - uses: actions/upload-artifact@v4
        with:
          name: DeskOS-debug-aab
          path: app/build/outputs/bundle/debug/app-debug.aab
