# ProphetAI

ProphetAI is a real estate screening prototype for Kyrgyzstan. It brings the asking price, estimated value, comparable listings and potential property issues into one dashboard so buyers can prioritize what to investigate.

[Live Demo](https://prophetai-six.vercel.app/) · [Dashboard](https://prophetai-six.vercel.app/dashboard)

<details>
<summary>Project screenshot</summary>

![Preview](./screenshot.png)

</details>

## Tech Stack

![Next.js](https://img.shields.io/badge/Next.js-24283B?style=flat-square&logo=nextdotjs&logoColor=c0caf5)
![TypeScript](https://img.shields.io/badge/TypeScript-24283B?style=flat-square&logo=typescript&logoColor=7aa2f7)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-24283B?style=flat-square&logo=tailwindcss&logoColor=7dcfff)
![Django REST Framework](https://img.shields.io/badge/Django_REST_Framework-24283B?style=flat-square&logo=django&logoColor=9ece6a)
![Gemini](https://img.shields.io/badge/Gemini-24283B?style=flat-square&logo=googlegemini&logoColor=bb9af7)

## Features & Architecture

- **Frontend** · Next.js and TypeScript with Tailwind CSS and Recharts. The UI includes listing submission, a dashboard and analysis views with condition notes and price indicators.
- **Backend** · Django REST Framework handles listing analysis and stores results. The integration reads supported listing pages such as House.kg and sends listing text and available photos to Gemini when an API key is configured.
- **Pricing service** · Uses local price-per-square-meter benchmarks and adjusts them for factors such as condition, age, property type and land. When a Gemini valuation is available, the service blends it with the base estimate.

## Demo Data & Estimate Methods

| Output | How it is produced |
| --- | --- |
| Dashboard when the API is unavailable | The frontend serves bundled sample listings. An unsuccessful analysis request can also return a sample result. |
| Estimated price | The local heuristic runs by default because the repository ships without a trained XGBoost model. The pricing service supports a separately supplied model artifact. |
| Investment score, yield and appreciation | The investment score uses rules for price difference, condition and liquidity. Yield and appreciation use location-based assumptions. |
| Comparable listings and photo observations | Configured backend analysis attempts to retrieve comparable asking prices from House.kg and uses Gemini for photo observations when photos are available. |

These estimates are intended for initial screening and require independent verification before a property decision.

## Installation & Run

Use Node.js 20 or newer for the frontend. Python 3.11 or 3.12 is needed for a local backend.

### Frontend demo

```bash
git clone https://github.com/kuttubaj/prophetai.git
cd prophetai/frontend
npm ci
npm run dev
```

Open the [local dashboard](http://localhost:3000/dashboard) to browse sample listings with the frontend alone.

### Local Django API

In another terminal, start from the repository root. In Windows PowerShell, replace the `source` line with `.\.venv\Scripts\Activate.ps1`.

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Create `backend/.env` with a locally generated `SECRET_KEY`. Leave `DATABASE_URL` unset to use SQLite. Add your own `GEMINI_API_KEY` in that file if you want to analyze listings.

```bash
python manage.py migrate
python manage.py runserver
```

The frontend expects the API at `http://localhost:8000/api` by default. To choose another address, set `NEXT_PUBLIC_API_URL` in `frontend/.env.local` before starting Next.js.
