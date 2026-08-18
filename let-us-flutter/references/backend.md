# Backend

> **Versions shown below are illustrative only** — they identify the package, not the version to use.
> Always add dependencies with `flutter pub add <package>` and let pub resolve the current stable version.


## None (fully local)
No backend package. All datasources in `data/datasources/` are local-only (sqflite/Hive). Skip creating any `remote_datasource.dart` files, and skip the networking question/package entirely.

## Supabase

`pubspec.yaml`:
```yaml
supabase_flutter: ^2.5.0
```

`lib/core/di/injection_container.dart` addition:
```dart
await Supabase.initialize(
  url: const String.fromEnvironment('SUPABASE_URL'),
  anonKey: const String.fromEnvironment('SUPABASE_ANON_KEY'),
);
getIt.registerLazySingleton(() => Supabase.instance.client);
```

Remind the developer in `SETUP.md`: never hardcode the Supabase URL/anon key in source — pass via `--dart-define` or a `.env` file (add `.env` to `.gitignore`).

Note in `SETUP.md` that `--dart-define` keeps the value out of source control but **not out of the shipped binary** — anyone can extract it from a released app. That is acceptable for the Supabase *anon* key, which is designed to be public, but only while Row Level Security is enabled on every table. A `service_role` key must never reach the client under any mechanism.

`data/datasources/<feature>_remote_datasource.dart` calls `supabaseClient.from('table_name').select()...` — never call Supabase directly from a Bloc/Cubit/ViewModel or from a widget.

## Firebase

`pubspec.yaml`:
```yaml
firebase_core: ^3.3.0
cloud_firestore: ^5.0.0
firebase_auth: ^5.1.0
```

Note in `SETUP.md`: developer must run `flutterfire configure` (FlutterFire CLI) to generate `firebase_options.dart` before this compiles — this can't be generated without their actual Firebase project, so leave a placeholder import and a clear TODO comment.

`main.dart` addition:
```dart
await Firebase.initializeApp(options: DefaultFirebaseOptions.currentPlatform);
```

## Custom REST API

No dedicated backend SDK — relies entirely on the networking package chosen (see `references/networking.md`). Create `lib/core/network/api_endpoints.dart` with named constants for base URL and paths — never inline URL strings in datasource files. Add a `lib/core/network/api_client.dart` wrapping the chosen HTTP client with base options (base URL, timeouts, auth header interceptor placeholder).
