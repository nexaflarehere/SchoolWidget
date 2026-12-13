# SchoolWidget

Android home-screen widget showing the next lesson and a countdown.

## Features
- Weekly timetable stored locally on the device.
- Next lesson, start time, and time remaining.
- Dark compact home-screen widget.
- APK built automatically with GitHub Actions.

## Timetable format
One lesson per line: `day|HH:mm|subject`

Example:
```text
Пн|08:30|Математика
Пн|09:25|Русский язык
Вт|08:30|История
```

Supported day names: Пн, Вт, Ср, Чт, Пт, Сб, Вс (or full Russian names).

## Build
Open the repository in Android Studio and run the app, or run `gradle assembleDebug` with JDK 17 and Android SDK installed. GitHub Actions uploads the debug APK as an artifact after each push to main.
