OpenDot Solutions Mobile App
A lightweight Flutter-based mobile application that embeds the OpenDot Solutions online shop using a secure and optimized WebView experience. The app provides seamless web navigation, loading feedback, and native Android back-button support.

📱 Overview
This application wraps the OpenDot Solutions Shop website inside a Flutter WebView, allowing users to browse the store as a native mobile app while preserving the full web functionality.

Target URL:
https://www.opendotsolutions.com/shop

✨ Features

🌐 Embedded WebView using webview_flutter

⚡ Real-time loading indicator (LinearProgressIndicator)

🔙 Android back-button navigation support

🧠 Custom mobile user agent for optimal rendering

🔓 Unrestricted JavaScript support

🎨 Transparent background with safe-area handling

🛡️ Error logging for WebView resource issues

🧩 Tech Stack

Framework: Flutter

Language: Dart

WebView Package: webview_flutter

Platform Support: Android (iOS compatible with minimal configuration)

🚀 Getting Started
Prerequisites

Flutter SDK (latest stable)

Android Studio or VS Code

Android device or emulator

Installation

Clone the repository:

git clone https://github.com/Addition1905/opendotsolution_app_mobile.git

Navigate into the project directory:

cd opendotsolution_app_mobile
Install dependencies:
flutter pub get
Run the app:
flutter run

🧠 App Behavior Details
The app displays a progress bar while web content loads.
The Android back button navigates backward within the WebView instead of closing the app.
If no navigation history exists, the app exits normally.
JavaScript is enabled to support modern web functionality.

📂 Main Entry Point
lib/main.dart

This file initializes Flutter bindings, configures the WebView controller, and manages navigation and loading state.

🔐 Permissions
Ensure the following permissions are set in AndroidManifest.xml:
<uses-permission android:name="android.permission.INTERNET" />

📄 License

This project is proprietary and owned by OpenDot Solutions.
Unauthorized distribution or modification is not permitted unless explicitly approved.

👤 Author
OpenDot Solutions
Mobile Application Team
