name: Build Unsigned IPA

on:
  workflow_dispatch:
  push:
    branches: [ main, master ]

jobs:
  build:
    runs-on: macos-15
    steps:
      - uses: actions/checkout@v4

      - name: Unzip source
        run: |
          for f in *.zip; do
            [ -e "$f" ] || continue
            echo "Unzipping $f"
            unzip -q -o "$f"
          done
          PROJ_DIR=$(dirname "$(find . -name 'project.yml' | head -n 1)")
          echo "PROJ_DIR=$PROJ_DIR" >> $GITHUB_ENV
          ls -la "$PROJ_DIR"

      - name: Install XcodeGen
        run: brew install xcodegen

      - name: Generate Xcode Project
        working-directory: ${{ env.PROJ_DIR }}
        run: xcodegen generate

      - name: Build Archive (Unsigned)
        working-directory: ${{ env.PROJ_DIR }}
        run: |
          xcodebuild archive \
            -project DynamicWall.xcodeproj \
            -scheme DynamicWall \
            -configuration Release \
            -sdk iphoneos \
            -archivePath "$RUNNER_TEMP/DynamicWall.xcarchive" \
            CODE_SIGN_IDENTITY="" \
            CODE_SIGNING_REQUIRED=NO \
            CODE_SIGNING_ALLOWED=NO

      - name: Package IPA
        run: |
          mkdir -p "$RUNNER_TEMP/Payload"
          cp -R "$RUNNER_TEMP/DynamicWall.xcarchive/Products/Applications/"*.app "$RUNNER_TEMP/Payload/"
          cd "$RUNNER_TEMP"
          zip -r DynamicWall-unsigned.ipa Payload/

      - name: Upload Artifact
        uses: actions/upload-artifact@v4
        with:
          name: DynamicWall-ipa
          path: ${{ runner.temp }}/DynamicWall-unsigned.ipa
