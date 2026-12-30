# CSV Format

`WaterMirror` accepts CSV uploads for batch assessment through the backend summary endpoint.

## Required Header

```text
DO,BOD,NH3N,EC,SS
```

Column order should match the header above.

## Example

```csv
DO,BOD,NH3N,EC,SS
85,3.1,0.5,280,45
80,2.9,0.4,300,38
```

## Units

| Column | Unit |
| --- | --- |
| `DO` | Percent saturation |
| `BOD` | mg/L |
| `NH3N` | mg/L |
| `EC` | μmho/cm, the same as μS/cm |
| `SS` | mg/L |

Convert `DO` before uploading if your meter shows mg/L. A value such as `7.2` is accepted, but it is read as 7.2% saturation and lowers the score: the first example row scores 67.2 (Fair) with `85` and 49.5 (Poor) with `7.2`.

## Notes

- Header names are case-sensitive.
- Extra columns should be avoided unless backend parsing is updated deliberately.
- Missing required columns will cause validation or parsing failures.
- WaterMirror sends the uploaded file to `POST /api/v2/assessment/csv/summary`.
