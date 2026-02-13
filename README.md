# FocusBoard 📋

FocusBoard is a modern Android task management application built using MVVM architecture and Android Jetpack components.  
It helps users efficiently create, organize, and track daily tasks with a clean and intuitive interface.

---

## 🚀 Features

- Add, update, and delete tasks
- Mark tasks as completed
- Persistent local storage using Room Database
- Clean MVVM architecture
- Lifecycle-aware components (LiveData / Flow)
- Material Design UI
- Dark Mode support
- Search and filter functionality
- Background task handling (WorkManager) *(optional if implemented)*

---

## 🏗 Architecture

FocusBoard follows the **MVVM (Model-View-ViewModel)** architectural pattern.

### Layers:

- **UI Layer (Activity/Fragment)**
  - Displays data
  - Observes ViewModel
- **ViewModel Layer**
  - Holds UI-related data
  - Handles business logic
- **Repository Layer**
  - Abstracts data sources
- **Database Layer (Room)**
  - Local data persistence

This structure ensures:
- Better separation of concerns
- Scalability
- Easier testing
- Maintainable codebase

---

## 🛠 Tech Stack

- **Language:** Kotlin (1.3.0)
- **Architecture:** MVVM
- **Database:** Room (2.1.0-alpha03)
- **Async Handling:** Coroutines (1.0.1)
- **Reactive / Lifecycle:** LiveData (and optional Flow) (Lifecycle 2.0.0)
- **UI:** XML / Material Design (material 1.0.0-alpha1)
- **Dependency Management:** Gradle (plugin 3.3.1)
- **Version Control:** Git & GitHub

**Key dependencies (from dependencies.gradle):**

- `org.jetbrains.kotlin:kotlin-stdlib-jdk7:1.3.0`
- `org.jetbrains.kotlinx:kotlinx-coroutines-android:1.0.1`
- `androidx.appcompat:appcompat:1.0.0`
- `com.google.android.material:material:1.0.0-alpha1`
- `androidx.lifecycle:lifecycle-extensions:2.0.0`
- `androidx.room:room-runtime:2.1.0-alpha03`

---

## 📂 Project Structure

```
FocusBoard
│
├── app
│   ├── src
│   │   ├── androidTest
│   │   │   └── java/com/naveentp/todo
│   │   │       └── ExampleInstrumentedTest.kt
│   │   │
│   │   ├── main
│   │   │   ├── java/com/naveentp/todo
│   │   │   ├── res
│   │   │   └── AndroidManifest.xml
│   │   │
│   │   └── test
│   │
│   ├── .gitignore
│   ├── build.gradle
│   └── proguard-rules.pro
│
├── gradle/wrapper
│   ├── gradle-wrapper.jar
│   └── gradle-wrapper.properties
│
├── .gitignore
├── build.gradle
├── dependencies.gradle
├── gradle.properties
├── gradlew
├── gradlew.bat
├── settings.gradle
└── README.md
```


---

## 🔧 Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/focusboard.git
   ```

2. Open the project in Android Studio.

3. Sync Gradle and run on emulator or physical device.

---

## 🧪 Future Improvements

- Cloud sync using Firebase
- User authentication
- Task reminders & push notifications
- Drag-and-drop task reordering
- Unit and UI testing
- CI/CD pipeline integration

---
