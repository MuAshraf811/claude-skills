# Architecture Variants

## Clean Architecture

```
lib/
  core/
    di/injection_container.dart
    theme/app_theme.dart
    router/app_router.dart
    error/failures.dart
    usecases/usecase.dart
  features/
    <feature_name>/
      domain/
        entities/
        repositories/          # abstract classes only
        usecases/
      data/
        models/                # DTOs, freezed + json_serializable
        datasources/           # local_datasource.dart, remote_datasource.dart
        repositories/          # implementations of domain interfaces
      presentation/
        bloc/  (or cubit/, viewmodel/, controller/ per state mgmt choice)
        pages/
        widgets/
  main.dart
```

Rules to bake into generated code:
- `domain/` has zero Flutter imports — pure Dart. Entities are plain classes or freezed classes without `@JsonSerializable`.
- `data/repositories/` implementations map DTOs → domain entities before returning.
- `presentation/` never talks to datasources directly — always through a use case (injected via `get_it`).
- One use case = one job (e.g. `GetMedicineById`, not a generic `MedicineUseCase` grab-bag).

## MVVM

```
lib/
  core/
    di/injection_container.dart
    theme/app_theme.dart
    router/app_router.dart
  features/
    <feature_name>/
      models/                  # data models, may include simple repository calls
      viewmodels/              # extends ChangeNotifier or the chosen state-mgmt base
      views/
        pages/
        widgets/
  main.dart
```

Rules: Views only read from ViewModel and call ViewModel methods — no business logic in the widget tree. ViewModel holds no `BuildContext`.

## MVC

```
lib/
  core/
    di/injection_container.dart
    theme/app_theme.dart
    router/app_router.dart
  features/
    <feature_name>/
      models/
      controllers/
      views/
        pages/
        widgets/
  main.dart
```

Rules: Controller mediates between Model and View, exposes state via the chosen state-management primitive (e.g. a Cubit acting as the controller). Views call controller methods; controller updates model and emits new state.

## Simple (Layered, no strict Clean boundaries)

```
lib/
  core/
    di/injection_container.dart
    theme/app_theme.dart
    router/app_router.dart
  features/
    <feature_name>/
      data/         # models + simple repository (datasource calls inline)
      logic/        # bloc/cubit/provider/controller
      ui/
        pages/
        widgets/
  main.dart
```

Use this when the developer explicitly wants less ceremony than Clean Architecture — still feature-first folders, still separates UI from logic, but repository interfaces and use-case classes are optional rather than mandatory.

---

Regardless of variant chosen, always create a `counter/` feature folder, fully fleshed out end-to-end through every layer of that variant — not just empty directories. The developer needs one real, working example to copy the pattern from.

Always `counter`, never a feature guessed from the app's domain. It's deliberately boring: it has no backend dependency (so it's identical whether the backend is Supabase or nothing), no domain ambiguity, and it's small enough to read in one sitting and verify by eye. A domain-guessed example produces a different scaffold on every run, which is exactly what you can't sanity-check.
