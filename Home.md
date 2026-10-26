[![pub version](https://img.shields.io/pub/v/flutter_decision_making.svg)](https://pub.dev/packages/flutter_decision_making)
[![core version](https://img.shields.io/pub/v/decision_making_core.svg?label=decision_making_core)](https://pub.dev/packages/decision_making_core)

# Flutter Decision Making

**Practical Multi-Criteria Decision Making (MCDM) for Flutter and Dart.** AHP, SAW and TOPSIS to weight criteria, evaluate and rank alternatives, with results you can explain.

---

## 🧮 Algorithms

| Algorithm | Best when you need | Since |
|:--|:--|:--|
| [AHP](Analytic-Hierarchy-Process-(AHP)) (Analytic Hierarchy Process) | Weights from pairwise comparisons, with a consistency check, for subjective or multilevel criteria | 1.0.0 |
| [SAW](Simple-Additive-Weighting-(SAW)) (Simple Additive Weighting) | A simple, fast ranking from criteria weights and values | 1.1.0 |
| [TOPSIS](TOPSIS-(Technique-for-Order-Preference-by-Similarity-to-Ideal-Solution)) | Ranking by distance to the ideal best and ideal worst solutions | 1.2.0 |

## ✨ Features

| Feature | Algorithms | Since |
|:--|:--|:--|
| Explainable results: every intermediate step plus `toJson()` | AHP, SAW, TOPSIS | 2.0.0 |
| Weight sensitivity analysis and rank reversal detection | SAW, TOPSIS | 2.0.0 |
| Objective weighting (Shannon Entropy and CRITIC) | SAW, TOPSIS | 2.1.0 |
| Typed input errors (`DecisionInputException`) | all | 2.2.0 |
| Pure Dart core without Flutter ([`decision_making_core`](https://pub.dev/packages/decision_making_core)) | all | 2.0.0 |

Typical uses: HR candidate or promotion selection, vendor or project evaluation, scholarship or student ranking, feature prioritization, recommendation and comparison apps.

---

## 📦 Installation

```bash
flutter pub add flutter_decision_making
```

```dart
import 'package:flutter_decision_making/flutter_decision_making.dart';
```

Need the algorithms in a CLI, server or any Dart project without Flutter? Use [`decision_making_core`](https://pub.dev/packages/decision_making_core).

## 🚀 Quick start

```dart
final decisionMaking = FlutterDecisionMaking();

// AHP
final ahp = await decisionMaking.ahp.getAhpResult(...);

// SAW
final saw = await decisionMaking.saw.getSawResult(...);

// TOPSIS
final topsis = await decisionMaking.topsis.getTopsisResult(...);
```

Each algorithm can also be used on its own (`AHP()`, `SAW()`, `TOPSIS()`). See the algorithm pages for complete, runnable examples.

---

## 📖 Documentation

| Page | What it covers |
|:--|:--|
| [AHP](Analytic-Hierarchy-Process-(AHP)) | Hierarchy, pairwise comparisons, consistency ratio, detailed results |
| [SAW](Simple-Additive-Weighting-(SAW)) | Matrix, ranking, detailed results, sensitivity, Entropy and CRITIC weights |
| [TOPSIS](TOPSIS-(Technique-for-Order-Preference-by-Similarity-to-Ideal-Solution)) | Matrix, ranking, detailed results, sensitivity, Entropy and CRITIC weights |

More: [API reference](https://pub.dev/documentation/flutter_decision_making/latest/) · [CHANGELOG](https://github.com/hendriari/flutter_decision_making/blob/main/CHANGELOG.md) · [README](https://github.com/hendriari/flutter_decision_making#readme)

---

## ⚡ Isolates and performance

Calculations run on the **main thread by default** (`useIsolate: false`). Isolates are opt-in with `useIsolate: true`. In our benchmarks (Apple Silicon, profile mode) sending data to an isolate cost more than the calculation itself in every case measured, so keep the default unless you must keep very large calculations off the UI thread. Mobile devices are slower, so profile on your target device. Details and numbers are in the [README](https://github.com/hendriari/flutter_decision_making#readme).

## ⬆️ Upgrading from 1.x

- Isolates are no longer used automatically. Pass `useIsolate: true` if you relied on that.
- `DecisionIsolateMain` and the isolate message and worker types are no longer exported from the main library.
- **TOPSIS in 1.2.0 returned wrong rankings above 80 alternatives or 25 criteria. Please upgrade if you use TOPSIS with large inputs.**

---

## 💡 Want another algorithm?

If you would like to see another method (for example WP, ELECTRE, MOORA or PROMETHEE), please [open a discussion](https://github.com/hendriari/flutter_decision_making/discussions). New algorithms are prioritized by community interest, contributions (PRs are welcome) and maintainer availability.

## 🙋‍♂️ Contributing and support

Open an issue or a pull request at the [GitHub repo](https://github.com/hendriari/flutter_decision_making).

[![Ko-Fi](https://badgen.net/badge/icon/ko-fi?icon=kofi&color=red&label)](https://ko-fi.com/hendriari) [![Saweria Badge](https://img.shields.io/badge/Saweria-Donate-orange?style=flat&logo=buymeacoffee&logoColor=white)](https://saweria.co/hendriarii)