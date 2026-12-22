# Breath Counter

A small static web app for measuring breathing rate. Tap once for every breath, press Stop, and the final breaths-per-minute figure stays on screen. Past counts are kept in a history list with a trend chart.

It was built to track the breathing rate of a 5-year-old with asthma, so the reference range and wording are set for that age.

## Using it

1. Tap the big button once for each breath. The first tap starts the clock.
2. Press **Stop** when you have enough breaths. The rate is held on screen until you press **New count**.
3. **Discard** throws away a count in progress. At least 2 breaths are needed to get a rate.
4. Past counts appear under **History** with the date, number of breaths, duration and rate. Each one can be removed.

Count while the child is calm or asleep. A longer count (a full minute or more) gives a steadier number than a few breaths.

### How the rate is calculated

Rate = (breaths counted − 1) × 60 ÷ seconds between the first and last tap. The clock runs from the first tap to the last, so the figure is breaths per minute scaled from the span you actually timed.

### Reference range

The shaded band on the trend chart marks 20 to 25 breaths per minute, a typical resting range for ages 3 to 6 ([Cleveland Clinic](https://health.clevelandclinic.org/pediatric-vital-signs)). Other references run slightly wider, and rates are higher when a child is active or upset. This app only counts and displays. It does not judge a result.

## Medical note

This is not a medical device and does not give medical advice. Follow your child's asthma action plan. Call your doctor, or emergency services if breathing looks hard, whatever the number says.

## Data

Everything runs in the browser. History is saved to the browser's local storage on the device you use, up to the latest 200 counts. It does not sync between devices and is erased if you clear the site's data. Nothing is sent to a server.

## Running it

It is a single page (`index.html`) plus its icons and web manifest, with no build step and no dependencies. Open `index.html` in a browser, or serve the folder with any static file server.

The page loads IBM Plex from Google Fonts and falls back to system fonts if that is unavailable.

## Hosting on GitHub Pages

In the repository's Settings → Pages, choose "Deploy from a branch", then `main` and `/ (root)`.

## License

[MIT](LICENSE)
