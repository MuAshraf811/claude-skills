# Navigation

> **Versions shown below are illustrative only** — they identify the package, not the version to use.
> Always add dependencies with `flutter pub add <package>` and let pub resolve the current stable version.


Every variant below always produces **two files**, never one merged file:

1. `lib/core/router/route_names.dart` — every route path as a named string constant. Nothing else lives here.
2. `lib/core/router/app_router.dart` — the actual router configuration, which references the constants from `route_names.dart`. No raw path strings (`'/login'`, `'/home'`, etc.) may appear anywhere outside `route_names.dart` — not in the router file, not in widgets calling `context.go(...)` / `Navigator.pushNamed(...)`.

## route_names.dart (same shape for all three variants)

```dart
class RouteNames {
  RouteNames._();

  static const String splash = '/';
  static const String login = '/login';
  static const String home = '/home';
  // add one constant per page as features are built
}
```

Name constants after the page, in camelCase, matching the feature folder where sensible (e.g. `RouteNames.medicineDetails` for the `medicine_tracking` feature's detail page).

## go_router

`pubspec.yaml`:
```yaml
go_router: ^14.2.0
```

`lib/core/router/app_router.dart`:
```dart
import 'package:go_router/go_router.dart';
import 'route_names.dart';

final GoRouter appRouter = GoRouter(
  initialLocation: RouteNames.splash,
  routes: [
    GoRoute(
      path: RouteNames.splash,
      builder: (context, state) => const SplashPage(),
    ),
    GoRoute(
      path: RouteNames.home,
      builder: (context, state) => const HomePage(),
    ),
    // one GoRoute per top-level page; nested features use ShellRoute if they share a scaffold/bottom nav
  ],
);
```

`main.dart` uses `MaterialApp.router(routerConfig: appRouter, ...)`.

## Navigator.onGenerateRoute

`lib/core/router/app_router.dart`:
```dart
import 'package:flutter/material.dart';
import 'route_names.dart';

class AppRouter {
  static Route<dynamic> onGenerateRoute(RouteSettings settings) {
    switch (settings.name) {
      case RouteNames.splash:
        return MaterialPageRoute(builder: (_) => const SplashPage());
      case RouteNames.home:
        return MaterialPageRoute(builder: (_) => const HomePage());
      default:
        return MaterialPageRoute(
          builder: (_) => Scaffold(
            body: Center(child: Text('No route: ${settings.name}')),
          ),
        );
    }
  }
}
```

`main.dart` uses `MaterialApp(onGenerateRoute: AppRouter.onGenerateRoute, initialRoute: RouteNames.splash, ...)`.

## auto_route

`pubspec.yaml`:
```yaml
auto_route: ^9.2.0
```
dev_dependencies:
```yaml
auto_route_generator: ^9.0.0
build_runner: ^2.4.0
```

`route_names.dart` still holds the raw path constants (used as the `path:` value inside each `@RoutePage()` / `AutoRoute` entry) even though auto_route also generates typed `XRoute()` navigation helpers — keep the constants as the single source of truth for the literal path strings.

`lib/core/router/app_router.dart`:
```dart
import 'package:auto_route/auto_route.dart';
import 'route_names.dart';

part 'app_router.gr.dart';

@AutoRouterConfig()
class AppRouter extends _$AppRouter {
  @override
  List<AutoRoute> get routes => [
        AutoRoute(page: SplashRoute.page, path: RouteNames.splash, initial: true),
        AutoRoute(page: HomeRoute.page, path: RouteNames.home),
      ];
}
```

Each page needs `@RoutePage()` above its widget class. Remind the developer to run `dart run build_runner build --delete-conflicting-outputs` after adding routes — never hand-edit `app_router.gr.dart`.

`main.dart` uses `MaterialApp.router(routerConfig: appRouter.config(), ...)`.
