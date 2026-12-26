# Product

This file says who WaterMirror is for, what it does, what it refuses to do, and how it should sound. Read it before you change a feature or any text. It also covers the [product website](https://github.com/KageRyo/watermirror-website). For colors, type, and components, see [DESIGN.md](DESIGN.md).

## Purpose

WaterMirror turns five water quality measurements into a WQI5 score, a quality band, and a rating for each indicator, for a sample from a river, lake, or reservoir.

The app handles entry and display. The [WQSurrogateModels](https://github.com/KageRyo/WQSurrogateModels) backend does the calculation.

## Who uses it

The project does not name a target group. These needs follow from what the app asks for:

- **People with sample data.** They have dissolved oxygen, BOD, ammonia nitrogen, conductivity, and suspended solids for the same sample, and they want to know what the numbers mean together.
- **People with a CSV file.** It has the same five columns, and the backend returns one summary result for the file.
- **People who run the backend.** Users bring their own backend, so someone has to install the API and give out its address. This may be the same person. A release build with no built-in address asks for one before data entry.

Do not assume that readers know what WQI5 is or that they read English.

## What it does

- Takes five values by hand, or a CSV file with the header `DO,BOD,NH3N,EC,SS`.
- Requires all five indicators. It does not estimate a missing value.
- Sends the data to the backend the user has set, after showing whether that backend is ready.
- Shows the score, band, score range, rating per indicator, warnings, and position within the reference data.
- Offers the direct WQI5 formula by default, and six trained models for comparison.
- Works in Traditional Chinese, Simplified Chinese, English, and Japanese.

## What it refuses to do

- **It never works out a score or a band itself.** The backend is the only source, so every client gives the same answer. See [Result Fields](docs/result-fields.md).
- **It does not say water is safe to drink.** WQI5 covers five indicators. It does not test for bacteria, metals, or other pollutants. A good band does not mean the water meets drinking-water standards.
- **It does not replace a laboratory or an expert.** Results are for reference.
- **It does not predict the future.** A result describes one sample as it was measured.
- **It does not hide where data goes.** There is no account. Data goes to the backend the user chose. See the [Privacy Policy](PRIVACY.md).

## Principles

1. **The formula is the reference.** Direct WQI5 is the default and comes first. The trained models approximate it and are there for comparison. Never describe a model as better or smarter than the formula, and do not call the product an AI system.
2. **Say which method was used.** Show the method beside every score.
3. **Name the band, then color it.** The band name always appears. Color only supports it.
4. **Show problems plainly.** If the backend is not ready, a value is missing, or the backend sends a warning, say so before or beside the result.
5. **The user owns the connection.** They choose the backend, can test it, and can change it.
6. **All languages are equal.** A text change is finished when all four languages have it.

## Tone

- Use short, plain sentences. Explain an abbreviation the first time it appears on a screen.
- State the result calmly. A low band is information, not blame, and a high band is not a prize.
- Give the unit with every indicator. DO is percent saturation, not mg/L.
- Say what to do next in an error message.
- Avoid "smart", "intelligent", "AI-powered", and "guaranteed".

## Known mismatches

The app does not follow this file everywhere yet. Fix these in their own change, in all four languages.

| Where | Today | Conflict |
| --- | --- | --- |
| `alerts.disclaimer` in `i18n/*.json` | "AI analysis systems like WaterMirror may still have errors…" | The default is a formula, not AI |
| `app.subtitle` in `i18n/*.json` | "Intelligent Water Quality Analysis and Improvement Assessment System" | Same, and it promises more than the app does |
| `result.comments.excellent` in `i18n/*.json` | "With chlorine disinfection, it can be directly consumed." | Reads as a drinking-water claim. The website's band table has a similar line, but adds that drinking-water standards still apply |
| `calc.buttons.clear` in `i18n/en.json` | The button that clears the fields says "Delete" | The privacy policy calls it **Clear**, and it does not delete stored data |
| Bottom of `src/Home.js` | One sentence is written in Chinese for every language | All languages should be equal |
| CSV example in `README.md` and `docs/csv-format.md` | `DO` is `7.2` | Looks like mg/L, but the app expects percent saturation |

## Open questions

- Who is the main audience: field staff, students, researchers, or the public? The answer would change how much the app explains.
- Should the text for the top band mention drinking at all?
- Which logo is the main brand? See [DESIGN.md](DESIGN.md#open-questions).
