# Daily Nutrition Tracker — 4.0.0-alpha20

A Windows desktop calorie and nutrition tracker built with Python and PySide6.

## Features
- Daily calorie and macro tracking with Energy Summary
- Food Diary with Breakfast, Lunch, Dinner and Snack
- Local food database, favourites and Matvaretabellen import
- Open Food Facts product and brand search and multi-import
- Saved meals and recipe library with per-serving nutrition
- Weight tracking, progress charts and statistics
- Shopping list
- Garmin Connect integration for steps and active calories
- GitHub Releases updater

## Alpha20 changes

### Food Database autocomplete
- Clicking the local Food Database search field opens a suggestion dropdown immediately.
- Suggestions combine local foods and online Open Food Facts products with clear source labels.
- Suggestions update as you type; online lookup runs in the background so the GUI remains responsive.
- Selecting a local suggestion filters and highlights it in the food table.
- Selecting an online suggestion opens its product results for review and import.
- Manual Open Food Facts search remains available if autocomplete suggestions cannot be retrieved.

### Version hover and changelog
- Hover over the sidebar version number to see a short summary of the current release.
- Click the version number to open the complete in-app changelog, including Alpha14.1 through Alpha20.

## Installation
1. Download the ZIP from the [GitHub Releases page](https://github.com/sondr3ka-ops/calorie-tracker/releases).
2. Extract it into a folder.
3. Copy your existing `calorie_tracker.db` and optional `meal_photos` folder into it.
4. Copy `garmin_api_key.dpapi` if you want to retain Garmin authentication. Keep it private and on the same Windows account.
5. Run `run_tracker.bat`.

## Privacy
Never commit `calorie_tracker.db`, `garmin_api_key.dpapi`, or personal meal photos. These files are excluded from release packages.

## Verification
Python syntax compilation and ZIP integrity checks passed. The Windows GUI and live Open Food Facts suggestions still require testing on Windows.
