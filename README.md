# TinyWings 🦋

## Professional Project Summary
**TinyWings** is a modern, visually stunning humanitarian platform designed to bridge the gap between NGOs, passionate contributors, and communities in need. Built on a strictly enforced **Feature-First Architecture**, TinyWings connects diverse organizations through a beautifully themed, cross-platform experience that leverages glassmorphism, vibrant gradients, and ultra-smooth micro-animations. 

## Problem the Project Solves
Many humanitarian and NGO platforms suffer from monolithic codebases and outdated, uninspiring user interfaces that fail to engage modern volunteers. TinyWings solves both problems: structurally, it isolates core capabilities into highly maintainable modules to speed up feature development; aesthetically, it delivers a premium, highly engaging UI that actively encourages contributor participation and retention.

## Main Features
- **Feature-First Architecture**: Highly maintainable, isolated modules for Auth, Home, and Organizations, ensuring the codebase scales effortlessly.
- **Dedicated Workflows**: Separate, tailored experiences for NGOs managing campaigns and individual contributors tracking their volunteering hours.
- **Modern Premium Theming**: Custom `AppTheme` utilizing cutting-edge glassmorphism, vibrant gradients, and fluid routing transitions.
- **Cross-Platform Compatibility**: Fully responsive and optimized for Web, Android, and iOS deployments.

## Technology Stack
- **Framework**: [Flutter](https://flutter.dev)
- **State Management**: [Riverpod](https://riverpod.dev) (`flutter_riverpod`)
- **Navigation**: [GoRouter](https://pub.dev/packages/go_router)
- **Backend Services**: Firebase 
  - *Authentication*
  - *Cloud Firestore*
  - *Realtime Database*

## Architecture & Approach
By enforcing a Feature-First Architecture, TinyWings ensures that UI, application logic, and data layers are encapsulated within their respective feature folders. This modularity reduces technical debt and allows new features to be developed in complete isolation, powered by Riverpod for predictable state management.

## Setup & Installation Instructions

### Prerequisites
- Flutter SDK (latest stable)
- Firebase CLI (if modifying backend rules)

### Local Setup
1. Clone the repository and navigate into the `TinyWings` directory.
2. Install the necessary dependencies:
   ```bash
   flutter pub get
   ```

## Usage Instructions
Run the application locally in your browser to experience the web-optimized glassmorphism UI:
```bash
flutter run -d chrome
```

## Available Scripts
- `flutter analyze`: Validates the codebase against strict linting rules.
- `flutter build web`: Compiles the optimized production bundle for Firebase Hosting.

## Demo Accounts
Test the platform features with these locally seeded accounts:
- **NGO Admin**: `ngo@TinyWings.local` / `admin123`
- **Contributor**: `volunteer@TinyWings.local` / `help123`

## Future Improvements
- Gamification mechanics (badges and leaderboards) to further drive contributor engagement.
- Advanced geographic mapping to visualize active campaigns globally.

## 👨‍💻 Portfolio Information
- **Author**: Md Golam Sharoar Saymum
-
