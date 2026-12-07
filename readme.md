# Daily Nutrition Tracker — 4.0.0-alpha18

A Windows desktop calorie and nutrition tracker built with Python and PySide6.

## Features
- Daily calorie and macro tracking with Energy Summary
- Food Diary with Breakfast, Lunch, Dinner and Snack
- Local food database, favourites and Open Food Facts support
- Saved meals and recipe library with per-serving nutrition
- Weight tracking, statistics and shopping list
- Garmin Connect integration for steps and active calories
- GitHub Releases updater

## Alpha18 changes
- Removes unnecessary outer Dashboard scrolling on standard maximized desktop displays.
- Uses a compact vertical layout so Energy Summary, macro bars, Garmin activity, all four meal cards and Quick Add fit more comfortably on screen.
- Reduces unnecessary padding and blank lines in meal summaries while retaining resizable meal splitters and expandable details.
- Carries forward Alpha17 Open Food Facts free-text product/brand search and resizable product results.

## Installation
1. Download the ZIP from the [GitHub Releases page](https://github.com/sondr3ka-ops/calorie-tracker/releases).
2. Extract it into a folder.
3. Copy your existing `calorie_tracker.db` and optional `meal_photos` folder into it.
4. Copy `garmin_api_key.dpapi` if you want to retain Garmin authentication. Keep it private and on the same Windows account.
5. Run `run_tracker.bat`.

## Privacy
Never commit `calorie_tracker.db`, `garmin_api_key.dpapi`, or personal meal photos. These files are excluded from release packages.
