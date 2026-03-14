# flutter-ci

Run Flutter CI (analyze & test) for OpenCI workflows.

## Usage

```yaml
steps:
  - uses: actions/checkout@v4

  - uses: open-ci-io/flutter-setup@v1
    with:
      flutter-version: "3.29.2"

  - uses: open-ci-io/flutter-ci@v1
```

### With options

```yaml
  - uses: open-ci-io/flutter-ci@v1
    with:
      working-directory: "app"
      test-args: "--coverage"
```

### Skip analyze or test

```yaml
  - uses: open-ci-io/flutter-ci@v1
    with:
      analyze: "false"
```

## Inputs

| Input | Description | Default |
|---|---|---|
| `analyze` | Run `flutter analyze` | `true` |
| `test` | Run `flutter test` | `true` |
| `working-directory` | Working directory for the Flutter project | `.` |
| `test-args` | Additional arguments for `flutter test` | `` |

## What it does

1. `flutter pub get`
2. `flutter analyze` (optional)
3. `flutter test` (optional)

## License

MIT
