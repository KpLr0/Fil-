# Quran Companion

A mobile-first Quran reader and memorization companion with an original visual design. Features include surah browsing, Arabic text with English translation, English search, recitation audio, local saved ayat, daily reading goals, and guided ayah-by-ayah practice.

Quran text and translation load from AlQuran Cloud; recitation audio uses the Islamic Network CDN. An internet connection is required for fresh text, search, and audio. App shell and saved passages are cached or stored on the device.

## Android APK

Open **Actions → Quran Android APK → Run workflow**. Download the `quran-companion-android-apk` artifact when it finishes. It is a debug APK suitable for installation on a test device.

## iOS IPA

Open **Actions → Quran iOS IPA → Run workflow**. The workflow now builds an IPA package even when Apple signing secrets are absent. Without signing assets, the artifact is **unsigned and cannot be installed on an iPhone**.

To build a signed IPA for App Store distribution, add these repository Actions secrets:

- `IOS_CERTIFICATE_P12_BASE64`: base64-encoded Apple distribution certificate
- `IOS_CERTIFICATE_PASSWORD`: certificate password
- `IOS_PROVISIONING_PROFILE_BASE64`: base64-encoded App Store provisioning profile for `com.fil.qurancompanion`
- `IOS_TEAM_ID`: Apple Developer team ID

The provisioning profile must use the name **Quran Companion AppStore** to match the export configuration. Run the workflow again after adding the secrets to produce a signed IPA.

## Recitation scoring

Practice currently supports listening, revealing, and stepping through ayat. Automated tajweed or recitation scoring needs a speech recognition service and credentials; the app does not claim to score recitations.
