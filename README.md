# Task & Goal Tracker

Task & Goal Tracker is a full-featured Android application built with Kotlin and modern Android development practices. This app allows users to manage their daily tasks and goals efficiently.

## Features

- **Task Management**: Add, view, and mark tasks as completed.
- **Swipe to Delete**: Easily delete tasks by swiping them left or right.
- **Undo Functionality**: Accidental deletions can be undone via a Snackbar.
- **Dark Mode**: Support for light and dark themes with a manual toggle in the menu.
- **Delete All**: Option to clear all tasks at once.
- **MVVM Architecture**: Clean separation of concerns between UI, ViewModel, and Data layers.
- **Room Database**: Persistent storage for tasks.
- **RecyclerView + ListAdapter**: Efficient list rendering with smooth animations.
- **View Binding**: Safe and direct access to UI elements without `findViewById`.

## Project Structure

```
com.example.tasktracker
├── data
│   ├── dao          # TaskDao for database operations
│   ├── database     # AppDatabase for Room setup
│   ├── entity       # TaskEntity representing the database table
│   └── repository   # TaskRepository for abstraction
├── ui
│   └── adapter      # TaskAdapter for RecyclerView
├── viewmodel        # TaskViewModel and Factory
└── MainActivity.kt  # Main entry point of the application
```

## Technologies Used

- **Kotlin**: Primary programming language.
- **MVVM**: Model-View-ViewModel architecture.
- **Room**: SQLite object mapping library.
- **Coroutines**: Asynchronous programming for database operations.
- **LiveData**: Observable data holder class.
- **Material Design 3**: Modern UI components and styling.
- **View Binding**: For interaction with XML layouts.

## How to Run

1. Open the project in Android Studio.
2. Ensure you have the latest version of the Android SDK and Build Tools.
3. Sync the project with Gradle files.
4. Run the application on an emulator or a physical device (API 24+).
