# Fitness Tracker App 🏃‍♀️

## Project Overview

The Fitness Tracker is an Android application designed to help users monitor their daily fitness activities, track their progress, and manage their personal fitness goals.

The application is developed using Kotlin and Java, with PHP used for backend services and MySQL as the database.

## Technologies Used

- **Frontend:** Android XML, Kotlin
- **Programming Language:** Kotlin and Java
- **Backend:** PHP
- **Database:** MySQL
- **Database Management:** phpMyAdmin
- **Development Environment:** Android Studio
- **Build System:** Gradle

## Features

The application includes the following features:

1. Splash Screen
2. User Registration
3. User Login
4. Fitness Goal Setup
5. Dashboard
6. Activity History
7. Fitness Tracker
8. Statistics and Progress Tracking
9. User Profile
10. Database Connectivity

## Project Structure

```text
fitness-tracker-project/
│
├── app/
│   └── src/
│
├── backend/
│   ├── api/
│   └── database/
│
├── gradle/
│
├── .gitignore
├── build.gradle
├── settings.gradle
├── gradle.properties
├── gradlew
├── gradlew.bat
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/sak-tech/fitness-tracker-project.git
```

### 2. Open the Android Project

- Open Android Studio.
- Select the cloned project folder.
- Allow Gradle to synchronize.
- Run the application on an emulator or Android device.

### 3. Configure the Database

- Start Apache and MySQL using XAMPP.
- Open phpMyAdmin.
- Create a database named `fitness_tracker_db`.
- Import the SQL file located at:

```text
backend/database/fitness_tracker.sql
```

### 4. Configure the PHP Backend

- Place the PHP API files from `backend/api/` in your PHP server directory.
- Update the database connection settings in `backend/api/config.php`.
- Update the `BASE_URL` in `ApiService.kt` to match your PHP server address.

## Academic Concepts Covered

This project demonstrates:

- Object-Oriented Programming (OOP)
- Inheritance
- Kotlin and Java interoperability
- RecyclerView
- FloatingActionButton
- Geolocation
- MySQL database integration
- PHP web services
- Android application development

### OOP and Inheritance Examples

- `BaseAuthActivity` is inherited by `LoginActivity` and `RegisterActivity`.
- `BaseFragment` is inherited by feature fragments.
- `BaseStatsCalculator` demonstrates reusable calculation behaviour.

## Project Purpose

The main purpose of this project is to provide users with a convenient platform to manage their fitness activities, monitor progress, and maintain their fitness goals.

## Developer

**GitHub:** [sak-tech](https://github.com/sak-tech)

## License

This project is developed for academic and educational purposes.
