# نور القرآن | Noor Quran

A native Android and iOS Quran companion with an Arabic-first interface, a full-screen mushaf reader, selected-ayah playback, saved ayat, and microphone-based memorization practice.

## Features

- Arabic interface by default, with an English language option.
- Mushaf reading with surah and juz navigation, Arabic page layout, optional translation, and adjustable Quran font size.
- Reciter choices: Mishary Alafasy, Abdul Basit, Abdulrahman Al-Sudais, and Mahmoud Khalil Al-Husary.
- Theme choices: emerald and gold, night, blue, and light.
- Memorization mode hides the current ayah. The user recites into the microphone; if the device speech recognizer's Arabic transcript matches the ayah closely enough, the app reveals it. Otherwise it stays hidden for another attempt.
- Personal bookmarks and a daily reading goal.
- Noor Quran app name and custom icon for PWA, Android, and iOS builds.

Quran text and translations load from AlQuran Cloud. Recitation audio loads from the Islamic Network CDN. Reading and saved ayat are kept on device, but the first full Quran load needs an internet connection.

Speech recognition is provided by the operating system. It is an approximate transcript comparison, not tajweed, makhraj, or formal recitation certification. Recognition availability and transcript quality vary by device and Arabic locale. The Android and iOS apps request microphone and speech recognition permission only for memorization mode.

## Android APK

The **Noor Quran Android APK** workflow builds a debug APK and attaches the `.apk` directly to a GitHub Release. Download it from [latest Noor Quran release](https://github.com/KpLr0/Fil-/releases/latest) or use the direct file link: `https://github.com/KpLr0/Fil-/releases/latest/download/noor-quran.apk`. You can also download the archived Actions artifact, but it is a ZIP that must be extracted first.

## iOS IPA

The **Noor Quran iOS IPA** workflow builds an unsigned IPA package when Apple signing assets are not configured. That package is not installable on an iPhone until signed.

For a signed App Store IPA, configure these GitHub Actions repository secrets:

- `IOS_CERTIFICATE_P12_BASE64`: base64-encoded Apple distribution certificate
- `IOS_CERTIFICATE_PASSWORD`: certificate password
- `IOS_PROVISIONING_PROFILE_BASE64`: App Store profile for bundle ID `com.noor.quran`
- `IOS_TEAM_ID`: Apple Developer team ID

The profile name expected by the current export step is **Noor Quran AppStore**. The iOS workflow also adds the microphone and speech recognition permission explanations to the generated native app.

