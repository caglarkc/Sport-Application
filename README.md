# Sport Application

An Android fitness and nutrition tracking application built with Java and Firebase. It enables users to manage weekly workout programs, build diet plans, browse exercise and food catalogs, and record daily workouts, meals, body measurements, and progress photos.

## Features

- **Authentication & User Profiles**: Email/password registration and login backed by Firebase Authentication and Firebase Realtime Database (`LoginActivity`, `RegisterActivity`).
- **Fitness Programs & Exercise Library**:
  - Browse exercises filtered by muscle region (`Chest`, `Back`, `Leg`, `Abs`, `Shoulder`, `Triceps`, `Biceps`), view exercise details, and add new exercises (`ExerciseListActivity`, `ExerciseDetailsActivity`, `AddExerciseActivity`).
  - Create, manage, and select up to 5 weekly fitness programs with configurable training days and set counts (`FitnessProgramActivity`, `AddNewProgramActivity`, `AddExerciseToNewProgramActivity`, `CheckProgramsActivity`, `ProgramDetailsActivity`).
- **Diet Plans & Food Catalog**:
  - Browse foods with calorie and macronutrient values (carbohydrates, fat, protein, calories per 100g) and add new items with images (`FoodListActivity`, `FoodDetailActivity`, `AddFoodActivity`).
  - Create, review, and activate up to 5 weekly diet plans by adding foods or daily macro targets per day (`DietPlanActivity`, `AddNewDietPlanActivity`, `AddDayDietPlanToProgramActivity`, `CheckDietPlansActivity`, `DietPlanDetailsActivity`).
- **Daily Check & Progress Tracking (`DailyCheckActivity`)**:
  - **Daily Workouts**: Log daily exercises, sets, repetitions, and weights, and review past sessions by date (`AddDailyProgramActivity`, `CheckDailyProgramActivity`).
  - **Daily Food Intake**: Record foods eaten per meal time in grams and inspect daily logs by date (`AddDailyEatenFoodsActivity`, `CheckDailyEatenFoodsActivity`).
  - **Body Measurements**: Enter body part measurements (`cm` or `inch`), weight, and height via an interactive body diagram with automatic BMI and Body Fat Index (BFI) calculation (`AddDailyBodyMeasurementActivity`, `CheckDailyBodyMeasurementsActivity`).
  - **Progress Photos**: Select and upload multiple daily progress images to Firebase Storage and browse or delete them by date (`AddDailyProgressActivity`, `CheckDailyProgressActivity`).

## Tech Stack

- **Language**: Java (Java 8 source/target compatibility)
- **Platform**: Android (`compileSdk 34`, `minSdk 34`, ViewBinding enabled)
- **Build System**: Gradle (Android Gradle Plugin `8.6.0`, `gradle/libs.versions.toml`)
- **UI & Media**: AndroidX (`AppCompat`, `Activity`, `ConstraintLayout`, `Navigation`), Material Components, Glide (`4.12.0`)
- **Backend Services**: Firebase BOM (`33.4.0`), Firebase Authentication, Firebase Realtime Database, Firebase Storage, Firebase Analytics

## Project Structure

```text
Sport-Application/
└── Sport Application/
    ├── app/
    │   ├── build.gradle
    │   ├── google-services.json
    │   ├── proguard-rules.pro
    │   └── src/
    │       ├── main/
    │       │   ├── AndroidManifest.xml
    │       │   ├── java/com/example/caglarkc/   # Activities, fragments, adapters, models, utilities
    │       │   └── res/                         # Layouts, drawables, navigation, animations, values
    │       ├── test/java/com/example/caglarkc/
    │       └── androidTest/java/com/example/caglarkc/
    ├── gradle/
    │   ├── libs.versions.toml
    │   └── wrapper/
    ├── build.gradle
    ├── gradle.properties
    ├── gradlew
    ├── gradlew.bat
    └── settings.gradle
```

## Getting Started

### Prerequisites

- Android Studio with **Android SDK Platform 34** (API level 34)
- JDK 8 or compatible JDK configured for Gradle
- An Android device or emulator running **Android 14 (API 34)** or higher

### Setup & Build

1. Clone the repository:

   ```bash
   git clone https://github.com/caglarkc/Sport-Application.git
   ```

2. Open the `Sport Application` directory in Android Studio (or navigate into it from a terminal):

   ```bash
   cd "Sport-Application/Sport Application"
   ```

3. *(Optional)* To connect your own Firebase project, replace `Sport Application/app/google-services.json` with your Firebase Android configuration file and enable **Email/Password Authentication**, **Realtime Database**, and **Storage** in the Firebase Console.

4. Build the debug APK using the Gradle wrapper:

   ```bash
   ./gradlew assembleDebug
   ```

   On Windows:

   ```bat
   gradlew.bat assembleDebug
   ```

5. Run the `app` configuration from Android Studio onto an emulator or physical device.
