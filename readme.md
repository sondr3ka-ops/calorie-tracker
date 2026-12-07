# Daily Nutrition Tracker — 4.0.0-alpha15

A Windows desktop calorie and nutrition tracker built with Python and PySide6.

## Features
- Daily calorie and macro tracking with an Energy Summary
- Food Diary with Breakfast, Lunch, Dinner and Snack
- Local food database, favourites and Open Food Facts support
- Saved meals and recipe library with per-serving nutrition
- Weight tracking, statistics and shopping list
- Garmin Connect integration for steps and active calories
- GitHub Releases updater

## Alpha15
- Carries forward the Alpha14.1 dashboard, meal-card, recipe-display and resizable Food Database column improvements.
- Uses the simple `alpha15` version label so the older Alpha14 updater can recognise it and offer the update.
- The updated version checker continues to compare later alpha revisions.

## Installation
1. Download the ZIP from the [GitHub Releases page](https://github.com/sondr3ka-ops/calorie-tracker/releases).
2. Extract it to a folder.
3. Copy your existing `calorie_tracker.db` and optional `meal_photos` folder into that folder.
4. Copy `garmin_api_key.dpapi` if you want to retain Garmin authentication. Keep it private and on the same Windows account.
5. Run `run_tracker.bat`.

## Privacy
Never commit `calorie_tracker.db`, `garmin_api_key.dpapi`, or personal meal photos. These are local private files and are excluded from release packages.

## Verification
The Python source passed syntax compilation and the ZIP was checked for its contents. The Windows GUI and live Garmin sync still require testing on Windows.
