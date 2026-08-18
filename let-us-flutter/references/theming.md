# Theming — Primary / Secondary / Tertiary Colors (Light + Dark)

The developer chose one input format in the interview. Convert whatever they gave into a Flutter `Color`, then derive a **matching dark-mode set** — don't just reuse the light hex values on a dark background.

## Parsing the input

**Color names** — map common CSS/Material names to hex yourself (e.g. "teal" → `#009688`, "navy" → `#000080`, "gold" → `#FFD700`). If a name is ambiguous, pick the closest well-known hex and note it in your summary.

**Hex codes** — accept with or without `#`, normalize to `Color(0xFFRRGGBB)`:
```dart
static Color fromHex(String hex) {
  final cleaned = hex.trim().replaceFirst('#', '');
  if (!RegExp(r'^[0-9a-fA-F]{6}$|^[0-9a-fA-F]{8}$').hasMatch(cleaned)) {
    throw ArgumentError.value(hex, 'hex', 'Expected RRGGBB or AARRGGBB');
  }
  final withAlpha = cleaned.length == 6 ? 'ff$cleaned' : cleaned;
  return Color(int.parse(withAlpha, radix: 16));
}
```

Validate the developer's answer **during the interview**, before generating anything.
The colors arrive as free text, so a typo like `#12345` or `teel` would otherwise surface
as a crash on first launch or a `FormatException` mid-scaffold. If a value doesn't parse,
ask again for that one color rather than guessing a substitute.

**RGB values** — `Color.fromRGBO(r, g, b, 1.0)`.

## Deriving the dark-mode set

Treat the developer's given colors as the **light-mode** palette. For dark mode, keep the same hue but adjust so the palette stays legible on dark surfaces:
- Primary/secondary/tertiary hues stay the same family, but shift lightness up (roughly +10–15% lightness in HSL) so they don't look muddy on near-black backgrounds — Flutter's `HSLColor.fromColor(color).withLightness(...)` is the simplest way to do this in code.
- If a light-mode color is already very light/pastel, dark mode should pull it slightly toward more saturation rather than lighter, so it doesn't wash out — use judgment; the goal is "same brand color, legible on dark," not a mechanical formula.

## Generated theme file (`lib/core/theme/app_theme.dart`)

Two explicit color objects — `LightAppColors` and `DarkAppColors` — not one shared object reused for both:

```dart
class LightAppColors {
  LightAppColors._();
  static const Color primary = Color(0xFF______);
  static const Color secondary = Color(0xFF______);
  static const Color tertiary = Color(0xFF______);
  static const Color background = Color(0xFFFFFFFF);
  static const Color surface = Color(0xFFF5F5F5);
}

class DarkAppColors {
  DarkAppColors._();
  static const Color primary = Color(0xFF______);   // lightened variant of LightAppColors.primary
  static const Color secondary = Color(0xFF______);  // lightened variant of LightAppColors.secondary
  static const Color tertiary = Color(0xFF______);   // lightened variant of LightAppColors.tertiary
  static const Color background = Color(0xFF121212);
  static const Color surface = Color(0xFF1E1E1E);
}

class AppTheme {
  static ThemeData light = ThemeData(
    useMaterial3: true,
    brightness: Brightness.light,
    scaffoldBackgroundColor: LightAppColors.background,
    colorScheme: ColorScheme.fromSeed(
      seedColor: LightAppColors.primary,
      primary: LightAppColors.primary,
      secondary: LightAppColors.secondary,
      tertiary: LightAppColors.tertiary,
      surface: LightAppColors.surface,
      brightness: Brightness.light,
    ),
  );

  static ThemeData dark = ThemeData(
    useMaterial3: true,
    brightness: Brightness.dark,
    scaffoldBackgroundColor: DarkAppColors.background,
    colorScheme: ColorScheme.fromSeed(
      seedColor: DarkAppColors.primary,
      primary: DarkAppColors.primary,
      secondary: DarkAppColors.secondary,
      tertiary: DarkAppColors.tertiary,
      surface: DarkAppColors.surface,
      brightness: Brightness.dark,
    ),
  );
}
```

Wire `theme: AppTheme.light` and `darkTheme: AppTheme.dark` in `MaterialApp` / `MaterialApp.router`, with `themeMode` read from `shared_preferences` if a theme toggle exists elsewhere in the app spec — otherwise default to `ThemeMode.system`.

## Directional layout — mandatory in every generated widget

Regardless of the chosen languages, all generated UI code must be direction-agnostic:

| Use | Never |
|---|---|
| `EdgeInsetsDirectional.only(start:, end:)` | `EdgeInsets.only(left:, right:)` |
| `AlignmentDirectional.centerStart` | `Alignment.centerLeft` |
| `TextAlign.start` / `TextAlign.end` | `TextAlign.left` / `TextAlign.right` |
| `Positioned.directional(start:, ...)` | `Positioned(left:, ...)` |
| `BorderRadiusDirectional` | `BorderRadius.only(topLeft:, ...)` |

Never hardcode a `TextDirection` — Flutter derives it from the active locale.

This applies even to an English-only app. It costs nothing to write this way from line one, and it turns "add Arabic later" into a config change instead of a full-codebase refactor. `EdgeInsets.symmetric(horizontal:)` and `vertical:` are fine — they're already symmetric.
