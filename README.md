# daily-macro-tracker

A single-file web app for daily calorie and macro logging, built around one
simple system: alternate training days and rest days, log food by cooked
weight, and check the day against fixed quotas.

No build step, no backend, no account. Open `index.html` in any browser;
data is kept in `localStorage`.

## The system it implements

This is the tracker I actually use every day for a body-recomposition goal
(body fat down to 15%):

- **Day types alternate** — training day, rest day, training day… anchored
  to a known date, with a manual override for either button.
- **Quotas by day type**
  - Training day: carbs 180–215 g, protein 100 g, fat ~55 g
  - Rest day: carbs 134–160 g, protein 100 g, fat ~55 g
- **Cooked weights only** — every food value is per 100 g cooked, so what
  goes on the scale is what gets typed in. No raw/cooked conversion errors.
- **Built-in food table** — rice, noodles, lean pork, chicken, egg, milk,
  shrimp, tofu (standard table values, per 100 g cooked).
- **Progress bars** turn red when a macro passes the top of its range.
- **Daily checklist** — workout, creatine, water, logging, weigh-in, waist
  measurement, sleep. Progress is judged by the checklist plus waist and
  7-day average weight, not by any single day.

## Usage

```bash
open index.html        # or just double-click it
```

Pick a food, enter cooked grams, add. Totals and bars update instantly.

## Design choices

- One HTML file, zero dependencies — it will still run in ten years.
- localStorage instead of an account: diet logs are private by default.
- Estimates are labeled as estimates: the food table uses standard
  reference values, not lab measurements.

## License

MIT — see [LICENSE](LICENSE).
