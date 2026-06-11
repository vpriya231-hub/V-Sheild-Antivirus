# V-Shield Antivirus Android Project

This project provides a baseline Android Studio project for a modern antivirus application named 'V-Shield Antivirus'. It is built using Kotlin and Jetpack Compose, focusing on a clean UI, modular architecture, in-app purchase integration, and core malware scanning logic.

## Project Structure

The project follows a standard Android project structure with a focus on modularity to facilitate future expansions. Key components include:

- `app/src/main/java/com/vshield/antivirus/`: Contains all Kotlin source files.
- `app/src/main/res/`: Contains Android resources (layouts, drawables, values).

## Phase 1: Baseline Project Setup and UI Design

This phase established the foundational Android project and the main dashboard UI.

### Key Features:

- **Main Dashboard UI:** A modern, clean, and trustworthy security-themed dashboard.
- **Central Scan Button:** A large, prominent circular button labeled "SCAN" that shows a temporary loading/scanning animation placeholder when clicked.
- **Device Status:** Displays "Your device is safe" in a reassuring green color theme, changing to "Scanning..." during a scan, and indicating threats if found.
- **Premium Features Card:** A card mentioning "V-Shield Pro" to navigate to premium features.
- **Modular Structure:** Project set up for easy integration of future features.
- **Target API:** Android 11 (API level 30) and above.

### Core Files:

- `MainActivity.kt`: The main activity hosting the Jetpack Compose `DashboardScreen`.
- `ui/theme/`: Contains Compose theming (Color, Theme, Typography).
- `AndroidManifest.xml`: Basic application manifest.
- `build.gradle` (app-level): Configures application dependencies and settings.

## Phase 2: In-App Purchase (Google Play Billing Library v6) Integration

This phase integrated Google Play Billing for subscription management.

### Key Features:

- **Subscription Tiers:** Supports Monthly, 6-Month, and Yearly subscription plans.
- **Auto-Restoration:** Handles automatic restoration of subscriptions upon app reinstallation or device changes.
- **Premium Unlock Screen:** A dedicated UI to display subscription options and initiate purchases.

### New/Modified Files:

- `app/build.gradle`: Added `com.android.billingclient:billing-ktx:6.0.1` and `androidx.navigation:navigation-compose:2.7.0` dependencies.
- `BillingConstants.kt`: Defines product IDs for subscription plans.
- `BillingManager.kt`: A modular helper class to handle Google Play Billing lifecycle, purchase flows, and subscription status tracking.
- `PremiumUnlockScreen.kt`: A Jetpack Compose UI component to display subscription tiers and interact with `BillingManager`.

### Integration Steps for Phase 2:

1.  **Add Dependencies:** Ensure `billing-ktx` and `navigation-compose` are in your `app/build.gradle`.
2.  **Create `BillingConstants.kt`:** Place this file in `app/src/main/java/com/vshield/antivirus/` and configure your product IDs in the Google Play Console.
3.  **Create `BillingManager.kt`:** Place this file in `app/src/main/java/com/vshield/antivirus/`.
4.  **Create `PremiumUnlockScreen.kt`:** Place this file in `app/src/main/java/com/vshield/antivirus/`.
5.  **Update `MainActivity.kt`:**
    -   Instantiate `BillingManager`.
    -   Set up `NavHost` with `dashboard` and `premiumUnlock` routes.
    -   Pass `billingManager` to `PremiumUnlockScreen`.
    -   Modify the Premium Card's `clickable` action in `DashboardScreen` to navigate to `premiumUnlock`.
    -   Override `onDestroy()` to call `billingManager.onDestroy()`.

## Phase 3: Malware Scanning Core Logic

This phase implemented the core application scanning logic, integrated premium features, and added background scanning capabilities.

### Key Features:

-   **App Scanning Logic:** Uses `PackageManager` to scan installed applications and analyze their permissions.
-   **Risk Assessment:** Flags apps with sensitive permissions (e.g., `READ_SMS`, `CAMERA`) as "High Risk" or "Suspicious".
-   **Premium Integration:**
    -   **Automatic Scheduled Scan:** For premium users, a weekly background scan is scheduled using WorkManager.
    -   **Manual Scan:** Free users can only perform manual scans via the "Scan Now" button.
-   **Background On-Install Scanner:** A `BroadcastReceiver` triggers a background scan of newly installed apps, notifying the user if risks are detected (notification channel created).

### New/Modified Files:

-   `app/build.gradle`: Added `androidx.work:work-runtime-ktx` and `androidx.startup:startup-runtime` dependencies.
-   `AndroidManifest.xml`: Added necessary permissions (`QUERY_ALL_PACKAGES`, `RECEIVE_BOOT_COMPLETED`, `POST_NOTIFICATIONS`), declared `AppInstallReceiver`, and configured WorkManager initializers.
-   `ScanManager.kt`: Core class for scanning applications and assessing risk levels.
-   `ScanWorker.kt`: `CoroutineWorker` for scheduled background scans.
-   `AppInstallReceiver.kt`: `BroadcastReceiver` to detect new app installations.
-   `AppInstallScanWorker.kt`: `CoroutineWorker` to scan newly installed apps and trigger notifications.
-   `VShieldApplication.kt`: Custom `Application` class for WorkManager configuration and notification channel creation.
-   `CustomWorkManagerInitializer.kt`: Custom initializer for WorkManager.
-   `ic_launcher_foreground.xml`: Placeholder for notification icon.

### Integration Steps for Phase 3:

1.  **Update Dependencies:** Add `work-runtime-ktx` and `startup-runtime` to your `app/build.gradle`.
2.  **Update `AndroidManifest.xml`:** Add the permissions, `AppInstallReceiver`, and WorkManager providers. Ensure the `<application>` tag uses `android:name=".VShieldApplication"`.
3.  **Create `ScanManager.kt`:** Place this file in `app/src/main/java/com/vshield/antivirus/`.
4.  **Create `ScanWorker.kt`:** Place this file in `app/src/main/java/com/vshield/antivirus/`.
5.  **Create `AppInstallReceiver.kt`:** Place this file in `app/src/main/java/com/vshield/antivirus/`.
6.  **Create `AppInstallScanWorker.kt`:** Place this file in `app/src/main/java/com/vshield/antivirus/`.
7.  **Create `VShieldApplication.kt`:** Place this file in `app/src/main/java/com/vshield/antivirus/`.
8.  **Create `CustomWorkManagerInitializer.kt`:** Place this file in `app/src/main/java/com/vshield/antivirus/`.
9.  **Create `ic_launcher_foreground.xml`:** Place this file in `app/src/main/res/drawable/`.
10. **Update `MainActivity.kt` and `DashboardScreen`:**
    -   Instantiate `ScanManager`.
    -   Observe `billingManager.isPremium` to schedule/cancel `ScanWorker` using `WorkManager`.
    -   Modify the "Scan Now" button's `onClick` logic to use `scanManager.scanInstalledApps()` and update UI status accordingly. Implement logic to restrict automatic scans to premium users.

## Building and Running the Project

1.  Open the project in Android Studio.
2.  Ensure all dependencies are synced.
3.  Configure your Google Play Console with the subscription product IDs defined in `BillingConstants.kt`.
4.  Run the application on an Android device (API 30+).

This project provides a solid foundation for your V-Shield Antivirus application. Further enhancements can include detailed scan reports, threat remediation, and more sophisticated permission analysis.
