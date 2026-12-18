# Gym Companion

Workout plan (with exercise how-tos) and a lift log with weekly view, personal bests and volume.
Works offline and can be added to a phone's Home Screen.

## Files

- `index.html` - the app
- `sw.js` - offline support. **Bump `VERSION` in this file whenever any file changes**, or phones keep the old copy.
- `manifest.webmanifest`, `icons/` - Home Screen name and icon (`icons/source/icon.html` is the drawing)
- `fonts/` - Barlow and Barlow Condensed (SIL Open Font License), bundled so the app looks right offline

## Your log

Workouts are stored on each device (`localStorage`, key `liftlog.v1`).
Use **History -> Backup -> Export / Import** to back up or move the log. Import only adds workouts; it never deletes.
Never commit exported logs to this repo.

Originally built as a Claude artifact.
