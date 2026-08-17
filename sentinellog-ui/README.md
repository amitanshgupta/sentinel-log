# SentinelLog Dashboard

The React + Recharts frontend for **SentinelLog** — a real-time log anomaly and threat detection system. This dashboard talks to the FastAPI backend (`../api.py`) to submit log lines for classification, stream live/synthetic log traffic, and visualize per-line confidence scores and the top tokens driving each prediction.

For the full project (model training, API, and architecture), see the [main README](../README.md).

## Prerequisites

- Node.js 18+ and npm
- The SentinelLog API running locally at `http://localhost:8000` (see the root README for setup)

## Available scripts

In this directory, you can run:

### `npm install`

Installs dependencies (run once, or whenever `package.json` changes).

### `npm start`

Runs the dashboard in development mode at [http://localhost:3000](http://localhost:3000). The page reloads automatically as you edit `src/`.

### `npm run build`

Builds a minified, production-ready bundle into the `build/` folder.

### `npm test`

Launches the test runner in interactive watch mode.

### `npm run eject`

One-way operation — ejects from `react-scripts` to expose the full Webpack/Babel/ESLint config. Not recommended unless you need to customize the build tooling directly.

## Configuration

The dashboard points at the API base URL hardcoded in `src/App.js` (`API_BASE = 'http://localhost:8000'`). Update that constant if you're running the API on a different host or port.

---

This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app). See the [CRA documentation](https://facebook.github.io/create-react-app/docs/getting-started) for more on deployment, code splitting, and advanced configuration.
