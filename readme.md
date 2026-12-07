# Daily Nutrition Tracker — 4.0.0-alpha19

A Windows desktop calorie and nutrition tracker built with Python and PySide6.

## Features
- Daily calorie and macro tracking with Energy Summary
- Food Diary with Breakfast, Lunch, Dinner and Snack
- Local food database, favourites and Matvaretabellen import
- Open Food Facts product and brand search directly from Food Database
- Saved meals and recipe library with per-serving nutrition
- Weight tracking, progress charts and statistics
- Shopping list
- Garmin Connect integration for steps and active calories
- GitHub Releases updater

## Alpha19 changes

### Open Food Facts inside Food Database
- Search for any product or brand from the Food Database page without switching to the separate Brands page.
- Search accepts free text even when the brand is not in the suggestion list.
- Browse brand suggestions or enter a product name directly.
- Filter loaded products by name/brand and category, select multiple products, and import them into the local food database.
- Imported products immediately become available in the local Food Database table and Quick Add.
- Food Database columns remain resizable, long values have tooltips, and rows resize to display wrapped text.

### Statistics overhaul
- Select a 7-, 30- or 90-day period ending on the currently selected diary date.
- See average calories, protein, carbs and fat per day with at least one diary entry.
- See the number of diary days and how many logged days were within 90–110% of the calorie target.
- View daily calorie bars with a reference line for the calorie goal; days without diary entries are left blank rather than treated as zero-intake days.
- View the weight trend against the saved weight goal, plus latest weigh-in and weight change for the selected period.

## Installation
1. Download the ZIP from the [GitHub Releases page](https://github.com/sondr3ka-ops/calorie-tracker/releases).
2. Extract it into a folder.
3. Copy your existing `calorie_tracker.db` and optional `meal_photos` folder into it.
4. Copy `garmin_api_key.dpapi` if you want to retain Garmin authentication. Keep it private and on the same Windows account.
5. Run `run_tracker.bat`.

## Privacy
Never commit `calorie_tracker.db`, `garmin_api_key.dpapi`, or personal meal photos. These files are local private data and are excluded from release packages.

## Verification
Python syntax compilation, ZIP integrity, and a small statistics SQL smoke test passed. PySide6 was not installed in the build environment, so the Windows GUI and live Open Food Facts/Garmin integrations require testing on Windows.
