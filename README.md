# PlaceFit

**Compare U.S. cities and counties using Census data, ranked by what matters to you.**

PlaceFit is a full-stack location decision engine. Pick up to three places, set how much you care about income, poverty, unemployment, and health coverage, and PlaceFit scores and ranks them. Rankings update instantly as you move the sliders.

## Features

- Compare up to three cities or counties, from any mix of states
- Set the importance of each factor from 1 to 5
- See an overall score out of 100, plus the figures behind it
- Places with missing Census data are marked "Insufficient data" instead of being given a misleading score

## How scoring works

Each measure is converted to a score from 0 to 100 using a fixed range. Values outside the range are capped.

| Factor | Range | Better when | Default weight |
|---|---|---|---|
| Median household income | $40,000–$150,000 | Higher | 3 |
| Poverty rate | 3%–30% | Lower | 3 |
| Unemployment rate | 2%–12% | Lower | 3 |
| Health insurance coverage | 75%–100% | Higher | 2 |

The overall score is the weighted average of the four. The ranges are choices made for this project, not official Census benchmarks.

## Technology

| Layer | Tools |
|---|---|
| Frontend | React, Vite, CSS |
| Backend | Python, FastAPI, HTTPX |
| Data | U.S. Census Bureau, ACS 2024 5-Year Estimates |

## Run locally

You need Python, Node.js, and a [Census API key](https://api.census.gov/data/key_signup.html).

**1. Get the code**

```bash
git clone https://github.com/rahulbyrapuneni/placefit.git
cd placefit
```

**2. Start the backend**

Create a file named `.env` in the project folder:

```text
CENSUS_API_KEY=your_key_here
```

Then run:

```bash
python -m pip install -r requirements.txt
python -m uvicorn api.main:app --reload
```

The API runs at `http://127.0.0.1:8000`, with interactive docs at `/docs`.

**3. Start the frontend** in a second terminal

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

To use a different backend address, set `VITE_API_BASE` for the frontend. The backend currently accepts browser requests only from `http://localhost:5173`; change `allow_origins` in `api/main.py` to use another address.

## API endpoints

| Endpoint | Returns |
|---|---|
| `GET /api/health` | Service status |
| `GET /api/states` | All states |
| `GET /api/places?state_code=` | Cities and places in a state |
| `GET /api/counties?state_code=` | Counties in a state |
| `GET /api/place-profile?state_code=&place_code=` | Figures for one place |
| `GET /api/county-profile?state_code=&county_code=` | Figures for one county |

## Limitations

- ACS 5-year figures are survey estimates collected over five years, not live data.
- Scores cover four economic and health coverage measures. They don't include housing costs, climate, schools, or safety.
- PlaceFit rankings are calculated independently and are not official Census ratings.

## License

[MIT](LICENSE)
