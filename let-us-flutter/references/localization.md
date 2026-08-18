# Localization — Flutter's built-in `gen_l10n`

This project uses **Flutter's first-party localization** (`flutter_localizations` + ARB files), not `easy_localization`.

**Why this choice:** keys are checked at compile time. A typo becomes a build error instead of a blank string at runtime. The tradeoff is that changing locale at runtime needs an explicit rebuild (hold the locale in your state management and pass it to `MaterialApp.locale`) rather than `easy_localization`'s one-liner — worth it for the type safety.

> **Everything below was verified against Flutter 3.41.6 / Dart 3.11.4.** Most `gen_l10n` examples online are stale — see the warning at the end.

## Setup

```bash
flutter pub add flutter_localizations --sdk=flutter
flutter pub add intl
```

`pubspec.yaml` — add `generate: true` under the existing `flutter:` key. **This is required.** Without it `flutter gen-l10n` refuses to run:

```yaml
flutter:
  uses-material-design: true
  generate: true
```

`l10n.yaml` in the **project root**:

```yaml
arb-dir: lib/l10n
template-arb-file: app_en.arb
output-localization-file: app_localizations.dart
```

## ARB files

One per language, in `lib/l10n/`, named `app_<code>.arb`. Keys must be identical across every file; only the template file carries `@@locale` plus any metadata.

`lib/l10n/app_en.arb`:
```json
{
  "@@locale": "en",
  "appName": "Raqip",
  "commonOk": "OK",
  "commonCancel": "Cancel",
  "commonError": "Something went wrong"
}
```

`lib/l10n/app_ar.arb`:
```json
{
  "@@locale": "ar",
  "appName": "راقب",
  "commonOk": "حسنًا",
  "commonCancel": "إلغاء",
  "commonError": "حدث خطأ ما"
}
```

ARB keys are `camelCase` — dots are not allowed, so `common.ok` becomes `commonOk`.

## Language code table

| Display name | Locale code | RTL? |
|---|---|---|
| English | `en` | No |
| Arabic | `ar` | **Yes** |
| Spanish | `es` | No |
| German | `de` | No |
| Italian | `it` | No |
| Hindi | `hi` | No |
| Chinese (Simplified) | `zh` | No |
| Hebrew | `he` | **Yes** |
| Persian/Farsi | `fa` | **Yes** |
| Urdu | `ur` | **Yes** |

For any language not listed, use the standard ISO 639-1 two-letter code.

## Generate

```bash
flutter gen-l10n
```

This writes into `lib/l10n/` (same directory as the ARB files, since `output-dir` defaults to `arb-dir`):

```
lib/l10n/
  app_en.arb
  app_ar.arb
  app_localizations.dart       # generated
  app_localizations_en.dart    # generated
  app_localizations_ar.dart    # generated
```

`flutter gen-l10n` also runs automatically as part of `flutter run` / `flutter build`, but run it explicitly during scaffolding so `flutter analyze` has something to resolve against.

Commit the generated files — they're inside `lib/` and the default `.gitignore` does not exclude them.

## ⚠️ The stale-example trap

Nearly every `gen_l10n` tutorial — and most model training data — says to import:

```dart
import 'package:flutter_gen/gen_l10n/app_localizations.dart';  // ❌ DEAD
```

That was the "synthetic package." It is **removed** in current Flutter:

```
--[no-]synthetic-package  DEPRECATED. This flag cannot be enabled and should be removed.
```

The correct import is a normal package path into your own `lib/`:

```dart
import 'package:<app_name_snake_case>/l10n/app_localizations.dart';  // ✅
```

## main.dart wiring

```dart
import 'package:flutter/material.dart';
import 'package:raqip/l10n/app_localizations.dart';

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp.router(
      onGenerateTitle: (context) => AppLocalizations.of(context)!.appName,
      localizationsDelegates: AppLocalizations.localizationsDelegates,
      supportedLocales: AppLocalizations.supportedLocales,
      // locale: omit to follow the device, or drive it from state management
      routerConfig: appRouter,
      theme: AppTheme.light,
      darkTheme: AppTheme.dark,
    );
  }
}
```

**Do not import `package:flutter_localizations/flutter_localizations.dart` in `main.dart`.** `AppLocalizations.localizationsDelegates` already bundles the Material/Widgets/Cupertino delegates, so the import is unused and `flutter analyze` will flag it.

Likewise, don't hand-write `supportedLocales: [Locale('en'), Locale('ar')]` — `AppLocalizations.supportedLocales` is generated from the ARB files and can't drift out of sync.

## Usage in widgets

```dart
Text(AppLocalizations.of(context)!.commonOk)
```

No user-facing string literal may appear in a generated widget. If a string is needed that isn't in the ARB files, add it to **every** ARB file and regenerate.

## RTL

If Arabic (or any RTL language in the table) is selected, Flutter flips layout direction automatically per locale — but only for direction-aware widgets. Every generated widget must use the directional substitutions in `references/theming.md`, which is the single source of truth for that table.

Locale selection alone does not make a layout RTL-safe: a widget built with `EdgeInsets.only(left:)` renders identically in Arabic and stays wrong.
