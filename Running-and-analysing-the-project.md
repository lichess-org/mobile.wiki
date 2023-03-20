## Code generation

This project uses code generation to generate data classes with [freezed](https://pub.dev/packages/freezed) among other things.

You need to run it before anything else otherwise the project won't compile:

```
flutter pub run build_runner build
```

While developing you can use the watch command:

```
flutter pub run build_runner watch
```

## Static analysis

Flutter comes with an `analyze` command to run static analysis. While developing you can run:

```
flutter analyze --watch
```

It will run analysis continuously, watching the filesystem for changes. It is important to always check for analysis errors.

DCM package provides further code analysis. You can run it with

```
flutter pub run dart_code_metrics:metrics analyze lib
```

## Run

Use the `flutter run` command to run on an emulator or device. If you need to change the lichess host (to use a local Lila instance) you can do it like so:

```
flutter run --dart-define=LICHESS_HOST=http://localhost:9663
```

The app may be run against the live/prod lichess:

```
flutter run --dart-define=LICHESS_HOST=https://lichess.org
```