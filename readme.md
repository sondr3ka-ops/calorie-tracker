# Daily Nutrition Tracker — 4.0.0-alpha21

A Windows desktop calorie and nutrition tracker built with Python and PySide6.

## Alpha21 changes

### One unified Food Database search
- Replaces separate local-food and Open Food Facts search inputs with one search bar.
- Typing filters local foods and fetches Open Food Facts suggestions in the background.
- One dropdown combines local and online matches with clear source labels.
- Selecting local food highlights its row; selecting an online product opens matching results to review and import.
- Press Enter, click **Search online**, or select the dropdown's full-search action to run a complete Open Food Facts query.

### Scrollable update window
- Release notes now scroll in their own panel.
- Install and Not now buttons remain visible at the bottom.
- Update dialog height adapts to the available screen.

## Existing features
- Daily calorie and macro tracking with Energy Summary
- Food Diary, Saved Meals and recipe library
- Local food database, favourites and Matvaretabellen import
- Open Food Facts product search and multi-import
- Weight tracking, progress charts, statistics and shopping list
- Garmin Connect integration for steps and active calories
- GitHub Releases updater and in-app changelog

## Installation
1. Download the ZIP from the [GitHub Releases page](https://github.com/sondr3ka-ops/calorie-tracker/releases).
2. Extract it into a folder.
3. Copy your existing `calorie_tracker.db` and optional `meal_photos` folder into it.
4. Copy `garmin_api_key.dpapi` if you want to retain Garmin authentication. Keep it private and on the same Windows account.
5. Run `run_tracker.bat`.

## Privacy
Never commit `calorie_tracker.db`, `garmin_api_key.dpapi`, or personal meal photos. These files are excluded from application releases.

## Verification
Python syntax and ZIP integrity checks passed. The Windows GUI and live Open Food Facts autocomplete still require testing on Windows.
