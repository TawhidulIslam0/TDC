# TDC Frontend Mobile

![Flutter](https://img.shields.io/badge/Flutter-%2302569B.svg?style=for-the-badge&logo=Flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-%230175C2.svg?style=for-the-badge&logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-%23039BE5.svg?style=for-the-badge&logo=Firebase&logoColor=white)

A rich cross-platform mobile application built with Flutter for the Tech Design Center (TDC) platform. It offers features for online learning, course management, multimedia lesson streaming, interactive exams, secure authentication, and real-time push notifications.

---

## ✨ Features

- **Authentication & Security:** Secure sign-in, sign-up, password recovery, and multi-step OTP verification flows.
- **Course Exploration & Enrollment:** Browse popular and recommended courses across various categories with dedicated detail and enrollment views.
- **My Learning Center:** Track enrolled courses, take exams, and view learning materials.
- **Multimedia Lessons:** Integrated video player and document/PDF viewers for seamless learning.
- **Newsfeed & Announcements:** Stay updated with the latest newsfeeds, notifications, and banners.
- **Profile & Settings:** Customization options including profile updates, password changes, language selection, and privacy settings.
- **Push Notifications:** Integrated with Firebase Cloud Messaging and Awesome Notifications for real-time alerts.

---

## 📚 Tech Stack

- **Framework:** [Flutter](https://flutter.dev/) (v2.18.6 - v3.x)
- **Language:** [Dart](https://dart.dev/)
- **State Management & Routing:** [GetX](https://pub.dev/packages/get)
- **Backend & Notifications:** Firebase (Core, Messaging, Analytics, Storage), Awesome Notifications
- **UI & Helpers:** Flutter ScreenUtil, Cached Network Image, Carousel Slider, Shimmer, Flutter SVG, Syncfusion PDF Viewer, Video Player / YouTube Player

---

## 📁 Project Structure

```text
tdc-flutter-mobile-main/
├── android/                 # Android native configuration and build files
├── ios/                     # iOS native configuration and build files
├── lib/                     
│   ├── controller/          # GetX business logic and controllers
│   ├── core/                # Constants, extensions, themes, and global assets
│   ├── model/               # Data models (courses, users, categories, notifications, etc.)
│   ├── service/             # API integration and service handlers (auth, courses, push notifications)
│   ├── view/                # UI screens and reusable widgets
│   │   ├── screen/          # Feature-specific screens (authentication, home, learning, settings, etc.)
│   │   └── widgets/         # Shared UI components
│   ├── firebase_options.dart# Firebase multi-platform configuration
│   ├── local_constant.dart  # Local storage & locale utilities
│   ├── main.dart            # App entry point and global initialization
│   └── translations.dart    # Localization dictionary
├── test/                    # Widget and unit tests
├── pubspec.yaml             # Project dependencies and asset declarations
└── analysis_options.yaml    # Dart linter configuration
```

---

## 🚀 Installation

### Prerequisites
- [Flutter SDK](https://docs.flutter.dev/get-started/install) installed on your machine.
- Android Studio / Xcode for mobile emulator/simulator environments.

### Steps

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd tdc-flutter-mobile-main
   ```

2. **Install dependencies:**
   ```bash
   flutter pub get
   ```

3. **Configure Firebase:**
   Ensure that valid platform configuration files (`google-services.json` for Android and `firebase_options.dart`) are in place.

4. **Run the application:**
   ```bash
   flutter run
   ```

---

## ▶️ Usage

- **Splash & Onboarding:** Upon launching, the native splash screen loads followed by onboarding or the main dashboard depending on authentication state.
- **Navigation:** Use the bottom navigation / snake navigation bar to toggle between home, learning modules, and settings.
- **Media Playback:** Tap on any course video or attached PDF to launch the embedded media and document viewers.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check out the issues page or submit a pull request.

---

## 📝 License

No license file was detected in this project repository.