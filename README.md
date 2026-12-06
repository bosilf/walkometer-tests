# Walkometer-tests

Walkometer is a one-page timer for dog walks. Pick a walking goal in hours and minutes, then select **Start Walkometer**. If both wheels are at zero, stay on the time picker.

- **Header** shows the Walkometer name and the [logo](public/logo.svg).
- **TimeWheel** is a scrollable picker with the accessible name Hours or Minutes. Hours go from 0 to 23 and minutes from 0 to 59. Arrow keys move one step, and Home and End go to the first and last values.
- **CircularCountdown** switches from the time picker to the countdown. Refreshing the page returns to the picker.
- **TimerDisplay** shows the remaining time as `H:MM:SS` or `M:SS`. In the last 15 seconds it shows pulsing seconds only, then **Done** at zero.
- **TimerControls** shows Pause or Resume, plus Reset. Reset asks **Are you sure?** before returning to the picker. When the countdown finishes, show only **Start a new timer**.

Keep the wheels and buttons usable on a phone. No account or data file is needed.

## Run the tests

```sh
npm install
npm test
```

The tests live in [__test__](__test__) and expect the five default exports in a root `components` folder, using the props shown in each test. This repo leaves those components out on purpose, so Vitest reports missing imports until they are built.

There are 20 unit tests and 4 integration tests. The integration suite checks start, zero duration, reset and pause/resume.
# walkometer-tests
