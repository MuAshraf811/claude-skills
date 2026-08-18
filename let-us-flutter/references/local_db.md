# Local Database

> **Versions shown below are illustrative only** — they identify the package, not the version to use.
> Always add dependencies with `flutter pub add <package>` and let pub resolve the current stable version.


The developer can pick more than one (e.g. sqflite for structured data + shared_preferences for settings). Include all chosen.

## Hive

`pubspec.yaml`:
```yaml
hive: ^2.2.3
hive_flutter: ^1.1.0
```
dev_dependencies:
```yaml
hive_generator: ^2.0.1
build_runner: ^2.4.0
```

Boilerplate: `@HiveType(typeId: N)` model classes with `part 'model.g.dart';`, opened boxes registered as lazy singletons in `get_it`:
```dart
await Hive.initFlutter();
Hive.registerAdapter(FeatureModelAdapter());
final box = await Hive.openBox<FeatureModel>('feature_box');
getIt.registerLazySingleton(() => box);
```
Assign each feature's typeId a unique integer and track them in a comment block in `injection_container.dart` so future models don't collide.

## sqflite

`pubspec.yaml`:
```yaml
sqflite: ^2.3.3
path: ^1.9.0
```

Boilerplate (`core/database/app_database.dart`):
```dart
import 'package:path/path.dart';
import 'package:sqflite/sqflite.dart';

class AppDatabase {
  // Cache the Future, not the Database: two callers awaiting `instance`
  // concurrently on a cold start would otherwise both pass the null check
  // and open the database twice.
  static Future<Database>? _db;
  static Future<Database> get instance => _db ??= _open();

  static Future<Database> _open() async {
    final path = join(await getDatabasesPath(), 'app.db');
    return openDatabase(
      path,
      version: 1,
      onCreate: (db, version) async {
        await db.execute('''
          CREATE TABLE feature_table (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            name TEXT NOT NULL
          )
        ''');
      },
    );
  }
}
```
Register `AppDatabase.instance` as a lazy async singleton in `get_it`. All raw SQL lives only in `data/datasources/*_local_datasource.dart` files — never in repositories, use cases, or presentation code.

**Pass every runtime value as a `?` placeholder argument**, so user input is never concatenated into SQL:

```dart
// ✅ the value travels as a bound argument
await db.query('feature_table', where: 'name = ?', whereArgs: [name]);
await db.rawQuery('SELECT * FROM feature_table WHERE name = ?', [name]);

// ❌ string interpolation — a name containing a quote rewrites the statement
await db.rawQuery("SELECT * FROM feature_table WHERE name = '$name'");
```

Table and column names cannot be parameterized, so if one is ever chosen at runtime, pick it from a hardcoded allow-list rather than interpolating the caller's string.

## shared_preferences

`pubspec.yaml`:
```yaml
shared_preferences: ^2.3.2
```

Use only for small key-value settings (theme mode, selected language, onboarding-seen flag) — not for structured/queryable data. Wrap in a small `LocalSettingsService` class rather than calling `SharedPreferences.getInstance()` scattered across the codebase:
```dart
class LocalSettingsService {
  final SharedPreferences prefs;
  LocalSettingsService(this.prefs);

  ThemeMode get themeMode => ...;
  Future<void> setThemeMode(ThemeMode mode) => ...;
}
```
Register as a lazy singleton, resolved with an already-awaited `SharedPreferences.getInstance()` at DI setup time.
