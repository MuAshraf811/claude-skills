# State Management Variants

> **Versions shown below are illustrative only** — they identify the package, not the version to use.
> Always add dependencies with `flutter pub add <package>` and let pub resolve the current stable version.


## Bloc / Cubit

`pubspec.yaml`:
```yaml
flutter_bloc: ^8.1.0
equatable: ^2.0.5
```

Prefer **Cubit** for simple state (single method-driven state changes) and **Bloc** (event-driven) only if the developer's feature has genuinely distinct events worth naming. Default to Cubit unless told otherwise.

Boilerplate (`presentation/cubit/<feature>_cubit.dart`):
```dart
class FeatureCubit extends Cubit<FeatureState> {
  final GetFeatureUseCase getFeature;
  FeatureCubit(this.getFeature) : super(FeatureInitial());

  Future<void> load() async {
    emit(FeatureLoading());
    final result = await getFeature();
    result.fold(
      (failure) => emit(FeatureError(failure.message)),
      (data) => emit(FeatureLoaded(data)),
    );
  }
}
```

State classes use `equatable` or `freezed` union types (`FeatureInitial`, `FeatureLoading`, `FeatureLoaded`, `FeatureError`).

Register in `get_it` as a **factory** (new instance per page), not a singleton, unless it's genuinely app-global (e.g. an AuthCubit).

## Provider

`pubspec.yaml`:
```yaml
provider: ^6.1.0
```

Boilerplate: ViewModel/Controller extends `ChangeNotifier`, exposes getters, calls `notifyListeners()` after mutating state. Wire with `ChangeNotifierProvider` at the point in the widget tree where it's needed (feature root, not necessarily app root).

## Riverpod

`pubspec.yaml`:
```yaml
flutter_riverpod: ^2.5.0
riverpod_annotation: ^2.3.0
```
(add `riverpod_generator` + `build_runner` to dev_dependencies if using code-gen `@riverpod` syntax — prefer this over manual `StateNotifierProvider` boilerplate for new projects.)

Boilerplate uses `@riverpod` class extending `_$FeatureController` with an async `build()` method returning initial state, and methods calling `state = AsyncValue.data(...)`.

## Redux

`pubspec.yaml`:
```yaml
flutter_redux: ^0.10.0
redux: ^5.0.0
```

Boilerplate: single `AppState`, actions as plain classes, a reducer function per feature combined into a root reducer, `StoreProvider` at app root, `StoreConnector` in views.

## MobX

`pubspec.yaml`:
```yaml
mobx: ^2.3.0
flutter_mobx: ^2.2.0
```
dev_dependencies:
```yaml
mobx_codegen: ^2.6.0
build_runner: ^2.4.0
```

Boilerplate: `part 'feature_store.g.dart';`, class `FeatureStore = _FeatureStore with _$FeatureStore;`, `@observable` fields, `@action` methods, views wrapped in `Observer(builder: ...)`.

## None (setState)

No extra package. Keep this **only** for local, purely presentational widget state (expand/collapse, tab index, form field focus) — never for anything that touches a repository, use case, or persisted data. If the developer picked this option but the app clearly needs shared/business state (e.g. auth state across screens), flag that in your summary and suggest at least a lightweight `ChangeNotifier` for that one slice, while respecting their choice for everything else.
