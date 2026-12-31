# Third-party components

## Curriculum content extracted from Learn Rust Easily

The base curriculum in `assets/curriculum.json` was extracted from the 1.1.0
AOT snapshot of the Android app **Learn Rust Easily**
(`com.minthihakyaw.learnrust`): 11 courses, 34 modules, 123 lessons and 810
questions. That material is the property of the original app's author and is
**not covered by this repository's MIT licence**. No licence granting
redistribution of that content was found. The MIT licence covers the original
application code, the added Bread Ecosystem and Advanced Rust courses, and
the other new features.

This is an unresolved third-party content exception and needs a decision
(permission, replacement or removal) from the copyright holder.

## Flutter packages

`pubspec.yaml` depends on the Flutter SDK (BSD-3-Clause) and these packages,
pinned in `pubspec.lock`:

| Package | Licence |
|---|---|
| `cupertino_icons` | MIT |
| `flutter_markdown` | BSD-3-Clause |
| `shared_preferences` | BSD-3-Clause |
| `url_launcher` | BSD-3-Clause |
| `flutter_highlight` | BSD-3-Clause |
| `http` | BSD-3-Clause |
| `markdown` | BSD-3-Clause |
| `flutter_local_notifications` | BSD-3-Clause |
| `timezone` | BSD-3-Clause |
| `flutter_timezone` | MIT |
| `flutter_lints` | BSD-3-Clause |

Their transitive dependencies are pinned in `pubspec.lock`.

## Android build dependencies

`android/app/build.gradle.kts` uses `com.android.tools:desugar_jdk_libs:2.1.4`
for core library desugaring. It is licensed under GPL-2.0-only with the
Classpath Exception (an Android Gradle Plugin toolchain dependency; it is not
linked into the app's own code).

## Launcher icons

The icons under `android/app/src/main/res/mipmap-*/ic_launcher.png` are the
default Flutter logo launcher icons from the Flutter application template
(Flutter is a trademark of Google LLC; the template is distributed under the
Flutter BSD-3-Clause licence).
