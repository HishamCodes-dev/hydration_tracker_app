# Hydration Tracker App

A Flutter app that tracks how much water you drink against a daily goal.

## What it does

- Set a daily goal with a slider, from 1 to 10 liters
- Add 0.25 L or 0.5 L at a time; the total stops at 10 liters
- A report screen shows the progress ring, the percentage, how much is left, and a short message that changes when you pass half of the goal and when you reach it
- Reset the counter to start a new day

## Stack

- Flutter and Dart, Material dark theme
- `setState` for state, no packages beyond `cupertino_icons`

## Run locally

```bash
flutter pub get
flutter run
```

## Note

Progress is kept in memory only. Closing the app resets it, and there is no storage or account.
