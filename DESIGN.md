# Design

This file describes the visual system shared by the WaterMirror app and the [product website](https://github.com/KageRyo/watermirror-website): color, type, spacing, components, motion, and accessibility. Read it before changing a screen. For what the product does and how it should sound, see [PRODUCT.md](PRODUCT.md).

**The website's colors are the shared target.** The app does not use them yet. Each section gives the target, then what the app does today. Use the target for new work, but do not restyle existing screens as a side effect of another change.

There is no shared package. Values are copied by hand, so change both places together:

- App: colors and sizes are written inside each file in `src/`, and band colors are in `src/utils/resultHelpers.cjs`. There is no theme file.
- Website: `src/app/globals.css` for tokens and `src/content/facts.ts` for bands, in the website repository.

## WQI5 band colors

Teal for the upper three bands and rust for the lower three. In each group, the darkest color is the outermost band.

| Band | Range | Target | Contrast on white | On `paper` | Use as text on a light background |
| --- | --- | --- | --- | --- | --- |
| Excellent | 85–100 | `#0E5A5E` | 8.0:1 | 7.2:1 | Yes |
| Good | 70–85 | `#2E8F86` | 3.9:1 | 3.5:1 | Large text only |
| Fair | 50–70 | `#7CC3B8` | 2.0:1 | 1.8:1 | No |
| Poor | 30–50 | `#E8A773` | 2.1:1 | 1.9:1 | No |
| Bad | 15–30 | `#C9622F` | 4.0:1 | 3.6:1 | Large text only |
| Terrible | 0–15 | `#8A321F` | 8.2:1 | 7.4:1 | Yes |

The backend owns the ranges. They are listed here only so that you can pick the right color.

**Rules**

- **Always write the band name beside the color.** Excellent and terrible, good and bad, and fair and poor are about equally dark, so each pair looks alike in greyscale.
- Write the name in `ink`. Put the color in a bar, dot, or fill next to it. This works for all six bands and avoids the contrast problem.
- `ink` text on a fair or poor fill is readable (7.7:1 and 7.6:1). On good and bad it is about 4:1, so use large text only.
- Fair and poor are also below 3:1 as shapes on a light background. Add a thin `muted` outline if the shape has to stand out by itself.
- Use band colors for bands only, not for decoration. Two values are shared with other tokens: `river` equals excellent, and `caution` equals bad. Do not place a `river` link or bar where it could be read as a band.

**App today.** Bands use CSS color names: `green`, `blue`, `goldenrod`, `orange`, `red`, `brown`, with `#666` for an unknown band. The result screen writes the band name in that color. Fair is 2.1:1 and poor is 1.8:1 on its `#F5F5F5` background. Fair and poor are also hard to tell apart with red-green color blindness.

## Other colors

| Token | Target | Use |
| --- | --- | --- |
| `ink` | `#14262c` | Main text and the main button. 14:1 on `paper` |
| `muted` | `#52646a` | Secondary text. 6.2:1 on white, 5.6:1 on `paper` |
| `paper` | `#f1f4f3` | Page background |
| `surface` | `#ffffff` | Cards and inputs |
| `rule` | `#d3dcda` | Dividers. Too light to be the only border of an input |
| `river` | `#0e5a5e` | Links, focus outline, chart bars, main button on hover or press |
| `river-deep` | `#0a4346` | Defined on the website, not used yet |
| `wash` | `#e3eeec` | Quiet background: chart tracks, inline code, menu hover |
| `caution` | `#c9622f` | Marks an unreliable result. Not for small text |

Both the app and the website are light only.

**App today.** Backgrounds are white, `#F5F5F5`, or the navigation default. Text is black or one of several greys. Links are `blue`, warnings are `red` or `#805300`, and connection status is `green` or `red`. Standard buttons use the React Native default blue, `#2196F3` on Android and web, where white text is only 3.1:1.

## Type

**Target.** The website uses Barlow for text and Barlow Semi Condensed for headings and numbers. Chinese and Japanese use the system font for that language.

**App today.** The app uses the system font and nine sizes: 12, 14, 15, 16, 18, 20, 22, 24, and 25.

**Rules for the app**

- Keep the system font until someone decides to bundle one.
- Use 24 for a screen title or score, 18 for a section title, 16 for body text and inputs, and 14 for notes. Do not add a size.
- Let text wrap. Japanese and English labels can be much longer than Chinese ones. Do not turn off the phone's text-size setting.

## Spacing and shape

**App today.** Corner radii are 5, 8, 10, and 16. Spacing is set screen by screen, mostly 10 or 20.

**Rule.** Reuse 10 and 20 for spacing. Use radius 8 for buttons, inputs, and small boxes, and 16 for cards. Do not add another radius.

## Components

| Component | App today | Rule for new work |
| --- | --- | --- |
| Home buttons | Six fills: `#FFB6C1`, `#98FB98`, `#ADD8E6`, `#FFD700`, `#E6F2FF`, `#E6E6FA`, with a 2px black border | The colors have no meaning. Do not add a seventh. A new button follows the action-button rule below |
| Action buttons | React Native `Button` in default blue | As on the website: `ink` fill with `paper` text for the one main action, and an `ink` outline for the others |
| Measurement fields | The name and unit are placeholder text, so they vanish while typing | Keep a visible label with the unit above the field |
| Method picker | Direct WQI5 is first, with a note below | Keep the formula first and selected by default |
| Result | Score and colored band name, use text, range, method, warnings, charts | Score, band name in `ink`, color mark, range, and method stay together at the top |
| Bar chart | Pink "Improvement Space" bar and teal "You've Surpassed" bar | Do not use an alarm color for a position in the reference data |
| Pie chart | Share of each band in the reference data | Use the band colors, with every name and percentage in the legend |

## Motion

The app has no animation of its own. The website has smooth scrolling and one short animation, where the waterline on the gauge settles once. Both are off for people who ask for reduced motion. New motion must be short, must not carry information, and must respect that setting in both places.

## Accessibility

- Text needs at least 4.5:1 contrast. Large text, input borders, and meaningful shapes need at least 3:1.
- Never use color alone for a band, a warning, or connection status.
- Give every input, icon button, and image button an accessibility label in the current language.
- Make touch targets at least 48 by 48.
- Check each changed screen in all four languages and with large system text.

## Known gaps

- The app uses its own colors, as described above. Moving to the shared colors is planned, but there is no date.
- Measurement fields and the GitHub image button have no accessibility label.
- The app has no theme file, so the move should start by adding one.

## Open questions

- **Which logo is the main brand?** The app icon is a painted scene of a lake in a round frame. The website uses a simple river staff-gauge mark. Until this is decided, keep each one where it is and do not make a third.
- Should the app bundle Barlow, or keep the system font?
