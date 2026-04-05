# UXRateSDK

AI-powered in-app survey SDK for **iOS** and **Android**. Embed conversational surveys into your app with a single line of code.

## Platform Support

**Native SDKs**

| Platform | Language | Min Version | Notes |
|----------|----------|-------------|-------|
| iOS | Swift 5.9+ | iOS 17.0+ | SwiftUI & UIKit supported |
| Android | Kotlin 2.1+ | API 24 (Android 7.0+) | Jetpack Compose & Activities supported |

**Cross-platform SDKs**

| Platform | Language | iOS | Android |
|----------|----------|-----|---------|
| Flutter | Dart 3.0+ | iOS 17.0+ | API 24 (Android 7.0+) |
| React Native | TypeScript | iOS 17.0+ | API 24 (Android 7.0+) |

## Overview

UXRate lets you run AI-powered conversational surveys inside your mobile app. Instead of static forms, users have a natural conversation with an AI interviewer that adapts follow-up questions based on responses.

**Key features:**
- **Targeted triggering** — show surveys on specific screens, after events, or to user segments
- **Session replay** — record user sessions with configurable quality (1-3 fps, auto-adapts to connection speed)
- **Event tracking** — track custom events and screen views alongside survey responses
- **Zero external dependencies** — uses only platform-native APIs

## Getting Your API Key

1. Sign in to the [UXRate Dashboard](https://app.uxrate.com)
2. Navigate to your application
3. Go to the **API Key** tab
4. Copy your API key (starts with `uxr_`)

Use this key when calling `configure()` in your app. Each application has its own API key. Keep your key private — do not commit it to public repositories.

---

## Documentation

| Platform | Installation | Quick Start | API Reference | Event Tracking | Session Replay |
|----------|-------------|-------------|---------------|----------------|----------------|
| **iOS** | [Installation](iOS-Installation) | [Quick Start](iOS-Quick-Start) | [API Reference](iOS-API-Reference) | [Event Tracking](iOS-Event-Tracking) | [Session Replay](iOS-Session-Replay) |
| **Android** | [Installation](Android-Installation) | [Quick Start](Android-Quick-Start) | [API Reference](Android-API-Reference) | [Event Tracking](Android-Event-Tracking) | [Session Replay](Android-Session-Replay) |
| **Flutter** | [Installation](Flutter-Installation) | [Quick Start](Flutter-Quick-Start) | [API Reference](Flutter-API-Reference) | [Event Tracking](Flutter-Event-Tracking) | [Session Replay](Flutter-Session-Replay) |
| **React Native** | [Installation](React-Native-Installation) | [Quick Start](React-Native-Quick-Start) | [API Reference](React-Native-API-Reference) | [Event Tracking](React-Native-Event-Tracking) | [Session Replay](React-Native-Session-Replay) |
