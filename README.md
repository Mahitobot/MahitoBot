# MahitoBot Android App — v0.3.0 UI milestone

This source project updates the Android WebView app shell with an Edition & Destination selector.

## Included in this milestone
- Java Edition / Bedrock Edition selector.
- Destination selector for public/private servers, single-player worlds, friends' LAN worlds, and Bedrock Realms.
- Contextual fields for server IP/port, LAN host/port, and Realm details.
- Java/Bedrock default port hints (25565 / 19132).
- Compatibility notes explaining LAN reachability, Realm authentication, and server bot restrictions.
- Android WebView dashboard and GitHub Actions debug-APK workflow.

## Important: what is NOT implemented
This is still a UI/source milestone, **not a working standalone Minecraft bot APK**.
- No Java bot engine is embedded in the Android app.
- No Bedrock protocol engine is embedded.
- Join/Disconnect buttons cannot establish a real Minecraft connection until the in-app runtime and edition-specific adapters are integrated.
- Single-player worlds require a reachable LAN/local server endpoint; a save file cannot simply be joined remotely.
- Bedrock Realms require compatible authentication/protocol support and are not implemented.
- The selector exposes all requested destinations, but it does not guarantee every public server, friend world, or Realm can be joined.
- No compiled APK is included in this ZIP.

## Build a debug APK
1. Create a GitHub repository and upload this project.
2. Open the repository's Actions tab.
3. Run **Build MahitoBot Android APK**.
4. Download the `MahitoBot-debug-apk` artifact from the completed run.

Or open the project in Android Studio and run the `app` configuration.

## Device compatibility
The app shell uses minSdk 23 (Android 6.0+), so Android 10 meets the minimum requirement. This does not guarantee Minecraft engine compatibility.

## Next engineering milestone
Integrate a supported Android-side runtime and implement separate Java and Bedrock connection adapters, authentication, lifecycle management, and safe command execution. Test against supported server versions before advertising compatibility.
