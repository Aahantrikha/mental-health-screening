# Mental Health Screening Prototype

A Node.js API and small browser interface for classifying submitted text with a DistilBERT model served by a Python FastAPI process. The browser clients provide typed text input and optional microphone transcription through the browser Web Speech API. The API returns model scores, a rule-based `High`/`Moderate`/`Low` label, a generated report, and chart data.

> **Safety and privacy:** This experimental classifier is not clinically validated and cannot diagnose a condition or determine that someone is safe. Do not use its results to make health or crisis decisions. The API has no authentication, uses permissive CORS, and logs excerpts of submitted text in both the Node and Python services. Browser speech recognition and text submission may involve other services depending on browser configuration. Do not submit identifiable or sensitive information. The report also contains fixed crisis resources that may not match a user's location.

## What works in the checked-in code

- `POST /api/text-analysis` passes text to the configured classifier service and builds a risk label, report, and chart data.
- `realtime-client.html` and `perfect-client.html` use the browser Web Speech API for voice transcription and send the recognized text to `/api/text-analysis`; they also support typed text.
- `GET /health` reports the Node process and configured classifier URL.
- `GET /` serves the status page, which links to the browser clients.

The file-upload route `POST /api/full-analysis` is **currently unavailable**. Although it accepts an in-memory upload, `services/whisperService.js` deliberately throws an “API unavailable” error, so the route responds with `503` and suggests the browser clients or text endpoint. The old README's Hugging Face Whisper integration and “audio processed locally” claims do not describe the current implementation. No `HF_TOKEN` is read by the active transcription service.

## Classification behavior

The Python service loads `dsuram/distilbert-mentalhealth-classifier` through Transformers and returns label/score pairs. The Node service applies simple thresholds to the highest prediction: depression/anxiety labels at 0.75 or higher become `High`, at 0.50 or higher become `Moderate`; stress/suicidal labels are `High` at 0.60 or higher and otherwise `Moderate`; other labels become `Low`. These are code-defined categories, not clinically validated probabilities or risk assessments. A `Low` result does not rule out a problem.

## Architecture

```mermaid
flowchart LR
  visitor[Browser] --> html[index.html / realtime-client.html / perfect-client.html]
  html -->|typed text or Web Speech transcript| node[Node.js Express API]
  node -->|POST text| fastapi[Python FastAPI classifier]
  fastapi --> model[Transformers pipeline\nDistilBERT model from Hugging Face]
  model --> fastapi
  fastapi --> node
  node -->|scores, rule label, report, chart data| html
  upload[Uploaded audio] -->|/api/full-analysis| disabled[Whisper service stub\nreturns unavailable error]
```

## Requirements and setup

- Node.js 18 or newer and npm
- Python and the dependencies in `requirements.txt`
- FastAPI and Uvicorn are also required by `classifier_server.py`, but are missing from the checked-in requirements file; install them separately as shown below.
- Network access for the Transformers pipeline to obtain the model on first startup.

Install and start the Python classifier in one terminal:

```sh
python -m pip install -r requirements.txt
python -m pip install fastapi uvicorn
python classifier_server.py
```

Start the Node API in another terminal:

```sh
npm install
npm start
```

On Windows, `py classifier_server.py` can be used if `python` is not the Python launcher command. Open [http://localhost:3000](http://localhost:3000) after both services start. The classifier defaults to `http://localhost:8000/predict`; override it with `CLASSIFIER_URL` if needed. The Node port defaults to `3000` and can be changed with `PORT`.

The browser voice feature requires a browser that implements `SpeechRecognition` or `webkitSpeechRecognition`; support and transcription behavior vary by browser. To use text only, open [http://localhost:3000/perfect-client.html](http://localhost:3000/perfect-client.html) and type into its text field.

## API

### `POST /api/text-analysis`

Request JSON:

```json
{"text":"Example text to classify"}
```

Returns `text`, `prediction` (label/score array), `riskLevel`, `report`, `chartData`, and metadata. Requires the Python classifier at `CLASSIFIER_URL` to be reachable.

### `POST /api/full-analysis`

Multipart form with one `audio` file (maximum 25 MB in memory). Currently responds `503` because the Whisper service is disabled in the source.

### `GET /health`

Returns Node status and the configured classifier URL; it does not itself verify that the Python model is loaded.

The Python service exposes `/health`, `/predict`, and FastAPI's `/docs` at port `8000` by default.

## Commands and documentation status

| Command | Current behavior |
|---|---|
| `npm start` | Start the Node API |
| `npm run dev` | Restart Node API on file changes |
| `npm test` | Run `test-api.js`; without an audio argument it checks only `/health` |
| `npm run verify` | Legacy check that still expects `.env` and `HF_TOKEN`; these are not required by the current Whisper stub |

`SETUP.md`, `QUICK_START.md`, `API_DOCUMENTATION.md`, `ARCHITECTURE.md`, and `DEPLOYMENT.md` are being aligned with the implementation as part of this documentation update. The repo has no verified public deployment URL or deployment-platform configuration.

## Project layout

```text
server.js                    Express app, static files, health endpoint
routes/analysis.js            Text and uploaded-audio analysis routes
services/classifierService.js HTTP client for FastAPI
services/whisperService.js    Disabled/unavailable transcription implementation
utils/riskAnalysis.js         Rule labels, report, and chart formatting
classifier_server.py         FastAPI + Transformers classifier
index.html                    Status page and client links
realtime-client.html          Browser voice transcription client
perfect-client.html           Text and voice client
requirements.txt              Python ML dependencies (currently omits FastAPI/Uvicorn)
```

## License

MIT. See [`LICENSE`](LICENSE).

