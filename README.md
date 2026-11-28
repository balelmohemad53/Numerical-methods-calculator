# <img src="screenshots/app_icon.png" width="40" height="40" /> NumeriX: Numerical Methods Calculator

An interactive Flutter app that solves numerical analysis problems and shows the iteration steps for each method.

> 🎓 **Academic context:** developed as a team coursework project for the Numerical Analysis module, Faculty of Artificial Intelligence, Horus University.

## 📱 Screenshots

| Mobile | Tablet |
|---|---|
| <img src="flutter_01.png" width="250"> | <img src="flutter_02.png" width="300"> |

## ✨ Implemented Methods

**Root Finding:** Bisection, False Position, Newton-Raphson, Secant

**Linear Systems:** Doolittle LU Decomposition, Thomas Algorithm (tridiagonal)

**Iterative Solutions:** Jacobi, Gauss-Seidel

**Interpolation:** Newton Forward, Newton Backward, Stirling, Lagrange

## 🧩 Features

- Type functions as math expressions and see the result step by step
- Adjustable decimal precision for all calculations
- Dark UI that adapts to mobile and tablet screens

## 🛠️ Tech Stack

- Flutter and Dart
- Riverpod (state management)
- math_expressions (parsing functions)
- fl_chart (charts)

## 📂 Project Structure

```
lib/
├── core/       # expression parser, precision, validators
├── methods/    # root_finding, linear_systems, iterative, interpolation
├── models/     # input, result and precision models
└── ui/         # screens, widgets, theme
```

## ▶️ Run Locally

Requires the [Flutter SDK](https://docs.flutter.dev/get-started/install).

```bash
git clone https://github.com/balelmohemad53/Numerical-methods-calculator.git
cd Numerical-methods-calculator
flutter pub get
flutter run
```
