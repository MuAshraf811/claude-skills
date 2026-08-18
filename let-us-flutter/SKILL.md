---
name: let-us-flutter
description: Runs a fixed onboarding interview to scaffold a brand-new Flutter project — app name, architecture (Clean/MVVM/MVC/Simple), state management (Bloc/Cubit, Riverpod, Provider), responsiveness (flutter_screenutil), languages/localization, navigation (go_router, onGenerateRoute, auto_route, split into route_names.dart + app_router.dart), light/dark theme colors, backend (Supabase, Firebase, custom REST, or none), local database (Hive, sqflite, shared_preferences), and networking (dio, http, retrofit) — then runs `flutter create` and wires it all together. Use whenever the user wants to start a new Flutter app, scaffold a Flutter project, or set up Flutter project architecture. Always run the full fixed question set rather than freeform brainstorming — don't skip straight to code without asking, unless answers are already in the conversation.
---

# Let Us Flutter — Fixed Intake Interview

This skill turns a blank request ("I want to start a new Flutter app") into a fully scaffolded, analyzer-clean project by asking a **fixed set of questions**, then generating the folder structure, dependencies, and boilerplate wired together for the developer's exact choices.

This is not an open-ended brainstorm. Ask the questions in order, in the batches below, using the `AskUserQuestion` tool so the developer can just tap answers. Don't skip a question just because it seems obvious — that is the whole point of the skill. If the user already answered something earlier in the conversation, skip that specific question and use their answer.

## Tool constraints — read before asking anything

`AskUserQuestion` allows **at most 4 questions per call** and **2–4 options per question**. It automatically appends an "Other" free-text escape to every question, so a short option list loses nothing — the developer can always type an answer that isn't listed. The batches below are already sized to fit. Do not add options.

Free-text answers (app name, colors, target path) are asked as **plain conversational questions**, not through `AskUserQuestion`.

## Step 1 — Ask the fixed questions

First, as plain text questions:

> "What's the app called?"

> "Where should I create it? Give me a path — I'll create the project folder there."

The path is free text: expand a leading `~` yourself, and quote it in every shell command built from it.

Then run the interview in these batches:

**Batch 1 — Architecture & State Management**
1. Architecture: `Clean Architecture` / `MVVM` / `MVC` / `Simple (layered)`
2. State management: `Bloc/Cubit` / `Riverpod` / `Provider` — mention that Redux, MobX, or plain setState can be typed as "Other"
3. Responsiveness: `Yes, use flutter_screenutil` / `No, plain sizing`

**Batch 2 — Localization & Navigation**
4. Languages (multiSelect: true): `English` / `Arabic` — say in the message that both can be ticked, and that any other language (Spanish, German, French, Turkish, Hindi, Chinese…) can be typed as "Other". Multi-select already expresses the combination, so a combined "English + Arabic" option would only let the developer contradict themselves.
5. Navigation: `go_router` / `Navigator.onGenerateRoute` / `auto_route`

**Batch 3 — Theming**
6. How do you want to give colors? `Color names (e.g. "teal")` / `Hex codes (#RRGGBB)` / `RGB values`
   - Then ask, as a plain follow-up text question: "Give me your primary, secondary, and tertiary colors" — accept whatever format they chose.

**Batch 4 — Backend & Data**
7. Backend: `None (fully local)` / `Supabase` / `Firebase` / `Custom REST API`
8. Local database (multiSelect: true): `Hive` / `sqflite` / `shared_preferences only`
9. Networking — **skip this question entirely if backend = "None (fully local)"**: `dio` / `http` / `retrofit (+ dio)`

Do not proceed to generation until all applicable questions are answered. Confirm the final choice set back in one short summary line before generating:

> "Got it — **Raqip** at `~/dev/raqip`, Clean Architecture, Bloc/Cubit, screenutil on, AR+EN, go_router, Supabase, sqflite, dio. Building it now."

## Step 2 — Load the relevant reference files

Read only the reference files that apply — don't load all of them:

| Answer | Reference file |
|---|---|
| Architecture choice | `references/architectures.md` |
| State management choice | `references/state_management.md` |
| Languages | `references/localization.md` |
| Navigation choice | `references/navigation.md` |
| Colors | `references/theming.md` |
| Backend choice | `references/backend.md` |
| Local DB choice(s) | `references/local_db.md` |
| Networking choice | `references/networking.md` |

Each gives you the folder/file structure for that choice and minimal working boilerplate wired for `get_it` DI and the chosen state management approach.

## Step 3 — Generate the project scaffold

The project is created at the path the developer gave in Step 1, in a subfolder named after the app in `snake_case`.

**Refuse to continue if that target directory already exists and is non-empty.** Print the path and stop. Step 3.3 replaces `lib/`, so pointing this skill at an existing project silently destroys work. Do not offer to merge into it — that is a different job.

