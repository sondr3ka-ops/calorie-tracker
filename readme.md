# Daily Nutrition Tracker — 4.0.0-alpha16

A Windows desktop calorie and nutrition tracker built with Python and PySide6.

## Features
- Daily calorie and macro tracking with Energy Summary
- Food Diary with Breakfast, Lunch, Dinner and Snack
- Local food database, favourites and Open Food Facts support
- Saved meals and recipe library with per-serving nutrition
- Weight tracking, statistics and shopping list
- Garmin Connect integration for steps and active calories
- GitHub Releases updater

## Alpha16 fixes
- Separates the calorie rings and macro bars into two vertically stacked cards, preventing overlap with Garmin activity information.
- Makes the Dashboard vertically scrollable when the app window is too short to display all sections.
- Corrects literal backslash-n characters in meal and recipe descriptions to real line breaks.
- Carries forward resizable meal panels, recipe identity in diary entries, and resizable Food Database columns.

## Installation
1. Download the ZIP from the [GitHub Releases page](https://github.com/sondr3ka-ops/calorie-tracker/releases).
2. Extract it into a folder.
3. Copy your existing `calorie_tracker.db` and optional `meal_photos` folder into it.
4. Copy `garmin_api_key.dpapi` if you want to retain Garmin authentication. Keep it private and on the same Windows account.
5. Run `run_tracker.bat`.

## Privacy
Never commit `calorie_tracker.db`, `garmin_api_key.dpapi`, or personal meal photos. These files are local private data and are excluded from releases.

## Verification
Python syntax compilation and ZIP-content checks passed. PySide6 was not installed in the build environment, so the Windows GUI and live Garmin sync require testing on Windows.
