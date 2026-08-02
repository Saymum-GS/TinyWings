# TinyWings: Senior Reviewer & Presentation Study Note
**Prepared by:** Laboni (AI Senior Flutter Reviewer)
**Topic:** Core Features Analysis - Auth, Home, Organizations, and Contributors

---

## 🚀 1. Overview & Tech Stack
TinyWings is a humanitarian platform built with **Flutter** for cross-platform support (Web/Android/iOS) and **Firebase** as the backend. It uses a **Feature-First Architecture**, ensuring that each capability (Auth, Home, Organizations) is isolated and maintainable.

### Core Technologies:
*   **Language:** Dart
*   **State Management:** Riverpod (`flutter_riverpod`)
*   **Navigation:** GoRouter (`go_router`)
*   **Backend:** Firebase (Authentication, Cloud Firestore, Realtime Database)
*   **Theming:** Custom `AppTheme` with glassmorphism and modern gradients.
*   **Localization:** Built-in `AppLocalization` supporting English and Bengali.

---

## 🔑 2. Authentication (Login & Registration)

### A. Login Feature
*   **File:** `lib/features/auth/pages/login_page.dart`
*   **State Management:** `ConsumerStatefulWidget` using `authRepositoryProvider`.
*   **Flow:** 
    1.  User enters Email/Password.
    2.  `_handleLogin()` calls `authRepository.signInWithEmailAndPassword()`.
    3.  On success, `ref.invalidate(userProfileProvider)` is called to clear cached user data.
    4.  Navigation: `context.go('/home')`.
*   **Validation:** 
    *   Basic empty check for email and password.
*   **Important Method:** `_handleLogin()`

### B. Registration Feature
*   **File:** `lib/features/auth/pages/register_page.dart`
*   **State Management:** `ConsumerStatefulWidget` using `authRepositoryProvider` and `userRepositoryProvider`.
*   **Flow:**
    1.  User enters Name, Email, Phone, and Password.
    2.  Calls `authRepository.createUserWithEmailAndPassword()`.
    3.  **Crucial Step:** Immediately calls `userRepository.saveUserProfile(userModel)` to store secondary user data (Name, Phone, Role) in Firestore/Realtime DB.
    4.  Calls `userRepository.setUserPhoneMapping()` for phone-based lookups.
    5.  Navigation: `context.go('/home')`.
*   **Validation:**
    *   **Email:** Regex `r'^[^@]+@[^@]+\.[^@]+'` check.
    *   **Password:** Minimum 6 characters.
    *   **Confirm Password:** Must match password.
*   **Important Method:** `_handleRegister()`

---

## 🏠 3. Home Page Interface (Dashboard)
*   **File:** `lib/features/home/pages/home_page.dart`
*   **Design Philosophy:** Minimalist container-based design with glassmorphism.
*   **Key UI Components:**
    *   `HomeBackground`: Uses `BackdropFilter` and `ImageFilter.blur` for a modern look.
    *   `DashboardView`: The main content container.
*   **Core Sections:**
    1.  **Welcome Header:** Greets user using `userProfileProvider`.
    2.  **Quick Actions:** 4 Icons (Donate, Social, Board, Needs) for fast navigation.
    3.  **Impact Section:** Displays real-time stats (Children Supported, Total Contribution) via `userImpactProvider`.
    4.  **Top Contributors:** Shows the top 3 donors from `leaderboardProvider`.
    5.  **Featured Organizations:** Lists verified organizations with an `isFeatured` flag.
*   **Navigation:** Uses `context.push()` for sub-pages and `context.go()` for bottom-nav switches.

---

## 🏢 4. Organizations Module
*   **Files:** 
    *   `lib/features/organizations/pages/organizations_page.dart` (Listing)
    *   `lib/features/organizations/pages/organization_details_page.dart` (Details)
    *   `lib/features/organizations/providers/organization_providers.dart` (Logic)
*   **Mechanism:**
    *   **Streaming:** Uses `StreamProvider` to listen for real-time changes in the database.
    *   **Filtering:** Admin users see all organizations; regular users only see those with `VerificationStatus.verified`.
    *   **Search:** `filteredOrganizationsProvider` filters the list by name, location, or description in real-time as the user types.
*   **Logic Block:** `OrganizationActions` class handles saving, deleting, and updating verification status.

---

## 🏆 5. Top Contributors Section
*   **File:** `lib/features/donations/providers/leaderboard_providers.dart`
*   **Data Aggregation:**
    *   Combines data from three repositories: `UserRepository`, `DonationRepository`, and `SponsorshipRepository`.
    *   **Calculation:** `TotalAmount = DonationAmount + SponsorshipAmount`.
*   **Privacy Logic:** 
    *   Checks `user.isAnonymous`. If true, the name is masked as "Anonymous Donor X" unless the viewer is that specific user.
*   **UI Widget:** `PremiumLeaderboardCard` (reusable component).

---

## 🔄 6. Data & State Flow (The "Big Picture")

1.  **Repository Layer:** (`auth_repository.dart`, `user_repository.dart`) - Communicates with Firebase.
2.  **Provider Layer:** (`user_providers.dart`, `organization_providers.dart`) - Listens to repositories (Stream/Future) and provides data to UI.
3.  **UI Layer:** (`HomePage`, `OrganizationsPage`) - Watches providers via `ref.watch()`. When data changes in Firebase, the UI updates automatically.

---

## 🛠️ 7. Key Reusable Widgets
| Widget | Purpose | File Path |
| :--- | :--- | :--- |
| `AppCard` | Unified container with blur/border | `lib/core/widgets/app_card.dart` |
| `AppButton` | Themed button with primary/secondary styles | `lib/core/widgets/app_button.dart` |
| `AppImage` | Cached images with error handling | `lib/core/widgets/app_image.dart` |
| `PremiumLeaderboardCard` | High-quality rank card for donors | `lib/features/donations/widgets/premium_leaderboard_card.dart` |

---

## 💡 8. Likely Viva Questions & Answers

**Q1: How does the app handle real-time updates for organizations?**
*   **A:** We use `StreamProvider` in Riverpod. It listens to a database stream. Any change on the server is automatically pushed to the app, and the UI re-renders because it is "watching" that provider.

**Q2: What is the benefit of `ref.invalidate()` after login?**
*   **A:** It forces the provider to re-fetch data. After login, we need to clear the previous session state and get the new user's profile and impact stats immediately.

**Q3: How do you ensure user privacy in the leaderboard?**
*   **A:** The `LeaderboardEntry` logic checks the `isAnonymous` flag from the `UserModel`. If true, we programmatically change the `displayName` to "Anonymous" before the data even reaches the UI widget.

**Q4: Why use GoRouter instead of standard Navigator?**
*   **A:** GoRouter is URL-based, which is essential for Flutter Web deep linking. It also allows us to define routes cleanly in a central `app_router.dart` file.

**Q5: How is the "Impact" data calculated?**
*   **A:** It's aggregated in `user_impact_providers.dart`. It sums up all verified donations and active sponsorships linked to the current user's UID.

---

### ⭐ Top 3 Files to Remember:
1.  **`lib/features/home/pages/home_page.dart`** (The UI hub)
2.  **`lib/features/auth/pages/register_page.dart`** (Complex logic: Auth + DB creation)
3.  **`lib/features/donations/providers/leaderboard_providers.dart`** (Complex data aggregation)
