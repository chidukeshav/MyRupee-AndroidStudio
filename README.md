# MyRupee 💰 - Android Personal Finance & Expense Tracker

**MyRupee** is a modern, intuitive, and feature-rich Android application designed to help users track their daily expenses, manage income, analyze spending habits, and maintain financial clarity—all presented in a clean **Jetpack Compose** interface styled with **Material Design 3**.

---

## 📱 Features

- **📊 Comprehensive Dashboard**
  - Instant overview of Total Balance, Total Income, and Total Expenses.
  - Formatted in Indian Rupee (`₹`) with localized currency representation.
  - Recent transactions list with category icons and visual income/expense indicators.

- **➕ Transaction Management**
  - Add new expenses or income entries with custom names, amounts, categories, and dates.
  - Sort transactions by date, amount, category, and name.
  - Modal dialog for quick entry additions.

- **📈 Spending Analytics & Charts**
  - Interactive **Expense Pie Chart** visualizing category breakdown.
  - Percentage-based progress bars for category spending (Food, Utilities, Entertainment, Shopping, Housing, Income, etc.).

- **⚙️ Settings & Customization**
  - Preference toggles for Dark Mode, Push Notifications, and Security PIN lock.
  - Currency preferences and account customization.

- **👤 User Profile & Authentication**
  - Account sign-in, account creation, and user profile view.
  - Secure session handling.

---

## 🛠️ Tech Stack & Architecture

- **Language:** Kotlin
- **UI Framework:** Jetpack Compose with Material 3 (`androidx.compose.material3`)
- **Icons:** Material Icons Extended
- **State Management:** Compose Reactive State (`remember`, `rememberSaveable`, `StateFlow`)
- **Analytics:** Firebase BOM & Firebase Analytics
- **Minimum SDK:** 24 (Android 7.0)
- **Target SDK:** 36 (Android 16)

---

## 📁 Project Structure

```
MyRupee-AndroidStudio/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/chidu/
│   │   │   │   ├── MainActivity.kt        # Primary application flow & screens
│   │   │   │   └── ui/theme/              # Material 3 Color, Type, and Theme definitions
│   │   │   ├── res/                       # Drawables, layouts, launcher icons & strings
│   │   │   └── AndroidManifest.xml
│   │   ├── test/                          # Unit tests
│   │   └── androidTest/                   # Android Instrumentation UI tests
│   └── build.gradle.kts                   # App module build dependencies
├── gradle/                                # Gradle wrapper files
├── build.gradle.kts                       # Root project build script
├── settings.gradle.kts                    # Repository settings & module inclusions
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- **Android Studio** (Ladybug / Jellyfish or newer recommended)
- **JDK 11** or higher
- **Android SDK Platform API 36** (or target configured version)

### Installation & Running

1. **Clone the repository:**
   ```bash
   git clone https://github.com/chidukeshav/MyRupee-AndroidStudio.git
   cd MyRupee-AndroidStudio
   ```

2. **Open in Android Studio:**
   - Open Android Studio and select **Open**.
   - Navigate to the cloned `MyRupee-AndroidStudio` folder and open it.

3. **Build & Run:**
   - Allow Gradle to sync dependencies.
   - Select an emulator or connected Android device (Android 7.0+ / API 24+).
   - Press **Run** (`Shift + F10`) or build the APK.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page or submit a pull request.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
