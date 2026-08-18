# Networking

> **Versions shown below are illustrative only** — they identify the package, not the version to use.
> Always add dependencies with `flutter pub add <package>` and let pub resolve the current stable version.


Only relevant if backend = Supabase (rarely, for non-Supabase calls), Firebase (rarely), or Custom REST API. Skip entirely if backend = None.

## dio

`pubspec.yaml`:
```yaml
dio: ^5.6.0
```

`lib/core/network/api_client.dart`:
```dart
import 'package:flutter/foundation.dart';

class ApiClient {
  final Dio dio;
  ApiClient(this.dio) {
    dio.options.baseUrl = ApiEndpoints.baseUrl;
    dio.options.connectTimeout = const Duration(seconds: 15);
    dio.options.receiveTimeout = const Duration(seconds: 15);
    if (kDebugMode) {
      dio.interceptors.add(LogInterceptor(requestBody: true, responseBody: true));
    }
  }
}
```

The `kDebugMode` guard is mandatory, not stylistic. `LogInterceptor` logs request and
response **headers** as well as bodies, so an ungated one writes `Authorization` bearer
tokens, session cookies, and entire response payloads into the device log of a release
build. Gate every logging interceptor this way.

Register `Dio()` and `ApiClient` as lazy singletons. Remote datasources take `ApiClient` (or `Dio` directly) as a constructor dependency — never instantiate `Dio()` inline inside a datasource.

## http

`pubspec.yaml`:
```yaml
http: ^1.2.2
```

Simpler, no interceptors/base-URL config out of the box — wrap manually:
```dart
class ApiClient {
  final http.Client client;
  final String baseUrl = ApiEndpoints.baseUrl;
  ApiClient(this.client);

  Future<http.Response> get(String path) =>
      client.get(Uri.parse('$baseUrl$path'));
}
```
Register `http.Client()` and `ApiClient` as lazy singletons.

## retrofit (+ dio)

`pubspec.yaml`:
```yaml
dio: ^5.6.0
retrofit: ^4.4.1
```
dev_dependencies:
```yaml
retrofit_generator: ^9.1.0
build_runner: ^2.4.0
json_serializable: ^6.8.0
```

Boilerplate (`data/datasources/<feature>_api_service.dart`):
```dart
part 'feature_api_service.g.dart';

@RestApi()
abstract class FeatureApiService {
  factory FeatureApiService(Dio dio, {String baseUrl}) = _FeatureApiService;

  @GET('/feature')
  Future<List<FeatureModel>> getAll();
}
```
Remind the developer to run `dart run build_runner build --delete-conflicting-outputs` after adding or changing any `@RestApi` interface — never hand-edit the generated `.g.dart` file.
