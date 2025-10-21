# Claude.md - 30-Day Dumbbell Training App Documentation

## Project Overview

The 30-Day Dumbbell Challenge is a Flutter mobile application designed to help users transform their body with a progressive 30-day dumbbell training program. The app provides a structured workout plan that builds strength, increases muscle tone, and improves overall fitness using just a pair of dumbbells.

## Features

### Current Features
- **30-Day Workout Calendar**: Visual grid displaying all 30 days of the training program
- **Progress Tracking**: Track completed workouts with visual progress indicators
- **Workout Details**: View daily workout information and mark workouts as complete/incomplete
- **Multi-Platform Support**: Runs on Android, iOS, Web, macOS, Linux, and Windows
- **Clean UI**: Modern Material Design interface with green color scheme
- **Bottom Navigation**: Four main sections (Workouts, Exercises, Progress, Settings)

### Planned Features
- Exercise library with detailed instructions
- Progress statistics and charts
- Customizable settings (weights, rest times, notifications)
- Workout history tracking
- Video demonstrations for exercises
- Rest day management
- Achievement badges

## Technology Stack

- **Framework**: Flutter 3.7.0+
- **Language**: Dart ^3.7.0
- **UI**: Material Design
- **Icons**: Cupertino Icons ^1.0.8
- **Linting**: flutter_lints ^5.0.0

## Project Structure

```
dumbbell_training_app/
├── lib/
│   └── main.dart              # Main application entry point
├── android/                   # Android platform files
├── ios/                       # iOS platform files
├── linux/                     # Linux platform files
├── macos/                     # macOS platform files
├── windows/                   # Windows platform files
├── web/                       # Web platform files
├── test/                      # Unit and widget tests
├── pubspec.yaml              # Project dependencies
├── analysis_options.yaml     # Dart linting rules
└── README.md                 # Basic project information
```

## Getting Started

### Prerequisites
- Flutter SDK (^3.7.0)
- Dart SDK (^3.7.0)
- IDE (VS Code, Android Studio, or IntelliJ IDEA)
- Platform-specific requirements:
  - **Android**: Android Studio, Android SDK
  - **iOS**: Xcode, CocoaPods (macOS only)
  - **Web**: Chrome browser
  - **Desktop**: Platform-specific build tools

### Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd dumbbell_training_app
   ```

2. **Install dependencies**:
   ```bash
   flutter pub get
   ```

3. **Verify Flutter installation**:
   ```bash
   flutter doctor
   ```

4. **Run the app**:
   ```bash
   # For mobile/desktop
   flutter run

   # For web
   flutter run -d chrome

   # For specific platform
   flutter run -d <device_id>
   ```

### Building for Production

```bash
# Android APK
flutter build apk

# Android App Bundle
flutter build appbundle

# iOS (requires macOS)
flutter build ios

# Web
flutter build web

# Windows
flutter build windows

# macOS
flutter build macos

# Linux
flutter build linux
```

## Architecture

### Main Components

#### MyApp (lib/main.dart:7)
The root widget that configures the app's theme and material design settings.

**Key configurations**:
- Color scheme based on green theme
- Custom app bar styling
- Light grey scaffold background

#### MyHomePage (lib/main.dart:36)
Stateful widget managing the main application logic.

**State management**:
- `_completedDays`: List tracking 30 days of workout completion
- `_selectedIndex`: Current navigation tab index

**Key methods**:
- `_navigateToDay(int day)`: Shows workout details dialog (lib/main.dart:53)
- `_onItemTapped(int index)`: Handles bottom navigation (lib/main.dart:85)
- `_buildHomeScreen()`: Renders main workout calendar (lib/main.dart:124)
- `_buildPlaceholderScreen()`: Renders placeholder for upcoming sections (lib/main.dart:273)

### UI Structure

1. **App Bar**: Displays app title
2. **Body**:
   - Home screen with 30-day grid
   - Progress indicator
   - Today's workout card
   - Placeholder screens for other sections
3. **Bottom Navigation**: 4 tabs (Workouts, Exercises, Progress, Settings)

## Development Guidelines

### Code Style
- Follow Dart style guide
- Use const constructors where possible
- Maintain consistent formatting (enforced by flutter_lints)
- Keep widgets small and focused

### State Management
- Currently using basic StatefulWidget
- Consider migrating to Provider, Riverpod, or BLoC for scalability

### Testing
```bash
# Run tests
flutter test

# Run with coverage
flutter test --coverage
```

### Linting
```bash
# Analyze code
flutter analyze

# Format code
dart format lib/
```

## Key Features Implementation Details

### Workout Progress Tracking
The app uses a simple boolean list to track completed days:
```dart
final List<bool> _completedDays = List.generate(30, (index) => false);
```

Users can toggle completion status by tapping on a day and using the dialog action.

### Visual Progress Indicator
Progress is calculated and displayed as a fraction:
```dart
_completedDays.where((day) => day).length / 30
```

### Day Grid Layout
Uses `GridView.builder` with 5 columns to display all 30 days in a scrollable grid.

## Future Development Roadmap

### Phase 1: Core Features
- [ ] Implement exercise library
- [ ] Add detailed workout plans for each day
- [ ] Integrate local data persistence (SharedPreferences/Hive)
- [ ] Add workout timer functionality

### Phase 2: Enhanced Experience
- [ ] Progress charts and statistics
- [ ] Custom workout settings
- [ ] Push notifications for workout reminders
- [ ] Exercise video/animation integration

### Phase 3: Advanced Features
- [ ] User accounts and cloud sync
- [ ] Social features (share progress)
- [ ] Custom workout creation
- [ ] Integration with fitness trackers

## Contributing

### How to Contribute
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Workflow
1. Ensure all tests pass
2. Follow the code style guidelines
3. Update documentation as needed
4. Add tests for new features

## Troubleshooting

### Common Issues

**Flutter not found**:
```bash
# Add Flutter to PATH or use full path
export PATH="$PATH:`pwd`/flutter/bin"
```

**Dependencies conflict**:
```bash
flutter pub get
flutter clean
flutter pub get
```

**Platform-specific build errors**:
- Check `flutter doctor` output
- Ensure platform-specific tools are installed
- Clean build artifacts: `flutter clean`

## Resources

- [Flutter Documentation](https://docs.flutter.dev/)
- [Dart Language Tour](https://dart.dev/guides/language/language-tour)
- [Material Design Guidelines](https://material.io/design)
- [Flutter Cookbook](https://docs.flutter.dev/cookbook)

## License

This project is a private Flutter application. See repository settings for license details.

## Contact & Support

For issues, questions, or contributions, please use the GitHub repository's issue tracker.

---

**Last Updated**: 2025-10-21
**Flutter Version**: 3.7.0+
**Dart Version**: 3.7.0+
