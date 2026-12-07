# Daily Nutrition Tracker — 4.0.0-alpha17

A Windows desktop calorie and nutrition tracker built with Python and PySide6.

## Features
- Daily calorie and macro tracking with Energy Summary
- Food Diary with Breakfast, Lunch, Dinner and Snack
- Local food database, favourites and Open Food Facts support
- Saved meals and recipe library with per-serving nutrition
- Weight tracking, statistics and shopping list
- Garmin Connect integration for steps and active calories
- GitHub Releases updater

## Alpha17 changes
- Combined Open Food Facts brand discovery and product search into one workflow.
- Free-text search accepts any product or brand, even when it is absent from the suggestion list.
- Selecting or double-clicking a brand suggestion browses that brand's products.
- Product result columns can be resized by dragging the headers.
- Product names, brands and categories wrap instead of being silently truncated, and full cell values are available as tooltips.
- The product-results window uses more of the available screen.

## Installation
1. Download the ZIP from the [GitHub Releases page](https://github.com/sondr3ka-ops/calorie-tracker/releases).
2. Extract it into a folder.
3. Copy your existing `calorie_tracker.db` and optional `meal_photos` folder into it.
4. Copy `garmin_api_key.dpapi` if you want to retain Garmin authentication. Keep it private and on the same Windows account.
5. Run `run_tracker.bat`.

## Privacy
Never commit `calorie_tracker.db`, `garmin_api_key.dpapi`, or personal meal photos. These files are excluded from release packages.
