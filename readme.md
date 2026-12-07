# Daily Nutrition Tracker — 4.0.0-alpha14.1

A Windows desktop calorie and nutrition tracker built with Python and PySide6.

## Features
- Daily calorie and macro tracking with an Energy Summary
- Food Diary with Breakfast, Lunch, Dinner and Snack
- Local food database, favourites and Open Food Facts support
- Saved meals and recipe library with per-serving nutrition
- Weight tracking, statistics and shopping list
- Garmin Connect integration for steps and active calories
- GitHub Releases updater

## Alpha14.1 changes
- Reworked Energy Summary layout to keep calorie rings and macro bars managed together.
- Breakfast, Lunch, Dinner and Snack use resizable panels with wrapped text.
- Saved recipes added to the diary retain their recipe name and ingredient details.
- Food Database columns can be resized to reveal full food and brand names.
- Fixed alpha revision ordering in the built-in update checker, so alpha14.1 is newer than alpha14.

## Installation
1. Download the ZIP from the [GitHub Releases page](https://github.com/sondr3ka-ops/calorie-tracker/releases).
2. Extract it to a folder.
3. Copy your existing `calorie_tracker.db` and optional `meal_photos` folder into that folder.
4. Copy `garmin_api_key.dpapi` if you want to retain Garmin authentication. Keep it private and on the same Windows account.
5. Run `run_tracker.bat`.

## Privacy
Do not commit `calorie_tracker.db`, `garmin_api_key.dpapi`, or personal meal photos. The repository's `.gitignore` excludes these local files. Release packages do not include your personal database or Garmin key.

## Verification
The Python source passed syntax compilation and the install ZIP was checked for its contents. The Windows GUI and live Garmin sync still require testing on Windows.
