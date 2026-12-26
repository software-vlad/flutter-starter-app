# Flutter Starter App [![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B.svg?logo=flutter)](https://flutter.dev)

Minimal, production-ready Flutter starter template with Material dark theme, a stateful counter feature, and a clean commit-ready structure.

## Features

- Material dark theme with `MaterialApp`
- Stateful counter (FloatingActionButton + increment)
- Clean, single-file entry point (`lib/main.dart`)
- MIT licensed, lint-ready (`flutter analyze` green)
- Zero third-party dependencies beyond Flutter SDK

## Install Flutter

```bash
# macOS (Homebrew)
brew install --cask flutter

# Verify
flutter doctor
```

## Run

```bash
flutter pub get
flutter run
```

## Project Structure

```
flutter-starter-app/
├── lib/main.dart       # App entry + counter feature
├── pubspec.yaml        # Flutter project manifest
├── analysis_options.yaml
├── README.md           # This file
├── LICENSE             # MIT License
└── .gitignore          # Flutter standard ignores
```

> **Note:** Platform runner folders (`android/`, `ios/`, `web/`, etc.) are not committed. Generate them once with `flutter create .` from the project root before running on a device or emulator.

## Keywords

flutter, mobile, starter-template, dart, material-3, counter
