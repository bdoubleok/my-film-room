# CLAUDE.md

## Project Overview

**my-film-room** ("Scheme Lab: Film Review") is a mobile-friendly Streamlit app for reviewing college football / Madden plays. The user uploads a CSV of play data and gets success-rate metrics, a chart of efficiency by formation, and play-by-play cards with video clip links.

The CSV comes from a separate Google Colab script that is **not in this repository**. The app's error messages refer to it. Changing the expected column names here also means changing that script, so check with the user first.

## Repository Structure

```
app.py              # The entire application
requirements.txt    # streamlit, pandas, plotly (unpinned)
stats.csv           # Placeholder containing only a newline; never read by app.py
README.md           # Title only
CLAUDE.md           # This file
```

There are no tests, linter config, CI, `.gitignore`, database, or environment variables.

## Running the App

```bash
pip install -r requirements.txt
streamlit run app.py
```

Streamlit runs `app.py` on a Python server and reruns the whole script top to bottom on every interaction. Uploaded data is held in memory for the session and never saved.

## How `app.py` Works

1. **Upload**: `st.file_uploader`; calls `st.stop()` if there is no file, the file is empty, or it can't be read
2. **Cleaning**: coerces `Down`, `Distance`, `Yards Gained` to numbers; blanks become 1, 0, and 0
3. **Success**: `check_success()` adds a `Success` column. Yards gained must be at least:
   - 1st down: 50% of distance
   - 2nd down: 70% of distance
   - 3rd/4th down: 100% of distance
4. **Metrics**: overall success rate, average yards per play, best formation
5. **Chart**: Plotly bar chart of success % by formation
6. **Film table**: formation filter, then one expander per play with situation, gain, and clip link

## CSV Schema

Column names are case- and space-sensitive.

| Column | Type | If the column is missing |
|--------|------|--------------------------|
| `Formation` | string, e.g. "Gun Bunch" | App crashes |
| `Play Name` | string, e.g. "Verticals" | Name is blank |
| `Down` | integer 1-4 | App crashes |
| `Distance` | number | App crashes |
| `Yards Gained` | number | App crashes |
| `Twitch_Link` | URL (note the underscore) | Link is empty |

## Known Issues

Present in the current code. Remove entries from this list as they are fixed.

- **Play name and yards are always blank on the play cards.** `itertuples()` renames columns containing spaces to positional names (`_1`, `_4`), not to underscored names, so `getattr(r, "Play_Name", ...)` and `getattr(r, "Yards_Gained", ...)` always fall through to `""`. The code comment claiming otherwise is wrong. Rename the columns before iterating, or use `to_dict("records")`.
- **A blank `Formation` in any row crashes the filter** if other rows have one: `sorted()` can't compare NaN with strings.
- **Missing numeric columns raise a raw `KeyError`** instead of a friendly message.
- **Blank `Twitch_Link` cells are not handled**: the value is NaN, giving a broken link to `nan`.
- **Missing data skews the stats**: blank distance and yards both become 0, which counts as a success.
- **`use_container_width` is deprecated** in `st.plotly_chart`; current Streamlit asks for `width='stretch'`. Dependencies are unpinned, so a future release may break this call.
- `render_link()` inserts CSV values into HTML with `unsafe_allow_html=True` in its fallback path without escaping them.
- `worst` is computed in the metrics section but never displayed.

## Conventions

- Keep everything in `app.py` unless complexity clearly calls for splitting it
- `st.set_page_config()` must stay the first Streamlit call
- snake_case for variables and functions; leave CSV column names as they are
- Treat uploads as untrusted: coerce with `pd.to_numeric(..., errors='coerce')`, handle NaN explicitly, and guard against division by zero
- For bad input, show `st.error` / `st.warning` / `st.info`, then call `st.stop()`
- Don't access columns with spaces in their names through `itertuples()` attributes (see Known Issues)
- Design for phones first: few columns, short charts, expanders over wide tables
- Emojis in UI text are intentional

## Verifying Changes

With no test suite, run the app and upload a small CSV. The committed `stats.csv` has no data, so use something like:

```csv
Formation,Play Name,Down,Distance,Yards Gained,Twitch_Link
Gun Bunch,Verticals,1,10,5,https://example.com/a
I-Form Pro,Stretch,3,4,2,https://example.com/b
```

Expected: 50.0% success rate, 3.5 average yards, best formation Gun Bunch, no exceptions. Also try blank cells and a missing column.

For a scripted check, use `streamlit.testing.v1.AppTest` with `streamlit.file_uploader` patched to return a `BytesIO`.