1. **Create the project:**
   ```bash
   flutter create --org <reverse.domain.org> --project-name <app_name_snake_case> "<target_dir>"
   ```
   Ask for the organization in reverse-domain notation (`--org`), defaulting to `com.example` if the developer has no preference. Passing the app name here produces a stuttering bundle id — `--org com.raqip --project-name raqip` yields `com.raqip.raqip`.

   Quote the target path in every command that uses it. It came from free text and may contain spaces.

   Everything generated afterwards sits on top of a real, valid Flutter project — correct platform folders, `pubspec.yaml` skeleton, `analysis_options.yaml`, and a `.gitignore`.

2. **Initialize version control immediately:**
   ```bash
   git -C "<target_dir>" init && git -C "<target_dir>" add -A && \
     git -C "<target_dir>" commit -m "chore: flutter create scaffold"
   ```
   `flutter create` writes a `.gitignore` but **does not** run `git init` — verified on Flutter 3.41.6. Commit here, before the next step starts deleting files, so the developer can diff and recover the generated code. This baseline commit is the only one to make; leave every later commit to the developer.

3. **Build `lib/`** per the chosen architecture (see `references/architectures.md`), replacing the default `flutter create` boilerplate. Every architecture variant separates code by feature folder underneath its layer folders — never flatten everything into one folder.

4. **Add dependencies with `flutter pub add`** — never by hand-editing `pubspec.yaml` and never with a hardcoded version pin. Let pub resolve current stable versions:
   ```bash
   flutter pub add flutter_bloc get_it go_router dio sqflite   # etc, per the answers
   flutter pub add flutter_localizations --sdk=flutter
   flutter pub add dev:build_runner dev:freezed dev:json_serializable   # only if codegen is in play
   ```
   The version numbers that appear in the reference files are **illustrative only** — they show which package, not which version. Ignore them and let `pub add` decide.

5. **Scaffold `lib/main.dart`** wiring: `get_it` service locator init, localization delegates, the chosen router, and the chosen state management root providers/blocs.

6. **Set up localization** per `references/localization.md` — ARB files under `lib/l10n/`, an `l10n.yaml`, and `generate: true` in `pubspec.yaml`. Follow that file exactly; the import path is not what most examples show.

7. **Two separate navigation files** (see `references/navigation.md`): `lib/core/router/route_names.dart` holding every route path as a `static const String`, and `lib/core/router/app_router.dart` holding the router config, referencing those constants. Never inline a route path string anywhere else — not in the router, not in a `context.go(...)` call.

8. **Theme file** (`lib/core/theme/app_theme.dart` or per-architecture equivalent) using `references/theming.md`: parse the developer's color format into **two color objects** — light and dark — and build `ThemeData` with a Material 3 `ColorScheme` for both. Dark mode is a derived palette, not the same hex values on a dark background.

9. **DI setup** (`lib/core/di/injection_container.dart` or equivalent) registering repositories, use cases (Clean Architecture only), the local DB client, the networking client, and BLoCs/Cubits/ViewModels/Controllers as factories.

10. **One example feature, end-to-end: a `counter` feature.** Always `counter`, regardless of what the app is for. It must touch every layer of the chosen architecture — entity → repository (abstract + impl) → use case → bloc/cubit/viewmodel → page — so the developer has a complete pattern to copy. Boring and domain-free is the point: it works identically whether the backend is Supabase or nothing, and it is easy to eyeball for correctness.

11. **Rewrite `test/widget_test.dart`** to test the generated counter feature. The default one that `flutter create` writes asserts against the boilerplate app deleted in 3.3, so leaving it means a brand-new project ships with a failing test.

12. **Write `SETUP.md`** in the project root: the exact next commands, plus any platform setup needed for Firebase/Supabase. Do **not** touch `README.md` — `flutter create` already wrote one, and it serves a different purpose.

## Step 4 — Verify before handing off

Run these in the project directory and **fix everything they report** before telling the developer it's done:

```bash
flutter pub get
flutter gen-l10n      # only if localization was set up
flutter analyze
flutter test
```

A scaffold that doesn't analyze clean is broken, and the developer has no reason to trust the rest of it. Do not skip this step, and do not report success without having run it. If something can't be fixed (e.g. Firebase needs `flutterfire configure` before `firebase_options.dart` exists), say so explicitly and note it in `SETUP.md` rather than leaving a silent failure.

Do not run `flutter run` — it needs a booted device and is the developer's call.

## Global rules for all generated code

- **No `setState` for business logic** anywhere. Only for the "setState" state-management choice itself, and even then only local presentation state.
- **Directional layout everywhere**, even in an LTR-only app — `EdgeInsetsDirectional`, `AlignmentDirectional`, `TextAlign.start`/`end`, never a hardcoded `TextDirection`. Full table of substitutions in `references/theming.md`.
- **No raw user-facing string literals** — every one goes through the generated localization class.
- **No raw route path strings** outside `route_names.dart`.
- **No hardcoded secrets** — API keys and URLs via `--dart-define` or a gitignored `.env`.

## Step 5 — Deliver

Keep the wrap-up short: where the project was created, that `analyze` and `test` pass, and a pointer to `SETUP.md`. Don't re-paste the file tree.
