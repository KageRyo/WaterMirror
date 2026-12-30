# WaterMirror

[![License](https://img.shields.io/badge/license-Apache_2.0-blue.svg)](LICENSE) [![Expo](https://img.shields.io/badge/Expo-57.0.34-brightgreen.svg)](https://expo.dev) [![Expo app version](https://img.shields.io/badge/Expo%20app%20version-2.3.10-brightgreen.svg)](app.json) [![Android APK](https://img.shields.io/badge/Android-Download_APK-3DDC84?logo=android&logoColor=white)](https://github.com/KageRyo/WaterMirror/releases/latest/download/WaterMirror.apk) [![CI](https://github.com/KageRyo/WaterMirror/actions/workflows/ci.yml/badge.svg)](https://github.com/KageRyo/WaterMirror/actions/workflows/ci.yml)

WaterMirror is a cross-platform mobile frontend for WQI5-based current-state water quality assessment.

<p align="center">
  <img src="docs/screenshots/en/input.png" width="49%" alt="Input Data screen in English, with five sample values, the Direct WQI5 model selected, and the backend ready" />
  <img src="docs/screenshots/en/result.png" width="49%" alt="View Report screen in English for the same sample: overall score 61.48, Fair, with the score range, use text, and two charts comparing it with the reference data" />
</p>

<p align="center"><sub>Sample measurements in the web build, assessed by a local WQSurrogateModels 2.3.0 backend with the direct WQI5 formula.</sub></p>

It allows users to:

- input five water quality indicators manually
- upload CSV files
- submit data to the [WQSurrogateModels](https://github.com/KageRyo/WQSurrogateModels) backend
- display backend-returned WQI5 score, category, rating range, and warnings

The backend applies the WQI5 assessment logic and category thresholds; WaterMirror displays the returned result.

## Relationship with the Companion Repository

This project is part of a two-repository system:

- `WaterMirror`: cross-platform mobile frontend for data entry, CSV upload, and result visualization
- [WQSurrogateModels](https://github.com/KageRyo/WQSurrogateModels): FastAPI backend and model/reproducibility repository for WQI5-based current-state water quality assessment

WaterMirror depends on the API contract exposed by [WQSurrogateModels](https://github.com/KageRyo/WQSurrogateModels) under `/api/v2/*`.

## Supported Indicators

- Dissolved oxygen (`DO`)
- Biochemical oxygen demand (`BOD`)
- Ammonia nitrogen (`NH3N`)
- Electrical conductivity (`EC`)
- Suspended solids (`SS`)

## Prerequisites

- Node.js >= 20.19
- npm
- A running [WQSurrogateModels](https://github.com/KageRyo/WQSurrogateModels) backend for live assessments

WaterMirror uses Node.js/npm and Expo. The companion Python backend may use `uv`, but `uv` is not used to run this frontend.

## Quickstart

```bash
git clone https://github.com/KageRyo/WaterMirror.git
cd WaterMirror
npm ci
cp .env.example .env
npx expo start
```

## Environment Configuration

In the app, open **Backend settings** from the home screen to enter your own
backend URL, test its health and readiness, and save it on the device. For a
LAN server, include the protocol and port: `http://192.168.1.20:8001`. Public
APKs support HTTP IP addresses; HTTPS is recommended for public services.
The saved address overrides the initial build-time URL and survives restarts.
Release builds without a default URL prompt for configuration before data entry.

<img src="docs/screenshots/en/settings.png" width="360" alt="Backend address screen in English, with an example HTTP LAN address, a note that HTTP is unencrypted, and buttons to test and save" />

The screenshot uses an example LAN address; it does not identify a public service.

Set `EXPO_PUBLIC_API_BASE_URL` to the backend service root. Do not include `/api/v2`.

### Local backend on the same machine

```dotenv
EXPO_PUBLIC_API_BASE_URL=http://localhost:8001
EXPO_PUBLIC_DEFAULT_MODEL=direct_wqi5
EXPO_PUBLIC_REQUEST_TIMEOUT_MS=10000
```

### Physical phone testing on the same LAN

```dotenv
EXPO_PUBLIC_API_BASE_URL=http://<your-lan-ip>:8001
EXPO_PUBLIC_DEFAULT_MODEL=direct_wqi5
EXPO_PUBLIC_REQUEST_TIMEOUT_MS=10000
```

### Remote backend

```dotenv
EXPO_PUBLIC_API_BASE_URL=https://api.example.com
EXPO_PUBLIC_DEFAULT_MODEL=direct_wqi5
EXPO_PUBLIC_REQUEST_TIMEOUT_MS=10000
```

Health probes have a 3-second timeout. With no timeout overrides, ordinary requests
use 10 seconds, readiness checks allow 60 seconds for artifact verification, and
assessments (including CSV) allow 240 seconds for the first model load on edge devices.
Both saved-backend checks and the settings screen's test connection use the same policy.
Set `EXPO_PUBLIC_READINESS_TIMEOUT_MS` and `EXPO_PUBLIC_ASSESSMENT_TIMEOUT_MS`
to tune these stages separately. For compatibility, an explicit positive
`EXPO_PUBLIC_REQUEST_TIMEOUT_MS` also sets their fallback unless the dedicated
setting is provided. For example, add `EXPO_PUBLIC_READINESS_TIMEOUT_MS=60000`
and `EXPO_PUBLIC_ASSESSMENT_TIMEOUT_MS=240000` to the configurations above.
The release-apk build profile explicitly sets the 10s/60s/240s budgets so a legacy
general timeout in the cloud environment cannot shorten model loading. Timeouts are
build-time settings; existing APKs retain their bundled values until rebuilt.

## Backend Contract

WaterMirror uses `src/utils/apiClient.js` as the centralized client for the backend.

Primary endpoints:

- `GET /api/v2/health`
- `POST /api/v2/assessment`
- `POST /api/v2/assessment/csv/summary`
- `GET /api/v2/percentile`
- `GET /api/v2/categories`

Legacy root-level endpoints remain available on the backend for backward compatibility, but new development should use `/api/v2/*`.

## CSV Format

Accepted CSV files must contain this header row:

```text
DO,BOD,NH3N,EC,SS
```

Example row:

```text
85,3.1,0.5,280,45
```

`DO` is percent saturation, not mg/L. See [CSV format](docs/csv-format.md) for all units.

## Documentation

- [Product](PRODUCT.md): who it is for, what it does and refuses to do, and its tone
- [Design](DESIGN.md): colors, type, components, and accessibility rules shared with the website
- [Privacy Policy](PRIVACY.md)
- [Backend Integration](docs/backend-integration.md)
- [CSV Format](docs/csv-format.md)
- [Result Fields](docs/result-fields.md)
- [API Migration](docs/api-migration.md)
- [Demo Flow](docs/demo-flow.md)
- [Android Build](docs/android-build.md)
- [Mobile Identity and Network Security](docs/mobile-security.md)
- [Release Process](docs/release-process.md)
- [Troubleshooting](docs/troubleshooting.md)
- Backend API/model docs: <https://github.com/KageRyo/WQSurrogateModels>

## Project Structure

- `src/`: application source code
- `assets/`: static assets and images
- `docs/`: integration, build, and troubleshooting guides
- `.env.example`: runtime configuration example
- `tests/`: Node-based helper tests

## License

Apache License 2.0. See `LICENSE`.

### Retry an interrupted Android release

If the Android release workflow fails before publishing, run **Build and publish
Android release** manually from `main` with `release_tag` set to the existing
`WaterMirror-vX.Y.Z` tag. The workflow checks out that immutable tag and verifies
it belongs to `main` before building. Keep the original tag; do not move it for
release-pipeline maintenance.
