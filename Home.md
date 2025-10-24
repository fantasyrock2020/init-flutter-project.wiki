# Project Wiki — Flutter Clean Architecture

This wiki documents the repository structure, development workflow and conventions for the Flutter Clean Architecture starter.

Pages:
- Getting Started — setup and basic commands
- Architecture — layers and design decisions
- Project Structure — auto-generated tree and mapping to layers
- Development Guidelines — coding style, tests, codegen
- Feature Template — boilerplate checklist for new features
- Contributing — how to contribute, tests and PR rules

# Getting Started

Prereqs:
- Flutter SDK (stable)
- Dart >= 3.1
- python3 (used by .tools scripts)
- bash (macOS default)

Initial setup:
```bash
# from project root
cd .tools
chmod +x *.sh
./generate_structure.sh            # (optional) update README tree
cd ..
flutter pub get
```

Code generation:
```bash
# run generators
dart run build_runner build --delete-conflicting-outputs
# or watch mode
dart run build_runner watch -d
```

Run app:
```bash
flutter run
```

Common helper scripts (in .tools):
- generate_structure.sh — generates and injects project tree into README.md
- generate_model.sh — scaffold a model file (project-specific)
- generate_repository.sh — scaffold repository implementation (project-specific)

# Project Structure

The canonical project tree (auto-generated into README) maps to architecture layers.

Example (shortened):
```
lib/
├── core/
│   ├── constants/
│   ├── di/
│   ├── error/
│   ├── network/
│   ├── usecases/
│   └── utils/
├── features/
│   ├── markdown_generation/
│   │   ├── data/
│   │   │   ├── datasources/
│   │   │   ├── models/
│   │   │   └── repositories/
│   │   ├── domain/
│   │   │   ├── entities/
│   │   │   ├── repositories/
│   │   │   └── usecases/
│   │   └── presentation/
│   │       ├── bloc/
│   │       ├── pages/
│   │       └── widgets/
│   ├── templates/
│   └── history/
└── injection_container.dart
```

Guideline:
- Keep each feature self-contained under `lib/features/<feature>/`.
- Domain layer must not import Flutter; keep it pure Dart.

# Development Guidelines

Coding style:
- Prefer small, single-purpose classes and functions.
- Use Equatable or value objects for entity equality.
- Keep async error handling explicit (use Either/Result pattern or exceptions consistently).

Testing:
- Unit test domain usecases and repository logic (test/ folder mirrors lib/).
- Widget and integration tests for presentation layer.

Code generation:
- Add model/serializable annotations; run:
```bash
dart run build_runner build --delete-conflicting-outputs
```
- Use `--delete-conflicting-outputs` to avoid stale generated files.

Commits & PRs:
- Write descriptive commit messages.
- Add tests for new business logic.
- Ensure build passes locally (analysis + tests) before PR.

Common commands:
```bash
flutter analyze
flutter test
dart run build_runner build --delete-conflicting-outputs
```